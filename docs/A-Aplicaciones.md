# A. Aplicaciones e identidades de carga de trabajo

Las aplicaciones registradas en Entra ID son identidades que no duermen ni cambian de puesto, pero acumulan credenciales, permisos y configuraciones que nadie revisa. Esta categoría agrupa seis iniciativas que mantienen bajo control ese parque de aplicaciones.

## A1. Iniciativa: Caducidad de secretos y certificados (n.º 1 del catálogo) 🟢

Un runbook diario detecta cada secreto y certificado de app registrations y enterprise apps que caduca en los próximos 30 días y avisa por correo a sus owners, con escalado si nadie lo renueva.

### A1.1 Qué hace y para qué sirve

Cada mañana un script recorre todas las app registrations y enterprise apps del tenant y lee la fecha de caducidad de cada secreto y cada certificado, incluidos los certificados de firma SAML. Las que caducan en 30, 14 o 7 días, o que ya han caducado, se agrupan por owner y se le envía un único correo con la lista, el enlace directo a cada app en el portal y los pasos para renovar. Si a falta de 7 días nadie ha renovado, se escala al equipo de identidad y se abre un ticket. Sirve para evitar caídas de servicio, porque cuando una credencial caduca la integración deja de autenticar sin previo aviso. Además obliga a tener owners al día, lo que deja como efecto secundario un inventario fiable de quién es responsable de cada aplicación.

### A1.2 Cómo se podría agentizar

El cálculo de fechas no necesita inteligencia: es una regla fija. El agente entra donde hoy se pierde tiempo. Primero, ante una app sin owner o cuyo owner ya no está en la empresa, el agente investiga quién la usa: mira sus inicios de sesión, sus permisos, su nombre y su descripción, y propone un responsable probable para que el equipo lo confirme. Segundo, redacta el aviso adaptado a quien lo recibe: técnico para un desarrollador, en lenguaje llano para un responsable de negocio. Tercero, responde las dudas del owner por Teams («¿cómo renuevo esto?», «¿qué pasa si no lo hago?») guiándole paso a paso. Nunca renueva credenciales por sí mismo.

### A1.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base (sección «Plataforma base: pasos comunes»): grupo de recursos, Automation Account con identidad administrada, Storage Account y buzón de envío con RBAC for Applications.
2. Crear un buzón compartido de envío, por ejemplo `avisos-identidad@empresa.com`, con `New-Mailbox -Shared` en Exchange Online PowerShell.
3. Activar en PIM el rol Privileged Role Administrator y conectarse con `Connect-MgGraph -Scopes AppRoleAssignment.ReadWrite.All,Application.Read.All`.
4. Conceder a la identidad administrada el permiso `Application.Read.All`: obtener el service principal de Graph con `Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"`, localizar el appRole cuyo `Value` es `Application.Read.All` y ejecutar `New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId <id MI> -PrincipalId <id MI> -ResourceId <id Graph> -AppRoleId <id rol>`.
5. Conceder igual `User.Read.All`, para leer correo, estado y manager de los owners.
6. Acotar `Mail.Send` al buzón de avisos: `New-ManagementScope -Name "Buzon avisos" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'avisos-identidad@empresa.com'"` y `New-ManagementRoleAssignment -App <appId MI> -Role "Application Mail.Send" -CustomResourceScope "Buzon avisos"`. Comprobar con `Test-ServicePrincipalAuthorization`.
7. En la Storage Account, crear la tabla `AvisosCredenciales` y dar a la identidad administrada el rol Storage Table Data Contributor con `New-AzRoleAssignment`.
8. Crear un buzón o lista de respaldo del equipo de identidad para las apps sin owner, y guardar sus direcciones como variables de Automation (`New-AzAutomationVariable`).

**Fase 2. Desarrollo del runbook**

1. Crear el runbook `Invoke-AvisoCaducidadCredenciales` en el runtime de PowerShell 7.4, con los módulos `Microsoft.Graph.Authentication`, `Microsoft.Graph.Applications` y `Az.Storage`.
2. Primera línea: `Connect-MgGraph -Identity -NoWelcome`.
3. Leer las app registrations: `Get-MgApplication -All -Property id,appId,displayName,passwordCredentials,keyCredentials`.
4. Leer los service principals con certificados SAML: `Get-MgServicePrincipal -All -Property id,appId,displayName,keyCredentials,preferredTokenSigningKeyEndDateTime`.
5. Recorrer cada credencial y calcular `$dias = ($cred.EndDateTime - (Get-Date).ToUniversalTime()).Days`.
6. Clasificar en tramos (≤30, ≤14, ≤7, ≤0) y descartar las que superan 30 días.
7. Para cada app afectada, obtener owners con `Get-MgApplicationOwner -ApplicationId <id>` (en service principals, `Get-MgServicePrincipalOwner`), y quedarse solo con los usuarios habilitados.
8. Sin owner válido: buscar el manager del último owner (`Get-MgUserManager`) o, en su defecto, usar el buzón de respaldo.
9. Consultar en la tabla si ya se avisó ese `keyId` en ese tramo; si es así, saltarlo.
10. Agrupar las credenciales por owner y construir un correo HTML con nombre de la app, tipo (secreto o certificado), fecha de caducidad, días restantes y enlace al portal (`https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationMenuBlade/~/Credentials/appId/<appId>`).
11. Enviar con `Send-MgUserMail -UserId avisos-identidad@empresa.com -BodyParameter $mensaje`.
12. Escribir en la tabla una fila por aviso (PartitionKey = appId, RowKey = keyId + tramo, fecha y destinatarios).
13. Si el tramo es ≤7 días, enviar copia al equipo de identidad y abrir ticket con `Invoke-RestMethod` contra la API de la herramienta ITSM.
14. Registrar un resumen final con `Write-Output` (apps revisadas, avisos enviados, errores) para el historial del job.

**Fase 3. Pruebas**

1. Crear una app de prueba con un secreto que caduque en 5 días (`Add-MgApplicationPassword -PasswordCredential @{endDateTime=(Get-Date).AddDays(5)}`).
2. Ejecutar el runbook en modo prueba, con una variable que redirija todos los correos al equipo de identidad.
3. Revisar la salida del job, el correo recibido y la fila escrita en la tabla.
4. Ejecutarlo dos veces seguidas y comprobar que la segunda no repite el aviso.
5. Probar una app sin owner y comprobar que el aviso llega al buzón de respaldo.

**Fase 4. Puesta en producción**

1. Crear la programación diaria a las 07:00 con `New-AzAutomationSchedule` y enlazarla con `Register-AzAutomationScheduledRunbook`.
2. Crear una alerta de Azure Monitor sobre los jobs con estado Failed del Automation Account.
3. Lanzar una campaña inicial para asignar owners a las apps que no tienen.
4. Revisar al mes cuántas credenciales se renovaron tras el aviso y ajustar los tramos si hace falta.

**Fase 5. Capa de agente (opcional)**

1. Desplegar un modelo en Azure OpenAI y dar a la identidad administrada el rol Cognitive Services OpenAI User.
2. Para cada app sin owner, enviar al modelo un JSON con nombre, descripción, permisos y últimos inicios de sesión, y pedirle un responsable probable con su justificación.
3. Incluir esa propuesta en el correo al equipo de identidad para que la confirme; nunca asignar owners de forma automática.
4. Opcional: publicar un agente en Copilot Studio que responda dudas de renovación usando estos pasos como fuente de conocimiento.

### A1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph (aplicación): Application.Read.All.
- Mail.Send limitado a un buzón compartido con RBAC for Applications de Exchange Online (New-ManagementScope + New-ManagementRoleAssignment -Role "Application Mail.Send").
- Storage Account con Table para el estado de avisos.
- Roles para montarlo: Privileged Role Administrator (conceder permisos) y Exchange Administrator (RBAC for Applications).
- Opcional: recurso de Azure OpenAI para la capa de agente.
- Licencia: Entra ID Free. Coste de Azure: céntimos al mes.

### A1.5 Problema

Cuando un secreto o certificado caduca, la integración que lo usa deja de autenticar y el servicio cae, normalmente un lunes a primera hora. Hoy la detección depende de que alguien revise el portal o de que el usuario final se queje. Además, muchas apps no tienen owner o tienen como owner a alguien que ya dejó la empresa, y el equipo de identidad acaba investigando a quién pertenece cada una.

### A1.6 Solución propuesta

1. Cada día el runbook lee todas las aplicaciones con sus `passwordCredentials` (secretos) y `keyCredentials` (certificados), incluidos los certificados de firma SAML de las enterprise apps.
2. Calcula los días restantes y clasifica en tramos: 30, 14, 7 y ya caducado.
3. Obtiene los owners de cada app; si no hay owner activo, usa el manager del último owner o un buzón de respaldo del equipo de identidad.
4. Envía un correo por owner que agrupa todas sus credenciales próximas a caducar, con el enlace directo a la app y las instrucciones de renovación.
5. A 7 días sin renovación, escala con copia al equipo de identidad y abre un ticket.
6. Registra cada aviso para no repetirlo dentro del mismo tramo.

### A1.7 Automatización frente a agentización

El núcleo es automatización pura (nivel 2, avisar): fechas y umbrales son deterministas y no necesitan IA. La agentización aporta en los casos difíciles: un agente puede deducir el responsable probable de una app huérfana a partir de sus inicios de sesión, sus permisos y su nombre; redactar el aviso en lenguaje claro para un owner no técnico; y responder dudas del owner ("¿cómo renuevo esto?"). Microsoft también ha anunciado un agente de Entra para contactar con owners de aplicaciones de riesgo, que conviene evaluar cuando esté disponible en el tenant.

### A1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Application.Read.All` (aplicación) | Lectura de apps, service principals, credenciales y owners | Detectar caducidades |
| `User.Read.All` (aplicación) | Correo, estado y manager de los owners | Saber a quién avisar y a quién escalar |
| `Mail.Send` acotado | Solo el buzón remitente, vía RBAC for Applications | Enviar avisos sin poder escribir como cualquier usuario |
| Licencia de Entra ID | Free es suficiente | Las credenciales y owners son visibles en cualquier edición |
| Azure | Suscripción con Automation Account | Coste de ejecución muy bajo para un trabajo diario |

### A1.9 Riesgos

- **Fatiga de avisos**: demasiados correos y el owner deja de leerlos. Mitigación: un correo agrupado por owner y tramo.
- **Owners desactualizados**: el aviso llega a nadie. Mitigación: buzón de respaldo y campaña inicial para asignar owners.
- **Permiso de correo demasiado amplio**: `Mail.Send` sin acotar permite enviar como cualquier usuario. Mitigación: RBAC for Applications y retirar el consentimiento global en Entra.
- **Falso sentimiento de seguridad**: el aviso no renueva nada. Mitigación: medir renovaciones y escalar las ignoradas.

### A1.10 Valor

- Menos caídas de servicio evitables, que son las más embarazosas de explicar.
- Inventario vivo de apps y owners como efecto secundario.
- Piloto de bajo riesgo: solo lee del directorio y envía correos, sin modificar nada.

## A5. Iniciativa: Permisos excesivos y apps sin uso (n.º 5 del catálogo) 🟢

Un informe mensual identifica las aplicaciones con permisos de Graph peligrosos, los consentimientos amplios concedidos por usuarios y las apps que nadie usa desde hace 90 días, y pide a cada owner que justifique o retire.

### A5.1 Qué hace y para qué sirve

Cada mes se recorren todas las aplicaciones del tenant con sus permisos de Graph, tanto los de aplicación como los delegados que hayan concedido los usuarios, y se cruzan con su última actividad. Se clasifican en cuatro grupos: con permisos de alto riesgo y en uso, con permisos de alto riesgo y sin uso, sin uso en general, y sin owner. Cada owner recibe su lista y debe justificar o retirar; las apps sin uso ni justificación se deshabilitan, sin borrarlas, para poder volver atrás. Sirve para cerrar una de las vías de ataque más explotadas en Microsoft 365: aplicaciones olvidadas con permisos como leer todo el correo o escribir en el directorio.

### A5.2 Cómo se podría agentizar

El agente traduce los permisos técnicos a riesgos que el owner entiende. En lugar de «la app tiene Mail.ReadWrite», explica «esta aplicación puede leer, modificar y borrar el correo de cualquier persona de la empresa sin que nadie inicie sesión». Después propone una alternativa más acotada, como Sites.Selected en lugar de acceso a todos los sitios de SharePoint, o RBAC for Applications para limitar el correo a un buzón. También puede investigar una app de terceros desconocida: quién es el editor, cuándo se concedió el consentimiento y quién lo hizo, y si su uso encaja con lo que dice hacer.

### A5.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base (Automation Account con identidad administrada, Storage Account y buzón de envío).
2. Conceder a la identidad administrada, con `New-MgServicePrincipalAppRoleAssignment`, los permisos de lectura `Application.Read.All`, `DelegatedPermissionGrant.Read.All` y `AuditLog.Read.All`.
3. Crear en la Storage Account el contenedor `informes-permisos` y la tabla `JustificacionesApps`.
4. Definir con seguridad la lista de permisos de alto riesgo y guardarla como JSON en el contenedor: `Mail.ReadWrite`, `Mail.Send`, `Files.ReadWrite.All`, `Sites.FullControl.All`, `Directory.ReadWrite.All`, `RoleManagement.ReadWrite.Directory`, `AppRoleAssignment.ReadWrite.All`, `Application.ReadWrite.All`, `User.ReadWrite.All`, entre otros.
5. Acordar con seguridad el umbral de inactividad (por ejemplo, 90 días) y el plazo de respuesta de los owners.

**Fase 2. Desarrollo del runbook de inventario**

1. Crear el runbook `Get-InformePermisosApps` en PowerShell 7.4 y conectar con `Connect-MgGraph -Identity`.
2. Leer el service principal de Microsoft Graph y crear un diccionario appRoleId → nombre a partir de su propiedad `appRoles`.
3. Hacer lo mismo con los service principals de Exchange Online y SharePoint, que también exponen permisos sensibles.
4. Leer todos los service principals: `Get-MgServicePrincipal -All -Property id,appId,displayName,appOwnerOrganizationId,servicePrincipalType,accountEnabled`.
5. Para cada uno, leer los permisos de aplicación concedidos con `Get-MgServicePrincipalAppRoleAssignment -ServicePrincipalId <id>`.
6. Leer los permisos delegados con `Get-MgServicePrincipalOauth2PermissionGrant -ServicePrincipalId <id>`, separando los de todo el tenant (`consentType AllPrincipals`) de los de usuarios concretos.
7. Obtener la última actividad con `Invoke-MgGraphRequest -Method GET -Uri 'https://graph.microsoft.com/beta/reports/servicePrincipalSignInActivities'` y paginar con `@odata.nextLink`.
8. Obtener los owners de cada app con `Get-MgServicePrincipalOwner`.
9. Clasificar cada app: alto riesgo y en uso; alto riesgo sin uso; sin uso; sin owner; o sin hallazgos.
10. Exportar el resultado a CSV y subirlo al contenedor con `Set-AzStorageBlobContent`.
11. Enviar a cada owner su lista con permisos, última actividad y un enlace para justificar (formulario de Microsoft Forms o lista de SharePoint).
12. Guardar en la tabla la fecha de envío y la fecha límite de respuesta.

**Fase 3. Runbook de retirada (separado y con aprobación)**

1. Crear una segunda identidad o Automation Account solo para la retirada, con `Application.ReadWrite.All` y `AppRoleAssignment.ReadWrite.All`.
2. El runbook recibe una lista de apps ya aprobada por el equipo de identidad, nunca la genera solo.
3. Para cada app: exportar a JSON su configuración y permisos (para poder restaurarlos), quitar permisos de aplicación con `Remove-MgServicePrincipalAppRoleAssignment`, quitar los delegados con `Remove-MgOauth2PermissionGrant` y deshabilitarla con `Update-MgServicePrincipal -ServicePrincipalId <id> -AccountEnabled:$false`.
4. No borrar ninguna app en esta fase; el borrado se decide a los 90 días si nadie la reclama.

**Fase 4. Pruebas y producción**

1. Ejecutar el inventario y revisar a mano las diez apps de mayor riesgo para validar la clasificación.
2. Programar el inventario una vez al mes con `New-AzAutomationSchedule`.
3. Crear un recordatorio a los 15 días para los owners que no han respondido y escalar a su manager a los 30.
4. Medir cada mes el número de permisos de alto riesgo y de apps sin uso.

**Fase 5. Capa de agente (opcional)**

1. Enviar a Azure OpenAI cada permiso con su descripción oficial y pedir una explicación del riesgo en lenguaje llano.
2. Pedir también una alternativa más acotada (por ejemplo, `Sites.Selected` o RBAC for Applications) e incluirla en el correo al owner.
3. Para apps de terceros desconocidas, pedir al agente un resumen del editor, la fecha del consentimiento y quién lo dio, leyendo los AuditLogs.

### A5.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph lectura: Application.Read.All, DelegatedPermissionGrant.Read.All, AuditLog.Read.All.
- Graph escritura (solo runbook de retirada): Application.ReadWrite.All y AppRoleAssignment.ReadWrite.All, con aprobación previa.
- Storage Account (blob para informes, Table para justificaciones).
- Mail.Send limitado a un buzón compartido con RBAC for Applications de Exchange Online (New-ManagementScope + New-ManagementRoleAssignment -Role "Application Mail.Send").
- Licencia: P1 (informes de actividad de service principals). Opcional: app governance de Defender for Cloud Apps.

### A5.5 Problema

Con los años, el tenant acumula cientos de aplicaciones: integraciones de proyectos cerrados, pruebas de concepto y apps de terceros a las que un usuario dio consentimiento. Algunas tienen permisos como `Directory.ReadWrite.All` o `Mail.ReadWrite` sobre toda la organización. Nadie revisa si siguen haciendo falta, y una app olvidada con permisos amplios es una vía de ataque muy apreciada.

### A5.6 Solución propuesta

1. Mantener una lista de permisos de alto riesgo (escritura en directorio, correo, archivos, roles).
2. Cada mes, el runbook recorre los service principals y sus permisos de aplicación y delegados.
3. Cruza esos datos con la última actividad de inicio de sesión de cada service principal.
4. Clasifica: alto riesgo en uso, alto riesgo sin uso, sin uso y sin owner.
5. Envía a cada owner su lista con dos opciones: justificar o retirar. Las apps sin owner van al equipo de identidad.
6. Las apps sin uso ni justificación se deshabilitan (no se borran) tras un plazo, de modo que la marcha atrás es inmediata.

### A5.7 Automatización frente a agentización

Inventariar y clasificar es automatización (nivel 1). El agente aporta en el nivel 3: lee la descripción de cada permiso, explica al owner en lenguaje llano qué podría hacer un atacante con él y sugiere un permiso más acotado (por ejemplo, `Sites.Selected` en lugar de `Sites.ReadWrite.All`). Microsoft ha anunciado agentes de Entra para priorizar apps de riesgo y contactar con sus owners, que conviene evaluar.

### A5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Application.Read.All` (aplicación) | Apps, service principals, permisos de aplicación y owners | Inventario |
| `DelegatedPermissionGrant.Read.All` (aplicación) | Consentimientos delegados concedidos | Detectar consentimientos amplios |
| `AuditLog.Read.All` (aplicación) | Actividad de inicio de sesión de service principals | Detectar apps sin uso |
| `Application.ReadWrite.OwnedBy` o rol acotado | Solo en la identidad que deshabilita, separada | Deshabilitar apps aprobadas para retirada |
| Licencia de Entra ID | P1 para la actividad de inicio de sesión | Sin ella solo hay inventario de permisos |

### A5.9 Riesgos

- **Deshabilitar una app crítica poco usada**, como un proceso de cierre anual. Mitigación: deshabilitar en lugar de borrar y avisar con antelación.
- **Lista de alto riesgo incompleta**. Mitigación: revisarla cada trimestre con el equipo de seguridad.
- **Consentimiento de usuarios abierto**: el problema se regenera. Mitigación: restringir el consentimiento de usuario y activar el flujo de aprobación de administrador.

### A5.10 Valor

- Reducción de una de las vías de ataque más explotadas en tenants de Microsoft 365.
- Inventario de permisos listo para auditorías.
- Complementa la iniciativa 1: menos apps significa menos credenciales que vigilar.

## A2. Iniciativa: Certificados de firma SAML de las enterprise apps (n.º 2 del catálogo)

Vigila la caducidad de los certificados con los que Entra firma los tokens SAML de cada aplicación empresarial y coordina su renovación con el proveedor antes de que el inicio de sesión deje de funcionar.

### A2.1 Qué hace y para qué sirve

Cada aplicación con inicio de sesión único SAML tiene un certificado de firma de tokens, normalmente de tres años, que Entra usa para firmar las aserciones. Cuando caduca, la aplicación rechaza el token y nadie puede entrar. A diferencia de los secretos de la iniciativa A1, aquí la renovación no termina en Entra: hay que generar el certificado nuevo, enviarlo al proveedor o al equipo de la aplicación, que lo cargue, y solo entonces activarlo. Esta iniciativa detecta los certificados que caducan, genera el nuevo con antelación, avisa al responsable con los metadatos actualizados y sigue el proceso hasta que el certificado nuevo está activo. Sirve para evitar caídas de aplicaciones de negocio (nómina, CRM, viajes) por un certificado olvidado.

### A2.2 Cómo se podría agentizar

El agente prepara para cada aplicación el mensaje al proveedor con la URL de metadatos y las instrucciones de su producto, porque cada SaaS tiene su propio procedimiento. Lleva el seguimiento de la conversación, detecta cuándo el proveedor confirma la carga y propone el momento de activar el certificado nuevo. La activación la confirma una persona.

### A2.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada Application.Read.All para el inventario y, solo para el runbook de renovación, Application.ReadWrite.All.
3. Crear en la Storage Account la tabla `CertificadosSaml` para guardar estado y avisos.

**Fase 2. Inventario semanal**

1. Runbook `Get-SamlCerts`: `Get-MgServicePrincipal -All -Filter "preferredSingleSignOnMode eq 'saml'" -Property id,displayName,appId,keyCredentials,preferredTokenSigningKeyThumbprint,notificationEmailAddresses`.
2. Para cada aplicación, quedarse con las `keyCredentials` de uso `Sign` y leer `endDateTime`.
3. Marcar el certificado activo (el que coincide con `preferredTokenSigningKeyThumbprint`) y calcular los días hasta su caducidad.
4. Leer los owners (`Get-MgServicePrincipalOwner`) y las direcciones de notificación; si no hay ninguna, marcar la aplicación como huérfana para la iniciativa A3.

**Fase 3. Generar el certificado nuevo con antelación**

1. A 60 días de la caducidad, crear el certificado nuevo inactivo: `Add-MgServicePrincipalTokenSigningCertificate -ServicePrincipalId {id} -EndDateTime (Get-Date).AddYears(3)`.
2. Comprobar que el certificado anterior sigue siendo el activo: el nuevo no se usa hasta que se cambie la huella preferida.
3. Guardar en la tabla la huella nueva y el estado `Generado`.

**Fase 4. Aviso y coordinación**

1. Enviar al responsable, desde el buzón de la plataforma, la URL de metadatos de federación de la aplicación y el certificado nuevo en Base64.
2. Recordatorios a 30, 15 y 7 días si no hay confirmación de que el proveedor lo ha cargado.
3. Si la aplicación admite varios certificados a la vez, pedir que carguen el nuevo sin quitar el antiguo.

**Fase 5. Activación con aprobación**

1. Cuando el responsable confirma, enviar una tarjeta de aprobación a Teams.
2. Al aprobar: `Update-MgServicePrincipal -ServicePrincipalId {id} -PreferredTokenSigningKeyThumbprint {huellaNueva}`.
3. Pedir al responsable una prueba de inicio de sesión y, si falla, volver a la huella anterior.
4. Registrar el cambio y cerrar el caso en la tabla.

**Fase 6. Capa de agente**

1. El agente redacta el mensaje al proveedor adaptado a su producto y lleva el hilo de la conversación.
2. Propone la fecha de activación; la activación siempre la aprueba una persona.

### A2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Application.Read.All; Application.ReadWrite.All solo para generar y activar certificados.
- Mail.Send limitado al buzón de la plataforma.
- Storage Account (Table).
- Licencia: Free.

### A2.5 Problema

Los certificados de firma SAML duran años, así que nadie recuerda cuándo caducan. Entra envía avisos a una dirección de notificación que suele ser la de quien configuró la aplicación, que a menudo ya no está. El resultado es una caída de una aplicación de negocio un lunes por la mañana y una renovación urgente con un proveedor que tarda días en responder.

### A2.6 Solución propuesta

1. Inventariar cada semana todas las aplicaciones SAML y la fecha de caducidad de su certificado activo.
2. Generar el certificado nuevo con 60 días de antelación, sin activarlo.
3. Avisar al responsable con los metadatos y el certificado nuevo, y recordar hasta que confirme.
4. Activar el certificado nuevo con aprobación y comprobar el inicio de sesión.
5. Corregir las direcciones de notificación vacías u obsoletas.

### A2.7 Automatización frente a agentización

El inventario, la generación del certificado y los avisos son automatización pura (nivel 2). El agente aporta en la coordinación con el proveedor (nivel 3): redacta el mensaje adecuado para cada producto y sigue la respuesta. La activación es una acción con aprobación humana.

### A2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph Application.Read.All | Lectura de service principals y certificados | Inventario |
| Graph Application.ReadWrite.All | Solo en la identidad del runbook de renovación | Generar y activar certificados |
| Mail.Send acotado | Buzón de la plataforma con RBAC for Applications | Avisos |
| Licencias | Entra ID Free | El SSO SAML está incluido |

### A2.9 Riesgos

- **Activar el certificado antes de que el proveedor lo cargue**: corta el acceso. Mitigación: activación solo tras confirmación y con vuelta atrás preparada.
- **Permiso de escritura amplio**. Application.ReadWrite.All permite modificar cualquier aplicación. Mitigación: identidad separada, registro y alerta de cada cambio.
- **Proveedores lentos**. Mitigación: empezar a 60 días y escalar al responsable de negocio.

### A2.10 Valor

- Cero caídas de aplicaciones por certificados SAML caducados.
- Renovaciones planificadas en lugar de urgentes.
- Inventario fiable de las aplicaciones federadas y sus responsables.

## A3. Iniciativa: Aplicaciones y service principals sin owner (n.º 3 del catálogo)

Detecta las aplicaciones y service principals que no tienen owner o cuyo owner ya no está en la empresa, y propone y asigna un responsable real.

### A3.1 Qué hace y para qué sirve

Muchas iniciativas del catálogo dependen de saber a quién avisar: caducidades, permisos excesivos, consentimientos. Pero buena parte de las aplicaciones registradas no tienen owner, o lo tienen deshabilitado porque la persona se fue. Esta iniciativa localiza esas aplicaciones, busca pistas de quién es el responsable real (quién la creó, quién la usa, qué grupo tiene acceso, a qué departamento pertenece) y propone un owner que lo confirma antes de asignarlo. Sirve para que el resto de avisos lleguen a alguien y para que cada aplicación tenga una persona que responda por ella.

### A3.2 Cómo se podría agentizar

Es una tarea de investigación ideal para un agente: cruza registros de auditoría, inicios de sesión, asignaciones de usuarios y grupos y el directorio para deducir el responsable probable, y explica en qué se basa. Después pregunta a esa persona si acepta la responsabilidad. Si la rechaza, prueba con el siguiente candidato o con el responsable del departamento.

### A3.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada Application.Read.All, AuditLog.Read.All, User.Read.All y Directory.Read.All.
3. Crear la tabla `PropuestasOwner` en la Storage Account.

**Fase 2. Inventario de huérfanas**

1. Runbook `Get-OrphanApps`: `Get-MgApplication -All` y, para cada una, `Get-MgApplicationOwner`.
2. Hacer lo mismo con los service principals de tipo aplicación del propio tenant (`Get-MgServicePrincipal -All -Filter "servicePrincipalType eq 'Application'"` y `Get-MgServicePrincipalOwner`).
3. Marcar como huérfanas las que no tienen owner y las que solo tienen owners deshabilitados (`accountEnabled` false) o eliminados.
4. Excluir las aplicaciones de Microsoft y las de proveedores externos, que se gestionan de otra forma.

**Fase 3. Búsqueda de candidatos**

1. Creador: buscar en Log Analytics el evento `Add application` y leer `InitiatedBy` (los registros de auditoría tienen retención limitada, por eso conviene haberlos enviado a Log Analytics).
2. Usuarios: `Get-MgServicePrincipalAppRoleAssignedTo` para ver qué grupos y usuarios tienen acceso, y SigninLogs para ver quién la usa más.
3. Contexto: departamento y responsable de los candidatos (`Get-MgUser -Property department,manager`).
4. Puntuar a cada candidato y quedarse con los tres mejores.

**Fase 4. Confirmación y asignación**

1. Enviar al candidato principal un correo o tarjeta de Teams con la aplicación, el motivo de la propuesta y dos botones: acepto o no soy yo.
2. Si acepta, añadirlo con `New-MgApplicationOwnerByRef` (identidad con Application.ReadWrite.All) y registrar el cambio.
3. Si no acepta o no responde en 10 días, pasar al siguiente candidato y, al final, al responsable del departamento.
4. Las aplicaciones sin responsable tras todo el proceso pasan a la lista de candidatas a retirada de la iniciativa A5.

**Fase 5. Prevención**

1. Exigir al menos dos owners por aplicación en el procedimiento de alta.
2. Incluir en la iniciativa B7 (bajas) la reasignación de las aplicaciones de la persona que se va.

**Fase 6. Capa de agente**

1. El agente hace la investigación de candidatos y explica la evidencia de cada uno.
2. La asignación solo se hace cuando la persona acepta.

### A3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Application.Read.All, AuditLog.Read.All, User.Read.All, Directory.Read.All; Application.ReadWrite.All solo para asignar.
- Log Analytics con los registros de auditoría y de inicios de sesión (exige P1 para exportarlos; sin él, solo 7 días de auditoría en la API).
- Licencia: Free para el inventario; P1 recomendado.

### A3.5 Problema

Sin owner, nadie recibe los avisos de caducidad, nadie justifica los permisos y nadie decide si la aplicación se puede retirar. Hoy averiguar quién es el responsable de una aplicación exige revisar registros a mano y preguntar por correo a medio departamento.

### A3.6 Solución propuesta

1. Inventariar cada mes las aplicaciones y service principals sin owner o con owners inactivos.
2. Buscar candidatos por creación, uso y acceso.
3. Pedir confirmación al candidato antes de asignarlo.
4. Escalar al responsable del departamento si nadie acepta.
5. Llevar las que siguen huérfanas a la revisión de retirada.

### A3.7 Automatización frente a agentización

El inventario es automatización (nivel 1). La búsqueda del responsable es claramente agentizable (nivel 3): exige combinar varias fuentes e interpretar. La asignación se hace solo con la aceptación de la persona.

### A3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph Application.Read.All, Directory.Read.All | Lectura de aplicaciones, owners y asignaciones | Inventario |
| Graph AuditLog.Read.All | Registros de auditoría e inicios de sesión | Buscar candidatos |
| Graph Application.ReadWrite.All | Solo en la identidad de asignación | Añadir owner |
| Licencias | Free; P1 para conservar registros | Historia de creación y uso |

### A3.9 Riesgos

- **Asignar a la persona equivocada**. Mitigación: siempre con su aceptación.
- **Owner como vía de escalada**: un owner puede añadir credenciales a la aplicación. Mitigación: no asignar owners a aplicaciones con permisos de nivel 0 sin revisión de seguridad (iniciativa D4).
- **Registros insuficientes**. Mitigación: enviar los registros a Log Analytics desde el primer día.

### A3.10 Valor

- Cada aplicación con una persona responsable.
- Los avisos del resto de iniciativas llegan a alguien.
- Base para retirar las aplicaciones que nadie reclama.

## A4. Iniciativa: Asignación obligatoria de usuarios en enterprise apps (n.º 4 del catálogo)

Localiza las enterprise apps propias o de terceros en las que cualquier usuario del tenant puede iniciar sesión, porque no exigen asignación, y las cierra para que solo entren las personas o grupos autorizados.

### A4.1 Qué hace y para qué sirve

Cada enterprise app tiene la opción «¿Se requiere asignación?». Si está desactivada, cualquier usuario del tenant, incluidos muchos invitados, puede iniciar sesión en ella y obtener un token, aunque nadie le haya dado acceso. Es el valor predeterminado en muchas integraciones de SSO y casi nadie lo revisa. Esta iniciativa lista cada semana las apps de terceros y de la organización que no exigen asignación, muestra quién las usa de verdad, propone al owner el grupo que debería tener acceso y, con su visto bueno, activa la asignación obligatoria. Sirve para aplicar el mínimo privilegio a las aplicaciones con un cambio sencillo y reversible.

### A4.2 Cómo se podría agentizar

El agente revisa para cada app quién ha iniciado sesión en los últimos 90 días y propone el grupo existente que mejor cubre a esos usuarios (por ejemplo, el grupo del departamento que la usa). Redacta al owner la propuesta en lenguaje claro y, tras su aprobación, ejecuta el cambio. Las apps que deben quedar abiertas a todo el tenant se documentan como excepción con su motivo.

### A4.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base (sección Plataforma base) y conceder a la identidad administrada `Application.Read.All` y `AuditLog.Read.All`.
2. Acordar con seguridad la lista de apps que pueden quedar abiertas a todo el tenant (por ejemplo, el portal del empleado) y guardarla en la tabla `ExcepcionesAsignacion`.

**Fase 2. Inventario**

1. Crear el runbook `Get-AppsSinAsignacion` y conectar con `Connect-MgGraph -Identity`.
2. Leer las enterprise apps: `Get-MgServicePrincipal -All -Filter "servicePrincipalType eq 'Application'" -Property id,appId,displayName,appRoleAssignmentRequired,appOwnerOrganizationId,accountEnabled,tags`.
3. Quedarse con las que tienen `appRoleAssignmentRequired` en falso, están habilitadas y no son de Microsoft (`appOwnerOrganizationId` distinto de `f8cdef31-a31e-4b4a-93e4-5f571e91255a`).
4. Quitar las que figuran en la tabla de excepciones.

**Fase 3. Uso real**

1. Para cada app, contar usuarios distintos con inicio de sesión en 90 días: en Log Analytics, `SigninLogs | where AppId == '{appId}' | summarize dcount(UserPrincipalName)`; sin Log Analytics, `Get-MgAuditLogSignIn -Filter "appId eq '{appId}'"` (30 días de retención).
2. Leer los owners (`Get-MgServicePrincipalOwner`) y las asignaciones que ya existan (`Get-MgServicePrincipalAppRoleAssignedTo`).
3. Clasificar: sin uso (candidata a deshabilitar), uso por pocos usuarios (asignar esos usuarios o su grupo) y uso general (valorar excepción).

**Fase 4. Propuesta y cambio**

1. Enviar a cada owner la lista de usuarios reales y el grupo propuesto.
2. Al aprobar, asignar el grupo con el rol predeterminado: `New-MgServicePrincipalAppRoleAssignedTo -ServicePrincipalId {spId} -PrincipalId {grupoId} -ResourceId {spId} -AppRoleId ([Guid]::Empty)` (o el rol de la app si define roles).
3. Activar la asignación obligatoria: `Update-MgServicePrincipal -ServicePrincipalId {spId} -AppRoleAssignmentRequired:$true`.
4. Vigilar durante una semana los errores AADSTS50105 (usuario no asignado) en los inicios de sesión y añadir a quien falte.

**Fase 5. Operación**

1. Programar el inventario cada lunes y enviar el informe con la tendencia.
2. Comprobar en cada nueva app de la galería que se crea con la asignación obligatoria activada.

**Fase 6. Capa de agente (opcional)**

1. El agente propone el grupo que mejor cubre a los usuarios reales y redacta la propuesta al owner.
2. El cambio se ejecuta solo con la aprobación del owner.

### A4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: `Application.Read.All` y `AuditLog.Read.All` para el inventario; `AppRoleAssignment.ReadWrite.All` y `Application.ReadWrite.OwnedBy` o el rol Cloud Application Administrator para el cambio, en una identidad separada.
- `Mail.Send` acotado para los avisos.
- Licencia: Entra ID Free para asignar usuarios; P1 para asignar grupos a las apps.

### A4.5 Problema

Muchas enterprise apps admiten a cualquier usuario del tenant porque nadie activó la asignación obligatoria. Un invitado o un empleado sin relación con la app puede iniciar sesión y, según la app, ver datos que no le corresponden.

### A4.6 Solución propuesta

1. Listar cada semana las apps sin asignación obligatoria.
2. Medir quién las usa de verdad.
3. Proponer al owner el grupo con acceso y activar la asignación.
4. Documentar las excepciones con su motivo.

### A4.7 Automatización frente a agentización

El inventario y el cambio son automatización (nivel 1 y nivel 3, con aprobación del owner). La propuesta del grupo adecuado es agentizable, porque exige comparar usuarios reales con los grupos existentes.

### A4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph `Application.Read.All` | Lectura de enterprise apps | Inventario |
| Graph `AuditLog.Read.All` | Inicios de sesión | Uso real |
| Graph `AppRoleAssignment.ReadWrite.All` | Identidad separada y con aprobación | Asignar y activar |
| Licencias | Free; P1 para asignar grupos | Asignación |

### A4.9 Riesgos

- **Dejar sin acceso a usuarios legítimos**. Mitigación: asignar primero a todos los usuarios reales y vigilar el error AADSTS50105 durante una semana.
- **Permiso de asignación amplio**. Mitigación: identidad separada, uso solo con aprobación y alertas.
- **Apps que deben ser de todos**. Mitigación: tabla de excepciones revisada cada año.

### A4.10 Valor

- Mínimo privilegio en las aplicaciones con un cambio sencillo y reversible.
- Menos superficie para invitados y cuentas comprometidas.
- Inventario de quién usa cada aplicación.

## A6. Iniciativa: Sustitución de secretos por federación de identidades (n.º 6 del catálogo)

Identifica las aplicaciones que usan secretos o certificados desde Azure, GitHub u otros entornos que admiten federación, y planifica su paso a identidades administradas o credenciales federadas para que dejen de existir secretos que caducan o se filtran.

### A6.1 Qué hace y para qué sirve

La mejor forma de no tener que renovar un secreto es no tenerlo. Muchas aplicaciones que usan un secreto de cliente se ejecutan en sitios que pueden autenticarse sin él: recursos de Azure (que admiten identidades administradas), pipelines de GitHub Actions o Azure DevOps, Kubernetes y otras nubes (que admiten credenciales de identidad federada). Esta iniciativa detecta esas aplicaciones a partir de sus inicios de sesión, propone la alternativa sin secreto para cada una, acompaña la migración y, al final, restringe la creación de nuevos secretos con directivas de gestión de aplicaciones. Sirve para reducir de raíz el trabajo de la iniciativa A1 y el riesgo de secretos filtrados en repositorios.

### A6.2 Cómo se podría agentizar

El agente analiza dónde y cómo se usa cada aplicación (IP de origen, tipo de credencial, recurso al que accede) y propone el método sin secreto adecuado, con los pasos concretos para el equipo propietario. También responde las dudas de los equipos durante la migración. Restringir la creación de secretos es una decisión que aprueba una persona.

### A6.3 Pasos para hacerlo realidad

**Fase 1. Datos y permisos**

1. Confirmar que ServicePrincipalSignInLogs llega a Log Analytics (sección Plataforma base).
2. Conceder a la identidad administrada Application.Read.All y AuditLog.Read.All.

**Fase 2. Detección de candidatas**

1. Consulta KQL: `AADServicePrincipalSignInLogs | summarize Inicios = count(), IPs = make_set(IPAddress, 20) by AppId, ServicePrincipalName, ClientCredentialType`.
2. Quedarse con `ClientCredentialType` igual a `clientSecret` o `clientAssertion` con certificado.
3. Clasificar el origen: IP de Azure (descargar los rangos de etiquetas de servicio de Azure), rangos de GitHub Actions (API `meta` de GitHub) o IP corporativas.
4. Cruzar con `Get-MgApplication -Property passwordCredentials,keyCredentials` para saber cuántos secretos tiene cada aplicación.

**Fase 3. Propuesta por aplicación**

1. Si se ejecuta en un recurso de Azure (App Service, Functions, máquina virtual, Logic App): proponer identidad administrada y la concesión de los mismos permisos de Graph o RBAC.
2. Si se ejecuta en GitHub Actions o Azure DevOps: proponer credencial federada con `New-MgApplicationFederatedIdentityCredential` (emisor, sujeto con repositorio y rama o entorno, audiencia `api://AzureADTokenExchange`).
3. Si se ejecuta en Kubernetes: proponer Microsoft Entra Workload ID con credencial federada.
4. Si se ejecuta en un servidor propio sin federación: proponer pasar de secreto a certificado guardado en Key Vault.
5. Enviar la propuesta al owner con los pasos y una fecha objetivo.

**Fase 4. Migración y limpieza**

1. El equipo propietario despliega el nuevo método; el runbook comprueba en los inicios de sesión que el tipo de credencial ha cambiado.
2. Tras 14 días sin uso del secreto, proponer su eliminación con `Remove-MgApplicationPassword`, con aprobación del owner.

**Fase 5. Prevención**

1. Con Workload ID Premium, configurar la directiva de gestión de aplicaciones predeterminada del tenant (`Update-MgPolicyDefaultAppManagementPolicy`) para bloquear secretos nuevos o limitar su vida máxima en aplicaciones creadas a partir de una fecha.
2. Sin esa licencia, documentar el estándar y vigilar los secretos nuevos con el inventario diario de la iniciativa A1.

**Fase 6. Capa de agente**

1. El agente propone el método adecuado para cada aplicación y responde dudas de los equipos.
2. La eliminación de secretos y las directivas las aprueba una persona.

### A6.4 Qué se necesita

- Log Analytics con ServicePrincipalSignInLogs.
- Graph: Application.Read.All, AuditLog.Read.All; Application.ReadWrite.All para quitar secretos y crear credenciales federadas.
- Licencia: Free para identidades administradas y credenciales federadas; Microsoft Entra Workload ID Premium para las directivas de gestión de aplicaciones que restringen secretos.

### A6.5 Problema

Cada secreto es trabajo (renovarlo) y riesgo (filtrarlo). Muchos secretos existen solo porque nadie sabía que la aplicación podía autenticarse sin ellos, y aparecen en archivos de configuración, variables de pipelines y, con mala suerte, en repositorios públicos.

### A6.6 Solución propuesta

1. Detectar las aplicaciones con secretos que se usan desde entornos con federación.
2. Proponer el método sin secreto adecuado para cada una.
3. Comprobar la migración en los registros y retirar el secreto.
4. Restringir la creación de secretos nuevos.

### A6.7 Automatización frente a agentización

La detección y la comprobación son automatización (nivel 1). La propuesta por aplicación es agentizable (nivel 3), porque cada caso exige entender cómo se ejecuta. Retirar secretos y aplicar directivas son decisiones humanas.

### A6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph Application.Read.All, AuditLog.Read.All | Lectura de aplicaciones e inicios de sesión | Detección |
| Graph Application.ReadWrite.All | Identidad separada y con aprobación | Quitar secretos |
| Licencias | Free; Workload ID Premium para directivas de gestión de aplicaciones | Prevención |

### A6.9 Riesgos

- **Retirar un secreto que aún se usa**: corta la aplicación. Mitigación: 14 días sin uso comprobado y aprobación del owner.
- **Sujeto federado demasiado amplio**: por ejemplo, cualquier rama del repositorio. Mitigación: sujeto limitado a rama o entorno protegido.
- **Resistencia de los equipos**. Mitigación: guía paso a paso y apoyo del agente.

### A6.10 Valor

- Menos secretos que renovar y vigilar.
- Menor riesgo de credenciales filtradas.
- Menos trabajo en las iniciativas A1 y A5.


---

[Volver al inicio](../README.md)

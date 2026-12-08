# A. Aplicaciones e identidades de carga de trabajo

Las aplicaciones registradas en Entra ID son identidades que no duermen ni cambian de puesto, pero acumulan credenciales, permisos y configuraciones que nadie revisa. Esta categoría agrupa cinco iniciativas que mantienen bajo control ese parque de aplicaciones.

## A1. Iniciativa: Caducidad de secretos y certificados (n.º 1 del catálogo)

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

## A2. Iniciativa: Permisos excesivos y apps sin uso (n.º 5 del catálogo)

Un informe mensual identifica las aplicaciones con permisos de Graph peligrosos, los consentimientos amplios concedidos por usuarios y las apps que nadie usa desde hace 90 días, y pide a cada owner que justifique o retire.

### A2.1 Qué hace y para qué sirve

Cada mes se recorren todas las aplicaciones del tenant con sus permisos de Graph, tanto los de aplicación como los delegados que hayan concedido los usuarios, y se cruzan con su última actividad. Se clasifican en cuatro grupos: con permisos de alto riesgo y en uso, con permisos de alto riesgo y sin uso, sin uso en general, y sin owner. Cada owner recibe su lista y debe justificar o retirar; las apps sin uso ni justificación se deshabilitan, sin borrarlas, para poder volver atrás. Sirve para cerrar una de las vías de ataque más explotadas en Microsoft 365: aplicaciones olvidadas con permisos como leer todo el correo o escribir en el directorio.

### A2.2 Cómo se podría agentizar

El agente traduce los permisos técnicos a riesgos que el owner entiende. En lugar de «la app tiene Mail.ReadWrite», explica «esta aplicación puede leer, modificar y borrar el correo de cualquier persona de la empresa sin que nadie inicie sesión». Después propone una alternativa más acotada, como Sites.Selected en lugar de acceso a todos los sitios de SharePoint, o RBAC for Applications para limitar el correo a un buzón. También puede investigar una app de terceros desconocida: quién es el editor, cuándo se concedió el consentimiento y quién lo hizo, y si su uso encaja con lo que dice hacer.

### A2.3 Pasos para hacerlo realidad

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

### A2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph lectura: Application.Read.All, DelegatedPermissionGrant.Read.All, AuditLog.Read.All.
- Graph escritura (solo runbook de retirada): Application.ReadWrite.All y AppRoleAssignment.ReadWrite.All, con aprobación previa.
- Storage Account (blob para informes, Table para justificaciones).
- Mail.Send limitado a un buzón compartido con RBAC for Applications de Exchange Online (New-ManagementScope + New-ManagementRoleAssignment -Role "Application Mail.Send").
- Licencia: P1 (informes de actividad de service principals). Opcional: app governance de Defender for Cloud Apps.

### A2.5 Problema

Con los años, el tenant acumula cientos de aplicaciones: integraciones de proyectos cerrados, pruebas de concepto y apps de terceros a las que un usuario dio consentimiento. Algunas tienen permisos como `Directory.ReadWrite.All` o `Mail.ReadWrite` sobre toda la organización. Nadie revisa si siguen haciendo falta, y una app olvidada con permisos amplios es una vía de ataque muy apreciada.

### A2.6 Solución propuesta

1. Mantener una lista de permisos de alto riesgo (escritura en directorio, correo, archivos, roles).
2. Cada mes, el runbook recorre los service principals y sus permisos de aplicación y delegados.
3. Cruza esos datos con la última actividad de inicio de sesión de cada service principal.
4. Clasifica: alto riesgo en uso, alto riesgo sin uso, sin uso y sin owner.
5. Envía a cada owner su lista con dos opciones: justificar o retirar. Las apps sin owner van al equipo de identidad.
6. Las apps sin uso ni justificación se deshabilitan (no se borran) tras un plazo, de modo que la marcha atrás es inmediata.

### A2.7 Automatización frente a agentización

Inventariar y clasificar es automatización (nivel 1). El agente aporta en el nivel 3: lee la descripción de cada permiso, explica al owner en lenguaje llano qué podría hacer un atacante con él y sugiere un permiso más acotado (por ejemplo, `Sites.Selected` en lugar de `Sites.ReadWrite.All`). Microsoft ha anunciado agentes de Entra para priorizar apps de riesgo y contactar con sus owners, que conviene evaluar.

### A2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Application.Read.All` (aplicación) | Apps, service principals, permisos de aplicación y owners | Inventario |
| `DelegatedPermissionGrant.Read.All` (aplicación) | Consentimientos delegados concedidos | Detectar consentimientos amplios |
| `AuditLog.Read.All` (aplicación) | Actividad de inicio de sesión de service principals | Detectar apps sin uso |
| `Application.ReadWrite.OwnedBy` o rol acotado | Solo en la identidad que deshabilita, separada | Deshabilitar apps aprobadas para retirada |
| Licencia de Entra ID | P1 para la actividad de inicio de sesión | Sin ella solo hay inventario de permisos |

### A2.9 Riesgos

- **Deshabilitar una app crítica poco usada**, como un proceso de cierre anual. Mitigación: deshabilitar en lugar de borrar y avisar con antelación.
- **Lista de alto riesgo incompleta**. Mitigación: revisarla cada trimestre con el equipo de seguridad.
- **Consentimiento de usuarios abierto**: el problema se regenera. Mitigación: restringir el consentimiento de usuario y activar el flujo de aprobación de administrador.

### A2.10 Valor

- Reducción de una de las vías de ataque más explotadas en tenants de Microsoft 365.
- Inventario de permisos listo para auditorías.
- Complementa la iniciativa 1: menos apps significa menos credenciales que vigilar.

## A3. Iniciativa: Solicitudes de consentimiento de administrador (n.º 11 del catálogo)

Un proceso diario reúne las solicitudes de consentimiento de administrador pendientes, investiga cada aplicación y envía a los revisores una recomendación razonada, con recordatorios para las que se eternizan.

### A3.1 Qué hace y para qué sirve

Cuando un usuario intenta usar una aplicación que pide permisos que él no puede conceder, Entra genera una solicitud de consentimiento de administrador. Hoy esas solicitudes se acumulan en el portal hasta que alguien las mira. La iniciativa revisa cada día las solicitudes pendientes, reúne la información de cada aplicación (editor, si está verificado, permisos solicitados, cuántos usuarios la piden) y envía a los revisores un resumen con una recomendación. Las que llevan más de unos días sin respuesta se recuerdan, y las que caducan se notifican al usuario. Sirve para que los usuarios no esperen semanas por una herramienta legítima y, a la vez, para que nadie apruebe a ciegas una aplicación con permisos peligrosos.

### A3.2 Cómo se podría agentizar

El agente hace el trabajo del revisor concienzudo. Investiga al editor (sitio web, verificación de Microsoft, antigüedad del registro), traduce cada permiso a lenguaje llano y lo compara con lo que la aplicación dice hacer: si una herramienta de diagramas pide leer todo el correo, lo señala como desproporcionado. Busca si ya existe en el tenant una aplicación aprobada que cubra la misma necesidad y la sugiere como alternativa. Con todo eso redacta una recomendación razonada (aprobar, aprobar con permisos reducidos, rechazar) para que el revisor decida en un minuto. Nunca concede consentimiento por sí mismo.

### A3.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. En el centro de administración de Entra, ir a Enterprise applications, Consent and permissions, User consent settings, y limitar el consentimiento de usuarios a editores verificados y permisos de bajo impacto.
2. En Admin consent settings, activar «Users can request admin consent», elegir los revisores (un grupo del equipo de identidad), activar notificaciones y recordatorios y fijar la caducidad de las solicitudes (por ejemplo, 30 días).
3. Como alternativa por código: `Update-MgPolicyAdminConsentRequestPolicy` con `isEnabled`, `reviewers`, `notifyReviewers`, `remindersEnabled` y `requestDurationInDays`.
4. Completar la plataforma base y conceder a la identidad administrada `ConsentRequest.Read.All` y `Application.Read.All` con `New-MgServicePrincipalAppRoleAssignment`.
5. Crear en Teams el canal de revisión y un flujo de Teams Workflows «Publicar en un canal cuando se reciba una solicitud de webhook»; guardar la URL como variable cifrada de Automation.

**Fase 2. Desarrollo del runbook**

1. Crear el runbook `Get-SolicitudesConsentimiento` y conectar con `Connect-MgGraph -Identity`.
2. Leer las solicitudes pendientes: `Get-MgIdentityGovernanceAppConsentRequest -Filter "userConsentRequests/any(u:u/status eq 'InProgress')" -All`.
3. Para cada solicitud, leer `appId`, `appDisplayName`, `pendingScopes` y las solicitudes de usuario con `Get-MgIdentityGovernanceAppConsentRequestUserConsentRequest` (quién la pide y con qué justificación).
4. Buscar la app en el tenant con `Get-MgServicePrincipal -Filter "appId eq '<appId>'"`; si no existe, leer sus datos públicos con `Invoke-MgGraphRequest` sobre `servicePrincipals(appId='<appId>')`.
5. Anotar `verifiedPublisher`, `publisherName`, `appOwnerOrganizationId` y la URL de la página de inicio.
6. Clasificar cada ámbito pedido según la lista de permisos de alto riesgo.
7. Contar cuántos usuarios distintos han pedido la misma app.
8. Construir una tarjeta adaptativa con: app, editor y si está verificado, permisos pedidos (resaltando los de alto riesgo), número de solicitantes, días de antigüedad y enlace a la solicitud en el portal.
9. Publicarla en el canal con `Invoke-RestMethod -Method Post -Uri $webhook -Body $json -ContentType 'application/json'`.
10. Guardar en una tabla el id de la solicitud y la fecha del aviso para recordar a los 3 días si sigue pendiente.

**Fase 3. Pruebas y producción**

1. Con un usuario de prueba, pedir acceso a una app de terceros que requiera consentimiento de administrador.
2. Ejecutar el runbook y comprobar la tarjeta en Teams.
3. Aprobar o rechazar desde el portal y comprobar que el siguiente ciclo ya no la muestra.
4. Programar el runbook cada hora en horario laboral.

**Fase 4. Capa de agente (opcional)**

1. Pasar a Azure OpenAI los datos de la app y la justificación del usuario, y pedir una recomendación razonada: aprobar, aprobar con permisos reducidos o rechazar.
2. Pedirle que busque en el inventario de apps del tenant alguna ya aprobada que cubra la misma necesidad.
3. Añadir la recomendación a la tarjeta, dejando claro que la decisión es del revisor. El agente nunca concede el consentimiento.

### A3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: ConsentRequest.Read.All, Application.Read.All.
- Configuración inicial: Policy.ReadWrite.ConsentManagement o rol Cloud Application Administrator.
- Teams Workflows o Logic App (Consumption) para las tarjetas.
- Licencia: Entra ID Free.

### A3.5 Problema

Cuando el consentimiento de usuario está restringido, como debe ser, cada aplicación nueva que un usuario quiere usar genera una solicitud para un administrador. Esas solicitudes se acumulan en el portal, el usuario espera días sin noticias y, cuando por fin alguien las mira, tiene que investigar cada aplicación desde cero. La tentación es aprobar deprisa para quitarse la cola de encima, que es justo lo que busca un ataque de consent phishing.

### A3.6 Solución propuesta

1. Activar el flujo de consentimiento de administrador con un grupo de revisores definido, si no lo está ya.
2. Cada día, el runbook lista las solicitudes pendientes con la aplicación, los permisos pedidos y los usuarios solicitantes.
3. Para cada aplicación recoge el editor, si es editor verificado, el dominio de publicación y si ya existe en otros tenants conocidos o en el propio.
4. Clasifica los permisos por riesgo con la misma lista que la iniciativa 5.
5. Envía a los revisores un resumen con una recomendación por solicitud y recuerda las que superan 3 días laborables.
6. Informa al usuario solicitante del estado de su petición.

### A3.7 Automatización frente a agentización

Listar, recordar y notificar es automatización (nivel 2). La evaluación de cada aplicación es un trabajo de criterio que encaja en el nivel 3: el agente investiga al editor, compara los permisos pedidos con la función declarada de la aplicación y busca alternativas ya aprobadas. La decisión de conceder consentimiento queda siempre en manos de un revisor.

### A3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `ConsentRequest.Read.All` (aplicación) | Lectura de solicitudes de consentimiento | Construir la cola |
| `Application.Read.All` (aplicación) | Datos de la aplicación y del editor | Investigar cada solicitud |
| `Mail.Send` acotado | Mismo buzón remitente que la iniciativa 1 | Avisos y recordatorios |
| Licencia de Entra ID | Free | El flujo de consentimiento de administrador está disponible en todas las ediciones |

### A3.9 Riesgos

- **Recomendaciones que se aprueban sin leer**. Mitigación: la recomendación incluye siempre los permisos en bruto y el revisor debe justificar la aprobación.
- **Editor verificado no equivale a seguro**. Mitigación: el criterio pesa los permisos solicitados por encima de la verificación.
- **Cola desbordada al principio** si hay solicitudes antiguas. Mitigación: limpieza inicial y caducidad de solicitudes configurada.

### A3.10 Valor

- Usuarios atendidos en días en lugar de semanas, sin abrir la puerta a aplicaciones peligrosas.
- Defensa directa contra el consent phishing.
- Menos aplicaciones duplicadas en el tenant.

## A4. Iniciativa: Higiene de configuración de app registrations (n.º 12 del catálogo)

Una revisión semanal compara la configuración de cada app registration con una lista de buenas prácticas y envía a cada owner los fallos de su aplicación, ordenados por riesgo y con el cambio exacto que debe hacer.

### A4.1 Qué hace y para qué sirve

Cada semana se revisa la configuración de todas las app registrations contra una lista de buenas prácticas: direcciones de redirección inseguras (http sin cifrar, comodines, dominios que la empresa ya no controla), el flujo implícito activado sin necesidad, aplicaciones multiinquilino que deberían ser de un solo inquilino, secretos en lugar de certificados y secretos con caducidades de varios años. Cada hallazgo se envía al owner con la explicación y el cambio recomendado. Sirve para cerrar fallos de configuración que permiten robar tokens o suplantar aplicaciones, y que hoy solo aparecen en una auditoría o, peor, en un incidente.

### A4.2 Cómo se podría agentizar

El agente explica cada hallazgo en el contexto de esa aplicación concreta, que es lo que el owner necesita para actuar. Por ejemplo, comprueba si el dominio de una dirección de redirección sigue resolviendo a un servicio de la empresa o está libre para que lo registre un tercero, y explica el riesgo de toma de control. Propone el cambio exacto (quitar la URI, desactivar el flujo implícito, sustituir el secreto por un certificado) e incluso redacta los pasos de migración para el equipo de desarrollo. También prioriza: no es lo mismo un fallo en una app con acceso a todo el correo que en una app de pruebas sin permisos.

### A4.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `Application.Read.All`.
2. Redactar la lista de reglas de higiene con el equipo de desarrollo y guardarla como JSON en la Storage Account, con gravedad por regla.
3. Reglas mínimas: redirect URIs con `http://` fuera de `localhost`; redirect URIs con comodín; dominios de redirect que ya no resuelven; flujo implícito activo; app multitenant sin justificación; secretos con vigencia superior a 180 días; app con secretos en lugar de certificados; app sin owner; service principal con `appRoleAssignmentRequired` en false y permisos sensibles.

**Fase 2. Desarrollo del runbook**

1. Crear el runbook `Test-HigieneAppRegistrations` y conectar con `Connect-MgGraph -Identity`.
2. Leer las apps: `Get-MgApplication -All -Property id,appId,displayName,signInAudience,web,spa,publicClient,passwordCredentials,keyCredentials,requiredResourceAccess`.
3. Reunir todas las redirect URIs de `web.redirectUris`, `spa.redirectUris` y `publicClient.redirectUris`.
4. Para cada URI, comprobar el esquema y si contiene comodines.
5. Extraer el dominio de cada URI y comprobar si resuelve con `Resolve-DnsName -Name <dominio> -ErrorAction SilentlyContinue`; los que no resuelven son candidatos a toma de subdominio.
6. Para los dominios que resuelven, comprobar si son de la empresa (lista de dominios propios y de proveedores de nube aprobados).
7. Comprobar `web.implicitGrantSettings.enableAccessTokenIssuance` y `enableIdTokenIssuance`.
8. Comprobar `signInAudience`; marcar `AzureADMultipleOrgs` y `AzureADandPersonalMicrosoftAccount` si la app no está en la lista de multitenant aprobadas.
9. Para cada secreto, calcular la vigencia (`endDateTime - startDateTime`) y marcar las superiores a 180 días.
10. Leer el service principal de cada app y su `appRoleAssignmentRequired`.
11. Obtener owners con `Get-MgApplicationOwner`.
12. Generar un informe por owner con cada hallazgo, su gravedad y la corrección exacta (por ejemplo, «quitar la URI http://app.antigua.empresa.com/callback»).
13. Guardar el informe completo en blob y enviar a cada owner el suyo.

**Fase 3. Prevención**

1. Con licencia de Workload ID Premium, definir la política de gestión de apps del tenant con `Update-MgPolicyDefaultAppManagementPolicy`: vigencia máxima de secretos (por ejemplo, 180 días) o prohibición de secretos en apps nuevas.
2. Probar la política primero en apps nuevas (`restrictForAppsCreatedAfterDateTime`) y extenderla después.
3. Restringir quién puede registrar apps: en Entra, User settings, «Users can register applications» en No, y delegar el rol Application Developer a quien lo necesite.

**Fase 4. Pruebas y producción**

1. Crear una app de prueba con una redirect URI http, otra con comodín y el flujo implícito activo, y comprobar que el informe las detecta.
2. Programar el runbook semanalmente.
3. Seguir la evolución del número de hallazgos por gravedad.

**Fase 5. Capa de agente (opcional)**

1. Pasar cada hallazgo con el contexto de la app (permisos, uso) a Azure OpenAI para que explique el riesgo concreto y los pasos de corrección.
2. Pedirle que priorice según los permisos de la app: un fallo en una app con acceso al correo va antes que uno en una app de pruebas.

### A4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Application.Read.All.
- Storage Account para informes.
- Mail.Send limitado a un buzón compartido con RBAC for Applications de Exchange Online (New-ManagementScope + New-ManagementRoleAssignment -Role "Application Mail.Send").
- Licencia: Free para el informe; Microsoft Entra Workload ID Premium para aplicar las políticas de gestión de apps.

### A4.5 Problema

Las app registrations se crean con prisa y se configuran para que funcionen, no para que sean seguras: direcciones de redirección con http o comodines, el flujo implícito activado por si acaso, aplicaciones multiinquilino que solo usa la empresa, secretos con caducidad de dos años. Algunos de estos fallos permiten robar tokens o suplantar la aplicación, y casi nadie los revisa después de la puesta en marcha.

### A4.6 Solución propuesta

1. Definir la lista de comprobaciones: URI de redirección inseguras, dominios de redirección que ya no controla la empresa, flujo implícito activo, audiencia multiinquilino injustificada, secretos en lugar de certificados, caducidades superiores a 12 meses y apps sin owner.
2. Cada semana, el runbook evalúa todas las app registrations contra esa lista.
3. Para las URI de redirección, comprueba además si el dominio sigue resolviendo a un servicio de la empresa.
4. Pondera cada fallo según los permisos de la aplicación: el mismo fallo es más grave en una app con acceso al correo.
5. Envía a cada owner sus hallazgos con la explicación y el cambio recomendado, y un resumen al equipo de identidad.
6. Mide la evolución semanal del número de fallos para mostrar el progreso.

### A4.7 Automatización frente a agentización

Las comprobaciones son reglas deterministas (nivel 1 y 2). El agente aporta contexto y priorización (nivel 3): explica por qué un fallo concreto es peligroso en esa aplicación, comprueba si un dominio abandonado puede registrarlo un tercero y redacta los pasos de corrección para el equipo de desarrollo, incluida la migración de secreto a certificado.

### A4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Application.Read.All` (aplicación) | Configuración completa de apps y owners | Evaluar la configuración |
| Resolución DNS desde el runbook | Sin permisos especiales | Detectar dominios abandonados |
| `Mail.Send` acotado | Mismo buzón remitente | Avisar a los owners |
| Licencia de Entra ID | Free | Toda la configuración es visible en cualquier edición |

### A4.9 Riesgos

- **Romper una aplicación al corregir** una URI que sí se usaba. Mitigación: la corrección la hace el owner, que conoce la aplicación, nunca el runbook.
- **Falsos positivos** en aplicaciones legítimamente multiinquilino. Mitigación: lista de excepciones justificadas.
- **Owners sin conocimientos técnicos**. Mitigación: instrucciones paso a paso y canal de dudas con el equipo de identidad.

### A4.10 Valor

- Cierre de vulnerabilidades de configuración antes de que las encuentre un atacante o un auditor.
- Un estándar de configuración que se aplica de forma continua, no solo al crear la aplicación.
- Menos secretos de larga duración, lo que refuerza la iniciativa 1.

## A5. Iniciativa: Alerta de credenciales añadidas a apps (n.º 13 del catálogo)

Cada vez que alguien añade un secreto o un certificado a una aplicación o a un service principal, se comprueba si el cambio encaja con el proceso y, si no encaja, se alerta al equipo de identidad en minutos.

### A5.1 Qué hace y para qué sirve

Cada vez que alguien añade un secreto o un certificado a una aplicación o a un service principal, la iniciativa lo detecta en los registros de auditoría y comprueba si el cambio encaja con el proceso: si lo hizo un owner de la app, si había un ticket de renovación, si la app tiene permisos elevados. Los cambios que no encajan generan una alerta inmediata al equipo de identidad. Sirve para detectar una de las técnicas de persistencia favoritas de los atacantes: añadir su propia credencial a una aplicación con permisos amplios para seguir entrando aunque se cambien las contraseñas de los usuarios.

### A5.2 Cómo se podría agentizar

El agente investiga cada alerta antes de que llegue a una persona. Revisa quién hizo el cambio, desde dónde y con qué rol; si esa persona suele gestionar esa app; si hubo inicios de sesión de la aplicación con la credencial nueva y desde qué direcciones; y si coincide con un aviso de caducidad de la iniciativa 1. Con eso clasifica la alerta como renovación legítima, cambio sin proceso o posible compromiso, y en este último caso prepara la contención (retirar la credencial, deshabilitar la app) para que un analista la apruebe.

### A5.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base, incluida la configuración de diagnóstico de Entra que envía AuditLogs a Log Analytics.
2. Crear un grupo de acciones de Azure Monitor (`ag-identidad-seguridad`) con correo al equipo de seguridad y una Logic App como acción.
3. Crear la Logic App (Consumption) `la-credenciales-apps` con identidad administrada de sistema y concederle `Application.Read.All` y `AuditLog.Read.All` con `New-MgServicePrincipalAppRoleAssignment`.

**Fase 2. Consulta de detección**

1. En Log Analytics, escribir la consulta: tabla `AuditLogs`, filtrar `OperationName` que contenga «Certificates and secrets management» o igual a «Add service principal credentials», y `Result` igual a «success».
2. Extraer el actor con `InitiatedBy.user.userPrincipalName` o, si es una app, `InitiatedBy.app.displayName`.
3. Extraer la app afectada con `TargetResources[0].displayName` y su id con `TargetResources[0].id`.
4. Extraer el `keyId` y el tipo de credencial de `TargetResources[0].modifiedProperties`.
5. Probar la consulta sobre los últimos 30 días y revisar a mano los resultados para conocer el volumen normal.

**Fase 3. Regla de alerta**

1. Crear una regla de alerta de consulta programada: frecuencia 5 minutos, ventana 10 minutos, umbral mayor que 0, una alerta por fila.
2. Asociar el grupo de acciones `ag-identidad-seguridad`.
3. Alternativa con Sentinel: crear una regla analítica programada con la misma consulta, mapear entidades (cuenta, aplicación) y asociar un playbook.

**Fase 4. Enriquecimiento en la Logic App**

1. Desencadenador: «When an HTTP request is received» con el esquema común de alertas de Azure Monitor.
2. Acción HTTP con autenticación de identidad administrada a `https://graph.microsoft.com/v1.0/applications/<id>/owners` para saber si el actor es owner.
3. Segunda acción HTTP a `servicePrincipals?$filter=appId eq '<appId>'&$expand=appRoleAssignments` para saber si la app tiene permisos de alto riesgo.
4. Consultar si existe un ticket de renovación abierto para esa app (API de ITSM) o un aviso reciente de la iniciativa A1 en la tabla `AvisosCredenciales`.
5. Condición: si el actor es owner y hay aviso o ticket, registrar como renovación legítima y terminar.
6. Si no, publicar una tarjeta en el canal de seguridad de Teams y abrir incidente con gravedad alta si la app tiene permisos de alto riesgo.

**Fase 5. Pruebas y producción**

1. Añadir un secreto a una app de prueba con una cuenta que no es owner y comprobar que llega la alerta enriquecida.
2. Repetir con un owner que tiene aviso de caducidad y comprobar que se clasifica como legítima.
3. Documentar el procedimiento de respuesta: retirar la credencial con `Remove-MgApplicationPassword` o `Remove-MgApplicationKey`, revisar inicios de sesión de la app y rotar secretos.

**Fase 6. Capa de agente (opcional)**

1. Añadir a la Logic App una llamada a Azure OpenAI (o un playbook con Security Copilot) que reciba los datos enriquecidos y clasifique la alerta: renovación legítima, cambio sin proceso o posible compromiso.
2. Para posible compromiso, preparar las acciones de contención para que un analista las apruebe desde la tarjeta de Teams.

### A5.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Regla de alerta de Azure Monitor y grupo de acciones, o Microsoft Sentinel.
- Logic App con identidad administrada y Graph Application.Read.All.
- Rol Security Administrator para la configuración de diagnóstico.
- Licencia: P1. Opcional: Sentinel y Security Copilot (SCU).

### A5.5 Problema

Añadir una credencial propia a una aplicación que ya tiene permisos amplios es una técnica de persistencia muy usada por los atacantes: les permite seguir entrando aunque se cambien las contraseñas de todos los usuarios. En el registro de auditoría ese cambio aparece como una línea más, mezclada con las renovaciones legítimas, y nadie lo revisa en tiempo real.

### A5.6 Solución propuesta

1. Enviar los registros de auditoría de Entra a Log Analytics mediante la configuración de diagnóstico.
2. Crear una regla que detecte la adición de credenciales a aplicaciones y service principals.
3. Para cada evento, comprobar quién hizo el cambio, si es owner de la aplicación, si hay un ticket o un aviso de caducidad previo (iniciativa 1) y qué permisos tiene la aplicación.
4. Los cambios que encajan con el proceso se registran sin molestar a nadie.
5. Los que no encajan generan una alerta inmediata con todo el contexto, con prioridad alta si la aplicación tiene permisos elevados.
6. Si se usa Microsoft Sentinel, la regla se convierte en una regla analítica con su incidente.

### A5.7 Automatización frente a agentización

La detección es una regla fija (nivel 2). El agente investiga cada alerta antes de que llegue a una persona (nivel 3): revisa desde dónde se hizo el cambio, si la aplicación ha iniciado sesión con la credencial nueva y desde qué direcciones, y clasifica el caso como renovación legítima, cambio sin proceso o posible compromiso. En este último caso prepara la contención (retirar la credencial, deshabilitar la aplicación) para que la apruebe un analista.

### A5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Configuración de diagnóstico de Entra | Envío de registros de auditoría y de inicio de sesión de service principals a Log Analytics | Detección casi en tiempo real |
| `Application.Read.All` (aplicación) | Owners y permisos de la aplicación | Contexto de la alerta |
| `AuditLog.Read.All` (aplicación) | Registros de auditoría e inicios de sesión | Investigación |
| Licencia de Entra ID | P1 para enviar registros de inicio de sesión a Log Analytics | La auditoría básica está en todas las ediciones |
| Azure Monitor o Sentinel | Coste por volumen de datos ingeridos | Reglas de alerta |

### A5.9 Riesgos

- **Ruido por renovaciones legítimas**. Mitigación: correlacionar con la iniciativa 1 y con los owners.
- **Coste de ingesta** si se envían todos los registros. Mitigación: filtrar las categorías necesarias.
- **Contención que rompe un servicio**. Mitigación: la contención siempre requiere aprobación humana.

### A5.10 Valor

- Detección temprana de una técnica de ataque silenciosa y de alto impacto.
- Trazabilidad de quién cambia credenciales y por qué.
- Base técnica (registros en Log Analytics) que reutilizan otras iniciativas.


---

[Volver al inicio](../README.md)

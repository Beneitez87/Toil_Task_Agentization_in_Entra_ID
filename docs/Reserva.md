# Reserva

Estas tres iniciativas se retiraron del catálogo principal para dar paso a otras más sencillas de implantar. Se conservan completas por si la organización decide recuperarlas más adelante; no cuentan en la numeración del catálogo ni en la hoja de ruta.

## R1. Iniciativa: Solicitudes de consentimiento de administrador (en reserva)

Un proceso diario reúne las solicitudes de consentimiento de administrador pendientes, investiga cada aplicación y envía a los revisores una recomendación razonada, con recordatorios para las que se eternizan.

### R1.1 Qué hace y para qué sirve

Cuando un usuario intenta usar una aplicación que pide permisos que él no puede conceder, Entra genera una solicitud de consentimiento de administrador. Hoy esas solicitudes se acumulan en el portal hasta que alguien las mira. La iniciativa revisa cada día las solicitudes pendientes, reúne la información de cada aplicación (editor, si está verificado, permisos solicitados, cuántos usuarios la piden) y envía a los revisores un resumen con una recomendación. Las que llevan más de unos días sin respuesta se recuerdan, y las que caducan se notifican al usuario. Sirve para que los usuarios no esperen semanas por una herramienta legítima y, a la vez, para que nadie apruebe a ciegas una aplicación con permisos peligrosos.

### R1.2 Cómo se podría agentizar

El agente hace el trabajo del revisor concienzudo. Investiga al editor (sitio web, verificación de Microsoft, antigüedad del registro), traduce cada permiso a lenguaje llano y lo compara con lo que la aplicación dice hacer: si una herramienta de diagramas pide leer todo el correo, lo señala como desproporcionado. Busca si ya existe en el tenant una aplicación aprobada que cubra la misma necesidad y la sugiere como alternativa. Con todo eso redacta una recomendación razonada (aprobar, aprobar con permisos reducidos, rechazar) para que el revisor decida en un minuto. Nunca concede consentimiento por sí mismo.

### R1.3 Pasos para hacerlo realidad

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

### R1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: ConsentRequest.Read.All, Application.Read.All.
- Configuración inicial: Policy.ReadWrite.ConsentManagement o rol Cloud Application Administrator.
- Teams Workflows o Logic App (Consumption) para las tarjetas.
- Licencia: Entra ID Free.

### R1.5 Problema

Cuando el consentimiento de usuario está restringido, como debe ser, cada aplicación nueva que un usuario quiere usar genera una solicitud para un administrador. Esas solicitudes se acumulan en el portal, el usuario espera días sin noticias y, cuando por fin alguien las mira, tiene que investigar cada aplicación desde cero. La tentación es aprobar deprisa para quitarse la cola de encima, que es justo lo que busca un ataque de consent phishing.

### R1.6 Solución propuesta

1. Activar el flujo de consentimiento de administrador con un grupo de revisores definido, si no lo está ya.
2. Cada día, el runbook lista las solicitudes pendientes con la aplicación, los permisos pedidos y los usuarios solicitantes.
3. Para cada aplicación recoge el editor, si es editor verificado, el dominio de publicación y si ya existe en otros tenants conocidos o en el propio.
4. Clasifica los permisos por riesgo con la misma lista que la iniciativa 5.
5. Envía a los revisores un resumen con una recomendación por solicitud y recuerda las que superan 3 días laborables.
6. Informa al usuario solicitante del estado de su petición.

### R1.7 Automatización frente a agentización

Listar, recordar y notificar es automatización (nivel 2). La evaluación de cada aplicación es un trabajo de criterio que encaja en el nivel 3: el agente investiga al editor, compara los permisos pedidos con la función declarada de la aplicación y busca alternativas ya aprobadas. La decisión de conceder consentimiento queda siempre en manos de un revisor.

### R1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `ConsentRequest.Read.All` (aplicación) | Lectura de solicitudes de consentimiento | Construir la cola |
| `Application.Read.All` (aplicación) | Datos de la aplicación y del editor | Investigar cada solicitud |
| `Mail.Send` acotado | Mismo buzón remitente que la iniciativa 1 | Avisos y recordatorios |
| Licencia de Entra ID | Free | El flujo de consentimiento de administrador está disponible en todas las ediciones |

### R1.9 Riesgos

- **Recomendaciones que se aprueban sin leer**. Mitigación: la recomendación incluye siempre los permisos en bruto y el revisor debe justificar la aprobación.
- **Editor verificado no equivale a seguro**. Mitigación: el criterio pesa los permisos solicitados por encima de la verificación.
- **Cola desbordada al principio** si hay solicitudes antiguas. Mitigación: limpieza inicial y caducidad de solicitudes configurada.

### R1.10 Valor

- Usuarios atendidos en días en lugar de semanas, sin abrir la puerta a aplicaciones peligrosas.
- Defensa directa contra el consent phishing.
- Menos aplicaciones duplicadas en el tenant.

## R2. Iniciativa: Higiene de configuración de app registrations (en reserva)

Una revisión semanal compara la configuración de cada app registration con una lista de buenas prácticas y envía a cada owner los fallos de su aplicación, ordenados por riesgo y con el cambio exacto que debe hacer.

### R2.1 Qué hace y para qué sirve

Cada semana se revisa la configuración de todas las app registrations contra una lista de buenas prácticas: direcciones de redirección inseguras (http sin cifrar, comodines, dominios que la empresa ya no controla), el flujo implícito activado sin necesidad, aplicaciones multiinquilino que deberían ser de un solo inquilino, secretos en lugar de certificados y secretos con caducidades de varios años. Cada hallazgo se envía al owner con la explicación y el cambio recomendado. Sirve para cerrar fallos de configuración que permiten robar tokens o suplantar aplicaciones, y que hoy solo aparecen en una auditoría o, peor, en un incidente.

### R2.2 Cómo se podría agentizar

El agente explica cada hallazgo en el contexto de esa aplicación concreta, que es lo que el owner necesita para actuar. Por ejemplo, comprueba si el dominio de una dirección de redirección sigue resolviendo a un servicio de la empresa o está libre para que lo registre un tercero, y explica el riesgo de toma de control. Propone el cambio exacto (quitar la URI, desactivar el flujo implícito, sustituir el secreto por un certificado) e incluso redacta los pasos de migración para el equipo de desarrollo. También prioriza: no es lo mismo un fallo en una app con acceso a todo el correo que en una app de pruebas sin permisos.

### R2.3 Pasos para hacerlo realidad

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

### R2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Application.Read.All.
- Storage Account para informes.
- Mail.Send limitado a un buzón compartido con RBAC for Applications de Exchange Online (New-ManagementScope + New-ManagementRoleAssignment -Role "Application Mail.Send").
- Licencia: Free para el informe; Microsoft Entra Workload ID Premium para aplicar las políticas de gestión de apps.

### R2.5 Problema

Las app registrations se crean con prisa y se configuran para que funcionen, no para que sean seguras: direcciones de redirección con http o comodines, el flujo implícito activado por si acaso, aplicaciones multiinquilino que solo usa la empresa, secretos con caducidad de dos años. Algunos de estos fallos permiten robar tokens o suplantar la aplicación, y casi nadie los revisa después de la puesta en marcha.

### R2.6 Solución propuesta

1. Definir la lista de comprobaciones: URI de redirección inseguras, dominios de redirección que ya no controla la empresa, flujo implícito activo, audiencia multiinquilino injustificada, secretos en lugar de certificados, caducidades superiores a 12 meses y apps sin owner.
2. Cada semana, el runbook evalúa todas las app registrations contra esa lista.
3. Para las URI de redirección, comprueba además si el dominio sigue resolviendo a un servicio de la empresa.
4. Pondera cada fallo según los permisos de la aplicación: el mismo fallo es más grave en una app con acceso al correo.
5. Envía a cada owner sus hallazgos con la explicación y el cambio recomendado, y un resumen al equipo de identidad.
6. Mide la evolución semanal del número de fallos para mostrar el progreso.

### R2.7 Automatización frente a agentización

Las comprobaciones son reglas deterministas (nivel 1 y 2). El agente aporta contexto y priorización (nivel 3): explica por qué un fallo concreto es peligroso en esa aplicación, comprueba si un dominio abandonado puede registrarlo un tercero y redacta los pasos de corrección para el equipo de desarrollo, incluida la migración de secreto a certificado.

### R2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Application.Read.All` (aplicación) | Configuración completa de apps y owners | Evaluar la configuración |
| Resolución DNS desde el runbook | Sin permisos especiales | Detectar dominios abandonados |
| `Mail.Send` acotado | Mismo buzón remitente | Avisar a los owners |
| Licencia de Entra ID | Free | Toda la configuración es visible en cualquier edición |

### R2.9 Riesgos

- **Romper una aplicación al corregir** una URI que sí se usaba. Mitigación: la corrección la hace el owner, que conoce la aplicación, nunca el runbook.
- **Falsos positivos** en aplicaciones legítimamente multiinquilino. Mitigación: lista de excepciones justificadas.
- **Owners sin conocimientos técnicos**. Mitigación: instrucciones paso a paso y canal de dudas con el equipo de identidad.

### R2.10 Valor

- Cierre de vulnerabilidades de configuración antes de que las encuentre un atacante o un auditor.
- Un estándar de configuración que se aplica de forma continua, no solo al crear la aplicación.
- Menos secretos de larga duración, lo que refuerza la iniciativa 1.

## R3. Iniciativa: Alerta de credenciales añadidas a apps (en reserva)

Cada vez que alguien añade un secreto o un certificado a una aplicación o a un service principal, se comprueba si el cambio encaja con el proceso y, si no encaja, se alerta al equipo de identidad en minutos.

### R3.1 Qué hace y para qué sirve

Cada vez que alguien añade un secreto o un certificado a una aplicación o a un service principal, la iniciativa lo detecta en los registros de auditoría y comprueba si el cambio encaja con el proceso: si lo hizo un owner de la app, si había un ticket de renovación, si la app tiene permisos elevados. Los cambios que no encajan generan una alerta inmediata al equipo de identidad. Sirve para detectar una de las técnicas de persistencia favoritas de los atacantes: añadir su propia credencial a una aplicación con permisos amplios para seguir entrando aunque se cambien las contraseñas de los usuarios.

### R3.2 Cómo se podría agentizar

El agente investiga cada alerta antes de que llegue a una persona. Revisa quién hizo el cambio, desde dónde y con qué rol; si esa persona suele gestionar esa app; si hubo inicios de sesión de la aplicación con la credencial nueva y desde qué direcciones; y si coincide con un aviso de caducidad de la iniciativa 1. Con eso clasifica la alerta como renovación legítima, cambio sin proceso o posible compromiso, y en este último caso prepara la contención (retirar la credencial, deshabilitar la app) para que un analista la apruebe.

### R3.3 Pasos para hacerlo realidad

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

### R3.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Regla de alerta de Azure Monitor y grupo de acciones, o Microsoft Sentinel.
- Logic App con identidad administrada y Graph Application.Read.All.
- Rol Security Administrator para la configuración de diagnóstico.
- Licencia: P1. Opcional: Sentinel y Security Copilot (SCU).

### R3.5 Problema

Añadir una credencial propia a una aplicación que ya tiene permisos amplios es una técnica de persistencia muy usada por los atacantes: les permite seguir entrando aunque se cambien las contraseñas de todos los usuarios. En el registro de auditoría ese cambio aparece como una línea más, mezclada con las renovaciones legítimas, y nadie lo revisa en tiempo real.

### R3.6 Solución propuesta

1. Enviar los registros de auditoría de Entra a Log Analytics mediante la configuración de diagnóstico.
2. Crear una regla que detecte la adición de credenciales a aplicaciones y service principals.
3. Para cada evento, comprobar quién hizo el cambio, si es owner de la aplicación, si hay un ticket o un aviso de caducidad previo (iniciativa 1) y qué permisos tiene la aplicación.
4. Los cambios que encajan con el proceso se registran sin molestar a nadie.
5. Los que no encajan generan una alerta inmediata con todo el contexto, con prioridad alta si la aplicación tiene permisos elevados.
6. Si se usa Microsoft Sentinel, la regla se convierte en una regla analítica con su incidente.

### R3.7 Automatización frente a agentización

La detección es una regla fija (nivel 2). El agente investiga cada alerta antes de que llegue a una persona (nivel 3): revisa desde dónde se hizo el cambio, si la aplicación ha iniciado sesión con la credencial nueva y desde qué direcciones, y clasifica el caso como renovación legítima, cambio sin proceso o posible compromiso. En este último caso prepara la contención (retirar la credencial, deshabilitar la aplicación) para que la apruebe un analista.

### R3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Configuración de diagnóstico de Entra | Envío de registros de auditoría y de inicio de sesión de service principals a Log Analytics | Detección casi en tiempo real |
| `Application.Read.All` (aplicación) | Owners y permisos de la aplicación | Contexto de la alerta |
| `AuditLog.Read.All` (aplicación) | Registros de auditoría e inicios de sesión | Investigación |
| Licencia de Entra ID | P1 para enviar registros de inicio de sesión a Log Analytics | La auditoría básica está en todas las ediciones |
| Azure Monitor o Sentinel | Coste por volumen de datos ingeridos | Reglas de alerta |

### R3.9 Riesgos

- **Ruido por renovaciones legítimas**. Mitigación: correlacionar con la iniciativa 1 y con los owners.
- **Coste de ingesta** si se envían todos los registros. Mitigación: filtrar las categorías necesarias.
- **Contención que rompe un servicio**. Mitigación: la contención siempre requiere aprobación humana.

### R3.10 Valor

- Detección temprana de una técnica de ataque silenciosa y de alto impacto.
- Trazabilidad de quién cambia credenciales y por qué.
- Base técnica (registros en Log Analytics) que reutilizan otras iniciativas.


---

[Volver al inicio](../README.md)

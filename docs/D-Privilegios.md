# D. Privilegios y roles

Una sola cuenta privilegiada comprometida puede bastar para perder el control del tenant. Estas siete iniciativas mantienen los privilegios al mínimo, vigilan su uso y aseguran que las cuentas que los tienen están bien protegidas.

## D1. Iniciativa: Cuentas de emergencia (n.º 24 del catálogo)

Cualquier inicio de sesión con una cuenta de emergencia, o cualquier cambio en ella, genera una alerta inmediata, y cada mes se comprueba que estas cuentas siguen operativas y correctamente excluidas.

### D1.1 Qué hace y para qué sirve

Las cuentas de emergencia (break-glass) son cuentas de Global Administrator excluidas de casi todas las políticas, pensadas para recuperar el tenant si falla el MFA o el acceso condicional. La iniciativa alerta en minutos de cualquier inicio de sesión con ellas y de cualquier cambio en sus métodos de autenticación o exclusiones, y cada mes comprueba que siguen funcionando, que están excluidas de las políticas que deben y que nadie las ha añadido a grupos. Sirve porque son las cuentas más poderosas y menos vigiladas: si un atacante las usa, cada minuto cuenta, y si dejan de funcionar el día que se necesitan, el tenant queda bloqueado.

### D1.2 Cómo se podría agentizar

Cualquier uso de una cuenta de emergencia debe ser excepcional, así que el agente reconstruye de inmediato lo ocurrido: desde dónde se inició la sesión, qué se hizo después con la cuenta, si coincide con una incidencia abierta o un simulacro programado. Redacta un informe para el responsable de seguridad y, si no encuentra justificación, lo escala como posible compromiso. También prepara el informe mensual de comprobación explicando cualquier desviación.

### D1.3 Pasos para hacerlo realidad

**Fase 1. Preparación de las cuentas**

1. Verificar que existen dos cuentas de emergencia solo de nube, con el dominio `onmicrosoft.com`, sin licencia, sin buzón y sin vínculo con personas.
2. Asignarles Global Administrator de forma permanente activa (no elegible).
3. Registrar en cada una al menos una llave FIDO2 física y guardar las llaves en dos lugares físicos separados, con procedimiento de custodia.
4. Excluirlas de todas las directivas de acceso condicional mediante un grupo `EXC-BreakGlass` asignable a roles y protegido.
5. Documentar el procedimiento de uso: quién puede usarlas, en qué situaciones y a quién avisar.

**Fase 2. Alerta de uso en tiempo real**

1. Completar la plataforma base con la configuración de diagnóstico que envía SignInLogs y AuditLogs a Log Analytics.
2. Crear un grupo de acciones `ag-breakglass` con SMS, llamada de voz y correo a varias personas del equipo de seguridad.
3. Crear una regla de alerta de consulta programada cada 5 minutos: tabla `SigninLogs` (y `AADNonInteractiveUserSignInLogs`), filtro por el `UserId` de las dos cuentas, umbral mayor que 0, gravedad 0.
4. Crear una segunda regla sobre `AuditLogs` con `TargetResources` que contenga cualquiera de las dos cuentas (cambio de contraseña, métodos, roles, exclusiones).
5. Probar las dos alertas con un inicio de sesión controlado y comprobar que llegan SMS y llamada.

**Fase 3. Verificación mensual automatizada**

1. Conceder a la identidad administrada `Policy.Read.All`, `UserAuthenticationMethod.Read.All` y `RoleManagement.Read.Directory`.
2. Crear el runbook `Test-CuentasEmergencia`.
3. Comprobar que cada cuenta existe y está habilitada (`Get-MgUser -UserId <id> -Property accountEnabled`).
4. Comprobar que tiene Global Administrator activo permanente (`Get-MgRoleManagementDirectoryRoleAssignment -Filter "principalId eq '<id>'"`).
5. Recorrer `Get-MgIdentityConditionalAccessPolicy -All` y verificar que el grupo de exclusión figura en `conditions.users.excludeGroups` de todas las directivas habilitadas.
6. Comprobar que tiene métodos FIDO2 con `Get-MgUserAuthenticationFido2Method`.
7. Enviar el resultado al equipo de seguridad y alertar si algo falla.
8. Programarlo el día 1 de cada mes.

**Fase 4. Prueba periódica**

1. Crear un recordatorio trimestral para hacer un inicio de sesión controlado con cada cuenta, verificar que funciona y que la alerta llega.
2. Registrar la prueba en el procedimiento.

**Fase 5. Capa de agente (opcional)**

1. Cuando salta la alerta de uso, una Logic App reúne la información del inicio de sesión (IP, ubicación, aplicación) y las acciones hechas después con esa cuenta, y Azure OpenAI redacta el resumen para el equipo de seguridad.

### D1.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Grupo de acciones de Azure Monitor (SMS y llamada).
- Automation Account con identidad administrada y Graph Policy.Read.All, UserAuthenticationMethod.Read.All y RoleManagement.Read.Directory.
- Llaves FIDO2 físicas guardadas en lugares separados.
- Licencia: P1.

### D1.5 Problema

Las cuentas de emergencia son Global Administrator permanentes y están excluidas del acceso condicional para poder recuperar el tenant si algo falla. Eso las convierte en el objetivo más valioso para un atacante. A la vez, como casi nunca se usan, nadie comprueba si su contraseña o su llave FIDO2 siguen funcionando, si alguien las ha incluido por error en una política o si han dejado de estar excluidas.

### D1.6 Solución propuesta

1. Enviar los registros de inicio de sesión y de auditoría a Log Analytics.
2. Crear reglas que alerten en minutos ante cualquier inicio de sesión de estas cuentas y ante cualquier cambio en sus métodos, grupos o roles, por correo, SMS y Teams.
3. Cada mes, comprobar que siguen teniendo el rol, que están excluidas de las políticas que deben y que no están en grupos inesperados.
4. Cada trimestre, realizar un simulacro de inicio de sesión programado y documentado, que la alerta debe detectar.
5. Registrar cada uso con su justificación.

### D1.7 Automatización frente a agentización

La alerta y las comprobaciones son automatización pura (nivel 2) y deben serlo: no se puede depender de un modelo para avisar del uso de estas cuentas. El agente aporta en la investigación posterior (nivel 3): reconstruye qué se hizo con la cuenta, lo compara con incidencias y simulacros programados y redacta el informe para seguridad.

### D1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Configuración de diagnóstico de Entra | Registros a Log Analytics | Alertas en minutos |
| `AuditLog.Read.All` (aplicación) | Auditoría e inicios de sesión | Investigación |
| `Policy.Read.All` (aplicación) | Exclusiones en acceso condicional | Comprobación mensual |
| `UserAuthenticationMethod.Read.All` y `RoleManagement.Read.Directory` (aplicación) | Métodos y roles de las cuentas | Comprobación mensual |
| Licencia de Entra ID | P1 para enviar inicios de sesión a Log Analytics | Requisito de la exportación |

### D1.9 Riesgos

- **Alerta que no llega** el día que importa. Mitigación: varios canales y simulacro trimestral.
- **Exponer demasiado sobre estas cuentas** en informes. Mitigación: distribución restringida.
- **Cuentas que dejan de funcionar**. Mitigación: el simulacro verifica también que se puede entrar.

### D1.10 Valor

- Detección inmediata del uso de las cuentas más poderosas del tenant.
- Garantía de que la puerta de emergencia funciona cuando se necesita.
- Cumplimiento de una recomendación explícita de Microsoft.

## D2. Iniciativa: Activaciones de PIM (n.º 25 del catálogo)

Una revisión semanal analiza todas las activaciones de roles en PIM, contrasta la justificación con lo que se hizo realmente y propone ajustar los roles elegibles de cada persona al mínimo necesario.

### D2.1 Qué hace y para qué sirve

Cada vez que alguien activa un rol elegible en PIM debe indicar una justificación. La iniciativa revisa cada semana todas las activaciones: quién activó qué rol, cuánto tiempo, con qué justificación y qué hizo después según la auditoría. Señala justificaciones vacías o genéricas («trabajo», «asdf»), activaciones fuera de horario, roles activados sin ninguna acción posterior y personas que activan siempre el rol más amplio cuando bastaría uno menor. Sirve para que PIM no sea un trámite que se rellena sin pensar y para ajustar los roles elegibles a lo que cada persona necesita de verdad.

### D2.2 Cómo se podría agentizar

El agente lee cada justificación y la contrasta con lo que la persona hizo realmente durante la activación: si alguien activó Global Administrator «para resetear una contraseña», propone que en adelante use Helpdesk Administrator. Agrupa los hallazgos por persona y redacta recomendaciones concretas de ajuste de roles, y para las activaciones sospechosas prepara un resumen para seguridad. También puede acompañar al administrador en el momento de activar, sugiriendo el rol mínimo para la tarea que describe.

### D2.3 Pasos para hacerlo realidad

**Fase 1. Configuración de PIM**

1. En Entra, Identity Governance, Privileged Identity Management, Microsoft Entra roles, Settings: para cada rol crítico, exigir justificación, exigir información de ticket, limitar la duración (por ejemplo, 4 horas) y exigir fuerza de autenticación resistente a phishing al activar.
2. Para Global Administrator y Privileged Role Administrator, exigir además aprobación de un grupo de aprobadores.
3. Por código: `Get-MgPolicyRoleManagementPolicyAssignment -Filter "scopeId eq '/' and scopeType eq 'DirectoryRole' and roleDefinitionId eq '<id>'"` para obtener la política del rol y `Update-MgPolicyRoleManagementPolicyRule` para cambiar las reglas `Enablement_EndUser_Assignment` (Justification, Ticketing, MultiFactorAuthentication) y `Expiration_EndUser_Assignment`.
4. Acordar con el equipo de servicio el formato de número de ticket (por ejemplo, `CHG` + 7 dígitos) y obtener acceso de lectura a la API de la herramienta ITSM.

**Fase 2. Detección**

1. Completar la plataforma base con AuditLogs en Log Analytics.
2. Consulta: tabla `AuditLogs`, `Category` igual a `RoleManagement`, `OperationName` igual a «Add member to role completed (PIM activation)»; extraer usuario (`InitiatedBy`), rol (`TargetResources`), hora, justificación (`ResultReason` o `AdditionalDetails`) y número de ticket.
3. Crear una regla de alerta programada cada 15 minutos que llame a una Logic App por cada activación.

**Fase 3. Validación en la Logic App**

1. Comprobar el formato del número de ticket con una expresión regular.
2. Consultar la API de ITSM: el ticket existe, está abierto, está asignado a esa persona o a su equipo y la fecha encaja.
3. Comprobar el horario: activaciones fuera del horario laboral o en festivo.
4. Comprobar la frecuencia: más de N activaciones del mismo rol en una semana sugiere que necesita un rol permanente menor.
5. Si todo encaja, registrar la activación como válida en una tabla; si no, publicar una tarjeta en el canal de seguridad con el motivo.

**Fase 4. Informe y producción**

1. Informe semanal: activaciones por persona y rol, porcentaje con ticket válido y activaciones fuera de horario.
2. Probar activando un rol con un ticket falso y con uno válido.

**Fase 5. Capa de agente (opcional)**

1. Al terminar la activación, leer en AuditLogs lo que hizo la persona durante esa ventana y pasarlo a Azure OpenAI junto con la justificación y el ticket.
2. Pedirle que valore si lo hecho encaja con lo declarado y que redacte el resumen para el responsable.

### D2.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Logic App con identidad administrada y acceso a la API de ITSM.
- Graph: RoleManagement.Read.Directory; RoleManagementPolicy.ReadWrite.Directory para ajustar reglas.
- Licencia: P2 (PIM).

### D2.5 Problema

PIM obliga a activar los roles cuando se necesitan y a justificarlo, pero con el tiempo la justificación se convierte en un trámite («trabajo», «soporte», «.»). Nadie revisa si se activó Global Administrator para algo que se podía hacer con un rol menor, si las activaciones ocurren a horas extrañas o si alguien activa roles sin usarlos. PIM existe, pero no reduce el privilegio tanto como podría.

### D2.6 Solución propuesta

1. Cada semana, el runbook lista las activaciones: persona, rol, duración, justificación y hora.
2. Cruza cada activación con las acciones registradas en la auditoría durante su vigencia.
3. Señala justificaciones vacías o genéricas, activaciones fuera de horario, activaciones sin acciones posteriores y acciones que un rol menor habría permitido.
4. Envía a cada administrador un resumen de sus activaciones y al responsable de seguridad un informe agregado.
5. Cada trimestre, propone ajustes en las elegibilidades: retirar roles que no se usan y sustituir roles amplios por otros más acotados.

### D2.7 Automatización frente a agentización

Recoger y cruzar datos es automatización (nivel 1). Valorar si una justificación tiene sentido y qué rol mínimo habría bastado exige interpretación, y ahí el agente aporta en el nivel 3: lee la justificación, revisa las acciones y redacta recomendaciones concretas. También puede actuar como asistente en el momento de activar, sugiriendo el rol mínimo para la tarea descrita.

### D2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleAssignmentSchedule.Read.Directory` y `RoleEligibilitySchedule.Read.Directory` (aplicación) | Activaciones y elegibilidades | Inventario de activaciones |
| `RoleManagement.Read.Directory` (aplicación) | Definiciones de roles y sus permisos | Saber qué rol menor bastaba |
| `AuditLog.Read.All` (aplicación) | Acciones durante la activación | Contrastar justificación y uso |
| Licencia de Entra ID | P2 o ID Governance | Requisito de PIM |

### D2.9 Riesgos

- **Sensación de vigilancia** entre los administradores. Mitigación: comunicarlo como mejora del modelo de roles, no como control de personas.
- **Acciones difíciles de atribuir** a una activación concreta. Mitigación: tratar las recomendaciones como propuestas, no como faltas.
- **Ajustes que dejan a alguien sin el rol necesario**. Mitigación: acordar cada cambio con la persona afectada.

### D2.10 Valor

- PIM pasa de trámite a herramienta real de mínimo privilegio.
- Evidencia de revisión de uso de privilegios para auditorías.
- Detección de activaciones anómalas que podrían indicar una cuenta comprometida.

## D3. Iniciativa: Roles personalizados y unidades administrativas (n.º 26 del catálogo)

Un inventario mensual revisa los roles personalizados, las unidades administrativas y las asignaciones con ámbito, y señala roles sin uso, permisos sensibles, solapamientos con roles integrados y unidades con miembros incorrectos.

### D3.1 Qué hace y para qué sirve

Los roles personalizados y las unidades administrativas permiten dar permisos acotados (por ejemplo, que el soporte de una delegación solo gestione a sus usuarios). La iniciativa inventaria cada mes los roles personalizados y sus permisos, las unidades administrativas y sus miembros, y las asignaciones con ámbito; detecta roles personalizados sin uso, con permisos que se solapan con un rol integrado o con permisos sensibles, y unidades administrativas que no incluyen a quien deberían. Sirve para que la delegación de administración sea precisa y no se convierta en una fuente silenciosa de privilegios excesivos.

### D3.2 Cómo se podría agentizar

El agente analiza los permisos de cada rol personalizado y los explica en lenguaje llano («este rol permite restablecer contraseñas de cualquier usuario, incluidos administradores»), detecta combinaciones peligrosas y propone sustituirlo por un rol integrado cuando es equivalente. Para las unidades administrativas, compara sus miembros con el criterio que deberían seguir (delegación, país) y propone reglas dinámicas para que se mantengan solas.

### D3.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `RoleManagement.Read.Directory` y `AdministrativeUnit.Read.All`.
2. Crear un repositorio Git (GitHub o Azure DevOps) para guardar las definiciones como código, y un token o identidad con permiso de escritura guardado en Key Vault.
3. Redactar la lista de acciones sensibles a vigilar en roles personalizados (por ejemplo, `microsoft.directory/applications/credentials/update`, `microsoft.directory/servicePrincipals/appRoleAssignedTo/update`, `microsoft.directory/users/password/update`, `microsoft.directory/users/authenticationMethods/*`).

**Fase 2. Roles personalizados**

1. Crear el runbook `Get-InventarioRolesUA` y conectar con `Connect-MgGraph -Identity`.
2. Leer los roles personalizados: `Get-MgRoleManagementDirectoryRoleDefinition -Filter "isBuiltIn eq false" -All`.
3. Para cada uno, listar `rolePermissions.allowedResourceActions` y marcar las acciones sensibles.
4. Leer sus asignaciones: `Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '<id>'" -All` (y las elegibilidades de PIM).
5. Marcar los roles sin asignaciones y los que se asignan con ámbito de todo el directorio teniendo permisos sensibles.

**Fase 3. Unidades administrativas**

1. Leer las unidades: `Get-MgDirectoryAdministrativeUnit -All -Property id,displayName,membershipType,membershipRule,isMemberManagementRestricted`.
2. Para cada una, contar miembros con `Get-MgDirectoryAdministrativeUnitMember -All` y leer los administradores con `Get-MgDirectoryAdministrativeUnitScopedRoleMember`.
3. Marcar unidades vacías, unidades sin administradores, reglas dinámicas que devuelven cero miembros y unidades de gestión restringida sin justificar.

**Fase 4. Definición como código**

1. Exportar cada rol personalizado y cada unidad a un JSON normalizado (ordenando las acciones) con `ConvertTo-Json -Depth 10`.
2. Hacer commit en el repositorio solo si cambia algo; así el historial de Git muestra quién cambió qué y cuándo (cruzar con AuditLogs).
3. Enviar al equipo de identidad el informe y el enlace al diff.
4. Programar el runbook cada día.

**Fase 5. Capa de agente (opcional)**

1. Pasar a Azure OpenAI cada rol personalizado para que lo describa en lenguaje llano, señale las acciones más peligrosas y proponga un rol integrado equivalente si existe.

### D3.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: RoleManagement.Read.Directory, AdministrativeUnit.Read.All.
- Repositorio Git (GitHub o Azure DevOps) para la definición como código, y Key Vault para su credencial.
- Licencia: P1 (roles personalizados y unidades administrativas).

### D3.5 Problema

Los roles personalizados y las unidades administrativas son la herramienta correcta para delegar administración con precisión, por ejemplo, que el soporte de una delegación solo gestione a sus usuarios. Pero se crean para un caso concreto y luego nadie los revisa: roles con permisos añadidos «por si acaso», unidades administrativas cuyos miembros ya no coinciden con la delegación y asignaciones que siguen vigentes cuando la persona cambió de puesto.

### D3.6 Solución propuesta

1. Cada mes, el runbook inventaría los roles personalizados con sus permisos y sus asignaciones.
2. Clasifica los permisos por sensibilidad (restablecer contraseñas, gestionar métodos de autenticación, modificar aplicaciones) y señala los roles que los contienen.
3. Detecta roles personalizados sin asignaciones o equivalentes a un rol integrado.
4. Inventaría las unidades administrativas y compara sus miembros con el criterio que deben seguir.
5. Revisa las asignaciones con ámbito y señala las de personas que ya no están en la unidad que administran.
6. Envía el informe al equipo de identidad con las propuestas de cambio.

### D3.7 Automatización frente a agentización

El inventario y las comparaciones son automatización (nivel 1). El agente aporta en el nivel 3: explica los permisos de cada rol en lenguaje llano, detecta combinaciones peligrosas (por ejemplo, un rol que permite restablecer contraseñas de administradores) y propone reglas dinámicas para que las unidades administrativas se mantengan solas.

### D3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleManagement.Read.Directory` (aplicación) | Roles personalizados, permisos y asignaciones con ámbito | Inventario |
| `AdministrativeUnit.Read.All` (aplicación) | Unidades administrativas y miembros | Comparar con el criterio |
| `User.Read.All` (aplicación) | Atributos de los miembros | Saber a qué unidad deberían pertenecer |
| Licencia de Entra ID | P1 para roles personalizados y unidades administrativas | Requisito de las funciones |

### D3.9 Riesgos

- **Retirar un permiso de un rol personalizado** que un proceso necesita. Mitigación: cambios acordados con quien usa el rol.
- **Unidades administrativas dinámicas mal definidas** que incluyen a administradores. Mitigación: excluir siempre cuentas privilegiadas y unidades de gestión restringida.
- **Inventario sin dueño**. Mitigación: un responsable de la revisión mensual.

### D3.10 Valor

- Delegación de administración precisa y verificable.
- Menos privilegios ocultos en roles personalizados.
- Base para ampliar la delegación a delegaciones o filiales sin perder el control.

## D4. Iniciativa: Service principals con roles o permisos de nivel 0 (n.º 27 del catálogo) 🟢

Detecta las aplicaciones y service principals que, por roles de directorio o por permisos de Graph, pueden hacerse con el control del tenant, y vigila quién puede modificarlas.

### D4.1 Qué hace y para qué sirve

Los atacantes ya no buscan solo administradores globales: buscan aplicaciones con permisos que equivalen a serlo. Un service principal con el permiso RoleManagement.ReadWrite.Directory puede asignarse cualquier rol; uno con AppRoleAssignment.ReadWrite.All puede concederse cualquier permiso; y quien es owner de esa aplicación puede añadirle una credencial y actuar como ella. Esta iniciativa inventaría las identidades de carga de trabajo con roles de directorio privilegiados o con permisos de Graph de nivel 0, identifica sus owners y quién puede añadir credenciales, y avisa de cualquier asignación nueva. Sirve para cerrar los caminos de escalada de privilegios que no pasan por cuentas de usuario.

### D4.2 Cómo se podría agentizar

El agente reconstruye los caminos de escalada: quién puede modificar esta aplicación, qué puede hacer la aplicación y qué podría conseguir un atacante, y los explica en lenguaje claro. Propone cómo cortar cada camino (quitar un owner, reducir un permiso, aislar la aplicación). Los cambios los aprueba seguridad.

### D4.3 Pasos para hacerlo realidad

**Fase 1. Definir el nivel 0**

1. Roles de directorio privilegiados: Global Administrator, Privileged Role Administrator, Privileged Authentication Administrator, Application Administrator, Cloud Application Administrator, Hybrid Identity Administrator, Conditional Access Administrator, Security Administrator y Exchange Administrator.
2. Permisos de Graph de nivel 0: RoleManagement.ReadWrite.Directory, AppRoleAssignment.ReadWrite.All, Application.ReadWrite.All, Directory.ReadWrite.All, Policy.ReadWrite.ConditionalAccess, UserAuthenticationMethod.ReadWrite.All, Group.ReadWrite.All y Domain.ReadWrite.All.

**Fase 2. Inventario**

1. Roles: `Get-MgRoleManagementDirectoryRoleAssignment -All -ExpandProperty principal` y quedarse con los de tipo service principal.
2. Permisos: para cada service principal, `Get-MgServicePrincipalAppRoleAssignment` y comparar el `appRoleId` con los permisos de Graph de nivel 0.
3. Owners de la aplicación y del service principal (`Get-MgApplicationOwner`, `Get-MgServicePrincipalOwner`).
4. Credenciales: número de secretos y certificados y su caducidad.

**Fase 3. Caminos de escalada**

1. Para cada aplicación de nivel 0, listar quién puede añadirle credenciales: sus owners y quien tenga Application Administrator o Cloud Application Administrator.
2. Marcar owners que son cuentas normales (no de administración, iniciativa D6) o que están deshabilitados.
3. Marcar aplicaciones multitenant de terceros con estos permisos.

**Fase 4. Alertas**

1. KQL en AuditLogs: `Add app role assignment to service principal` y `Add member to role` cuando el destino es un service principal, filtrando por los permisos y roles de nivel 0.
2. Alerta también en `Add owner to application` y `Add service principal credentials` sobre aplicaciones de nivel 0.

**Fase 5. Corrección**

1. Quitar owners innecesarios y dejar como owners solo cuentas de administración dedicadas.
2. Reducir permisos: por ejemplo, de Directory.ReadWrite.All a User.ReadWrite.All si basta.
3. Para Graph, usar RBAC de aplicaciones de Exchange o unidades administrativas cuando el producto lo permita.
4. Revisión trimestral de la lista con seguridad.

**Fase 6. Capa de agente**

1. El agente explica cada camino de escalada y propone cómo cortarlo.
2. Las correcciones las aprueba seguridad.

### D4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: RoleManagement.Read.Directory, Application.Read.All, Directory.Read.All.
- Log Analytics con AuditLogs para las alertas.
- Licencia: Free; P1 para exportar registros.

### D4.5 Problema

Las aplicaciones con permisos de nivel 0 son tan peligrosas como un administrador global, pero no tienen MFA, no pasan por PIM y sus owners suelen ser desarrolladores con cuentas normales. Es una vía de escalada habitual en los ataques a tenants.

### D4.6 Solución propuesta

1. Definir qué roles y permisos son de nivel 0.
2. Inventariar las identidades de carga de trabajo que los tienen.
3. Identificar quién puede modificarlas.
4. Alertar de cualquier asignación nueva y corregir los caminos de escalada.

### D4.7 Automatización frente a agentización

El inventario y las alertas son automatización (nivel 1 y 2). El análisis de caminos de escalada es agentizable. Las correcciones son decisiones de seguridad.

### D4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph RoleManagement.Read.Directory | Lectura de roles | Inventario |
| Graph Application.Read.All, Directory.Read.All | Lectura de aplicaciones y permisos | Inventario |
| Log Analytics | AuditLogs | Alertas |
| Licencias | Free; P1 para exportar registros | Registros |

### D4.9 Riesgos

- **Quitar un permiso que una integración crítica necesita**. Mitigación: análisis con el owner y prueba en preproducción.
- **Lista de nivel 0 incompleta**. Mitigación: revisar la lista con cada cambio de Microsoft.
- **Alertas ruidosas**. Mitigación: filtrar solo los roles y permisos de nivel 0.

### D4.10 Valor

- Caminos de escalada visibles y cerrados.
- Alerta inmediata ante permisos de nivel 0 nuevos.
- Menos aplicaciones capaces de tomar el tenant.

## D5. Iniciativa: Roles privilegiados y grupos (n.º 28 del catálogo)

Un informe semanal compara las asignaciones de roles de Entra y los grupos críticos con una línea base aprobada y avisa de cada desviación: admins permanentes fuera de PIM, roles asignados a cuentas sin MFA o inactivas, y grupos sin owner o vacíos.

### D5.1 Qué hace y para qué sirve

Cada semana se leen todas las asignaciones de roles de administración de Entra, tanto las activas como las elegibles en PIM, y se comparan con una línea base aprobada que dice qué roles pueden ser permanentes y cuántas personas puede tener cada uno. Se señalan las desviaciones: administradores permanentes que deberían ser elegibles, roles en cuentas inactivas o sin MFA registrado, y asignaciones nuevas desde la semana anterior. También se revisan los grupos sin owner, vacíos o sin actividad. Sirve para reducir el privilegio permanente, que es la medida más rentable de un modelo Zero Trust, y para tener una revisión de roles continua y documentada en lugar de una revisión anual a mano.

### D5.2 Cómo se podría agentizar

El agente convierte un listado de desviaciones en un plan de acción comprensible. Para cada hallazgo explica por qué es un riesgo («esta persona es Global Administrator permanente y no ha iniciado sesión en 120 días») y propone la corrección concreta: pasar la asignación a elegible en PIM con una duración máxima, sustituir un rol amplio por uno más acotado (por ejemplo, User Administrator en lugar de Global Administrator) o retirar el rol. Prepara la solicitud para que el responsable la apruebe. En grupos, detecta grupos casi idénticos y propone fusionarlos, o identifica el owner probable de un grupo huérfano por la actividad de sus miembros.

### D5.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `RoleManagement.Read.Directory`, `User.Read.All`, `GroupMember.Read.All` y `Application.Read.All`.
2. Definir con seguridad la lista de roles críticos (Global Administrator, Privileged Role Administrator, Privileged Authentication Administrator, Security Administrator, Exchange Administrator, SharePoint Administrator, Application Administrator, Cloud Application Administrator, Conditional Access Administrator, Hybrid Identity Administrator, User Administrator, Authentication Administrator, Intune Administrator).
3. Definir las excepciones legítimas (cuentas de emergencia, cuentas de servicio documentadas) en una tabla.
4. Configurar en PIM la configuración de cada rol crítico: duración máxima de activación, MFA o fuerza de autenticación al activar, justificación obligatoria y aprobación para Global Administrator y Privileged Role Administrator.

**Fase 2. Runbook de inventario**

1. Crear el runbook `Get-InventarioRoles` y conectar con `Connect-MgGraph -Identity`.
2. Leer las definiciones de rol con `Get-MgRoleManagementDirectoryRoleDefinition -All` para traducir ids a nombres.
3. Leer las asignaciones activas: `Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance -All -ExpandProperty principal`; distinguir permanentes (`endDateTime` vacío y `assignmentType` Assigned) de activaciones temporales.
4. Leer las elegibilidades: `Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance -All -ExpandProperty principal`.
5. Para cada principal que sea grupo, expandir los miembros con `Get-MgGroupTransitiveMember`.
6. Para cada usuario, leer `onPremisesSyncEnabled`, `accountEnabled` y `signInActivity`.
7. Hallazgos: permanentes activos en roles críticos fuera de excepciones; cuentas sincronizadas con roles críticos; cuentas deshabilitadas o inactivas con roles; service principals con roles críticos; asignaciones con ámbito de directorio cuando bastaría una unidad administrativa.
8. Guardar la foto en la tabla `FotoRoles` y compararla con la de la semana anterior: altas, bajas y cambios de permanente a elegible o al revés.
9. Enviar el informe al equipo de identidad.

**Fase 3. Corrección (manual con apoyo)**

1. Para cada permanente injustificado, preparar el comando que lo convierte en elegible: `New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest -Action adminAssign` con duración de 1 año y, tras confirmar que funciona, `New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest -Action adminRemove` para retirar la activa.
2. Ejecutarlo con una identidad aparte que tenga `RoleManagement.ReadWrite.Directory`, solo tras aprobación.

**Fase 4. Revisiones y producción**

1. Crear revisiones de acceso de PIM trimestrales para los roles críticos (Identity Governance, Access reviews, ámbito roles de Entra), con los propios usuarios o sus responsables como revisores.
2. Programar el inventario cada lunes.
3. Crear una alerta sobre AuditLogs para cualquier asignación permanente nueva a un rol crítico.

**Fase 5. Capa de agente (opcional)**

1. Pasar a Azure OpenAI las actividades administrativas recientes de cada persona (AuditLogs filtrado por `InitiatedBy`) y sus roles, para que proponga el rol mínimo que necesita (por ejemplo, User Administrator en lugar de Global Administrator).

### D5.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: RoleManagement.Read.Directory, User.Read.All, GroupMember.Read.All; RoleManagement.ReadWrite.Directory solo para la conversión.
- Storage Account (Table) para la línea base.
- Licencia: P2 (PIM).

### D5.5 Problema

Los roles privilegiados tienden a acumularse: alguien recibe Global Administrator "solo para esta migración" y lo conserva dos años. Revisar quién tiene qué rol, si es permanente o elegible y si sigue haciendo falta exige recorrer varias pantallas del portal. Con los grupos ocurre lo mismo: grupos sin owner, vacíos o con nombres que ya no dicen nada, que nadie se atreve a borrar.

### D5.6 Solución propuesta

1. Definir una línea base: qué roles pueden ser permanentes (solo las cuentas de emergencia) y cuántas personas como máximo por rol.
2. Cada semana, el runbook lee las asignaciones activas y elegibles de todos los roles de directorio y las compara con la línea base.
3. Señala las desviaciones: asignaciones permanentes, roles sobre cuentas inactivas o sin método MFA registrado, asignaciones nuevas desde la semana anterior.
4. Revisa los grupos de seguridad y Microsoft 365: sin owner, sin miembros o sin actividad.
5. Envía un resumen al equipo de identidad y, para los grupos, un aviso al owner o al último owner conocido.

### D5.7 Automatización frente a agentización

La recogida de datos y la comparación con la línea base son automatización (nivel 1, informar). El agente sube al nivel 3: explica en lenguaje llano por qué cada desviación es un riesgo, propone convertir la asignación permanente en elegible en PIM con una duración concreta, y prepara la solicitud para que el responsable la apruebe. En grupos, puede proponer fusiones de grupos casi idénticos. Ninguna asignación de rol se cambia sin aprobación humana.

### D5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleManagement.Read.Directory` (aplicación) | Lectura de roles y asignaciones | Saber quién tiene qué rol |
| `RoleEligibilitySchedule.Read.Directory` y `RoleAssignmentSchedule.Read.Directory` (aplicación) | Lectura de asignaciones elegibles y activas de PIM | Distinguir permanente de elegible |
| `UserAuthenticationMethod.Read.All` (aplicación) | Métodos de autenticación registrados | Detectar admins sin MFA |
| `Group.Read.All` y `GroupMember.Read.All` (aplicación) | Grupos, owners y miembros | Higiene de grupos |
| `AuditLog.Read.All` (aplicación) | Actividad de inicio de sesión | Detectar admins inactivos |
| Licencia de Entra ID | P2 (o ID Governance) para PIM y revisiones de acceso | Sin P2 solo hay asignaciones permanentes que informar |

### D5.9 Riesgos

- **Permisos de lectura muy reveladores**: quien comprometa la identidad del runbook ve el mapa completo de privilegios. Mitigación: identidad dedicada, solo lectura y acceso al Automation Account restringido.
- **Ruido inicial**: la primera ejecución puede listar decenas de desviaciones históricas. Mitigación: campaña de saneamiento antes de activar los avisos.
- **Grupos sincronizados**: los grupos que vienen de AD se gestionan en AD. Mitigación: el informe los marca y la acción se dirige a AD.

### D5.10 Valor

- Menos privilegios permanentes, el objetivo más rentable de cualquier modelo Zero Trust.
- Revisión de roles continua y documentada, en lugar de una revisión anual hecha a mano.
- Un directorio más limpio, donde cada grupo tiene dueño y razón de ser.

## D6. Iniciativa: Cuentas de administración dedicadas (n.º 29 del catálogo)

Una revisión semanal comprueba que los roles privilegiados están asignados a cuentas dedicadas a administrar, creadas solo en la nube, sin buzón ni licencias de productividad y protegidas con un método resistente a phishing.

### D6.1 Qué hace y para qué sirve

Las buenas prácticas de Microsoft piden que los roles privilegiados se asignen a cuentas dedicadas a administrar, creadas solo en la nube, sin buzón ni licencias de productividad, y protegidas con MFA resistente a phishing. La iniciativa revisa cada semana a todos los titulares de roles privilegiados y señala los que usan su cuenta diaria, cuentas sincronizadas desde AD (que un atacante del dominio podría tomar), cuentas con buzón o licencias, y cuentas sin passkey o llave FIDO2. Sirve para cortar el camino más habitual de ataque: un correo de phishing a un administrador que usa la misma cuenta para leer el correo y para administrar.

### D6.2 Cómo se podría agentizar

El agente prepara, para cada administrador, un plan de migración personalizado: qué roles pasar a su cuenta dedicada, qué elegibilidades en PIM crear y qué método resistente a phishing registrar, con los pasos explicados. También puede detectar usos indebidos posteriores, como una cuenta dedicada que empieza a leer correo o a navegar desde un equipo no administrado, y avisar. La creación de cuentas y la reasignación de roles quedan en manos de una persona.

### D6.3 Pasos para hacerlo realidad

**Fase 1. Estándar**

1. Definir el estándar de cuenta de administración: solo de nube, prefijo `adm-`, sin licencias de productividad ni buzón, método resistente a phishing (FIDO2 o Windows Hello for Business), acceso solo desde dispositivos de administración y roles solo elegibles en PIM.
2. Crear una directiva de acceso condicional dirigida a los roles de administrador: fuerza de autenticación «Phishing-resistant MFA», dispositivo conforme y frecuencia de inicio de sesión corta.
3. Crear el grupo `ADM-Cuentas` con todas las cuentas de administración para usarlo en directivas.

**Fase 2. Runbook de verificación**

1. Completar la plataforma base y conceder a la identidad administrada `RoleManagement.Read.Directory`, `User.Read.All`, `UserAuthenticationMethod.Read.All`, `AuditLog.Read.All` y `Policy.Read.All`.
2. Crear el runbook `Test-CuentasAdministracion` y obtener todos los principales con roles privilegiados, activos y elegibles (como en D5).
3. Para cada usuario, leer `userPrincipalName`, `onPremisesSyncEnabled`, `assignedLicenses` y `mail`.
4. Regla 1: sincronizado desde AD (una cuenta de AD comprometida daría control de la nube).
5. Regla 2: con licencias de productividad o buzón (cuenta de uso diario con privilegios).
6. Regla 3: sin el prefijo acordado.
7. Regla 4: sin método resistente a phishing, según `Get-MgReportAuthenticationMethodUserRegistrationDetail -Filter "id eq '<id>'"` (`methodsRegistered`).
8. Regla 5: no pertenece a `ADM-Cuentas`.
9. Verificar que la directiva de acceso condicional existe, está habilitada e incluye todos los roles críticos.
10. Para cada persona con la cuenta mal, buscar su cuenta de uso diario (mismo `employeeId` o nombre) para el informe.

**Fase 3. Corrección**

1. Crear la cuenta dedicada con una plantilla (`New-MgUser` con prefijo, sin licencia, en `ADM-Cuentas`).
2. Entregarle un Temporary Access Pass para que registre su llave FIDO2.
3. Hacerla elegible en los mismos roles y retirar los roles de la cuenta diaria tras una semana de convivencia.

**Fase 4. Producción**

1. Programar la verificación cada semana y enviar el informe al responsable de seguridad.
2. Medir el porcentaje de roles privilegiados que cumplen el estándar.

**Fase 5. Capa de agente (opcional)**

1. Un agente guía al administrador durante la migración: le explica los pasos, comprueba que ha registrado la llave y le avisa cuando ya puede activar roles con la cuenta nueva.

### D6.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: RoleManagement.Read.Directory, User.Read.All, UserAuthenticationMethod.Read.All, AuditLog.Read.All, Policy.Read.All.
- Llaves FIDO2 o Windows Hello for Business para los administradores.
- Licencia: P1 (P2 si se usa PIM).

### D6.5 Problema

Es habitual que un administrador tenga sus roles en la misma cuenta con la que lee el correo y navega. Un correo de phishing basta entonces para robar una sesión privilegiada. Además, si la cuenta privilegiada está sincronizada desde AD, un atacante que comprometa el dominio puede tomar también el tenant. Microsoft recomienda separar ambas cosas, pero la separación se degrada con el tiempo y nadie la vigila.

### D6.6 Solución propuesta

1. Definir el estándar: cuenta dedicada, solo cloud, sin buzón ni licencias de productividad, con passkey o llave FIDO2 y roles elegibles en PIM.
2. Cada semana, el runbook lista los titulares de roles privilegiados (activos y elegibles).
3. Para cada uno comprueba: si es una cuenta sincronizada, si tiene buzón o licencias, qué métodos de autenticación tiene y si es también la cuenta diaria de una persona.
4. Envía a cada administrador sus desviaciones y un plan de corrección, y al responsable de seguridad un informe global.
5. Refuerza con una política de acceso condicional que exija MFA resistente a phishing y dispositivo administrado para los roles privilegiados.

### D6.7 Automatización frente a agentización

La comprobación del estándar es automatización (nivel 1 y 2). El agente aporta en el nivel 3: prepara un plan de migración personalizado por administrador y detecta usos indebidos posteriores, como una cuenta dedicada que empieza a usarse para tareas ordinarias. Crear cuentas y mover roles queda en manos de una persona.

### D6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleManagement.Read.Directory` y `RoleEligibilitySchedule.Read.Directory` (aplicación) | Titulares de roles | Inventario |
| `User.Read.All` (aplicación) | Origen de la cuenta y licencias | Detectar cuentas sincronizadas o con licencias |
| `UserAuthenticationMethod.Read.All` (aplicación) | Métodos registrados | Comprobar MFA resistente a phishing |
| Licencia de Entra ID | P1 para la política de acceso condicional; P2 para PIM | Refuerzo y elegibilidad |

### D6.9 Riesgos

- **Resistencia al cambio** de los administradores, que tendrán dos cuentas. Mitigación: explicar el motivo y facilitar el uso con passkeys.
- **Cuentas dedicadas sin licencia** que no pueden usar alguna herramienta. Mitigación: revisar caso a caso qué necesita cada rol.
- **Perder acceso durante la migración**. Mitigación: migrar por fases y con las cuentas de emergencia verificadas.

### D6.10 Valor

- Se corta la vía de ataque más habitual hacia los privilegios del tenant.
- Separación entre el compromiso del dominio de AD y el del tenant.
- Alineación con las recomendaciones de Microsoft para cuentas privilegiadas.

## D7. Iniciativa: Roles privilegiados en Azure (RBAC) (n.º 30 del catálogo)

Inventaría quién tiene roles de Owner, User Access Administrator y Contributor en grupos de administración y suscripciones de Azure, los pasa a PIM y vigila la elevación de acceso de los administradores globales.

### D7.1 Qué hace y para qué sirve

Los privilegios de Azure se gestionan aparte de los roles de Entra, y suelen estar peor controlados: asignaciones permanentes de Owner a personas que ya cambiaron de puesto, a service principals de proyectos acabados o a grupos que nadie revisa. Además, un administrador global puede elevarse a User Access Administrator en toda la jerarquía de Azure con un clic. Esta iniciativa inventaría las asignaciones privilegiadas en todos los ámbitos, propone pasar las de personas a PIM con activación temporal, detecta las elevaciones de acceso y revisa periódicamente los service principals con permisos altos. Sirve para que la nube de Azure, donde vive también la propia plataforma de automatización, no sea el punto débil.

### D7.2 Cómo se podría agentizar

El agente revisa cada asignación privilegiada con el contexto de uso (registro de actividad de Azure: qué operaciones hace realmente esa identidad) y propone el rol mínimo que bastaría, por ejemplo Contributor en un grupo de recursos en lugar de Owner en la suscripción. Los cambios los aprueba el responsable de la suscripción.

### D7.3 Pasos para hacerlo realidad

**Fase 1. Permisos de lectura**

1. Asignar a la identidad administrada el rol Reader en el grupo de administración raíz (requiere que un administrador eleve temporalmente su acceso o tenga Owner en la raíz).
2. Conceder en Graph Directory.Read.All para resolver nombres de usuarios, grupos y service principals.

**Fase 2. Inventario**

1. Consulta de Azure Resource Graph (`Search-AzGraph`) sobre `authorizationresources` con `type == "microsoft.authorization/roleassignments"`, uniendo con las definiciones de rol para quedarse con Owner, User Access Administrator, Contributor, Role Based Access Control Administrator y roles personalizados con `Microsoft.Authorization/*/write`.
2. Resolver cada `principalId` y su tipo (usuario, grupo, service principal) con `Get-MgDirectoryObjectById`.
3. Expandir los grupos a sus miembros.
4. Leer las asignaciones elegibles de PIM para recursos de Azure con `Get-AzRoleEligibilitySchedule -Scope {ambito}`.

**Fase 3. Análisis**

1. Marcar asignaciones permanentes a personas en ámbitos altos (raíz, grupo de administración, suscripción).
2. Marcar service principals con Owner o User Access Administrator.
3. Marcar identidades sin actividad en el registro de actividad de Azure en 90 días (consulta KQL sobre `AzureActivity` por `Caller`).

**Fase 4. Corrección**

1. Para personas: crear la asignación elegible en PIM (`New-AzRoleEligibilityScheduleRequest`) con MFA, justificación y duración máxima de 8 horas, y quitar la permanente (`Remove-AzRoleAssignment`) tras confirmar.
2. Para service principals: proponer el rol mínimo y el ámbito mínimo.
3. Cada cambio con aprobación del responsable de la suscripción.

**Fase 5. Elevación de acceso**

1. Enviar el registro de actividad del directorio de Azure a Log Analytics.
2. Alerta inmediata en la operación `Microsoft.Authorization/elevateAccess/action`.
3. Runbook diario que comprueba si alguien conserva la asignación de User Access Administrator en el ámbito raíz `/` y avisa para retirarla.

**Fase 6. Capa de agente**

1. El agente analiza el uso real de cada identidad privilegiada y propone el rol mínimo.
2. Las correcciones las aprueba el responsable.

### D7.4 Qué se necesita

- Rol Reader en el grupo de administración raíz para la identidad administrada.
- Graph: Directory.Read.All.
- Log Analytics con el registro de actividad de Azure.
- Licencia: P2 para PIM en recursos de Azure.

### D7.5 Problema

Las asignaciones de Owner en Azure se conceden rápido en un proyecto y nunca se retiran. Un service principal con Owner en una suscripción, o un administrador global que se eleva en silencio, puede cambiarlo todo, incluida la plataforma que automatiza la identidad.

### D7.6 Solución propuesta

1. Inventariar las asignaciones privilegiadas en todos los ámbitos.
2. Pasar las de personas a PIM con activación temporal.
3. Reducir el rol y el ámbito de los service principals.
4. Alertar de cada elevación de acceso de un administrador global.

### D7.7 Automatización frente a agentización

El inventario y la alerta son automatización (nivel 1 y 2). La propuesta de rol mínimo es agentizable, porque exige interpretar el uso real. Los cambios los aprueba una persona.

### D7.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Azure Reader en la raíz | Lectura de asignaciones | Inventario |
| Graph Directory.Read.All | Resolver identidades | Inventario |
| Role Based Access Control Administrator | Por suscripción, con aprobación | Corregir |
| Licencias | P2 | PIM para Azure |

### D7.9 Riesgos

- **Quitar un permiso que usa una automatización**. Mitigación: análisis de uso y aprobación del responsable.
- **Bloquearse fuera de una suscripción**. Mitigación: mantener un Owner de emergencia documentado.
- **Inventario incompleto sin acceso a la raíz**. Mitigación: conceder Reader en la raíz desde el principio.

### D7.10 Valor

- Privilegios de Azure temporales y justificados.
- Alerta ante cualquier elevación de acceso.
- Menos service principals con control total.


---

[Volver al inicio](../README.md)

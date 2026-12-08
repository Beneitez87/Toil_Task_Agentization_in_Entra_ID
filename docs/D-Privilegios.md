# D. Privilegios y roles

Una sola cuenta privilegiada comprometida puede bastar para perder el control del tenant. Estas cinco iniciativas mantienen los privilegios al mínimo, vigilan su uso y aseguran que las cuentas que los tienen están bien protegidas.

## D1. Iniciativa: Roles privilegiados y grupos (n.º 3 del catálogo)

Un informe semanal compara las asignaciones de roles de Entra y los grupos críticos con una línea base aprobada y avisa de cada desviación: admins permanentes fuera de PIM, roles asignados a cuentas sin MFA o inactivas, y grupos sin owner o vacíos.

### D1.1 Qué hace y para qué sirve

Cada semana se leen todas las asignaciones de roles de administración de Entra, tanto las activas como las elegibles en PIM, y se comparan con una línea base aprobada que dice qué roles pueden ser permanentes y cuántas personas puede tener cada uno. Se señalan las desviaciones: administradores permanentes que deberían ser elegibles, roles en cuentas inactivas o sin MFA registrado, y asignaciones nuevas desde la semana anterior. También se revisan los grupos sin owner, vacíos o sin actividad. Sirve para reducir el privilegio permanente, que es la medida más rentable de un modelo Zero Trust, y para tener una revisión de roles continua y documentada en lugar de una revisión anual a mano.

### D1.2 Cómo se podría agentizar

El agente convierte un listado de desviaciones en un plan de acción comprensible. Para cada hallazgo explica por qué es un riesgo («esta persona es Global Administrator permanente y no ha iniciado sesión en 120 días») y propone la corrección concreta: pasar la asignación a elegible en PIM con una duración máxima, sustituir un rol amplio por uno más acotado (por ejemplo, User Administrator en lugar de Global Administrator) o retirar el rol. Prepara la solicitud para que el responsable la apruebe. En grupos, detecta grupos casi idénticos y propone fusionarlos, o identifica el owner probable de un grupo huérfano por la actividad de sus miembros.

### D1.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): RoleManagement.Read.Directory, User.Read.All y GroupMember.Read.All.
2. Activas: Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance -All. Elegibles: Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance -All.
3. Detectar asignaciones permanentes activas en roles críticos (Global Administrator, Privileged Role Administrator, etc.), cuentas sincronizadas con roles, service principals con roles y miembros de grupos asignables a roles.
4. Guardar la foto en Table y comparar cada semana: altas, bajas y cambios de tipo.
5. Convertir permanentes en elegibles con New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest, con aprobación del equipo.
6. Complementar con revisiones de acceso de PIM trimestrales.

### D1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: RoleManagement.Read.Directory, User.Read.All, GroupMember.Read.All; RoleManagement.ReadWrite.Directory solo para la conversión.
- Storage Account (Table) para la línea base.
- Licencia: P2 (PIM).

### D1.5 Problema

Los roles privilegiados tienden a acumularse: alguien recibe Global Administrator "solo para esta migración" y lo conserva dos años. Revisar quién tiene qué rol, si es permanente o elegible y si sigue haciendo falta exige recorrer varias pantallas del portal. Con los grupos ocurre lo mismo: grupos sin owner, vacíos o con nombres que ya no dicen nada, que nadie se atreve a borrar.

### D1.6 Solución propuesta

1. Definir una línea base: qué roles pueden ser permanentes (solo las cuentas de emergencia) y cuántas personas como máximo por rol.
2. Cada semana, el runbook lee las asignaciones activas y elegibles de todos los roles de directorio y las compara con la línea base.
3. Señala las desviaciones: asignaciones permanentes, roles sobre cuentas inactivas o sin método MFA registrado, asignaciones nuevas desde la semana anterior.
4. Revisa los grupos de seguridad y Microsoft 365: sin owner, sin miembros o sin actividad.
5. Envía un resumen al equipo de identidad y, para los grupos, un aviso al owner o al último owner conocido.

### D1.7 Automatización frente a agentización

La recogida de datos y la comparación con la línea base son automatización (nivel 1, informar). El agente sube al nivel 3: explica en lenguaje llano por qué cada desviación es un riesgo, propone convertir la asignación permanente en elegible en PIM con una duración concreta, y prepara la solicitud para que el responsable la apruebe. En grupos, puede proponer fusiones de grupos casi idénticos. Ninguna asignación de rol se cambia sin aprobación humana.

### D1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleManagement.Read.Directory` (aplicación) | Lectura de roles y asignaciones | Saber quién tiene qué rol |
| `RoleEligibilitySchedule.Read.Directory` y `RoleAssignmentSchedule.Read.Directory` (aplicación) | Lectura de asignaciones elegibles y activas de PIM | Distinguir permanente de elegible |
| `UserAuthenticationMethod.Read.All` (aplicación) | Métodos de autenticación registrados | Detectar admins sin MFA |
| `Group.Read.All` y `GroupMember.Read.All` (aplicación) | Grupos, owners y miembros | Higiene de grupos |
| `AuditLog.Read.All` (aplicación) | Actividad de inicio de sesión | Detectar admins inactivos |
| Licencia de Entra ID | P2 (o ID Governance) para PIM y revisiones de acceso | Sin P2 solo hay asignaciones permanentes que informar |

### D1.9 Riesgos

- **Permisos de lectura muy reveladores**: quien comprometa la identidad del runbook ve el mapa completo de privilegios. Mitigación: identidad dedicada, solo lectura y acceso al Automation Account restringido.
- **Ruido inicial**: la primera ejecución puede listar decenas de desviaciones históricas. Mitigación: campaña de saneamiento antes de activar los avisos.
- **Grupos sincronizados**: los grupos que vienen de AD se gestionan en AD. Mitigación: el informe los marca y la acción se dirige a AD.

### D1.10 Valor

- Menos privilegios permanentes, el objetivo más rentable de cualquier modelo Zero Trust.
- Revisión de roles continua y documentada, en lugar de una revisión anual hecha a mano.
- Un directorio más limpio, donde cada grupo tiene dueño y razón de ser.

## D2. Iniciativa: Cuentas de emergencia (n.º 22 del catálogo)

Cualquier inicio de sesión con una cuenta de emergencia, o cualquier cambio en ella, genera una alerta inmediata, y cada mes se comprueba que estas cuentas siguen operativas y correctamente excluidas.

### D2.1 Qué hace y para qué sirve

Las cuentas de emergencia (break-glass) son cuentas de Global Administrator excluidas de casi todas las políticas, pensadas para recuperar el tenant si falla el MFA o el acceso condicional. La iniciativa alerta en minutos de cualquier inicio de sesión con ellas y de cualquier cambio en sus métodos de autenticación o exclusiones, y cada mes comprueba que siguen funcionando, que están excluidas de las políticas que deben y que nadie las ha añadido a grupos. Sirve porque son las cuentas más poderosas y menos vigiladas: si un atacante las usa, cada minuto cuenta, y si dejan de funcionar el día que se necesitan, el tenant queda bloqueado.

### D2.2 Cómo se podría agentizar

Cualquier uso de una cuenta de emergencia debe ser excepcional, así que el agente reconstruye de inmediato lo ocurrido: desde dónde se inició la sesión, qué se hizo después con la cuenta, si coincide con una incidencia abierta o un simulacro programado. Redacta un informe para el responsable de seguridad y, si no encuentra justificación, lo escala como posible compromiso. También prepara el informe mensual de comprobación explicando cualquier desviación.

### D2.3 Pasos para hacerlo realidad

1. Enviar SignInLogs y AuditLogs a Log Analytics.
2. Regla de alerta de Azure Monitor (cada 5 minutos) sobre SigninLogs filtrando por el UPN de las cuentas de emergencia; grupo de acciones con SMS, llamada y correo.
3. Segunda alerta sobre AuditLogs para cualquier cambio en esas cuentas (contraseña, métodos, roles).
4. Runbook mensual (Automation Account (PowerShell 7.4) con identidad administrada de sistema): comprobar que existen y están habilitadas, que tienen Global Administrator permanente, que están excluidas de todas las directivas de acceso condicional (Get-MgIdentityConditionalAccessPolicy, conditions.users.excludeUsers o excludeGroups) y que tienen FIDO2 (Get-MgUserAuthenticationFido2Method).
5. Recordatorio trimestral para la prueba de inicio de sesión controlada.

### D2.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Grupo de acciones de Azure Monitor (SMS y llamada).
- Automation Account (PowerShell 7.4) con identidad administrada de sistema con Graph Policy.Read.All, UserAuthenticationMethod.Read.All y RoleManagement.Read.Directory.
- Llaves FIDO2 físicas guardadas en lugares separados.
- Licencia: P1.

### D2.5 Problema

Las cuentas de emergencia son Global Administrator permanentes y están excluidas del acceso condicional para poder recuperar el tenant si algo falla. Eso las convierte en el objetivo más valioso para un atacante. A la vez, como casi nunca se usan, nadie comprueba si su contraseña o su llave FIDO2 siguen funcionando, si alguien las ha incluido por error en una política o si han dejado de estar excluidas.

### D2.6 Solución propuesta

1. Enviar los registros de inicio de sesión y de auditoría a Log Analytics.
2. Crear reglas que alerten en minutos ante cualquier inicio de sesión de estas cuentas y ante cualquier cambio en sus métodos, grupos o roles, por correo, SMS y Teams.
3. Cada mes, comprobar que siguen teniendo el rol, que están excluidas de las políticas que deben y que no están en grupos inesperados.
4. Cada trimestre, realizar un simulacro de inicio de sesión programado y documentado, que la alerta debe detectar.
5. Registrar cada uso con su justificación.

### D2.7 Automatización frente a agentización

La alerta y las comprobaciones son automatización pura (nivel 2) y deben serlo: no se puede depender de un modelo para avisar del uso de estas cuentas. El agente aporta en la investigación posterior (nivel 3): reconstruye qué se hizo con la cuenta, lo compara con incidencias y simulacros programados y redacta el informe para seguridad.

### D2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Configuración de diagnóstico de Entra | Registros a Log Analytics | Alertas en minutos |
| `AuditLog.Read.All` (aplicación) | Auditoría e inicios de sesión | Investigación |
| `Policy.Read.All` (aplicación) | Exclusiones en acceso condicional | Comprobación mensual |
| `UserAuthenticationMethod.Read.All` y `RoleManagement.Read.Directory` (aplicación) | Métodos y roles de las cuentas | Comprobación mensual |
| Licencia de Entra ID | P1 para enviar inicios de sesión a Log Analytics | Requisito de la exportación |

### D2.9 Riesgos

- **Alerta que no llega** el día que importa. Mitigación: varios canales y simulacro trimestral.
- **Exponer demasiado sobre estas cuentas** en informes. Mitigación: distribución restringida.
- **Cuentas que dejan de funcionar**. Mitigación: el simulacro verifica también que se puede entrar.

### D2.10 Valor

- Detección inmediata del uso de las cuentas más poderosas del tenant.
- Garantía de que la puerta de emergencia funciona cuando se necesita.
- Cumplimiento de una recomendación explícita de Microsoft.

## D3. Iniciativa: Activaciones de PIM (n.º 23 del catálogo)

Una revisión semanal analiza todas las activaciones de roles en PIM, contrasta la justificación con lo que se hizo realmente y propone ajustar los roles elegibles de cada persona al mínimo necesario.

### D3.1 Qué hace y para qué sirve

Cada vez que alguien activa un rol elegible en PIM debe indicar una justificación. La iniciativa revisa cada semana todas las activaciones: quién activó qué rol, cuánto tiempo, con qué justificación y qué hizo después según la auditoría. Señala justificaciones vacías o genéricas («trabajo», «asdf»), activaciones fuera de horario, roles activados sin ninguna acción posterior y personas que activan siempre el rol más amplio cuando bastaría uno menor. Sirve para que PIM no sea un trámite que se rellena sin pensar y para ajustar los roles elegibles a lo que cada persona necesita de verdad.

### D3.2 Cómo se podría agentizar

El agente lee cada justificación y la contrasta con lo que la persona hizo realmente durante la activación: si alguien activó Global Administrator «para resetear una contraseña», propone que en adelante use Helpdesk Administrator. Agrupa los hallazgos por persona y redacta recomendaciones concretas de ajuste de roles, y para las activaciones sospechosas prepara un resumen para seguridad. También puede acompañar al administrador en el momento de activar, sugiriendo el rol mínimo para la tarea que describe.

### D3.3 Pasos para hacerlo realidad

1. Enviar AuditLogs a Log Analytics.
2. KQL sobre AuditLogs, categoría RoleManagement, OperationName "Add member to role completed (PIM activation)", extrayendo usuario, rol, hora y justificación.
3. Regla de alerta programada; una Logic App valida el número de ticket de la justificación contra la API de la herramienta ITSM.
4. Alertar si no hay ticket válido, la activación es fuera de horario o se repite muchas veces.
5. En PIM, exigir justificación e información de ticket y, para roles críticos, aprobación (Update-MgPolicyRoleManagementPolicyRule).
6. Capa de agente: compara la justificación con lo que la persona hizo durante la activación y redacta el resumen.

### D3.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Logic App con identidad administrada y acceso a la API de ITSM.
- Graph: RoleManagement.Read.Directory; RoleManagementPolicy.ReadWrite.Directory para ajustar reglas.
- Licencia: P2 (PIM).

### D3.5 Problema

PIM obliga a activar los roles cuando se necesitan y a justificarlo, pero con el tiempo la justificación se convierte en un trámite («trabajo», «soporte», «.»). Nadie revisa si se activó Global Administrator para algo que se podía hacer con un rol menor, si las activaciones ocurren a horas extrañas o si alguien activa roles sin usarlos. PIM existe, pero no reduce el privilegio tanto como podría.

### D3.6 Solución propuesta

1. Cada semana, el runbook lista las activaciones: persona, rol, duración, justificación y hora.
2. Cruza cada activación con las acciones registradas en la auditoría durante su vigencia.
3. Señala justificaciones vacías o genéricas, activaciones fuera de horario, activaciones sin acciones posteriores y acciones que un rol menor habría permitido.
4. Envía a cada administrador un resumen de sus activaciones y al responsable de seguridad un informe agregado.
5. Cada trimestre, propone ajustes en las elegibilidades: retirar roles que no se usan y sustituir roles amplios por otros más acotados.

### D3.7 Automatización frente a agentización

Recoger y cruzar datos es automatización (nivel 1). Valorar si una justificación tiene sentido y qué rol mínimo habría bastado exige interpretación, y ahí el agente aporta en el nivel 3: lee la justificación, revisa las acciones y redacta recomendaciones concretas. También puede actuar como asistente en el momento de activar, sugiriendo el rol mínimo para la tarea descrita.

### D3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleAssignmentSchedule.Read.Directory` y `RoleEligibilitySchedule.Read.Directory` (aplicación) | Activaciones y elegibilidades | Inventario de activaciones |
| `RoleManagement.Read.Directory` (aplicación) | Definiciones de roles y sus permisos | Saber qué rol menor bastaba |
| `AuditLog.Read.All` (aplicación) | Acciones durante la activación | Contrastar justificación y uso |
| Licencia de Entra ID | P2 o ID Governance | Requisito de PIM |

### D3.9 Riesgos

- **Sensación de vigilancia** entre los administradores. Mitigación: comunicarlo como mejora del modelo de roles, no como control de personas.
- **Acciones difíciles de atribuir** a una activación concreta. Mitigación: tratar las recomendaciones como propuestas, no como faltas.
- **Ajustes que dejan a alguien sin el rol necesario**. Mitigación: acordar cada cambio con la persona afectada.

### D3.10 Valor

- PIM pasa de trámite a herramienta real de mínimo privilegio.
- Evidencia de revisión de uso de privilegios para auditorías.
- Detección de activaciones anómalas que podrían indicar una cuenta comprometida.

## D4. Iniciativa: Roles personalizados y unidades administrativas (n.º 24 del catálogo)

Un inventario mensual revisa los roles personalizados, las unidades administrativas y las asignaciones con ámbito, y señala roles sin uso, permisos sensibles, solapamientos con roles integrados y unidades con miembros incorrectos.

### D4.1 Qué hace y para qué sirve

Los roles personalizados y las unidades administrativas permiten dar permisos acotados (por ejemplo, que el soporte de una delegación solo gestione a sus usuarios). La iniciativa inventaria cada mes los roles personalizados y sus permisos, las unidades administrativas y sus miembros, y las asignaciones con ámbito; detecta roles personalizados sin uso, con permisos que se solapan con un rol integrado o con permisos sensibles, y unidades administrativas que no incluyen a quien deberían. Sirve para que la delegación de administración sea precisa y no se convierta en una fuente silenciosa de privilegios excesivos.

### D4.2 Cómo se podría agentizar

El agente analiza los permisos de cada rol personalizado y los explica en lenguaje llano («este rol permite restablecer contraseñas de cualquier usuario, incluidos administradores»), detecta combinaciones peligrosas y propone sustituirlo por un rol integrado cuando es equivalente. Para las unidades administrativas, compara sus miembros con el criterio que deberían seguir (delegación, país) y propone reglas dinámicas para que se mantengan solas.

### D4.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): RoleManagement.Read.Directory y AdministrativeUnit.Read.All.
2. Get-MgRoleManagementDirectoryRoleDefinition -Filter "isBuiltIn eq false" y revisar rolePermissions.allowedResourceActions, marcando acciones sensibles (por ejemplo, microsoft.directory/applications/credentials/update).
3. Roles sin asignaciones: comparar con Get-MgRoleManagementDirectoryRoleAssignment.
4. Unidades administrativas: Get-MgDirectoryAdministrativeUnit, sus miembros y Get-MgDirectoryAdministrativeUnitScopedRoleMember; revisar reglas dinámicas y unidades de gestión restringida.
5. Exportar definiciones a JSON y guardarlas en Git como código para detectar cambios.

### D4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: RoleManagement.Read.Directory, AdministrativeUnit.Read.All.
- Repositorio Git (GitHub o Azure DevOps) para la definición como código.
- Licencia: P1 (roles personalizados y unidades administrativas).

### D4.5 Problema

Los roles personalizados y las unidades administrativas son la herramienta correcta para delegar administración con precisión, por ejemplo, que el soporte de una delegación solo gestione a sus usuarios. Pero se crean para un caso concreto y luego nadie los revisa: roles con permisos añadidos «por si acaso», unidades administrativas cuyos miembros ya no coinciden con la delegación y asignaciones que siguen vigentes cuando la persona cambió de puesto.

### D4.6 Solución propuesta

1. Cada mes, el runbook inventaría los roles personalizados con sus permisos y sus asignaciones.
2. Clasifica los permisos por sensibilidad (restablecer contraseñas, gestionar métodos de autenticación, modificar aplicaciones) y señala los roles que los contienen.
3. Detecta roles personalizados sin asignaciones o equivalentes a un rol integrado.
4. Inventaría las unidades administrativas y compara sus miembros con el criterio que deben seguir.
5. Revisa las asignaciones con ámbito y señala las de personas que ya no están en la unidad que administran.
6. Envía el informe al equipo de identidad con las propuestas de cambio.

### D4.7 Automatización frente a agentización

El inventario y las comparaciones son automatización (nivel 1). El agente aporta en el nivel 3: explica los permisos de cada rol en lenguaje llano, detecta combinaciones peligrosas (por ejemplo, un rol que permite restablecer contraseñas de administradores) y propone reglas dinámicas para que las unidades administrativas se mantengan solas.

### D4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleManagement.Read.Directory` (aplicación) | Roles personalizados, permisos y asignaciones con ámbito | Inventario |
| `AdministrativeUnit.Read.All` (aplicación) | Unidades administrativas y miembros | Comparar con el criterio |
| `User.Read.All` (aplicación) | Atributos de los miembros | Saber a qué unidad deberían pertenecer |
| Licencia de Entra ID | P1 para roles personalizados y unidades administrativas | Requisito de las funciones |

### D4.9 Riesgos

- **Retirar un permiso de un rol personalizado** que un proceso necesita. Mitigación: cambios acordados con quien usa el rol.
- **Unidades administrativas dinámicas mal definidas** que incluyen a administradores. Mitigación: excluir siempre cuentas privilegiadas y unidades de gestión restringida.
- **Inventario sin dueño**. Mitigación: un responsable de la revisión mensual.

### D4.10 Valor

- Delegación de administración precisa y verificable.
- Menos privilegios ocultos en roles personalizados.
- Base para ampliar la delegación a delegaciones o filiales sin perder el control.

## D5. Iniciativa: Cuentas de administración dedicadas (n.º 25 del catálogo)

Una revisión semanal comprueba que los roles privilegiados están asignados a cuentas dedicadas a administrar, creadas solo en la nube, sin buzón ni licencias de productividad y protegidas con un método resistente a phishing.

### D5.1 Qué hace y para qué sirve

Las buenas prácticas de Microsoft piden que los roles privilegiados se asignen a cuentas dedicadas a administrar, creadas solo en la nube, sin buzón ni licencias de productividad, y protegidas con MFA resistente a phishing. La iniciativa revisa cada semana a todos los titulares de roles privilegiados y señala los que usan su cuenta diaria, cuentas sincronizadas desde AD (que un atacante del dominio podría tomar), cuentas con buzón o licencias, y cuentas sin passkey o llave FIDO2. Sirve para cortar el camino más habitual de ataque: un correo de phishing a un administrador que usa la misma cuenta para leer el correo y para administrar.

### D5.2 Cómo se podría agentizar

El agente prepara, para cada administrador, un plan de migración personalizado: qué roles pasar a su cuenta dedicada, qué elegibilidades en PIM crear y qué método resistente a phishing registrar, con los pasos explicados. También puede detectar usos indebidos posteriores, como una cuenta dedicada que empieza a leer correo o a navegar desde un equipo no administrado, y avisar. La creación de cuentas y la reasignación de roles quedan en manos de una persona.

### D5.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): RoleManagement.Read.Directory, User.Read.All, UserAuthenticationMethod.Read.All, AuditLog.Read.All y Policy.Read.All.
2. Obtener los principales con roles privilegiados (activos y elegibles).
3. Comprobar en cada uno: que no tiene licencias de productividad ni buzón (assignedLicenses), que sigue la convención de nombres (adm-), que es solo de nube (onPremisesSyncEnabled distinto de true) y que tiene método resistente a phishing (Get-MgReportAuthenticationMethodUserRegistrationDetail).
4. Verificar que existe una directiva de acceso condicional con fuerza de autenticación resistente a phishing para los roles de administrador.
5. Informe con incumplimientos y plantilla para crear la cuenta dedicada.

### D5.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: RoleManagement.Read.Directory, User.Read.All, UserAuthenticationMethod.Read.All, AuditLog.Read.All, Policy.Read.All.
- Llaves FIDO2 o Windows Hello for Business para los administradores.
- Licencia: P1.

### D5.5 Problema

Es habitual que un administrador tenga sus roles en la misma cuenta con la que lee el correo y navega. Un correo de phishing basta entonces para robar una sesión privilegiada. Además, si la cuenta privilegiada está sincronizada desde AD, un atacante que comprometa el dominio puede tomar también el tenant. Microsoft recomienda separar ambas cosas, pero la separación se degrada con el tiempo y nadie la vigila.

### D5.6 Solución propuesta

1. Definir el estándar: cuenta dedicada, solo cloud, sin buzón ni licencias de productividad, con passkey o llave FIDO2 y roles elegibles en PIM.
2. Cada semana, el runbook lista los titulares de roles privilegiados (activos y elegibles).
3. Para cada uno comprueba: si es una cuenta sincronizada, si tiene buzón o licencias, qué métodos de autenticación tiene y si es también la cuenta diaria de una persona.
4. Envía a cada administrador sus desviaciones y un plan de corrección, y al responsable de seguridad un informe global.
5. Refuerza con una política de acceso condicional que exija MFA resistente a phishing y dispositivo administrado para los roles privilegiados.

### D5.7 Automatización frente a agentización

La comprobación del estándar es automatización (nivel 1 y 2). El agente aporta en el nivel 3: prepara un plan de migración personalizado por administrador y detecta usos indebidos posteriores, como una cuenta dedicada que empieza a usarse para tareas ordinarias. Crear cuentas y mover roles queda en manos de una persona.

### D5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `RoleManagement.Read.Directory` y `RoleEligibilitySchedule.Read.Directory` (aplicación) | Titulares de roles | Inventario |
| `User.Read.All` (aplicación) | Origen de la cuenta y licencias | Detectar cuentas sincronizadas o con licencias |
| `UserAuthenticationMethod.Read.All` (aplicación) | Métodos registrados | Comprobar MFA resistente a phishing |
| Licencia de Entra ID | P1 para la política de acceso condicional; P2 para PIM | Refuerzo y elegibilidad |

### D5.9 Riesgos

- **Resistencia al cambio** de los administradores, que tendrán dos cuentas. Mitigación: explicar el motivo y facilitar el uso con passkeys.
- **Cuentas dedicadas sin licencia** que no pueden usar alguna herramienta. Mitigación: revisar caso a caso qué necesita cada rol.
- **Perder acceso durante la migración**. Mitigación: migrar por fases y con las cuentas de emergencia verificadas.

### D5.10 Valor

- Se corta la vía de ataque más habitual hacia los privilegios del tenant.
- Separación entre el compromiso del dominio de AD y el del tenant.
- Alineación con las recomendaciones de Microsoft para cuentas privilegiadas.


---

[Volver al inicio](../README.md)

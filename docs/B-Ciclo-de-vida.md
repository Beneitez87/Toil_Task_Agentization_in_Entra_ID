# B. Ciclo de vida de los usuarios

Cada persona pasa por tres momentos que generan trabajo manual: llega, cambia de puesto y se va. Entre medias, su cuenta puede quedar inactiva o con datos incorrectos. Estas ocho iniciativas automatizan ese recorrido, respetando que en un entorno híbrido la fuente de autoridad de los usuarios es AD.

## B1. Iniciativa: Calidad de los datos del directorio (n.º 7 del catálogo)

Una revisión semanal detecta atributos vacíos, incoherentes o fuera de catálogo en los usuarios (manager, departamento, puesto, ubicación, teléfono) y propone la corrección a quien puede validarla, aplicándola en AD.

### B1.1 Qué hace y para qué sirve

Cada semana se revisan los atributos de todos los usuarios: manager vacío o que apunta a alguien deshabilitado, departamento, puesto o ubicación vacíos o con valores fuera del catálogo, teléfonos con formato incorrecto, nombres con mayúsculas incoherentes. Cada responsable recibe la lista de su equipo para corregir, o se corrige en origen si los datos vienen de RR. HH. Sirve porque casi todas las demás iniciativas dependen de estos datos: sin manager no hay a quién escalar, sin departamento no funcionan los grupos dinámicos ni el acceso por perfil, y sin ubicación de uso fallan las licencias.

### B1.2 Cómo se podría agentizar

El agente hace de documentalista paciente. Propone el valor correcto para cada atributo erróneo a partir de otras fuentes: el manager probable según el organigrama y los compañeros de grupo, el departamento normalizado a partir de variantes («RRHH», «Recursos humanos», «HR»), la ubicación a partir de la oficina asignada. Agrupa las correcciones en un lote que un responsable revisa y aprueba de una vez, y como los usuarios son sincronizados, el cambio se aplica en AD.

### B1.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base con Hybrid Runbook Worker (la lectura de AD no necesita permisos especiales) y conceder a la identidad administrada `User.Read.All` y `Domain.Read.All`.
2. Pedir a RR. HH. el catálogo oficial de departamentos, puestos y centros, y guardarlo como JSON en la Storage Account.
3. Acordar con RR. HH. quién corrige cada atributo y en qué sistema (casi siempre en el de RR. HH. o en AD, nunca en Entra para cuentas sincronizadas).

**Fase 2. Runbook en AD**

1. Crear el runbook `Test-CalidadDatosAD` para ejecutarse en el Hybrid Worker.
2. Leer los usuarios activos: `Get-ADUser -Filter 'Enabled -eq $true' -SearchBase <OU usuarios> -Properties department,title,manager,employeeID,mail,proxyAddresses,userPrincipalName,company,physicalDeliveryOfficeName`.
3. Regla 1: manager vacío.
4. Regla 2: manager deshabilitado (comprobar con `Get-ADUser <manager> -Properties Enabled`).
5. Regla 3: departamento, puesto o centro fuera del catálogo.
6. Regla 4: `employeeID` vacío o duplicado (agrupar con `Group-Object employeeID`).
7. Regla 5: sufijo del UPN que no está entre los dominios verificados de Entra (`Get-MgDomain` desde la parte de nube).
8. Regla 6: `mail` que no aparece como `SMTP:` principal en `proxyAddresses`.
9. Regla 7: bucles de manager (A es manager de B y B de A).

**Fase 3. Comprobaciones en Entra**

1. `Get-MgUser -All -Property id,userPrincipalName,onPremisesProvisioningErrors,onPremisesSyncEnabled` y filtrar los que tienen errores de aprovisionamiento.
2. Cruzar con los resultados de AD para tener una sola fila por persona.

**Fase 4. Informe y corrección**

1. Generar un CSV con persona, regla incumplida, valor actual y valor esperado cuando se conoce.
2. Subirlo a blob y enviar a cada responsable de datos solo sus filas.
3. Medir cada semana el número de incidencias por regla para ver la tendencia.
4. Programar el runbook cada lunes.

**Fase 5. Capa de agente (opcional)**

1. Si RR. HH. puede exportar sus datos, pasar a Azure OpenAI la fila de AD y la de RR. HH. para que proponga el valor correcto y redacte la petición de cambio.
2. Para departamentos mal escritos, pedir al modelo la correspondencia con el catálogo (por ejemplo, «Finanzas y Control» con «Finanzas»).

### B1.4 Qué se necesita

- Hybrid Runbook Worker (solo lectura en AD).
- Automation Account con identidad administrada y Graph User.Read.All y Domain.Read.All.
- Storage Account para los informes.
- Licencia: Entra ID Free.

### B1.5 Problema

Casi todas las automatizaciones dependen de que los datos del directorio sean correctos: sin manager no hay a quién escalar ni quién aprueba, sin departamento fiable no funcionan los grupos dinámicos ni los perfiles de acceso, y sin ubicación de uso fallan las licencias. Con los años, los atributos se degradan: managers que se fueron, departamentos escritos de cinco maneras, campos vacíos. Nadie es dueño de esa calidad y se corrige caso a caso cuando algo falla.

### B1.6 Solución propuesta

1. Definir el catálogo de valores válidos para departamento, puesto, oficina y país, idealmente alineado con RR. HH.
2. Cada semana, el runbook revisa todos los usuarios y señala: manager vacío o deshabilitado, valores fuera de catálogo, campos obligatorios vacíos y formatos incorrectos.
3. Propone el valor correcto cuando es deducible (por ejemplo, normalizar «RRHH» a «Recursos Humanos»).
4. Envía a cada responsable de área un lote con las correcciones de su equipo para aprobar.
5. Aplica en AD las correcciones aprobadas mediante Hybrid Runbook Worker y deja que Entra Connect las sincronice.
6. Publica un indicador de calidad del directorio (porcentaje de usuarios con datos completos y válidos).

### B1.7 Automatización frente a agentización

Las validaciones son reglas fijas (nivel 1). El agente es especialmente útil para proponer correcciones que no son una simple regla (nivel 3): deducir el manager probable a partir de los grupos y del organigrama, reconocer variantes de un mismo departamento, o detectar que una persona tiene un puesto que no encaja con su departamento. Las correcciones se aplican por lotes aprobados por una persona.

### B1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Atributos de todos los usuarios | Detectar errores |
| Cuenta de AD delegada | Escritura solo en los atributos acordados de las OU de empleados | Corregir en la fuente de autoridad |
| `Mail.Send` acotado | Mismo buzón remitente | Enviar los lotes |
| Licencia de Entra ID | Free | Atributos visibles en cualquier edición |

### B1.9 Riesgos

- **Corregir en Entra lo que AD sobrescribe**. Mitigación: aplicar siempre en AD para usuarios sincronizados.
- **Conflicto con RR. HH.** si el sistema de nómina es la fuente real de esos datos. Mitigación: acordar qué sistema manda en cada atributo.
- **Propuestas erróneas de manager**. Mitigación: aprobación por el responsable del área.

### B1.10 Valor

- Cimientos fiables para el resto de iniciativas, en especial la 10, la 11, la 13 y la 14.
- Mejores búsquedas en el directorio y organigramas correctos en Teams y Outlook.
- Un indicador de calidad que se puede seguir y mostrar.

## B2. Iniciativa: Cuentas no personales: servicio, compartidas y buzones (n.º 8 del catálogo)

Inventaría las cuentas de usuario que no corresponden a una persona (cuentas de servicio, cuentas compartidas, buzones compartidos y de sala con inicio de sesión habilitado), les asigna un responsable y bloquea el inicio de sesión donde no hace falta.

### B2.1 Qué hace y para qué sirve

En todo directorio hay cuentas de usuario que no son personas: la cuenta del escáner, la de una integración antigua, la cuenta "recepcion" que usan cinco personas, los buzones compartidos y de sala que se crearon con inicio de sesión habilitado. Escapan a los procesos de altas y bajas, a menudo están excluidas de MFA y nadie revisa sus contraseñas. Esta iniciativa las identifica, las etiqueta, les asigna un responsable, bloquea el inicio de sesión de los buzones que no lo necesitan y propone sustituir las cuentas de servicio por identidades administradas o service principals. Sirve para cerrar una de las puertas más usadas por los atacantes: cuentas con contraseña fija, sin MFA y sin dueño.

### B2.2 Cómo se podría agentizar

El agente clasifica cada cuenta dudosa a partir de su nombre, sus inicios de sesión (interactivos o no, desde qué equipos y aplicaciones) y sus pertenencias, y pregunta al posible responsable qué uso tiene. Propone el destino de cada cuenta: bloquear, convertir, mantener con controles o eliminar. Las acciones las aprueba una persona.

### B2.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada User.Read.All y AuditLog.Read.All; para Exchange Online, el rol View-Only Recipients y el permiso Exchange.ManageAsApp.
3. Definir cómo se marca una cuenta no personal: atributo de seguridad personalizado (por ejemplo `TipoCuenta = Servicio | Compartida | Recurso`) o, en AD, `extensionAttribute` sincronizado.

**Fase 2. Buzones con inicio de sesión habilitado**

1. `Connect-ExchangeOnline -ManagedIdentity -Organization {dominio}` y `Get-EXOMailbox -RecipientTypeDetails SharedMailbox,RoomMailbox,EquipmentMailbox -ResultSize Unlimited`.
2. Cruzar con `Get-MgUser -UserId {id} -Property accountEnabled,signInActivity`.
3. Proponer el bloqueo de los que tienen `accountEnabled` true; si son sincronizados, deshabilitarlos en AD.

**Fase 3. Cuentas de servicio y compartidas**

1. Candidatas: cuentas sin `employeeId` ni `manager`, nombres con patrones (svc, srv, test, admin, scan), solo inicios de sesión no interactivos o desde muchos equipos distintos.
2. Consulta KQL en SigninLogs por cuenta: aplicaciones, equipos, IP y si se completa MFA.
3. Enviar al posible responsable (por departamento o por quien la creó) una pregunta: para qué se usa y quién responde por ella.

**Fase 4. Destino de cada cuenta**

1. Integraciones: sustituir por service principal o identidad administrada (iniciativa A6) y deshabilitar la cuenta.
2. Cuentas compartidas por personas: sustituir por cuentas personales con acceso delegado o por un buzón compartido.
3. Cuentas que deben seguir: etiquetarlas, asignar patrocinador, restringirlas con acceso condicional (ubicación, dispositivo) e incluirlas en la revisión trimestral.
4. Cuentas sin responsable ni uso en 90 días: deshabilitar y eliminar con el procedimiento de la iniciativa B4.

**Fase 5. Capa de agente**

1. El agente clasifica las cuentas dudosas y explica por qué cree que no son personales.
2. Propone el destino de cada una; las acciones se aprueban de una en una o por lotes revisados.

### B2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: User.Read.All, AuditLog.Read.All; User.EnableDisableAccount.All solo para bloquear cuentas en la nube.
- Exchange Online: rol View-Only Recipients para la identidad administrada.
- Hybrid Runbook Worker para las cuentas sincronizadas.
- Licencia: Free; P1 para signInActivity y acceso condicional.

### B2.5 Problema

Las cuentas que no son personas no tienen jefe que avise de su baja ni persona que complete MFA. Por eso se excluyen de las directivas, conservan contraseñas antiguas y se olvidan. Son el objetivo preferido de los ataques de password spray.

### B2.6 Solución propuesta

1. Bloquear el inicio de sesión de los buzones compartidos, de sala y de equipo.
2. Identificar las cuentas de servicio y compartidas por sus patrones de uso.
3. Asignar responsable y decidir el destino de cada una.
4. Etiquetar y proteger con acceso condicional las que deban seguir.

### B2.7 Automatización frente a agentización

El bloqueo de buzones es automatización con aprobación (nivel 3). La clasificación de cuentas dudosas es agentizable, porque exige interpretar nombres, usos y contexto.

### B2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph User.Read.All, AuditLog.Read.All | Lectura de usuarios e inicios de sesión | Inventario |
| Exchange View-Only Recipients | Lectura de buzones | Buzones compartidos |
| Graph User.EnableDisableAccount.All | Identidad separada | Bloquear cuentas en la nube |
| Licencias | Free; P1 para signInActivity | Uso de cada cuenta |

### B2.9 Riesgos

- **Bloquear una cuenta que usa un proceso crítico**. Mitigación: confirmar con el responsable y deshabilitar antes de borrar.
- **Falsos positivos**: personas con nombres que parecen de servicio. Mitigación: revisión humana.
- **Permisos de Exchange**. Mitigación: solo lectura para el inventario.

### B2.10 Valor

- Menos cuentas con contraseña fija y sin MFA.
- Cada cuenta no personal con responsable.
- Superficie de ataque reducida.

## B3. Iniciativa: Usuarios creados solo en la nube en el entorno híbrido (n.º 9 del catálogo)

Detecta las cuentas de miembro creadas directamente en Entra ID, fuera del alta en AD, y las lleva al proceso: se pasan a AD, se documentan como excepción o se eliminan.

### B3.1 Qué hace y para qué sirve

En un entorno híbrido, las personas de la plantilla deberían nacer en AD y llegar a Entra por Entra Connect. Con el tiempo aparecen cuentas creadas a mano en el portal: pruebas, prisas, proveedores, cuentas de servicio o duplicados de un empleado. Esas cuentas no pasan por el alta ni por la baja, no heredan las directivas de AD y nadie las revisa. Esta iniciativa lista cada semana las cuentas de miembro que no vienen de AD, separa las legítimas (cuentas de emergencia, cuentas de administración en la nube, cuentas de servicio inventariadas) y para el resto pide al responsable que decida: migrar a AD, documentar como excepción o eliminar. Sirve para que el ciclo de vida de los usuarios tenga una sola puerta de entrada.

### B3.2 Cómo se podría agentizar

El agente investiga cada cuenta: quién la creó y cuándo (registros de auditoría), si se parece a un empleado de AD por nombre o correo, si inicia sesión y qué licencias tiene. Con eso propone la acción más probable y la explica al responsable. Las decisiones las toma una persona.

### B3.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `User.Read.All` y `AuditLog.Read.All`.
2. Crear la tabla `CuentasNubeAutorizadas` con las cuentas de emergencia, las de administración en la nube y las de servicio inventariadas (iniciativa B2).

**Fase 2. Detección**

1. Crear el runbook `Get-UsuariosSoloNube` y conectar con `Connect-MgGraph -Identity`.
2. Leer los miembros: `Get-MgUser -All -Filter "userType eq 'Member'" -Property id,displayName,userPrincipalName,mail,onPremisesSyncEnabled,createdDateTime,accountEnabled,assignedLicenses,signInActivity` (`signInActivity` exige P1).
3. Quedarse con los que tienen `onPremisesSyncEnabled` vacío o falso y no están en la tabla de autorizadas.

**Fase 3. Contexto de cada cuenta**

1. Quién la creó: `Get-MgAuditLogDirectoryAudit -Filter "activityDisplayName eq 'Add user' and targetResources/any(t:t/id eq '{userId}')"` (30 días de retención; para más, Log Analytics).
2. Posible duplicado: buscar en AD desde el Hybrid Runbook Worker por nombre o correo (`Get-ADUser -Filter "mail -eq '{correo}'"`).
3. Uso: última fecha de inicio de sesión y licencias asignadas.

**Fase 4. Decisión y acción**

1. Enviar al creador o a su responsable la lista con tres opciones: migrar a AD, excepción documentada o eliminar.
2. Migrar a AD: crear la cuenta en AD con el mismo UPN y `proxyAddresses` para que Entra Connect la empareje (soft match) en la siguiente sincronización, y comprobar después que `onPremisesSyncEnabled` es verdadero.
3. Excepción: añadirla a la tabla con motivo, responsable y fecha de revisión.
4. Eliminar: deshabilitar primero (`Update-MgUser -AccountEnabled:$false`) y eliminar a los 30 días, con aprobación.

**Fase 5. Prevención**

1. Revisar quién tiene el rol User Administrator y si de verdad necesita crear usuarios en la nube.
2. Alerta diaria por cada nuevo «Add user» que no venga de la cuenta de sincronización de Entra Connect.

**Fase 6. Capa de agente (opcional)**

1. El agente investiga cada cuenta y propone la acción con su motivo.
2. La decisión es siempre del responsable.

### B3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: `User.Read.All` y `AuditLog.Read.All`; `User.ReadWrite.All` para deshabilitar, en una identidad separada.
- Hybrid Runbook Worker para buscar duplicados y crear cuentas en AD.
- `Mail.Send` acotado para los avisos.
- Licencia: Entra ID Free; P1 para la fecha del último inicio de sesión.

### B3.5 Problema

Las cuentas creadas a mano en Entra se saltan el alta y la baja de AD. Quedan activas cuando la persona se va, duplican identidades y consumen licencias sin que nadie las vigile.

### B3.6 Solución propuesta

1. Detectar cada semana las cuentas de miembro que no vienen de AD.
2. Separar las autorizadas.
3. Decidir con el responsable: migrar, documentar o eliminar.
4. Alertar de las nuevas creaciones fuera de proceso.

### B3.7 Automatización frente a agentización

La detección y las alertas son automatización (nivel 1 y 2). La investigación de cada cuenta es agentizable. La eliminación es una decisión humana.

### B3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph `User.Read.All` | Lectura de usuarios | Detección |
| Graph `AuditLog.Read.All` | Registros de auditoría y actividad | Contexto |
| Hybrid Runbook Worker | Lectura y alta en AD | Duplicados y migración |
| Licencias | Free; P1 para `signInActivity` | Uso |

### B3.9 Riesgos

- **Eliminar una cuenta legítima**. Mitigación: deshabilitar primero, aprobación y espera de 30 días.
- **Emparejamiento erróneo con AD**. Mitigación: comprobar UPN y correo antes de crear la cuenta en AD.
- **Excepciones que se eternizan**. Mitigación: fecha de revisión obligatoria.

### B3.10 Valor

- Una sola puerta de entrada para las cuentas de la plantilla.
- Menos cuentas huérfanas y duplicadas.
- Licencias recuperadas.

## B4. Iniciativa: Cuentas inactivas e invitados (n.º 10 del catálogo) 🟢

Un proceso semanal identifica usuarios e invitados sin inicio de sesión en 90 días, pide confirmación a su manager o patrocinador y deshabilita las cuentas no confirmadas tras un plazo de gracia.

### B4.1 Qué hace y para qué sirve

Cada semana se consulta la fecha del último inicio de sesión correcto de todos los usuarios e invitados. Los que superan 90 días sin actividad (60 para invitados), salvo cuentas de servicio y de emergencia, se envían a su manager o al patrocinador del invitado para que confirme si siguen haciendo falta. Si en 14 días nadie confirma, la cuenta se deshabilita: en Entra para los invitados y cuentas cloud, y en AD para los usuarios sincronizados. Pasado otro mes, se propone su borrado. Sirve para cerrar puertas que nadie vigila, porque una cuenta olvidada es el objetivo favorito de un atacante, y para recuperar licencias que se están pagando sin uso.

### B4.2 Cómo se podría agentizar

Un agente puede ir más allá de la fecha de inactividad y valorar cada caso como lo haría un técnico con tiempo. Cruza la inactividad con otras señales: si el buzón sigue recibiendo y enviando correo, si la persona es owner de aplicaciones o grupos, si RR. HH. la tiene de baja temporal, si es un invitado de un proyecto ya cerrado. Con eso propone una decisión razonada («deshabilitar: proveedor cuyo contrato terminó en marzo y sin actividad desde entonces») o una excepción («mantener: baja por maternidad, vuelve en enero»). El manager aprueba o rechaza con un clic, y el agente ejecuta solo lo aprobado.

### B4.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `User.Read.All`, `AuditLog.Read.All` y `User.EnableDisableAccount.All` con `New-MgServicePrincipalAppRoleAssignment`.
2. Si hay cuentas sincronizadas, preparar el Hybrid Runbook Worker con una cuenta (preferiblemente gMSA) que tenga delegado en las OU de usuarios solo el permiso de escribir `userAccountControl` (deshabilitar) y mover objetos a la OU de inactivos.
3. Crear en AD la OU `Usuarios-Inactivos` y en Entra el grupo de exclusión `EXC-Inactividad` (cuentas de emergencia, de servicio, bajas largas pactadas con RR. HH.).
4. Acordar con RR. HH. y seguridad los umbrales: 90 días para empleados, 60 para invitados, 30 para invitaciones no aceptadas.
5. Crear la tabla `CuentasInactivas` en la Storage Account.

**Fase 2. Desarrollo del runbook de detección**

1. Crear el runbook `Get-CuentasInactivas` y conectar con `Connect-MgGraph -Identity`.
2. Leer los usuarios: `Get-MgUser -All -Property id,userPrincipalName,displayName,userType,accountEnabled,createdDateTime,signInActivity,onPremisesSyncEnabled,externalUserState,externalUserStateChangeDateTime`.
3. Leer los miembros del grupo de exclusión con `Get-MgGroupMember -GroupId <id> -All` y descartarlos.
4. Descartar cuentas creadas hace menos de 30 días.
5. Para cada usuario, tomar `signInActivity.lastSuccessfulSignInDateTime`; si está vacío, usar `createdDateTime`.
6. Marcar como inactivos los empleados por encima de 90 días y los invitados por encima de 60.
7. Marcar las invitaciones con `externalUserState` igual a `PendingAcceptance` y más de 30 días desde `externalUserStateChangeDateTime`.
8. Para cada inactivo, leer su manager (`Get-MgUserManager`) o, si es invitado, su patrocinador (`Get-MgUserSponsor`).
9. Exportar la lista a CSV en blob y escribir cada cuenta en la tabla con estado `Detectada` y fecha.
10. Enviar a cada manager o patrocinador la lista de sus cuentas inactivas con un plazo de 14 días para justificar.

**Fase 3. Runbook de acción**

1. Crear el runbook `Disable-CuentasInactivas`, que lee de la tabla solo las cuentas `Detectada` con plazo vencido y sin justificación.
2. Cuentas solo de nube: `Update-MgUser -UserId <id> -AccountEnabled:$false` y `Revoke-MgUserSignInSession -UserId <id>`.
3. Cuentas sincronizadas: lanzar en el Hybrid Worker `Disable-ADAccount -Identity <samAccountName>`, `Set-ADUser -Description "Deshabilitada por inactividad <fecha>"` y `Move-ADObject` a `Usuarios-Inactivos`.
4. Actualizar la tabla a estado `Deshabilitada` con fecha.
5. A los 30 días, borrar los invitados deshabilitados con `Remove-MgUser` (quedan 30 días en la papelera) y cambiar su estado a `Borrada`.
6. Los empleados deshabilitados siguen el proceso de bajas de RR. HH., nunca se borran desde aquí.

**Fase 4. Pruebas y producción**

1. Ejecutar la detección en solo lectura y revisar la lista con RR. HH. antes de activar la acción.
2. Probar la acción con dos cuentas de prueba, una de nube y una sincronizada.
3. Programar la detección cada lunes y la acción cada día a las 06:00.
4. Medir cada mes el número de cuentas inactivas y de invitados.

**Fase 5. Capa de agente (opcional)**

1. Antes de deshabilitar, pasar a Azure OpenAI los datos de la cuenta (último acceso, grupos, apps asignadas, si es owner de algo) para que detecte casos especiales: cuentas de servicio mal clasificadas, bajas largas o owners de aplicaciones críticas.
2. Incluir esa valoración en el correo al manager para que decida con contexto.

### B4.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: User.Read.All, AuditLog.Read.All, User.EnableDisableAccount.All; User.ReadWrite.All solo para borrar invitados.
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias.
- Storage Account con Table para el estado.
- Licencia: P1 (signInActivity).

### B4.5 Problema

Las cuentas que nadie usa siguen activas: empleados que cambiaron de puesto, cuentas de prueba, proveedores que terminaron su proyecto e invitados B2B que entraron una vez. Cada una es una puerta abierta para un atacante y, a menudo, una licencia pagada sin uso. La limpieza se hace a mano, en campañas esporádicas, persiguiendo a managers por correo.

### B4.6 Solución propuesta

1. El runbook consulta `signInActivity` de todos los usuarios y filtra los que superan 90 días sin inicio de sesión correcto (umbral configurable, por ejemplo 60 días para invitados).
2. Excluye cuentas de servicio, de emergencia (break-glass) y las marcadas expresamente.
3. Envía al manager (o al patrocinador del invitado) un correo con la lista y un enlace para confirmar "sigue siendo necesaria".
4. Pasados 14 días sin confirmación, deshabilita la cuenta: en Entra para invitados y usuarios cloud; en AD, mediante Hybrid Runbook Worker, para usuarios sincronizados.
5. Pasados otros 30 días, propone el borrado para aprobación del equipo de identidad.

Si la empresa dispone de Microsoft Entra ID Governance, gran parte de esto viene de serie: los [Lifecycle Workflows con disparador de inactividad](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-inactive-users) y las revisiones de acceso de invitados sustituyen parte del código propio.

### B4.7 Automatización frente a agentización

Detectar y avisar es automatización (nivel 2). Deshabilitar sin aprobación sería nivel 4 y solo es aceptable para invitados, que son reversibles y de bajo impacto. El agente aporta en el nivel 3: cruza la inactividad con otras señales (¿tiene buzón con actividad?, ¿es owner de apps o grupos?, ¿está de baja larga según RR. HH.?) y propone una decisión justificada que la persona aprueba con un clic.

### B4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Lectura de usuarios, managers e invitados | Construir la lista |
| `AuditLog.Read.All` (aplicación) | Necesario para leer `signInActivity` | Saber la fecha del último inicio de sesión |
| `User.EnableDisableAccount.All` (aplicación) | Solo para usuarios cloud e invitados, en identidad separada | Deshabilitar sin poder modificar otros atributos |
| Cuenta de AD delegada | Permiso de deshabilitar solo en las OU de usuarios | Actuar sobre usuarios sincronizados |
| `Mail.Send` acotado | Mismo buzón remitente que la iniciativa 1 | Pedir confirmaciones |
| Licencia de Entra ID | P1 para `signInActivity`; ID Governance si se usan Lifecycle Workflows | La actividad de inicio de sesión es una función de pago |

### B4.9 Riesgos

- **Deshabilitar a alguien necesario** (baja médica, cuenta usada solo trimestralmente). Mitigación: confirmación del manager, lista de exclusiones y reactivación inmediata documentada.
- **Romper una cuenta de servicio** disfrazada de usuario. Mitigación: inventario previo y convención de nombres.
- **Conflicto híbrido**: deshabilitar en Entra un usuario sincronizado no surte efecto o se revierte en el siguiente ciclo. Mitigación: actuar siempre en AD para esos usuarios.

### B4.10 Valor

- Reducción directa de la superficie de ataque, sobre todo en invitados.
- Ahorro de licencias recuperadas, fácil de cuantificar en euros ante dirección.
- Evidencia continua para auditorías (ISO 27001, ENS) en lugar de campañas anuales.

## B5. Iniciativa: Cambios de puesto (n.º 11 del catálogo)

Cuando cambia el departamento o el puesto de una persona, el flujo añade los accesos del nuevo perfil y pide al manager anterior que confirme qué accesos antiguos se retiran, con un plazo de transición.

### B5.1 Qué hace y para qué sirve

Cuando cambia el departamento o el puesto de una persona en AD, el flujo lo detecta, calcula qué accesos corresponden al nuevo perfil y cuáles al antiguo, añade los nuevos y pide al antiguo manager que confirme qué accesos anteriores deben retirarse, con un plazo de transición. Sirve para evitar la acumulación de permisos: la persona que pasó por cinco departamentos y conserva el acceso de todos, que es uno de los hallazgos más habituales de cualquier auditoría y un riesgo real si su cuenta se ve comprometida.

### B5.2 Cómo se podría agentizar

El agente interpreta el cambio, que no siempre es obvio. Distingue entre un ascenso dentro del mismo equipo (casi todo se mantiene) y un traslado a otra área (casi todo se retira), y propone qué accesos conservar durante la transición y cuáles retirar ya. Para cada acceso antiguo explica de dónde viene y si la persona lo ha usado en las últimas semanas, de modo que el manager decide con datos. También detecta cambios encubiertos, como un traslado registrado solo como cambio de manager.

### B5.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `User.Read.All` y `GroupMember.ReadWrite.All`.
2. Construir la matriz puesto a accesos: una tabla de Azure Storage (o lista de SharePoint) con departamento, puesto y los grupos y apps que corresponden.
3. Marcar qué grupos son «de puesto» (se retiran al cambiar) y cuáles son personales o de proyecto (no se tocan).
4. Si hay grupos en AD, preparar el Hybrid Runbook Worker con permiso de modificar la pertenencia de esos grupos.

**Fase 2. Detección de cambios**

1. Crear el runbook `Get-CambiosPuesto` y conectar con `Connect-MgGraph -Identity`.
2. Primera ejecución: `Invoke-MgGraphRequest GET 'https://graph.microsoft.com/v1.0/users/delta?$select=id,userPrincipalName,department,jobTitle,manager'`, recorrer todas las páginas y guardar el `@odata.deltaLink` en la tabla.
3. Guardar también una foto inicial de departamento y puesto de cada usuario.
4. Ejecuciones siguientes: llamar al `deltaLink` guardado; solo devuelve los usuarios que han cambiado.
5. Comparar con la foto: si cambia `department` o `jobTitle`, registrar un cambio de puesto con valores anterior y nuevo.
6. Actualizar la foto y el `deltaLink`.

**Fase 3. Cálculo y propuesta**

1. Calcular los grupos de puesto del rol anterior y los del rol nuevo con la matriz.
2. Leer los grupos actuales con `Get-MgUserMemberOf -UserId <id> -All`.
3. Accesos a quitar: grupos de puesto del rol anterior que no están en el nuevo. Accesos a añadir: los del rol nuevo que no tiene.
4. Añadir de inmediato los nuevos con `New-MgGroupMember` (o `Add-ADGroupMember` en AD).
5. Enviar al nuevo responsable una tarjeta con los accesos heredados para que confirme cuáles mantener durante la transición.
6. Guardar en la tabla la fecha límite (30 días).

**Fase 4. Retirada**

1. Runbook diario que, a la fecha límite, quita los accesos no confirmados con `Remove-MgGroupMemberByRef` o `Remove-ADGroupMember`.
2. Registrar cada retirada y avisar a la persona y a su responsable.
3. Opción nativa con ID Governance: Lifecycle Workflows con plantilla de cambio de puesto (desencadenador por cambio de atributo) y paquetes de acceso con caducidad.

**Fase 5. Pruebas y producción**

1. Cambiar el departamento de un usuario de prueba en AD y comprobar la detección tras la sincronización.
2. Verificar la tarjeta al responsable y la retirada a la fecha límite (acortada para la prueba).
3. Programar la detección cada hora y la retirada cada día.

**Fase 6. Capa de agente (opcional)**

1. Pasar a Azure OpenAI los accesos actuales de la persona y los de sus nuevos compañeros de puesto, para que proponga qué mantener, qué quitar y qué falta.
2. Usar la misma comparación para proponer actualizaciones de la matriz cuando muchos del mismo puesto tienen un acceso que la matriz no recoge.

### B5.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: User.Read.All, GroupMember.ReadWrite.All.
- Storage Account (Table) para deltaLink y matriz de accesos.
- Hybrid Runbook Worker si los grupos están en AD.
- Licencia: P1; Microsoft Entra ID Governance para los flujos de cambio de puesto.

### B5.5 Problema

Las altas y las bajas suelen tener un proceso; los cambios de puesto casi nunca. La persona recibe los accesos de su nuevo equipo y conserva todos los anteriores, porque nadie se acuerda de quitarlos o porque «todavía ayuda un poco a su antiguo equipo». Tras varios cambios, acumula permisos de media empresa. Es uno de los hallazgos más repetidos en auditorías y multiplica el daño si esa cuenta se ve comprometida.

### B5.6 Solución propuesta

1. Detectar a diario los cambios de departamento, puesto o manager en los usuarios (consultas delta de Graph o registros de auditoría).
2. Calcular la diferencia entre los accesos del perfil anterior y los del nuevo: grupos, paquetes de acceso, roles y aplicaciones.
3. Añadir los accesos del nuevo perfil; si se usan grupos dinámicos, esto ocurre solo.
4. Enviar al manager anterior la lista de accesos antiguos con una propuesta: retirar ya, mantener 30 días o mantener de forma justificada.
5. Al vencer el plazo, retirar lo no justificado y notificar a la persona.

Con Microsoft Entra ID Governance, los Lifecycle Workflows de tipo "mover" cubren parte de estos pasos.

### B5.7 Automatización frente a agentización

Detectar el cambio y calcular la diferencia es automatización (nivel 2). Decidir qué accesos antiguos siguen teniendo sentido requiere criterio, y ahí el agente aporta en el nivel 3: distingue un ascenso de un traslado, comprueba si cada acceso antiguo se ha usado recientemente y propone una decisión por acceso que el manager confirma. La retirada solo se ejecuta tras esa confirmación o al vencer un plazo comunicado.

### B5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Detectar cambios de atributos con consultas delta | Disparador |
| `GroupMember.ReadWrite.All` (aplicación) | Añadir y retirar pertenencias a grupos cloud | Ajustar accesos |
| `AuditLog.Read.All` (aplicación) | Uso reciente de aplicaciones | Datos para la decisión |
| Cuenta de AD delegada | Grupos de AD de las OU de empleados | Accesos que viven en AD |
| Licencia de Entra ID | P1 para grupos dinámicos; ID Governance para Lifecycle Workflows | Según la opción elegida |

### B5.9 Riesgos

- **Cortar un acceso que la persona sigue necesitando** durante la transición. Mitigación: plazo de 30 días y aviso previo.
- **Cambios mal registrados en RR. HH.** que disparan retiradas indebidas. Mitigación: confirmación del manager antes de retirar.
- **Accesos concedidos fuera de grupos** (permisos directos en carpetas o aplicaciones) que el flujo no ve. Mitigación: inventario progresivo y migración a grupos.

### B5.10 Valor

- Fin de la acumulación de permisos, uno de los riesgos más comunes y menos visibles.
- Respuesta directa a un hallazgo habitual de auditoría.
- Accesos que reflejan el puesto real de cada persona.

## B6. Iniciativa: Ausencias prolongadas y recontrataciones (n.º 12 del catálogo)

Suspende de forma reversible el acceso de quien se ausenta durante meses y, cuando alguien vuelve a la empresa, recupera su cuenta anterior en lugar de crear una duplicada.

### B6.1 Qué hace y para qué sirve

Las bajas largas (maternidad, paternidad, excedencias, enfermedad) y las recontrataciones son casos intermedios que los procesos de altas y bajas no cubren bien. Durante una ausencia de meses, la cuenta sigue activa sin que nadie la use, lo que es un riesgo. Y cuando alguien vuelve a la empresa, se suele crear una cuenta nueva, con otro buzón, otro OneDrive y conflictos de nombres. Esta iniciativa recibe la señal de Recursos Humanos, suspende el acceso conservando todo (buzón, licencias, grupos), lo restaura el día de la vuelta y, en las recontrataciones, reactiva la cuenta original. Sirve para reducir riesgo y evitar cuentas duplicadas.

### B6.2 Cómo se podría agentizar

El agente revisa cada caso con Recursos Humanos cuando los datos no encajan (fechas que cambian, personas con el mismo nombre) y propone si se trata de una recontratación de la misma persona. También informa al responsable de qué accesos se restaurarán y si alguno ya no tiene sentido. Las acciones las aprueba una persona en los casos dudosos.

### B6.3 Pasos para hacerlo realidad

**Fase 1. Señal de Recursos Humanos**

1. Acordar con Recursos Humanos el dato que marca la ausencia: un atributo en AD (por ejemplo `extensionAttribute5 = Ausencia`) con fechas de inicio y fin, o un fichero diario en Storage.
2. Garantizar que `employeeId` se conserva entre contratos, porque es la clave para detectar recontrataciones.

**Fase 2. Suspensión reversible**

1. Runbook diario en el Hybrid Runbook Worker: buscar usuarios con la marca de ausencia y fecha de inicio igual a hoy.
2. `Disable-ADAccount` y nota en `info` con la fecha prevista de vuelta; Entra Connect replica el bloqueo.
3. `Revoke-MgUserSignInSession` desde Graph.
4. Mantener licencias, buzón, grupos y OneDrive; configurar respuesta automática con `Set-MailboxAutoReplyConfiguration` si Recursos Humanos lo pide.

**Fase 3. Vuelta**

1. Tres días antes de la fecha de vuelta, avisar al responsable.
2. El día de la vuelta: `Enable-ADAccount`, forzar cambio de contraseña o enviar un Temporary Access Pass para registrar de nuevo los métodos.
3. Comprobar que los métodos de MFA siguen siendo válidos (teléfono cambiado, por ejemplo).

**Fase 4. Recontrataciones**

1. En el proceso de alta (iniciativa B8), antes de crear la cuenta, buscar por `employeeId` en AD, incluida la OU de bajas y la papelera de reciclaje (`Get-ADObject -IncludeDeletedObjects`).
2. Si existe: restaurar (`Restore-ADObject`), mover a la OU correcta, actualizar atributos del nuevo puesto y quitar los grupos antiguos.
3. Si la cuenta de la nube se borró hace menos de 30 días, restaurarla desde `Get-MgDirectoryDeletedItemAsUser` para recuperar buzón y OneDrive.
4. Si se purgó, crear la cuenta nueva y dejar constancia del identificador anterior.

**Fase 5. Lifecycle Workflows (opcional)**

1. Con ID Governance, modelar la suspensión y la vuelta como flujos con desencadenante por atributo.

**Fase 6. Capa de agente**

1. El agente revisa los casos con datos contradictorios y propone qué hacer.
2. Informa al responsable de los accesos que se restaurarán.

### B6.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU de usuarios.
- Graph: User.Read.All, User.RevokeSessions.All; UserAuthenticationMethod.ReadWrite.All para crear TAP.
- Atributo de ausencia mantenido por Recursos Humanos.
- Licencia: P1; Microsoft Entra ID Governance para Lifecycle Workflows.

### B6.5 Problema

Las cuentas de personas ausentes durante meses quedan activas sin vigilancia, y cada recontratación genera una cuenta duplicada, con datos dispersos y conflictos de correo. Hoy ambas cosas se gestionan a mano, cuando alguien se acuerda.

### B6.6 Solución propuesta

1. Recibir la señal de ausencia de Recursos Humanos.
2. Suspender el acceso conservando todo.
3. Restaurar el acceso el día de la vuelta.
4. Reutilizar la cuenta original en las recontrataciones.

### B6.7 Automatización frente a agentización

La suspensión y la vuelta son automatización (nivel 4, porque son reversibles y vienen de una fuente fiable). La identificación de recontrataciones dudosas es agentizable.

### B6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Delegación en AD | Deshabilitar, habilitar y restaurar en las OU de usuarios | Suspensión y vuelta |
| Graph User.RevokeSessions.All | Revocar sesiones | Suspensión |
| Graph UserAuthenticationMethod.ReadWrite.All | Solo TAP | Vuelta |
| Licencias | P1; ID Governance opcional | Flujos |

### B6.9 Riesgos

- **Datos de Recursos Humanos erróneos**. Mitigación: aviso previo al responsable y vuelta atrás sencilla.
- **Confundir personas con el mismo nombre**. Mitigación: casar siempre por employeeId.
- **Licencias ocupadas durante la ausencia**. Mitigación: decisión explícita de Recursos Humanos para ausencias muy largas.

### B6.10 Valor

- Menos cuentas activas sin uso.
- Sin cuentas duplicadas por recontratación.
- Vuelta al trabajo sin incidencias el primer día.

## B7. Iniciativa: Bajas de empleados (n.º 13 del catálogo)

Cuando RR. HH. registra una baja, un flujo único deshabilita la cuenta en AD, revoca las sesiones en Entra, retira grupos, roles y licencias, y entrega el buzón y los archivos al manager, todo con registro de cada paso.

### B7.1 Qué hace y para qué sirve

Cuando RR. HH. registra una baja, un flujo único ejecuta todos los pasos que hoy se hacen a mano y por separado. En AD deshabilita la cuenta, la mueve a la OU de bajas y anota la fecha. En Entra revoca todas las sesiones para cortar el acceso al momento, sin esperar a la sincronización, y retira grupos cloud, roles y licencias. Además detecta lo que el usuario poseía (aplicaciones, grupos, equipos de Teams) y lo reasigna a su manager, al que envía un resumen de lo hecho. Sirve para garantizar que nadie conserva acceso después de irse, que es un requisito de cualquier auditoría, y para recuperar licencias el mismo día.

### B7.2 Cómo se podría agentizar

La mayor parte del flujo es automatización pura y conviene que lo sea, porque los pasos están definidos. El agente se reserva para las excepciones, que son las que hoy consumen tiempo. Si el usuario era owner único de una aplicación crítica, el agente propone a quién transferirla según quién la usa. Si la baja parece un cambio de puesto (la misma persona aparece con otro contrato), lo señala antes de deshabilitar nada. Si el manager tiene dudas sobre el buzón o los archivos, el agente le explica las opciones (convertir en buzón compartido, conservar, exportar) y registra su decisión.

### B7.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Acordar con RR. HH. el disparador: fecha de baja en la herramienta de RR. HH. y cómo llega a AD (atributo `employeeLeaveDateTime` o un campo propio sincronizado como extensión).
2. Redactar la lista de comprobación de bajas con todos los sistemas implicados: AD, Entra, Exchange, OneDrive, Teams, licencias, roles, dispositivos, apps con cuentas propias.
3. Completar la plataforma base: Automation Account, Hybrid Runbook Worker y Storage Account.
4. Conceder a la identidad administrada: `User.ReadWrite.All`, `User.RevokeSessions.All`, `GroupMember.ReadWrite.All`, `RoleManagement.ReadWrite.Directory` y `UserAuthenticationMethod.ReadWrite.All`.
5. Para Exchange Online: conceder el permiso de aplicación `Exchange.ManageAsApp` (API Office 365 Exchange Online) a la identidad administrada y asignarle en Entra el rol Exchange Recipient Administrator.
6. En AD, delegar a la cuenta del Hybrid Worker en las OU de usuarios: deshabilitar cuentas, restablecer contraseñas, modificar la pertenencia a grupos y mover objetos.
7. Crear la OU `Usuarios-Bajas` y la tabla `Bajas` en la Storage Account.

**Fase 2. Runbook de bajas (orquestador)**

1. Crear el runbook `Invoke-BajaEmpleado` con parámetros `UserPrincipalName`, `FechaBaja` y `Responsable`.
2. Paso 1, en la nube y de inmediato: `Revoke-MgUserSignInSession -UserId <upn>` para invalidar los tokens de actualización.
3. Paso 2, en AD (en el Hybrid Worker): `Disable-ADAccount`, `Set-ADAccountPassword -Reset` con una contraseña aleatoria larga, y guardar en la tabla la lista de grupos con `Get-ADPrincipalGroupMembership` antes de quitarlos.
4. Paso 3: quitar los grupos de AD con `Remove-ADGroupMember` (salvo Domain Users) y mover la cuenta con `Move-ADObject` a `Usuarios-Bajas`.
5. Paso 4: forzar la sincronización con `Start-ADSyncSyncCycle -PolicyType Delta` en el servidor de Entra Connect.
6. Paso 5, en Entra: quitar los grupos solo de nube con `Remove-MgGroupMemberByRef`.
7. Paso 6: listar y quitar roles de Entra con `Get-MgRoleManagementDirectoryRoleAssignment -Filter "principalId eq '<id>'"` y `Remove-MgRoleManagementDirectoryRoleAssignment`; cancelar también las elegibilidades de PIM.
8. Paso 7: borrar los métodos de autenticación (Authenticator, teléfono, FIDO2) con los cmdlets `Remove-MgUserAuthentication*Method`.
9. Paso 8, Exchange: `Connect-ExchangeOnline -ManagedIdentity -Organization <tenant>.onmicrosoft.com`, `Set-Mailbox -Identity <upn> -Type Shared`, `Add-MailboxPermission -User <responsable> -AccessRights FullAccess` y respuesta automática con `Set-MailboxAutoReplyConfiguration`.
10. Paso 9, OneDrive: dar acceso al responsable con `Set-SPOUser -Site <url OneDrive> -LoginName <responsable> -IsSiteCollectionAdmin $true` (módulo SharePoint Online con un certificado, o la API de Graph).
11. Paso 10: quitar licencias directas con `Set-MgUserLicense -RemoveLicenses`, una vez convertido el buzón (las de grupo caen al salir de los grupos).
12. Paso 11: dispositivos del usuario (`Get-MgUserOwnedDevice`); para los corporativos, abrir tarea de retirada o borrado remoto en Intune.
13. Registrar cada paso con su resultado en la tabla `Bajas` y, si alguno falla, seguir con los demás y marcar la baja como incompleta.
14. Enviar al responsable y a RR. HH. un resumen con lo hecho y lo pendiente.

**Fase 3. Disparador**

1. Opción nativa: Lifecycle Workflows, plantilla «Offboard an employee», con desencadenador `employeeLeaveDateTime` y tareas nativas (deshabilitar, quitar grupos, quitar licencias); añadir el runbook como extensión personalizada (Logic App) para lo que no cubren.
2. Opción sin ID Governance: runbook diario que busca en AD con `Get-ADUser -Filter` las cuentas cuya fecha de baja es hoy y llama al orquestador.
3. Bajas urgentes (despido): un formulario o botón en Teams que llama al runbook por webhook con aprobación de RR. HH.

**Fase 4. Pruebas y producción**

1. Probar con una cuenta de prueba completa (buzón, OneDrive, grupos, rol, dispositivo).
2. Verificar a los 5 minutos que la cuenta no puede iniciar sesión en ningún servicio.
3. Documentar la reversión: reactivar en AD, restaurar grupos desde la tabla y reconvertir el buzón.

**Fase 5. Capa de agente (opcional)**

1. Antes de ejecutar, pedir a Azure OpenAI un análisis de lo que la persona deja: apps de las que es owner, grupos y equipos que administra, buzones compartidos, flujos de Power Automate.
2. Incluir en el resumen al responsable una lista de traspasos sugeridos para cada elemento.

### B7.4 Qué se necesita

- Automation Account con identidad administrada y Hybrid Runbook Worker con permisos delegados en las OU necesarias.
- Graph: User.ReadWrite.All, User.RevokeSessions.All, GroupMember.ReadWrite.All, RoleManagement.ReadWrite.Directory, UserAuthenticationMethod.ReadWrite.All.
- Exchange Online: permiso Exchange.ManageAsApp y rol Exchange Recipient Administrator para la identidad administrada.
- Storage Account o Log Analytics para la trazabilidad.
- Licencia: Free con runbooks; Microsoft Entra ID Governance para Lifecycle Workflows.

### B7.5 Problema

Hoy una baja suele ser una lista de comprobación manual repartida entre varias personas: deshabilitar en AD, esperar a la sincronización, quitar licencias, convertir el buzón, revisar si era owner de algo. Cualquier paso olvidado deja una cuenta con acceso o una licencia pagada. Además, deshabilitar en AD no cierra de inmediato las sesiones abiertas en la nube.

### B7.6 Solución propuesta

1. Disparador: una fecha de baja en el sistema de RR. HH. o en el atributo `employeeLeaveDateTime`, o en su defecto un ticket de baja.
2. En AD, mediante Hybrid Runbook Worker: deshabilitar la cuenta, moverla a la OU de bajas y anotar la fecha.
3. En Entra: revocar todas las sesiones y tokens de actualización para que el acceso se corte al momento.
4. Retirar pertenencia a grupos cloud, asignaciones de roles y licencias (respetando la conversión del buzón a compartido si procede).
5. Detectar lo que el usuario poseía (apps, grupos, equipos) y reasignarlo al manager, enlazando con las iniciativas 1 y 28.
6. Enviar al manager un resumen de lo hecho y de lo que necesita su decisión.

Con Microsoft Entra ID Governance, los Lifecycle Workflows de tipo "leaver" cubren buena parte de estos pasos sin código propio.

### B7.7 Automatización frente a agentización

El flujo de baja es automatización de nivel 4 (actuar): los pasos están definidos, son reversibles en las primeras semanas y los dispara una fuente fiable. El agente aporta en las excepciones: un usuario que era owner único de una app crítica, o una baja que en realidad es un cambio de puesto. En esos casos propone qué hacer y espera aprobación.

### B7.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD delegada | Deshabilitar y mover usuarios en las OU de empleados | Fuente de autoridad híbrida |
| `User.RevokeSessions.All` (aplicación) | Revocar sesiones | Cortar el acceso en la nube al momento |
| `GroupMember.ReadWrite.All` (aplicación) | Retirar pertenencias a grupos cloud | Quitar accesos heredados |
| `LicenseAssignment.ReadWrite.All` (aplicación) | Retirar licencias directas | Recuperar coste |
| `User-LifeCycleInfo.ReadWrite.All` (aplicación) | Leer y escribir la fecha de baja | Disparador del flujo |
| Licencia de Entra ID | Free para el runbook propio; ID Governance para Lifecycle Workflows | Elegir entre construir o usar el producto |

### B7.9 Riesgos

- **Baja disparada por error** (fecha mal introducida en RR. HH.). Mitigación: confirmación del manager 24 horas antes y deshabilitar en lugar de borrar.
- **Permisos de escritura amplios** en la identidad del flujo. Mitigación: identidad dedicada y unidades administrativas para acotar a empleados estándar, excluyendo administradores.
- **Integración con RR. HH. inexistente**. Mitigación: empezar con el ticket de baja como disparador.

### B7.10 Valor

- Cierre de acceso inmediato y completo, requisito habitual de cualquier auditoría.
- Horas de trabajo manual ahorradas en cada baja.
- Licencias recuperadas el mismo día.

## B8. Iniciativa: Altas de empleados (n.º 14 del catálogo)

Un flujo único crea la cuenta en AD a partir de los datos de RR. HH., le asigna en Entra los grupos y licencias de su perfil y le entrega un Temporary Access Pass para que registre su MFA el primer día sin contraseñas de por medio.

### B8.1 Qué hace y para qué sirve

Cuando RR. HH. registra una incorporación, un flujo crea la cuenta en AD en la OU correcta con todos sus atributos (departamento, puesto, manager, ubicación), espera a que se sincronice y en Entra la añade a los grupos que corresponden a su perfil, lo que asigna licencias y accesos. Genera un Temporary Access Pass para que el primer día registre su MFA o su passkey sin conocer ninguna contraseña, y envía al manager las instrucciones de bienvenida. Sirve para que la persona sea productiva desde el primer minuto, para que los accesos iniciales sean coherentes en lugar de copiados de un compañero, y para quitar al equipo de identidad la creación manual de cuentas.

### B8.2 Cómo se podría agentizar

El agente ayuda donde la información de RR. HH. es incompleta o ambigua. Si el puesto no encaja con ningún perfil de acceso definido, compara con personas del mismo departamento y propone un conjunto de grupos razonado («las otras cuatro personas de Tesorería tienen acceso a la app de pagos y a la carpeta de cierres») para que el manager lo confirme. Detecta incoherencias antes de crear nada: un manager que ya no está en la empresa, una fecha de incorporación pasada, un nombre que choca con una cuenta existente. Y puede responder al nuevo empleado sus dudas de acceso el primer día.

### B8.3 Pasos para hacerlo realidad

**Fase 1. Diseño**

1. Acordar con RR. HH. qué sistema es la fuente de autoridad y qué datos envía: employeeId, nombre, apellidos, departamento, puesto, manager (su employeeId), centro, fecha de incorporación y tipo de contrato.
2. Definir la regla de nombres: formato de `sAMAccountName`, UPN y correo, y cómo resolver duplicados (por ejemplo, añadir la inicial del segundo apellido).
3. Definir la OU destino según el centro o el tipo de contrato.
4. Definir la matriz de accesos base por departamento y puesto (grupos de licencias, grupos de seguridad, listas de distribución).

**Fase 2. Aprovisionamiento entrante**

1. Si RR. HH. es Workday o SuccessFactors: en Entra, Enterprise applications, añadir la app de aprovisionamiento a AD correspondiente.
2. Si no: crear la app «API-driven provisioning to on-premises Active Directory» desde la galería.
3. Instalar el agente de aprovisionamiento de Entra en dos servidores Windows unidos al dominio (alta disponibilidad) y registrarlo con una cuenta Hybrid Identity Administrator; elegir la gMSA que crea el asistente.
4. Dar a la gMSA del agente permisos de creación de usuarios en las OU destino.
5. En la app, configurar la conexión al dominio y las OU, y los mapeos: `employeeId` como atributo de coincidencia, `givenName`, `sn`, `department`, `title`, `manager` (por referencia), `employeeHireDate`, `company`, `physicalDeliveryOfficeName`.
6. Crear expresiones para el `sAMAccountName` y el UPN con las funciones `SelectUniqueValue`, `NormalizeDiacritics`, `Replace` y `Join`.
7. Definir el `parentDistinguishedName` con `Switch` según el centro.
8. Para la opción por API: registrar una app o identidad administrada con `SynchronizationData-User.Upload`, y que el proceso de RR. HH. (o un runbook que lea un CSV) envíe la carga SCIM a `POST /servicePrincipals/{id}/synchronization/jobs/{jobId}/bulkUpload`.
9. Probar con «Provision on demand» para un usuario de prueba y revisar los registros de aprovisionamiento.

**Fase 3. Accesos de día uno**

1. Crear grupos dinámicos en Entra por departamento (`user.department -eq "Finanzas"`) y asignarles licencias y apps.
2. Para accesos en AD, crear grupos que el runbook de altas rellene según la matriz.
3. Activar Lifecycle Workflows, plantilla «Onboard pre-hire employee»: tarea «Generate Temporary Access Pass and send via email to user's manager» unos días antes de `employeeHireDate`.
4. Plantilla «Onboard new hire employee» el día de entrada: correo de bienvenida y añadir a grupos.
5. Habilitar Temporary Access Pass en la política de métodos de autenticación (vida 8 horas, un uso) y una directiva de acceso condicional que permita registrar métodos con TAP.

**Fase 4. Pruebas y producción**

1. Dar de alta tres personas ficticias de departamentos distintos y verificar cuenta, OU, grupos, licencia, buzón y TAP al responsable.
2. Revisar el informe de aprovisionamiento y corregir los mapeos.
3. Pasar a producción por fases: primero un centro, luego todos.

**Fase 5. Capa de agente (opcional)**

1. Agente en Teams para el responsable: responde qué accesos tendrá la nueva persona, cuándo estará lista la cuenta y cómo pedir accesos extra.
2. El agente compara la matriz de accesos con lo que tienen otros del mismo puesto y propone ajustes a la matriz.

### B8.4 Qué se necesita

- Servidor Windows con el agente de aprovisionamiento de Entra.
- Graph para la carga por API: SynchronizationData-User.Upload.
- Rol Hybrid Identity Administrator para configurar el aprovisionamiento.
- Grupos dinámicos (P1).
- Licencia: P1 para el aprovisionamiento entrante; Microsoft Entra ID Governance para Lifecycle Workflows.

### B8.5 Problema

Hoy una incorporación suele empezar con un correo o un ticket incompleto, una cuenta creada a mano copiando los grupos de un compañero y una contraseña inicial enviada por un canal poco recomendable. El resultado es una persona que llega y no puede trabajar, accesos que dependen de a quién se copió y un equipo de identidad que dedica horas a una tarea idéntica cada semana.

### B8.6 Solución propuesta

1. Disparador: el alta en el sistema de RR. HH. (idealmente con aprovisionamiento entrante desde RR. HH. hacia AD) o, en su defecto, un formulario estructurado.
2. En AD, mediante Hybrid Runbook Worker: crear la cuenta en la OU correcta con nombre, departamento, puesto, manager y ubicación normalizados.
3. Esperar a la sincronización y, en Entra, incorporar a la persona a los grupos de su perfil, mejor si son grupos dinámicos basados en departamento y puesto, que asignan licencias y accesos.
4. Generar un Temporary Access Pass válido para el día de incorporación.
5. Enviar al manager el resumen y las instrucciones de bienvenida, incluido el TAP por un canal seguro.
6. Verificar al final del primer día que la persona ha registrado MFA o passkey y avisar si no.

Con Microsoft Entra ID Governance, los Lifecycle Workflows de tipo "joiner" generan el TAP y envían el correo de bienvenida sin código propio.

### B8.7 Automatización frente a agentización

La creación de la cuenta y la asignación por perfil son automatización de nivel 4: pasos definidos con una fuente fiable. El agente interviene en lo que no está definido (nivel 3): un puesto sin perfil de acceso, datos incoherentes de RR. HH. o dudas del manager. Propone los accesos comparando con compañeros del mismo equipo y espera la confirmación del manager.

### B8.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD delegada | Crear usuarios solo en las OU de empleados | Fuente de autoridad híbrida |
| `UserAuthenticationMethod.ReadWrite.All` (aplicación) | Crear el Temporary Access Pass | Primer acceso sin contraseña |
| `GroupMember.ReadWrite.All` (aplicación) | Solo si no se usan grupos dinámicos | Asignar accesos de perfil |
| `User.Read.All` (aplicación) | Verificar la cuenta sincronizada | Continuar el flujo en Entra |
| Licencia de Entra ID | P1 para grupos dinámicos; ID Governance para Lifecycle Workflows | Elegir entre construir o usar el producto |

### B8.9 Riesgos

- **TAP interceptado**: quien lo tenga puede registrar sus propios métodos. Mitigación: validez corta, de un solo uso y entrega en persona o por canal verificado.
- **Perfiles de acceso demasiado amplios** por comodidad. Mitigación: revisión de perfiles con cada área y caducidad en los accesos especiales.
- **Datos de RR. HH. de baja calidad**. Mitigación: validaciones antes de crear nada y la iniciativa 7.

### B8.10 Valor

- Productividad desde el primer minuto y mejor primera impresión del nuevo empleado.
- Accesos coherentes por perfil, base de cualquier modelo de mínimo privilegio.
- Incorporación sin contraseñas, que facilita adoptar passkeys en toda la organización.


---

[Volver al inicio](../README.md)

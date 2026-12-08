# B. Ciclo de vida de los usuarios

Cada persona pasa por tres momentos que generan trabajo manual: llega, cambia de puesto y se va. Entre medias, su cuenta puede quedar inactiva o con datos incorrectos. Estas cinco iniciativas automatizan ese recorrido, respetando que en un entorno híbrido la fuente de autoridad de los usuarios es AD.

## B1. Iniciativa: Cuentas inactivas e invitados (n.º 2 del catálogo)

Un proceso semanal identifica usuarios e invitados sin inicio de sesión en 90 días, pide confirmación a su manager o patrocinador y deshabilita las cuentas no confirmadas tras un plazo de gracia.

### B1.1 Qué hace y para qué sirve

Cada semana se consulta la fecha del último inicio de sesión correcto de todos los usuarios e invitados. Los que superan 90 días sin actividad (60 para invitados), salvo cuentas de servicio y de emergencia, se envían a su manager o al patrocinador del invitado para que confirme si siguen haciendo falta. Si en 14 días nadie confirma, la cuenta se deshabilita: en Entra para los invitados y cuentas cloud, y en AD para los usuarios sincronizados. Pasado otro mes, se propone su borrado. Sirve para cerrar puertas que nadie vigila, porque una cuenta olvidada es el objetivo favorito de un atacante, y para recuperar licencias que se están pagando sin uso.

### B1.2 Cómo se podría agentizar

Un agente puede ir más allá de la fecha de inactividad y valorar cada caso como lo haría un técnico con tiempo. Cruza la inactividad con otras señales: si el buzón sigue recibiendo y enviando correo, si la persona es owner de aplicaciones o grupos, si RR. HH. la tiene de baja temporal, si es un invitado de un proyecto ya cerrado. Con eso propone una decisión razonada («deshabilitar: proveedor cuyo contrato terminó en marzo y sin actividad desde entonces») o una excepción («mantener: baja por maternidad, vuelve en enero»). El manager aprueba o rechaza con un clic, y el agente ejecuta solo lo aprobado.

### B1.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): User.Read.All y AuditLog.Read.All.
2. Get-MgUser -All -Property id,userPrincipalName,userType,accountEnabled,createdDateTime,signInActivity,onPremisesSyncEnabled,externalUserState.
3. Inactivos: signInActivity.lastSuccessfulSignInDateTime de más de 90 días; excluir cuentas creadas hace menos de 30 días, cuentas de emergencia y cuentas de servicio (grupo de exclusión).
4. Invitados: además, externalUserState PendingAcceptance con más de 30 días.
5. Cuentas solo de nube: Update-MgUser -AccountEnabled:$false. Cuentas sincronizadas: Disable-ADAccount en el Hybrid Runbook Worker, porque AD es la fuente de autoridad.
6. Guardar fecha de deshabilitación en Table; a los 30 días, borrar invitados con Remove-MgUser (quedan 30 días en papelera).
7. Alternativa nativa: revisiones de acceso de invitados inactivos (ID Governance).

### B1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: User.Read.All, AuditLog.Read.All, User.EnableDisableAccount.All; User.ReadWrite.All solo para borrar invitados.
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias (deshabilitar cuentas en AD).
- Storage Account con Table para el estado.
- Licencia: P1 (signInActivity).

### B1.5 Problema

Las cuentas que nadie usa siguen activas: empleados que cambiaron de puesto, cuentas de prueba, proveedores que terminaron su proyecto e invitados B2B que entraron una vez. Cada una es una puerta abierta para un atacante y, a menudo, una licencia pagada sin uso. La limpieza se hace a mano, en campañas esporádicas, persiguiendo a managers por correo.

### B1.6 Solución propuesta

1. El runbook consulta `signInActivity` de todos los usuarios y filtra los que superan 90 días sin inicio de sesión correcto (umbral configurable, por ejemplo 60 días para invitados).
2. Excluye cuentas de servicio, de emergencia (break-glass) y las marcadas expresamente.
3. Envía al manager (o al patrocinador del invitado) un correo con la lista y un enlace para confirmar "sigue siendo necesaria".
4. Pasados 14 días sin confirmación, deshabilita la cuenta: en Entra para invitados y usuarios cloud; en AD, mediante Hybrid Runbook Worker, para usuarios sincronizados.
5. Pasados otros 30 días, propone el borrado para aprobación del equipo de identidad.

Si la empresa dispone de Microsoft Entra ID Governance, gran parte de esto viene de serie: los [Lifecycle Workflows con disparador de inactividad](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-inactive-users) y las revisiones de acceso de invitados sustituyen parte del código propio.

### B1.7 Automatización frente a agentización

Detectar y avisar es automatización (nivel 2). Deshabilitar sin aprobación sería nivel 4 y solo es aceptable para invitados, que son reversibles y de bajo impacto. El agente aporta en el nivel 3: cruza la inactividad con otras señales (¿tiene buzón con actividad?, ¿es owner de apps o grupos?, ¿está de baja larga según RR. HH.?) y propone una decisión justificada que la persona aprueba con un clic.

### B1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Lectura de usuarios, managers e invitados | Construir la lista |
| `AuditLog.Read.All` (aplicación) | Necesario para leer `signInActivity` | Saber la fecha del último inicio de sesión |
| `User.EnableDisableAccount.All` (aplicación) | Solo para usuarios cloud e invitados, en identidad separada | Deshabilitar sin poder modificar otros atributos |
| Cuenta de AD delegada | Permiso de deshabilitar solo en las OU de usuarios | Actuar sobre usuarios sincronizados |
| `Mail.Send` acotado | Mismo buzón remitente que la iniciativa 1 | Pedir confirmaciones |
| Licencia de Entra ID | P1 para `signInActivity`; ID Governance si se usan Lifecycle Workflows | La actividad de inicio de sesión es una función de pago |

### B1.9 Riesgos

- **Deshabilitar a alguien necesario** (baja médica, cuenta usada solo trimestralmente). Mitigación: confirmación del manager, lista de exclusiones y reactivación inmediata documentada.
- **Romper una cuenta de servicio** disfrazada de usuario. Mitigación: inventario previo y convención de nombres.
- **Conflicto híbrido**: deshabilitar en Entra un usuario sincronizado no surte efecto o se revierte en el siguiente ciclo. Mitigación: actuar siempre en AD para esos usuarios.

### B1.10 Valor

- Reducción directa de la superficie de ataque, sobre todo en invitados.
- Ahorro de licencias recuperadas, fácil de cuantificar en euros ante dirección.
- Evidencia continua para auditorías (ISO 27001, ENS) en lugar de campañas anuales.

## B2. Iniciativa: Bajas de empleados (n.º 6 del catálogo)

Cuando RR. HH. registra una baja, un flujo único deshabilita la cuenta en AD, revoca las sesiones en Entra, retira grupos, roles y licencias, y entrega el buzón y los archivos al manager, todo con registro de cada paso.

### B2.1 Qué hace y para qué sirve

Cuando RR. HH. registra una baja, un flujo único ejecuta todos los pasos que hoy se hacen a mano y por separado. En AD deshabilita la cuenta, la mueve a la OU de bajas y anota la fecha. En Entra revoca todas las sesiones para cortar el acceso al momento, sin esperar a la sincronización, y retira grupos cloud, roles y licencias. Además detecta lo que el usuario poseía (aplicaciones, grupos, equipos de Teams) y lo reasigna a su manager, al que envía un resumen de lo hecho. Sirve para garantizar que nadie conserva acceso después de irse, que es un requisito de cualquier auditoría, y para recuperar licencias el mismo día.

### B2.2 Cómo se podría agentizar

La mayor parte del flujo es automatización pura y conviene que lo sea, porque los pasos están definidos. El agente se reserva para las excepciones, que son las que hoy consumen tiempo. Si el usuario era owner único de una aplicación crítica, el agente propone a quién transferirla según quién la usa. Si la baja parece un cambio de puesto (la misma persona aparece con otro contrato), lo señala antes de deshabilitar nada. Si el manager tiene dudas sobre el buzón o los archivos, el agente le explica las opciones (convertir en buzón compartido, conservar, exportar) y registra su decisión.

### B2.3 Pasos para hacerlo realidad

1. Fuente del evento: fecha de baja en el atributo employeeLeaveDateTime (escrito por el aprovisionamiento de RR. HH.) o un webhook de la herramienta de RR. HH.
2. Opción nativa: Lifecycle Workflows con la plantilla de bajas, disparada por employeeLeaveDateTime.
3. En AD (Hybrid Runbook Worker): Disable-ADAccount, Set-ADAccountPassword con contraseña aleatoria, Move-ADObject a la OU de bajas, quitar grupos con Remove-ADGroupMember.
4. En la nube, sin esperar a la sincronización: Revoke-MgUserSignInSession, quitar roles de Entra, quitar métodos de autenticación y licencias directas (Set-MgUserLicense -RemoveLicenses).
5. Exchange Online (Connect-ExchangeOnline -ManagedIdentity): Set-Mailbox -Type Shared y delegar al responsable; OneDrive: dar acceso al responsable.
6. Forzar la sincronización con Start-ADSyncSyncCycle -PolicyType Delta en el servidor de Entra Connect.
7. Registrar cada paso en Log Analytics o Table y enviar el resumen al responsable y a RR. HH.

### B2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema y Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias.
- Graph: User.ReadWrite.All, User.RevokeSessions.All, GroupMember.ReadWrite.All, RoleManagement.ReadWrite.Directory, UserAuthenticationMethod.ReadWrite.All.
- Exchange Online: permiso Exchange.ManageAsApp y rol Exchange Recipient Administrator para la identidad administrada.
- Storage Account o Log Analytics para la trazabilidad.
- Licencia: Free con runbooks; Microsoft Entra ID Governance para Lifecycle Workflows.

### B2.5 Problema

Hoy una baja suele ser una lista de comprobación manual repartida entre varias personas: deshabilitar en AD, esperar a la sincronización, quitar licencias, convertir el buzón, revisar si era owner de algo. Cualquier paso olvidado deja una cuenta con acceso o una licencia pagada. Además, deshabilitar en AD no cierra de inmediato las sesiones abiertas en la nube.

### B2.6 Solución propuesta

1. Disparador: una fecha de baja en el sistema de RR. HH. o en el atributo `employeeLeaveDateTime`, o en su defecto un ticket de baja.
2. En AD, mediante Hybrid Runbook Worker: deshabilitar la cuenta, moverla a la OU de bajas y anotar la fecha.
3. En Entra: revocar todas las sesiones y tokens de actualización para que el acceso se corte al momento.
4. Retirar pertenencia a grupos cloud, asignaciones de roles y licencias (respetando la conversión del buzón a compartido si procede).
5. Detectar lo que el usuario poseía (apps, grupos, equipos) y reasignarlo al manager, enlazando con las iniciativas 1 y 3.
6. Enviar al manager un resumen de lo hecho y de lo que necesita su decisión.

Con Microsoft Entra ID Governance, los Lifecycle Workflows de tipo "leaver" cubren buena parte de estos pasos sin código propio.

### B2.7 Automatización frente a agentización

El flujo de baja es automatización de nivel 4 (actuar): los pasos están definidos, son reversibles en las primeras semanas y los dispara una fuente fiable. El agente aporta en las excepciones: un usuario que era owner único de una app crítica, o una baja que en realidad es un cambio de puesto. En esos casos propone qué hacer y espera aprobación.

### B2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD delegada | Deshabilitar y mover usuarios en las OU de empleados | Fuente de autoridad híbrida |
| `User.RevokeSessions.All` (aplicación) | Revocar sesiones | Cortar el acceso en la nube al momento |
| `GroupMember.ReadWrite.All` (aplicación) | Retirar pertenencias a grupos cloud | Quitar accesos heredados |
| `LicenseAssignment.ReadWrite.All` (aplicación) | Retirar licencias directas | Recuperar coste |
| `User-LifeCycleInfo.ReadWrite.All` (aplicación) | Leer y escribir la fecha de baja | Disparador del flujo |
| Licencia de Entra ID | Free para el runbook propio; ID Governance para Lifecycle Workflows | Elegir entre construir o usar el producto |

### B2.9 Riesgos

- **Baja disparada por error** (fecha mal introducida en RR. HH.). Mitigación: confirmación del manager 24 horas antes y deshabilitar en lugar de borrar.
- **Permisos de escritura amplios** en la identidad del flujo. Mitigación: identidad dedicada y unidades administrativas para acotar a empleados estándar, excluyendo administradores.
- **Integración con RR. HH. inexistente**. Mitigación: empezar con el ticket de baja como disparador.

### B2.10 Valor

- Cierre de acceso inmediato y completo, requisito habitual de cualquier auditoría.
- Horas de trabajo manual ahorradas en cada baja.
- Licencias recuperadas el mismo día.

## B3. Iniciativa: Altas de empleados (n.º 14 del catálogo)

Un flujo único crea la cuenta en AD a partir de los datos de RR. HH., le asigna en Entra los grupos y licencias de su perfil y le entrega un Temporary Access Pass para que registre su MFA el primer día sin contraseñas de por medio.

### B3.1 Qué hace y para qué sirve

Cuando RR. HH. registra una incorporación, un flujo crea la cuenta en AD en la OU correcta con todos sus atributos (departamento, puesto, manager, ubicación), espera a que se sincronice y en Entra la añade a los grupos que corresponden a su perfil, lo que asigna licencias y accesos. Genera un Temporary Access Pass para que el primer día registre su MFA o su passkey sin conocer ninguna contraseña, y envía al manager las instrucciones de bienvenida. Sirve para que la persona sea productiva desde el primer minuto, para que los accesos iniciales sean coherentes en lugar de copiados de un compañero, y para quitar al equipo de identidad la creación manual de cuentas.

### B3.2 Cómo se podría agentizar

El agente ayuda donde la información de RR. HH. es incompleta o ambigua. Si el puesto no encaja con ningún perfil de acceso definido, compara con personas del mismo departamento y propone un conjunto de grupos razonado («las otras cuatro personas de Tesorería tienen acceso a la app de pagos y a la carpeta de cierres») para que el manager lo confirme. Detecta incoherencias antes de crear nada: un manager que ya no está en la empresa, una fecha de incorporación pasada, un nombre que choca con una cuenta existente. Y puede responder al nuevo empleado sus dudas de acceso el primer día.

### B3.3 Pasos para hacerlo realidad

1. Definir la fuente de autoridad: aprovisionamiento entrante desde RR. HH. (conector de Workday o SuccessFactors) o aprovisionamiento entrante por API (POST /servicePrincipals/{id}/synchronization/jobs/{jobId}/bulkUpload con carga SCIM).
2. Instalar el agente de aprovisionamiento de Entra en un servidor para crear la cuenta en AD, en la OU que toque.
3. Mapear atributos: employeeId, department, jobTitle, manager, employeeHireDate, usageLocation.
4. Grupos dinámicos por departamento y puesto para licencias y accesos base.
5. Lifecycle Workflows (plantilla de incorporación): generar un Temporary Access Pass y enviarlo al responsable antes del primer día.
6. Correo de bienvenida y aviso al responsable con lo que se ha creado.

### B3.4 Qué se necesita

- Servidor Windows con el agente de aprovisionamiento de Entra.
- Graph para la carga por API: SynchronizationData-User.Upload.
- Rol Hybrid Identity Administrator para configurar el aprovisionamiento.
- Grupos dinámicos (P1).
- Licencia: P1 para el aprovisionamiento entrante; Microsoft Entra ID Governance para Lifecycle Workflows.

### B3.5 Problema

Hoy una incorporación suele empezar con un correo o un ticket incompleto, una cuenta creada a mano copiando los grupos de un compañero y una contraseña inicial enviada por un canal poco recomendable. El resultado es una persona que llega y no puede trabajar, accesos que dependen de a quién se copió y un equipo de identidad que dedica horas a una tarea idéntica cada semana.

### B3.6 Solución propuesta

1. Disparador: el alta en el sistema de RR. HH. (idealmente con aprovisionamiento entrante desde RR. HH. hacia AD) o, en su defecto, un formulario estructurado.
2. En AD, mediante Hybrid Runbook Worker: crear la cuenta en la OU correcta con nombre, departamento, puesto, manager y ubicación normalizados.
3. Esperar a la sincronización y, en Entra, incorporar a la persona a los grupos de su perfil, mejor si son grupos dinámicos basados en departamento y puesto, que asignan licencias y accesos.
4. Generar un Temporary Access Pass válido para el día de incorporación.
5. Enviar al manager el resumen y las instrucciones de bienvenida, incluido el TAP por un canal seguro.
6. Verificar al final del primer día que la persona ha registrado MFA o passkey y avisar si no.

Con Microsoft Entra ID Governance, los Lifecycle Workflows de tipo "joiner" generan el TAP y envían el correo de bienvenida sin código propio.

### B3.7 Automatización frente a agentización

La creación de la cuenta y la asignación por perfil son automatización de nivel 4: pasos definidos con una fuente fiable. El agente interviene en lo que no está definido (nivel 3): un puesto sin perfil de acceso, datos incoherentes de RR. HH. o dudas del manager. Propone los accesos comparando con compañeros del mismo equipo y espera la confirmación del manager.

### B3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD delegada | Crear usuarios solo en las OU de empleados | Fuente de autoridad híbrida |
| `UserAuthenticationMethod.ReadWrite.All` (aplicación) | Crear el Temporary Access Pass | Primer acceso sin contraseña |
| `GroupMember.ReadWrite.All` (aplicación) | Solo si no se usan grupos dinámicos | Asignar accesos de perfil |
| `User.Read.All` (aplicación) | Verificar la cuenta sincronizada | Continuar el flujo en Entra |
| Licencia de Entra ID | P1 para grupos dinámicos; ID Governance para Lifecycle Workflows | Elegir entre construir o usar el producto |

### B3.9 Riesgos

- **TAP interceptado**: quien lo tenga puede registrar sus propios métodos. Mitigación: validez corta, de un solo uso y entrega en persona o por canal verificado.
- **Perfiles de acceso demasiado amplios** por comodidad. Mitigación: revisión de perfiles con cada área y caducidad en los accesos especiales.
- **Datos de RR. HH. de baja calidad**. Mitigación: validaciones antes de crear nada y la iniciativa 16.

### B3.10 Valor

- Productividad desde el primer minuto y mejor primera impresión del nuevo empleado.
- Accesos coherentes por perfil, base de cualquier modelo de mínimo privilegio.
- Incorporación sin contraseñas, que facilita adoptar passkeys en toda la organización.

## B4. Iniciativa: Cambios de puesto (n.º 15 del catálogo)

Cuando cambia el departamento o el puesto de una persona, el flujo añade los accesos del nuevo perfil y pide al manager anterior que confirme qué accesos antiguos se retiran, con un plazo de transición.

### B4.1 Qué hace y para qué sirve

Cuando cambia el departamento o el puesto de una persona en AD, el flujo lo detecta, calcula qué accesos corresponden al nuevo perfil y cuáles al antiguo, añade los nuevos y pide al antiguo manager que confirme qué accesos anteriores deben retirarse, con un plazo de transición. Sirve para evitar la acumulación de permisos: la persona que pasó por cinco departamentos y conserva el acceso de todos, que es uno de los hallazgos más habituales de cualquier auditoría y un riesgo real si su cuenta se ve comprometida.

### B4.2 Cómo se podría agentizar

El agente interpreta el cambio, que no siempre es obvio. Distingue entre un ascenso dentro del mismo equipo (casi todo se mantiene) y un traslado a otra área (casi todo se retira), y propone qué accesos conservar durante la transición y cuáles retirar ya. Para cada acceso antiguo explica de dónde viene y si la persona lo ha usado en las últimas semanas, de modo que el manager decide con datos. También detecta cambios encubiertos, como un traslado registrado solo como cambio de manager.

### B4.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): User.Read.All y GroupMember.ReadWrite.All.
2. Detectar cambios con delta query: GET /users/delta?$select=department,jobTitle,manager, guardando el deltaLink en una Table.
3. Comparar valor anterior y nuevo; los grupos dinámicos se recalculan solos, el trabajo está en los grupos estáticos y las apps.
4. Mantener una matriz puesto a grupos y apps (Table o lista de SharePoint) para calcular qué accesos sobran.
5. Enviar al nuevo responsable la lista de accesos heredados para confirmar o retirar; retirar a los 30 días los no confirmados con Remove-MgGroupMemberByRef.
6. Opción nativa: Lifecycle Workflows de cambio de puesto y paquetes de acceso con caducidad.

### B4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: User.Read.All, GroupMember.ReadWrite.All.
- Storage Account (Table) para deltaLink y matriz de accesos.
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias si los grupos están en AD.
- Licencia: P1; Microsoft Entra ID Governance para los flujos de cambio de puesto.

### B4.5 Problema

Las altas y las bajas suelen tener un proceso; los cambios de puesto casi nunca. La persona recibe los accesos de su nuevo equipo y conserva todos los anteriores, porque nadie se acuerda de quitarlos o porque «todavía ayuda un poco a su antiguo equipo». Tras varios cambios, acumula permisos de media empresa. Es uno de los hallazgos más repetidos en auditorías y multiplica el daño si esa cuenta se ve comprometida.

### B4.6 Solución propuesta

1. Detectar a diario los cambios de departamento, puesto o manager en los usuarios (consultas delta de Graph o registros de auditoría).
2. Calcular la diferencia entre los accesos del perfil anterior y los del nuevo: grupos, paquetes de acceso, roles y aplicaciones.
3. Añadir los accesos del nuevo perfil; si se usan grupos dinámicos, esto ocurre solo.
4. Enviar al manager anterior la lista de accesos antiguos con una propuesta: retirar ya, mantener 30 días o mantener de forma justificada.
5. Al vencer el plazo, retirar lo no justificado y notificar a la persona.

Con Microsoft Entra ID Governance, los Lifecycle Workflows de tipo "mover" cubren parte de estos pasos.

### B4.7 Automatización frente a agentización

Detectar el cambio y calcular la diferencia es automatización (nivel 2). Decidir qué accesos antiguos siguen teniendo sentido requiere criterio, y ahí el agente aporta en el nivel 3: distingue un ascenso de un traslado, comprueba si cada acceso antiguo se ha usado recientemente y propone una decisión por acceso que el manager confirma. La retirada solo se ejecuta tras esa confirmación o al vencer un plazo comunicado.

### B4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Detectar cambios de atributos con consultas delta | Disparador |
| `GroupMember.ReadWrite.All` (aplicación) | Añadir y retirar pertenencias a grupos cloud | Ajustar accesos |
| `AuditLog.Read.All` (aplicación) | Uso reciente de aplicaciones | Datos para la decisión |
| Cuenta de AD delegada | Grupos de AD de las OU de empleados | Accesos que viven en AD |
| Licencia de Entra ID | P1 para grupos dinámicos; ID Governance para Lifecycle Workflows | Según la opción elegida |

### B4.9 Riesgos

- **Cortar un acceso que la persona sigue necesitando** durante la transición. Mitigación: plazo de 30 días y aviso previo.
- **Cambios mal registrados en RR. HH.** que disparan retiradas indebidas. Mitigación: confirmación del manager antes de retirar.
- **Accesos concedidos fuera de grupos** (permisos directos en carpetas o aplicaciones) que el flujo no ve. Mitigación: inventario progresivo y migración a grupos.

### B4.10 Valor

- Fin de la acumulación de permisos, uno de los riesgos más comunes y menos visibles.
- Respuesta directa a un hallazgo habitual de auditoría.
- Accesos que reflejan el puesto real de cada persona.

## B5. Iniciativa: Calidad de los datos del directorio (n.º 16 del catálogo)

Una revisión semanal detecta atributos vacíos, incoherentes o fuera de catálogo en los usuarios (manager, departamento, puesto, ubicación, teléfono) y propone la corrección a quien puede validarla, aplicándola en AD.

### B5.1 Qué hace y para qué sirve

Cada semana se revisan los atributos de todos los usuarios: manager vacío o que apunta a alguien deshabilitado, departamento, puesto o ubicación vacíos o con valores fuera del catálogo, teléfonos con formato incorrecto, nombres con mayúsculas incoherentes. Cada responsable recibe la lista de su equipo para corregir, o se corrige en origen si los datos vienen de RR. HH. Sirve porque casi todas las demás iniciativas dependen de estos datos: sin manager no hay a quién escalar, sin departamento no funcionan los grupos dinámicos ni el acceso por perfil, y sin ubicación de uso fallan las licencias.

### B5.2 Cómo se podría agentizar

El agente hace de documentalista paciente. Propone el valor correcto para cada atributo erróneo a partir de otras fuentes: el manager probable según el organigrama y los compañeros de grupo, el departamento normalizado a partir de variantes («RRHH», «Recursos humanos», «HR»), la ubicación a partir de la oficina asignada. Agrupa las correcciones en un lote que un responsable revisa y aprueba de una vez, y como los usuarios son sincronizados, el cambio se aplica en AD.

### B5.3 Pasos para hacerlo realidad

1. En el Hybrid Runbook Worker: Get-ADUser -Filter * -Properties department,title,manager,employeeID,mail,proxyAddresses,userPrincipalName.
2. Reglas: manager vacío o deshabilitado, departamento fuera del catálogo, employeeID duplicado, sufijo UPN no verificado en Entra, mail que no coincide con proxyAddresses.
3. En Entra: Get-MgUser -All -Property onPremisesProvisioningErrors y filtrar en el script los que tienen errores.
4. Publicar el informe en blob y enviarlo a RR. HH. y a cada responsable de datos; la corrección se hace en AD.
5. Capa de agente: propone el valor correcto cruzando con los datos de RR. HH. y redacta la petición de cambio.

### B5.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias (solo lectura en AD).
- Automation Account (PowerShell 7.4) con identidad administrada de sistema con Graph User.Read.All.
- Storage Account para los informes.
- Licencia: Entra ID Free.

### B5.5 Problema

Casi todas las automatizaciones dependen de que los datos del directorio sean correctos: sin manager no hay a quién escalar ni quién aprueba, sin departamento fiable no funcionan los grupos dinámicos ni los perfiles de acceso, y sin ubicación de uso fallan las licencias. Con los años, los atributos se degradan: managers que se fueron, departamentos escritos de cinco maneras, campos vacíos. Nadie es dueño de esa calidad y se corrige caso a caso cuando algo falla.

### B5.6 Solución propuesta

1. Definir el catálogo de valores válidos para departamento, puesto, oficina y país, idealmente alineado con RR. HH.
2. Cada semana, el runbook revisa todos los usuarios y señala: manager vacío o deshabilitado, valores fuera de catálogo, campos obligatorios vacíos y formatos incorrectos.
3. Propone el valor correcto cuando es deducible (por ejemplo, normalizar «RRHH» a «Recursos Humanos»).
4. Envía a cada responsable de área un lote con las correcciones de su equipo para aprobar.
5. Aplica en AD las correcciones aprobadas mediante Hybrid Runbook Worker y deja que Entra Connect las sincronice.
6. Publica un indicador de calidad del directorio (porcentaje de usuarios con datos completos y válidos).

### B5.7 Automatización frente a agentización

Las validaciones son reglas fijas (nivel 1). El agente es especialmente útil para proponer correcciones que no son una simple regla (nivel 3): deducir el manager probable a partir de los grupos y del organigrama, reconocer variantes de un mismo departamento, o detectar que una persona tiene un puesto que no encaja con su departamento. Las correcciones se aplican por lotes aprobados por una persona.

### B5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Atributos de todos los usuarios | Detectar errores |
| Cuenta de AD delegada | Escritura solo en los atributos acordados de las OU de empleados | Corregir en la fuente de autoridad |
| `Mail.Send` acotado | Mismo buzón remitente | Enviar los lotes |
| Licencia de Entra ID | Free | Atributos visibles en cualquier edición |

### B5.9 Riesgos

- **Corregir en Entra lo que AD sobrescribe**. Mitigación: aplicar siempre en AD para usuarios sincronizados.
- **Conflicto con RR. HH.** si el sistema de nómina es la fuente real de esos datos. Mitigación: acordar qué sistema manda en cada atributo.
- **Propuestas erróneas de manager**. Mitigación: aprobación por el responsable del área.

### B5.10 Valor

- Cimientos fiables para el resto de iniciativas, en especial la 2, la 6, la 14 y la 15.
- Mejores búsquedas en el directorio y organigramas correctos en Teams y Outlook.
- Un indicador de calidad que se puede seguir y mostrar.


---

[Volver al inicio](../README.md)

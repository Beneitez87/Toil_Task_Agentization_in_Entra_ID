# H. AD on-premises e híbrido

En un entorno híbrido, AD sigue siendo la fuente de autoridad de los usuarios y el lugar donde empieza buena parte del toil y de los riesgos. Estas cinco iniciativas cuidan la sincronización y la higiene de AD. Se ejecutan con Hybrid Runbook Worker en un servidor unido al dominio, con el módulo ActiveDirectory de PowerShell y cuentas con permisos delegados mínimos.

## H1. Iniciativa: Salud de la sincronización (n.º 7 del catálogo)

Una comprobación cada hora vigila que Entra Connect siga sincronizando y que no haya objetos con errores, y avisa con un diagnóstico de la causa probable y del objeto de AD que hay que corregir.

### H1.1 Qué hace y para qué sirve

Cada hora se comprueba cuándo fue la última sincronización entre AD y Entra ID y se avisa si supera un umbral, porque una sincronización detenida significa que las altas no llegan a la nube y las bajas no se aplican. También se listan los objetos con errores de sincronización (UPN o correo duplicados, atributos con formato inválido), se agrupan por tipo y se busca en ambos directorios qué otro objeto provoca el conflicto. El equipo recibe un único resumen con cada objeto, la causa y la corrección sugerida. Sirve para detectar los problemas antes de que el usuario llame y para ahorrar la investigación manual de cada error.

### H1.2 Cómo se podría agentizar

El agente hace el trabajo de diagnóstico que hoy requiere saltar entre el portal de Entra, la consola de Entra Connect y las herramientas de AD. Lee el mensaje de error, consulta los dos directorios y redacta una explicación concreta: «el correo de Juan García en AD coincide con el de un contacto creado directamente en Exchange Online; elimine el contacto o cambie su dirección». Así el técnico solo tiene que aplicar la corrección en AD, que es la fuente de autoridad. Con el tiempo, el agente puede detectar patrones (por ejemplo, que un proceso de alta de RR. HH. genera siempre el mismo error) y proponer arreglar la causa.

### H1.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Organization.Read.All y User.Read.All.
2. Get-MgOrganization -Property onPremisesLastSyncDateTime; alertar si supera 2 horas (el ciclo normal es 30 minutos).
3. Errores de sincronización: Get-MgUser -All -Property onPremisesProvisioningErrors y filtrar en el script.
4. En el servidor de Entra Connect (Hybrid Runbook Worker): Get-ADSyncScheduler (estado, modo staging) y resultados de los perfiles de ejecución.
5. Activar Entra Connect Health para alertas de agentes y exportaciones.
6. Aviso en Teams con el error y la guía de solución.

### H1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Organization.Read.All, User.Read.All.
- Hybrid Runbook Worker en el servidor de Entra Connect con una cuenta del grupo ADSyncOperators.
- Licencia: Free; P1 para Entra Connect Health.

### H1.5 Problema

En un entorno híbrido, la sincronización es la columna vertebral: si se detiene, las altas no aparecen en la nube y las bajas no se aplican. Los errores por objeto (UPN o correo duplicado, atributo con formato inválido) suelen descubrirse cuando un usuario nuevo llama porque no puede entrar. Investigar cada error exige saltar entre el portal de Entra, la consola de Entra Connect y Usuarios y equipos de AD.

### H1.6 Solución propuesta

1. Cada hora, el runbook comprueba la fecha de la última sincronización del tenant y alerta si supera un umbral (por ejemplo, 3 horas).
2. Lista los usuarios y grupos con errores de aprovisionamiento local y los agrupa por tipo de error.
3. Para cada error de duplicado, busca en Entra y en AD qué otro objeto usa el mismo valor.
4. Envía al equipo de identidad un único resumen con el objeto, la causa y la corrección sugerida en AD.
5. Opcionalmente, recoge los avisos de Microsoft Entra Connect Health para tener todo en un solo lugar.

### H1.7 Automatización frente a agentización

Detectar y agrupar errores es automatización (nivel 2). El agente encaja bien en el diagnóstico (nivel 3): interpreta el mensaje de error, consulta ambos directorios y propone la corrección concreta ("el correo de Juan García en AD duplica el de un contacto creado en Exchange Online; elimine o cambie el contacto"). La corrección la aplica una persona en AD, que es la fuente de autoridad.

### H1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Organization.Read.All` (aplicación) | Fecha de la última sincronización | Detectar sincronización detenida |
| `User.Read.All` y `Group.Read.All` (aplicación) | Errores de aprovisionamiento local por objeto | Detectar objetos con error |
| Cuenta de AD de solo lectura | Consultas mediante Hybrid Runbook Worker | Localizar el objeto en conflicto |
| Licencia de Entra ID | Free para el runbook; P1 para Entra Connect Health | Health añade alertas del propio servidor |

### H1.9 Riesgos

- **Alerta tardía** si el umbral es muy amplio. Mitigación: ajustar el umbral al ciclo real de sincronización (30 minutos por defecto).
- **Exponer datos de AD a un agente** en la nube. Mitigación: el agente recibe solo los atributos en conflicto, no el objeto completo.
- **Correcciones hechas en el lado equivocado**: cambiar en Entra un atributo que AD sobrescribe. Mitigación: las sugerencias siempre señalan AD como lugar de corrección.

### H1.10 Valor

- Las altas llegan a la nube a tiempo y las bajas se aplican de verdad.
- Diagnóstico en minutos en lugar de una investigación por error.
- Visibilidad de un componente crítico que hoy solo se mira cuando falla.

## H2. Iniciativa: Bloqueos de cuenta en AD (n.º 37 del catálogo)

Cada bloqueo de cuenta en AD se diagnostica de forma automática: se localiza el equipo o servicio que origina los fallos y el soporte recibe la causa y la solución, o se escala a seguridad si parece un ataque.

### H2.1 Qué hace y para qué sirve

Cuando una cuenta de AD se bloquea por intentos fallidos, el soporte recibe la llamada y tiene que averiguar el origen: un móvil con la contraseña antigua, una unidad de red mapeada, una tarea programada o un ataque. La iniciativa recoge los eventos de bloqueo de los controladores de dominio, identifica el equipo o servicio que origina los fallos y entrega al soporte un diagnóstico listo, con la opción de desbloquear tras verificar al usuario. Sirve para resolver en minutos una de las incidencias más repetidas del soporte y para distinguir un problema de configuración de un ataque.

### H2.2 Cómo se podría agentizar

El agente interpreta los eventos y explica la causa en lenguaje llano: «la cuenta se bloquea cada 30 minutos desde el equipo SALA-REUNIONES-3, donde hay una sesión abierta con la contraseña anterior; cierre la sesión antes de desbloquear». Si los fallos vienen de muchas cuentas o de orígenes externos, lo trata como posible ataque y lo escala a seguridad. Puede atender al propio usuario por Teams, verificar su identidad y guiarle para resolver el origen antes de desbloquear.

### H2.3 Pasos para hacerlo realidad

1. Activar la auditoría de bloqueos en los DC (evento 4740 en el PDC emulator, y 4771 y 4625).
2. Recoger esos eventos con Azure Monitor Agent y una regla de recopilación de datos hacia Log Analytics, o usar Defender for Identity.
3. KQL que muestra el equipo de origen del bloqueo (CallerComputerName del 4740).
4. Autoservicio: SSPR con escritura diferida de contraseñas y desbloqueo de cuenta (Entra Connect).
5. Agente en Teams: verifica la identidad, ejecuta Unlock-ADAccount en el Hybrid Runbook Worker y explica la causa (contraseña antigua en el móvil, unidad mapeada, etc.).

### H2.4 Qué se necesita

- Azure Monitor Agent en los DC y Log Analytics (coste de ingesta).
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias, con permiso delegado de desbloqueo (escritura de lockoutTime).
- Entra Connect con escritura diferida de contraseñas.
- Licencia: P1 para SSPR con escritura diferida.

### H2.5 Problema

Los bloqueos de cuenta son una de las llamadas más repetidas al soporte, sobre todo tras un cambio de contraseña. Desbloquear es fácil, pero si no se encuentra el origen (un móvil con la contraseña antigua, una sesión abierta en otro equipo, una tarea programada, una unidad mapeada) la cuenta vuelve a bloquearse en minutos. Buscar el origen exige revisar eventos en los controladores de dominio, y hacerlo a mano lleva tiempo. A veces, además, el bloqueo es el síntoma de un ataque.

### H2.6 Solución propuesta

1. Recoger los eventos de bloqueo y de fallo de autenticación de los controladores de dominio en Log Analytics con Azure Monitor Agent.
2. Ante cada bloqueo, identificar el equipo de origen y el tipo de fallo (Kerberos o NTLM).
3. Si el origen es un equipo de la empresa, consultar en él, mediante Hybrid Runbook Worker, sesiones, servicios, tareas programadas y credenciales guardadas con esa cuenta.
4. Entregar al soporte un diagnóstico con la causa probable y los pasos de solución.
5. Permitir el desbloqueo desde el flujo tras verificar al usuario.
6. Si los fallos vienen de muchas cuentas u orígenes desconocidos, escalar a seguridad (enlace con la iniciativa 30).

### H2.7 Automatización frente a agentización

Recoger eventos y localizar el origen es automatización (nivel 2). El agente interpreta el diagnóstico y lo explica al soporte o al propio usuario (nivel 3), distingue configuración de ataque y guía la solución. El desbloqueo sigue requiriendo verificar la identidad.

### H2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Azure Monitor Agent en los controladores de dominio | Envío de eventos de seguridad a Log Analytics | Detección |
| Cuenta de AD delegada | Leer el estado de bloqueo y desbloquear cuentas en las OU de empleados | Resolución |
| Acceso de lectura remota a equipos | Consultar sesiones, servicios y tareas | Encontrar el origen |
| Licencias | Sin licencia de Entra; coste de ingesta en Log Analytics; Defender for Identity opcional | Según el alcance |

### H2.9 Riesgos

- **Desbloquear una cuenta atacada**. Mitigación: comprobar el patrón antes de desbloquear y verificar al usuario.
- **Permisos remotos amplios** sobre los equipos. Mitigación: acceso de solo lectura y cuentas dedicadas.
- **Volumen de eventos** de los controladores de dominio. Mitigación: recoger solo los identificadores de evento necesarios.

### H2.10 Valor

- Resolución en minutos de una de las incidencias más frecuentes.
- Bloqueos que no se repiten porque se corrige la causa.
- Detección temprana de ataques contra el dominio.

## H3. Iniciativa: Equipos y cuentas obsoletos en AD (n.º 38 del catálogo)

Un proceso mensual detecta equipos y cuentas de usuario de AD sin actividad en 90 días, los deshabilita y mueve a una OU de cuarentena y, tras otro plazo, los elimina, consultando antes los casos dudosos.

### H3.1 Qué hace y para qué sirve

Cada mes se identifican en AD los equipos que no se autentican desde hace 90 días y las cuentas de usuario que no inician sesión desde hace el mismo tiempo, se deshabilitan y se mueven a una OU de cuarentena, y tras otro plazo se eliminan. Se coordina con la iniciativa 2 para los usuarios y con la 33 para los dispositivos híbridos. Sirve para reducir la superficie de ataque del dominio, mantener un inventario fiable y evitar que equipos olvidados sin parches sigan unidos al dominio.

### H3.2 Cómo se podría agentizar

El agente revisa los casos dudosos: un servidor sin autenticación reciente que en realidad está apagado por estacionalidad, una cuenta de usuario que es en realidad una cuenta de servicio, un equipo que sigue en la CMDB. Propone la decisión con su justificación y la consulta al responsable antes de eliminar. También detecta patrones, como una OU entera de equipos de una oficina cerrada, y propone una limpieza en bloque.

### H3.3 Pasos para hacerlo realidad

1. Activar la papelera de reciclaje de AD (Enable-ADOptionalFeature 'Recycle Bin Feature').
2. En el Hybrid Runbook Worker: Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -ComputersOnly y -UsersOnly (lastLogonTimestamp se replica con hasta 14 días de retraso).
3. Excluir objetos de clúster, servidores críticos y cuentas de servicio por OU o atributo.
4. Fase 1: Disable-ADAccount, Move-ADObject a la OU de obsoletos y fecha en description.
5. Fase 2, a los 90 días: Remove-ADObject -Recursive, comprobando antes BitLocker y LAPS.
6. Los equipos unidos a AD híbrido desaparecen de Entra en la siguiente sincronización.

### H3.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias, con permisos para deshabilitar, mover y borrar.
- Papelera de reciclaje de AD activada.
- Storage Account para el registro de acciones.
- Licencia: no requiere licencia de Entra.

### H3.5 Problema

AD acumula equipos retirados, servidores apagados hace años y cuentas de usuarios que ya no están. Cada objeto obsoleto es un posible punto de entrada (un equipo sin parches que sigue unido al dominio, una cuenta con contraseña antigua), distorsiona el inventario y complica cualquier migración. La limpieza se hace en campañas esporádicas porque da miedo borrar algo que se usa.

### H3.6 Solución propuesta

1. Cada mes, listar equipos y usuarios cuya última autenticación replicada supera 90 días.
2. Excluir cuentas de servicio, cuentas de emergencia y objetos marcados como excepción.
3. Contrastar los equipos con la CMDB y con Intune; los usuarios, con RR. HH. y con la iniciativa 2.
4. Deshabilitar y mover a una OU de cuarentena con la fecha anotada en la descripción.
5. Tras 60 días en cuarentena sin reclamaciones, eliminar el objeto (con la papelera de reciclaje de AD activada).
6. Informar a los responsables de cada OU de lo deshabilitado y lo eliminado.

### H3.7 Automatización frente a agentización

La detección y la cuarentena son automatización de nivel 4 sobre casos acotados y reversibles. El agente revisa los casos dudosos (nivel 3): servidores estacionales, cuentas de usuario que en realidad son de servicio, equipos que siguen en la CMDB. Propone la decisión y la consulta con el responsable antes de eliminar.

### H3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD delegada | Deshabilitar, mover y eliminar objetos solo en las OU de equipos y usuarios estándar | Limpieza |
| Papelera de reciclaje de AD | Activada en el bosque | Recuperar objetos eliminados por error |
| `Mail.Send` acotado | Mismo buzón remitente | Informar a los responsables |
| Licencias | Ninguna adicional | AD on-premises |

### H3.9 Riesgos

- **Eliminar un servidor o una cuenta de servicio** que se usa de forma esporádica. Mitigación: cuarentena de 60 días, exclusiones y consulta al responsable.
- **Atributo de última autenticación poco preciso** (se replica con retraso). Mitigación: umbral holgado de 90 días.
- **Permisos de eliminación** en la cuenta del proceso. Mitigación: delegación limitada a OU concretas, nunca a contenedores de sistema.

### H3.10 Valor

- Menor superficie de ataque en el dominio.
- Inventario de AD fiable y coherente con Entra.
- Migraciones y auditorías más sencillas.

## H4. Iniciativa: Grupos privilegiados y cuentas de riesgo en AD (n.º 39 del catálogo)

Una vigilancia continua alerta de cualquier cambio en los grupos privilegiados de AD, y una revisión semanal detecta cuentas con configuraciones de riesgo explotables por un atacante del dominio.

### H4.1 Qué hace y para qué sirve

Cada semana se revisan los miembros de los grupos privilegiados de AD (Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Backup Operators) y se comparan con una línea base aprobada, alertando de cualquier cambio en tiempo casi real. También se detectan cuentas de riesgo: contraseñas que nunca caducan, cuentas con SPN vulnerables a kerberoasting, cuentas sin preautenticación Kerberos y delegaciones sin restricción. Sirve porque el dominio sigue siendo la llave maestra de un entorno híbrido: quien controla AD acaba controlando a los usuarios sincronizados.

### H4.2 Cómo se podría agentizar

El agente explica cada hallazgo y su riesgo concreto («esta cuenta de servicio tiene un SPN y una contraseña de 2014; un atacante con cualquier usuario del dominio puede obtener su hash y descifrarla sin conexión») y propone la corrección adecuada: convertirla en gMSA, quitar el SPN, retirar la pertenencia al grupo privilegiado. Ante un cambio en un grupo privilegiado, investiga quién lo hizo y si hay un cambio autorizado, y lo escala si no lo hay.

### H4.3 Pasos para hacerlo realidad

1. En el Hybrid Runbook Worker: Get-ADGroupMember -Recursive para Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Backup Operators, Server Operators, Print Operators, DnsAdmins y Group Policy Creator Owners.
2. Comparar con la línea base en Table y revisar Get-ADUser -Filter {adminCount -eq 1}.
3. Riesgos: PasswordNeverExpires, DoesNotRequirePreAuth (AS-REP roasting), cuentas con servicePrincipalName (Kerberoasting), delegación sin restricciones (TrustedForDelegation) y contraseñas de más de un año.
4. Tiempo real: eventos 4728, 4732 y 4756 con Azure Monitor Agent, o alertas de Defender for Identity.
5. Recomendar el grupo Protected Users para administradores; opcionalmente, auditorías con PingCastle o Purple Knight.

### H4.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias (lectura).
- Log Analytics con Azure Monitor Agent en los DC, o Defender for Identity (incluido en M365 E5).
- Storage Account (Table) para la línea base.
- Licencia: no requiere licencia de Entra.

### H4.5 Problema

En un entorno híbrido, quien controla AD acaba controlando a los usuarios sincronizados con Entra. Los grupos privilegiados de AD acumulan miembros históricos, y muchas cuentas tienen configuraciones heredadas que los atacantes conocen bien: contraseñas que nunca caducan, SPN en cuentas de usuario con contraseñas débiles (kerberoasting), cuentas sin preautenticación Kerberos o delegaciones sin restricción. Nadie lo revisa de forma sistemática.

### H4.6 Solución propuesta

1. Definir la línea base de miembros de Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Server Operators, Backup Operators y Print Operators.
2. Recoger los eventos de cambio de pertenencia a grupos de seguridad y alertar en minutos de cualquier cambio en esos grupos.
3. Cada semana, comparar los miembros reales con la línea base.
4. Detectar cuentas de riesgo: contraseña que nunca caduca, SPN en cuentas de usuario, sin preautenticación Kerberos, delegación sin restricción, contraseñas con más de un año en cuentas privilegiadas y miembros de AdminSDHolder inesperados.
5. Enviar a seguridad el informe con la corrección propuesta para cada hallazgo.

### H4.7 Automatización frente a agentización

La detección de cambios y de configuraciones de riesgo es automatización (nivel 2). El agente explica cada hallazgo y su explotación en lenguaje llano y propone la corrección concreta (nivel 3). Ante un cambio en un grupo privilegiado, investiga quién lo hizo y si había un cambio autorizado. Las correcciones las aplica una persona.

### H4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD de solo lectura | Lectura de grupos y atributos de cuentas | Revisión semanal |
| Azure Monitor Agent en los controladores de dominio | Eventos de cambio de pertenencia a grupos | Alerta en minutos |
| Microsoft Defender for Identity (opcional) | Detección avanzada de ataques al dominio | Complemento |
| Licencias | Ninguna de Entra; Defender for Identity según el licenciamiento de seguridad existente | Según el alcance |

### H4.9 Riesgos

- **El propio informe es un mapa para un atacante**. Mitigación: distribución restringida y almacenamiento protegido.
- **Corregir una cuenta de servicio** puede romper una aplicación. Mitigación: correcciones planificadas con el responsable (enlace con la iniciativa 40).
- **Alertas por cambios planificados**. Mitigación: ventana de cambios y registro de autorizaciones.

### H4.10 Valor

- Protección de la llave maestra del entorno híbrido.
- Cierre de técnicas de ataque muy conocidas y muy usadas.
- Evidencia de control sobre las cuentas privilegiadas de AD.

## H5. Iniciativa: KRBTGT, LAPS y cuentas de servicio (n.º 40 del catálogo)

Un programa de higiene de secretos de AD rota la contraseña de KRBTGT de forma controlada, comprueba que Windows LAPS cubre todos los equipos y planifica la migración de las cuentas de servicio a gMSA.

### H5.1 Qué hace y para qué sirve

Tres tareas de higiene de secretos de AD que casi nunca se hacen a tiempo: rotar la contraseña de la cuenta KRBTGT de forma controlada (dos veces, con la espera de replicación entre ambas), comprobar que Windows LAPS gestiona la contraseña del administrador local de todos los equipos, e inventariar las cuentas de servicio con la antigüedad de su contraseña y su posible migración a gMSA. Se programa la rotación de KRBTGT, se informa de los equipos sin LAPS y se avisa a los responsables de las cuentas de servicio con contraseñas antiguas. Sirve para cerrar la puerta a ataques como el golden ticket o el movimiento lateral con la misma contraseña de administrador local en todos los equipos.

### H5.2 Cómo se podría agentizar

El agente planifica la rotación de KRBTGT comprobando antes la salud de la replicación entre controladores de dominio y prepara el informe de resultado. Para las cuentas de servicio, identifica en qué servidores y servicios se usan cruzando eventos de inicio de sesión, y propone un plan de migración a gMSA para cada una. Para los equipos sin LAPS, distingue entre equipos fuera de la directiva, sin el cliente o con errores, y propone la corrección. La rotación de KRBTGT siempre la aprueba una persona.

### H5.3 Pasos para hacerlo realidad

1. KRBTGT: leer PasswordLastSet con Get-ADUser krbtgt -Properties PasswordLastSet; rotar cada 180 días con el script New-KrbtgtKeys.ps1 de Microsoft (primero en simulación), dos veces y separadas más que la vida máxima del ticket (10 horas por defecto).
2. LAPS: actualizar el esquema (Update-LapsADSchema), GPO de copia en AD y Get-ADComputer -Filter * -Properties msLAPS-PasswordExpirationTime para hallar equipos sin contraseña gestionada.
3. gMSA: inventario con Get-ADServiceAccount -Filter *; localizar cuentas de servicio clásicas (usuarios con SPN y PasswordNeverExpires).
4. Migrar a gMSA: Add-KdsRootKey (una vez), New-ADServiceAccount -PrincipalsAllowedToRetrieveManagedPassword e Install-ADServiceAccount en el servidor.
5. El runbook solo informa y avisa; la rotación de KRBTGT se ejecuta a mano con aprobación.

### H5.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias (lectura).
- Domain Admins solo para la rotación de KRBTGT, activado bajo demanda.
- Windows LAPS (Windows Server 2019 o posterior, actualizaciones de abril de 2023 en adelante).
- Licencia: no requiere licencia de Entra.

### H5.5 Problema

Hay secretos de AD que casi nunca se cambian porque da miedo romper algo. La contraseña de KRBTGT, que firma todos los tickets Kerberos, lleva años sin rotarse en muchas organizaciones, lo que facilita ataques de golden ticket. Muchos equipos comparten la misma contraseña de administrador local, lo que permite el movimiento lateral. Y las cuentas de servicio tienen contraseñas antiguas que nadie se atreve a cambiar porque no se sabe dónde se usan.

### H5.6 Solución propuesta

1. **KRBTGT**: comprobar la salud de la replicación entre controladores de dominio, rotar la contraseña, esperar a que replique y al tiempo de vida máximo de los tickets, y rotarla una segunda vez. Repetir cada 6 meses o tras cualquier incidente.
2. **LAPS**: cada semana, listar los equipos sin contraseña gestionada por Windows LAPS o con la contraseña caducada, y clasificar la causa.
3. **Cuentas de servicio**: inventariar las cuentas de servicio, la antigüedad de su contraseña y dónde se usan según los eventos de inicio de sesión.
4. Priorizar la migración a gMSA de las cuentas con privilegios y contraseñas más antiguas.
5. Avisar a los responsables y seguir el avance.

### H5.7 Automatización frente a agentización

La rotación de KRBTGT y las comprobaciones de LAPS son automatización con aprobación humana previa para la rotación (nivel 3 con ejecución automática). El agente aporta en la planificación (nivel 3): comprueba la salud previa, identifica dónde se usa cada cuenta de servicio cruzando eventos y redacta el plan de migración de cada una a gMSA.

### H5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta con permiso para restablecer la contraseña de KRBTGT | Uso puntual, con aprobación y registro | Rotación |
| Cuenta de AD de solo lectura | Atributos de LAPS (sin leer las contraseñas) y de cuentas de servicio | Comprobaciones |
| Azure Monitor Agent en los controladores de dominio | Eventos de inicio de sesión de cuentas de servicio | Saber dónde se usan |
| Licencias | Ninguna adicional; Windows LAPS está integrado en las versiones actuales de Windows | AD on-premises |

### H5.9 Riesgos

- **Rotar KRBTGT dos veces seguidas** sin esperar invalida todos los tickets y provoca cortes. Mitigación: procedimiento con espera y comprobación de replicación.
- **Romper servicios al cambiar contraseñas** de cuentas de servicio. Mitigación: migración planificada con el responsable de cada aplicación.
- **Cuenta de rotación muy privilegiada**. Mitigación: uso solo bajo aprobación y con registro.

### H5.10 Valor

- Cierre de ataques de persistencia como el golden ticket.
- Fin de la contraseña de administrador local compartida.
- Cuentas de servicio con contraseñas gestionadas y rotadas de forma automática.


---

[Volver al inicio](../README.md)

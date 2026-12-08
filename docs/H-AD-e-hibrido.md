# H. AD on-premises e híbrido

En un entorno híbrido, AD sigue siendo la fuente de autoridad de los usuarios y el lugar donde empieza buena parte del toil y de los riesgos. Estas siete iniciativas cuidan la sincronización y la higiene de AD. Se ejecutan con Hybrid Runbook Worker en un servidor unido al dominio, con el módulo ActiveDirectory de PowerShell y cuentas con permisos delegados mínimos.

## H1. Iniciativa: Salud de la sincronización (n.º 54 del catálogo) 🟢

Una comprobación cada hora vigila que Entra Connect siga sincronizando y que no haya objetos con errores, y avisa con un diagnóstico de la causa probable y del objeto de AD que hay que corregir.

### H1.1 Qué hace y para qué sirve

Cada hora se comprueba cuándo fue la última sincronización entre AD y Entra ID y se avisa si supera un umbral, porque una sincronización detenida significa que las altas no llegan a la nube y las bajas no se aplican. También se listan los objetos con errores de sincronización (UPN o correo duplicados, atributos con formato inválido), se agrupan por tipo y se busca en ambos directorios qué otro objeto provoca el conflicto. El equipo recibe un único resumen con cada objeto, la causa y la corrección sugerida. Sirve para detectar los problemas antes de que el usuario llame y para ahorrar la investigación manual de cada error.

### H1.2 Cómo se podría agentizar

El agente hace el trabajo de diagnóstico que hoy requiere saltar entre el portal de Entra, la consola de Entra Connect y las herramientas de AD. Lee el mensaje de error, consulta los dos directorios y redacta una explicación concreta: «el correo de Juan García en AD coincide con el de un contacto creado directamente en Exchange Online; elimine el contacto o cambie su dirección». Así el técnico solo tiene que aplicar la corrección en AD, que es la fuente de autoridad. Con el tiempo, el agente puede detectar patrones (por ejemplo, que un proceso de alta de RR. HH. genera siempre el mismo error) y proponer arreglar la causa.

### H1.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada Organization.Read.All y User.Read.All.
3. Registrar el servidor de Entra Connect como Hybrid Runbook Worker (vía Azure Arc) para poder ejecutar comandos ADSync en local, con una cuenta del grupo ADSyncOperators y no de administrador.

**Fase 2. Comprobación de la última sincronización**

1. Runbook Test-SyncHealth cada 30 minutos: Get-MgOrganization -Property onPremisesLastSyncDateTime,onPremisesSyncEnabled.
2. Si han pasado más de 2 horas desde la última sincronización (el ciclo normal es de 30 minutos), lanzar alerta.

**Fase 3. Errores de sincronización**

1. Get-MgUser -All -Property id,userPrincipalName,onPremisesProvisioningErrors y quedarse con los que tienen errores.
2. Clasificar los errores frecuentes: atributo duplicado (proxyAddresses o userPrincipalName), UPN con dominio no verificado, valores no válidos.
3. Añadir a cada error la guía de solución (qué atributo corregir en AD y dónde).

**Fase 4. Estado del servidor**

1. En el Hybrid Runbook Worker: Get-ADSyncScheduler para ver SyncCycleEnabled, StagingModeEnabled y NextSyncCycleStartTimeInUTC.
2. Get-ADSyncRunProfileResult -NumberRequested 10 para revisar los últimos ciclos y sus errores de exportación.
3. Alertar si el programador está desactivado o el servidor está en modo staging sin que nadie lo haya planificado.

**Fase 5. Salud y avisos**

1. Instalar y activar Entra Connect Health para recibir alertas de agentes, exportaciones y umbral de borrado accidental.
2. Enviar a Teams un aviso con el error, los objetos afectados y la guía de solución.

**Fase 6. Capa de agente**

1. El agente lee el error, busca el objeto en AD y propone la corrección exacta del atributo; la aplica una persona.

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

## H2. Iniciativa: Equipos y cuentas obsoletos en AD (n.º 55 del catálogo)

Un proceso mensual detecta equipos y cuentas de usuario de AD sin actividad en 90 días, los deshabilita y mueve a una OU de cuarentena y, tras otro plazo, los elimina, consultando antes los casos dudosos.

### H2.1 Qué hace y para qué sirve

Cada mes se identifican en AD los equipos que no se autentican desde hace 90 días y las cuentas de usuario que no inician sesión desde hace el mismo tiempo, se deshabilitan y se mueven a una OU de cuarentena, y tras otro plazo se eliminan. Se coordina con la iniciativa 10 para los usuarios y con la 40 para los dispositivos híbridos. Sirve para reducir la superficie de ataque del dominio, mantener un inventario fiable y evitar que equipos olvidados sin parches sigan unidos al dominio.

### H2.2 Cómo se podría agentizar

El agente revisa los casos dudosos: un servidor sin autenticación reciente que en realidad está apagado por estacionalidad, una cuenta de usuario que es en realidad una cuenta de servicio, un equipo que sigue en la CMDB. Propone la decisión con su justificación y la consulta al responsable antes de eliminar. También detecta patrones, como una OU entera de equipos de una oficina cerrada, y propone una limpieza en bloque.

### H2.3 Pasos para hacerlo realidad

**Fase 1. Salvaguardas**

1. Activar la papelera de reciclaje de AD: Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target {bosque}.
2. Crear la OU Obsoletos con GPO restrictiva y delegar en una gMSA los permisos de deshabilitar, mover y borrar solo sobre las OU objetivo.
3. Definir exclusiones: objetos de clúster (CNO y VCO), servidores críticos y cuentas de servicio, por OU o por un atributo de exclusión.

**Fase 2. Inventario mensual**

1. Runbook en el Hybrid Runbook Worker: Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -ComputersOnly y -UsersOnly.
2. Tener en cuenta que lastLogonTimestamp se replica con hasta 14 días de retraso.
3. Aplicar las exclusiones y generar un informe por OU y responsable.

**Fase 3. Deshabilitado**

1. Tras la revisión del informe: Disable-ADAccount.
2. Move-ADObject a la OU Obsoletos y fecha en description (Set-ADObject).
3. Registrar cada acción en Log Analytics.

**Fase 4. Borrado**

1. A los 90 días en la OU Obsoletos sin reclamaciones, comprobar que la clave de BitLocker y la contraseña de LAPS ya no se necesitan.
2. Remove-ADObject -Recursive.
3. Los equipos unidos a AD híbrido desaparecen de Entra en la siguiente sincronización.

**Fase 5. Capa de agente**

1. El agente resume el informe y propone la lista mensual; la aprobación es humana.

### H2.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias, con permisos para deshabilitar, mover y borrar.
- Papelera de reciclaje de AD activada.
- Storage Account para el registro de acciones.
- Licencia: no requiere licencia de Entra.

### H2.5 Problema

AD acumula equipos retirados, servidores apagados hace años y cuentas de usuarios que ya no están. Cada objeto obsoleto es un posible punto de entrada (un equipo sin parches que sigue unido al dominio, una cuenta con contraseña antigua), distorsiona el inventario y complica cualquier migración. La limpieza se hace en campañas esporádicas porque da miedo borrar algo que se usa.

### H2.6 Solución propuesta

1. Cada mes, listar equipos y usuarios cuya última autenticación replicada supera 90 días.
2. Excluir cuentas de servicio, cuentas de emergencia y objetos marcados como excepción.
3. Contrastar los equipos con la CMDB y con Intune; los usuarios, con RR. HH. y con la iniciativa 10.
4. Deshabilitar y mover a una OU de cuarentena con la fecha anotada en la descripción.
5. Tras 60 días en cuarentena sin reclamaciones, eliminar el objeto (con la papelera de reciclaje de AD activada).
6. Informar a los responsables de cada OU de lo deshabilitado y lo eliminado.

### H2.7 Automatización frente a agentización

La detección y la cuarentena son automatización de nivel 4 sobre casos acotados y reversibles. El agente revisa los casos dudosos (nivel 3): servidores estacionales, cuentas de usuario que en realidad son de servicio, equipos que siguen en la CMDB. Propone la decisión y la consulta con el responsable antes de eliminar.

### H2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD delegada | Deshabilitar, mover y eliminar objetos solo en las OU de equipos y usuarios estándar | Limpieza |
| Papelera de reciclaje de AD | Activada en el bosque | Recuperar objetos eliminados por error |
| `Mail.Send` acotado | Mismo buzón remitente | Informar a los responsables |
| Licencias | Ninguna adicional | AD on-premises |

### H2.9 Riesgos

- **Eliminar un servidor o una cuenta de servicio** que se usa de forma esporádica. Mitigación: cuarentena de 60 días, exclusiones y consulta al responsable.
- **Atributo de última autenticación poco preciso** (se replica con retraso). Mitigación: umbral holgado de 90 días.
- **Permisos de eliminación** en la cuenta del proceso. Mitigación: delegación limitada a OU concretas, nunca a contenedores de sistema.

### H2.10 Valor

- Menor superficie de ataque en el dominio.
- Inventario de AD fiable y coherente con Entra.
- Migraciones y auditorías más sencillas.

## H3. Iniciativa: Salud de los agentes y servicios híbridos (n.º 56 del catálogo) 🟢

Vigila los componentes que unen AD con la nube (agentes de autenticación PTA, Cloud Sync, conectores de Application Proxy y la versión de Entra Connect) y avisa antes de que un agente caído o una versión sin soporte corte el servicio.

### H3.1 Qué hace y para qué sirve

Un entorno híbrido depende de varios agentes instalados en servidores propios: los de autenticación de paso (PTA), los de Cloud Sync, los conectores de Application Proxy y el propio Entra Connect, que tiene versiones con fecha de fin de soporte. Si un agente se cae y no hay redundancia, los usuarios no pueden iniciar sesión o las aplicaciones publicadas dejan de responder. Esta iniciativa comprueba cada día el estado de todos esos agentes, que haya al menos dos activos por función, que las versiones estén soportadas y que los certificados de los agentes no caduquen. Sirve para evitar caídas de inicio de sesión que afectan a toda la empresa.

### H3.2 Cómo se podría agentizar

El agente diagnostica la causa probable de un agente inactivo (servidor apagado, servicio parado, problema de red o proxy, certificado caducado) a partir del estado y los registros del servidor, y propone la corrección. Planifica las actualizaciones de versión con su ventana.

### H3.3 Pasos para hacerlo realidad

**Fase 1. Permisos y servidores**

1. Conceder a la identidad administrada Directory.Read.All y, para las API de agentes en beta, OnPremisesPublishingProfiles.ReadWrite.All (solo se usa para leer).
2. Registrar los servidores de agentes como Hybrid Runbook Workers (vía Azure Arc) o, al menos, instalar Azure Monitor Agent para leer sus eventos.

**Fase 2. Estado de los agentes**

1. Autenticación de paso: `Invoke-MgGraphRequest -Uri "beta/onPremisesPublishingProfiles/passthroughAuthentication/agentGroups?$expand=agents"` y comprobar que hay al menos dos agentes en estado activo.
2. Application Proxy: `beta/onPremisesPublishingProfiles/applicationProxy/connectorGroups?$expand=members` y comprobar al menos dos conectores activos por grupo.
3. Cloud Sync: `beta/onPremisesPublishingProfiles/provisioning/agents` y estado de los trabajos de sincronización.
4. Entra Connect: estado de la última sincronización (iniciativa H1) y alertas de Entra Connect Health.

**Fase 3. Versiones**

1. En cada servidor, leer la versión instalada del agente (por ejemplo, la versión de archivo del ejecutable del servicio) desde el Hybrid Runbook Worker.
2. Comparar con la página de historial de versiones de Microsoft y con las fechas de fin de soporte de Entra Connect.
3. Comprobar que la actualización automática está habilitada donde se admite.

**Fase 4. Avisos**

1. Aviso inmediato si una función queda con un solo agente activo o ninguno.
2. Aviso mensual de versiones próximas a fin de soporte, con la fecha.

**Fase 5. Capa de agente**

1. El agente diagnostica la causa de cada agente inactivo y propone la corrección.
2. Planifica las actualizaciones con el responsable de los servidores.

### H3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Directory.Read.All y acceso a las API beta de onPremisesPublishingProfiles.
- Hybrid Runbook Worker o Azure Monitor Agent en los servidores de agentes.
- Entra Connect Health.
- Licencia: P1 (Application Proxy y Connect Health).

### H3.5 Problema

Los agentes híbridos se instalan una vez y se olvidan. Cuando uno cae y era el único activo, nadie puede iniciar sesión o las aplicaciones publicadas dejan de responder, y la causa se busca bajo presión.

### H3.6 Solución propuesta

1. Comprobar cada día el estado de todos los agentes híbridos.
2. Garantizar redundancia por función.
3. Vigilar versiones y fin de soporte.
4. Diagnosticar y corregir los agentes caídos.

### H3.7 Automatización frente a agentización

La comprobación y los avisos son automatización (nivel 2). El diagnóstico de causas es agentizable.

### H3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph Directory.Read.All y APIs de publicación local | Lectura del estado de agentes | Vigilancia |
| Hybrid Runbook Worker | Lectura en los servidores | Versiones y diagnóstico |
| Licencias | P1 | Application Proxy y Connect Health |

### H3.9 Riesgos

- **APIs en beta que cambian**. Mitigación: aislar las llamadas en un módulo y revisarlas con los cambios de Microsoft (iniciativa G3).
- **Permiso de escritura en APIs de publicación**. Mitigación: el runbook solo lee y se registra cada llamada.
- **Servidores sin acceso de gestión**. Mitigación: Azure Arc como requisito.

### H3.10 Valor

- Sin caídas de inicio de sesión por agentes olvidados.
- Redundancia comprobada a diario.
- Versiones siempre soportadas.

## H4. Iniciativa: Copia, cambios e higiene de las directivas de grupo (n.º 57 del catálogo)

Hace copia diaria de todas las GPO, detecta y explica cada cambio, y localiza las GPO sin vincular, vacías o con permisos incorrectos.

### H4.1 Qué hace y para qué sirve

Las directivas de grupo siguen configurando la seguridad de todos los equipos del dominio, y un cambio erróneo o malicioso se propaga a miles de equipos en minutos. Aun así, muchas organizaciones no tienen copia de las GPO ni saben quién cambió qué. Esta iniciativa hace copia diaria de todas las GPO, guarda sus informes en Git para ver las diferencias, alerta de cada cambio con quién lo hizo y revisa la higiene: GPO sin vincular, vacías, deshabilitadas o con permisos que impiden su aplicación. Sirve para poder deshacer un cambio en minutos y para que el inventario de GPO no crezca sin control.

### H4.2 Cómo se podría agentizar

El agente explica cada cambio de GPO en lenguaje claro (qué configuración cambió, a qué equipos afecta y si reduce la seguridad) para que el responsable decida si es legítimo. También propone qué GPO se pueden consolidar o retirar.

### H4.3 Pasos para hacerlo realidad

**Fase 1. Preparar**

1. Hybrid Runbook Worker con las herramientas de administración de directivas de grupo (módulo GroupPolicy) y una gMSA con permiso de lectura sobre todas las GPO.
2. Repositorio Git privado para los informes y contenedor de Storage con inmutabilidad para las copias.

**Fase 2. Copia diaria**

1. `Backup-GPO -All -Path {carpetaTemporal}` y subir la carpeta comprimida al contenedor.
2. `Get-GPOReport -All -ReportType Xml` y guardar un fichero por GPO en el repositorio; el commit diario muestra las diferencias.

**Fase 3. Detección de cambios**

1. GPO cuyo `ModificationTime` (de `Get-GPO -All`) es posterior a la última copia.
2. Quién lo hizo: auditoría de cambios en el servicio de directorio en los controladores de dominio (evento 5136 sobre objetos `groupPolicyContainer`), recogida con Azure Monitor Agent.
3. Aviso a Teams con la GPO, el autor y el diff del informe.

**Fase 4. Higiene mensual**

1. GPO sin vincular: GPO cuyo informe XML no tiene `LinksTo`.
2. GPO vacías o con ambas partes (usuario y equipo) deshabilitadas.
3. GPO sin permiso de lectura para Authenticated Users o Domain Computers, que no se aplican.
4. Informe al responsable de AD con la propuesta de retirada.

**Fase 5. Restauración**

1. Procedimiento documentado y probado: `Restore-GPO -Name {nombre} -Path {copia}` desde la copia del día anterior.

**Fase 6. Capa de agente**

1. El agente explica cada cambio y su impacto de seguridad.
2. Propone consolidaciones y retiradas; las decide el responsable de AD.

### H4.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo de lectura sobre las GPO.
- Módulo GroupPolicy (RSAT).
- Azure Monitor Agent en los controladores de dominio para el evento 5136.
- Repositorio Git y Storage Account con inmutabilidad.
- Licencia: no requiere licencia de Entra.

### H4.5 Problema

Sin copia ni historial de las GPO, un cambio erróneo es difícil de deshacer y un cambio malicioso es difícil de detectar. Con los años se acumulan cientos de GPO sin vincular o vacías que nadie entiende.

### H4.6 Solución propuesta

1. Copia diaria de todas las GPO.
2. Historial de cambios en Git con autor.
3. Alerta y explicación de cada cambio.
4. Revisión mensual de higiene.

### H4.7 Automatización frente a agentización

La copia, el historial y la detección son automatización (nivel 1 y 2). La explicación de cada cambio es agentizable. La restauración y la retirada son decisiones humanas.

### H4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Lectura de GPO | gMSA con permiso de lectura | Copia e informes |
| Auditoría en los DC | Evento 5136 | Autor del cambio |
| Edición de GPO | Solo para restaurar, con aprobación | Restauración |
| Licencias | Ninguna de Entra | AD on-premises |

### H4.9 Riesgos

- **Copias con información sensible**: las GPO pueden contener rutas y configuraciones internas. Mitigación: repositorio privado y acceso restringido.
- **Restaurar una GPO equivocada**. Mitigación: procedimiento probado y aprobación.
- **Auditoría no habilitada**. Mitigación: habilitar la auditoría de cambios en el servicio de directorio como requisito.

### H4.10 Valor

- Cualquier GPO restaurable en minutos.
- Cada cambio con autor y explicación.
- Inventario de GPO limpio.

## H5. Iniciativa: Bloqueos de cuenta en AD (n.º 58 del catálogo)

Cada bloqueo de cuenta en AD se diagnostica de forma automática: se localiza el equipo o servicio que origina los fallos y el soporte recibe la causa y la solución, o se escala a seguridad si parece un ataque.

### H5.1 Qué hace y para qué sirve

Cuando una cuenta de AD se bloquea por intentos fallidos, el soporte recibe la llamada y tiene que averiguar el origen: un móvil con la contraseña antigua, una unidad de red mapeada, una tarea programada o un ataque. La iniciativa recoge los eventos de bloqueo de los controladores de dominio, identifica el equipo o servicio que origina los fallos y entrega al soporte un diagnóstico listo, con la opción de desbloquear tras verificar al usuario. Sirve para resolver en minutos una de las incidencias más repetidas del soporte y para distinguir un problema de configuración de un ataque.

### H5.2 Cómo se podría agentizar

El agente interpreta los eventos y explica la causa en lenguaje llano: «la cuenta se bloquea cada 30 minutos desde el equipo SALA-REUNIONES-3, donde hay una sesión abierta con la contraseña anterior; cierre la sesión antes de desbloquear». Si los fallos vienen de muchas cuentas o de orígenes externos, lo trata como posible ataque y lo escala a seguridad. Puede atender al propio usuario por Teams, verificar su identidad y guiarle para resolver el origen antes de desbloquear.

### H5.3 Pasos para hacerlo realidad

**Fase 1. Auditoría en los controladores de dominio**

1. GPO de auditoría avanzada en la OU Domain Controllers: Account Management (User Account Management) para el evento 4740, y Account Logon (Kerberos Authentication Service) para el 4771, más Logon para el 4625.
2. Comprobar en el PDC emulator (Get-ADDomain | Select PDCEmulator) que el evento 4740 aparece.

**Fase 2. Recogida de eventos**

1. Conectar los DC a Azure Arc e instalar Azure Monitor Agent.
2. Crear una regla de recopilación de datos con consulta XPath para los eventos 4740, 4771 y 4625 hacia Log Analytics.
3. Alternativa: Microsoft Defender for Identity, que ya recoge y correlaciona estos eventos.

**Fase 3. Diagnóstico automático**

1. Consulta KQL sobre SecurityEvent | where EventID == 4740 para obtener la cuenta y CallerComputerName (equipo de origen del bloqueo).
2. Cruzar con 4771 y 4625 para ver la frecuencia y el tipo de intento.
3. Catálogo de causas frecuentes por origen: móvil con contraseña antigua, unidad mapeada, tarea programada o servicio con credenciales guardadas.

**Fase 4. Autoservicio**

1. Activar SSPR con escritura diferida de contraseñas y la opción de desbloquear la cuenta sin restablecer en Entra Connect.
2. Comunicar a los usuarios el enlace de autoservicio (aka.ms/sspr).

**Fase 5. Capa de agente**

1. Agente de Copilot Studio en Teams: verifica la identidad del usuario (MFA o aprobación del responsable).
2. Llama a un runbook en el Hybrid Runbook Worker que ejecuta Unlock-ADAccount con una gMSA delegada solo para desbloquear en las OU de usuarios.
3. Explica al usuario la causa probable y cómo evitarla.
4. Medir los tickets de desbloqueo antes y después.

### H5.4 Qué se necesita

- Azure Monitor Agent en los DC y Log Analytics (coste de ingesta).
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias, con permiso delegado de desbloqueo (escritura de lockoutTime).
- Entra Connect con escritura diferida de contraseñas.
- Licencia: P1 para SSPR con escritura diferida.

### H5.5 Problema

Los bloqueos de cuenta son una de las llamadas más repetidas al soporte, sobre todo tras un cambio de contraseña. Desbloquear es fácil, pero si no se encuentra el origen (un móvil con la contraseña antigua, una sesión abierta en otro equipo, una tarea programada, una unidad mapeada) la cuenta vuelve a bloquearse en minutos. Buscar el origen exige revisar eventos en los controladores de dominio, y hacerlo a mano lleva tiempo. A veces, además, el bloqueo es el síntoma de un ataque.

### H5.6 Solución propuesta

1. Recoger los eventos de bloqueo y de fallo de autenticación de los controladores de dominio en Log Analytics con Azure Monitor Agent.
2. Ante cada bloqueo, identificar el equipo de origen y el tipo de fallo (Kerberos o NTLM).
3. Si el origen es un equipo de la empresa, consultar en él, mediante Hybrid Runbook Worker, sesiones, servicios, tareas programadas y credenciales guardadas con esa cuenta.
4. Entregar al soporte un diagnóstico con la causa probable y los pasos de solución.
5. Permitir el desbloqueo desde el flujo tras verificar al usuario.
6. Si los fallos vienen de muchas cuentas u orígenes desconocidos, escalar a seguridad (enlace con la iniciativa 42).

### H5.7 Automatización frente a agentización

Recoger eventos y localizar el origen es automatización (nivel 2). El agente interpreta el diagnóstico y lo explica al soporte o al propio usuario (nivel 3), distingue configuración de ataque y guía la solución. El desbloqueo sigue requiriendo verificar la identidad.

### H5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Azure Monitor Agent en los controladores de dominio | Envío de eventos de seguridad a Log Analytics | Detección |
| Cuenta de AD delegada | Leer el estado de bloqueo y desbloquear cuentas en las OU de empleados | Resolución |
| Acceso de lectura remota a equipos | Consultar sesiones, servicios y tareas | Encontrar el origen |
| Licencias | Sin licencia de Entra; coste de ingesta en Log Analytics; Defender for Identity opcional | Según el alcance |

### H5.9 Riesgos

- **Desbloquear una cuenta atacada**. Mitigación: comprobar el patrón antes de desbloquear y verificar al usuario.
- **Permisos remotos amplios** sobre los equipos. Mitigación: acceso de solo lectura y cuentas dedicadas.
- **Volumen de eventos** de los controladores de dominio. Mitigación: recoger solo los identificadores de evento necesarios.

### H5.10 Valor

- Resolución en minutos de una de las incidencias más frecuentes.
- Bloqueos que no se repiten porque se corrige la causa.
- Detección temprana de ataques contra el dominio.

## H6. Iniciativa: Grupos privilegiados y cuentas de riesgo en AD (n.º 59 del catálogo)

Una vigilancia continua alerta de cualquier cambio en los grupos privilegiados de AD, y una revisión semanal detecta cuentas con configuraciones de riesgo explotables por un atacante del dominio.

### H6.1 Qué hace y para qué sirve

Cada semana se revisan los miembros de los grupos privilegiados de AD (Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Backup Operators) y se comparan con una línea base aprobada, alertando de cualquier cambio en tiempo casi real. También se detectan cuentas de riesgo: contraseñas que nunca caducan, cuentas con SPN vulnerables a kerberoasting, cuentas sin preautenticación Kerberos y delegaciones sin restricción. Sirve porque el dominio sigue siendo la llave maestra de un entorno híbrido: quien controla AD acaba controlando a los usuarios sincronizados.

### H6.2 Cómo se podría agentizar

El agente explica cada hallazgo y su riesgo concreto («esta cuenta de servicio tiene un SPN y una contraseña de 2014; un atacante con cualquier usuario del dominio puede obtener su hash y descifrarla sin conexión») y propone la corrección adecuada: convertirla en gMSA, quitar el SPN, retirar la pertenencia al grupo privilegiado. Ante un cambio en un grupo privilegiado, investiga quién lo hizo y si hay un cambio autorizado, y lo escala si no lo hay.

### H6.3 Pasos para hacerlo realidad

**Fase 1. Línea base**

1. Runbook en el Hybrid Runbook Worker con una cuenta de solo lectura: Get-ADGroupMember -Recursive para Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Backup Operators, Server Operators, Print Operators, DnsAdmins y Group Policy Creator Owners.
2. Guardar la foto en la tabla PrivilegedGroupsBaseline de Storage y aprobarla con el responsable de AD.

**Fase 2. Comparación diaria**

1. Comparar la foto del día con la línea base: altas y bajas en cada grupo.
2. Revisar Get-ADUser -Filter {adminCount -eq 1} para encontrar cuentas que fueron privilegiadas y conservan el atributo.

**Fase 3. Riesgos de configuración**

1. Cuentas privilegiadas con PasswordNeverExpires.
2. Cuentas con DoesNotRequirePreAuth (expuestas a AS-REP roasting).
3. Cuentas de usuario con servicePrincipalName (expuestas a Kerberoasting).
4. Equipos o cuentas con delegación sin restricciones (TrustedForDelegation).
5. Contraseñas de cuentas privilegiadas con más de un año.

**Fase 4. Tiempo real**

1. Recoger los eventos 4728, 4732 y 4756 (alta en grupos de seguridad) con Azure Monitor Agent, o usar las alertas de Defender for Identity.
2. Alerta inmediata a Teams si el grupo afectado es privilegiado.

**Fase 5. Endurecimiento y capa de agente**

1. Recomendar el grupo Protected Users para administradores y un modelo de niveles (tiering).
2. Opcional: auditoría periódica con PingCastle o Purple Knight.
3. El agente prioriza los hallazgos y redacta el plan de corrección.

### H6.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias (lectura).
- Log Analytics con Azure Monitor Agent en los DC, o Defender for Identity (incluido en M365 E5).
- Storage Account (Table) para la línea base.
- Licencia: no requiere licencia de Entra.

### H6.5 Problema

En un entorno híbrido, quien controla AD acaba controlando a los usuarios sincronizados con Entra. Los grupos privilegiados de AD acumulan miembros históricos, y muchas cuentas tienen configuraciones heredadas que los atacantes conocen bien: contraseñas que nunca caducan, SPN en cuentas de usuario con contraseñas débiles (kerberoasting), cuentas sin preautenticación Kerberos o delegaciones sin restricción. Nadie lo revisa de forma sistemática.

### H6.6 Solución propuesta

1. Definir la línea base de miembros de Domain Admins, Enterprise Admins, Schema Admins, Administrators, Account Operators, Server Operators, Backup Operators y Print Operators.
2. Recoger los eventos de cambio de pertenencia a grupos de seguridad y alertar en minutos de cualquier cambio en esos grupos.
3. Cada semana, comparar los miembros reales con la línea base.
4. Detectar cuentas de riesgo: contraseña que nunca caduca, SPN en cuentas de usuario, sin preautenticación Kerberos, delegación sin restricción, contraseñas con más de un año en cuentas privilegiadas y miembros de AdminSDHolder inesperados.
5. Enviar a seguridad el informe con la corrección propuesta para cada hallazgo.

### H6.7 Automatización frente a agentización

La detección de cambios y de configuraciones de riesgo es automatización (nivel 2). El agente explica cada hallazgo y su explotación en lenguaje llano y propone la corrección concreta (nivel 3). Ante un cambio en un grupo privilegiado, investiga quién lo hizo y si había un cambio autorizado. Las correcciones las aplica una persona.

### H6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta de AD de solo lectura | Lectura de grupos y atributos de cuentas | Revisión semanal |
| Azure Monitor Agent en los controladores de dominio | Eventos de cambio de pertenencia a grupos | Alerta en minutos |
| Microsoft Defender for Identity (opcional) | Detección avanzada de ataques al dominio | Complemento |
| Licencias | Ninguna de Entra; Defender for Identity según el licenciamiento de seguridad existente | Según el alcance |

### H6.9 Riesgos

- **El propio informe es un mapa para un atacante**. Mitigación: distribución restringida y almacenamiento protegido.
- **Corregir una cuenta de servicio** puede romper una aplicación. Mitigación: correcciones planificadas con el responsable (enlace con la iniciativa 60).
- **Alertas por cambios planificados**. Mitigación: ventana de cambios y registro de autorizaciones.

### H6.10 Valor

- Protección de la llave maestra del entorno híbrido.
- Cierre de técnicas de ataque muy conocidas y muy usadas.
- Evidencia de control sobre las cuentas privilegiadas de AD.

## H7. Iniciativa: KRBTGT, LAPS y cuentas de servicio (n.º 60 del catálogo)

Un programa de higiene de secretos de AD rota la contraseña de KRBTGT de forma controlada, comprueba que Windows LAPS cubre todos los equipos y planifica la migración de las cuentas de servicio a gMSA.

### H7.1 Qué hace y para qué sirve

Tres tareas de higiene de secretos de AD que casi nunca se hacen a tiempo: rotar la contraseña de la cuenta KRBTGT de forma controlada (dos veces, con la espera de replicación entre ambas), comprobar que Windows LAPS gestiona la contraseña del administrador local de todos los equipos, e inventariar las cuentas de servicio con la antigüedad de su contraseña y su posible migración a gMSA. Se programa la rotación de KRBTGT, se informa de los equipos sin LAPS y se avisa a los responsables de las cuentas de servicio con contraseñas antiguas. Sirve para cerrar la puerta a ataques como el golden ticket o el movimiento lateral con la misma contraseña de administrador local en todos los equipos.

### H7.2 Cómo se podría agentizar

El agente planifica la rotación de KRBTGT comprobando antes la salud de la replicación entre controladores de dominio y prepara el informe de resultado. Para las cuentas de servicio, identifica en qué servidores y servicios se usan cruzando eventos de inicio de sesión, y propone un plan de migración a gMSA para cada una. Para los equipos sin LAPS, distingue entre equipos fuera de la directiva, sin el cliente o con errores, y propone la corrección. La rotación de KRBTGT siempre la aprueba una persona.

### H7.3 Pasos para hacerlo realidad

**Fase 1. KRBTGT**

1. Runbook mensual de solo lectura: Get-ADUser krbtgt -Properties PasswordLastSet.
2. Avisar si han pasado más de 180 días.
3. Rotación manual con aprobación: descargar el script New-KrbtgtKeys.ps1 de Microsoft y ejecutarlo primero en modo simulación.
4. Primera rotación, esperar más que la vida máxima del ticket (10 horas por defecto) y comprobar la replicación, y después la segunda rotación.

**Fase 2. Windows LAPS**

1. Actualizar el esquema con Update-LapsADSchema y dar permisos al equipo con Set-LapsADComputerSelfPermission en las OU de equipos.
2. GPO de Windows LAPS con copia de la contraseña en AD (o en Entra para equipos unidos a Entra), complejidad y rotación.
3. Runbook: Get-ADComputer -Filter \* -Properties msLAPS-PasswordExpirationTime para detectar equipos sin contraseña gestionada.
4. Avisar al equipo de puesto de trabajo con la lista.

**Fase 3. Inventario de cuentas de servicio**

1. Get-ADServiceAccount -Filter \* para listar las gMSA existentes.
2. Localizar cuentas de servicio clásicas: usuarios con servicePrincipalName y PasswordNeverExpires.
3. Priorizar su migración por riesgo.

**Fase 4. Migración a gMSA**

1. Crear la clave raíz KDS una sola vez: Add-KdsRootKey.
2. New-ADServiceAccount -PrincipalsAllowedToRetrieveManagedPassword con el grupo de servidores que la usarán.
3. Install-ADServiceAccount y Test-ADServiceAccount en el servidor y cambiar el servicio a la gMSA.
4. Deshabilitar la cuenta clásica tras un periodo de prueba.

**Fase 5. Capa de agente**

1. El runbook solo informa y avisa; la rotación de KRBTGT y las migraciones las ejecuta una persona con aprobación.
2. El agente prepara el plan de migración de cada cuenta de servicio con sus dependencias.

### H7.4 Qué se necesita

- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias (lectura).
- Domain Admins solo para la rotación de KRBTGT, activado bajo demanda.
- Windows LAPS (Windows Server 2019 o posterior, actualizaciones de abril de 2023 en adelante).
- Licencia: no requiere licencia de Entra.

### H7.5 Problema

Hay secretos de AD que casi nunca se cambian porque da miedo romper algo. La contraseña de KRBTGT, que firma todos los tickets Kerberos, lleva años sin rotarse en muchas organizaciones, lo que facilita ataques de golden ticket. Muchos equipos comparten la misma contraseña de administrador local, lo que permite el movimiento lateral. Y las cuentas de servicio tienen contraseñas antiguas que nadie se atreve a cambiar porque no se sabe dónde se usan.

### H7.6 Solución propuesta

1. **KRBTGT**: comprobar la salud de la replicación entre controladores de dominio, rotar la contraseña, esperar a que replique y al tiempo de vida máximo de los tickets, y rotarla una segunda vez. Repetir cada 6 meses o tras cualquier incidente.
2. **LAPS**: cada semana, listar los equipos sin contraseña gestionada por Windows LAPS o con la contraseña caducada, y clasificar la causa.
3. **Cuentas de servicio**: inventariar las cuentas de servicio, la antigüedad de su contraseña y dónde se usan según los eventos de inicio de sesión.
4. Priorizar la migración a gMSA de las cuentas con privilegios y contraseñas más antiguas.
5. Avisar a los responsables y seguir el avance.

### H7.7 Automatización frente a agentización

La rotación de KRBTGT y las comprobaciones de LAPS son automatización con aprobación humana previa para la rotación (nivel 3 con ejecución automática). El agente aporta en la planificación (nivel 3): comprueba la salud previa, identifica dónde se usa cada cuenta de servicio cruzando eventos y redacta el plan de migración de cada una a gMSA.

### H7.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Cuenta con permiso para restablecer la contraseña de KRBTGT | Uso puntual, con aprobación y registro | Rotación |
| Cuenta de AD de solo lectura | Atributos de LAPS (sin leer las contraseñas) y de cuentas de servicio | Comprobaciones |
| Azure Monitor Agent en los controladores de dominio | Eventos de inicio de sesión de cuentas de servicio | Saber dónde se usan |
| Licencias | Ninguna adicional; Windows LAPS está integrado en las versiones actuales de Windows | AD on-premises |

### H7.9 Riesgos

- **Rotar KRBTGT dos veces seguidas** sin esperar invalida todos los tickets y provoca cortes. Mitigación: procedimiento con espera y comprobación de replicación.
- **Romper servicios al cambiar contraseñas** de cuentas de servicio. Mitigación: migración planificada con el responsable de cada aplicación.
- **Cuenta de rotación muy privilegiada**. Mitigación: uso solo bajo aprobación y con registro.

### H7.10 Valor

- Cierre de ataques de persistencia como el golden ticket.
- Fin de la contraseña de administrador local compartida.
- Cuentas de servicio con contraseñas gestionadas y rotadas de forma automática.


---

[Volver al inicio](../README.md)

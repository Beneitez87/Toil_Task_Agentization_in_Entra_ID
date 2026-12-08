# F. Protección y respuesta

Prevenir no basta: hay que detectar a tiempo y responder con criterio. Estas ocho iniciativas convierten las señales que Entra ya genera en investigaciones rápidas y en mejoras continuas de la postura de seguridad.

## F1. Iniciativa: Recomendaciones de Entra y Secure Score (n.º 39 del catálogo)

Cada semana se recogen las recomendaciones de Entra y la puntuación de Secure Score en identidad, se asigna cada recomendación abierta a un responsable con fecha y se publica la evolución para el equipo y para dirección.

### F1.1 Qué hace y para qué sirve

Entra genera recomendaciones de configuración y Microsoft Secure Score puntúa la postura de seguridad de identidad. La iniciativa recoge cada semana ambos, detecta recomendaciones nuevas o que han empeorado, asigna cada una a un responsable con fecha y muestra la evolución de la puntuación en el tiempo. Sirve para convertir una lista que nadie mira en un plan de mejora continuo, con responsables y avance medible, y para poder explicar a dirección cómo evoluciona la seguridad de identidad.

### F1.2 Cómo se podría agentizar

El agente prioriza las recomendaciones según el contexto de la empresa, no solo según la puntuación que dan: explica qué riesgo cubre cada una, qué impacto tendría en los usuarios aplicarla y cuánto esfuerzo requiere. Redacta el plan de cada recomendación con los pasos concretos y relaciona las que ya cubre alguna de estas iniciativas. También prepara el resumen mensual para dirección en lenguaje no técnico.

### F1.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada DirectoryRecommendations.Read.All y SecurityEvents.Read.All.
3. Crear en la Storage Account la tabla RecommendationsSnapshot.

**Fase 2. Recogida semanal**

1. Runbook Get-IdentityPosture: Invoke-MgGraphRequest -Uri "beta/directory/recommendations" para las recomendaciones de Entra.
2. Get-MgSecuritySecureScore -Top 1 para la puntuación actual y Get-MgSecuritySecureScoreControlProfile filtrando controlCategory Identity.
3. Guardar la foto de la semana en la tabla.

**Fase 3. Comparación**

1. Comparar con la semana anterior: recomendaciones nuevas, recomendaciones cerradas y controles cuya puntuación ha bajado.
2. Calcular el impacto (puntos de Secure Score) de cada recomendación abierta.

**Fase 4. Seguimiento del trabajo**

1. Crear un elemento de trabajo por recomendación nueva mediante la API de Azure DevOps (con token en Key Vault) o de Planner (Tasks.ReadWrite.All).
2. Asignar un responsable según la categoría (identidad, aplicaciones, dispositivos).
3. Cerrar el elemento cuando la recomendación desaparece.

**Fase 5. Informe y capa de agente**

1. Correo semanal al responsable de identidad con la evolución de la puntuación.
2. Azure OpenAI prioriza las recomendaciones por impacto y esfuerzo y redacta el plan de la semana.

### F1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: DirectoryRecommendations.Read.All, SecurityEvents.Read.All.
- Storage Account (Table).
- Licencia: Free (algunas recomendaciones solo aparecen con P1 o P2).

### F1.5 Problema

Entra y Microsoft Secure Score ofrecen una lista viva de mejoras de seguridad recomendadas, con su impacto en la puntuación. La mayoría de las organizaciones la miran de vez en cuando, aplican lo fácil y dejan el resto sin dueño. No hay seguimiento de qué recomendaciones aparecen, cuáles empeoran ni quién se ocupa de cada una, y a dirección le llega una cifra sin contexto.

### F1.6 Solución propuesta

1. Cada semana, el runbook descarga las recomendaciones de Entra y los controles de identidad de Secure Score.
2. Compara con la semana anterior: recomendaciones nuevas, resueltas y empeoradas.
3. Crea o actualiza una tarea por recomendación abierta en la herramienta del equipo (Planner, Azure DevOps o el gestor de tickets), con responsable y fecha.
4. Marca las recomendaciones que ya cubre alguna iniciativa de este catálogo.
5. Publica un panel con la evolución de la puntuación y envía un resumen mensual a dirección.

### F1.7 Automatización frente a agentización

Recoger, comparar y crear tareas es automatización (nivel 2). El agente prioriza y explica (nivel 3): ordena las recomendaciones por el riesgo real para la empresa, estima el impacto en los usuarios y el esfuerzo, redacta el plan de cada una y prepara el resumen para dirección en lenguaje no técnico.

### F1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `DirectoryRecommendations.Read.All` (aplicación) | Recomendaciones de Entra | Lista de mejoras |
| `SecurityEvents.Read.All` (aplicación) | Microsoft Secure Score y sus controles | Puntuación y evolución |
| Permiso en la herramienta de tareas | Crear y actualizar tareas | Seguimiento |
| Licencia de Entra ID | Free; algunas recomendaciones solo aparecen con P1 o P2 | Según las funciones del tenant |

### F1.9 Riesgos

- **Perseguir la puntuación en lugar de la seguridad**. Mitigación: priorizar por riesgo, no por puntos.
- **Recomendaciones que no aplican** a la empresa. Mitigación: marcarlas como aceptadas con justificación documentada.
- **Tareas sin dueño real**. Mitigación: revisión mensual del avance con los responsables.

### F1.10 Valor

- Un plan de mejora continuo con responsables y fechas.
- Una forma clara de explicar a dirección la evolución de la seguridad de identidad.
- Conexión visible entre este catálogo de iniciativas y la mejora de la puntuación.

## F2. Iniciativa: Dispositivos obsoletos o sospechosos (n.º 40 del catálogo)

Un proceso mensual detecta los dispositivos registrados en Entra sin actividad en 90 días, los deshabilita y después los elimina de forma coordinada con Intune y AD, y una alerta avisa de registros de dispositivos sospechosos.

### F2.1 Qué hace y para qué sirve

Con los años, Entra acumula miles de dispositivos registrados que ya no existen: portátiles retirados, móviles cambiados, máquinas virtuales borradas. La iniciativa detecta cada mes los dispositivos sin actividad en 90 días, los deshabilita y, tras otro plazo, los elimina, coordinándose con Intune y con AD para los dispositivos unidos de forma híbrida. También alerta de registros sospechosos, como un usuario que registra muchos dispositivos en poco tiempo. Sirve para que el inventario sea fiable, para que las políticas de acceso condicional basadas en dispositivo funcionen bien y para detectar dispositivos registrados por un atacante para persistir.

### F2.2 Cómo se podría agentizar

El agente revisa los casos dudosos antes de eliminar: un dispositivo sin actividad pero con clave de recuperación de BitLocker guardada, un equipo de un empleado de baja larga, un dispositivo que sigue en el inventario de activos. Para los registros sospechosos, analiza quién registró el dispositivo, desde dónde y qué ha hecho con él, y propone retirarlo y revisar la cuenta si no encaja con su uso normal.

### F2.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada Device.ReadWrite.All, BitLockerKey.Read.All y DeviceManagementServiceConfig.Read.All.
3. Crear un contenedor de Storage con inmutabilidad para las claves de BitLocker exportadas, o mejor guardarlas en Key Vault.

**Fase 2. Inventario**

1. Runbook Get-StaleDevices: Get-MgDevice -All -Property id,displayName,approximateLastSignInDateTime,trustType,operatingSystem,accountEnabled,isCompliant,isManaged.
2. Marcar como obsoletos los que llevan más de 90 días sin iniciar sesión.
3. Separar los unidos a AD híbrido (trustType ServerAd): esos se limpian en AD y Entra Connect los borra después.

**Fase 3. Exclusiones y salvaguardas**

1. Consultar Intune (Get-MgDeviceManagementWindowsAutopilotDeviceIdentity) y excluir los dispositivos de Autopilot.
2. Exportar las claves de BitLocker de cada dispositivo (Get-MgInformationProtectionBitlockerRecoveryKey -Property key) antes de tocarlo.
3. Enviar la lista al equipo de puesto de trabajo para revisión.

**Fase 4. Limpieza en dos fases**

1. Fase de deshabilitado: Update-MgDevice -DeviceId {id} -AccountEnabled:$false y etiqueta con la fecha en extensionAttributes.
2. A los 60 días sin reclamaciones: Remove-MgDevice.
3. Registrar cada acción en Log Analytics.

**Fase 5. Dispositivos sospechosos**

1. Detectar usuarios con muchos registros de dispositivo recientes y sistemas operativos sin soporte.
2. Avisar al equipo de seguridad.
3. Capa de agente: resume el estado del parque y propone la lista de limpieza del mes.

### F2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Device.ReadWrite.All, BitLockerKey.Read.All, DeviceManagementServiceConfig.Read.All.
- Rol Cloud Device Administrator para revisar.
- Storage Account para el inventario y las claves exportadas (con cifrado y acceso restringido).
- Licencia: Free (Intune para Autopilot).

### F2.5 Problema

Cada portátil retirado, móvil cambiado o máquina virtual borrada deja un registro en Entra que nadie elimina. Con los años hay miles. El inventario deja de ser fiable, los informes de cumplimiento se distorsionan y resulta difícil ver un dispositivo que no debería estar, como uno registrado por un atacante para mantener el acceso con una cuenta robada.

### F2.6 Solución propuesta

1. Cada mes, listar los dispositivos con la última actividad hace más de 90 días.
2. Excluir dispositivos especiales acordados (equipos de reserva, kioscos de uso estacional).
3. Comprobar su estado en Intune y, para los unidos de forma híbrida, en AD.
4. Deshabilitar los obsoletos y, tras 30 días más sin actividad, eliminarlos; los híbridos se limpian en AD para que la sincronización los retire.
5. Antes de eliminar, comprobar si guardan claves de recuperación de BitLocker que deban conservarse.
6. Alertar de registros anómalos: muchos dispositivos de un mismo usuario en poco tiempo o registros desde ubicaciones inusuales.

### F2.7 Automatización frente a agentización

La limpieza por inactividad es automatización de nivel 4 sobre casos acotados y reversibles (primero se deshabilita). El agente revisa los casos dudosos y los registros sospechosos (nivel 3): cruza con el inventario de activos, con bajas largas y con la actividad de la cuenta, y propone retirar el dispositivo y revisar la cuenta cuando algo no encaja.

### F2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Device.Read.All` (aplicación) | Dispositivos y última actividad | Detección |
| `Device.ReadWrite.All` (aplicación), en identidad separada | Deshabilitar y eliminar dispositivos cloud | Limpieza |
| `DeviceManagementManagedDevices.Read.All` (aplicación) | Estado en Intune | Coordinación |
| `BitlockerKey.ReadBasic.All` (aplicación) | Saber si hay claves de recuperación, sin leerlas | Evitar perder claves |
| Cuenta de AD delegada | Deshabilitar y eliminar equipos en las OU de equipos | Dispositivos híbridos |
| Licencia de Entra ID | Free; Intune según el licenciamiento existente | Sin requisitos adicionales |

### F2.9 Riesgos

- **Eliminar un dispositivo con claves de BitLocker** necesarias para recuperar datos. Mitigación: comprobar claves y conservar el objeto si las hay.
- **Dispositivos de uso estacional** marcados como obsoletos. Mitigación: lista de excepciones.
- **Desajuste híbrido** si se elimina en Entra lo que AD vuelve a sincronizar. Mitigación: limpiar los híbridos siempre en AD.

### F2.10 Valor

- Un inventario de dispositivos fiable, base del acceso condicional por dispositivo.
- Detección de dispositivos registrados con fines de persistencia.
- Informes de cumplimiento que reflejan la realidad.

## F3. Iniciativa: Usuarios de riesgo (n.º 41 del catálogo)

Un agente revisa cada usuario marcado como de riesgo por Entra ID Protection, reúne el contexto (inicios de sesión, ubicaciones, dispositivos, cambios recientes) y propone confirmar el compromiso o descartarlo, con las acciones de contención ya preparadas.

### F3.1 Qué hace y para qué sirve

Cada hora se revisan los usuarios que Entra ID Protection marca como de riesgo y las detecciones nuevas (viaje imposible, IP anónima, credenciales filtradas). Los patrones acordados como inofensivos, como la salida de la VPN corporativa, se descartan solos. Para el resto se prepara un caso con todo el contexto y una propuesta de acción: descartar, o confirmar el compromiso y contener la cuenta revocando sesiones, forzando el cambio de contraseña en AD y exigiendo un nuevo registro de MFA. Un analista aprueba con un clic. Sirve para reaccionar antes ante cuentas comprometidas y para dejar de perder tiempo en falsos positivos.

### F3.2 Cómo se podría agentizar

El agente hace la investigación que hoy hace un analista a mano. Reúne los inicios de sesión de los últimos días, las ubicaciones y dispositivos habituales del usuario, los cambios recientes en su cuenta (métodos de MFA nuevos, reglas de buzón, consentimientos a aplicaciones) y compara la detección con su comportamiento normal. Con eso redacta una conclusión razonada («inicio de sesión desde Lagos dos horas después de uno en Madrid, con un método de MFA registrado hace 20 minutos: compromiso probable») y prepara la contención. Siempre muestra las pruebas en bruto junto a su conclusión, para que el analista no tenga que fiarse a ciegas.

### F3.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada IdentityRiskyUser.ReadWrite.All, IdentityRiskEvent.Read.All y AuditLog.Read.All con New-MgServicePrincipalAppRoleAssignment (Privileged Role Administrator activado por PIM).
3. Confirmar que la configuración de diagnóstico de Entra envía RiskyUsers, UserRiskEvents y SignInLogs al workspace.

**Fase 2. Directivas de riesgo**

1. Crear la directiva de acceso condicional de riesgo de usuario alto: exigir cambio de contraseña seguro con MFA.
2. Crear la directiva de riesgo de inicio de sesión medio o alto: exigir MFA.
3. Probar ambas en modo solo informe dos semanas y revisar el impacto en el libro de Conditional Access insights.
4. Activar la escritura diferida de contraseñas (password writeback) en Entra Connect para que el cambio llegue a AD.

**Fase 3. Triaje automático cada hora**

1. Runbook Get-RiskTriage: Get-MgRiskyUser -Filter "riskState eq 'atRisk'" -All.
2. Para cada usuario, Get-MgRiskDetection -Filter "userId eq '{id}'" para ver tipo de detección, IP y ubicación.
3. Enriquecer con los inicios de sesión de las últimas 24 horas (Get-MgAuditLogSignIn) y con cambios recientes de métodos de MFA (AuditLogs).
4. Clasificar: falso positivo probable (viaje conocido, IP corporativa), dudoso o compromiso probable.

**Fase 4. Respuesta con aprobación**

1. Enviar a Teams una tarjeta con el resumen del caso y tres botones: descartar, confirmar compromiso o investigar.
2. Descartar: Invoke-MgDismissRiskyUser.
3. Confirmar: Confirm-MgRiskyUserCompromised, Revoke-MgUserSignInSession, restablecer la contraseña en AD si el usuario es sincronizado (Hybrid Runbook Worker) y abrir ticket.
4. Registrar cada decisión y quién la tomó.

**Fase 5. Capa de agente**

1. Activar Security Copilot en Entra o un playbook de Sentinel que redacte el resumen del caso y proponga la acción.
2. El agente solo propone; la acción la confirma una persona.
3. Medir el tiempo medio entre detección y cierre antes y después.

### F3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: IdentityRiskyUser.ReadWrite.All, IdentityRiskEvent.Read.All, User.RevokeSessions.All.
- Opcional: Sentinel y Security Copilot.
- Licencia: P2 (Identity Protection).

### F3.5 Problema

ID Protection genera detecciones de riesgo (viajes imposibles, IP anónimas, credenciales filtradas) que alguien tiene que revisar. Muchas son falsos positivos, como una VPN corporativa o un viaje real, pero descartarlas exige mirar varios registros. Si la revisión se retrasa, una cuenta comprometida de verdad sigue activa; si se hace deprisa, se descartan alertas reales.

### F3.6 Solución propuesta

1. Cada hora, el runbook lista los usuarios en riesgo y las detecciones nuevas.
2. Descarta automáticamente los patrones conocidos y acordados, como las IP de salida de la VPN corporativa.
3. Para el resto, el agente reúne el contexto y redacta un resumen: qué se detectó, qué es normal en ese usuario y qué no.
4. Propone una acción: descartar, o confirmar compromiso y contener (revocar sesiones, forzar cambio de contraseña en AD, exigir nuevo registro de MFA).
5. Un analista aprueba con un clic y la acción queda registrada.

Microsoft ha anunciado un agente de gestión de riesgo de identidad en Entra que cubre parte de este flujo; conviene compararlo con la solución propia.

### F3.7 Automatización frente a agentización

Las políticas de acceso condicional basadas en riesgo ya automatizan la respuesta inmediata (exigir MFA o cambio de contraseña). La agentización está en la investigación: reunir pruebas y argumentar una conclusión es justo lo que un analista hace a mano. Nivel 3: el agente propone y la persona decide, porque confirmar un compromiso tiene consecuencias.

### F3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `IdentityRiskyUser.Read.All` e `IdentityRiskEvent.Read.All` (aplicación) | Usuarios en riesgo y detecciones | Construir el caso |
| `AuditLog.Read.All` (aplicación) | Inicios de sesión y auditoría | Contexto del usuario |
| `IdentityRiskyUser.ReadWrite.All` (aplicación) | Solo en la identidad que ejecuta lo aprobado | Descartar o confirmar compromiso |
| `User.RevokeSessions.All` (aplicación) | Revocar sesiones | Contención |
| Licencia de Entra ID | P2 | Detalle completo de detecciones de riesgo |
| Security Copilot (opcional) | SCU | Si se usa el agente de Microsoft |

### F3.9 Riesgos

- **Descartar un compromiso real** por un resumen convincente pero erróneo. Mitigación: el agente muestra siempre las pruebas en bruto junto a su conclusión.
- **Contraseñas híbridas**: el cambio forzado debe aplicarse en AD o con la escritura diferida de contraseñas activada. Mitigación: validar la configuración de password writeback.
- **Coordinación con el SOC**, si existe. Mitigación: acordar quién es dueño del triaje antes de empezar.

### F3.10 Valor

- Respuesta más rápida ante cuentas comprometidas, donde cada hora cuenta.
- Menos tiempo perdido en falsos positivos.
- Investigaciones documentadas y homogéneas.

## F4. Iniciativa: Password spray y picos de fallos (n.º 42 del catálogo)

Un análisis horario de los inicios de sesión fallidos detecta patrones de password spray y picos anómalos, identifica las cuentas que pudieron caer y avisa a seguridad con una propuesta de respuesta.

### F4.1 Qué hace y para qué sirve

Un ataque de password spray prueba unas pocas contraseñas comunes contra muchas cuentas para no disparar los bloqueos. La iniciativa analiza cada hora los inicios de sesión fallidos: muchas cuentas distintas con fallos desde la misma dirección o rango, picos anómalos de fallos frente al comportamiento habitual y fallos seguidos de un éxito en la misma cuenta. Avisa al equipo de seguridad con la lista de cuentas afectadas y de las que podrían haber caído. Sirve para detectar ataques que pasan por debajo de los umbrales de bloqueo y para actuar sobre las cuentas cuya contraseña pudo ser adivinada antes de que se usen.

### F4.2 Cómo se podría agentizar

El agente investiga cada pico: separa un ataque real de un fallo masivo legítimo (por ejemplo, un servicio con una contraseña caducada que reintenta sin parar), identifica el origen, comprueba si alguna cuenta consiguió entrar y qué hizo después, y propone acciones concretas: bloquear el rango, forzar cambio de contraseña en las cuentas con éxito sospechoso y revisar si esas cuentas tienen MFA. Las acciones las aprueba un analista.

### F4.3 Pasos para hacerlo realidad

**Fase 1. Datos**

1. Confirmar que SignInLogs y NonInteractiveUserSignInLogs llegan a Log Analytics o a Microsoft Sentinel.
2. Si se usa Sentinel, instalar la solución Microsoft Entra ID desde el Content hub.

**Fase 2. Detección**

1. Escribir la consulta KQL: SigninLogs | where ResultType == "50126" | summarize Usuarios = dcount(UserPrincipalName), Intentos = count() by IPAddress, bin(TimeGenerated, 1h) | where Usuarios > 20 and Intentos / Usuarios < 3.
2. Añadir la búsqueda de éxitos posteriores desde la misma IP (ResultType == "0") en las 24 horas siguientes, que suben la gravedad.
3. Crear la regla analítica en Sentinel a partir de la plantilla de password spray, o una alerta de búsqueda de registros en Azure Monitor cada 15 minutos.
4. Ajustar el umbral con dos semanas de datos para evitar falsos positivos de proxies corporativos.

**Fase 3. Enriquecimiento automático**

1. Playbook (Logic App) asociado a la regla: consultar la reputación de la IP en la inteligencia de amenazas de Microsoft o en un servicio externo.
2. Listar los usuarios afectados y marcar los que tuvieron un inicio de sesión correcto.
3. Publicar el resumen en el canal de seguridad de Teams.

**Fase 4. Contención con aprobación**

1. Tarjeta de aprobación en Teams para el analista de guardia.
2. Al aprobar: añadir la IP a una ubicación con nombre bloqueada por una directiva de acceso condicional (Update-MgIdentityConditionalAccessNamedLocation).
3. Forzar cambio de contraseña y revocar sesiones a los usuarios con éxito desde esa IP.
4. Retirar la IP del bloqueo pasados 30 días si no hay más actividad.

**Fase 5. Prevención**

1. Revisar el umbral y la duración del bloqueo inteligente (Smart Lockout) y la lista de contraseñas prohibidas personalizada.
2. Desplegar Microsoft Entra Password Protection en los controladores de dominio para AD.

### F4.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido); Sentinel recomendado.
- Logic App con identidad administrada; Graph Policy.ReadWrite.ConditionalAccess solo para el bloqueo.
- Rol Security Operator para la gestión de incidentes.
- Licencia: P1.

### F4.5 Problema

El password spray prueba unas pocas contraseñas muy comunes contra cientos de cuentas, a ritmo lento, para no activar el bloqueo de ninguna. Cada fallo, por separado, parece un error de un usuario. Solo mirando el conjunto se ve el ataque, y lo realmente importante, qué cuentas acertaron, queda enterrado entre miles de registros.

### F4.6 Solución propuesta

1. Enviar los registros de inicio de sesión a Log Analytics.
2. Cada hora, detectar direcciones o rangos con fallos en muchas cuentas distintas y picos de fallos frente a la media de las últimas semanas.
3. Para cada patrón, buscar inicios de sesión correctos desde el mismo origen o en las mismas cuentas poco después.
4. Avisar a seguridad con el origen, las cuentas afectadas y las cuentas con éxito sospechoso.
5. Comprobar si las cuentas atacadas tienen MFA y si usan contraseñas prohibidas por la protección de contraseñas de Entra.
6. Extender la protección de contraseñas de Entra a AD on-premises para impedir contraseñas débiles en origen.

### F4.7 Automatización frente a agentización

La detección es una consulta programada (nivel 2). El agente aporta en el nivel 3: distingue un ataque de un fallo legítimo masivo (un servicio con una credencial caducada), reconstruye qué hicieron las cuentas que entraron y propone acciones concretas, que aprueba un analista.

### F4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Configuración de diagnóstico de Entra | Inicios de sesión a Log Analytics | Consultas de detección |
| `AuditLog.Read.All` (aplicación) | Inicios de sesión | Investigación |
| `User.RevokeSessions.All` (aplicación), en identidad separada | Revocar sesiones de cuentas comprometidas | Contención aprobada |
| Licencia de Entra ID | P1 para exportar inicios de sesión y para la protección de contraseñas en AD; P2 añade detecciones de riesgo propias | Según el alcance |

### F4.9 Riesgos

- **Falsos positivos** por servicios con contraseñas antiguas. Mitigación: lista de orígenes conocidos y su corrección.
- **Bloquear un rango compartido** legítimo. Mitigación: bloqueo temporal y revisado.
- **Coste de ingesta** de registros. Mitigación: filtrar categorías y retención acotada.

### F4.10 Valor

- Detección de ataques que pasan por debajo de los umbrales de bloqueo.
- Respuesta rápida sobre las cuentas que realmente cayeron.
- Menos contraseñas débiles también en AD.

## F5. Iniciativa: Consentimientos OAuth sospechosos (n.º 43 del catálogo)

Cada consentimiento concedido a una aplicación se evalúa en el momento, y los que encajan con un patrón de consent phishing generan una alerta con la contención ya preparada.

### F5.1 Qué hace y para qué sirve

El consent phishing engaña al usuario para que conceda a una aplicación maliciosa permisos sobre su correo o sus archivos, sin robar su contraseña. La iniciativa vigila cada consentimiento concedido por usuarios y administradores y alerta cuando la aplicación es nueva en el tenant, de un editor no verificado, pide permisos sensibles o la consienten muchos usuarios en poco tiempo. Sirve para detectar un tipo de ataque que esquiva el MFA y las alertas tradicionales, porque el usuario concede el acceso de forma legítima.

### F5.2 Cómo se podría agentizar

El agente analiza cada consentimiento sospechoso: quién es el editor, desde cuándo existe la aplicación, qué permisos tiene, cómo llegó el usuario a ella (por ejemplo, un enlace en un correo reciente) y qué ha hecho la aplicación con el acceso. Si concluye que es maliciosa, prepara la contención (revocar el consentimiento, deshabilitar la aplicación, revocar sesiones) para que la apruebe un analista, y redacta un aviso para los usuarios afectados.

### F5.3 Pasos para hacerlo realidad

**Fase 1. Datos y permisos**

1. Confirmar que AuditLogs llega a Log Analytics.
2. Conceder a la identidad administrada Application.Read.All y, solo para el runbook de contención, DelegatedPermissionGrant.ReadWrite.All y Application.ReadWrite.All.

**Fase 2. Detección**

1. Consulta KQL: AuditLogs | where OperationName == "Consent to application" y extraer la app, el usuario, los permisos concedidos y si fue consentimiento de administrador.
2. Marcar como sospechosos: editor no verificado, app multitenant creada hace menos de 30 días, o ámbitos de riesgo (Mail.Read, Mail.ReadWrite, Files.ReadWrite.All, offline\_access).
3. Alerta de búsqueda de registros cada 15 minutos que lanza el runbook de enriquecimiento.

**Fase 3. Enriquecimiento**

1. Get-MgServicePrincipal -ServicePrincipalId {id} para leer verifiedPublisher, appOwnerOrganizationId, createdDateTime y replyUrls.
2. Get-MgOauth2PermissionGrant -Filter "clientId eq '{id}'" para contar cuántos usuarios han consentido y con qué ámbitos.
3. Clasificar el riesgo y publicar el caso en Teams.

**Fase 4. Contención con aprobación**

1. Botón de aprobación en la tarjeta de Teams.
2. Al aprobar: Remove-MgOauth2PermissionGrant para cada concesión y Update-MgServicePrincipal -AccountEnabled:$false.
3. Revocar las sesiones de los usuarios afectados y abrir ticket.

**Fase 5. Prevención**

1. Limitar el consentimiento de usuario a editores verificados y permisos de bajo impacto con Update-MgPolicyAuthorizationPolicy (permissionGrantPoliciesAssigned).
2. Activar el flujo de solicitud de consentimiento de administrador con revisores designados.
3. Capa de agente: el agente explica en lenguaje claro qué puede hacer la app con esos permisos para que el revisor decida rápido.

### F5.4 Qué se necesita

- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Graph: Application.Read.All; DelegatedPermissionGrant.ReadWrite.All y Application.ReadWrite.All para la contención.
- Logic App o playbook de Sentinel.
- Licencia: P1 (exportar registros). Opcional: app governance de Defender for Cloud Apps.

### F5.5 Problema

El consent phishing no roba contraseñas: engaña al usuario para que pulse «Aceptar» en una pantalla de permisos auténtica de Microsoft, y la aplicación maliciosa obtiene acceso a su correo o sus archivos aunque tenga MFA. El consentimiento queda registrado como una operación normal. Restringir el consentimiento de usuario reduce el riesgo, pero siempre quedan excepciones y consentimientos de administrador que conviene vigilar.

### F5.6 Solución propuesta

1. Restringir el consentimiento de usuario a editores verificados y permisos de bajo riesgo, con el flujo nativo de solicitud de consentimiento de administrador para el resto.
2. Detectar en la auditoría cada consentimiento concedido y cada nuevo service principal de terceros.
3. Evaluar cada uno: aplicación nueva en el tenant, editor no verificado, permisos sensibles, varios usuarios en poco tiempo, nombre que imita a una aplicación conocida.
4. Alertar a seguridad en los casos sospechosos con el contexto completo.
5. Preparar la contención: revocar los permisos concedidos, deshabilitar la aplicación y revocar las sesiones de los usuarios afectados.

### F5.7 Automatización frente a agentización

La detección y la puntuación son automatización (nivel 2). El agente aporta en la investigación (nivel 3): busca el origen (un correo reciente con el enlace), revisa qué ha hecho la aplicación con el acceso y concluye si es maliciosa. Prepara la contención y el aviso a los usuarios, que aprueba un analista.

### F5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `AuditLog.Read.All` (aplicación) | Eventos de consentimiento | Detección |
| `Application.Read.All` y `DelegatedPermissionGrant.Read.All` (aplicación) | Aplicación, editor y permisos concedidos | Evaluación |
| `DelegatedPermissionGrant.ReadWrite.All` (aplicación), en identidad separada | Revocar consentimientos | Contención aprobada |
| Licencia de Entra ID | Free para la detección básica; Microsoft Defender for Cloud Apps añade gobierno de aplicaciones | Según el alcance |

### F5.9 Riesgos

- **Revocar el acceso de una aplicación legítima**. Mitigación: contención siempre aprobada por una persona.
- **Permiso de revocación muy potente**. Mitigación: identidad separada y uso solo en flujos aprobados.
- **Detecciones tardías** si la auditoría se consulta con poca frecuencia. Mitigación: registros en Log Analytics y regla casi en tiempo real.

### F5.10 Valor

- Defensa contra un ataque que esquiva el MFA.
- Contención en minutos en lugar de días.
- Complemento natural de la iniciativa 5.

## F6. Iniciativa: Comportamiento anómalo de identidades de carga de trabajo (n.º 44 del catálogo)

Vigila los inicios de sesión de los service principals y detecta cambios de comportamiento (IP nuevas, países nuevos, recursos nuevos), con contención aprobada si una aplicación parece comprometida.

### F6.1 Qué hace y para qué sirve

Las aplicaciones también inician sesión y también se pueden comprometer: un secreto filtrado permite a un atacante actuar como la aplicación, con todos sus permisos y sin MFA. Pero pocas organizaciones vigilan esos inicios de sesión. Esta iniciativa construye la línea base de comportamiento de cada service principal (desde qué IP, a qué recursos, a qué horas, con qué tipo de credencial) y alerta cuando cambia. Con la licencia adecuada, usa además la detección de riesgo de identidades de carga de trabajo y el acceso condicional para limitarlas a sus IP conocidas. Sirve para detectar a tiempo el uso de credenciales robadas de aplicaciones.

### F6.2 Cómo se podría agentizar

El agente investiga cada alerta: comprueba si coincide con un despliegue reciente, un cambio de proveedor o un nuevo entorno, consulta al owner y resume el caso. Si parece un compromiso, propone la contención (deshabilitar el service principal y retirar credenciales), que aprueba seguridad.

### F6.3 Pasos para hacerlo realidad

**Fase 1. Datos**

1. Confirmar que ServicePrincipalSignInLogs y ManagedIdentitySignInLogs llegan a Log Analytics.
2. Conceder a la identidad administrada Application.Read.All y, con Workload ID Premium, IdentityRiskyServicePrincipal.Read.All.

**Fase 2. Línea base**

1. Consulta KQL de 30 días: por `ServicePrincipalId`, conjunto de IP, países, recursos (`ResourceDisplayName`) y tipos de credencial.
2. Guardar la línea base en una tabla personalizada de Log Analytics y renovarla cada semana.

**Fase 3. Detección**

1. Alerta cada hora: inicio de sesión correcto desde una IP o país fuera de la línea base.
2. Alerta: acceso a un recurso nuevo (por ejemplo, Graph cuando antes solo usaba Key Vault).
3. Alerta: uso de una credencial añadida recientemente (cruzar con los registros de auditoría «Update application – Certificates and secrets management»).
4. Con Workload ID Premium: `Get-MgRiskyServicePrincipal -Filter "riskState eq 'atRisk'"` y sus detecciones.

**Fase 4. Contención con aprobación**

1. Tarjeta en Teams con el caso para seguridad.
2. Al aprobar: `Update-MgServicePrincipal -AccountEnabled:$false` y retirada de las credenciales sospechosas con `Remove-MgApplicationPassword` o `Remove-MgApplicationKey`.
3. Revisar en los registros de auditoría qué hizo la aplicación durante la ventana sospechosa.

**Fase 5. Prevención**

1. Con Workload ID Premium, directiva de acceso condicional para identidades de carga de trabajo que bloquea los service principals de un solo tenant fuera de sus ubicaciones conocidas.
2. Migrar secretos a federación (iniciativa A6).

**Fase 6. Capa de agente**

1. El agente investiga cada alerta con el owner y resume el caso.
2. La contención la aprueba seguridad.

### F6.4 Qué se necesita

- Log Analytics con ServicePrincipalSignInLogs (exige P1 para exportar).
- Graph: Application.Read.All; IdentityRiskyServicePrincipal.Read.All con Workload ID Premium; Application.ReadWrite.All para la contención.
- Licencia: P1; Microsoft Entra Workload ID Premium para riesgo y acceso condicional de identidades de carga de trabajo.

### F6.5 Problema

Un secreto de aplicación filtrado da acceso sin MFA y con permisos amplios, y casi nadie mira los inicios de sesión de las aplicaciones. El compromiso puede durar meses.

### F6.6 Solución propuesta

1. Construir la línea base de cada service principal.
2. Alertar de cambios de IP, país, recurso o credencial.
3. Contener con aprobación.
4. Restringir con acceso condicional y eliminar secretos.

### F6.7 Automatización frente a agentización

La línea base y las alertas son automatización (nivel 2). La investigación es agentizable. La contención la aprueba una persona.

### F6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Log Analytics | ServicePrincipalSignInLogs | Detección |
| Graph IdentityRiskyServicePrincipal.Read.All | Con Workload ID Premium | Riesgo |
| Graph Application.ReadWrite.All | Identidad separada y con aprobación | Contención |
| Licencias | P1; Workload ID Premium | Riesgo y acceso condicional |

### F6.9 Riesgos

- **Falsos positivos por despliegues legítimos**. Mitigación: consulta al owner antes de contener.
- **Deshabilitar una aplicación crítica**. Mitigación: aprobación y vuelta atrás inmediata.
- **Coste de ingesta**. Mitigación: retención ajustada.

### F6.10 Valor

- Detección temprana de credenciales de aplicación robadas.
- Contención rápida y controlada.
- Aplicaciones limitadas a sus ubicaciones conocidas.

## F7. Iniciativa: Robo de tokens y sesiones (adversary in the middle) (n.º 45 del catálogo)

Responde de forma coordinada a las detecciones de robo de tokens y de ataques de intermediario, y despliega los controles que hacen inútil un token robado.

### F7.1 Qué hace y para qué sirve

Los ataques de phishing modernos ya no roban solo la contraseña: un proxy intermedio captura la cookie de sesión después de que el usuario complete la MFA, y el atacante la reutiliza desde otro sitio. ID Protection detecta parte de estos ataques (token anómalo, anomalía del emisor del token, ataque de intermediario), pero la respuesta exige varios pasos en poco tiempo. Esta iniciativa automatiza esa respuesta (revocar sesiones, restablecer la contraseña, revisar métodos de MFA añadidos, reglas de buzón y consentimientos) y despliega los controles preventivos: dispositivo conforme, protección de tokens y evaluación continua de acceso. Sirve para que un token robado deje de ser una puerta abierta.

### F7.2 Cómo se podría agentizar

El agente reconstruye lo que hizo el atacante con la sesión robada (accesos, reglas de reenvío creadas, métodos de MFA añadidos, archivos descargados) y redacta el informe del incidente. Propone las acciones de limpieza, que aprueba seguridad.

### F7.3 Pasos para hacerlo realidad

**Fase 1. Datos y permisos**

1. Confirmar que RiskyUsers, UserRiskEvents, SignInLogs y AuditLogs llegan a Log Analytics; si se usa Defender XDR, conectar sus alertas.
2. Conceder a la identidad administrada IdentityRiskEvent.Read.All, IdentityRiskyUser.ReadWrite.All, User.RevokeSessions.All y UserAuthenticationMethod.ReadWrite.All.

**Fase 2. Detección**

1. KQL sobre `AADUserRiskEvents` con `RiskEventType` en `anomalousToken`, `tokenIssuerAnomaly`, `attackerinTheMiddle` y `suspiciousBrowser`.
2. Alerta inmediata a seguridad con el usuario, la IP y la aplicación.

**Fase 3. Contención con aprobación**

1. `Revoke-MgUserSignInSession` y, si el usuario es sincronizado, restablecer la contraseña en AD desde el Hybrid Runbook Worker.
2. `Get-MgUserAuthenticationMethod` y eliminar los métodos añadidos durante la ventana del ataque (cruzar con AuditLogs `User registered security info`).
3. Exchange Online: `Get-InboxRule -Mailbox {usuario}` y eliminar reglas de reenvío o borrado sospechosas; revisar `ForwardingSmtpAddress`.
4. `Get-MgUserOauth2PermissionGrant` y retirar consentimientos concedidos durante la ventana.
5. Confirmar el compromiso en ID Protection con `Confirm-MgRiskyUserCompromised`.

**Fase 4. Investigación**

1. Reunir en un informe los inicios de sesión desde la IP del atacante, los accesos a archivos (registro unificado de auditoría) y los correos enviados.
2. Buscar otros usuarios con inicios de sesión desde la misma IP.

**Fase 5. Prevención**

1. Acceso condicional que exige dispositivo conforme o unido a Entra de forma híbrida para aplicaciones sensibles.
2. Protección de tokens (control de sesión) para Exchange, SharePoint y Teams en Windows, primero en solo informe.
3. Evaluación continua de acceso en modo estricto de ubicación para usuarios de alto riesgo.
4. Métodos resistentes a phishing para administradores (iniciativa E5).

**Fase 6. Capa de agente**

1. El agente reconstruye la actividad del atacante y redacta el informe.
2. Las acciones de limpieza las aprueba seguridad.

### F7.4 Qué se necesita

- Log Analytics o Sentinel con registros de riesgo, inicio de sesión y auditoría.
- Graph: IdentityRiskEvent.Read.All, IdentityRiskyUser.ReadWrite.All, User.RevokeSessions.All, UserAuthenticationMethod.ReadWrite.All, DelegatedPermissionGrant.ReadWrite.All.
- Exchange Online: rol para gestionar reglas de buzón.
- Licencia: P2 (ID Protection); Intune para dispositivo conforme.

### F7.5 Problema

La MFA no detiene el robo de la sesión. Cuando llega la alerta, la respuesta manual en varios portales tarda horas, y mientras tanto el atacante crea reglas de reenvío y registra sus propios métodos de MFA para volver.

### F7.6 Solución propuesta

1. Detectar las señales de robo de tokens.
2. Contener en minutos con una secuencia aprobada.
3. Investigar lo que hizo el atacante.
4. Desplegar controles que inutilizan los tokens robados.

### F7.7 Automatización frente a agentización

La secuencia de contención es automatización con aprobación (nivel 3). La reconstrucción de la actividad del atacante es claramente agentizable.

### F7.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph de riesgo e inicios de sesión | Lectura y confirmación de riesgo | Detección |
| Graph User.RevokeSessions.All, UserAuthenticationMethod.ReadWrite.All | Identidad separada y con aprobación | Contención |
| Exchange Online | Reglas de buzón | Limpieza |
| Licencias | P2; Intune | Detección y prevención |

### F7.9 Riesgos

- **Contener a un usuario por un falso positivo**. Mitigación: aprobación y comunicación con el usuario.
- **Permisos muy sensibles en la identidad de respuesta**. Mitigación: identidad separada, alertas y uso solo con aprobación.
- **Protección de tokens incompatible con algunos clientes**. Mitigación: modo solo informe y despliegue por fases.

### F7.10 Valor

- Contención del robo de sesión en minutos.
- Limpieza completa de la persistencia del atacante.
- Tokens robados que no sirven fuera del dispositivo.

## F8. Iniciativa: Contención coordinada de cuentas comprometidas (n.º 46 del catálogo)

Un único procedimiento, lanzado con un botón y con aprobación, que corta a la vez el acceso de una cuenta comprometida en Entra, AD, Exchange y los dispositivos, y que se puede deshacer.

### F8.1 Qué hace y para qué sirve

Cuando se sospecha que una cuenta está comprometida, el tiempo importa, y la respuesta implica muchos sistemas: deshabilitar la cuenta en AD (si es sincronizada) y forzar la sincronización, revocar sesiones en Entra, restablecer la contraseña dos veces, retirar métodos de MFA sospechosos, quitar reenvíos del buzón, deshabilitar sus dispositivos y avisar a su responsable. Hecho a mano y de madrugada, siempre se olvida algún paso. Esta iniciativa empaqueta la secuencia completa en un runbook que se lanza desde una tarjeta de Teams con aprobación, registra cada paso y prepara la vuelta atrás. Sirve como botón rojo común para todas las alertas de las iniciativas de la categoría F.

### F8.2 Cómo se podría agentizar

El agente decide qué pasos aplican según el caso (cuenta en la nube o sincronizada, administrador o no, con o sin dispositivos), los presenta para aprobar y, después, redacta el resumen del incidente y la lista de comprobación para devolver el acceso. La aprobación es humana.

### F8.3 Pasos para hacerlo realidad

**Fase 1. Diseño del procedimiento**

1. Acordar con seguridad la secuencia y quién puede aprobar (analista de guardia más responsable de identidad para cuentas privilegiadas).
2. Definir la vuelta atrás de cada paso.

**Fase 2. Runbook de contención**

1. Parámetros: UserId, motivo, número de incidente.
2. Si la cuenta es sincronizada (`onPremisesSyncEnabled`): en el Hybrid Runbook Worker, `Disable-ADAccount`, `Set-ADAccountPassword -Reset` dos veces con contraseñas aleatorias y `Start-ADSyncSyncCycle -PolicyType Delta` en el servidor de Entra Connect.
3. Si es de la nube: `Update-MgUser -AccountEnabled:$false` y restablecimiento de contraseña.
4. `Revoke-MgUserSignInSession` en todos los casos.
5. Retirar los métodos de MFA registrados en los últimos 7 días (`Get-MgUserAuthenticationMethod` y AuditLogs).
6. Dispositivos registrados por el usuario: `Get-MgUserRegisteredDevice` y `Update-MgDevice -AccountEnabled:$false` para los recientes o sospechosos.
7. Exchange Online: quitar `ForwardingSmtpAddress`, reglas de reenvío y delegaciones añadidas recientemente.
8. Registrar cada paso con resultado en la tabla `Contenciones`; si un paso falla, seguir con los demás y avisar.

**Fase 3. Lanzamiento**

1. Tarjeta de Teams con el botón Contener, disponible desde las alertas de F3, F4, F5, F6 y F7.
2. Aprobación en la propia tarjeta; para cuentas privilegiadas, doble aprobación.

**Fase 4. Vuelta atrás**

1. Runbook `Restore-Contencion` que habilita la cuenta, entrega un Temporary Access Pass para registrar métodos nuevos y rehabilita los dispositivos legítimos.
2. Solo tras el cierre del incidente por seguridad.

**Fase 5. Simulacros**

1. Probar el procedimiento cada trimestre en el tenant de pruebas y medir el tiempo de contención.

**Fase 6. Capa de agente**

1. El agente propone qué pasos aplican y redacta el resumen.
2. La ejecución siempre necesita aprobación.

### F8.4 Qué se necesita

- Automation Account (PowerShell 7.4) con una identidad administrada dedicada a la respuesta.
- Graph: User.ReadWrite.All, User.RevokeSessions.All, UserAuthenticationMethod.ReadWrite.All, Device.ReadWrite.All.
- Hybrid Runbook Worker con permiso delegado para deshabilitar y restablecer contraseñas, y ejecución en el servidor de Entra Connect para forzar la sincronización.
- Exchange Online: rol para modificar buzones.
- Licencia: Free; P2 si se integra con ID Protection.

### F8.5 Problema

La respuesta manual a una cuenta comprometida implica cinco portales y diez pasos. Bajo presión se olvidan pasos, el atacante conserva una vía de entrada y no queda registro claro de lo que se hizo.

### F8.6 Solución propuesta

1. Una secuencia de contención completa y probada.
2. Lanzamiento desde Teams con aprobación.
3. Registro de cada paso.
4. Vuelta atrás preparada.

### F8.7 Automatización frente a agentización

La secuencia es automatización con aprobación (nivel 3). La selección de pasos y el resumen del incidente son agentizables.

### F8.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph de escritura sobre usuarios, métodos y dispositivos | Identidad dedicada y con aprobación | Contención |
| Delegación en AD | Deshabilitar y restablecer | Cuentas sincronizadas |
| Exchange Online | Modificar buzones | Reenvíos y reglas |
| Licencias | Free; P2 opcional | Integración con riesgo |

### F8.9 Riesgos

- **Identidad de respuesta muy poderosa**. Mitigación: identidad dedicada, sin otros usos, con alerta en cada ejecución.
- **Contener a un directivo por error**. Mitigación: doble aprobación para cuentas sensibles.
- **Fallo parcial de la secuencia**. Mitigación: cada paso independiente y aviso de los que fallan.

### F8.10 Valor

- Contención completa en minutos.
- Mismo procedimiento para todas las alertas.
- Registro auditable de la respuesta.


---

[Volver al inicio](../README.md)

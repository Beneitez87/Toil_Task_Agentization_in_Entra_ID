# F. Protección y respuesta

Prevenir no basta: hay que detectar a tiempo y responder con criterio. Estas cinco iniciativas convierten las señales que Entra ya genera en investigaciones rápidas y en mejoras continuas de la postura de seguridad.

| Iniciativa | Qué hace y para qué sirve | Cómo se podría agentizar | Pasos para hacerlo realidad | Qué se necesita |
| --- | --- | --- | --- | --- |
| 10. Usuarios de riesgo | Cada hora se revisan los usuarios que Entra ID Protection marca como de riesgo y las detecciones nuevas (viaje imposible, IP anónima, credenciales filtradas). Los patrones acordados como inofensivos, como la salida de la VPN corporativa, se descartan solos. Para el resto se prepara un caso con todo el contexto y una propuesta de acción: descartar, o confirmar el compromiso y contener la cuenta revocando sesiones, forzando el cambio de contraseña en AD y exigiendo un nuevo registro de MFA. Un analista aprueba con un clic. Sirve para reaccionar antes ante cuentas comprometidas y para dejar de perder tiempo en falsos positivos. | El agente hace la investigación que hoy hace un analista a mano. Reúne los inicios de sesión de los últimos días, las ubicaciones y dispositivos habituales del usuario, los cambios recientes en su cuenta (métodos de MFA nuevos, reglas de buzón, consentimientos a aplicaciones) y compara la detección con su comportamiento normal. Con eso redacta una conclusión razonada («inicio de sesión desde Lagos dos horas después de uno en Madrid, con un método de MFA registrado hace 20 minutos: compromiso probable») y prepara la contención. Siempre muestra las pruebas en bruto junto a su conclusión, para que el analista no tenga que fiarse a ciegas. | 1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): IdentityRiskyUser.ReadWrite.All e IdentityRiskEvent.Read.All.<br>2. Cada hora: Get-MgRiskyUser -Filter "riskState eq 'atRisk'" y Get-MgRiskDetection para el detalle.<br>3. Enriquecer con los inicios de sesión recientes (ubicación, dispositivo) y cambios de métodos de MFA.<br>4. Directivas de acceso condicional basadas en riesgo: riesgo de usuario alto, cambio de contraseña seguro; riesgo de inicio de sesión, MFA.<br>5. Tras la revisión: Confirm-MgRiskyUserCompromised o Invoke-MgDismissRiskyUser; si se confirma, Revoke-MgUserSignInSession y ticket.<br>6. Capa de agente: Security Copilot o un playbook de Sentinel que resume el caso y propone la acción. | • Automation Account (PowerShell 7.4) con identidad administrada de sistema.<br>• Graph: IdentityRiskyUser.ReadWrite.All, IdentityRiskEvent.Read.All, User.RevokeSessions.All.<br>• Opcional: Sentinel y Security Copilot.<br>• Licencia: P2 (Identity Protection). |
| 30. Password spray y picos de fallos | Un ataque de password spray prueba unas pocas contraseñas comunes contra muchas cuentas para no disparar los bloqueos. La iniciativa analiza cada hora los inicios de sesión fallidos: muchas cuentas distintas con fallos desde la misma dirección o rango, picos anómalos de fallos frente al comportamiento habitual y fallos seguidos de un éxito en la misma cuenta. Avisa al equipo de seguridad con la lista de cuentas afectadas y de las que podrían haber caído. Sirve para detectar ataques que pasan por debajo de los umbrales de bloqueo y para actuar sobre las cuentas cuya contraseña pudo ser adivinada antes de que se usen. | El agente investiga cada pico: separa un ataque real de un fallo masivo legítimo (por ejemplo, un servicio con una contraseña caducada que reintenta sin parar), identifica el origen, comprueba si alguna cuenta consiguió entrar y qué hizo después, y propone acciones concretas: bloquear el rango, forzar cambio de contraseña en las cuentas con éxito sospechoso y revisar si esas cuentas tienen MFA. Las acciones las aprueba un analista. | 1. Enviar SignInLogs a Log Analytics o Sentinel.<br>2. KQL: SigninLogs con ResultType 50126 agrupado por IPAddress en ventanas de 1 hora, alertando si dcount(UserPrincipalName) supera 20 con pocos intentos por usuario.<br>3. Regla analítica de Sentinel (hay plantilla de password spray para Entra ID) o alerta de Azure Monitor.<br>4. Playbook (Logic App): enriquecer la IP con inteligencia de amenazas y buscar éxitos posteriores desde la misma IP (ResultType 0), que elevan la gravedad.<br>5. Contención con aprobación: añadir la IP a una ubicación con nombre bloqueada por acceso condicional y forzar cambio de contraseña a los afectados.<br>6. Revisar el umbral de bloqueo inteligente (Smart Lockout). | • Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido); Sentinel recomendado.<br>• Logic App con identidad administrada; Graph Policy.ReadWrite.ConditionalAccess solo para el bloqueo.<br>• Rol Security Operator para la gestión de incidentes.<br>• Licencia: P1. |
| 31. Consentimientos OAuth sospechosos | El consent phishing engaña al usuario para que conceda a una aplicación maliciosa permisos sobre su correo o sus archivos, sin robar su contraseña. La iniciativa vigila cada consentimiento concedido por usuarios y administradores y alerta cuando la aplicación es nueva en el tenant, de un editor no verificado, pide permisos sensibles o la consienten muchos usuarios en poco tiempo. Sirve para detectar un tipo de ataque que esquiva el MFA y las alertas tradicionales, porque el usuario concede el acceso de forma legítima. | El agente analiza cada consentimiento sospechoso: quién es el editor, desde cuándo existe la aplicación, qué permisos tiene, cómo llegó el usuario a ella (por ejemplo, un enlace en un correo reciente) y qué ha hecho la aplicación con el acceso. Si concluye que es maliciosa, prepara la contención (revocar el consentimiento, deshabilitar la aplicación, revocar sesiones) para que la apruebe un analista, y redacta un aviso para los usuarios afectados. | 1. Enviar AuditLogs a Log Analytics.<br>2. KQL sobre la operación Consent to application: consentimientos a apps de editor no verificado, multitenant recién creadas o con ámbitos de riesgo (Mail.Read, Files.ReadWrite.All, offline_access).<br>3. Enriquecer con Get-MgServicePrincipal (verifiedPublisher, appOwnerOrganizationId, createdDateTime) y contar cuántos usuarios han consentido.<br>4. Contención con aprobación: Remove-MgOauth2PermissionGrant y Update-MgServicePrincipal -AccountEnabled:$false.<br>5. Prevención: limitar el consentimiento de usuario a editores verificados y permisos de bajo impacto (Update-MgPolicyAuthorizationPolicy). | • Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).<br>• Graph: Application.Read.All; DelegatedPermissionGrant.ReadWrite.All y Application.ReadWrite.All para la contención.<br>• Logic App o playbook de Sentinel.<br>• Licencia: P1 (exportar registros). Opcional: app governance de Defender for Cloud Apps. |
| 32. Recomendaciones de Entra y Secure Score | Entra genera recomendaciones de configuración y Microsoft Secure Score puntúa la postura de seguridad de identidad. La iniciativa recoge cada semana ambos, detecta recomendaciones nuevas o que han empeorado, asigna cada una a un responsable con fecha y muestra la evolución de la puntuación en el tiempo. Sirve para convertir una lista que nadie mira en un plan de mejora continuo, con responsables y avance medible, y para poder explicar a dirección cómo evoluciona la seguridad de identidad. | El agente prioriza las recomendaciones según el contexto de la empresa, no solo según la puntuación que dan: explica qué riesgo cubre cada una, qué impacto tendría en los usuarios aplicarla y cuánto esfuerzo requiere. Redacta el plan de cada recomendación con los pasos concretos y relaciona las que ya cubre alguna de estas iniciativas. También prepara el resumen mensual para dirección en lenguaje no técnico. | 1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): DirectoryRecommendations.Read.All y SecurityEvents.Read.All.<br>2. Recomendaciones de Entra: GET beta/directory/recommendations.<br>3. Secure Score: Get-MgSecuritySecureScore -Top 1 y Get-MgSecuritySecureScoreControlProfile filtrando la categoría Identity.<br>4. Comparar cada semana con la foto anterior en Table: recomendaciones nuevas y caídas de puntuación.<br>5. Crear un elemento de trabajo por recomendación (API de Azure DevOps o Planner) con responsable.<br>6. Capa de agente: prioriza por impacto y esfuerzo y redacta el plan. | • Automation Account (PowerShell 7.4) con identidad administrada de sistema.<br>• Graph: DirectoryRecommendations.Read.All, SecurityEvents.Read.All.<br>• Storage Account (Table).<br>• Licencia: Free (algunas recomendaciones solo aparecen con P1 o P2). |
| 33. Dispositivos obsoletos o sospechosos | Con los años, Entra acumula miles de dispositivos registrados que ya no existen: portátiles retirados, móviles cambiados, máquinas virtuales borradas. La iniciativa detecta cada mes los dispositivos sin actividad en 90 días, los deshabilita y, tras otro plazo, los elimina, coordinándose con Intune y con AD para los dispositivos unidos de forma híbrida. También alerta de registros sospechosos, como un usuario que registra muchos dispositivos en poco tiempo. Sirve para que el inventario sea fiable, para que las políticas de acceso condicional basadas en dispositivo funcionen bien y para detectar dispositivos registrados por un atacante para persistir. | El agente revisa los casos dudosos antes de eliminar: un dispositivo sin actividad pero con clave de recuperación de BitLocker guardada, un equipo de un empleado de baja larga, un dispositivo que sigue en el inventario de activos. Para los registros sospechosos, analiza quién registró el dispositivo, desde dónde y qué ha hecho con él, y propone retirarlo y revisar la cuenta si no encaja con su uso normal. | 1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Device.ReadWrite.All, BitLockerKey.Read.All y DeviceManagementServiceConfig.Read.All.<br>2. Get-MgDevice -All -Property id,displayName,approximateLastSignInDateTime,trustType,operatingSystem,accountEnabled,isCompliant,isManaged.<br>3. Obsoletos: más de 90 días sin inicio de sesión. Los unidos a AD híbrido (trustType ServerAd) se limpian en AD, no en Entra.<br>4. Excluir los dispositivos de Windows Autopilot (consultar Intune) y exportar las claves de BitLocker antes de borrar, porque se pierden con el dispositivo.<br>5. Fase 1: Update-MgDevice -AccountEnabled:$false. Fase 2, a los 60 días: Remove-MgDevice.<br>6. Sospechosos: usuarios con muchos registros recientes o sistemas sin soporte. | • Automation Account (PowerShell 7.4) con identidad administrada de sistema.<br>• Graph: Device.ReadWrite.All, BitLockerKey.Read.All, DeviceManagementServiceConfig.Read.All.<br>• Rol Cloud Device Administrator para revisar.<br>• Storage Account para el inventario y las claves exportadas (con cifrado y acceso restringido).<br>• Licencia: Free (Intune para Autopilot). |

## Iniciativa 10: triaje de usuarios de riesgo

Un agente revisa cada usuario marcado como de riesgo por Entra ID Protection, reúne el contexto (inicios de sesión, ubicaciones, dispositivos, cambios recientes) y propone confirmar el compromiso o descartarlo, con las acciones de contención ya preparadas.

### Problema

ID Protection genera detecciones de riesgo (viajes imposibles, IP anónimas, credenciales filtradas) que alguien tiene que revisar. Muchas son falsos positivos, como una VPN corporativa o un viaje real, pero descartarlas exige mirar varios registros. Si la revisión se retrasa, una cuenta comprometida de verdad sigue activa; si se hace deprisa, se descartan alertas reales.

### Solución propuesta

1. Cada hora, el runbook lista los usuarios en riesgo y las detecciones nuevas.
2. Descarta automáticamente los patrones conocidos y acordados, como las IP de salida de la VPN corporativa.
3. Para el resto, el agente reúne el contexto y redacta un resumen: qué se detectó, qué es normal en ese usuario y qué no.
4. Propone una acción: descartar, o confirmar compromiso y contener (revocar sesiones, forzar cambio de contraseña en AD, exigir nuevo registro de MFA).
5. Un analista aprueba con un clic y la acción queda registrada.

Microsoft ha anunciado un agente de gestión de riesgo de identidad en Entra que cubre parte de este flujo; conviene compararlo con la solución propia.

### Automatización frente a agentización

Las políticas de acceso condicional basadas en riesgo ya automatizan la respuesta inmediata (exigir MFA o cambio de contraseña). La agentización está en la investigación: reunir pruebas y argumentar una conclusión es justo lo que un analista hace a mano. Nivel 3: el agente propone y la persona decide, porque confirmar un compromiso tiene consecuencias.

### Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `IdentityRiskyUser.Read.All` e `IdentityRiskEvent.Read.All` (aplicación) | Usuarios en riesgo y detecciones | Construir el caso |
| `AuditLog.Read.All` (aplicación) | Inicios de sesión y auditoría | Contexto del usuario |
| `IdentityRiskyUser.ReadWrite.All` (aplicación) | Solo en la identidad que ejecuta lo aprobado | Descartar o confirmar compromiso |
| `User.RevokeSessions.All` (aplicación) | Revocar sesiones | Contención |
| Licencia de Entra ID | P2 | Detalle completo de detecciones de riesgo |
| Security Copilot (opcional) | SCU | Si se usa el agente de Microsoft |

### Riesgos

- **Descartar un compromiso real** por un resumen convincente pero erróneo. Mitigación: el agente muestra siempre las pruebas en bruto junto a su conclusión.
- **Contraseñas híbridas**: el cambio forzado debe aplicarse en AD o con la escritura diferida de contraseñas activada. Mitigación: validar la configuración de password writeback.
- **Coordinación con el SOC**, si existe. Mitigación: acordar quién es dueño del triaje antes de empezar.

### Valor

- Respuesta más rápida ante cuentas comprometidas, donde cada hora cuenta.
- Menos tiempo perdido en falsos positivos.
- Investigaciones documentadas y homogéneas.

## Iniciativa 30: ataques de password spray y picos de fallos

Un análisis horario de los inicios de sesión fallidos detecta patrones de password spray y picos anómalos, identifica las cuentas que pudieron caer y avisa a seguridad con una propuesta de respuesta.

### Problema

El password spray prueba unas pocas contraseñas muy comunes contra cientos de cuentas, a ritmo lento, para no activar el bloqueo de ninguna. Cada fallo, por separado, parece un error de un usuario. Solo mirando el conjunto se ve el ataque, y lo realmente importante, qué cuentas acertaron, queda enterrado entre miles de registros.

### Solución propuesta

1. Enviar los registros de inicio de sesión a Log Analytics.
2. Cada hora, detectar direcciones o rangos con fallos en muchas cuentas distintas y picos de fallos frente a la media de las últimas semanas.
3. Para cada patrón, buscar inicios de sesión correctos desde el mismo origen o en las mismas cuentas poco después.
4. Avisar a seguridad con el origen, las cuentas afectadas y las cuentas con éxito sospechoso.
5. Comprobar si las cuentas atacadas tienen MFA y si usan contraseñas prohibidas por la protección de contraseñas de Entra.
6. Extender la protección de contraseñas de Entra a AD on-premises para impedir contraseñas débiles en origen.

### Automatización frente a agentización

La detección es una consulta programada (nivel 2). El agente aporta en el nivel 3: distingue un ataque de un fallo legítimo masivo (un servicio con una credencial caducada), reconstruye qué hicieron las cuentas que entraron y propone acciones concretas, que aprueba un analista.

### Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Configuración de diagnóstico de Entra | Inicios de sesión a Log Analytics | Consultas de detección |
| `AuditLog.Read.All` (aplicación) | Inicios de sesión | Investigación |
| `User.RevokeSessions.All` (aplicación), en identidad separada | Revocar sesiones de cuentas comprometidas | Contención aprobada |
| Licencia de Entra ID | P1 para exportar inicios de sesión y para la protección de contraseñas en AD; P2 añade detecciones de riesgo propias | Según el alcance |

### Riesgos

- **Falsos positivos** por servicios con contraseñas antiguas. Mitigación: lista de orígenes conocidos y su corrección.
- **Bloquear un rango compartido** legítimo. Mitigación: bloqueo temporal y revisado.
- **Coste de ingesta** de registros. Mitigación: filtrar categorías y retención acotada.

### Valor

- Detección de ataques que pasan por debajo de los umbrales de bloqueo.
- Respuesta rápida sobre las cuentas que realmente cayeron.
- Menos contraseñas débiles también en AD.

## Iniciativa 31: consentimientos OAuth sospechosos

Cada consentimiento concedido a una aplicación se evalúa en el momento, y los que encajan con un patrón de consent phishing generan una alerta con la contención ya preparada.

### Problema

El consent phishing no roba contraseñas: engaña al usuario para que pulse «Aceptar» en una pantalla de permisos auténtica de Microsoft, y la aplicación maliciosa obtiene acceso a su correo o sus archivos aunque tenga MFA. El consentimiento queda registrado como una operación normal. Restringir el consentimiento de usuario reduce el riesgo, pero siempre quedan excepciones y consentimientos de administrador que conviene vigilar.

### Solución propuesta

1. Restringir el consentimiento de usuario a editores verificados y permisos de bajo riesgo, con el flujo de solicitud de la iniciativa 11 para el resto.
2. Detectar en la auditoría cada consentimiento concedido y cada nuevo service principal de terceros.
3. Evaluar cada uno: aplicación nueva en el tenant, editor no verificado, permisos sensibles, varios usuarios en poco tiempo, nombre que imita a una aplicación conocida.
4. Alertar a seguridad en los casos sospechosos con el contexto completo.
5. Preparar la contención: revocar los permisos concedidos, deshabilitar la aplicación y revocar las sesiones de los usuarios afectados.

### Automatización frente a agentización

La detección y la puntuación son automatización (nivel 2). El agente aporta en la investigación (nivel 3): busca el origen (un correo reciente con el enlace), revisa qué ha hecho la aplicación con el acceso y concluye si es maliciosa. Prepara la contención y el aviso a los usuarios, que aprueba un analista.

### Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `AuditLog.Read.All` (aplicación) | Eventos de consentimiento | Detección |
| `Application.Read.All` y `DelegatedPermissionGrant.Read.All` (aplicación) | Aplicación, editor y permisos concedidos | Evaluación |
| `DelegatedPermissionGrant.ReadWrite.All` (aplicación), en identidad separada | Revocar consentimientos | Contención aprobada |
| Licencia de Entra ID | Free para la detección básica; Microsoft Defender for Cloud Apps añade gobierno de aplicaciones | Según el alcance |

### Riesgos

- **Revocar el acceso de una aplicación legítima**. Mitigación: contención siempre aprobada por una persona.
- **Permiso de revocación muy potente**. Mitigación: identidad separada y uso solo en flujos aprobados.
- **Detecciones tardías** si la auditoría se consulta con poca frecuencia. Mitigación: registros en Log Analytics y regla casi en tiempo real.

### Valor

- Defensa contra un ataque que esquiva el MFA.
- Contención en minutos en lugar de días.
- Complemento natural de las iniciativas 5 y 11.

## Iniciativa 32: recomendaciones de Entra y Secure Score de identidad

Cada semana se recogen las recomendaciones de Entra y la puntuación de Secure Score en identidad, se asigna cada recomendación abierta a un responsable con fecha y se publica la evolución para el equipo y para dirección.

### Problema

Entra y Microsoft Secure Score ofrecen una lista viva de mejoras de seguridad recomendadas, con su impacto en la puntuación. La mayoría de las organizaciones la miran de vez en cuando, aplican lo fácil y dejan el resto sin dueño. No hay seguimiento de qué recomendaciones aparecen, cuáles empeoran ni quién se ocupa de cada una, y a dirección le llega una cifra sin contexto.

### Solución propuesta

1. Cada semana, el runbook descarga las recomendaciones de Entra y los controles de identidad de Secure Score.
2. Compara con la semana anterior: recomendaciones nuevas, resueltas y empeoradas.
3. Crea o actualiza una tarea por recomendación abierta en la herramienta del equipo (Planner, Azure DevOps o el gestor de tickets), con responsable y fecha.
4. Marca las recomendaciones que ya cubre alguna iniciativa de este catálogo.
5. Publica un panel con la evolución de la puntuación y envía un resumen mensual a dirección.

### Automatización frente a agentización

Recoger, comparar y crear tareas es automatización (nivel 2). El agente prioriza y explica (nivel 3): ordena las recomendaciones por el riesgo real para la empresa, estima el impacto en los usuarios y el esfuerzo, redacta el plan de cada una y prepara el resumen para dirección en lenguaje no técnico.

### Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `DirectoryRecommendations.Read.All` (aplicación) | Recomendaciones de Entra | Lista de mejoras |
| `SecurityEvents.Read.All` (aplicación) | Microsoft Secure Score y sus controles | Puntuación y evolución |
| Permiso en la herramienta de tareas | Crear y actualizar tareas | Seguimiento |
| Licencia de Entra ID | Free; algunas recomendaciones solo aparecen con P1 o P2 | Según las funciones del tenant |

### Riesgos

- **Perseguir la puntuación en lugar de la seguridad**. Mitigación: priorizar por riesgo, no por puntos.
- **Recomendaciones que no aplican** a la empresa. Mitigación: marcarlas como aceptadas con justificación documentada.
- **Tareas sin dueño real**. Mitigación: revisión mensual del avance con los responsables.

### Valor

- Un plan de mejora continuo con responsables y fechas.
- Una forma clara de explicar a dirección la evolución de la seguridad de identidad.
- Conexión visible entre este catálogo de iniciativas y la mejora de la puntuación.

## Iniciativa 33: dispositivos obsoletos o sospechosos en Entra

Un proceso mensual detecta los dispositivos registrados en Entra sin actividad en 90 días, los deshabilita y después los elimina de forma coordinada con Intune y AD, y una alerta avisa de registros de dispositivos sospechosos.

### Problema

Cada portátil retirado, móvil cambiado o máquina virtual borrada deja un registro en Entra que nadie elimina. Con los años hay miles. El inventario deja de ser fiable, los informes de cumplimiento se distorsionan y resulta difícil ver un dispositivo que no debería estar, como uno registrado por un atacante para mantener el acceso con una cuenta robada.

### Solución propuesta

1. Cada mes, listar los dispositivos con la última actividad hace más de 90 días.
2. Excluir dispositivos especiales acordados (equipos de reserva, kioscos de uso estacional).
3. Comprobar su estado en Intune y, para los unidos de forma híbrida, en AD.
4. Deshabilitar los obsoletos y, tras 30 días más sin actividad, eliminarlos; los híbridos se limpian en AD para que la sincronización los retire.
5. Antes de eliminar, comprobar si guardan claves de recuperación de BitLocker que deban conservarse.
6. Alertar de registros anómalos: muchos dispositivos de un mismo usuario en poco tiempo o registros desde ubicaciones inusuales.

### Automatización frente a agentización

La limpieza por inactividad es automatización de nivel 4 sobre casos acotados y reversibles (primero se deshabilita). El agente revisa los casos dudosos y los registros sospechosos (nivel 3): cruza con el inventario de activos, con bajas largas y con la actividad de la cuenta, y propone retirar el dispositivo y revisar la cuenta cuando algo no encaja.

### Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Device.Read.All` (aplicación) | Dispositivos y última actividad | Detección |
| `Device.ReadWrite.All` (aplicación), en identidad separada | Deshabilitar y eliminar dispositivos cloud | Limpieza |
| `DeviceManagementManagedDevices.Read.All` (aplicación) | Estado en Intune | Coordinación |
| `BitlockerKey.ReadBasic.All` (aplicación) | Saber si hay claves de recuperación, sin leerlas | Evitar perder claves |
| Cuenta de AD delegada | Deshabilitar y eliminar equipos en las OU de equipos | Dispositivos híbridos |
| Licencia de Entra ID | Free; Intune según el licenciamiento existente | Sin requisitos adicionales |

### Riesgos

- **Eliminar un dispositivo con claves de BitLocker** necesarias para recuperar datos. Mitigación: comprobar claves y conservar el objeto si las hay.
- **Dispositivos de uso estacional** marcados como obsoletos. Mitigación: lista de excepciones.
- **Desajuste híbrido** si se elimina en Entra lo que AD vuelve a sincronizar. Mitigación: limpiar los híbridos siempre en AD.

### Valor

- Un inventario de dispositivos fiable, base del acceso condicional por dispositivo.
- Detección de dispositivos registrados con fines de persistencia.
- Informes de cumplimiento que reflejan la realidad.


---

[Volver al inicio](../README.md)

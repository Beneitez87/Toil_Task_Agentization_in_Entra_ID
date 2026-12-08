# G. Gobierno y operaciones

Más allá de la seguridad, la administración de identidades genera trabajo de gestión: licencias, solicitudes, revisiones periódicas, evidencias para auditoría. Estas siete iniciativas lo convierten en procesos que funcionan solos y dejan rastro.

## G1. Iniciativa: Licencias (n.º 47 del catálogo)

Un informe semanal detecta los errores de asignación de licencias por grupo, avisa cuando queden pocas licencias libres de un producto y lista las licencias asignadas a cuentas que no las usan.

### G1.1 Qué hace y para qué sirve

Cada día se detectan los errores de asignación de licencias por grupo, como un conflicto de planes, la falta de licencias libres o la falta de ubicación de uso, y se avisa cuando a un producto le queda poco margen. Cada semana se cruzan las licencias asignadas con los informes de uso de Microsoft 365 para encontrar licencias pagadas que nadie usa. Los errores triviales, como la ubicación de uso vacía, se corrigen solos con un valor acordado. Quien gestiona las compras recibe un resumen con el ahorro potencial en euros. Sirve para que ningún usuario se quede sin servicio por un error silencioso y para reducir el gasto en licencias con datos.

### G1.2 Cómo se podría agentizar

El agente actúa como un analista de licencias. Para cada usuario con una licencia cara, revisa qué funciones usa realmente y recomienda un plan más ajustado, explicando qué perdería («usa correo, Teams y Office, pero no las funciones de seguridad ni Power BI Pro de E5; una E3 cubriría su uso»). Agrupa las recomendaciones en una propuesta para el responsable del presupuesto con el ahorro estimado. También puede prever cuándo se agotarán las licencias de un producto según el ritmo de altas y avisar antes de que ocurra.

### G1.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada Organization.Read.All, User.Read.All, Group.Read.All, Reports.Read.All y AuditLog.Read.All.
3. Si los informes de uso salen con nombres ocultos, desactivar la ocultación en el centro de administración de Microsoft 365 (Configuración, Informes) con aprobación de privacidad.
4. Crear en Storage la tabla LicensePrices con el precio mensual de cada SKU, mantenida por Compras.

**Fase 2. Capacidad y errores**

1. Runbook Get-LicenseHealth: Get-MgSubscribedSku y calcular libres = prepaidUnits.enabled menos consumedUnits por SKU.
2. Alertar si un SKU baja del 5 % libre o queda por debajo de un mínimo absoluto.
3. Get-MgGroup -Filter "hasMembersWithLicenseErrors eq true" y, para cada grupo, Get-MgGroupMemberWithLicenseError para listar usuarios y causa (falta de licencias, planes en conflicto).

**Fase 3. Licencias desperdiciadas**

1. Get-MgUser -All -Property assignedLicenses,accountEnabled,signInActivity,licenseAssignmentStates.
2. Marcar licencias en cuentas deshabilitadas y en cuentas sin inicio de sesión en 90 días.
3. Marcar licencias asignadas de forma directa (licenseAssignmentStates sin assignedByGroup) para pasarlas a grupos.
4. Get-MgReportOffice365ActiveUserDetail -Period D90 para ver qué servicios usa realmente cada usuario y detectar licencias sobredimensionadas (E5 que solo usa correo).

**Fase 4. Informe y ahorro**

1. Calcular el ahorro mensual con la tabla de precios.
2. Informe mensual en HTML o Power BI para Finanzas y el responsable de identidad.
3. Lista de retirada por responsable con fecha límite para objetar.

**Fase 5. Retirada con aprobación**

1. Tras la aprobación, quitar al usuario del grupo de licencias (Remove-MgGroupMemberByRef) o, si es directa, Set-MgUserLicense -RemoveLicenses.
2. Registrar cada retirada en Log Analytics.

**Fase 6. Capa de agente**

1. Azure OpenAI redacta el informe ejecutivo y propone redimensionamientos por perfil de uso.
2. Las retiradas siempre pasan por aprobación humana.

### G1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Organization.Read.All, User.Read.All, Group.Read.All, Reports.Read.All, AuditLog.Read.All; LicenseAssignment.ReadWrite.All para retirar.
- Desactivar la ocultación de nombres en los informes de M365.
- Storage Account.
- Licencia: P1 (licencias por grupo).

### G1.5 Problema

Con la asignación de licencias por grupo, un conflicto de planes o la falta de licencias libres deja al usuario sin servicio sin que nadie se entere, hasta que abre una incidencia. A la vez, hay licencias caras asignadas a cuentas que no usan el producto. Revisarlo exige cruzar a mano el portal de Entra, el centro de administración de Microsoft 365 y los informes de uso.

### G1.6 Solución propuesta

1. Cada día, el runbook lista los grupos y usuarios con errores de asignación de licencias y su causa (sin licencias disponibles, conflicto de planes, falta de ubicación de uso).
2. Compara las licencias compradas con las consumidas y avisa cuando un producto baja de un umbral (por ejemplo, menos del 5 % libre).
3. Cada semana cruza las licencias asignadas con los informes de uso de Microsoft 365 y con la inactividad de la iniciativa 10.
4. Envía a quien gestiona las compras un resumen con el ahorro potencial en euros.
5. Corrige automáticamente los errores triviales, como la falta de ubicación de uso, con un valor por defecto acordado.

### G1.7 Automatización frente a agentización

Detectar errores y umbrales es automatización (nivel 2); corregir la ubicación de uso es nivel 4 sobre un caso acotado y reversible. El agente aporta en el nivel 3: recomienda bajar de una licencia E5 a E3 a quien no usa las funciones de E5, explicando qué funciones perdería, y prepara la propuesta para el responsable del presupuesto.

### G1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Organization.Read.All` (aplicación) | Licencias compradas y consumidas | Controlar umbrales |
| `User.Read.All` y `Group.Read.All` (aplicación) | Estado de asignación y errores | Detectar errores |
| `Reports.Read.All` (aplicación) | Informes de uso de Microsoft 365 | Detectar licencias sin uso |
| `User.ReadWrite.All` acotado | Solo en la identidad que corrige la ubicación de uso | Corrección automática |
| Licencia de Entra ID | P1 para la asignación por grupo | Ya necesaria si se usa esta función |

### G1.9 Riesgos

- **Informes de uso con nombres ocultos**: Microsoft 365 puede ocultar nombres de usuario en los informes por privacidad. Mitigación: decidir con el DPO si se desactiva la ocultación y documentarlo.
- **Retirar licencias a quien las necesita ocasionalmente**. Mitigación: proponer, no retirar, y confirmar con el manager.
- **Conflictos híbridos**: la ubicación de uso puede venir de AD. Mitigación: corregir en la fuente de autoridad.

### G1.10 Valor

- Ahorro directo y medible en licencias, el argumento que mejor entiende dirección.
- Menos incidencias de "no tengo Teams" o "no tengo correo" el primer día.
- Previsión de compras basada en datos.

## G2. Iniciativa: Revisiones de acceso (n.º 48 del catálogo)

Un seguimiento diario de las revisiones de acceso abiertas recuerda a los revisores pendientes, escala a su manager, da contexto para decidir y publica al cierre un resumen de lo decidido y aplicado.

### G2.1 Qué hace y para qué sirve

Las revisiones de acceso de Entra piden periódicamente a managers u owners que confirmen si cada persona debe seguir teniendo un acceso. El problema es que muchos revisores no responden a tiempo y la revisión se cierra sin decisiones. La iniciativa sigue cada revisión abierta, envía recordatorios escalonados a los revisores pendientes, avisa a su manager si no responden, informa del avance al equipo de identidad y, al cerrar, publica un resumen de lo decidido y de lo aplicado. Sirve para que las revisiones de acceso cumplan su propósito y no sean un trámite que se cierra solo, y para tener evidencias sólidas para auditoría.

### G2.2 Cómo se podría agentizar

El agente ayuda a cada revisor a decidir con datos: para cada persona que revisar, resume cuándo usó el acceso por última vez, si su puesto encaja con él y qué recomienda Entra, y explica en lenguaje llano qué concede ese acceso. Puede atender por Teams las dudas del revisor («¿qué es este grupo?») y, al final, redactar el informe de la revisión con las decisiones y su justificación. La decisión sigue siendo del revisor.

### G2.3 Pasos para hacerlo realidad

**Fase 1. Alcance y diseño**

1. Decidir qué se revisa: grupos con invitados, roles privilegiados (PIM), aplicaciones críticas y paquetes de acceso.
2. Decidir los revisores (owners del grupo o responsables del usuario) y el revisor de reserva si no hay owner.
3. Fijar periodicidad (trimestral), duración (14 días) y qué ocurre si nadie responde (quitar acceso o aplicar la recomendación).

**Fase 2. Creación automatizada**

1. Conceder a la identidad administrada AccessReview.ReadWrite.All.
2. Runbook New-AccessReviews: New-MgIdentityGovernanceAccessReviewDefinition con scope, reviewers, settings.recurrence, autoApplyDecisionsEnabled $true y recommendationsEnabled $true (recomendación por inactividad de 30 días).
3. Crear una plantilla JSON por tipo de revisión y guardarla en Git.

**Fase 3. Seguimiento**

1. Runbook semanal: Get-MgIdentityGovernanceAccessReviewDefinitionInstance para las instancias activas y sus decisiones.
2. A mitad de plazo, recordatorio con POST .../instances/{id}/sendReminder.
3. A tres días del fin, correo al responsable del revisor que no ha contestado.

**Fase 4. Evidencias**

1. Al cerrar cada instancia, exportar las decisiones a JSON y CSV.
2. Guardarlas en un contenedor de Storage con directiva de inmutabilidad (retención de un año o la que pida auditoría).

**Fase 5. Capa de agente**

1. Antes de la revisión, el agente prepara para cada revisor un resumen del uso real de cada acceso (último inicio de sesión, actividad en la aplicación).
2. El revisor decide; el agente no aprueba ni deniega.

### G2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: AccessReview.ReadWrite.All.
- Storage Account con directiva de inmutabilidad.
- Licencia: P2 o Microsoft Entra ID Governance.

### G2.5 Problema

Las revisiones de acceso son la herramienta de Entra para confirmar periódicamente que cada persona debe seguir teniendo un acceso. Pero muchos revisores las ignoran, reciben un correo genérico que no entienden o aprueban todo para terminar antes. La revisión se cierra con decisiones por defecto, el equipo de identidad persigue a los rezagados a mano y la evidencia para auditoría es débil.

### G2.6 Solución propuesta

1. Cada día, el runbook lista las revisiones abiertas y las decisiones pendientes por revisor.
2. Envía recordatorios escalonados: a mitad de plazo, a falta de 3 días y el último día.
3. Si un revisor no responde, avisa a su manager y al equipo de identidad.
4. Configura las revisiones para que apliquen las decisiones automáticamente al cierre y usen las recomendaciones de Entra cuando no hay respuesta.
5. Al cerrar, publica un resumen: accesos revisados, retirados, mantenidos y sin respuesta.
6. Guarda el resumen como evidencia (enlace con la iniciativa 51).

### G2.7 Automatización frente a agentización

El seguimiento, los recordatorios y la aplicación de decisiones son automatización (nivel 2 y 4 en lo que Entra ya aplica). El agente ayuda a decidir (nivel 3): para cada acceso pendiente resume el uso reciente, el encaje con el puesto y la recomendación de Entra, y atiende las dudas del revisor. La decisión sigue siendo del revisor.

### G2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `AccessReview.Read.All` (aplicación) | Revisiones, instancias y decisiones | Seguimiento |
| `User.Read.All` (aplicación) | Managers de los revisores | Escalado |
| `Mail.Send` acotado | Mismo buzón remitente | Recordatorios |
| Licencia de Entra ID | P2 o ID Governance | Requisito de las revisiones de acceso |

### G2.9 Riesgos

- **Revisores que aprueban todo** para quitarse el recordatorio. Mitigación: mostrar el uso real y medir la tasa de aprobación por revisor.
- **Retiradas automáticas indeseadas** cuando nadie responde. Mitigación: elegir con cuidado la acción por defecto de cada revisión.
- **Fatiga de revisiones** si se lanzan demasiadas. Mitigación: revisar solo accesos sensibles y con la frecuencia justa.

### G2.10 Valor

- Revisiones completadas a tiempo y con decisiones informadas.
- Evidencia sólida de control de accesos para auditorías.
- Menos accesos acumulados sin justificación.

## G3. Iniciativa: Cambios y retiradas anunciados por Microsoft (n.º 49 del catálogo) 🟢

Lee cada día el Centro de mensajes y el estado del servicio de Microsoft 365, filtra lo que afecta a Entra ID, evalúa el impacto en el tenant y lo convierte en tareas con fecha.

### G3.1 Qué hace y para qué sirve

Microsoft cambia Entra ID constantemente: retira módulos de PowerShell, cambia valores predeterminados, impone MFA en portales de administración, retira métodos de autenticación. Cada cambio llega como un mensaje más en el Centro de mensajes, entre cientos, y es fácil enterarse cuando ya ha roto algo. Esta iniciativa lee esos mensajes por la API, filtra los de identidad, comprueba si afectan al tenant (por ejemplo, si algún runbook sigue usando un módulo que se retira) y crea una tarea con la fecha límite. También avisa de las incidencias de servicio de Entra en curso. Sirve para adelantarse a los cambios en lugar de sufrirlos.

### G3.2 Cómo se podría agentizar

El agente lee cada mensaje, lo resume en dos líneas, evalúa si afecta al tenant consultando la configuración real (scripts del repositorio, directivas, métodos habilitados) y propone las acciones. Durante una incidencia de servicio, redacta el aviso a los usuarios.

### G3.3 Pasos para hacerlo realidad

**Fase 1. Permisos**

1. Conceder a la identidad administrada ServiceMessage.Read.All y ServiceHealth.Read.All.
2. Reutilizar el canal de Teams y Azure OpenAI de la plataforma (sección Plataforma base).

**Fase 2. Lectura diaria**

1. Runbook: `Get-MgServiceAnnouncementMessage -All -Filter "lastModifiedDateTime ge {ayer}"`.
2. Filtrar por `services` que contengan Microsoft Entra, Identity Service o Microsoft 365 suite, y por palabras clave (authentication, conditional access, PowerShell, retirement).
3. Guardar en la tabla `MensajesMicrosoft` con `actionRequiredByDateTime`.

**Fase 3. Evaluación de impacto**

1. Buscar en el repositorio de runbooks referencias a lo que se retira (por ejemplo módulos AzureAD o MSOnline, versiones de API).
2. Comprobar la configuración afectada en el tenant (métodos de autenticación habilitados, directivas, aplicaciones con permisos heredados).
3. Clasificar: afecta, no afecta o no se puede saber.

**Fase 4. Tareas**

1. Crear un elemento de trabajo por mensaje que afecta (Azure DevOps o Planner), con fecha límite y responsable.
2. Resumen semanal en Teams con los cambios de la semana y las fechas próximas.

**Fase 5. Incidencias de servicio**

1. Cada 15 minutos: `Get-MgServiceAnnouncementIssue -Filter "isResolved eq false"` para los servicios de identidad.
2. Aviso inmediato a Teams y propuesta de mensaje para los usuarios.

**Fase 6. Capa de agente**

1. El agente resume y evalúa el impacto de cada mensaje.
2. Las tareas las revisa el responsable de identidad.

### G3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: ServiceMessage.Read.All, ServiceHealth.Read.All.
- Acceso de lectura al repositorio de runbooks.
- Azure OpenAI para los resúmenes.
- Licencia: Free.

### G3.5 Problema

Los cambios de Microsoft se descubren cuando algo deja de funcionar: un script que usaba un módulo retirado, administradores bloqueados por la MFA obligatoria. El Centro de mensajes tiene demasiado volumen para leerlo a mano.

### G3.6 Solución propuesta

1. Leer cada día los mensajes y filtrar los de identidad.
2. Evaluar el impacto en el tenant.
3. Convertirlos en tareas con fecha.
4. Avisar de las incidencias de servicio en curso.

### G3.7 Automatización frente a agentización

La lectura y el filtrado son automatización (nivel 1). El resumen y la evaluación de impacto son agentizables, porque exigen entender el mensaje y compararlo con el entorno.

### G3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph ServiceMessage.Read.All | Centro de mensajes | Cambios |
| Graph ServiceHealth.Read.All | Estado del servicio | Incidencias |
| Repositorio | Lectura | Evaluar impacto |
| Licencias | Free | APIs de Microsoft 365 |

### G3.9 Riesgos

- **Evaluación de impacto errónea**. Mitigación: revisión humana de los mensajes marcados como no afecta con fecha próxima.
- **Ruido**. Mitigación: filtros por servicio y palabras clave.
- **Dependencia de la redacción de Microsoft**. Mitigación: el enlace al mensaje original acompaña siempre al resumen.

### G3.10 Valor

- Ningún cambio de Microsoft por sorpresa.
- Tareas con fecha antes de la fecha límite.
- Comunicación rápida durante incidencias.

## G4. Iniciativa: Copia y control de deriva de la configuración (n.º 50 del catálogo)

La configuración de Entra se exporta cada día a un repositorio con control de versiones, cada cambio se convierte en una diferencia legible y se alerta de todo lo que se aparta de la línea base aprobada.

### G4.1 Qué hace y para qué sirve

La configuración de Entra (acceso condicional, métodos de autenticación, configuración de usuarios y grupos, acceso entre tenants, roles personalizados) se exporta cada día a un repositorio con control de versiones. Cada cambio queda registrado como una diferencia legible, se compara con la línea base aprobada y se alerta de lo que no estaba previsto. Sirve para poder responder siempre a «¿qué cambió y cuándo?», recuperar una configuración anterior si un cambio sale mal y detectar desviaciones respecto al estándar de seguridad acordado.

### G4.2 Cómo se podría agentizar

El agente explica cada diferencia en lenguaje llano y valora su impacto: «se ha quitado el grupo de administradores de la exclusión de esta política; desde ahora se les exigirá dispositivo conforme». Relaciona el cambio con quién lo hizo y con un ticket de cambio si existe, y propone revertir lo que no está justificado. También puede responder preguntas sobre la historia de la configuración («¿cuándo se activó la passkey para todos?»).

### G4.3 Pasos para hacerlo realidad

**Fase 1. Identidad para Microsoft365DSC**

1. Registrar una aplicación dedicada con autenticación por certificado; el certificado se guarda en Key Vault.
2. Calcular los permisos necesarios con Get-M365DSCCompiledPermissionList para los componentes elegidos y concederlos con consentimiento de administrador.
3. Preparar un agente de compilación propio (máquina virtual o contenedor) con PowerShell 5.1 y el módulo Microsoft365DSC (Update-M365DSCDependencies).

**Fase 2. Línea base**

1. Export-M365DSCConfiguration -Components AADConditionalAccessPolicy,AADAuthenticationMethodPolicy,AADNamedLocationPolicy,AADGroupsSettings,AADRoleSetting con autenticación por certificado.
2. Revisar el resultado con el equipo y guardarlo en Git como línea base aprobada.

**Fase 3. Detección diaria de deriva**

1. Pipeline de Azure DevOps o GitHub Actions programado a diario en el agente propio.
2. Exportar de nuevo y comparar con la línea base con New-M365DSCDeltaReport (salida HTML).
3. Si hay diferencias, publicar el informe en Teams con el webhook guardado en Key Vault.
4. Consultar AuditLogs para añadir quién hizo cada cambio.

**Fase 4. Decisión**

1. Si el cambio es legítimo, se actualiza la línea base con un pull request.
2. Si no lo es, se aplica la línea base desde el pipeline (Start-DscConfiguration) con aprobación manual del entorno.

**Fase 5. Capa de agente**

1. El agente explica cada diferencia en lenguaje claro y su impacto de seguridad para que el aprobador decida.

### G4.4 Qué se necesita

- App registration con certificado en Key Vault.
- Graph: permisos de lectura que indique Microsoft365DSC (Policy.Read.All, Application.Read.All, etc.).
- Repositorio Git y agente de pipeline (o Automation Account).
- Licencia: Entra ID Free.

### G4.5 Problema

La configuración de Entra cambia continuamente y desde muchos sitios: políticas de acceso condicional, métodos de autenticación, configuración de usuarios, de grupos, de invitados, de aplicaciones. El registro de auditoría dice que algo cambió, pero no ofrece una foto completa de cómo estaba antes ni permite volver atrás con facilidad. Cuando un cambio sale mal, reconstruir la configuración anterior es arqueología.

### G4.6 Solución propuesta

1. Elegir la herramienta de exportación: un runbook propio con Graph o una herramienta de configuración como código como Microsoft365DSC.
2. Exportar cada día la configuración relevante en formato legible (JSON) a un repositorio Git.
3. Generar la diferencia con el día anterior y adjuntar quién hizo cada cambio según la auditoría.
4. Comparar con la línea base aprobada y alertar de las desviaciones.
5. Documentar el procedimiento de restauración de una política o configuración desde el repositorio.
6. A medio plazo, gestionar los cambios en el propio repositorio con revisión por pares antes de aplicarlos.

### G4.7 Automatización frente a agentización

Exportar, comparar y alertar es automatización (nivel 2). El agente aporta en el nivel 3: explica cada diferencia en lenguaje llano y valora su impacto, la relaciona con un cambio autorizado si existe y propone revertir lo injustificado. También responde preguntas sobre la historia de la configuración.

### G4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Policy.Read.All` (aplicación) | Políticas de acceso condicional, autenticación y configuración del tenant | Exportación |
| `Directory.Read.All` y `RoleManagement.Read.Directory` (aplicación) | Configuración de directorio y roles | Exportación |
| `AuditLog.Read.All` (aplicación) | Autor de cada cambio | Trazabilidad |
| Repositorio Git | Azure DevOps o GitHub privado | Historial de versiones |
| Licencia de Entra ID | Free (P1 si se exporta el acceso condicional, porque requiere esa licencia) | Según las funciones del tenant |

### G4.9 Riesgos

- **El repositorio contiene un mapa completo de la seguridad** del tenant. Mitigación: repositorio privado con acceso mínimo y sin secretos.
- **Restauraciones parciales** que rompen dependencias. Mitigación: procedimiento probado y restauración por elementos.
- **Exportaciones incompletas**. Mitigación: revisar periódicamente qué configuración cubre.

### G4.10 Valor

- Respuesta inmediata a «¿qué cambió y cuándo?».
- Recuperación rápida ante un cambio erróneo.
- Primer paso hacia la gestión de la identidad como código.

## G5. Iniciativa: Informes de cumplimiento (n.º 51 del catálogo)

Cada mes se genera y archiva el paquete de evidencias de identidad que piden las auditorías y normativas, con un informe que relaciona cada evidencia con su control y explica las desviaciones.

### G5.1 Qué hace y para qué sirve

Cada mes se genera de forma automática el paquete de evidencias de identidad que piden auditorías y normativas como ENS, ISO 27001 o NIS2: cobertura de MFA, cuentas privilegiadas y su revisión, bajas procesadas y tiempo de cierre, revisiones de acceso completadas, cuentas inactivas, invitados y sus patrocinadores, cambios en políticas. Cada evidencia se guarda con fecha en un repositorio documental. Sirve para que preparar una auditoría deje de ser una semana de capturas de pantalla y consultas manuales, y para detectar a tiempo los indicadores que empeoran.

### G5.2 Cómo se podría agentizar

El agente redacta el informe narrativo que acompaña a los datos, relacionando cada evidencia con el control normativo que satisface y explicando las desviaciones y su plan de corrección. Responde a las preguntas del auditor buscando la evidencia correspondiente y puede preparar un borrador de respuesta a cada hallazgo. Nunca altera las evidencias: solo las organiza y las explica.

### G5.3 Pasos para hacerlo realidad

**Fase 1. Indicadores**

1. Acordar con seguridad y auditoría los indicadores: porcentaje de MFA, administradores permanentes, invitados sin patrocinador, cuentas inactivas, cobertura de acceso condicional, secretos próximos a caducar.
2. Definir umbral y responsable de cada indicador.

**Fase 2. Recogida centralizada**

1. Crear en Log Analytics una tabla personalizada IdentityKpi\_CL y una regla de recopilación de datos (DCR) con su endpoint.
2. Dar a la identidad administrada el rol Monitoring Metrics Publisher sobre la DCR.
3. Cada runbook de las demás iniciativas envía su indicador con la Logs Ingestion API al terminar.

**Fase 3. Visualización**

1. Libro de Azure Monitor con la evolución mensual de cada indicador frente a su umbral.
2. Alternativa: informe de Power BI conectado al workspace.

**Fase 4. Paquete de evidencias**

1. Runbook mensual que exporta los indicadores y los informes de cada iniciativa a CSV y JSON.
2. Guardarlos en un contenedor de Storage con directiva de inmutabilidad.
3. Enviar el enlace a auditoría.

**Fase 5. Capa de agente**

1. Azure OpenAI redacta el resumen ejecutivo del mes a partir de los indicadores: qué mejora, qué empeora y qué hacer.
2. Un responsable revisa el texto antes de enviarlo.

### G5.4 Qué se necesita

- Log Analytics con regla de recopilación de datos; rol Monitoring Metrics Publisher para la identidad administrada.
- Storage Account con inmutabilidad.
- Opcional: Power BI Pro y Azure OpenAI.
- Licencia: según los indicadores elegidos.

### G5.5 Problema

Cada auditoría (ENS, ISO 27001, NIS2, auditoría financiera de sistemas) pide evidencias parecidas sobre identidades: quién tiene privilegios, cómo se revisan, cuánto tarda en cerrarse una baja, qué cobertura de MFA hay. Prepararlas supone días de capturas de pantalla, exportaciones y hojas de cálculo, siempre en el último momento y con el riesgo de descubrir problemas cuando ya no hay tiempo de corregirlos.

### G5.6 Solución propuesta

1. Acordar con cumplimiento el catálogo de evidencias y su relación con cada control normativo.
2. Cada mes, el runbook genera los indicadores: cobertura de MFA y de métodos resistentes a phishing, cuentas privilegiadas y su estado, bajas procesadas y tiempo de cierre, revisiones de acceso completadas, cuentas inactivas, invitados y patrocinadores, cambios en políticas.
3. Reutiliza los datos que ya producen otras iniciativas (10, 13, 15, 28, 31, 48, 50).
4. Guarda las evidencias con fecha en una biblioteca documental de solo lectura.
5. Publica un panel con la evolución de los indicadores y alerta de los que empeoran.

### G5.7 Automatización frente a agentización

Generar y archivar evidencias es automatización (nivel 1). El agente redacta el informe narrativo (nivel 3): relaciona evidencias con controles, explica desviaciones y su plan de corrección, y ayuda a responder a las preguntas del auditor buscando la evidencia adecuada. Nunca modifica las evidencias.

### G5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Permisos de lectura de las iniciativas de origen | `User.Read.All`, `AuditLog.Read.All`, `RoleManagement.Read.Directory`, `AccessReview.Read.All`, `Policy.Read.All` | Generar indicadores |
| `Sites.Selected` (aplicación) | Escritura solo en la biblioteca de evidencias | Archivo |
| Licencia de Entra ID | La que exijan los indicadores incluidos (P1 o P2) | Según el alcance |

### G5.9 Riesgos

- **Indicadores mal definidos** que no convencen al auditor. Mitigación: definirlos junto con cumplimiento y con el auditor si es posible.
- **Evidencias manipulables**. Mitigación: biblioteca de solo lectura con retención y registro de accesos.
- **Informes que nadie mira** hasta la auditoría. Mitigación: alertas cuando un indicador empeora.

### G5.10 Valor

- Preparar una auditoría pasa de días a minutos.
- Problemas detectados con meses de antelación, no la semana de la auditoría.
- Una visión continua del estado de la identidad para dirección.

## G6. Iniciativa: Tickets repetitivos de identidad (n.º 52 del catálogo)

Analiza los tickets de soporte relacionados con identidad, identifica los repetitivos y los resuelve con autoservicio o con un agente que ejecuta acciones seguras.

### G6.1 Qué hace y para qué sirve

Una parte grande del toil de identidad llega por el gestor de tickets: contraseñas, MFA, accesos a grupos, licencias, invitados, bloqueos. Muchos son siempre iguales y se resuelven con los mismos pasos. Esta iniciativa clasifica los tickets de los últimos meses, mide cuáles son los más frecuentes y cuánto tiempo consumen, y para cada tipo decide si se elimina con autoservicio (SSPR, My Access, My Groups), con una automatización que lo resuelve sola o con un agente que conversa con el usuario y ejecuta la acción segura. Sirve para atacar el toil por donde realmente entra y medir cuánto se ahorra.

### G6.2 Cómo se podría agentizar

El agente es el centro de la iniciativa: en Teams o en el portal de soporte entiende la petición, comprueba la identidad del usuario, responde con la guía interna o ejecuta acciones seguras a través de runbooks (desbloquear, enviar un TAP, pedir un paquete de acceso), y deriva a una persona lo que no puede resolver, con el caso ya resumido.

### G6.3 Pasos para hacerlo realidad

**Fase 1. Datos del gestor de tickets**

1. Exportar 6 a 12 meses de tickets del gestor (ServiceNow, Jira Service Management u otro) por su API, con credencial guardada en Key Vault.
2. Quedarse con las colas de identidad y anonimizar los datos personales que no hagan falta.

**Fase 2. Clasificación**

1. Clasificar cada ticket por tipo con Azure OpenAI (contraseña, MFA, acceso a aplicación, grupo, licencia, invitado, bloqueo de AD, otros), validando una muestra a mano.
2. Calcular volumen, tiempo medio de resolución y tiempo total por tipo.
3. Priorizar los tipos que suman más horas.

**Fase 3. Decisión por tipo**

1. Autoservicio: SSPR con escritura diferida, My Access para paquetes de acceso, My Groups para grupos con owner.
2. Automatización: runbooks ya existentes de otras iniciativas (E6 para MFA, H5 para desbloqueos, G7 para accesos).
3. Agente: tipos que requieren conversación o comprobaciones.

**Fase 4. Agente de soporte**

1. Copilot Studio con la base de conocimiento interna como fuente.
2. Acciones conectadas a runbooks mediante Power Automate o webhooks, siempre con verificación de identidad previa.
3. Derivación a una persona con el ticket creado y el resumen de la conversación.

**Fase 5. Medición**

1. Panel mensual: tickets por tipo antes y después, porcentaje resuelto sin intervención humana y satisfacción del usuario.
2. Revisar cada mes las conversaciones fallidas para mejorar el agente.

**Fase 6. Reglas del agente**

1. Solo acciones de bajo riesgo y reversibles; nunca sobre cuentas privilegiadas.
2. Todo queda registrado en el ticket.

### G6.4 Qué se necesita

- API del gestor de tickets con credencial en Key Vault.
- Azure OpenAI para la clasificación (sección Plataforma base).
- Copilot Studio y Power Automate.
- Runbooks de las iniciativas E6, H5 y G7.
- Licencia: según las iniciativas reutilizadas; Copilot Studio.

### G6.5 Problema

El equipo de identidad dedica horas cada semana a tickets que se resuelven siempre igual. Nadie mide cuáles son ni cuánto cuestan, así que tampoco se prioriza eliminarlos.

### G6.6 Solución propuesta

1. Medir los tipos de ticket y su coste.
2. Eliminar con autoservicio lo que se pueda.
3. Automatizar lo repetitivo.
4. Poner un agente delante de lo que necesita conversación.

### G6.7 Automatización frente a agentización

La clasificación y la medición usan IA de forma auxiliar. La atención al usuario es plenamente agentizable, con acciones limitadas a runbooks seguros.

### G6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| API del gestor de tickets | Lectura y creación | Datos y derivación |
| Azure OpenAI | Cognitive Services OpenAI User | Clasificación |
| Runbooks existentes | Permisos de cada iniciativa | Acciones |
| Licencias | Copilot Studio | Agente |

### G6.9 Riesgos

- **Agente que actúa sobre la persona equivocada**. Mitigación: verificación de identidad antes de cualquier acción.
- **Datos personales en los tickets**. Mitigación: anonimizar y limitar la retención.
- **Expectativas excesivas**. Mitigación: empezar por los dos o tres tipos más frecuentes.

### G6.10 Valor

- Toil eliminado donde realmente se genera.
- Respuesta inmediata para el usuario.
- Ahorro medido en horas.

## G7. Iniciativa: Solicitudes de acceso (n.º 53 del catálogo)

Un agente conversacional en Teams atiende las peticiones de acceso ("necesito acceso a la carpeta de Finanzas", "añádeme a la app de nóminas"), identifica el grupo o paquete de acceso correcto y lanza la solicitud al aprobador, sin pasar por el equipo de identidad.

### G7.1 Qué hace y para qué sirve

Los accesos más habituales (carpetas, aplicaciones, sitios, grupos) se publican como paquetes de acceso en Entitlement Management, cada uno con su aprobador y una caducidad. Un agente en Teams atiende las peticiones de los empleados en lenguaje natural, identifica el paquete correcto y abre la solicitud. El aprobador recibe la petición con la justificación, decide, y Entra concede el acceso y lo retira al caducar. Si no hay paquete que encaje, se abre un ticket ya resumido. Sirve para eliminar los tickets repetitivos de acceso, responder en minutos en lugar de días y evitar que los accesos se acumulen sin fecha de fin.

### G7.2 Cómo se podría agentizar

Aquí el agente es la pieza central, porque el problema está en la entrada: entender lo que pide la persona. Un empleado escribe «necesito ver los informes de ventas del trimestre» y el agente busca en el catálogo, pregunta lo necesario para afinar («¿solo lectura o también edición?»), explica qué incluye el paquete y crea la solicitud en nombre del usuario. Nunca concede accesos: solo prepara la petición para que la apruebe el responsable. Si detecta peticiones frecuentes sin paquete, propone al equipo de identidad crear uno nuevo, de modo que el catálogo mejora con el uso.

### G7.3 Pasos para hacerlo realidad

**Fase 1. Diseño del modelo de acceso**

1. Inventariar con los responsables de negocio los accesos más pedidos (grupos, aplicaciones, sitios de SharePoint, roles).
2. Agruparlos por departamento o función en catálogos y definir cada paquete de acceso: recursos, quién puede pedirlo, aprobadores, duración y revisión.
3. Delegar la gestión de cada catálogo a su responsable (rol Catalog owner).

**Fase 2. Construcción en Entitlement Management**

1. New-MgEntitlementManagementCatalog para cada catálogo y New-MgEntitlementManagementResourceRequest para añadir los recursos.
2. New-MgEntitlementManagementAccessPackage y New-MgEntitlementManagementAssignmentPolicy con aprobación del responsable, caducidad (por ejemplo 180 días) y revisión de acceso.
3. Probar en el tenant de pruebas el ciclo completo: petición, aprobación, asignación y caducidad.

**Fase 3. Punto único de petición**

1. Publicar el portal My Access (myaccess.microsoft.com) y comunicarlo como única vía de petición.
2. Cerrar las vías antiguas (correos al soporte) con una respuesta automática que redirige al portal.

**Fase 4. Recursos fuera de Entra**

1. Crear extensiones personalizadas (Logic Apps) para recursos que Entra no gestiona.
2. Para grupos de AD: la Logic App llama a un runbook en el Hybrid Runbook Worker que ejecuta Add-ADGroupMember con una gMSA delegada solo sobre esa OU.

**Fase 5. Capa de agente**

1. Agente de Copilot Studio en Teams que entiende la petición en lenguaje natural.
2. Busca el paquete adecuado (GET identityGovernance/entitlementManagement/accessPackages) y lo propone al usuario.
3. Con permisos delegados del usuario, crea la solicitud (POST assignmentRequests); la aprobación sigue el flujo nativo.
4. Medir el tiempo medio desde la petición hasta el acceso y el número de tickets evitados.

### G7.4 Qué se necesita

- Rol Identity Governance Administrator.
- Graph: EntitlementManagement.ReadWrite.All (configuración); delegado EntitlementManagement.ReadWrite.All para el agente.
- Copilot Studio.
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias para recursos de AD.
- Licencia: Microsoft Entra ID Governance.

### G7.5 Problema

Una parte notable de los tickets del equipo de identidad son peticiones de acceso a grupos, aplicaciones o sitios. El trabajo es siempre el mismo: averiguar qué grupo da ese acceso, pedir aprobación al responsable por correo, esperar, añadir al usuario y cerrar el ticket. Es toil en estado puro, y además deja accesos sin fecha de caducidad.

### G7.6 Solución propuesta

1. Publicar los accesos habituales como paquetes de acceso de Entitlement Management, cada uno con su aprobador y su caducidad (por ejemplo, 12 meses).
2. Crear un agente en Copilot Studio, disponible en Teams, que entiende la petición en lenguaje natural.
3. El agente busca el paquete que encaja, se lo explica al usuario y abre la solicitud en su nombre.
4. El aprobador recibe la petición con la justificación y aprueba o rechaza; Entra concede el acceso y lo retira al caducar.
5. Si ningún paquete encaja, el agente crea un ticket para el equipo de identidad con la petición ya resumida.

### G7.7 Automatización frente a agentización

Conceder, revisar y retirar el acceso es automatización que ya ofrece Entitlement Management. La agentización está en la entrada: traducir "lo que el usuario dice" a "el paquete de acceso correcto", que es justo la parte que hoy consume tiempo del equipo. El agente nunca concede accesos: solo prepara la solicitud que aprueba el responsable (nivel 3).

### G7.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `EntitlementManagement.Read.All` (aplicación) | Catálogo de paquetes de acceso | Que el agente encuentre el paquete |
| Permiso delegado del usuario | La solicitud se crea en nombre del usuario que pregunta | Trazabilidad y ninguna elevación de privilegios |
| Licencia de Entra ID | ID Governance (o P2 para funciones básicas de Entitlement Management) | Paquetes de acceso con aprobación y caducidad |
| Copilot Studio | Licencia o consumo por mensajes | Plataforma del agente |

### G7.9 Riesgos

- **El agente elige un paquete equivocado** y pide más acceso del necesario. Mitigación: el aprobador ve el paquete exacto y la justificación antes de aprobar.
- **Aprobadores que aprueban todo**. Mitigación: revisiones de acceso periódicas y caducidad obligatoria.
- **Catálogo pobre**: si hay pocos paquetes, el agente deriva casi todo a tickets. Mitigación: empezar por los 10 accesos más pedidos.

### G7.10 Valor

- Menos tickets de acceso y respuesta en minutos en lugar de días.
- Accesos con caducidad por defecto, lo que reduce la acumulación de permisos.
- Una experiencia visible para toda la empresa, ideal para demostrar el valor de la agentización.


---

[Volver al inicio](../README.md)

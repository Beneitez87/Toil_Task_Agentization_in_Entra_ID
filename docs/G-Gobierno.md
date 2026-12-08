# G. Gobierno y operaciones

Más allá de la seguridad, la administración de identidades genera trabajo de gestión: licencias, solicitudes, revisiones periódicas, evidencias para auditoría. Estas cinco iniciativas lo convierten en procesos que funcionan solos y dejan rastro.

## G1. Iniciativa: Licencias (n.º 8 del catálogo)

Un informe semanal detecta los errores de asignación de licencias por grupo, avisa cuando queden pocas licencias libres de un producto y lista las licencias asignadas a cuentas que no las usan.

### G1.1 Qué hace y para qué sirve

Cada día se detectan los errores de asignación de licencias por grupo, como un conflicto de planes, la falta de licencias libres o la falta de ubicación de uso, y se avisa cuando a un producto le queda poco margen. Cada semana se cruzan las licencias asignadas con los informes de uso de Microsoft 365 para encontrar licencias pagadas que nadie usa. Los errores triviales, como la ubicación de uso vacía, se corrigen solos con un valor acordado. Quien gestiona las compras recibe un resumen con el ahorro potencial en euros. Sirve para que ningún usuario se quede sin servicio por un error silencioso y para reducir el gasto en licencias con datos.

### G1.2 Cómo se podría agentizar

El agente actúa como un analista de licencias. Para cada usuario con una licencia cara, revisa qué funciones usa realmente y recomienda un plan más ajustado, explicando qué perdería («usa correo, Teams y Office, pero no las funciones de seguridad ni Power BI Pro de E5; una E3 cubriría su uso»). Agrupa las recomendaciones en una propuesta para el responsable del presupuesto con el ahorro estimado. También puede prever cuándo se agotarán las licencias de un producto según el ritmo de altas y avisar antes de que ocurra.

### G1.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Organization.Read.All, User.Read.All, Group.Read.All, Reports.Read.All y AuditLog.Read.All.
2. Get-MgSubscribedSku para comparar prepaidUnits y consumedUnits; alertar por debajo del 5 % libre.
3. Errores de licencias por grupo: Get-MgGroup -Filter "hasMembersWithLicenseErrors eq true" y Get-MgGroupMemberWithLicenseError.
4. Licencias en cuentas deshabilitadas o sin actividad en 90 días (assignedLicenses y signInActivity) y licencias directas (licenseAssignmentStates sin assignedByGroup).
5. Uso por servicio: Get-MgReportOffice365ActiveUserDetail -Period D90.
6. Informe mensual de ahorro para Finanzas con una tabla de precios en Storage; retirada con Set-MgUserLicense tras aprobación.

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
3. Cada semana cruza las licencias asignadas con los informes de uso de Microsoft 365 y con la inactividad de la iniciativa 2.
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

## G2. Iniciativa: Solicitudes de acceso (n.º 9 del catálogo)

Un agente conversacional en Teams atiende las peticiones de acceso ("necesito acceso a la carpeta de Finanzas", "añádeme a la app de nóminas"), identifica el grupo o paquete de acceso correcto y lanza la solicitud al aprobador, sin pasar por el equipo de identidad.

### G2.1 Qué hace y para qué sirve

Los accesos más habituales (carpetas, aplicaciones, sitios, grupos) se publican como paquetes de acceso en Entitlement Management, cada uno con su aprobador y una caducidad. Un agente en Teams atiende las peticiones de los empleados en lenguaje natural, identifica el paquete correcto y abre la solicitud. El aprobador recibe la petición con la justificación, decide, y Entra concede el acceso y lo retira al caducar. Si no hay paquete que encaje, se abre un ticket ya resumido. Sirve para eliminar los tickets repetitivos de acceso, responder en minutos en lugar de días y evitar que los accesos se acumulen sin fecha de fin.

### G2.2 Cómo se podría agentizar

Aquí el agente es la pieza central, porque el problema está en la entrada: entender lo que pide la persona. Un empleado escribe «necesito ver los informes de ventas del trimestre» y el agente busca en el catálogo, pregunta lo necesario para afinar («¿solo lectura o también edición?»), explica qué incluye el paquete y crea la solicitud en nombre del usuario. Nunca concede accesos: solo prepara la petición para que la apruebe el responsable. Si detecta peticiones frecuentes sin paquete, propone al equipo de identidad crear uno nuevo, de modo que el catálogo mejora con el uso.

### G2.3 Pasos para hacerlo realidad

1. Modelar catálogos y paquetes de acceso en Entitlement Management (New-MgEntitlementManagementCatalog, New-MgEntitlementManagementAccessPackage) con directivas de aprobación del responsable, caducidad y revisión.
2. Publicar el portal My Access como punto único de petición.
3. Agente de Copilot Studio en Teams: entiende la petición en lenguaje natural, busca el paquete adecuado (GET identityGovernance/entitlementManagement/accessPackages) y crea la solicitud en nombre del usuario con permisos delegados.
4. Aprobaciones por el flujo nativo de Entitlement Management.
5. Extensiones personalizadas (Logic Apps) para recursos que Entra no gestiona, como grupos de AD vía Hybrid Runbook Worker.

### G2.4 Qué se necesita

- Rol Identity Governance Administrator.
- Graph: EntitlementManagement.ReadWrite.All (configuración); delegado EntitlementManagement.ReadWrite.All para el agente.
- Copilot Studio.
- Hybrid Runbook Worker en un servidor unido al dominio, con permisos delegados solo en las OU necesarias para recursos de AD.
- Licencia: Microsoft Entra ID Governance.

### G2.5 Problema

Una parte notable de los tickets del equipo de identidad son peticiones de acceso a grupos, aplicaciones o sitios. El trabajo es siempre el mismo: averiguar qué grupo da ese acceso, pedir aprobación al responsable por correo, esperar, añadir al usuario y cerrar el ticket. Es toil en estado puro, y además deja accesos sin fecha de caducidad.

### G2.6 Solución propuesta

1. Publicar los accesos habituales como paquetes de acceso de Entitlement Management, cada uno con su aprobador y su caducidad (por ejemplo, 12 meses).
2. Crear un agente en Copilot Studio, disponible en Teams, que entiende la petición en lenguaje natural.
3. El agente busca el paquete que encaja, se lo explica al usuario y abre la solicitud en su nombre.
4. El aprobador recibe la petición con la justificación y aprueba o rechaza; Entra concede el acceso y lo retira al caducar.
5. Si ningún paquete encaja, el agente crea un ticket para el equipo de identidad con la petición ya resumida.

### G2.7 Automatización frente a agentización

Conceder, revisar y retirar el acceso es automatización que ya ofrece Entitlement Management. La agentización está en la entrada: traducir "lo que el usuario dice" a "el paquete de acceso correcto", que es justo la parte que hoy consume tiempo del equipo. El agente nunca concede accesos: solo prepara la solicitud que aprueba el responsable (nivel 3).

### G2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `EntitlementManagement.Read.All` (aplicación) | Catálogo de paquetes de acceso | Que el agente encuentre el paquete |
| Permiso delegado del usuario | La solicitud se crea en nombre del usuario que pregunta | Trazabilidad y ninguna elevación de privilegios |
| Licencia de Entra ID | ID Governance (o P2 para funciones básicas de Entitlement Management) | Paquetes de acceso con aprobación y caducidad |
| Copilot Studio | Licencia o consumo por mensajes | Plataforma del agente |

### G2.9 Riesgos

- **El agente elige un paquete equivocado** y pide más acceso del necesario. Mitigación: el aprobador ve el paquete exacto y la justificación antes de aprobar.
- **Aprobadores que aprueban todo**. Mitigación: revisiones de acceso periódicas y caducidad obligatoria.
- **Catálogo pobre**: si hay pocos paquetes, el agente deriva casi todo a tickets. Mitigación: empezar por los 10 accesos más pedidos.

### G2.10 Valor

- Menos tickets de acceso y respuesta en minutos en lugar de días.
- Accesos con caducidad por defecto, lo que reduce la acumulación de permisos.
- Una experiencia visible para toda la empresa, ideal para demostrar el valor de la agentización.

## G3. Iniciativa: Revisiones de acceso (n.º 34 del catálogo)

Un seguimiento diario de las revisiones de acceso abiertas recuerda a los revisores pendientes, escala a su manager, da contexto para decidir y publica al cierre un resumen de lo decidido y aplicado.

### G3.1 Qué hace y para qué sirve

Las revisiones de acceso de Entra piden periódicamente a managers u owners que confirmen si cada persona debe seguir teniendo un acceso. El problema es que muchos revisores no responden a tiempo y la revisión se cierra sin decisiones. La iniciativa sigue cada revisión abierta, envía recordatorios escalonados a los revisores pendientes, avisa a su manager si no responden, informa del avance al equipo de identidad y, al cerrar, publica un resumen de lo decidido y de lo aplicado. Sirve para que las revisiones de acceso cumplan su propósito y no sean un trámite que se cierra solo, y para tener evidencias sólidas para auditoría.

### G3.2 Cómo se podría agentizar

El agente ayuda a cada revisor a decidir con datos: para cada persona que revisar, resume cuándo usó el acceso por última vez, si su puesto encaja con él y qué recomienda Entra, y explica en lenguaje llano qué concede ese acceso. Puede atender por Teams las dudas del revisor («¿qué es este grupo?») y, al final, redactar el informe de la revisión con las decisiones y su justificación. La decisión sigue siendo del revisor.

### G3.3 Pasos para hacerlo realidad

1. Crear las revisiones con New-MgIdentityGovernanceAccessReviewDefinition: ámbito (grupos con invitados, roles, apps), revisores (owners o responsables), periodicidad trimestral, autoApplyDecisionsEnabled y recomendaciones por inactividad.
2. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): AccessReview.ReadWrite.All.
3. Seguimiento: Get-MgIdentityGovernanceAccessReviewDefinitionInstance y sus decisiones; recordatorio con POST .../instances/{id}/sendReminder.
4. Escalado al responsable del revisor si no responde.
5. Exportar las decisiones a un blob inmutable como evidencia de auditoría.
6. Capa de agente: resume para cada revisor qué uso real tiene cada acceso.

### G3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: AccessReview.ReadWrite.All.
- Storage Account con directiva de inmutabilidad.
- Licencia: P2 o Microsoft Entra ID Governance.

### G3.5 Problema

Las revisiones de acceso son la herramienta de Entra para confirmar periódicamente que cada persona debe seguir teniendo un acceso. Pero muchos revisores las ignoran, reciben un correo genérico que no entienden o aprueban todo para terminar antes. La revisión se cierra con decisiones por defecto, el equipo de identidad persigue a los rezagados a mano y la evidencia para auditoría es débil.

### G3.6 Solución propuesta

1. Cada día, el runbook lista las revisiones abiertas y las decisiones pendientes por revisor.
2. Envía recordatorios escalonados: a mitad de plazo, a falta de 3 días y el último día.
3. Si un revisor no responde, avisa a su manager y al equipo de identidad.
4. Configura las revisiones para que apliquen las decisiones automáticamente al cierre y usen las recomendaciones de Entra cuando no hay respuesta.
5. Al cerrar, publica un resumen: accesos revisados, retirados, mantenidos y sin respuesta.
6. Guarda el resumen como evidencia (enlace con la iniciativa 36).

### G3.7 Automatización frente a agentización

El seguimiento, los recordatorios y la aplicación de decisiones son automatización (nivel 2 y 4 en lo que Entra ya aplica). El agente ayuda a decidir (nivel 3): para cada acceso pendiente resume el uso reciente, el encaje con el puesto y la recomendación de Entra, y atiende las dudas del revisor. La decisión sigue siendo del revisor.

### G3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `AccessReview.Read.All` (aplicación) | Revisiones, instancias y decisiones | Seguimiento |
| `User.Read.All` (aplicación) | Managers de los revisores | Escalado |
| `Mail.Send` acotado | Mismo buzón remitente | Recordatorios |
| Licencia de Entra ID | P2 o ID Governance | Requisito de las revisiones de acceso |

### G3.9 Riesgos

- **Revisores que aprueban todo** para quitarse el recordatorio. Mitigación: mostrar el uso real y medir la tasa de aprobación por revisor.
- **Retiradas automáticas indeseadas** cuando nadie responde. Mitigación: elegir con cuidado la acción por defecto de cada revisión.
- **Fatiga de revisiones** si se lanzan demasiadas. Mitigación: revisar solo accesos sensibles y con la frecuencia justa.

### G3.10 Valor

- Revisiones completadas a tiempo y con decisiones informadas.
- Evidencia sólida de control de accesos para auditorías.
- Menos accesos acumulados sin justificación.

## G4. Iniciativa: Copia y control de deriva de la configuración (n.º 35 del catálogo)

La configuración de Entra se exporta cada día a un repositorio con control de versiones, cada cambio se convierte en una diferencia legible y se alerta de todo lo que se aparta de la línea base aprobada.

### G4.1 Qué hace y para qué sirve

La configuración de Entra (acceso condicional, métodos de autenticación, configuración de usuarios y grupos, acceso entre tenants, roles personalizados) se exporta cada día a un repositorio con control de versiones. Cada cambio queda registrado como una diferencia legible, se compara con la línea base aprobada y se alerta de lo que no estaba previsto. Sirve para poder responder siempre a «¿qué cambió y cuándo?», recuperar una configuración anterior si un cambio sale mal y detectar desviaciones respecto al estándar de seguridad acordado.

### G4.2 Cómo se podría agentizar

El agente explica cada diferencia en lenguaje llano y valora su impacto: «se ha quitado el grupo de administradores de la exclusión de esta política; desde ahora se les exigirá dispositivo conforme». Relaciona el cambio con quién lo hizo y con un ticket de cambio si existe, y propone revertir lo que no está justificado. También puede responder preguntas sobre la historia de la configuración («¿cuándo se activó la passkey para todos?»).

### G4.3 Pasos para hacerlo realidad

1. Registrar una app con certificado guardado en Key Vault para Microsoft365DSC; calcular sus permisos con Get-M365DSCCompiledPermissionList.
2. Exportar la línea base: Export-M365DSCConfiguration -Components AADConditionalAccessPolicy,AADAuthenticationMethodPolicy,AADNamedLocationPolicy,... y guardarla en Git.
3. Cada día (pipeline de GitHub Actions o Azure DevOps con agente propio): exportar de nuevo y comparar con New-M365DSCDeltaReport.
4. Si hay diferencias, enviar el informe a Teams con quién hizo el cambio (AuditLogs).
5. Remediación opcional desde el pipeline con aprobación manual.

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

## G5. Iniciativa: Informes de cumplimiento (n.º 36 del catálogo)

Cada mes se genera y archiva el paquete de evidencias de identidad que piden las auditorías y normativas, con un informe que relaciona cada evidencia con su control y explica las desviaciones.

### G5.1 Qué hace y para qué sirve

Cada mes se genera de forma automática el paquete de evidencias de identidad que piden auditorías y normativas como ENS, ISO 27001 o NIS2: cobertura de MFA, cuentas privilegiadas y su revisión, bajas procesadas y tiempo de cierre, revisiones de acceso completadas, cuentas inactivas, invitados y sus patrocinadores, cambios en políticas. Cada evidencia se guarda con fecha en un repositorio documental. Sirve para que preparar una auditoría deje de ser una semana de capturas de pantalla y consultas manuales, y para detectar a tiempo los indicadores que empeoran.

### G5.2 Cómo se podría agentizar

El agente redacta el informe narrativo que acompaña a los datos, relacionando cada evidencia con el control normativo que satisface y explicando las desviaciones y su plan de corrección. Responde a las preguntas del auditor buscando la evidencia correspondiente y puede preparar un borrador de respuesta a cada hallazgo. Nunca altera las evidencias: solo las organiza y las explica.

### G5.3 Pasos para hacerlo realidad

1. Definir los indicadores: % de MFA, administradores permanentes, invitados sin patrocinador, cuentas inactivas, cobertura de acceso condicional.
2. Los runbooks de otras iniciativas envían sus resultados a una tabla personalizada de Log Analytics mediante la Logs Ingestion API (regla de recopilación de datos).
3. Libro de Azure Monitor o informe de Power BI con la evolución mensual.
4. Paquete de evidencias (CSV y JSON) en un blob con directiva de inmutabilidad.
5. Capa de agente: Azure OpenAI redacta el resumen ejecutivo del mes a partir de los indicadores.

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
3. Reutiliza los datos que ya producen otras iniciativas (2, 3, 6, 17, 26, 34, 35).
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


---

[Volver al inicio](../README.md)

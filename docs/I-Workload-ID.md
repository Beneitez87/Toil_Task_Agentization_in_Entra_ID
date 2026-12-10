# I. Microsoft Entra Workload ID (propuesta de Microsoft)

Microsoft propone una prueba de Microsoft Entra Workload ID para proteger y gobernar las identidades de aplicaciones: app registrations, service principals e identidades administradas. La prueba se organiza en ocho casos de uso, y cada uno se recoge aquí como una iniciativa con ficha roja 🔴. Se mantiene el orden de los casos de la propuesta para poder seguirla tal cual. Los casos 1, 2, 3, 6 y 8 son quick wins de 10 a 15 minutos que no afectan a producción. Los casos 4 y 5 usan una aplicación de prueba (`sp-poc-wid-test`) y el 7 una identidad administrada de prueba (`mi-poc-wid`). Casi todas las capacidades requieren la licencia Microsoft Entra Workload ID Premium, que Microsoft facilita en modo de prueba. Además de los pasos de la prueba, cada ficha explica cómo automatizar y agentizar el resultado para que no se quede en una demostración puntual.

## I1. Iniciativa: Higiene de aplicaciones con las recomendaciones de Entra (n.º 61 del catálogo) 🔴

Caso 1 de la propuesta (quick win). Usa las recomendaciones de Entra para obtener una lista priorizada de aplicaciones sin uso, credenciales sin uso y secretos o certificados que caducan en los próximos 30 días, y las resuelve una a una.

### I1.1 Qué hace y para qué sirve

Entra evalúa el tenant de forma periódica y publica recomendaciones en Entra ID, Overview, Recommendations. Con Workload ID Premium aparecen cuatro centradas en aplicaciones: Remove unused applications (apps sin tokens en 90 días), Remove unused credentials from applications, Renew expiring application credentials y Renew expiring service principal credentials. Cada recomendación muestra los recursos afectados y un acceso directo a Certificates & secrets de la aplicación. La iniciativa consiste en revisar esas cuatro listas, eliminar las credenciales sin uso, renovar las que caducan (mejor con certificado que con secreto) y marcar cada recomendación como Completed, Postponed o Dismissed. Sirve para reducir la superficie de ataque y evitar caídas por credenciales caducadas con muy poco esfuerzo, y complementa las iniciativas 1 (caducidad de secretos) y 5 (permisos excesivos y apps sin uso) con un dato que calcula el propio Microsoft.

### I1.2 Cómo se podría agentizar

Las recomendaciones se pueden leer por Graph, así que un runbook semanal puede recoger los recursos afectados y repartirlos entre los owners de cada aplicación. El agente redacta para cada owner un mensaje claro («esta credencial no se usa desde hace 120 días; si nadie la necesita, la retiraremos el día X») y propone el estado de cada recomendación según las respuestas. Eliminar credenciales o aplicaciones sigue siendo una decisión humana.

### I1.3 Pasos para hacerlo realidad

**Fase 1. Prueba guiada (10 a 15 minutos)**

1. Entrar en entra.microsoft.com e ir a Entra ID, Overview, Recommendations.
2. Abrir las cuatro recomendaciones: Remove unused applications, Remove unused credentials from applications, Renew expiring application credentials y Renew expiring service principal credentials.
3. Anotar el número de Impacted resources de cada una, como línea base para comparar al final de la prueba.
4. En Impacted resources, pulsar More details y después Update credential para llegar a Certificates & secrets de la aplicación.
5. Eliminar las credenciales sin uso y renovar las que caducan, preferiblemente con un certificado en lugar de un secreto.
6. Marcar cada recomendación como Completed, Postponed o Dismissed según lo decidido.

**Fase 2. Automatización del inventario**

1. Conceder a la identidad administrada de la plataforma base el permiso `DirectoryRecommendations.Read.All` y `Application.Read.All`.
2. Crear el runbook `Get-RecomendacionesApps`, conectar con `Connect-MgGraph -Identity` y leer las recomendaciones con `Invoke-MgGraphRequest -Uri "https://graph.microsoft.com/beta/directory/recommendations"`.
3. Filtrar las cuatro recomendaciones de aplicaciones por su `recommendationType` y leer sus recursos afectados en `.../recommendations/{id}/impactedResources`.
4. Para cada recurso, obtener la aplicación y sus owners con `Get-MgApplication` y `Get-MgApplicationOwner`.
5. Guardar el resultado en la tabla de Storage de la plataforma base con la fecha de la evaluación.

**Fase 3. Avisos a los owners**

1. Agrupar los recursos afectados por owner y enviar un único correo semanal con la lista y la fecha límite.
2. Las aplicaciones sin owner van al buzón del equipo de identidad (enlace con la iniciativa 3).
3. Evitar duplicados con la iniciativa 1: si la credencial ya está en su circuito de avisos, no se repite el aviso.

**Fase 4. Seguimiento y medición**

1. Comparar cada semana el número de Impacted resources con la línea base.
2. Publicar la tendencia en el informe mensual o en un libro de Azure Monitor.

**Fase 5. Capa de agente**

1. El agente redacta el mensaje de cada owner y resume sus respuestas.
2. Propone el estado de cada recomendación (Completed, Postponed o Dismissed) para que lo confirme una persona.

### I1.4 Qué se necesita

- Licencia Microsoft Entra Workload ID Premium (App Health Recommendations) para las cuatro recomendaciones de aplicaciones.
- Rol para la prueba: Application Administrator o Cloud Application Administrator para renovar credenciales.
- Graph para la automatización: DirectoryRecommendations.Read.All y Application.Read.All.
- La plataforma base (Automation Account, identidad administrada, Storage y correo).

### I1.5 Problema

Las credenciales sin uso y las aplicaciones abandonadas se acumulan sin que nadie lo note, y las que caducan provocan caídas. Calcular el uso real de cada credencial a mano es costoso.

### I1.6 Solución propuesta

1. Usar las recomendaciones de Entra como fuente de verdad sobre uso y caducidad.
2. Resolver los recursos afectados con sus owners.
3. Automatizar el reparto semanal y medir la tendencia.

### I1.7 Automatización frente a agentización

Leer y repartir las recomendaciones es automatización (niveles 1 y 2). Redactar los avisos y proponer el estado de cada recomendación es agentizable (nivel 3). Borrar credenciales o aplicaciones lo decide una persona.

### I1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph DirectoryRecommendations.Read.All | Lectura de recomendaciones | Inventario |
| Graph Application.Read.All | Aplicaciones y owners | Reparto de avisos |
| Rol Cloud Application Administrator | Solo para personas, con PIM | Renovar o eliminar credenciales |
| Licencias | Workload ID Premium | App Health Recommendations |

### I1.9 Riesgos

- **Eliminar una credencial que sí se usa** en un proceso esporádico (anual, de cierre). Mitigación: confirmar con el owner y conservar la referencia para poder volver a crearla.
- **Doble aviso con la iniciativa 1**. Mitigación: cruzar ambas listas antes de enviar.

### I1.10 Valor

- Menos superficie de ataque en pocos minutos.
- Menos caídas por credenciales caducadas.
- Una cifra objetiva (Impacted resources) para medir el progreso.

## I2. Iniciativa: Descubrimiento de aplicaciones en riesgo (n.º 62 del catálogo) 🔴

Caso 2 de la propuesta (quick win). Revisa los service principals que ID Protection ya ha marcado en riesgo (credenciales filtradas, actividad anómala, tráfico de API sospechoso o apps maliciosas) y toma una decisión sobre cada uno.

### I2.1 Qué hace y para qué sirve

ID Protection analiza los inicios de sesión y la actividad de los service principals del tenant y calcula un nivel de riesgo para cada uno. La iniciativa revisa la vista Risky workload identities, consulta las detecciones concretas en Risk detections (pestaña Workload identity detections) y decide para cada aplicación: confirmar el compromiso, descartar el riesgo o deshabilitar el service principal para contenerlo. Si se confirma un compromiso, se rotan sus credenciales y los secretos de Key Vault a los que tenga acceso. Sirve para tener, desde el primer día, un inventario de aplicaciones en riesgo con una decisión documentada para cada una.

### I2.2 Cómo se podría agentizar

Un runbook diario lee las aplicaciones en riesgo y sus detecciones por Graph y abre un caso por cada novedad. El agente investiga cada caso: resume qué detección saltó, desde qué IP y contra qué recursos, compara con el comportamiento habitual de la aplicación y propone confirmar, descartar o deshabilitar, con su razonamiento. La decisión y la rotación de credenciales las aprueba una persona.

### I2.3 Pasos para hacerlo realidad

**Fase 1. Prueba guiada (10 a 15 minutos)**

1. Ir a ID Protection, Risky workload identities.
2. Revisar el nivel de riesgo, el estado y el detalle de cada service principal, y exportar la lista a CSV como línea base.
3. Ir a ID Protection, Risk detections, pestaña Workload identity detections, y revisar el tipo de cada detección (Leaked credentials, Suspicious sign-ins, Anomalous service principal activity, Suspicious API traffic, entre otras).
4. Para cada aplicación, elegir Confirm compromised, Dismiss risk o Disable service principal si hay que contenerla de inmediato.
5. Si se confirma un compromiso, rotar las credenciales: añadir una nueva (mejor un certificado), eliminar las antiguas y rotar los secretos de Key Vault a los que tenga acceso.

**Fase 2. Automatización de la detección**

1. Conceder a la identidad administrada `IdentityRiskyServicePrincipal.Read.All` y `Application.Read.All`.
2. Crear el runbook `Get-AppsEnRiesgo`: leer `GET /v1.0/identityProtection/riskyServicePrincipals` y `GET /v1.0/identityProtection/servicePrincipalRiskDetections` con `Invoke-MgGraphRequest`.
3. Comparar con la ejecución anterior (tabla de Storage) para quedarse solo con las novedades.
4. Publicar cada novedad en el canal de Teams de seguridad y avisar al owner de la aplicación.

**Fase 3. Procedimiento de respuesta**

1. Escribir el procedimiento de rotación: nueva credencial, despliegue, comprobación en los inicios de sesión y retirada de la antigua.
2. Documentar quién puede confirmar o descartar riesgo (Security Administrator o Security Operator, con PIM).

**Fase 4. Capa de agente**

1. El agente investiga cada caso y propone una decisión razonada.
2. Una persona confirma la decisión; el agente registra el resultado.

### I2.4 Qué se necesita

- Licencia Microsoft Entra Workload ID Premium (ID Protection para workload identities).
- Rol Security Administrator o Security Operator para confirmar o descartar riesgo.
- Graph: IdentityRiskyServicePrincipal.Read.All; IdentityRiskyServicePrincipal.ReadWrite.All solo para una identidad separada si se automatiza la respuesta.

### I2.5 Problema

Una aplicación comprometida actúa con sus propios permisos, a menudo amplios y sin MFA, y nadie revisa sus inicios de sesión como se revisan los de las personas.

### I2.6 Solución propuesta

1. Revisar las aplicaciones en riesgo y decidir sobre cada una.
2. Rotar credenciales cuando se confirme un compromiso.
3. Automatizar la detección de novedades y el aviso al owner.

### I2.7 Automatización frente a agentización

La detección es automatización (nivel 2). La investigación de cada caso es agentizable (nivel 3). Confirmar un compromiso o deshabilitar una aplicación es una decisión humana.

### I2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Graph IdentityRiskyServicePrincipal.Read.All | Lectura de riesgo | Detección |
| Rol Security Operator o Security Administrator | Personas, con PIM | Confirmar o descartar riesgo |
| Licencias | Workload ID Premium | ID Protection para workload identities |

### I2.9 Riesgos

- **Falsos positivos al principio**: la detección Suspicious sign-ins aprende el comportamiento normal durante 2 a 60 días y puede no aparecer en los primeros días. Mitigación: no sacar conclusiones en la primera semana.
- **Deshabilitar una aplicación crítica**. Mitigación: avisar al owner y tener preparado el procedimiento de reactivación.

### I2.10 Valor

- Visibilidad inmediata de las aplicaciones comprometidas.
- Decisión documentada para cada caso.
- Base para el bloqueo automático de los casos 3 y 5.

## I3. Iniciativa: Acceso condicional por riesgo en modo report-only (n.º 63 del catálogo) 🔴

Caso 3 de la propuesta (quick win). Crea una política de acceso condicional que bloquearía las aplicaciones propias con riesgo alto, pero solo en modo informe, para saber qué se habría bloqueado sin bloquear nada.

### I3.1 Qué hace y para qué sirve

El acceso condicional también se aplica a las workload identities: se puede bloquear un service principal por su nivel de riesgo o por su ubicación. Antes de activarlo, conviene saber qué aplicaciones se verían afectadas. La política CA-WID-01 se aplica a todos los service principals propios del tenant, a todos los recursos, con la condición de riesgo alto y el control Block access (el único disponible para workload identities), en modo Report-only. Después se revisan los inicios de sesión de service principals para ver qué aplicaciones habrían fallado. Sirve como base para activar la protección con seguridad.

### I3.2 Cómo se podría agentizar

Un runbook semanal consulta en Log Analytics los resultados report-only de las políticas CA-WID y prepara un informe por aplicación. El agente explica cada posible bloqueo (por qué la aplicación tenía riesgo alto, si es crítica, quién es el owner) y recomienda cuándo pasar la política de Report-only a On. El cambio de estado lo aprueba una persona.

### I3.3 Pasos para hacerlo realidad

**Fase 1. Prueba guiada (10 a 15 minutos)**

1. Ir a Entra ID, Conditional Access, Policies, y pulsar New policy. Nombre: `CA-WID-01 Block high risk SP (report-only)`.
2. En Users or workload identities, elegir What does this policy apply to? = Workload identities. En Include, seleccionar All owned service principals.
3. En Target resources, elegir All resources.
4. En Conditions, Service principal risk, poner Configure = Yes, marcar High y pulsar Done.
5. En Grant, elegir Block access.
6. En Enable policy, elegir Report-only y pulsar Create.
7. Comprobar en Entra ID, Monitoring & health, Sign-in logs, Service principal sign-ins: abrir un evento y revisar la pestaña Report-only. El resultado Report-only: Failure indica una aplicación que se habría bloqueado.

**Fase 2. Política como código**

1. Exportar la política con `Get-MgIdentityConditionalAccessPolicy` y guardarla en el repositorio.
2. Para recrearla por código, `New-MgIdentityConditionalAccessPolicy` con `conditions.clientApplications.includeServicePrincipals = @("ServicePrincipalsInMyTenant")`, `conditions.servicePrincipalRiskLevels = @("high")`, `grantControls.builtInControls = @("block")` y `state = "enabledForReportingButNotEnforced"`.

**Fase 3. Informe de impacto**

1. Consulta KQL sobre `AADServicePrincipalSignInLogs`: expandir `ConditionalAccessPolicies` y filtrar las políticas que empiezan por `CA-WID` (la consulta «Impacto de las políticas» del anexo de Microsoft).
2. Runbook semanal que ejecuta la consulta y envía el resumen al equipo de identidad.

**Fase 4. Paso a producción**

1. Tras dos a cuatro semanas sin impactos inesperados, pasar la política a On con un cambio aprobado.
2. Mantener la política report-only para nuevas condiciones (por ejemplo, riesgo medio).

**Fase 5. Capa de agente**

1. El agente explica cada posible bloqueo y recomienda el momento del paso a On.

### I3.4 Qué se necesita

- Licencia Microsoft Entra Workload ID Premium (acceso condicional para workload identities).
- Rol Conditional Access Administrator para crear la política.
- Log Analytics con ServicePrincipalSignInLogs para el informe (ver iniciativa 68).
- Graph: Policy.Read.All y Policy.ReadWrite.ConditionalAccess para gestionar la política por código.

### I3.5 Problema

Bloquear aplicaciones por riesgo sin saber a cuáles afecta puede parar procesos críticos, y por eso la protección nunca se activa.

### I3.6 Solución propuesta

1. Crear la política en modo informe.
2. Medir su impacto durante unas semanas.
3. Activarla con datos.

### I3.7 Automatización frente a agentización

La política y el informe son automatización (nivel 1). La recomendación de cuándo activarla es agentizable (nivel 3). El paso a On es una decisión humana.

### I3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Rol Conditional Access Administrator | Personas, con PIM | Crear y cambiar la política |
| Graph Policy.Read.All | Lectura | Exportar la política |
| Licencias | Workload ID Premium; P1 para exportar los registros | Acceso condicional para workload identities |

### I3.9 Riesgos

- **Pasar a On sin revisar el informe**. Mitigación: puerta de control con el informe de impacto.
- **La política no cubre identidades administradas**: el acceso condicional no se aplica a ellas. Mitigación: gobernarlas con la iniciativa 67.

### I3.10 Valor

- Protección por riesgo activable sin sorpresas.
- Visibilidad de qué aplicaciones tienen riesgo alto en la práctica.

## I4. Iniciativa: Bloqueo de aplicaciones fuera de las IP corporativas (n.º 64 del catálogo) 🔴

Caso 4 de la propuesta. Una política de acceso condicional impide que una aplicación obtenga tokens desde fuera de los rangos IP autorizados, de modo que un secreto filtrado no sirve desde fuera.

### I4.1 Qué hace y para qué sirve

Muchas aplicaciones solo deberían autenticarse desde los servidores o pipelines de la empresa. Si se filtra su secreto, un atacante podría usarlo desde cualquier lugar. Con una ubicación con nombre que recoge las IP públicas de salida corporativas y una política que bloquea al service principal fuera de ellas, el secreto filtrado deja de ser útil. La prueba se hace sobre la aplicación `sp-poc-wid-test` y se valida con un script ejecutado desde dentro y desde fuera de la red. Es el caso más demostrativo del valor de Workload ID y, en producción, se extiende aplicación por aplicación.

### I4.2 Cómo se podría agentizar

La parte laboriosa en producción es saber desde qué IP se autentica cada aplicación. Un runbook mensual obtiene ese inventario de Log Analytics (la consulta «Inventario de inicios de sesión de apps» del anexo de Microsoft). El agente propone, para cada aplicación, si es candidata al bloqueo por IP, qué rangos necesita y qué riesgo tiene incluirla, y prepara el cambio para que lo apruebe una persona. También vigila los bloqueos AADSTS53003 y avisa si una aplicación legítima empieza a fallar.

### I4.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Crear la aplicación de prueba `sp-poc-wid-test` (ver «Preparación» en la propuesta de Microsoft) con un secreto de prueba.
2. Reunir las IP públicas de salida de los servidores y pipelines. Ayuda la consulta KQL de inventario: `AADServicePrincipalSignInLogs | where TimeGenerated > ago(30d) | summarize SignIns = count(), IPs = make_set(IPAddress, 50) by ServicePrincipalName, AppId`.

**Fase 2. Prueba guiada**

1. Ir a Entra ID, Conditional Access, Named locations, pulsar + IP ranges location, nombrarla `NL-Egress-Corporativo`, añadir los rangos en CIDR, marcar Mark as trusted location y pulsar Create.
2. Ir a Conditional Access, Policies, pulsar New policy y nombrarla `CA-WID-02 Block SP outside trusted IPs`.
3. En Users or workload identities, elegir Workload identities, Select service principals, y seleccionar `sp-poc-wid-test`.
4. En Target resources, elegir All resources.
5. En Conditions, Locations, poner Configure = Yes; en Include, Any location; en Exclude, `NL-Egress-Corporativo`.
6. En Grant, elegir Block access. En Enable policy, elegir On, porque solo afecta a la aplicación de prueba. Pulsar Create.
7. Ejecutar el script de prueba del anexo dos veces: desde la red corporativa y desde fuera (por ejemplo, el hotspot del móvil).
8. Comprobar: desde dentro devuelve OK; desde fuera, BLOQUEADO con el código AADSTS53003, y el registro de inicios de sesión del service principal muestra «Access has been blocked by Conditional Access policies».

**Fase 3. Extensión a producción**

1. Seleccionar las aplicaciones candidatas: las que siempre se autentican desde rangos conocidos.
2. Incluir cada aplicación como service principal en la propia política: si solo está en un grupo asignado a la política, no se le aplica.
3. Usar el Object ID de Enterprise applications, no el de App registrations.
4. Probar cada aplicación primero en una política report-only.

**Fase 4. Automatización**

1. Runbook mensual con el inventario de IP por aplicación y detección de IP nuevas fuera de la ubicación con nombre.
2. Alerta en Log Analytics por cada bloqueo AADSTS53003 de una aplicación incluida.

**Fase 5. Capa de agente**

1. El agente propone nuevas aplicaciones candidatas y los rangos que necesitan.
2. Una persona aprueba cada cambio de la política.

### I4.4 Qué se necesita

- Licencia Microsoft Entra Workload ID Premium.
- Rol Conditional Access Administrator.
- La aplicación de prueba y el script del anexo.
- Lista de IP públicas de salida; Log Analytics con ServicePrincipalSignInLogs para el inventario.

### I4.5 Problema

Un secreto filtrado (en un repositorio, un correo o un archivo de configuración) se puede usar desde cualquier lugar del mundo hasta que alguien lo rote.

### I4.6 Solución propuesta

1. Definir las IP de salida autorizadas.
2. Bloquear cada aplicación fuera de ellas.
3. Vigilar los bloqueos y las IP nuevas.

### I4.7 Automatización frente a agentización

El inventario de IP y la alerta de bloqueos son automatización (nivel 2). Proponer qué aplicaciones incluir y con qué rangos es agentizable (nivel 3). El cambio de la política lo aprueba una persona.

### I4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Rol Conditional Access Administrator | Personas, con PIM | Ubicaciones y política |
| Log Analytics | ServicePrincipalSignInLogs | Inventario de IP y alertas |
| Licencias | Workload ID Premium; P1 para exportar los registros | Acceso condicional para workload identities |

### I4.9 Riesgos

- **Bloquear una aplicación legítima** que cambia de IP (nueva región, nuevo proveedor de CI). Mitigación: report-only previo, alerta de bloqueos y procedimiento de excepción.
- **Política mal aplicada** por usar un grupo o el Object ID equivocado. Mitigación: incluir el service principal directamente y probar con el script.

### I4.10 Valor

- Un secreto filtrado deja de ser explotable desde fuera.
- Demostración clara del valor de Workload ID para la organización.

## I5. Iniciativa: Bloqueo automático de aplicaciones comprometidas (n.º 65 del catálogo) 🔴

Caso 5 de la propuesta. Demuestra de principio a fin cómo ID Protection y el acceso condicional trabajan juntos: cuando una aplicación pasa a riesgo alto, deja de recibir tokens sin intervención humana.

### I5.1 Qué hace y para qué sirve

Con la política CA-WID-03 activa sobre la aplicación de prueba, se simula un compromiso desde Graph Explorer (o con Confirm compromised en el portal). La aplicación pasa a riesgo alto con la detección Admin confirmed service principal compromised y, en unos minutos, el script de prueba deja de obtener tokens. Para restaurarla se rota el secreto y se descarta el riesgo. Sirve para validar la respuesta automática antes de extenderla a todas las aplicaciones con la política del caso 3 en modo On, y para ensayar el procedimiento de recuperación.

### I5.2 Cómo se podría agentizar

En producción, cuando una aplicación queda bloqueada por riesgo, alguien tiene que coordinar la recuperación: avisar al owner, rotar credenciales, revisar qué hizo la aplicación y descartar el riesgo. El agente puede preparar ese expediente (detecciones, inicios de sesión recientes, permisos de la aplicación, recursos a los que accede) y guiar al owner por el procedimiento de rotación. Descartar el riesgo y restaurar el acceso lo decide una persona.

### I5.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Usar la misma aplicación de prueba `sp-poc-wid-test` y ejecutar el script desde una IP corporativa, para que el bloqueo por ubicación del caso 4 no interfiera.

**Fase 2. Prueba guiada**

1. Crear la política `CA-WID-03 Block high risk SP (test)` igual que en el caso 3, pero en Include seleccionar solo `sp-poc-wid-test` y dejar Enable policy en On.
2. Ejecutar el script del anexo. El resultado esperado es OK.
3. Simular el compromiso desde Graph Explorer, con la sesión iniciada como Security Administrator: `POST https://graph.microsoft.com/v1.0/identityProtection/riskyServicePrincipals/confirmCompromised` con el cuerpo `{"servicePrincipalIds":["<OBJECT_ID_SP>"]}`. También sirve Confirm compromised en Risky workload identities si la aplicación ya aparece en la lista.
4. Esperar unos minutos y volver a ejecutar el script.
5. Comprobar: la aplicación aparece en Risky workload identities con riesgo High y la detección Admin confirmed service principal compromised, y el script devuelve BLOQUEADO.
6. Restaurar el acceso: rotar el secreto y descartar el riesgo con Dismiss risk, o con `POST .../riskyServicePrincipals/dismiss` y el mismo cuerpo.

**Fase 3. Procedimiento de recuperación**

1. Documentar los pasos de la recuperación: aviso al owner, revisión de actividad, rotación de credenciales y de secretos de Key Vault, y descarte del riesgo.
2. Ensayarlo una vez por trimestre con la aplicación de prueba.

**Fase 4. Extensión a producción**

1. Pasar a On la política del caso 3 (todas las aplicaciones propias) cuando su informe report-only lo permita.
2. Alerta en Log Analytics cuando una aplicación quede bloqueada por riesgo.

**Fase 5. Capa de agente**

1. El agente prepara el expediente de cada aplicación bloqueada y guía la rotación.
2. Una persona descarta el riesgo y restaura el acceso.

### I5.4 Qué se necesita

- Licencia Microsoft Entra Workload ID Premium.
- Roles Conditional Access Administrator (política) y Security Administrator (simular y descartar el compromiso).
- La aplicación de prueba y el script del anexo.

### I5.5 Problema

Entre la detección de una aplicación comprometida y su contención pueden pasar horas o días si depende de que alguien lea una alerta.

### I5.6 Solución propuesta

1. Bloquear de forma automática las aplicaciones con riesgo alto.
2. Ensayar la recuperación con una aplicación de prueba.
3. Extender el bloqueo a todas las aplicaciones propias.

### I5.7 Automatización frente a agentización

El bloqueo es automático y nativo (nivel 4, actuar), sin código propio. La preparación del expediente es agentizable (nivel 3). La restauración del acceso es una decisión humana.

### I5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Rol Security Administrator | Personas, con PIM | Confirmar y descartar compromiso |
| Graph IdentityRiskyServicePrincipal.ReadWrite.All | Solo en Graph Explorer durante la prueba | Simular el compromiso |
| Licencias | Workload ID Premium | ID Protection y acceso condicional |

### I5.9 Riesgos

- **Simular el compromiso sobre una aplicación real**. Mitigación: usar siempre el Object ID de `sp-poc-wid-test` y revisarlo dos veces.
- **Bloqueo de una aplicación crítica por un falso positivo**. Mitigación: procedimiento de recuperación ensayado y alerta inmediata al owner.

### I5.10 Valor

- Contención en minutos sin intervención humana.
- Procedimiento de recuperación probado antes de necesitarlo.

## I6. Iniciativa: Revisión de acceso de aplicaciones con roles de Entra (n.º 66 del catálogo) 🔴

Caso 6 de la propuesta (quick win). Una revisión de acceso en PIM pregunta si los service principals con roles privilegiados de Entra ID los siguen necesitando, y retira el rol de forma automática si el revisor lo deniega.

### I6.1 Qué hace y para qué sirve

Los roles de Entra asignados a aplicaciones (Application Administrator, Privileged Role Administrator y otros) suelen quedarse para siempre, aunque el proyecto que los necesitó ya no exista. La revisión AR-WID-01 recorre los service principals con esos roles y pide a un responsable que confirme o deniegue cada asignación. Con Auto apply results to resource, lo denegado se retira sin trabajo manual. En la prueba se hace una revisión puntual y se deniega el rol de `sp-poc-wid-test`; en producción, se recomienda trimestral. Complementa la iniciativa sobre roles privilegiados de la categoría D, que se centra en personas.

### I6.2 Cómo se podría agentizar

El agente prepara a cada revisor un contexto que hoy no tiene: qué hace la aplicación, cuándo usó el rol por última vez (registros de auditoría), qué operaciones realizó y si existe un rol más acotado o una unidad administrativa que bastaría. Con ese resumen, el revisor decide en segundos y con criterio. La decisión sigue siendo del revisor.

### I6.3 Pasos para hacerlo realidad

**Fase 1. Prueba guiada (10 a 15 minutos)**

1. Ir a ID Governance, Privileged Identity Management, Microsoft Entra roles, Access reviews, y pulsar New.
2. Nombre: `AR-WID-01 SP en roles de Entra`. En Frequency, elegir One time para la prueba (en producción, Quarterly).
3. En Users scope, elegir Service Principals.
4. En Review role membership, seleccionar Application Administrator, Cloud Application Administrator, Privileged Role Administrator y Directory Readers (el rol de la aplicación de prueba). Se crea una revisión por cada rol.
5. En Assignment type, elegir All active and eligible assignments. En Reviewers, elegir Selected users e indicar el responsable de las aplicaciones.
6. En Upon completion settings, activar Auto apply results to resource y, en If reviewers don't respond, elegir No change. Pulsar Start.
7. El revisor recibe un correo y, desde My Access, deniega el acceso de `sp-poc-wid-test`.
8. Comprobar: al terminar la revisión, el rol desaparece de las asignaciones de la aplicación y queda constancia en los registros de auditoría de PIM.

**Fase 2. Producción**

1. Repetir la revisión con frecuencia Quarterly e incluir todos los roles privilegiados.
2. Elegir como revisores a los owners de cada aplicación cuando sea posible.

**Fase 3. Automatización del contexto**

1. Runbook que, al abrirse la revisión, lee los service principals afectados (`AccessReview.Read.All`, `RoleManagement.Read.Directory`) y su actividad en los registros de auditoría (`AuditLog.Read.All`).
2. Envía a cada revisor un resumen por aplicación con la última actividad relacionada con el rol.

**Fase 4. Capa de agente**

1. El agente redacta el contexto y recomienda mantener, acotar o retirar cada rol.

### I6.4 Qué se necesita

- Licencias: Microsoft Entra ID P2 para los revisores y Workload ID Premium para los service principals revisados.
- Rol Privileged Role Administrator para crear la revisión en PIM.
- Graph para el contexto: AccessReview.Read.All, RoleManagement.Read.Directory y AuditLog.Read.All.

### I6.5 Problema

Las aplicaciones acumulan roles privilegiados que nadie revisa, y una aplicación comprometida con un rol de administración es tan peligrosa como un administrador comprometido.

### I6.6 Solución propuesta

1. Revisar de forma periódica los roles de Entra de las aplicaciones.
2. Retirar de forma automática lo que el revisor deniega.
3. Dar contexto a los revisores.

### I6.7 Automatización frente a agentización

La revisión y la retirada son automatización nativa de PIM (nivel 4, actuar, tras decisión humana). El contexto para el revisor es agentizable (nivel 3).

### I6.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Rol Privileged Role Administrator | Personas, con PIM | Crear la revisión |
| Graph AccessReview.Read.All, AuditLog.Read.All | Lectura | Contexto para revisores |
| Licencias | P2 (revisores) y Workload ID Premium (service principals) | Revisiones de acceso de service principals |

### I6.9 Riesgos

- **Retirar un rol que una aplicación necesita**. Mitigación: «If reviewers don't respond» en No change y revisores que conocen la aplicación.
- **Revisores que aprueban todo**. Mitigación: el contexto del agente y el seguimiento de la tasa de denegaciones.

### I6.10 Valor

- Menos aplicaciones con privilegios permanentes.
- Retirada automática sin tickets.

## I7. Iniciativa: Revisión de acceso de identidades administradas con roles de Azure (n.º 67 del catálogo) 🔴

Caso 7 de la propuesta. Extiende la gobernanza a las identidades administradas, que no cubren ni el acceso condicional ni ID Protection, revisando sus roles de Azure (Owner, Contributor, User Access Administrator).

### I7.1 Qué hace y para qué sirve

Las identidades administradas no tienen secretos, pero sí permisos, y en Azure suelen recibir roles amplios como Contributor u Owner en suscripciones o grupos de recursos. Como el acceso condicional y ID Protection no se aplican a ellas, la revisión de acceso es el principal control. La iniciativa crea revisiones en PIM para recursos de Azure sobre los service principals con roles sensibles, con el owner de la carga de trabajo como revisor y aplicación automática de resultados. En la prueba se usa la identidad `mi-poc-wid` con Contributor en un grupo de recursos de prueba.

### I7.2 Cómo se podría agentizar

El agente reúne para cada identidad administrada qué recurso la usa, qué operaciones ha hecho en el registro de actividad de Azure y si un rol más acotado (por ejemplo, un rol de lectura o un rol personalizado sobre un único recurso) bastaría. Propone la reducción de permisos al owner; la decisión la toma el revisor.

### I7.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Crear la identidad administrada asignada por el usuario `mi-poc-wid`.
2. Darle el rol Contributor en un grupo de recursos de prueba desde Access control (IAM), Add role assignment.

**Fase 2. Prueba guiada**

1. Ir a ID Governance, Privileged Identity Management, Azure resources, y seleccionar la suscripción o el grupo de recursos de prueba.
2. Pulsar Access reviews, New. En Users scope, elegir Service Principals.
3. En el rol, elegir Contributor y, opcionalmente, Owner y User Access Administrator.
4. Elegir al propietario de la carga de trabajo como revisor y activar Auto apply results to resource. Pulsar Start.
5. El revisor deniega el acceso de `mi-poc-wid`.
6. Comprobar que la asignación de rol desaparece del Access control (IAM) del grupo de recursos.

**Fase 3. Producción**

1. Inventariar las identidades administradas con roles sensibles: Azure Resource Graph, `authorizationresources | where properties.principalType == "ServicePrincipal"` cruzado con los roles Owner, Contributor y User Access Administrator.
2. Programar revisiones trimestrales por suscripción.

**Fase 4. Capa de agente**

1. El agente analiza el registro de actividad de cada identidad y propone un rol más acotado.
2. El revisor decide y PIM aplica el resultado.

### I7.4 Qué se necesita

- Licencias: Microsoft Entra ID P2 para los revisores y Workload ID Premium para los service principals revisados.
- Rol Owner o User Access Administrator en el ámbito de Azure revisado (o Privileged Role Administrator para gestionar PIM).
- Lector en Azure Resource Graph para el inventario.

### I7.5 Problema

Las identidades administradas acumulan roles amplios en Azure, y ningún control de riesgo o de ubicación las cubre.

### I7.6 Solución propuesta

1. Inventariar las identidades administradas con roles sensibles.
2. Revisar sus roles de forma periódica con el owner de la carga de trabajo.
3. Proponer roles más acotados.

### I7.7 Automatización frente a agentización

El inventario y la revisión son automatización (niveles 1 y 4 tras decisión humana). La propuesta de un rol más acotado es agentizable (nivel 3).

### I7.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Rol Owner o User Access Administrator | En el ámbito revisado, con PIM | Crear la revisión |
| Reader en Azure Resource Graph | Lectura | Inventario |
| Licencias | P2 (revisores) y Workload ID Premium (service principals) | Revisiones de acceso de service principals |

### I7.9 Riesgos

- **Retirar un rol a una identidad que lo usa en producción**. Mitigación: revisor que conoce la carga de trabajo y análisis previo del registro de actividad.
- **Inventario incompleto** por suscripciones fuera de alcance. Mitigación: consultar desde el grupo de administración raíz.

### I7.10 Valor

- Gobierno de las identidades que no cubren otros controles.
- Menos permisos permanentes en Azure.

## I8. Iniciativa: Registros y riesgo de aplicaciones en Microsoft Sentinel (n.º 68 del catálogo) 🔴

Caso 8 de la propuesta (quick win). Envía a Microsoft Sentinel los inicios de sesión y el riesgo de las workload identities para correlacionarlos y generar alertas. Probablemente ya esté hecho en el tenant: el primer paso es comprobarlo.

### I8.1 Qué hace y para qué sirve

Los registros de inicios de sesión de service principals e identidades administradas, y las tablas de riesgo de ID Protection, solo sirven para alertar si llegan al SIEM. La iniciativa comprueba que la configuración de diagnóstico de Entra envía ServicePrincipalSignInLogs, ManagedIdentitySignInLogs, RiskyServicePrincipals y ServicePrincipalRiskEvents al workspace de Sentinel, completa lo que falte y valida los datos con consultas KQL. Es la base de los informes de los casos 3 y 4 y permite crear una regla analítica sobre aplicaciones en riesgo. Si el envío ya está configurado, como se cree, el trabajo se reduce a comprobar las cuatro categorías y las tablas.

### I8.2 Cómo se podría agentizar

Un runbook semanal comprueba que cada tabla sigue recibiendo datos y avisa si una deja de hacerlo (un cambio en la configuración de diagnóstico o una licencia caducada pasan inadvertidos con facilidad). En Sentinel, un agente o un playbook puede investigar cada incidente de aplicación en riesgo con el contexto de las demás iniciativas de esta categoría.

### I8.3 Pasos para hacerlo realidad

**Fase 1. Comprobación de lo existente**

1. Ir a Entra ID, Monitoring & health, Diagnostic settings, y revisar si existe una configuración que envíe datos al workspace de Sentinel.
2. Comprobar que están marcadas las cuatro categorías: ServicePrincipalSignInLogs, ManagedIdentitySignInLogs, RiskyServicePrincipals y ServicePrincipalRiskEvents.
3. En Sentinel, revisar el conector Microsoft Entra ID, que también puede gestionar este envío.
4. En Log Analytics, ejecutar: `union withsource=Tabla AADServicePrincipalSignInLogs, AADManagedIdentitySignInLogs, AADRiskyServicePrincipals, AADServicePrincipalRiskEvents | summarize Ultimo = max(TimeGenerated) by Tabla`. Si las cuatro tablas tienen datos recientes, el caso está cubierto.

**Fase 2. Completar lo que falte (si hace falta)**

1. En Diagnostic settings, pulsar + Add diagnostic setting (o editar la existente).
2. Marcar las categorías que falten.
3. Elegir Send to Log Analytics workspace, seleccionar el workspace de Sentinel y pulsar Save.
4. Repetir la consulta de la fase 1 al cabo de una hora.

**Fase 3. Validación con las consultas del anexo**

1. Inventario de inicios de sesión de aplicaciones (sirve para definir las IP del caso 4).
2. Impacto de las políticas de acceso condicional CA-WID (report-only y bloqueos).
3. Aplicaciones en riesgo: comprobar que el compromiso simulado del caso 5 aparece en Sentinel.

**Fase 4. Detección**

1. Crear una regla analítica a partir de la consulta de aplicaciones en riesgo.
2. Asociarle un playbook que avise al owner de la aplicación y al equipo de identidad.

**Fase 5. Vigilancia de la ingesta**

1. Runbook o regla programada que alerta si alguna de las cuatro tablas lleva más de 24 horas sin datos.

### I8.4 Qué se necesita

- Microsoft Sentinel sobre un workspace de Log Analytics (coste por volumen ingerido).
- Entra ID P1 o P2 para exportar los registros de inicio de sesión; Workload ID Premium para que haya datos de riesgo de workload identities.
- Rol Security Administrator o Global Administrator para la configuración de diagnóstico; Microsoft Sentinel Contributor para las reglas.

### I8.5 Problema

Sin los registros de las aplicaciones en el SIEM, su actividad y su riesgo no se correlacionan con nada y no generan alertas.

### I8.6 Solución propuesta

1. Comprobar el envío actual.
2. Completar las categorías que falten.
3. Crear la regla analítica y vigilar la ingesta.

### I8.7 Automatización frente a agentización

La exportación y la vigilancia de la ingesta son automatización (nivel 1). La investigación de incidentes en Sentinel es agentizable (nivel 3).

### I8.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| Rol Security Administrator | Personas, con PIM | Configuración de diagnóstico |
| Rol Microsoft Sentinel Contributor | Personas | Reglas analíticas |
| Licencias | P1 o P2; Workload ID Premium; Sentinel | Registros y riesgo de workload identities |

### I8.9 Riesgos

- **Coste de ingesta** de los inicios de sesión de identidades administradas, que pueden ser muy numerosos. Mitigación: revisar el volumen la primera semana y, si hace falta, usar reglas de transformación o el plan de registros básicos.
- **Ingesta interrumpida sin que nadie lo note**. Mitigación: la vigilancia de la fase 5.

### I8.10 Valor

- Alertas y correlación de la actividad de las aplicaciones.
- Base de datos para los informes de los casos 3 y 4.


---

[Volver al inicio](../README.md)

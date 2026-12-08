# C. Grupos y colaboración externa

Los grupos son el mecanismo con el que se conceden casi todos los accesos, y los invitados son la puerta por la que entran personas de fuera. Ambos crecen sin control si nadie los cuida. Estas cinco iniciativas mantienen ordenados los grupos y acotada la colaboración externa.

## C1. Iniciativa: Invitados con patrocinador (n.º 17 del catálogo)

Cada invitado B2B tiene un patrocinador interno que responde de él: el proceso lo asigna, lo sustituye cuando se va, le pide confirmación periódica y limpia las invitaciones que nunca se aceptaron.

### C1.1 Qué hace y para qué sirve

Cada invitado B2B debe tener un patrocinador interno, que es la persona responsable de que siga haciendo falta. La iniciativa asigna como patrocinador a quien envió la invitación si no lo hay, avisa cuando el patrocinador deja la empresa para que se nombre otro, y limpia las invitaciones que nunca se aceptaron pasado un plazo. Cada trimestre pide a cada patrocinador que confirme sus invitados. Sirve para que ningún externo tenga acceso sin un responsable interno identificado, que es la primera pregunta de cualquier auditoría sobre terceros, y para eliminar cuentas de invitado que nunca llegaron a usarse.

### C1.2 Cómo se podría agentizar

El agente aporta contexto a cada confirmación para que el patrocinador no apruebe por inercia: a qué tiene acceso exactamente ese invitado (equipos, sitios, aplicaciones), cuándo lo usó por última vez y a qué empresa pertenece. Cuando un patrocinador se va, propone un sustituto según quién comparte equipos o proyectos con ese invitado. También detecta patrones anómalos, como un invitado de un dominio de correo gratuito con acceso a información sensible, y los señala para revisión.

### C1.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Definir la política con seguridad y compras: todo invitado tiene al menos un patrocinador interno activo; la confirmación es trimestral; sin respuesta en 15 días se deshabilita.
2. Completar la plataforma base y conceder a la identidad administrada `User.ReadWrite.All` (necesario para escribir patrocinadores) y `AuditLog.Read.All`.
3. Configurar en Entra, External Identities, External collaboration settings, quién puede invitar (por ejemplo, solo usuarios con el rol Guest Inviter o miembros) y restringir los dominios permitidos si procede.
4. Crear un flujo de Teams Workflows o una Logic App que envíe tarjetas adaptativas con botones «Mantener» y «Retirar» y devuelva la respuesta a un webhook del runbook.
5. Crear la tabla `PatrocinioInvitados` en la Storage Account.

**Fase 2. Asignación inicial de patrocinadores**

1. Crear el runbook `Set-PatrocinadoresInvitados` y conectar con `Connect-MgGraph -Identity`.
2. Leer los invitados: `Get-MgUser -Filter "userType eq 'Guest'" -All -Property id,displayName,mail,createdDateTime,accountEnabled -ExpandProperty sponsors`.
3. Para los que no tienen patrocinador, buscar quién los invitó: `Get-MgAuditLogDirectoryAudit -Filter "activityDisplayName eq 'Invite external user' and targetResources/any(t:t/id eq '<id>')"` (los registros de auditoría solo guardan 30 días; para invitados antiguos, usar el owner del grupo o equipo donde están).
4. Asignar el patrocinador con `New-MgUserSponsorByRef -UserId <invitado> -BodyParameter @{'@odata.id'='https://graph.microsoft.com/v1.0/users/<patrocinador>'}`.
5. Si el patrocinador está deshabilitado, sustituirlo por su manager (`Get-MgUserManager`) y quitar el antiguo con `Remove-MgUserSponsorDirectoryObjectByRef`.
6. Invitados sin ninguna pista: enviar la lista al equipo de identidad para asignarlos a mano.

**Fase 3. Confirmación trimestral**

1. Agrupar los invitados por patrocinador.
2. Para cada invitado, reunir el último inicio de sesión (`signInActivity`), los grupos y equipos a los que pertenece (`Get-MgUserMemberOf`) y las apps asignadas.
3. Enviar a cada patrocinador una tarjeta por invitado con esos datos y los botones.
4. Guardar en la tabla la fecha de envío y la respuesta cuando llegue.
5. Si responde «Retirar», o no responde en 15 días tras un recordatorio, deshabilitar con `Update-MgUser -AccountEnabled:$false` y revocar sesiones.
6. Borrar los invitados deshabilitados a los 30 días con `Remove-MgUser`.

**Fase 4. Pruebas y producción**

1. Probar con dos invitados de prueba y un patrocinador ficticio.
2. Programar la asignación cada semana y la confirmación cada trimestre.
3. Alternativa nativa con ID Governance: paquetes de acceso para externos con caducidad y revisiones de acceso con los patrocinadores como revisores.

**Fase 5. Capa de agente (opcional)**

1. Para invitados sin patrocinador claro, pasar a Azure OpenAI su dominio, grupos, equipos y actividad para que proponga el patrocinador más probable.
2. En la tarjeta al patrocinador, añadir un resumen en lenguaje llano de qué puede ver ese invitado.

### C1.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: User.ReadWrite.All, AuditLog.Read.All.
- Logic App o Teams Workflows para las confirmaciones.
- Storage Account (Table) para el seguimiento.
- Licencia: Free; Microsoft Entra ID Governance para paquetes de acceso de externos.

### C1.5 Problema

Los invitados se crean con facilidad, por cualquier usuario autorizado y desde Teams, SharePoint o el portal. Meses después nadie sabe quién invitó a cada uno ni si sigue colaborando. Muchas invitaciones ni siquiera se aceptaron y quedan como cuentas a medio crear. Cuando el auditor pregunta quién es responsable de cada externo con acceso, la respuesta exige una investigación.

### C1.6 Solución propuesta

1. Cada día, el runbook lista los invitados sin patrocinador y asigna como tal a quien envió la invitación, según el registro de auditoría.
2. Cuando un patrocinador deja la empresa (enlace con la iniciativa 6), pide a su manager que designe un sustituto.
3. Elimina las invitaciones no aceptadas pasados 30 días, avisando antes al patrocinador.
4. Cada trimestre, envía a cada patrocinador la lista de sus invitados con su último acceso para que confirme o retire.
5. Deshabilita los invitados no confirmados y los elimina tras un plazo, de forma coordinada con la iniciativa 2.

Con Microsoft Entra ID Governance o P2, las revisiones de acceso de invitados pueden sustituir el paso 4.

### C1.7 Automatización frente a agentización

Asignar patrocinadores, limpiar invitaciones y pedir confirmaciones es automatización (nivel 2 y 4 sobre casos acotados). El agente aporta en el nivel 3: da contexto a cada confirmación (a qué tiene acceso el invitado y cuándo lo usó), propone sustitutos cuando un patrocinador se va y señala invitados anómalos, como cuentas de correo gratuito con acceso a información sensible.

### C1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `User.Read.All` (aplicación) | Invitados, estado de la invitación y patrocinadores | Inventario |
| `AuditLog.Read.All` (aplicación) | Quién invitó y último inicio de sesión | Asignar patrocinador y valorar uso |
| `User.ReadWrite.All` (aplicación), en identidad separada | Asignar patrocinadores y eliminar invitaciones caducadas | Acciones sobre invitados |
| Licencia de Entra ID | Free (P1 para actividad de inicio de sesión; P2 o ID Governance para revisiones de acceso) | Según el alcance |

### C1.9 Riesgos

- **Permiso de escritura sobre usuarios muy amplio**. Mitigación: identidad separada y lógica que solo actúa sobre cuentas de tipo invitado.
- **Patrocinadores que confirman todo**. Mitigación: mostrar el último uso y pedir justificación cuando lleva meses sin actividad.
- **Interrumpir un proyecto con un proveedor**. Mitigación: avisos con antelación y reactivación sencilla.

### C1.10 Valor

- Cada externo con acceso tiene un responsable interno identificado.
- Menos cuentas de invitado abandonadas o a medio crear.
- Respuesta inmediata a la pregunta del auditor sobre acceso de terceros.

## C2. Iniciativa: Acceso entre organizaciones (n.º 18 del catálogo)

Se guarda una copia versionada de la configuración de acceso entre tenants, se alerta ante cualquier cambio y cada mes se compara esa configuración con la colaboración real que muestran los inicios de sesión.

### C2.1 Qué hace y para qué sirve

La configuración de acceso entre tenants decide con qué organizaciones se puede colaborar, si se confía en su MFA y en el estado de sus dispositivos, y si los usuarios propios pueden ser invitados fuera. La iniciativa guarda una copia de esa configuración, alerta ante cualquier cambio y cada mes resume con qué organizaciones hay colaboración real según los inicios de sesión. Sirve para que una decisión de seguridad tan relevante como «confiamos en el MFA de esta empresa» no cambie sin control, y para ajustar la configuración a la colaboración que realmente existe.

### C2.2 Cómo se podría agentizar

El agente compara la configuración con el uso real y propone ajustes razonados: organizaciones con confianza en su MFA pero sin actividad en seis meses, empresas con mucha actividad que convendría configurar de forma explícita, o usuarios propios que acceden a tenants desconocidos. Ante un cambio de configuración, explica qué efecto tiene en lenguaje llano («desde ahora, cualquier usuario de esta organización entra sin MFA propia») para que el equipo valore si fue intencionado.

### C2.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base, incluida la configuración de diagnóstico que envía SignInLogs (también los no interactivos) a Log Analytics.
2. Conceder a la identidad administrada `Policy.Read.All` y `AuditLog.Read.All`.
3. Dar a la identidad administrada el rol Log Analytics Reader sobre el workspace para consultar desde el runbook con `Invoke-AzOperationalInsightsQuery`.
4. Pedir a compras o al área legal la lista de organizaciones con acuerdo de colaboración y su tenant ID (se obtiene con `https://login.microsoftonline.com/<dominio>/.well-known/openid-configuration`).
5. Crear el contenedor `config-crosstenant` con versionado de blobs activado.

**Fase 2. Inventario de la configuración**

1. Crear el runbook `Get-AccesoEntreTenants` y conectar con `Connect-MgGraph -Identity`.
2. Leer la configuración por defecto: `Get-MgPolicyCrossTenantAccessPolicyDefault` (B2B collaboration y B2B direct connect, entrante y saliente, y `inboundTrust`).
3. Leer la configuración por socio: `Get-MgPolicyCrossTenantAccessPolicyPartner -All`.
4. Para cada socio, resolver el nombre de la organización con `Invoke-MgGraphRequest GET "/v1.0/tenantRelationships/findTenantInformationByTenantId(tenantId='<id>')"` (requiere `CrossTenantInformation.ReadBasic.All`).
5. Exportar todo a JSON y subirlo al contenedor; el versionado guarda el histórico.

**Fase 3. Uso real**

1. Consultar en Log Analytics los inicios de sesión entrantes de invitados: `SigninLogs` y `AADNonInteractiveUserSignInLogs` con `HomeTenantId` distinto del tenant propio, agrupados por `HomeTenantId` con recuento y última fecha.
2. Consultar los salientes (usuarios propios en otros tenants): filtrar por `ResourceTenantId` distinto del propio.
3. Cruzar con la configuración: socios configurados sin actividad en 90 días; tenants con actividad alta sin configuración específica; socios con `inboundTrust` (MFA o dispositivo conforme) que no están en la lista de acuerdos.
4. Comparar el JSON de hoy con el anterior y listar cambios.

**Fase 4. Informe y producción**

1. Generar un informe mensual con los tres hallazgos y los cambios, y enviarlo al equipo de identidad.
2. Para cambios en la configuración, preparar el comando (`Update-MgPolicyCrossTenantAccessPolicyPartner`) y ejecutarlo solo tras aprobación, con una identidad aparte que tenga `Policy.ReadWrite.CrossTenantAccess`.
3. Crear una alerta en Log Analytics sobre AuditLogs para cualquier cambio en la configuración entre tenants.

**Fase 5. Capa de agente (opcional)**

1. Pasar a Azure OpenAI la configuración y el uso de cada socio para que redacte una ficha: quién es, qué se permite, cuánto se usa y qué ajuste recomienda.

### C2.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: Policy.Read.All, AuditLog.Read.All, CrossTenantInformation.ReadBasic.All; para cambios, Policy.ReadWrite.CrossTenantAccess con aprobación.
- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Storage Account con versionado de blobs.
- Licencia: P1 (exportar registros).

### C2.5 Problema

La configuración de acceso entre tenants decide con qué organizaciones se colabora, si se confía en su MFA o en el cumplimiento de sus dispositivos y si los usuarios propios pueden acceder a otros tenants. Son decisiones de seguridad de primer orden que se toman una vez y se olvidan. Nadie revisa si siguen teniendo sentido ni se entera si alguien las cambia.

### C2.6 Solución propuesta

1. Exportar cada día la configuración predeterminada y la de cada organización asociada, y guardarla como copia versionada.
2. Comparar con la copia anterior y alertar de cualquier diferencia, con quién la hizo según la auditoría.
3. Cada mes, analizar los inicios de sesión entre tenants: qué organizaciones entran en el propio tenant y a cuáles acceden los usuarios propios.
4. Elaborar un informe con organizaciones configuradas sin actividad, organizaciones con actividad sin configuración explícita y accesos a tenants desconocidos.
5. Revisar el informe con seguridad y ajustar la configuración.

### C2.7 Automatización frente a agentización

La copia y la alerta de cambios son automatización (nivel 2). El agente aporta en la interpretación (nivel 3): explica en lenguaje llano el efecto de cada cambio de configuración y propone ajustes razonados a partir del uso real. Ningún ajuste se aplica sin aprobación.

### C2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Policy.Read.All` (aplicación) | Configuración de acceso entre tenants | Copia y comparación |
| `AuditLog.Read.All` (aplicación) | Auditoría e inicios de sesión entre tenants | Quién cambió y quién colabora |
| Licencia de Entra ID | Free para la configuración; P1 para usar la confianza de MFA y dispositivos en acceso condicional | Según el uso |

### C2.9 Riesgos

- **Romper la colaboración con un socio** al endurecer la configuración. Mitigación: cambios comunicados y probados con el socio.
- **Volumen de inicios de sesión** elevado de analizar. Mitigación: análisis en Log Analytics en lugar de consultas a Graph.
- **Falsa sensación de control** si se colabora también por otros medios (enlaces anónimos). Mitigación: coordinar con la configuración de uso compartido de SharePoint.

### C2.10 Valor

- Ningún cambio en las relaciones de confianza con otras organizaciones pasa desapercibido.
- Configuración alineada con la colaboración que realmente existe.
- Visibilidad sobre a qué tenants externos acceden los usuarios propios, un riesgo de fuga de información poco vigilado.

## C3. Iniciativa: Grupos de Microsoft 365 y Teams sin owner (n.º 19 del catálogo)

Cada semana se detectan los grupos de Microsoft 365 y equipos de Teams sin owner o con owners que ya no están, se propone un nuevo owner entre sus miembros activos y se aplica una política de caducidad para los espacios abandonados.

### C3.1 Qué hace y para qué sirve

Cada semana se detectan los grupos de Microsoft 365 y equipos de Teams sin owner, con un solo owner o con owners que han dejado la empresa, y se pide a los miembros más activos que asuman la propiedad. Además se aplica una política de caducidad: los grupos sin actividad durante un periodo se marcan para renovación y, si nadie los renueva, se eliminan de forma recuperable. Sirve para que cada espacio de colaboración tenga un responsable que gestione sus miembros e invitados, y para frenar la proliferación de equipos abandonados que siguen guardando información.

### C3.2 Cómo se podría agentizar

El agente propone el mejor candidato a owner analizando quién publica y comparte más en el equipo, y le explica por qué se le pide y qué implica ser owner. Antes de que un grupo caduque, resume qué contiene («3.200 archivos, último uso hace 8 meses, incluye contratos de proveedores») para que la decisión de conservar o eliminar sea informada, y sugiere archivar en lugar de eliminar cuando el contenido parece tener valor documental.

### C3.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `Group.Read.All`, `Reports.Read.All` y `GroupMember.ReadWrite.All`.
2. En el centro de administración de Microsoft 365, Settings, Org settings, Reports, desactivar «Display concealed user, group, and site names in all reports» para que los informes muestren nombres reales.
3. Activar la directiva nativa de grupos sin owner: en Entra, Groups, General, «Ownerless group policy»; elegir cuántos miembros activos reciben la invitación a ser owner y la frecuencia.
4. Definir la política de caducidad: en Entra, Groups, Expiration, por ejemplo 180 días, con aviso a los owners y correo de respaldo para grupos sin owner; o por código con `New-MgGroupLifecyclePolicy -GroupLifetimeInDays 180 -ManagedGroupTypes All -AlternateNotificationEmails <buzón>`.

**Fase 2. Runbook de detección**

1. Crear el runbook `Get-GruposSinOwner` y conectar con `Connect-MgGraph -Identity`.
2. Leer los grupos de Microsoft 365: `Get-MgGroup -Filter "groupTypes/any(c:c eq 'Unified')" -All -Property id,displayName,mail,createdDateTime,resourceProvisioningOptions`.
3. Para cada grupo, leer los owners con `Get-MgGroupOwner -GroupId <id> -All` y comprobar si están habilitados.
4. Marcar los grupos sin owner, con un solo owner o con todos los owners deshabilitados.
5. Leer la actividad: `Get-MgReportOffice365GroupActivityDetail -Period D90 -OutFile <ruta>` y, para equipos, `Get-MgReportTeamActivityDetail -Period D90`.
6. Para los grupos sin owner, obtener los miembros (`Get-MgGroupMember`) y su actividad en Teams (`Get-MgReportTeamUserActivityUserDetail`), y elegir como candidato al miembro más activo.
7. Marcar como candidatos a archivar los grupos sin owner y sin actividad en 90 días.

**Fase 3. Acción**

1. Enviar al candidato una tarjeta para aceptar ser owner; si acepta, añadirlo con `New-MgGroupOwnerByRef -GroupId <id> -BodyParameter @{'@odata.id'='https://graph.microsoft.com/v1.0/users/<id>'}`.
2. Para los grupos sin actividad, enviar la lista al equipo de colaboración para archivar el equipo (`Invoke-MgArchiveTeam`) o dejar que caduque.
3. Registrar todo en una tabla para el seguimiento.

**Fase 4. Pruebas y producción**

1. Probar con un grupo de prueba sin owner y con actividad simulada.
2. Programar el runbook cada semana.
3. Medir el número de grupos sin owner y la tasa de aceptación.

**Fase 5. Capa de agente (opcional)**

1. Pasar a Azure OpenAI el nombre, la descripción, los miembros y la actividad del grupo para que proponga el owner más lógico (por ejemplo, el responsable del departamento al que pertenecen casi todos) y redacte la invitación.

### C3.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: Group.Read.All, Reports.Read.All, GroupMember.ReadWrite.All; TeamSettings.ReadWrite.All para archivar equipos.
- En el centro de administración de M365, desactivar la ocultación de nombres en informes para ver usuarios reales.
- Licencia: P1 (caducidad y directiva de grupos sin owner).

### C3.5 Problema

Cualquier usuario puede crear un equipo de Teams, y en pocos años hay cientos o miles. Muchos quedan sin owner cuando su creador cambia de puesto o se va, lo que significa que nadie gestiona sus miembros ni sus invitados. Otros se abandonan tras un proyecto y siguen guardando documentos, a veces sensibles, accesibles para personas que ya no deberían verlos.

### C3.6 Solución propuesta

1. Exigir al menos dos owners por grupo como norma.
2. Cada semana, el runbook lista los grupos sin owner, con un único owner o con owners deshabilitados.
3. Para cada grupo, identifica a los miembros más activos según los informes de uso y les propone asumir la propiedad.
4. Si nadie acepta en un plazo, escala al responsable del área o al equipo de colaboración.
5. Activar la política de caducidad de grupos de Microsoft 365: los grupos sin actividad deben renovarse periódicamente y, si no, se eliminan de forma recuperable durante 30 días.
6. Informar cada mes del número de grupos huérfanos y caducados.

### C3.7 Automatización frente a agentización

Detectar, proponer y aplicar la caducidad es automatización (niveles 2 y 4; la eliminación es recuperable). El agente aporta en el nivel 3: elige el mejor candidato a owner por su actividad real, le explica qué implica serlo y, antes de que un grupo caduque, resume su contenido para que la decisión de conservar, archivar o eliminar sea informada.

### C3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Group.Read.All` (aplicación) | Grupos, owners y miembros | Detectar grupos huérfanos |
| `Reports.Read.All` (aplicación) | Actividad de Teams y de los grupos | Elegir candidatos y detectar abandono |
| `Group.ReadWrite.All` (aplicación), en identidad separada | Añadir el owner aceptado | Aplicar el cambio |
| Licencia de Entra ID | P1 para la política de caducidad de grupos | Requisito de la función |

### C3.9 Riesgos

- **Eliminar un equipo con información necesaria**. Mitigación: avisos previos, eliminación recuperable y retención de Purview si aplica.
- **`Group.ReadWrite.All` es un permiso potente**. Mitigación: identidad separada y lógica limitada a añadir owners aceptados.
- **Informes de uso con nombres ocultos**. Mitigación: decisión documentada con el DPO, como en la iniciativa 8.

### C3.10 Valor

- Cada espacio de colaboración tiene responsable.
- Menos información olvidada en equipos abandonados.
- Menos carga para el equipo de colaboración, que hoy gestiona estos casos a mano.

## C4. Iniciativa: Errores en grupos dinámicos (n.º 20 del catálogo)

Una comprobación diaria vigila que las reglas de los grupos dinámicos se procesan sin error y alerta cuando un grupo gana o pierde muchos miembros de golpe, con un diagnóstico de la causa.

### C4.1 Qué hace y para qué sirve

Los grupos dinámicos calculan sus miembros con una regla sobre atributos de usuario, como departamento o puesto. La iniciativa revisa cada día que las reglas se procesan sin error, detecta grupos dinámicos que de repente han ganado o perdido muchos miembros y reglas que dependen de valores que ya no existen. Sirve porque un grupo dinámico que falla concede o retira accesos y licencias de forma masiva y silenciosa: un cambio de nombre de un departamento puede dejar a todo un equipo sin acceso a su aplicación.

### C4.2 Cómo se podría agentizar

El agente investiga la causa de cada cambio brusco: compara los miembros antes y después, identifica el atributo que ha cambiado (por ejemplo, el departamento «Ventas Iberia» renombrado a «Ventas España» en RR. HH.) y propone corregir la regla o el dato. También revisa las reglas nuevas antes de activarlas, simulando quién entraría, y avisa si una regla mal escrita incluiría a toda la organización.

### C4.3 Pasos para hacerlo realidad

**Fase 1. Preparación**

1. Completar la plataforma base y conceder a la identidad administrada `Group.Read.All` (y `GroupMember.Read.All` para contar miembros).
2. Crear la tabla `HistoricoGruposDinamicos` en la Storage Account (PartitionKey = id del grupo, RowKey = fecha, recuento de miembros, estado).
3. Identificar con los responsables qué grupos dinámicos son críticos (licencias, acceso condicional, apps) y anotar el umbral de cambio tolerable de cada uno.

**Fase 2. Runbook de vigilancia**

1. Crear el runbook `Watch-GruposDinamicos` y conectar con `Connect-MgGraph -Identity`.
2. Leer los grupos dinámicos: `Get-MgGroup -Filter "groupTypes/any(c:c eq 'DynamicMembership')" -All -Property id,displayName,membershipRule,membershipRuleProcessingState`.
3. Marcar los que tienen `membershipRuleProcessingState` en `Paused`.
4. Leer el estado de procesamiento con la API beta: `Invoke-MgGraphRequest GET "/beta/groups/<id>?`$select=membershipRuleProcessingStatus"\` y marcar los que tienen error.
5. Contar miembros con `Get-MgGroupMemberCount -GroupId <id> -ConsistencyLevel eventual`.
6. Comparar con el último recuento de la tabla; marcar caídas a cero y cambios por encima del umbral (por defecto, 20 %).
7. Guardar el recuento de hoy en la tabla.
8. Para cada grupo marcado, leer los últimos cambios de la regla en AuditLogs (`Update group`, propiedad `MembershipRule`) para saber quién la cambió.

**Fase 3. Validación de reglas**

1. Para probar una regla nueva o sospechosa contra usuarios concretos: `Invoke-MgGraphRequest POST "/beta/groups/<id>/evaluateDynamicMembership"` con el `memberId` y, opcionalmente, la `membershipRule` a probar; la respuesta indica si el usuario cumple cada parte.
2. Incluir el resultado en la alerta para que el equipo vea qué cláusula falla.

**Fase 4. Alertas y producción**

1. Enviar una tarjeta a Teams por grupo afectado con: regla, estado, recuento anterior y actual, quién cambió la regla y cuándo.
2. Programar el runbook cada hora para los críticos y cada día para el resto.
3. Probar cambiando la regla de un grupo de prueba para que se quede sin miembros.

**Fase 5. Capa de agente (opcional)**

1. Pasar la regla a Azure OpenAI para que la explique en lenguaje llano.
2. Pedirle que identifique el atributo culpable (por ejemplo, un departamento renombrado en AD) y proponga la regla corregida.

### C4.4 Qué se necesita

- Automation Account con identidad administrada.
- Graph: Group.Read.All, GroupMember.Read.All, AuditLog.Read.All.
- Storage Account (Table) con el histórico de recuentos.
- Licencia: P1 (grupos dinámicos).

### C4.5 Problema

Los grupos dinámicos son la mejor forma de asignar accesos y licencias por perfil, pero dependen de que los atributos de los usuarios sean estables. Si RR. HH. renombra un departamento, la regla deja de encontrar a sus miembros y todo el equipo pierde, de forma silenciosa, el acceso a sus aplicaciones o su licencia. Al revés, una regla demasiado amplia puede conceder acceso a toda la organización. Hoy estos fallos se descubren por las quejas de los usuarios.

### C4.6 Solución propuesta

1. Cada día, el runbook revisa el estado de procesamiento de la regla de todos los grupos dinámicos y alerta de los que tienen error o están en pausa.
2. Guarda el número de miembros de cada grupo y alerta si varía más de un umbral (por ejemplo, un 20 % en un día).
3. Comprueba que los valores usados en las reglas (departamentos, puestos, países) siguen existiendo en el directorio.
4. Para los grupos que asignan licencias o acceso a aplicaciones críticas, la alerta es inmediata y de prioridad alta.
5. Antes de activar una regla nueva o modificada, se valida su resultado con la función de validación de reglas.

### C4.7 Automatización frente a agentización

La vigilancia de estados y variaciones es automatización (nivel 2). El agente aporta el diagnóstico (nivel 3): compara los miembros antes y después del cambio, identifica el atributo que ha variado y propone corregir la regla o el dato de origen. También revisa reglas nuevas y avisa si incluirían a más personas de las previstas.

### C4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Group.Read.All` (aplicación) | Reglas, estado de procesamiento y recuento de miembros | Vigilancia |
| `GroupMember.Read.All` (aplicación) | Lista de miembros para comparar | Diagnóstico |
| `AuditLog.Read.All` (aplicación) | Cambios en reglas y en atributos | Encontrar la causa |
| Licencia de Entra ID | P1 | Requisito de los grupos dinámicos |

### C4.9 Riesgos

- **Alertas por cambios legítimos** (una reorganización). Mitigación: posibilidad de silenciar alertas durante cambios planificados.
- **Coste de guardar miembros** de grupos muy grandes. Mitigación: guardar recuentos a diario y listas completas solo de los grupos críticos.
- **Correcciones hechas en la regla cuando el error está en el dato**. Mitigación: el diagnóstico indica siempre dónde corregir.

### C4.10 Valor

- Se evitan pérdidas masivas y silenciosas de acceso o de licencias.
- Confianza para ampliar el uso de grupos dinámicos, que reducen mucho el trabajo manual.
- Detección temprana de reglas demasiado amplias.

## C5. Iniciativa: Nomenclatura y clasificación de grupos (n.º 21 del catálogo)

Se define una convención de nombres y una clasificación por sensibilidad para los grupos, y una revisión semanal detecta los que no cumplen, propone el nombre y la etiqueta correctos y detecta duplicados.

### C5.1 Qué hace y para qué sirve

Se define una convención de nombres para grupos de seguridad y de Microsoft 365 (prefijo por tipo, área y finalidad) y una clasificación por sensibilidad. Cada semana se detectan los grupos nuevos que no cumplen, se avisa a su creador con el nombre propuesto y se pide clasificar los que no tienen etiqueta. Sirve para que cualquiera sepa qué concede un grupo con solo leer su nombre, para evitar duplicados y para que las políticas de protección de información se apliquen según la sensibilidad de cada espacio.

### C5.2 Cómo se podría agentizar

El agente propone el nombre y la clasificación correctos leyendo la descripción del grupo, sus miembros y, en el caso de Teams, los nombres de canales y archivos. Detecta grupos duplicados o casi idénticos («Proyecto Alfa» y «PRJ-Alfa-Equipo» con los mismos miembros) y sugiere fusionarlos. También puede atender al usuario que va a crear un grupo y guiarle para que lo haga bien desde el principio.

### C5.3 Pasos para hacerlo realidad

**Fase 1. Diseño**

1. Acordar la convención de nombres: prefijo por tipo (por ejemplo, `GRP-` seguridad, `M365-` colaboración, `DL-` distribución), código de departamento y sufijo de entorno.
2. Acordar la lista de palabras bloqueadas (por ejemplo, CEO, Admin, Payroll) y el esquema de clasificación (Público, Interno, Confidencial).
3. Diseñar en Purview las etiquetas de confidencialidad con ajustes de grupo: privacidad, acceso de invitados y acceso desde dispositivos no gestionados.

**Fase 2. Configuración nativa**

1. Directiva de nombres de Microsoft 365: en Entra, Groups, Naming policy, definir prefijo y sufijo con atributos (por ejemplo, `[Department]`) y cargar las palabras bloqueadas; o con `New-MgBetaDirectorySetting` a partir de la plantilla `Group.Unified` (`PrefixSuffixNamingRequirement`, `CustomBlockedWordsList`).
2. Habilitar las etiquetas para grupos: en la configuración `Group.Unified`, poner `EnableMIPLabels` en `True` y ejecutar `Execute-AzureAdLabelSync` en Security & Compliance PowerShell.
3. Publicar las etiquetas en Purview y, si se quiere, hacerlas obligatorias al crear grupos.
4. Restringir la creación de grupos a un grupo autorizado (`EnableGroupCreation` en `False` y `GroupCreationAllowedGroupId`) si la organización lo decide.

**Fase 3. Runbook de cumplimiento para grupos existentes**

1. Completar la plataforma base y conceder a la identidad administrada `Group.Read.All`.
2. Crear el runbook `Test-NomenclaturaGrupos`: `Get-MgGroup -All -Property id,displayName,mailNickname,groupTypes,securityEnabled,assignedLabels,createdDateTime`.
3. Comprobar cada nombre con la expresión regular de la convención según el tipo de grupo.
4. Comprobar si los grupos de Microsoft 365 tienen etiqueta (`assignedLabels`).
5. Proponer un nombre nuevo para cada incumplimiento.
6. Enviar a cada owner su lista con nombre actual, nombre propuesto y etiqueta propuesta.
7. Tras su confirmación, renombrar con `Update-MgGroup -DisplayName` (requiere `Group.ReadWrite.All` en una identidad aparte) y asignar la etiqueta.

**Fase 4. Pruebas y producción**

1. Crear un grupo con un nombre incorrecto y comprobar que la directiva añade prefijo y sufijo.
2. Programar el runbook cada semana.
3. Medir el porcentaje de grupos con nombre y etiqueta correctos.

**Fase 5. Capa de agente (opcional)**

1. Pasar a Azure OpenAI el nombre, la descripción, los miembros y el contenido aparente del grupo para que proponga un nombre conforme y una etiqueta coherente.

### C5.4 Qué se necesita

- Rol Groups Administrator o Directory.ReadWrite.All para la configuración de directorio.
- Graph: Group.Read.All; Group.ReadWrite.All para renombrar.
- Microsoft Purview con etiquetas de confidencialidad.
- Licencia: P1 (directiva de nombres) y licencia de Purview para etiquetas (M365 E3/E5 o equivalente).

### C5.5 Problema

Con el tiempo, el directorio se llena de grupos llamados «Prueba», «Equipo nuevo» o «Proyecto 2», imposibles de distinguir. Para saber qué concede un grupo hay que abrirlo y mirar dónde se usa. Se crean duplicados porque nadie encuentra el existente, y los espacios con información sensible no se distinguen de los demás, por lo que no reciben protección adicional.

### C5.6 Solución propuesta

1. Acordar una convención: prefijo por tipo (seguridad, licencias, aplicación, colaboración), área y finalidad, por ejemplo `SEC-FIN-App-Nominas`.
2. Aplicar la política de nomenclatura de grupos de Microsoft 365 para los grupos nuevos de colaboración.
3. Definir etiquetas de sensibilidad para grupos y equipos (público, interno, confidencial) en Microsoft Purview.
4. Cada semana, detectar grupos que no cumplen la convención o no tienen etiqueta y enviar al owner la propuesta de nombre y clasificación.
5. Detectar grupos con miembros casi idénticos y proponer su fusión.

### C5.7 Automatización frente a agentización

Comprobar la convención es automatización (nivel 1 y 2). Proponer un buen nombre y la sensibilidad adecuada exige entender para qué sirve cada grupo, y ahí el agente aporta en el nivel 3: lee la descripción, los miembros y, en los equipos, el nombre de canales y archivos, y propone nombre, etiqueta y posibles fusiones. Los cambios los aprueba el owner.

### C5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Group.Read.All` y `GroupMember.Read.All` (aplicación) | Nombres, descripciones, etiquetas y miembros | Revisión |
| `Sites.Read.All` (aplicación), opcional | Nombres de archivos y carpetas de los equipos | Que el agente proponga la sensibilidad |
| Licencia de Entra ID | P1 para la política de nomenclatura y las etiquetas en grupos | Requisito de las funciones |
| Microsoft Purview | Etiquetas de sensibilidad incluidas en la licencia de Microsoft 365 correspondiente | Clasificación |

### C5.9 Riesgos

- **Renombrar un grupo que usan scripts o aplicaciones** por su nombre. Mitigación: renombrar solo con confirmación del owner y comprobar dependencias.
- **Dar al agente acceso al contenido de archivos** es delicado. Mitigación: usar solo nombres y metadatos, nunca el contenido.
- **Convención demasiado rígida** que nadie respeta. Mitigación: pocas reglas, claras y aplicadas desde la creación.

### C5.10 Valor

- Un directorio comprensible, en el que el nombre de un grupo dice qué concede.
- Menos duplicados y menos grupos de prueba olvidados.
- Protección de la información alineada con la sensibilidad real de cada espacio.


---

[Volver al inicio](../README.md)

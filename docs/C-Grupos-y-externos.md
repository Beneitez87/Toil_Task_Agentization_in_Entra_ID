# C. Grupos y colaboración externa

Los grupos son el mecanismo con el que se conceden casi todos los accesos, y los invitados son la puerta por la que entran personas de fuera. Ambos crecen sin control si nadie los cuida. Estas cinco iniciativas mantienen ordenados los grupos y acotada la colaboración externa.

## C1. Iniciativa: Invitados con patrocinador (n.º 17 del catálogo)

Cada invitado B2B tiene un patrocinador interno que responde de él: el proceso lo asigna, lo sustituye cuando se va, le pide confirmación periódica y limpia las invitaciones que nunca se aceptaron.

### C1.1 Qué hace y para qué sirve

Cada invitado B2B debe tener un patrocinador interno, que es la persona responsable de que siga haciendo falta. La iniciativa asigna como patrocinador a quien envió la invitación si no lo hay, avisa cuando el patrocinador deja la empresa para que se nombre otro, y limpia las invitaciones que nunca se aceptaron pasado un plazo. Cada trimestre pide a cada patrocinador que confirme sus invitados. Sirve para que ningún externo tenga acceso sin un responsable interno identificado, que es la primera pregunta de cualquier auditoría sobre terceros, y para eliminar cuentas de invitado que nunca llegaron a usarse.

### C1.2 Cómo se podría agentizar

El agente aporta contexto a cada confirmación para que el patrocinador no apruebe por inercia: a qué tiene acceso exactamente ese invitado (equipos, sitios, aplicaciones), cuándo lo usó por última vez y a qué empresa pertenece. Cuando un patrocinador se va, propone un sustituto según quién comparte equipos o proyectos con ese invitado. También detecta patrones anómalos, como un invitado de un dominio de correo gratuito con acceso a información sensible, y los señala para revisión.

### C1.3 Pasos para hacerlo realidad

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): User.ReadWrite.All y AuditLog.Read.All.
2. Get-MgUser -Filter "userType eq 'Guest'" -All -ExpandProperty sponsors.
3. Invitados sin patrocinador: buscar en AuditLogs la operación de invitación (Invite external user) para conocer al invitador y asignarlo con POST /users/{id}/sponsors/$ref.
4. Patrocinador dado de baja: reasignar a su responsable (Get-MgUserManager).
5. Cada trimestre, tarjeta adaptativa al patrocinador para confirmar o retirar; si no responde en 15 días, deshabilitar el invitado.
6. Alternativa nativa: paquetes de acceso para externos con caducidad (ID Governance).

### C1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: User.ReadWrite.All, AuditLog.Read.All.
- Logic App o Teams Workflows para las confirmaciones.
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

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Policy.Read.All y AuditLog.Read.All.
2. Leer la configuración: Get-MgPolicyCrossTenantAccessPolicyDefault y Get-MgPolicyCrossTenantAccessPolicyPartner.
3. Medir el uso real: en Log Analytics, SigninLogs con HomeTenantId distinto de ResourceTenantId, agrupado por tenant (o el libro Cross-tenant access activity).
4. Detectar socios configurados sin actividad en 90 días, confianza en MFA o dispositivo de tenants sin acuerdo y tenants con actividad sin configuración específica.
5. Exportar la configuración a JSON en blob versionado para comparar cambios.
6. Capa de agente: redacta la ficha de cada socio y propone ajustes.

### C2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Policy.Read.All, AuditLog.Read.All; para cambios, Policy.ReadWrite.CrossTenantAccess con aprobación.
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

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Group.Read.All, Reports.Read.All y GroupMember.ReadWrite.All.
2. Get-MgGroup -Filter "groupTypes/any(c:c eq 'Unified')" -All y Get-MgGroupOwner por grupo.
3. Sin owner o con owners deshabilitados: proponer al miembro más activo (informes de actividad de Teams y grupos con Get-MgReportOffice365GroupActivityDetail).
4. Activar la directiva nativa de grupos sin owner, que pide a los miembros activos que acepten la propiedad.
5. Activar la caducidad de grupos con New-MgGroupLifecyclePolicy (por ejemplo, 180 días) para que los owners renueven o el grupo caduque.
6. Tras confirmación, añadir el owner con New-MgGroupOwnerByRef.

### C3.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Group.Read.All, Reports.Read.All, GroupMember.ReadWrite.All.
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

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Group.Read.All.
2. Get-MgGroup -Filter "groupTypes/any(c:c eq 'DynamicMembership')" -All -Property id,displayName,membershipRule,membershipRuleProcessingState.
3. Detectar reglas en pausa (membershipRuleProcessingState Paused) y, con la API beta, el estado de procesamiento con errores.
4. Contar miembros (Get-MgGroupMemberCount) y compararlo con el valor anterior guardado en Table; alertar si cambia más de un 20 % o cae a cero.
5. Probar la regla contra usuarios concretos con POST /groups/{id}/evaluateDynamicMembership (beta).
6. Capa de agente: explica la regla en lenguaje llano, detecta el atributo culpable y propone la corrección.

### C4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Group.Read.All.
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

1. Configurar la directiva de nombres de grupos de Microsoft 365 (configuración de directorio Group.Unified: PrefixSuffixNamingRequirement y CustomBlockedWordsList).
2. Habilitar etiquetas de confidencialidad para grupos (EnableMIPLabels) y publicar etiquetas con ajustes de grupo en Purview.
3. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): Group.Read.All.
4. Runbook semanal: Get-MgGroup -All -Property displayName,assignedLabels y comprobar con una expresión regular los grupos anteriores a la directiva y los que no tienen etiqueta.
5. Enviar al owner el nombre y la etiqueta propuestos; aplicar tras su confirmación.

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

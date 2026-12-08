# Iniciativas para eliminar el toil en Entra ID

Última actualización: 8 de diciembre de 2026

## Resumen ejecutivo

Proponemos un catálogo de sesenta iniciativas, agrupadas en ocho categorías, que eliminan trabajo manual y repetitivo (toil) en Entra ID y en AD, para elegir las que mejor encajen con las prioridades y licencias de la organización. Recomendamos empezar por la más barata y de valor más visible: avisar a cada owner antes de que caduque el secreto o certificado de su aplicación. Todas reutilizan la misma base técnica (Azure Automation, identidad administrada y Microsoft Graph), de modo que la primera paga la plataforma de las siguientes.

Llamamos toil a la tarea manual, repetitiva, automatizable y que no deja valor duradero: revisar listas, perseguir a responsables, copiar datos de un portal a un correo. Entra ID es el mejor punto de partida porque todo se expone por una sola API (Graph), mientras que en AD on-premises cada tarea exige servidores, módulos y credenciales locales.

| Iniciativa | Categoría | Automatización | Agentización | Licencia mínima | Esfuerzo | Valor |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Caducidad de secretos y certificados 🟢 | A. Aplicaciones | Alta | Baja | Free | Bajo | Alto |
| 2. Certificados de firma SAML | A. Aplicaciones | Alta | Media | Free | Bajo | Alto |
| 3. Apps y service principals sin owner | A. Aplicaciones | Alta | Alta | Free | Bajo | Alto |
| 4. Asignación obligatoria en enterprise apps | A. Aplicaciones | Alta | Media | Free (P1 para asignar grupos) | Bajo | Alto |
| 5. Permisos excesivos y apps sin uso 🟢 | A. Aplicaciones | Alta | Media | P1 | Medio | Alto |
| 6. De secretos a federación de identidades | A. Aplicaciones | Media | Media | Free (Workload ID Premium para restringir) | Medio | Alto |
| 7. Calidad de datos del directorio | B. Ciclo de vida | Media | Alta | Free | Bajo | Medio |
| 8. Cuentas no personales | B. Ciclo de vida | Alta | Media | Free | Bajo | Alto |
| 9. Usuarios creados solo en la nube | B. Ciclo de vida | Alta | Media | Free (P1 para la actividad de inicio de sesión) | Bajo | Medio |
| 10. Cuentas inactivas e invitados | B. Ciclo de vida | Alta | Media | P1 | Medio | Alto |
| 11. Cambios de puesto | B. Ciclo de vida | Media | Alta | P1 | Medio | Alto |
| 12. Ausencias largas y recontrataciones | B. Ciclo de vida | Alta | Media | P1 (ID Governance para Lifecycle Workflows) | Medio | Medio |
| 13. Bajas de empleados | B. Ciclo de vida | Muy alta | Baja | Free | Medio a alto | Muy alto |
| 14. Altas de empleados | B. Ciclo de vida | Muy alta | Baja | P1 | Medio a alto | Alto |
| 15. Invitados con patrocinador | C. Grupos y externos | Alta | Media | Free | Bajo | Medio |
| 16. Acceso entre organizaciones | C. Grupos y externos | Media | Media | Free | Bajo | Medio |
| 17. Grupos y Teams sin owner | C. Grupos y externos | Alta | Media | P1 | Bajo | Medio |
| 18. Errores en grupos dinámicos | C. Grupos y externos | Alta | Media | P1 | Bajo | Medio |
| 19. Grupos vacíos o sin uso | C. Grupos y externos | Alta | Media | Free | Bajo | Medio |
| 20. Dominios e invitaciones B2B | C. Grupos y externos | Media | Alta | Free | Bajo | Medio |
| 21. Caducidad de grupos de Microsoft 365 | C. Grupos y externos | Alta | Media | P1 | Bajo | Medio |
| 22. Grupos y equipos públicos | C. Grupos y externos | Alta | Media | Free | Bajo | Medio |
| 23. Nomenclatura y clasificación | C. Grupos y externos | Media | Alta | P1 | Medio | Bajo a medio |
| 24. Cuentas de emergencia | D. Privilegios | Muy alta | Baja | P1 | Bajo | Alto |
| 25. Activaciones de PIM | D. Privilegios | Media | Alta | P2 | Bajo | Medio |
| 26. Roles personalizados y unidades administrativas | D. Privilegios | Media | Media | P1 | Bajo | Medio |
| 27. Service principals con privilegios de directorio | D. Privilegios | Alta | Media | Free | Bajo | Muy alto |
| 28. Roles privilegiados y grupos | D. Privilegios | Media | Media | P2 | Medio | Alto |
| 29. Cuentas de administración dedicadas | D. Privilegios | Media | Media | P1 | Medio | Alto |
| 30. Roles privilegiados de Azure | D. Privilegios | Media | Media | P2 | Medio | Alto |
| 31. Campaña de registro de MFA | E. Autenticación | Alta | Media | P1 | Bajo | Alto |
| 32. Ubicaciones con nombre | E. Autenticación | Media | Media | P1 | Bajo | Medio |
| 33. Excepciones temporales de acceso condicional | E. Autenticación | Alta | Media | P1 (P2 o ID Governance para caducidad nativa) | Bajo | Alto |
| 34. Acceso condicional | E. Autenticación | Media | Alta | P1 + Security Copilot | Bajo a medio | Medio a alto |
| 35. Migración a passkeys | E. Autenticación | Media | Media | Free | Medio | Muy alto |
| 36. Restablecimiento verificado de MFA | E. Autenticación | Alta | Alta | Free | Medio | Alto |
| 37. Autenticación heredada | E. Autenticación | Alta | Media | Free (P1 para acceso condicional) | Medio | Alto |
| 38. Windows Hello for Business | E. Autenticación | Media | Media | Free (Intune para la directiva) | Medio | Alto |
| 39. Recomendaciones y Secure Score | F. Protección | Alta | Media | Free | Bajo | Medio |
| 40. Dispositivos obsoletos o sospechosos | F. Protección | Alta | Media | Free | Bajo | Medio |
| 41. Usuarios de riesgo | F. Protección | Media | Alta | P2 | Medio | Alto |
| 42. Password spray | F. Protección | Alta | Media | P1 | Medio | Alto |
| 43. Consentimientos OAuth sospechosos | F. Protección | Alta | Alta | Free | Medio | Alto |
| 44. Identidades de carga de trabajo anómalas | F. Protección | Alta | Alta | P1 (Workload ID Premium para riesgo y acceso condicional) | Medio | Alto |
| 45. Robo de tokens y sesiones | F. Protección | Media | Alta | P2 | Medio | Muy alto |
| 46. Contención de cuentas comprometidas | F. Protección | Alta | Media | Free (P2 para riesgo) | Medio | Muy alto |
| 47. Licencias | G. Gobierno | Alta | Media | P1 | Bajo | Alto |
| 48. Revisiones de acceso | G. Gobierno | Alta | Media | P2 o ID Governance | Bajo | Medio |
| 49. Cambios anunciados por Microsoft | G. Gobierno | Alta | Alta | Free | Bajo | Alto |
| 50. Control de deriva de configuración | G. Gobierno | Alta | Media | Free | Medio | Alto |
| 51. Informes de cumplimiento | G. Gobierno | Alta | Alta | Según indicadores | Medio | Alto |
| 52. Tickets repetitivos de identidad | G. Gobierno | Media | Alta | Free + Copilot Studio | Medio | Alto |
| 53. Solicitudes de acceso | G. Gobierno | Media | Alta | ID Governance + Copilot Studio | Alto | Alto |
| 54. Salud de la sincronización | H. AD e híbrido | Alta | Media | Free | Bajo | Medio |
| 55. Equipos y cuentas obsoletos en AD | H. AD e híbrido | Muy alta | Baja | Sin licencia de Entra | Bajo | Medio |
| 56. Agentes y servicios híbridos | H. AD e híbrido | Alta | Media | P1 | Bajo | Alto |
| 57. Directivas de grupo (GPO) | H. AD e híbrido | Alta | Media | Sin licencia de Entra | Bajo | Alto |
| 58. Bloqueos de cuenta en AD | H. AD e híbrido | Alta | Alta | Sin licencia de Entra | Medio | Alto |
| 59. Grupos privilegiados y cuentas de riesgo en AD | H. AD e híbrido | Alta | Media | Sin licencia de Entra | Medio | Muy alto |
| 60. KRBTGT, LAPS y cuentas de servicio | H. AD e híbrido | Media | Media | Sin licencia de Entra | Medio | Muy alto |

Cada iniciativa se desarrolla en su categoría con epígrafes numerados: qué hace y para qué sirve (X.1), cómo se podría agentizar (X.2), los pasos para hacerlo realidad acción por acción y agrupados en fases (X.3) y qué se necesita (X.4), seguidos de la ficha con problema, solución, permisos, licencias, riesgos y valor. Los pasos comunes a todas (Automation Account, identidad administrada, Storage, correo, Log Analytics, Hybrid Worker) están una sola vez en la sección Plataforma base del Marco común. Dentro de cada categoría, las iniciativas están ordenadas de menor a mayor esfuerzo y numeradas de forma correlativa. «Free» significa que basta con la edición gratuita de Entra ID. El círculo verde 🟢 marca las iniciativas prioritarias. Al final, el apartado Reserva conserva tres iniciativas retiradas del catálogo por si se quieren recuperar.

Recomendación: aprobar la iniciativa 1 como piloto de 4 a 6 semanas y usarla para validar la plataforma, los permisos y el circuito de correo antes de abordar las demás. Si hay que escoger solo cuatro, las de mejor relación entre valor y esfuerzo son la 1, la 10, la 13 y la 47. Para una primera selección de diez, añadiríamos la 4, la 24, la 31, la 35, la 58 y la 59, que cubren los riesgos más graves con un esfuerzo contenido.

## Marco común

Todas las iniciativas comparten arquitectura, modelo de permisos y una misma escala para medir cuánto decide la máquina y cuánto decide una persona.

### Automatización frente a agentización

Automatizar es ejecutar reglas fijas escritas de antemano: "si caduca en menos de 30 días, envía un correo". Agentizar es dar a un modelo de IA un objetivo, unas herramientas y unos límites, y dejar que razone qué hacer en cada caso: "averigua quién es el responsable real de esta app aunque el owner ya no exista, y redacta un aviso que entienda". Usamos cuatro niveles:

1. **Informar**: un script genera un informe y alguien lo lee.
2. **Avisar**: el script notifica directamente al responsable y escala si no hay respuesta.
3. **Proponer**: un agente analiza el caso, explica el riesgo y propone una acción que una persona aprueba.
4. **Actuar**: el agente o el script ejecuta la acción sin aprobación, solo en casos acotados y reversibles.

El criterio es sencillo: lo determinista se automatiza; lo que exige interpretar contexto (quién es el dueño real, si un cambio es legítimo) se agentiza, y siempre con una persona aprobando antes de que nada se modifique en producción.

### Arquitectura base

- **Azure Automation** ejecuta los runbooks de PowerShell con el módulo Microsoft.Graph, con calendario diario o semanal.
- **Identidad administrada** (managed identity) del Automation Account: no hay secretos que guardar ni rotar, lo cual sería una ironía notable en la iniciativa 1.
- **Microsoft Graph** con permisos de aplicación de solo lectura siempre que sea posible.
- **Correo** mediante `Mail.Send` acotado a un único buzón remitente con [RBAC for Applications de Exchange Online](https://learn.microsoft.com/Exchange/permissions-exo/application-rbac), que sustituye a las antiguas Application Access Policies.
- **Hybrid Runbook Worker** en un servidor unido al dominio cuando haya que actuar sobre AD on-premises.
- **Capa de agente** (fase posterior): Logic Apps o Copilot Studio con un modelo de IA, o los agentes de Microsoft Entra en Security Copilot.

### Principios de seguridad

- Mínimo privilegio: cada runbook tiene solo los permisos que usa, y los de escritura van en una identidad separada.
- Ningún agente modifica producción sin aprobación humana registrada.
- Todo envío y toda acción quedan en un registro (Log Analytics) para auditoría.
- En el entorno híbrido, la fuente de autoridad de los usuarios sincronizados es AD: deshabilitar o cambiar un atributo se hace en AD y Entra Connect lo replica. Desde Graph solo se pueden modificar los objetos nacidos en la nube.

### Plataforma base: pasos comunes

Estos pasos se hacen una sola vez y los reutilizan todas las iniciativas. Cuando una iniciativa dice «reutilizar la plataforma común (sección Plataforma base)», se refiere a esto.

**P1. Grupo de recursos y nomenclatura**

1. Crear el grupo de recursos `rg-identidad-automatizacion` en la región habitual de la organización: `New-AzResourceGroup -Name rg-identidad-automatizacion -Location westeurope`.
2. Aplicar etiquetas de propietario, centro de coste y entorno, y un bloqueo CanNotDelete (`New-AzResourceLock`).

**P2. Automation Account con identidad administrada**

1. `New-AzAutomationAccount -Name aa-identidad -ResourceGroupName rg-identidad-automatizacion -Location westeurope -AssignSystemIdentity`.
2. Desactivar el acceso por clave local y, si la red lo exige, configurar acceso privado (Private Endpoint).
3. Crear un entorno de ejecución PowerShell 7.4 e importar los módulos Microsoft.Graph.Authentication, Microsoft.Graph.Users, Microsoft.Graph.Applications, Microsoft.Graph.Identity.SignIns, Microsoft.Graph.Identity.Governance, Microsoft.Graph.Reports, Az.Accounts y Az.Storage, todos en la misma versión.

**P3. Permisos de Graph para la identidad administrada**

1. Obtener el objectId de la identidad: `(Get-AzAutomationAccount -Name aa-identidad -ResourceGroupName rg-identidad-automatizacion).Identity.PrincipalId`.
2. Activar por PIM el rol Privileged Role Administrator y conectarse con `Connect-MgGraph -Scopes AppRoleAssignment.ReadWrite.All,Application.Read.All`.
3. Buscar el service principal de Graph: `Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"`.
4. Para cada permiso que pida la iniciativa, localizar su id en `AppRoles` y concederlo con `New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId {objectId} -PrincipalId {objectId} -ResourceId {idGraph} -AppRoleId {idPermiso}`.
5. Documentar cada permiso concedido y su motivo en el repositorio, y revisarlos cada trimestre.
6. Si una iniciativa necesita escribir, valorar una segunda Automation Account (o identidad administrada de usuario) solo para escritura.

**P4. Storage Account**

1. `New-AzStorageAccount` con SKU Standard\_LRS, TLS 1.2 mínimo, acceso público a blobs deshabilitado y acceso por clave compartida deshabilitado.
2. Activar versionado de blobs y eliminación temporal.
3. Dar a la identidad administrada los roles Storage Table Data Contributor y Storage Blob Data Contributor con `New-AzRoleAssignment`, con ámbito en la cuenta o, mejor, en cada contenedor.

**P5. Buzón remitente y Mail.Send acotado**

1. Crear un buzón compartido, por ejemplo `avisos-identidad@`, con `New-Mailbox -Shared`.
2. En Exchange Online, crear el service principal de la identidad: `New-ServicePrincipal -AppId {appId} -ObjectId {objectId}`.
3. Crear un ámbito que solo incluya ese buzón: `New-ManagementScope -Name AvisosIdentidad -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'avisos-identidad@dominio'"`.
4. Asignar el rol: `New-ManagementRoleAssignment -App {appId} -Role "Application Mail.Send" -CustomResourceScope AvisosIdentidad`.
5. Comprobar con `Test-ServicePrincipalAuthorization` que solo puede enviar desde ese buzón.

**P6. Log Analytics y registros de Entra**

1. Crear el workspace `law-identidad` con la retención que pida auditoría.
2. En Entra, Configuración de diagnóstico: enviar AuditLogs, SignInLogs, NonInteractiveUserSignInLogs, ServicePrincipalSignInLogs, RiskyUsers y UserRiskEvents al workspace (exige P1).
3. Enviar también los registros de trabajos del Automation Account (JobLogs y JobStreams) al mismo workspace.

**P7. Hybrid Runbook Worker para AD**

1. Elegir un servidor unido al dominio, de nivel 0 o 1 según lo que vaya a tocar, y conectarlo a Azure Arc.
2. Instalar la extensión Hybrid Worker y añadirlo a un grupo de Hybrid Workers del Automation Account.
3. Crear una gMSA para ejecutar los runbooks, con permisos delegados solo en las OU necesarias (Delegation of Control), nunca Domain Admins.
4. Instalar en el servidor los módulos ActiveDirectory y Microsoft.Graph.

**P8. Avisos en Teams**

1. Crear un flujo de Workflows (Power Automate) en el canal del equipo de identidad que reciba tarjetas adaptables por webhook.
2. Guardar la URL del webhook como variable cifrada del Automation Account o en Key Vault.

**P9. Capa de IA (cuando se llegue a agentizar)**

1. Desplegar Azure OpenAI (o Azure AI Foundry) en la misma región, con un modelo de chat.
2. Dar a la identidad administrada el rol Cognitive Services OpenAI User y deshabilitar el acceso por clave.
3. Registrar en Log Analytics cada petición y cada propuesta del agente.

**P10. Operación**

1. Alerta de Azure Monitor cuando un trabajo del Automation Account falle o quede suspendido.
2. Control de código fuente: conectar el Automation Account a un repositorio Git para que los runbooks se versionen y se revisen por pull request.
3. Tenant o entorno de pruebas donde probar cada runbook antes de producción.

## Hoja de ruta y próximos pasos

Las iniciativas que se aprueben se agrupan en cuatro fases de unos seis meses en total, por categorías, y cada fase solo empieza cuando la anterior supera su puerta de control. Si se escoge solo una parte, se mantiene el mismo orden.

```mermaid
flowchart LR
  F1["Fase 1: piloto<br/>Semanas 1 a 6<br/>Iniciativa 1 + plataforma base"] -->|"Puerta 1: cero caídas por caducidad"| F2["Fase 2: usuarios<br/>Meses 2 y 3<br/>Categorías B y H"]
  F2 -->|"Puerta 2: exclusiones validadas"| F3["Fase 3: higiene<br/>Meses 3 y 4<br/>Categorías A, C, D y E"]
  F3 -->|"Puerta 3: línea base de roles aprobada"| F4["Fase 4: agentes<br/>Meses 5 y 6<br/>Categorías F y G"]
```

Las fechas son orientativas y dependen de la disponibilidad del equipo; la secuencia, en cambio, es deliberada: primero lo que solo lee, después lo que modifica, y al final lo que razona.

### Licencias consolidadas

| Licencia o recurso | Iniciativas que lo necesitan | Comentario |
| --- | --- | --- |
| Entra ID Free | 1, 2, 3, 4, 6, 7, 8, 9, 13, 15, 16, 19, 20, 22, 27, 35, 36, 37, 38, 39, 40, 43, 46, 49, 50, 52, 54 | Suficiente para el piloto y para buena parte del catálogo |
| Entra ID P1 | 5, 10, 11, 12, 14, 17, 18, 21, 23, 24, 26, 29, 31, 32, 33, 34, 42, 44, 47, 56 (y 4 para asignar grupos; 9 para la actividad de inicio de sesión) | Actividad de inicio de sesión, acceso condicional, grupos dinámicos y exportación de registros; probablemente ya disponible |
| Entra ID P2 | 25, 28, 30, 41, 45, 48 (y 29 si se usa PIM; 33 con PIM para grupos) | PIM, ID Protection y revisiones de acceso |
| Microsoft Entra ID Governance | 48, 53 (y 10, 11, 13, 14, 15 si se usan Lifecycle Workflows o revisiones avanzadas; 12 y 33 opcionales) | Paquetes de acceso, flujos de ciclo de vida y gobierno avanzado |
| Suscripción de Azure | Todas | Automation Account, Hybrid Runbook Worker, Log Analytics y, en su caso, Logic Apps |
| Log Analytics o Microsoft Sentinel | 6, 20, 24, 27, 37, 42, 43, 44, 45, 57, 58, 59, 60 | Alertas casi en tiempo real; coste por volumen ingerido |
| Security Copilot (SCU) | 34 (y 41 si se usa el agente de Microsoft) | Incluido parcialmente con Microsoft 365 E5 |
| Copilot Studio | 52, 53 y cualquier agente conversacional (31, 33, 35, 36, 58) | Plataforma de agentes en Teams |
| Otros | 36 (Verified ID), 58 y 59 (Defender for Identity, opcional), 23 (Purview), 6 y 44 (Workload ID Premium), 38 (Intune) | Según el licenciamiento existente |

### Riesgos transversales

- **Una identidad de automatización con demasiado poder** es un objetivo muy atractivo. Se mitiga con una identidad por función, solo lectura por defecto y revisión trimestral de sus permisos.
- **Dependencia de una persona**: si solo una persona entiende los runbooks, el toil se convierte en riesgo operativo. Se mitiga con el código en un repositorio y documentación de cada runbook.
- **Agentes que alucinan**: un agente puede proponer algo plausible y erróneo. Se mitiga con aprobación humana y registro de cada propuesta.

### Próximos pasos

- [ ] Aprobar la iniciativa 1 como piloto.
- [ ] Confirmar las licencias de Entra ID y Microsoft 365 disponibles en el tenant.
- [ ] Disponer de una suscripción de Azure y un tenant o entorno de pruebas.
- [ ] Designar el buzón remitente de los avisos.
- [ ] Escoger las iniciativas que entran en el plan y acordar sus umbrales (días de aviso antes de caducar, días de inactividad).


## Catálogo por categorías

- [A. Aplicaciones e identidades de carga de trabajo](docs/A-Aplicaciones.md)
- [B. Ciclo de vida de los usuarios](docs/B-Ciclo-de-vida.md)
- [C. Grupos y colaboración externa](docs/C-Grupos-y-externos.md)
- [D. Privilegios y roles](docs/D-Privilegios.md)
- [E. Autenticación y acceso condicional](docs/E-Autenticacion.md)
- [F. Protección y respuesta](docs/F-Proteccion.md)
- [G. Gobierno y operaciones](docs/G-Gobierno.md)
- [H. AD on-premises e híbrido](docs/H-AD-e-hibrido.md)
- [Reserva](docs/Reserva.md)

## Fuentes

- [Role Based Access Control for Applications in Exchange Online](https://learn.microsoft.com/Exchange/permissions-exo/application-rbac)
- [Manage inactive users using Lifecycle Workflows](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-inactive-users)
- [Conditional Access Optimization Agent](https://learn.microsoft.com/entra/identity/conditional-access/agent-optimization)
- [Security Copilot inclusion in Microsoft 365 E5](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion)
- [What's new in Microsoft Entra, Ignite 2025](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new-ignite-2025)

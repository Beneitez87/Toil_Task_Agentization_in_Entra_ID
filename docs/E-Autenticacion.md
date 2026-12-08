# E. Autenticación y acceso condicional

La autenticación es la primera barrera del tenant y también la mayor fuente de llamadas al soporte. Estas cinco iniciativas refuerzan los métodos de autenticación, mantienen al día las políticas y quitan al soporte el trabajo repetitivo de los restablecimientos.

## E1. Iniciativa: Acceso condicional (n.º 4 del catálogo)

Tres piezas cubren el acceso condicional: una alerta ante cualquier cambio de política, el agente de optimización de Microsoft para detectar huecos de cobertura, y un agente de triaje que explica al soporte por qué se bloqueó un inicio de sesión.

### E1.1 Qué hace y para qué sirve

Combina tres piezas. La primera es una alerta: cada hora se revisan los registros de auditoría y, si alguien ha creado, modificado o borrado una política de acceso condicional, el equipo recibe quién lo hizo y qué cambió, con el antes y el después; además se guarda una copia de cada política para poder revertirla. La segunda es el agente de optimización de Microsoft, que cada día busca usuarios, aplicaciones e identidades de agentes nuevos sin cobertura y propone políticas. La tercera es un asistente para soporte que explica por qué se bloqueó un inicio de sesión. Sirve para que la puerta principal del tenant no cambie sin control y para resolver antes las incidencias de «no puedo entrar».

### E1.2 Cómo se podría agentizar

Es la iniciativa más agentizada. El agente de optimización de Microsoft ya funciona como un agente: analiza la configuración, compara con buenas prácticas de Zero Trust y propone políticas nuevas en modo solo informe, sin tocar las existentes sin aprobación. El agente de triaje, construido en Copilot Studio o similar, recibe del técnico de soporte un usuario y una hora, lee los registros de inicio de sesión, identifica la política que lo bloqueó y explica la causa y la solución en lenguaje llano («el dispositivo no está marcado como conforme en Intune; pida al usuario que sincronice el equipo»). Además, un agente puede revisar cada cambio de política detectado y valorar si debilita la seguridad.

### E1.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Desplegar o reutilizar la plataforma común (sección Plataforma base): grupo de recursos, Automation Account con identidad administrada y Log Analytics.
2. Conceder a la identidad administrada Policy.Read.All en Graph con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM).
3. Crear en la Storage Account un contenedor ca-backup, activar el versionado de blobs y la eliminación temporal (soft delete) de 30 días, y dar a la identidad el rol Storage Blob Data Contributor solo sobre ese contenedor.

**Fase 2. Copia diaria de las directivas**

1. Crear el runbook Backup-CAPolicies: Connect-MgGraph -Identity; Get-MgIdentityConditionalAccessPolicy -All; Get-MgIdentityConditionalAccessNamedLocation -All.
2. Serializar cada directiva con ConvertTo-Json -Depth 10, un fichero por directiva con su id como nombre, y subirlo con Set-AzStorageBlobContent (contexto con -UseConnectedAccount).
3. Calcular un hash de cada JSON y compararlo con el del día anterior; si cambia, guardar la diferencia en una tabla de Storage para el informe.
4. Programar el runbook a diario (02:00) con New-AzAutomationSchedule y Register-AzAutomationScheduledRunbook.
5. Opcional: en lugar del blob, hacer commit a un repositorio Git privado (Azure DevOps o GitHub) para tener historial legible y revisiones.

**Fase 3. Alerta de cambios en tiempo real**

1. Confirmar que la configuración de diagnóstico de Entra envía AuditLogs al workspace.
2. Escribir la consulta KQL: AuditLogs | where OperationName in ("Add conditional access policy","Update conditional access policy","Delete conditional access policy") | project TimeGenerated, InitiatedBy, TargetResources.
3. Crear una regla de alerta de búsqueda de registros cada 5 minutos con un grupo de acciones que notifique por correo y Teams al equipo de identidad.
4. Añadir en el mensaje quién hizo el cambio, la directiva y un enlace a la versión anterior en el blob.

**Fase 4. Análisis de huecos semanal**

1. Runbook Test-CAGaps que lea las directivas y marque: exclusiones de más de N usuarios o de grupos enteros, directivas en modo solo informe con más de 30 días, referencias a objetos que ya no existen (comprobar con Get-MgDirectoryObjectById) y aplicaciones críticas sin directiva.
2. Cruzar con SigninLogs para ver inicios de sesión sin ninguna directiva aplicada (conditionalAccessStatus == "notApplied").
3. Generar un informe HTML y enviarlo por correo al responsable de identidad desde el buzón de la plataforma.

**Fase 5. Gobierno del cambio**

1. Publicar el procedimiento: todo cambio pasa por la herramienta What If del portal y se prueba antes en modo solo informe.
2. Definir y documentar las cuentas de emergencia excluidas de todas las directivas, con alerta específica si inician sesión.
3. Probar la restauración: recrear una directiva borrada a partir del JSON con New-MgIdentityConditionalAccessPolicy en el tenant de pruebas.

**Fase 6. Capa de agente**

1. Activar el agente de optimización de acceso condicional de Security Copilot en Entra (exige SCU aprovisionadas).
2. Limitarlo a proponer: cada recomendación la revisa y aplica un administrador.
3. Revisar sus propuestas en la reunión semanal de identidad y medir cuántas se aceptan.

### E1.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema con Graph Policy.Read.All.
- Storage Account con versionado de blobs.
- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Security Copilot con SCU para el agente de optimización.
- Licencia: P1.

### E1.5 Problema

Las políticas de acceso condicional son la puerta principal del tenant, y un cambio mal hecho puede dejar fuera a toda la empresa o, peor, dejar entrar a quien no debe. Hoy los cambios no se revisan sistemáticamente, nadie comprueba que las apps y usuarios nuevos queden cubiertos, y cada "no puedo entrar" obliga a un técnico a bucear en los registros de inicio de sesión para averiguar qué política lo bloqueó.

### E1.6 Solución propuesta

1. **Alerta de cambios**: cada hora, el runbook lee los registros de auditoría de políticas de acceso condicional y envía al equipo de identidad quién cambió qué, con el antes y el después. Guarda una copia JSON de cada política como copia de seguridad versionada.
2. **Agente de optimización**: activar el [Conditional Access Optimization Agent](https://learn.microsoft.com/entra/identity/conditional-access/agent-optimization) de Microsoft Entra, que revisa a diario usuarios, apps e identidades de agentes nuevos sin cobertura y propone políticas o consolidaciones.
3. **Agente de triaje**: un agente que, dado un usuario y una hora, lee sus inicios de sesión, identifica la política que lo bloqueó y explica al técnico de soporte la causa y la solución (registrar MFA, dispositivo no conforme, ubicación no permitida).

### E1.7 Automatización frente a agentización

Es la iniciativa más agentizada. La alerta de cambios es automatización (nivel 2). El agente de optimización trabaja en nivel 3: según Microsoft, no modifica políticas existentes sin aprobación explícita de un administrador y crea las nuevas en modo solo informe. El agente de triaje es de solo lectura: interpreta registros y responde, sin cambiar nada.

### E1.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Policy.Read.All` (aplicación) | Lectura de políticas de acceso condicional | Copia de seguridad y comparación |
| `AuditLog.Read.All` (aplicación) | Registros de auditoría e inicios de sesión | Detectar cambios y diagnosticar bloqueos |
| Rol Security Administrator | Necesario para activar el agente de optimización la primera vez | Requisito de Microsoft |
| Rol Conditional Access Administrator | Para aceptar o rechazar sugerencias del agente | Aprobación humana |
| Licencia de Entra ID | P1 mínimo; P2 para sugerencias basadas en riesgo | Requisito del acceso condicional y del agente |
| Security Copilot | Unidades de cómputo (SCU) provisionadas; Microsoft 365 E5 incluye una asignación mensual según [Security Copilot inclusion](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion) | Coste del agente de Microsoft |

### E1.9 Riesgos

- **Aceptar sugerencias sin entenderlas**: una política propuesta por el agente puede bloquear a un colectivo concreto. Mitigación: siempre en modo solo informe primero y revisión por dos personas.
- **Coste variable** de Security Copilot si no hay E5. Mitigación: piloto acotado y vigilar el consumo de SCU.
- **Registros sensibles en manos del agente de triaje**: los inicios de sesión contienen IP y ubicaciones. Mitigación: acceso solo para soporte autorizado y sin almacenar las conversaciones más de lo necesario.

### E1.10 Valor

- Ningún cambio en acceso condicional pasa desapercibido, y hay copia para revertirlo.
- Cobertura continua de usuarios y apps nuevas sin revisión manual.
- Menos tiempo de soporte por incidencia de acceso y respuestas más consistentes.

## E2. Iniciativa: Campaña de registro de MFA (n.º 26 del catálogo)

Una campaña continua identifica cada semana a los usuarios sin MFA registrado o con un solo método, les acompaña hasta que lo registran y mide el avance por departamento.

### E2.1 Qué hace y para qué sirve

Cada semana se identifican los usuarios que no tienen ningún método de MFA registrado o solo tienen uno, se les envía un recordatorio con instrucciones claras y, si siguen sin registrarlo, se avisa a su manager. Se combina con la campaña de registro integrada de Entra, que pide el registro al iniciar sesión, y con un informe de avance por departamento. Sirve porque un usuario sin MFA registrado es el blanco ideal: un atacante con su contraseña podría registrar su propio método y quedarse con la cuenta. También reduce las llamadas al soporte de quien pierde su único método.

### E2.2 Cómo se podría agentizar

El agente personaliza la campaña: adapta el mensaje al perfil (directivo, personal de planta sin equipo propio, teletrabajador), elige el método más adecuado para cada uno y responde las dudas por Teams paso a paso («no me llega la notificación», «he cambiado de móvil»). Para los casos especiales, como personas sin teléfono corporativo, propone alternativas (llaves FIDO2) y las deriva al equipo que las gestiona.

### E2.3 Pasos para hacerlo realidad

**Fase 1. Preparar la plataforma**

1. Reutilizar la plataforma común (sección Plataforma base).
2. Conceder a la identidad administrada AuditLog.Read.All, User.Read.All y, si se automatiza la campaña, Policy.ReadWrite.AuthenticationMethod, con New-MgServicePrincipalAppRoleAssignment (Privileged Role Administrator activado por PIM).
3. Habilitar Mail.Send acotado al buzón compartido de la plataforma mediante RBAC for Applications en Exchange Online.

**Fase 2. Inventario de usuarios sin MFA**

1. Runbook Get-MfaGaps: Get-MgReportAuthenticationMethodUserRegistrationDetail -All.
2. Filtrar isMfaRegistered -eq $false, userType Member y cuentas habilitadas (cruzar con Get-MgUser -Property accountEnabled,manager).
3. Excluir cuentas de servicio y de emergencia mediante un grupo de exclusión documentado.
4. Guardar el resultado en una tabla de Storage con la fecha del primer aviso de cada usuario.

**Fase 3. Campaña de registro nativa**

1. Activar Registration campaign en Authentication methods con Update-MgPolicyAuthenticationMethodPolicy (registrationEnforcement.authenticationMethodsRegistrationCampaign, estado enabled, método Microsoft Authenticator).
2. Dirigirla a un grupo de usuarios sin MFA, con un número limitado de aplazamientos (snoozeDurationInDays).
3. Crear la directiva de acceso condicional que exige ubicación de confianza o Temporary Access Pass para la acción Registrar información de seguridad.

**Fase 4. Avisos escalonados**

1. Semana 1: correo al usuario con la guía de registro (Send-MgUserMail desde el buzón compartido).
2. Semana 3: correo al usuario con copia a su responsable.
3. Semana 5: aviso al equipo de identidad con la lista de pendientes para decidir el bloqueo.
4. Programar el runbook cada lunes y registrar cada aviso enviado.

**Fase 5. Medición**

1. Panel en Log Analytics o Power BI con el porcentaje de usuarios con MFA por departamento y semana.
2. Objetivo y fecha de cierre acordados con la dirección.

**Fase 6. Capa de agente**

1. Agente de Copilot Studio en Teams que responde dudas de registro con la guía interna como fuente.
2. Si el usuario no puede registrarse, el agente abre un ticket o propone un Temporary Access Pass siguiendo el procedimiento de la iniciativa E5.

### E2.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: AuditLog.Read.All, User.Read.All; Policy.ReadWrite.AuthenticationMethod para la campaña.
- Mail.Send limitado a un buzón compartido con RBAC for Applications de Exchange Online (New-ManagementScope + New-ManagementRoleAssignment -Role "Application Mail.Send").
- Licencia: P1.

### E2.5 Problema

Aunque el MFA sea obligatorio, siempre hay usuarios sin ningún método registrado: cuentas nuevas, personas que nunca inician sesión desde fuera o excepciones antiguas. Un atacante que obtenga su contraseña puede registrar su propio método y quedarse con la cuenta. Y quien tiene un único método acaba llamando al soporte el día que cambia de móvil.

### E2.6 Solución propuesta

1. Activar la campaña de registro integrada de Entra, que pide registrar Microsoft Authenticator al iniciar sesión.
2. Cada semana, el runbook consulta el informe de registro de métodos y lista a los usuarios sin MFA o con un solo método.
3. Envía a cada uno un recordatorio con instrucciones claras; a la tercera semana, avisa también a su manager.
4. Publica un informe de avance por departamento.
5. Exige con acceso condicional que el registro de métodos se haga solo desde ubicaciones o dispositivos de confianza, o con un TAP.

### E2.7 Automatización frente a agentización

Detectar y recordar es automatización (nivel 2). El agente personaliza la campaña y resuelve dudas (nivel 3): adapta el mensaje a cada colectivo, recomienda el método adecuado y acompaña por Teams a quien tiene problemas. Los casos especiales los deriva con una propuesta de alternativa.

### E2.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `AuditLog.Read.All` y `UserAuthenticationMethod.Read.All` (aplicación) | Informe de registro de métodos por usuario | Saber quién no está registrado |
| `User.Read.All` (aplicación) | Manager y departamento | Escalar e informar |
| `Mail.Send` acotado | Mismo buzón remitente | Recordatorios |
| Licencia de Entra ID | P1 para el informe de registro y el acceso condicional | Requisito de las funciones |

### E2.9 Riesgos

- **Fatiga de recordatorios**. Mitigación: frecuencia limitada y mensajes cortos.
- **Colectivos sin móvil corporativo**. Mitigación: alternativas como llaves FIDO2 o Windows Hello.
- **Registro desde ubicaciones no seguras** por parte de un atacante. Mitigación: política de acceso condicional para el registro de información de seguridad.

### E2.10 Valor

- Se cierra la ventana en la que un atacante puede registrar su propio MFA.
- Menos llamadas al soporte por pérdida del único método.
- Indicador claro de cobertura de MFA para dirección.

## E3. Iniciativa: Migración de métodos débiles a passkeys (n.º 27 del catálogo)

Un programa por oleadas mide cuántos usuarios dependen de SMS o llamada de voz, les invita a registrar Microsoft Authenticator o una passkey y retira los métodos débiles de cada colectivo cuando ha migrado.

### E3.1 Qué hace y para qué sirve

SMS y llamada de voz son métodos de MFA vulnerables a phishing y a la duplicación de SIM. La iniciativa mide cada semana cuántos usuarios dependen de ellos, invita por oleadas a registrar Microsoft Authenticator o una passkey, comprueba el avance y, cuando un grupo ha migrado, retira SMS y voz de su política de métodos de autenticación. Sirve para pasar a una autenticación resistente a phishing, que es la única defensa eficaz contra los kits de phishing que roban la sesión después del MFA, y para acercarse a un modelo sin contraseñas.

### E3.2 Cómo se podría agentizar

El agente planifica las oleadas eligiendo primero los colectivos con mayor riesgo y menor dificultad (administradores, directivos, personal de oficina) y redacta comunicaciones adaptadas. Acompaña a cada usuario en el registro de su passkey, resuelve incidencias frecuentes y detecta a quienes no pueden migrar por motivos técnicos o de accesibilidad, proponiendo una excepción documentada. La retirada de métodos de la política la aprueba el equipo de identidad.

### E3.3 Pasos para hacerlo realidad

**Fase 1. Preparar la directiva de métodos**

1. En Authentication methods, habilitar Passkey (FIDO2) para un grupo piloto, permitiendo passkeys en Microsoft Authenticator y, si se usan llaves físicas, restringir por AAGUID.
2. Activar la atestación si la organización exige modelos concretos de llave.
3. Comprobar que Microsoft Authenticator está en versión compatible en los dispositivos gestionados (Intune).

**Fase 2. Línea base**

1. Runbook Get-WeakMethods: Get-MgReportAuthenticationMethodUserRegistrationDetail -All y leer methodsRegistered.
2. Contar usuarios con solo SMS o llamada, con Authenticator y con passkey; guardar la foto semanal en una tabla de Storage.
3. Identificar primero a los administradores y a los usuarios de alto riesgo para la primera ola.

**Fase 3. Despliegue por oleadas**

1. Crear los grupos Passkey-Piloto, Passkey-Ola1 y Passkey-Ola2.
2. Añadir miembros con New-MgGroupMember a partir del inventario (piloto con TI, ola 1 con administradores, ola 2 con el resto).
3. Dirigir la campaña de registro a cada grupo con passkey como método solicitado.
4. Crear una fuerza de autenticación personalizada resistente a phishing y una directiva de acceso condicional que la exija primero en modo solo informe y después activa.

**Fase 4. Retirada de métodos débiles**

1. Cuando una ola tenga más del 95 % registrado, excluir su grupo de los métodos SMS y llamada de voz en la directiva de métodos.
2. Avisar con dos semanas de antelación por correo a los afectados que aún no tengan passkey.
3. Revisar las peticiones al soporte tras cada retirada.

**Fase 5. Medición y capa de agente**

1. Informe semanal de evolución enviado al responsable de identidad.
2. Agente que detecta usuarios atascados (campaña aplazada varias veces) y les envía instrucciones personalizadas o propone una sesión con soporte.

### E3.4 Qué se necesita

- Rol Authentication Policy Administrator.
- Graph: Policy.ReadWrite.AuthenticationMethod, AuditLog.Read.All, GroupMember.ReadWrite.All.
- Llaves FIDO2 para quien no pueda usar el móvil.
- Licencia: Free para los métodos; P1 para el acceso condicional.

### E3.5 Problema

SMS y llamada de voz siguen siendo métodos muy extendidos porque son cómodos, pero son vulnerables a la duplicación de SIM y a los kits de phishing que interceptan el código y la sesión. Hoy los ataques que superan el MFA usan precisamente esa debilidad. Migrar a métodos resistentes a phishing es una prioridad de seguridad, pero hacerlo a mano, usuario a usuario, es inabarcable.

### E3.6 Solución propuesta

1. Medir cada semana qué usuarios tienen SMS o voz como único método o como método predeterminado.
2. Definir oleadas: administradores, directivos, personal de oficina y, al final, colectivos con dificultades.
3. Enviar a cada oleada una invitación con instrucciones para registrar una passkey (en Authenticator, en el equipo o en una llave FIDO2).
4. Medir el avance y recordar a quienes no han migrado.
5. Cuando una oleada supera un umbral acordado, retirar SMS y voz de la política de métodos para ese grupo.
6. Gestionar excepciones documentadas para quien no pueda migrar.

### E3.7 Automatización frente a agentización

Medir, invitar y recordar es automatización (nivel 2). El agente aporta en el nivel 3: planifica las oleadas por riesgo y dificultad, redacta comunicaciones adaptadas, acompaña a cada usuario en el registro y propone excepciones razonadas. Retirar métodos de la política es una decisión que aprueba el equipo de identidad.

### E3.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `AuditLog.Read.All` y `UserAuthenticationMethod.Read.All` (aplicación) | Métodos registrados por usuario | Medir la dependencia de métodos débiles |
| `Policy.ReadWrite.AuthenticationMethod` (aplicación), en identidad separada | Ajustar la política de métodos por grupo | Retirar SMS y voz |
| Licencia de Entra ID | Free para passkeys; P1 para informes y para exigir fuerza de autenticación con acceso condicional | Según el alcance |

### E3.9 Riesgos

- **Usuarios bloqueados** al retirar SMS antes de que registren otro método. Mitigación: retirar solo a quien ya tiene un método alternativo.
- **Dispositivos que no admiten passkeys**. Mitigación: Authenticator con notificación y coincidencia de número como paso intermedio.
- **Accesibilidad**. Mitigación: excepciones documentadas y métodos alternativos adaptados.

### E3.10 Valor

- Protección real contra el phishing que roba sesiones, la amenaza más frecuente hoy.
- Menos dependencia de los SMS, con su coste y su fragilidad.
- Paso firme hacia una organización sin contraseñas.

## E4. Iniciativa: Ubicaciones con nombre y rangos IP (n.º 28 del catálogo)

Una revisión mensual compara las ubicaciones con nombre del acceso condicional con los inicios de sesión reales y con el inventario de red, y una alerta avisa de cualquier cambio en ellas.

### E4.1 Qué hace y para qué sirve

Las ubicaciones con nombre (rangos IP de oficinas, VPN, países) se usan en el acceso condicional para confiar más en unas redes que en otras. La iniciativa compara cada mes esos rangos con los inicios de sesión reales y con el inventario de red: rangos marcados como de confianza que ya no aparecen, oficinas nuevas que no están dadas de alta y rangos demasiado amplios. También alerta ante cualquier cambio en las ubicaciones. Sirve porque un rango de confianza obsoleto puede acabar asignado a otra empresa, y una política que confía en él dejaría entrar con menos controles a quien no debe.

### E4.2 Cómo se podría agentizar

El agente cruza las direcciones IP de los inicios de sesión con información pública de registro y con el inventario de red de la empresa, y explica cada hallazgo («este rango marcado como oficina de Valencia pertenece ahora a un proveedor de alojamiento y no ha tenido inicios de sesión propios en seis meses»). Propone el cambio en la ubicación y el efecto que tendría en cada política de acceso condicional, para que el equipo lo apruebe.

### E4.3 Pasos para hacerlo realidad

**Fase 1. Fuente de verdad**

1. Acordar con redes la fuente de las IP de salida de cada sede: IPAM o un CSV en un repositorio Git (sede, rango CIDR, responsable, fecha).
2. Proteger la rama principal del repositorio y exigir revisión de redes en cada cambio.

**Fase 2. Comparación diaria**

1. Conceder Policy.Read.All a la identidad administrada (sección Plataforma base).
2. Runbook Test-NamedLocations: Get-MgIdentityConditionalAccessNamedLocation -All y leer ipRanges de cada ubicación de tipo IP.
3. Comparar con la fuente de verdad: rangos que faltan, rangos que sobran y rangos marcados como de confianza.
4. Marcar rangos demasiado amplios (prefijo /16 o menor) y ubicaciones que ninguna directiva usa (cruzar con Get-MgIdentityConditionalAccessPolicy).

**Fase 3. Detección de IP no registradas**

1. Consulta KQL en SigninLogs: IP de inicios de sesión correctos de usuarios de una sede, con alto volumen, que no están en ninguna ubicación con nombre.
2. Incluirlas en el informe como candidatas a alta, para que redes confirme.

**Fase 4. Cambio controlado**

1. El runbook genera un pull request en el repositorio con la propuesta de cambio.
2. Al aprobarse, un segundo runbook con Policy.ReadWrite.ConditionalAccess aplica el cambio con Update-MgIdentityConditionalAccessNamedLocation.
3. Guardar copia previa en el blob de la iniciativa E1 y registrar el cambio.

**Fase 5. Capa de agente**

1. El agente resume cada propuesta en lenguaje claro (qué cambia, por qué y qué directivas afecta) para que el aprobador decida rápido.

### E4.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: Policy.Read.All; Policy.ReadWrite.ConditionalAccess para aplicar.
- Log Analytics workspace con la configuración de diagnóstico de Entra enviando AuditLogs y SignInLogs (exige P1; coste por GB ingerido).
- Repositorio Git con el inventario de IP.
- Licencia: P1.

### E4.5 Problema

Las ubicaciones con nombre definen qué redes son de confianza (oficinas, VPN) y qué países se bloquean, y las políticas de acceso condicional se apoyan en ellas para pedir más o menos controles. Se configuran una vez y se olvidan: una oficina cierra y su rango sigue marcado como de confianza, una sede nueva no se da de alta, alguien añade un rango demasiado amplio para resolver una incidencia. Un rango de confianza obsoleto puede acabar en manos de otra organización.

### E4.6 Solución propuesta

1. Exportar cada día las ubicaciones con nombre y alertar de cualquier cambio, con su autor.
2. Cada mes, contar los inicios de sesión correctos desde cada rango de confianza.
3. Señalar los rangos sin actividad, los rangos demasiado amplios y las direcciones IP con mucha actividad corporativa que no están en ninguna ubicación.
4. Contrastar con el inventario de red y con los responsables de comunicaciones.
5. Proponer los cambios y su efecto en cada política de acceso condicional.

### E4.7 Automatización frente a agentización

La exportación, la alerta y el recuento son automatización (nivel 1 y 2). El agente aporta en el nivel 3: consulta el registro público de cada rango para saber a quién pertenece hoy, explica cada hallazgo y calcula qué políticas cambiarían de comportamiento con la corrección propuesta. El cambio lo aprueba el equipo de identidad.

### E4.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `Policy.Read.All` (aplicación) | Ubicaciones con nombre y políticas que las usan | Exportar y comparar |
| `AuditLog.Read.All` (aplicación) | Inicios de sesión y auditoría | Actividad real y autor de los cambios |
| Licencia de Entra ID | P1 | Requisito del acceso condicional |

### E4.9 Riesgos

- **Retirar un rango que sí se usa** (por ejemplo, una VPN de contingencia). Mitigación: confirmar con comunicaciones antes de cada cambio.
- **IP dinámicas** en oficinas pequeñas. Mitigación: preferir dispositivos conformes sobre ubicaciones como criterio de confianza.
- **Exceso de confianza en la red** en un modelo Zero Trust. Mitigación: usar las ubicaciones como señal adicional, no como única condición.

### E4.10 Valor

- Las políticas confían solo en redes que siguen siendo de la empresa.
- Ningún cambio en las redes de confianza pasa desapercibido.
- Políticas más simples y predecibles.

## E5. Iniciativa: Restablecimiento verificado de MFA por soporte (n.º 29 del catálogo)

Un flujo guiado sustituye el restablecimiento manual de MFA: verifica la identidad del usuario con un método fiable, emite un Temporary Access Pass de un solo uso y comprueba que registra un método nuevo.

### E5.1 Qué hace y para qué sirve

Cuando un usuario pierde su móvil o su método de MFA, llama al soporte, que debe verificar su identidad antes de ayudarle a registrar uno nuevo. La iniciativa sustituye ese proceso manual por uno guiado: verificación de la identidad con un método fiable (videollamada con el manager, Verified ID o preguntas basadas en datos de RR. HH.), emisión de un Temporary Access Pass de un solo uso y comprobación posterior de que el usuario ha registrado un método nuevo. Sirve para resolver en minutos una de las llamadas más frecuentes y para cerrar la puerta a la ingeniería social, porque los atacantes llaman al soporte haciéndose pasar por empleados.

### E5.2 Cómo se podría agentizar

El agente atiende la solicitud por chat o por teléfono, guía la verificación de identidad según el procedimiento y, si la verificación es correcta, prepara el TAP para que el técnico o el propio flujo lo emita. Detecta patrones sospechosos, como varias solicitudes para la misma persona en poco tiempo o una solicitud justo después de una alerta de riesgo (iniciativa 10), y en ese caso la escala a seguridad en lugar de continuar.

### E5.3 Pasos para hacerlo realidad

**Fase 1. Preparar los métodos**

1. Habilitar Temporary Access Pass en la directiva de métodos: vida por defecto de 60 minutos, máximo de 8 horas y uso único.
2. Conceder a la identidad administrada UserAuthenticationMethod.ReadWrite.All con New-MgServicePrincipalAppRoleAssignment.
3. Crear el grupo de exclusión con administradores y cuentas privilegiadas: para ellos el proceso sigue siendo manual.

**Fase 2. Verificación de identidad**

1. Configurar Microsoft Entra Verified ID con Face Check, o bien un flujo de aprobación del responsable por Teams (Power Automate con aprobaciones).
2. Definir qué evidencia queda registrada: resultado de la verificación, aprobador y hora.

**Fase 3. Runbook de restablecimiento**

1. Runbook Reset-UserMfa con parámetros UserId y TicketId.
2. Comprobar que el usuario no está en el grupo de exclusión; si lo está, parar y avisar.
3. Get-MgUserAuthenticationMethod para listar los métodos actuales y guardarlos en el registro.
4. Borrar solo los métodos perdidos, por ejemplo con Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod o Remove-MgUserAuthenticationPhoneMethod.
5. Crear el TAP con New-MgUserAuthenticationTemporaryAccessPassMethod (LifetimeInMinutes 60, IsUsableOnce $true).
6. Revocar las sesiones con Revoke-MgUserSignInSession.

**Fase 4. Entrega y registro**

1. Entregar el TAP por un canal seguro (al responsable verificado o en el puesto de soporte), nunca por el mismo canal que lo pidió.
2. Registrar todo en el ticket y en Log Analytics.
3. Alerta si un mismo usuario pide más de dos restablecimientos en 30 días.

**Fase 5. Capa de agente**

1. Agente de Copilot Studio para soporte: recoge la petición, lanza la verificación de identidad y, si es correcta, llama al runbook mediante un webhook o un flujo de Power Automate.
2. Pruebas en el tenant de pruebas con usuarios ficticios antes de abrirlo a todos.

### E5.4 Qué se necesita

- Automation Account (PowerShell 7.4) con identidad administrada de sistema.
- Graph: UserAuthenticationMethod.ReadWrite.All (permiso muy sensible: acotar el runbook a usuarios no administradores).
- Verified ID configurado; Face Check se paga por verificación.
- Copilot Studio.
- Licencia: Free para TAP; coste aparte de Face Check y Copilot Studio.

### E5.5 Problema

Perder o cambiar de móvil es una de las causas más frecuentes de llamada al soporte. El técnico tiene que verificar que quien llama es quien dice ser, a menudo con preguntas poco fiables, y después borrar los métodos antiguos o generar un acceso temporal. Es lento, depende de la persona que atiende y es justo la puerta que usan los atacantes de ingeniería social: llamar al soporte haciéndose pasar por un empleado para que les registren su propio móvil.

### E5.6 Solución propuesta

1. Definir un procedimiento de verificación de identidad por niveles: videollamada con el manager, Microsoft Entra Verified ID con comprobación facial o validación presencial.
2. Exponer el flujo como formulario o chat para el soporte y, en su caso, para el propio usuario desde otro dispositivo.
3. Tras una verificación correcta, emitir un TAP de un solo uso con validez corta.
4. Comprobar a las pocas horas que el usuario ha registrado un método nuevo y retirar los antiguos.
5. Registrar cada restablecimiento con el método de verificación usado.
6. Alertar si hay restablecimientos repetidos para la misma persona o tras una alerta de riesgo.

### E5.7 Automatización frente a agentización

La emisión del TAP y las comprobaciones son automatización (nivel 2 y 4 tras una verificación correcta). El agente atiende la solicitud y guía la verificación (nivel 3), pero no decide por sí solo que la identidad está verificada: eso lo hace el método de verificación o el técnico. Su valor está en detectar patrones sospechosos y escalarlos a seguridad.

### E5.8 Permisos y licencias

| Elemento | Detalle | Motivo |
| --- | --- | --- |
| `UserAuthenticationMethod.ReadWrite.All` (aplicación), en identidad separada | Emitir el TAP y retirar métodos antiguos | Restablecimiento |
| Rol Authentication Administrator | Para los técnicos que intervienen manualmente | Requisito de Microsoft |
| `IdentityRiskyUser.Read.All` (aplicación) | Comprobar si hay riesgo activo | Detectar ingeniería social |
| Microsoft Entra Verified ID | Coste por verificación facial si se usa | Verificación robusta |
| Licencia de Entra ID | Free para el TAP; P2 para la señal de riesgo | Según el alcance |

### E5.9 Riesgos

- **Ingeniería social** que supere una verificación débil. Mitigación: verificación por niveles y nunca solo con datos que un atacante pueda conocer.
- **Permiso muy sensible** en la identidad del flujo. Mitigación: excluir cuentas privilegiadas del flujo automático.
- **Usuarios sin manager disponible**. Mitigación: verificación alternativa presencial.

### E5.10 Valor

- Restablecimientos en minutos y con un procedimiento homogéneo.
- Defensa directa contra la ingeniería social al soporte.
- Menos carga para el soporte en una de sus tareas más repetitivas.


---

[Volver al inicio](../README.md)

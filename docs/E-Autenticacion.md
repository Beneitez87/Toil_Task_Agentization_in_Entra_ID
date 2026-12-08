# E. Autenticación y acceso condicional

La autenticación es la primera barrera del tenant y también la mayor fuente de llamadas al soporte. Estas cinco iniciativas refuerzan los métodos de autenticación, mantienen al día las políticas y quitan al soporte el trabajo repetitivo de los restablecimientos.

## E1. Iniciativa: Acceso condicional (n.º 4 del catálogo)

Tres piezas cubren el acceso condicional: una alerta ante cualquier cambio de política, el agente de optimización de Microsoft para detectar huecos de cobertura, y un agente de triaje que explica al soporte por qué se bloqueó un inicio de sesión.

### E1.1 Qué hace y para qué sirve

Combina tres piezas. La primera es una alerta: cada hora se revisan los registros de auditoría y, si alguien ha creado, modificado o borrado una política de acceso condicional, el equipo recibe quién lo hizo y qué cambió, con el antes y el después; además se guarda una copia de cada política para poder revertirla. La segunda es el agente de optimización de Microsoft, que cada día busca usuarios, aplicaciones e identidades de agentes nuevos sin cobertura y propone políticas. La tercera es un asistente para soporte que explica por qué se bloqueó un inicio de sesión. Sirve para que la puerta principal del tenant no cambie sin control y para resolver antes las incidencias de «no puedo entrar».

### E1.2 Cómo se podría agentizar

Es la iniciativa más agentizada. El agente de optimización de Microsoft ya funciona como un agente: analiza la configuración, compara con buenas prácticas de Zero Trust y propone políticas nuevas en modo solo informe, sin tocar las existentes sin aprobación. El agente de triaje, construido en Copilot Studio o similar, recibe del técnico de soporte un usuario y una hora, lee los registros de inicio de sesión, identifica la política que lo bloqueó y explica la causa y la solución en lenguaje llano («el dispositivo no está marcado como conforme en Intune; pida al usuario que sincronice el equipo»). Además, un agente puede revisar cada cambio de política detectado y valorar si debilita la seguridad.

### E1.3 Pasos para hacerlo realidad

1. Copia: Automation Account (PowerShell 7.4) con identidad administrada de sistema; Get-MgIdentityConditionalAccessPolicy -All exportado con ConvertTo-Json -Depth 10 a un blob con versionado (o a Git).
2. Alerta: AuditLogs en Log Analytics con OperationName Add, Update o Delete conditional access policy; regla de alerta con el actor y el cambio.
3. Análisis de huecos: exclusiones amplias, directivas en solo informe más de 30 días, referencias a grupos o usuarios borrados, aplicaciones sin cubrir.
4. Validación de cambios: herramienta What If del portal antes de publicar.
5. Capa de agente: activar el agente de optimización de acceso condicional (Security Copilot) en Entra; revisa directivas y propone cambios que un administrador aprueba.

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

1. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Conceder los permisos de Graph a la identidad administrada con New-MgServicePrincipalAppRoleAssignment (lo hace un Privileged Role Administrator activado por PIM): AuditLog.Read.All y User.Read.All.
2. Get-MgReportAuthenticationMethodUserRegistrationDetail -All; quedarse con isMfaRegistered false, usuarios miembros y habilitados.
3. Activar la campaña de registro nativa (Authentication methods, Registration campaign) con Update-MgPolicyAuthenticationMethodPolicy (registrationEnforcement).
4. Correo semanal al usuario y, a las dos semanas, a su responsable.
5. Directiva de acceso condicional para registrar información de seguridad solo desde ubicaciones de confianza o con Temporary Access Pass.
6. Capa de agente: atiende dudas de registro por Teams.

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

1. Habilitar passkeys (FIDO2), incluidas las de Microsoft Authenticator, en la directiva de métodos de autenticación para un grupo piloto.
2. Informe de usuarios con SMS o llamada: Get-MgReportAuthenticationMethodUserRegistrationDetail, campo methodsRegistered.
3. Oleadas por grupos (piloto, ola 1, ola 2); añadir miembros con New-MgGroupMember.
4. Campaña de registro dirigida a cada ola y directiva de acceso condicional con fuerza de autenticación resistente a phishing.
5. Quitar SMS y llamada a los grupos migrados (excluirlos en la configuración del método) y medir la evolución semanal.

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

1. Fuente de verdad: IPAM o un CSV en Git con las IP de salida de cada sede.
2. Automation Account (PowerShell 7.4) con identidad administrada de sistema; Get-MgIdentityConditionalAccessNamedLocation y comparar ipRanges con la fuente de verdad.
3. Detectar rangos de confianza demasiado amplios (/8, /16), ubicaciones que ninguna directiva usa e IP de sedes que aparecen en SigninLogs y no están dadas de alta.
4. Proponer el cambio como pull request; al aprobarlo, aplicarlo con Update-MgIdentityConditionalAccessNamedLocation.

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

1. Habilitar Temporary Access Pass en la directiva de métodos (vida corta, un solo uso).
2. Verificación de identidad: Microsoft Entra Verified ID con Face Check, o aprobación del responsable por Teams.
3. Agente de Copilot Studio para soporte: recoge la petición, lanza la verificación y, si es correcta, llama al runbook.
4. Runbook: Get-MgUserAuthenticationMethod; borrar los métodos perdidos (por ejemplo, Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod); crear TAP con New-MgUserAuthenticationTemporaryAccessPassMethod (LifetimeInMinutes 60, IsUsableOnce).
5. Entregar el TAP por canal seguro y registrar todo; excluir administradores, que siguen un proceso manual.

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

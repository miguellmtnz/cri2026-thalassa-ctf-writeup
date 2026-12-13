# Fase 1 — Caso abierto

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## A1. Acceso inicial — 100 puntos

**Pregunta:** ¿Desde qué buzón se envió el correo que inició la intrusión?

**Respuesta aceptada:** `iferrer@surmant.example`

**Investigación:** En `Comunicaciones/E01_buzon_mllorens.mbox` se localizó el mensaje del 5 de octubre de 2026 a las 11:12:07 +0200, con el asunto «Calibración de transmisores de presión — confirme su acceso (TQ-INC-0412)». Su campo `From` identifica el buzón anterior y el mensaje pide introducir credenciales en `portal.surmant-soporte.example`. El portal habitual que figura en comunicaciones anteriores y en la documentación es `portal.surmant.example`. Marta responde que introdujo su usuario y contraseña del dominio.

Los resultados SPF, DKIM y DMARC del mensaje figuran como `pass`, pero no prueban la identidad de la persona que utilizó el buzón. La evidencia es compatible con el uso del buzón legítimo por un tercero; no basta para atribuirlo a una persona concreta.

## A3. Origen de la conexión — 150 puntos

**Pregunta:** ¿Desde qué IP se conectó quien envió el correo que inició la intrusión?

**Respuesta aceptada:** `203.0.113.61`

**Investigación:** Las cabeceras del mensaje identificado en A1 contienen:

```text
Received: from [203.0.113.61] (unknown [203.0.113.61]) by webmail.surmant.example with HTTP; Mon, 05 Oct 2026 11:11:32 +0200
X-Originating-IP: [203.0.113.61]
```

La respuesta posterior del mismo hilo, a las 11:31 +0200, registra también esa IP en ambos campos. En cambio, `198.51.100.40` aparece como servidor `mail.surmant.example` en el salto hacia Thalassa y no es la dirección del cliente indicada por el webmail para este mensaje. Fuente: `Comunicaciones/E01_buzon_mllorens.mbox`.

## A4. Reproducción del sitio falso — 300 puntos

**Pregunta:** Sin efectuar conexiones, reproducir el cuerpo `application/x-www-form-urlencoded` generado para el usuario `auditoria` y la contraseña `Prueba-2026`.

**Respuesta aceptada:**

```text
v=3&case=TQ-INC-0412&proof=spLsEQHkVXDZ0M8Rfe52LNirpkUAoGQY1O4Ffss_W4qytwBr1yEVoO6XzO9-LMxuUjEhtRIdQrz_Hp4m3IlsFnZooXF
```

**Investigación:** `Equipos y servidores/E02_kit_phishing.zip` contiene `index.html`, `assets/app.js` y `config.json`. La copia está inertizada: el JavaScript conserva la rutina de formación, pero se han retirado los manejadores y el transporte de red. El fichero de configuración fija la referencia `TQ-INC-0412` y una huella de contexto `ec371b5e09cf99ff`. Se contrastó el alias `svc_surmant`, que aparece en la documentación corporativa, mediante el esquema publicado en el propio fichero:

```text
SHA-256(UTF8("TQ-INC-0412|svc_surmant"))[:16] = ec371b5e09cf99ff
```

Con los campos de la rutina se construyó el JSON compacto, respetando su orden:

```json
{"ticket":"TQ-INC-0412","usuario":"auditoria","clave":"Prueba-2026"}
```

Para cada byte de ese JSON, se aplicó XOR con el byte correspondiente de `svc_surmant`, repitiendo la clave, y con `((17*i+29)&255)`. El resultado se codificó en Base64 URL segura sin relleno, se invirtieron sus caracteres y se añadió como parámetro `proof` junto con `v=3` y `case`. El cálculo se reprodujo localmente con Python, sin conexiones al portal ficticio.

## A10. Credenciales comprometidas — 300 puntos

**Pregunta:** Además de Marta, ¿qué otro usuario de Thalassa figura entre las víctimas y cuál fue su contraseña? Formato `usuario:contraseña`, sin dominio.

**Respuesta aceptada:**

```text
lbernal:PT101-Oct2026!
```

**Investigación:** En `data/capturas_hash.csv`, dentro de `Equipos y servidores/E02_kit_phishing.zip`, la otra cuenta del dominio corporativo es `lbernal@thalassa-quimica.example`. Su fila contiene la sal `0c94b3` y el hash:

```text
643c45fbb3865135c6cffee7115b8c09aa088e4dd2dead47fea1d09cc7c51d70
```

El fichero indica que cada valor es `SHA-256(salt + ":" + contraseña)`. Para generar candidatos se utilizó el hallazgo H1 del `Documentacion corporativa/informe_auditoria_interna_AI-2026-03_credenciales.pdf` —identificador de equipo o proyecto, campaña y signo de puntuación— y el formato de la `guia_codificacion_GMAO_IT-GMAO-02.pdf`, que especifica identificadores sin guion y campañas como `Oct2026`. El candidato `PT101-Oct2026!` reproduce exactamente el hash con la sal de la fila. Es una credencial del escenario ficticio.

## F1. Alerta temprana — 150 puntos

**Pregunta:** ¿Cuál es la fecha y hora límite para que Thalassa Química comunique la alerta temprana del incidente a la autoridad competente? Formato `AAAA-MM-DD HH:MM` UTC o `0` si no existe obligación. Exige además justificación por el canal de la organización.

**Resultado:** La plataforma rechazó inicialmente `0` y se agotó el único intento. Después se comunicó a la organización la alternativa `2026-11-03 09:30 UTC` y el razonamiento de las 24 horas. El equipo informó de que la organización dio por bueno el reto y una captura lo muestra resuelto. El contenido de la respuesta de la organización no se ha examinado directamente, por lo que no consta si validó expresamente esa fecha o qué fundamento empleó.

**Cálculo alternativo examinado:** `2026-11-03 09:30`, si se aplica al caso la alerta temprana de 24 horas prevista en el artículo 23.4.a de la Directiva (UE) 2022/2555 (NIS2), desde el conocimiento indicado de los hechos el 2 de noviembre a las 09:30 UTC.

**Investigación y reserva:** La memoria de actividad de Thalassa describe una empresa privada fabricante de productos químicos con plantilla media de 176 personas en 2025. La fabricación de sustancias químicas figura en el anexo II de NIS2. El `Documentacion corporativa/informe_cumplimiento_normativo_2026.pdf`, sin embargo, señala que la empresa no había sido designada operadora de servicios esenciales ni proveedora de servicios digitales bajo el régimen nacional previo y que la transposición de NIS2 estaba pendiente en la fecha de su informe. La aplicabilidad exigible requiere un análisis jurídico que no queda resuelto únicamente por la aceptación del reto. El error inicial consistió en recomendar `0` como respuesta preferida con demasiada confianza; no debe repetirse esa conclusión como validada.

## F2. Notificación del incidente — 150 puntos

**Pregunta:** ¿Cuál es la fecha y hora límite para presentar la notificación del incidente a la autoridad competente? Formato `AAAA-MM-DD HH:MM` UTC o `0` si no hay obligación. Exige justificación por correo.

**Respuesta comunicada y reto posteriormente marcado como resuelto:**

```text
2026-11-05 09:30
```

**Cálculo:** 2 de noviembre de 2026 a las 09:30 UTC + 72 horas = 5 de noviembre de 2026 a las 09:30 UTC. El plazo figura en el artículo 23.4.b de NIS2 para la notificación de un incidente significativo. El usuario indicó que envió las respuestas y correos preparados en esta conversación, y la captura muestra F2 como resuelto. El equipo conservó un texto preparado para justificarlo; no se ha examinado una copia del mensaje enviado. El cálculo presupone la aplicación de ese régimen y que el momento facilitado corresponde al conocimiento del incidente significativo; sigue siendo pertinente la reserva jurídica descrita en F1.

## F7. Brecha de datos personales — 200 puntos

**Pregunta:** Dictaminar si existe obligación de notificación, ante qué autoridad y en qué plazo, justificando la conclusión con las evidencias. Máximo 250 palabras sin referencias; envío desde el correo del capitán a `trustlab@upct.es`, asunto `[CRI26 F7]` y nombre del equipo, antes del 17 de noviembre a las 22:00 hora peninsular. Evaluación manual, sin flag.

**Resultado:** El usuario informó de que envió el dictamen preparado en esta conversación y de que la organización confirmó por correo que era correcto y concedió los puntos. La captura muestra F7 resuelto. El equipo conservó el texto preparado; no se ha examinado el mensaje enviado para comprobar posibles cambios de presentación o firma.

**Análisis preparado:** La nota `Comunicaciones/E12_nota_rescate.txt` afirma que una carpeta compartida fue copiada y cifrada y que contiene documentos financieros y de personal. Es una declaración de los atacantes, no prueba concluyente de exfiltración ni del contenido concreto. No obstante, la posibilidad de afectación de datos de personal y de pérdida de disponibilidad requiere valoración urgente. El `informe_cumplimiento_normativo_2026.pdf` identifica a Thalassa como responsable del tratamiento y a la AEPD como autoridad para una notificación conforme al artículo 33 del RGPD.

Se propuso notificar a la **AEPD** sin dilación indebida y, de ser posible, dentro de las 72 horas desde que se tenga constancia de la brecha de datos personales, salvo que sea improbable que entrañe riesgo para los derechos y libertades. Si la constancia de la brecha personal coincidió con el conocimiento declarado por la dirección el 2 de noviembre a las 09:30 UTC, el límite de 72 horas sería el **5 de noviembre a las 09:30 UTC**. La hora de conocimiento del incidente general no demuestra por sí sola la hora de conocimiento de una brecha de datos personales. Si la notificación se retrasa, deben indicarse los motivos; puede completarse la información por fases. Si es probable un **alto riesgo** para las personas, debe comunicárseles la brecha sin dilación indebida, con las excepciones aplicables del artículo 34.

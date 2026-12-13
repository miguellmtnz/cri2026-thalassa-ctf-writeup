# Fase 6 — Inteligencia y atribución

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## A8. El buzón del técnico — 300 puntos

**Pregunta:** El aviso del CERT dice que el actor entró en el buzón del técnico de SurMant con una contraseña que este reutilizaba en servicios personales. Con las páginas públicas guardadas (E15), ¿qué contraseña era? Formato: la contraseña tal cual (distingue mayúsculas).

**Respuesta aceptada:** `Rayo1982`.

**Evidencias y resolución:** E13, sección 2, indica que el compromiso del buzón se produjo con una contraseña reutilizada en servicios personales expuestos en filtraciones. En `Inteligencia y fuentes externas/E15_paginas_publicas.zip`, `surmant.example/equipo.html` identifica a Iván Ferrer Ros y su buzón `iferrer@surmant.example`; `rizoma.example/ivanferrer82.html` vincula a Iván con `ivanferrer82`, su correo personal y Rayo. El volcado `pastes.example/p/7f3a9c.html` incluye `ivanferrer82:ivanferrer82@correo.example:58414495b0338ef8cfb2fbee9a2c8f2c` y describe el último campo como MD5 de la contraseña. El MD5 calculado localmente de `Rayo1982` coincide exactamente. La reutilización en el buzón se sustenta en E13 y en el enunciado; el hash por sí solo demuestra la coincidencia con el volcado del foro.

## D5. Bandera falsa — 350 puntos

**Pregunta:** Hay dos notas firmadas por MAREA NEGRA: la encontrada junto a los ficheros cifrados de FS01 (E12) y la que apareció en la pantalla de la HMI (E22). Con la ayuda del aviso del CERT, determina cuál de las dos es auténtica y responde con su identificador de víctima. Formato: identificador tal como aparece en la nota.

**Respuesta aceptada:** `TQ-8831-MN`.

**Evidencias y resolución:** `Comunicaciones/E12_nota_rescate.txt` identifica a la víctima como `TQ-8831-MN`, menciona ficheros `.mn` y la dirección de contacto indicada por el CERT. `Sistemas industriales/E22_nota_HMI01.txt` contiene la nota mostrada en la HMI con el identificador `TQ-1101-MN`. Según `Inteligencia y fuentes externas/E13_aviso_CERT-IND_AS-2026-118.pdf`, sección 5, las notas auténticas cumplen el formato `XX-NNNN-MN`, tienen una suma de las cuatro cifras múltiplo de cinco y acompañan a archivos `.mn`; las imitaciones aparecen en pantallas de operación. Para E12, 8+8+3+1 = 20; para E22, 1+1+0+1 = 3. Por esos indicadores, E12 es la auténtica y E22 la imitación.

## F4. Atribución — 300 puntos

**Pregunta:** La dirección necesita una respuesta antes de las 12:00: ¿qué actor saboteó el reactor R1? Formato: nombre del actor.

**Respuesta aceptada:** `SALITRE`.

**Evidencias y resolución:** El aviso E13, secciones 3 y 7, relaciona la manipulación del programa del controlador y el disparo de seguridad con la campaña de SALITRE. El CERT atribuye esa actividad a SALITRE con **confianza media-alta** y distingue al grupo MAREA NEGRA, responsable de cifrado de ficheros en paralelo, al que no atribuye la actividad de control. La nota falsa E22 y su contraste con E12 apoyan que la firma en la HMI no basta para atribuir el sabotaje. La conclusión sobre la autoría conserva el nivel de confianza del CERT.

## A11. La imagen del foro — 300 puntos

**Pregunta:** El actor usa un alias en un foro público para coordinarse. Una imagen que publicó esconde un mensaje: ¿qué flag contiene? Formato: `TQ{...}`.

**Respuesta aceptada:** `TQ{6b213236864bc970}`.

**Evidencias y resolución:** E13, sección 6, relaciona el alias `brisa_salada` con el actor y la coordinación mediante imágenes. Dentro de E15, `foro.darkmarina.example/hilo-918.html` muestra que ese alias publicó `img/bahia.png` el 2 de noviembre; `puerto.png` fue publicada por otro usuario. Se extrajeron localmente los bits menos significativos de los canales RGB de `bahia.png`, en orden, agrupados en bytes de bit más significativo primero. Los cuatro primeros bytes codifican la longitud `183`; a continuación aparece el mensaje:

> `TQ{6b213236864bc970} | op c-0412-b cerrada el 01/11. c-0533-b en preparacion: mismo pretexto (ticket de calibracion), mismo portal, mismo tecnico. Buzon del tecnico sigue abierto. -S.`

La flag es la primera cadena del mensaje. No se accedió al foro real: se usó la copia del expediente.

## A9. El siguiente — 350 puntos

**Pregunta:** ¿Qué otro cliente de SurMant está en el punto de mira del actor? Formato: nombre de la empresa.

**Respuesta aceptada:** `Cementos del Mediterráneo`.

**Evidencias y resolución:** El mensaje oculto de A11 indica que la operación `c-0533-b` está en preparación y que utilizará un ticket de calibración como pretexto. En E15, `rizoma.example/ivanferrer82.html` anuncia una campaña para Cementos del Mediterráneo con referencia `CM-INC-0533`; `surmant.example/noticias.html` y `surmant.example/clientes.html` confirman el contrato de calibración y la relación como cliente. El aviso E13 recoge además el dominio `cal-0533.surmant-soporte.example`, registrado el 30 de octubre y sin resoluciones observadas en el momento del aviso. La coincidencia de referencia y pretexto sustenta la identificación del siguiente objetivo; el dominio sin resoluciones no demuestra por sí solo que el ataque se ejecutara.

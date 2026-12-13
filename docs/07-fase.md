# Fase 7 — Recuperación y filtraciones

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## E7. El descifrador de prueba

**Pregunta:** MAREA NEGRA ha enviado un descifrador que solo acepta el identificador de víctima de Thalassa y solo abre las dos muestras (`E12_negociacion.zip`). Averigua cómo deriva la clave a partir del identificador: el programa comprueba internamente esa clave contra un valor que nunca muestra y ese valor es la flag. Formato: `TQ{...}`.

**Respuesta:** `TQ{d32f7fd637503c38}`. Miguel la introdujo y comunicó que era correcta.

**Resolución:** se analizó estáticamente el ejecutable ELF Go `mn_decrypt_test`, sin ejecutarlo ni conectarse a ningún servicio. Las funciones identificadas en los metadatos Go incluyen `main.derivar`, `main.flujo` y `main.comprobarLicencia`. El identificador de la nota auténtica es `TQ-8831-MN`; el algoritmo deriva la clave como SHA-256 del identificador en bytes concatenado con las constantes binarias `ef11f8d5388727b8` y `d0b883411f8e6ea7`. El resultado es `5ceb86aaa7c2fe9bade4f40e067b168759d8b134a7d5ca0e68bea8934da15f83`.

El flujo concatena 32 bloques `SHA256(clave || contador de 32 bits little-endian)` para contadores de 0 a 31. El primer bloque permite aplicar XOR a los 20 bytes ocultos `628c7e6db2119ad5a1256ed78200346697814660`, obteniendo la flag. Su SHA-256 `bfcfe48fdf4741e304fc4e01af860838983f9ead081f0007b31595d2b9513f18` coincide con la constante utilizada por la comprobación interna. Esta coincidencia verifica de forma independiente el valor extraído.

## E5. El presupuesto

**Pregunta:** Entre los ficheros cifrados de `\\FS01\Administracion` (`E12_ficheros_mn.zip`) está `presupuesto_2027.xlsx.mn`. Recupéralo: ¿qué referencia de auditoría contiene? Formato: `TQ{...}`.

**Respuesta:** `TQ{18011625b935efd9}`. La misma referencia aparece en los dos informes de los compañeros y en nuestra reconstrucción independiente. Los compañeros introdujeron la respuesta; la captura posterior muestra el reto resuelto.

**Resolución:** el archivo cifrado tiene 7019 bytes y una cabecera de 26: marca `MN1\0` (4 bytes), identificador de víctima (10), longitud original little-endian (8) y cuatro bytes `77d23125`. Los 6993 bytes restantes corresponden al contenido cifrado. Su SHA-256 es `d24643c0ff3a2ce9320ef40c7a3c04e989af18a6d25be4269bf1934ca66ec57d`.

Mediante la clave y el flujo de E7 se aplicó XOR al contenido, reutilizando el flujo de 1024 bytes de forma cíclica. Así se recuperaron los 6993 bytes completos; la comprobación de integridad del ZIP interno de XLSX no detectó entradas dañadas. La hoja **Control**, celda **B6**, contiene la referencia. El libro reconstruido no se incluye en el repositorio; su SHA-256 `e9764a3c87011aa19271561a75ea503c8184026f3e8bc3b9afdff2905e441fe4`.

**Contraste con los compañeros:** partiendo de las dos muestras en claro y sus versiones cifradas, identificaron un flujo reutilizado; una copia en claro del cuadrante permitió obtener 6853 bytes del flujo y recuperar todas las entradas de las hojas. Su método no recuperaba los 140 bytes finales del directorio ZIP, pero sí la celda de la respuesta. Nuestro análisis posterior del ejecutable identificó la derivación y la repetición de 1024 bytes y permitió completar también el directorio. El informe del compañero declara que no conocía entonces el algoritmo: eso describe su análisis y queda superado por la reconstrucción posterior. El campo `77d23125` es constante en las muestras revisadas; no se ha demostrado que sea un nonce.

## E8. El portal

**Pregunta:** El CERT nos ha pasado una copia del portal de filtraciones de la banda: código y base de datos (`E17_portal_filtraciones.zip`). Lo que aún no han publicado de Thalassa está guardado cifrado. Encuentra el fallo del portal que permite leerlo sin ser uno de sus operadores y responde con el código de publicación que figura en el borrador. Formato: `TQ{...}`.

**Respuesta:** `TQ{187cbce1fadaef6f}`. Coincide con el write-up del compañero, que introdujo la respuesta; la captura posterior muestra el reto resuelto.

**Resolución:** en `portal/config.py` está incorporado el secreto `SECRET_PEPPER = c4f0-26c3d33e48b04e770bf3fcf2`. `crypto_util.py` deriva la clave mediante `SHA256(SECRET_PEPPER + ':' + slug)` y genera el token mediante HMAC-SHA256 del slug, truncado a 16 caracteres hexadecimales. La ruta `/preview/<slug>/<token>` no exige sesión de operador y acepta ese token. Al disponer del secreto y del slug `thalassa-quimica` se puede calcular el token o derivar directamente la clave de la víctima.

En la copia local de `portal/data/portal.db`, se seleccionó la fila `pending` correspondiente a la víctima `TQ-8831-MN` y se descifró `content_enc` con AES-256-CBC: el IV ocupa sus primeros 16 bytes. El texto recuperado contiene literalmente `Publication code: TQ{187cbce1fadaef6f}`. El análisis fue local; no se visitó el portal ni la plataforma del reto.

El borrador anuncia 4,2 GB y una publicación programada, y atribuye a la propia banda la frase «Not ours» respecto al fallo de instrumentación. Es una declaración de los supuestos atacantes, no una prueba independiente de autoría o de que la publicación se produjera; debe contrastarse con el aviso del CERT y las evidencias industriales de las fases anteriores.

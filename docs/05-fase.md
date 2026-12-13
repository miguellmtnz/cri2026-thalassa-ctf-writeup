# Fase 5 — Análisis DNS

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## E1. Exfiltración por DNS

**Pregunta:** Hay indicios de que de PC07 salió información por DNS. ¿A qué subdominio iban dirigidas las consultas de exfiltración? Formato: nombre de dominio completo.

**Respuesta aceptada:** `t.surmant-soporte.example`.

**Resolución:** En `E04_dns_PROXY01.log`, desde `10.20.10.57` aparecen consultas el 22 de octubre de 2026 con un fragmento de datos y un número de secuencia antepuestos al sufijo común. Por ejemplo, la consulta de las 00:05:19 contiene la estructura `<datos>.0.t.surmant-soporte.example`. Las etiquetas anteriores varían entre consultas; el subdominio común es el indicado. Se trata de una observación de los registros, sin realizar consultas al dominio.

## E2. Volumen

**Pregunta:** ¿Cuántos bytes de contenido (el tamaño original de lo exfiltrado, ya decodificado) salieron por ese canal? Tolerancia ±1 %. Formato: número entero.

**Respuesta aceptada:** `8844`.

**Resolución:** Se separaron las transferencias por sus consultas de cabecera `h`, se ordenaron las etiquetas de datos por su índice y se decodificaron como Base32. Después se aplicó XOR repetido con la clave hexadecimal `73032d1ae98e999cb96bd9e34331cd7d`, identificada en el análisis del script de D4. Se obtuvieron:

| Archivo reconstruido | Fragmentos | Tamaño |
|---|---:|---:|
| `receta_TQ7_v12.xlsx` | 161, índices 0–160 | 6033 bytes |
| `Procedimiento_arranque_R1.pdf` | 75, índices 0–74 | 2811 bytes |
| **Total** | | **8844 bytes** |

Los dos flujos comienzan con las cabeceras esperadas de XLSX y PDF. Los nombres se recuperaron de las cabeceras DNS, decodificadas de la misma manera. La cifra es la suma de los bytes de los dos archivos reconstruidos, no el tamaño de las consultas ni del texto codificado.

## E3. Reconstrucción

**Pregunta:** Reconstruye la hoja de cálculo que se llevaron por ese canal: ¿qué referencia de auditoría contiene? Formato: `TQ{...}`.

**Respuesta aceptada:** `TQ{421a26e5bf9b544c}`.

**Resolución:** La hoja `receta_TQ7_v12.xlsx` se recuperó siguiendo el procedimiento descrito en E2. Su estructura ZIP pasó la comprobación de integridad; la referencia aparece en `xl/worksheets/sheet1.xml`.

**Archivo recuperado (no incluido en el repositorio):** `receta_TQ7_v12.xlsx`, 6033 bytes; SHA-256 `f95a6edceb2f3ee112a3455ef3355c970d87d311e54951b1accc127a3058c81b`.

## E6. Otra planta

**Pregunta:** Thalassa Polímeros nos ha mandado un día de su registro DNS (E16). Si sufre la misma técnica, ¿qué equipos suyos están infectados? Formato: lista de direcciones IP separadas por comas.

**Respuesta comunicada por los compañeros:** `10.60.10.23, 10.60.10.71, 10.60.20.14`.

**Resolución:** En `E16_dns_TP-DNS01.log` estos tres clientes consultan nombres con la misma estructura de cabeceras y fragmentos numerados observada en E04, bajo `t.pkt-cdn.example`, además de consultar tokens diarios bajo `cdn-update.pkt-cdn.example`. Un recuento independiente del ZIP local arroja:

| IP | Consultas de fragmentos | Cabeceras | Consultas con token |
|---|---:|---:|---:|
| `10.60.10.23` | 273 | 2 | 48 |
| `10.60.10.71` | 90 | 1 | 48 |
| `10.60.20.14` | 563 | 3 | 49 |

Los recuentos incluyen los fragmentos finales de menor longitud. El informe del compañero también descarta `10.60.10.45`, que consultó una vez `cdn-update.pkt-cdn.example` sin token ni patrón de túnel. Las conclusiones se limitan a los equipos que muestran la técnica durante la ventana de registro disponible: no se ha decodificado el contenido de E16 y no se descartan equipos que no hayan emitido consultas durante ella.

## E9. Semilla

**Pregunta:** La variante que actúa en esa planta pone su token diario en el nombre que resuelve. Siguiendo el algoritmo del script de PC07, ¿qué semilla usa esa variante? Formato: cadena de texto.

**Respuesta comunicada por los compañeros:** `tp-sh-4406-c`.

**Resolución:** El script de PC07 concatena la semilla con la fecha UTC en formato `AAAAMMDD`, calcula SHA-256, interpreta los primeros ocho bytes como entero sin signo en orden big-endian, calcula el resto módulo 10.000.000.000 y rellena hasta diez dígitos. El compañero buscó candidatos con una estructura similar a la semilla de la variante de PC07 y contrastó el resultado con dos días. Se han reproducido ambos cálculos y observado ambos tokens en E16:

| Fecha UTC | Token calculado y observado |
|---|---|
| 2026-10-28 | `3732733791` |
| 2026-10-29 | `2960479642` |

E16 contiene 79 consultas con el primer token y 66 con el segundo. La coincidencia en dos fechas respalda la semilla propuesta. El script de esta variante no se ha recuperado: la cadena se infiere de su comportamiento y no se ha demostrado cómo está representada internamente. La búsqueda de candidatos se limitó al espacio descrito en el informe del compañero; no prueba unicidad entre todas las cadenas posibles.

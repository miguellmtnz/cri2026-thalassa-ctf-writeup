# Fase 3 — Análisis forense

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## D1. Script sospechoso — 150 puntos

**Pregunta:** «El SOC dice que en PC07 hay un script que no debería estar. ¿Cuál es su ruta completa?» Formato: ruta completa de Windows.

**Respuesta:**

```text
C:\ProgramData\Microsoft\SyncHelper\syncsvc.ps1
```

**Resultado:** el usuario confirmó que la respuesta era correcta.

**Investigación:** Se examinó el contenido NTFS de `E10_PC07_C.vhd` con 7-Zip. El archivo PowerShell contiene configuración codificada en Base64 invertido y funciones para construir URLs y codificar datos. En la misma imagen se encontró la tarea `C:\Windows\System32\Tasks\OneDriveSyncHelper`: su acción invoca explícitamente `powershell.exe` con `-File` seguido de la ruta del script. En `E06_eventos.jsonl` aparecen eventos de creación y modificación de esa tarea en `TQ-ING-PC07`. El SHA-256 del script extraído es:

```text
fe4475f9fbe54a5c74a610e05c6a9a02cebba52ef08507bff486cade8c624227
```

La copia del script está inertizada: su configuración declara `network=disabled` y `persist=disabled`; el código reproducido no realiza transporte de red. Las afirmaciones sobre actividad histórica se sustentan en los registros del escenario, no en una ejecución del artefacto.

## D2. Próximo contacto — 300 puntos

**Pregunta:** «¿Qué URL exacta pedirá ese script el 20/11/2026?» Formato: URL completa.

**Respuesta:**

```text
https://cdn-update.surmant-soporte.example/u/9773871735
```

**Resultado:** el usuario confirmó que la respuesta era correcta.

**Investigación:** En `syncsvc.ps1`, la función `k9` invierte y decodifica en Base64 la variable `$global:Zx`, de donde se obtiene la configuración. Los campos pertinentes son `k0 = tq-sh-7731-b`, `e0 = https`, `h0 = cdn-update.surmant-soporte.example`, `p0 = /u/` y `f0 = yyyyMMdd`. Las funciones `n2` y `g1` construyen la URL con fecha UTC y un token calculado así:

1. Concatenar `tq-sh-7731-b` y `20261120` en UTF-8.
2. Calcular SHA-256; interpretar los primeros ocho bytes como entero sin signo en orden big-endian.
3. Calcular el resto módulo 10.000.000.000 y rellenar a diez dígitos: `9773871735`.
4. Añadir el token a `https://cdn-update.surmant-soporte.example/u/`.

Para control, la misma rutina con la fecha `20261007` produce `0921551142`, token que aparece en las peticiones de `E03_proxy.log`. No se efectuaron conexiones.

## D7. Primera ejecución — 250 puntos

**Pregunta:** «¿Cuándo se ejecutó por primera vez ese script en PC07?» Formato: `AAAA-MM-DD HH:MM` UTC.

**Respuesta comunicada:**

```text
2026-10-07 00:58
```

**Resultado y precisión:** Se probó previamente `2026-10-07 01:20`, que la plataforma rechazó y consumió un intento. Después se recomendó `00:58`; el usuario confirmó que fue introduciendo las respuestas dadas en esta conversación y una captura posterior muestra D7 como resuelto. Esa captura no muestra el texto del envío. La aceptación del reto no demuestra por sí sola que la primera conexión y la primera ejecución coincidieran exactamente.

**Investigación:** `E03_proxy.log` contiene una primera petición desde `10.20.10.57` al host y token generados por el script para ese día. El timestamp Unix `1791334682` corresponde a **2026-10-07 00:58:02 UTC**, petición a `/u/0921551142`.

La tarea programada `OneDriveSyncHelper` indica ejecución de `syncsvc.ps1`. `E06_eventos.jsonl` contiene un proceso PowerShell bajo `SYSTEM` con `@timestamp` **01:20:26.163 UTC**; el archivo `sync.state` de la imagen muestra una creación prácticamente simultánea según el reloj de PC07. Se propuso erróneamente `01:20` como primera ejecución, pero fue rechazada. En los registros hay discrepancias sistemáticas entre `@timestamp` e `ingested`: por ejemplo, ese evento tiene ingesta `01:00:00.671 UTC`, anterior a la hora del evento. No se ha establecido una corrección exacta del reloj.

Se descomprimió el Prefetch `Windows/Prefetch/POWERSHELL.EXE-5C4FF302.pf` y se comprobó que hace referencia tanto al script como a `sync.state`; las ocho marcas de ejecución conservadas son de finales de octubre y noviembre, no la primera ejecución. Así, **00:58 está acreditado como primer contacto observado en el proxy, no de forma independiente como el minuto exacto de arranque**. La eventual aceptación de la plataforma confirma la respuesta del juego, no elimina esa limitación forense.

## D6. Fichero borrado — 350 puntos

**Pregunta:** «El atacante borró un fichero de PC07. Recupéralo: ¿qué referencia de auditoría contiene?» Formato: `TQ{...}`.

**Respuesta:**

```text
TQ{07ed54135021d854}
```

**Resultado:** el usuario confirmó que la respuesta era correcta.

**Investigación:** Se analizó la tabla maestra de archivos NTFS (MFT) de `E10_PC07_C.vhd` con `dissect.ntfs`, accediendo a la partición situada en el desplazamiento de **1.048.576 bytes**. La entrada eliminada **416** conserva el archivo:

```text
C:\ProgramData\Microsoft\SyncHelper\cache\Procedimiento_arranque_R1.pdf
```

Al recuperar sus datos, el PDF identifica el documento como **PR-OPE-11, revisión 7** y muestra en la primera página la referencia de auditoría aceptada. SHA-256 de la copia recuperada:

```text
1600ef6c43b884b24780a047b143d909452abe304831f0638285943303b76071
```

La distinción entre revisiones es importante: una copia eliminada de la carpeta de documentos original, entrada 259, apunta a un clúster que ha sido reasignado al documento activo de revisión 8; su contenido recuperado presenta daños por la sobrescritura y no representa una recuperación fiable del fichero eliminado. También aparece una copia eliminada en la caché de Outlook de la revisión 6. No deben confundirse sus referencias con la de la revisión 7 recuperada de la caché del script.

## D4. Clave de codificación — 400 puntos

**Pregunta:** «¿Qué clave usa ese script para codificar lo que saca del equipo?» Formato: clave hexadecimal.

**Respuesta:**

```text
73032d1ae98e999cb96bd9e34331cd7d
```

**Resultado:** el usuario indicó que introdujo las respuestas propuestas en esta conversación y una captura posterior confirma que D4 figura como resuelto.

**Investigación:** La configuración decodificada de `syncsvc.ps1` contiene `k1 = 73032d1ae98e999cb96bd9e34331cd7d`. La función `z2` pasa `k1` a `b2`, que interpreta cada pareja de caracteres como un byte hexadecimal. La función `a1` aplica XOR repitiendo esos 16 bytes sobre los datos, y `e3` los codifica en Base32 en minúsculas; después se dividen en etiquetas. Es distinta de `k0`, la semilla que se emplea para generar el token diario de D2. La copia aportada tiene la transmisión desactivada, de modo que el análisis describe la transformación prevista, no una extracción ejecutada durante esta investigación.

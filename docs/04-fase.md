# Fase 4 — Red de control

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## C1. Reconocimiento (150 pts)

**Enunciado:** Alguien recorrió la red de control buscando equipos. ¿Desde qué dirección IP se hizo ese escaneo? Formato: dirección IP.

**Respuesta:** `10.40.10.6`

**Explicación:**
- Evidencia: `E07_FWOT_conexiones.log` (cortafuegos OT) y los pcaps `E08*`.
- Se agruparon las conexiones por IP de origen. `10.40.10.6` contactó 253 hosts distintos y 8 puertos distintos, con 1.065 entradas (1.022 el 14/10/2026). Ninguna otra IP se acerca a ese patrón.
- Los pcaps de la red de control confirman que `10.40.10.6` es el origen de los sondeos ICMP y SYN.
- No es el pentest autorizado: la carta de alcance de Kuantia limita las pruebas al 26–30/10, a la IP `198.51.100.77` y a la red IT. El escaneo es del 14/10, de otra IP y sobre la red de control (fuera de alcance).
- Matiz: `10.40.10.6` es un equipo de la DMZ que usan `jruiz` y `surmant-mnt` (`E07_FWOT_cambios.log`). La IP identifica el origen, pero no demuestra por sí sola qué persona estaba detrás.

---

## C2. Identificación (200 pts)

**Enunciado:** Quien escaneó la red de control también preguntó a los equipos qué eran. ¿Qué código de función Modbus usó para identificarlos? Formato: número (decimal).

**Respuesta:** `43`

**Explicación:**
- Evidencia: `E08a_control_2026-10-14.pcap`.
- Se extrajeron las PDU Modbus/TCP (puerto 502) enviadas por `10.40.10.6`: aparece la función **43 (0x2B)** con el subtipo MEI 0x0E, "Read Device Identification", en los códigos de lectura 01, 02 y 03, contra `10.40.20.10` (PLC01) y `10.40.20.50` (RIO01).
- Devuelve fabricante, modelo y versión del equipo.
- También hay peticiones con función 17 (Report Server ID); la captura identifica de forma explícita la función 43 como Read Device Identification. La identificación sistemática es la 43.

---

## B7. Regla temporal (350 pts)

**Enunciado:** En el cortafuegos de la red industrial hay una regla temporal que abrió el paso a la red de control. ¿Cuándo se creó? Responde en UTC. Formato: AAAA-MM-DD HH:MM (UTC).

**Respuesta:** `2026-10-12 23:40`

**Explicación:**
- Evidencia: `E07_FWOT_cambios.log`, `E07_FWOT_sistema.txt` y los pcaps de la red de control.
- La regla es la **1056** ("TEMP diagnostico TQ-INC-0412", DMZ → control, origen/destino/servicio `any`, allow). La creó `surmant-mnt` el **2026-10-13 01:42:12** según el reloj del equipo.
- Esa hora no es UTC real. El reloj es manual (se puso a mano el 2026-09-01 12:30:05, con NTP desactivado) y va adelantado.
- Se calibró el desfase comparando flujos idénticos (mismo puerto origen) entre el log del cortafuegos y los pcaps, que tienen hora fiable:
  - 14/10: +7285…7289 s
  - 29/10: +7315…7323 s
  - 01/11: +7321 s
- El ajuste lineal da 2 h más una deriva de unos 2 s/día (≈1,998 s/día; desfase de 7201,9 s en la puesta en hora).
- Para el 13/10 a las 01:42:12 el desfase es de ≈7285 s (2 h 1 min 25 s). Resultado: **2026-10-12 23:40:47 UTC**, que en HH:MM es 23:40.

---

## F5. Contención (300 pts)

**Enunciado:** Hay que recuperar la segmentación de la red industrial sin cortar el servicio al proveedor. ¿Qué regla del cortafuegos hay que retirar primero? Responde con su identificador numérico en la configuración. Formato: número de regla.

**Respuesta confirmada por Miguel:** `1056`.

**Evidencias y razonamiento:** `Red y comunicaciones/E07_FWOT_configuracion.txt` indica que las reglas se evalúan por orden y decide la primera coincidencia. La regla 1056 está activa y permite cualquier origen, destino y servicio de la DMZ a control; `E07_FWOT_conexiones.log` registra conexiones del escaneo permitidas por ella. Las reglas anteriores 1020 (HART/IP a RIO01) y 1021 (SSH/RDP a EWS01) conservan los accesos específicos configurados del proveedor. Las reglas temporales 1057 y 1058 están deshabilitadas. Retirar 1056 también impediría accesos que dependían exclusivamente de ella, como el Modbus genérico; no demuestra continuidad de cualquier posible diagnóstico.

**Observación:** la regla 1021 se modificó el 3 de octubre para añadir RDP. El registro de los compañeros señala que conviene revisar si ese cambio estaba autorizado; no hay que confundir esa revisión con la regla pedida por F5.

---

## C4. Reflujo (350 pts)

**Enunciado:** El atacante cerró la válvula de producto del reactor. Con el mapa de registros de PLC01, construye la petición Modbus que cerraría de la misma manera la válvula de reflujo. Responde con la PDU completa (código de función y datos) en hexadecimal. Formato: hexadecimal, sin cabecera MBAP.

**Respuesta:** `05000a0000`

**Explicación:**
- Evidencia: `E21_PLC01_mapa_registros.xlsx`, `E21_ficha_proceso_R1.pdf` y `E08c_control_2026-11-01.pcap`.
- La válvula de reflujo es **XV-314**, una válvula todo/nada que se maneja con una bobina: `XV314_CMD`, dirección **00011** (1 abierta / 0 cerrada).
- Por tanto se usa la función **05 (Write Single Coil)**.
- Convención de direcciones: el mapa es 1-based y la PDU usa dirección 0-based, así que 11 − 1 = 10 = `0x000A`. Se comprobó con el pcap: el atacante escribió `05 001e ff00`, es decir, la bobina 00031 (`PAH101_INHIB`).
- Para cerrar el valor es `0x0000` (abrir sería `0xFF00`).
- PDU: `05` + `000a` + `0000` = **`05000a0000`**.
- Contexto de la válvula de producto: el atacante puso FV-401 en manual (`06 0067 0001`, registro 40104) y fue bajando su consigna manual (`06 00cb …`, registro 40204).

---

## C6. Presión real (400 pts)

**Enunciado:** La madrugada del 1 de noviembre el reactor R1 acabó en parada de emergencia. ¿A qué hora superó la presión real del reactor los 29 bar? Responde en UTC. Formato: HH:MM (UTC).

**Respuesta:** `02:37`

**Explicación:**
- Evidencia: `E09_historiador_R1.csv` (UTC), `E09_SIS01_registro.txt` (hora local peninsular, UTC+1 el 1/11) y `E09_HIST01_tags.csv`.
- PT-101 presenta indicios de falseamiento: desde ~02:30 UTC se queda casi plano en ~28,3 bar mientras temperatura y nivel siguen subiendo.
- La mejor estimación disponible de la presión real la da PT-102 (redundante) y se contrasta con PT-103 del SIS, que es independiente del control:
  - SIS: prealarma PT-103 = 29,51 bar a las 03:42:30 local (02:42:30 UTC); disparo PAHH-103 = 30,00 bar a las 03:47:39 local (02:47:39 UTC).
  - PT-102 da 29,44–29,48 bar a las 02:42:00–02:42:20 UTC y llega a 30,02 bar a las 02:47:40 UTC, coincidiendo con el disparo.
- En el historiador, PT-102 vale exactamente 29,00 bar a las **02:37:40 UTC** y supera los 29 bar a las 02:37:50. Respuesta: **02:37**.

---

## C8. Programa del PLC (400 pts)

**Enunciado:** Al PLC del reactor se le cargó un programa que no estaba previsto. ¿Qué fichero se subió y cuándo? Responde con el nombre del fichero y la fecha y hora UTC de la subida. Formato: fichero@AAAA-MM-DD HH:MM.

**Respuesta:** `reactor_v12b.st@2026-10-29 01:47`

**Explicación:**
- Evidencia: `E08b_control_2026-10-29.pcap` (hora UTC fiable) y `E08c_control_2026-11-01.pcap`.
- El programa previsto es `reactor_v11.st` (aparece en las capturas del 14/10 y del 29/10, y en la portada del mapa de registros).
- En el pcap del 29/10, el PC de ingeniería `10.40.20.15` subió `reactor_v12b.st` al PLC01 (`10.40.20.10`) por la API HTTP: seis `POST /api/programa/subir?nombre=reactor_v12b.st&parte=N&de=6`, de las 01:47:12 a las 01:47:32 UTC (la parte 3 se reenvió).
- Después, `/api/programa/compilar` (01:48:27) y `/api/programa/activar` (01:48:33).
- La respuesta de identificación Modbus del 01/11 lista `reactor_v12b.st` como programa activo.
- Correlación: esa subida cae dentro de la sesión RDP de `10.40.10.6` a `10.40.20.15` registrada por el cortafuegos (03:40–04:06 hora del equipo ≈ 01:38–02:04 UTC con el desfase calculado en B7).

---

## C7. Balance de masas (500 pts)

**Enunciado:** Entre las 01:30 y las 02:47 UTC del 1 de noviembre, ¿cuántos kmol de producto TQ-7 se acumularon en el reactor R1? Tolerancia ±2 %. Formato: número con uno o dos decimales (kmol).

**Respuesta:** `14.14`

**Explicación:**
- Evidencia: `E09_historiador_R1.csv` (caudales FT-101, FT-102, FT-301, FT-401 en kg/h, UTC) y `E21_ficha_proceso_R1.pdf` (A + B → TQ-7 sin subproductos; el contenido líquido es producto; masa molar del TQ-7 = 144,2 kg/kmol).
- Acumulación = A + B − purga − producto, integrando por el método del trapecio entre 01:30:00 y 02:47:00 (463 lecturas de 10 s, sin huecos):

| Caudal | Masa (kg) |
|---|---|
| Alimentación A (FT-101) | +14.120 |
| Alimentación B (FT-102) | +8.266 |
| Purga (FT-301) | −105 |
| Producto (FT-401) | −20.242 |
| **Acumulado** | **≈ 2.039** |

- 2.039 kg / 144,2 kg/kmol = **14,14 kmol**.
- Comprobación con el nivel publicado (LT-105 de 44,1 % a 56,4 %, 18,5 m³, 880 kg/m³): 13,89 kmol, un 1,8 % menos, dentro de la tolerancia.
- El historiador indica que lee los valores publicados por PLC01 mediante Modbus/TCP; no consta una lectura independiente directa de los transmisores. La concordancia aproximada con el nivel apoya el balance, pero no demuestra por sí sola que los caudales y el nivel no hayan sido manipulados.

---

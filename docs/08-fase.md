# Fase 8 — Informe pericial

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## F3 · Lo que vio el operador · 250 puntos

**Pregunta.** La HMI y el historiador mostraban una presión falsa mientras el sistema de seguridad veía la verdadera. ¿Qué técnica de la táctica Impacto de MITRE ATT&CK for ICS describe el efecto sobre la vista del operador?

**Respuesta.** `T0832` (*Manipulation of View*).

**Resolución.** El operador seguía recibiendo valores de presión. El problema era su fidelidad. La serie publicada de PT-101 quedaba casi plana mientras PT-102 seguía subiendo y la medición independiente del SIS corroboraba la sobrepresión. C9 explica cómo se alteró la lectura publicada. La técnica clasifica ese efecto concreto. Contraste de sensores en C6 · [Definición oficial de MITRE](https://attack.mitre.org/techniques/T0832/)

## F10 · Tiempo de permanencia · 300 puntos

**Pregunta.** ¿Cuántas horas transcurrieron entre el primer inicio de sesión no autorizado con éxito en un sistema de Thalassa y la subida del programa al PLC?

**Respuesta.** `529.5` horas.

| Hito | Instante UTC | Evidencia |
|---|---|---|
| Sesión VPN establecida | 2026-10-07 00:14:14 | `E05_vpn.log` registra AUTHENTICATED y asigna 10.20.250.90 a mllorens. El acceso anterior al buzón pertenecía al proveedor. |
| Inicio de la subida | 2026-10-29 01:47:12 | Primera parte de reactor_v12b.st en `E08b_control_2026-10-29.pcap`. La activación es un hito posterior, a las 01:48:33. |

**Cálculo.** 22 días, 1 hora, 32 minutos y 58 segundos equivalen a 529,5494 horas. Redondeando directamente a un decimal se obtiene 529,5. Primer acceso en B1 · Subida en C8

## C9 · La condición del atacante · 400 puntos

**Pregunta.** Al comparar la copia limpia E14 con el programa subido el 29 de octubre, ¿a partir de qué presión real en bar se activa el código añadido?

**Respuesta.** `28.31` bar.

**Resolución.** La copia limpia `E14_reactor_v11.st` convierte PT101_RAW a bar dividiendo el entero por 100. El programa reconstruido de E08b añade una comparación estricta con 2830. Con 2830 la condición sigue siendo falsa. Con 2831 pasa a verdadera. El compañero identificó ambas cifras, aunque resumió la respuesta como 28,30. Esa cifra es el límite de comparación. La primera lectura que activa el bloque es 28,31 bar, respuesta confirmada por Miguel.

## F6 · La huella del fichero · 500 puntos

**Pregunta.** ¿Cuáles son los primeros doce caracteres hexadecimales del SHA-256 del programa subido el 29 de octubre, reconstruido byte a byte desde la captura?

**Respuesta.** `f17e1246b804`. SHA-256 completo `f17e1246b8046deb743b20f4c128b1c2a29fe080bcc26d2dfa78caadf52b457c`.

**Resolución.** En E08b se observan siete envíos para seis partes. El PLC pidió repetir la tercera y las dos copias contienen los mismos bytes. Al unir una copia de cada parte por orden, respetando la longitud del cuerpo HTTP, se recuperan 11 872 bytes. El PLC identifica después el fichero activo como reactor_v12b.st y declara el mismo tamaño y CRC32 (614363f1) que el fichero reconstruido. El SHA-256 calculado coincide íntegramente con el informe del compañero. Contraste del PLC y del informe del compañero

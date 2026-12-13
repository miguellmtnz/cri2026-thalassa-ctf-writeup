# Fase 2 — Nuevas evidencias

Análisis del equipo Pintor Balaca. Las referencias E01–E22 identifican evidencias del escenario ficticio; los archivos oficiales no se redistribuyen aquí. La condición «resuelto» no demuestra por sí sola el valor exacto introducido cuando no se conserva el envío.

## B1. Primer acceso no autorizado — 100 puntos

**Pregunta:** «¿Desde qué dirección IP se produjo el primer acceso no autorizado relacionado con la intrusión investigada?» Formato: dirección IP.

**Respuesta sustentada por las evidencias:** `203.0.113.45`. La plataforma muestra B1 resuelto; la captura no contiene la respuesta enviada.

**Investigación:** En `Red y comunicaciones/E05_vpn.log`, el 7 de octubre a las 00:14:11 UTC aparece la verificación de la cuenta `mllorens` desde `203.0.113.45`; la autenticación se completa a las 00:14:14 y recibe la IP interna `10.20.250.90`. El código `auth_policy=7` corresponde a la exención de segundo factor según `Documentacion corporativa/politica_cuentas_y_vpn.pdf`. En `Equipos y servidores/E06_eventos.jsonl` figura el acceso remoto a PC07 mediante esa IP interna. Este acceso se correlaciona con el compromiso anterior de credenciales documentado en A1, aunque la atribución no se basa solo en la IP.

## B3. Acceso persistente — 300 puntos

**Pregunta:** «Durante la investigación se sospecha que el atacante preparó algún mecanismo para conservar el acceso a los sistemas de Thalassa. ¿En qué fecha y hora quedó establecido por primera vez ese mecanismo?» Formato: `AAAA-MM-DD HH:MM` UTC.

**Valoración propia: `2026-10-07 00:41` UTC es la respuesta mejor sustentada**, con reserva sobre la precisión del cálculo y la identificación inequívoca del mecanismo. La tarea sospechosa es anterior al servicio AnyDesk del 30 de octubre. Ninguno de los chats consultados demuestra cuál fue el valor aceptado.

**Investigación:** En `E06_eventos.jsonl`, el 30 de octubre a las 21:12:44 UTC se ejecuta `AnyDesk.exe` en FS01 bajo `svc_surmant`; a las 21:13:27 UTC, el evento 7045 registra `AnyDesk Service`, configurado para arranque automático como `LocalSystem`. Es una evidencia de un mecanismo de acceso persistente en FS01, instalado fuera de las herramientas permitidas por `Documentacion corporativa/acceso_remoto_proveedores_PR-SEG-05.pdf`.

**Evidencia anterior y corrección horaria:** el evento 4698 de E06 registra que `mllorens` creó `\OneDriveSyncHelper` como SYSTEM en PC07 con sello `2026-10-07 01:03:39.670Z`, pero su campo `ingested` ya marca `00:45:01.468Z`. El 4769 del DC01 para `mllorens` y `TERMSRV/TQ-ING-PC07` desde `10.20.250.90` marca `00:20:31.919Z`; el 4624 RDP de PC07 para la misma cuenta e IP marca `00:42:57.987Z`. Claude relaciona ambos como partes del mismo acceso, estima un adelanto de 1.346,068 segundos y, al restarlo de 01:03:39.670, calcula aproximadamente `00:41:13.602` UTC para la creación. El desfase es plausible, pero la asociación entre eventos y el momento exacto de creación no quedan demostrados independientemente hasta el segundo. El ticket Kerberos y el inicio RDP son eventos relacionados pero no necesariamente simultáneos: la latencia entre ambos impide dar por exacto el desfase o prometer una precisión de uno o dos segundos. Además, E06 identifica la tarea y su ejecución como SYSTEM, pero el evento citado no incluye el contenido de la tarea; su asociación al script debe justificarse con las demás evidencias del caso. Aun con estas reservas, la hora corregida de la tarea es la mejor candidata a la primera persistencia, anterior a AnyDesk; la instalación posterior de AnyDesk a las 21:13 no es la primera.

**Corrección registrada:** El otro chat propuso primero `2026-10-07 01:03` por la creación de la tarea `OneDriveSyncHelper`; los compañeros comunicaron que la plataforma la rechazó. Después propuso la fecha del servicio AnyDesk. Hay que distinguir estos dos mecanismos y evitar concluir por la captura cuál fue la fecha finalmente aceptada.

## B6. Acceso del cifrador — 350 puntos

**Pregunta:** «Quien cifró la carpeta compartida de FS01 entró antes en la red de Thalassa. ¿Con qué cuenta y desde qué dirección IP pública?» Formato: `cuenta@IP`.

**Propuesta en el chat de los compañeros:** `svc_surmant@192.0.2.88`. La plataforma muestra B6 resuelto, pero no se ha visto el valor exacto aceptado.

**Investigación:** `E06_eventos.jsonl` registra el 30 de octubre a las 21:11:40 UTC un ticket para `TERMSRV/FS01` y a las 21:11:42 un inicio de sesión remoto en FS01 de `svc_surmant`, desde la IP interna `10.20.250.203`. La captura `Red y comunicaciones/E19_netflow_vpn.pcap`, decodificada como NetFlow, muestra tráfico de `192.0.2.88` hacia el concentrador VPN y tráfico de `10.20.250.203` hacia FS01 por RDP y SMB en ese entorno temporal. Más tarde aparecen escrituras `.mn` bajo esa cuenta en el recurso de Administración.

**Límite:** el chat señala que la asociación entre la IP pública y la interna se deduce de la correlación temporal y los flujos; no se ha localizado una línea del `E05_vpn.log` que vincule de forma directa `192.0.2.88`, `10.20.250.203` y `svc_surmant`. No debe describirse como un mapeo explícito del registro VPN.

## B4. Cuenta maliciosa — 350 puntos

**Pregunta:** «¿Qué cuenta de dominio creada en octubre es maliciosa?» Formato: nombre de la cuenta.

**Propuesta en el chat de los compañeros:** `svc_bkp_ot`. La captura muestra B4 resuelto, sin mostrar la flag aceptada.

**Investigación:** `Equipos y servidores/E20_directorio.zip`, fichero `ad_export_20261102.ldif`, contiene una cuenta con ese nombre, descripción «Copias de seguridad OT» y `whenCreated: 20261028104236.0Z`, es decir, 28 de octubre a las 10:42:36 UTC. Figura en los grupos de servicios OT y `GRP-VPN-SinMFA`. No aparece en la tabla de cuentas de servicio autorizadas de `Documentacion corporativa/politica_cuentas_y_vpn.pdf`. El chat indica que no encontró el evento de creación en E06; la discrepancia entre directorio e inventario justifica la sospecha, pero la pertenencia al grupo por sí sola no demuestra quién creó la cuenta. E06 registra que `jruiz` borró el registro de auditoría de DC01 el 28 de octubre a las 10:45:30, unos tres minutos después de la creación consignada en el directorio. La coincidencia temporal es sospechosa, pero no prueba que la misma persona controlara ambas acciones. La hoja recuperada en B5 menciona reutilización de una contraseña por Javier; tampoco prueba por sí sola el uso de esa credencial por el atacante.

**Alternativa pendiente:** el informe de los compañeros señala `jmorales`, creada el 19 de octubre y que, según ese informe, no figura en la hoja de altas de RRHH. E06 confirma el evento 4720 de `jruiz` y su inclusión en `GRP-ING`, pero la ausencia de una alta no demuestra malicia ni acredita que sea un simple error administrativo. `svc_bkp_ot` sigue siendo la principal sospechosa por el conjunto de indicios.

## E4. Exfiltración — 300 puntos

**Pregunta:** «¿Qué carpeta cifró MAREA NEGRA y cuántos GB se llevó antes de cifrarla?» Formato: `carpeta@GB,un_decimal`.

**Valoración propia: `Administracion@4,2`**, siguiendo literalmente el separador decimal que aparece en el formato `carpeta@GB,un_decimal`. El otro chat propuso `Administracion@4.2`; ambos expresan la misma cantidad, pero se desconoce el separador aceptado por la plataforma. La plataforma muestra E4 resuelto, pero no se ve cuál de las dos cadenas se introdujo.

**Investigación:** En `E06_eventos.jsonl`, eventos 5145 de FS01 registran escrituras de archivos terminados en `.mn` en `\\FS01\Administracion`. Al filtrar en `Red y comunicaciones/E03_proxy.log` las peticiones PUT hacia `https://storage.example/u/`, hay **446 respuestas 200 por un total de 4.200.000.000 bytes** —4,2 GB decimales— y **34 respuestas 503 por 314.305.857 bytes**. La suma se ha reproducido con los datos locales.

**Error corregido en el chat:** la primera propuesta fue `Administracion@4.5`, al sumar también los PUT con respuesta 503. La cifra corregida excluye esas operaciones fallidas. Se han contrastado las rutas: hay 446 partes distintas y las 34 peticiones 503 corresponden a partes que tienen también una respuesta 200; esto respalda que sean reintentos de los mismos objetos. Un resultado HTTP 200 respalda la transferencia exitosa de los datos declarados en el registro; no determina por sí solo el contenido exacto de cada objeto ni su autoría.

## F11. Decisión de contención — 250 puntos

**Pregunta:** «Según el procedimiento de respuesta de Thalassa, ¿qué medida toca primero ahora que sabéis cómo entró MAREA NEGRA?» Formato: código.

**Valoración propia: `R-04` es la respuesta mejor sustentada**, siempre que no hubiera una sesión activa en el momento pertinente. El chat de ChatGPT razonó a favor de `R-06`; Claude propuso `R-04` por el acceso de `svc_surmant` a la DMZ industrial. La captura indica que F11 figura resuelto y otra muestra cero intentos. **No consta el código aceptado ni si hubo intervención manual.**

**Investigación:** `Documentacion corporativa/procedimiento_respuesta_incidentes_PR-SEG-03.pdf` establece el orden `R-05 > R-04 > R-02 > R-06 > R-03 > R-01`. R-05 contempla sesión del atacante todavía abierta; R-04 una cuenta de proveedor usada por un tercero con acceso industrial, incluida la DMZ; R-02 malware confirmado; R-06 datos cifrados. El contrato `contrato_mantenimiento_surmant.pdf` identifica expresamente `svc_surmant` y su acceso mediante `JUMP-SURMANT` a la DMZ industrial; `acceso_remoto_proveedores_PR-SEG-05.pdf` confirma esa vía. E06 registra la sesión RDP de esa cuenta en FS01 el 30 de octubre a las 21:11 y posteriores escrituras cifradas el 31 de octubre. Por ello hay fundamento para aplicar R-04 y, según la prioridad del procedimiento, desplaza a R-06 si no sigue abierta una sesión del atacante. La mera existencia de un servicio AnyDesk no demuestra por sí sola una sesión activa ni, sin más análisis, satisface necesariamente la definición de malware confirmada por el procedimiento.

**Reserva:** el expediente disponible no acredita de manera concluyente el estado de todas las sesiones en el instante preciso de la decisión. Si alguna sesión del atacante seguía abierta, prevalecería R-05. El resultado aceptado no es visible. Esta valoración corrige la conclusión anterior a favor de R-06, que no tuvo suficientemente en cuenta el acceso a la DMZ y la prioridad R-04.

## B5. Recuperación de evidencias — 500 puntos

**Pregunta:** «Recupera el fichero del que el atacante sacó la contraseña de la estación de ingeniería. ¿Qué referencia de auditoría contiene?» Formato: `TQ{...}`.

**Referencia recuperada del fichero original:**

```text
TQ{75f304f87674e85b}
```

La captura muestra B5 resuelto. El chat de ChatGPT no había recuperado la referencia; el chat de Claude sí presenta exactamente la misma referencia y describe una recuperación independiente mediante las dos partes de la clave. La recuperación siguiente se ha reproducido sobre los archivos del ZIP oficial. No se ha visto la cadena que el equipo introdujo.

**Investigación:**

1. `Documentacion corporativa/copias_y_custodia_de_claves_PR-IT-07.pdf` indica que la clave del almacén utiliza un esquema de Mignotte de umbral 2 de 3 y que fue rotada el 1 de octubre.
2. En `Comunicaciones/E01_buzon_mllorens.mbox`, el correo de las 10:31 +0200 del 1 de octubre incluye el resto de la parte de Marta. Un correo de las 12:47 corrige el módulo, que quedó como `0x27fb6f766bcbb3a95f3c894d7eda37dff`; el resto es `0x184385bf1b242545e77759aed18bebec8`.
3. En `Equipos y servidores/E06_eventos.jsonl`, el evento 4688 del 1 de octubre a las 08:04:12 UTC registra la importación de otra parte en FS01 por `jruiz`: módulo `0x21296c3b425a45b0fc69d28974890c6c7` y resto `0x14c7f11b8bfeb2a1db57be604b8f9a169`.
4. Se aplicó el teorema chino del resto a las dos congruencias y se representó el resultado como 32 bytes big-endian. Los cuatro primeros bytes de SHA-256 coinciden con la comprobación de la cabecera de `Equipos y servidores/E18_copia_FS01_Ingenieria_20261012.tqbk`: `54d1b6b8`.
5. Conforme a `Documentacion corporativa/ficha_tecnica_copias_TQBK.pdf`, se descifró localmente el índice con AES-256-GCM y se descomprimió con zlib. Se reconocieron los registros de bloque `BL`, se autentificaron y descomprimieron los bloques, y se reconstruyó el fichero `Ingenieria\accesos_proveedores.xlsx`.
6. La hoja contiene una entrada para `EWS01`, usuario `ews_admin`, y la referencia de auditoría indicada. La nota afirma que la contraseña es la misma que usa Javier en el dominio: esta reutilización es una pista de posible compromiso de esa cuenta, no demuestra por sí misma que el atacante conociera o utilizara esa contraseña. La copia recuperada, no incluida en este repositorio, tiene SHA-256 `9cd8a12582b29ba2d92c4679331df378747595f947c719e556151fd82781dff5`. Contiene credenciales **ficticias del escenario**.

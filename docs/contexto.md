# Contexto y cronología

## Escenario

El Ciber Reto Integra 2026 planteó una investigación ficticia sobre Thalassa Química. El equipo debía explicar un compromiso de credenciales, actividad en la red corporativa, cifrado y exfiltración, y una parada del reactor R1. Las evidencias llegaron en distintas tandas; el análisis relacionó fuentes técnicas, documentación corporativa y un aviso de un CERT ficticio.

## Secuencia de los hechos

| Fecha UTC | Hallazgo | Evidencia y detalle |
|---|---|---|
| 7 octubre, 00:14 | Acceso VPN con una cuenta comprometida | Registro VPN; [B1](02-fase.md) |
| 7 octubre, 00:58 | Primer contacto observado asociado al script de PC07 | Registro proxy; no prueba de forma independiente el instante exacto de primera ejecución; [D7](03-fase.md) |
| 12 octubre, 23:40 | Creación estimada de regla de acceso a control | Logs y corrección de reloj; [B7](04-fase.md) |
| 14 octubre | Reconocimiento de la red de control | Firewall y capturas Modbus/TCP; [C1 y C2](04-fase.md) |
| 22 octubre | Transferencias observadas por DNS | Registro DNS; [E1–E3](05-fase.md) |
| 29 octubre, 01:47 | Inicio de subida de un programa al PLC | Captura de red; [C8](04-fase.md) y [F6](08-fase.md) |
| 30–31 octubre | Acceso a FS01, exfiltración y cifrado | Eventos, flujos y proxy; [B6 y E4](02-fase.md) |
| 1 noviembre, 02:47:39 | Disparo del sistema de seguridad independiente | Registro SIS; [C6](04-fase.md) |
| 2 noviembre, 09:30 | Conocimiento de los hechos por la dirección | Comunicación inicial del escenario; [F1 y F2](01-fase.md) |

Las fechas de sistemas con relojes no sincronizados requieren las reservas de los informes. La coincidencia temporal ayuda a relacionar hechos, pero no identifica automáticamente a una persona ni demuestra causalidad.

## Conclusiones y límites

El aviso CERT del escenario atribuye con confianza media-alta la manipulación industrial a SALITRE y distingue su actividad del cifrado atribuido a MAREA NEGRA. El análisis de notas y de tráfico apoya el contraste, pero la firma de un mensaje, una IP o una coincidencia temporal no bastan individualmente para atribuir todo el incidente. La aceptación de una respuesta en la competición tampoco elimina los límites de las evidencias.

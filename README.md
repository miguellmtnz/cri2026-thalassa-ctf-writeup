# CRI 2026 — Investigación del caso Thalassa

[Español](#español) · [English](#english) · [Índice de los 44 retos](docs/00-indice.md)

## Español

**Caso práctico de respuesta a incidentes y ciberseguridad industrial.** Durante la fase online del Ciber Reto Integra 2026, el equipo **Pintor Balaca** investigó un incidente ficticio que afectaba a la empresa industrial Thalassa Química. Según los registros del equipo, terminó **primero en la clasificación online**, tras resolver los **44 retos**. Este resultado corresponde a la clasificación online, no a la final presencial.

La investigación combinó análisis de correo, registros de red, forense de Windows, DNS, programación de PLC y análisis de malware. Este repositorio reúne las preguntas, los resultados y la justificación técnica de las ocho fases, junto con las limitaciones de las conclusiones.

### Visión general

```mermaid
flowchart LR
    A[Correo de phishing] --> B[Credenciales y acceso]
    B --> C[PC07 y persistencia]
    C --> D[Tráfico DNS y exfiltración]
    B --> E[Acceso a red industrial]
    E --> F[PLC y manipulación de la vista]
    G[Cifrado de archivos] --> H[Recuperación y portal]
    D --> I[Contraste y atribución]
    F --> I
    H --> I
```

El diagrama resume relaciones investigadas en el escenario; no representa por sí solo una prueba de que cada actividad pertenezca a un único actor.

### Lectura recomendada

1. [Contexto, cronología y metodología](docs/contexto.md).
2. [Índice de los 44 retos](docs/00-indice.md), organizado por fases y enlaces a las soluciones.
3. Análisis destacados: [PC07](docs/03-fase.md), [red de control y PLC](docs/04-fase.md), [exfiltración DNS](docs/05-fase.md), [recuperación](docs/07-fase.md) y [contraste pericial](docs/08-fase.md).
4. [Autoría, límites y fuentes](docs/metodologia.md).

**Competencias:** análisis de evidencias, correlación temporal, PCAP y Modbus/TCP, forense de Windows y NTFS, reconstrucción de tráfico DNS, análisis estático, criptografía aplicada, investigación OSINT y trabajo en equipo.

### Autoría y alcance

Proyecto elaborado a partir de la investigación del equipo **Pintor Balaca**, con participación de Miguel y sus compañeros. Las secciones indican cuándo se conoce que una solución procede de compañeros; donde no se ha conservado la autoría individual o el valor exacto enviado se señala. La documentación y el contraste se prepararon con ayuda de herramientas de IA, además de las evidencias del escenario y los informes del equipo. Las interpretaciones deben leerse junto con las reservas de cada reto.

El escenario, las empresas, las cuentas y las direcciones de ejemplo pertenecen a la simulación. Los materiales originales de la organización no se redistribuyen en este repositorio.

## English

**A fictional incident-response and industrial cybersecurity case study.** During the online stage of Ciber Reto Integra 2026, team **Pintor Balaca** investigated an incident affecting the fictional industrial company Thalassa Química. According to the team's records, it ranked **first in the online stage**, solving **all 44 challenges**. This describes the online ranking, not the result of the onsite final.

The investigation combined email and network log analysis, Windows forensics, DNS traffic reconstruction, PLC analysis and static malware analysis. The repository documents the questions, results, evidence and limitations across eight stages; the detailed write-ups are in Spanish.

Start with the [44-challenge index](docs/00-indice.md) or the [case timeline](docs/contexto.md). The work reflects contributions from Miguel and his teammates, assisted by AI tools; individual contributions are identified where the available records support them. The original organiser-provided evidence is not redistributed.

**Topics:** incident response · digital forensics · Windows and NTFS · DNS · Modbus/TCP · industrial control systems · PLCs · OSINT · reverse engineering.

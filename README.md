# dnc

DNC (Drone Navigation Controller): controlador de vuelo de una sola placa con STM32F405 (vuelo) y STM32G0B1 (supervisión y misión). Repo del producto: manifiesto, requisitos, arquitectura e interfaces.

| | |
|---|---|
| Producto | dnc (`DNC`) |
| Disciplina | producto |
| Revisión o versión | v0.1.0 |
| Compuerta del producto | Concepto |

Objetivo: correr ArduPilot (misiones autónomas con GPS y barómetro) y Betaflight/INAV (acrobático, loop times bajos). MVP1 para batería 4S, diseñado en KiCad 10.

## Repos del producto

| Repo | Parte | Número de parte | Estado |
|---|---|---|---|
| [`dnc_hw`](https://github.com/Sebastian-Jaimes/dnc_hw) | Placa (proyecto KiCad) | DNC-H-001 | P1, esquemático en curso |
| [`dnc_fw`](https://github.com/Sebastian-Jaimes/dnc_fw) | Firmware `dnc_flight` (F405) y `dnc_mission` (G0B1) | DNC-F-001 | v0.1.0, CubeMX validado |
| [`dnc_mech`](https://github.com/Sebastian-Jaimes/dnc_mech) | Mecánica (exportes) | DNC-M-001 | P1, por definir |

## Contenido
- `manifest.yml`: qué revisión o versión de cada parte va junta (PRD-01).
- `docs/requirements.md`, `docs/gates.md`, `docs/interfaces.md`.
- Cambios sobre lo liberado: issue con la plantilla "Cambio de producto".
- `docs/architecture.md` y `docs/architecture.drawio`: bloques del sistema, energía, sensores y periféricos.
- `docs/interfaces/`: pinout y protocolos entre placa y firmware.

## Documentación
- `CHANGELOG.md`: revisiones y versiones liberadas.
- `docs/decisions.md`: decisiones de diseño.

## Licencia
MIT, ver [LICENSE](LICENSE).

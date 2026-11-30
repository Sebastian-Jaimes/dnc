# Requisitos

Cada requisito con ID estable y la prueba que lo verifica (trazabilidad, PRD-05).

| ID | Requisito | Prioridad | Verificación (prueba y compuerta) | Estado |
|---|---|---|---|---|
| REQ-001 | Correr ArduPilot para misiones autónomas (fotogrametría, topografía, inspección) con GPS y barómetro | debe | Vuelo de misión con GPS en EVT | abierto |
| REQ-002 | Correr Betaflight e INAV para vuelo acrobático con loop times bajos e IMU en SPI dedicado | debe | Loop time medido en banco y vuelo en EVT | abierto |
| REQ-003 | Alimentarse de batería 4S en el MVP1 (6S pospuesto) | debe | Prueba de rieles y protecciones con 4S (`dnc_hw/docs/tests.md`) | abierto |
| REQ-004 | Supervisión independiente del MCU de vuelo: watchdog externo y monitor de energía redundante (STM32G0B1) | debe | Prueba de reinicio forzado del F405 en EVT | abierto |
| REQ-005 | Ensamble en JLCPCB con partes activas, −40…85 °C, sin BGA y segunda fuente | debería | Revisión de BOM antes de liberar (ELE-05) | abierto |

Fuente: arquitectura y decisiones del repo anterior `DroneNavigationController` (2026-10). Prioridades y pruebas por confirmar.

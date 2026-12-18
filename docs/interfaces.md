# Interfaces entre partes (ICD)

Contrato entre disciplinas: lo que una parte entrega y la otra espera. Un cambio aquí es un cambio de producto.

| ID | Entre | Tipo | Definición | Versión mínima de cada lado |
|---|---|---|---|---|
| ICD-001 | `dnc_hw` ↔ `dnc_fw` | pines, buses, alimentación | [interfaces/pinout.md](interfaces/pinout.md); DShot en [interfaces/dshot.md](interfaces/dshot.md) | hw P1 · fw v0.1.0 |
| ICD-002 | firmware ↔ software | protocolo, tópicos, API, OTA | | |
| ICD-003 | `dnc_hw` ↔ `dnc_mech` | contorno, alturas, conectores, montaje | Huecos de montaje aislados (frame de carbono conductor); forma de la top plate del ZMR250, montada dentro del frame sobre los separadores; ⚠️ definir contorno y alturas | hw P1 · mech P1 |

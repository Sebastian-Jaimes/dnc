# Arquitectura

Una sola placa (no es un stack), lógica de 3,3 V en todo el sistema.
Diagrama: [architecture.drawio](architecture.drawio) (abrir con draw.io / diagrams.net). Pines: [pinout.md](interfaces/pinout.md).

```
Batería (pads 12 AWG) → TVS + shunt/INA169 → VIN ─┬─ VIN_MTR → ESC ×4
                                 └─ SSB44 → TPS54331 → 5V_SYS ← PMEG4010 ← USB VBUS
5V_SYS → TPS62162 → 3V3_SYS (MCUs, SD, LEDs) ─PG→ LP5907 → 3V3_SEN (IMU, baro)
F405 ⇄ SPI2 + DMA + IRQ ⇄ G0B1
```

## MCUs
| MCU | Núcleo / memoria | Función |
|---|---|---|
| STM32F405RG (principal, **vuelo**) | M4F 168 MHz · 1 MB / 192 KB | Todo lo que está en la ruta de control: PID, actitud, IMU (SPI1), baro + brújula (I2C1), RC ELRS, GPS, VTX/OSD, blackbox SDIO, DShot, ADC, USB, buzzer/LEDs |
| STM32G0B1RBT6 (secundario, **supervisión y misión**) | M0+ 64 MHz · 128 KB / 144 KB | Firmware propio: watchdog externo del F405, monitor de energía redundante, disparo de cámara/gimbal, LEDs direccionables, LiDAR, expansión I2C2/UART |
| Enlace | — | SPI2 del F405 maestro → G0B1 esclavo, full-duplex con DMA + IRQ "dato listo"; el G0B1 puede resetear al F405 (`NRST_F4`) |

## Energía
| Riel / bloque | Parte | Notas |
|---|---|---|
| Entrada | Pads de 12 AWG (XT60 en el extremo del cable) + TVS SMBJ18A + 470 µF/35 V híbrido de polímero (Rubycon PHV) | MVP1 = **4S** |
| 5V_SYS | Buck TPS54331 (5 V, 3 A, 570 kHz) | Desde VIN vía diodo SSB44 |
| 3V3_SYS | Buck TPS62162 (3,3 V, 1 A) | F405, G0B1, MicroSD, LEDs |
| 3V3_SEN | LDO LP5907 + ferrita | BMI270 y BMP581; habilitado por PG del TPS62162 |
| USB | VBUS → PMEG4010 → 5V_SYS; USBLC6-2 en D+/D− | USB-C GCT USB4105 |
| Corriente | Shunt 0,5 mΩ + INA169 (RL 27 kΩ + 10 nF) | 13,5 mV/A, ~150 A fondo de escala |
| Tensión | Divisor 10k/1k | VBAT_SENSE |
| Camino de potencia | 30 A continuos / 60 A de pico | Cobre de 1 oz: polígonos de VIN_MTR y GND en las dos capas externas (≥ 8–10 mm cada una) |

## Presupuesto de corriente por riel

Peor caso por carga. **DS** = máximo de la hoja de datos; **Asig.** = límite de diseño (el módulo elegido debe quedar por debajo). Eficiencia del TPS62162 asumida en 85 % (por medir en el bring-up).

| Riel (fuente, capacidad) | Carga | Corriente | Origen |
|---|---|---|---|
| **3V3_SEN** (LP5907, 250 mA) | BMI270 (A+G, modo performance) | 0,97 mA | DS (BMI270) |
| | BMP581 (pico) | 0,26 mA | DS (BST-BMP581-DS004) |
| | Pull-ups de I2C1 (2 × 4,7 kΩ) | 1,4 mA | Cálculo |
| | **Total** | **≈ 3 mA (1 %)** | |
| **3V3_SYS** (TPS62162, 1 A) | STM32F405, 168 MHz, todos los periféricos, 85 °C | 102 mA | DS8626, tabla 20 |
| | STM32G0B1, 64 MHz (9,1 mA) + periféricos | 20 mA | DS13560, tabla 28 + Asig. |
| | microSD (escritura) | 200 mA | Asig. |
| | LEDs de estado y de riel | 8 mA | Cálculo |
| | Pull-ups de LiDAR y EXP, INA169 | 4 mA | Cálculo + Asig. |
| | **Total** | **≈ 335 mA (34 %)** | |
| **5V_SYS** (TPS54331, 3 A) | Entrada del TPS62162 (335 mA × 3,3 V / 0,85 / 5 V) | 260 mA | Cálculo |
| | Entrada del LP5907 | 3 mA | Cálculo |
| | GPS + brújula | 100 mA | Asig. (M10Q-5883: 13 mA) |
| | Receptor ELRS | 150 mA | Asig. |
| | LiDAR | 150 mA | Asig. (TFmini-S: ≤ 140 mA promedio) |
| | Expansión (EXP) | 300 mA | Asig. |
| | PAYLOAD: tira de LEDs + lógica | 1000 mA | Asig. (limitar n.º de LEDs/brillo en firmware) |
| | Buzzer y LED de riel | 8 mA | `dnc_hw/docs/decisions.md` + cálculo |
| | **Total** | **≈ 1,97 A (66 %)** | |
| **VIN_MTR** (batería 4S) | ESC ×4 | 4 × 15 A = 60 A | `dnc_hw/docs/decisions.md` |
| | VTX digital | ≤ 2 A | Asig. (FB5 ≥ 2 A) |
| | Buck de 5 V (1,97 A × 5 V / 0,9 / 14,8 V) | ≈ 0,75 A | Cálculo (eficiencia asumida 90 %) |

**Conclusiones:**
- 3V3_SEN, 3V3_SYS y 5V_SYS tienen margen; 5V_SYS solo si la tira de LEDs se limita a 1 A.
- Solo con USB (500 mA) alcanza para MCUs y SD, no para todos los periféricos: en USB, el firmware apaga la tira de LEDs.
- VIN_MTR: 4 ESC a 15 A suman 60 A de pico. Batería por pads (sin conector en la placa); el cobre se dimensiona para 30 A continuos con 1 oz (ver Energía). R19 (Vishay WSLF2512, 10 W) disipa 1,8 W a 60 A.

## Sensores y periféricos
| Bloque | Parte | Bus / notas |
|---|---|---|
| IMU | Bosch BMI270 | SPI1 exclusivo + INT1 |
| Barómetro | Bosch BMP581 | I2C1 (compartido con la brújula del GPS) + INT; 0x47 por defecto (jumper BARO_ADDR) |
| Blackbox | MicroSD Molex 472192001 | SDIO 4 bits; TPD6F002 (ESD/EMI) + ESD5Z3.3 en VDD |
| Buzzer | Piezo CPT-12123 + FDV303N | PWM 4 kHz, desde 5V_SYS |
| LEDs | 2 de estado (error, status) + 2 de riel (3V3, 5V) + 1 del G0B1 | Lite-On 0603, ~3 mA (470 Ω a 3,3 V; 1 kΩ a 5 V) |
| ESC ×4 | Pads MTR + VIN_MTR/MGND (THT) | 220 Ω en serie + ESD USBLC6-4SC6; [DShot](interfaces/dshot.md) |
| Radio RC | ELRS/CRSF | UART del F405 |
| VTX digital | JST-SH 6 pines, pinout DJI O3/O4 | UART del F405 (MSP DisplayPort); alimentación VBAT filtrada; VTX aún no elegido |
| GPS + brújula | Externo | UART del F405 + I2C1; el G0B1 escucha la salida del GPS (+ PPS) para validación y geotag |
| OSD analógico | Placa hija futura (AT7456E) | SPI2 compartido + `OSD_CS` reservado |
| LiDAR | Externo | UART + I2C del G0B1 |
| Carga útil | Disparo de cámara, gimbal/servos, LEDs direccionables | Timers del G0B1 |
| Expansión | Conector I2C2/UART + 3V3 + GND | G0B1; reemplaza al OLED |

## Mecánica / DFM
- Conectores: JST-GH 6 pines (GPS, LiDAR, EXP, PAYLOAD; orden Pixhawk) y JST-SH (VTX 6 pines, SWD 5 pines).
- Pads directos: batería (12 AWG), ESC y radio RC.
- Huecos de montaje aislados de la red de potencia (frame de carbono conductor).
- ESD IEC 61000-4-2 nivel 4 en todo lo que sale de la placa.
- PCB y stencil en JLCPCB (PCBWay preparado como alternativa); ensamble a mano (cautín + aire caliente). 4 capas, 1 oz.
- Forma de la top plate del ZMR250, montada dentro del frame; contorno y alturas por definir en el layout.

## Pendiente
- Compensación del TPS54331 (R23, C40, C41) según la capacidad real de C44/C45 a 5 V.
- Anotación final del esquemático y validación de las huellas propias (`sj_library/docs/VALIDACION_HUELLAS.md`).
- Layout: contorno de la top plate del ZMR250, separadores, alturas y stackup.
- Firmware: `.ioc` del G0B1 a STM32G0B1RBT6 (128 KB); variante de DShot.

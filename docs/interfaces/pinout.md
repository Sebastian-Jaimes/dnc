# Pinout

Única tabla de pines del DNC. El resto de los documentos enlaza aquí.
Fuente: esquemático (`electronics/DNC/`); la columna Red usa los nombres de red del esquemático. **Validar en STM32CubeMX** antes del ruteo (AF, timers, DMA).

### F405

| Red | Pin (LQFP64) | Periférico | MCU | Notas |
|---|---|---|---|---|
| MTR1 | PA0 (14) | TIM5_CH1 | F405 | DShot, ver [dshot.md](dshot.md) |
| MTR2 | PA1 (15) | TIM5_CH2 | F405 | |
| MTR3 | PA2 (16) | TIM5_CH3 | F405 | |
| MTR4 | PA3 (17) | TIM5_CH4 | F405 | Movidos desde PC6–PC9 por el conflicto con SDIO |
| IMU_CS | PA4 (20) | SPI1_NSS | F405 | BMI270; pull-up de 10 k |
| IMU_SCK | PA5 (21) | SPI1_SCK | F405 | |
| IMU_MISO | PA6 (22) | SPI1_MISO | F405 | |
| IMU_MOSI | PA7 (23) | SPI1_MOSI | F405 | |
| IMU_INT | PC4 (24) | EXTI4 | F405 | INT1 del BMI270; push-pull en FW (sin pull-up) |
| BARO_INT | PC5 (25) | EXTI5 | F405 | BMP581; push-pull en FW (sin pull-up) |
| I2C1_SCL | PB8 (61) | I2C1_SCL | F405 | BMP581 + brújula del GPS (bus compartido, alias I2C_EXT); pull-up de 4,7 k |
| I2C1_SDA | PB9 (62) | I2C1_SDA | F405 | |
| VBAT_SENSE | PB0 (26) | ADC | F405 | Divisor 10k/1k |
| CURR_SENSE | PB1 (27) | ADC | F405 | INA169 |
| SD_D0 | PC8 (39) | SDIO_D0 | F405 | Pull-up de 47 k; vía TPD6F002 |
| SD_D1 | PC9 (40) | SDIO_D1 | F405 | |
| SD_D2 | PC10 (51) | SDIO_D2 | F405 | |
| SD_D3 | PC11 (52) | SDIO_D3 | F405 | |
| SD_CLK | PC12 (53) | SDIO_CK | F405 | Sin pull-up |
| SD_CMD | PD2 (54) | SDIO_CMD | F405 | Pull-up de 47 k |
| BUZZER | PA8 (41) | TIM1_CH1 | F405 | PWM 4 kHz |
| LED_ERROR | PB4 (56) | GPIO | F405 | Activo en bajo |
| LED_STATUS | PB5 (57) | GPIO | F405 | Activo en bajo |
| GPS_TX | PA9 (42) | USART1_TX | F405 | Conector GPS (hoja `interface-f405`). PA9 es también VBUS del OTG FS: desactivar VBUS sensing en FW. En el bring-up, el conector GPS sirve como consola UART |
| GPS_RX | PA10 (43) | USART1_RX | F405 | Conector GPS; también llega a PC5 del G0B1 (escucha) |
| RC_TX / RC_RX | PB10 (29) / PB11 (30) | USART3 | F405 | ELRS/CRSF, pads con ESD |
| VTX_TX / VTX_RX | PC6 (37) / PC7 (38) | USART6 | F405 | VTX digital (MSP DisplayPort), conector J8 |
| OSD_CS_RSV | PA15 (50) | GPIO_Analog | F405 | Reservado para el CS de la placa hija de OSD analógico; sin conectar en el MVP1 |
| USB_DN | PA11 (44) | OTG_FS_DM | F405 | Vía USBLC6-2 |
| USB_DP | PA12 (45) | OTG_FS_DP | F405 | |
| SWDIO_F4 | PA13 (46) | SWD | F405 | Conector PROG, pin 2 |
| SWCLK_F4 | PA14 (49) | SWD | F405 | Conector PROG, pin 3 |
| NRST_F4 | NRST (7) | Reset | F405 | Conector PROG, pin 4; pull-up de 10 k + 100 nF + pulsador; también lo maneja el G0B1 (watchdog, drenador abierto) |
| BOOT0_F4 | BOOT0 (60) | — | F405 | Pull-down de 10 k; pull-up en DNP: puentear sus pads para entrar en DFU |
| BOOT1_F4 | PB2 (28) | — | F405 | Pull-down de 10 k; pull-up en DNP |
| HSE_IN_F4 / HSE_OUT_F4 | PH0 (5) / PH1 (6) | HSE | F405 | Cristal ECS-80-18-30-JGN-TR (CL 18 pF); cargas de 27 pF C0G |
| LSE_IN_F4 / LSE_OUT_F4 | PC14 (3) / PC15 (4) | LSE | F405 | 32,768 kHz, DNP |
| LINK_CS / SCK / MISO / MOSI | PB12–PB15 (33–36) | SPI2 (maestro) | F405 | Enlace con el G0B1; compartido con el OSD futuro. Aún sin cablear |
| LINK_IRQ | PC0 (8) | EXTI0 | F405 ← G0B1 | "Dato listo" del G0B1 |

**Conectores:**
- **PROG (hoja `mcu-f405`, JST-SH 5 pines; mismo pinout en el PROG del G0B1):** 1 3V3_SYS · 2 SWDIO_F4 · 3 SWCLK_F4 · 4 NRST_F4 · 5 GND
- **GPS (hoja `interface-f405`, JST-GH 6 pines, orden Pixhawk):** 1 5V_SYS · 2 GPS_TX · 3 GPS_RX · 4 GPS_SCL · 5 GPS_SDA · 6 GND. ESD en las 4 señales; R serie de 22 Ω entre GPS_SCL/SDA e I2C1_SCL/SDA. Consola de depuración: USB CDC o RTT por SWD
- **ELRS (hoja `interface-f405`, pads):** 5V · RC_TX · RC_RX · GND, con ESD
- **VTX (hoja `interface-f405`, JST-SH 6 pines, pinout DJI O3/O4):** 1 VBAT_VTX · 2 GND · 3 VTX_TX (TX del F405) · 4 VTX_RX · 5 GND · 6 sin conectar (SBUS de DJI). ESD en TX/RX; VBAT filtrada con FB5 + 47 µF + 10 µF
- **LiDAR (hoja `interface-g0b1`, JST-GH 6 pines, orden Pixhawk):** 1 5V_SYS · 2 LIDAR_TX · 3 LIDAR_RX · 4 LIDAR_SCL · 5 LIDAR_SDA · 6 GND. ESD en las 4 señales; pull-ups de 4.7 kΩ a 3V3_SYS
- **EXP (hoja `interface-g0b1`, JST-GH 6 pines):** 1 5V_SYS · 2 EXP_TX · 3 EXP_RX · 4 EXP_SCL · 5 EXP_SDA · 6 GND. ESD en las 4 señales; pull-ups de 4.7 kΩ a 3V3_SYS
- **PAYLOAD (hoja `interface-g0b1`, JST-GH 6 pines):** 1 5V_SYS · 2 LED_DATA · 3 GIMBAL_PWM1 · 4 GIMBAL_PWM2 · 5 CAM_TRIG · 6 GND. ESD con VBUS a 5V_SYS; los servos se alimentan desde fuera (BEC)

**Libres en el F405:** PC1–PC3, PC13, PB3, PB6/PB7.

**Regla:** cada interrupción en una línea EXTI distinta (p. ej. PC4 y PB4 comparten EXTI4).

### G0B1 (LQFP64)

Funciones alternativas verificadas contra la base de pines de ST (símbolo `MCU_ST_STM32G0:STM32G0B1RBTx` de KiCad; RBT6 de 128 KB, mismo pinout que la RET6). Validado en CubeMX: `firmware/dnc_mission/dnc_mission.ioc`. El F405 está validado en `firmware/dnc_flight/dnc_flight.ioc` (pines, reloj y DMA). El G0B1 tiene DMAMUX: cualquier petición de DMA va a cualquier canal, así que no hay conflictos de streams como en el F405.

| Red | Pin (LQFP64) | Periférico | Notas |
|---|---|---|---|
| LINK_CS | PA4 (21) | SPI1_NSS (esclavo) | NSS por hardware |
| LINK_SCK | PA5 (22) | SPI1_SCK | |
| LINK_MISO | PA6 (23) | SPI1_MISO | |
| LINK_MOSI | PA7 (24) | SPI1_MOSI | |
| LINK_IRQ | PB0 (27) | GPIO salida | "Dato listo" → PC0 del F405 |
| NRST_F4 | PB2 (29) | GPIO drenador abierto | Misma red que el NRST del F405. Watchdog externo |
| VBAT_SENSE_G0 | PA0 (17) | ADC1_IN0 | Monitor de energía redundante, en paralelo al divisor del F405 |
| CURR_SENSE_G0 | PA1 (18) | ADC1_IN1 | En paralelo a la salida del INA169 |
| GPS_RX | PC5 (26) | USART3_RX | Misma red que PA10 del F405 (salida del módulo GPS). Solo escucha (NMEA/UBX, geotag); nunca transmite |
| (USART3_TX) | PC4 (25) | USART3_TX | Reservado por CubeMX al activar la USART3; sin conectar. En FW, USART3 en solo recepción |
| GPS_PPS | PA15 (47) | TIM2_CH1 (captura, 32 bits) | Opcional: el conector GPS tiene 6 pines, el PPS necesita un pad o pin extra |
| LEDSTRIP | PC6 (38) | TIM3_CH1 + DMA | LEDs direccionables (WS2812); buffer 74AHCT1G125 a 5 V + 330 Ω → LED_DATA |
| GIMBAL_PWM1 / GIMBAL_PWM2 | PC7 (39) / PC8 (48) | TIM3_CH2 / TIM3_CH3 | Servos o gimbal |
| CAM_TRIG | PC9 (49) | TIM3_CH4 / GPIO | Disparo de cámara |
| LIDAR_TX / LIDAR_RX | PB6 (60) / PB7 (61) | USART1 | Conector LiDAR |
| LIDAR_SCL / LIDAR_SDA | PB8 (62) / PB9 (63) | I2C1 | Mismo conector |
| EXP_TX / EXP_RX | PA2 (19) / PA3 (20) | USART2 | Conector de expansión |
| EXP_SCL / EXP_SDA | PB10 (30) / PB11 (31) | I2C2 | Conector de expansión |
| DBG_TX_G0 / DBG_RX_G0 | PC10 (64) / PC11 (1) | USART4 | Consola del G0, en test points |
| LED_G0 | PC12 (2) | GPIO | LED de estado del G0B1 |
| SWDIO_G0 / SWCLK_G0 | PA13 (45) / PA14 (46) | SWD | PA14 es también BOOT0: sin pull externo; arranque por option bytes (nBOOT_SEL) |
| NRST_G0 | PF2-NRST (12) | Reset | 100 nF a GND + conector SWD del G0 |
| HSE_IN_G0 / HSE_OUT_G0 | PF0 (10) / PF1 (11) | HSE | Cristal ECS-80-18-30-JGN-TR (CL 18 pF); cargas de 27 pF C0G |
| LSE_IN_G0 / LSE_OUT_G0 | PC14 (4) / PC15 (5) | LSE | DNP si no se usa RTC |
| VDD / VBAT | 8 / 6 | Alimentación | 3V3_SYS; desacople en cada pin |
| VREF+ | 7 | Referencia del ADC | A VDD con filtro (1 µF + 100 nF); define la exactitud del ADC redundante |
| Reserva USB | PA11 (43) / PA12 (44) | USB FS | Comparten pin con la reasignación de PA9/PA10 |
| Reserva CAN | PC2 (15) / PC3 (16) | FDCAN2_RX / TX | Para una v2 con CAN |

**Evitar en el G0B1:**
- PA9 (37) / PA10 (42): son pines de "dead battery" del UCPD (USB-C PD); por eso la UART del LiDAR va en PB6/PB7.
- PA8, PB15, PD0, PD2: líneas CC del UCPD con pull-down de "dead battery" activo al arrancar, hasta que el firmware lo desactive.

**Libres en el G0B1:** PB1, PB3–PB5, PB12–PB14, PC0, PC1, PC13, PD1, PD3–PD6, PD8, PD9.

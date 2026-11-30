# Decisiones

Decisiones de arquitectura del sistema: alcance del producto y reparto de funciones entre el STM32F405 y el STM32G0B1.
Una línea por decisión; la más reciente arriba. Decisiones anteriores al 2026-11-30 vienen del repo único `DroneNavigationController` (etiqueta `monorepo-final`). Las de hardware están en `dnc_hw` y las de firmware en `dnc_fw`.
"6–11 oct" = sesión de revisión del 6 al 11 de octubre de 2026.

| Fecha | Decisión | Por qué |
|---|---|---|
| 2026-10-14 | GPS en la USART1 del F405 (antes DEBUG): el conector DEBUG pasa a ser el conector GPS; consola por USB CDC / RTT; el G0B1 escucha la salida del GPS (+ PPS) | Opción de menor riesgo: sin cambios de pines ni de DMA en el F405; el G0 puede validar tramas y etiquetar disparos de cámara |
| 2026-10-14 | Reparto "opción A": ELRS, VTX y GPS en UARTs del F405; el G0B1 solo con funciones de firmware propio | Betaflight/INAV/ArduPilot leen RC, GPS y OSD solo del MCU principal; la ruta de control no pasa por el coprocesador (punto único de falla y latencia) |
| 2026-10-14 | G0B1 = supervisor y carga útil: watchdog externo del F405, monitor de energía redundante, disparo de cámara/gimbal, LEDs direccionables, LiDAR y expansión | La carga del F405 es el lazo de control; su recurso escaso son los streams DMA y las UARTs, no la CPU |
| 2026-10 | MVP1 solo 4S; 6S pospuesto | El TPS54331 llega a 28 V; 6S exige buck de 60 V, TVS de ~28 V y capacitores de 50 V |
| 6–11 oct | Receptor ELRS/CRSF por UART (UART del G0B1 reemplazada por el F405 el 2026-10-14); fuera nRF24L01, ATmega328P y LM358 | Estándar, con telemetría |
| 6–11 oct | Se mantiene el STM32G0B1 (rol redefinido el 2026-10-14) | Decisión del autor |

# Versiones, revisiones y números de parte

Léelo cuando: vas a liberar algo, nombrar una revisión, crear un número de parte o editar un manifiesto de producto.

### UNI-006 · Revisiones con letras en placas y mecánica
Regla: Placas (PCB/PCBA) y piezas mecánicas usan revisiones: `P1`, `P2`… para prototipos y `A`, `B`, `C`… desde la primera liberación. No se usan `I`, `O` ni `Q` (se confunden con números).
Por qué: Es la convención de la industria para hardware físico; una revisión identifica un diseño fabricable, no una compatibilidad de API.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13 (reemplaza `vX.Y.Z` para placas y mecánica, decidido el 2026-11-06)

### UNI-007 · Semver en firmware y software
Regla: Firmware y software usan `vX.Y.Z`: X cambio incompatible, Y cambio compatible, Z corrección. `v0.y.z` hasta la primera versión validada en el producto.
Por qué: El firmware y el software se integran por interfaces; semver comunica si una actualización rompe la compatibilidad.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-06, confirmada 2026-11-13

### UNI-008 · Versión del producto en el manifiesto
Regla: Cada producto tiene un repo con su nombre (`<product>`, UNI-012) y un `manifest.yml`. La versión del producto es semver y fija qué revisión o versión de cada parte funciona junta. Ninguna versión de producto apunta a una parte sin liberar, salvo en `v0.y.z`.
Por qué: Es la estructura de configuración del producto: sin ella no se sabe qué combinación se fabricó o se entregó.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-009 · Forma, ajuste y función
Regla: Si un cambio rompe la intercambiabilidad (forma, ajuste o función) con la revisión anterior, la parte recibe un número de parte nuevo; si no, solo sube su revisión.
Por qué: Quien tenga piezas o placas de la revisión anterior debe poder saber si sirven.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-010 · Formato del número de parte
Regla: `<PROD>-<D>-<NNN>`: `PROD` es el código del producto (3 o 4 letras, en el registro), `D` la disciplina (`H` hardware, `M` mecánica, `F` firmware, `S` software, `P` producto) y `NNN` un correlativo, que también distingue varias piezas de una disciplina (`DNC-H-001` principal, `DNC-H-002` ESC). La revisión va aparte: `SCS-H-001 rev B`.
Por qué: Un número corto y estable permite citar la parte en BOM, manifiestos, etiquetas y control de cambios.
Se verifica con: revisión
Aplica a: ambos
Estado: borrador
Origen: propuesta 2026-11-13 (formato por confirmar con el primer producto)

### UNI-011 · Etiquetas de git por liberación
Regla: Cada liberación se etiqueta en git: `rev-P2`, `rev-A`… en placas y mecánica; `v1.2.0` en firmware, software y producto. La etiqueta apunta al commit exacto del paquete liberado.
Por qué: Permite reconstruir exactamente lo que se fabricó o se entregó.
Se verifica con: manual
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-012 · Nombres jerárquicos
Regla: Repos, carpetas y archivos se nombran de lo general a lo específico, como tópicos MQTT. El repo del producto se llama como el producto y cada parte añade su disciplina abreviada en inglés: `<product>`, `<product>_hw`, `<product>_fw`, `<product>_mech`, `<product>_sw`, en `snake_case` (minúsculas, dígitos y `_`, sin tildes ni ñ): `secure_clothes_system`, `secure_clothes_system_hw`. El nombre del producto va en inglés por defecto. Si hay varias piezas de una disciplina, la principal conserva el sufijo simple (`dnc_hw`, la placa con el MCU central) y cada pieza adicional añade un nombre corto en inglés según su función (`dnc_hw_esc`, `dnc_fw_esc`, `dnc_mech_case`), nunca números (`_hw2`). Cada pieza es un repo propio. Dentro de los repos, carpetas y archivos van en inglés y en `kebab-case`.
Por qué: Lo relacionado queda junto al ordenar alfabéticamente, en el disco y en GitHub; los nombres en inglés coinciden con el vocabulario de las herramientas; la pieza principal no se renombra cuando el producto suma piezas.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-06; inglés abreviado y `snake_case` en repos desde 2026-11-30 (v1.0.0)

# Documentación

Léelo cuando: creas o actualizas el README, el CHANGELOG, las decisiones o el estado de un repo.

### UNI-017 · README conciso
Regla: El README dice qué es, en qué estado está (revisión o versión y compuerta), cómo se usa o fabrica, y enlaza al resto. Sin textos largos.
Por qué: El usuario prefiere documentación concisa; lo largo no se mantiene.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: preferencia del usuario (registrada en Verónica, 2026-11-05)

### UNI-018 · CHANGELOG por repo
Regla: Cada repo lleva `CHANGELOG.md` con una entrada por revisión o versión liberada: fecha, qué cambia y por qué.
Por qué: Explica qué distingue a una revisión de la anterior sin leer el diff.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: propuesta 2026-11-13

### UNI-019 · Decisiones de diseño registradas
Regla: Las decisiones que condicionan el diseño (elección de componentes, arquitectura, compromisos) se anotan en `docs/decisions.md` con fecha, alternativas y motivo.
Por qué: Evita rediscutir lo ya decidido y explica el diseño a quien llegue después.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: práctica vigente en DNC

### UNI-020 · Idioma
Regla: Documentación en español; términos técnicos en su forma estándar (SPI, footprint, BOM, DRC). Los nombres de carpetas y archivos de los repos de producto van en inglés (UNI-012); el contenido de seguimiento y trazabilidad (decisiones, estado, pruebas, requisitos, compuertas, cambios, CHANGELOG) se escribe en español. Nombres de archivo en `kebab-case`, sin tildes ni ñ.
Por qué: Coherencia con Verónica y con el resto de los estándares.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-05

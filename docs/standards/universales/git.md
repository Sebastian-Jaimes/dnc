# Git y repositorios

Léelo cuando: creas un repo, haces commits o vas a liberar.

### UNI-013 · Un repo por disciplina del producto
Regla: Cada parte de un producto es un repo propio (`_hw`, `_fw`, `_mech`, `_sw`; nombres en UNI-012), con sus procesos y su versión. El producto los agrupa en GitHub con el repo que lleva su nombre (`<product>`); en el disco, los repos se ordenan por disciplina en `~/dev/<disciplina>/`.
Por qué: Cada disciplina crece como un proyecto completo; agruparlas en un solo repo lo hace crecer demasiado.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-014 · Ramas
Regla: `main` contiene solo lo liberado; el trabajo diario va en `dev` (o ramas cortas que se integran a `dev`). Se integra a `main` al liberar, con su etiqueta (UNI-011).
Por qué: `main` siempre corresponde a algo que se puede fabricar o entregar.
Se verifica con: manual
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13 (práctica vigente en DNC)

### UNI-015 · Commits
Regla: Mensajes en español, en imperativo y con prefijo de tipo: `hw:`, `fw:`, `mech:`, `docs:`, `fix:`, `chore:`. Un commit, un cambio con sentido.
Por qué: El historial se lee como registro de diseño.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: propuesta 2026-11-13

### UNI-016 · Sin archivos generados ni temporales
Regla: No se versionan respaldos de KiCad, archivos de bloqueo, compilados ni salidas regenerables. Los paquetes de fabricación no se versionan: se generan en `fabrication/draft/` (ignorado) y, al liberar, se adjuntan como `.zip` a la Release de GitHub de la etiqueta (UNI-011); `fabrication/README.md` explica dónde encontrarlos. El `.gitignore` del kit lo cubre.
Por qué: Los generados ensucian el historial y hacen dudar de cuál es la fuente.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: propuesta 2026-11-13

# Flujo de trabajo

Léelo cuando: empiezas o terminas una sesión, o vas a hacer un cambio grande.

### UNI-001 · Inicio de sesión
Regla: Al empezar a trabajar en un repo, ubica el proyecto en el registro, lee su estado (`docs/STATUS.md` o la página del proyecto) y las reglas que indica `mapa.md`, y confirma la tarea antes de actuar. La skill `/inicio` lo hace.
Por qué: Trabajar sin contexto produce cambios que contradicen decisiones previas.
Se verifica con: manual
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-002 · Cierre de sesión
Regla: Al terminar, actualiza el estado y el `CHANGELOG` si cambió algo liberable, y deja en `~/veronica/raw/pendientes/` una nota con lo aprendido (lección, decisión o mejora del estándar). La skill `/cierre` lo hace.
Por qué: Lo que no se registra al cerrar se pierde; las lecciones son la materia prima de las reglas.
Se verifica con: manual
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-003 · Plan antes de un cambio grande
Regla: Antes de un cambio grande (varios archivos, una revisión de placa, una reorganización, borrar algo), presenta el plan y espera confirmación. Nada se borra sin aprobación del usuario.
Por qué: El usuario quiere ver el plan antes; un cambio grande mal entendido cuesta más que la pregunta.
Se verifica con: manual
Aplica a: ambos
Estado: vigente
Origen: preferencia del usuario (registrada en Verónica, 2026-11-05)

### UNI-004 · Las reglas nacen del uso real
Regla: No se escriben reglas por adelantado. Una regla nueva sale de una lección, una revisión de placa o un error real, pasa por `propuestas/` y se publica con `/publicar-version`.
Por qué: Cientos de reglas sin uso no se leen ni se verifican.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-06

### UNI-005 · Compuertas aprobadas explícitamente
Regla: Una compuerta (de diseño o de producto) solo se da por pasada cuando el dueño del proyecto la aprueba de forma explícita, con su checklist completo. El agente propone; no aprueba.
Por qué: Pasar una compuerta congela decisiones caras de revertir (fabricación, herramentales, certificación).
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

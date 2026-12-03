# Privacidad y seguridad

Léelo cuando: creas un repo, eliges su modo, entregas algo a un cliente o escribes en `estandares/`.

### UNI-021 · Estándares genéricos
Regla: `estandares/` no contiene datos personales, de clientes ni del estado de proyectos concretos. Una lección de un proyecto confidencial se escribe de forma genérica antes de convertirse en regla.
Por qué: La carpeta debe poder copiarse tal cual si algún día se comparte; Verónica nunca se comparte.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-06, confirmada 2026-11-13

### UNI-022 · Nada de terceros ni del empleador
Regla: No entra a los repos, kits ni estándares material de un empleador (actual o pasado) ni de terceros sin permiso: plantillas, librerías, diseños o documentos. Solo conocimiento general.
Por qué: Riesgo legal y de confidencialidad.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-06

### UNI-023 · Sin secretos en los repos
Regla: Ningún repo contiene contraseñas, tokens, claves de API ni credenciales de dispositivos o de la nube. Van en variables de entorno o en un gestor de secretos, y el `.gitignore` excluye los archivos que los guardan.
Por qué: Un secreto subido a git queda en el historial aunque se borre después.
Se verifica con: revisión
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-05

### UNI-024 · Modo privado sin rastro de los estándares
Regla: En un repo en modo privado nada cita ni delata estos estándares: ni `docs/standards/`, ni rutas, ni IDs de reglas en commits o documentos. El `AGENTS.md` se excluye de git y el estado vive en la página del proyecto en Verónica.
Por qué: El cliente o tercero que ve el repo no debe recibir el estándar interno.
Se verifica con: revisión
Aplica a: privado
Estado: vigente
Origen: decisión del usuario 2026-11-13

### UNI-025 · Modo desconocido se trata como privado
Regla: Si un repo no está en el registro, se trata como privado hasta que el usuario decida su modo y se registre.
Por qué: Equivocarse hacia privado no expone nada; hacia público, sí.
Se verifica con: manual
Aplica a: ambos
Estado: vigente
Origen: decisión del usuario 2026-11-13

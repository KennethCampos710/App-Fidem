# Reglas de trabajo para Codex

## Antes de construir

- Lee por completo este archivo, `docs/specifications.md`, `docs/design.md`, `docs/tasks.md` y todas las referencias aprobadas en `docs/references/` antes de escribir código.
- Resume el objetivo, el flujo completo, los perfiles, las reglas, las pantallas y los criterios de aceptación.
- Identifica contradicciones o información materialmente faltante y formula únicamente las consultas necesarias.
- Presenta un plan breve de construcción y espera aprobación explícita del usuario antes de escribir código.
- No supongas que una pantalla permite acciones que no aparecen en las especificaciones.

## Autoridad documental

1. `docs/specifications.md` define comportamiento, permisos y reglas.
2. `docs/design.md` define navegación, composición y valores visuales.
3. Las pantallas aprobadas definen la apariencia.
4. `docs/tasks.md` define el orden de construcción.

Una contradicción no se resuelve por prioridad: detente, descríbela y solicita resolución.

## Límites técnicos

- Construye únicamente un prototipo frontend local, estático y responsive.
- Prefiere HTML, CSS y JavaScript nativos.
- No instales dependencias ni uses gestores de paquetes.
- No requieras compilación, servidor, backend, base de datos, autenticación real, secretos o servicios externos.
- El prototipo debe abrirse con doble clic en `index.html` o un mecanismo local equivalente.
- Usa datos ficticios locales y señala claramente que son simulados.
- No conviertas los permisos simulados en una afirmación de seguridad real.
- No envíes correos, no exportes archivos reales y no llames APIs; representa esas acciones mediante confirmaciones simuladas.
- No agregues fotografías de productos ni productos ajenos a los catálogos autorizados.

## Implementación y control

- Implementa una tarea o bloque pequeño a la vez y actualiza `docs/tasks.md` al completar cada avance.
- Mantén los identificadores `REQ-###`, `AC-###`, `UI-###` y `TASK-###` en reportes y validaciones.
- Compara cada pantalla con su referencia aprobada.
- Valida navegación, cálculos, permisos, estados normal/vacío/error, semáforos, contenido y adaptación responsive.
- Conserva el logo oficial como activo; no lo reconstruyas.
- Reporta archivos cambiados, pruebas realizadas y diferencias visuales conscientes.
- Detente antes de ampliar el alcance o inventar una decisión de negocio.

## Cierre y transferencia del prototipo

- Continúa iterando hasta que el usuario confirme explícitamente que está satisfecho con el prototipo completo.
- Una aprobación parcial, una pantalla aprobada o una tarea terminada no equivale a aprobación final.
- Tras la aprobación final, elimina únicamente temporales generados durante la construcción y conserva todo lo necesario para reproducir el resultado.
- Empaqueta en un ZIP portable el código fuente, datos ficticios locales, recursos, `AGENTS.md`, documentación y referencias aprobadas.
- Excluye cachés, dependencias, secretos, datos reales y archivos ajenos.
- Inspecciona el ZIP, confirma cómo abrirlo y resume su contenido.
- Considera ese ZIP como insumo para una etapa posterior de backend, base de datos y despliegue.
- No diseñes ni implementes la etapa posterior sin una solicitud y autorización nuevas.

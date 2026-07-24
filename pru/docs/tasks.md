# Plan de construcción — Solicitudes Crédito FIDEM

## Estado

- `[ ]` pendiente
- `[~]` en curso
- `[x]` completada
- `[!]` bloqueada

Todas las tareas comienzan pendientes. Codex debe actualizar este archivo durante la construcción del prototipo, no durante el descubrimiento.

## Preparación

### TASK-001 — Preparar prototipo local

- Estado: `[x]`
- Pantallas: todas.
- Requisitos: REQ-001–REQ-019.
- Criterios: AC-001–AC-017.
- Resultado: estructura HTML/CSS/JS nativa, recursos locales y `index.html` que abre sin instalación.
- Validación: doble clic abre el login; no hay dependencias, llamadas de red, secretos ni consola con errores.

### TASK-002 — Preparar datos ficticios y catálogo

- Estado: `[x]`
- Pantallas: UI-02–UI-09.
- Requisitos: REQ-002–REQ-018.
- Criterios: AC-002–AC-015, AC-017.
- Resultado: módulos locales para usuarios, solicitudes, 113 productos, evaluaciones, calendario, avisos y configuración.
- Validación: recuentos y marcas coinciden con las fuentes; no se incluyen datos reales, dashboards Yamaha ni ficha HJ150S.

### TASK-003 — Construir sistema visual y navegación responsive

- Estado: `[x]`
- Pantallas: todas.
- Requisitos: REQ-002, REQ-019.
- Criterios: AC-016.
- Resultado: tokens de marca, componentes reutilizables, barra lateral y navegación inferior.
- Validación: contraste AA, foco visible, teclado, icono+texto en estados y comparación con las 17 referencias.

## Recorrido principal

### TASK-004 — Construir acceso y perfiles

- Estado: `[x]`
- Pantallas: UI-01, UI-02A–E.
- Requisitos: REQ-001, REQ-002, REQ-018, REQ-019.
- Criterios: AC-001, AC-016, AC-017.
- Resultado: login, recuperación y cinco inicios navegables con permisos visibles.
- Validación: cada perfil llega a su inicio; credenciales inválidas y recuperación simulada muestran mensajes correctos.

### TASK-005 — Construir Mis solicitudes

- Estado: `[x]`
- Pantalla: UI-03.
- Requisitos: REQ-003, REQ-009.
- Criterios: AC-006, AC-008.
- Resultado: búsqueda, filtros, etapas y acciones contextuales.
- Validación: filtrar y buscar actualiza datos locales; vacío y continuación de borrador funcionan.

### TASK-006 — Construir captura de cliente y producto

- Estado: `[x]`
- Pantalla: UI-04.
- Requisitos: REQ-004, REQ-005, REQ-008.
- Criterios: AC-002, AC-003, AC-007.
- Resultado: pasos Cliente y Producto con máscara, tipos, advertencia histórica y catálogo cerrado.
- Validación: Natural/Jurídica/Colaborador, marca única/múltiple y modelo marino pasan; modelo no autorizado falla.

### TASK-007 — Construir condiciones, cálculos y documentos

- Estado: `[x]`
- Pantalla: UI-04.
- Requisitos: REQ-006, REQ-007.
- Criterios: AC-004–AC-006.
- Resultado: precio, NIO informativo, prima sincronizada, plazos, documentos, autoguardado y envío.
- Validación: prima 0/10/90%, umbral de 48 meses, tasa, monto financiado, borrador y faltantes se comportan según especificación.

### TASK-008 — Construir expediente y trazabilidad

- Estado: `[x]`
- Pantalla: UI-05.
- Requisitos: REQ-009, REQ-012, REQ-013, REQ-018.
- Criterios: AC-008, AC-011, AC-012, AC-017.
- Resultado: resumen, pestañas/acordeones, documentos, línea de tiempo, acciones y visibilidad por rol.
- Validación: notas internas no aparecen para Solicitante; etapa y disputa permanecen separadas; eventos no se editan.

### TASK-009 — Construir bandeja, toma y transferencia

- Estado: `[~]`
- Pantalla: UI-06 y acciones relacionadas de UI-05.
- Requisitos: REQ-010, REQ-014, REQ-015.
- Criterios: AC-009, AC-013.
- Resultado: filtros, orden por SLA, toma exclusiva y transferencia por Coordinador.
- Validación: dos intentos concurrentes simulados dejan un solo responsable y muestran el bloqueo al segundo.

### TASK-010 — Construir evaluación y dictamen

- Estado: `[x]`
- Pantalla: UI-07.
- Requisitos: REQ-011, REQ-012, REQ-014.
- Criterios: AC-010, AC-011, AC-013.
- Resultado: campos de evaluación, cálculo de referencia, notas separadas y acciones Devolver/Rechazar/Preaprobar.
- Validación: originales bloqueados, decisión humana, devolución única y confirmaciones de dictamen.

### TASK-011 — Construir disputa y notificaciones

- Estado: `[x]`
- Pantallas: UI-02, UI-05, UI-07.
- Requisitos: REQ-013, REQ-018.
- Criterios: AC-012, AC-017.
- Resultado: disputa desde rechazo, revisión por mismo aprobador, aviso a Coordinador y centro de notificaciones.
- Validación: resolución desfavorable conserva Rechazada; favorable cambia a Preaprobada; ambas terminan Revisada.

### TASK-012 — Construir supervisión y reportería

- Estado: `[x]`
- Pantalla: UI-08.
- Requisitos: REQ-014–REQ-016.
- Criterios: AC-013, AC-014.
- Resultado: filtros, KPIs, gráficas, carga por aprobador y exportaciones simuladas.
- Validación: pantalla es de solo lectura; filtros alteran datos locales y exportar solo muestra confirmación.

### TASK-013 — Construir configuración

- Estado: `[x]`
- Pantalla: UI-09.
- Requisitos: REQ-005, REQ-006, REQ-014, REQ-015, REQ-017.
- Criterios: AC-003–AC-005, AC-013, AC-015.
- Resultado: secciones administrativas, parámetros, SLA, calendario y auditoría local simulada.
- Validación: solo Administrador edita; valores provisionales están marcados; guardar no llama servicios externos.

## Interacciones y estados

### TASK-014 — Completar estados, permisos y errores

- Estado: `[~]`
- Pantallas: todas.
- Requisitos: REQ-001–REQ-019.
- Criterios: AC-001–AC-017.
- Resultado: estados normal, vacío, error, carga, sin permiso y confirmaciones locales.
- Validación: matriz de cinco perfiles; solicitud Natural/Jurídica/Colaborador; devolución, disputa, SLA, documentos y duplicado.

### TASK-015 — Verificar cálculos y calendario hábil

- Estado: `[~]`
- Pantallas: UI-04, UI-06–UI-09.
- Requisitos: REQ-006, REQ-014, REQ-015.
- Criterios: AC-004, AC-005, AC-013, AC-015.
- Resultado: funciones locales deterministas para prima, conversión, financiamiento, cuotas de referencia y SLA.
- Validación: casos límite de 0/10/90%, USD 1,999.99/2,000, feriado, noche, sábado y pausa única.

## Revisión visual y responsive

### TASK-016 — Comparar con referencias aprobadas

- Estado: `[~]`
- Pantallas: las 17 referencias.
- Requisitos: REQ-019 y los requisitos de cada UI.
- Criterios: AC-001–AC-017.
- Resultado: composición, contenido, jerarquía y marca alineados con `docs/design.md`.
- Validación: revisión visual a 1440×1024 y 390×844; diferencias conscientes documentadas.

### TASK-017 — Ejecutar revisión de accesibilidad

- Estado: `[~]`
- Pantallas: todas.
- Requisitos: REQ-019.
- Criterios: AC-016.
- Resultado: recorrido por teclado, foco, contraste, etiquetas, modales y texto alternativo.
- Validación: no hay bloqueos de teclado ni información comunicada exclusivamente por color.

## Validación final

### TASK-018 — Ejecutar aceptación integral

- Estado: `[ ]`
- Pantallas: todas.
- Requisitos: REQ-001–REQ-019.
- Criterios: AC-001–AC-017.
- Resultado: evidencia del recorrido completo y matriz de pruebas indicada en especificaciones.
- Validación: cinco perfiles; tres tipos de cliente; catálogo; cálculos; toma; transferencia; devolución; preaprobación; rechazo; disputa; SLA; reportes; configuración; móvil.

### TASK-019 — Preparar aprobación y transferencia

- Estado: `[ ]`
- Pantallas: todas.
- Requisitos: REQ-001–REQ-019.
- Criterios: AC-001–AC-017.
- Resultado: prototipo depurado y presentado al usuario para aprobación final explícita.
- Validación: solo después de esa aprobación, empaquetar código, datos, recursos, documentación y referencias en ZIP portable; no iniciar backend ni despliegue.

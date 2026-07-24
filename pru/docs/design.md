# Diseño del prototipo — Solicitudes Crédito FIDEM

## Identidad visual

- Logo obligatorio: `references/brand/LOGO FIDEM-02.png`; debe usarse como activo sin reconstrucción.
- Colores principales: azul marino `#15284C`, amarillo `#F6DC07` y blanco `#FFFFFF`.
- Colores semánticos: verde para dentro del objetivo, naranja para riesgo/advertencia y rojo para vencido/error. Siempre acompañar color con texto o icono.
- Tema claro, tono institucional y lenguaje directo en español.
- Tipografía: sans serif de sistema con apariencia cercana a Inter; no requiere descarga externa.
- Catálogos autorizados: `references/brand/Book 1.xlsx` y `references/brand/Precios Motores Marinos Julio.xlsx`.

## Principios y sistema visual

- Jerarquía clara: título, contexto, estado, contenido y acción principal.
- Densidad empresarial moderada, tarjetas blancas, bordes sutiles, radios medios y sombras mínimas.
- Botón primario amarillo con texto azul; secundarios delineados; acciones destructivas rojas.
- Estados en chips con etiqueta, icono y color accesible.
- Campos con etiqueta persistente, ayuda y error cercano; foco visible.
- Tablas legibles en escritorio; tarjetas, acordeones o desplazamiento controlado en móvil.
- Mensajes explícitos para datos simulados, solo lectura y acciones sin efecto externo.
- No usar fotografías de productos. Iconografía lineal, consistente y acompañada de texto cuando sea crítica.

## Mapa de pantallas

```text
UI-01 Acceso
  └─ UI-02 Inicio por perfil
      ├─ UI-03 Mis solicitudes
      │   ├─ UI-04 Nueva solicitud
      │   └─ UI-05 Expediente
      ├─ UI-06 Bandeja de trabajo
      │   └─ UI-07 Evaluación
      ├─ UI-08 Supervisión y reportería
      └─ UI-09 Configuración
```

## Navegación

- **Escritorio:** barra lateral persistente con logo, opciones por perfil y bloque de identidad; cabecera con avisos y contexto.
- **Móvil:** cabecera compacta y barra inferior de cinco destinos relevantes al perfil.
- El selector de perfil de demostración está en UI-01; al cambiar perfil se recalculan navegación, inicio, acciones y visibilidad.
- El botón Atrás conserva el contexto anterior. Las acciones principales deben permanecer visibles sin ocultar contenido.
- Solicitante usa principalmente Inicio, Solicitudes, Nueva solicitud, Avisos y Más.
- Aprobador usa Inicio, Bandeja, Asignadas, Avisos y Más.
- Supervisor, Coordinador y Administrador ven únicamente módulos acordes a su función simulada.

## Registro de pantallas aprobadas

| ID | Versión aprobada | Archivo | Aprobación | Requisitos |
|---|---:|---|---|---|
| UI-01-D | 1 | `references/screens/01 acceso escritorio.png` | 2026-07-22 | REQ-001, REQ-019 |
| UI-01-M | 1 | `references/screens/02 acceso movil.png` | 2026-07-22 | REQ-001, REQ-019 |
| UI-02A | 2 | `references/screens/03 inicio solicitante.png` | 2026-07-22 | REQ-002, REQ-018 |
| UI-02B | 2 | `references/screens/04 inicio aprobador.png` | 2026-07-22 | REQ-002, REQ-014, REQ-018 |
| UI-02C | 1 | `references/screens/05 inicio supervisor.png` | 2026-07-22 | REQ-002, REQ-016, REQ-018 |
| UI-02D | 2 | `references/screens/06 inicio coordinador.png` | 2026-07-22 | REQ-002, REQ-010, REQ-018 |
| UI-02E | 2 | `references/screens/07 inicio administrador.png` | 2026-07-22 | REQ-002, REQ-017, REQ-018 |
| UI-03 | 2 | `references/screens/08 mis solicitudes.png` | 2026-07-22 | REQ-003, REQ-009 |
| UI-04-D | 1 | `references/screens/09 nueva solicitud escritorio.png` | 2026-07-22 | REQ-004–REQ-008, REQ-019 |
| UI-04-M | 1 | `references/screens/10 nueva solicitud movil.png` | 2026-07-22 | REQ-004–REQ-008, REQ-019 |
| UI-05-D | 2 | `references/screens/11 expediente escritorio.png` | 2026-07-22 | REQ-009–REQ-013, REQ-018 |
| UI-05-M | 1 | `references/screens/12 expediente movil.png` | 2026-07-22 | REQ-009–REQ-013, REQ-018, REQ-019 |
| UI-06 | 2 | `references/screens/13 bandeja de trabajo.png` | 2026-07-22 | REQ-010, REQ-014, REQ-015 |
| UI-07-D | 2 | `references/screens/14 evaluacion escritorio.png` | 2026-07-22 | REQ-011–REQ-014 |
| UI-07-M | 1 | `references/screens/15 evaluacion movil.png` | 2026-07-22 | REQ-011–REQ-014, REQ-019 |
| UI-08 | 1 | `references/screens/16 supervision y reportería.png` | 2026-07-22 | REQ-014–REQ-016 |
| UI-09 | 1 | `references/screens/17 configuracion.png` | 2026-07-22 | REQ-005, REQ-006, REQ-014, REQ-015, REQ-017 |

## Pantallas

### UI-01 — Acceso institucional

- Estado: Aprobada en escritorio y móvil.
- Referencias: `references/screens/01 acceso escritorio.png`, `references/screens/02 acceso movil.png`.
- Requisitos: REQ-001, REQ-019. Criterios: AC-001, AC-016.

#### Propósito
Permitir entrar al entorno ficticio y elegir un perfil de demostración.

#### Usuario y punto de entrada
Todos los perfiles; primera pantalla del prototipo. Sale hacia la variante de UI-02 correspondiente.

#### Elementos y datos
Logo oficial, correo y contraseña ficticios, mostrar/ocultar contraseña, recordar, recuperación simulada, selector de perfil y aviso de demostración.

#### Acciones
Iniciar sesión, recuperar acceso y cambiar perfil.

#### Estados, validaciones y errores
Vacío, credenciales inválidas, carga breve, acceso correcto y confirmación de recuperación simulada.

#### Comportamiento responsive
Tarjeta centrada en escritorio; composición vertical y controles táctiles amplios en móvil.

#### Debe conservarse
Logo, jerarquía, mensaje simulado, selector y ausencia de registro real.

#### Codex puede adaptar
Texto auxiliar y espaciado para evitar desbordes.

### UI-02 — Inicio por perfil

- Estado: cinco variantes aprobadas.
- Referencias: `references/screens/03 inicio solicitante.png`, `references/screens/04 inicio aprobador.png`, `references/screens/05 inicio supervisor.png`, `references/screens/06 inicio coordinador.png`, `references/screens/07 inicio administrador.png`.
- Requisitos: REQ-002, REQ-010, REQ-014, REQ-016–REQ-018. Criterios: AC-001, AC-009, AC-013–AC-015, AC-017.

#### Propósito
Dar a cada perfil una lectura inmediata de trabajo, alertas y accesos permitidos.

#### Usuario y punto de entrada
Después de UI-01. Solicitante inicia o sigue solicitudes; Aprobador abre bandeja/asignadas; Supervisor observa; Coordinador gestiona carga; Administrador configura.

#### Elementos y datos
Saludo, rol visible, tarjetas de resumen, lista priorizada, avisos y accesos rápidos. Los valores son ficticios y consistentes con las demás pantallas.

#### Acciones
Navegar a módulos; no ejecutar dictámenes o configuración directamente desde tarjetas informativas.

#### Estados, validaciones y errores
Con trabajo, sin trabajo, avisos sin leer y contador vacío.

#### Comportamiento responsive
La cuadrícula se apila y la barra lateral se convierte en navegación inferior.

#### Debe conservarse
Diferencias de permisos, componentes compartidos y perfil siempre identificable.

#### Codex puede adaptar
Cantidad de filas visibles y orden secundario según ancho.

### UI-03 — Mis solicitudes

- Estado: Aprobada.
- Referencia: `references/screens/08 mis solicitudes.png`.
- Requisitos: REQ-003, REQ-009. Criterios: AC-006, AC-008.

#### Propósito
Buscar, filtrar, continuar o consultar solicitudes del Solicitante.

#### Usuario y punto de entrada
Solicitante desde Inicio o navegación lateral.

#### Elementos y datos
Título, acción Nueva solicitud, búsqueda, filtros por etapa/fecha, resumen por estado y listado con número, cliente, producto, fecha, etapa y acción contextual.

#### Acciones
Crear, continuar borrador/corrección, abrir expediente y limpiar filtros.

#### Estados, validaciones y errores
Lista poblada, sin resultados, filtro activo y carga local.

#### Comportamiento responsive
Tabla pasa a tarjetas con la acción principal visible.

#### Debe conservarse
Etapas oficiales y claridad entre continuar y consultar.

#### Codex puede adaptar
Columnas secundarias y paginación simulada.

### UI-04 — Nueva solicitud

- Estado: Aprobada en escritorio y móvil.
- Referencias: `references/screens/09 nueva solicitud escritorio.png`, `references/screens/10 nueva solicitud movil.png`.
- Requisitos: REQ-004–REQ-008, REQ-019. Criterios: AC-002–AC-007, AC-016.

#### Propósito
Capturar una solicitud completa en cuatro pasos sin perder el avance.

#### Usuario y punto de entrada
Solicitante desde Inicio o UI-03. Sale a UI-03 como borrador o a UI-05 tras enviar.

#### Elementos y datos
Stepper: Cliente, Producto, Condiciones, Documentos; tipo de cliente; identificación; Marca → Modelo; precio USD; NIO informativo; prima; plazo; documentos dinámicos; resumen.

#### Acciones
Anterior, Continuar, Guardar borrador, cargar/quitar documento simulado y Enviar.

#### Estados, validaciones y errores
Autoguardado, máscara de cédula, advertencia de duplicado, modelo no autorizado, prima fuera de rango, 48 meses bloqueado y documentos faltantes.

#### Comportamiento responsive
Stepper compacto, campos apilados y barra inferior de acciones; nunca ocultar errores con la barra fija.

#### Debe conservarse
Cuatro pasos, reglas numéricas, catálogo cerrado y advertencia no bloqueante.

#### Codex puede adaptar
Agrupación visual de campos y longitud de ayudas.

### UI-05 — Expediente

- Estado: Aprobada en escritorio y móvil.
- Referencias: `references/screens/11 expediente escritorio.png`, `references/screens/12 expediente movil.png`.
- Requisitos: REQ-009–REQ-013, REQ-018, REQ-019. Criterios: AC-008–AC-012, AC-016, AC-017.

#### Propósito
Ser la fuente visual del caso, su estado, documentos, responsables y eventos.

#### Usuario y punto de entrada
Todos los perfiles autorizados desde listados, bandeja o avisos; acciones dependen de rol/etapa.

#### Elementos y datos
Número, etapa, disputa, SLA, resumen, pestañas Datos/Créditos/Historial/Documentos, línea de tiempo inmutable, responsables, notas visibles y restringidas.

#### Acciones
Continuar corrección, disputar, tomar, transferir o ir a evaluación según permiso.

#### Estados, validaciones y errores
Borrador, esperando, preaprobada, rechazada; sin disputa, disputada, revisada; documentos observados; acción no autorizada.

#### Comportamiento responsive
Pestañas se convierten en acordeones; acciones contextuales permanecen accesibles.

#### Debe conservarse
Separación etapa/disputa, línea de tiempo, visibilidad de notas y etiquetas de solo lectura.

#### Codex puede adaptar
Cantidad de eventos visibles antes de “Ver más”.

### UI-06 — Bandeja de trabajo

- Estado: Aprobada.
- Referencia: `references/screens/13 bandeja de trabajo.png`.
- Requisitos: REQ-010, REQ-014, REQ-015. Criterios: AC-009, AC-013.

#### Propósito
Priorizar casos disponibles y tomarlos sin colisión.

#### Usuario y punto de entrada
Aprobador desde Inicio; Coordinador puede inspeccionar y transferir desde su experiencia.

#### Elementos y datos
Filtros, búsqueda, contadores, tabla con solicitud, cliente, producto, ingreso, antigüedad, SLA de toma y acción Tomar.

#### Acciones
Filtrar, ordenar, abrir, tomar y confirmar bloqueo concurrente.

#### Estados, validaciones y errores
Disponible, tomado por otro, SLA verde/naranja/rojo, lista vacía y transferencia simulada.

#### Comportamiento responsive
Fuera de esta referencia se adapta a tarjetas; no intentar comprimir todas las columnas.

#### Debe conservarse
Prioridad por SLA y una sola asignación activa por caso.

#### Codex puede adaptar
Orden inicial de filtros secundarios.

### UI-07 — Evaluación

- Estado: Aprobada en escritorio y móvil.
- Referencias: `references/screens/14 evaluacion escritorio.png`, `references/screens/15 evaluacion movil.png`.
- Requisitos: REQ-011–REQ-014, REQ-019. Criterios: AC-010–AC-013, AC-016.

#### Propósito
Permitir al Aprobador documentar una evaluación y emitir decisión humana.

#### Usuario y punto de entrada
Aprobador desde bandeja, asignadas o expediente tomado.

#### Elementos y datos
Resumen bloqueado, SLA, pestañas, ingreso validado, fecha de filtrado, cliente recurrente, observaciones, cálculo de referencia, recomendación visible y notas internas.

#### Acciones
Devolver, Rechazar y Preaprobar con confirmaciones; no editar la solicitud original.

#### Estados, validaciones y errores
En evaluación, faltan campos, devolución ya usada, SLA por semáforo y confirmación de dictamen.

#### Comportamiento responsive
Paneles se apilan; secciones se vuelven acordeones; las tres acciones quedan fijas sobre la navegación inferior.

#### Debe conservarse
Valores coherentes, datos bloqueados, distinción de notas y ausencia de recomendación automática.

#### Codex puede adaptar
Altura de campos y presentación del cálculo mientras mantenga todos los valores.

### UI-08 — Supervisión y reportería

- Estado: Aprobada.
- Referencia: `references/screens/16 supervision y reportería.png`.
- Requisitos: REQ-014–REQ-016. Criterios: AC-013, AC-014.

#### Propósito
Mostrar desempeño operativo, cumplimiento y carga sin modificar casos.

#### Usuario y punto de entrada
Supervisor desde Inicio o Reportes; Coordinador puede reutilizar una vista adaptada a sus permisos.

#### Elementos y datos
Periodo, filtros, KPIs, solicitudes por etapa, cumplimiento de los tres SLA, tendencia, motivos de rechazo y carga por aprobador.

#### Acciones
Filtrar, limpiar, ver detalle del equipo y exportar Excel/PDF de forma simulada.

#### Estados, validaciones y errores
Datos, sin resultados, filtros activos y confirmación de exportación simulada.

#### Comportamiento responsive
Las tarjetas y gráficas se apilan; tablas se convierten en tarjetas o permiten desplazamiento accesible.

#### Debe conservarse
Solo lectura, SLA separados, etiquetas y leyendas que no dependan solo del color.

#### Codex puede adaptar
Tipo exacto de gráfica si conserva categorías, valores y legibilidad.

### UI-09 — Configuración

- Estado: Aprobada.
- Referencia: `references/screens/17 configuracion.png`.
- Requisitos: REQ-005, REQ-006, REQ-014, REQ-015, REQ-017. Criterios: AC-003–AC-005, AC-013, AC-015.

#### Propósito
Representar parámetros operativos administrables en el prototipo.

#### Usuario y punto de entrada
Administrador desde Inicio o navegación; ningún otro perfil ve controles editables.

#### Elementos y datos
Menú secundario, conteo de 113 productos, tasa de cambio, prima, vigencia provisional, plazos, tasas mensuales por excepción de producto/marca y rango de precio, SLA, horario, feriados y auditoría simulada.

#### Acciones
Cambiar controles locales, agregar feriado, descartar y guardar configuración simulada.

#### Estados, validaciones y errores
Cambio sin guardar, valor inválido, guardado local confirmado y etiqueta provisional.

#### Comportamiento responsive
Menú secundario se convierte en selector; secciones apiladas y acciones persistentes sin cubrir contenido.

#### Debe conservarse
Valores acordados, etiquetas provisionales, exclusividad de Administrador y ausencia de persistencia externa.

#### Codex puede adaptar
Distribución de tarjetas y control de fecha nativo.

## Información conceptual

### Entidades

- **Usuario:** id, nombre ficticio, perfil, equipo y estado.
- **Solicitud:** número, tipo de cliente, cliente, producto, condiciones, documentos, etapa, disputa, responsable y fechas.
- **Producto:** marca, modelo, categoría y fuente autorizada.
- **Evaluación:** ingreso validado, filtrado, recurrencia, observaciones, cálculos, recomendación, nota interna y dictamen.
- **Evento:** fecha, actor, acción y detalle inmutable.
- **SLA:** tipo, inicio, pausas permitidas, tiempo hábil, semáforo y vencimiento.
- **Notificación:** destinatario, evento, canal simulado y lectura.
- **Configuración:** parámetros financieros, calendario, motivos, usuarios, permisos y auditoría.

### Estados

- Etapa: Borrador → Esperando evaluación → Preaprobada o Rechazada.
- Corrección: no solicitada → pendiente → corregida; solo una vez.
- Disputa: Sin disputa → Disputada → Revisada.
- Asignación: disponible → tomada → transferida/resuelta.

## Accesibilidad y contenido

- Objetivo WCAG 2.2 AA: contraste, foco, orden lógico, etiquetas, teclado y áreas táctiles mínimas.
- Los semáforos incluyen palabra e icono; no dependen solo de color.
- Errores indican problema y corrección; no desaparecen al perder foco.
- Tablas tienen encabezados; gráficas tienen leyenda y resumen textual.
- Modales atrapan foco y devuelven el foco al elemento de origen.
- Fechas usan `dd mmm aaaa`; USD se muestra con separador de miles y dos decimales cuando corresponde.
- Todo dato personal, correo, monto e historial mostrado debe ser ficticio.

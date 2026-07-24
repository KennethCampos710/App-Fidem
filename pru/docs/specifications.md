# Especificaciones — Solicitudes Crédito FIDEM

## Problema

FIDEM necesita representar de forma coherente el ciclo de una solicitud de crédito: captura, seguimiento, asignación, evaluación, devolución única, dictamen y disputa. El proceso debe hacer visibles los responsables, tiempos de servicio, reglas financieras y documentos sin depender de hojas aisladas ni de integraciones reales.

## Usuario principal

El recorrido principal lo realizan Solicitante y Aprobador. Supervisor, Coordinador y Administrador observan o gestionan el proceso según permisos simulados.

- **Solicitante:** crea, corrige una vez, consulta y disputa una solicitud rechazada.
- **Aprobador:** toma casos, evalúa, devuelve una vez, preaprueba, rechaza y revisa sus disputas.
- **Supervisor:** consulta desempeño, SLA y reportes sin modificar expedientes.
- **Coordinador:** vigila la operación, recibe avisos de disputa y transfiere asignaciones.
- **Administrador:** configura catálogos, perfiles, motivos, parámetros, SLA y calendario.

## Objetivo del prototipo

Demostrar de extremo a extremo, con datos ficticios, que cada perfil puede completar o supervisar su parte del proceso, comprender el estado del expediente y reconocer los límites de sus permisos. Debe ser local, estático, responsive y utilizable sin instalación ni servicios externos.

## Alcance

- Acceso institucional simulado con selector de perfil y recuperación ficticia.
- Cinco experiencias de inicio según perfil.
- Creación y seguimiento de solicitudes Natural, Jurídica y Colaborador.
- Catálogo cerrado de 113 productos autorizados.
- Formulario guiado de cuatro pasos, autoguardado y borrador manual.
- Expediente, bandeja, toma concurrente simulada y evaluación humana.
- Devolución única, preaprobación, rechazo y disputa.
- SLA de toma, evaluación, disputa y tiempo total.
- Supervisión, reportes, notificaciones y exportaciones simuladas.
- Configuración visible para Administrador.
- Adaptación de escritorio a móvil y cumplimiento WCAG 2.2 AA.

## Fuera de alcance

- Backend, base de datos, autenticación o autorización reales.
- Correos reales, servicios externos, APIs, almacenamiento remoto o despliegue.
- Decisión crediticia automática o integración con centrales de riesgo.
- Exportaciones Excel/PDF reales.
- Fotografías de productos, dashboards Yamaha y ficha HJ150S.
- Datos personales reales, secretos o credenciales funcionales.
- Diseño de la etapa productiva posterior.

## Flujo principal

1. El usuario entra con credenciales ficticias y selecciona un perfil de demostración.
2. Solicitante abre una nueva solicitud, elige tipo de cliente y completa cuatro pasos.
3. El sistema simulado valida campos, documentos, prima, plazo y catálogo; permite guardar borrador.
4. Al enviar, la solicitud pasa a **Esperando evaluación** y aparece en la bandeja.
5. Un Aprobador la toma; el caso queda bloqueado para otros aprobadores.
6. El Aprobador revisa datos bloqueados, completa la evaluación y emite un dictamen humano.
7. Si preaprueba, la etapa pasa a **Preaprobada**; si rechaza, pasa a **Rechazada**.
8. Si devuelve, Solicitante corrige una sola vez; el SLA de evaluación se pausa durante esa corrección.
9. Solicitante puede disputar una solicitud rechazada; el mismo Aprobador la revisa y el Coordinador recibe aviso.
10. Una resolución favorable cambia la etapa a **Preaprobada**; una desfavorable conserva **Rechazada** y marca la disputa **Revisada**.
11. Supervisor y Coordinador consultan operación y SLA; Administrador modifica parámetros simulados.

## Escenarios alternativos y errores

- Credenciales vacías o inválidas muestran error local sin revelar información.
- Recuperación de contraseña confirma un envío simulado.
- Cédula coincidente en el historial muestra advertencia no bloqueante.
- Marca con una sola opción se autocompleta; con varias exige selección.
- Modelo fuera de catálogo no puede registrarse.
- Documentos faltantes impiden enviar, pero permiten conservar borrador.
- Plazo de 48 meses se bloquea si el precio es menor a USD 2,000.
- Prima fuera de 0%–90% muestra error y no permite avanzar.
- Si otro aprobador ya tomó el caso, se impide la toma y se informa quién lo posee.
- Una segunda devolución se bloquea.
- Solo una solicitud rechazada admite disputa.
- Campos originales del expediente permanecen bloqueados durante evaluación.
- Un feriado o periodo fuera del horario laboral no consume SLA operativo.

## Requisitos funcionales

### REQ-001 — Acceso simulado por perfil

- Actor: todos los perfiles.
- Capacidad: ingresar con correo y contraseña ficticios, recuperar acceso de forma simulada y elegir perfil de demostración.
- Condición: no existe autenticación real.
- Resultado: navegación al inicio correspondiente y etiqueta visible de entorno simulado.

### REQ-002 — Inicio adaptado al rol

- Actor: todos los perfiles.
- Capacidad: ver resumen, accesos y avisos relevantes a sus permisos.
- Condición: cinco variantes comparten el mismo sistema visual.
- Resultado: cada perfil identifica su siguiente acción sin ver controles no autorizados.

### REQ-003 — Listar y localizar solicitudes propias

- Actor: Solicitante.
- Capacidad: buscar, filtrar y abrir solicitudes por etapa.
- Condición: datos ficticios locales.
- Resultado: acceso a expediente o continuación de borrador/corrección.

### REQ-004 — Registrar solicitante

- Actor: Solicitante.
- Capacidad: crear Natural, Jurídica o Colaborador.
- Condición: Natural y Colaborador usan cédula numérica `XXX-XXXXXX-XXXX`; pasaporte, residencia y RUC son libres en esta fase.
- Resultado: datos validados y guardados localmente.

### REQ-005 — Elegir producto autorizado

- Actor: Solicitante.
- Capacidad: seleccionar Marca → Modelo mediante autocompletado cerrado.
- Condición: 113 productos: 77 de GENESIS/HERO/YADEA/YAMAHA y 36 de YAMAHA MOTORES MARINOS; marca única se autocompleta.
- Resultado: no se admiten valores fuera de catálogo.

### REQ-006 — Configurar condiciones financieras

- Actor: Solicitante.
- Capacidad: registrar precio USD, prima por monto o porcentaje y plazo.
- Condición: prima sincronizada, valor inicial 10%, rango 0%–90%; plazos 3, 6, 12, 18, 24 y 36; 48 solo con precio ≥ USD 2,000.
- Resultado: cálculo coherente y visualización NIO opcional a 36.6243.

### REQ-007 — Completar formulario y documentos

- Actor: Solicitante.
- Capacidad: recorrer cuatro pasos, adjuntar documentos simulados, autoguardar y guardar borrador manual.
- Condición: documentos varían por tipo de cliente.
- Resultado: envío solo cuando los requisitos obligatorios están completos.

### REQ-008 — Advertir coincidencia de cédula

- Actor: Solicitante.
- Capacidad: reconocer que existe una cédula igual en cualquier etapa histórica.
- Condición: la coincidencia no bloquea.
- Resultado: advertencia visible y opción de continuar.

### REQ-009 — Consultar expediente y trazabilidad

- Actor: perfiles con acceso al caso.
- Capacidad: revisar resumen, documentos, historial y línea de tiempo inmutable.
- Condición: notas internas solo son visibles para Crédito.
- Resultado: contenido y acciones cambian según rol y estado.

### REQ-010 — Tomar y transferir casos

- Actor: Aprobador y Coordinador.
- Capacidad: tomar un caso disponible; Coordinador puede transferirlo.
- Condición: un caso no puede quedar tomado simultáneamente por dos aprobadores.
- Resultado: responsable y evento quedan reflejados en la línea de tiempo simulada.

### REQ-011 — Evaluar y dictaminar

- Actor: Aprobador.
- Capacidad: registrar ingreso validado, filtrado, recurrencia, observaciones, recomendación y notas internas; devolver, rechazar o preaprobar.
- Condición: datos originales bloqueados y decisión siempre humana.
- Resultado: etapa, avisos y trazabilidad se actualizan de forma simulada.

### REQ-012 — Gestionar devolución única

- Actor: Aprobador y Solicitante.
- Capacidad: solicitar corrección y reenviar.
- Condición: máximo una devolución; SLA de evaluación pausado mientras espera corrección.
- Resultado: expediente corregido vuelve al mismo flujo de evaluación.

### REQ-013 — Gestionar disputa

- Actor: Solicitante, Aprobador y Coordinador.
- Capacidad: disputar un rechazo y resolverlo.
- Condición: mismo aprobador revisa; etapa permanece Rechazada mientras se revisa; Coordinador recibe aviso.
- Resultado: resolución favorable cambia a Preaprobada; desfavorable conserva Rechazada; disputa termina Revisada.

### REQ-014 — Calcular y mostrar SLA

- Actor: Aprobador, Supervisor y Coordinador.
- Capacidad: ver semáforos de toma, evaluación, disputa y total.
- Condición: toma 30/60 min; evaluación 1/4 h desde la toma; disputa 1/4 h; tiempo total no se pausa.
- Resultado: verde, naranja y rojo reflejan tiempo hábil consumido.

### REQ-015 — Aplicar calendario laboral

- Actor: sistema simulado y Administrador.
- Capacidad: calcular tiempo hábil y configurar feriados.
- Condición: L–V 08:00–17:30, sábado 08:00–12:00, domingo cerrado.
- Resultado: los SLA operativos excluyen periodos no laborables.

### REQ-016 — Supervisar y reportar

- Actor: Supervisor y Coordinador.
- Capacidad: filtrar indicadores, etapas, SLA, motivos y carga por aprobador.
- Condición: vista de solo lectura; Excel/PDF simulados.
- Resultado: análisis operativo sin modificar expedientes.

### REQ-017 — Configurar el prototipo

- Actor: Administrador.
- Capacidad: explorar usuarios, equipos, catálogo, permisos, motivos, parámetros financieros, SLA, calendario y auditoría.
- Condición: cambios locales simulados y auditables.
- Resultado: confirmación visible de configuración sin persistencia externa.

### REQ-018 — Notificar acciones

- Actor: todos los perfiles.
- Capacidad: recibir avisos dentro de la plataforma y confirmaciones de email simulado.
- Condición: solo eventos pertinentes al rol.
- Resultado: contador, centro de avisos y estado leído/no leído.

### REQ-019 — Accesibilidad y adaptación

- Actor: todos los perfiles.
- Capacidad: operar en escritorio y móvil con teclado, foco visible y contraste AA.
- Condición: navegación lateral en escritorio y barra inferior en móvil.
- Resultado: flujo comprensible sin depender únicamente del color.

## Reglas de negocio

- Etapas primarias: **Borrador**, **Esperando evaluación**, **Preaprobada**, **Rechazada**.
- Estado de disputa: **Sin disputa**, **Disputada**, **Revisada**.
- La tasa es mensual, parametrizable y no sustituye el dictamen humano.
- La tasa se determina en este orden: modelo PW50 4.5%; marca YADEA 4.5%; después rango de precio.
- Rangos de precio: menor de USD 2,500 = 4.5%; desde USD 2,500 y menor de USD 3,000 = 4.0%; desde USD 3,000 y menor de USD 5,000 = 3.5%; desde USD 5,000 = 3.0%.
- Monto a financiar = precio − prima.
- Monto y porcentaje de prima permanecen sincronizados.
- Conversión NIO es informativa y usa 36.6243; el registro principal permanece en USD.
- La preaprobación se muestra con vigencia provisional de 30 días.
- Semáforo de toma: verde ≤30 min, naranja >30 y ≤60, rojo >60.
- Semáforo de evaluación/disputa: verde ≤1 h, naranja >1 y ≤4, rojo >4.
- Solo la única corrección pausa el SLA de evaluación; el tiempo total no se pausa.
- La disputa no crea una etapa primaria nueva.
- Notas internas nunca son visibles para Solicitante.
- Todos los nombres, montos, fechas, documentos y credenciales son ficticios.

## Datos simulados

- Usuarios ficticios para los cinco perfiles.
- Solicitudes representativas en todas las etapas y estados de disputa.
- Clientes Natural, Jurídica y Colaborador.
- Catálogo local derivado de los dos Excel autorizados.
- Casos de prueba con marcas de una y varias opciones, incluido un modelo marino.
- Documentos con estados completo, pendiente y observado.
- Calendario con feriados configurables ficticios.
- Avisos, emails y exportaciones representados mediante confirmaciones locales.

## Criterios de aceptación

### AC-001 — Acceso por perfil
- Dado: el login institucional.
- Cuando: se completan credenciales ficticias y se elige un perfil.
- Entonces: abre el inicio correcto y la recuperación confirma un envío simulado.
- Evidencia: UI-01 y UI-02A–E.

### AC-002 — Tipos de cliente e identificación
- Dado: una nueva solicitud.
- Cuando: se elige Natural, Jurídica o Colaborador.
- Entonces: aparecen campos y documentos correspondientes; Natural y Colaborador aplican la máscara definida.
- Evidencia: UI-04.

### AC-003 — Catálogo cerrado
- Dado: selección de producto.
- Cuando: se elige una marca.
- Entonces: solo aparecen modelos autorizados y una marca única se autocompleta.
- Evidencia: UI-04 y datos locales de catálogo.

### AC-004 — Condiciones financieras
- Dado: precio y prima.
- Cuando: cambia monto o porcentaje.
- Entonces: ambos se sincronizan; se aceptan 0%, 10% y 90%, y se rechazan valores fuera del rango.
- Evidencia: UI-04 y pruebas de cálculo.

### AC-005 — Regla de 48 meses
- Dado: plazo solicitado.
- Cuando: el precio es menor a USD 2,000.
- Entonces: 48 meses está deshabilitado con explicación; al alcanzar el umbral se habilita.
- Evidencia: UI-04/UI-09.

### AC-006 — Borrador, autoguardado y documentos
- Dado: formulario incompleto.
- Cuando: se navega o guarda.
- Entonces: conserva datos localmente; documentos faltantes bloquean enviar pero no guardar borrador.
- Evidencia: UI-04 y UI-03.

### AC-007 — Coincidencia histórica
- Dado: una cédula presente en cualquier etapa.
- Cuando: se valida la identificación.
- Entonces: aparece advertencia no bloqueante y se puede continuar.
- Evidencia: UI-04.

### AC-008 — Expediente y permisos
- Dado: un expediente.
- Cuando: lo abre cada perfil permitido.
- Entonces: ve información y acciones autorizadas; Solicitante no ve notas internas.
- Evidencia: UI-05.

### AC-009 — Exclusión de toma concurrente
- Dado: dos aprobadores sobre el mismo caso.
- Cuando: uno lo toma primero.
- Entonces: el segundo recibe bloqueo informativo; Coordinador puede transferirlo.
- Evidencia: UI-06 y UI-05.

### AC-010 — Evaluación humana
- Dado: un caso tomado.
- Cuando: Aprobador evalúa.
- Entonces: datos originales siguen bloqueados y no existe recomendación automática; puede devolver, rechazar o preaprobar.
- Evidencia: UI-07.

### AC-011 — Devolución única y pausa
- Dado: una solicitud en evaluación.
- Cuando: se devuelve por primera vez.
- Entonces: Solicitante puede corregir y el SLA de evaluación se pausa; una segunda devolución queda bloqueada.
- Evidencia: UI-05/UI-07 y línea de tiempo.

### AC-012 — Disputa
- Dado: solicitud Rechazada.
- Cuando: Solicitante disputa.
- Entonces: el mismo Aprobador revisa, Coordinador recibe aviso y la etapa se conserva hasta una resolución favorable.
- Evidencia: UI-05/UI-07 y avisos.

### AC-013 — SLA y calendario
- Dado: tiempos dentro, cerca y fuera del objetivo.
- Cuando: transcurre tiempo hábil incluyendo un feriado.
- Entonces: cada SLA usa su umbral, el total no se pausa y el periodo no laborable se excluye.
- Evidencia: UI-06/UI-07/UI-08/UI-09.

### AC-014 — Supervisión y exportación simulada
- Dado: Supervisor.
- Cuando: aplica filtros o exporta.
- Entonces: las métricas cambian con datos locales y aparece confirmación de Excel/PDF simulado sin descargar información real.
- Evidencia: UI-08.

### AC-015 — Configuración simulada
- Dado: Administrador.
- Cuando: modifica parámetros y guarda.
- Entonces: confirma el cambio local, lo refleja en auditoría simulada y no llama servicios externos.
- Evidencia: UI-09.

### AC-016 — Responsive y accesibilidad
- Dado: anchos de escritorio y móvil.
- Cuando: se recorren acceso, formulario, expediente y evaluación.
- Entonces: navegación y contenido se adaptan, mantienen foco visible, etiquetas y contraste AA.
- Evidencia: UI-01, UI-04, UI-05 y UI-07 en ambas variantes.

### AC-017 — Notificaciones por rol
- Dado: un evento accionable.
- Cuando: cambia una solicitud, devolución o disputa.
- Entonces: los perfiles pertinentes reciben aviso local y confirmación de email simulado.
- Evidencia: UI-02A–E y centro de avisos.

## Matriz de trazabilidad

| Requisito | Criterios | Pantallas | Tareas |
|---|---|---|---|
| REQ-001 | AC-001, AC-016 | UI-01-D, UI-01-M | TASK-004 |
| REQ-002 | AC-001, AC-017 | UI-02A, UI-02B, UI-02C, UI-02D, UI-02E | TASK-003, TASK-004 |
| REQ-003 | AC-006, AC-008 | UI-03 | TASK-005 |
| REQ-004 | AC-002 | UI-04-D, UI-04-M | TASK-006 |
| REQ-005 | AC-003 | UI-04-D, UI-04-M, UI-09 | TASK-002, TASK-006, TASK-013 |
| REQ-006 | AC-004, AC-005 | UI-04-D, UI-04-M, UI-09 | TASK-007, TASK-015 |
| REQ-007 | AC-006 | UI-04-D, UI-04-M | TASK-007 |
| REQ-008 | AC-007 | UI-04-D, UI-04-M | TASK-006 |
| REQ-009 | AC-008 | UI-03, UI-05-D, UI-05-M | TASK-005, TASK-008 |
| REQ-010 | AC-009 | UI-05-D, UI-05-M, UI-06 | TASK-009 |
| REQ-011 | AC-010 | UI-07-D, UI-07-M | TASK-010 |
| REQ-012 | AC-011 | UI-05-D, UI-05-M, UI-07-D, UI-07-M | TASK-008, TASK-010 |
| REQ-013 | AC-012, AC-017 | UI-05-D, UI-05-M, UI-07-D, UI-07-M | TASK-008, TASK-011 |
| REQ-014 | AC-013 | UI-06, UI-07-D, UI-07-M, UI-08, UI-09 | TASK-009, TASK-010, TASK-012, TASK-013, TASK-015 |
| REQ-015 | AC-013 | UI-06, UI-08, UI-09 | TASK-009, TASK-012, TASK-013, TASK-015 |
| REQ-016 | AC-014 | UI-08 | TASK-012 |
| REQ-017 | AC-015 | UI-02E, UI-09 | TASK-013 |
| REQ-018 | AC-017 | UI-02A, UI-02B, UI-02C, UI-02D, UI-02E, UI-05-D, UI-05-M | TASK-004, TASK-008, TASK-011 |
| REQ-019 | AC-016 | UI-01-D, UI-01-M, UI-04-D, UI-04-M, UI-05-D, UI-05-M, UI-07-D, UI-07-M | TASK-003, TASK-016, TASK-017 |

## Pendientes vigentes

- **P-001, no bloqueante:** validar el formato definitivo del RUC antes de producción; permanece libre en el prototipo.
- **P-002, resuelto el 2026-07-22:** el documento original confirma que la tasa es mensual y depende primero de PW50/YADEA y después del rango de precio.
- **P-003, no bloqueante:** confirmar la vigencia de preaprobación de 30 días; el prototipo la etiqueta como provisional.

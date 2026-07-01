# Backlog de User Stories — FlowSync MVP

> **Fuente única**: PRD FlowSync v1.0 (Q3 2026)
> **Alcance**: exclusivamente funcionalidades marcadas como parte del MVP. No se incluye ninguna funcionalidad post-MVP (equipos, calendarios no Google, notificaciones, app nativa, etiquetas/proyectos/subtareas).
> **Exclusión explícita relevante**: la sincronización inversa completa (editar un evento en Google Calendar y reflejarlo en la tarea) **no está comprometida** en el MVP según el PRD — requiere un spike técnico previo. No se genera ninguna story para este comportamiento.

---

## Índice de épicas

| # | Épica | Stories |
|---|-------|---------|
| 1 | Autenticación y Gestión de Cuenta | US-001 – US-003 |
| 2 | Gestión de Tareas (CRUD) | US-004 – US-008 |
| 3 | Organización y Filtrado | US-009 – US-011 |
| 4 | Exportación de Datos | US-012 |
| 5 | Sincronización con Google Calendar | US-013 – US-018 |

**Total: 18 user stories.**

---

## Épica: Autenticación y Gestión de Cuenta

> **Objetivo:** Garantizar que cada profesional del conocimiento tenga acceso individual y seguro a su propio espacio de tareas, con aislamiento total de datos entre usuarios.

### [US-001] Registro de nueva cuenta

**Story:** Como visitante, quiero crear una cuenta con mi email y contraseña, para poder acceder a FlowSync y empezar a gestionar mis tareas de forma individual.

**ACs:**
- AC-1: Given que soy un visitante sin cuenta / When introduzco un email no registrado y una contraseña de 8 o más caracteres y confirmo el registro / Then el sistema crea mi cuenta y me deja autenticado.
- AC-2: Given que introduzco una contraseña de menos de 8 caracteres / When intento enviar el formulario de registro / Then el sistema muestra un mensaje de error comprensible indicando el mínimo de 8 caracteres, sin exponer un error técnico.
- AC-3: Given que el email que introduzco ya está registrado / When intento crear la cuenta / Then el sistema me informa de que el email ya existe y me ofrece la opción de ir a inicio de sesión.
- AC-4: Given que acabo de completar el registro con éxito / When accedo por primera vez a FlowSync / Then veo una pantalla de bienvenida que explica en una frase qué hace FlowSync y me invita a crear mi primera tarea.

---

### [US-002] Inicio de sesión

**Story:** Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder de forma segura a mis propias tareas.

**ACs:**
- AC-1: Given que tengo una cuenta creada / When introduzco mi email y contraseña correctos / Then el sistema me autentica y me da acceso a mi listado de tareas.
- AC-2: Given que introduzco credenciales incorrectas / When intento iniciar sesión / Then el sistema muestra un mensaje de error comprensible indicando que el email o la contraseña no son correctos, sin exponer un error técnico.
- AC-3: Given que he iniciado sesión correctamente / When continúo navegando por FlowSync / Then mi sesión se mantiene activa mediante un token de acceso, sin pedirme autenticar de nuevo en cada acción.

---

### [US-003] Cierre de sesión

**Story:** Como usuario autenticado, quiero cerrar sesión, para proteger el acceso a mis tareas cuando termino de usar FlowSync.

**ACs:**
- AC-1: Given que tengo una sesión activa / When selecciono la opción de cerrar sesión / Then mi token de acceso deja de ser válido y soy redirigido a la pantalla de inicio de sesión.
- AC-2: Given que he cerrado sesión / When intento acceder de nuevo a mi listado de tareas sin autenticarme / Then el sistema no me permite ver mis tareas y me solicita iniciar sesión.
- AC-3: Given que cierro sesión desde cualquier pantalla de la aplicación / When confirmo la acción / Then el cierre de sesión se aplica de forma inmediata sin pasos adicionales.

---

## Épica: Gestión de Tareas (CRUD)

> **Objetivo:** Permitir que cada usuario cree, consulte, actualice y elimine sus tareas personales como núcleo operativo de FlowSync.

### [US-004] Crear tarea

**Story:** Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar mis pendientes sin fricción incluso cuando no tengo todos los detalles.

**ACs:**
- AC-1: Given que estoy autenticado / When creo una tarea indicando únicamente un título / Then la tarea se guarda correctamente con estado `pending` y sin descripción ni fecha límite.
- AC-2: Given que estoy creando una tarea / When no indico ningún título / Then el sistema no permite guardar la tarea y muestra un error comprensible indicando que el título es obligatorio.
- AC-3: Given que estoy creando una tarea / When completo título, descripción y fecha límite / Then la tarea se guarda con todos esos datos y estado inicial `pending`.
- AC-4: Given que acabo de crear una tarea / When la guardo / Then la tarea aparece inmediatamente en mi listado de tareas.

---

### [US-005] Consultar listado de tareas

**Story:** Como usuario autenticado, quiero ver el listado de mis tareas, para tener visibilidad completa de mis pendientes en un único lugar.

**ACs:**
- AC-1: Given que tengo tareas creadas / When accedo a mi listado de tareas / Then veo todas mis tareas con su título, estado y fecha límite (si tiene).
- AC-2: Given que tengo hasta 200 tareas registradas / When abro el listado / Then el listado carga en menos de 1 segundo.
- AC-3: Given que soy un usuario autenticado / When consulto mi listado de tareas / Then únicamente veo mis propias tareas; las tareas de otros usuarios nunca son visibles ni accesibles para mí.

**Notas:** El PRD no especifica mecanismo de paginación; el objetivo de rendimiento (<1s hasta 200 tareas) se interpreta de forma conservadora como aplicable al listado completo sin paginar, salvo que se decida lo contrario en refinamiento técnico.

---

### [US-006] Editar tarea

**Story:** Como usuario autenticado, quiero editar cualquier campo de una tarea existente, para mantener mis pendientes actualizados cuando cambian los detalles o plazos.

**ACs:**
- AC-1: Given que tengo una tarea existente / When modifico su título, descripción o fecha límite y guardo / Then la tarea refleja los nuevos valores en el listado.
- AC-2: Given que edito una tarea y dejo el título vacío / When intento guardar / Then el sistema no permite guardar y muestra un error comprensible indicando que el título es obligatorio.
- AC-3: Given que edito una tarea eliminando su fecha límite / When guardo los cambios / Then la tarea pasa a no tener fecha límite asociada.
- AC-4: Given que edito el título de una tarea que está en estado `completed` / When guardo el cambio / Then el título se actualiza sin alterar su estado `completed`.

**Notas:** El PRD distingue "editar cualquier campo" (3.2) de "cambiar el estado" (3.2, último punto) como capacidades separadas. Esta story cubre título, descripción y fecha límite; el cambio de estado se trata en US-008 para evitar solapamiento.

---

### [US-007] Borrar tarea

**Story:** Como usuario autenticado, quiero borrar una tarea, para eliminar pendientes que ya no son relevantes y mantener mi listado limpio.

**ACs:**
- AC-1: Given que tengo una tarea existente / When la borro / Then la tarea deja de aparecer en mi listado de tareas.
- AC-2: Given que confirmo el borrado de una tarea / When se ejecuta la acción / Then el borrado es inmediato y no requiere pasos adicionales.
- AC-3: Given que tengo varias tareas / When borro una de ellas / Then el resto de mis tareas permanecen intactas y visibles.

**Notas:** El PRD no menciona papelera o posibilidad de deshacer el borrado; se asume, como interpretación conservadora, que el borrado es permanente e irreversible desde la interfaz.

---

### [US-008] Cambiar estado de una tarea

**Story:** Como usuario autenticado, quiero cambiar el estado de una tarea, para reflejar su progreso (`pending`, `completed` o `archived`) sin necesidad de borrarla.

**ACs:**
- AC-1: Given que tengo una tarea en estado `pending` / When la marco como `completed` / Then su estado cambia a `completed` y se refleja en el listado.
- AC-2: Given que tengo una tarea en cualquier estado / When la marco como `archived` / Then su estado cambia a `archived` y deja de contarse como pendiente activa.
- AC-3: Given que creo una nueva tarea / When se guarda por primera vez / Then su estado inicial es siempre `pending`.
- AC-4: Given que tengo una tarea en `completed` / When decido cambiar su estado (por ejemplo, de vuelta a `pending`) / Then el sistema permite el cambio y actualiza el estado visible en el listado.

**Notas:** El PRD no define restricciones de transición entre estados; se asume, de forma conservadora, que las transiciones entre `pending`, `completed` y `archived` son libres en cualquier dirección.

---

## Épica: Organización y Filtrado

> **Objetivo:** Ayudar al usuario a encontrar y priorizar rápidamente sus tareas relevantes a medida que crece su volumen de pendientes.

### [US-009] Filtrar tareas por estado

**Story:** Como usuario autenticado, quiero filtrar mis tareas por estado, para centrarme únicamente en las pendientes, completadas o archivadas según lo que necesite en cada momento.

**ACs:**
- AC-1: Given que tengo tareas en distintos estados / When selecciono el filtro `pending` / Then el listado muestra únicamente las tareas en estado `pending`.
- AC-2: Given que aplico el filtro `completed` / When se actualiza el listado / Then solo aparecen tareas en estado `completed`.
- AC-3: Given que aplico el filtro `archived` / When se actualiza el listado / Then solo aparecen tareas en estado `archived`.
- AC-4: Given que tengo un filtro activo / When lo quito / Then vuelvo a ver todas mis tareas sin restricción de estado.

**Notas:** El PRD no especifica si se pueden combinar varios filtros de estado a la vez; se asume, de forma conservadora, un filtro de estado único (no multiselección) para el MVP.

---

### [US-010] Orden por defecto del listado

**Story:** Como usuario autenticado, quiero que mi listado de tareas se muestre ordenado con las más relevantes para hoy en primer lugar, para identificar rápidamente qué debo atender sin buscar manualmente.

**ACs:**
- AC-1: Given que tengo varias tareas con distintas fechas límite / When abro mi listado sin aplicar ningún filtro manual / Then las tareas se muestran ordenadas según un criterio de relevancia "para hoy".
- AC-2: Given que tengo tareas sin fecha límite junto a tareas con fecha límite / When consulto el listado por defecto / Then el sistema aplica un criterio consistente de posicionamiento para las tareas sin fecha.
- AC-3: Given que el orden por defecto está aplicado / When creo o actualizo una tarea / Then el listado recalcula el orden para reflejar el cambio.

**Notas:** El propio PRD deja explícitamente abierto el criterio exacto de ordenación ("queda a decisión del equipo durante el refinamiento"). Esta story se genera con la interpretación conservadora de que debe existir *algún* criterio de relevancia por fecha; el criterio exacto debe cerrarse en refinamiento antes de estimar o desarrollar.

---

### [US-011] Estado vacío del listado

**Story:** Como usuario autenticado, quiero ver un estado vacío con una invitación a crear mi primera tarea cuando no tengo ninguna pendiente, para entender qué hacer a continuación.

**ACs:**
- AC-1: Given que soy un usuario recién registrado sin tareas creadas / When accedo a mi listado de tareas / Then veo un estado vacío con una invitación a crear mi primera tarea.
- AC-2: Given que tengo tareas pero todas están en estado `archived` / When visualizo mi listado general / Then veo el mismo estado vacío con la invitación a crear una tarea.
- AC-3: Given que veo el estado vacío / When hago clic en la invitación a crear tarea / Then se abre el flujo de creación de tarea (US-004).

---

## Épica: Exportación de Datos

> **Objetivo:** Garantizar la portabilidad de los datos del usuario, permitiéndole llevarse su información fuera de FlowSync en cualquier momento.

### [US-012] Exportar tareas a CSV

**Story:** Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para conservar o utilizar mis datos fuera de FlowSync cuando lo necesite.

**ACs:**
- AC-1: Given que tengo tareas creadas / When solicito la exportación / Then el sistema genera un archivo CSV descargable con, como mínimo, título, descripción, estado y fecha límite de cada tarea.
- AC-2: Given que tengo tareas sin descripción o sin fecha límite / When las exporto / Then el CSV incluye esas filas con los campos opcionales vacíos, sin provocar errores.
- AC-3: Given que no tengo ninguna tarea creada / When solicito la exportación / Then el sistema genera un CSV válido con únicamente las cabeceras de columna.
- AC-4: Given que exporto mis tareas / When se genera el archivo / Then el CSV contiene únicamente mis propias tareas, nunca las de otro usuario.

**Notas:** El PRD no especifica el comportamiento exacto ante un listado vacío al exportar (AC-3); se aplica la interpretación conservadora de generar un CSV con cabeceras únicamente, sin error.

---

## Épica: Sincronización con Google Calendar

> **Objetivo:** Ofrecer la propuesta de valor diferenciadora de FlowSync — eliminar la doble gestión entre tareas y calendario — conectando de forma fiable ambas herramientas.
>
> **Nota de alcance de la épica:** La sincronización inversa completa (editar un evento en Google Calendar y que se refleje como cambio en la tarea) queda explícitamente fuera de este backlog. El PRD indica que su alcance exacto "debe validarse con un spike técnico antes de comprometerla" (sección 3.5 y sección 7, Riesgos). No se genera ninguna story para este comportamiento en el MVP.

### [US-013] Conectar cuenta de Google Calendar

**Story:** Como usuario autenticado, quiero conectar mi cuenta de Google mediante OAuth, para que FlowSync pueda sincronizar mis tareas con mi Google Calendar.

**ACs:**
- AC-1: Given que no tengo mi cuenta de Google conectada / When inicio el flujo de conexión / Then soy dirigido a la pantalla de autorización OAuth de Google.
- AC-2: Given que autorizo correctamente el acceso en Google / When vuelvo a FlowSync / Then mi cuenta queda marcada como conectada y el token se almacena de forma segura.
- AC-3: Given que cancelo o rechazo la autorización en la pantalla de Google / When vuelvo a FlowSync / Then mi cuenta permanece como no conectada y ninguna tarea se sincroniza.
- AC-4: Given que mi cuenta de Google está conectada / When cualquier otro usuario intenta acceder a mi token de conexión / Then el sistema lo impide; los tokens de Google nunca son accesibles por otro usuario.

---

### [US-014] Creación automática de eventos a partir de tareas con fecha límite

**Story:** Como usuario autenticado con Google Calendar conectado, quiero que mis tareas con fecha límite aparezcan automáticamente como eventos en mi Google Calendar, para ver mi trabajo pendiente y mi tiempo en un único lugar sin copiarlo a mano.

**ACs:**
- AC-1: Given que tengo Google Calendar conectado / When creo una tarea con fecha límite / Then se crea un evento correspondiente en mi Google Calendar.
- AC-2: Given que tengo Google Calendar conectado / When creo una tarea sin fecha límite / Then no se crea ningún evento en Google Calendar para esa tarea.
- AC-3: Given que tengo una tarea existente sin fecha límite / When le añado una fecha límite mediante edición / Then se crea el evento correspondiente en Google Calendar en ese momento.
- AC-4: Given que se crea un evento a partir de una tarea / When reviso el evento en Google Calendar / Then su hora reflejada corresponde correctamente a la zona horaria del usuario, evitando horas erróneas.

**Notas:** El PRD marca la relación entre fecha límite y hora del evento, junto con la gestión de zonas horarias, como un riesgo a "definir con cuidado" (sección 7). Esta story asume que el detalle exacto de esa definición se resuelve en un spike técnico previo, sin comprometerlo aquí.

---

### [US-015] Actualización del evento al cambiar la fecha de una tarea

**Story:** Como usuario autenticado con Google Calendar conectado, quiero que el evento en Google Calendar se actualice cuando cambio la fecha límite de una tarea, para no tener que editar el evento manualmente en dos sitios.

**ACs:**
- AC-1: Given que una tarea con fecha límite ya tiene un evento creado en Google Calendar / When cambio su fecha límite en FlowSync / Then el evento correspondiente se actualiza a la nueva fecha en Google Calendar.
- AC-2: Given que edito otros campos de la tarea (título, descripción) además de la fecha / When guardo los cambios / Then el evento en Google Calendar refleja también esos cambios.
- AC-3: Given que la actualización del evento no puede completarse por un fallo temporal de la API de Google / When intento actualizar la fecha / Then el cambio se guarda igualmente en FlowSync y la sincronización se reintenta más tarde (ver US-018).

**Notas:** Depende de US-014 (creación inicial del evento); esta story asume que ya existe un evento asociado a la tarea.

---

### [US-016] Eliminación o marcado del evento al completar o borrar una tarea

**Story:** Como usuario autenticado con Google Calendar conectado, quiero que el evento asociado se elimine o se marque en consecuencia cuando completo o borro una tarea, para que mi calendario refleje siempre el estado real de mis pendientes.

**ACs:**
- AC-1: Given que una tarea con evento asociado está en estado `pending` / When la marco como `completed` / Then el evento correspondiente en Google Calendar se elimina o se marca en consecuencia.
- AC-2: Given que una tarea con evento asociado existe / When la borro en FlowSync / Then el evento correspondiente en Google Calendar se elimina.
- AC-3: Given que marco como `archived` una tarea con evento asociado / When se aplica el cambio / Then el sistema gestiona el evento en Google Calendar de forma consistente con el nuevo estado, sin dejarlo activo como si la tarea siguiera pendiente.

**Notas:** El PRD indica que el evento "se elimina o se marca según corresponda" sin especificar cuál de las dos opciones aplica a cada estado (`completed` vs `archived`). Se recomienda definir esta regla exacta en refinamiento técnico; para esta story se acepta como válido cualquiera de los dos comportamientos, siempre que el evento no permanezca como si la tarea estuviera activa.

---

### [US-017] Desconectar cuenta de Google

**Story:** Como usuario autenticado con Google Calendar conectado, quiero poder desconectar mi cuenta de Google en cualquier momento, para dejar de sincronizar mi calendario sin perder mis tareas.

**ACs:**
- AC-1: Given que tengo mi cuenta de Google conectada / When solicito desconectarla / Then FlowSync deja de sincronizar tareas con Google Calendar de forma inmediata.
- AC-2: Given que me desconecto de Google / When reviso mis tareas en FlowSync / Then todas las tareas creadas hasta ese momento permanecen intactas.
- AC-3: Given que tengo eventos ya creados en Google Calendar antes de desconectar / When completo la desconexión / Then esos eventos permanecen en Google Calendar sin ser eliminados automáticamente por FlowSync.
- AC-4: Given que estoy desconectado / When creo o edito una tarea con fecha límite / Then no se genera ni actualiza ningún evento nuevo en Google Calendar.

**Notas:** El PRD no especifica si los eventos ya creados en Google Calendar deben eliminarse al desconectar; se aplica la interpretación conservadora de que la desconexión detiene la sincronización futura pero no realiza limpieza retroactiva de eventos existentes.

---

### [US-018] Manejo de errores y reintento de sincronización

**Story:** Como usuario autenticado con Google Calendar conectado, quiero que mis tareas se guarden correctamente incluso si la sincronización con Google falla temporalmente, para no perder información por una caída puntual de un servicio externo.

**ACs:**
- AC-1: Given que la API de Google Calendar no está disponible o devuelve un error / When creo, edito o borro una tarea con fecha límite / Then la operación se guarda correctamente en FlowSync independientemente del resultado de la sincronización.
- AC-2: Given que una operación de sincronización falló / When el sistema reintenta más tarde / Then la sincronización se reintenta automáticamente sin intervención del usuario.
- AC-3: Given que se produce cualquier intento de sincronización (exitoso o fallido) / When ocurre la operación / Then el sistema registra un log con el resultado, para poder diagnosticar fallos.

**Notas:** Esta story materializa directamente el requisito de observabilidad (sección 4 del PRD) y sustenta el criterio de éxito del MVP de menos del 5% de operaciones de sincronización con fallo no recuperable (sección 6).

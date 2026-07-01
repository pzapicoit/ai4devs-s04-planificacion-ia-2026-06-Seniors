Edge cases

Filtro sobre un estado sin tareas coincidentes (ej. archived pero no tengo ninguna archivada): ¿lista vacía con qué mensaje? No está cubierto.
Cambio de estado de una tarea mientras el filtro está activo (ej. completo una tarea pending con ese filtro puesto): ¿desaparece de la vista al instante o requiere refrescar?
Cuenta sin ninguna tarea creada: ¿el control de filtro se muestra, se oculta, o se muestra deshabilitado?
Manipulación del filtro vía URL/API con un valor de estado inexistente (si el filtro se refleja en query params) — no hay AC negativo para esto.

Supuestos implícitos

Se asume filtro único (ya señalado en la nota), pero además se asume que "quitar el filtro" (AC-4) es una acción distinta a seleccionar un estado — no se define si existe una opción explícita "Todos" en el mismo selector o es un control separado ("limpiar filtro").
Se asume que no hay filtro aplicado por defecto al entrar al listado por primera vez, pero no hay AC que lo confirme explícitamente.
Se asume que el filtrado opera únicamente sobre el listado principal (no hay otras vistas o contadores por estado mencionados en el PRD, pero tampoco se descarta explícitamente).
Se asume que el filtro es estado de UI (no una preferencia persistida por usuario) — no confirmado en ningún lado.

Escenarios faltantes

AC para el estado inicial del listado (¿"todos" por defecto?).
AC para filtro sin resultados (lista vacía específica del filtro vs. empty state genérico de US-011 — ¿mismo mensaje o uno distinto tipo "no tienes tareas archivadas"?).
AC de persistencia (o no) del filtro al recargar la página, cerrar sesión, o navegar y volver.
AC que aclare la interacción con el orden por defecto (US-010): ¿el criterio "relevantes para hoy" sigue aplicándose dentro del subconjunto filtrado?
AC que aclare si el filtro activo afecta a la exportación CSV (US-012): ¿exporta solo lo filtrado o siempre todas las tareas?

Dependencias / riesgos no mencionados

Dependencia directa con US-005 (listado): el filtro opera sobre esa misma vista; cualquier decisión de paginación o carga ahí impacta esta story, y no está declarada como dependencia.
Dependencia con US-010 (orden) y US-011 (estado vacío) por las razones ya señaladas — riesgo de inconsistencia de UX si se implementan por separado sin coordinar el comportamiento combinado.
Riesgo de arquitectura no resuelto: filtrado en cliente (sobre el listado ya cargado) vs. en servidor (nueva llamada por cada cambio de filtro) — con el NFR de <1s hasta 200 tareas, esta decisión importa y no está tomada.
Riesgo de diseño: no hay wireframe que defina si el control es dropdown, tabs o chips; puede generar retrabajo si se estima sin esa decisión.
Riesgo de testing: falta cobertura para valores de filtro inválidos o inesperados si en algún momento el filtro se expone como parámetro de API/URL.
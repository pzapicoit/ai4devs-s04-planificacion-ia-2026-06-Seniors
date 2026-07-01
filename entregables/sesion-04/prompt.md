Actúa como un Business Analyst senior especializado en productos SaaS B2B.
He adjuntado el PRD de **FlowSync**. Léelo completo antes de generar nada.
---
### Tu tarea
Genera el backlog de User Stories del MVP a partir exclusivamente del contenido del PRD adjunto. No añadas funcionalidades que no estén documentadas en él.
---
### Reglas de formato
**1. Formato de story obligatorio**
Como [rol específico del sistema], quiero [acción concreta], para [beneficio medible].
Usa los roles exactos que aparecen en el PRD (no inventes roles nuevos).
**2. Agrupación**
Agrupa las stories por épica o módulo funcional según la estructura del PRD. Cada grupo debe tener:
- Nombre de la épica
- Objetivo de negocio de esa épica (1 frase)
- Lista de stories
**3. Criterios de Aceptación (AC)**
Cada story debe tener entre 3 y 5 ACs en formato Given/When/Then. Los ACs deben ser:
- Verificables (pass/fail claro)
- Específicos para FlowSync (no genéricos del tipo "el sistema funciona correctamente")
- Reflejo directo del comportamiento descrito en el PRD
Formato AC:
Given [estado inicial concreto]
When [acción específica del usuario o evento]
Then [resultado observable y verificable]
**4. Limitaciones de alcance**
- Solo stories cubiertas por la sección MVP del PRD
- Si una funcionalidad está marcada como "post-MVP" o "fase 2", ignórala
- Si algo es ambiguo, genera la story con la interpretación más conservadora e indica la ambigüedad en una nota al pie de la story
---
### Estructura de salida esperada
Empieza con un índice de épicas identificadas. Luego, para cada épica:
## Épica: [Nombre]
> **Objetivo:** [una frase de valor de negocio]
### [US-XXX] Título corto de la story
**Story:** Como [rol], quiero [acción], para [beneficio].
**ACs:**
- AC-1: Given… / When… / Then…
- AC-2: …
(máx 5)
**Notas:** [solo si hay ambigüedad o dependencia relevante]
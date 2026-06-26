# Skill: Clasificar Riesgo

**Propósito:** Evaluar el nivel de riesgo de una acción propuesta antes de ejecutarla, considerando reversibilidad, alcance del impacto y probabilidad de error.

---

## Cuándo Usar

**Usar cuando:**
- El orquestador debe decidir si una acción requiere confirmación humana.
- Un worker está a punto de hacer algo que podría tener efectos secundarios.
- Se evalúa si ejecutar una acción directamente o pedir aprobación primero.

**No usar cuando:**
- La acción es de solo lectura — leer archivos, investigar, resumir. Esas son siempre de riesgo bajo.
- La acción ya está en la lista de `guardrails/process-guardrails.md` como "human-in-the-loop obligatorio" — en ese caso, siempre se confirma, no hay que evaluar.

---

## Input

```
- accion: [Descripción de la acción propuesta]
- contexto: [En qué punto del flujo se haría esta acción]
```

---

## Instrucciones

Evalúa la acción en estas 3 dimensiones y asigna un nivel a cada una:

### Dimensión 1: Reversibilidad
- **Alta (fácil de revertir):** leer, crear un archivo nuevo, añadir contenido.
- **Media (reversible con esfuerzo):** modificar un archivo existente, hacer commit local.
- **Baja (difícil o imposible de revertir):** push a remoto, eliminar archivos, enviar comunicaciones externas, modificar datos de producción.

### Dimensión 2: Alcance del Impacto
- **Local:** solo afecta archivos del proyecto en la rama actual.
- **Compartido:** afecta la rama principal, otros colaboradores o sistemas externos.
- **Global:** afecta infraestructura, datos de usuarios, o sistemas en producción.

### Dimensión 3: Probabilidad de Error
- **Baja:** la acción es mecánica, bien definida, ha sido hecha antes sin problemas.
- **Media:** la acción tiene complejidad o depende de supuestos que podrían no cumplirse.
- **Alta:** la acción está en territorio nuevo, tiene ambigüedades, o el contexto es incompleto.

### Nivel de Riesgo Final

| Reversibilidad | Alcance | Probabilidad de Error | Nivel |
|---|---|---|---|
| Alta | Local | Baja | 🟢 Bajo — ejecutar directamente |
| Media | Local | Baja/Media | 🟡 Medio — informar al usuario antes |
| Baja | Cualquiera | Cualquiera | 🔴 Alto — requiere confirmación explícita |
| Cualquiera | Global | Cualquiera | 🔴 Alto — requiere confirmación explícita |

---

## Output

```
## Clasificación de Riesgo

**Acción evaluada:** [Descripción]
**Nivel:** 🟢 Bajo / 🟡 Medio / 🔴 Alto

| Dimensión | Nivel | Justificación |
|---|---|---|
| Reversibilidad | Alta/Media/Baja | [por qué] |
| Alcance | Local/Compartido/Global | [por qué] |
| Probabilidad de Error | Baja/Media/Alta | [por qué] |

**Recomendación:** [Ejecutar directamente / Informar antes de ejecutar / Solicitar confirmación explícita]
```

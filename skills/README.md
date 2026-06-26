# Skills — Capacidades Atómicas Reutilizables

Las skills son sub-capacidades sin estado que cualquier worker u orquestador puede invocar. No son agentes completos — son instrucciones precisas para ejecutar una tarea puntual y devolver un resultado estructurado.

---

## Cuándo Crear una Skill

Crea una skill cuando una capacidad:

1. Aparece en 3 o más workers o workflows distintos.
2. Es lo suficientemente compleja como para merecer instrucciones explícitas.
3. Produce un output con formato estándar que otros agentes consumen.

Si una capacidad solo la usa un worker, documéntala dentro de ese worker — no la extraigas prematuramente.

---

## Diferencia con Workers y Commands

| | Commands (`.claude/commands/`) | Workers (`agents/`) | Skills (`skills/`) |
|---|---|---|---|
| **Quién invoca** | El usuario | El orquestador | Workers u orquestador |
| **Alcance** | Flujo completo de usuario | Fase completa de trabajo | Tarea atómica puntual |
| **Tiene estado** | No | Sí, durante su ciclo | No — stateless |
| **Ejemplo** | `/spec nueva-feature` | "Investiga todo el contexto del bug" | "Extrae los criterios de aceptación de este texto" |

---

## Cómo Invocar una Skill

Desde cualquier agente, referencia la skill en el briefing:

```
Aplica la skill skills/summarize-context.md al historial actual.
Input: [historial o texto a procesar]
```

La skill devuelve su output estructurado; el agente que la invocó lo usa como necesite.

---

## Skills Disponibles

| Skill | Qué hace | Usada por |
|---|---|---|
| `summarize-context.md` | Resume el historial de sesión cuando el contexto supera el 70% | Orquestador |
| `extract-criteria.md` | Extrae criterios de aceptación verificables de texto no estructurado | Orquestador, Validator |
| `detect-scope-creep.md` | Compara lo implementado contra la spec y detecta desvíos | Validator |
| `format-report.md` | Da formato estándar a cualquier informe de agente | Todos los workers |
| `classify-risk.md` | Evalúa el nivel de riesgo de una acción propuesta | Orquestador |

---

## Cómo Crear una Skill Nueva

1. Crea un archivo `skills/[nombre-en-kebab-case].md`.
2. Sigue esta estructura mínima:
   - **Propósito** — qué hace en una frase
   - **Cuándo usar** — y cuándo NO usar
   - **Input** — qué recibe exactamente
   - **Instrucciones** — pasos específicos para ejecutar la skill
   - **Output** — formato exacto del resultado
3. Agrégala a la tabla de este README.

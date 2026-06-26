# Claude Code Agents Template

Template de proyecto agentico para Claude Code con buenas prácticas: SDD, Guardrails en 4 capas, Workers especializados y workflows reutilizables.

> **Este repositorio es un punto de partida, no una receta fija.**
> Cada proyecto tiene necesidades distintas. Llévate lo que te sirva, descarta lo que no aplique, y adapta el resto a tu contexto antes de empezar a trabajar con él.

---

## Filosofía

**Spec-first.** Nunca implementes sin una especificación aprobada. Las specs son el contrato entre el usuario y el agente — evitan malentendidos, scope creep y trabajo desperdiciado.

**Guardrails en cada capa.** Un agente autónomo sin límites es impredecible. Los guardrails no bloquean el trabajo — lo hacen confiable.

**Workers especializados.** Un agente que hace todo lo hace todo regular. La especialización (research, execute, validate) produce resultados más precisos y permite identificar dónde falló algo cuando falla.

**Human-in-the-loop en las decisiones importantes.** La automatización es valiosa para el trabajo repetitivo, no para las decisiones de alto impacto. El agente siempre confirma antes de acciones irreversibles.

---

## Estructura del Proyecto

```
.
├── CLAUDE.md                       # Instrucciones del agente — leer primero
├── .claude/
│   ├── settings.json               # Permisos, hooks y variables del agente
│   └── commands/                   # Slash commands personalizados
│       ├── spec.md                 # /spec — crear especificación SDD
│       ├── plan.md                 # /plan — planificar desde una spec
│       ├── review.md               # /review — revisar contra spec y guardrails
│       └── worker.md               # /worker — lanzar sub-agente especializado
├── specs/
│   ├── _template.md                # Plantilla para nuevas specs
│   └── example-agente-onboarding.md  # Ejemplo completo de spec
├── agents/
│   ├── orchestrator.md             # Agente principal — coordina todo
│   ├── worker-research.md          # Solo lee e investiga
│   ├── worker-executor.md          # Solo implementa cambios
│   └── worker-validator.md         # Solo verifica calidad
├── skills/
│   ├── README.md                   # Qué son las skills y cuándo crearlas
│   ├── summarize-context.md        # Comprime historial cuando el contexto supera el 70%
│   ├── extract-criteria.md         # Convierte texto libre en criterios de aceptación
│   ├── detect-scope-creep.md       # Compara implementación vs. spec
│   ├── format-report.md            # Da formato estándar a cualquier informe
│   └── classify-risk.md            # Evalúa riesgo de una acción antes de ejecutarla
├── guardrails/
│   ├── README.md                   # Visión general del sistema de guardrails
│   ├── input-guardrails.md         # Validaciones antes de procesar
│   ├── output-guardrails.md        # Validaciones antes de entregar
│   ├── process-guardrails.md       # Límites durante la ejecución
│   └── safety-checks.md            # Última línea de defensa
├── workflows/
│   ├── README.md                   # Patrones de composición de agentes
│   ├── feature-development.md      # Cómo desarrollar una feature nueva
│   └── bug-investigation.md        # Cómo investigar y resolver bugs
└── .github/
    └── workflows/
        └── guardrail-checks.yml    # CI: verifica specs, guardrails y CLAUDE.md
```

---

## Qué Adaptar Según tu Proyecto

Este template incluye más de lo que la mayoría de proyectos necesita desde el día uno. La tabla siguiente te ayuda a decidir qué activar, qué simplificar y qué descartar según la escala y complejidad de tu proyecto.

### Workers (`agents/`)

Los tres workers (research, executor, validator) modelan el caso de uso más completo: investigación separada de implementación, con validación independiente. Muchos proyectos no los necesitan todos.

| Escenario | Qué usar |
|---|---|
| Proyecto personal, tareas simples | Solo el orquestador. Sin workers separados. |
| Proyecto mediano, una persona | Executor + Validator. Research integrado al orquestador. |
| Equipo o tareas complejas con paralelismo | Los tres workers según necesidad. |

Si decides no usar un worker, elimina su archivo de `agents/` y quita las referencias en `CLAUDE.md`. No lo dejes como "worker inactivo" — genera confusión.

### Skills (`skills/`)

Las skills incluidas son de propósito general y útiles en muchos contextos. Pero son un punto de partida, no un catálogo obligatorio.

- **`summarize-context.md`** — útil en casi cualquier proyecto con sesiones largas. Quédate con esta.
- **`extract-criteria.md`** — útil si usas SDD activamente. Si no escribes specs formales, puedes descartarla.
- **`detect-scope-creep.md`** — útil si tienes specs aprobadas contra qué comparar. Sin specs, no tiene sentido.
- **`format-report.md`** — útil si múltiples workers generan informes que necesitan consistencia. En proyectos simples, sobra.
- **`classify-risk.md`** — útil si el agente toma decisiones de alto impacto frecuentemente. En proyectos de bajo riesgo, el guardrail de process-guardrails ya es suficiente.

Crea skills nuevas cuando notes que estás repitiendo las mismas instrucciones en más de dos lugares. No crees skills "por si acaso".

### Guardrails (`guardrails/`)

Los cuatro archivos de guardrails representan el sistema completo. Los `safety-checks.md` son **siempre obligatorios** — no los elimines. Los demás pueden simplificarse:

- **Proyecto interno sin datos de usuarios:** puedes simplificar `input-guardrails.md` eliminando la sección de PII.
- **Proyecto de bajo riesgo / exploración:** puedes relajar `process-guardrails.md` reduciendo los checkpoints obligatorios.
- **Prototipo rápido:** como mínimo, conserva `safety-checks.md` y una versión reducida de `output-guardrails.md`.

### Workflows (`workflows/`)

Incluye dos workflows de ejemplo. Úsalos como referencia para crear los tuyos propios según los procesos reales de tu proyecto. Si tu proyecto no tiene bugs ni features nuevas (improbable, pero posible), simplemente no uses esos archivos.

### Comandos (`.claude/commands/`)

`/spec`, `/plan` y `/review` son útiles si adoptas SDD. `/worker` solo tiene sentido si usas workers. Si simplificas el sistema y no usas workers, elimina el comando `/worker` para no generar confusión.

---

## Quick Start: Usar este Template

### Paso 1: Personaliza CLAUDE.md
Abre `CLAUDE.md` y ajusta:
- El propósito del proyecto (sección "Identidad y Rol")
- Las acciones prohibidas específicas para tu contexto
- El nombre de los comandos si los renombras

### Paso 2: Configura los permisos en settings.json
Abre `.claude/settings.json` y ajusta el `allow` y `deny` según las herramientas que tu proyecto usa. No des más permisos de los necesarios.

### Paso 3: Escribe tu primera spec
Cuando tengas una tarea que implementar, escribe la spec primero:
```
/spec [nombre de lo que quieres construir]
```
El agente te guiará para completarla usando `specs/_template.md`.

### Paso 4: Implementa siguiendo el workflow
Una vez aprobada la spec:
```
/plan specs/[tu-spec].md
```
Y luego sigue el workflow definido en `workflows/feature-development.md`.

---

## Conceptos Clave

### SDD (Specification-Driven Development)
Cada funcionalidad tiene una spec escrita y aprobada *antes* de implementarse. La spec define qué hacer, qué no hacer, los criterios de aceptación verificables y el Definition of Done. Es la fuente de verdad.

### Workers
Agentes con responsabilidad única:
- **Research:** solo investiga, nunca modifica
- **Executor:** solo implementa según la spec
- **Validator:** solo verifica calidad, nunca corrige

### Guardrails
4 capas de validación: input (antes de procesar), process (durante ejecución), output (antes de entregar), safety (límites éticos y de seguridad). Ninguna puede ser desactivada unilateralmente.

### Circuit Breaker
Si un worker falla 3 veces en la misma tarea, el sistema para y escala al usuario en lugar de seguir reintentando indefinidamente.

---

## Para Proyectos Existentes

Si quieres aplicar este template a un proyecto que ya existe:

1. Copia la carpeta `.claude/` a la raíz de tu proyecto.
2. Crea o adapta el `CLAUDE.md` al contexto de tu proyecto.
3. Copia la carpeta `guardrails/` — ajusta los guardrails específicos según tu dominio.
4. Copia `specs/_template.md` y empieza a documentar las funcionalidades existentes retroactivamente, comenzando por las más críticas.
5. Revisa la sección "Qué Adaptar Según tu Proyecto" antes de copiar workers, skills o workflows — no todos aplican a tu caso.

---

## Lo Mínimo Indispensable

Si solo vas a llevarte una cosa de este template, que sea esto:

```
CLAUDE.md                     ← define el rol y las reglas del agente
.claude/settings.json         ← permisos y hooks
guardrails/safety-checks.md   ← límites que nunca se negocian
specs/_template.md            ← escribe specs antes de implementar
```

Todo lo demás — workers, skills, workflows, CI — es valioso pero opcional. Incorpóralo gradualmente a medida que tu proyecto lo justifique.

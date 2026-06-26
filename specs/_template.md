# Spec: [Nombre de la Funcionalidad]

<!-- Copia este archivo, renómbralo en kebab-case y rellena cada sección. -->
<!-- No borres ninguna sección aunque esté vacía — escribe "N/A" si no aplica. -->

---

## Metadatos

| Campo | Valor |
|---|---|
| **Nombre** | [Nombre descriptivo de la funcionalidad] |
| **Autor** | [Quien escribe la spec] |
| **Fecha** | [YYYY-MM-DD] |
| **Status** | `borrador` / `aprobado` / `implementado` / `descartado` |
| **Rama** | `feature/[nombre-kebab-case]` |
| **Spec relacionada** | [Otras specs que dependen de esta o viceversa] |

---

## Problema y Contexto

<!-- Describe el problema que esta funcionalidad resuelve. -->
<!-- ¿Por qué existe esta necesidad? ¿Qué pasa si no se implementa? -->
<!-- Máximo 2 párrafos. -->

[Describe el problema aquí]

---

## Objetivo

### Qué DEBE hacer

- [Acción concreta 1]
- [Acción concreta 2]
- [Acción concreta 3]

### Qué NO DEBE hacer

<!-- Delimitar explícitamente el alcance evita scope creep. -->

- [Exclusión explícita 1]
- [Exclusión explícita 2]

---

## Criterios de Aceptación

<!-- Cada criterio debe ser verificable por un tercero sin ambigüedad. -->
<!-- Formato: "Dado [contexto], cuando [acción], entonces [resultado observable]" -->

1. Dado [contexto], cuando [acción], entonces [resultado observable y medible].
2. Dado [contexto], cuando [acción], entonces [resultado observable y medible].
3. Dado [contexto], cuando [acción], entonces [resultado observable y medible].

---

## Diseño de Alto Nivel

### Flujo Principal

<!-- Describe el flujo paso a paso en lenguaje natural o pseudocódigo. -->

```
1. El usuario/sistema inicia [acción]
2. El sistema valida [qué]
3. [Worker/componente] procesa [qué]
4. El sistema devuelve [resultado]
```

### Componentes Involucrados

| Componente | Rol en esta feature |
|---|---|
| [Componente A] | [Qué hace en este contexto] |
| [Componente B] | [Qué hace en este contexto] |

---

## Guardrails Requeridos

<!-- Qué validaciones y protecciones necesita esta funcionalidad específicamente. -->

### Input
- [ ] [Validación de input necesaria]
- [ ] [Validación de input necesaria]

### Proceso
- [ ] [Guardrail de comportamiento durante ejecución]
- [ ] Máximo [N] iteraciones antes de escalar

### Output
- [ ] [Validación de output necesaria]
- [ ] [Formato/estructura que debe cumplir el resultado]

---

## Workers Necesarios

<!-- Define qué sub-agentes se necesitan y si pueden ejecutarse en paralelo. -->

| Worker | Tarea | Paralelo con |
|---|---|---|
| `research` | [Qué investiga] | — |
| `executor` | [Qué implementa] | — |
| `validator` | [Qué valida] | — |

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| [Riesgo específico] | Alta/Media/Baja | Alto/Medio/Bajo | [Cómo se mitiga] |
| [Riesgo específico] | Alta/Media/Baja | Alto/Medio/Bajo | [Cómo se mitiga] |

---

## Plan de Pruebas

<!-- Cómo se verifica que la implementación cumple los criterios de aceptación. -->

### Casos de prueba principales
1. **Caso feliz:** [Descripción del flujo ideal]
2. **Caso límite:** [Qué pasa en el borde del alcance]
3. **Caso de error:** [Qué pasa cuando algo falla]

### Datos de prueba necesarios
- [Tipo de dato / fixture que se necesita]

---

## Definition of Done

La funcionalidad está completa cuando:

- [ ] Todos los criterios de aceptación están cumplidos y verificados
- [ ] El worker-validator emitió veredicto `pass`
- [ ] No hay hallazgos críticos del `/review`
- [ ] El status de esta spec está en `implementado`
- [ ] El PR referencia esta spec en la descripción
- [ ] [Condición adicional específica de esta feature]

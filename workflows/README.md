# Workflows — Composición de Agentes

Un workflow define cómo el orquestador combina workers y guardrails para completar un tipo específico de tarea. Los workflows son recetas reutilizables — no hay que reinventar el orden de operaciones cada vez.

---

## Los 4 Patrones Base

### Patrón 1: Lineal (Sequential)

```
Orquestador → Worker A → Worker B → Worker C → Resultado
```

**Cuándo usarlo:** Cuando cada paso depende del resultado del anterior. No hay paralelismo posible.

**Ejemplo:** Research (entiende el contexto) → Executor (implementa) → Validator (verifica).

**Riesgo principal:** Si un paso falla, todo el flujo se detiene. Asegúrate de que el circuit breaker esté activo.

---

### Patrón 2: Fan-out / Fan-in (Paralelo)

```
                    → Worker A →
Orquestador →  → Worker B →  → Agregador → Resultado
                    → Worker C →
```

**Cuándo usarlo:** Cuando múltiples tareas son independientes entre sí. Reduce el tiempo total.

**Ejemplo:** Tres workers de research investigando diferentes aspectos del mismo problema simultáneamente.

**Reglas:**
- Los workers paralelos no pueden compartir recursos de escritura.
- El agregador debe reconciliar resultados contradictorios antes de entregar.
- Si uno de los workers paralelos falla, el orquestador decide si esperar o continuar con los resultados disponibles.

---

### Patrón 3: Review Loop (Bucle de Revisión)

```
Orquestador → Executor → Validator → [PASS] → Resultado
                  ↑           |
                  └───[FAIL]──┘
                  (máx. 3 iteraciones)
```

**Cuándo usarlo:** Para implementaciones que requieren alta calidad verificable. El validator retroalimenta al executor hasta que el resultado pasa.

**Regla del circuit breaker:** El bucle tiene máximo 3 iteraciones. Si el validator emite `FAIL` tres veces, escala al usuario.

---

### Patrón 4: Escalación

```
Orquestador → Worker → [Bloqueado / Ambigüedad / Fallo] → Usuario
                                                               ↓
                                                        [Resolución]
                                                               ↓
                                                        Orquestador → Worker (retoma)
```

**Cuándo usarlo:** Cuando el sistema encuentra algo que requiere decisión humana y no puede continuar solo.

**Buenas prácticas:**
- La escalación debe incluir suficiente contexto para que el usuario pueda decidir sin leer todo el historial.
- El orquestador guarda el estado completo antes de escalar para poder retomar exactamente donde quedó.
- Después de la resolución del usuario, el orquestador no reinicia desde cero — retoma desde el punto de escalación.

---

## Cómo Crear un Workflow Nuevo

1. Copia este README como referencia.
2. Crea un archivo en `workflows/[nombre-del-workflow].md`.
3. Define: propósito, patrón base usado, secuencia de pasos, checkpoints de validación, condiciones de escalación.
4. Agrega el workflow a la lista en este README.

---

## Workflows Disponibles

| Workflow | Propósito | Patrón |
|---|---|---|
| `feature-development.md` | Desarrollar una nueva funcionalidad de principio a fin | Review Loop |
| `bug-investigation.md` | Investigar y resolver un bug reportado | Lineal + Escalación |

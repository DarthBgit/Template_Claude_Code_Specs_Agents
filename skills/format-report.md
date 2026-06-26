# Skill: Formatear Informe

**Propósito:** Tomar el output en bruto de cualquier worker y darle el formato estándar del proyecto para que sea legible, consistente y accionable.

---

## Cuándo Usar

**Usar cuando:**
- Un worker produjo un resultado pero en formato libre o inconsistente.
- Se va a agregar el output de varios workers en un único informe.
- El output final va al usuario y debe cumplir los estándares de presentación.

**No usar cuando:**
- El output ya cumple el formato definido en el contrato del worker.
- El output es interno (solo lo consume otro agente, no el usuario).

---

## Input

```
- contenido: [Output en bruto a formatear]
- tipo_informe: [investigacion | ejecucion | validacion | revision | resumen]
- destinatario: [usuario | orquestador | worker]
```

---

## Instrucciones

Aplica el template correspondiente al `tipo_informe`:

### Para `investigacion`
Usa el formato de output de `agents/worker-research.md`.

### Para `ejecucion`
Usa el formato de output de `agents/worker-executor.md`.

### Para `validacion`
Usa el formato de output de `agents/worker-validator.md`.

### Para `revision`
Usa el formato del comando `.claude/commands/review.md`.

### Para `resumen`
Usa el formato de output de `skills/summarize-context.md`.

### Reglas generales de formato para todos los tipos:

- **Encabezado:** siempre incluye tipo de informe, fecha y agente que lo generó.
- **Veredicto primero:** si aplica, el veredicto (pass/fail/aprobado) va al inicio, no al final.
- **Hallazgos ordenados por severidad:** críticos primero, menores después.
- **Accionable:** cada hallazgo incluye qué hacer con él.
- **Sin relleno:** no agregues secciones vacías ni frases como "No se encontraron problemas adicionales." Si no hay nada que reportar en una sección, omítela.
- **Longitud proporcional:** un informe de una tarea de 15 minutos no necesita ser más largo que media página.

---

## Output

El informe formateado según el template correspondiente al tipo, listo para entregar al destinatario.

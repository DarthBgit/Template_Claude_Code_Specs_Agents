# Skill: Resumir Contexto

**Propósito:** Comprimir el historial de conversación activo en un resumen compacto que preserve toda la información necesaria para continuar el trabajo sin perder estado.

---

## Cuándo Usar

**Usar cuando:**
- El uso de contexto supera el 70% de la ventana disponible.
- Se va a iniciar una sub-tarea larga y se necesita liberar espacio.
- Se retoma una sesión después de una pausa.

**No usar cuando:**
- El contexto está por debajo del 50% — no vale la pérdida de fidelidad.
- La conversación activa contiene decisiones de diseño no documentadas aún — primero escríbelas en la spec, luego resume.

---

## Input

```
- historial: [El texto del historial de conversación a comprimir]
- spec_activa: [Ruta a la spec en curso, si existe]
- estado_plan: [Checkboxes del plan actual con su estado]
```

---

## Instrucciones

1. Lee el historial completo de una vez antes de escribir nada.

2. Identifica y preserva obligatoriamente:
   - Las decisiones tomadas (especialmente las marcadas como `> DECISIÓN DE DISEÑO:`)
   - El estado actual de cada tarea (completada / en progreso / bloqueada)
   - Los problemas abiertos que aún no tienen resolución
   - El próximo paso concreto que debe ejecutarse

3. Descarta sin miedo:
   - Razonamiento intermedio que llevó a una decisión ya tomada
   - Intentos fallidos cuya lección ya fue incorporada
   - Saludos, confirmaciones y mensajes de coordinación sin contenido

4. Escribe el resumen en el formato de output definido abajo.

---

## Output

```
## Resumen de Contexto
**Generado:** [timestamp]
**Sesión resumida desde:** [inicio] hasta [ahora]

### Estado del Trabajo
- **Spec activa:** specs/[nombre].md (status: [estado])
- **Fase actual:** [Fase N del workflow]
- **Último resultado:** [qué produjo el último worker]

### Decisiones Tomadas
- [Decisión 1 con justificación en una línea]
- [Decisión 2 con justificación en una línea]

### Problemas Abiertos
- [Problema que aún no fue resuelto]

### Próximo Paso
[Una sola acción concreta que debe ejecutarse a continuación]
```

---

## Notas

El resumen reemplaza al historial en el contexto — no se mantienen ambos. Si el resumen pierde información que resulta importante más adelante, se puede recuperar relanzando la sesión con el historial completo desde el repositorio.

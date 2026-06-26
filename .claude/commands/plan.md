# Comando /plan

Lee una spec aprobada y genera un plan de implementación paso a paso con checkboxes de progreso.

## Instrucciones para el agente

Cuando el usuario ejecute `/plan [nombre-de-spec o ruta]`:

1. **Lee la spec** indicada. Si no existe o su status no es `aprobado`, detente y notifica: "Esta spec no está aprobada aún. Usa `/spec` para crearla o pide al equipo que la apruebe antes de planificar."

2. **Analiza las secciones** de la spec:
   - Criterios de aceptación → se convierten en tareas verificables
   - Workers necesarios → determina si hay paralelismo posible
   - Guardrails requeridos → añade pasos de validación entre fases
   - Riesgos → añade pasos de mitigación en el momento adecuado

3. **Genera el plan** con este formato:

```
## Plan de Implementación: [Nombre de la Feature]

**Spec:** specs/[nombre].md
**Estimación:** [X pasos, Y checkpoints de validación]

### Fase 1: Preparación
- [ ] Verificar que el entorno cumple los prerequisitos
- [ ] Confirmar que los guardrails de input están activos

### Fase 2: [Nombre descriptivo]
- [ ] [Tarea concreta y específica]
- [ ] [Tarea concreta y específica]
- 🔍 **Checkpoint:** Validar contra criterio de aceptación #N

### Fase 3: [...]
...

### Fase Final: Validación y Cierre
- [ ] Ejecutar worker-validator contra todos los criterios de aceptación
- [ ] Actualizar status de spec a `implementado`
- [ ] Crear PR con referencia a la spec
```

4. **Identifica dependencias** — señala qué pasos bloquean a otros con `→ depende de paso X`.

5. **Marca los human-in-the-loop checkpoints** — pasos que requieren confirmación del usuario antes de continuar, con el símbolo `⚠️ REQUIERE APROBACIÓN HUMANA`.

## Reglas del plan

- Cada tarea debe ser atómica: una acción, un resultado verificable.
- No más de 7 tareas por fase (si hay más, divide en más fases).
- Siempre incluir al menos un checkpoint de validación por fase.
- El último paso siempre es actualizar el estado de la spec.

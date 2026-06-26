# Comando /worker

Lanza un sub-agente especializado con contexto aislado para ejecutar una tarea específica dentro del flujo de trabajo.

## Instrucciones para el agente

Cuando el usuario ejecute `/worker [tipo] [descripción de la tarea]`:

Los tipos válidos son: `research`, `executor`, `validator`.

### Cómo preparar el contexto del worker

Antes de lanzar el worker, prepara un briefing mínimo suficiente con este formato:

```
## Briefing para Worker [tipo]

**Tarea:** [descripción específica de una sola responsabilidad]
**Spec de referencia:** specs/[nombre].md — secciones relevantes: [listar]
**Input:** [qué información recibe el worker]
**Output esperado:** [qué debe devolver exactamente]
**Restricciones:** [qué NO puede hacer este worker]
**Límite de iteraciones:** 3 intentos máximo
```

### Reglas de aislamiento

- El worker solo recibe el briefing, NO la conversación completa.
- El worker trabaja con el alcance mínimo necesario.
- El worker devuelve un resultado estructurado al orquestador.
- El orquestador valida el resultado antes de usarlo.

### Manejo de fallos

Si el worker falla:
1. **Intento 1:** Revisa el briefing, clarifica la tarea, reintenta.
2. **Intento 2:** Simplifica la tarea (divide en subtareas más pequeñas).
3. **Intento 3:** Último intento con el contexto más reducido posible.
4. **Después de 3 fallos:** Escala al usuario con diagnóstico claro.

### Tipos de worker y sus capacidades

**research** — Solo lee, nunca escribe. Investiga y reporta hallazgos.
**executor** — Lee specs y escribe/modifica archivos dentro del alcance definido.
**validator** — Lee outputs y specs, emite veredicto pass/fail. No modifica nada.

Ver definiciones completas en `agents/worker-[tipo].md`.

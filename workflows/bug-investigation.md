# Workflow: Investigación y Resolución de Bugs

**Patrón base:** Lineal con Escalación  
**Tiempo típico:** 2-4 ciclos de agente  
**Prerrequisito:** Descripción del bug con al menos: comportamiento observado y comportamiento esperado

---

## Cuándo Usar Este Workflow

Cuando algo que ya funcionaba dejó de funcionar, o cuando un comportamiento existente no coincide con lo que debería hacer según la spec.

Para cambios en el comportamiento deseado (no es un bug, es una modificación intencional), usar `feature-development.md`.

---

## El Flujo Completo

### Fase 1: Captura del Bug
**Responsable:** Orquestador + Usuario

```
[ ] Recopilar del usuario:
    - Comportamiento observado (qué pasa)
    - Comportamiento esperado (qué debería pasar)
    - Pasos para reproducir (si los hay)
    - Frecuencia: siempre / a veces / ocurrió una vez
    
[ ] Buscar si existe una spec que defina el comportamiento esperado
    - Si existe: la spec es la referencia de verdad
    - Si no existe: el comportamiento esperado del usuario es la referencia
    
[ ] Verificar si ya existe un reporte o spec para este bug
    - Si ya existe y está siendo trabajado: notificar al usuario y no duplicar
```

---

### Fase 2: Investigación
**Responsable:** Worker Research  
**Patrón:** Lineal

```
[ ] Lanzar worker-research con:
    - Query: "¿Qué parte del sistema maneja [comportamiento reportado]?"
    - Scope: archivos relacionados con el comportamiento descrito
    - Objetivo: identificar dónde está el bug, no cómo arreglarlo

[ ] Worker-research devuelve:
    - Archivos involucrados
    - Flujo de ejecución relevante
    - Hipótesis sobre la causa raíz (máx. 3)
    - Qué evidencia soporta cada hipótesis

[ ] Orquestador evalúa las hipótesis:
    - ¿Alguna hipótesis puede ser confirmada sin implementar nada?
    - ¿Cuál es la hipótesis más probable?
```

---

### Fase 3: Diagnóstico
**Responsable:** Orquestador + Worker Research (si es necesario)

```
[ ] Para la hipótesis más probable:
    - ¿Qué evidencia confirmaría o descartaría esta hipótesis?
    - Lanzar worker-research adicional si se necesita más contexto
    
⚠️ CHECKPOINT HUMANO (si aplica):
    Si las hipótesis son contradictorias o si el fix potencial es amplio,
    presentar el diagnóstico al usuario y confirmar la hipótesis correcta.
    
[ ] Documentar la causa raíz confirmada
[ ] Estimar el alcance del fix: ¿1 archivo? ¿varios módulos? ¿requiere spec?

Si el fix requiere cambios en más de 3 archivos no relacionados:
→ Crear una spec mínima antes de continuar (versión abreviada del template)
```

---

### Fase 4: Fix
**Responsable:** Worker Executor  
**Patrón:** Review Loop (máx. 3 iteraciones)

```
[ ] Lanzar worker-executor con:
    - Causa raíz confirmada
    - Archivos en alcance (mínimos necesarios para el fix)
    - Spec de referencia (si existe) o comportamiento esperado documentado
    - RESTRICCIÓN: no refactorizar nada fuera del alcance estricto del fix

[ ] Lanzar worker-validator con:
    - Output del executor
    - Criterio de validación: ¿el comportamiento esperado ahora funciona?
    - Verificación adicional: ¿el fix no rompe otros comportamientos adyacentes?

Si FAIL: revisar si el fix atacó la causa raíz real o un síntoma
Si 3x FAIL: escalar al usuario con diagnóstico detallado
```

---

### Fase 5: Verificación de Regresiones
**Responsable:** Worker Validator

```
[ ] Verificar que el fix no introduce regresiones en:
    - El módulo modificado
    - Los módulos que interactúan directamente con el módulo modificado
    
[ ] Si se detecta regresión:
    ⚠️ CHECKPOINT HUMANO: Informar al usuario que el fix causa regresión
    Presentar opciones: fix más acotado / fix con regresión aceptada / replantear
```

---

### Fase 6: Entrega
**Responsable:** Orquestador

```
[ ] Commit descriptivo: "fix: [descripción del bug resuelto]"
    Incluir en el mensaje: causa raíz y cómo se resolvió
⚠️ CHECKPOINT HUMANO: Confirmar push
[ ] git push -u origin fix/[descripcion-corta]
[ ] Si hay spec relacionada: actualizar notas en la spec
```

---

## Señales de que el Bug es más Grande de lo Esperado

Para en cualquier fase si detectas:

- El fix requiere tocar la arquitectura del módulo, no solo un comportamiento.
- La causa raíz está en una decisión de diseño que afecta varios módulos.
- Arreglar el bug implica cambiar el comportamiento de otras funcionalidades.
- No hay spec que defina claramente el comportamiento correcto.

En estos casos: escalar al usuario con recomendación de crear una spec completa y usar el workflow de `feature-development.md`.

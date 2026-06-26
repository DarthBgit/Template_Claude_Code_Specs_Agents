# Skill: Detectar Scope Creep

**Propósito:** Comparar lo que fue implementado (o propuesto para implementar) contra lo que la spec aprobada define, e identificar cualquier desvío en ambas direcciones: trabajo de más y trabajo de menos.

---

## Cuándo Usar

**Usar cuando:**
- El worker-validator verifica el output del executor.
- Se sospecha que la implementación fue más allá del alcance de la spec.
- Se hace un `/review` antes del merge.

**No usar cuando:**
- No existe spec aprobada — sin spec, no hay baseline contra qué comparar.

---

## Input

```
- implementacion: [Descripción o lista de cambios realizados]
- spec: [Ruta a la spec aprobada — se leerán las secciones "Objetivo" y "Criterios de Aceptación"]
```

---

## Instrucciones

1. Lee la sección **"Qué DEBE hacer"** y **"Qué NO DEBE hacer"** de la spec.

2. Lee la sección **"Criterios de Aceptación"** de la spec.

3. Para cada elemento de la implementación, clasifícalo en una de estas categorías:
   - **En spec:** estaba pedido y fue implementado correctamente.
   - **Faltante:** estaba pedido y NO fue implementado.
   - **Extra:** fue implementado pero la spec NO lo pedía (scope creep).
   - **Prohibido:** fue implementado y la spec lo prohibía explícitamente.

4. Evalúa severidad de cada desvío:
   - **Crítico:** bloquea el merge (faltante obligatorio, o prohibido implementado).
   - **Menor:** no bloquea pero debe documentarse (extra no dañino, faltante opcional).

---

## Output

```
## Análisis de Scope

**Spec:** specs/[nombre].md
**Veredicto:** ✅ Sin desvíos / ⚠️ Desvíos menores / ❌ Desvíos críticos

### En Spec ✅
- [Elemento implementado que la spec pedía]

### Faltante ❌ / ⚠️
- [Crítico/Menor] [Elemento pedido por la spec que no fue implementado]

### Extra (Scope Creep) ⚠️ / ❌
- [Crítico/Menor] [Elemento implementado que la spec no pedía — descripción]

### Prohibido ❌
- [Elemento que la spec explícitamente excluía y fue implementado de todas formas]

### Recomendación
[Una acción concreta: qué corregir antes del merge, o confirmar que los extras son aceptables]
```

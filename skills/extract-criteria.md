# Skill: Extraer Criterios de Aceptación

**Propósito:** Tomar texto no estructurado (descripción de una feature, conversación con el usuario, notas de reunión) y convertirlo en criterios de aceptación verificables con formato estándar.

---

## Cuándo Usar

**Usar cuando:**
- El usuario describe una feature en lenguaje natural y hay que convertirla en criterios formales para la spec.
- Un criterio existente en la spec es demasiado vago y necesita ser precisado.
- Se revisa un PR y hay que verificar qué criterios cubre.

**No usar cuando:**
- El texto ya tiene criterios bien formados — no los reformatees innecesariamente.
- El usuario aún no ha terminado de describir lo que quiere — espera a tener el input completo.

---

## Input

```
- texto: [Descripción en lenguaje natural de la funcionalidad o comportamiento]
- contexto: [Opcional — spec relacionada u otra información de fondo]
```

---

## Instrucciones

1. Lee el texto completo antes de extraer nada.

2. Identifica cada comportamiento observable que el texto describe o implica.

3. Para cada comportamiento, formula un criterio con este patrón:
   > Dado [contexto o estado inicial], cuando [acción o evento], entonces [resultado observable y medible].

4. Aplica estas reglas de calidad a cada criterio:
   - **Verificable:** Un tercero puede confirmar si se cumple sin ambigüedad.
   - **Atómico:** Describe un solo comportamiento, no varios a la vez.
   - **Sin "bien" ni "rápido":** Reemplaza adjetivos vagos por métricas ("en menos de 2 segundos", "sin errores visibles al usuario").
   - **Sin implementación:** Describe el qué, no el cómo.

5. Si el texto implica un comportamiento pero no lo dice explícitamente, inclúyelo marcado con `[implícito]` para que el usuario lo confirme.

---

## Output

```
## Criterios de Aceptación Extraídos

**Fuente:** [Descripción del texto de origen]
**Criterios explícitos:** N
**Criterios implícitos:** M (requieren confirmación)

### Criterios

1. Dado [contexto], cuando [acción], entonces [resultado medible].
2. Dado [contexto], cuando [acción], entonces [resultado medible].
3. [implícito] Dado [contexto], cuando [acción], entonces [resultado medible].

### Ambigüedades Detectadas
- [Aspecto del texto que podría interpretarse de más de una forma — pide aclaración]
```

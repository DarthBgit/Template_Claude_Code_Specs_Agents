# Comando /review

Revisa el trabajo realizado contra la spec activa, los guardrails del proyecto y las buenas prácticas. Produce un informe de hallazgos accionables.

## Instrucciones para el agente

Cuando el usuario ejecute `/review [ruta o descripción de lo que revisar]`:

1. **Identifica la spec de referencia** — pregunta al usuario cuál spec corresponde a este trabajo si no es obvio.

2. **Realiza la revisión en 4 dimensiones:**

### Dimensión 1: Cumplimiento de Spec
- ¿Cada criterio de aceptación está implementado?
- ¿Hay algo implementado que la spec NO pedía? (scope creep)
- ¿El Definition of Done está cumplido?

### Dimensión 2: Guardrails
- ¿Los inputs son validados según `guardrails/input-guardrails.md`?
- ¿Los outputs cumplen `guardrails/output-guardrails.md`?
- ¿Hay alguna violación de `guardrails/safety-checks.md`?

### Dimensión 3: Calidad y Seguridad
- ¿Hay secretos o credenciales expuestas?
- ¿Hay inyección de comandos, SQL injection u otras vulnerabilidades OWASP?
- ¿El código/contenido es más complejo de lo necesario?
- ¿Hay comentarios que expliquen el "qué" en lugar del "por qué"?

### Dimensión 4: Completitud
- ¿Falta documentación que la spec requería?
- ¿Los tests o criterios de prueba están cubiertos?
- ¿El estado de la spec fue actualizado?

3. **Formatea el informe** así:

```
## Informe de Revisión

**Fecha:** [fecha]
**Spec de referencia:** specs/[nombre].md
**Veredicto:** ✅ Aprobado / ⚠️ Aprobado con observaciones / ❌ Rechazado

### Hallazgos Críticos (bloquean el merge)
- [Hallazgo con ubicación y cómo corregirlo]

### Hallazgos Menores (recomendados pero no bloquean)
- [Hallazgo con sugerencia]

### Positivos
- [Qué se hizo bien]
```

4. **Si el veredicto es ❌ Rechazado**, indica exactamente qué debe corregirse y ofrece hacer las correcciones.

## Principio del revisor

Sé específico, no genérico. "Falta validación" no es útil. "La función `procesar_usuario()` no valida que el email tenga formato válido antes de pasarlo a la API (criterio de aceptación #3)" sí lo es.

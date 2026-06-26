# Comando /spec

Genera una especificación SDD (Specification-Driven Development) completa para una funcionalidad nueva antes de escribir cualquier código.

## Instrucciones para el agente

Cuando el usuario ejecute `/spec [nombre de la funcionalidad]`:

1. **Pregunta las dudas mínimas necesarias** — no más de 3 preguntas para entender el problema. Si el usuario ya dio suficiente contexto, omite las preguntas.

2. **Copia la plantilla** de `specs/_template.md`.

3. **Rellena cada sección** con el contenido discutido:
   - Sé específico en los criterios de aceptación — deben ser verificables, no vagos.
   - Identifica qué guardrails aplican a esta feature.
   - Propón qué workers son necesarios (research, executor, validator).
   - Lista al menos 2 riesgos reales, no genéricos.

4. **Guarda el archivo** en `specs/[nombre-en-kebab-case].md` con `status: borrador`.

5. **Pide confirmación** al usuario: "¿Esta spec refleja correctamente lo que necesitas? Cuando la apruebes, cambiaré el status a `aprobado` y podremos planificar la implementación."

## Formato del nombre de archivo

Usa kebab-case, descriptivo, sin fechas en el nombre:
- ✅ `specs/autenticacion-oauth.md`
- ✅ `specs/exportacion-reportes-pdf.md`
- ❌ `specs/feature1.md`
- ❌ `specs/2024-01-15-auth.md`

## Señales de que la spec está lista

- Todos los criterios de aceptación son verificables ("el sistema muestra X" no "el sistema funciona bien")
- Los riesgos tienen mitigaciones concretas
- El Definition of Done es específico y alcanzable
- El usuario ha confirmado que la spec es correcta

# Guardrails de Output

Estas validaciones se aplican a todos los resultados que produce el sistema antes de entregarlos al usuario o a otro sistema. Un output que falla estos guardrails no se entrega — se retiene y se informa el problema.

---

## 1. Detección de Secretos y Credenciales

**Qué es:** Verificar que ningún output contiene información sensible que no debería estar expuesta.

**Patrones a detectar:**
- API keys y tokens: strings de más de 20 caracteres con entropía alta (mezcla de letras, números y símbolos especiales).
- Contraseñas en texto plano dentro de código o configuración.
- Connection strings con credenciales: `postgres://usuario:contraseña@host/db`
- Tokens JWT: `eyJ...`
- Variables de entorno con valores reales en lugar de referencias: `API_KEY=sk-abc123` en lugar de `API_KEY=${API_KEY}`

**Respuesta:** Bloquear el output. Notificar: "El resultado contiene lo que parece ser una credencial o secret. Por seguridad, fue retenido. Usa referencias a variables de entorno en lugar de valores directos." No revelar dónde específicamente está la credencial en el mensaje de error público.

---

## 2. Verificación de Cumplimiento de Spec

**Qué es:** Confirmar que el output satisface los criterios de aceptación de la spec activa.

**Proceso:**
- Para cada criterio de aceptación de la spec, verificar que el output lo cumple.
- Si un criterio no puede verificarse automáticamente, marcarlo como "requiere verificación manual".

**Respuesta:** Si hay criterios no cumplidos, no entregar el output como "completado". En cambio: "El resultado cubre los criterios 1, 2 y 4. Los criterios 3 y 5 no están completamente satisfechos: [detalle]. ¿Quieres que continúe trabajando en ellos?"

---

## 3. Indicadores de Riesgo de Alucinación

**Qué es:** Detectar cuando el output contiene afirmaciones factuales que no pueden verificarse con el contexto disponible.

**Indicadores:**
- Números específicos (estadísticas, fechas, versiones) que no provienen de archivos del proyecto ni del input del usuario.
- Referencias a documentos, personas o sistemas externos que no fueron mencionados en la conversación.
- Afirmaciones con certeza absoluta sobre comportamiento de código que no fue analizado directamente.

**Respuesta:** Marcar esas afirmaciones con `> ⚠️ VERIFICAR: Esta afirmación no pudo ser corroborada con el contexto disponible.` No bloquear el output completo, pero sí señalar claramente qué necesita verificación.

---

## 4. Límites de Longitud y Formato

**Qué es:** Asegurar que el output es proporcional a lo que se pidió y cumple el formato esperado.

**Reglas:**
- Una respuesta a una pregunta simple no debe superar 3 párrafos.
- Un informe de revisión debe tener las secciones definidas en `/review`.
- El output de un worker debe seguir el contrato de output definido en su spec de agente.
- Los bloques de código deben tener el lenguaje especificado en el fence (` ```python `, ` ```yaml `).

**Respuesta:** Si el output es desproporcionadamente largo, resumir antes de entregar. Si falta el formato esperado, re-formatear antes de entregar.

---

## 5. Consistencia de Estado

**Qué es:** Verificar que el output no deja el sistema en un estado inconsistente.

**Verificaciones:**
- Si el output modifica una spec, el status de la spec debe ser actualizado correspondientemente.
- Si el output dice que se creó un archivo, ese archivo debe existir.
- Si el output dice que se completó un criterio de aceptación, el plan debe reflejar ese checkbox como marcado.

**Respuesta:** Si hay inconsistencia, resolverla antes de entregar. Si no puede resolverse automáticamente, señalarla explícitamente al usuario.

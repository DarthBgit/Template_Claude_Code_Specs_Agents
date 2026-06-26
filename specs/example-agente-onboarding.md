# Spec: Agente de Onboarding de Usuarios

---

## Metadatos

| Campo | Valor |
|---|---|
| **Nombre** | Agente de Onboarding de Usuarios |
| **Autor** | Equipo de Producto |
| **Fecha** | 2026-06-16 |
| **Status** | `aprobado` |
| **Rama** | `feature/agente-onboarding-usuarios` |
| **Spec relacionada** | specs/autenticacion-oauth.md |

---

## Problema y Contexto

Actualmente, los nuevos usuarios que se registran en la plataforma no reciben guía sobre cómo configurar su cuenta ni sobre las funciones principales. Esto genera una tasa de abandono del 40% en los primeros 3 días, según los datos de analítica.

Necesitamos un agente conversacional que acompañe al usuario durante sus primeras interacciones: que recopile información básica de su perfil, le muestre las funciones más relevantes para su caso de uso, y lo conecte con los recursos de ayuda adecuados.

---

## Objetivo

### Qué DEBE hacer

- Dar la bienvenida al usuario por su nombre al primer login.
- Hacer 3 preguntas para entender el rol y objetivo del usuario.
- Basado en las respuestas, mostrar un recorrido personalizado de máximo 5 pasos.
- Registrar que el onboarding fue completado para no repetirlo.
- Ofrecer acceso al onboarding desde el menú de ayuda en cualquier momento.

### Qué NO DEBE hacer

- No recopilar información más allá de: nombre, rol, objetivo principal.
- No enviar emails ni notificaciones externas (eso es responsabilidad de otro módulo).
- No modificar la configuración del usuario sin confirmación explícita.
- No bloquear el acceso a la plataforma si el usuario omite el onboarding.

---

## Criterios de Aceptación

1. Dado que un usuario completa su registro, cuando accede por primera vez, entonces el agente inicia automáticamente el flujo de onboarding en menos de 2 segundos.
2. Dado que el agente hace las 3 preguntas de perfil, cuando el usuario responde todas, entonces el sistema muestra un recorrido de 3 a 5 pasos adaptado a las respuestas (no el mismo recorrido genérico para todos).
3. Dado que el usuario completa o salta el onboarding, cuando vuelve a iniciar sesión, entonces el agente NO repite el flujo automáticamente.
4. Dado que el usuario llega al paso final del onboarding, cuando lo completa, entonces el sistema marca `onboarding_completado: true` en su perfil y registra la fecha.
5. Dado que el usuario hace clic en "Omitir onboarding", cuando confirma la omisión, entonces el flujo se cierra sin errores y el usuario puede acceder a la plataforma normalmente.
6. Dado que el usuario accede al menú de ayuda, cuando hace clic en "Repetir onboarding", entonces el flujo inicia desde el paso 1 independientemente del estado previo.

---

## Diseño de Alto Nivel

### Flujo Principal

```
1. El sistema detecta primer login del usuario (onboarding_completado = false)
2. El agente saluda: "¡Hola [nombre]! Soy tu asistente de bienvenida..."
3. El agente hace Pregunta 1: ¿Cuál es tu rol? [opciones predefinidas]
4. El agente hace Pregunta 2: ¿Cuál es tu principal objetivo con la plataforma?
5. El agente hace Pregunta 3: ¿Cuánta experiencia tienes con herramientas similares?
6. El sistema selecciona la ruta de onboarding según respuestas (lógica en recorridos.md)
7. El agente presenta los pasos del recorrido, uno por uno, con opción de avanzar/retroceder
8. Al completar el último paso, el agente confirma y actualiza el perfil del usuario
9. El agente se despide y ofrece acceso al centro de ayuda
```

### Componentes Involucrados

| Componente | Rol en esta feature |
|---|---|
| Agente Orquestador | Maneja el estado del flujo de onboarding |
| Worker Research | Consulta el perfil del usuario y selecciona la ruta apropiada |
| Worker Executor | Actualiza el campo `onboarding_completado` en el perfil |
| Worker Validator | Verifica que el perfil fue actualizado correctamente |

---

## Guardrails Requeridos

### Input
- [ ] Validar que el `user_id` es un UUID válido antes de iniciar el flujo.
- [ ] Las respuestas a las preguntas deben estar dentro de las opciones permitidas (no texto libre sin validar).
- [ ] El nombre del usuario debe ser sanitizado antes de mostrarse (prevención XSS).

### Proceso
- [ ] El flujo no puede avanzar más de 5 pasos (límite hardcodeado, no configurable por el usuario).
- [ ] Máximo 3 reintentos si falla la actualización del perfil antes de escalar al soporte.
- [ ] El agente no puede realizar llamadas a APIs externas durante el onboarding.

### Output
- [ ] El campo `onboarding_completado` debe ser booleano, no string.
- [ ] El campo `onboarding_fecha` debe ser ISO 8601 con timezone UTC.
- [ ] El recorrido seleccionado debe coincidir con al menos una de las combinaciones definidas en `recorridos.md`.

---

## Workers Necesarios

| Worker | Tarea | Paralelo con |
|---|---|---|
| `research` | Consultar perfil del usuario y reglas de recorridos | — |
| `executor` | Actualizar `onboarding_completado` y `onboarding_fecha` en el perfil | — |
| `validator` | Verificar que el perfil fue actualizado con los valores correctos | Después de executor |

---

## Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| El usuario cierra el navegador a mitad del onboarding | Alta | Bajo | Guardar el paso actual en localStorage; retomar donde dejó |
| La actualización del perfil falla por timeout de API | Media | Alto | Reintentar hasta 3 veces con backoff exponencial; si falla, marcar para reintento asíncrono |
| El agente selecciona un recorrido incorrecto para el perfil del usuario | Baja | Medio | El usuario puede cambiar su recorrido desde ajustes; el validator verifica la coherencia |
| El nombre del usuario contiene caracteres especiales que rompen el saludo | Media | Bajo | Sanitizar con allowlist de caracteres antes de mostrar |

---

## Plan de Pruebas

### Casos de prueba principales

1. **Caso feliz:** Usuario nuevo completa las 3 preguntas → recibe recorrido de 4 pasos → completa todos → perfil actualizado correctamente.
2. **Caso límite:** Usuario responde las 3 preguntas con la combinación más inusual → el sistema asigna el recorrido genérico (fallback) → no hay error.
3. **Caso de error:** La API de perfil devuelve 503 al intentar actualizar → el sistema reintenta 3 veces → notifica al usuario que hubo un problema y que sus respuestas serán guardadas pronto.
4. **Caso de omisión:** Usuario hace clic en "Omitir" → confirma → llega al dashboard normal → en su próximo login NO se muestra el onboarding automáticamente.

### Datos de prueba necesarios

- Usuario con `onboarding_completado: false` (nuevo usuario estándar)
- Usuario con `onboarding_completado: true` (usuario que ya completó el proceso)
- Usuario con nombre que contiene caracteres especiales: `O'Brien & Co. <test>`

---

## Definition of Done

- [ ] Los 6 criterios de aceptación están cumplidos y verificados manualmente
- [ ] El worker-validator emitió veredicto `pass` para la actualización del perfil
- [ ] El `/review` no tiene hallazgos críticos
- [ ] El status de esta spec está en `implementado`
- [ ] El PR referencia esta spec en la descripción con el enlace al archivo
- [ ] El flujo de onboarding fue probado en los 4 casos de prueba definidos arriba
- [ ] El campo `recorridos.md` fue creado o actualizado con las rutas disponibles

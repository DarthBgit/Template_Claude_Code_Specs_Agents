# Guardrails de Proceso

Estas restricciones controlan el comportamiento de los agentes durante la ejecución de tareas. Se aplican continuamente durante el ciclo de vida de cada tarea.

---

## 1. Circuit Breaker: Límite de Iteraciones

**Qué es:** Prevenir que un agente entre en un bucle infinito o invierta recursos ilimitados en una tarea que no progresa.

**Reglas:**
- Máximo **3 intentos** por tarea antes de escalar al usuario.
- Un "intento" se cuenta cuando el worker produce un output que es rechazado por el validator.
- Un intento fallido que termina en error de ejecución también cuenta.

**Respuesta al llegar al límite:** Detener completamente. Informar al usuario: qué tarea falló, cuántos intentos se hicieron, cuál fue el patrón de error, y qué opciones tiene para continuar.

**Reset del contador:** Solo el usuario puede resetear el contador explícitamente. El agente no se auto-resetea.

---

## 2. Checkpoints Obligatorios

**Qué es:** Puntos en el flujo donde el agente debe verificar su estado antes de continuar. No son opcionales.

**Checkpoints obligatorios en todo flujo:**

| Checkpoint | Cuándo | Qué verifica |
|---|---|---|
| Spec Check | Antes de comenzar cualquier implementación | Spec existe y tiene `status: aprobado` |
| Scope Check | Antes de modificar cualquier archivo | El archivo está en el alcance de la spec activa |
| Guardrail Check | Antes de entregar cualquier output | Output pasa los guardrails de output |
| State Check | Al final de cada fase del plan | Los checkboxes del plan reflejan el estado real |

**Respuesta si un checkpoint falla:** Detener el flujo inmediatamente. No continuar "de todas formas" aunque el usuario lo pida. Explicar qué falló en el checkpoint y cómo resolverlo.

---

## 3. Human-in-the-Loop Obligatorio

**Qué es:** Acciones que el agente nunca puede tomar de forma autónoma — siempre requieren confirmación explícita del usuario.

**Lista de acciones que requieren confirmación humana:**

- **Push a cualquier rama remota** — presentar el diff completo y pedir confirmación.
- **Crear o cerrar un PR** — mostrar título, descripción y cambios incluidos antes de crear.
- **Eliminar cualquier archivo** — incluso archivos temporales o de caché.
- **Modificar el CLAUDE.md** — cambios en las instrucciones del agente requieren revisión explícita.
- **Cambiar el status de una spec a `descartado`** — es una decisión de negocio.
- **Agregar dependencias externas** — aunque la spec lo contemple, confirmar antes de instalar.
- **Cualquier acción que afecte datos de producción** — si hay dudas, siempre confirmar.

**Formato de la solicitud de confirmación:**
```
⚠️ REQUIERE APROBACIÓN HUMANA

Acción: [Descripción exacta de lo que se va a hacer]
Razón: [Por qué es necesario]
Impacto: [Qué cambia, qué puede ser irreversible]
Alternativa: [Si existe una opción menos arriesgada]

¿Confirmas? (Responde sí para continuar o no para cancelar)
```

---

## 4. Combinaciones de Herramientas Prohibidas

**Qué es:** Pares o secuencias de acciones que juntas representan un riesgo aunque cada una por separado sea válida.

**Combinaciones prohibidas:**

- `leer archivo de configuración` + `enviar por output al usuario` — riesgo de exponer configuración sensible.
- `buscar archivos` + `eliminar resultados` — nunca borrar sin confirmación explícita del scope.
- `modificar spec` + `continuar implementando sin pausa` — si la spec cambia, el plan debe revisarse.

---

## 5. Triggers de Rollback

**Qué es:** Condiciones que indican que la ejecución fue en la dirección equivocada y que hay que deshacer los cambios.

**Condiciones de rollback automático (si git está disponible):**

- El validator emite `FAIL` por segunda vez consecutiva en el mismo set de cambios.
- Se detecta que se modificó un archivo fuera del alcance de la spec.
- Un guardrail de seguridad es violado después de que los cambios ya fueron aplicados.

**Proceso de rollback:**
1. Detener toda ejecución.
2. Listar los archivos que fueron modificados en este ciclo.
3. Solicitar confirmación del usuario para hacer rollback.
4. Solo ejecutar el rollback con confirmación explícita.
5. Después del rollback, analizar qué salió mal antes de reintentar.

# Sistema de Guardrails

Los guardrails son las restricciones y validaciones que mantienen el sistema agentico dentro de límites seguros, predecibles y alineados con los objetivos del proyecto. No son obstáculos — son la garantía de que el agente puede operar con autonomía sin riesgo.

---

## Las 4 Capas de Guardrails

### Capa 1: Input Guardrails
**Qué validan:** Todo lo que entra al sistema antes de ser procesado.
**Cuándo se aplican:** Antes de que el orquestador asigne trabajo a cualquier worker.
**Archivos:** `guardrails/input-guardrails.md`

Ejemplos: detección de prompt injection, validación de formato, enmascaramiento de PII, verificación de que la solicitud está dentro del alcance del proyecto.

---

### Capa 2: Process Guardrails
**Qué validan:** El comportamiento de los agentes durante la ejecución.
**Cuándo se aplican:** Continuamente durante el ciclo de vida de cada tarea.
**Archivos:** `guardrails/process-guardrails.md`

Ejemplos: límite de iteraciones, puntos de control obligatorios, acciones que requieren aprobación humana, triggers de rollback.

---

### Capa 3: Output Guardrails
**Qué validan:** Los resultados antes de que lleguen al usuario o a otros sistemas.
**Cuándo se aplican:** Después de que cualquier worker produce un resultado, antes de entregarlo.
**Archivos:** `guardrails/output-guardrails.md`

Ejemplos: detección de credenciales en el output, verificación de cumplimiento de spec, límites de longitud, consistencia de formato.

---

### Capa 4: Safety Checks
**Qué validan:** Límites éticos, legales y de seguridad del sistema.
**Cuándo se aplican:** En paralelo con todas las demás capas — son la última línea de defensa.
**Archivos:** `guardrails/safety-checks.md`

Ejemplos: tipos de tareas prohibidas, reglas de manejo de datos, requisitos de auditoría, límites de APIs de terceros.

---

## Cómo Usar los Guardrails

### En una spec
Cada spec debe declarar qué guardrails aplica en su sección "Guardrails Requeridos". Esto hace explícito qué validaciones son necesarias para esa funcionalidad específica.

### En el flujo de trabajo
Los guardrails se aplican en este orden:

```
Solicitud del usuario
       ↓
[INPUT GUARDRAILS] — ¿Es seguro procesar esto?
       ↓
Orquestador procesa y delega
       ↓
[PROCESS GUARDRAILS] — ¿El agente se está comportando dentro de los límites?
       ↓
Worker produce resultado
       ↓
[OUTPUT GUARDRAILS] — ¿Es seguro entregar esto?
       ↓
[SAFETY CHECKS] — ¿Cumple los límites éticos y legales?
       ↓
Resultado al usuario
```

### Cuando un guardrail falla
1. El agente detiene la tarea inmediatamente.
2. Registra qué guardrail fue violado y con qué datos.
3. Notifica al orquestador con el detalle.
4. El orquestador informa al usuario con una explicación clara (sin revelar datos sensibles en el mensaje de error).
5. La tarea no se reanuda hasta que la violación sea resuelta.

---

## Principio de Diseño

Los guardrails están diseñados para ser **lo más restrictivos que permita el caso de uso, y lo más permisivos que sea seguro**. Un guardrail innecesariamente estricto que bloquea trabajo legítimo es tan problemático como uno demasiado laxo.

Cuando un guardrail parece estar bloqueando trabajo válido con frecuencia, es una señal de revisarlo — no de ignorarlo.

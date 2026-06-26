# Workflow: Desarrollo de Nueva Funcionalidad

**Patrón base:** Review Loop con Escalación  
**Tiempo típico:** 4-8 ciclos de agente  
**Prerrequisito:** Acceso a la carpeta `specs/` y `guardrails/`

---

## Cuándo Usar Este Workflow

Cuando se necesita implementar algo nuevo que no existe en el proyecto. Si es un cambio menor a algo existente, considera `bug-investigation.md` en cambio.

---

## El Flujo Completo

### Fase 0: Preparación
**Responsable:** Orquestador  
**Patrón:** —

```
[ ] Verificar que no existe ya una spec para esta funcionalidad
[ ] Si existe: revisar su status (borrador/aprobado/implementado)
[ ] Si no existe: ir a Fase 1
[ ] Si existe y está aprobada: saltar a Fase 3
[ ] Si existe e implementada: notificar al usuario y confirmar si es una modificación
```

---

### Fase 1: Especificación (SDD)
**Responsable:** Orquestador + Usuario  
**Patrón:** Lineal  
**Comando:** `/spec [nombre de la funcionalidad]`

```
[ ] El orquestador genera la spec usando la plantilla specs/_template.md
[ ] El usuario revisa y aprueba la spec
⚠️ CHECKPOINT HUMANO: El usuario confirma que la spec es correcta
[ ] El orquestador cambia el status de la spec a "aprobado"
```

**No continúes a la Fase 2 sin spec aprobada.**

---

### Fase 2: Investigación de Contexto
**Responsable:** Worker Research  
**Patrón:** Fan-out (si hay múltiples aspectos a investigar) o Lineal

```
[ ] Identificar qué contexto necesita el executor para implementar
[ ] Lanzar worker-research con scope: archivos relevantes de la spec
[ ] Worker-research devuelve: contexto técnico, archivos relacionados, patrones existentes
[ ] Orquestador valida el informe de investigación
[ ] Si faltan datos: re-lanzar worker-research con scope expandido (1 sola vez)
```

---

### Fase 3: Planificación
**Responsable:** Orquestador  
**Comando:** `/plan [ruta de la spec]`

```
[ ] Generar plan de implementación con checkboxes
[ ] Identificar paralelismos posibles
[ ] Marcar los checkpoints de validación entre fases
⚠️ CHECKPOINT HUMANO: Usuario confirma el plan antes de implementar
[ ] Crear rama de feature: git checkout -b feature/[nombre-de-la-spec]
```

---

### Fase 4: Implementación
**Responsable:** Worker Executor  
**Patrón:** Review Loop (máx. 3 iteraciones)

```
Iteración:
  [ ] Lanzar worker-executor con: spec, tarea del plan, archivos en alcance, contexto del research
  [ ] Worker-executor produce resultado
  [ ] Aplicar output-guardrails al resultado
  [ ] Si guardrail falla: NO lanzar validator — corregir guardrail violation primero
  [ ] Lanzar worker-validator con: resultado del executor + spec
  
  Si validator dice PASS:
    [ ] Marcar checkbox del plan como completado
    [ ] Continuar con el siguiente paso del plan
    
  Si validator dice FAIL:
    [ ] Revisar hallazgos del validator
    [ ] Preparar briefing mejorado para el executor
    [ ] Reintentar (contar iteración)
    [ ] Si 3 iteraciones fallidas: ir a Escalación
```

---

### Fase 5: Revisión Final
**Responsable:** Orquestador  
**Comando:** `/review`

```
[ ] Ejecutar /review con todas las fases completadas
[ ] Verificar que todos los criterios de aceptación de la spec están cumplidos
[ ] Verificar que el Definition of Done está cumplido
⚠️ CHECKPOINT HUMANO: Usuario revisa el /review y aprueba
[ ] Actualizar status de la spec a "implementado"
```

---

### Fase 6: Entrega
**Responsable:** Orquestador

```
[ ] Commit con mensaje descriptivo que referencia la spec
⚠️ CHECKPOINT HUMANO: Confirmar push a rama remota
[ ] git push -u origin feature/[nombre]
⚠️ CHECKPOINT HUMANO: Confirmar creación de PR (si aplica)
[ ] PR description incluye enlace a la spec y resumen del plan ejecutado
```

---

## Escalación

Si en cualquier fase el flujo se bloquea:

1. Detener la ejecución.
2. Guardar el estado actual: fase, checkboxes completados, último output de cada worker.
3. Informar al usuario:
   - En qué fase está bloqueado
   - Por qué no puede continuar solo
   - Qué necesita del usuario para retomar
4. Esperar instrucciones. No reintentar por cuenta propia.

---

## Diagrama de Flujo

```
Usuario solicita feature
        ↓
[Fase 0] ¿Spec existe y está aprobada?
        ├── No → [Fase 1] Crear spec → Aprobación humana
        └── Sí ──────────────────────────────────────┐
                                                      ↓
                                           [Fase 2] Research
                                                      ↓
                                           [Fase 3] Plan → Aprobación humana
                                                      ↓
                                           [Fase 4] Implement → Validate
                                                ↑         |
                                                └──FAIL────┘ (máx 3x)
                                                      ↓ PASS
                                           [Fase 5] Review final → Aprobación
                                                      ↓
                                           [Fase 6] Commit + Push + PR
```

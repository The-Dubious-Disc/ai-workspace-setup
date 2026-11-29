---
name: cargar
description: >-
  Carga el contexto vivo de un proyecto o genera un reporte consolidado
  multi-proyecto desde AI_Context (Google Drive, Notion o local). Usar cuando
  el usuario escriba "/cargar", "cargar <proyecto>", "cargar todos", "retomemos",
  "reporte de campañas", "estado de mis proyectos", o al iniciar una rutina
  autónoma.
---

# Cargar Contexto o Reporte Multi-Proyecto (`cargar`)

Skill para reconstruir con precisión el estado de un proyecto (incluyendo avances dejados por otros agentes en `sesiones/`) o consolidar métricas de múltiples proyectos sin saturar la ventana de contexto.

## 1. Localizar el Hub `AI_Context`

1. En agentes locales, lee `~/.ai-context/config.md` (Windows: `%USERPROFILE%\.ai-context\config.md`) para conocer el **Hub** (`Google Drive` | `Notion` | `Local-Git`), la ruta local o ID/URL de Notion y las herramientas MCP disponibles.
2. En agentes en la nube (ej. Grok Bot), usa tu integración o MCP de Google Drive / Notion para abrir `AI_Context`.
3. **Si no existe configuración ni `AI_Context`:** informa que el sistema aún no está configurado en este agente y pide el link del repositorio de instalación (`https://github.com/The-Dubious-Disc/ai-workspace-setup`) o la ruta/URL de `AI_Context`.

## 2. Determinar el Modo de Carga

- **Modo A — Proyecto puntual:** el usuario pide un proyecto (`cargar <proyecto>`, `/cargar plataforma-reservas`, "retomemos la campaña X").
- **Modo B — Reporte consolidado multi-proyecto:** el usuario pide una vista general (`cargar todos`, `cargar campanas`, "cómo van mis campañas", "estado de mis proyectos").

---

## Modo A: Cargar un Proyecto Puntual

### Paso A1 — Resolver el proyecto
- Busca `<slug>` exacto o por coincidencia aproximada en `AI_Context/_CONFIG.md` (o en la base `Proyectos` de Notion / subcarpetas de `AI_Context/`).
- Si el usuario no indicó nombre o hay más de una coincidencia, muestra la lista de proyectos existentes con su estado y pregunta cuál cargar.

### Paso A2 — Lectura progresiva en 4 capas (no leas todo ciegamente)
1. **`CONTEXTO.md` (o página del proyecto en Notion):** lee el resumen vivo completo (objetivo, decisiones clave, próximos pasos y `ultima_actualizacion`).
2. **Reconciliación de `sesiones/`:** lista los archivos de `sesiones/` (o subpáginas `Sesiones` en Notion). Si existen sesiones **más recientes** que `ultima_actualizacion` de `CONTEXTO.md` (por ejemplo, reportes automáticos dejados por Grok Bot o exports desde Web), **léelas ahora** e incorpóralas como el estado más fresco.
   - Si detectaste sesiones no consolidadas y tienes acceso de escritura, ofrece al usuario actualizar `CONTEXTO.md` con esos datos.
3. **`specs/` (lectura selectiva):** lista los archivos/páginas de `specs/` con su título y `estado` (`DRAFT`, `READY_FOR_EXECUTION`, `READY_FOR_BUILD`, `NEEDS_APPROVAL`, `DONE`). Carga completos **únicamente** los specs activos o relevantes para la tarea actual.
   - **Nota crítica para Google Drive local:** si en `specs/` o `sesiones/` ves archivos `.gdoc` (creados por Gemini Web), son punteros JSON sin contenido. Léelos usando el **MCP o CLI de Google Drive**, nunca leyendo el `.gdoc` crudo del disco. Si no tienes MCP de Drive disponible, avisa al usuario que ese doc debe exportarse o conectarse vía MCP.
4. **`insumos/` (solo inventario):** lista los nombres de archivo disponibles para saber qué material existe. Lee el contenido de un insumo solo si el usuario o la tarea actual lo requiere.

### Paso A3 — Respuesta según modo de ejecución

- **Si estás en modo interactivo (con el usuario):**
  Devuelve un resumen ejecutivo breve (6 a 10 líneas) con:
  1. **Proyecto y estado actual** (indicando último agente y fecha real tras reconciliar `sesiones/`).
  2. **Novedades detectadas** (si hubo sesiones recientes posteriores a `CONTEXTO.md`).
  3. **Decisiones clave activas** (máximo 3-5 puntos para no contradecir acuerdos).
  4. **Specs/Briefs disponibles** con su `estado`.
  5. **Próximo paso / Handoff** y pregunta directa: *"¿Arrancamos por ahí o querés hacer otra cosa?"*

- **Si estás en modo autónomo (ej. Routine de Grok Bot):**
  1. Verifica que exista un brief/spec en estado **`READY_FOR_EXECUTION`** asignado a tu agente (si está en `DRAFT` o `NEEDS_APPROVAL`, no ejecutes cambios; reporta el bloqueo).
  2. Extrae los **Guardrails** (*Permitido sin preguntar* vs. *Requiere aprobación humana*).
  3. Ejecuta únicamente dentro de los límites permitidos. Si aparece una condición que excede el guardrail, detén esa acción, marca `estado: NEEDS_APPROVAL` y registra el motivo ejecutando `guardar`.
  4. Al finalizar la corrida, ejecuta siempre `guardar` dejando el snapshot estructurado en `sesiones/`.

---

## Modo B: Reporte Consolidado Multi-Proyecto

Ideal cuando el usuario pide ver el estado general o cruzar métricas (ej. `cargar campanas` o `cargar todos`).

1. Lee `AI_Context/_CONFIG.md` (o la base `Proyectos` de Notion).
2. Filtra los proyectos según el pedido (`tipo: marketing`, `tags`, prefijo o todos los activos excluyendo `DONE` si no pidió histórico).
3. Por cada proyecto filtrado:
   - Lee el frontmatter YAML y la sección *Estado Actual y Métricas* de su `CONTEXTO.md`.
   - Verifica si hay una sesión en `sesiones/` más nueva que `CONTEXTO.md`; si la hay, toma las `metricas`, `estado_resultante` y `alertas` de esa última sesión como fuente vigente.
4. Presenta un **reporte ejecutivo único**:
   - **Tabla consolidada:** `Proyecto | Estado | Último agente y fecha | Métricas clave | Alertas / Próximo paso`
   - **Focos de atención:** destaca primero proyectos en `NEEDS_APPROVAL`, con alertas o con handoff pendiente para el usuario.
   - Si el usuario pidió guardar este consolidado (ej. como reporte semanal), sugiere guardarlo en un proyecto de gestión o en el archivo de entregables que indique.

## 3. Reglas de Seguridad

- Nunca modifiques archivos en `insumos/` (solo lectura).
- Si un `CONTEXTO.md` hace referencia a un repositorio Git local o remoto en otra carpeta, verifica su rama/estado solo cuando el usuario pida trabajar en código.

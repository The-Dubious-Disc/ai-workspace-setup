---
name: guardar
description: >-
  Destila la sesión actual, baja a tierra decisiones y entregables, y guarda o
  actualiza el contexto de un proyecto en AI_Context (Google Drive, Notion o
  local). Usar cuando el usuario escriba "/guardar", "guardar <proyecto>",
  "guardá el contexto", o al cerrar una sesión o rutina autónoma.
---

# Guardar Contexto de Proyecto (`guardar`)

Skill para crear desde cero o actualizar de forma segura el estado de un proyecto en el almacenamiento compartido `AI_Context`, sin volcar transcripciones crudas ni pisar el trabajo de otros agentes.

## 1. Localizar el Hub `AI_Context`

1. En agentes locales, lee `~/.ai-context/config.md` (Windows: `%USERPROFILE%\.ai-context\config.md`) para obtener el **Hub** (`Google Drive` | `Notion` | `Local-Git`), la ruta local o ID/URL de Notion, y si hay MCP de Drive/Notion activo.
2. En agentes en la nube (ej. Grok Bot), usa tu integración o MCP de Google Drive / Notion para ubicar `AI_Context` y su configuración `_CONFIG`.
3. **Si no existe configuración ni `AI_Context`:** pregunta una sola vez dónde guardar (Google Drive sincronizado, Notion o carpeta local), crea `AI_Context/` + `_CONFIG.md` (o página `AI_Context` + `_CONFIG` + base `Proyectos` en Notion) y guarda `~/.ai-context/config.md`.

## 2. Resolver el Proyecto (`<slug-proyecto>`)

- Usa el nombre indicado tras `guardar` (ej. `guardar campana-verano`).
- Si no se indicó nombre, usa el proyecto activo si antes ejecutaste `cargar` en esta conversación; si no hay ninguno, pregunta al usuario.
- Normaliza a slug limpio: minúsculas, sin tildes ni espacios, palabras separadas por guiones (ej. `Plataforma Reservas` → `plataforma-reservas`).

## 3. Detectar Proyecto Nuevo vs. Existente

- **Si NO existe `<slug>` en `AI_Context` (crear desde cero):**
  - *En Drive / local:* crea `AI_Context/<slug>/` con `CONTEXTO.md` y las subcarpetas `specs/`, `sesiones/` e `insumos/`.
  - *En Notion:* crea una nueva página dentro de la base de datos `Proyectos` con sus propiedades iniciales y subpáginas/bases `Specs y Briefs`, `Sesiones` e `Insumos`.
- **Si SÍ existe `<slug>` (guardar sobre existente):**
  1. **Lee primero** `CONTEXTO.md` (o la página del proyecto en Notion) y revisa si hay archivos en `sesiones/` más nuevos que `ultima_actualizacion`.
  2. **Preserva decisiones previas:** nunca borres decisiones existentes sin avisar. Si una decisión cambió en esta sesión, agrega la nueva con fecha y motivo breve.
  3. **Nunca edites ni borres** nada dentro de `insumos/`.

## 4. Destilar y Escribir ("Bajar a Tierra")

Nunca pegues el chat completo. Separa el resultado en tres artefactos:

### A. Snapshot inmutable en `sesiones/YYYY-MM-DD_HHMM_<agente>.md`
Siempre crea un archivo **nuevo** (append-only; nunca sobrescribas sesiones previas ni de otros agentes). En Notion, agrega una entrada nueva en `Sesiones`.

````markdown
---
proyecto: "<slug>"
fecha: "YYYY-MM-DD HH:MM"
agente: "<claude-code|antigravity|grokbot|gemini-web|chatgpt-web>"
modo: "<interactivo|autonomo>"
estado_resultante: "<DRAFT|READY_FOR_EXECUTION|READY_FOR_BUILD|NEEDS_APPROVAL|EN_CURSO|PAUSADO|DONE>"
handoff_para: "<ninguno|antigravity|claude-code|grokbot|gemini-web|chatgpt-web|usuario>"
metricas: {}
alertas: []
---

# Sesión: YYYY-MM-DD HH:MM — <agente>

## 1. Resumen de lo Hecho
- [2 a 5 puntos concretos]

## 2. Métricas y Evidencia
- [KPIs, resultados de campaña, o resultado de build/tests]

## 3. Decisiones Nuevas
- [Decisiones y motivo; "Sin cambios" si no hubo]

## 4. Recursos / Archivos Tocados
- [Rutas o links relevantes, sin pegar código entero]

## 5. Bloqueos o Aprobaciones Pendientes
- [Ninguno / Motivo si quedó en NEEDS_APPROVAL]

## 6. Próximo Paso Sugerido
- [Acción concreta siguiente]
````

### B. Resumen vivo en `CONTEXTO.md` (máximo 100 líneas)
Actualiza `CONTEXTO.md` consolidando el estado actual (si corres como agente autónomo en paralelo y preferís evitar conflictos, podés escribir **solo** el snapshot en `sesiones/` y dejar que el próximo `cargar` lo consolide).

````markdown
---
proyecto: "<slug>"
tipo: "<marketing|software|documento|investigacion|otro>"
estado: "<estado_resultante>"
ultima_actualizacion: "YYYY-MM-DD HH:MM"
ultimo_agente: "<agente>"
handoff_para: "<handoff_para>"
tags: []
metricas_clave: {}
---

# Proyecto: <Nombre legible>

## 1. Objetivo
[2-3 líneas con meta y entregable final.]

## 2. Estado Actual y Métricas
- **Resumen:** [Punto exacto donde quedó hoy.]
- **Métricas clave:** [KPIs o avance actual.]

## 3. Decisiones Clave (No deshacer sin consultar)
- `YYYY-MM-DD` — [Decisión vigente y motivo.]

## 4. Próximos Pasos
- [ ] [Paso 1 concreto]
- [ ] [Paso 2 concreto]
- [ ] [Paso 3 concreto]

## 5. Specs y Referencias
- **Specs activos (`specs/`):** [archivo.md (estado)]
- **Insumos (`insumos/`, solo lectura):** [archivos clave]
- **Repo Git / URL externa:** [URL o ruta local y rama / N/A]

## 6. Registro Reciente de Sesiones (Máx. 5 — más reciente arriba)
- `YYYY-MM-DD HH:MM` (`<agente>`): [1 línea] → `sesiones/<archivo.md>`
````

Si el registro supera las 5 entradas, quita las más antiguas de `CONTEXTO.md` (los archivos completos siguen intactos en `sesiones/`).

### C. Specs, Briefs o Entregables Largos en `specs/<nombre>.md`
Si en la sesión se definió un spec técnico, arquitectura o brief de campaña, guárdalo en `specs/` (no dentro de `CONTEXTO.md`) con frontmatter:

````markdown
---
titulo: "<Título>"
proyecto: "<slug>"
tipo: "<campana-marketing|spec-tecnico|propuesta|arquitectura>"
estado: "<DRAFT|READY_FOR_EXECUTION|READY_FOR_BUILD|NEEDS_APPROVAL|DONE>"
autor: "<agente>"
fecha: "YYYY-MM-DD"
asignado_a: "<grokbot|antigravity|claude-code|usuario>"
actualizado: "YYYY-MM-DD HH:MM"
---
````

Incluye secciones claras de **Objetivo y Alcance**, **Especificación / Estrategia**, **Guardrails** (*Permitido sin preguntar* vs. *Requiere aprobación humana*) y **Criterios de Aceptación**.

## 5. Actualizar Índice Global

Actualiza la fila correspondiente de `<slug>` en `AI_Context/_CONFIG.md` (o propiedades de la fila en Notion `Proyectos`) con `Estado`, `Última actualización`, `Último agente` y `Handoff para`.

## 6. Fallback sin Escritura Directa

Si operas en un entorno sin escritura directa al Hub, entrega los bloques Markdown listos para exportar o descargar indicando la **ruta y nombre exacto** de cada archivo (priorizando el archivo de `sesiones/` y, si hubo spec nuevo, `specs/<nombre>.md`).

## 7. Reglas de Seguridad Obligatorias

- **Nunca** modifiques ni borres archivos en `insumos/`.
- **Nunca** guardes contraseñas, API keys, tokens, archivos `.env` ni credenciales dentro de `AI_Context`.
- **Nunca** copies repositorios Git, `node_modules` ni builds dentro de `AI_Context`; guarda únicamente la ruta local o URL del repo y su rama en `CONTEXTO.md`.

## 8. Confirmación Final

Responde en 4 a 6 líneas indicando: si el proyecto fue creado o actualizado, ruta/archivos creados, estado resultante y quién tiene el próximo paso (`handoff_para`).

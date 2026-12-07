# AI Context Setup (`guardar` / `cargar` Multi-Agente)

Sistema liviano para que todos tus agentes de IA (**Claude Code**, **Antigravity**, **Grok Bot**, **Gemini Web**, **ChatGPT Web**, **Codex**, **Cursor**, **Gemini CLI**) compartan el contexto vivo de tus proyectos sin copiar y pegar entre chats y **sin usar este repositorio como espacio de trabajo**.

---

## Cómo instalarlo (en 1 paso según tu agente)

### Opción A — Agentes Locales y Grok Bot (`Claude Code`, `Antigravity`, `Grok Bot`, `Codex`, `Cursor`)
Abre tu agente y pégale este mensaje (repositorio completo en `https://github.com/The-Dubious-Disc/ai-workspace-setup`). Reemplaza `<REF>` por un **tag o commit fijado** (recomendado: un tag de release, por ejemplo `v0.1.0`; distinto de la versión del protocolo `2.3.0`), no por `main`, para que un cambio en la rama no reconfigure en silencio a todos los agentes:

> `Lee https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/<REF>/INSTALL.md y configura mi sistema de contexto compartido para este agente. Si esa URL responde 404, lee INSTALL.md desde el clon local o con GitHub autenticado, en el mismo <REF>.`

> **Si el repositorio es privado,** `raw.githubusercontent.com` responde **404** sin autenticación. No lo publiques para resolver ese 404. El agente no debe insistir con esa URL. Lee los archivos por **clon local** (la ruta del `git clone`) o por **GitHub autenticado** (`gh api repos/The-Dubious-Disc/ai-workspace-setup/contents/INSTALL.md?ref=<REF>`, o el conector de GitHub), siempre con el mismo `<REF>`.

El agente detectará qué herramienta es, creará tu espacio `AI_Context` en **Google Drive**, **Notion** o carpeta local, guiará permisos/conectores e instalará las skills `guardar` y `cargar`.

<details>
<summary>¿El repo es privado o tu agente local no tiene acceso a internet? (Clon local)</summary>

1. Clona con autenticación (`git clone https://github.com/The-Dubious-Disc/ai-workspace-setup`) o descarga el ZIP de la revisión `<REF>`, y abre el agente dentro de esa carpeta temporal.
2. Dile: `Lee INSTALL.md de esta carpeta (revisión <REF>) y configura el sistema para este agente.`
3. Cuando termine la verificación de lectura y escritura en otra carpeta, y ya existan `~/.ai-context/PROTOCOLO.md` y `~/.ai-context/templates/`, **cierra o borra la carpeta descargada**: tus proyectos vivirán en tu Google Drive o Notion, nunca aquí adentro. Los agentes con disco leen esa copia, no esta carpeta.

</details>

### Opción B — Agentes Web (`Gemini Web` y `ChatGPT Web`)
Los chats web suelen bloquear la lectura directa de URLs de GitHub. Para configurarlos **una sola vez** en 30 segundos:

- **En Gemini Web:** abre [adapters/gemini-gem.md](adapters/gemini-gem.md), copia las instrucciones y pégalas al crear tu Gem **`AI_Context`** conectado a Google Drive.
- **En ChatGPT Web:** abre [adapters/chatgpt-project.md](adapters/chatgpt-project.md), copia las instrucciones y pégalas en tu Project **`AI_Context`** conectado a Google Drive o Notion.
- *(Opcional)* Si quieres que te guíe paso a paso desde el chat, sube `INSTALL.md` directamente como archivo adjunto en una conversación nueva.

---

## Cómo se usa después según el agente

| Agente | Cómo guardar (nuevo o existente) | Cómo cargar / ver reportes | Cómo entrega al Hub |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `/guardar <proyecto>` | `/cargar <proyecto>` o `/cargar campañas` | Escribe directo en `AI_Context` (+ `_CONFIG.txt`, `CONTEXTO.txt` y `ULTIMA_SESION.txt` si `web_drive_compat: si`) |
| **Antigravity** | `guardar <proyecto>` | `cargar <proyecto>` o `cargar todos` | Escribe directo desde cualquier repo de código |
| **Grok Bot** | `guardar <proyecto>` (chat o Routine) | `cargar <proyecto>` | Snapshot append-only en `sesiones/` (+ `ULTIMA_SESION.txt` si `web_drive_compat: si`) y semáforo `BLOQUEADO.txt` / `Proyectos.Estado` |
| **Gemini Web** | `guardar <proyecto>` *(sin `/`)* | `cargar <proyecto>` *(sin `/`)* | Gem + *Exportar a Docs* o bloque `.md` (solo Hub Google Drive) |
| **ChatGPT Web** | `guardar <proyecto>` *(sin `/`)* | `cargar <proyecto>` *(sin `/`)* | Project + descarga `.md` / `.txt` en 1 clic (Drive) o bloques para Notion |
| **Codex** | `guardar <proyecto>` | `cargar <proyecto>`, `cargar todos` o `cargar campañas` | Escribe directo en `AI_Context` (skills en `~/.agents/skills/`; bloque en `~/.codex/AGENTS.md`) |
| **Cursor** | `guardar <proyecto>` | `cargar <proyecto>`, `cargar todos` o `cargar campañas` | Escribe directo en `AI_Context` (skills en `~/.agents/skills/`; User Rules) |
| **Gemini CLI** | `guardar <proyecto>` | `cargar <proyecto>`, `cargar todos` o `cargar campañas` | Escribe directo en `AI_Context` (skills en `~/.agents/skills/`; bloque en `~/.gemini/GEMINI.md`) |

---

## Dos flujos reales de punta a punta

### 1. Marketing: `Gemini Web` → `Grok Bot` → `Claude Code`
1. En tu Gem de **Gemini Web**, diseñas la campaña y escribes `guardar campana-q1`: exportas el brief a Google Docs (o bloque `.md`) y lo mueves a `AI_Context/campana-q1/specs/` con `estado: READY_FOR_EXECUTION`, `asignado_a: grokbot`, IDs operativos y guardrails *(si reabres una campaña cerrada en `DONE`/`PAUSADO`, pon `CONTEXTO.md` / `Proyectos.Estado` en `READY_FOR_EXECUTION` y verifica que no exista `BLOQUEADO.txt`)*.
2. **Grok Bot** corre su Routine diaria: hace `cargar campana-q1` verificando el semáforo (`BLOQUEADO.txt` / `CONTEXTO.md` en Drive o `Proyectos.Estado` en Notion), opera dentro de los límites y registra métricas en `sesiones/YYYY-MM-DD_HHMMSSZ_grokbot.md` (más `ULTIMA_SESION.txt` si `web_drive_compat: si`, y en Notion actualiza la fila del Kanban). Si supera un guardrail, crea `BLOQUEADO.txt` en Drive (o fija `Proyectos.Estado = NEEDS_APPROVAL` en Notion) y frena hasta que borres `BLOQUEADO.txt` o muevas la tarjeta del Kanban a `READY_FOR_EXECUTION`.
3. En **Claude Code**, corres `/cargar campañas` (o `/cargar campanas`) y obtienes el reporte consolidado leyendo `AI_Context/` (con fallback de subcarpetas si nació en Web y soporte `.gdoc` vía Drive MCP).

### 2. Producto / Código: `ChatGPT Web` → `Antigravity` → `ChatGPT Web`
1. En tu Project de **ChatGPT Web**, defines la arquitectura y escribes `guardar mi-plataforma`: descargas `spec-plataforma.md` (`estado: READY_FOR_BUILD`, `asignado_a: antigravity`) hacia `AI_Context/mi-plataforma/specs/` (o lo guardas en Notion).
2. Abres **Antigravity** dentro de tu repo de código (`~/dev/mi-plataforma`) y dices `cargar mi-plataforma`: reconstruye el contexto, implementa el spec y al decir `guardar mi-plataforma` marca el spec como `DONE` y actualiza `CONTEXTO.md` (+ `_CONFIG.txt`, `CONTEXTO.txt` y `ULTIMA_SESION.txt` si `web_drive_compat: si` para verlo al volver a ChatGPT Web).

---

## Qué incluye este repositorio

```text
ai-workspace-setup/
├── README.md                    # Esta guía rápida
├── INSTALL.md                   # Instalador guiado e idempotente para cada agente
├── PROTOCOLO.md                 # Contrato único (Drive/Notion 10 propiedades, UTC, semáforo y seguridad)
├── skills/
│   ├── guardar/
│   │   └── SKILL.md             # Crea o actualiza proyectos. Lee ~/.ai-context/PROTOCOLO.md y ~/.ai-context/templates/
│   └── cargar/
│       └── SKILL.md             # Carga proyectos y reportes. Lee ~/.ai-context/PROTOCOLO.md
├── adapters/
│   ├── gemini-gem.md            # Instrucciones de una sola vez para Gem de Gemini Web
│   ├── chatgpt-project.md       # Instrucciones de una sola vez para ChatGPT Project
│   └── grokbot-routines.md      # Patrón de Routine autónoma segura para Grok Bot
└── templates/                   # Fuente de las plantillas; el instalador las copia a ~/.ai-context/templates/
    ├── CONFIG.md                # Plantilla de AI_Context/_CONFIG.md
    ├── CONTEXTO.md              # Plantilla de resumen vivo (<100 líneas)
    ├── SPEC.md                  # Plantilla de spec técnico o brief con guardrails
    └── SESION.md                # Plantilla de snapshot inmutable en sesiones/
```

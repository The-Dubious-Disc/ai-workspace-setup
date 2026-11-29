# AI Context Setup (`guardar` / `cargar` Multi-Agente)

Sistema liviano para que todos tus agentes de IA (**Claude Code**, **Antigravity**, **Grok Bot**, **Gemini Web**, **ChatGPT Web**, **Codex**, **Cursor**, **Gemini CLI**) compartan el contexto vivo de tus proyectos sin copiar y pegar entre chats y **sin usar este repositorio como espacio de trabajo**.

---

## Cómo instalarlo (en 1 paso según tu agente)

### Opción A — Agentes Locales y Grok Bot (`Claude Code`, `Antigravity`, `Grok Bot`, `Codex`, `Cursor`)
Abre tu agente y pégale este mensaje:

> `Lee INSTALL.md de https://github.com/The-Dubious-Disc/ai-workspace-setup y configura mi sistema de contexto compartido para este agente.`

El agente detectará qué herramienta es, creará tu espacio `AI_Context` en **Google Drive**, **Notion** o carpeta local, guiará permisos/conectores e instalará las skills `guardar` y `cargar`.

<details>
<summary>¿Tu agente local no tiene acceso a internet? (Alternativa offline)</summary>

1. Descarga este repositorio como ZIP (o ejecuta `git clone https://github.com/The-Dubious-Disc/ai-workspace-setup`) y abre el agente dentro de esa carpeta temporal.
2. Dile: `Lee INSTALL.md y configura el sistema para este agente.`
3. Cuando termine la verificación en otra carpeta, **cierra o borra la carpeta descargada**: tus proyectos vivirán en tu Google Drive o Notion, nunca aquí adentro.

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
| **Claude Code** | `/guardar <proyecto>` | `/cargar <proyecto>` o `/cargar campañas` | Escribe directo en `AI_Context` (+ espejo `CONTEXTO.txt` si aplica) |
| **Antigravity** | `guardar <proyecto>` | `cargar <proyecto>` o `cargar todos` | Escribe directo desde cualquier repo de código |
| **Grok Bot** | `guardar <proyecto>` (chat o Routine) | `cargar <proyecto>` | Snapshot append-only en `sesiones/` con candado `NEEDS_APPROVAL` |
| **Gemini Web** | `guardar <proyecto>` *(sin `/`)* | `cargar <proyecto>` *(sin `/`)* | Gem + *Exportar a Documentos* (solo Hub Google Drive) |
| **ChatGPT Web** | `guardar <proyecto>` *(sin `/`)* | `cargar <proyecto>` *(sin `/`)* | Project + descarga `.md` en 1 clic (Drive) o bloques para Notion |

---

## Dos flujos reales de punta a punta

### 1. Marketing: `Gemini Web` → `Grok Bot` → `Claude Code`
1. En tu Gem de **Gemini Web**, diseñas la campaña y escribes `guardar campana-q1`: exportas el brief a Google Docs y lo mueves a `AI_Context/campana-q1/specs/` con `estado: READY_FOR_EXECUTION`, `asignado_a: grokbot`, IDs operativos y guardrails.
2. **Grok Bot** corre su Routine diaria: hace `cargar campana-q1` (verificando primero que no haya `NEEDS_APPROVAL` ni `PAUSADO` en la última sesión), opera dentro de los límites y registra métricas en `sesiones/YYYY-MM-DD_HHMMSSZ_grokbot.md`. Si supera un guardrail, frena en `NEEDS_APPROVAL` hasta que apruebes explícitamente.
3. En **Claude Code**, corres `/cargar campañas` (o `/cargar campanas`) y obtienes el reporte consolidado leyendo automáticamente `AI_Context/`, incluso si la campaña nació en Web antes de registrarse en `_CONFIG.md`.

### 2. Producto / Código: `ChatGPT Web` → `Antigravity` → `ChatGPT Web`
1. En tu Project de **ChatGPT Web**, defines la arquitectura y escribes `guardar mi-plataforma`: descargas el `spec-plataforma.md` (`estado: READY_FOR_BUILD`, `asignado_a: antigravity`) en 1 clic hacia `AI_Context/mi-plataforma/specs/` (o lo guardas en Notion).
2. Abres **Antigravity** dentro de tu repo de código (`~/dev/mi-plataforma`) y dices `cargar mi-plataforma`: reconstruye el contexto, implementa el spec y al decir `guardar mi-plataforma` marca el spec como `DONE` y actualiza `CONTEXTO.md` (+ `CONTEXTO.txt` para que ChatGPT Web lo vea sin problemas al volver en Fase 2).

---

## Qué incluye este repositorio

```text
ai-workspace-setup/
├── README.md                    # Esta guía rápida
├── INSTALL.md                   # Instalador guiado e idempotente para cada agente
├── PROTOCOLO.md                 # Contrato único (Drive/Notion, UTC, candado NEEDS_APPROVAL y seguridad)
├── skills/
│   ├── guardar/
│   │   └── SKILL.md             # Skill autocontenida para crear, inicializar o actualizar proyectos
│   └── cargar/
│       └── SKILL.md             # Skill autocontenida para cargar proyectos y consolidar reportes
├── adapters/
│   ├── gemini-gem.md            # Instrucciones de una sola vez para Gem de Gemini Web
│   ├── chatgpt-project.md       # Instrucciones de una sola vez para ChatGPT Project
│   └── grokbot-routines.md      # Patrón de Routine autónoma segura para Grok Bot
└── templates/
    ├── CONFIG.md                # Plantilla de AI_Context/_CONFIG.md
    ├── CONTEXTO.md              # Plantilla de resumen vivo (<100 líneas)
    ├── SPEC.md                  # Plantilla de spec técnico o brief con guardrails
    └── SESION.md                # Plantilla de snapshot inmutable en sesiones/
```

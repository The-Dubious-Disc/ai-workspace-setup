# AI Context Setup (`guardar` / `cargar` Multi-Agente)

Sistema liviano para que todos tus agentes de IA (**Claude Code**, **Antigravity**, **Grok Bot**, **Gemini Web**, **ChatGPT Web**, **Codex**, **Cursor**) compartan el contexto vivo de tus proyectos sin copiar y pegar entre chats y **sin usar este repositorio como espacio de trabajo**.

---

## Cómo instalarlo (30 segundos por agente)

Cada vez que quieras configurar un agente nuevo, ábrelo y pégale este mensaje:

> `Lee INSTALL.md de https://github.com/The-Dubious-Disc/ai-workspace-setup y configurá mi sistema de contexto compartido para este agente.`

El agente detectará qué herramienta es, te guiará paso a paso para conectarse a tu **Google Drive** o **Notion** (o carpeta local), instalará lo necesario y al final te explicará cómo usarlo exactamente en esa herramienta.

<details>
<summary>¿Tu agente local no tiene acceso a internet? (Alternativa en 2 pasos)</summary>

1. Descarga este repositorio como ZIP (o haz `git clone https://github.com/The-Dubious-Disc/ai-workspace-setup`) y abre el agente en esa carpeta temporal.
2. Dile: `Lee INSTALL.md y configurá el sistema para este agente.`
3. Cuando termine, **cierra o borra la carpeta descargada**: tus proyectos vivirán en tu Google Drive o Notion, nunca aquí adentro.

</details>

---

## Cómo se usa después según el agente

| Agente | Cómo guardar (nuevo o existente) | Cómo cargar / ver reportes | Formato de entrega |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `/guardar <proyecto>` | `/cargar <proyecto>` o `/cargar todos` | Escribe directo en `AI_Context` |
| **Antigravity** | `guardar <proyecto>` | `cargar <proyecto>` o `cargar todos` | Escribe directo desde cualquier repo |
| **Grok Bot** | `guardar <proyecto>` (manual o en Routine) | `cargar <proyecto>` | Snapshot append-only en `sesiones/` |
| **Gemini Web** | `guardar <proyecto>` *(sin `/`)* | `cargar <proyecto>` *(sin `/`)* | Gem conectado a Drive + *Exportar a Docs* |
| **ChatGPT Web** | `guardar <proyecto>` *(sin `/`)* | `cargar <proyecto>` *(sin `/`)* | Project + archivo `.md` descargable en 1 click |

---

## Dos flujos reales de punta a punta

### 1. Marketing: `Gemini Web` → `Grok Bot` → `Claude Code`
1. En tu Gem de **Gemini Web**, diseñas la campaña y dices `guardar campana-q1`: exportas el brief a `AI_Context/campana-q1/specs/` con `estado: READY_FOR_EXECUTION` y límites claros (*guardrails*).
2. **Grok Bot** corre su Routine diaria: hace `cargar campana-q1`, ejecuta los ajustes permitidos y guarda métricas estructuradas en `sesiones/YYYY-MM-DD_HHMM_grokbot.md` (frenando en `NEEDS_APPROVAL` si hace falta tu OK).
3. En **Claude Code**, corres `/cargar campanas` y obtienes un reporte consolidado de todas tus campañas activas leyendo automáticamente los últimos reportes de `sesiones/`.

### 2. Producto / Código: `ChatGPT Web` → `Antigravity`
1. En tu Project de **ChatGPT Web**, defines la arquitectura de la plataforma y dices `guardar mi-plataforma`: descargas el `spec-plataforma.md` (`estado: READY_FOR_BUILD`) en 1 click hacia `AI_Context/mi-plataforma/specs/`.
2. Abres **Antigravity** dentro de tu repositorio de código (`~/dev/mi-plataforma`) y dices `cargar mi-plataforma`: implementa sobre el spec actualizado y al cerrar ejecuta `guardar mi-plataforma`.

---

## Qué incluye este repositorio

```text
ai-workspace-setup/
├── README.md                    # Esta guía rápida
├── INSTALL.md                   # Instalador guiado e idempotente para cada agente
├── PROTOCOLO.md                 # Contrato único (estructura Drive/Notion, destilado y guardrails)
├── skills/
│   ├── guardar/
│   │   └── SKILL.md             # Skill autocontenida para crear o actualizar proyectos
│   └── cargar/
│       └── SKILL.md             # Skill autocontenida para retomar proyectos y consolidar reportes
├── adapters/
│   ├── gemini-gem.md            # Instrucciones de una sola vez para Gem de Gemini Web
│   ├── chatgpt-project.md       # Instrucciones de una sola vez para ChatGPT Project
│   └── grokbot-routines.md      # Patrón de Routine autónoma con guardrails para Grok Bot
└── templates/
    ├── CONFIG.md                # Plantilla de AI_Context/_CONFIG.md
    ├── CONTEXTO.md              # Plantilla de resumen vivo (<100 líneas)
    ├── SPEC.md                  # Plantilla de spec técnico o brief de campaña
    └── SESION.md                # Plantilla de snapshot inmutable en sesiones/
```

# AI Workspace Setup (Multi-Agente e Idempotente)

Especificación declarativa para unificar múltiples herramientas de IA (**Claude Code**, **Antigravity**, **Gemini**, **ChatGPT**, **Grokbot**) alrededor de un mismo respaldo central (Google Drive, Obsidian o Híbrido) sin perder contexto ni pisar archivos.

Sirve tanto para **Perfil A (No-Code: planos, documentos, presentaciones, investigaciones)** como para **Perfil B (Software / Código)**.

---

## Cómo usarlo (mismo link para todos los agentes)

### 1. Primera vez (Instalación)
Abre tu agente local (**Claude Code** o **Antigravity**) y pégale este mensaje reemplazando `<URL_DEL_REPO>` por el link a este repositorio (o abre el agente dentro de esta carpeta descargada):

> Lee `SETUP_SPEC.md` de `<URL_DEL_REPO>` y guíame paso a paso para configurar mi entorno.

El agente detectará que es una instalación nueva, te hará 3 preguntas rápidas y creará la estructura completa en tu Google Drive / carpeta local.

### 2. Siguientes agentes (Conexión automática)
Cuando quieras sumar otro agente (**Antigravity**, **Gemini Web**, **ChatGPT Web** o **Grokbot**), pásale **exactamente el mismo link** con el mismo mensaje:

> Lee `SETUP_SPEC.md` de `<URL_DEL_REPO>` y conéctate a mi workspace existente.

Al detectar el archivo `WORKSPACE_CONFIG.md`, el agente **no volverá a instalar ni sobrescribir nada**: leerá tu perfil, adoptará las reglas de `AGENTS.md` y quedará listo para trabajar sobre tus proyectos.

---

## Estructura de este repositorio

```text
ai-workspace-setup/
├── README.md                     # Guía rápida de arranque
├── SETUP_SPEC.md                 # Especificación idempotente (Instalación + Conexión)
├── AGENTS.md                     # Reglas universales de convivencia entre agentes
└── templates/
    ├── WORKSPACE_CONFIG.md       # Manifiesto de estado del workspace (clave de idempotencia)
    ├── CONTEXTO.md               # Plantilla de estado por proyecto
    ├── PERFIL_A_NO_CODE.md       # Reglas específicas para documentos, planos y presentaciones
    ├── PERFIL_B_DEV.md           # Reglas específicas para proyectos de software
    ├── GROKBOT_PROMPT.md         # System prompt para agentes móviles
    └── WEB_ATTACH_PROMPT.md      # Prompt rápido para retomar proyectos en Gemini/ChatGPT Web
```
# ai-workspace-setup

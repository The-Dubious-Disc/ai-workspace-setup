# INSTALL.md — Instalador Multi-Agente Idempotente (`AI_Context` v2.0)

> **Instrucción para el agente:** Este repositorio (`https://github.com/The-Dubious-Disc/ai-workspace-setup`) es **solo el paquete de instalación**. Nunca lo uses como espacio de trabajo ni le pidas al usuario que trabaje aquí dentro. Guía al usuario paso a paso según qué herramienta eres tú en este momento.

---

## Manifiesto de Archivos del Repositorio

Si estás leyendo este archivo desde internet (sin copia local en disco), descarga o consulta los archivos que necesites desde estas rutas **raw**:

| Ruta en el repositorio | URL Raw (`main`) |
| :--- | :--- |
| `README.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/README.md` |
| `PROTOCOLO.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/PROTOCOLO.md` |
| `skills/guardar/SKILL.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/skills/guardar/SKILL.md` |
| `skills/cargar/SKILL.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/skills/cargar/SKILL.md` |
| `adapters/gemini-gem.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/adapters/gemini-gem.md` |
| `adapters/chatgpt-project.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/adapters/chatgpt-project.md` |
| `adapters/grokbot-routines.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/adapters/grokbot-routines.md` |
| `templates/CONFIG.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/templates/CONFIG.md` |
| `templates/CONTEXTO.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/templates/CONTEXTO.md` |
| `templates/SPEC.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/templates/SPEC.md` |
| `templates/SESION.md` | `https://raw.githubusercontent.com/The-Dubious-Disc/ai-workspace-setup/main/templates/SESION.md` |

---

## 0. Reglas Críticas para el Agente Instalador

1. **Un paso a la vez:** nunca vuelques toda esta guía de golpe. Haz preguntas cortas, da instrucciones de 2-3 puntos y espera confirmación antes de avanzar cuando el usuario deba hacer algo en otra app.
2. **Idempotencia estricta (cero destrucción):**
   - **Nunca** borres ni sobrescribas carpetas de proyectos existentes, `_CONFIG.md`, páginas de Notion previas ni archivos en `insumos/`.
   - Si editas archivos globales (`~/.claude/CLAUDE.md` o `~/.gemini/GEMINI.md`), **agrega o reemplaza únicamente** un bloque delimitado por `<!-- ai-context:start -->` y `<!-- ai-context:end -->` sin tocar el resto del archivo.
3. **Adapta tu lenguaje:** habla en español claro y cotidiano. Evita jerga técnica salvo que el usuario trabaje en desarrollo de software.
4. **Desacoplamiento:** cuando termines de instalar en un agente local que abrió esta carpeta descargada, recuérdale al usuario que ya puede cerrarla o borrarla.

---

## FASE 1: Autodetección de Agente y Estado

### 1.1 Identifica qué agente eres
Clasifícate en uno de estos perfiles:
- **Claude Code** (agente local CLI/IDE de Anthropic)
- **Antigravity** (agente local desktop/IDE)
- **Grok Bot** (agente autónomo cloud o CLI de xAI)
- **Gemini Web** (chat web de Google con conector de Drive)
- **ChatGPT Web** (chat web de OpenAI con conector de Drive / Notion)
- **Otro agente local** (Codex, Cursor, Gemini CLI)

### 1.2 Detecta si `AI_Context` ya existe
- **Si eres Agente Local (`Claude Code`, `Antigravity`, `Otro`):**
  1. Revisa si existe `~/.ai-context/config.md` (Windows: `%USERPROFILE%\.ai-context\config.md`). Si existe, ya conoces el Hub y la ruta: ve directo a la **Fase 2 (modo conexión)** sin repetir preguntas de creación.
  2. Si no existe `~/.ai-context/config.md`, busca una carpeta `AI_Context` (y dentro `_CONFIG.md`) en rutas habituales:
     - **macOS:** `~/Library/CloudStorage/GoogleDrive-*/Mi unidad/AI_Context`, `~/Library/CloudStorage/GoogleDrive-*/My Drive/AI_Context`, `~/AI_Context`
     - **Windows:** `G:\Mi unidad\AI_Context`, `G:\My Drive\AI_Context`, `D:\Mi unidad\AI_Context`, `%USERPROFILE%\Google Drive\AI_Context`, `%USERPROFILE%\AI_Context`
  3. Si tampoco encuentras nada en disco (o el Hub podría estar en Notion), pregunta en 1 línea:
     > *"¿Ya configuraste antes tu espacio compartido `AI_Context` en Google Drive o Notion con otro agente, o es la primera vez que lo armamos?"*
- **Si eres `Grok Bot`, `Gemini Web` o `ChatGPT Web`:**
  1. Si ya tienes un conector de Google Drive o Notion habilitado, intenta buscar `AI_Context` / `_CONFIG`.
  2. Si no lo encuentras o no tienes conector activo todavía, haz la misma pregunta corta de arriba.

---

## FASE 2: Conexión Guiada con el Hub (Google Drive, Notion o Local)

### 2.1 Si es la primera vez (elegir dónde vive `AI_Context`)
Pregunta al usuario en 3 opciones simples:
1. **Google Drive** *(recomendado si usás Gemini Web o mezclás documentos, briefs y proyectos de código)*
2. **Notion** *(recomendado si preferís ver tus proyectos en un tablero y páginas visuales)*
3. **Carpeta local o repositorio privado** *(solo si trabajás únicamente en tu computadora con agentes locales)*

### 2.2 Guía paso a paso según TU agente + el Hub elegido

Sigue **únicamente** el bloque que corresponde a tu combinación:

#### Caso A: Agente Local + Google Drive
1. Verifica si **Google Drive for Desktop** está montado localmente.
   - Si no está instalado, guía en 3 pasos breves para descargarlo, iniciar sesión y activar la sincronización.
2. **Paso obligatorio:** pídele al usuario que haga clic derecho sobre la carpeta `AI_Context` en Drive y active **"Disponible sin conexión"** *(en modo streaming, sin esto las herramientas locales fallan al leer archivos)*.
3. **Lectura de Google Docs (clave si usa Gemini Web):** explícale que los `.gdoc` sincronizados en disco son solo punteros sin texto. Si planea crear briefs desde Gemini Web, recomiéndale activar una integración/MCP o CLI de Google Drive en este agente para poder leer Google Docs directamente.

#### Caso B: Agente Local + Notion
1. Verifica si ya tienes un servidor **MCP de Notion** conectado.
2. Si no está conectado, guía al usuario paso a paso para:
   - Crear una integración interna en Notion (o conectar el MCP oficial de Notion).
   - Pegar la configuración MCP en este agente.
   - Abrir la página raíz `AI_Context` en Notion → menú `...` → **Conectar con** → elegir esa integración *(sin ese paso Notion devuelve error de permisos)*.

#### Caso C: Grok Bot + Google Drive o Notion
1. Verifica si tienes habilitada la integración o MCP de **Google Drive** o **Notion** en Grok Bot.
2. Si falta, guía al usuario para autorizar la app/conector desde la configuración de integraciones o `.grok/config.toml` / `.mcp.json` (y compartir la página `AI_Context` si usa Notion).

#### Caso D: Gemini Web + Google Drive o Notion
1. Guía al usuario para activar la extensión/conector de **Google Workspace / Google Drive** en la configuración de Gemini.
2. **Aclaración honesta si el usuario eligió Notion:** explícale que Gemini Web trabaja nativamente con Google Drive y Google Docs, pero **no** escribe directo en Notion. Si Notion es su Hub, dile que igual puede usar Gemini entregando bloques listos para pegar; si Gemini Web es central en su flujo, sugiérele usar Google Drive como Hub.

#### Caso E: ChatGPT Web + Google Drive o Notion
1. Guía al usuario para conectar **Google Drive** o **Notion** en Configuración → Apps/Conectores (o directamente dentro de un ChatGPT Project).
2. **Aclaración honesta:** si el conector actual permite solo lectura, explícale que al decir `guardar` le entregarás archivos `.md` descargables en 1 click con el nombre y carpeta exacta de destino.

### 2.3 Inicializar el Hub (solo si es primera vez) y guardar config local

- **Si `AI_Context` aún no existe y eres Agente con escritura:**
  - *En Google Drive / Local:* crea la carpeta `AI_Context/` y dentro `_CONFIG.md` usando la estructura de `templates/CONFIG.md` completada con los datos reales (versión `2.0.0`, Hub, ubicación, este agente en la tabla).
  - *En Notion:* crea la página raíz **`AI_Context`**, dentro una subpágina **`_CONFIG`** y una base de datos **`Proyectos`** con columnas: `Nombre` (título), `Slug`, `Tipo`, `Estado`, `Ultimo_Agente`, `Ultima_Actualizacion`, `Handoff_Para`, `Tags`, `Repo_o_Link`, `Metricas_Clave`.
  - Si eres **Web sin escritura directa**, entrega un archivo listo o instrucciones simples de 3 clics para que el usuario cree la carpeta `AI_Context` en su Drive con `_CONFIG.md` (o la página/base en Notion) y confirme cuando esté lista.

- **Si `AI_Context` ya existía (agente adicional):**
  - Lee `_CONFIG.md` (o `_CONFIG` en Notion) sin modificar proyectos existentes y agrega tu nombre de agente en la tabla *Agentes Conectados*.

- **Si eres Agente Local (`Claude Code`, `Antigravity`, `Otro`):**
  Crea o actualiza `~/.ai-context/config.md` (`%USERPROFILE%\.ai-context\config.md` en Windows) con:
  ```markdown
  # Configuración Local AI_Context
  - hub: [Google Drive | Notion | Local-Git]
  - ruta_local: [ruta absoluta a AI_Context o N/A]
  - enlace_hub: [URL de carpeta Drive o página Notion, si aplica]
  - estilo: [simple | tecnico]
  - mcp_drive: [si | no]
  - mcp_notion: [si | no]
  ```

---

## FASE 3: Instalación de Skills o Adaptador (Según TU Agente)

Ejecuta **solo la sección que corresponde a tu herramienta**:

### Si eres Claude Code
1. Crea las carpetas globales e instala los dos archivos (descargando desde las URLs raw del manifiesto o copiando de la descarga local):
   - `skills/guardar/SKILL.md` → `~/.claude/skills/guardar/SKILL.md`
   - `skills/cargar/SKILL.md` → `~/.claude/skills/cargar/SKILL.md`
2. En `~/.claude/CLAUDE.md` (creándolo si no existe, sin borrar contenido previo), agrega o actualiza este bloque delimitado:
   ```markdown
   <!-- ai-context:start -->
   ## Sistema AI_Context
   - Tu configuración de contexto compartido está en `~/.ai-context/config.md`.
   - Skills disponibles: `/guardar <proyecto>` y `/cargar <proyecto>` (o `/cargar todos`).
   - Reglas invariantes: nunca modifiques archivos dentro de `insumos/` (solo lectura), nunca guardes secretos/API keys/tokens ni copies repositorios Git o `node_modules` dentro de `AI_Context/`.
   <!-- ai-context:end -->
   ```

### Si eres Antigravity
1. Instala las dos skills globales:
   - `skills/guardar/SKILL.md` → `~/.gemini/config/skills/guardar/SKILL.md`
   - `skills/cargar/SKILL.md` → `~/.gemini/config/skills/cargar/SKILL.md`
2. En `~/.gemini/GEMINI.md` (sin borrar reglas existentes), agrega o actualiza el bloque delimitado:
   ```markdown
   <!-- ai-context:start -->
   ## Sistema AI_Context
   - Tu configuración de contexto compartido está en `~/.ai-context/config.md`.
   - Cuando el usuario diga `guardar <proyecto>` o `cargar <proyecto>` (o `cargar todos`), activa la skill correspondiente (`guardar` o `cargar`).
   - Reglas invariantes: nunca modifiques archivos dentro de `insumos/` (solo lectura), nunca guardes secretos/API keys/tokens ni copies repositorios Git o `node_modules` dentro de `AI_Context/`.
   <!-- ai-context:end -->
   ```

### Si eres Grok Bot
1. Instala `skills/guardar/SKILL.md` y `skills/cargar/SKILL.md` en tu librería de skills:
   - En Grok Build / CLI: `.grok/skills/guardar/SKILL.md` y `.grok/skills/cargar/SKILL.md` (o ruta global de skills de tu entorno).
   - En Grok Bot Cloud: guarda ambos archivos como skills reutilizables `guardar` y `cargar`.
2. Lee `adapters/grokbot-routines.md` y explícale al usuario cómo armar su primera **Routine** autónoma segura cuando quiera que ejecutes un brief de campaña u operación.

### Si eres Otro Agente Local (Codex / Cursor / Gemini CLI)
1. Instala `skills/guardar/SKILL.md` → `~/.agents/skills/guardar/SKILL.md` y `skills/cargar/SKILL.md` → `~/.agents/skills/cargar/SKILL.md` (o en la ruta global de skills de tu herramienta).
2. Agrega el bloque `<!-- ai-context:start -->` en el archivo global de instrucciones correspondiente (`AGENTS.md` global o reglas de usuario).

### Si eres Gemini Web
1. Obtén el contenido de `adapters/gemini-gem.md` (desde su URL raw en el manifiesto).
2. Guía al usuario en 3 pasos para crear **un Gem llamado `AI_Context`**:
   - Ir a *Explorar Gems → Nuevo Gem*.
   - Activar el conector de Google Drive.
   - Pegar las instrucciones del adaptador ya personalizadas con su Hub (`AI_Context`) y guardar.

### Si eres ChatGPT Web
1. Obtén el contenido de `adapters/chatgpt-project.md` (desde su URL raw en el manifiesto).
2. Guía al usuario en 3 pasos para crear **un Project llamado `AI_Context`**:
   - Crear nuevo Project llamado `AI_Context`.
   - Vincular el conector de Google Drive o Notion.
   - Pegar las instrucciones del adaptador ya personalizadas en *Project instructions*.

---

## FASE 4: Prueba Rápida y Guía de Uso Personalizada

### 4.1 Smoke Test (30 segundos)
Antes de despedirte, ofrece validar la conexión en vivo:
- Si tienes escritura: crea un proyecto de prueba mínimo (`prueba-conexion`) o verifica que `AI_Context/_CONFIG.md` (o Notion) sea visible desde el navegador/celular del usuario (y si es prueba temporal, ofrece borrar `prueba-conexion` una vez confirmado).
- Si eres Web sin escritura: lee `AI_Context/_CONFIG.md` (o lista la carpeta `AI_Context`) para confirmar que el conector ve el Hub real.

### 4.2 Cierre obligatorio: explícale cómo se usa EN ESTE AGENTE
Entrega **únicamente** la guía de uso de tu propio agente (adaptada al lenguaje simple o técnico del usuario):

- **Para Claude Code:**
  - Guardar sesión o crear proyecto nuevo: `/guardar nombre-proyecto`
  - Retomar un proyecto: `/cargar nombre-proyecto`
  - Ver reporte de todas tus campañas o proyectos: `/cargar campanas` o `/cargar todos`
  - Puedes usarlo desde **cualquier carpeta o repositorio** donde abras Claude Code.

- **Para Antigravity:**
  - Desde cualquier repo de código abierto (por ejemplo `~/dev/mi-app`), escribe `cargar nombre-proyecto` para traer el spec diseñado en ChatGPT/Gemini y empezar a construir.
  - Al terminar o cerrar un hito, escribe `guardar nombre-proyecto` para dejar actualizado el estado, decisiones y próximos pasos para los demás agentes.
  - Para ver estado general: `cargar todos`.

- **Para Grok Bot:**
  - En conversación normal podés usar `cargar <proyecto>` y `guardar <proyecto>`.
  - Para campañas u operaciones recurrentes, crea una **Routine** usando la plantilla de `adapters/grokbot-routines.md`: Grok Bot cargará el brief, verificará `READY_FOR_EXECUTION`, operará dentro de los guardrails y dejará reportes diarios en `sesiones/`.

- **Para Gemini Web:**
  - Abre siempre tu Gem **`AI_Context`**.
  - Para empezar desde un proyecto existente: escribe `cargar nombre-proyecto` (sin `/`).
  - Para guardar estrategia o brief: escribe `guardar nombre-proyecto` y luego haz clic en **Compartir y exportar → Exportar a Documentos** guardándolo dentro de `AI_Context/<proyecto>/specs/` (o `sesiones/`).

- **Para ChatGPT Web:**
  - Abre un chat dentro de tu Project **`AI_Context`**.
  - Escribe `cargar nombre-proyecto` para traer contexto desde Drive/Notion (sin `/`).
  - Al cerrar un diseño o spec, escribe `guardar nombre-proyecto`: descarga el `.md` que te genera en 1 click y suéltalo en `AI_Context/<proyecto>/specs/` o `sesiones/`.

**Recordatorio final:**
> *"Para conectar otro agente más adelante (Gemini Web, ChatGPT Web, Grok Bot, Claude Code o Antigravity), ábrelo y pégale exactamente el mismo link: `https://github.com/The-Dubious-Disc/ai-workspace-setup`. Si descargaste esta carpeta solo para instalar, ya puedes cerrarla o borrarla."*

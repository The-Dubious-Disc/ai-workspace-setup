# Protocolo AI_Context (v2.0)

Contrato compartido para que múltiples agentes de IA (**Claude Code**, **Antigravity**, **Grok Bot**, **Gemini Web**, **ChatGPT Web**, **Codex**, **Cursor**) compartan el estado de tus proyectos mediante dos comandos universales: **`guardar`** y **`cargar`**.

> **Regla de origen:** El repositorio `ai-workspace-setup` solo sirve para instalar y configurar agentes. Ningún agente debe usarlo como espacio de trabajo ni mantenerlo abierto después de la instalación.

---

## 1. Almacenamiento Compartido (Hub `AI_Context`)

Todo el contexto vive en un único espacio elegido por el usuario (**Google Drive**, **Notion** o **Carpeta local / Git privado**).

### A. Estructura en Google Drive / Carpeta Local

```text
AI_Context/
├── _CONFIG.md                      # Configuración del Hub, agentes conectados e índice maestro
└── <slug-proyecto>/
    ├── CONTEXTO.md                 # Estado vivo (<100 líneas) + frontmatter YAML
    ├── specs/                      # Specs técnicos, briefs de campaña y entregables largos
    ├── sesiones/                   # Snapshots inmutables YYYY-MM-DD_HHMM_<agente>.md
    └── insumos/                    # Material original del usuario (SOLO LECTURA)
```

### B. Mapeo Equivalente en Notion

| Concepto en Archivos | Equivalente en Notion |
| :--- | :--- |
| Carpeta raíz `AI_Context/` | Página raíz **`AI_Context`** compartida con las integraciones |
| `_CONFIG.md` | Subpágina **`_CONFIG`** + Base de datos **`Proyectos`** |
| Carpeta `<slug-proyecto>/` | Fila/Página en la base de datos **`Proyectos`** |
| Frontmatter de `CONTEXTO.md` | Propiedades de la base: `Nombre`, `Slug`, `Tipo`, `Estado`, `Ultimo_Agente`, `Ultima_Actualizacion`, `Handoff_Para`, `Tags`, `Repo_o_Link`, `Metricas_Clave` |
| Cuerpo de `CONTEXTO.md` | Cuerpo principal de la página del proyecto (<100 líneas) |
| Carpeta `specs/` | Subpágina o base hija **`Specs y Briefs`** con propiedad/cabecera `Estado` |
| Carpeta `sesiones/` | Subpágina o base hija **`Sesiones`** (entradas nuevas con fecha y agente, sin editar anteriores) |
| Carpeta `insumos/` | Subpágina **`Insumos`** (SOLO LECTURA; links a PDFs, archivos o Drive) |

---

## 2. Convenciones de Nombres

- **Slug de proyecto:** minúsculas, sin tildes, sin espacios ni caracteres especiales, usando guiones medios.
  - Correcto: `campana-verano-2026`, `plataforma-reservas`, `onboarding-b2b`
  - Incorrecto: `Campaña Verano 2026/`, `Plataforma_Final (2)`
- **Snapshots de sesión:** `YYYY-MM-DD_HHMM_<agente>.md` (en hora local o UTC consistente, agente en minúsculas sin espacios: `claude-code`, `antigravity`, `grokbot`, `gemini-web`, `chatgpt-web`).
  - Ejemplo: `2026-11-29_1430_grokbot.md`
- **Specs y briefs:** `<tema-en-slug>.md` (o Google Doc con título claro dentro de `specs/`).
  - Ejemplo: `brief-campana-q1.md`, `spec-autenticacion.md`

---

## 3. Reglas de Destilado ("Bajar a Tierra")

`guardar` **nunca vuelca la transcripción cruda del chat**. Destila el estado útil en tres niveles:

1. **Snapshot en `sesiones/` (inmutable):** qué se hizo hoy, métricas obtenidas, decisiones nuevas, recursos modificados, alertas y próximo paso.
2. **Resumen vivo en `CONTEXTO.md` (máximo 100 líneas):**
   - Frontmatter YAML actualizado (`estado`, `ultima_actualizacion`, `ultimo_agente`, `handoff_para`, `metricas_clave`).
   - Solo las decisiones vigentes (no borrar decisiones anteriores sin avisar; si una cambia, registrarla con fecha y motivo).
   - Máximo **3 a 5 próximos pasos** concretos y accionables.
   - Máximo las **5 sesiones más recientes** en la tabla/lista de registro; el historial completo vive en `sesiones/`.
3. **Artefactos extensos en `specs/`:** si la sesión produjo un spec técnico, arquitectura, plan de campaña o copies detallados, van a un archivo propio dentro de `specs/` y desde `CONTEXTO.md` solo se los enlaza.

---

## 4. Contrato de Handoff y Guardrails (`specs/`)

Para pasar trabajo entre un agente de diseño (`Gemini Web`, `ChatGPT Web`) y uno de ejecución (`Grok Bot`, `Antigravity`, `Claude Code`), cada documento en `specs/` declara su **`estado`** y sus **`guardrails`**:

| Estado | Significado | Quién actúa |
| :--- | :--- | :--- |
| `DRAFT` | Borrador en diseño o revisión | Creador + usuario |
| `READY_FOR_EXECUTION` | Brief aprobado para ejecución operativa o rutina autónoma | Grok Bot / agente operativo |
| `READY_FOR_BUILD` | Spec técnico aprobado para implementar en código | Antigravity / Claude Code / Codex |
| `NEEDS_APPROVAL` | Pausado esperando confirmación humana (se alcanzó un límite o cambio crítico) | Usuario |
| `DONE` | Implementado o campaña finalizada | Solo lectura / referencia |

### Guardrails obligatorios para ejecución autónoma
Todo brief pensado para **Grok Bot** u otro agente autónomo debe incluir explícitamente:
- **Permitido sin preguntar:** acciones seguras dentro de presupuesto/alcance (ej. pausar anuncios bajo umbral, rotar variantes aprobadas, responder comentarios estándar).
- **Requiere aprobación humana:** acciones irreversibles, aumento de gasto, cambios de oferta/precios, envíos masivos no aprobados o deploy a producción. Si ocurre, el agente debe frenar, marcar `NEEDS_APPROVAL` y registrar el motivo en `sesiones/`.

---

## 5. Concurrencia y Lectura Progresiva (`cargar`)

- **`sesiones/` es append-only e inmutable:** ningún agente edita o borra una sesión pasada de otro agente. Así dos agentes pueden trabajar el mismo día sin pisarse.
- **Prioridad para agentes autónomos/web:** si un agente autónomo corre en paralelo (o un agente web entrega un archivo descargable), puede dejar únicamente su snapshot en `sesiones/` y no tocar `CONTEXTO.md`.
- **Reconciliación automática al ejecutar `cargar`:**
  1. Lee `CONTEXTO.md`.
  2. Busca archivos en `sesiones/` más recientes que `ultima_actualizacion` de `CONTEXTO.md`.
  3. Incorpora esos avances/métricas en el resumen al usuario y ofrece consolidar `CONTEXTO.md` si el agente actual tiene escritura local/MCP.
  4. Lee nombres de `specs/` y carga completos únicamente los activos o relevantes.
  5. En `insumos/`, lista nombres y lee archivos puntuales solo si la tarea lo pide.
- **Google Docs (`.gdoc`) en Drive local:** los archivos `.gdoc` sincronizados en disco son punteros JSON sin texto. Los agentes locales deben leerlos mediante **MCP o CLI de Google Drive**, nunca interpretando el `.gdoc` crudo del disco.

---

## 6. Seguridad, Insumos y Código Fuente

1. **`insumos/` es SOLO LECTURA:** ningún agente puede editar, renombrar ni borrar archivos originales del usuario (planos, contratos, PDFs, presupuestos, bases).
2. **Cero secretos en `AI_Context/`:** nunca guardar contraseñas, API keys, tokens, archivos `.env` ni credenciales. Tampoco subir datos bancarios, DNI o contratos confidenciales sin advertir antes si el Hub sincroniza con conectores web en la nube.
3. **Separación código vs. contexto:** el código fuente vive en su propio repositorio Git (`~/dev/...`), **nunca** dentro de `AI_Context/` (ni `node_modules`, `.git`, ni builds). En `CONTEXTO.md` solo se anota la ruta local o URL del repositorio y la rama activa.

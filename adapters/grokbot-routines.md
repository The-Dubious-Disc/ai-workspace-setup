# Adaptador para Grok Bot (Skills + Routines Autónomas)

**Grok Bot** soporta el estándar `SKILL.md` directamente. Eso significa que usa **las mismas skills** (`skills/cargar/SKILL.md` y `skills/guardar/SKILL.md`) que Claude Code y Antigravity, más este patrón de **Routine** para operar de forma autónoma y segura sobre campañas u operaciones recurrentes.

---

## 1. Qué instalar en Grok Bot (1 sola vez)

1. **Conecta tu Hub:** habilita la integración o servidor MCP de **Google Drive** o **Notion** en Grok Bot para que pueda leer y escribir en `AI_Context`.
2. **Carga las 2 skills del repositorio:**
   - Copia o registra `skills/cargar/SKILL.md`
   - Copia o registra `skills/guardar/SKILL.md`
   *(Si usas Grok Build / CLI local, colócalas en `.grok/skills/cargar/SKILL.md` y `.grok/skills/guardar/SKILL.md`; si usas Grok Bot en la nube, guárdalas en tu librería de Skills reutilizables).*
3. **Crea una Routine** usando la plantilla de abajo para cualquier proyecto que quieras que Grok Bot opere y reporte automáticamente.

---

## 2. Plantilla de Routine Autónoma

Usa este prompt al crear una **Routine** programada (ej. diaria o cada X horas) o disparada por evento en Grok Bot:

````text
Objetivo: Ejecutar y reportar de forma autónoma la operación asignada para el proyecto "<slug-proyecto>" dentro de mi Hub AI_Context.

FLUJO OBLIGATORIO DE EJECUCIÓN:

1. CARGAR CONTEXTO Y VALIDAR PERMISO:
   - Usa la skill "cargar" sobre "<slug-proyecto>".
   - Verifica en specs/ que exista un brief o spec con estado: "READY_FOR_EXECUTION" asignado a "grokbot".
   - Si el brief está en "DRAFT", "NEEDS_APPROVAL", "PAUSADO" o "DONE", NO ejecutes cambios operativos; deja un reporte breve en sesiones/ explicando el estado y termina.

2. EXTRAER Y RESPETAR GUARDRAILS:
   - Lee la sección "Guardrails y Límites de Autonomía" del brief activo.
   - Ejecuta ÚNICAMENTE acciones incluidas en "Permitido sin preguntar".
   - Si detectas una situación que exige una acción de "Requiere aprobación humana" (ej. aumentar presupuesto, cambiar oferta, caída crítica de métricas fuera de rango o gasto inusual):
     * DETÉN esa acción de riesgo.
     * Cambia el estado resultante a "NEEDS_APPROVAL".
     * Documenta exactamente qué decisión humana necesitas y los números observados.

3. REGISTRAR RESULTADOS SIN PISAR OTROS AGENTES:
   - Usa la skill "guardar" en modo autónomo sobre "<slug-proyecto>".
   - Crea SIEMPRE un archivo nuevo append-only en sesiones/YYYY-MM-DD_HHMM_grokbot.md (en Notion: nueva entrada en Sesiones).
   - Completa el frontmatter YAML con datos reales:
     * agente: "grokbot"
     * modo: "autonomo"
     * estado_resultante: "EN_CURSO" | "NEEDS_APPROVAL" | "DONE"
     * handoff_para: "usuario" (si requiere aprobación) o "ninguno"
     * metricas: { ... } (pares clave-valor consistentes, ej. inversion_hoy, impresiones, clics, leads, cpa, roas)
     * alertas: [...]
   - Nunca modifiques ni borres archivos de insumos/ ni sesiones anteriores de otros agentes.
````

---

## 3. Cómo encaja en el flujo multi-agente (Ejemplo Marketing)

1. **Gemini Web** redacta la estrategia y creatividades en `AI_Context/campana-q1/specs/brief-campana-q1.md` (o Google Doc) con `estado: READY_FOR_EXECUTION`, `asignado_a: grokbot` y guardrails claros.
2. **Grok Bot** corre su Routine diaria: hace `cargar campana-q1`, ajusta anuncios dentro de los guardrails y deja `sesiones/2026-11-29_0900_grokbot.md` (y `2026-11-30_0900_grokbot.md`, etc.) con sus métricas en YAML.
3. **Claude Code** (cuando vos querés ver el panorama completo) corre `/cargar campanas`: lee el último snapshot en `sesiones/` de cada campaña y arma el reporte consolidado cross-campaña sin que hayas copiado un solo dato.

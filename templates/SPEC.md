---
titulo: "[Nombre del Spec o Brief]"
proyecto: "[slug-proyecto]"
tipo: "[campana-marketing | spec-tecnico | propuesta | arquitectura | otro]"
estado: "[DRAFT | READY_FOR_EXECUTION | READY_FOR_BUILD | EN_CURSO | NEEDS_APPROVAL | PAUSADO | DONE]"
autor: "[claude-code | antigravity | grokbot | gemini-web | chatgpt-web | codex | cursor | gemini-cli | usuario]"
fecha: "[YYYY-MM-DDTHH:MM:SSZ]"
asignado_a: "[ninguno | claude-code | antigravity | grokbot | gemini-web | chatgpt-web | codex | cursor | gemini-cli | usuario]"
actualizado: "[YYYY-MM-DDTHH:MM:SSZ]"
---

# [Título del Spec o Brief]

## 1. Objetivo y Alcance
- **Meta:** [Resultado esperado y fecha o criterio objetivo.]
- **Contexto / Audiencia / Usuarios:** [A quién apunta o sobre qué sistema opera.]
- **Fuera de alcance:** [Qué NO hay que tocar o hacer.]

## 2. Especificación / Estrategia / Entregables
[Detalle estructurado: arquitectura, endpoints, modelo de datos, o mensajes clave, canales, presupuesto y creatividades.]

## 3. Recursos Operativos (IDs no sensibles — opcional)
> Solo identificadores públicos o de plataforma (ej. `campaign_id`, `ad_account_id`, `url_panel`, `repo_url`). Nunca incluir contraseñas, tokens ni API keys.

- **Identificadores:** [N/A o listado de IDs]

## 4. Guardrails y Límites de Autonomía
> Obligatorio si `asignado_a` es `grokbot` u otro agente autónomo, o si aplica cambios productivos.

- **Permitido sin preguntar:**
  - [Ej: Ajustar pujas +/-15%, rotar creatividades ya aprobadas, correr tests y crear commits en rama feature.]
- **Requiere aprobación humana (`NEEDS_APPROVAL`):**
  - [Ej: Superar presupuesto diario de $X, cambiar precios/ofertas, borrar datos, desplegar a producción.]
- **Frecuencia de reporte (si aplica):** [Ej: Diario a las 12:00 UTC o al finalizar ejecución → `sesiones/`.]

## 5. Criterios de Aceptación (Definición de Hecho)
- [ ] [Criterio verificable 1]
- [ ] [Criterio verificable 2]

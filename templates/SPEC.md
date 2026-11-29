---
titulo: "[Nombre del Spec o Brief]"
proyecto: "[slug-proyecto]"
tipo: "[campana-marketing | spec-tecnico | propuesta | arquitectura]"
estado: "[DRAFT | READY_FOR_EXECUTION | READY_FOR_BUILD | NEEDS_APPROVAL | DONE]"
autor: "[gemini-web | chatgpt-web | claude-code | antigravity | usuario]"
fecha: "[YYYY-MM-DD]"
asignado_a: "[grokbot | antigravity | claude-code | usuario]"
actualizado: "[YYYY-MM-DD HH:MM]"
---

# [Título del Spec o Brief]

## 1. Objetivo y Alcance
- **Meta:** [Resultado esperado y fecha o criterio objetivo.]
- **Contexto / Audiencia / Usuarios:** [A quién apunta o sobre qué sistema opera.]
- **Fuera de alcance:** [Qué NO hay que tocar o hacer.]

## 2. Especificación / Estrategia / Entregables
[Detalle estructurado: arquitectura, endpoints, modelo de datos, o mensajes clave, canales, presupuesto y creatividades.]

## 3. Guardrails y Límites de Autonomía
> Obligatorio si `asignado_a` es un agente autónomo (ej. Grok Bot) o si implementa cambios productivos.

- **Permitido sin preguntar:**
  - [Ej: Ajustar pujas +/-15%, rotar creatividades ya aprobadas, correr tests y crear commits en rama feature.]
- **Requiere aprobación humana (`NEEDS_APPROVAL`):**
  - [Ej: Superar presupuesto diario de $X, cambiar precios/ofertas, borrar datos, desplegar a producción.]
- **Frecuencia de reporte (si aplica):** [Ej: Diario a las 09:00 o al terminar ejecución → `sesiones/`.]

## 4. Criterios de Aceptación (Definición de Hecho)
- [ ] [Criterio verificable 1]
- [ ] [Criterio verificable 2]

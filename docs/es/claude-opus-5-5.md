---
title: "Claude Opus 5.5"
subtitle: "Modelo de la familia Claude 5.5 de Anthropic, publicado el 22 de septiembre de 2026, con una ventana de contexto de 1 000 000 de tokens, una salida máxima de 128 000 tokens y el ID de modelo de API claude-opus-5-5"
canonical_url: https://mimirwiki.com/es/wiki/claude-opus-5-5
language: es
page_class: entity
revision_sha256: a0fe7ca5081dac5e8c0d195780634cf5549e70241aef2e0eb38b6f82ce914ef0
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/es/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/es/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/es/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> Claude Opus 5.5 (ID de API: claude-opus-5-5) es un modelo de la familia Claude 5.5 publicado por Anthropic el 22 de septiembre de 2026. Admite entradas de texto e imagen, salidas de texto, una ventana de contexto de 1 000 000 de tokens y hasta 128 000 tokens de salida. En noviembre de 2026, un estudio preliminar de programación sobre tareas de depuración de nanoGPT observó un 19 % más de turnos del modelo con un enfoque de tarea modificado, lo que es distinto de los límites de tasa de la API.

Claude Opus 5.5 (ID de modelo de la API de Claude: claude-opus-5-5) es un modelo de lenguaje de vanguardia de la familia Claude 5.5 de Anthropic, publicado oficialmente el 22 de septiembre de 2026. Según la documentación oficial de modelos de Anthropic, Claude Opus 5.5 acepta entradas de texto e imagen, genera salidas de texto, admite una ventana de contexto de 1 000 000 de tokens y permite hasta 128 000 tokens de salida por respuesta. A finales de noviembre de 2026, el modelo volvió a suscitar debate técnico tras un experimento preliminar de programación del investigador Xinya Du sobre tareas de depuración de nanoGPT (en el que las 81 ejecuciones alcanzaron correcciones correctas, mientras que los turnos del modelo aumentaron un 19 % con un enfoque de tarea modificado), junto con debates separados entre desarrolladores que comparan los límites de uso de las suscripciones personales.

**También conocido como:** claude-opus-5-5, Anthropic Claude Opus 5.5, 클로드 오퍼스 5.5

## Datos clave

- **Fecha de lanzamiento e ID de modelo de API:** Lanzado el 22 de septiembre de 2026; ID de modelo de API: claude-opus-5-5 (al 2026-09-22) [1]
- **Modalidades admitidas:** Entradas de texto e imagen; salidas de texto (al 2026-11-29) [2]
- **Ventana de contexto y límite de salida:** Ventana de contexto de 1 000 000 de tokens; hasta 128 000 tokens de salida máxima (al 2026-11-29) [2]
- **Estudio preliminar de programación de noviembre de 2026:** 81 de 81 ejecuciones de depuración de nanoGPT alcanzaron correcciones correctas; los turnos del modelo aumentaron un 19 % según el enfoque de la tarea (al 2026-11-29) [6]

## Datos básicos

- **Desarrollador:** Anthropic [1]
- **Familia de modelos:** Claude 5.5 [1]
- **Fecha de lanzamiento:** 22 de septiembre de 2026 [1]
- **ID de modelo de la API de Claude:** claude-opus-5-5 [2]
- **Entrada / Salida:** Entradas de texto e imagen / salida de texto [2]
- **Contexto / Salida máxima:** 1 000 000 de tokens / 128 000 tokens [2]

## Entradas, salidas y especificaciones de la API admitidas

Presentado por Anthropic el 22 de septiembre de 2026, Claude Opus 5.5 está disponible en la Plataforma para desarrolladores de Claude con el identificador de modelo `claude-opus-5-5`.[1][2] La documentación oficial del modelo especifica compatibilidad con entradas de texto e imagen y salidas de texto, una ventana de contexto de 1 000 000 de tokens y una longitud máxima de salida de 128 000 tokens.[2][3] La documentación de ingeniería de Anthropic también describe controles para dirigir el razonamiento extendido y gestionar el coste de los tokens, junto con límites de tasa de la API a nivel de espacio de trabajo medidos en solicitudes y tokens por minuto.[4][5]

## Cómo interpretar los turnos del modelo en experimentos de programación frente a los límites de uso

En noviembre de 2026, dos debates distintos sobre Claude Opus 5.5 circularon por las comunidades de ingeniería de IA: un estudio preliminar de programación del investigador Xinya Du que examina cómo la redacción del enunciado de la tarea afecta al comportamiento de Claude Code, y publicaciones anecdóticas de la comunidad sobre el consumo de suscripciones personales.[5][6] Para leer estos informes con precisión hay que separar tres métricas distintas.[4][5][6]

| Métrica | Qué mide | Alcance observado a noviembre de 2026 |
| --- | --- | --- |
| Turnos experimentales del modelo | Número de pasos agénticos de razonamiento o llamadas a herramientas necesarios para completar una tarea de referencia | En el estudio preliminar de noviembre de 2026 de Xinya Du sobre depuración de nanoGPT, 81 de 81 ejecuciones lograron correcciones correctas, mientras que los turnos del modelo aumentaron un 19 % con determinadas condiciones de enfoque de la tarea[6] |
| Límites de tasa y coste de tokens de la API | Solicitudes y tokens por minuto, y tokens de entrada, salida y razonamiento facturados en la API de Claude | Regulados por los niveles de API documentados por Anthropic y por sus controles para dirigir el razonamiento[4][5] |
| Uso de suscripción de consumo | Límites de sesión anecdóticos informados por usuarios individuales en planes de consumo | Experiencias de usuarios individuales; no son intercambiables con métricas controladas de la API o de referencia[5] |

## Alcance del estudio preliminar de tareas de nanoGPT de noviembre de 2026

En el estudio preliminar de noviembre de 2026 *¿Cambia el enfoque de la tarea el funcionamiento de Claude Code?*, Xinya Du probó Claude Opus 5.5 en 81 ejecuciones de depuración de nanoGPT.[6] Las 81 ejecuciones produjeron correcciones de errores correctas, pero al modificar la redacción del enunciado de la tarea aumentó un 19 % el número de turnos del modelo necesarios.[6] Como la medición se realizó con un único modelo, una sola familia de código base (nanoGPT) y un protocolo específico de redacción del enunciado, la diferencia del 19 % en turnos se aplica estrictamente a esas condiciones experimentales y no se generaliza a todas las cargas de trabajo de programación.[6]

## Replicación no verificada e impacto en la facturación a noviembre de 2026

A fecha del 29 de noviembre de 2026, siguen sin verificarse la replicación independiente del aumento del 19 % en turnos con otros modelos o en repositorios de horizonte largo, las diferencias reales de facturación de la API según el enfoque de la tarea, y los planes o ajustes de sesión que subyacen a las publicaciones anecdóticas de la comunidad sobre suscripciones.[5][6]

## Preguntas frecuentes

### ¿Qué entradas, salidas y límites admite Claude Opus 5.5?

Lanzado el 22 de septiembre de 2026 con el ID de API claude-opus-5-5, Claude Opus 5.5 admite entradas de texto e imagen, salidas de texto, una ventana de contexto de 1 000 000 de tokens y hasta 128 000 tokens de salida. [1][2][3]

### ¿Qué encontró el experimento de programación de noviembre de 2026 sobre Claude Opus 5.5?

En el estudio preliminar de Xinya Du sobre tareas de depuración de nanoGPT, las 81 ejecuciones alcanzaron correcciones correctas, mientras que el número de turnos del modelo aumentó un 19 % según la redacción del enunciado de la tarea. El hallazgo se aplica estrictamente a ese modelo, esa tarea y ese montaje experimental. [6]

### ¿Los turnos del modelo en un experimento equivalen a los límites de tasa de la API o a los topes de suscripción?

No. Los turnos experimentales cuentan los pasos del agente en una prueba concreta, mientras que los límites de tasa de la API regulan las solicitudes y los tokens por minuto en la Plataforma de Claude, y las publicaciones sobre suscripciones reflejan experiencias de cuentas individuales. [4][5][6]

### ¿Cómo pueden los desarrolladores gestionar el uso de tokens de razonamiento en la API de Claude?

Anthropic ofrece documentación sobre cómo dirigir el razonamiento extendido y sobre controles de coste, junto con sus directrices publicadas sobre límites de tasa de la API. [4][5]

## Frases citables

- Anthropic lanzó Claude Opus 5.5 (ID de modelo de API: claude-opus-5-5) el 22 de septiembre de 2026 como parte de la familia de modelos Claude 5.5. [1][2]
- La documentación oficial de la Plataforma de Claude indica para Claude Opus 5.5 entradas de texto e imagen, salidas de texto, una ventana de contexto de 1 000 000 de tokens y un límite de salida máxima de 128 000 tokens. [2][3]
- En el estudio preliminar de noviembre de 2026 de Xinya Du sobre tareas de depuración de nanoGPT, 81 de 81 ejecuciones alcanzaron correcciones correctas, mientras que los turnos del modelo aumentaron un 19 % según la redacción del enunciado de la tarea. [6]
- A fecha del 29 de noviembre de 2026, siguen sin verificarse la replicación independiente entre modelos, las diferencias reales de facturación y las condiciones de los planes individuales que hay detrás de las anécdotas de uso de la comunidad. [5][6]

## Cronología

- 2026-09-22: Anthropic presenta oficialmente Claude Opus 5.5 (claude-opus-5-5) con una ventana de contexto de 1 000 000 de tokens y una salida máxima de 128 000 tokens. [1][2]
- 2026-11: El investigador Xinya Du publica un estudio preliminar sobre los efectos del enfoque de la tarea en Claude Code, usando Claude Opus 5.5 en tareas de depuración de nanoGPT. [6]

## Fuentes

1. Introducing Claude Opus 5.5. Anthropic. publicado 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (consultado 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (consultado 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (consultado 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (consultado 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (consultado 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. publicado 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (consultado 2026-11-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Claude Opus 5.5." Versión a0fe7ca5, 2026-11-29. https://mimirwiki.com/es/wiki/claude-opus-5-5

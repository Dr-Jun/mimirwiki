---
title: "Step 5"
subtitle: "Modelo de lenguaje multimodal de StepFun para razonamiento y tareas de agentes, con una ventana de contexto de un millón de tokens"
canonical_url: https://mimirwiki.com/es/wiki/step-5
language: es
page_class: entity
revision_sha256: 3cb959cfcd6ffba6a34748a6382492edeca2342196f1958d7d4d35c9463d5163
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/step-5.md
  txt: https://mimirwiki.com/es/wiki/step-5.txt
  json: https://mimirwiki.com/es/wiki/step-5.json
  jsonld: https://mimirwiki.com/es/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5 es el modelo insignia de razonamiento multimodal de StepFun para programación, flujos de trabajo con agentes y análisis de contextos largos. Disponible en la API como `step-5`, admite un millón de tokens de contexto, hasta 64 000 de salida y entradas de texto, imagen y vídeo. Por millón de tokens, cuesta 1,00 USD de entrada (0,10 USD con acierto de caché) y 2,70 USD de salida. En Artificial Analysis, alcanzó 40 puntos en el índice de inteligencia y 112 tokens/s, frente a 29 puntos y 78 tokens/s de Step 5 Preview.

Step 5 es el modelo de lenguaje multimodal insignia de la empresa china de inteligencia artificial StepFun. Está diseñado para tareas de razonamiento y de agentes en ámbitos como la ingeniería de software, el trabajo del conocimiento, el diseño web, el razonamiento científico y los flujos de trabajo con herramientas. Está disponible en la API de StepFun con el identificador `step-5`, admite una ventana de contexto de un millón de tokens, hasta 64 000 tokens de salida y entradas de texto, imagen y vídeo. Las tarifas oficiales son de 1,00 USD por millón de tokens de entrada sin acierto de caché, 0,10 USD por millón de tokens de entrada con acierto de caché y 2,70 USD por millón de tokens de salida. Tras el lanzamiento de Step 5 Preview en septiembre de 2026, la versión general de Step 5 obtuvo mejores puntuaciones y mayor velocidad en las evaluaciones independientes de Artificial Analysis al 3 de diciembre de 2026.

**También conocido como:** step-5, StepFun Step 5, Step 5 Preview

## Datos clave

- **Desarrollador:** StepFun [2]
- **Contexto y salida:** 1 millón de tokens de contexto y hasta 64 000 de salida (al 2026-12-03) [2]
- **Tarifas de la API por millón de tokens:** 1,00 USD de entrada (0,10 USD con acierto de caché) y 2,70 USD de salida (al 2026-12-03) [3]
- **Artificial Analysis:** 40 puntos (frente a 29 de Step 5 Preview) (al 2026-12-03) [5]

## Datos básicos

- **Desarrollador:** StepFun [2]
- **Identificador del modelo:** step-5 [2]
- **Modalidades de entrada:** Texto, imagen y vídeo [2]
- **Modalidad de salida:** Texto [2]
- **Ventana de contexto:** 1 millón de tokens (al 2026-12-03) [2]
- **Máximo de tokens de salida:** 64 000 tokens (al 2026-12-03) [2]
- **Tarifas de entrada y salida de la API:** 1,00 USD de entrada y 2,70 USD de salida por millón de tokens (al 2026-12-03) [3]
- **Arquitectura de Step 5 Preview:** 92 bloques, SWA con compuertas y GQA dispersa [7]

## Especificaciones técnicas de Step 5 y límites de las entradas multimodales

Step 5 (`step-5`) es el modelo insignia de StepFun para tareas de agentes, ingeniería de software, diseño web, escenas 3D, prototipos interactivos, razonamiento científico, ciberseguridad e investigación en inteligencia artificial.[1][2] Según la documentación para desarrolladores de StepFun, Step 5 ofrece una ventana de contexto de un millón de tokens, genera hasta 64 000 tokens de salida y admite entradas de texto, imagen y vídeo, con salida en texto.[2]

Step 5 admite hasta 60 imágenes por solicitud mediante URL o Base64, en formatos JPG/JPEG, PNG, WebP o GIF estático, con niveles de detalle configurables `low` y `high`.[2] Para las entradas de vídeo, la API admite archivos MP4, QuickTime o Matroska mediante URL, Base64 o referencias `stepfile://` de la API de archivos. Por URL se admite un solo archivo MP4 de menos de 128 MB y se recomienda una duración máxima de cinco minutos.[2] StepFun también ofrece orientaciones específicas sobre el razonamiento con Step 5 en la guía práctica de su plataforma.[4]

## Arquitectura documentada en Step 5 Preview

En su artículo técnico sobre Step 5 Preview, el equipo de StepFun detalló las decisiones de arquitectura orientadas a gestionar trayectorias largas de agentes con uso intensivo de herramientas.[7] Step 5 Preview utilizaba una arquitectura estrecha y profunda de 92 bloques de transformador que intercalaba capas de atención de ventana deslizante con compuertas (Gated Sliding Window Attention, SWA) con capas dispersas de atención global que empleaban atención dispersa con consultas agrupadas (Sparse Grouped-Query Attention, Sparse GQA). El objetivo era hacer más eficientes el entrenamiento y la inferencia con contextos largos.[7]

StepFun también describió un sistema de construcción de datos concebido para agentes y guiado por principios definidos por expertos, así como mejoras en el aprendizaje por refuerzo para abordar los problemas de las trayectorias largas. Entre ellos figuraban el desajuste entre entrenamiento e inferencia, la eficiencia al generar trayectorias, la gestión del contexto y la asignación de crédito.[7]

## Tarifas de la API y condiciones de la caché de prompts

Según la documentación oficial de tarifas de StepFun al 3 de diciembre de 2026, tanto `step-5` como `step-5-preview` cuestan 1,00 USD por millón de tokens de entrada sin acierto de caché, 0,10 USD por millón de tokens de entrada con acierto de caché (un descuento del 90 %) y 2,70 USD por millón de tokens de salida.[3][5]

StepFun indica que, en `step-5` y `step-5-preview`, la tarifa de entrada sin acierto de caché incluye la escritura de contenido nuevo en la caché de prompts. La facturación de los tokens de salida incluye tanto el razonamiento del modelo como la respuesta final. Las imágenes de entrada se facturan en tokens, a razón de 169 tokens por imagen de forma predeterminada o en función de su tamaño cuando se activa `detail`.[3]

## Comparación de Step 5 y Step 5 Preview en Artificial Analysis

La plataforma independiente de evaluación Artificial Analysis dedica páginas separadas a la versión general de Step 5 y a la versión preliminar de septiembre de 2026, Step 5 Preview, ya obsoleta.[5][6] Al 3 de diciembre de 2026, Step 5 alcanzó 40 puntos en el índice de inteligencia de Artificial Analysis, frente a 29 de Step 5 Preview, y una velocidad de salida de 112 tokens por segundo, frente a 78. El tiempo hasta el primer token de la respuesta bajó de 51,31 a 27,67 segundos, el tiempo medio por tarea pasó de 24,1 a 7,9 minutos y el coste medio de evaluación por tarea se redujo de 3,94 a 1,48 USD. En el conjunto de pruebas, Step 5 generó 79,8 millones de tokens de salida, frente a 129 millones de Step 5 Preview.[5][6]

La disponibilidad del servicio a través de la API de StepFun y la distribución de archivos descargables con los pesos del modelo son cuestiones distintas. Artificial Analysis registra Step 5 Preview como un lanzamiento con pesos abiertos de septiembre de 2026. Al 3 de diciembre de 2026, seguían sin confirmarse el calendario exacto de finalización y las condiciones de licencia de los archivos descargables con los pesos de la versión general de Step 5, así como las evaluaciones externas a largo plazo.[2][5][6]

## Preguntas frecuentes

### ¿Cuál es la ventana de contexto de Step 5, cuál es su límite de salida y qué modalidades admite?

Step 5 (`step-5`) admite una ventana de contexto de un millón de tokens y hasta 64 000 tokens de salida. Acepta texto, imágenes (hasta 60 por solicitud) y vídeo, y genera texto. [2]

### ¿Cuánto cuesta la API de Step 5?

Al 3 de diciembre de 2026, StepFun indicaba una tarifa de 1,00 USD por millón de tokens de entrada sin acierto de caché, 0,10 USD por millón de tokens de entrada con acierto de caché y 2,70 USD por millón de tokens de salida. Los tokens de razonamiento se facturan como tokens de salida. [3]

### ¿Cómo se compara la versión general de Step 5 con Step 5 Preview en Artificial Analysis?

Al 3 de diciembre de 2026, Artificial Analysis registró para Step 5 una puntuación de 40 en su índice de inteligencia, una velocidad de 112 tokens/s y un coste de 1,48 USD por tarea, frente a 29 puntos, 78 tokens/s y 3,94 USD por tarea de Step 5 Preview, la versión preliminar de septiembre de 2026 que quedó obsoleta. [5][6]

### ¿El acceso mediante la API implica que los pesos descargables de Step 5 ya son definitivos?

La disponibilidad mediante la API y la distribución pública de los pesos son cuestiones distintas. Al 3 de diciembre de 2026, Step 5 estaba disponible en la API de StepFun. La documentación consultada aún no confirmaba el calendario definitivo ni las condiciones de publicación de los pesos descargables de la versión general. [2][6]

## Frases citables

- Step 5 (`step-5`) es el modelo insignia de razonamiento multimodal de StepFun. Admite una ventana de contexto de un millón de tokens, hasta 64 000 tokens de salida y entradas de texto, imagen y vídeo. [2]
- Step 5 admite hasta 60 imágenes por solicitud y entradas de vídeo en MP4, QuickTime o Matroska mediante URL, Base64 o referencias de la API de archivos. [2]
- Al 3 de diciembre de 2026, StepFun cobraba por `step-5` 1,00 USD por millón de tokens de entrada sin acierto de caché, 0,10 USD por millón de tokens de entrada con acierto de caché y 2,70 USD por millón de tokens de salida. [3]
- El informe técnico de StepFun sobre Step 5 Preview describe una arquitectura de 92 bloques de transformador que intercala capas de atención de ventana deslizante con compuertas (Gated Sliding Window Attention) y capas dispersas de atención global que emplean Sparse GQA. [7]
- Al 3 de diciembre de 2026, Step 5 obtuvo 40 puntos en el índice de inteligencia de Artificial Analysis, con una velocidad de salida de 112 tokens/s y un coste medio de 1,48 USD por tarea. [5]
- En comparación con Step 5 Preview, la versión preliminar de septiembre de 2026 ya obsoleta (29 puntos en el índice de inteligencia, 78 tokens/s y 24,1 minutos por tarea), Step 5 redujo el tiempo medio por tarea a 7,9 minutos y el volumen de salida de 129 millones a 79,8 millones de tokens. [5][6]

## Cronología

- 2026-09: StepFun lanza Step 5 Preview con una arquitectura de 92 bloques que combina atención de ventana deslizante con compuertas (Gated Sliding Window Attention) y Sparse GQA. [6][7]
- 2026-12: StepFun lanza en su plataforma la versión general de Step 5 (`step-5`), con una ventana de contexto multimodal de un millón de tokens y resultados actualizados en las pruebas de Artificial Analysis. [1][2][5]

## Fuentes

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (consultado 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (consultado 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (consultado 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (consultado 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (consultado 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (consultado 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (consultado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "Step 5." Versión 3cb959cf, 2026-12-03. https://mimirwiki.com/es/wiki/step-5

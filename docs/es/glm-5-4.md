---
title: "GLM-5.4"
subtitle: "Modelo de lenguaje multimodal para programación y razonamiento desarrollado por Z.ai con una arquitectura Loop Transformer"
canonical_url: https://mimirwiki.com/es/wiki/glm-5-4
language: es
page_class: entity
revision_sha256: 51c826098dab456ac04f06b65c7b03eb138e972d2aa600f958a68f7116870d54
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/glm-5-4.md
  txt: https://mimirwiki.com/es/wiki/glm-5-4.txt
  json: https://mimirwiki.com/es/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/es/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> GLM-5.4 es el modelo de lenguaje multimodal insignia de Z.ai para desarrollo de software, razonamiento y tareas con agentes. Su arquitectura Loop Transformer reutiliza 28 capas de GLM-5 en dos iteraciones. Admite un millón de tokens de contexto, hasta 128 000 tokens de salida y entrada visual nativa. Al 3 de diciembre de 2026, está disponible en la API de Z.ai, ZCode, AutoClaw, Vercel AI Gateway y Mistral Cloud.

GLM-5.4 es el modelo de lenguaje multimodal insignia de Z.ai para programación, razonamiento y flujos de trabajo con agentes. Es el primer modelo GLM basado en una arquitectura Loop Transformer. Según la documentación para desarrolladores de Z.ai, GLM-5.4 reutiliza 28 capas del modelo base GLM-5 en dos iteraciones por pasada hacia adelante, admite una ventana de contexto de un millón de tokens y genera hasta 128 000 tokens de salida. Acepta texto, imágenes, vídeos y archivos como entrada. A principios de diciembre de 2026, GLM-5.4 empezó a estar disponible en la API de Z.ai, ZCode y AutoClaw, así como en plataformas de terceros como Vercel AI Gateway y Mistral Cloud.

**También conocido como:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## Datos clave

- **Desarrollador:** Z.ai [1]
- **Arquitectura:** Loop Transformer (28 capas reutilizadas × 2) [1]
- **Ventana de contexto:** Un millón de tokens (hasta 128 000 de salida) (al 2026-12-03) [1]
- **Precio en Vercel AI Gateway:** Por millón de tokens, desde 1,40 USD de entrada y 4,40 USD de salida (al 2026-12-03) [4]

## Datos básicos

- **Desarrollador:** Z.ai [1]
- **Código del modelo:** glm-5.4 [1]
- **Arquitectura:** Loop Transformer [1]
- **Modalidades de entrada:** Texto, imágenes, vídeos y archivos [1]
- **Modalidad de salida:** Texto [1]
- **Longitud del contexto:** Un millón de tokens (al 2026-12-03) [1]
- **Máximo de tokens de salida:** 128 000 tokens (al 2026-12-03) [1]
- **Disponibilidad en plataformas asociadas:** Vercel AI Gateway, Mistral Cloud (al 2026-12-03) [2]

## Arquitectura Loop Transformer y especificaciones de GLM-5.4

GLM-5.4 es el primer modelo de Z.ai basado en una arquitectura Loop Transformer, que reutiliza 28 capas del modelo base GLM-5 en dos iteraciones durante cada pasada hacia adelante para aumentar la profundidad del razonamiento sin añadir parámetros.[1][3] Según la documentación de Z.ai, combinar esta reutilización de capas en bucle con una caché optimizada de claves y valores (KV) y atención dispersa permite contener los costes de despliegue con un contexto de un millón de tokens y una salida máxima de 128 000 tokens.[1]

En la API de Z.ai, donde se identifica con el código `glm-5.4`, el modelo admite el modo de razonamiento, la transmisión de mensajes en tiempo real, las llamadas a funciones, el almacenamiento en caché del contexto y la salida estructurada en formatos como JSON.[1] Z.ai indica que parte del razonamiento pasa de los tokens explícitos de salida a la profundidad implícita del bucle. La empresa señala velocidades de generación en streaming de hasta 200 tokens por segundo en horas de baja demanda y de entre 70 y 80 tokens por segundo en momentos de máxima carga.[1][3]

## Entrada multimodal y programación generalizada en GLM-5.4

GLM-5.4 incorpora visión nativa y admite texto, vídeos y archivos como entrada, mientras que su predecesor en AutoClaw, GLM-5.3, solo admitía texto. Esto permite que un mismo modelo interprete capturas de pantalla, gráficos o maquetas y, a partir de ellos, realice análisis o genere código sin cambiar de modelo.[1][6] Los desarrolladores pueden enviar imágenes a través de la API Chat Completion en bloques de contenido `image_url` que contengan URL o URL de datos codificados en Base64.[1]

Z.ai presenta GLM-5.4 como el comienzo de la programación generalizada, en la que la generación de código se extiende más allá de la ingeniería de software convencional y abarca la generación y edición de vídeos, el desarrollo de videojuegos, la creación de escenas en 3D y las tareas de diseño mecánico de tipo CAD.[1][3] Z.ai recomienda los siguientes ajustes de la API: `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` y `thinking.clear_thinking: false`.[1]

## Lanzamiento en GLM Coding Plan de Z.ai, ZCode y AutoClaw

Z.ai puso GLM-5.4 a disposición de los usuarios a través de su API de modelos y de las suscripciones Personal y Team de GLM Coding Plan. Para los usuarios de planes con cuota semanal, la cuota de GLM-5.4 pasó a ser 1,5 veces la de GLM-5.3.[1] El 1 de diciembre de 2026, Z.ai lanzó ZCode v4.1.2, que permite usar GLM-5.4 como agente principal y selecciona automáticamente GLM-5.3-Flash para los subagentes integrados configurados con la opción `Default`.[5]

El 3 de diciembre de 2026, el equipo de AutoClaw anunció la incorporación de GLM-5.4 a AutoClaw. Destacó que el modelo puede procesar directamente capturas de páginas web o de informes, cargar todos los documentos de un proyecto en su ventana de contexto de un millón de tokens sin resumirlos por lotes y comprobar sus propias respuestas de forma iterativa.[6]

## Disponibilidad en plataformas de terceros y detalles pendientes de confirmación

Proveedores externos de servicios en la nube y pasarelas de acceso anunciaron la disponibilidad de GLM-5.4 a principios de diciembre de 2026.[2][3] El 1 de diciembre de 2026, Vercel incorporó GLM-5.4 a Vercel AI Gateway con la opción de enrutar solicitudes sin retención de datos (Zero Data Retention, ZDR). Al 3 de diciembre de 2026, la ficha del modelo en Vercel AI Gateway indicaba precios desde 1,40 USD por millón de tokens de entrada y 4,40 USD por millón de tokens de salida.[3][4]

El 2 de diciembre de 2026, Mistral anunció que GLM-5.4 estaba disponible desde el día de su lanzamiento en Mistral Cloud, sobre infraestructura europea, para clientes que desarrollan agentes de programación y ejecutan cargas de trabajo de IA soberana. Mistral señaló que Mistral Cloud ofrece acceso, mediante una sola API, a modelos de Mistral y a una selección de modelos de terceros con pesos abiertos.[2] Al 3 de diciembre de 2026, la documentación primaria consultada no confirmaba las fechas oficiales de publicación ni las condiciones de licencia de los pesos descargables de GLM-5.4, ni la existencia de reproducciones independientes de los resultados de las pruebas de rendimiento por parte de terceros.[1][2]

## Preguntas frecuentes

### ¿Qué es la arquitectura Loop Transformer que utiliza GLM-5.4?

Según la documentación de Z.ai, el Loop Transformer de GLM-5.4 reutiliza 28 capas del modelo base GLM-5 en dos iteraciones por pasada hacia adelante. Esto aumenta la profundidad del razonamiento sin incrementar el número de parámetros. [1][3]

### ¿Cuál es la ventana de contexto de GLM-5.4 y qué modalidades admite?

GLM-5.4 admite una ventana de contexto de un millón de tokens y genera hasta 128 000 tokens de salida. Acepta texto, imágenes, vídeos y archivos como entrada y produce texto como salida. [1]

### ¿Dónde pueden acceder los desarrolladores a GLM-5.4 al 3 de diciembre de 2026?

Los desarrolladores pueden acceder a GLM-5.4 mediante la API de modelos de Z.ai, GLM Coding Plan, ZCode y AutoClaw, así como en plataformas de terceros como Vercel AI Gateway (desde 1,40 USD por millón de tokens de entrada y 4,40 USD por millón de tokens de salida) y Mistral Cloud. [1][2][4][5][6]

### ¿Se habían publicado los pesos descargables de GLM-5.4 al 3 de diciembre de 2026?

Mistral Cloud indica que su catálogo incluye modelos de Mistral y una selección de modelos de terceros con pesos abiertos. Al 3 de diciembre de 2026, la documentación de Z.ai consultada no especificaba fechas oficiales de publicación ni condiciones de distribución para los archivos de pesos descargables de GLM-5.4. [1][2]

## Frases citables

- GLM-5.4 es el primer modelo insignia de Z.ai basado en una arquitectura Loop Transformer que reutiliza 28 capas del modelo base GLM-5 en dos iteraciones. [1]
- GLM-5.4 admite una ventana de contexto de un millón de tokens, hasta 128 000 tokens de salida y entradas de texto, imágenes, vídeos y archivos. [1]
- Vercel incorporó GLM-5.4 a Vercel AI Gateway el 1 de diciembre de 2026 con compatibilidad con la opción sin retención de datos (Zero Data Retention). Al 3 de diciembre de 2026, los precios publicados partían de 1,40 USD por millón de tokens de entrada y 4,40 USD por millón de tokens de salida. [3][4]
- El 2 de diciembre de 2026, Mistral anunció que GLM-5.4 estaba disponible en Mistral Cloud desde el día de su lanzamiento, sobre infraestructura europea. [2]
- ZCode v4.1.2, publicado el 1 de diciembre de 2026, combina GLM-5.4 como agente principal con GLM-5.3-Flash para los subagentes integrados configurados con la opción predeterminada. [5]
- El 3 de diciembre de 2026, el equipo de AutoClaw anunció la incorporación de GLM-5.4 como el primer modelo insignia de AutoClaw con visión nativa. [6]

## Cronología

- 2026-12-01: Vercel anuncia la disponibilidad de GLM-5.4 en Vercel AI Gateway con la opción sin retención de datos (Zero Data Retention). Z.ai lanza ZCode v4.1.2 con la integración de GLM-5.4. [3][5]
- 2026-12-02: Mistral anuncia que GLM-5.4 está disponible desde el día de su lanzamiento en Mistral Cloud, sobre infraestructura europea. [2]
- 2026-12-03: El equipo de AutoClaw anuncia el lanzamiento de GLM-5.4 en AutoClaw con visión nativa y una ventana de contexto de un millón de tokens. [6]

## Fuentes

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (consultado 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. publicado 2026-12-02. https://mistral.ai/news/glm-5-4/ (consultado 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. publicado 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (consultado 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (consultado 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. publicado 2026-12-01. https://zcode.z.ai/en/changelog (consultado 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publicado 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (consultado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "GLM-5.4." Versión 51c82609, 2026-12-03. https://mimirwiki.com/es/wiki/glm-5-4

---
title: "llama.cpp"
subtitle: "Motor de inferencia de código abierto en C/C++ mantenido por ggml-org para ejecutar modelos de lenguaje grandes de forma local en hardware de CPU y GPU"
canonical_url: https://mimirwiki.com/es/wiki/llama-cpp
language: es
page_class: entity
revision_sha256: 5e2f3cb34d0695fa2c4264b2760934f2b1f114390f7f78a95bb7220b104adac9
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/llama-cpp.md
  txt: https://mimirwiki.com/es/wiki/llama-cpp.txt
  json: https://mimirwiki.com/es/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/es/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp es un motor de inferencia de código abierto en C/C++, mantenido por ggml-org, para ejecutar modelos de lenguaje grandes de forma local en hardware de consumo y de estación de trabajo. El 26 de noviembre de 2026, ggml-org publicó en Hugging Face un panel de pruebas para AMD Ryzen y Radeon que mide por separado el procesamiento de prompts PP512 y la generación de tokens TG128, desde profundidad de contexto cero, para distintos modelos, compilaciones y cuantizaciones.

llama.cpp es un motor de inferencia de código abierto escrito en C y C++, desarrollado dentro de ggml-org para ejecutar modelos de lenguaje grandes de forma local en computadoras personales, estaciones de trabajo y GPU. Incluye la utilidad `llama-bench` para medir el rendimiento de forma estandarizada y da soporte a las instalaciones locales precompiladas distribuidas mediante `llama-install.sh`, así como a la aplicación de escritorio Llama, que se distribuye por separado. El 26 de noviembre de 2026, ggml-org lanzó en Hugging Face un panel público de pruebas de rendimiento para AMD Ryzen y Radeon que registra por separado el rendimiento del procesamiento de prompts (PP512) y de la generación de tokens (TG128) entre modelos, compilaciones y cuantizaciones.

**También conocido como:** llama.cpp, 라마닷시피피

## Datos clave

- **Mantenedor / repositorio:** ggml-org (github.com/ggml-org/llama.cpp) (al 2026-11-28) [3]
- **Lenguaje de implementación:** C / C++ (al 2026-11-28) [3]
- **Lanzamiento del panel de pruebas de AMD:** 26 de noviembre de 2026 (Radeon 8060S gfx1151 y Radeon AI Pro R9700S gfx1201) (al 2026-11-26) [1]
- **Métricas principales de prueba:** PP512 (512 tokens de entrada, sin generación) y TG128 (128 tokens de salida, profundidad 0) (al 2026-11-26) [1]

## Datos básicos

- **Tipo de software:** Motor de inferencia local de LLM de código abierto [3]
- **Organización:** ggml-org [3]
- **Lenguajes de programación:** C y C++ [3]
- **Herramienta de pruebas de rendimiento:** llama-bench [4]
- **Hardware del panel de AMD (nov. 2026):** Radeon 8060S (gfx1151) y Radeon AI Pro R9700S (gfx1201) [1]
- **Aplicación de escritorio relacionada:** Aplicación Llama (distribuida mediante llama-install.sh) [6]

## Arquitectura de llama.cpp y ecosistema de inferencia local

llama.cpp es un proyecto de código abierto en C/C++ alojado bajo `ggml-org` que permite la inferencia de modelos de lenguaje grandes en hardware local sin depender de APIs en la nube.[3] Junto al motor de inferencia principal, el repositorio mantiene `llama-bench` para realizar pruebas de rendimiento reproducibles desde la línea de comandos en distintos formatos de cuantización y backends de hardware.[4] Los binarios precompilados se empaquetan mediante `llama-install.sh`, que también es la base de la aplicación de escritorio local independiente `llama.app`.[1][6]

## Cómo se miden por separado el procesamiento de prompts PP512 y la generación de tokens TG128

El 26 de noviembre de 2026, ggml-org publicó el panel llama.cpp x AMD Benchmark en Hugging Face Spaces para seguir el rendimiento de la inferencia local a lo largo del tiempo en hardware AMD Ryzen y Radeon, con los modelos iniciales Radeon 8060S (`gfx1151`) y Radeon AI Pro R9700S (`gfx1201`).[1][2] En lugar de resumir el rendimiento en una sola puntuación, el panel informa de dos cargas de trabajo distintas en tokens por segundo (rendimiento medio, `avg_ts`), ambas desde profundidad de contexto cero (`n_depth=0`):[1]

| Métrica de prueba | Carga de trabajo medida | Profundidad de contexto inicial | Qué indica |
| --- | --- | --- | --- |
| PP512 | Procesamiento de 512 tokens de entrada sin generación de texto | 0 (`n_depth=0`) | Velocidad de ingestión del prompt (prefill) |
| TG128 | Generación de 128 tokens de salida sin contexto previo | 0 (`n_depth=0`) | Velocidad de decodificación autorregresiva |
| Pestaña de escalado de contexto | Rendimiento de generación de tokens a medida que aumenta la longitud del contexto | Contexto creciente | Impacto del ancho de banda de memoria en contextos más largos |

Los usuarios pueden filtrar los resultados por hardware, modelo, compilación de llama.cpp y formato de cuantización.[1][2]

## Flujos públicos de pruebas de rendimiento semanales

ggml-org publica tanto los resultados de las pruebas subyacentes como los flujos automatizados de GitHub Actions (como `bench-gfx1151.yml` en `llama-install.sh`) que se ejecutan semanalmente sobre binarios precompilados usando `llama-bench`.[1][5] Hacer públicos los flujos permite a los desarrolladores verificar cómo las actualizaciones de kernels, compilaciones y modelos afectan con el tiempo al rendimiento de la inferencia local en AMD.[1]

## Límites de las cifras de rendimiento a noviembre de 2026

A fecha del 28 de noviembre de 2026, las cifras de rendimiento del panel de AMD reflejan configuraciones de prueba controladas de profundidad cero y de escalado de contexto en hardware de referencia específico, y no una velocidad garantizada en el dispositivo de ningún usuario ni en su configuración real de aplicación.[1] Además, el rendimiento en tokens por segundo solo mide la velocidad de ejecución y no puede evaluar la precisión ni la calidad de las respuestas de un modelo.[1][4]

## Preguntas frecuentes

### ¿Qué es llama.cpp?

llama.cpp es un motor de inferencia de código abierto en C/C++, mantenido por ggml-org, para ejecutar modelos de lenguaje grandes de forma local en CPU y GPU de consumo y de estación de trabajo. [3]

### ¿Cómo se miden por separado la velocidad de procesamiento del prompt y la de generación de respuestas?

En el panel de pruebas de AMD de ggml-org, publicado el 26 de noviembre de 2026, PP512 mide el procesamiento de 512 tokens de entrada sin generación, mientras que TG128 mide la generación de 128 tokens de salida sin contexto previo. Ambas empiezan en profundidad de contexto cero e informan el promedio de tokens por segundo, y una pestaña separada de escalado de contexto registra la velocidad de generación a medida que crece el contexto. [1][2]

### ¿Qué GPU de AMD se incluyeron en el lanzamiento del panel de pruebas?

Las selecciones de hardware iniciales del panel en Hugging Face son la AMD Radeon 8060S (gfx1151) y la Radeon AI Pro R9700S (gfx1201), probadas semanalmente mediante flujos públicos de GitHub. [1][5]

### ¿Una puntuación más alta de tokens por segundo significa mejor calidad de respuesta?

No. PP512 y TG128 miden el rendimiento de ejecución con configuraciones específicas de hardware, compilación y cuantización; no miden la precisión del razonamiento del modelo ni la calidad de su salida. [1][4]

## Frases citables

- El 26 de noviembre de 2026, ggml-org lanzó en Hugging Face el panel llama.cpp x AMD Benchmark, que cubre las Radeon 8060S (gfx1151) y Radeon AI Pro R9700S (gfx1201). [1][2]
- El panel de pruebas de AMD separa PP512 (procesamiento de 512 tokens de entrada sin generación) y TG128 (generación de 128 tokens sin contexto previo), ambos desde profundidad de contexto cero. [1]
- ggml-org ejecuta flujos públicos de pruebas semanales sobre binarios precompilados distribuidos mediante llama-install.sh, el proyecto de instalación en el que se basa llama.app. [1][5][6]
- llama.cpp se mantiene en C y C++ dentro de ggml-org e incluye la utilidad de pruebas de rendimiento llama-bench. [3][4]

## Cronología

- 2026-11-26: ggml-org lanza el panel público llama.cpp x AMD Benchmark en Hugging Face para hardware AMD Ryzen y Radeon. [1][2]

## Fuentes

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). publicado 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (consultado 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (consultado 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (consultado 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (consultado 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (consultado 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (consultado 2026-11-28; tier 3: official site)

## Citar esta página

Mimirwiki. "llama.cpp." Versión 5e2f3cb3, 2026-11-28. https://mimirwiki.com/es/wiki/llama-cpp

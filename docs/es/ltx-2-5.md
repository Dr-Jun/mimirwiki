---
title: "LTX-2.5"
subtitle: "Familia de modelos generativos de audio y vídeo de Lightricks que permite crear secuencias de varios planos de hasta 4K mediante una API alojada, pesos abiertos y ComfyUI"
canonical_url: https://mimirwiki.com/es/wiki/ltx-2-5
language: es
page_class: entity
revision_sha256: 66d9bc299c7100d1ea317ea83fa07a072d1ee4e85b7b64af315bf5f06f3d5f22
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/es/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/es/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/es/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 incorpora un decodificador de vídeo por difusión y genera de forma nativa escenas de varios planos con personajes y voces coherentes entre cortes. Admite vídeo de hasta 4K en cinco relaciones de aspecto (16:9, 9:16, 1:1, 3:2 y 2:3) a partir de texto, imágenes o audio. Lightricks distribuye los pesos abiertos bajo la Licencia Comunitaria de LTX-2.x y ofrece flujos de trabajo para ComfyUI y LTX-Desktop. El 27 de noviembre de 2026, el equipo de ingeniería de Hugging Face mostró que podía generar un clip de 10 segundos con audio y vídeo en 22 a 23 segundos usando la mitad de una instancia AWS Trainium3.

LTX-2.5 es una familia de modelos de inteligencia artificial generativa que produce vídeo y audio sincronizados. Desarrollada por Lightricks, se distribuye en dos variantes mediante una API alojada (ltx-2-5-fast y ltx-2-5-pro), así como mediante versiones con pesos abiertos en Hugging Face e integraciones para flujos de trabajo locales.

**También conocido como:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## Datos clave

- **Desarrollador y licencia:** Lightricks. Los pesos abiertos se distribuyen en Hugging Face bajo la licencia ltx-2.x-community-license-agreement. (al 2026-11-29) [2]
- **Variantes de la API alojada:** `ltx-2-5-fast` (mayor velocidad y menor coste) y `ltx-2-5-pro` (mayor fidelidad), con resolución de hasta 4K (al 2026-11-29) [1]
- **Capacidades principales:** Generación sincronizada de audio y vídeo, decodificador de vídeo por difusión, generación nativa de escenas de varios planos y generación de vídeo a partir de texto, imágenes o audio (al 2026-11-29) [1]
- **Prueba de rendimiento en AWS Trainium3 (27 de noviembre de 2026):** Una vez cargados los modelos, el equipo de ingeniería de Hugging Face generó un clip de 10 segundos con audio y vídeo en 22 a 23 segundos usando la mitad de una máquina `trn3.48xlarge` (64 NeuronCores). (al 2026-11-29) [3]

## Datos básicos

- **Familia de modelos:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, pesos abiertos) [1]
- **Desarrollador:** Lightricks [2]
- **Modalidades:** Generación de audio y vídeo sincronizados a partir de texto, imágenes, audio o vídeo [2]
- **Relaciones de aspecto compatibles:** 16:9, 9:16, 1:1, 3:2 y 2:3 (hasta 4K) [1]
- **Repositorio de pesos abiertos:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **Licencia de los pesos abiertos:** ltx-2.x-community-license-agreement [2]

## Arquitectura, variantes y generación de escenas de varios planos

**LTX-2.5** es la familia de modelos generativos de Lightricks que produce vídeo y audio de forma conjunta. Se basa en un **decodificador de vídeo por difusión** (*Diffusion Video Decoder*), un modelo destilado mejorado y un sistema de **generación nativa de varios planos** que produce planos conectados en una sola pasada y mantiene la coherencia de los personajes, la iluminación, el estilo visual y las voces entre cortes [1][2].

La documentación de la API alojada de Lightricks describe dos variantes de LTX-2.5 [1][5]: - **`ltx-2-5-fast`**: Optimizada para ofrecer mayor velocidad y menor coste, admite 720p y 1080p a 24 o 25 fotogramas por segundo (de 6 a 20 segundos) y a 48 o 50 fotogramas por segundo (de 6 a 10 segundos), así como resoluciones superiores de hasta 4K [1]. - **`ltx-2-5-pro`**: Orientada a una mayor fidelidad visual, admite resoluciones de hasta 4K en formatos horizontales, verticales y cuadrados (`16:9`, `9:16`, `1:1`, `3:2` y `2:3`) [1].

Ambas variantes permiten generar vídeo a partir de texto, imágenes o audio. En el caso del audio, la duración del vídeo corresponde a la del audio de entrada [1].

## Distribución de pesos abiertos y flujos de trabajo con ComfyUI y LTX-Desktop

Además de ofrecer la API alojada de LTX y su registro de cambios, Lightricks distribuye versiones de **LTX-2.5** con pesos abiertos en **Hugging Face** (`Lightricks/LTX-2.5`, con la etiqueta `arxiv:2601.03233`) bajo la licencia `ltx-2.x-community-license-agreement`. Estas versiones admiten flujos de generación condicionados por texto, imágenes, audio y vídeo [2][4][5].

Quienes ejecuten LTX-2.5 en local o en infraestructura propia pueden consultar la documentación del proyecto de código abierto LTX de Lightricks, utilizar los flujos de trabajo de ejemplo para la versión 2.5 de **ComfyUI-LTXVideo** y consultar la documentación de modelos y adaptadores LoRA de **LTX-Desktop** [4][6][7].

## Caso de ejecución en AWS Trainium3 de noviembre de 2026

El **27 de noviembre de 2026**, los ingenieros de Hugging Face David Corvoysier, Jingya Huang y Sayak Paul publicaron un artículo técnico (*Taking Trainium3 to the Track: Generating Videos with LTX-2.5*) en el que documentaron cómo adaptaron y optimizaron LTX-2.5 para ejecutarlo en una instancia **Trainium3** de AWS (`trn3.48xlarge`, equipada con 64 NeuronCores) [3].

Según el artículo, tras adaptar el flujo de procesamiento y cargar los modelos en memoria, el equipo generó un **clip de vídeo de 10 segundos con sonido sincronizado en 22 a 23 segundos** utilizando la mitad de la máquina `trn3.48xlarge` [3]. La demostración se refiere a la ejecución de LTX-2.5 con pesos abiertos en aceleradores especializados y es independiente de las modalidades de tarificación de la API alojada de Lightricks [1][3].

## Comparación de las opciones de uso y pruebas de rendimiento sin confirmar

Las tres vías de distribución ofrecen distintas condiciones de uso: la **API alojada de LTX** (`ltx-2-5-fast`/`pro`) proporciona puntos de acceso gestionados sin que el usuario tenga que administrar la infraestructura; los **pesos abiertos** (`Lightricks/LTX-2.5`, ComfyUI y LTX-Desktop) permiten personalizar el modelo y usar adaptadores LoRA en local o en infraestructura propia bajo la licencia comunitaria; y el estudio de **AWS Trainium3** es una demostración técnica con aceleradores dedicados en la nube [1][2][3][6][7].

Al 29 de noviembre de 2026, seguían sin confirmarse las pruebas independientes que compararan el rendimiento de Trainium3 con el de aceleradores GPU de la competencia en condiciones equivalentes con LTX-2.5, las matrices completas de compatibilidad entre versiones y las comparaciones de costes del servicio en entornos reales de producción [3][5].

## Preguntas frecuentes

### ¿En qué se diferencian la API alojada de LTX-2.5, los pesos abiertos y el caso de AWS Trainium3?

La API alojada ofrece puntos de acceso gestionados para ltx-2-5-fast y ltx-2-5-pro con resolución de hasta 4K. Los pesos abiertos de Hugging Face, disponibles bajo la licencia ltx-2.x-community-license-agreement, permiten ejecutar flujos de trabajo con Python, ComfyUI y LTX-Desktop en infraestructura propia. El artículo de Hugging Face del 27 de noviembre de 2026 documenta un caso de ejecución en los aceleradores especializados Trainium3. [1][2][3][6][7]

### ¿Qué es la generación nativa de varios planos en LTX-2.5?

Según la documentación de Lightricks, esta función permite a LTX-2.5 generar en una sola pasada varios planos de cámara conectados y mantener la coherencia de los personajes, la iluminación de la escena, el estilo visual y las voces entre cortes. [1]

### ¿Qué resultados comunicó Hugging Face al ejecutar LTX-2.5 en AWS Trainium3?

En un artículo del 27 de noviembre de 2026, los ingenieros de Hugging Face indicaron que, una vez cargados los modelos, generaron con LTX-2.5 un clip de 10 segundos con audio sincronizado en 22 a 23 segundos usando la mitad de una máquina AWS trn3.48xlarge (64 NeuronCores). [3]

### ¿Qué licencia se aplica al repositorio de pesos abiertos de LTX-2.5 en Hugging Face?

El repositorio Lightricks/LTX-2.5 de Hugging Face se distribuye bajo la licencia ltx-2.x-community-license-agreement. [2][4]

## Frases citables

- LTX-2.5 de Lightricks se ofrece a través de las variantes de API alojada ltx-2-5-fast y ltx-2-5-pro, que permiten generar audio y vídeo sincronizados con resolución de hasta 4K en cinco relaciones de aspecto, así como crear de forma nativa escenas de varios planos. [1][5]
- Las versiones de LTX-2.5 con pesos abiertos se publican en Hugging Face (Lightricks/LTX-2.5) bajo la licencia ltx-2.x-community-license-agreement, junto con la documentación del proyecto de código abierto, los flujos de trabajo de ComfyUI para la versión 2.5 y la documentación de modelos y adaptadores LoRA de LTX-Desktop. [2][4][6][7]
- El 27 de noviembre de 2026, los ingenieros de Hugging Face informaron de que, tras cargar los modelos, generaron con LTX-2.5 un clip de 10 segundos con audio y vídeo en 22 a 23 segundos usando la mitad de una instancia AWS Trainium3 trn3.48xlarge (64 NeuronCores). [3]
- Al 29 de noviembre de 2026, seguían sin confirmarse las pruebas independientes de rendimiento de LTX-2.5 entre distintos aceleradores, la compatibilidad completa entre versiones y las comparaciones de costes del servicio en condiciones reales. [3][5]

## Cronología

- 2026-11-27: Los ingenieros de Hugging Face publican un artículo técnico en el que muestran cómo generan con LTX-2.5 un clip de 10 segundos con audio y vídeo en 22 a 23 segundos usando la mitad de una instancia AWS Trainium3 trn3.48xlarge. [3]

## Fuentes

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (consultado 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (consultado 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. publicado 2026-11-27. https://huggingface.co/blog/video-trainium3 (consultado 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (consultado 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (consultado 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (consultado 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (consultado 2026-11-29; tier 3: official site)

## Citar esta página

Mimirwiki. "LTX-2.5." Versión 66d9bc29, 2026-11-29. https://mimirwiki.com/es/wiki/ltx-2-5

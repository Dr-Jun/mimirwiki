---
title: "MAI-Transcribe-2.5"
subtitle: "Modelo multilingüe de conversión de voz a texto desarrollado internamente por Microsoft AI"
canonical_url: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
language: es
page_class: entity
revision_sha256: ffb6a3c7d3bd1ab79e936c7ab641c801d74408d1c884bb7a818491283c56196b
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/es/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/es/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/es/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 es un modelo multilingüe de reconocimiento automático del habla (ASR) desarrollado internamente por Microsoft AI como sucesor de MAI-Transcribe-2. Según su ficha técnica del 1 de diciembre de 2026, admite 65 idiomas y ofrece identificación automática del idioma, diarización de hablantes, marcas de tiempo por palabra y priorización de hasta 10 000 palabras clave. Su tasa media de error de palabra (WER) fue del 7,45 % en la evaluación de Microsoft con 21 idiomas. OpenRouter incorporó la API el 3 de diciembre de 2026 a 0,10 USD por hora e indicó que admitía 60 idiomas.

MAI-Transcribe-2.5 es un modelo multilingüe de reconocimiento automático del habla (ASR) desarrollado internamente por Microsoft AI como sucesor de MAI-Transcribe-2.

**También conocido como:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## Datos clave

- **Desarrollador:** Microsoft AI [1]
- **Fecha de la ficha técnica:** 1 de diciembre de 2026 [1]
- **Lanzamiento en OpenRouter:** 3 de diciembre de 2026 (0,10 USD por hora) [2]
- **Idiomas:** 65 (ficha técnica) / 60 (ficha de OpenRouter) [1]
- **WER media en 21 idiomas:** 7,45 % (frente al 9,50 % de MAI-Transcribe-2) [1]
- **Límite de palabras clave:** Hasta 10 000 palabras [1]

## Datos básicos

- **Categoría:** Modelo de IA de conversión de voz a texto (ASR) [1]
- **Predecesor:** MAI-Transcribe-2 [1]
- **Funciones principales:** Diarización de hablantes, marcas de tiempo por palabra y estilos de transcripción literal y depurada [2]
- **Puesto medio en 21 idiomas:** 1,05 (evaluación interna de Microsoft) [1]
- **Velocidad con audios largos:** Inferencia hasta 10 veces más rápida (según la ficha técnica) [1]
- **Pesos abiertos:** Sin publicar (modelo accesible mediante API) [2]

## Descripción general y funciones principales

MAI-Transcribe-2.5 es un modelo propietario de conversión de voz a texto (STT) desarrollado internamente por Microsoft AI para la subtitulación, la transcripción de reuniones, las herramientas de accesibilidad, el análisis de llamadas, los flujos de trabajo con contenidos y los agentes de voz.[1] Su ficha técnica del 1 de diciembre de 2026 destaca que la tasa de error es inferior a la de MAI-Transcribe-2 en todos los idiomas evaluados y que la inferencia con audios largos es hasta 10 veces más rápida.[1]

Sus funciones principales incluyen la identificación automática del idioma en grabaciones multilingües, la diarización mejorada de hablantes (separación y etiquetado de las intervenciones de cada hablante), las marcas de tiempo por palabra y dos estilos de transcripción configurables: literal (Verbatim) y depurado (Clean). También permite dar prioridad a hasta 10 000 términos de un ámbito específico, como los de catálogos de productos, listas de clientes o vocabularios clínicos.[1][2]

## Pruebas de precisión y contexto de la evaluación

En la evaluación de precisión de Microsoft AI con 21 idiomas, cuyos resultados figuran en la ficha técnica, MAI-Transcribe-2.5 obtuvo un puesto medio de 1,05 y una tasa media de error de palabra (WER, el porcentaje de palabras sustituidas, eliminadas o insertadas) del 7,45 %. Esto supone aproximadamente un 22 % menos de errores que con MAI-Transcribe-2, cuya WER media fue del 9,50 %.[1]

Las guías independientes de evaluación de ASR de Hugging Face y Artificial Analysis señalan que los resultados de WER y diarización dependen en gran medida de los conjuntos de datos de prueba, las condiciones del audio, la normalización del texto y el vocabulario del ámbito evaluado.[4][5] Al 4 de diciembre de 2026, las cifras de la evaluación interna proceden del propio proveedor, Microsoft, y las clasificaciones independientes de terceros se publican por separado de la batería de pruebas de Microsoft en 21 idiomas.[1][6]

## Acceso mediante API y discrepancia en el número de idiomas

El 3 de diciembre de 2026, MAI-Transcribe 2.5 pasó a estar disponible en OpenRouter con el identificador de modelo microsoft/mai-transcribe-2.5 y un precio publicado de 0,10 USD por hora de audio.[2][3] En OpenRouter, los desarrolladores pueden solicitar marcas de tiempo por segmento y por palabra mediante verbose_json y timestamp_granularities, activar la diarización de hablantes mediante provider.options.azure.diarization.enabled, proporcionar listas de frases mediante provider.options.azure.phraseList.phrases y elegir el estilo de transcripción Verbatim o Clean mediante transcribeStyle.[2]

La documentación de ambas plataformas indica cifras distintas. La ficha técnica oficial de Microsoft, actualizada el 1 de diciembre de 2026, especifica que el modelo admite 65 idiomas, mientras que la página del modelo en OpenRouter indica 60.[1][2] No se han divulgado públicamente los detalles de la arquitectura del modelo, el número de parámetros ni la composición del conjunto de datos de entrenamiento.[1]

## Casos de uso y detalles técnicos sin divulgar

Microsoft AI presenta MAI-Transcribe-2.5 como un modelo para cargas de trabajo en producción, entre ellas la subtitulación de vídeos, la toma de notas en reuniones, las herramientas de accesibilidad, el análisis de llamadas de atención al cliente y los flujos de procesamiento en tiempo real o por lotes para agentes de voz.[1][2] El reconocimiento de la alternancia de idiomas en el habla (code-switching) y la compatibilidad con listas de frases de hasta 10 000 palabras buscan mejorar la precisión al transcribir terminología empresarial.[1][2]

Al 4 de diciembre de 2026, Microsoft no ha publicado los pesos del modelo, el número de parámetros, los detalles del corpus de entrenamiento ni los niveles de precios para el acceso directo mediante Azure Foundry. El precio publicado en OpenRouter es de 0,10 USD por hora.[1][2]

## Preguntas frecuentes

### ¿Cuántos idiomas admite MAI-Transcribe-2.5?

La ficha técnica de Microsoft AI del 1 de diciembre de 2026 indica que admite 65 idiomas con identificación automática del idioma, mientras que la ficha de OpenRouter indica 60. [1][2]

### ¿Cómo se compara MAI-Transcribe-2.5 con MAI-Transcribe-2 en precisión?

En la evaluación de Microsoft AI con 21 idiomas, MAI-Transcribe-2.5 obtuvo una WER media del 7,45 %, frente al 9,50 % de MAI-Transcribe-2, lo que supone aproximadamente un 22 % menos de errores. [1]

### ¿Cuánto cuesta la API y cómo se activa la diarización o la priorización de palabras clave?

OpenRouter indica un precio de 0,10 USD por hora. Los parámetros de provider.options.azure permiten activar la diarización, proporcionar listas de frases de hasta 10 000 términos y seleccionar el estilo de transcripción Verbatim o Clean. [2]

### ¿Son públicos los pesos o las especificaciones de la arquitectura de MAI-Transcribe-2.5?

No. Al 4 de diciembre de 2026, MAI-Transcribe-2.5 es un modelo propietario accesible mediante API y Microsoft AI no ha divulgado sus pesos, el número de parámetros ni la composición del conjunto de datos de entrenamiento. [1][2]

## Frases citables

- Según la ficha técnica de Microsoft AI del 1 de diciembre de 2026, MAI-Transcribe-2.5 admite 65 idiomas y ofrece diarización de hablantes, marcas de tiempo por palabra y priorización de hasta 10 000 palabras clave. [1]
- En la evaluación de Microsoft con 21 idiomas, MAI-Transcribe-2.5 registró una WER media del 7,45 % y un puesto medio de 1,05. Esto supone aproximadamente un 22 % menos de errores que con MAI-Transcribe-2, cuya WER media fue del 9,50 %. [1]
- OpenRouter incorporó microsoft/mai-transcribe-2.5 el 3 de diciembre de 2026 a 0,10 USD por hora e indicó que admitía 60 idiomas, frente a los 65 que figuran en la ficha técnica de Microsoft. [1][2]
- Las guías independientes de ASR de Hugging Face y Artificial Analysis señalan que la WER y la precisión de la diarización varían considerablemente según los conjuntos de datos y los métodos de evaluación. [4][5]

## Cronología

- 2026-12-01: Microsoft AI actualiza la ficha técnica de MAI-Transcribe-2.5 e indica que el modelo admite 65 idiomas y registra una WER media del 7,45 %. [1]
- 2026-12-03: OpenRouter incorpora microsoft/mai-transcribe-2.5 a 0,10 USD por hora con opciones de configuración del proveedor Azure. [2][3]

## Fuentes

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. publicado 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (consultado 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. publicado 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (consultado 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. publicado 2026-12-03. https://openrouter.ai/microsoft/ (consultado 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. publicado 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (consultado 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. publicado 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (consultado 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. publicado 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (consultado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "MAI-Transcribe-2.5." Versión ffb6a3c7, 2026-12-04. https://mimirwiki.com/es/wiki/mai-transcribe-2-5

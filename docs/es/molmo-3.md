---
title: "Molmo 3"
subtitle: "Familia de modelos de visión y lenguaje de código abierto del Allen Institute for AI que integra la localización visual en 2D y 3D y el razonamiento espacial"
canonical_url: https://mimirwiki.com/es/wiki/molmo-3
language: es
page_class: entity
revision_sha256: 9d536a60038690967909c64506d1f0c0c06f2dfc1136b56878f1b06bd4e184f2
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/molmo-3.md
  txt: https://mimirwiki.com/es/wiki/molmo-3.txt
  json: https://mimirwiki.com/es/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/es/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
  de: https://mimirwiki.com/de/wiki/molmo-3
  fr: https://mimirwiki.com/fr/wiki/molmo-3
  pt: https://mimirwiki.com/pt/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  it: https://mimirwiki.com/it/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3 es una familia de modelos abiertos de visión y lenguaje de 4.000 y 8.000 millones de parámetros que el Allen Institute for AI (Ai2) publicó el 3 de diciembre de 2026 bajo la licencia Apache 2.0. Con cabezales específicos de señalamiento y segmentación, localiza elementos visuales en 2D y 3D, estima la profundidad métrica y las normales a las superficies, realiza seguimiento en vídeo y razona sobre el espacio. También conserva la capacidad general de comprender imágenes y vídeos.

Molmo 3 es una familia de modelos abiertos de visión y lenguaje (VLM) que el Allen Institute for AI (Ai2) publicó el 3 de diciembre de 2026 bajo la licencia Apache 2.0. Combina la comprensión de la geometría de escenas en 3D, la localización visual en 2D y 3D y el razonamiento espacial y situado con la comprensión general de imágenes y vídeos. Disponible en versiones de 4.000 y 8.000 millones de parámetros (`Molmo3-4B` y `Molmo3-8B`), Molmo 3 combina un modelo de lenguaje preentrenado y un codificador visual con cabezales específicos de señalamiento y segmentación para generar salidas estructuradas en JSON con coordenadas, profundidad métrica, normales a las superficies, máscaras de segmentación y cajas delimitadoras en 3D. Su publicación fue la cuarta y última entrega del programa de investigación abierta Beyond the Model de Ai2.

**También conocido como:** Molmo3, Molmo3-4B, Molmo3-8B

## Datos clave

- **Desarrollador:** Allen Institute for AI (Ai2) [1]
- **Fecha de publicación:** 2026-12-03 [1]
- **Tamaños de los modelos:** Molmo3-4B y Molmo3-8B [4]
- **Licencia:** Apache 2.0 [5]
- **Idioma principal:** Inglés [5]

## Datos básicos

- **Desarrollador:** Allen Institute for AI (Ai2) y colaboradores universitarios [5]
- **Fecha de publicación:** 2026-12-03 [1]
- **Familia de modelos:** Modelo de visión y lenguaje (VLM) [1]
- **Versiones de pesos publicadas:** Molmo3-4B, Molmo3-8B [4]
- **Entradas:** Texto, una o varias imágenes, vídeo, puntos y un mapa de profundidad opcional [5]
- **Salidas con referencia espacial:** Puntos en 2D y 3D, máscaras, profundidad, normales a las superficies, trayectorias y cajas delimitadoras en 3D [5]
- **Idioma:** Inglés [5]
- **Licencia:** Apache 2.0 [5]
- **Distribución:** Hugging Face, GitHub, vLLM, Ollama [5]

## Descripción general de Molmo 3 y alcance de su lanzamiento

El Allen Institute for AI (Ai2) anunció Molmo 3 el 3 de diciembre de 2026 como la última entrega de Beyond the Model, su serie de investigación abierta de cuatro partes.[1] Investigadores de Ai2 desarrollaron Molmo 3 en colaboración con la Universidad Nacional de Seúl, Georgia Tech, la Universidad de Washington, la Universidad de Illinois en Urbana-Champaign (UIUC), Thinking Machines Lab, la Universidad Johns Hopkins y la Universidad de Carolina del Norte en Chapel Hill. Molmo 3 integra la percepción geométrica en 3D con las capacidades generales de Molmo 2 para comprender imágenes individuales, conjuntos de imágenes y vídeos.[3][5]

Ai2 publicó dos tamaños de modelo bajo la licencia Apache 2.0, `allenai/Molmo3-4B` y `allenai/Molmo3-8B`, junto con un informe técnico, configuraciones públicas de los modelos, compatibilidad con vLLM y una versión para la biblioteca de Ollama (`molmo3`).[2][3][4][5][6][7][8]

## Salidas de señalamiento, segmentación y localización en 3D de Molmo 3

Molmo 3 incorpora a un modelo de lenguaje preentrenado y a un codificador visual cabezales específicos de señalamiento y segmentación que se entrenaron en dos etapas. La primera utilizó únicamente imágenes y la segunda, imágenes individuales, conjuntos de imágenes y vídeos.[5] Además de generar coordenadas sin estructurar en texto, `processor.decode` combina las etiquetas XML generadas (como `<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>` y `<box3d>`) con las salidas de los cabezales para producir JSON estructurado con puntuaciones de confianza y coordenadas.[5]

| Tipo (`type`) de localización visual | Campos de la salida estructurada |
| --- | --- |
| `points` | Índice de imagen (`mm_ix`), coordenadas `x` e `y` en píxeles y coordenadas normalizadas `x_norm` e `y_norm` |
| `points_3d` | `mm_ix`, `x`, `y` y profundidad métrica (`depth`) en metros |
| `points_normal` | `mm_ix`, `x`, `y` y vector normal a la superficie en coordenadas de la cámara (`nx`, `ny`, `nz`) |
| `segmentation` | Máscaras (`masks`) en formato RLE de COCO e índices de imagen (`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation` y centro en 3D (`center`) en el sistema de referencia de la cámara |
| `video_points` / `video_tracks` | Marca de tiempo (`time`, en segundos), `object_id`, `x`, `y` |
| `camera_intrinsics` | Campo de visión horizontal y vertical (`hfov`, `vfov`) en grados |

Molmo 3 también acepta puntos con referencia espacial como entrada mediante `processor.encode_document` para responder consultas espaciales específicas, como estimar la profundidad en un punto, señalar dónde se puede realizar una acción o dar instrucciones de movimiento paso a paso (`DoPoints`).[5]

## Evaluaciones de Molmo 3 publicadas por su desarrollador

En su anuncio del 3 de diciembre de 2026, Ai2 informó de que Molmo 3 superó a modelos cerrados como Gemini 4 Argon y GPT-6 Astra en las tareas evaluadas de predicción de profundidad y de normales a las superficies a partir de puntos.[1] Ai2 también destacó la robótica, la realidad aumentada y la reconstrucción en 3D como ámbitos de aplicación que requieren localizar objetos en el espacio tridimensional y seguir puntos entre distintas perspectivas de cámara, incluidos los puntos ocultos.[1]

Estas comparaciones se basan en las baterías de pruebas y las condiciones de evaluación de Ai2 descritas en la publicación de lanzamiento y en el informe técnico.[1][3]

## Limitaciones de Molmo 3 y aspectos pendientes de confirmación

Las fichas de `Molmo3-4B` y `Molmo3-8B` indican que el inglés es el idioma compatible y que Molmo 3 se entrenó con conjuntos de datos de terceros de acceso público y con nuevos conjuntos de datos de Ai2 cuya publicación está prevista.[4][5]

Al 4 de diciembre de 2026, siguen pendientes de confirmación las reproducciones independientes de las pruebas por terceros, el rendimiento del modelo al generalizar a situaciones reales fuera de las tareas evaluadas por Ai2 y los calendarios exactos de publicación de todos los conjuntos de datos de entrenamiento y los materiales de código asociados.[1][5]

## Preguntas frecuentes

### ¿Qué es Molmo 3?

Molmo 3 es una familia de modelos abiertos de visión y lenguaje de 4.000 y 8.000 millones de parámetros que el Allen Institute for AI (Ai2) publicó el 3 de diciembre de 2026 bajo la licencia Apache 2.0. Está diseñada para la localización visual en 2D y 3D, la estimación de la geometría de escenas y el razonamiento espacial. [1][4][5]

### ¿Qué salidas generan los cabezales de señalamiento y estimación en 3D de Molmo 3?

Mediante cabezales específicos de señalamiento y segmentación, Molmo 3 genera JSON estructurado con puntos en 2D expresados en píxeles y en coordenadas normalizadas, profundidad métrica en metros, vectores normales a las superficies, máscaras de segmentación en formato RLE de COCO, trayectorias en vídeo, campo de visión de la cámara y cajas delimitadoras en 3D. [5]

### ¿En qué tamaños está disponible Molmo 3 y bajo qué licencia?

Ai2 publicó Molmo3-4B y Molmo3-8B en Hugging Face bajo la licencia Apache 2.0, con compatibilidad con vLLM y distribución en Ollama. [4][5][8]

### ¿Puede Molmo 3 recibir coordenadas como entrada además de generarlas?

Sí. Se pueden introducir puntos en píxeles o en coordenadas normalizadas mediante `processor.encode_document` para consultar ubicaciones concretas, por ejemplo, para obtener la profundidad métrica en determinados puntos. [5]

## Frases citables

- El Allen Institute for AI (Ai2) publicó Molmo 3 en versiones de 4.000 y 8.000 millones de parámetros bajo la licencia Apache 2.0 el 3 de diciembre de 2026. [1][4][5]
- Molmo 3 utiliza cabezales específicos de señalamiento y segmentación para generar JSON estructurado con puntos en 2D y 3D, profundidad métrica, normales a las superficies, máscaras en formato RLE de COCO, trayectorias en vídeo y cajas delimitadoras en 3D. [5]
- Molmo 3 se entrenó en dos etapas, primero solo con imágenes y después con imágenes individuales, conjuntos de imágenes y vídeos. El modelo admite el inglés. [5]
- Según las evaluaciones publicadas por Ai2, Molmo 3 superó a Gemini 4 Argon y GPT-6 Astra en la predicción de profundidad y de normales a las superficies a partir de puntos. [1]
- Molmo 3 se distribuye a través de Hugging Face, la integración con vLLM y la biblioteca de modelos de Ollama. [2][5][8]

## Cronología

- 2026-12-03: Ai2 publica Molmo 3 (Molmo3-4B y Molmo3-8B) bajo la licencia Apache 2.0 como última entrega de su serie de investigación abierta Beyond the Model. [1][4][5]

## Fuentes

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). publicado 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (consultado 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (consultado 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. publicado 2026-12. https://allenai.org/papers/molmo3 (consultado 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (consultado 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (consultado 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (consultado 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (consultado 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (consultado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Molmo 3." Versión 9d536a60, 2026-12-04. https://mimirwiki.com/es/wiki/molmo-3

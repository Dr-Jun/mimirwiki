---
title: "DeepSeek-V4.1-Flash"
subtitle: "Modelo multimodal de mezcla de expertos de DeepSeek con pesos abiertos, 552 mil millones de parámetros base y 196 mil millones de parámetros Engram"
canonical_url: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
language: es
page_class: entity
revision_sha256: 46d58095a15529d7e8864bd5007a1de250b75acc77cbc4444b5ff2f282c87136
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> DeepSeek publicó DeepSeek-V4.1-Flash, un modelo multimodal de mezcla de expertos (MoE) con pesos abiertos bajo licencia MIT, el 10 de septiembre de 2026. El informe técnico (arXiv:2609.19969) se publicó el 17 de septiembre y la actualización 1017, el 17 de octubre de 2026. Su nombre en la API es deepseek-flash. La arquitectura asimétrica de codificador y decodificador causales combina 552 mil millones de parámetros base (8 mil millones activos en la entrada y 16 mil millones en la salida) y 196 mil millones de Engram (748 mil millones en total), con una ventana de contexto de un millón de tokens. El 3 de diciembre de 2026, Axel Labs demostró que los pesos de la versión 1017 podían ejecutarse con una sola RTX 4090 de 24 GB y 468,1 GiB de RAM de servidor.

DeepSeek-V4.1-Flash es un modelo multimodal de mezcla de expertos (MoE) con pesos abiertos que DeepSeek publicó el 10 de septiembre de 2026 bajo la licencia MIT.

**También conocido como:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Datos clave

- **Desarrollador:** DeepSeek [1]
- **Lanzamiento inicial:** 10 de septiembre de 2026 (actualización 1017: 17 de octubre de 2026) [1]
- **Arquitectura:** MoE asimétrica de codificador y decodificador causales con Engram [1]
- **Número de parámetros:** 552 mil millones de parámetros base y 196 mil millones de Engram (748 mil millones en total) [2]
- **Parámetros activos:** 8 mil millones para la entrada y 16 mil millones para la salida [1]
- **Licencia / contexto:** Licencia MIT / hasta un millón de tokens [3]

## Datos básicos

- **Categoría:** Modelo de lenguaje multimodal de mezcla de expertos (MoE) [1]
- **Licencia:** MIT (pesos abiertos) [3]
- **Informe técnico:** arXiv:2609.19969 (17 de septiembre de 2026) [2]
- **Nombre del modelo en la API:** deepseek-flash [5]
- **Versión actualizada de los pesos:** DeepSeek-V4.1-Flash-1017 (17 de octubre de 2026) [4]
- **Demostración de diciembre de 2026:** Axel Labs: una RTX 4090 y 468,1 GiB de RAM del servidor [7]

## Arquitectura MoE asimétrica y desglose de parámetros

El 10 de septiembre de 2026, DeepSeek presentó DeepSeek-V4.1-Flash como el modelo más pequeño de su nueva familia de arquitecturas multimodales con comprensión visual nativa. El informe técnico correspondiente se publicó el 17 de septiembre de 2026 (arXiv:2609.19969).[1][2]

El modelo utiliza un diseño asimétrico de mezcla de expertos (MoE) con codificador y decodificador causales. Activa 8 mil millones de parámetros para procesar la entrada y 16 mil millones para generar la salida, a la vez que reduce los requisitos de memoria de la caché de claves y valores (caché KV).[1] El informe técnico distingue **552 mil millones de parámetros de la red base** y **196 mil millones de parámetros Engram** (748 mil millones en total). La ventana de contexto máxima es de un millón de tokens.[2]

## Pesos abiertos, actualización 1017 y acceso a la API

DeepSeek publicó los pesos iniciales de DeepSeek-V4.1-Flash en Hugging Face bajo la licencia MIT.[3] El 17 de octubre de 2026, la empresa publicó una versión actualizada de los pesos, `DeepSeek-V4.1-Flash-1017`, junto con la documentación de la API, en la que figura `deepseek-flash` como nombre del modelo alojado.[4][5][6] El despliegue en infraestructura propia con los pesos abiertos y el acceso a través de la API alojada por DeepSeek son dos vías de despliegue distintas.[4][5]

## Demostración del 3 de diciembre de 2026 en un servidor con una sola RTX 4090

DeepSeek-V4.1-Flash volvió a aparecer en los titulares de la prensa especializada a principios de diciembre de 2026, tras la publicación, el 3 de diciembre, de una demostración de Axel Labs. La empresa ejecutó `deepseek-ai/DeepSeek-V4.1-Flash-1017` (748 mil millones de parámetros en total, con la precisión original FP8 + MXFP4 y sin volver a cuantizar los pesos) en una sola GPU NVIDIA GeForce RTX 4090 de 24 GB, junto con una CPU de servidor AMD EPYC 9534.[7]

Axel Labs informó de un uso de 468,1 GiB de memoria RAM residente del servidor con su motor Axel Engine. En una ejecución registrada, el sistema generó 6862 tokens de salida en 91,61 segundos (78,76 tokens por segundo durante la decodificación y 74,91 tokens por segundo de extremo a extremo, incluidos los 4,50 segundos hasta el primer token) para una única consulta de chat sin activar el modo de razonamiento.[7]

## Alcance de la demostración y afirmaciones sin verificar

El rendimiento declarado en la demostración de Axel Labs corresponde a esa CPU de servidor, al uso de 468,1 GiB de RAM del servidor y a las condiciones de la prueba, que se realizó con una sola solicitud y una consulta concreta.[7] Al 5 de diciembre de 2026, seguía sin verificarse que terceros independientes hubieran reproducido el resultado o que pudiera alcanzarse un rendimiento equivalente en ordenadores de sobremesa de consumo convencionales.

## Preguntas frecuentes

### ¿Por qué se atribuyen a DeepSeek-V4.1-Flash tanto 552 mil millones como 748 mil millones de parámetros?

El informe técnico de DeepSeek distingue 552 mil millones de parámetros base de la arquitectura MoE (8 mil millones activos en la entrada y 16 mil millones en la salida) y 196 mil millones de parámetros Engram. La suma de ambos componentes es de 748 mil millones. [1][2][7]

### ¿Es DeepSeek-V4.1-Flash de código abierto y cómo se accede a través de la API?

DeepSeek publicó los pesos originales y los de la versión 1017 en Hugging Face bajo la licencia MIT. En la API alojada, se accede al modelo con el nombre deepseek-flash. [3][4][5]

### ¿Significa la demostración de Axel Labs de diciembre de 2026 que DeepSeek-V4.1-Flash funciona en un PC convencional para videojuegos?

No. La demostración utilizó una sola GPU RTX 4090 de 24 GB, junto con una CPU de servidor AMD EPYC 9534 y 468,1 GiB de RAM residente del servidor, una cantidad muy superior a la habitual en un PC de consumo. [7]

### ¿Qué cambió en DeepSeek-V4.1-Flash-1017?

DeepSeek-V4.1-Flash-1017 es una versión actualizada de los pesos que se publicó en Hugging Face el 17 de octubre de 2026, junto con las notas de la versión actualizadas de la API de DeepSeek. [4][5][6]

## Frases citables

- DeepSeek publicó DeepSeek-V4.1-Flash el 10 de septiembre de 2026 bajo la licencia MIT, con comprensión visual nativa y una arquitectura MoE asimétrica de codificador y decodificador causales. [1][3]
- El informe técnico arXiv:2609.19969 distingue 552 mil millones de parámetros base (8 mil millones activos en la entrada y 16 mil millones en la salida) y 196 mil millones de parámetros Engram (748 mil millones en total), con una ventana de contexto de un millón de tokens. [1][2]
- DeepSeek publicó los pesos actualizados de DeepSeek-V4.1-Flash-1017 el 17 de octubre de 2026 y utiliza el nombre de modelo deepseek-flash para el acceso a través de su API alojada. [4][5][6]
- El 3 de diciembre de 2026, Axel Labs demostró la ejecución de los pesos de 748 mil millones de parámetros en FP8 + MXFP4 con una sola RTX 4090 de 24 GB y una CPU AMD EPYC 9534, con un uso de 468,1 GiB de RAM residente del servidor. [7]

## Cronología

- 2026-09-10: DeepSeek anuncia DeepSeek-V4.1-Flash, un modelo multimodal de mezcla de expertos (MoE) con pesos bajo licencia MIT. [1][3]
- 2026-09-17: DeepSeek presenta el informe técnico arXiv:2609.19969, que detalla los 552 mil millones de parámetros base, los 196 mil millones de parámetros Engram y la ventana de contexto de un millón de tokens. [2]
- 2026-10-17: DeepSeek publica los pesos de DeepSeek-V4.1-Flash-1017 y actualiza la documentación de la API para deepseek-flash. [4][5][6]
- 2026-12-03: Axel Labs demuestra la ejecución de DeepSeek-V4.1-Flash-1017 (748 mil millones de parámetros) con una sola RTX 4090 de 24 GB, una CPU AMD EPYC 9534 y 468,1 GiB de RAM del servidor. [7]

## Fuentes

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. publicado 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (consultado 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publicado 2026-09-17. https://arxiv.org/html/2609.19969 (consultado 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. publicado 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (consultado 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. publicado 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (consultado 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. publicado 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (consultado 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. publicado 2026-10-17. https://api-docs.deepseek.com/updates/ (consultado 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. publicado 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (consultado 2026-12-05; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek-V4.1-Flash." Versión 46d58095, 2026-12-05. https://mimirwiki.com/es/wiki/deepseek-v4-1-flash

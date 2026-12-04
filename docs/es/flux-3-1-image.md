---
title: "FLUX 3.1 Image"
subtitle: "Modelo de generación de imágenes a partir de texto y de edición de imágenes desarrollado por Black Forest Labs"
canonical_url: https://mimirwiki.com/es/wiki/flux-3-1-image
language: es
page_class: entity
revision_sha256: 48e19de7e1966bf7a1deae27b0c632a0700dc0c27a5c0de5621ef4f71b5fe866
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/es/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/es/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/es/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
  de: https://mimirwiki.com/de/wiki/flux-3-1-image
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-image
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  it: https://mimirwiki.com/it/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Image es un modelo de generación y edición de imágenes lanzado por Black Forest Labs el 3 de diciembre de 2026. Admite resoluciones de 1K (1 MP) a 4K (16 MP), hasta 10 imágenes de referencia, máscaras de edición pintadas y hasta 32 cuadros delimitadores. El precio por imagen depende de la resolución y del modo, Fast o Quality.

FLUX 3.1 Image es un modelo de generación y edición de imágenes mediante instrucciones de texto desarrollado por Black Forest Labs (BFL) y anunciado el 3 de diciembre de 2026. Permite generar y editar imágenes con resoluciones de hasta 4K (16 megapíxeles), admite hasta 10 imágenes de referencia y ofrece controles de edición como instrucciones escritas, máscaras pintadas en blanco y negro y cuadros delimitadores estructurados. El modelo se ofrece en dos modos, Fast y Quality, a través de Image Studio de Black Forest Labs, la API de BFL y pasarelas de terceros como OpenRouter y Vercel AI Gateway.

**También conocido como:** FLUX 3.1, flux-3.1-image

## Datos clave

- **Desarrollador:** Black Forest Labs [1]
- **Fecha del anuncio:** 2026-12-03 [1]
- **Resolución máxima:** 4K (16 megapíxeles) [1]
- **Máximo de imágenes de referencia:** 10 imágenes de entrada [3]
- **Precio base de la API en 1K:** 0,015 USD (Fast) / 0,030 USD (Quality) (al 2026-12-04) [2]

## Datos básicos

- **Desarrollador:** Black Forest Labs [1]
- **Fecha de lanzamiento:** 2026-12-03 [1]
- **Tipo de modelo:** Modelo de generación y edición de imágenes [1]
- **Punto de acceso de la API:** POST /v1/flux-3.1-image [5]
- **Modos:** Fast y Quality [2]
- **Niveles de resolución:** 6 niveles: 1K, 1,5K, 2K, 2,5K, 3,5K y 4K [2]
- **Controles de edición:** Instrucciones, máscara pintada y cuadros delimitadores [4]
- **Imágenes de referencia:** Hasta 10 imágenes [3]
- **Disponibilidad:** Image Studio, API de BFL, OpenRouter y Vercel [1]

## Descripción general y capacidades de FLUX 3.1 Image

Black Forest Labs presentó FLUX 3.1 Image el 3 de diciembre de 2026 para generar imágenes a partir de texto y editarlas con varias imágenes de referencia.[1] El modelo genera y edita imágenes en seis niveles de resolución, desde 1K (1 megapíxel) hasta 4K (16 megapíxeles). También admite resoluciones predefinidas para fotogramas de vídeo (de `hd` a `uhd`) y dimensiones exactas en píxeles que no tienen que ser múltiplos de 16.[2][3]

La documentación de Black Forest Labs indica que el modelo admite hasta 10 imágenes de referencia en una sola solicitud, códigos hexadecimales para cambiar colores, edición y traducción de texto dentro de las imágenes y una función opcional de consulta de fuentes web (`grounding`) para sujetos identificados por su nombre, lugares emblemáticos y especies.[1][3] En el anuncio de lanzamiento, Black Forest Labs afirmó que FLUX 3.1 Image genera imágenes de 1 MP en 3 segundos y de 16 MP en menos de 15 segundos, e informó de que el modelo se situó 14 puestos por encima de FLUX 3 Image en clasificaciones Elo de terceros.[1]

## Controles de edición de FLUX 3.1 Image: máscaras y cuadros delimitadores

FLUX 3.1 Image ofrece tres mecanismos principales para controlar la edición: instrucciones de texto sin máscara, máscaras pintadas en blanco y negro y cuadros delimitadores estructurados.[4] Si se asigna `match_first_image` a `resolution` y `aspect_ratio`, se conservan las dimensiones de la imagen de entrada principal.[4]

| Control | Parámetro | Comportamiento |
| --- | --- | --- |
| Edición por instrucciones | `prompt` | Modifica, añade o cambia el estilo de los elementos, conserva las zonas que quedan fuera de la edición y evita recortar las sombras proyectadas o las partes salientes |
| Máscara pintada | `mask` | El negro (`0`) conserva exactamente los píxeles de `images[0]`, el blanco (`255`) permite modificarlos y los valores de gris definen una mezcla alfa lineal entre los píxeles originales y los editados |
| Cuadros delimitadores | `bounding_boxes` | Admite de 1 a 32 cuadros normalizados `[y_min, x_min, y_max, x_max]` a los que se hace referencia en las instrucciones para colocar, conservar, mover, redimensionar, sustituir o eliminar objetos |

Al editar una imagen existente con `bounding_boxes`, se especifican `from`, `src_bbox` y `tgt_bbox` en la solicitud para fijar, reubicar, sustituir o eliminar objetos. Si `tgt_bbox` se establece en `null`, se elimina el objeto y se rellena el fondo.[6]

## Modos de FLUX 3.1 Image y precios de la API

FLUX 3.1 Image funciona en dos modos con las mismas funciones: Fast, para flujos de trabajo de gran volumen, y Quality, orientado a la tipografía, los detalles finos y la coherencia al usar varias referencias.[1][2] Al 4 de diciembre de 2026, Black Forest Labs publica tarifas fijas por imagen según el modo y el nivel de resolución. Las imágenes de referencia están incluidas y se aplica un descuento promocional del 50 % hasta el 17 de diciembre de 2026.[2]

| Nivel de resolución | Fast: tarifa estándar (promoción hasta el 17 de diciembre) | Quality: tarifa estándar (promoción hasta el 17 de diciembre) |
| --- | --- | --- |
| 1K | 0,015 USD (0,0075 USD) | 0,030 USD (0,015 USD) |
| 1,5K | 0,024 USD (0,012 USD) | 0,042 USD (0,021 USD) |
| 2K | 0,040 USD (0,020 USD) | 0,060 USD (0,030 USD) |
| 2,5K | 0,066 USD (0,033 USD) | 0,130 USD (0,065 USD) |
| 3,5K | 0,089 USD (0,0445 USD) | 0,203 USD (0,1015 USD) |
| 4K | 0,110 USD (0,055 USD) | 0,280 USD (0,140 USD) |

Las solicitudes a la API de BFL (`POST https://api.bfl.ai/v1/flux-3.1-image`) se procesan de forma asíncrona. Los clientes consultan periódicamente la URL devuelta en `polling_url` hasta que el estado pasa a `Ready` y descargan el resultado desde la URL firmada de `result.sample`, que caduca al cabo de una hora.[3][5]

## Disponibilidad de FLUX 3.1 Image a través de terceros y cuestiones pendientes

Además de Image Studio y la API directa de Black Forest Labs, FLUX 3.1 Image se distribuye a través de pasarelas de API de terceros. Los modos disponibles y las tarifas varían según el proveedor.[1][7][8] Al 4 de diciembre de 2026, OpenRouter ofrece `black-forest-labs/flux-3-1-image` en los modos `low` (Fast) y `high` (Quality, predeterminado), desde 0,0075 USD por imagen. Vercel AI Gateway ofrece `bfl/flux-3.1-image` en modo Quality a 0,01 USD por imagen.[7][8]

Black Forest Labs también indica que los clientes empresariales pueden obtener licencias de los pesos de FLUX para el ajuste fino y el despliegue en infraestructura propia.[1] Al 4 de diciembre de 2026, no se han publicado pruebas comparativas independientes de la latencia en condiciones reales con distintos proveedores y estados de la cola, verificaciones independientes de que se conservan los píxeles fuera de la máscara ni las condiciones contractuales específicas de las licencias de pesos para el despliegue en infraestructura propia.[1][4]

## Preguntas frecuentes

### ¿Qué es FLUX 3.1 Image?

FLUX 3.1 Image es un modelo de generación de imágenes a partir de texto y de edición de imágenes lanzado por Black Forest Labs el 3 de diciembre de 2026. Admite resoluciones de hasta 4K, hasta 10 imágenes de referencia, máscaras pintadas y cuadros delimitadores. [1][3]

### ¿En qué se diferencian los modos Fast y Quality de FLUX 3.1 Image?

Ambos modos ofrecen las mismas funciones de edición y generación. Fast tiene un precio menor y está pensado para tareas de gran volumen (tarifa estándar de 0,015 USD en 1K). Quality está orientado a la tipografía, los detalles finos y la coherencia al usar varias referencias (tarifa estándar de 0,030 USD en 1K). [1][2]

### ¿Cómo funciona la edición con máscaras en FLUX 3.1 Image?

Los desarrolladores proporcionan una máscara en blanco y negro con la misma relación de aspecto que la primera imagen de entrada. En las zonas negras (0) se conservan exactamente los píxeles de la imagen original, en las blancas (255) se permite editarlos y los valores de gris mezclan linealmente los píxeles originales y los editados. [4]

### ¿Cuántos cuadros delimitadores e imágenes de referencia admite FLUX 3.1 Image?

Según la documentación de Black Forest Labs, FLUX 3.1 Image admite hasta 10 imágenes de referencia y entre 1 y 32 cuadros delimitadores estructurados por solicitud. [3][6]

## Frases citables

- Black Forest Labs anunció FLUX 3.1 Image el 3 de diciembre de 2026 a través de Image Studio y de la API de BFL. [1]
- FLUX 3.1 Image admite seis niveles de resolución de salida, desde 1K (1 MP) hasta 4K (16 MP), y acepta hasta 10 imágenes de referencia. [2][3][7]
- En la edición con máscaras pintadas de FLUX 3.1 Image, el negro (0) conserva exactamente los píxeles de images[0], el blanco (255) permite modificarlos y los valores de gris definen una mezcla alfa lineal entre los píxeles originales y los editados. [4]
- FLUX 3.1 Image admite de 1 a 32 entradas estructuradas en bounding_boxes para definir la disposición de los elementos y editar objetos. [6]
- Al 4 de diciembre de 2026, Black Forest Labs publica tarifas estándar de la API en 1K de 0,015 USD por imagen en modo Fast y de 0,030 USD en modo Quality, con un descuento del 50 % hasta el 17 de diciembre de 2026. [1][2]

## Cronología

- 2026-12-03: Black Forest Labs anuncia FLUX 3.1 Image en Image Studio y en la API de BFL, y OpenRouter incorpora el modelo a su catálogo. [1][7]
- 2026-12-04: Black Forest Labs publica tarifas promocionales de la API con un descuento del 50 % hasta el 17 de diciembre de 2026. El modelo también está disponible en OpenRouter y Vercel AI Gateway. [2][7][8]

## Fuentes

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. publicado 2026-12-03. https://bfl.ai/blog/flux-3-1 (consultado 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (consultado 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (consultado 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (consultado 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (consultado 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (consultado 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (consultado 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (consultado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "FLUX 3.1 Image." Versión 48e19de7, 2026-12-04. https://mimirwiki.com/es/wiki/flux-3-1-image

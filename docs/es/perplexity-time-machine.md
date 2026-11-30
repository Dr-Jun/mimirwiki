---
title: "Perplexity Time Machine"
subtitle: "Función de búsqueda web y recuperación de copias históricas con fecha de corte en las API de búsqueda y de contexto de Perplexity"
canonical_url: https://mimirwiki.com/es/wiki/perplexity-time-machine
language: es
page_class: concept
revision_sha256: f8a02c4a226ee3026f35d599f85e6f214470edaee94e53c8b34c8caaea997682
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/es/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/es/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/es/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> Con `snapshot_as_of`, las solicitudes `POST /search` y `POST /v1/context` permiten buscar en la web y consultar copias guardadas sin incorporar información posterior a la fecha de corte. El parámetro acepta marcas de tiempo RFC 3339 de hasta 365 días de antigüedad y rechaza fechas futuras. En los niveles de uso del 1 al 5, cada API tiene una cuota propia de 50 solicitudes de Time Machine en total.

Perplexity Time Machine es una función de las API de búsqueda y de contexto de Perplexity que utiliza el parámetro `snapshot_as_of` para buscar y recuperar páginas web exclusivamente a partir de copias guardadas en el momento indicado o antes.

**También conocido como:** Time Machine (API de Perplexity), snapshot_as_of

## Datos clave

- **Parámetro principal:** `snapshot_as_of` (marca de tiempo RFC 3339 con zona horaria) (al 2026-11-30) [1]
- **Intervalo temporal admitido:** Hasta 365 días antes de la solicitud. Las marcas de tiempo futuras se rechazan con un error HTTP 400. (al 2026-11-30) [1]
- **Puntos de acceso compatibles:** API de búsqueda (`POST /search`), API de contexto (`POST /v1/context`) y filtros `web_search` y `fetch_url` de la API de agentes (al 2026-11-30) [1]
- **Límite de uso (niveles del 1 al 5):** 50 solicitudes de Time Machine en total a la API de búsqueda y 50 a la API de contexto (HTTP 429 al superar el límite) (al 2026-11-30) [1]

## Datos básicos

- **Proveedor:** Perplexity AI [1]
- **Nombre del parámetro:** `snapshot_as_of` [1]
- **Formato de la marca de tiempo:** RFC 3339 con zona horaria (`datetime` en Python y `Date` en TypeScript) [1]
- **Versiones mínimas de los SDK:** `perplexityai` >= 0.50.0 (Python) y `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **Antigüedad máxima:** 365 días antes de la fecha de la solicitud [1]
- **Tarifas base de las API:** API de búsqueda: 5,00 USD por cada 1000 solicitudes (1,00 USD con Fast Search). La API de contexto se factura por cada URL con estado `ok` o `not_modified`. [3]

## Funcionamiento de `snapshot_as_of` en Perplexity Time Machine

**Perplexity Time Machine** añade a `POST /search` y `POST /v1/context` el parámetro de corte `snapshot_as_of`. Así, aplicaciones como la evaluación de agentes y la validación retrospectiva de pronósticos pueden consultar únicamente la información que se podía conocer en un momento anterior [1][6][7]. Cada vez que Perplexity indexa una página web, guarda una copia con la fecha y hora en que se guardó. Cuando se proporciona `snapshot_as_of`, Perplexity compara el corte con la **fecha y hora de guardado de la copia**, con independencia de las fechas que figuren en la página, y devuelve la copia más reciente guardada en ese momento o antes [1].

`snapshot_as_of` acepta una marca de tiempo **RFC 3339** con zona horaria (por ejemplo, `2026-11-01T00:00:00Z`). Las marcas de tiempo futuras y las de más de **365 días** de antigüedad se rechazan con HTTP 400 (`invalid_request`). Las respuestas de búsqueda omiten el campo `last_updated` [1]. Los SDK oficiales admiten este parámetro a partir de la versión **0.50.0** de `perplexityai` para Python (`datetime` con zona horaria) y de la versión **0.45.0** de `@perplexity-ai/perplexity_ai` para TypeScript (`Date`). El mismo parámetro está disponible en los filtros de las herramientas `web_search` y `fetch_url` de la API de agentes [1].

## Búsqueda y recuperación en dos pasos con las API de Perplexity Time Machine

Perplexity utiliza dos puntos de acceso, uno para buscar páginas con un corte temporal y otro para recuperar su contenido completo [1][4][5]. - **API de búsqueda (`POST /search`)**. Devuelve resultados ordenados por relevancia cuyos campos `title`, `snippet` y `date` proceden de la copia guardada en el momento indicado por `snapshot_as_of` o antes [1][6]. `snapshot_as_of` es compatible con `search_domain_filter` y `search_language_filter`. Es incompatible con `search_recency_filter`, los filtros de fecha estándar y la búsqueda de personas (`search_type: "people"`) [1]. Las páginas sin una copia que cumpla el corte se omiten, por lo que la respuesta puede contener menos de `max_results` resultados o incluso ninguno [1]. - **API de contexto (`POST /v1/context`)**. Acepta entre 1 y 50 URL y el mismo corte `snapshot_as_of`. Devuelve el contenido completo de las páginas en los formatos solicitados en `formats` (`markdown` por defecto, con `html`, `links` y fragmentos destacados de la consulta mediante `highlights` como opciones), junto con un objeto de estado por URL [1][2][7]. Si una URL devuelta por la API de búsqueda carece de una copia recuperable para ese corte, la API de contexto devuelve `status.type: "no_content"` para esa URL y procesa el resto del lote. Quien realiza la solicitud puede filtrar los resultados mediante `status.type === "ok"` [1][7].

## Cuotas de Perplexity Time Machine y facturación de las API

Perplexity aplica a las llamadas de Time Machine cuotas propias, independientes de los límites generales de frecuencia de las API de búsqueda y de contexto [1]. En los **niveles de uso del 1 al 5**, cada cuenta puede realizar **50 solicitudes de Time Machine en total** a la API de búsqueda y **50 solicitudes de Time Machine en total** a la API de contexto. Cada solicitud consume una unidad aunque incluya varias consultas o URL. Al superar el límite, la API devuelve HTTP `429`, salvo que se haya acordado un límite superior con el equipo comercial de Perplexity [1].

Según las tarifas publicadas por Perplexity, las solicitudes estándar a la **API de búsqueda** se facturan a **5,00 USD por cada 1000 solicitudes correctas** (0,005 USD por solicitud, que puede incluir hasta cinco consultas en un único arreglo). Fast Search cuesta 1,00 USD por cada 1000 solicitudes. La **API de contexto** factura cada URL devuelta con estado `ok` o `not_modified`. Los tokens empleados en la evaluación opcional con `criteria` se facturan a las tarifas de entrada de la API Decisions [3].

## Cobertura de Perplexity Time Machine y detalles sin confirmar

Time Machine utiliza las copias que Perplexity guarda al rastrear páginas para su índice web. Por ello, la disponibilidad de una copia depende de que Perplexity haya archivado la URL en el momento indicado por `snapshot_as_of` o antes [1]. A **30 de noviembre de 2026**, la documentación para desarrolladores de Perplexity no publica datos sobre la densidad de las copias históricas conservadas por dominio ni resultados de pruebas comparativas reproducidas por terceros independientes sobre la prevención de filtraciones de información posterior al corte [1][2].

## Preguntas frecuentes

### ¿Hasta qué fecha puede retroceder Perplexity Time Machine en una búsqueda?

Perplexity Time Machine acepta marcas de tiempo RFC 3339 de hasta 365 días antes de la fecha de la solicitud. Las marcas de tiempo futuras y las de más de 365 días de antigüedad se rechazan con HTTP 400. [1]

### ¿Qué diferencia hay entre usar Time Machine en la API de búsqueda y en la API de contexto?

La API de búsqueda (`POST /search`) encuentra resultados ordenados por relevancia y muestra fragmentos correspondientes al corte `snapshot_as_of`. La API de contexto (`POST /v1/context`) usa ese mismo corte para recuperar el contenido guardado de las URL en los formatos solicitados (Markdown, HTML, enlaces o fragmentos destacados). [1][2][7]

### ¿Qué filtros son incompatibles con `snapshot_as_of`?

En la API de búsqueda, `snapshot_as_of` es incompatible con `search_recency_filter`, los filtros de fecha y la búsqueda de personas (`search_type: "people"`). Es compatible con `search_domain_filter` y `search_language_filter`. [1]

### ¿Qué sucede si una página carece de una copia guardada para el momento solicitado?

La API de búsqueda omite las páginas sin una copia válida para el corte, por lo que puede devolver menos de `max_results` resultados. La API de contexto devuelve `status.type: "no_content"` para cada URL sin una copia guardada. [1][7]

## Frases citables

- Perplexity Time Machine utiliza `snapshot_as_of`, una marca de tiempo de corte conforme a RFC 3339, en `POST /search` y `POST /v1/context` para recuperar páginas web exclusivamente a partir de copias guardadas en el momento indicado o antes. [1][6][7]
- El parámetro `snapshot_as_of` rechaza las marcas de tiempo futuras y permite retroceder hasta 365 días antes de la fecha de la solicitud. [1]
- En los niveles de uso del 1 al 5 de Perplexity, Time Machine admite un máximo de 50 solicitudes en total a cada API, con cuotas independientes para la API de búsqueda y la API de contexto. Al superar la cuota, la API devuelve HTTP 429. [1]
- Los SDK oficiales admiten `snapshot_as_of` a partir de la versión 0.50.0 de `perplexityai` para Python y de la versión 0.45.0 de `@perplexity-ai/perplexity_ai` para TypeScript. [1]

## Cronología

- 2026-11: Perplexity publica la documentación de Time Machine sobre el uso de `snapshot_as_of` en la API de búsqueda, la API de contexto y las herramientas de la API de agentes. [1]

## Fuentes

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (consultado 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (consultado 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (consultado 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (consultado 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (consultado 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (consultado 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (consultado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "Perplexity Time Machine." Versión f8a02c4a, 2026-11-30. https://mimirwiki.com/es/wiki/perplexity-time-machine

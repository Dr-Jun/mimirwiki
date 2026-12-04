---
title: "Prelude 9B"
subtitle: "Modelo de lenguaje base multilingüe de código abierto con 9.000 millones de parámetros, desarrollado por el consorcio OpenEuroLLM"
canonical_url: https://mimirwiki.com/es/wiki/prelude-9b
language: es
page_class: entity
revision_sha256: ca5afc5efe9239a17d00f359cdc5d65c40e85eee321f3f607fa44f16e4248286
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/prelude-9b.md
  txt: https://mimirwiki.com/es/wiki/prelude-9b.txt
  json: https://mimirwiki.com/es/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/es/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9B es un modelo de lenguaje base denso de código abierto con 9.095 millones de parámetros, publicado por el consorcio OpenEuroLLM bajo la licencia Apache 2.0. Se entrenó con unos 10 billones de tokens en 35 lenguas, con énfasis en las europeas, en la supercomputadora Leonardo de CINECA. Sus puntos de control, datos de entrenamiento, configuraciones y evaluaciones son públicos y sirven de base para ajustes finos posteriores.

Prelude 9B es un modelo de lenguaje base denso, exclusivamente textual, con 9.095 millones de parámetros. El consorcio OpenEuroLLM, cofinanciado por la Unión Europea, lo publicó bajo la licencia Apache 2.0. El modelo sigue de cerca la arquitectura Transformer de solo decodificador de Qwen3 y recibió el nombre en clave interno «baby». Se entrenó con aproximadamente 10 billones de tokens en 1.024 GPU de la supercomputadora Leonardo de CINECA. Se concibió como base de investigación para ajustes finos posteriores, no como asistente conversacional. La publicación incluye puntos de control del modelo, datos de las fases de calentamiento y estabilización, código de empaquetado de datos, registros de entrenamiento y resultados de pruebas comparativas.

**También conocido como:** Prelude 9B base, openeurollm/prelude-base, OpenEuroLLM Prelude

## Datos clave

- **Desarrollador:** Consorcio OpenEuroLLM [1]
- **Parámetros:** 9.095 millones (modelo denso) [4]
- **Tokens de entrenamiento:** Aproximadamente 10 billones [1]
- **Longitud de contexto:** Entrenado con 4K tokens y ampliado a 256K [1]
- **Licencia:** Apache 2.0 [2]

## Datos básicos

- **Desarrollador:** Consorcio OpenEuroLLM (subvención 101195233 de la Unión Europea) [1]
- **Tipo de modelo:** Transformer autorregresivo denso de solo decodificador [2]
- **Parámetros:** 9.095 millones [4]
- **Arquitectura de referencia:** Qwen3 (36 capas, dimensión oculta de 4.096) [2]
- **Tokenizador:** SentencePiece BPE de 256K (vocabulario de 262.145 tokens) [2]
- **Recursos de cómputo para el entrenamiento:** 256 nodos y 1.024 GPU, Leonardo (CINECA) [2]
- **Preparación de datos:** Supercomputadora LUMI de EuroHPC [3]
- **Lenguas:** 35 en el análisis de datos (36 lenguas objetivo) [4]
- **Fecha de corte del conocimiento:** Finales de 2025 [1]
- **Licencia:** Apache 2.0 [2]

## Arquitectura y configuración de entrenamiento de Prelude 9B

Prelude 9B es un Transformer autorregresivo denso, exclusivamente textual, con 9.095 millones de parámetros. Sigue de cerca la arquitectura de Qwen3 y utiliza representaciones vectoriales (embeddings) de entrada y salida con pesos independientes.[2][4] Tiene 36 capas, una dimensión oculta de 4.096, una dimensión oculta de 12.288 en la red de propagación hacia delante con SwiGLU, 32 cabezas de atención con 8 grupos de claves y valores (dimensión de 128 por cabeza), codificación posicional rotatoria (RoPE, con base de 100.000), RMSNorm con QK-norm y precisión BF16.[2]

OpenEuroLLM entrenó un tokenizador propio SentencePiece BPE con un vocabulario de 256K, adaptado a las lenguas europeas. Contiene 262.145 tokens, con relleno hasta 262.272. También se ofrece una variante de 128K/131K.[1][2] El entrenamiento se realizó en 256 nodos (1.024 GPU) de la supercomputadora Leonardo de CINECA durante 1.192.093 iteraciones, con unos 10 billones de tokens en total. Se empleó un programa de calentamiento, estabilización y descenso (warmup-stable-decay, WSD), con 8 billones de tokens en las fases de calentamiento y estabilización y 2 billones en la fase de descenso (annealing). Después se amplió el contexto de 4K a 256K tokens.[1][2][3]

## Datos de entrenamiento de Prelude 9B y distribución de las lenguas europeas

El corpus de entrenamiento de Prelude 9B se preparó en la supercomputadora LUMI de EuroHPC. Se eliminaron los solapamientos con las pruebas comparativas y se enmascararon los datos de identificación personal (PII).[3] El análisis interactivo de datos de OpenEuroLLM documenta 9,79 billones de tokens publicados (9.786.924.145.585), distribuidos entre 11 familias de conjuntos de datos y 35 grupos lingüísticos. La descripción general del proyecto señala 36 lenguas europeas objetivo y la ficha del modelo enumera 41 códigos de lengua y escritura.[2][4][5]

| Familia de conjuntos de datos | Tokens publicados | Proporción |
| --- | --- | --- |
| `dclm-1.0` | 3,49 billones | 35,7 % |
| `nemotron-cc-1.0` | 2,50 billones | 25,6 % |
| `finepdfs-1.0.0` | 1,31 billones | 13,3 % |
| `hplt-3.0` | 979.700 millones | 10,0 % |
| `nemotron-cc-tower+-0.1` | 455.800 millones | 4,7 % |
| `nemotron-cc-opus-1.1` | 354.700 millones | 3,6 % |
| `finepdfs-edu-1.0.0` | 284.200 millones | 2,9 % |
| `starcoder-0.0.0` | 276.900 millones | 2,8 % |
| `olmo-mix-1124` / `megamath` / `finemath` | 133.800 millones en conjunto | 1,4 % |

En conjunto, aproximadamente el 80 % de los datos de entrenamiento corresponde a texto en inglés, matemáticas y código. El 20 % restante se reparte entre las demás lenguas europeas.[1][2]

## Recursos abiertos de Prelude 9B y evaluaciones del consorcio

OpenEuroLLM publicó Prelude 9B bajo la licencia Apache 2.0 junto con las ramas del modelo `pre-anneal` y `post-anneal`, los puntos de control intermedios guardados cada 2.400 iteraciones, la colección `baby` de datos de entrenamiento de las fases de calentamiento y estabilización, el repositorio `training-data-packer` para el empaquetado de datos, los registros de Weights & Biases y los resultados de las evaluaciones.[1][2][6][8][9] El consorcio señala que todavía se está empaquetando la colección `flag`, utilizada en la fase de descenso y en la ampliación del contexto, y prevé publicarla en diciembre de 2026.[1][3]

En el panel de evaluación de OpenEuroLLM, `Prelude-base 9B` obtiene una media de 0,67 en siete grupos de pruebas comparativas multilingües depuradas de solapamientos con los datos de entrenamiento, en una escala de 0 a 1 (ARC Challenge MT: 0,48, Belebele: 0,87, Global MMLU: 0,66, INCLUDE: 0,62, MultiBLiMP: 0,94, XCSQA: 0,44 y xHellaSwag: 0,65). Las medias comunicadas por el consorcio son 0,63 para Apertus 8B, 0,58 para EuroLLM 9B, 0,59 para Llama 3.1 8B y 0,67 para Qwen3.5 9B.[7] OpenEuroLLM también publica baterías de pruebas específicas para inglés, alemán, noruego (NorEval) y finés (FIN-bench), e indica que Prelude es compatible con `transformers`, `vLLM` y `SGLang`.[1][2][7]

## Limitaciones de Prelude 9B y publicaciones pendientes

OpenEuroLLM indica que Prelude 9B es estrictamente un modelo base preentrenado para predecir el siguiente token y que no se ha sometido a ajuste para seguir instrucciones, alineamiento ni filtrado de seguridad.[1] El modelo carece de mecanismos para rechazar solicitudes, ajuste conversacional, acceso a información en tiempo real y capacidad para utilizar herramientas. Su conocimiento se limita a finales de 2025. No debe desplegarse directamente como chatbot ni utilizarse para decisiones de alto impacto sin ajustes finos adicionales y medidas de seguridad.[1]

Al 4 de diciembre de 2026, el modelo ajustado para seguir instrucciones (`prelude-instruct`) figura como trabajo en curso y la página del proyecto anuncia un próximo modelo denso de 32.000 millones de parámetros.[1][4] Como el anuncio del consorcio carece de una fecha de publicación propia, siguen sin confirmarse la fecha de lanzamiento público de `prelude-instruct`, la finalización de la publicación de los datos restantes de la fase de descenso y de la ampliación del contexto, y la reproducción independiente de los resultados de las pruebas comparativas.[1][3]

## Preguntas frecuentes

### ¿Qué es Prelude 9B?

Prelude 9B es el primer modelo de lenguaje base de código abierto publicado oficialmente por el consorcio OpenEuroLLM, cofinanciado por la Unión Europea. Es un modelo denso, exclusivamente textual, con 9.095 millones de parámetros, publicado bajo la licencia Apache 2.0. [1][2][4]

### ¿Se puede utilizar Prelude 9B directamente como chatbot?

No. OpenEuroLLM advierte que Prelude 9B es un modelo base preentrenado que no se ha sometido a ajuste para seguir instrucciones, alineamiento ni filtrado de seguridad. Recomienda aplicar ajustes finos y medidas de seguridad antes de desplegarlo de cara a los usuarios. [1]

### ¿Cuántas lenguas y cuántos tokens se utilizaron para entrenar Prelude 9B?

Prelude 9B se entrenó con aproximadamente 10 billones de tokens, 8 billones en las fases de calentamiento y estabilización y 2 billones en la fase de descenso. Alrededor del 80 % corresponde a inglés, matemáticas y código, y el 20 % a otras lenguas europeas. La página de análisis de datos registra 35 grupos lingüísticos y la descripción general del proyecto enumera 36 lenguas objetivo. [1][3][4][5]

### ¿Qué recursos son públicos y cuáles siguen pendientes de publicación?

El modelo base, los puntos de control anteriores y posteriores a la fase de descenso, los puntos de control intermedios, los datos de las fases de calentamiento y estabilización, el código de empaquetado y los resultados de las evaluaciones son públicos bajo la licencia Apache 2.0. La colección `flag`, que reúne los datos de la fase de descenso y de la ampliación del contexto, y el modelo `prelude-instruct` figuran como próximas publicaciones. [1][3][8][9]

## Frases citables

- Prelude 9B es un Transformer denso de solo decodificador con 9.095 millones de parámetros, basado en la arquitectura de Qwen3 y publicado bajo la licencia Apache 2.0. [2][4]
- OpenEuroLLM entrenó Prelude 9B con aproximadamente 10 billones de tokens en 256 nodos (1.024 GPU) de la supercomputadora Leonardo de CINECA. [1][2]
- Prelude 9B se entrenó con una longitud de contexto de 4K tokens, que luego se amplió para admitir 256K tokens. [1][2]
- El análisis de OpenEuroLLM de los datos de preentrenamiento registra 9,79 billones de tokens publicados, distribuidos entre 11 familias de conjuntos de datos y 35 lenguas, con aproximadamente un 80 % de inglés, matemáticas y código. [1][5]
- Prelude-base 9B obtiene una media de 0,67 en los siete grupos de pruebas comparativas multilingües de OpenEuroLLM depuradas de solapamientos con los datos de entrenamiento. [7]

## Cronología

- 2025-12: Fecha de corte del conocimiento de los datos de preentrenamiento de Prelude 9B (finales de 2025). [1]
- 2026-12: OpenEuroLLM publica los pesos del modelo base Prelude 9B, los puntos de control anteriores y posteriores a la fase de descenso, los datos de las fases de calentamiento y estabilización y las evaluaciones. La publicación de los datos de `flag` está prevista para diciembre de 2026. [1][3][8][9]

## Fuentes

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (consultado 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (consultado 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (consultado 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (consultado 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (consultado 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (consultado 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (consultado 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (consultado 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (consultado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Prelude 9B." Versión ca5afc5e, 2026-12-04. https://mimirwiki.com/es/wiki/prelude-9b

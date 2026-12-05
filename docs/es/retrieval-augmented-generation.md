---
title: "Generación aumentada por recuperación (RAG)"
subtitle: "Arquitectura de IA que recupera documentos externos para fundamentar las respuestas de los modelos de lenguaje"
canonical_url: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
language: es
page_class: concept
revision_sha256: db184d506c270f69e302a86c9ee34d864cc9fee02ca2b6fc6ecb4ad243032685
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/es/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/es/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/es/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# Generación aumentada por recuperación (RAG)

> La generación aumentada por recuperación (RAG) combina la recuperación de información externa con un modelo de lenguaje generativo para fundamentar las respuestas en fuentes actualizadas o especializadas. Lewis y colaboradores la presentaron en mayo de 2020 al combinar la recuperación mediante vectores densos (DPR) con un modelo preentrenado de secuencia a secuencia. La técnica evolucionó para incorporar el uso de pasajes en el contexto de la instrucción sin entrenamiento adicional, la autocrítica de Self-RAG y GraphRAG. Plataformas de producción como Azure AI Search y AWS Bedrock evalúan por separado la pertinencia de la información recuperada y la fidelidad de las respuestas generadas.

La generación aumentada por recuperación (RAG) es una técnica que recupera documentos o pasajes externos pertinentes para una consulta y los proporciona como contexto a un modelo de lenguaje durante la generación de texto.

**También conocido como:** RAG, Retrieval Augmented Generation

## Datos clave

- **Artículo fundacional:** Lewis y colaboradores, arXiv:2005.11401 (22 de mayo de 2020) [1]
- **Método de recuperación de base:** Recuperación de pasajes mediante vectores densos (Dense Passage Retrieval, DPR, abril de 2020) [2]
- **Mecanismo básico:** Recuperar fragmentos pertinentes y proporcionárselos al generador [1]
- **Principales variantes:** In-Context RAG, Self-RAG y GraphRAG [4]
- **Plataformas en la nube:** Azure AI Search y Amazon Bedrock Knowledge Bases [7]
- **Principio de evaluación:** Medir por separado la calidad de la recuperación y la fidelidad de la generación [5]

## Datos básicos

- **Categoría:** Procesamiento del lenguaje natural / arquitectura de IA [5]
- **Origen:** Lewis y colaboradores (2020) [1]
- **Tipos de memoria:** Paramétrica (pesos del modelo) y no paramétrica (índice) [1]
- **Método de incorporación de contexto:** In-Context RALM (Ram y colaboradores, enero de 2023) [3]
- **Autorreflexión:** Self-RAG (Asai y colaboradores, octubre de 2023) [4]
- **Extensión basada en grafos:** GraphRAG (Edge y colaboradores, abril de 2024) [6]

## Orígenes y mecanismo básico

Lewis y colaboradores formalizaron la generación aumentada por recuperación (RAG) el 22 de mayo de 2020 para abordar las limitaciones de los modelos de lenguaje puramente paramétricos, cuyo conocimiento factual queda fijado durante el entrenamiento y es difícil de examinar o actualizar.[1] Su formulación combinó un modelo generativo preentrenado con un índice no paramétrico de vectores densos construido mediante Dense Passage Retrieval (DPR) y comparó el condicionamiento a nivel de secuencia (RAG-Sequence) con el condicionamiento a nivel de token (RAG-Token).[1][2]

## Evolución de RAG: In-Context RAG, Self-RAG y GraphRAG

Investigaciones posteriores ampliaron el alcance de RAG más allá del ajuste fino conjunto. El trabajo In-Context Retrieval-Augmented Language Models (Ram y colaboradores, enero de 2023) mostró que anteponer los pasajes recuperados a la instrucción de entrada de un modelo de lenguaje con pesos fijos mejora el rendimiento sin volver a entrenar el generador.[3]

Arquitecturas más avanzadas incorporaron mecanismos de control adaptativo y corpus estructurados. **Self-RAG** (Asai y colaboradores, octubre de 2023) entrena a los modelos para decidir dinámicamente cuándo recuperar información y evaluar de forma crítica sus propias respuestas mediante tokens de reflexión,[4] mientras que **GraphRAG** (Edge y colaboradores, abril de 2024) extrae grafos de entidades y genera resúmenes de comunidades para responder consultas globales que abarcan todo el corpus.[6] Una revisión de Gao y colaboradores (diciembre de 2023) clasifica estas etapas en RAG básico (Naive), avanzado (Advanced) y modular (Modular).[5]

## Índices de búsqueda y bases de conocimiento en producción

En las implementaciones empresariales documentadas por Microsoft Learn (Azure AI Search) y Amazon Web Services (Amazon Bedrock Knowledge Bases), los sistemas RAG incorporan documentos a un índice de búsqueda o una base de conocimiento. Para cada consulta del usuario, recuperan los pasajes mejor clasificados como evidencia y los añaden a la instrucción de entrada del modelo de lenguaje para que sintetice una respuesta fundamentada en esos pasajes y acompañada de citas.[7][8]

## Por qué se evalúan por separado la recuperación y la generación

Un sistema RAG puede fallar en dos etapas distintas. El componente de recuperación puede pasar por alto documentos pertinentes o actualizados, o el generador puede ignorar o distorsionar la evidencia recuperada (alucinación).[5][7] Por ello, los marcos de evaluación distinguen las métricas de recuperación (pertinencia, cobertura y actualidad) de las métricas de generación (fidelidad al contexto recuperado y corrección de la respuesta).[5]

Las cifras de exactitud publicadas en distintos artículos de investigación no se pueden comparar directamente si los conjuntos de datos y las condiciones de evaluación no coinciden. En producción, se deben verificar de forma independiente la aplicación de los controles de acceso a los documentos y la latencia de actualización del índice.[5][7][8]

## Preguntas frecuentes

### ¿Qué recupera RAG y cómo influye en la respuesta del modelo?

Un componente de recuperación busca en un índice externo o una base de conocimiento los pasajes pertinentes para la consulta del usuario y los incorpora al contexto del modelo de lenguaje para que este genere una respuesta fundamentada en esas fuentes. [1][7][8]

### ¿Por qué se evalúan por separado la calidad de la recuperación y la exactitud de las respuestas en RAG?

Un error puede deberse a que el componente de recuperación no encontró los documentos pertinentes o actualizados, o a que el modelo de lenguaje produjo una alucinación pese a disponer del contexto adecuado. [5][7]

### ¿En qué se diferencian In-Context RAG, Self-RAG y GraphRAG?

In-Context RAG incorpora el texto recuperado directamente a las instrucciones de entrada sin volver a entrenar el modelo. Self-RAG permite al modelo decidir cuándo recuperar información y evaluar de forma crítica sus propias respuestas. GraphRAG construye grafos de entidades para sintetizar información de todo el corpus. [3][4][6]

### ¿Se pueden comparar directamente los resultados de las pruebas de referencia de RAG publicados en distintos artículos?

No. Las cifras de exactitud dependen del corpus, del componente de recuperación, del generador y del protocolo de evaluación. En producción, también se deben verificar los permisos de acceso y la actualidad del índice. [5][7]

## Frases citables

- Lewis y colaboradores introdujeron RAG el 22 de mayo de 2020 al combinar un modelo generativo preentrenado con un índice de vectores densos (DPR) y comparar el condicionamiento con documentos a nivel de secuencia y de token. [1][2]
- Las investigaciones posteriores sobre RAG introdujeron el uso de pasajes recuperados en las instrucciones de entrada sin entrenamiento adicional (2023), la recuperación y la autocrítica basadas en la autorreflexión de Self-RAG (2023) y la elaboración de resúmenes mediante grafos del corpus en GraphRAG (2024). [3][4][6]
- Plataformas en la nube como Azure AI Search y Amazon Bedrock Knowledge Bases implementan RAG indexando datos empresariales e incorporando los pasajes recuperados a las instrucciones de entrada de los modelos de lenguaje de gran tamaño (LLM). [7][8]
- La evaluación de RAG distingue la calidad de la recuperación (pertinencia y actualidad) de la fidelidad de la generación (si la respuesta concuerda con la evidencia recuperada). [5][7]

## Cronología

- 2020-04-10: Karpukhin y colaboradores publican Dense Passage Retrieval (DPR, arXiv:2004.04906). [2]
- 2020-05-22: Lewis y colaboradores presentan la generación aumentada por recuperación (RAG, arXiv:2005.11401). [1]
- 2023-01-31: Ram y colaboradores publican In-Context Retrieval-Augmented Language Models (arXiv:2302.00083). [3]
- 2023-10-17: Asai y colaboradores presentan Self-RAG, con recuperación adaptativa y autorreflexión (arXiv:2310.11511). [4]
- 2024-04-24: Edge y colaboradores publican GraphRAG, que utiliza grafos construidos a partir de documentos para generar resúmenes en función de la consulta (arXiv:2404.16130). [6]

## Fuentes

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. publicado 2020-05-22. https://arxiv.org/abs/2005.11401 (consultado 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. publicado 2020-04-10. https://arxiv.org/abs/2004.04906 (consultado 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. publicado 2023-01-31. https://arxiv.org/abs/2302.00083 (consultado 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. publicado 2023-10-17. https://arxiv.org/abs/2310.11511 (consultado 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. publicado 2023-12-18. https://arxiv.org/abs/2312.10997 (consultado 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. publicado 2024-04-24. https://arxiv.org/abs/2404.16130 (consultado 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. publicado 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (consultado 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). publicado 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (consultado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Generación aumentada por recuperación (RAG)." Versión db184d50, 2026-12-04. https://mimirwiki.com/es/wiki/retrieval-augmented-generation

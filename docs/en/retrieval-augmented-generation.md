---
title: "Retrieval-Augmented Generation (RAG)"
subtitle: "AI architecture that retrieves external documents to ground language model responses"
canonical_url: https://mimirwiki.com/wiki/retrieval-augmented-generation
language: en
page_class: concept
revision_sha256: 2fbd34f940b14c4117b2b28e1d7cf76d7eed749a00bbca7da0f856d736e6e342
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/wiki/retrieval-augmented-generation.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# Retrieval-Augmented Generation (RAG)

> Retrieval-Augmented Generation (RAG) combines an external information retrieval step with a generative language model so responses are grounded in up-to-date or domain-specific sources. Introduced in a May 2020 paper by Lewis et al. pairing dense vector retrieval (DPR) with a pretrained sequence-to-sequence model, RAG evolved to include training-free in-context prompting, Self-RAG self-critique, and GraphRAG. Production platforms such as Azure AI Search and AWS Bedrock evaluate retrieval relevance and generation faithfulness separately.

Retrieval-Augmented Generation (RAG) is a technique that retrieves relevant external documents or passages for a query and supplies them as context to a language model during text generation.

**Also known as:** RAG, Retrieval Augmented Generation

## Key facts

- **Foundational Paper:** Lewis et al., arXiv:2005.11401 (May 22, 2020) [1]
- **Retriever Basis:** Dense Passage Retrieval (DPR, April 2020) [2]
- **Core Mechanism:** Retrieve relevant chunks -> supply to generator [1]
- **Key Variants:** In-Context RAG, Self-RAG, GraphRAG [4]
- **Cloud Platforms:** Azure AI Search, Amazon Bedrock Knowledge Bases [7]
- **Evaluation Principle:** Measure retrieval quality & faithfulness separately [5]

## Basic facts

- **Category:** Natural language processing / AI architecture [5]
- **Origin:** Lewis et al. (2020) [1]
- **Memory Types:** Parametric (model weights) + non-parametric (index) [1]
- **Prompting Approach:** In-Context RALM (Ram et al., Jan 2023) [3]
- **Self-Reflection:** Self-RAG (Asai et al., Oct 2023) [4]
- **Graph Extension:** GraphRAG (Edge et al., Apr 2024) [6]

## Origins and Core Mechanism

Retrieval-Augmented Generation (RAG) was formalized by Lewis et al. (May 22, 2020) to address limitations of purely parametric language models, whose factual knowledge is frozen at training time and difficult to inspect or update.[1] Their formulation coupled a pretrained generative model with a non-parametric dense vector index built using Dense Passage Retrieval (DPR), comparing sequence-level conditioning (RAG-Sequence) and token-level conditioning (RAG-Token).[1][2]

## Evolution: In-Context RAG, Self-RAG, and GraphRAG

Subsequent research expanded RAG far beyond joint fine-tuning. In-Context Retrieval-Augmented Language Models (Ram et al., January 2023) showed that prepending retrieved passages directly to a frozen language model's prompt improves performance without retraining the generator.[3]

More advanced architectures added adaptive control and structured corpora: **Self-RAG** (Asai et al., October 2023) trains models to decide dynamically when to retrieve and to critique their own outputs using reflection tokens,[4] while **GraphRAG** (Edge et al., April 2024) extracts entity graphs and community summaries to answer global, corpus-wide queries.[6] Survey work (Gao et al., December 2023) categorizes these stages into Naive, Advanced, and Modular RAG.[5]

## Production Search Indexes and Knowledge Bases

In enterprise deployments documented by Microsoft Learn (Azure AI Search) and Amazon Web Services (Amazon Bedrock Knowledge Bases), RAG pipelines ingest documents into a searchable index or knowledge base, retrieve top-ranked evidence passages for each user query, and pass those excerpts into the language model prompt to synthesize a grounded response with citations.[7][8]

## Why Retrieval and Generation Are Evaluated Separately

A RAG system can fail at two distinct stages: the retriever may miss relevant or current documents, or the generator may ignore or distort the retrieved evidence (hallucination).[5][7] Consequently, evaluation frameworks separate retrieval metrics (relevance, recall, freshness) from generation metrics (faithfulness to retrieved context and answer correctness).[5]

Accuracy numbers reported across different research papers cannot be directly compared without matching datasets and evaluation setups, and production deployments must independently verify document access-control enforcement and index update latency.[5][7][8]

## Frequently asked questions

### What does RAG retrieve and how does it shape the model's answer?

A retriever searches an external index or knowledge base for passages relevant to the user's query and passes them into the language model's context so the model generates a response grounded in those sources. [1][7][8]

### Why are retrieval quality and answer accuracy evaluated separately in RAG?

An error can occur either because the retriever failed to fetch the right or current documents, or because the language model hallucinated despite having the right context. [5][7]

### How do In-Context RAG, Self-RAG, and GraphRAG differ?

In-Context RAG inserts retrieved text directly into prompts without retraining, Self-RAG lets the model decide when to retrieve and critique its output, and GraphRAG builds entity graphs for corpus-wide synthesis. [3][4][6]

### Can RAG benchmark scores from different papers be compared directly?

No. Accuracy figures depend on the underlying corpus, retriever, generator, and evaluation protocol, and production systems must also verify permissions and index freshness. [5][7]

## Quotable sentences

- Lewis et al. (May 22, 2020) introduced RAG by combining a pretrained generative model with a dense vector index (DPR), comparing sequence-level and token-level document conditioning. [1][2]
- Later RAG research introduced training-free in-context prompting (2023), self-reflective retrieval/critique in Self-RAG (2023), and corpus-graph summarization in GraphRAG (2024). [3][4][6]
- Cloud platforms including Azure AI Search and Amazon Bedrock Knowledge Bases implement RAG by indexing enterprise data and injecting retrieved passages into LLM prompts. [7][8]
- RAG evaluation separates retrieval quality (relevance and freshness) from generation faithfulness (whether the output matches retrieved evidence). [5][7]

## Timeline

- 2020-04-10: Karpukhin et al. release Dense Passage Retrieval (DPR, arXiv:2004.04906). [2]
- 2020-05-22: Lewis et al. introduce Retrieval-Augmented Generation (RAG, arXiv:2005.11401). [1]
- 2023-01-31: Ram et al. publish In-Context Retrieval-Augmented Language Models (arXiv:2302.00083). [3]
- 2023-10-17: Asai et al. introduce Self-RAG with adaptive retrieval and self-reflection (arXiv:2310.11511). [4]
- 2024-04-24: Edge et al. publish GraphRAG for query-focused summarization over document graphs (arXiv:2404.16130). [6]

## Sources

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. published 2020-05-22. https://arxiv.org/abs/2005.11401 (checked 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. published 2020-04-10. https://arxiv.org/abs/2004.04906 (checked 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. published 2023-01-31. https://arxiv.org/abs/2302.00083 (checked 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. published 2023-10-17. https://arxiv.org/abs/2310.11511 (checked 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. published 2023-12-18. https://arxiv.org/abs/2312.10997 (checked 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. published 2024-04-24. https://arxiv.org/abs/2404.16130 (checked 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. published 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (checked 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). published 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (checked 2026-12-04; tier 3: official site)

## Cite this page

Mimirwiki. "Retrieval-Augmented Generation (RAG)." Version 2fbd34f9, 2026-12-04. https://mimirwiki.com/wiki/retrieval-augmented-generation

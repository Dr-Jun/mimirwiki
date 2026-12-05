---
title: "Geração aumentada por recuperação (RAG)"
subtitle: "Arquitetura de IA que recupera documentos externos para fundamentar as respostas de modelos de linguagem"
canonical_url: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
language: pt
page_class: concept
revision_sha256: de5f3978afb1c15d12b6843526ae9bc1a438d13f95b0ed85b28e3d6700d208d1
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# Geração aumentada por recuperação (RAG)

> A geração aumentada por recuperação (RAG) combina a recuperação de informações externas com um modelo generativo de linguagem para fundamentar as respostas em fontes atualizadas ou específicas de um domínio. Apresentada por Lewis et al. em maio de 2020, a técnica combinava recuperação vetorial densa (DPR) com um modelo sequência a sequência pré-treinado. A RAG passou a incluir o uso de trechos recuperados no prompt sem novo treinamento, a autocrítica do Self-RAG e o GraphRAG. Plataformas de produção como Azure AI Search e AWS Bedrock avaliam separadamente a relevância da recuperação e a fidelidade da geração.

A geração aumentada por recuperação (Retrieval-Augmented Generation, RAG) é uma técnica que recupera documentos ou trechos externos relevantes para uma consulta e os fornece como contexto a um modelo de linguagem durante a geração de texto.

**Também conhecido como:** RAG, Retrieval Augmented Generation

## Fatos principais

- **Artigo fundador:** Lewis et al., arXiv:2005.11401 (22 de maio de 2020) [1]
- **Método de recuperação original:** Dense Passage Retrieval (DPR, abril de 2020) [2]
- **Mecanismo central:** Recuperar trechos relevantes e fornecê-los ao gerador [1]
- **Principais variantes:** In-Context RAG, Self-RAG, GraphRAG [4]
- **Plataformas em nuvem:** Azure AI Search, Amazon Bedrock Knowledge Bases [7]
- **Princípio de avaliação:** Medir separadamente a qualidade da recuperação e a fidelidade da geração [5]

## Dados básicos

- **Categoria:** Processamento de linguagem natural / arquitetura de IA [5]
- **Origem:** Lewis et al. (2020) [1]
- **Tipos de memória:** Paramétrica (pesos do modelo) e não paramétrica (índice) [1]
- **Técnica de construção de prompts:** In-Context RALM (Ram et al., janeiro de 2023) [3]
- **Autorreflexão:** Self-RAG (Asai et al., outubro de 2023) [4]
- **Extensão com grafos:** GraphRAG (Edge et al., abril de 2024) [6]

## Origens e mecanismo central

A geração aumentada por recuperação (RAG) foi formalizada por Lewis et al. em 22 de maio de 2020 para lidar com limitações dos modelos de linguagem puramente paramétricos, cujo conhecimento factual fica fixado no momento do treinamento e é difícil de inspecionar ou atualizar.[1] A formulação combinava um modelo generativo pré-treinado com um índice não paramétrico de vetores densos, construído com o método Dense Passage Retrieval (DPR), e comparava o condicionamento no nível da sequência (RAG-Sequence) com o condicionamento no nível do token (RAG-Token).[1][2]

## Evolução da RAG: In-Context RAG, Self-RAG e GraphRAG

Pesquisas posteriores ampliaram as abordagens de RAG para além do ajuste fino conjunto. O trabalho In-Context Retrieval-Augmented Language Models (Ram et al., janeiro de 2023) mostrou que inserir os trechos recuperados diretamente no início do prompt de um modelo de linguagem com pesos congelados melhora o desempenho sem retreinar o gerador.[3]

Arquiteturas mais avançadas incorporaram controle adaptativo e corpora estruturados. O **Self-RAG** (Asai et al., outubro de 2023) treina modelos para decidir dinamicamente quando recuperar informações e avaliar criticamente as próprias respostas com tokens de reflexão,[4] enquanto o **GraphRAG** (Edge et al., abril de 2024) extrai grafos de entidades e resumos de comunidades para responder a consultas que abrangem todo o corpus.[6] Uma revisão da literatura (Gao et al., dezembro de 2023) classifica essas etapas em RAG ingênua (Naive RAG), avançada (Advanced RAG) e modular (Modular RAG).[5]

## Índices de busca e bases de conhecimento em produção

Nas implantações empresariais documentadas pelo Microsoft Learn (Azure AI Search) e pela Amazon Web Services (Amazon Bedrock Knowledge Bases), os fluxos de RAG incorporam documentos a um índice pesquisável ou a uma base de conhecimento, recuperam os trechos de evidência mais bem classificados para cada consulta do usuário e inserem esses trechos no prompt do modelo de linguagem para que ele formule uma resposta fundamentada e com citações.[7][8]

## Por que a recuperação e a geração são avaliadas separadamente

Um sistema RAG pode falhar em duas etapas distintas. O componente de recuperação pode deixar de encontrar documentos relevantes ou atualizados, ou o gerador pode ignorar ou distorcer as evidências recuperadas (alucinação).[5][7] Por isso, os métodos de avaliação distinguem as métricas de recuperação (relevância, cobertura ou recall, e atualidade) das métricas de geração (fidelidade ao contexto recuperado e correção da resposta).[5]

Os valores de acurácia publicados em artigos diferentes só podem ser comparados diretamente quando os conjuntos de dados e as configurações de avaliação são equivalentes. Em produção, é necessário verificar de forma independente a aplicação dos controles de acesso aos documentos e a latência de atualização do índice.[5][7][8]

## Perguntas frequentes

### O que a RAG recupera e como isso influencia a resposta do modelo?

O componente de recuperação busca trechos relevantes para a consulta do usuário em um índice externo ou em uma base de conhecimento e os acrescenta ao contexto do modelo de linguagem, que gera uma resposta fundamentada nessas fontes. [1][7][8]

### Por que a qualidade da recuperação e a correção da resposta são avaliadas separadamente na RAG?

Um erro pode ocorrer porque o componente de recuperação deixou de obter os documentos adequados ou atualizados, ou porque o modelo de linguagem gerou uma alucinação mesmo com o contexto correto. [5][7]

### Quais são as diferenças entre In-Context RAG, Self-RAG e GraphRAG?

O In-Context RAG insere o texto recuperado diretamente nos prompts sem retreinamento. O Self-RAG permite que o modelo decida quando recuperar informações e avalie criticamente sua própria resposta. O GraphRAG constrói grafos de entidades para sintetizar informações de todo o corpus. [3][4][6]

### É possível comparar diretamente as pontuações de RAG em benchmarks de artigos diferentes?

Não. Os valores de acurácia dependem do corpus, do componente de recuperação, do gerador e do protocolo de avaliação. Em produção, também é preciso verificar as permissões de acesso e se o índice está atualizado. [5][7]

## Frases citáveis

- Lewis et al. (22 de maio de 2020) introduziram a RAG combinando um modelo generativo pré-treinado com um índice de vetores densos (DPR) e compararam o condicionamento por documentos no nível da sequência e no nível do token. [1][2]
- Pesquisas posteriores sobre RAG introduziram o uso de trechos recuperados no prompt sem novo treinamento (2023), a recuperação com autorreflexão e a autocrítica no Self-RAG (2023) e a sumarização do corpus com grafos no GraphRAG (2024). [3][4][6]
- Plataformas em nuvem como Azure AI Search e Amazon Bedrock Knowledge Bases implementam RAG indexando dados empresariais e inserindo os trechos recuperados nos prompts de grandes modelos de linguagem (LLMs). [7][8]
- A avaliação de RAG distingue a qualidade da recuperação (relevância e atualidade) da fidelidade da geração (se a resposta corresponde às evidências recuperadas). [5][7]

## Linha do tempo

- 2020-04-10: Karpukhin et al. apresentam o Dense Passage Retrieval (DPR, arXiv:2004.04906). [2]
- 2020-05-22: Lewis et al. introduzem a geração aumentada por recuperação (Retrieval-Augmented Generation, RAG, arXiv:2005.11401). [1]
- 2023-01-31: Ram et al. publicam In-Context Retrieval-Augmented Language Models (arXiv:2302.00083). [3]
- 2023-10-17: Asai et al. apresentam o Self-RAG com recuperação adaptativa e autorreflexão (arXiv:2310.11511). [4]
- 2024-04-24: Edge et al. publicam o GraphRAG para gerar resumos orientados pela consulta a partir de grafos de documentos (arXiv:2404.16130). [6]

## Fontes

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. publicado 2020-05-22. https://arxiv.org/abs/2005.11401 (verificado 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. publicado 2020-04-10. https://arxiv.org/abs/2004.04906 (verificado 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. publicado 2023-01-31. https://arxiv.org/abs/2302.00083 (verificado 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. publicado 2023-10-17. https://arxiv.org/abs/2310.11511 (verificado 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. publicado 2023-12-18. https://arxiv.org/abs/2312.10997 (verificado 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. publicado 2024-04-24. https://arxiv.org/abs/2404.16130 (verificado 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. publicado 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (verificado 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). publicado 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (verificado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Geração aumentada por recuperação (RAG)." Versão de5f3978, 2026-12-04. https://mimirwiki.com/pt/wiki/retrieval-augmented-generation

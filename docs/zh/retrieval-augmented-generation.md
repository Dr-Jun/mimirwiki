---
title: "检索增强生成（RAG）"
subtitle: "通过检索外部文档为语言模型的回答提供依据的人工智能架构"
canonical_url: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
language: zh
page_class: concept
revision_sha256: 789f4e484ac3dea7f2866c780471922238961f787440859945117fc932983d95
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# 检索增强生成（RAG）

> 检索增强生成（RAG）将外部信息检索与生成式语言模型结合，使回答能够以最新资料或领域专门资料为依据。Lewis 等人在 2020 年 5 月的论文中提出了这一方法，将稠密段落检索（DPR）与预训练序列到序列模型结合。后续方法包括无需训练的上下文提示、可自我评判的 Self-RAG 和 GraphRAG。Azure AI Search 和 AWS Bedrock 等生产平台分别评估检索相关性和生成内容对检索证据的忠实度。

检索增强生成（RAG）是一种根据查询检索相关外部文档或段落，并将其作为上下文提供给语言模型以生成文本的技术。

**别名:** RAG, 检索增强生成

## 关键事实

- **奠基论文:** Lewis 等，arXiv:2005.11401（2020 年 5 月 22 日） [1]
- **检索器基础:** 稠密段落检索（Dense Passage Retrieval，DPR，2020 年 4 月） [2]
- **核心机制:** 检索相关文本片段，并将其提供给生成器 [1]
- **主要变体:** 上下文 RAG（In-Context RAG）、Self-RAG、GraphRAG [4]
- **云平台:** Azure AI Search、Amazon Bedrock Knowledge Bases [7]
- **评估原则:** 分别衡量检索质量和生成忠实度 [5]

## 事实摘要

- **类别:** 自然语言处理／人工智能架构 [5]
- **起源:** Lewis 等（2020 年） [1]
- **记忆类型:** 参数化记忆（模型权重）与非参数化记忆（索引） [1]
- **提示方法:** In-Context RALM（Ram 等，2023 年 1 月） [3]
- **自我反思:** Self-RAG（Asai 等，2023 年 10 月） [4]
- **图结构扩展:** GraphRAG（Edge 等，2024 年 4 月） [6]

## 起源与核心机制

Lewis 等人于 2020 年 5 月 22 日正式提出检索增强生成（RAG），以解决纯参数化语言模型的局限。这类模型的事实知识在训练时即被固定，难以检查或更新。[1] 他们将预训练生成模型与使用稠密段落检索（DPR）构建的非参数化稠密向量索引相结合，并比较了以检索文档为条件的两种生成方式，即序列级条件生成（RAG-Sequence）和词元级条件生成（RAG-Token）。[1][2]

## 演变与变体：上下文 RAG、Self-RAG 和 GraphRAG

后续研究使 RAG 的应用远超联合微调的范畴。Ram 等人于 2023 年 1 月提出的上下文检索增强语言模型（In-Context Retrieval-Augmented Language Models）表明，将检索到的段落直接置于参数冻结的语言模型的提示开头，无需重新训练生成器即可提高性能。[3]

更先进的架构引入了自适应控制和结构化语料。**Self-RAG**（Asai 等，2023 年 10 月）训练模型动态决定何时检索，并使用反思词元评判自身输出。[4] **GraphRAG**（Edge 等，2024 年 4 月）从语料中提取实体图谱并生成图中各社区的摘要，以回答涉及整个语料库的全局性问题。[6] Gao 等人于 2023 年 12 月发表的综述将这些发展阶段分为朴素 RAG、进阶 RAG 和模块化 RAG。[5]

## 生产环境中的搜索索引与知识库

根据 Microsoft Learn（Azure AI Search）和 Amazon Web Services（Amazon Bedrock Knowledge Bases）的文档，在企业部署中，RAG 流程将文档导入可搜索的索引或知识库，针对每条用户查询检索排名靠前的证据段落，再将这些摘录加入语言模型的提示，使模型据此生成带有引文的回答。[7][8]

## 为何要分别评估检索与生成

RAG 系统可能在两个不同的环节出现问题：检索器可能漏掉相关或最新的文档，生成器也可能忽略或歪曲检索到的证据，产生幻觉。[5][7] 因此，评估框架将检索指标（相关性、召回率和时效性）与生成指标（对检索所得上下文的忠实度和回答正确性）分开衡量。[5]

只有在数据集和评估设置一致时，不同研究论文报告的准确率才能直接比较。生产部署还必须独立验证文档访问控制的执行情况和索引更新延迟。[5][7][8]

## 常见问题

### RAG 会检索什么？检索结果如何影响模型的回答？

检索器在外部索引或知识库中搜索与用户查询相关的段落，并将其纳入语言模型的上下文，使模型能够依据这些资料生成回答。 [1][7][8]

### 为什么 RAG 要分别评估检索质量和回答准确性？

错误可能源于检索器未能找到正确或最新的文档，也可能源于语言模型在获得正确上下文后仍产生幻觉。 [5][7]

### 上下文 RAG、Self-RAG 和 GraphRAG 有什么区别？

上下文 RAG 将检索到的文本直接加入提示，无需重新训练。Self-RAG 让模型决定何时检索，并评判自身输出。GraphRAG 构建实体图谱，以综合整个语料库的信息。 [3][4][6]

### 不同论文中的 RAG 基准测试分数可以直接比较吗？

不可以。准确率取决于所用语料库、检索器、生成器和评估规程。生产系统还必须验证访问权限和索引的时效性。 [5][7]

## 可引用的句子

- Lewis 等人于 2020 年 5 月 22 日提出 RAG，将预训练生成模型与基于稠密段落检索（DPR）的稠密向量索引结合，并比较了在序列级和词元级以文档为条件的生成方式。 [1][2]
- 后续 RAG 研究提出了无需训练的上下文提示（2023 年）、Self-RAG 的自我反思式检索与输出评判（2023 年），以及 GraphRAG 基于语料图谱的摘要生成方法（2024 年）。 [3][4][6]
- Azure AI Search 和 Amazon Bedrock Knowledge Bases 等云平台通过为企业数据建立索引，并将检索到的段落加入大语言模型的提示来实现 RAG。 [7][8]
- RAG 评估将检索质量（相关性和时效性）与生成忠实度（输出是否与检索到的证据一致）分开衡量。 [5][7]

## 时间线

- 2020-04-10: Karpukhin 等人发布稠密段落检索方法（DPR，arXiv:2004.04906）。 [2]
- 2020-05-22: Lewis 等人提出检索增强生成（RAG，arXiv:2005.11401）。 [1]
- 2023-01-31: Ram 等人发表关于上下文检索增强语言模型的论文（arXiv:2302.00083）。 [3]
- 2023-10-17: Asai 等人提出具备自适应检索和自我反思能力的 Self-RAG（arXiv:2310.11511）。 [4]
- 2024-04-24: Edge 等人发表 GraphRAG，用于基于文档图谱生成针对查询的摘要（arXiv:2404.16130）。 [6]

## 来源

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. 发布于 2020-05-22. https://arxiv.org/abs/2005.11401 (访问于 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. 发布于 2020-04-10. https://arxiv.org/abs/2004.04906 (访问于 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. 发布于 2023-01-31. https://arxiv.org/abs/2302.00083 (访问于 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. 发布于 2023-10-17. https://arxiv.org/abs/2310.11511 (访问于 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. 发布于 2023-12-18. https://arxiv.org/abs/2312.10997 (访问于 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. 发布于 2024-04-24. https://arxiv.org/abs/2404.16130 (访问于 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. 发布于 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (访问于 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). 发布于 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (访问于 2026-12-04; tier 3: official site)

## 引用本页

Mimirwiki. "检索增强生成（RAG）." 版本 789f4e48, 2026-12-04. https://mimirwiki.com/zh/wiki/retrieval-augmented-generation

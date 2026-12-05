---
title: "検索拡張生成（Retrieval-Augmented Generation、RAG）"
subtitle: "外部文書を検索し、言語モデルの応答に根拠を与えるAIアーキテクチャ"
canonical_url: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
language: ja
page_class: concept
revision_sha256: a6b9917e8f7cfea41784959e0916d627e8da2bda5e295ce6e9723cb621ceeccd
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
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

# 検索拡張生成（Retrieval-Augmented Generation、RAG）

> 検索拡張生成（RAG）は、外部情報の検索と生成型言語モデルを組み合わせ、最新の情報源や特定分野の資料に基づく応答を生成する。Lewisらは2020年5月の論文で、密ベクトル検索（DPR）と事前学習済みの系列変換モデルを組み合わせたRAGを提案した。その後、追加学習を要しないインコンテキスト型の手法、出力を自己評価するSelf-RAG、GraphRAGへと発展した。Azure AI SearchやAmazon Bedrockなどの実運用向けプラットフォームでは、検索結果の関連性と生成結果の根拠への忠実性を個別に評価する。

検索拡張生成（RAG）は、クエリに関連する外部文書やその一節を検索し、テキスト生成時に言語モデルへ文脈として与える手法である。

**別名:** RAG, Retrieval Augmented Generation

## 主要な事実

- **基礎論文:** Lewisら、arXiv:2005.11401（2020年5月22日） [1]
- **検索の基盤技術:** 密ベクトルによるパッセージ検索（Dense Passage Retrieval、DPR、2020年4月） [2]
- **基本の仕組み:** 関連する文書断片を検索し、生成モデルに渡す [1]
- **主な派生手法:** インコンテキストRAG、Self-RAG、GraphRAG [4]
- **クラウドプラットフォーム:** Azure AI Search、Amazon Bedrock Knowledge Bases [7]
- **評価の原則:** 検索品質と根拠への忠実性を個別に測定する [5]

## ファクトシート

- **分類:** 自然言語処理／AIアーキテクチャ [5]
- **提案者:** Lewisら（2020年） [1]
- **記憶の種類:** パラメトリック記憶（モデルの重み）と非パラメトリック記憶（インデックス） [1]
- **プロンプトを用いる手法:** インコンテキストRALM（Ramら、2023年1月） [3]
- **自己評価:** Self-RAG（Asaiら、2023年10月） [4]
- **グラフによる拡張:** GraphRAG（Edgeら、2024年4月） [6]

## 成立の経緯と基本の仕組み

検索拡張生成（RAG）は、モデルのパラメータだけに頼る言語モデルの制約に対処するため、Lewisらが2020年5月22日に定式化した。こうした言語モデルでは、事実に関する知識が学習時点で固定され、確認や更新が難しい。[1] Lewisらは、事前学習済みの生成モデルと、Dense Passage Retrieval（DPR）で構築した非パラメトリックな密ベクトルインデックスを組み合わせた。そのうえで、検索文書を出力系列全体の条件とする方式（RAG-Sequence）と、トークンごとに条件付けする方式（RAG-Token）を比較した。[1][2]

## インコンテキストRAG、Self-RAG、GraphRAGへの発展

その後の研究では、検索と生成を共同でファインチューニングする方式を超えて、RAGの手法が広がった。Ramらの「In-Context Retrieval-Augmented Language Models」（2023年1月）は、重みを固定した言語モデルのプロンプトの先頭に検索で得た文書の一節を直接加えることで、生成モデルを再学習せずに性能が向上することを示した。[3]

さらに、検索の適応的な制御やコーパスの構造化を取り入れた手法が登場した。**Self-RAG**（Asaiら、2023年10月）では、検索が必要なタイミングを動的に判断し、自己評価用トークン（reflection tokens）を用いて自身の出力を評価するようモデルを学習させる。[4] **GraphRAG**（Edgeら、2024年4月）は、エンティティ間の関係を表すグラフと、そのグラフ内のコミュニティごとの要約をコーパスから作成し、コーパス全体に関わる質問に答える。[6] Gaoらのサーベイ（2023年12月）は、こうした発展段階をNaive RAG、Advanced RAG、Modular RAGに分類している。[5]

## 実運用における検索インデックスとナレッジベース

Microsoft Learn（Azure AI Search）とAmazon Web Services（Amazon Bedrock Knowledge Bases）が文書化している企業向けの導入例では、RAGパイプラインが文書を検索可能なインデックスやナレッジベースに取り込む。ユーザーのクエリごとに、回答の根拠となる上位の文書断片を取得し、言語モデルのプロンプトに渡して、出典を明示した根拠のある回答を生成する。[7][8]

## 検索と生成を個別に評価する理由

RAGシステムでは、検索と生成の二つの段階で異なる問題が起こり得る。検索器は関連する文書や最新の文書を取りこぼすことがあり、生成モデルは取得した根拠を無視したり、その内容を歪めたりすることがある（ハルシネーション）。[5][7] そのため、評価の枠組みでは、検索の指標（関連性、再現率、情報の鮮度）と生成の指標（取得した文脈への忠実性、回答の正しさ）を分けて扱う。[5]

異なる論文で報告された正確性の数値は、データセットと評価条件をそろえなければ直接比較できない。実運用では、文書へのアクセス制御が実際に適用されていることと、変更がインデックスに反映されるまでの時間も別途検証する必要がある。[5][7][8]

## よくある質問

### RAGは何を検索し、その結果はモデルの回答にどう使われるのか？

検索器が外部のインデックスやナレッジベースからユーザーのクエリに関連する文書の一節を探し、言語モデルに文脈として渡す。モデルはその情報源に基づいて回答を生成する。 [1][7][8]

### RAGでは、なぜ検索品質と回答の正しさを個別に評価するのか？

誤りは、検索器が適切な文書や最新の文書を取得できない場合にも、適切な文脈を受け取った言語モデルがハルシネーションを起こす場合にも生じるためである。 [5][7]

### インコンテキストRAG、Self-RAG、GraphRAGはどう異なるのか？

インコンテキストRAGは、再学習せずに検索で得たテキストをプロンプトに直接挿入する。Self-RAGでは、モデルが検索のタイミングを判断し、自身の出力を評価する。GraphRAGは、コーパス全体の情報を統合するためにエンティティのグラフを構築する。 [3][4][6]

### 異なる論文のRAGベンチマークのスコアは直接比較できるのか？

直接比較はできない。正確性の数値は、使用するコーパス、検索器、生成モデル、評価手順に左右される。実運用では、アクセス権限とインデックスの鮮度も検証する必要がある。 [5][7]

## 引用できる文

- Lewisらは2020年5月22日、事前学習済みの生成モデルとDPRによる密ベクトルインデックスを組み合わせたRAGを提案し、検索文書による系列単位とトークン単位の条件付けを比較した。 [1][2]
- その後のRAG研究では、追加学習を要しないインコンテキスト型のプロンプト手法（2023年）、Self-RAGによる自己評価を伴う検索と出力評価（2023年）、GraphRAGによるコーパスのグラフを用いた要約（2024年）が提案された。 [3][4][6]
- Azure AI SearchやAmazon Bedrock Knowledge Basesなどのクラウドプラットフォームは、企業データをインデックス化し、検索で得た文書の一節を大規模言語モデル（LLM）のプロンプトに加えることでRAGを実装している。 [7][8]
- RAGの評価では、検索品質（関連性と鮮度）と生成結果の忠実性（出力が検索で得た根拠と一致するか）を分けて扱う。 [5][7]

## 年表

- 2020-04-10: KarpukhinらがDense Passage Retrieval（DPR、arXiv:2004.04906）を発表。 [2]
- 2020-05-22: Lewisらが検索拡張生成（Retrieval-Augmented Generation、RAG、arXiv:2005.11401）を提案。 [1]
- 2023-01-31: Ramらが「In-Context Retrieval-Augmented Language Models」（arXiv:2302.00083）を公開。 [3]
- 2023-10-17: Asaiらが、適応的な検索と自己評価を取り入れたSelf-RAG（arXiv:2310.11511）を提案。 [4]
- 2024-04-24: Edgeらが、文書から構築したグラフを使ってクエリに沿った要約を生成するGraphRAG（arXiv:2404.16130）を発表。 [6]

## 出典

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. 公開 2020-05-22. https://arxiv.org/abs/2005.11401 (閲覧 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. 公開 2020-04-10. https://arxiv.org/abs/2004.04906 (閲覧 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. 公開 2023-01-31. https://arxiv.org/abs/2302.00083 (閲覧 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. 公開 2023-10-17. https://arxiv.org/abs/2310.11511 (閲覧 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. 公開 2023-12-18. https://arxiv.org/abs/2312.10997 (閲覧 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. 公開 2024-04-24. https://arxiv.org/abs/2404.16130 (閲覧 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. 公開 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (閲覧 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). 公開 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (閲覧 2026-12-04; tier 3: official site)

## このページを引用する

Mimirwiki. "検索拡張生成（Retrieval-Augmented Generation、RAG）." 版 a6b9917e, 2026-12-04. https://mimirwiki.com/ja/wiki/retrieval-augmented-generation

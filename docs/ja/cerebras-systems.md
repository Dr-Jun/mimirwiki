---
title: "Cerebras Systems"
subtitle: "ウェハースケールプロセッサと推論システムを開発する米国のAIハードウェア企業"
canonical_url: https://mimirwiki.com/ja/wiki/cerebras-systems
language: ja
page_class: entity
revision_sha256: 04c800a4986153150469675e2775b8efc45b76705f316b5964dde88e1eceaa68
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/ja/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/ja/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/ja/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems（NASDAQ: CBRS）は、カリフォルニア州サニーベールに本社を置き、Wafer-Scale EngineプロセッサとCS-3システムで知られるAI半導体・システム企業である。2026年12月1日、同社とNVIDIAは、NVIDIA Dynamoを用いて、プロンプト処理をNVIDIA GB300 NVL72ラックに、トークン生成をCerebras CS-3に割り当てる複数年の協業を発表した。

Cerebras Systems（NASDAQ: CBRS）は、米国カリフォルニア州サニーベールに本社を置く人工知能（AI）ハードウェア企業で、Wafer-Scale Engine（WSE）と呼ばれるウェハースケールAIチップとラックスケールのコンピューティングシステムを設計している。同社のシステムは、ニューラルネットワークの学習と低遅延推論向けに設計されており、プロンプト処理とトークン生成を分離する推論構成にも対応する。2026年12月1日、Cerebras SystemsとNVIDIAは、NVIDIAのアクセラレーテッドコンピューティングおよびDynamoソフトウェアをCerebrasのシステムと組み合わせ、AIエージェント向けの推論に活用する複数年の協業を発表した。

**別名:** Cerebras, CBRS

## 主要な事実

- **本社所在地:** 米国カリフォルニア州サニーベール [5]
- **ティッカーシンボル:** NASDAQ: CBRS (時点 2026-12-01) [1]
- **主要プロセッサ:** Wafer-Scale Engine（WSE-3） (時点 2026-12-03) [6]
- **NVIDIAとの協業:** 2026年12月1日に発表 (時点 2026-12-01) [1]

## ファクトシート

- **企業名:** Cerebras Systems [1]
- **ティッカー:** NASDAQ: CBRS (時点 2026-12-01) [1]
- **本社所在地:** 米国カリフォルニア州サニーベール、1237 E. Arques Ave [5]
- **共同創業者兼最高技術責任者（CTO）:** Sean Lie (時点 2026-12-01) [1]
- **現行システム:** CS-3（WSE-3） (時点 2026-12-03) [6]
- **2027年のロードマップに記載されたシステム:** CS-4とCS-5 (時点 2026-12-01) [1]
- **クラスタの構成要素:** CS-X、MemoryX、SwarmX [6]
- **主要な連携ソフトウェア:** NVIDIA Dynamo（分離型推論） (時点 2026-12-01) [1]

## Cerebras Systemsのウェハースケールアーキテクチャとクラスタ設計

Cerebras Systemsは、ラックに搭載するCSシリーズのノードにWafer-Scale Engine（WSE）プロセッサを組み込み、これを中心にAI計算クラスタを構築している。[6] 同社の開発者向け文書によると、CS-3システムはWSE-3プロセッサを搭載し、新しい命令セットアーキテクチャを採用している。CS-2と比べて、SIMD（単一命令・複数データ、Single Instruction, Multiple Data）の幅が拡大し、コア数は20%、入出力帯域幅は30%増加した。[6]

Cerebras Wafer-Scale Clusterは、CSシリーズの計算ノード、モデルの重みを保存して逐次供給するMemoryX技術、複数のCSノードを相互接続するSwarmX技術、入力前処理サーバー、管理サーバーで構成される。[6] このアーキテクチャは、従来の分散GPU構成で用いられるメモリ分割を必要とせず、多数のコアにわたってニューラルネットワークの学習と推論を拡張できるよう設計されている。[6]

## Cerebras Systemsの分離型推論

Cerebras Systemsは2026年11月17日付の技術ブログ記事で、AIモデルの推論を2段階に分け、それぞれを異なる種類のハードウェアで実行する分離型推論（disaggregated inference）を紹介した。[4] 推論リクエストでは、プロンプト処理（プリフィル、prefill）が入力を取り込んでモデルの中間状態を生成し、応答生成（デコード、decode）が出力トークンを順次生成する。[4]

Cerebras Systemsによると、プリフィルをGPUで、デコードをCerebrasのシステムで実行することで、電力供給に制約のあるデータセンターでも、Cerebrasのトークン生成速度を維持しながら、1メガワット当たりのトークン処理量を増やせる。[4] 同社は、Cerebras Inference Cloudの本番環境に導入した分離型構成で、同じ生成速度を維持しながら1メガワット当たりのトークン処理量が5倍になったと報告した。また、観測される性能向上の度合いは、ワークロード、構成、測定日、検証対象のモデルによって異なるとしている。[4][5]

## Cerebras SystemsとNVIDIAの複数年にわたる協業

2026年12月1日、Cerebras SystemsとNVIDIAは、処理を分離するアーキテクチャでAIエージェント向けの推論を高速化するため、複数年にわたる戦略的協業を共同で発表した。[1][2] NVIDIAのバイスプレジデントであるIan Buckも、同日のGTC Washington, D.C.での講演でこの協業を取り上げ、NVIDIA Dynamoが推論処理を両社のシステムに振り分けると説明した。[3]

両社が発表した初期導入構成では、NVIDIA GB300 NVL72ラックスケールシステムがプロンプト処理（プリフィル）を担当し、Cerebras CS-3システムがトークン生成（デコード）を担当する。NVIDIA Dynamoは両段階を連携させ、相互接続されたクラスタ内でキー・バリュー（KV）状態を転送する。[1][2] Cerebrasの共同創業者兼CTOのSean Lieは、推論モデルがより多くのトークンを生成し、AIエージェントが処理の各ステップをまたいでより大きなコンテキストを保持するため、異種ハードウェアを組み合わせた分離型構成がAIエージェント向けサービスに適していると述べた。[1]

## Cerebras Systemsの2027年のロードマップと導入状況

Cerebras SystemsとNVIDIAは2026年12月1日、共同開発した分離型推論ソリューションを2026年中にCerebras Cloudで提供開始する予定であり、顧客のデータセンターでの導入はすでに始まっていると発表した。[1][2] 両社の2027年のロードマップには、NVIDIA Vera Rubin NVL72と今後投入されるCerebras CS-4およびCS-5の組み合わせが含まれる。また、両社はNVIDIA NVLink Fusionと、オープンなラックスケールアーキテクチャであるNVIDIA MGXの活用を検討している。[1][2]

2026年12月3日時点で、両社の公開発表では、GB300 NVL72とCS-3を組み合わせた構成について、顧客先での具体的な設置日、価格、顧客への導入規模、独立した第三者によるベンチマーク結果は公表されていない。[1][2][5]

## よくある質問

### Cerebras Systemsは何を開発しているか。

Cerebras Systemsは、Wafer-Scale Engine（WSE）と呼ばれるウェハースケールAIプロセッサや、CS-3などのコンピューティングシステム一式に加え、AIの学習と推論に用いるMemoryXやSwarmXなどのクラスタ基盤を開発している。 [6]

### CerebrasとNVIDIAの協業における分離型推論とは何か。

分離型推論は、AIへのリクエストの処理を2段階に分け、異なるハードウェアで実行する方式である。NVIDIA GB300 NVL72が入力プロンプトを処理し（プリフィル）、Cerebras CS-3が出力トークンを生成する（デコード）。NVIDIA Dynamoが両段階を連携させる。 [1][4]

### CerebrasとNVIDIAの2027年のロードマップには何が含まれるか。

2027年のロードマップには、NVIDIA Vera Rubin NVL72とCerebras CS-4およびCS-5の組み合わせに加え、NVIDIA NVLink Fusionと、オープンなラックスケールアーキテクチャであるNVIDIA MGXの活用の検討が含まれる。 [1][2]

### CerebrasとNVIDIAの共同ソリューションはすでに導入されているか。

両社は2026年12月1日、顧客のデータセンターで導入が始まっており、2026年中にCerebras Cloudで提供する予定だと発表した。具体的な設置日と価格は公表されていない。 [1][2]

## 引用できる文

- Cerebras Systems（NASDAQ: CBRS）は、米国カリフォルニア州サニーベールの1237 E. Arques Aveに本社を置く。 [1][5]
- Cerebras CS-3はWSE-3プロセッサを搭載し、CS-2と比べてコア数が20%、入出力帯域幅が30%増加している。 [6]
- Cerebrasは2026年11月17日、本番環境の分離型推論構成で1メガワット当たりのトークン処理量が5倍になったと報告した。 [4]
- 2026年12月1日、Cerebras SystemsとNVIDIAは、NVIDIA Dynamoを用いて、プリフィルをNVIDIA GB300 NVL72に、デコードをCerebras CS-3に割り当てる複数年の協業を発表した。 [1][2]
- CerebrasとNVIDIAの2027年のロードマップには、NVIDIA Vera Rubin NVL72とCerebras CS-4およびCS-5の組み合わせが含まれる。 [1][2]

## 年表

- 2026-11-17: Cerebrasが分離型推論に関するブログ記事を公開し、本番環境でプリフィルをGPUで、デコードをCerebrasのシステムで実行する構成を詳しく説明する。 [4]
- 2026-12-01: Cerebras SystemsとNVIDIAが、GB300 NVL72、CS-3、NVIDIA Dynamoを用いたAIエージェント向けの分離型推論について、複数年の協業を発表する。 [1][2][3]

## 出典

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. 公開 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (閲覧 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. 公開 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (閲覧 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. 公開 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (閲覧 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. 公開 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (閲覧 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (閲覧 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (閲覧 2026-12-03; tier 3: official site)

## このページを引用する

Mimirwiki. "Cerebras Systems." 版 04c800a4, 2026-12-03. https://mimirwiki.com/ja/wiki/cerebras-systems

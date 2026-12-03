---
title: "AWS AI Factories"
subtitle: "顧客のデータセンターに導入される、AWS管理の専用AIインフラストラクチャ"
canonical_url: https://mimirwiki.com/ja/wiki/aws-ai-factories
language: ja
page_class: entity
revision_sha256: f8796152f1433795a7fceb496fafe025e35fdd922ec3d9ead7831e5d7bd98784
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/ja/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/ja/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/ja/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factoriesは、専用のフルマネージドAIハードウェアとAWSサービスを顧客のデータセンター内に導入するサービスである。顧客が設置スペース、電力、冷却設備を提供し、AWSがTrainiumとNVIDIA GPUのクラスター、ネットワーク、Amazon Bedrockを運用する。2026年12月2日、AWSはAmazon Bedrockを通じて、AnthropicのClaudeとOpenAIのモデルのオンプレミス提供を開始した。

AWS AI Factoriesは、Amazon Web Services（AWS）が、顧客が所有またはコロケーションで利用するデータセンター内に、専用のAWS AIコンピューティング、ネットワーク、ストレージ、およびAIソフトウェアサービスを導入・運用するマネージドインフラストラクチャサービスである。2025年12月2日に初めて発表された。顧客が設置スペース、電力、冷却設備を提供し、AWSがAWSリージョンの運用基準とセキュリティ基準に従ってハードウェアとサービスを管理する。2026年12月2日、AWSは、AWS AI Factories内のAmazon Bedrockを通じてAnthropicのClaudeおよびOpenAIのモデルをオンプレミスで利用できるようになったと発表した。推論は顧客施設内で行われ、プロンプトと出力も施設内にとどまる。これとは別に、AWSとAnthropicは、Claude Managed Agents for Amazon Bedrockのパブリックプレビューを14のAWSリージョンで開始した。

**別名:** Amazon Web Services AI Factories, AI Factories

## 主要な事実

- **初回発表日:** 2025-12-02 [1]
- **ClaudeとOpenAIのモデルの追加日:** 2026-12-02 [2]
- **導入期間:** 施設の引き渡しから約3～6か月 (時点 2026-12-03) [4]
- **セキュリティ分離:** AWS Nitro v7のZero Operator Access (時点 2026-12-03) [6]
- **料金体系:** 顧客ごとの評価に基づく個別見積もり (時点 2026-12-03) [4]

## ファクトシート

- **提供元:** Amazon Web Services（AWS） [1]
- **導入場所:** 顧客が所有またはコロケーションで利用するデータセンター [4]
- **顧客が提供する設備:** データセンターの設置スペース、電力、冷却設備 [5]
- **AIアクセラレーター:** AWS Trainium（Trn3、Trn4 UltraServers）およびNVIDIA GPU（P6/P7 UltraServers） (時点 2026-12-03) [4]
- **主要なAIサービス:** Amazon Bedrock、Amazon SageMaker AI [4]
- **オンプレミスモデルの提供パートナー:** Anthropic（Claude）およびOpenAI（利用可否は地域によって異なる） (時点 2026-12-03) [2]
- **ネットワーク:** Elastic Fabric Adapter（EFA）、NVLink、プライベートAWS Direct Connect接続拠点（PoP） [4]
- **ストレージサービス:** Amazon S3 Express One Zone、Amazon EBS、Amazon FSx for Lustre [4]
- **管理インターフェース:** 標準のAWSマネジメントコンソールと親リージョンのAPI [4]

## AWS AI Factoriesの概要とインフラストラクチャ構成

AWS AI Factoriesは、厳格なデータレジデンシーおよびデータ主権の要件を持つ企業、規制対象業界、公共部門の組織向けに、Amazon Web Servicesが2025年12月2日に提供を開始した専用のオンプレミスAIインフラストラクチャサービスである。[1][3] 顧客は、自社で所有する施設またはコロケーション事業者から借りる施設で、データセンターの設置スペース、電力、冷却設備を提供する。AWSは、サービスごとのサービスレベル契約（SLA）に基づき、ハードウェアとソフトウェアの全体を導入・管理する。[4][5][6]

各AWS AI Factoryは、パブリックAWSリージョンで採用されているものと同じ、AWS設計のコンピューティング、ネットワーク、ストレージのアーキテクチャで構築される。アクセス権限を持つ顧客のAWSアカウントでは、標準のAWSマネジメントコンソールと親リージョンのAPIを通じて、アベイラビリティーゾーンと並んで表示される。[4] AWSのFAQに記載された対応AIアクセラレーターには、[AWS Trainium](https://mimirwiki.com/ja/wiki/aws-trainium)（`Trn3 UltraServers`、`Trn4 UltraServers`）と、[NVIDIA](https://mimirwiki.com/ja/wiki/nvidia) GPU（`P6-B300`、`P7-Rubin`、`P6e-GB200 UltraServers`、`P6e-GB300 UltraServers`、`P7-VeraRubin UltraServers`）がある。このほか、汎用（`M`）、コンピューティング最適化（`C`）、メモリ最適化（`R`）、ストレージ最適化（`I`）のAmazon EC2ファミリーにも対応する。[4]

ネットワークには、ペタビット規模のノンブロッキングElastic Fabric Adapter（EFA）ファブリック、NVLink、オンプレミスのローカル接続に用いる施設内のプライベートAWS Direct Connect接続拠点（PoP）、および親AWSリージョンにつながるAWSグローバルネットワークの回線が使われる。[3][4] ストレージには、Amazon S3 Express One Zoneのディレクトリバケット、Amazon FSx for Lustre、Amazon EBS（`gp3`、`gp2`、`io1`、`io2`、`st1`、`sc1`）が含まれる。[4] 単一の顧客が複数のアカウントを使う構成でも、信頼関係にある複数のテナントが共同利用する構成でも、Amazon Bedrock、Amazon SageMaker AI、Amazon ECS、Amazon EKS、AWS Batch、NVIDIA AI Enterprise、NVIDIA Run:aiを実行できる。[4]

## 2026年12月のAWS AI Factoriesのオンプレミス対応モデル拡充

2026年12月2日、AWSはAWS re:Inventで、AWS AI Factoriesにおいて[Anthropic](https://mimirwiki.com/ja/wiki/anthropic)の[Claude](https://mimirwiki.com/ja/wiki/claude)モデルと[OpenAI](https://mimirwiki.com/ja/wiki/openai)のモデルを、Amazon Bedrockを通じてオンプレミスで利用できるようになったと発表した。[2][8] この構成では、AWSリージョンで提供されているものと同じAmazon Bedrock APIを使用し、推論の全処理を顧客のデータセンター内にあるアクセラレーターで実行する。プロンプトと生成結果は顧客のセキュリティ境界内にとどまる。[2][5][6]

AmazonとAnthropicの発表によると、AWS AI Factoriesが対応するClaudeモデルファミリーには、[Claude Opus](https://mimirwiki.com/ja/wiki/claude-opus-5-5)、Claude Sonnet、Claude Haiku、[Claude Fable](https://mimirwiki.com/ja/wiki/claude-fable-5-2)が含まれる。Claude Fableを含め、利用できるモデルは地域や提供が承認された国・地域によって異なる。[2][5][6] 組織は、Claude Code、Claude Cowork、Claudeのチャット機能など、Anthropicのクライアントツールを、自組織のAWS AI Factory内で稼働するAmazon Bedrockエンドポイントに接続できる。[6]

AWSとAnthropicは、AWSもサードパーティーのモデル提供元も、顧客コンテンツにアクセスせず、顧客データをモデルの学習に使用しないとしている。[4][6] AWS Nitro v7は、AWS TrainiumとNVIDIA GPUに対する運用担当者のアクセスを遮断するZero Operator Accessを提供し、推論時にはAmazon BedrockのZero Operator Accessも適用される。[6][8] Anthropicによると、運用担当者の国籍とセキュリティクリアランスに関する要件は顧客とAWSが協議して決定する。また、これらの導入環境では、パブリックベータ版のAnthropic Enterprise Frontier Safeguardsを利用できる。[5] AmazonとAnthropicは、AWS AI Factoriesの導入を検討または計画している組織として、トルコのAkbank、ブラジルのForlexとPetrobrasを挙げている。AWSの製品ページではHUMAINにも言及している。[3][5][6]

## AWS AI FactoriesとClaude Managed Agents for Amazon Bedrockの比較

2026年12月2日のAWS AI Factoriesにおけるオンプレミス提供の発表に合わせて、AWSとAnthropicは、導入環境と対象範囲が異なる別のサービスとして、**Claude Managed Agents for Amazon Bedrock**のパブリックプレビューを発表した。[6][7] AWSは2026年12月1日にプレビューを告知し、AmazonとAnthropicは翌12月2日に両方の発表内容をまとめて紹介した。[5][6][7]

| 比較項目 | AWS AI Factories（Bedrock経由でClaudeを利用） | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| 主な提供内容 | 顧客のデータセンター内に設置される、AWS管理の専用AIハードウェアとサービス | Anthropicが調整し、AWSが運用するマネージド型のエージェント実行基盤 |
| 実行環境 | 顧客が所有またはコロケーションで利用するデータセンター（オンプレミス） | パブリックAWSリージョン（プレビュー開始時点で14リージョン） |
| 提供段階（2026年12月3日時点） | 提供が承認された地域で、顧客ごとの評価を経て利用可能 | パブリックプレビュー |
| 料金体系 | インフラストラクチャとモデルの契約条件を個別に設定 | Managed Agentsの追加料金はなく、ClaudeモデルとAWSリソースの使用料がかかる |
| ガバナンスと分離 | AWS Nitro v7のZero Operator Accessを適用し、プロンプトと出力はオンプレミスにとどまる | エージェントのメモリとセッションはBedrock内に保持し、ツールとコードは顧客のAWSアカウント内で扱う。IAM、CloudTrail、CloudWatchを利用 |

Claude Managed Agents for Amazon Bedrockでは、開発者は、長時間稼働する自律型エージェントを定義できる。エージェントは計画を立て、コードを作成・実行し、ツールを呼び出し、複数のタスクにわたってセッションのメモリを保持する。データは保存時に暗号化され、Anthropicとは共有されない。[6][7] AWS AI Factoriesは顧客の施設内に物理的なコンピューティング機器を設置する一方、Claude Managed Agentsは北米、南米、欧州、アジア太平洋の計14のAWSリージョンで稼働する。[7]

## AWS AI Factoriesの導入期間、料金、提供範囲

AWS AI Factoryの導入は、AWSのアカウントチームとの協議から始まる。協議では、要件の整理、施設の準備状況の評価、データセンターの準備、ハードウェア構成の決定を行う。[4] AWSは、顧客のデータセンターの準備が整い、AWSへの引き渡しが完了してから、構成の複雑さや部品の供給状況に応じて、導入に約3～6か月かかると見積もっている。[4] 顧客は、導入後に容量を拡張し、新世代のEC2アクセラレーターを採用できるほか、Amazon EC2キャパシティ予約を通じてコンピューティング容量を確保できる。[4]

AWS AI Factoriesの標準料金表は公開されていない。AWSによると、料金は共同で行う初期評価の後、設置場所、規模、選択したアクセラレーターとサービス、既存の施設設備を踏まえ、導入案件ごとに設定される。[4] AWS AI Factories内で利用するClaudeとOpenAIのモデルの料金も、選択したモデルと使用量に基づき、Anthropic、OpenAI、またはAWSのアカウントチームを通じて個別に設定される。[4] 2026年12月3日時点で、提供が承認された国・地域の完全な一覧、オンプレミスで対応するOpenAIモデルの具体的な種類、顧客ごとの契約条件、ハードウェア部品表上の構成の組み合わせは公開されていない。[2][4][5]

## よくある質問

### AWS AI FactoriesでClaudeを使う場合、モデルの推論はどこで行われるか？

推論の全処理は、顧客が所有またはコロケーションで利用するデータセンター内に設置された、AWS管理の専用アクセラレーター上で行われる。プロンプトや生成結果を含む顧客データは、顧客の物理的な境界およびセキュリティ境界の内側にとどまる。 [2][5][6]

### AWS AI FactoriesとClaude Managed Agents for Amazon Bedrockはどう違うか？

AWS AI Factoriesは、顧客のデータセンター内に専用の物理AIインフラストラクチャとAmazon Bedrockを導入する。Claude Managed Agents for Amazon Bedrockは、長時間稼働する自律型Claudeエージェントを実行するための別のクラウドサービスで、14のAWSリージョンでパブリックプレビューとして提供されている。 [6][7]

### AWSの運用担当者やモデル提供元は、AWS AI Factories内の顧客データにアクセスできるか？

AWSとAnthropicによると、AWS Nitro v7とAmazon BedrockはAWS TrainiumとNVIDIA GPUにZero Operator Accessを適用する。AWSの運用担当者もモデル提供元も、顧客コンテンツにアクセスしたり、モデルの学習に使用したりすることはない。 [2][4][6]

### AWS AI Factoryの導入にはどのくらいかかり、料金はどのように決まるか？

AWSは、顧客のデータセンターの準備が整い、AWSへの引き渡しが完了してから約3～6か月と見積もっている。インフラストラクチャと、オンプレミスで利用するClaudeまたはOpenAIのモデルの料金は、共同評価の後に個別に見積もられる。 [4]

### AWS AI FactoriesはどのAIアクセラレーターに対応しているか？

2026年12月時点のAWS AI FactoriesのFAQによると、AWS Trainium（Trn3およびTrn4 UltraServers）とNVIDIA GPU（P6-B300、P7-Rubin、P6e-GB200、P6e-GB300、P7-VeraRubin UltraServers）に対応している。1つの導入環境に複数の種類のアクセラレーターを組み合わせることもできる。 [4]

## 引用できる文

- Amazon Web Servicesは2025年12月2日、AWSが管理する専用AIインフラストラクチャを顧客のデータセンター内に導入するサービスとして、AWS AI Factoriesを初めて発表した。 [1]
- 2026年12月2日、AWSは、AWS AI Factories内のAmazon Bedrockを通じて、AnthropicのClaudeとOpenAIのモデルをオンプレミスで利用できるようになったと発表した。利用できるモデルは地域によって異なる。 [2]
- AWS AI Factoriesでは、顧客がデータセンターの設置スペース、電力、冷却設備を提供し、AWSがAWSリージョンのセキュリティ基準とサービスごとのSLAに従ってインフラストラクチャを導入・運用する。 [4][5][6]
- AWS Nitro v7は、AWS AI Factories内のAWS TrainiumとNVIDIA GPUにZero Operator Accessを提供する。AWSもモデル提供元も、顧客データをモデルの学習に使用しない。 [4][6]
- AWSは、データセンターの準備が整い、引き渡しが完了してからAWS AI Factoriesの導入に約3～6か月かかると見積もっている。料金は共同評価の後に個別に決定される。 [4]
- Claude Managed Agents for Amazon Bedrockは、2026年12月1日に発表された別のクラウドサービスで、14のAWSリージョンでパブリックプレビューとして提供されている。モデルとAWSリソースの使用料以外に追加料金はかからない。 [7]

## 年表

- 2025-12-02: AWSが、顧客のデータセンター内にAWS管理の専用AIインフラストラクチャを提供するAWS AI Factoriesを開始。 [1]
- 2026-12-01: AWSが、14のAWSリージョンでClaude Managed Agents for Amazon Bedrockのパブリックプレビューを発表。 [7]
- 2026-12-02: AWS、Amazon、Anthropicが、AWS AI Factories内のAmazon Bedrockを通じて、AnthropicのClaudeとOpenAIのモデルをオンプレミスで利用できるようになったと発表。 [2][5][6]

## 出典

1. Introducing AWS AI Factories - AWS. Amazon Web Services. 公開 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (閲覧 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. 公開 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (閲覧 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (閲覧 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (閲覧 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. 公開 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (閲覧 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. 公開 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (閲覧 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (閲覧 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. 公開 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (閲覧 2026-12-03; tier 2: academic or news)

## このページを引用する

Mimirwiki. "AWS AI Factories." 版 f8796152, 2026-12-03. https://mimirwiki.com/ja/wiki/aws-ai-factories

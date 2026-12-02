---
title: "Amazon Ergo"
subtitle: "Amazon Frontier Model Research がコーディングおよびエンタープライズエージェント向けに開発したオープンウェイト Mixture-of-Experts 言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/amazon-ergo
language: ja
page_class: entity
revision_sha256: 70244ea503cf1ccb7bf3491743d7a99c1499691dab3fa094658e6faa2678c3eb
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/ja/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/ja/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/ja/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> 2026年12月1日に発表された Amazon Ergo は、Amazon が自社開発した初のオープンウェイトモデルであり、総パラメータ数 1.1兆、トークンあたりのアクティブパラメータ数 550億で構成されている。100万トークンのコンテキストウィンドウと最大 131,072 トークンの出力に対応する。重みは Amazon Ergo Open-Weights License のもとで Hugging Face からダウンロード可能であり、AWS は Amazon Bedrock 上で入力100万トークンあたり 1.00ドル、出力100万トークンあたり 3.00ドル（Global CRIS Standard ティア）のマネージドホスティングを提供している。発売と同時に SGLang および Miles が Day-0 の推論および事後学習サポートを公開した。

Amazon Ergo（Amazon Ergo-1.0）は、Amazon Frontier Model Research（FMR）がソフトウェアエンジニアリングおよび多段階のエンタープライズエージェント業務向けに開発したオープンウェイトの Mixture-of-Experts（MoE）言語モデルである。

**別名:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo, アマゾン・エルゴ

## 主要な事実

- **開発元:** Amazon Frontier Model Research (FMR) [1]
- **発表日:** 2026年12月1日 [1]
- **アーキテクチャ:** MoE トランスフォーマー（総パラメータ 1.1兆、トークンあたり活性 550億） [2]
- **コンテキストと出力:** 100万トークン入力、最大 128K（131,072）トークン出力 [3]
- **Bedrock 料金:** 100万トークンあたり入力 1.00ドル / 出力 3.00ドル（Global CRIS） [3]

## ファクトシート

- **モデル名:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **開発元:** Amazon Frontier Model Research (FMR) [1]
- **発表日:** 2026年12月1日 [1]
- **モデル種別:** オープンウェイト テキスト入出力 MoE トランスフォーマー [3]
- **総パラメータ数:** 1.1兆 [2]
- **アクティブパラメータ数:** トークンあたり 550億（ルーテッド 256個中上位 8個 + 共有 1個） [2]
- **コンテキストウィンドウ:** 1,000,000 トークン [3]
- **最大出力トークン数:** 131,072 トークン（128K） [3]
- **ライセンス:** Amazon Ergo Open-Weights License（2026年12月1日発効） [4]
- **知識カットオフ:** 2026年5月（AWS カード）/ 2026年6月（Hugging Face カード） [3]

## Amazon Ergo の概要と 2026年12月のリリース

Amazon Ergo（Amazon Bedrock 上の正式名称は Amazon Ergo-1.0）は、2026年12月1日の AWS re:Invent 会期中に Amazon Frontier Model Research（FMR）によって発表された。TechCrunch は、Ergo が長時間のソフトウェアエンジニアリングやエンタープライズエージェント業務向けに設計された、Amazon 初の自社開発オープンウェイト AI モデルであると報じた。[1][7]

プロプライエタリ提供のみのリリースとは異なり、Amazon はモデルの重みを Hugging Face のリポジトリ Amazon-FMR/Ergo で MXFP4、MXFP8、BF16 精度として公開すると同時に、Amazon Bedrock 上でのマネージド推論提供を開始した。同日、SGLang および Miles チームは Amazon FMR および NVIDIA と協力し、NVIDIA Vera Rubin、GB300、B300、B200 ハードウェアでの Day-0 サービング対応と、Day-0 の強化学習事後学習サポートを発表した。[2][3][6]

## Amazon Ergo のアーキテクチャと技術仕様

Amazon Ergo は総パラメータ数 1.1兆のスパース Mixture-of-Experts（MoE）トランスフォーマーアーキテクチャを採用し、各トークンで 550億パラメータが活性化される。Hugging Face モデルカードおよび SGLang 技術ブログによると、各層は 256個のルーテッドエキスパート（トークンあたり 8個を活性化）と 1個の共有エキスパートで構成され、ハイブリッドのスライディングウィンドウ注意機構およびグローバル注意機構と組み合わされている。[2][6]

Amazon Ergo はテキスト入力・テキスト出力のモデルであり、100万トークンの入力コンテキストウィンドウと最大 128K（131,072）トークンの出力に対応する。AWS ドキュメントでは、主な用途としてソフトウェアエンジニアリング（機能実装、リファクタリング、マイグレーション、DevOps 自動化）や請求書処理・サポートトリアージなどの専門業務が挙げられており、Claude Code（LiteLLM プロキシ経由）、Codex、Kiro、OpenCode などのコーディングハーネスとの互換性も備える。[3][5]

Amazon 公式チャネル間のドキュメントにはモデルの知識カットオフに関して軽微な不一致がある。AWS Bedrock モデルカードでは 2026年5月と記載されている一方、Hugging Face の Amazon-FMR/Ergo モデルカードでは 2026年6月と記載されており、2026年12月2日時点でいずれの資料もこの差異を解消していない。[2][3]

## Amazon Ergo の報告ベンチマーク、速度、および料金

発表時の公表内容で、Amazon FMR は Amazon Ergo が評価した 7つのコーディングベンチマークにおいて米国のオープンウェイトモデル中 1位、比較した全オープンウェイトモデル中でも 1位または 2位を獲得したと報告した。DeepSWE（pass@1）では、Amazon は Ergo のスコアを 74.2（77.9 の Kimi K3.1 Pro に次ぐ 2位）と報告し、独立運営の AutomationBench-AA リーダーボードでは 70.0 を記録したと報告している。[1]

Amazon Bedrock 上では、AWS Trainium3 インフラストラクチャにおいて Amazon Ergo-1.0 が毎秒 400 出力トークン超で動作すると AWS は説明しており、AWS チップ担当バイスプレジデントの Ron Diamant 氏は TechCrunch に対し、ターボモードでは毎秒 2,000 出力トークン超（毎秒 2,200 出力トークン）に達すると語った。これとは別に、SGLang は SemiAnalysis AgentX コーディングエージェントトレース上で MXFP4 重みを用いた場合、NVIDIA Vera Rubin で GPU あたり毎秒最大 76,115 トークン、GB300 で GPU あたり毎秒 43,874 トークンを記録したと報告している。[3][6][7]

Bedrock のオンデマンド料金は、Global CRIS Standard ティアで入力 100万トークンあたり 1.00ドル、出力 100万トークンあたり 3.00ドル（US CRIS では入力 1.10ドル、出力 3.30ドル）と設定されており、Standard、Flex、Batch の各ティアが同一料金で提供される。これらの数値はマネージド Bedrock 料金とベンチマーク試験条件を反映したものであり、セルフホスト環境における検証済み総所有コスト（TCO）や独立した企業全体での優位性を示すものではない。[3]

## Amazon Ergo のライセンス、プライバシー、および責任ある AI

Amazon Ergo は 2026年12月1日発効の Amazon Ergo Open-Weights License のもとで配布されている。このライセンスは、ライセンス表記の保持および付属する Exhibit A 利用規定（Acceptable Use Policy）の遵守を条件として、モデルの使用、実行、デプロイ、改変、ファインチューニング、配布、サブライセンス、および複製の販売を無償で許可している。[4]

ライセンスにはホスト型推論プロバイダ向けの商用しきい値が含まれている。ライセンシーまたはその関連会社が、連続する 12か月間の総売上高 2,000万ドルを超える Model as a Service 事業（第三者への API またはホスト型エンドポイント提供）を運営する場合、Amazon との別途書面契約が必要となる。内部利用、研究、およびライセンシー自身の製品内機能の駆動に Ergo を使用することは、この条項の対象外とされている。[4]

AWS Bedrock モデルカードおよび Amazon Ergo 1.0 の AWS Responsible AI Service Card によると、マネージド Bedrock デプロイメントはゼロデータ保持（ZDR）およびゼロオペレーターアクセス（ZOA）で運用され、顧客のプロンプトや出力は保存されず学習にも使用されない。AWS は、ダウンロードした Hugging Face の重みをセルフホストする場合や SageMaker AI 経由でカスタマイズ版をデプロイする場合には、サービスカードのすべての保護が適用されるわけではなく、運用責任はデプロイする組織側に移るとしている。[3][5]

## よくある質問

### Amazon Ergo は完全なオープンソースですか？

Amazon Ergo は OSI 承認のオープンソースライセンスではなく、Amazon Ergo Open-Weights License のもとで公開されたオープンウェイトモデルです。無償での利用、改変、配布、商用デプロイが可能ですが、利用規定（Acceptable Use Policy）の遵守と、年間総売上高 2,000万ドルを超える Model as a Service 提供者に対する別途書面契約が求められます。 [4]

### Amazon Ergo の規模と対応コンテキスト長はどれくらいですか？

Amazon Ergo は総パラメータ数 1.1兆、トークンあたりのアクティブパラメータ数 550億（各層でルーテッドエキスパート 256個中 8個と共有エキスパート 1個）の Mixture-of-Experts トランスフォーマーです。100万トークンのコンテキストウィンドウと最大 131,072 トークンの出力に対応します。 [2][3]

### Amazon Bedrock での Amazon Ergo の利用料金はいくらですか？

Amazon Bedrock 上の Amazon Ergo-1.0 は、Global CRIS Standard ティアで入力 100万トークンあたり 1.00ドル、出力 100万トークンあたり 3.00ドル、US CRIS Standard ティアで入力 1.10ドル、出力 3.30ドルです。セルフホスト時のコストは利用者のハードウェアとサービング基盤によって異なります。 [3]

### Amazon の資料によって Amazon Ergo の知識カットオフ日が 2通りあるのはなぜですか？

AWS Bedrock モデルカードでは 2026年5月と記載されている一方、Hugging Face の Amazon-FMR/Ergo モデルカードでは 2026年6月と記載されています。2026年12月2日時点で、Amazon はこの 1か月の差異について公式な説明を行っていません。 [2][3]

## 引用できる文

- Amazon Frontier Model Research は 2026年12月1日に Amazon Ergo を発表し、Hugging Face でオープンウェイトを公開するとともに Amazon Bedrock でマネージドホスティングを開始した。 [1][2][3]
- Amazon Ergo は総パラメータ 1.1兆、アクティブパラメータ 550億の MoE アーキテクチャを採用し、100万トークンのコンテキストと最大 131,072 出力トークンに対応する。 [2][3][6]
- Amazon Bedrock では Amazon Ergo-1.0 を入力 100万トークンあたり 1.00ドル、出力 100万トークンあたり 3.00ドル（Global CRIS）で提供し、ゼロデータ保持（ZDR）およびゼロオペレーターアクセス（ZOA）を備えている。 [3][5]
- Amazon Ergo Open-Weights License は商用利用と配布を許可する一方、12か月間の総売上高が 2,000万ドルを超える Model as a Service 提供者には別途書面契約を義務付けている。 [4]
- SGLang および Miles は 2026年12月1日、NVIDIA Vera Rubin および Blackwell GPU 向けに Amazon Ergo の Day-0 サービングおよび強化学習事後学習サポートを開始した。 [6]
- AWS Bedrock ドキュメントでは Amazon Ergo-1.0 の知識カットオフを 2026年5月としている一方、Hugging Face モデルカードでは 2026年6月としている。 [3][2]

## 年表

- 2026-12-01: Amazon Frontier Model Research が Amazon Ergo（Ergo-1.0）を発表し、Hugging Face でのオープンウェイト公開、Amazon Bedrock でのマネージド推論開始、および Amazon Ergo Open-Weights License の発効を実施。 [1][2][3][4]
- 2026-12-01: SGLang および Miles チームが NVIDIA Vera Rubin、GB300、B300、B200 GPU 向けに Amazon Ergo の Day-0 サービングおよび強化学習事後学習サポートを発表。 [6]

## 出典

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/amazon-ergo (閲覧 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. 公開 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (閲覧 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. 公開 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (閲覧 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. 公開 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (閲覧 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. 公開 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (閲覧 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. 公開 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (閲覧 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. 公開 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (閲覧 2026-12-02; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Amazon Ergo." 版 70244ea5, 2026-12-02. https://mimirwiki.com/ja/wiki/amazon-ergo

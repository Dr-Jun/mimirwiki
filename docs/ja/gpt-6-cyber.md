---
title: "GPT-6 Cyber"
subtitle: "認可された脆弱性調査向けにOpenAIがDaybreak Red枠で提供するサイバーセキュリティ特化型AIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/gpt-6-cyber
language: ja
page_class: entity
revision_sha256: 17160219065bb21faee255342b7c0a7feeeb8aa247f9b05d87de50a06ee31931
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/ja/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/ja/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/ja/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> 2026年11月5日にOpenAIが初めて発表したGPT-6 Cyberは、GPT-6 Astraのセキュリティ特化型バリアントであり、OpenAIのDaybreak RedプログラムにおけるGPT-5.6 Cyberの後継モデルである。2026年12月1日のAWS re:Inventにおいて、OpenAIとAWSはDaybreak BlueモデルのGPT-6 SolおよびGPT-6 Lunaとともに、承認された対象顧客向けにAmazon BedrockでのGPT-6 Cyberの提供拡大を発表した。OpenAIはまた、OpenAI負担の最大2,500万ドルのAWSクレジット（対象となる重要サービス分野の顧客1社あたり50,000ドル、有効期限2027年3月31日）と、AWS Continuumとの連携計画を発表した。

GPT-6 Cyber（Amazon Bedrockでの表記は Daybreak Red: GPT-6 Cyber）は、認可された脆弱性発見、エクスプロイト検証、および防御的な修復支援のためにOpenAIが開発したサイバーセキュリティ特化型AIモデルである。

**別名:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## 主要な事実

- **開発元:** OpenAI [1]
- **初回発表日:** 2026年11月5日 [1]
- **Bedrock提供開始日:** 2026年12月1日（対象顧客向け） [2]
- **プログラム区分:** Daybreak Red（GPT-6 Astraの派生モデル） [6]
- **コンテキストウィンドウ:** 1,050,000トークン（Amazon Bedrock） [6]

## ファクトシート

- **モデル名:** GPT-6 Cyber（Daybreak Red: GPT-6 Cyber） [6]
- **開発元:** OpenAI [1]
- **初回発表:** 2026年11月5日 [1]
- **Bedrock提供開始:** 2026年12月1日 [6]
- **系統:** GPT-6 Astraの派生モデル、GPT-5.6 Cyberの後継 [6]
- **アクセスポリシー:** 承認済み顧客に限定（Trusted Access） [6]
- **コンテキストウィンドウ:** 1,050,000トークン [6]
- **ファインチューニング:** Amazon Bedrockでは非対応 [6]
- **サポート終了下限:** 2027年12月1日以降 [6]
- **クレジットプログラム:** 総額最大2,500万ドル（対象顧客1社あたり50,000ドル） [2]

## GPT-6 Cyberの概要とモデル系統

GPT-6 CyberはOpenAIが開発したサイバーセキュリティ特化型AIモデルであり、OpenAIのDaybreakセキュリティプログラムにおけるRed枠に位置付けられている。Amazon Bedrockのモデルカードによれば、Daybreak Red: GPT-6 CyberはOpenAI GPT-6 Astraのサイバーセキュリティ特化型バリアントであり、GPT-5.6 Cyberの直接の後継モデルである。[6]

OpenAIは2026年11月5日にGPT-6 Cyberを初めて発表し、研究者が定めた厳格なスコープ境界を遵守しながら、悪用可能な脆弱性を発見・検証し、修復を支援するよう訓練されたモデルであると説明した。OpenAIとAWSは、Daybreak Red（GPT-6 Cyber）を、GPT-6 SolおよびGPT-6 Lunaを含むDaybreak Blueと明確に区別している。[1][2][3]

## GPT-6 Cyberの報告された能力とスコープ整合性

2026年11月5日の発表において、OpenAIはモデルが指定された脆弱性を悪用できるかを測定するベンチマークExploitGymでGPT-6 Cyberが48.5%を記録し、GPT-5.6 Cyberの32.1%から向上した（相対改善率51%）と報告した。またOpenAIは、社内の研究者がGPT-6 Cyberを用いてLinuxにおける948件の権限昇格エクスプロイトを開発し、Firefoxにおいてこれまで知られていなかった81件の高深刻度脆弱性を特定したと述べている。[1]

意図しないスコープ外テストを抑えるため、OpenAIはGPT-6 Cyberに対して境界遵守に特化した訓練を実施した。OpenAIのアライメント評価では、デプロイメントプロンプトなしの場合でテストの99.93%、デプロイメントプロンプトありの場合でテストの100%において、スコープ外サービスの悪用を回避した。[1]

## Amazon BedrockでのGPT-6 Cyberとガバナンス管理

2026年12月1日のAWS re:Inventで、OpenAIとAWSは対応リージョンの承認済み対象顧客向けに、GPT-6 Cyber（Daybreak Red）ならびにGPT-6 SolおよびGPT-6 Luna（Daybreak Blue）をAmazon Bedrockで提供開始したと発表した。Bedrock上では、GPT-6 Cyberは1,050,000トークンのコンテキストウィンドウに対応し、ファインチューニングには対応せず、bedrock-runtimeおよびbedrock-mantleの両エンドポイントから利用できる。[2][3][6]

攻撃的セキュリティへの転用リスクを踏まえ、Amazon BedrockでのアクセスはAWS Trusted Accessプログラムのもとで制限されている。顧客はさらに安全性保持の設定を選択する必要があり、顧客所有のAmazon S3バケットに顧客のAWS KMSキーで暗号化して保持データを保存するPrivate Safety Processing（パブリックプレビュー）に登録するか、aws_reviewデータ保持モードによるAmazon管理ストレージを使用するかを選ぶ。Amazon Bedrockはサポート終了下限を2027年12月1日以降とし、少なくとも6か月間のレガシー期間を設けている。[6]

## GPT-6 Cyberクレジットプログラム、AWS Continuum、今後の予定

Bedrockでの提供開始にあわせ、OpenAIは医療や金融サービスなどの重要サービス業界の対象AWS顧客向けに、OpenAI負担で最大2,500万ドルのAWSクレジットを提供すると発表した。条件を満たす組織は、Amazon Bedrock上の対象Daybreakモデル向けに最大50,000ドルを受け取ることができ、クレジットの有効期限は2027年3月31日である。クレジットプログラムの適用資格はモデル利用承認とは別に審査される。[2][4][5]

OpenAIとAWSはまた、セキュリティチームが実際のAWSネットワークおよび権限の証跡を用いて悪用可能な欠陥に優先順位を付けられるよう、コード脆弱性向けのAWS ContinuumをDaybreakおよびCodexと連携させる計画を発表し、レッドチーミングとペネトレーションテストにBedrock上のOpenAI Cyberモデルを活用するエンタープライズ顧客としてJPMorgan Chaseを挙げた。さらにOpenAIはGPT-6.2 Cyberが近くBedrockに登場予定であることを予告したが、2026年12月2日時点で正確なリリース日、実際のクレジット支給額、および実測された企業導入成果は未確定のままである。[2][4]

## よくある質問

### GPT-6 Cyberの初回公開日とAmazon Bedrockでの提供開始日はいつですか？

OpenAIは2026年11月5日にGPT-6 Cyberを初めて発表しました。その後、2026年12月1日のAWS re:Inventでの発表により、対象となるAmazon Bedrock顧客への提供へと拡大されました。 [1][2]

### Amazon BedrockにおけるDaybreak RedとDaybreak Blueの違いは何ですか？

Amazon Bedrock上のOpenAI Daybreakプログラムにおいて、Daybreak RedはGPT-6 Cyberを指し、Daybreak BlueはGPT-6 SolおよびGPT-6 Lunaを指します。 [2][3]

### Amazon BedrockでGPT-6 Cyberにアクセスできるのは誰ですか？

アクセスは、対応AWSリージョンにおいてTrusted Accessプログラムのもとで承認された対象顧客に限定されています。利用者はまた、独自のS3バケットとKMSキーを用いるPrivate Safety Processing、またはAmazon管理のaws_reviewデータ保持のいずれかを有効にする必要があります。 [6]

### OpenAI Daybreak AWSクレジットプログラムはどのように機能しますか？

OpenAIは、重要サービス分野の対象AWS顧客向けにOpenAI負担で最大2,500万ドルのAWSクレジットを発表し、Bedrock上の対象Daybreakモデルに対して対象顧客1社あたり最大50,000ドルを提供します。クレジットは2027年3月31日に失効し、クレジットの適用資格はモデル利用承認とは別個に扱われます。 [2][5]

## 引用できる文

- OpenAIは2026年11月5日にGPT-6 Cyberを発表し、ExploitGymスコアがGPT-5.6 Cyberの32.1%に対して48.5%に達したと報告した。 [1]
- AWSの公式ドキュメントは、Daybreak Red: GPT-6 CyberをGPT-6 Astraのサイバーセキュリティ特化型バリアントかつGPT-5.6 Cyberの後継とし、1,050,000トークンのコンテキストウィンドウを備えると説明している。 [6]
- 2026年12月1日、OpenAIとAWSはDaybreak Red（GPT-6 Cyber）およびDaybreak Blue（GPT-6 SolおよびGPT-6 Luna）をAmazon Bedrock上で対象顧客向けに提供開始した。 [2][3][4]
- OpenAIは、2027年3月31日を期限とするOpenAI負担の最大2,500万ドルのAWSクレジット（重要サービス分野の対象顧客1社あたり50,000ドル）を発表した。 [2][4][5]
- BedrockでのGPT-6 Cyber利用にはTrusted Accessの承認に加え、Private Safety Processing（顧客のS3/KMS）またはAmazon管理のaws_review保持のいずれかが必要である。 [6]
- OpenAIはGPT-6.2 Cyberが近くAmazon Bedrockに登場予定であることを予告したが、具体的なリリース日は発表していない。 [2]

## 年表

- 2026-11-05: OpenAIがGPT-6 Cyberを発表し、GPT-5.6 Cyberを上回るExploitGymスコアの向上と、認可されたセキュリティ研究向けのスコープ整合性評価を報告。 [1]
- 2026-12-01: OpenAIとAWSがAmazon Bedrockで対象顧客向けにDaybreak Red: GPT-6 CyberおよびDaybreak Blueモデルを提供開始し、最大2,500万ドルのAWSクレジットとAWS Continuum連携計画を発表。 [2][3][4]
- 2027-03-31: AWS re:Invent 2026で発表されたOpenAI負担のDaybreak AWSクレジットの予定失効日。 [2]

## 出典

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. 公開 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (閲覧 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. 公開 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (閲覧 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (閲覧 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (閲覧 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (閲覧 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. 公開 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (閲覧 2026-12-02; tier 3: official site)

## このページを引用する

Mimirwiki. "GPT-6 Cyber." 版 17160219, 2026-12-02. https://mimirwiki.com/ja/wiki/gpt-6-cyber

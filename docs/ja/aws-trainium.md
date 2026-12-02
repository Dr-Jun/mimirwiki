---
title: "AWS Trainium"
subtitle: "Amazon Web Servicesが設計したデータセンター向けカスタムAI学習・推論アクセラレータ製品群"
canonical_url: https://mimirwiki.com/ja/wiki/aws-trainium
language: ja
page_class: entity
revision_sha256: 7c77226a2dbeae945deffd281c62eee4ef1ef9ade4905881647eb300b4cfc5ae
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/aws-trainium.md
  txt: https://mimirwiki.com/ja/wiki/aws-trainium.txt
  json: https://mimirwiki.com/ja/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/ja/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Trn1、Trn2、そして3nmプロセスのTrainium3世代（Trn3 UltraServerあたり最大144チップ構成）へと展開するAWS Trainiumは、PyTorch、JAX、HuggingFace、vLLMに対応するAWS Neuron SDKを通じて開発・実行される。2026年12月1日のAWS re:Inventにおいて、Amazonはプロンプトのプリフィル処理をTrainium3が担い、トークンのデコード処理を専用のSRAMベースチップが担うTrainium3SRを限定プレビューとして発表し、Amazon Ergoモデルで毎秒最大2,200出力トークンを達成したと報告した。また、2027年発売予定のTrainium4ではTrainium3比10倍の演算性能を目標としていることも明らかにした。

AWS Trainiumは、Amazon Web Services（AWS）がAmazon EC2およびAmazon Bedrockにおけるディープラーニングの学習と推論ワークロード向けに設計したデータセンター向けカスタムAIアクセラレータ製品群である。

**別名:** Trainium, Trainium3, Trainium3SR, Trainium4

## 主要な事実

- **設計:** Amazon Web Services（AWS） [1]
- **Trn3 UltraServer規模:** 3nm Trainium3チップ最大144基（362 FP8 PFLOPs） [4]
- **Trainium3SR発表日:** 2026年12月1日（SRAM搭載デコード専用チップ） [1]
- **Trainium4目標性能:** Trainium3比10倍の演算性能、2027年発売予定 (時点 2026-12-02) [1]
- **ソフトウェアスタック:** AWS Neuron SDK（PyTorch、JAX、vLLM、NKI） [5]

## ファクトシート

- **製品群:** AWS Trainium [1]
- **開発元:** Amazon Web Services（AWS） [1]
- **カテゴリ:** データセンター向けAI学習・推論アクセラレータ [4]
- **世代構成:** Trn1、Trn2、Trainium3（3nm）、Trainium3SR、Trainium4 [1]
- **Trn3 UltraServer:** 最大144チップ、NeuronSwitch-v1、チップあたり2 TB/s [4]
- **Trainium3SRの役割:** Trainium3によるプリフィル + SRAMベースチップによるデコード [1]
- **Trainium4の計画:** Trainium3比10倍の演算性能（ベンダー目標、2027年） [1]
- **SDK:** AWS Neuron SDK [5]

## AWS Trainiumの概要とAWSカスタムシリコンポートフォリオ

AWS Trainiumは、大規模な機械学習および生成AIモデルの学習と推論提供のためにAmazon Web Servicesが専用設計したAIアクセラレータ製品群である。[1][4] 汎用コンピューティング向けのGravitonプロセッサやセキュリティ・ネットワーキング向けのNitroチップとともにAmazonのカスタムシリコンポートフォリオを構成しており、Amazonはこのポートフォリオの年間売上高ランレートが2026年第2四半期に250億ドルを超えたと報告している。[1]

世代を重ねる中で、AWSはTrn1インスタンス（最大16基のTrainiumチップと100 Gbpsネットワーキング）、Trn2 UltraServer、そしてAWS初の3nmプロセスAIチップであるTrainium3を搭載したTrn3 UltraServerを展開してきた。[4][6]

## AWS Trainium3 UltraServerとAWS Neuron SDK

AWS EC2の公式ドキュメントによると、Amazon EC2 Trn3 UltraServerは最大144基のTrainium3チップを搭載して最大362 FP8 PFLOPsを発揮し、チップあたり2 TB/sの帯域幅を持つNeuronSwitch-v1およびNeuronLink-v4で接続され、EC2 UltraClusters 3.0全体へと拡張する。[4] AWSは、Trn3 UltraServerがTrn2 UltraServerと比較して最大4.4倍の性能、3.9倍のメモリ帯域幅、4倍の電力あたり性能を実現すると説明している。[4]

Trainium上のワークロードはAWS Neuron SDKを通じて実行される。同SDKはオープンソースベースのコンパイラ、ランタイム、プロファイリングツール（Neuron Explorer）、およびNeuron Kernel Interface（NKI）を提供し、コードの書き換えなしでPyTorch、JAX、HuggingFace Optimum Neuron、vLLMをネイティブにサポートしている。[4][5]

## AWS Trainium3SRの推論アーキテクチャとTrainium4ロードマップ

2026年12月1日のAWS re:Inventにおいて、Amazonはトークン生成時のメモリ帯域幅のボトルネックを解消するため、Trainium3SRを限定プレビューとして発表した。[1][2][3] Trainium3SRの分離型（disaggregated）推論スタックでは、演算負荷の高いプロンプトのプリフィル処理をTrainium3が担当し、オンチップSRAMベースの専用コンパニオンチップがデコードフェーズを担当し、単一の高速スケールアウトネットワークとSDKによって統合されている。[1] Amazonの発表によると、オープンウェイトモデルAmazon ErgoはTrainium3単体で毎秒400出力トークン以上、Trainium3SRとの組み合わせで毎秒最大2,200出力トークンを生成する。[1][7]

同じく12月1日の発表で、Amazonは次世代アクセラレータTrainium4について、2027年の発売予定（2027年後半と予測）に向けて学習・推論ともにTrainium3比10倍の演算性能を目標としていると述べた。[1]

## AWS Trainiumの未確認の性能および提供状況

Trainium3、Trainium3SR（Amazon Ergoにおける毎秒2,200トークンの数値を含む）、およびTrainium4の10倍演算目標に関するすべての性能比較は、2026年12月2日時点でベンダー発表の仕様または目標値である。[1][4]

Trainium3SRの第三者機関による独立ベンチマーク、一般提供（GA）開始日、供給数量、ならびにTrainium3SRおよびTrainium4の公開オンデマンド料金については未確認のままである。[1][2]

## よくある質問

### Trainium3とTrainium3SRはAI推論処理をどのように分担しますか？

単一の統合スタック内で、演算負荷の高いプリフィルフェーズ（プロンプトの読み込み）をTrainium3が担当し、メモリ帯域幅が律速となるデコードフェーズ（出力トークンの生成）をTrainium3SRの専用SRAMベースチップが担当します。 [1]

### Amazonが報告したTrainium3SRの性能はどの程度ですか？

Amazonは、Amazon ErgoモデルがTrainium3単体で毎秒400出力トークン以上、Trainium3SRと組み合わせた場合に毎秒最大2,200出力トークンに達したと報告しています。 [1][7]

### AWS Trainium4の現在の状況はどうなっていますか？

Amazonは2026年12月1日、Trainium4がTrainium3比10倍の演算性能を目標として2027年の発売を予定していると表明しており、量産および一般提供はこれからです。 [1]

### AWS Trainiumではどのソフトウェアフレームワークが動作しますか？

開発者はAWS Neuron SDKを利用でき、PyTorch、JAX、HuggingFace TransformersおよびOptimum Neuron、vLLM、さらにNeuron Kernel Interface（NKI）を介したカスタムカーネルに対応しています。 [4][5]

## 引用できる文

- Amazonのカスタムシリコンポートフォリオ（Trainium、Graviton、Nitro）は、2026年第2四半期に年間売上高ランレート250億ドルを超えた。 [1]
- Amazon EC2 Trn3 UltraServerは最大144基の3nm Trainium3チップ（362 FP8 PFLOPs）まで拡張可能で、チップあたり2 TB/sのNeuronLink-v4帯域幅を備える。 [4]
- 2026年12月1日、AmazonはプリフィルにTrainium3、デコードに専用SRAMベースチップを組み合わせたTrainium3SRを発表した。 [1][2][3]
- Amazonは、Amazon ErgoがTrainium3とTrainium3SRの組み合わせで毎秒最大2,200出力トークンを達成したのに対し、Trainium3単体では毎秒400トークン以上であると報告した。 [1][7]
- Amazonは、2027年発売予定のTrainium4についてTrainium3比10倍の演算性能を目標としていると述べた。 [1]

## 年表

- 2026-Q2: AWSのカスタムシリコンポートフォリオ（Trainium、Graviton、Nitro）の年間売上高ランレートが250億ドルを突破。 [1]
- 2026-12-01: AmazonがAWS re:InventでTrainium3SR（SRAMベースデコードコンパニオンチップ）を発表し、2027年向けTrainium4の10倍演算性能目標を更新。 [1][2][3]
- 2027: AWS Trainium4の発売予定時期。 [1]

## 出典

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (閲覧 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. 公開 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (閲覧 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (閲覧 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (閲覧 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (閲覧 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (閲覧 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/amazon-ergo (閲覧 2026-12-02; tier 3: official site)

## このページを引用する

Mimirwiki. "AWS Trainium." 版 7c77226a, 2026-12-02. https://mimirwiki.com/ja/wiki/aws-trainium

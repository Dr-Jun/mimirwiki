---
title: "Lablup AI:GO"
subtitle: "Lablupが開発したローカルデスクトップAIアプリケーション。オープンウェイトモデルと、サンドボックスで隔離されたCoworkファイルエージェントを個人のPC上で直接実行します。2026年11月27日にバージョン2.0へ更新されました。"
canonical_url: https://mimirwiki.com/ja/wiki/lablup-ai-go
language: ja
page_class: entity
revision_sha256: 24592ef029b1932ea0c67849ec0ab024a0679839ad4994fe7faa3089247c5682
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/ja/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/ja/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/ja/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GOは、韓国のAIインフラ企業Lablupが開発したローカルデスクトップアプリで、クラウドサーバーを使わずに、オープンウェイトのAIモデルと自律エージェントを個人のPC上で実行します。2026年11月27日に公開されたAI:GO 2.0では、OSレベルのMicrosoft Execution Containers（MXC）サンドボックスで保護されたフォルダ単位のファイル操作機能Coworkと、マルチエージェントのワークフローであるSquadが導入されました。

Lablup AI:GO（Backend.AI:GOから発展し、2026年のCESで初めて発表）は、韓国のAIインフラソフトウェア企業Lablupが開発したローカルデスクトップアプリケーションです。外部のクラウドサーバーに依存せず、オープンウェイトの言語、画像認識、画像生成、音声モデルを個人のPC上で直接実行します。2026年11月27日にAI:GO 2.0として、個人およびチーム向けに無料・ログイン不要のダウンロード版として公開され、組織向けにはAI:GO Enterpriseも提供されています。本リリースでは、ユーザーが指定したフォルダ内のファイルを読み取り・編集する行動型エージェントのCoworkと、マルチエージェントによるチーム作業のためのSquadが導入されました。ローカル実行のリスクを抑えるため、AI:GO 2.0にはMicrosoft Execution Containers（MXC）に基づくOSレベルのサンドボックスが組み込まれており、許可されていないファイルシステムやネットワークへのアクセスをデフォルトで遮断します。

**別名:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## 主要な事実

- **AI:GO 2.0の公開日:** 2026年11月27日（CES 2026で発表されたBackend.AI:GOの後継） (時点 2026-11-27) [1]
- **ローカルモデルの対応範囲:** 量子化に対応したオープンウェイトの言語、画像認識、画像生成、音声モデル（例: Gemma、Qwen、GPT-OSS） (時点 2026-11-27) [1]
- **エージェントとワークスペースの機能:** Cowork（フォルダ単位のファイル読み取り・編集）とSquad（役割分担型のマルチエージェント連携） (時点 2026-11-27) [2]
- **セキュリティによる隔離:** OSレベルのMicrosoft Execution Containers（MXC）サンドボックスにより、指定外のフォルダや許可されていないネットワークアクセスを遮断 (時点 2026-11-27) [4]

## ファクトシート

- **開発元:** Lablup Inc.（韓国） [1]
- **分類:** ローカル・オンデバイスAIデスクトップアプリケーションおよびエージェントハーネス [1]
- **主要リリース:** AI:GO 2.0（2026年11月27日。CES 2026時点ではBackend.AI:GO） [1]
- **主なエージェント機能:** Cowork（指定フォルダのワークスペース）とSquad（マルチエージェントワークフロー） [2]
- **サンドボックスの構成:** Microsoft Execution Containers（MXC）によるOSレベルのサンドボックス [4]
- **提供版と価格:** 個人・チーム向けは無料（ログイン不要）。組織向けはAI:GO Enterprise [6]

## ローカル実行とフォルダ指定のCowork操作の仕組み

AI:GO 2.0は、オープンウェイトのAIモデルをユーザーのPC上で直接実行し、ファイルを外部のクラウドAPIに送信しません。量子化モデルに対応しており、ハードウェアの速度ベンチマーク機能によって、ユーザーはローカルPCのメモリに合ったモデルサイズを選択できます。[1][3][5] Lablupの Cowork ドキュメントおよび発表資料によると、フォルダ単位のエージェント作業はOSレベルのサンドボックス内で隔離されています。[2][4]

| 機能 | 実行環境 | セキュリティと権限の境界 |
| --- | --- | --- |
| ローカルのオープンウェイトモデル | Gemma、Qwen、GPT-OSS、画像認識、画像生成、音声モデルを、ローカルPCのハードウェア上でオフライン実行 | クラウドアカウントやログインは不要。ローカルでの作業においてデータは端末内に留まる[1][5] |
| Cowork（指定フォルダ型エージェント） | ユーザーが指定したワークスペースフォルダ内のファイルを読み取り・変更し、一括整理、コードのリファクタリング、分析を実行 | Microsoft Execution Containers（MXC）サンドボックスにより保護され、ワークスペース外へのアクセスや許可されていないネットワーク通信を遮断[2][4] |
| Squad（マルチエージェントモード） | 役割に特化したローカルエージェントを連携させ、複雑な複数段階のタスクを処理 | 削除や外部取引などの重要な操作には、ユーザーの明示的な承認が必要[3][4] |

## Backend.AI:GO（CES 2026）からAI:GO 2.0への変遷

Lablupは2026年1月のCES 2026で、オンデバイスのデスクトップ製品を最初にBackend.AI:GOの名称で発表しました。その後、2026年11月27日のバージョン2.0リリースで、製品名をAI:GOとして正式に定めました。[1][7] バージョン2.0では、アプリが単発のローカルチャットから、テキストチャット、画像生成、音声文字起こし、リアルタイムの文書翻訳、Coworkによるワークスペースの自動化、Squadによる協働機能を組み合わせた、実行重視のデスクトップエージェント環境へと拡張されました。[3][5]

## 無料版とAI:GO Enterprise

Lablupは、AI:GO 2.0を個人およびチーム向けに、公式サイトから無料で配布しています。サインインは必須ではありません。[1][6] 企業や研究機関向けには、商用版のAI:GO Enterpriseを提供しています。組織全体でのポリシー配布や、エアギャップ（閉域網）での運用に対応しています。[1][6]

## 2026年11月時点で未検証のベンチマークと外部接続の扱い

2026年11月28日時点で、特定のハードウェア構成やモデルにおける独立したクロスOSのパフォーマンスベンチマーク、および任意の外部接続を有効にした場合の詳細なデータ処理フローは、第三者による検証が行われていません。[1][2]

## よくある質問

### AI:GO 2.0でローカルモデルとフォルダ指定のCowork作業を実行できる環境は何ですか？

AI:GO 2.0は、クラウドサーバーを使わず、個人のPC上でオープンウェイトモデルをローカル実行します。ユーザーが特定のワークスペースフォルダをCoworkに割り当てると、エージェントはOSレベルのMicrosoft Execution Containers（MXC）サンドボックス内で、そのフォルダ内のファイルのみを読み取り・編集します。 [1][2][4]

### AI:GO 2.0はローカルAIエージェントによるシステムファイルの破損をどのように防ぎますか？

AI:GO 2.0には、Microsoft Execution Containers（MXC）を基盤とするOSレベルのサンドボックスが組み込まれています。指定されたフォルダ外へのアクセスを遮断し、許可されていないネットワーク接続をデフォルトで制限します。また、重要な操作にはユーザーの承認を求めます。 [4]

### Lablup AI:GO 2.0は無料で使えますか？

はい。個人とチームは、ログインせずにAI:GO 2.0を無料でダウンロードして利用できます。ポリシー管理やエアギャップでの運用が必要な組織は、商用版のAI:GO Enterpriseを利用できます。 [1][6]

### AI:GO 2.0とBackend.AI:GOの関係は？

AI:GO 2.0（2026年11月27日公開）は、Lablupが2026年のCESでオンデバイスAIソリューションとして初めて紹介したBackend.AI:GOの正式な後継です。 [1][7]

## 引用できる文

- 2026年11月27日、LablupはCES 2026で発表されたBackend.AI:GOの後継として、AI:GO 2.0を正式に公開しました。 [1][7]
- AI:GO 2.0は、クラウドサーバーや必須のログインを使わずに、オープンウェイトの言語、画像認識、画像生成、音声モデルを個人のPC上でローカル実行します。 [1][5]
- AI:GO 2.0は、フォルダ単位のファイル操作を行うCoworkと、マルチエージェントのワークフローであるSquadを導入し、OSレベルのMicrosoft Execution Containers（MXC）サンドボックスで隔離しています。 [2][3][4]
- Lablupは無料版に加えて、組織向けのポリシー配布や閉域網での運用に対応するAI:GO Enterpriseを提供しています。 [1][6]

## 年表

- 2026-01: LablupがCES 2026で、オンデバイスAIデスクトップソリューションBackend.AI:GOを発表。 [7]
- 2026-11-27: LablupがCoworkのワークスペースエージェント、Squadのマルチエージェントモード、MXCサンドボックスを備えたAI:GO 2.0を公開。 [1][3][4]

## 出典

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. 公開 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (閲覧 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (閲覧 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. 公開 2026-11-27. https://www.etnews.com/20261127000331 (閲覧 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. 公開 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (閲覧 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. 公開 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (閲覧 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. 公開 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (閲覧 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). 公開 2026-01. https://www.mk.co.kr/news/business/11923297 (閲覧 2026-11-28; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Lablup AI:GO." 版 24592ef0, 2026-11-28. https://mimirwiki.com/ja/wiki/lablup-ai-go

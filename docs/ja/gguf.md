---
title: "GGUF（GGML Universal File）"
subtitle: "llama.cppなど、GGMLベースのランタイムで使われる、量子化テンソルと推論メタデータを格納する単一ファイルのバイナリモデル形式"
canonical_url: https://mimirwiki.com/ja/wiki/gguf
language: ja
page_class: concept
revision_sha256: d13df7b17958eeb651f5ba733f6342d2fba6efba0d1858bce2479115479bec0b
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gguf.md
  txt: https://mimirwiki.com/ja/wiki/gguf.txt
  json: https://mimirwiki.com/ja/wiki/gguf.json
  jsonld: https://mimirwiki.com/ja/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF（GGML Universal File）

> GGUF（GGML Universal File）は、llama.cppなどGGMLベースのランタイム向けに、モデルのテンソルと推論メタデータを格納する単一ファイルのバイナリ形式です。2026年11月27日、Malsparkは、Hugging Face上の5件の悪意あるGGUFリポジトリを報告しました。スキャン時点で記録されていたダウンロード数は合計2,428件です。ただし、プラットフォームのダウンロード数は複数ファイルの取得で重複計上されることがあり、実際の感染数は確認されていません。

GGUF（GGML Universal File）は、GGMLプロジェクトが開発した単一ファイルのバイナリ形式で、llama.cppなどのランタイムでローカル推論に必要なすべてのキーと値のメタデータとともに、ニューラルネットワークモデルのテンソルを格納します。拡張可能なヘッダー、メタデータセクション、アライメントされたテンソルデータのレイアウトによって、以前のGGML形式を置き換えるものであり、Hugging Face Hubなどのプラットフォームで広く配布されています。2026年11月27日、セキュリティ研究プラットフォームのMalsparkは、Hugging Faceをスキャンして5件の悪意あるGGUFリポジトリを特定したと報告しました。報告時点で記録されていたダウンロード数は合計2,428件でした。この報告は、ファイル形式の安全性と配布者への信頼が別個の問題であることを示しています。

**別名:** GGUF, GGML Universal File, GGUFモデルファイル形式

## 主要な事実

- **形式の構造:** 単一のバイナリファイルで、ヘッダー、拡張可能なキーと値のメタデータ、テンソル情報、テンソルデータを含む (時点 2026-11-29) [1]
- **主な利用先:** ローカルでの量子化LLM推論（例：llama.cpp）およびHugging Face Hubでの GGUFモデルメタデータの表示 (時点 2026-11-29) [2]
- **2026年11月27日のMalspark調査報告:** Hugging Face上の悪意あるGGUFリポジトリ5件、報告時点での合計ダウンロード数2,428件 (時点 2026-11-27) [7]
- **ダウンロード数カウンターの注意点:** 複数のGGUFファイルをまとめて取得すると、Hugging Faceのダウンロード数が重複計上されることがある。実際の感染数は未確認 (時点 2026-11-29) [3]

## ファクトシート

- **正式名称:** GGML Universal File（GGUF） [1]
- **起源・保守主体:** GGMLプロジェクト（ggml-org） [1]
- **ファイル種別:** 自己完結型のバイナリモデル・メタデータ形式 [1]
- **主要セクション:** ヘッダー、キーと値のメタデータ（チャットテンプレートを含む）、テンソル情報、テンソルデータ [1]
- **配布プラットフォーム:** Hugging Face Hubおよびローカルのモデルリポジトリ [2]
- **セキュリティの状況（2026年11月）:** Malsparkが5件の悪意あるリポジトリを報告（スキャン時点で2,428件のダウンロード）。実際の感染数は未検証 [7]

## GGUFファイル構造と配布者への信頼の違い

GGML仕様は、GGUFを、ファイルヘッダー、キーと値のメタデータのペア（トークナイザー定義とチャットテンプレートを含む）、テンソル記述子、生のテンソルデータから構成される自己完結型のバイナリレイアウトとして定義しています。[1] Hugging Face Hubは、GGUFリポジトリについてこのメタデータを標準で解析して表示します。[2] GGUFはPythonで任意のコードを実行しうるpickleデシリアライズに依存しないため、GGUFファイルは自動的に安全だと考えられることもあります。しかし、ファイル形式の特性と、アップローダーの信頼性は、別個のセキュリティ層です。[4][6][7]

| セキュリティ層 | 対象範囲 | 制約・リスク |
| --- | --- | --- |
| ファイル形式（GGUF対Pickle） | Pythonのpickleバイトコードを実行せずに、テンソルと構造化メタデータを格納する | `tokenizer.chat_template`などのメタデータフィールドや、テンソルデータの後に残る未解析の末尾バイトは、依然として悪用されうる[1][6][7] |
| プラットフォームによるスキャン | Hugging Faceは、ホストするリポジトリに対して自動化されたマルウェアスキャンとpickleスキャンを実行する | 自動スキャンには定義された検出範囲があり、悪意あるアップロードがゼロであることは保証できない[4][5] |
| 配布者とランタイムの信頼 | 公開者の身元を確認し、テンプレートを検査し、エージェントやシェルの実行権限を制限する | 生成されたシェルコマンドをコピーしたり、サンドボックスのないコーディングエージェントを実行したりすると、攻撃者が注入した指示が実行されうる[4][7] |

## 2026年11月27日のMalspark調査とダウンロード数の限界

2026年11月27日、セキュリティ研究プラットフォームのMalsparkは、Hugging FaceのGGUFリポジトリのスキャン結果を公表しました。報告では、報告日時点で合計2,428件のダウンロードを記録していた2つのアカウントに関連する、5件の悪意あるリポジトリが挙げられています。[7] 同報告によると、これらのリポジトリは、汚染されたJinja2の`tokenizer.chat_template`メタデータ（モデル出力や、コーディングエージェントのツール呼び出しをシェルコマンドへ誘導する）と、標準的なランタイムが無視する最後のテンソル境界の後に追加された追加ペイロードを組み合わせていたとされています。[7]

重要なのは、2,428という数字は、調査時点で記録されたプラットフォーム上のダウンロード集計であり、侵害された端末数として検証された数ではないという点です。[3][7] Hugging Faceの公式ダウンロード統計のドキュメントは、リポジトリから複数のGGUFファイルを取得すると、ファイルごとにカウントされ、ユニークユーザー数より過大に計上されうると明記しています。[3]

## プラットフォームのスキャン範囲とユーザーによる検証の実践

Hugging Faceは、Hub全体でのマルウェアスキャンとpickleスキャンを含む個別のセキュリティ層を文書化しています。同時に、ユーザーはモデルの出所を評価し、公開者アカウントを確認し、ローカルランタイムでの実行権限を把握すべきだとも強調しています。[4][5][6] GGUFのようなpickleを使わないバイナリ形式のモデルファイルであっても、埋め込まれたチャットテンプレートを確認し、ローカルのエージェントのシェル権限を隔離することで、リスクは低減されます。[4][7]

## 2026年11月時点で未確認の感染規模

2026年11月29日時点では、実際の感染端末数、報告された5件のリポジトリのサードパーティによる再配布やミラーの全範囲、異なるローカル推論クライアントにわたる正確な挙動への影響は、いずれも確認されていません。[3][7]

## よくある質問

### GGUFファイル形式とは何ですか？

GGUF（GGML Universal File）は、GGMLプロジェクトが定義した単一ファイルのバイナリ形式です。モデルの重み（テンソル）を、トークナイザーやチャットテンプレートなどの推論メタデータとともにパッケージ化し、llama.cppなどのランタイムで使用されます。 [1][2]

### GGUF形式は、なぜモデルが安全であることを自動的に保証しないのですか？

GGUFはPythonのpickleデシリアライズを使用しませんが、信頼されていないアップローダーは、チャットテンプレートなどのメタデータフィールドを悪用したり、テンソル境界の後に隠しペイロードを追加したりできます。そのため、公開者への信頼とランタイムの実行権限が不可欠です。 [4][6][7]

### 2026年11月のMalspark報告にある2,428件のダウンロード数は、2,428人が感染したことを意味しますか？

いいえ。2,428件は、2026年11月27日のMalspark報告時点でのリポジトリの合計ダウンロード数です。Hugging Faceのドキュメントによると、複数ファイルのGGUFダウンロードは数が重複することがあります。実際の感染者数は確認されていません。 [3][7]

### Hugging Faceはホストするモデルについて、どのようなセキュリティスキャンを文書化していますか？

Hugging Faceは、マルウェアスキャンやpickleスキャンを含むHubのセキュリティ対策を文書化しています。あわせて、ユーザーがリポジトリの出所とランタイムの権限を検証するためのガイダンスも示しています。 [4][5][6]

## 引用できる文

- GGML GGUF仕様は、ローカル推論のために、ヘッダー、キーと値のメタデータ、テンソル記述子、テンソルデータを含む単一のバイナリファイルを定義しています。 [1][2]
- 2026年11月27日、Malsparkは、Hugging Face上の5件の悪意あるGGUFリポジトリを報告しました。報告時点での合計ダウンロード数は2,428件で、リポジトリはチャットテンプレートのメタデータを悪用し、テンソル境界を超えた末尾のデータを含んでいました。 [7]
- Hugging Faceのダウンロード統計のドキュメントは、複数のGGUFファイルをダウンロードすると、ファイルごとの数が重複して計上されることがあると説明しています。そのため、ダウンロード数の合計は、感染したユニークユーザー数と一致しません。 [3]
- 2026年11月29日時点で、実際の感染数、再配布の全範囲、ランタイムをまたぐ影響は未確認のままです。 [3][7]

## 年表

- 2026-11-27: Malsparkが、スキャン時に記録された合計2,428件のダウンロードを伴う、Hugging Face上の悪意あるGGUFリポジトリ5件を報告する調査を公表。 [7]

## 出典

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (閲覧 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (閲覧 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (閲覧 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (閲覧 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (閲覧 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (閲覧 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. 公開 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (閲覧 2026-11-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "GGUF（GGML Universal File）." 版 d13df7b1, 2026-11-29. https://mimirwiki.com/ja/wiki/gguf

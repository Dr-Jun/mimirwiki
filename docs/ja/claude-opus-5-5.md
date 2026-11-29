---
title: "Claude Opus 5.5"
subtitle: "Anthropic の Claude 5.5 ファミリーのモデルで、2026年9月22日に公開。100万トークンのコンテキストウィンドウ、最大12万8,000トークンの出力、API モデル ID は claude-opus-5-5"
canonical_url: https://mimirwiki.com/ja/wiki/claude-opus-5-5
language: ja
page_class: entity
revision_sha256: 26f8acf0b201dd47aeaf4c4c07cd969d1334006b1a9f6674c78badebe280457b
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/ja/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/ja/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/ja/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> Claude Opus 5.5（API ID: claude-opus-5-5）は、2026年9月22日に Anthropic が公開した Claude 5.5 ファミリーのモデルで、テキストと画像の入力、テキストの出力、100万トークンのコンテキストウィンドウ、最大12万8,000出力トークンに対応します。2026年11月には、nanoGPT のデバッグタスクを対象とした予備的なコーディング研究で、タスクの枠組みを変えるとモデルのターン数が19%増えることが観察されました。これは API のレート制限とは別の話です。

Claude Opus 5.5（Claude API のモデル ID: claude-opus-5-5）は、Anthropic の Claude 5.5 ファミリーに属するフロンティア言語モデルで、2026年9月22日に正式公開されました。Anthropic の公式モデルドキュメントによると、Claude Opus 5.5 はテキストと画像を入力として受け付け、テキストを出力します。100万トークンのコンテキストウィンドウに対応し、1回の応答で最大12万8,000出力トークンまで生成できます。2026年11月下旬には、研究者 Xinya Du が nanoGPT のデバッグタスクで行った予備的なコーディング実験（81回の実行すべてで正しい修正に到達した一方、タスクの枠組みを変えるとモデルのターン数が19%増加）が、個人のサブスクリプション利用上限を比較する開発者間の議論とともに、改めて技術的な議論を呼びました。

**別名:** claude-opus-5-5, Anthropic Claude Opus 5.5, クロード・オーパス 5.5

## 主要な事実

- **公開日と API モデル ID:** 2026年9月22日公開。API モデル ID: claude-opus-5-5 (時点 2026-09-22) [1]
- **対応モダリティ:** テキストと画像の入力、テキストの出力 (時点 2026-11-29) [2]
- **コンテキストウィンドウと出力上限:** 100万トークンのコンテキストウィンドウ、最大12万8,000出力トークン (時点 2026-11-29) [2]
- **2026年11月の予備的コーディング研究:** nanoGPT のデバッグ実行81回すべてで正しい修正に到達。タスクの枠組みに応じてモデルのターン数が19%増加 (時点 2026-11-29) [6]

## ファクトシート

- **開発元:** Anthropic [1]
- **モデルファミリー:** Claude 5.5 [1]
- **公開日:** 2026年9月22日 [1]
- **Claude API モデル ID:** claude-opus-5-5 [2]
- **入力 / 出力:** テキストと画像の入力 / テキスト出力 [2]
- **コンテキスト / 最大出力:** 1,000,000 トークン / 128,000 トークン [2]

## 対応する入出力と API 仕様

Anthropic は2026年9月22日に Claude Opus 5.5 を公開し、Claude Developer Platform でモデル識別子 `claude-opus-5-5` として提供しています。[1][2] 公式のモデルドキュメントでは、テキストと画像の入力、テキスト出力、100万トークンのコンテキストウィンドウ、最大12万8,000トークンの出力長に対応すると記載されています。[2][3] また、Anthropic のエンジニアリング関連ドキュメントでは、拡張思考（extended thinking）の制御やトークンコストの管理方法が示されており、リクエスト数とトークン数（毎分）で測定されるワークスペース単位の API レート制限についても説明されています。[4][5]

## コーディング実験におけるモデルのターン数と利用上限の読み分け方

2026年11月には、Claude Opus 5.5 に関する2つの別個の議論が AI エンジニアリングのコミュニティで広がりました。1つは、タスクの枠組みの言い回しが Claude Code の挙動にどう影響するかを調べた研究者 Xinya Du の予備的研究、もう1つは個人のサブスクリプション利用量に関するコミュニティ上の体験談です。[5][6] これらの報告を正確に読むには、次の3つの指標を区別する必要があります。[4][5][6]

| 指標 | 測定対象 | 2026年11月時点の対象範囲 |
| --- | --- | --- |
| 実験でのモデルのターン数 | ベンチマークタスクを完了するまでのエージェント的な推論・ツール呼び出しのステップ数 | Xinya Du の2026年11月の予備研究（nanoGPT のデバッグ）では、81回中81回で正しい修正に到達し、特定のタスク枠組みの条件下でモデルのターン数が19%増加しました[6] |
| API のレート制限とトークンコスト | Claude API における毎分のリクエスト数・トークン数、および課金される入力・出力・思考トークン | Anthropic が公開している API のティアと思考制御の仕組みに従う[4][5] |
| コンシューマー向けサブスクリプションの利用量 | 個人のコンシューマー向けプランで利用者が報告した利用上限（体験談ベース） | 個人の体験であり、制御された API やベンチマークの指標とは同じ意味で扱えない[5] |

## 2026年11月の nanoGPT タスク枠組み研究の範囲

2026年11月の予備研究『*Does Task Framing Change How Claude Code Works?*』で、Xinya Du は Claude Opus 5.5 を nanoGPT のデバッグ実行81回で検証しました。[6] 81回の実行はすべて正しいバグ修正を生成しましたが、タスクのプロンプトの枠組みを変えると、必要なモデルのターン数が19%増加しました。[6] 測定は1つのモデル、1系統のコードベース（nanoGPT）、特定のプロンプト枠組みのプロトコルで行われたため、この19%のターン数の差は、そのような実験条件にのみ当てはまり、あらゆるコーディング作業に一般化できるものではありません。[6]

## 2026年11月時点で未検証の再現性と課金への影響

2026年11月29日時点で、19%のターン数増加が他のモデルや長期的なリポジトリでも再現されるか、異なるタスク枠組みで実際の API 課金にどのような差が出るか、そして個人のサブスクリプションに関するコミュニティ上の投稿の背景にあるプランやセッション設定は、いずれも未検証のままです。[5][6]

## よくある質問

### Claude Opus 5.5 はどのような入出力と上限に対応していますか？

2026年9月22日に API ID claude-opus-5-5 で公開された Claude Opus 5.5 は、テキストと画像の入力、テキスト出力、100万トークンのコンテキストウィンドウ、最大12万8,000出力トークンに対応しています。 [1][2][3]

### 2026年11月のコーディング実験は Claude Opus 5.5 について何を示しましたか？

Xinya Du の nanoGPT デバッグタスクに関する予備研究では、81回の実行がすべて正しい修正に到達した一方、タスクの言い回しによってモデルのターン数が19%増加しました。この結果は、そのモデル、タスク、実験設定に限って当てはまります。 [6]

### 実験でのモデルのターン数は、API のレート制限やサブスクリプションの上限と同じですか？

いいえ。実験でのモデルのターン数は特定のテストにおけるエージェントのステップ数を数えるものですが、API のレート制限は Claude Platform における毎分のリクエスト数とトークン数を制御します。一方、コンシューマー向けサブスクリプションに関する投稿は個人のアカウントでの体験を反映したものです。 [4][5][6]

### 開発者は Claude API で推論トークンの使用量をどう管理できますか？

Anthropic は、拡張思考を制御する方法とコスト管理に関するドキュメントを、公開された API レート制限のガイドラインとともに提供しています。 [4][5]

## 引用できる文

- Anthropic は、Claude 5.5 ファミリーの一員として、Claude Opus 5.5（API モデル ID: claude-opus-5-5）を2026年9月22日に公開しました。 [1][2]
- Claude Platform の公式ドキュメントでは、Claude Opus 5.5 について、テキストと画像の入力、テキスト出力、100万トークンのコンテキストウィンドウ、12万8,000トークンの最大出力上限が挙げられています。 [2][3]
- Xinya Du の2026年11月の nanoGPT デバッグタスクに関する予備研究では、81回中81回で正しい修正に到達した一方、タスクの言い回しによってモデルのターン数が19%増加しました。 [6]
- 2026年11月29日時点で、他のモデルを含む独立した再現、実際の課金差、コミュニティの利用上の体験談の背景にある個人のプラン条件は、未検証のままです。 [5][6]

## 年表

- 2026-09-22: Anthropic が Claude Opus 5.5（claude-opus-5-5）を正式発表。100万トークンのコンテキストウィンドウと最大12万8,000出力トークンを備える。 [1][2]
- 2026-11: 研究者 Xinya Du が、Claude Opus 5.5 を用いた nanoGPT デバッグタスクでの Claude Code におけるタスク枠組みの影響に関する予備研究を公開。 [6]

## 出典

1. Introducing Claude Opus 5.5. Anthropic. 公開 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (閲覧 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (閲覧 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (閲覧 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (閲覧 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (閲覧 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. 公開 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (閲覧 2026-11-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Claude Opus 5.5." 版 26f8acf0, 2026-11-29. https://mimirwiki.com/ja/wiki/claude-opus-5-5

---
title: "Upstage Solar Mini 4.5"
subtitle: "Upstageの小型言語モデル。総パラメータ数350億、アクティブパラメータ数30億で、2026年12月3日の正式リリースに先立ちAPIプレビューで提供"
canonical_url: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
language: ja
page_class: entity
revision_sha256: 4e7278ee209f5d35f0a88494bc7328004782d268c134922ccd910b80ca7b8a08
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

# Upstage Solar Mini 4.5

> Upstage Solar Mini 4.5は、2026年12月3日の正式リリースに先立ち、11月23日に早期アクセスプレビューで公開された。英語・韓国語・日本語に対応し、コンテキスト長は512Kトークン、最大出力は128Kトークン。チャット、設定可能な推論、JSON Schemaによる構造化出力、ツール呼び出し、ステートレスなResponses APIに対応する。プレビュー料金は定価の90%引きで、100万トークンあたり入力0.01ドル、出力0.04ドル。

Upstage Solar Mini 4.5は、韓国のAI企業Upstageが開発した小型の大規模言語モデルである。総パラメータ数は350億（うちアクティブパラメータは30億）で、512Kトークンのコンテキストウィンドウを備える。2026年11月23日に、モデルID `solar-mini-4-5-preview` でAPIプレビューとして初めて公開された。

**別名:** Solar Mini 4.5, solar-mini-4-5-preview, Solar Mini 4.5 Preview

## 主要な事実

- **パラメータ数とコンテキスト:** 総パラメータ数350億、アクティブパラメータ数30億。コンテキストウィンドウは512Kトークン、最大出力は128Kトークン (時点 2026-11-30) [1]
- **プレビューと正式リリースの日程:** 2026年11月23日にプレビュー公開。正式リリースは2026年12月3日予定（`solar-mini-4-5` に自動転送） (時点 2026-11-30) [1]
- **API料金（プレビュー料金と定価）:** プレビュー料金は定価の90%引き。100万トークンあたり入力0.01ドル、出力0.04ドル、キャッシュ済み0.001ドル（定価は順に0.10ドル、0.40ドル、0.01ドル） (時点 2026-11-30) [1]
- **対応言語:** 英語、韓国語、日本語（入力・出力ともに対応。学習データの収録期限は2026年8月） (時点 2026-11-30) [1]

## ファクトシート

- **開発元:** Upstage [1]
- **モデルID:** `solar-mini-4-5-preview`（2026年12月3日から `solar-mini-4-5` に自動転送） [1]
- **パラメータ数:** 総数350億、アクティブ30億 [1]
- **コンテキスト長と出力上限:** コンテキスト長512Kトークン、最大出力128Kトークン [1]
- **学習データの収録期限:** 2026年8月 [1]
- **提供環境:** Upstage Console、Playground、OpenRouter、オンプレミス [1]

## Upstage Solar Mini 4.5の仕様とリリース日程

**Upstage Solar Mini 4.5**は、Upstageの小型言語モデルシリーズ「Solar」の次世代モデルで、**2026年11月23日**に `solar-mini-4-5-preview` として早期アクセスプレビューで公開された [1][2]。Upstage Consoleのドキュメントによると、このモデルはスパースアーキテクチャを採用し、**総パラメータ数は350億、アクティブパラメータ数は30億**である。**512Kトークンのコンテキストウィンドウ**と**最大128Kトークンの出力**に対応する。学習データの収録期限は**2026年8月**で、**英語、韓国語、日本語**の入出力に対応する [1]。

Upstageのモデルカードと変更履歴によると、**Solar Mini 4.5**の正式リリースは**2026年12月3日**に予定されており、同日以降、`solar-mini-4-5-preview` 宛てのすべてのAPIリクエストは `solar-mini-4-5` に自動転送される [1][2]。Upstageが挙げる提供環境には、**Upstage Console**、ブラウザ上の**Playground**（APIキーなしで無料試用可能）、**OpenRouter**、**オンプレミス**での導入が含まれる [1]。

## Upstage Solar Mini 4.5の推論、構造化出力、ツール呼び出し、Responses API

Upstageは、`solar-mini-4-5-preview` の主要な生成機能として、Chat CompletionsおよびOpenAI互換のステートレスな**Responses API（`POST /v1/responses`）**で提供する以下の4項目を挙げている [1][3][4][5][6]。 - **推論の設定（`reasoning_effort`）**。`reasoning_effort` を省略するか `none` に設定すると、推論は**既定で無効**となる。`low`、`medium`、`high`、`xhigh`、`max` のいずれかを指定すると、段階的な推論が有効になり、その過程を示す記録が `message.reasoning` に返される [3]。 - **構造化出力**。開発者が指定する**JSON Schema**に応答を準拠させ、機械で一定の規則に従って解析できるようにする [1][4]。 - **ツール呼び出し**。複数のステップからなるエージェント型ワークフローで、カスタム関数や外部ツールのスキーマを定義できる [1][5]。 - **ステートレスなResponses API**。`/v1/responses` では `solar-mini-4-5-preview` をモデルIDとして指定できる。呼び出し元は、単一の文字列を渡すか、型付きの会話項目の配列を再送する [6]。

## Upstage Solar Mini 4.5のプレビュー料金とAPIデータのプライバシー

プレビュー期間中、Upstageは `solar-mini-4-5-preview` を**定価の90%引き**で提供する。100万トークンあたりの料金は、**入力0.01ドル**、**出力0.04ドル**、**キャッシュ済み0.001ドル**である。公表されている定価は、同じく100万トークンあたり**入力0.10ドル**、**出力0.40ドル**、**キャッシュ済み0.01ドル**である [1][2]。

データのプライバシーについて、Upstageのモデルドキュメントでは、`solar-mini-4-5-preview` のAPIに送信された入力データについて、サービス提供に必要であり、かつその旨が明記されている場合を除き、**収集せず**、**モデルの学習に使用せず**、**保存しない**としている [1]。

## Upstage Solar Mini 4.5の記述範囲と未確認事項

上記のパラメータ値、機能の対応状況、料金、リリース日程は、すべて**2026年11月30日**時点のUpstage Consoleの公式モデルカード、変更履歴、API機能ガイドに基づく [1][2][3][4][5][6]。2026年12月3日に正式提供への移行が実際に行われるかどうか、正式提供後の料金改定の有無、独立した第三者による精度と応答遅延のベンチマークは、現時点で確認されていない [1][2]。

## よくある質問

### Upstage Solar Mini 4.5のパラメータ数とコンテキスト長はどのくらいか？

Upstage Consoleのドキュメントによると、Solar Mini 4.5 Previewの総パラメータ数は350億、アクティブパラメータ数は30億である。コンテキストウィンドウは512Kトークン、最大出力は128Kトークンである。 [1]

### Solar Mini 4.5はいつプレビューから正式提供に移行するか？

Upstageは、Solar Mini 4.5の正式リリースを2026年12月3日に予定しており、同日以降、`solar-mini-4-5-preview` 宛てのリクエストは `solar-mini-4-5` に自動転送されると発表した。 [1][2]

### `solar-mini-4-5-preview` の推論はどのように設定するか？

`reasoning_effort` を省略するか `none` に設定すると、推論は無効になる。`low`、`medium`、`high`、`xhigh`、`max` のいずれかを指定すると推論が有効になり、その過程を確認できる出力が `message.reasoning` に返される。 [3]

### Solar Mini 4.5 PreviewのAPI利用料金はいくらか？

プレビュー期間中、Upstageは定価（100万トークンあたり入力0.10ドル、出力0.40ドル、キャッシュ済み0.01ドル）から90%引きの料金を適用する。実際の請求額は、100万トークンあたり入力0.01ドル、出力0.04ドル、キャッシュ済み0.001ドルである。 [1]

## 引用できる文

- Upstageは2026年11月23日に `solar-mini-4-5-preview` を公開した。総パラメータ数は350億、アクティブパラメータ数は30億で、コンテキストウィンドウは512Kトークン、最大出力は128Kトークンである。 [1][2]
- Solar Mini 4.5の正式リリースは2026年12月3日に予定されており、同日から `solar-mini-4-5-preview` 宛てのリクエストは `solar-mini-4-5` に自動転送される。 [1][2]
- `solar-mini-4-5-preview` では、`reasoning_effort` を省略するか `none` に設定すると推論は既定で無効となり、`low` から `max` までの設定値を指定すると有効になる。構造化出力、ツール呼び出し、`/v1/responses` にも対応する。 [1][3][4][5][6]
- プレビューのAPI料金は定価の90%引きで、100万トークンあたり入力0.01ドル、出力0.04ドル、キャッシュ済み0.001ドルである。Upstageは、APIに送信された入力データを学習に使用しないとしている。 [1]

## 年表

- 2026-11-23: Upstageが `solar-mini-4-5-preview`（総パラメータ数350億、アクティブパラメータ数30億、コンテキスト長512Kトークン）をUpstage Console、Playground、OpenRouterで定価の90%引きで公開。 [1][2]
- 2026-12-03: `solar-mini-4-5` の正式リリース予定日。`solar-mini-4-5-preview` 宛てのリクエストは自動転送される。 [1][2]

## 出典

1. Solar Mini 4.5 Preview | Upstage Console. Upstage. 公開 2026-11-23. https://console.upstage.ai/docs/models/solar-mini-4-5-preview (閲覧 2026-11-30; tier 3: official site)
2. Changelog | Upstage Console Updates and New Features. Upstage. 公開 2026-11-23. https://console.upstage.ai/docs/resources/changelog (閲覧 2026-11-30; tier 3: official site)
3. Reasoning with Solar | Upstage reasoning_effort Guide. Upstage. https://console.upstage.ai/docs/capabilities/generate/reasoning (閲覧 2026-11-30; tier 3: official site)
4. Get Structured JSON from LLMs | Upstage Output Control. Upstage. https://console.upstage.ai/docs/capabilities/generate/structured-outputs (閲覧 2026-11-30; tier 3: official site)
5. Enable Tool Calling with LLMs | Upstage AI Agents. Upstage. https://console.upstage.ai/docs/capabilities/generate/tool-calling (閲覧 2026-11-30; tier 3: official site)
6. Responses API for Developers | Upstage OpenAI-Compatible Responses. Upstage. https://console.upstage.ai/api/responses (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "Upstage Solar Mini 4.5." 版 4e7278ee, 2026-11-30. https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5

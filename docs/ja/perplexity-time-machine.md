---
title: "Perplexity Time Machine"
subtitle: "PerplexityのSearch APIとContext APIで、指定した過去時点のウェブ検索と保存済みスナップショットの取得を行う機能"
canonical_url: https://mimirwiki.com/ja/wiki/perplexity-time-machine
language: ja
page_class: concept
revision_sha256: 596378f22136d1d9facbabfa324fe91def5ddc83c31a6509ecfa75bf87be9031
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/ja/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/ja/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/ja/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> `POST /search`と`POST /v1/context`にRFC 3339形式の` snapshot_as_of`タイムスタンプを渡すと、指定時点より後の情報が混入しないウェブ検索を実行し、対応する保存済みスナップショットを取得できる。指定できるのはリクエスト時点から過去365日以内で、未来の日時は指定できない。利用ティア1〜5では、Time Machine専用の利用枠がAPIごとに合計50リクエスト設けられている。

Perplexity Time Machineは、PerplexityのSearch APIとContext APIで利用できる時点指定型の取得機能である。`snapshot_as_of`に過去の日時を指定すると、その時点以前に保存されたコピーのみを対象にウェブページを検索・取得できる。

**別名:** Time Machine（Perplexity API）, snapshot_as_of

## 主要な事実

- **主要パラメータ:** `snapshot_as_of`（タイムゾーン付きのRFC 3339形式のタイムスタンプ） (時点 2026-11-30) [1]
- **指定可能な期間:** リクエスト時点から過去365日以内。未来のタイムスタンプはHTTP 400で拒否される (時点 2026-11-30) [1]
- **対応エンドポイント:** Search API（`POST /search`）、Context API（`POST /v1/context`）、およびAgent APIの`web_search`と`fetch_url`のフィルター (時点 2026-11-30) [1]
- **利用上限（ティア1〜5）:** Time MachineのリクエストはSearch APIとContext APIでそれぞれ合計50件。上限を超えるとHTTP 429が返る (時点 2026-11-30) [1]

## ファクトシート

- **提供元:** Perplexity AI [1]
- **パラメータ名:** `snapshot_as_of` [1]
- **タイムスタンプ形式:** タイムゾーン付きのRFC 3339形式（Pythonの`datetime`、TypeScriptの`Date`） [1]
- **対応するSDKの最小バージョン:** `perplexityai` 0.50.0以降（Python）、`@perplexity-ai/perplexity_ai` 0.45.0以降（TypeScript） [1]
- **さかのぼれる期間:** リクエスト日から最大365日前まで [1]
- **APIの基本料金:** Search APIは1,000リクエストあたり5.00米ドル（Fast Searchは1.00米ドル）。Context APIは`ok`または`not_modified`のステータスで返されたURLごとに課金 [3]

## Perplexity Time Machineの`snapshot_as_of`の仕組み

**Perplexity Time Machine**では、`POST /search`と`POST /v1/context`に取得の基準時点を指定する`snapshot_as_of`パラメータが追加される。これにより、エージェントの評価や予測のバックテストなどで、過去のある時点で知り得た情報だけを検索できる [1][6][7]。Perplexityは、ウェブページをインデックスに登録するたびに、保存日時を記録したコピーを保存する。`snapshot_as_of`が指定されると、ページ上に記載された日付の代わりに**コピーの保存日時**を基準時点と照合し、その時点以前に保存された最新のコピーを返す [1]。

`snapshot_as_of`には、`2026-11-01T00:00:00Z`のようにタイムゾーンを含む**RFC 3339**形式のタイムスタンプを指定する。未来の日時や**365日**より前の日時を指定するとHTTP 400（`invalid_request`）が返る。また、検索レスポンスには`last_updated`フィールドが含まれない [1]。公式SDKで利用するには、Pythonでは`perplexityai` **0.50.0以降**（タイムゾーン付きの`datetime`）、TypeScriptでは`@perplexity-ai/perplexity_ai` **0.45.0以降**（`Date`）が必要である。同じパラメータは、Agent APIの`web_search`および`fetch_url`ツールのフィルターでも利用できる [1]。

## Perplexity Time MachineでSearch APIとContext APIを使う2段階の手順

Perplexityでは、指定時点のページの検索とページ全文の取得を、2つのエンドポイントで行う [1][4][5]。 - **Search API（`POST /search`）**は、順位付けされた検索結果を返す。各結果の`title`、`snippet`、`date`は、`snapshot_as_of`で指定された時点以前に保存されたスナップショットに基づく [1][6]。`search_domain_filter`および`search_language_filter`とは併用できるが、`search_recency_filter`、通常の日付フィルター、人物検索（People Search、`search_type: "people"`）とは併用できない [1]。条件を満たすスナップショットがないページは除外されるため、結果が`max_results`に満たない場合や、0件になる場合がある [1]。 - **Context API（`POST /v1/context`）**は、1〜50件のURLと同じ`snapshot_as_of`の基準時点を受け取り、`formats`で指定された形式でページの全内容を返す。既定は`markdown`で、`html`、`links`、クエリに対応する`highlights`も指定できる。レスポンスにはURLごとのステータスオブジェクトも含まれる [1][2][7]。Search APIが返したURLについて、その基準時点で取得できるコピーがない場合、Context APIはバッチ全体を失敗させず、そのURLに`status.type: "no_content"`を返す。このため、呼び出し側では`status.type === "ok"`で結果を絞り込む [1][7]。

## Perplexity Time Machineの利用枠とAPIの課金体系

Perplexityは、Search APIとContext APIの通常のレート制限とは別に、Time Machineの呼び出しに専用の利用枠を設けている [1]。利用**ティア1〜5**では、1アカウントにつき、Search APIとContext APIでそれぞれ**合計50件のTime Machineリクエスト**を実行できる。複数のクエリやURLを含む場合も、1リクエストにつき利用枠を1件分消費する。Perplexityの営業部門との調整で上限が引き上げられていない限り、上限を超えるとHTTP `429`が返る [1]。

Perplexityが公表しているAPI料金では、標準の**Search API**は**成功した1,000リクエストあたり5.00米ドル**である。1リクエストあたり0.005米ドルで、1つの配列に最大5件のクエリを含められる。Fast Searchは1,000リクエストあたり1.00米ドルである。**Context API**は、ステータスが`ok`または`not_modified`のURLごとに課金される。任意の`criteria`によるスコアリングに使われるトークンには、Decisions APIの入力料金が適用される [3]。

## Perplexity Time Machineの対象範囲と未確認事項

Time Machineは、Perplexityがウェブインデックスを作成するためにページをクロールした際に保存したコピーを利用する。そのため、取得の可否は、指定した`snapshot_as_of`の時点以前にPerplexityがそのURLを保存していたかどうかに依存する [1]。**2026年11月30日**時点で、ドメインごとに過去のスナップショットがどの程度の頻度で保存・保持されているかを示す情報や、指定時点より後の情報の混入を防げることを独立した第三者がベンチマークで再現した結果は、Perplexityの開発者向けドキュメントに掲載されていない [1][2]。

## よくある質問

### Perplexity Time Machineでは、どこまで過去にさかのぼって検索できるか？

リクエスト日から最大365日前までの日時を、RFC 3339形式で指定できる。未来または365日より前のタイムスタンプを指定すると、HTTP 400が返る。 [1]

### Search APIとContext APIでTime Machineを使う場合、何が違うか？

Search API（`POST /search`）は、`snapshot_as_of`で指定した時点の検索結果を順位付けして、スニペットとともに返す。Context API（`POST /v1/context`）は、同じ基準時点を使って、それらのURLの保存済みページ内容を全文取得する。取得形式にはMarkdown、HTML、リンク、ハイライトがある。 [1][2][7]

### `snapshot_as_of`と併用できないフィルターは何か？

Search APIでは、`snapshot_as_of`を`search_domain_filter`や`search_language_filter`と併用できる。`search_recency_filter`、日付フィルター、人物検索（People Search、`search_type: "people"`）とは併用できない。 [1]

### 指定時点で利用できる保存済みスナップショットがない場合はどうなるか？

Search APIでは、基準時点の内容を表示できないページが除外されるため、結果が`max_results`に満たないことがある。Context APIでは、保存済みのコピーがないURLについて`status.type: "no_content"`が返る。 [1][7]

## 引用できる文

- Perplexity Time Machineは、`POST /search`と`POST /v1/context`でRFC 3339形式の`snapshot_as_of`を基準時点として使い、その時点以前に保存されたコピーだけからウェブページを取得する。 [1][6][7]
- `snapshot_as_of`パラメータは未来のタイムスタンプを受け付けず、リクエスト日から最大365日前までの日時を指定できる。 [1]
- Perplexityの利用ティア1〜5では、Time MachineのリクエストはSearch APIとContext APIでそれぞれ合計50件までであり、上限を超えるとHTTP 429が返る。 [1]
- 公式SDKで`snapshot_as_of`を利用するには、Pythonでは`perplexityai` 0.50.0以降、TypeScriptでは`@perplexity-ai/perplexity_ai` 0.45.0以降が必要である。 [1]

## 年表

- 2026-11: Perplexityが、Search API、Context API、Agent APIのツールでの`snapshot_as_of`の利用方法を記載したTime Machineのドキュメントを公開。 [1]

## 出典

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (閲覧 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (閲覧 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (閲覧 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (閲覧 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (閲覧 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (閲覧 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "Perplexity Time Machine." 版 596378f2, 2026-11-30. https://mimirwiki.com/ja/wiki/perplexity-time-machine

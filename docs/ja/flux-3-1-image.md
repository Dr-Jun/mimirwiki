---
title: "FLUX 3.1 Image"
subtitle: "Black Forest Labsが開発した、テキストからの画像生成と画像編集を行うモデル"
canonical_url: https://mimirwiki.com/ja/wiki/flux-3-1-image
language: ja
page_class: entity
revision_sha256: 33e4b94d4645edb7443db0a1bdc5ee155efeff75dd0437ebc967c21d28c89ab2
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/ja/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/ja/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/ja/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
  es: https://mimirwiki.com/es/wiki/flux-3-1-image
  de: https://mimirwiki.com/de/wiki/flux-3-1-image
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-image
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  it: https://mimirwiki.com/it/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Imageは、Black Forest Labsが2026年12月3日に公開した画像生成・編集モデルである。1K（100万画素）から4K（1,600万画素）までの解像度、最大10枚の参照画像、塗り分け式の編集マスク、最大32個のバウンディングボックスに対応する。FastとQualityの料金は、解像度区分ごとに画像1枚単位で設定される。

FLUX 3.1 Imageは、Black Forest Labs（BFL）が開発し、2026年12月3日に発表した、テキストによる画像生成・編集モデルである。最大4K（1,600万画素）での画像生成と編集に対応し、最大10枚の参照画像を入力できる。編集範囲や内容は、テキスト指示、塗り分けた白黒マスク、構造化されたバウンディングボックスで指定できる。FastとQualityの2つのモードがあり、Black Forest LabsのImage StudioとBFL APIのほか、OpenRouterやVercel AI Gatewayなどのサードパーティーのゲートウェイを通じて提供される。

**別名:** FLUX 3.1, flux-3.1-image

## 主要な事実

- **開発元:** Black Forest Labs [1]
- **発表日:** 2026-12-03 [1]
- **最大解像度:** 4K（1,600万画素） [1]
- **参照画像の上限:** 入力画像10枚 [3]
- **1Kの標準API料金:** 0.015米ドル（Fast）／0.030米ドル（Quality） (時点 2026-12-04) [2]

## ファクトシート

- **開発元:** Black Forest Labs [1]
- **公開日:** 2026-12-03 [1]
- **モデルの種類:** 画像生成・編集モデル [1]
- **APIエンドポイント:** POST /v1/flux-3.1-image [5]
- **モード:** Fast、Quality [2]
- **解像度区分:** 6段階（1K、1.5K、2K、2.5K、3.5K、4K） [2]
- **編集の指定方法:** テキスト指示、塗り分け式マスク、バウンディングボックス [4]
- **参照画像の入力:** 最大10枚 [3]
- **提供先:** Image Studio、BFL API、OpenRouter、Vercel [1]

## FLUX 3.1 Imageの概要と機能

Black Forest Labsは2026年12月3日、テキストからの画像生成と、複数の参照画像を用いた画像編集の両方に対応するFLUX 3.1 Imageを発表した。[1] 画像生成と編集では、1K（100万画素）から4K（1,600万画素）までの6つの解像度区分に加え、動画フレーム用のプリセット（`hd`から`uhd`）や、縦横が16の倍数である必要のないピクセル単位の寸法指定に対応する。[2][3]

Black Forest Labsの文書によると、1回のリクエストで最大10枚の参照画像を使用できるほか、16進数カラーコードによる色の変更、画像内のテキストの編集と翻訳、固有名で指定した対象やランドマーク、生物種に関する任意のウェブ参照（`grounding`）に対応する。[1][3] Black Forest Labsは発表時に、100万画素の画像を3秒、1,600万画素の画像を15秒未満で生成すると述べ、第三者によるEloランキングでFLUX 3 Imageより14位上昇したと報告した。[1]

## FLUX 3.1 Imageの編集機能：マスクとバウンディングボックス

FLUX 3.1 Imageには、編集内容や範囲を指定する主な方法が3つある。マスクを使わないテキスト指示、塗り分けた白黒マスク、構造化されたバウンディングボックスである。[4] `resolution`と`aspect_ratio`を`match_first_image`に設定すると、最初の入力画像の寸法が維持される。[4]

| 指定方法 | パラメーター | 動作 |
| --- | --- | --- |
| テキスト指示による編集 | `prompt` | 編集対象外の領域を維持しながら、要素の変更や追加、スタイルの変更を行う。物体が落とす影や張り出した部分も途中で切れないように処理する |
| 塗り分け式マスク | `mask` | 黒（`0`）では`images[0]`のピクセルをそのまま保持し、白（`255`）では編集を許可する。灰色では元のピクセルと編集後のピクセルを線形にアルファ合成する |
| バウンディングボックス | `bounding_boxes` | 正規化座標`[y_min, x_min, y_max, x_max]`で指定したボックスを1〜32個受け付ける。プロンプトから各ボックスを参照し、物体の配置、保持、移動、サイズ変更、置換、削除を行う |

既存の画像を`bounding_boxes`で編集する場合は、リクエストで`from`、`src_bbox`、`tgt_bbox`を指定し、物体の位置の固定、移動、置換、削除を行う。`tgt_bbox`を`null`に設定すると、物体が削除され、その領域が背景で補完される。[6]

## FLUX 3.1 ImageのモードとAPI料金

FLUX 3.1 Imageの2つのモードは同じ機能を備える。Fastは大量処理向けで、Qualityは文字の組版、細部の描写、複数の参照画像を使う場合の一貫性を重視する用途向けである。[1][2] 2026年12月4日時点で、Black Forest Labsはモードと解像度区分ごとに、画像1枚当たりの定額料金を設定している。参照画像の入力は料金に含まれ、2026年12月17日まで50％の割引が適用される。[2]

| 解像度区分 | Fast標準料金（12月17日までの割引料金） | Quality標準料金（12月17日までの割引料金） |
| --- | --- | --- |
| 1K | $0.015 ($0.0075) | $0.030 ($0.015) |
| 1.5K | $0.024 ($0.012) | $0.042 ($0.021) |
| 2K | $0.040 ($0.020) | $0.060 ($0.030) |
| 2.5K | $0.066 ($0.033) | $0.130 ($0.065) |
| 3.5K | $0.089 ($0.0445) | $0.203 ($0.1015) |
| 4K | $0.110 ($0.055) | $0.280 ($0.140) |

BFL API（`POST https://api.bfl.ai/v1/flux-3.1-image`）へのリクエストは非同期で処理される。クライアントは、返された`polling_url`に定期的に問い合わせ、ステータスが`Ready`になったら、1時間で有効期限が切れる署名付きURL（`result.sample`）から出力をダウンロードする。[3][5]

## FLUX 3.1 Imageの外部提供と未確認事項

FLUX 3.1 Imageは、Black Forest LabsのImage StudioとBFL APIに加え、サードパーティーのAPIゲートウェイでも提供される。利用できるモードと料金は、提供元によって異なる。[1][7][8] 2026年12月4日時点で、OpenRouterは`black-forest-labs/flux-3-1-image`を`low`（Fast）と`high`（Quality、既定）の両モードで提供しており、料金は1枚当たり0.0075米ドルからである。Vercel AI Gatewayは`bfl/flux-3.1-image`をQualityモードで提供し、料金を1枚当たり0.01米ドルと記載している。[7][8]

Black Forest Labsは、法人顧客がファインチューニングと自社環境での運用を目的としてFLUXのモデル重みのライセンスを取得できるとしている。[1] 2026年12月4日時点で、提供元や処理待ちの状況によって実際の応答時間がどう変わるかを測る独立したベンチマーク、マスク外のピクセルが保持されることの独立した検証、自社環境で運用するためのモデル重みのライセンスに関する個別契約の条件は、公開資料で確認されていない。[1][4]

## よくある質問

### FLUX 3.1 Imageとは何か？

FLUX 3.1 Imageは、Black Forest Labsが2026年12月3日に公開した、テキストからの画像生成と画像編集を行うモデルである。最大4Kの解像度、最大10枚の参照画像、塗り分け式マスク、バウンディングボックスに対応する。 [1][3]

### FLUX 3.1 ImageのFastモードとQualityモードの違いは何か？

両モードは同じ画像生成・編集機能を備える。Fastは大量処理向けで、1Kの標準料金は1枚当たり0.015米ドルである。Qualityは文字の組版、細部の描写、複数の参照画像を使う場合の一貫性を重視する用途向けで、1Kの標準料金は1枚当たり0.030米ドルである。 [1][2]

### FLUX 3.1 Imageでは、マスクを使ってどのように画像を編集するのか？

開発者は、最初の入力画像と同じ縦横比の白黒マスクを指定する。黒（0）のピクセルは元画像のまま保持され、白（255）のピクセルは編集できる。灰色の領域では、元のピクセルと編集後のピクセルが灰色の値に応じて線形に合成される。 [4]

### FLUX 3.1 Imageでは、バウンディングボックスと参照画像をいくつ指定できるか？

Black Forest Labsの文書によると、1回のリクエストで最大10枚の参照画像と、1〜32個の構造化されたバウンディングボックスを指定できる。 [3][6]

## 引用できる文

- Black Forest Labsは2026年12月3日、Image StudioとBFL APIを通じてFLUX 3.1 Imageを発表した。 [1]
- FLUX 3.1 Imageは、1K（100万画素）から4K（1,600万画素）までの6つの出力解像度区分に対応し、最大10枚の参照画像を受け付ける。 [2][3][7]
- FLUX 3.1 Imageの塗り分け式マスクによる編集では、黒（0）の領域はimages[0]のピクセルをそのまま保持し、白（255）の領域は編集でき、灰色の領域ではピクセルを線形にアルファ合成する。 [4]
- FLUX 3.1 Imageでは、レイアウト上の配置や物体の編集に、bounding_boxesの構造化された項目を1〜32個指定できる。 [6]
- 2026年12月4日時点で、Black Forest Labsが公表する1Kの標準API料金は、画像1枚当たりFastモードが0.015米ドル、Qualityモードが0.030米ドルで、2026年12月17日まで50％の割引が適用される。 [1][2]

## 年表

- 2026-12-03: Black Forest LabsがImage StudioとBFL APIでFLUX 3.1 Imageを発表し、OpenRouterがモデルを掲載。 [1][7]
- 2026-12-04: Black Forest Labsが2026年12月17日までのAPI料金50％割引を公表。OpenRouterとVercel AI Gatewayでも提供。 [2][7][8]

## 出典

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. 公開 2026-12-03. https://bfl.ai/blog/flux-3-1 (閲覧 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (閲覧 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (閲覧 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (閲覧 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (閲覧 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (閲覧 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (閲覧 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (閲覧 2026-12-04; tier 3: official site)

## このページを引用する

Mimirwiki. "FLUX 3.1 Image." 版 33e4b94d, 2026-12-04. https://mimirwiki.com/ja/wiki/flux-3-1-image

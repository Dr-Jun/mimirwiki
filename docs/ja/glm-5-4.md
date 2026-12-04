---
title: "GLM-5.4"
subtitle: "Z.aiがLoop Transformerアーキテクチャを用いて開発した、コーディングと推論向けのマルチモーダル言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/glm-5-4
language: ja
page_class: entity
revision_sha256: 7a30e85e709b15729ef32ab5aebbd561a59390e083e12f39614a5a3c940bc6e1
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ja/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ja/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ja/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> GLM-5.4は、ソフトウェア開発、推論、エージェントによるタスク実行向けのZ.aiの旗艦マルチモーダル言語モデルである。GLM-5の28層を2回の反復で共有するLoop Transformerを採用し、100万トークンのコンテキスト、最大128Kトークンの出力、画像の直接入力に対応する。2026年12月3日時点で、Z.aiのAPI、ZCode、AutoClaw、Vercel AI Gateway、Mistral Cloudで利用できる。

GLM-5.4は、Z.aiがコーディング、推論、エージェントによるワークフロー向けに開発した旗艦マルチモーダル言語モデルであり、Loop Transformerアーキテクチャを採用した初のGLMモデルである。Z.aiの開発者向けドキュメントによると、1回の順伝播でGLM-5のベースモデルの28層を2回の反復にわたって共有し、100万トークンのコンテキストウィンドウと最大128Kトークンの出力に対応する。入力にはテキスト、画像、動画、ファイルを使用できる。2026年12月上旬には、Z.aiのAPI、ZCode、AutoClawに加え、Vercel AI GatewayやMistral Cloudなどのサードパーティープラットフォームでも提供が始まった。

**別名:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## 主要な事実

- **開発元:** Z.ai [1]
- **アーキテクチャ:** Loop Transformer（同じ28層を2回使用） [1]
- **コンテキストウィンドウ:** 100万トークン（最大出力128Kトークン） (時点 2026-12-03) [1]
- **Vercel Gatewayでの料金:** 100万トークン当たり入力1.40米ドル、出力4.40米ドルから (時点 2026-12-03) [4]

## ファクトシート

- **開発元:** Z.ai [1]
- **モデルコード:** glm-5.4 [1]
- **アーキテクチャ:** Loop Transformer [1]
- **入力形式:** テキスト、画像、動画、ファイル [1]
- **出力形式:** テキスト [1]
- **コンテキスト長:** 100万トークン (時点 2026-12-03) [1]
- **最大出力トークン数:** 128Kトークン (時点 2026-12-03) [1]
- **提携先での提供:** Vercel AI Gateway、Mistral Cloud (時点 2026-12-03) [2]

## GLM-5.4のLoop Transformerアーキテクチャと仕様

GLM-5.4は、Z.aiで初めてLoop Transformerアーキテクチャを採用したモデルである。1回の順伝播でGLM-5のベースモデルの同じ28層を2回通ることで、パラメータ数を増やさずに推論処理を深める。[1][3] Z.aiのドキュメントによると、この層の反復利用を、最適化したキー・バリューキャッシュ（KVキャッシュ）および疎な注意機構（スパースアテンション）と組み合わせることで、コンテキスト長100万トークン、最大出力128Kトークンの構成でも導入コストを抑えられる。[1]

Z.aiのAPIでは、モデルコード `glm-5.4` で、思考モード、メッセージのストリーミング、関数呼び出し、コンテキストのキャッシュ、JSONなどの構造化出力を利用できる。[1] Z.aiによると、推論処理の一部は、明示的なトークン出力から、ループによって実効的に深くなったモデル内部の処理へ移る。ストリーミング速度は、閑散時に最大毎秒200トークン、ピーク時に毎秒70～80トークンとされる。[1][3]

## GLM-5.4のマルチモーダル入力と汎用コーディング

AutoClawで先行して提供されたGLM-5.3の入力はテキストのみだった。GLM-5.4はテキスト、動画、ファイル入力に加え、画像を直接処理できる。モデルを切り替えずに、スクリーンショット、グラフ、モックアップを読み取り、その内容を分析したりコードを生成したりできる。[1][6] Chat Completion APIでは、URLまたはBase64形式のデータURLを `image_url` コンテンツブロックに指定して画像を渡す。[1]

Z.aiはGLM-5.4を、コード生成の用途を従来のソフトウェア開発から動画の生成・編集、ゲーム開発、3Dシーンの作成、CADに類する機械設計へと広げる汎用コーディング（generalized coding）の出発点と位置づけている。[1][3] Z.aiが推奨するAPI設定は、`temperature: 1`、`top_p: 0.95`、`reasoning_effort: max`、`thinking.type: enabled`、`thinking.clear_thinking: false`である。[1]

## Z.aiのGLM Coding Plan、ZCode、AutoClawでの提供

Z.aiは、Model APIとGLM Coding Planのサブスクリプション（PersonalおよびTeamプラン）でGLM-5.4の提供を開始した。週単位の利用枠があるプランでは、GLM-5.4の週間利用枠をGLM-5.3の1.5倍とした。[1] 2026年12月1日に公開されたZCode v4.1.2では、GLM-5.4をメインエージェントとして使用する構成が追加された。この構成では、設定が「Default」の組み込みサブエージェントにGLM-5.3-Flashが自動で選択される。[5]

2026年12月3日、AutoClawチームはAutoClawでGLM-5.4の提供を開始したと発表した。同チームは、ウェブページや報告書のスクリーンショットを直接処理できること、プロジェクトの文書一式を分割して要約することなく100万トークンのコンテキストウィンドウに読み込めること、モデルが自身の出力を繰り返し検証できることを挙げた。[6]

## 外部プラットフォームでの提供と未確認事項

2026年12月上旬、サードパーティーのクラウドおよびゲートウェイ事業者がGLM-5.4の提供を発表した。[2][3] 2026年12月1日、VercelはGLM-5.4をVercel AI Gatewayに追加し、データを保持しないZero Data Retention（ZDR）ルーティングに対応した。2026年12月3日時点で、Vercel AI Gatewayのモデルページには、100万入力トークン当たり1.40米ドル、100万出力トークン当たり4.40米ドルからと記載されている。[3][4]

2026年12月2日、Mistralは、コーディングエージェントの開発やソブリンAIのワークロードを運用する顧客向けに、GLM-5.4をリリース初日から欧州のインフラ上で稼働するMistral Cloudで利用できると発表した。同社によると、Mistral Cloudは、Mistralのモデルと一部のサードパーティー製の重み公開モデルを単一のAPIを通じて提供する。[2] 2026年12月3日時点で、ダウンロード可能なGLM-5.4のモデル重みの公式公開日とライセンス条件、および独立した第三者によるベンチマークの再現結果は、参照した一次資料では確認されていない。[1][2]

## よくある質問

### GLM-5.4が採用するLoop Transformerアーキテクチャとは何か？

Z.aiのドキュメントによると、GLM-5.4のLoop Transformerは、1回の順伝播でGLM-5のベースモデルの同じ28層を2回通ることで、パラメータ数を増やさずに推論処理を深める。 [1][3]

### GLM-5.4のコンテキストウィンドウと入出力の仕様は？

GLM-5.4は100万トークンのコンテキストウィンドウと最大128Kトークンの出力に対応する。テキスト、画像、動画、ファイルを入力として受け取り、テキストを出力する。 [1]

### 2026年12月3日時点で、開発者はどこでGLM-5.4を利用できるか？

Z.aiのModel API、GLM Coding Plan、ZCode、AutoClawのほか、Vercel AI GatewayやMistral Cloudなどの外部プラットフォームで利用できる。Vercel AI Gatewayでの料金は、100万トークン当たり入力1.40米ドル、出力4.40米ドルからである。 [1][2][4][5][6]

### 2026年12月3日時点で、GLM-5.4の重みはダウンロードできる形で一般公開されているか？

Mistral Cloudは、Mistralのモデルと一部のサードパーティー製の重み公開モデルをカタログで提供しているとしている。2026年12月3日時点で、参照したZ.aiのドキュメントには、ダウンロード可能なGLM-5.4の重みファイルの公式公開日や配布条件は記載されていない。 [1][2]

## 引用できる文

- GLM-5.4は、GLM-5のベースモデルの28層を2回の反復で共有するLoop Transformerアーキテクチャを採用した、Z.ai初の旗艦モデルである。 [1]
- GLM-5.4は、100万トークンのコンテキストウィンドウ、最大128Kトークンの出力、テキスト・画像・動画・ファイルの入力に対応する。 [1]
- Vercelは2026年12月1日、Zero Data Retentionに対応するGLM-5.4をVercel AI Gatewayに追加した。2026年12月3日時点の掲載料金は、100万入力トークン当たり1.40米ドル、100万出力トークン当たり4.40米ドルからである。 [3][4]
- Mistralは2026年12月2日、欧州のインフラ上で稼働するMistral Cloudで、GLM-5.4をリリース初日から提供すると発表した。 [2]
- 2026年12月1日公開のZCode v4.1.2では、メインエージェントにGLM-5.4を使用し、既定設定の組み込みサブエージェントにGLM-5.3-Flashを使用する構成が利用できる。 [5]
- 2026年12月3日、AutoClawチームは、画像を直接処理できるAutoClaw初の旗艦モデルとして、GLM-5.4の提供を開始したと発表した。 [6]

## 年表

- 2026-12-01: Vercelが、Zero Data Retentionに対応したGLM-5.4のVercel AI Gatewayでの提供を発表。Z.aiはGLM-5.4を統合したZCode v4.1.2を公開。 [3][5]
- 2026-12-02: Mistralが、欧州のインフラ上で稼働するMistral Cloudで、GLM-5.4をリリース初日から提供すると発表。 [2]
- 2026-12-03: AutoClawチームが、画像の直接入力と100万トークンのコンテキストに対応するGLM-5.4のAutoClawでの提供開始を発表。 [6]

## 出典

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (閲覧 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. 公開 2026-12-02. https://mistral.ai/news/glm-5-4/ (閲覧 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. 公開 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (閲覧 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (閲覧 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. 公開 2026-12-01. https://zcode.z.ai/en/changelog (閲覧 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 公開 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (閲覧 2026-12-03; tier 3: official site)

## このページを引用する

Mimirwiki. "GLM-5.4." 版 7a30e85e, 2026-12-03. https://mimirwiki.com/ja/wiki/glm-5-4

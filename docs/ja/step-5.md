---
title: "Step 5"
subtitle: "StepFunが開発した、100万トークンのコンテキストウィンドウを備えるエージェント向けマルチモーダル推論言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/step-5
language: ja
page_class: entity
revision_sha256: 86dcb6dbce6995d294c5c7359f95d643049922412416fb7eef104fbcd9200a51
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/step-5.md
  txt: https://mimirwiki.com/ja/wiki/step-5.txt
  json: https://mimirwiki.com/ja/wiki/step-5.json
  jsonld: https://mimirwiki.com/ja/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5は、コーディング、エージェントによる作業、長文脈の分析を対象とするStepFunの主力マルチモーダル推論モデルである。APIのモデルIDは `step-5` で、100万トークンのコンテキストウィンドウ、最大64Kトークンの出力、テキスト・画像・動画の入力に対応する。料金は100万トークンあたり入力1.00米ドル（キャッシュヒット時は0.10米ドル）、出力2.70米ドル。Artificial AnalysisのIntelligence Indexは40、出力速度は毎秒112トークンで、Step 5 Previewの29、毎秒78トークンを上回った。

Step 5は、中国のAI企業StepFunが開発した主力のマルチモーダル推論言語モデルである。ソフトウェア開発、知識業務、ウェブデザイン、科学的推論、ツールを使うワークフローなど、エージェントによる作業を想定している。StepFunのAPIではモデルID `step-5` で利用でき、100万トークンのコンテキストウィンドウ、最大64Kトークンの出力、テキスト・画像・動画の入力に対応する。公式料金は100万トークンあたり、キャッシュミス時の入力が1.00米ドル、キャッシュヒット時の入力が0.10米ドル、出力が2.70米ドルである。2026年9月に公開されたStep 5 Previewに比べ、正式版のStep 5は、2026年12月3日時点のArtificial Analysisによる独立評価で、ベンチマークスコアと出力速度が向上した。

**別名:** step-5, StepFun Step 5, Step 5 Preview

## 主要な事実

- **開発元:** StepFun [2]
- **コンテキストと出力:** コンテキスト100万トークン、出力最大64Kトークン (時点 2026-12-03) [2]
- **API料金（100万トークンあたり）:** 入力1.00米ドル（キャッシュヒット時は0.10米ドル）、出力2.70米ドル (時点 2026-12-03) [3]
- **Artificial Analysis:** スコア40（Previewは29） (時点 2026-12-03) [5]

## ファクトシート

- **開発元:** StepFun [2]
- **モデルID:** step-5 [2]
- **入力モダリティ:** テキスト、画像、動画 [2]
- **出力モダリティ:** テキスト [2]
- **コンテキストウィンドウ:** 100万トークン (時点 2026-12-03) [2]
- **最大出力トークン数:** 64Kトークン (時点 2026-12-03) [2]
- **APIの入出力料金:** 100万トークンあたり入力1.00米ドル、出力2.70米ドル (時点 2026-12-03) [3]
- **Previewのアーキテクチャ:** 92ブロック、Gated SWAとSparse GQAを併用 [7]

## Step 5の技術仕様とマルチモーダル入力の制限

Step 5（`step-5`）は、エージェントによる作業、ソフトウェア開発、ウェブデザイン、3Dシーン、インタラクティブなプロトタイプ、科学的推論、サイバーセキュリティ、AI研究に向けたStepFunの主力モデルである。[1][2] StepFunの開発者向けドキュメントによると、100万トークンのコンテキストウィンドウと最大64Kトークンの出力に対応し、テキスト、画像、動画を入力として受け付け、テキストを出力する。[2]

画像は1リクエストあたり最大60枚まで入力でき、URLまたはBase64で指定する。対応形式はJPG/JPEG、PNG、WebP、静止GIFで、詳細度は `low` または `high` に設定できる。[2] 動画はMP4、QuickTime、Matroskaに対応し、URL、Base64、またはFiles APIの参照（`stepfile://`）で指定できる。URLで指定する場合は128 MB未満のMP4ファイル1本に限られ、動画の長さは5分以内が推奨される。[2] StepFunはプラットフォームのクックブックで、Step 5の推論機能に特化した利用ガイドも提供している。[4]

## Step 5 Previewの技術記事で解説されたアーキテクチャ

StepFunの開発チームは、Step 5 Previewの技術ブログ記事で、ツールを頻繁に使う長いエージェントの実行系列を想定した設計について詳述した。[7] Step 5 Previewは、幅を抑えながら深さを確保した92個のTransformerブロックからなる構成を採用した。ゲート付きスライディングウィンドウアテンション（Gated Sliding Window Attention、Gated SWA）と、スパースグループ化クエリアテンション（Sparse Grouped-Query Attention、Sparse GQA）を用いる疎な全域アテンション層を織り交ぜ、長いコンテキストでの学習と推論を効率化している。[7]

StepFunは、専門家が定めた原則に沿ってエージェント向けのデータを構築する仕組みも紹介した。強化学習では、長いロールアウトに伴う学習時と推論時の不一致、ロールアウトの効率、コンテキスト管理、クレジット割り当てといった課題に対する改善について説明した。[7]

## API料金とプロンプトキャッシュの課金体系

2026年12月3日時点のStepFunの公式料金表では、`step-5` と `step-5-preview` はいずれも、100万トークンあたりキャッシュミス時の入力が1.00米ドル、キャッシュヒット時の入力が0.10米ドル（キャッシュ割引率90%）、出力が2.70米ドルである。[3][5]

StepFunによると、`step-5` と `step-5-preview` では、キャッシュミス時の入力料金に新しい内容をプロンプトキャッシュへ書き込む費用が含まれる。出力料金はモデルの推論過程と最終回答の両方のトークンに適用される。画像入力もトークン数に基づいて課金され、既定では1枚あたり169トークン、`detail` が有効な場合は画像のサイズに応じて算定される。[3]

## Artificial AnalysisによるStep 5とStep 5 Previewの比較

独立系ベンチマークプラットフォームのArtificial Analysisは、Step 5の正式版と、2026年9月に公開され現在は非推奨となっているStep 5 Previewを、それぞれ別のページで評価している。[5][6] 2026年12月3日時点で、Step 5のArtificial Analysis Intelligence Indexは40（Previewは29）、出力速度は毎秒112トークン（同78）、回答の最初のトークンが出力されるまでの時間は27.67秒（同51.31秒）、タスクあたりの平均所要時間は7.9分（同24.1分）、タスクあたりの平均評価コストは1.48米ドル（同3.94米ドル）だった。評価全体での出力トークン数は、Step 5が7,980万、Previewが1億2,900万だった。[5][6]

StepFunのAPIでの提供と、ダウンロード可能なモデル重みの配布は別である。Artificial Analysisは、Step 5 Previewを2026年9月に重みが公開されたモデルとして掲載している。2026年12月3日時点で、正式版Step 5のダウンロード用重みファイルの公開が完了する具体的な時期やライセンス条件、長期的な外部評価については確認されていない。[2][5][6]

## よくある質問

### Step 5のコンテキストウィンドウ、出力上限、対応モダリティは？

Step 5（`step-5`）は、100万トークンのコンテキストウィンドウと最大64Kトークンの出力に対応する。入力はテキスト、画像（1リクエストあたり最大60枚）、動画に対応し、出力はテキストである。 [2]

### Step 5のAPI料金はいくらですか？

2026年12月3日時点で、StepFunが公表している料金は、100万トークンあたり、キャッシュミス時の入力が1.00米ドル、キャッシュヒット時の入力が0.10米ドル、出力が2.70米ドルである。推論トークンも出力として課金される。 [3]

### Artificial Analysisの評価では、正式版のStep 5とStep 5 Previewにどのような違いがありますか？

2026年12月3日時点のArtificial Analysisによると、Step 5はIntelligence Indexで40、出力速度は毎秒112トークン、タスクあたりのコストは1.48米ドルだった。2026年9月に公開され、現在は非推奨のStep 5 Previewでは、それぞれ29、毎秒78トークン、3.94米ドルだった。 [5][6]

### APIで利用できるということは、ダウンロード用のStep 5のモデル重みも確定しているということですか？

APIでの提供とモデル重みの一般公開は別である。2026年12月3日時点で、Step 5はStepFunのAPIで利用できる。確認した資料では、正式版の重みをダウンロードできるようにする最終的な公開日程と条件は確認できない。 [2][6]

## 引用できる文

- Step 5（`step-5`）はStepFunの主力マルチモーダル推論モデルで、100万トークンのコンテキストウィンドウと最大64Kトークンの出力を備え、テキスト、画像、動画の入力に対応する。 [2]
- Step 5は1リクエストあたり最大60枚の画像を受け付ける。動画はMP4、QuickTime、Matroskaに対応し、URL、Base64、Files APIの参照で指定できる。 [2]
- 2026年12月3日時点のStepFunの `step-5` の料金は、100万トークンあたり、キャッシュミス時の入力が1.00米ドル、キャッシュヒット時の入力が0.10米ドル、出力が2.70米ドルである。 [3]
- StepFunのStep 5 Previewに関する技術報告では、ゲート付きスライディングウィンドウアテンション（Gated Sliding Window Attention）と、Sparse GQAを用いる疎な全域アテンション層を織り交ぜた、92個のTransformerブロックからなるアーキテクチャが説明されている。 [7]
- 2026年12月3日時点のArtificial Analysisの評価では、Step 5のIntelligence Indexは40、出力速度は毎秒112トークン、タスクあたりの平均コストは1.48米ドルだった。 [5]
- 2026年9月に公開され現在は非推奨となっているStep 5 Preview（Intelligence Indexは29、出力速度は毎秒78トークン、タスクあたりの平均所要時間は24.1分）に比べ、Step 5のタスクあたりの平均所要時間は7.9分に短縮され、評価全体での出力トークン数は1億2,900万から7,980万に減少した。 [5][6]

## 年表

- 2026-09: StepFunがStep 5 Previewを公開。ゲート付きスライディングウィンドウアテンション（Gated Sliding Window Attention）とSparse GQAを組み合わせた92ブロックのアーキテクチャを採用。 [6][7]
- 2026-12: StepFunが自社プラットフォームで正式版のStep 5（`step-5`）の提供を開始。マルチモーダル入力に対応する100万トークンのコンテキストウィンドウを備え、Artificial Analysisのベンチマーク結果も更新された。 [1][2][5]

## 出典

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (閲覧 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (閲覧 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (閲覧 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (閲覧 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (閲覧 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (閲覧 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (閲覧 2026-12-03; tier 3: official site)

## このページを引用する

Mimirwiki. "Step 5." 版 86dcb6db, 2026-12-03. https://mimirwiki.com/ja/wiki/step-5

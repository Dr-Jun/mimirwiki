---
title: "LTX-2.5"
subtitle: "ホステッドAPI、公開重み、ComfyUIを通じて利用できる、最大4Kのマルチショット出力に対応したLightricksの映像・音声生成モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/ltx-2-5
language: ja
page_class: entity
revision_sha256: dd0a3d41f50006d9f55c9f1f3af89ec2052bd296071e84962bc967446c7de1a2
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/ja/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/ja/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/ja/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5は、拡散型映像デコーダー（Diffusion Video Decoder）と、カットをまたいで登場人物や声の一貫性を保つネイティブなマルチショット生成を導入した。テキスト、画像、音声から、5種類のアスペクト比（16:9、9:16、1:1、3:2、2:3）で最大4Kの映像を生成できる。LightricksはLTX-2.x Community Licenseの下で重みを公開し、ComfyUIとLTX-Desktop向けのワークフローも提供している。2026年11月27日付のHugging Faceの技術記事では、AWS Trainium3インスタンスの半分を使い、音声付きの10秒の映像を22～23秒で生成した。

LTX-2.5は、Lightricksが開発した、映像と音声を同期して生成するAIモデル群である。ホステッドAPIの2種類のモデル（ltx-2-5-fastとltx-2-5-pro）、Hugging Faceで公開されているモデルの重み、ローカル実行向けのワークフロー連携を通じて提供される。

**別名:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## 主要な事実

- **開発元とライセンス:** 開発元はLightricks。重みはHugging Faceで `ltx-2.x-community-license-agreement` の下に公開されている (時点 2026-11-29) [2]
- **ホステッドAPIのモデル:** `ltx-2-5-fast`（高速・低コスト）と `ltx-2-5-pro`（より高い映像品質）。最大4Kに対応 (時点 2026-11-29) [1]
- **主な機能:** 映像と音声の同期生成、拡散型映像デコーダー、ネイティブなマルチショット生成、テキスト・画像・音声からの映像生成 (時点 2026-11-29) [1]
- **AWS Trainium3でのベンチマーク（2026年11月27日）:** Hugging Faceの技術チームは、モデルの読み込み後、64基のNeuronCoreを搭載する `trn3.48xlarge` インスタンスの半分を使い、音声付きの10秒の映像を22～23秒で生成した (時点 2026-11-29) [3]

## ファクトシート

- **モデル群:** LTX-2.5（`ltx-2-5-fast`、`ltx-2-5-pro`、公開重み） [1]
- **開発元:** Lightricks [2]
- **入出力のモダリティ:** 入力はテキスト・画像・音声・映像。出力は同期した映像と音声 [2]
- **対応アスペクト比:** 16:9、9:16、1:1、3:2、2:3（最大4K） [1]
- **公開重みのリポジトリ:** Hugging Face（`Lightricks/LTX-2.5`） [2]
- **公開重みのライセンス:** ltx-2.x-community-license-agreement [2]

## モデルの構成、APIの種類、マルチショット生成

**LTX-2.5**は、Lightricksが開発した、映像と音声を同時に生成するモデル群である。**拡散型映像デコーダー（Diffusion Video Decoder）**、改良された蒸留モデル、**ネイティブなマルチショット生成**を採用している。マルチショット生成では、1回の生成処理でつながりのある複数のショットを作り、カットをまたいで登場人物、照明、映像のスタイル、声の一貫性を保つ [1][2]。

LightricksのホステッドAPIのドキュメントでは、LTX-2.5は次の2種類で提供される [1][5]。 - **`ltx-2-5-fast`**：速度とコストを重視したモデル。720pと1080pでは24または25 FPSで6～20秒、48または50 FPSで6～10秒の出力に対応し、最大4Kの高解像度出力にも対応する [1]。 - **`ltx-2-5-pro`**：より高い映像品質を重視したモデル。横長、縦長、正方形のアスペクト比（`16:9`、`9:16`、`1:1`、`3:2`、`2:3`）で最大4Kの出力に対応する [1]。

両モデルとも、テキスト、画像、音声からの映像生成に対応する。音声から生成する場合、出力の長さは入力音声の長さに従う [1]。

## 公開重みの配布とComfyUI・LTX-Desktopでの利用

Lightricksは、ホステッドLTX APIとその変更履歴の提供とは別に、**LTX-2.5**の重みを含むチェックポイントを **Hugging Face**（`Lightricks/LTX-2.5`、タグは `arxiv:2601.03233`）で、`ltx-2.x-community-license-agreement` の下に公開している。テキスト、画像、音声、映像をそれぞれ条件入力とする生成パイプラインに対応する [2][4][5]。

LTX-2.5をローカルまたは自前のサーバーで実行する開発者向けに、Lightricksはオープンソース版LTXのドキュメント、**ComfyUI-LTXVideo** のバージョン2.5向けサンプルワークフロー、**LTX-Desktop** のモデルとLoRAに関するドキュメントを提供している [4][6][7]。

## AWS Trainium3での実行事例（2026年11月）

**2026年11月27日**、Hugging Faceの技術者であるDavid Corvoysier、Jingya Huang、Sayak Paulは、技術ブログ記事『Taking Trainium3 to the Track: Generating Videos with LTX-2.5』を公開した。記事では、64基のNeuronCoreを搭載したAWS **Trainium3** インスタンス（`trn3.48xlarge`）にLTX-2.5を移植し、最適化した方法を説明している [3]。

記事によると、チームはパイプラインを調整してモデルをメモリに読み込んだ後、`trn3.48xlarge` インスタンスの半分を使い、**同期した音声を含む10秒の映像を22～23秒で生成した** [3]。これは公開重みを使ったLTX-2.5を専用アクセラレーターで実行した技術検証であり、LightricksのホステッドAPIの料金プランとは別の事例である [1][3]。

## 利用方法の比較と未確認のベンチマーク

**ホステッドLTX API**（`ltx-2-5-fast`／`ltx-2-5-pro`）では、提供元が管理するエンドポイントを使うため、利用者がインフラを管理する必要はない。**公開重み**（`Lightricks/LTX-2.5`、ComfyUI、LTX-Desktop）を使えば、コミュニティライセンスの下で、ローカル環境や自前のサーバーでのカスタマイズやLoRAの利用が可能になる。**AWS Trainium3** の事例は、クラウド上の専用アクセラレーターでの技術検証である [1][2][3][6][7]。

2026年11月29日時点で、LTX-2.5を同一条件で動かしてTrainium3と競合するGPUアクセラレーターを比較した独立ベンチマーク、バージョン間の互換性を網羅した一覧表、本番サービスでの実際の運用コストの比較は、いずれも確認されていない [3][5]。

## よくある質問

### LTX-2.5のホステッドAPI、公開重み、AWS Trainium3での実行事例には、どのような違いがあるか？

ホステッドAPIでは、最大4Kに対応する管理済みの `ltx-2-5-fast` と `ltx-2-5-pro` のエンドポイントが提供される。Hugging Faceで `ltx-2.x-community-license-agreement` の下に公開されている重みは、Python、ComfyUI、LTX-Desktopを使った自前環境での実行に対応する。2026年11月27日付のHugging FaceのTrainium3に関するブログ記事は、専用アクセラレーターでの実行事例を報告している。 [1][2][3][6][7]

### LTX-2.5のネイティブなマルチショット生成とは何か？

Lightricksのドキュメントによると、LTX-2.5で1回の生成処理からつながりのある複数のカメラショットを出力し、カットをまたいで登場人物、シーンの照明、映像のスタイル、声の一貫性を保つ機能である。 [1]

### Hugging FaceはLTX-2.5をAWS Trainium3で実行した際、どのような結果を報告したか？

2026年11月27日付の記事で、Hugging Faceの技術者は、モデルの読み込み後、64基のNeuronCoreを搭載したAWSの `trn3.48xlarge` インスタンスの半分を使って、同期した音声を含む10秒のLTX-2.5映像を22～23秒で生成したと報告した。 [3]

### Hugging FaceでLTX-2.5の重みを公開しているリポジトリには、どのライセンスが適用されるか？

Hugging Faceの `Lightricks/LTX-2.5` リポジトリは、`ltx-2.x-community-license-agreement` の下で配布されている。 [2][4]

## 引用できる文

- LightricksのLTX-2.5は、ホステッドAPIで `ltx-2-5-fast` と `ltx-2-5-pro` を提供しており、5種類のアスペクト比で最大4Kの同期した映像・音声出力と、ネイティブなマルチショット生成に対応する。 [1][5]
- LTX-2.5の重みを含むチェックポイントはHugging Face（`Lightricks/LTX-2.5`）で `ltx-2.x-community-license-agreement` の下に公開されている。オープンソース版のドキュメント、ComfyUI向けの2.5用ワークフロー、LTX-DesktopのモデルとLoRAに関するドキュメントも提供されている。 [2][4][6][7]
- 2026年11月27日、Hugging Faceの技術者は、モデルの読み込み後、64基のNeuronCoreを搭載したAWS Trainium3の `trn3.48xlarge` インスタンスの半分を使い、LTX-2.5で音声付きの10秒の映像を22～23秒で生成したと報告した。 [3]
- 2026年11月29日時点で、LTX-2.5に関するアクセラレーター間の独立した比較ベンチマーク、バージョン間の網羅的な互換性情報、実際のサービス運用コストの比較は確認されていない。 [3][5]

## 年表

- 2026-11-27: Hugging Faceの技術者が、AWS Trainium3の `trn3.48xlarge` インスタンスの半分を使い、LTX-2.5で音声付きの10秒の映像を22～23秒で生成した事例を技術記事で公開した。 [3]

## 出典

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (閲覧 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (閲覧 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. 公開 2026-11-27. https://huggingface.co/blog/video-trainium3 (閲覧 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (閲覧 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (閲覧 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (閲覧 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (閲覧 2026-11-29; tier 3: official site)

## このページを引用する

Mimirwiki. "LTX-2.5." 版 dd0a3d41, 2026-11-29. https://mimirwiki.com/ja/wiki/ltx-2-5

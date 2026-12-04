---
title: "Molmo 3"
subtitle: "2D・3Dの視覚グラウンディングと空間推論を統合した、アレン人工知能研究所のオープンソース視覚言語モデル群"
canonical_url: https://mimirwiki.com/ja/wiki/molmo-3
language: ja
page_class: entity
revision_sha256: 1cd97ec27b26075be1d82a3f4b9a8d945e4bdfba7e88dd0894e752725a6f45a8
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/molmo-3.md
  txt: https://mimirwiki.com/ja/wiki/molmo-3.txt
  json: https://mimirwiki.com/ja/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/ja/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
  es: https://mimirwiki.com/es/wiki/molmo-3
  de: https://mimirwiki.com/de/wiki/molmo-3
  fr: https://mimirwiki.com/fr/wiki/molmo-3
  pt: https://mimirwiki.com/pt/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  it: https://mimirwiki.com/it/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3は、アレン人工知能研究所（Ai2）が2026年12月3日にApache 2.0ライセンスで公開した、40億および80億パラメータのオープンな視覚言語モデル群である。点の指定とセグメンテーションに特化したヘッドを備え、画像・動画の汎用的な理解に加え、2D・3Dグラウンディング、実寸スケールの深度と表面法線の推定、動画内の追跡、空間推論に対応する。

Molmo 3は、アレン人工知能研究所（Allen Institute for AI、Ai2）が2026年12月3日にApache 2.0ライセンスで公開したオープンな視覚言語モデル（VLM）群である。画像や動画の汎用的な理解に加え、シーンの3次元幾何構造の理解、2D・3Dの視覚グラウンディング、空間推論、身体性を伴う推論に対応する。40億パラメータの`Molmo3-4B`と80億パラメータの`Molmo3-8B`が公開された。事前学習済みの言語モデルと視覚エンコーダに、点の指定とセグメンテーションに特化したヘッドを組み合わせ、座標、実寸スケールの深度、表面法線、セグメンテーションマスク、3D境界ボックスを構造化JSONとして出力する。Ai2のオープン研究シリーズ「Beyond the Model」の第4弾にして最終公開にあたる。

**別名:** Molmo3, Molmo3-4B, Molmo3-8B

## 主要な事実

- **開発元:** アレン人工知能研究所（Allen Institute for AI、Ai2） [1]
- **公開日:** 2026-12-03 [1]
- **モデルサイズ:** Molmo3-4BとMolmo3-8B [4]
- **ライセンス:** Apache 2.0 [5]
- **主な対応言語:** 英語 [5]

## ファクトシート

- **開発元:** アレン人工知能研究所（Ai2）と大学の共同研究者 [5]
- **公開日:** 2026-12-03 [1]
- **モデルの種類:** 視覚言語モデル（VLM） [1]
- **公開チェックポイント:** Molmo3-4B、Molmo3-8B [4]
- **入力:** テキスト、単一画像、複数画像、動画、点、深度マップ（任意） [5]
- **グラウンディングの出力:** 2D・3Dの点、マスク、深度、表面法線、追跡軌跡、3D境界ボックス [5]
- **対応言語:** 英語 [5]
- **ライセンス:** Apache 2.0 [5]
- **配布・利用環境:** Hugging Face、GitHub、vLLM、Ollama [5]

## Molmo 3の概要と公開内容

アレン人工知能研究所（Ai2）は2026年12月3日、全4回のオープン研究シリーズ「Beyond the Model」の最終公開としてMolmo 3を発表した。[1] Ai2の研究者が、ソウル大学校、ジョージア工科大学、ワシントン大学、イリノイ大学アーバナ・シャンペーン校（UIUC）、Thinking Machines Lab、ジョンズ・ホプキンズ大学、ノースカロライナ大学チャペルヒル校の共同研究者と開発した。Molmo 3は、3次元の幾何構造を認識する能力と、Molmo 2が備えていた単一画像、複数画像、動画の汎用的な理解能力を統合している。[3][5]

Ai2は、`allenai/Molmo3-4B`と`allenai/Molmo3-8B`の2サイズをApache 2.0ライセンスで公開した。技術報告書とモデルの設定も公開し、vLLMに対応するとともに、Ollamaのモデルライブラリで`molmo3`として配布した。[2][3][4][5][6][7][8]

## Molmo 3の点指定、セグメンテーション、3Dグラウンディングの出力

Molmo 3は、事前学習済みの言語モデルと視覚エンコーダに、点の指定とセグメンテーションに特化したヘッドを追加している。これらのヘッドは、まず単一画像のみを使い、次に単一画像、複数画像、動画を使う2段階で学習された。[5] `processor.decode`は、生の座標を文章中に出力するだけでなく、生成されたXMLマーカー（`<points>`、`<points3d>`、`<pointsn>`、`<tracks>`、`<seg>`、`<box3d>`など）と各ヘッドの出力を組み合わせ、信頼度スコアと座標を含む構造化JSONを生成する。[5]

| グラウンディングの`type` | 構造化出力のフィールド |
| --- | --- |
| `points` | 画像インデックス（`mm_ix`）、ピクセル座標`x`、`y`、正規化座標`x_norm`、`y_norm` |
| `points_3d` | `mm_ix`、`x`、`y`、メートル単位の深度`depth` |
| `points_normal` | `mm_ix`、`x`、`y`、カメラ座標系での表面法線（`nx`、`ny`、`nz`） |
| `segmentation` | COCO RLE形式のマスク`masks`と画像インデックス（`mm_ids`） |
| `bounding_boxes_3d` | `center_2d`、`depth`、`size`、`rotation`、カメラ座標系での3次元中心座標`center` |
| `video_points` / `video_tracks` | タイムスタンプ`time`（秒）、`object_id`、`x`、`y` |
| `camera_intrinsics` | 水平および垂直の画角（`hfov`、`vfov`、度単位） |

Molmo 3は、`processor.encode_document`を通じて画像内の位置を示す点を入力として受け取ることもできる。これにより、指定点の深度推定、操作可能な箇所の指示（アフォーダンス・ポインティング）、段階的な動作指示（`DoPoints`）など、特定の位置に関する空間的な問い合わせに応答する。[5]

## 開発元が報告したMolmo 3の評価結果

Ai2は2026年12月3日の発表で、指定点の深度および表面法線を予測する評価タスクにおいて、Molmo 3がGemini 4 ArgonやGPT-6 Astraなどのクローズドモデルを上回ったと報告した。[1] また、物体の3次元空間内での位置特定や、異なるカメラ視点間での点の追跡（遮蔽された点を含む）が必要な応用分野として、ロボティクス、拡張現実、3D再構成を挙げた。[1]

この比較評価は、公開時のブログ記事と技術報告書に記載された、Ai2独自のベンチマーク群とタスク設定に基づく。[1][3]

## Molmo 3の制約と未確認事項

`Molmo3-4B`と`Molmo3-8B`のモデルカードには、対応言語が英語であること、学習には一般公開されている第三者のデータセットに加え、Ai2が今後公開予定の新規データセット群を用いたことが記載されている。[4][5]

2026年12月4日現在、独立した第三者によるベンチマーク結果の再現、Ai2の評価タスク以外の実環境での汎化性能、関連するすべての学習用データセットとコード成果物の具体的な公開日程は確認されていない。[1][5]

## よくある質問

### Molmo 3とは何か？

Molmo 3は、アレン人工知能研究所（Ai2）が2026年12月3日にApache 2.0ライセンスで公開した、40億および80億パラメータのオープンな視覚言語モデル群である。2D・3Dの視覚グラウンディング、シーンの幾何構造の推定、空間推論を目的として設計された。 [1][4][5]

### Molmo 3の点指定と3D推定のヘッドは何を出力するか？

Molmo 3は、点の指定とセグメンテーションに特化したヘッドを通じて、2Dの点のピクセル座標と正規化座標、メートル単位の深度、表面法線ベクトル、COCO RLE形式のセグメンテーションマスク、動画内の追跡軌跡、カメラの画角、3D境界ボックスを構造化JSONとして出力する。 [5]

### Molmo 3のモデルサイズとライセンスは？

Ai2はMolmo3-4BとMolmo3-8BをApache 2.0ライセンスでHugging Faceに公開した。両モデルはvLLMに対応し、Ollamaでも配布されている。 [4][5][8]

### Molmo 3は座標を出力するだけでなく、入力としても受け取れるか？

受け取れる。`processor.encode_document`を通じて、ピクセル座標または正規化座標で点を指定できる。例えば、指定した点の実寸スケールでの深度を問い合わせることができる。 [5]

## 引用できる文

- アレン人工知能研究所（Ai2）は2026年12月3日、Molmo 3の40億および80億パラメータ版をApache 2.0ライセンスで公開した。 [1][4][5]
- Molmo 3は、点の指定とセグメンテーションに特化したヘッドを用い、2D・3Dの点、実寸スケールの深度、表面法線、COCO RLE形式のマスク、動画内の追跡軌跡、3D境界ボックスを構造化JSONとして出力する。 [5]
- Molmo 3は、単一画像のみを用いる段階と、単一画像、複数画像、動画を用いる段階の2段階で学習され、英語に対応する。 [5]
- Ai2が報告した評価では、Molmo 3は指定点の深度および表面法線の予測でGemini 4 ArgonとGPT-6 Astraを上回った。 [1]
- Molmo 3はHugging FaceとOllamaのモデルライブラリで配布され、vLLMとの統合を通じても利用できる。 [2][5][8]

## 年表

- 2026-12-03: Ai2が、オープン研究シリーズ「Beyond the Model」の最終公開として、Molmo 3（Molmo3-4BとMolmo3-8B）をApache 2.0ライセンスで公開。 [1][4][5]

## 出典

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). 公開 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (閲覧 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (閲覧 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. 公開 2026-12. https://allenai.org/papers/molmo3 (閲覧 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (閲覧 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (閲覧 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (閲覧 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (閲覧 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (閲覧 2026-12-04; tier 3: official site)

## このページを引用する

Mimirwiki. "Molmo 3." 版 1cd97ec2, 2026-12-04. https://mimirwiki.com/ja/wiki/molmo-3

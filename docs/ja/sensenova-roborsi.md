---
title: "SenseNova RoboRSI"
subtitle: "VLAポリシーとコードによる直接制御を組み合わせた、SenseTimeの身体性AIロボティクスフレームワークと270億パラメータの公開モデル"
canonical_url: https://mimirwiki.com/ja/wiki/sensenova-roborsi
language: ja
page_class: entity
revision_sha256: f0425fe12028ddda854bf0db7ac6b0a1977bb41cbd8d87760264c91463d15b6a
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/ja/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/ja/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/ja/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSIは、SenseTimeが2026年11月に公開した身体性AIフレームワークと270億パラメータのモデル（SenseNova-RoboRSI-27B）である。視覚・言語・行動（VLA）ポリシーとコードによるロボットの直接制御を組み合わせる。SenseTimeの報告では、RoboDojoのシミュレーションで平均34.7点（プレビュー版は10.0点）、実機ではPiper Xのブロック積み上げで10回中9回、Piperの把持・配置で10回中6回成功した。

SenseNova RoboRSIは、ロボットによる物体操作を担うエージェントの構築、評価、再帰的な改善を目的として、SenseTimeのSenseNovaチームが2026年11月下旬に公開した身体性AIフレームワークと270億パラメータのモデル（`SenseNova-RoboRSI-27B`）である。主に事前定義された視覚・言語・行動（vision-language-action、VLA）スキルを利用していたプレビュー版に対し、正式版は共通のツール群を通じて、VLAポリシーの実行と、コードを制御方策として用いる直接制御（code-as-policy）を統合している。これにより、モデルは提案された動作を確認したり、動作の一部だけを実行したり、フィードバックに基づいてグリッパーの位置を制御するコードを書いたりできる。SenseTimeは、シミュレーションベンチマークのRoboDojoで平均34.7点を記録したと報告し、PiperおよびPiper Xのロボットアームを用いた実機試験の結果も公表した。

**別名:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## 主要な事実

- **開発元:** SenseTime（OpenSenseNova / SenseNovaチーム） [2]
- **モデル規模と公開時期:** 270億パラメータのSenseNova-RoboRSI-27B正式版（2026年11月25日から27日） (時点 2026-11-30) [1]
- **制御アーキテクチャ:** モデルと実行基盤（ハーネス）の共進化によるVLAとコード直接制御（code-as-policy）の統合 [1]
- **RoboDojoシミュレーションベンチマーク:** 平均34.7点（プレビュー版の10.0点の3.47倍、開発元による報告） (時点 2026-11-26) [2]
- **実機試験:** ブロック積み上げで10回中9回成功（Piper X）、把持・配置で10回中6回成功（Piper） (時点 2026-11-26) [2]

## ファクトシート

- **開発元:** SenseTime（SenseNova） [2]
- **公開モデル:** SenseNova-RoboRSI-27B [5]
- **公開日:** 2026年11月25日（ブログ）、11月26日（ニュースリリース）、11月27日（Hugging Face） [1]
- **基本方式:** 共通ツール群を介したVLAとコード直接制御（code-as-policy）の統合 [1]
- **シミュレーションベンチマーク:** RoboDojo（双腕ロボットによる物体操作のベンチマーク） [6]
- **公開リポジトリ:** GitHub（OpenSenseNova）およびHugging Face（sensenova） [3]

## SenseNova RoboRSIのVLAとコード直接制御のアーキテクチャ

SenseTimeのSenseNovaチームは、SenseNova RoboRSIを、モデルと実行基盤（ハーネス）を共進化させることで、身体性エージェントの構築、評価、再帰的な改善を行う統合フレームワークと位置づけている。[1][3][4] 先行版の`SenseNova-RoboRSI-27B-Preview`では、開発者がタスクごとのスキルを用意し、モデルは主に事前定義された視覚・言語・行動（VLA）ポリシーを呼び出してロボットを動かしていた。[1][2]

2026年11月25日と26日に発表された`SenseNova-RoboRSI-27B`正式版では、すべてのタスクで共通のツール群を利用できるようになった。270億パラメータのモデルは、VLAポリシーを呼び出すタイミングを自律的に判断し、VLAが提案した動作を確認したり、軌道の一部だけを実行したりできる。また、グリッパーの位置を制御するコードを直接書き、実行結果のフィードバックに基づいて後続の動作を調整できる。[1][2][4]

## RoboDojoのシミュレーション評価と実機試験の違い

SenseNova RoboRSIの技術文書と発表資料では、**シミュレーション評価**と**ロボット実機試験**を区別している。両者では、タスク、使用機器、成功を判定する指標が異なる。[2][5][6]

- **シミュレーションベンチマーク（RoboDojo）**：RoboDojoは、物体との相互作用、空間推論、記憶、長い手順を要するタスクにわたって、双腕ロボットによる物体操作を評価する。[6] SenseTimeによると、`SenseNova-RoboRSI-27B`はRoboDojoで平均**34.7点**を記録した。これはプレビュー版の10.0点の3.47倍で、RoboDojoチームが記録したGPT-6-Astraのスコアを上回った。[2]
- **ロボット実機試験（シミュレーションから実機への転移）**：SenseTimeによると、シミュレーションで学習した重みを用いた正式版は、**Piper X**のロボットアームでブロックの積み上げに**10回中9回**成功し、**Piper**のロボットアームでさまざまな物体の把持・配置に**10回中6回**成功した。[2]

## SenseNova RoboRSIのオープンソースリポジトリとモデルカード

SenseTimeは、SenseNova RoboRSIのフレームワーク、ベンチマーク連携用の実装、モデルの重みを、GitHubとHugging Faceの公開リポジトリを通じて配布した。[3][4][5][6] GitHubのリポジトリ（`OpenSenseNova/SenseNova-RoboRSI`）には、技術解説（`docs/sensenova-roborsi-27b.md`）とRoboDojoによる評価の連携資料（`benchmarks/robodojo/README.md`）が掲載されている。Hugging Faceでは、`sensenova/SenseNova-RoboRSI-27B`のモデルカード（2026年11月27日更新）と、2026年11月25日付のコミュニティ技術ブログ記事が公開されている。[1][3][4][5][6]

## SenseNova RoboRSIの記述範囲と未確認事項

本記事に記載したSenseNova RoboRSIの性能スコア、タスク数、アーキテクチャの詳細は、2026年11月30日に確認したSenseTimeの公式ニュースリリース、Hugging Faceのモデルカードとブログ記事、GitHubの技術文書のみに基づく。[1][2][3][4][5][6] 他のロボット機器や環境で独立した第三者が同じ結果を再現できるか、また長時間運用での信頼性については、確認されていない。[2]

## よくある質問

### SenseNova RoboRSIとは何か？

SenseNova RoboRSIは、SenseTimeが公開したオープンソースの身体性AIフレームワークと270億パラメータのモデル（SenseNova-RoboRSI-27B）である。ロボットによる物体操作に、視覚・言語・行動（VLA）ポリシーとコードによる直接制御（code-as-policy）を組み合わせる。 [1][2][3]

### SenseNova RoboRSIのシミュレーション評価と実機試験はどう異なるか？

SenseTimeの報告では、シミュレーションでは双腕ロボット向けのRoboDojoベンチマークで平均34.7点を記録した（プレビュー版は10.0点）。実機試験では、シミュレーションで学習した重みを用い、Piper Xのアームでブロック積み上げに10回中9回、Piperのアームで把持・配置に10回中6回成功した。 [2][6]

### 正式版はSenseNova-RoboRSI-27B-Previewからどう変わったか？

プレビュー版は主にタスクごとに事前定義されたVLAスキルを使用していた。正式版ではタスク間で共通のツール群が提供され、モデルがVLAポリシーの呼び出し、動作の一部の実行、制御コードの直接記述を自律的に選択できるようになった。 [1][2]

### SenseNova RoboRSIのモデルの重みとベンチマーク用コードはどこで公開されているか？

フレームワーク、技術文書、RoboDojoとの連携用実装はGitHubのOpenSenseNova/SenseNova-RoboRSIにあり、270億パラメータのモデルの重みはHugging Faceのsensenova/SenseNova-RoboRSI-27Bで公開されている。 [3][5][6]

## 引用できる文

- SenseNova-RoboRSI-27Bは、視覚・言語・行動（VLA）ポリシーとコードによる直接制御（code-as-policy）を組み合わせた、SenseTimeの270億パラメータの身体性AIモデルである。 [1][2]
- SenseTimeによると、SenseNova-RoboRSI-27BはRoboDojoのシミュレーションベンチマークで平均34.7点を記録した。これはプレビュー版の10.0点の3.47倍である。 [2]
- SenseTimeによると、シミュレーションで学習した重みを実機に移す試験では、Piper Xのアームでブロックの積み上げに10回中9回、Piperのアームで把持・配置に10回中6回成功した。 [2]
- RoboDojoは、物体との相互作用、空間推論、記憶、長い手順を要するタスクにわたって、双腕ロボットによる物体操作を評価する。 [6]

## 年表

- 2026-11-25: SenseNovaがHugging Faceで技術ブログ記事を公開し、VLAとコードによる直接制御（code-as-policy）を統合するモデルと実行基盤（ハーネス）の共進化について解説した。 [1]
- 2026-11-26: SenseTimeがSenseNova-RoboRSI-27B正式版を発表し、RoboDojoでの34.7点というスコアと、PiperおよびPiper Xのロボットアームを用いた実機試験の結果を公表した。 [2]
- 2026-11-27: Hugging Faceのモデルリポジトリsensenova/SenseNova-RoboRSI-27Bが更新され、併せてGitHubでベンチマークの文書が公開された。 [3][5]

## 出典

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). 公開 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (閲覧 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. 公開 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (閲覧 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (閲覧 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (閲覧 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). 公開 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (閲覧 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "SenseNova RoboRSI." 版 f0425fe1, 2026-11-30. https://mimirwiki.com/ja/wiki/sensenova-roborsi

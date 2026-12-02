---
title: "DR Tulu 2"
subtitle: "アレン人工知能研究所が模擬検索環境での強化学習により開発した40億パラメータの公開深層調査エージェント"
canonical_url: https://mimirwiki.com/ja/wiki/dr-tulu-2
language: ja
page_class: entity
revision_sha256: a2aeb5ba8678037a138257688201d76937a7bf4406d521edd4ee4806501714b8
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/ja/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/ja/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/ja/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> 2026年12月1日に発表されたDR Tulu 2は、Qwen3.5-4Bを教師ありファインチューニング（SFT）や蒸留なしで強化学習により直接事後学習した40億パラメータモデルDR-Tulu2-4Bと、ローカルの模擬検索環境を構築する別個のフレームワークDR-Anythingを組み合わせたものである。Ai2はモデル重みをApache 2.0で公開し、学習・評価コードをGitHubで、さらに技術報告書とODC-Byライセンスの3つのドメインデータセット（一般Web、科学、金融）を公開した。Ai2は、比較対象の公開DRエージェントの中で10個中9個のベンチマークにおいて最高スコアを達成し、sim-to-realギャップは観測されなかったと報告している。

DR Tulu 2（公開モデル名 DR-Tulu2-4B）は、アレン人工知能研究所（Allen Institute for AI、Ai2）と大学の共同研究者が開発した公開の深層調査（deep research、DR）エージェントであり、Webや専門分野のコーパスを対象に複数ターンの検索、閲覧、統合を行う。

**別名:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## 主要な事実

- **開発元:** Allen Institute for AI（Ai2）および大学共同研究者 [4]
- **公開日:** 2026年12月1日 [1]
- **ベースモデルと規模:** Qwen3.5-4B（40億密パラメータ、128Kコンテキスト） [4]
- **学習手法:** DR-Anythingによる模擬環境での直接強化学習 [1]
- **モデルライセンス:** Apache 2.0（データセットはODC-Byで別途ライセンス） [4]

## ファクトシート

- **プロジェクト名:** DR Tulu 2（モデル：DR-Tulu2-4B） [1]
- **フレームワーク:** DR-Anything（模擬検索環境生成器） [1]
- **開発元:** Ai2、ワシントン大学、ウォータールー大学、カーネギーメロン大学 [4]
- **公開日:** 2026年12月1日 [1]
- **ベースモデル:** Qwen3.5-4B [4]
- **パラメータ数:** 40億（密モデル） [4]
- **学習ロールアウト:** 128Kトークンコンテキスト、ロールアウトあたり最大150回のツール呼び出し [4]
- **公開ドメイン:** 一般Web、科学文献、金融開示資料 [1]
- **モデルライセンス:** Apache 2.0 [4]
- **データセットライセンス:** ODC-By（Web、科学、金融コーパス） [5]

## DR Tulu 2の概要と2026年12月の公開

DR Tulu 2は、2026年12月1日にアレン人工知能研究所（Ai2）がワシントン大学、ウォータールー大学、カーネギーメロン大学の研究者と共同で公開したプロジェクトであり、Ai2の「Beyond the Model」イベントにおける4つの公開リリースの第2弾である。今回の公開には、40億パラメータのエージェントモデルDR-Tulu2-4B、環境生成フレームワークDR-Anything、公開の評価・学習コード、技術報告書、および3つのドメイン検索環境が含まれる。[1][4]

Ai2はエージェントモデルと環境フレームワークを明確に区別している。DR-Tulu2-4Bは複数ターンにわたって検索クエリを反復的に発行し、ページを開いて回答を統合するモデルである一方、DR-Anythingは学習用の調査質問、検証器（verifier）、およびローカル文書コーパスを合成するための別個のフレームワークである。[1][2]

## DR Tulu 2、DR-Anything、および模擬強化学習

商用のライブWeb検索APIに対して強化学習（RL）で深層調査エージェントを学習させる場合、クエリごとの課金、レート制限、ネットワーク遅延が制約となる。DR-Anythingは、文書コレクションと少数のシード質問から根拠のある調査質問と採点用検証器を合成し、エージェントが検索する可能性の高いWebページを用いてローカルの検索可能コーパス（ローカルBM25インデックスで提供）を拡張することで、このボトルネックを解消する。[1][2][3]

DR-Tulu2-4Bは、教師ありファインチューニング（SFT）やより大規模な教師モデルからの蒸留を行わず、Qwen3.5-4Bに強化学習を直接適用して事後学習されている。Hugging Faceのモデルカードによると、この40億密パラメータモデルは128Kトークンのコンテキスト長とロールアウトあたり最大150回のツール呼び出しで学習され、ローカル検索ツールおよびWebターミナルツールと対話する。[4]

## DR Tulu 2の報告ベンチマークと学習効率

技術報告書および公開ブログ記事において、Ai2はDR-Tulu2-4Bが一般Web、金融、科学調査にわたる10個のベンチマークのうち9個で、比較対象の公開深層調査エージェントの中で最高水準（SOTA）の精度を達成したと報告した。Ai2によると、DR-Tulu2-4Bは評価した最強の公開ベースライン（ページ要約器を備えたTongyi DeepResearch）を10ベンチマーク平均で9.7ポイント上回り、はるかに大規模なNemotron 3 Super 120B-A12B上に構築されたエージェントを平均8ポイント以上上回った。[1][2]

技術報告書のFigure 4(a)では、Ai2は200回の学習更新時点における3つのタスクについてライブWeb学習と模擬学習を比較し、ライブWeb学習の平均精度35.4に対して模擬学習は38.2を記録したと報告しており、これらの実験ではsim-to-realギャップが観測されなかったことを示している。また著者らは、検索をオフラインに移行することで、ロールアウトあたりの検索待ち時間が233倍高速化（186秒から0.8秒）され、実験の検索コストが260分の1（4,548ドルから17.52ドル）に削減されたと報告している。[2]

## DR Tulu 2の公開成果物、ライセンス、および未検証の限界

Ai2は、DR-Tulu2-4Bの重みをHugging Faceで公開し、Prime-RL学習レシピ、Verifiers評価クライアント、およびローカルBM25インデックスビルダーをGitHub上でApache 2.0ライセンスのもとに公開した（研究および教育用途に関するAi2のResponsible Use Guidelinesが適用される）。Hugging Face上の3つの付随ドメインデータセット（allenai/dr-tulu2-web、allenai/dr-tulu2-science、allenai/dr-tulu2-finance）は、ODC-Byライセンスのもとで別途配布されている。[3][4][5][6][7]

2026年12月2日現在、すべての精度およびコストの数値はAi2自身の技術報告書と制御された実験設定に基づくものである。独立した第三者による再現検証、英語以外の言語や未知の文書分布への汎化性能、および（実験用の検索API費用ではない）エンドツーエンドの本番運用コストについては未検証のままである。[2]

## よくある質問

### DR Tulu 2とDR-Anythingの違いは何ですか？

DR Tulu 2（DR-Tulu2-4Bとして公開）は、検索と回答の統合を行う40億パラメータの深層調査エージェントモデルです。DR-Anythingは、学習用の質問、検証器、およびローカル模擬検索環境を自動生成するためにAi2が構築した別個のフレームワークです。 [1][2]

### DR-Tulu2-4Bはどのようなベースモデルと学習手法を使用していますか？

DR-Tulu2-4Bは、教師ありファインチューニング（SFT）や教師モデルからの蒸留を行わず、模擬検索環境における強化学習を用いてQwen3.5-4Bから直接事後学習されています。 [4]

### Ai2のテストにおいて、模擬学習はライブWeb検索学習と比較してどうでしたか？

Ai2の技術報告書のFigure 4(a)にある3タスク・200更新時点の比較では、模擬学習はライブWeb学習の35.4に対して平均精度38.2を達成し、同時に検索待ち時間を233分の1に短縮し、実験検索コストを4,548ドルから17.52ドルへ削減しました。 [2]

### DR Tulu 2の重み、コード、データセットにはどのライセンスが適用されますか？

DR-Tulu2-4Bのモデル重みとGitHubリポジトリはApache 2.0ライセンスで提供されており、Hugging Faceで公開された3つのデータセット（Web、科学、金融）にはODC-Byライセンスが適用されます。 [3][4][5][6][7]

## 引用できる文

- Ai2は2026年12月1日、DR Tulu 2（DR-Tulu2-4B）とDR-Anythingを、コード、技術報告書、およびWeb・科学・金融の各環境とともに公開した。 [1][2][3]
- DR-Tulu2-4BはSFTや蒸留を行わず強化学習によってQwen3.5-4Bから直接事後学習されており、128Kコンテキストとロールアウトあたり最大150回のツール呼び出しを使用する。 [4][1]
- Ai2は、比較対象の公開深層調査エージェントの中で10個中9個のベンチマークで最高水準の成績を達成し、Tongyi DeepResearchを平均9.7ポイント上回ったと報告した。 [1][2]
- Ai2のFigure 4(a)における3タスク・200更新時点の比較では、模擬学習が38.2、ライブWeb学習が35.4のスコアを記録し、実験検索は233倍高速かつ260倍安価であった。 [2]
- DR-Tulu2-4Bの重みとGitHubコードはApache 2.0で公開され、Web・科学・金融のHugging FaceデータセットはODC-Byライセンスで提供されている。 [4][3][5][6][7]

## 年表

- 2026-12-01: アレン人工知能研究所（Ai2）と大学の共同研究者が、DR Tulu 2（DR-Tulu2-4B）、DR-Anything、技術報告書、Apache 2.0のコードと重み、およびODC-Byの3つの模擬検索データセットを公開。 [1][2][3][4]

## 出典

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). 公開 2026-12-01. https://allenai.org/blog/dr-tulu2 (閲覧 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). 公開 2026-12-01. https://allenai.org/papers/dr-tulu2 (閲覧 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). 公開 2026-12-01. https://github.com/allenai/dr-tulu2 (閲覧 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. 公開 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (閲覧 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. 公開 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (閲覧 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. 公開 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (閲覧 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. 公開 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (閲覧 2026-12-02; tier 3: official site)

## このページを引用する

Mimirwiki. "DR Tulu 2." 版 a2aeb5ba, 2026-12-02. https://mimirwiki.com/ja/wiki/dr-tulu-2

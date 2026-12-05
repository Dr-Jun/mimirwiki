---
title: "Mistral Crash Dynamics（Crashtral）"
subtitle: "車両全体の前面衝突シミュレーション向けにMistral AIが開発した物理基盤モデル"
canonical_url: https://mimirwiki.com/ja/wiki/mistral-crashtral
language: ja
page_class: entity
revision_sha256: 6b47ae486d98aa3a641e9d868483775412141693c7474a79841635f1cd93fcc0
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/ja/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/ja/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/ja/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics（Crashtral）

> Mistral Crash Dynamics（通称Crashtral）は、Mistral AI初の物理基盤モデルで、TimestralやClipstralとともに特化型モデル群「Forged models」に属する。2026年12月3日に早期プレビューとして発表され、関連論文はarXiv（2612.04257v1）で公開された。前面衝突時の車両全体の構造変形の時間推移を数秒で予測し、学習した衝突時の物理挙動を異なる車両にも適用できる。モデルの重みは2027年1月にHugging Faceで公開予定である。

Mistral Crash Dynamics（Crashtral）は、前面衝突シミュレーションにおける車両全体の構造変形を予測する、Mistral AI初の物理基盤モデルである。

**別名:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## 主要な事実

- **開発元:** Mistral AI [2]
- **モデル系列:** MistralのForged models [2]
- **発表日:** 2026年12月3日（早期プレビュー） [2]
- **研究論文:** arXiv:2612.04257v1（2026年12月2日） [5]
- **アーキテクチャ:** マルチスケールTransformer「Armadillo」 [5]
- **モデルの重みの公開:** 2027年1月にHugging Faceで公開予定 [2]

## ファクトシート

- **分類:** 物理基盤モデル [2]
- **公表されたモデル規模:** 15億パラメータ（プレビュー掲載時） [3]
- **主な用途:** 前面衝突時の車両全体の変形予測 [2]
- **学習データ:** 有限要素解析（FEA）による衝突シミュレーション [5]
- **適応効率:** 新しい車両への適応に必要なシミュレーション数を約6.8分の1から27分の1に削減 [5]
- **認証状況:** 研究・エンジニアリング向けプレビューであり、規制に基づく試験には該当しない [6]

## 概要とForged modelsにおける位置づけ

Mistral Crash Dynamics（Crashtral）はMistral AI初の物理基盤モデルで、2026年12月3日に、TimestralやClipstralと並ぶ同社の特化型モデル群「Forged models」の一つとして発表された。[1][2] Mistral AIは、知的財産を保護しながら製品の物理的挙動をモデル化できるソブリンAIシステムを求める、自動車・産業分野のエンジニアリングチーム向けと位置づけている。[2]

Crashtralは早期プレビューとして発表され、モデル情報を追跡するカタログには15億パラメータと記載されている。前面衝突時に車両全体の構造が時間とともにどう変形するかを予測し、従来のソルバーで数時間かかる計算を数秒で行う。[2][3][4] Mistral AIは、2027年1月にHugging Faceでモデルの重みを公開するとしている。[2]

## Armadilloアーキテクチャと有限要素解析（FEA）における汎化性能

技術論文「Crashtral: A Foundation Model for Full-Vehicle Crash Simulation」（arXiv:2612.04257v1、2026年12月2日公開）で、Mistralの研究者らはArmadilloアーキテクチャの詳細を説明している。Armadilloは、車両のメッシュ要素、部品、接続要素から生成してトークン化した測地パッチを処理するマルチスケールTransformerである。[5]

車両全体を対象とした有限要素解析（FEA）による衝突シミュレーションのデータで学習したこのモデルは、形状の異なる車両間でもスケーリング則を示し、学習時に含まれていなかった車両にも衝突時の物理挙動を汎化できる。[2][5] 論文によると、新しい車両設計に適応させるためにCrashtralをファインチューニングする際、必要なシミュレーション数は約6.8分の1から27分の1に減る。また、衝突パルスや客室への車体構造の侵入量など、衝突安全性の評価に用いられる指標にも対応する。[5]

## 実車衝突試験との関係と未公表事項

Crashtralは設計初期段階のシミュレーションを対象とする。実車の安全性評価や規制適合性の判定には、米国道路安全保険協会（IIHS）などが実施する前面衝突試験や中程度のオーバーラップによる評価など、標準化された実車衝突試験が引き続き用いられる。[6][7] IIHSの試験手順は前面衝突試験の参考資料であり、Crashtralの公式な検証や認証を示すものではない。[6][7]

2026年12月4日時点で、Crashtralのモデルの重み、具体的なソフトウェアライセンス、商用利用条件、独立した第三者による工学的なベンチマークは、いずれも公開されていない。[2][3]

## 企業での導入に向けた取り組みと2027年1月の重み公開計画

Mistral AIはCrashtralを企業向けの取り組み「Mistral Forge」に関連づけている。同社によると、2026年には自動車、航空宇宙、半導体、製造の各分野を代表する10社が、エンジニアリング向けのソブリンAIでMistralと提携した。この10社には、欧州の主要工業企業上位10社のうち5社が含まれる。[1][2]

Mistralは2027年1月にHugging Faceでモデルの重みを公開することで、エンジニアリングチームが社内のCADやFEAのデータセットを外部クラウドに渡さず、自社の車両形状を使って車両全体の衝突シミュレーションモデルを試験し、ファインチューニングできるようにすることを目指している。[2]

## よくある質問

### Mistral Crash Dynamics（Crashtral）は何をするモデルか。

Crashtralは、有限要素解析（FEA）による衝突シミュレーションデータで学習した物理基盤モデルで、前面衝突時に車両全体の構造が時間とともにどう変形するかを数秒で予測する。 [2][5]

### Crashtralのモデルの重みはいつ公開されるか。

Mistral AIは2026年12月3日、Crashtralを早期プレビューとして発表し、2027年1月にHugging Faceでモデルの重みを公開するとした。 [2]

### Crashtralは、IIHSの安全性評価に用いられるような実車衝突試験に取って代わるか。

取って代わることはない。Crashtralは車両設計工程の迅速化を目的としたエンジニアリング向けシミュレーションのプレビューである。IIHSの前面衝突評価など、標準化された実車衝突試験が、実車の安全性評価の基準として引き続き用いられる。 [6][7]

### Crashtralはどのようなニューラルネットワークのアーキテクチャを使っているか。

arXiv:2612.04257v1によると、Crashtralは、車両のメッシュ要素、部品、接続要素から生成してトークン化した測地パッチを処理するマルチスケールTransformer「Armadillo」を採用している。 [5]

## 引用できる文

- Mistral AIは2026年12月3日、Forged modelsの一つとして、同社初の物理基盤モデルであるMistral Crash Dynamics（Crashtral）を発表した。モデルの重みは2027年1月にHugging Faceで公開予定である。 [1][2][4]
- Crashtralは測地パッチを処理するマルチスケールTransformer「Armadillo」を採用し、有限要素解析（FEA）による衝突シミュレーションで学習している。ファインチューニングによって新しい車両に適応させる際に必要なシミュレーション数を、約6.8分の1から27分の1に削減する。 [5]
- 2026年12月4日時点でCrashtralは早期プレビュー段階にあり、モデルの重みと最終的なライセンス条件は未公開である。IIHSの前面衝突評価などの実車安全試験に代わる手段として認証されていない。 [2][3][6][7]
- Mistral AIによると、2026年には自動車、航空宇宙、半導体、製造の各分野を代表する10社が、エンジニアリング向けのソブリンAIでMistralと提携した。 [2]

## 年表

- 2026-12-02: Mistralの研究者らが論文「Crashtral: A Foundation Model for Full-Vehicle Crash Simulation」をarXiv（2612.04257v1）で公開。 [5]
- 2026-12-03: Mistral AIがForged modelsの一つとして、Mistral Crash Dynamics（Crashtral）を早期プレビューとして発表。 [1][2]
- 2027-01: Hugging FaceでCrashtralのモデルの重みを公開予定。 [2]

## 出典

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. 公開 2026-12-03. https://mistral.ai/products/forge/ (閲覧 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. 公開 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (閲覧 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. 公開 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (閲覧 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). 公開 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (閲覧 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. 公開 2026-12-02. https://arxiv.org/html/2612.04257v1 (閲覧 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). 公開 2026-01-01. https://www.iihs.org/ratings/about-our-tests (閲覧 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). 公開 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (閲覧 2026-12-04; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Mistral Crash Dynamics（Crashtral）." 版 6b47ae48, 2026-12-04. https://mimirwiki.com/ja/wiki/mistral-crashtral

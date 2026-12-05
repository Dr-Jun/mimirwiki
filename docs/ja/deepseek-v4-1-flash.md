---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeekが重みを公開したマルチモーダル混合エキスパート（MoE）モデル。基本パラメータ5520億、Engramパラメータ1960億"
canonical_url: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
language: ja
page_class: entity
revision_sha256: 5fb601d40cbaa7647bab61c0dcd253afcf4c01b1c613aff4681fc30cbcfb857b
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> DeepSeek-V4.1-Flashは、DeepSeekが2026年9月10日にMITライセンスで重みを公開したマルチモーダル混合エキスパート（MoE）モデルである。同年9月17日に技術報告書（arXiv:2609.19969）、10月17日に1017更新版が公開された。APIでのモデル名はdeepseek-flash。非対称の因果エンコーダー・デコーダー構成を採用し、基本パラメータ5520億（入力時に80億、出力時に160億が有効）とEngramパラメータ1960億の計7480億パラメータを持つ。コンテキストウィンドウは100万トークン。2026年12月3日、Axel Labsは24 GBのRTX 4090 1基と468.1 GiBのサーバーRAMを用いて1017版の重みで動作することを実演した。

DeepSeek-V4.1-Flashは、DeepSeekが2026年9月10日にMITライセンスで重みを公開したマルチモーダル混合エキスパート（MoE）モデルである。

**別名:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## 主要な事実

- **開発元:** DeepSeek [1]
- **初回公開:** 2026年9月10日（1017更新版は2026年10月17日） [1]
- **アーキテクチャ:** 非対称の因果エンコーダー・デコーダー型MoEとEngramの組み合わせ [1]
- **パラメータ数:** 基本5520億、Engram 1960億（合計7480億） [2]
- **有効パラメータ数:** 入力時80億、出力時160億 [1]
- **ライセンス／コンテキスト:** MITライセンス／最大100万トークン [3]

## ファクトシート

- **分類:** マルチモーダルMoE言語モデル [1]
- **ライセンス:** MIT（重みを公開） [3]
- **技術報告書:** arXiv:2609.19969（2026年9月17日） [2]
- **APIでのモデル名:** deepseek-flash [5]
- **更新版チェックポイント:** DeepSeek-V4.1-Flash-1017（2026年10月17日） [4]
- **2026年12月の実演:** Axel Labs：RTX 4090 1基とホストRAM 468.1 GiB [7]

## 非対称MoEアーキテクチャとパラメータの内訳

DeepSeekは2026年9月10日、視覚情報を直接処理できる新しいマルチモーダルアーキテクチャを採用したモデル群のうち、最小のモデルとしてDeepSeek-V4.1-Flashを発表した。同年9月17日には技術報告書（arXiv:2609.19969）を公開した。[1][2]

このモデルは、非対称の因果エンコーダー・デコーダー型の混合エキスパート（MoE）構成を採用する。入力処理では80億、出力生成では160億のパラメータを有効化し、KVキャッシュに必要なメモリを削減する。[1] 技術報告書では、**基本ネットワークのパラメータ5520億**と**Engramのパラメータ1960億**を区別している。両者の合計は7480億で、コンテキストウィンドウは最大100万トークンである。[2]

## 重みの公開、1017更新版、APIによる利用

DeepSeekは、DeepSeek-V4.1-Flashの初版の重みをMITライセンスでHugging Faceに公開した。[3] 2026年10月17日には更新版チェックポイント`DeepSeek-V4.1-Flash-1017`を公開し、同時に公開したAPIドキュメントで、同社が提供するAPIでのモデル名を`deepseek-flash`とした。[4][5][6] 利用方法には、公開された重みを使って自前の環境で運用する方法と、DeepSeekが提供するAPIを使う方法がある。[4][5]

## 2026年12月3日のRTX 4090 1基を用いたサーバーでの実演

DeepSeek-V4.1-Flashは、Axel Labsが2026年12月3日に動作実演を公開したことで、同月初旬に業界メディアで再び取り上げられた。実演では、24 GBのNVIDIA GeForce RTX 4090 GPU 1基とAMD EPYC 9534サーバーCPUを組み合わせ、`deepseek-ai/DeepSeek-V4.1-Flash-1017`を動作させた。合計7480億パラメータの重みは再量子化せず、公開時のFP8とMXFP4を組み合わせた精度のまま使用した。[7]

Axel Labsによると、同社のAxel Engineでの実行時にホストRAMに常駐していたデータは468.1 GiBだった。推論モードを使わないチャットプロンプト1件の実行記録では、91.61秒で6862トークンを出力した。デコード速度は毎秒78.76トークンで、最初のトークンが出るまでの4.50秒を含めると、処理全体では毎秒74.91トークンだった。[7]

## 実演結果の適用範囲と未検証事項

Axel Labsが実演で報告した処理速度は、使用したサーバーCPU、ホストメモリ使用量468.1 GiB、リクエスト1件のみの実行条件、および使用したプロンプトに依存する。[7] 2026年12月5日時点で、独立した第三者による再現や、一般的な家庭向けデスクトップPCで同等の処理速度が得られることは確認されていない。

## よくある質問

### DeepSeek-V4.1-Flashのパラメータ数が5520億とも7480億ともされるのはなぜか？

DeepSeekの技術報告書では、基本MoEパラメータ5520億（入力時に80億、出力時に160億が有効）とEngramパラメータ1960億を区別している。7480億は両者の合計である。 [1][2][7]

### DeepSeek-V4.1-Flashはオープンソースか？ APIではどう利用するのか？

DeepSeekは、初版と1017版のチェックポイントをMITライセンスでHugging Faceに公開した。DeepSeekが提供するAPIでは、モデル名にdeepseek-flashを指定する。 [3][4][5]

### Axel Labsの2026年12月の実演は、DeepSeek-V4.1-Flashが一般的なゲーミングPCで動作することを示しているか？

一般的なゲーミングPCでの動作を示したものではない。実演では24 GBのRTX 4090 GPU 1基に加え、AMD EPYC 9534サーバーCPUを使い、一般的な家庭向けPCのメモリ容量を大幅に上回る468.1 GiBをホストRAMに常駐させていた。 [7]

### DeepSeek-V4.1-Flash-1017では何が変わったか？

DeepSeek-V4.1-Flash-1017は、2026年10月17日にHugging Faceで公開された更新版チェックポイントである。同時にDeepSeek APIのリリースノートも更新された。 [4][5][6]

## 引用できる文

- DeepSeekは2026年9月10日、視覚情報を直接処理できる非対称の因果エンコーダー・デコーダー型MoEモデル、DeepSeek-V4.1-FlashをMITライセンスで公開した。 [1][3]
- 技術報告書arXiv:2609.19969は、基本パラメータ5520億（入力時に80億、出力時に160億が有効）とEngramパラメータ1960億（合計7480億）を区別し、コンテキストウィンドウを100万トークンとしている。 [1][2]
- DeepSeekは2026年10月17日に更新版チェックポイントDeepSeek-V4.1-Flash-1017を公開し、自社APIでのモデル名をdeepseek-flashとした。 [4][5][6]
- 2026年12月3日、Axel Labsは24 GBのRTX 4090 1基とAMD EPYC 9534 CPUを使い、FP8とMXFP4を組み合わせた7480億パラメータの重みでモデルを動作させた。実行時にはホストRAMに468.1 GiBが常駐していた。 [7]

## 年表

- 2026-09-10: DeepSeekがDeepSeek-V4.1-Flashを発表し、マルチモーダルMoEモデルの重みをMITライセンスで公開する。 [1][3]
- 2026-09-17: DeepSeekが、基本パラメータ5520億とEngramパラメータ1960億、および100万トークンのコンテキストウィンドウを詳述した技術報告書arXiv:2609.19969を提出する。 [2]
- 2026-10-17: DeepSeekがDeepSeek-V4.1-Flash-1017のチェックポイントを公開し、deepseek-flashのAPIドキュメントを更新する。 [4][5][6]
- 2026-12-03: Axel Labsが24 GBのRTX 4090 1基とAMD EPYC 9534を搭載したサーバーで、468.1 GiBのホストRAMを使用し、7480億パラメータのDeepSeek-V4.1-Flash-1017を動作させる。 [7]

## 出典

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. 公開 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (閲覧 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 公開 2026-09-17. https://arxiv.org/html/2609.19969 (閲覧 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. 公開 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (閲覧 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. 公開 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (閲覧 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. 公開 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (閲覧 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. 公開 2026-10-17. https://api-docs.deepseek.com/updates/ (閲覧 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. 公開 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (閲覧 2026-12-05; tier 3: official site)

## このページを引用する

Mimirwiki. "DeepSeek-V4.1-Flash." 版 5fb601d4, 2026-12-05. https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash

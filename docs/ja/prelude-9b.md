---
title: "Prelude 9B"
subtitle: "OpenEuroLLMコンソーシアムによる90億パラメータのオープンソース多言語基盤言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/prelude-9b
language: ja
page_class: entity
revision_sha256: 12bfe0172f39730a78821b31fd83528d6b31a9c246e8cccba65fb306f441cc00
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/prelude-9b.md
  txt: https://mimirwiki.com/ja/wiki/prelude-9b.txt
  json: https://mimirwiki.com/ja/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/ja/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9Bは、OpenEuroLLMコンソーシアムが開発した90億9500万パラメータの密な基盤言語モデルで、Apache 2.0ライセンスで公開されている。CINECAのスーパーコンピューターLeonardo上で、欧州の言語を中心とする35言語の約10兆トークンを用いて学習された。後続のファインチューニングに向けて、チェックポイント、学習データ、設定、評価結果が公開されている。

Prelude 9Bは、EUの共同資金提供を受けるOpenEuroLLMコンソーシアムがApache 2.0ライセンスで公開した、90億9500万パラメータのテキスト専用の密な基盤言語モデルである。Qwen3のデコーダー専用Transformerアーキテクチャに準拠し、内部では「baby」というコードネームで呼ばれていた。学習には、CINECAのスーパーコンピューターLeonardoのGPU 1,024基と、約10兆トークンが用いられた。チャットアシスタントとしての利用ではなく、後続のファインチューニングに向けた研究基盤として設計されており、モデルのチェックポイント、ウォームアップ・安定フェーズの学習データ、データパッキング用コード、学習ログ、ベンチマーク評価結果が公開されている。

**別名:** Prelude 9B base, openeurollm/prelude-base, OpenEuroLLM Prelude

## 主要な事実

- **開発元:** OpenEuroLLMコンソーシアム [1]
- **パラメータ数:** 90億9500万（密なモデル） [4]
- **学習トークン数:** 約10兆 [1]
- **コンテキスト長:** 4Kトークンで学習し、256Kトークンに拡張 [1]
- **ライセンス:** Apache 2.0 [2]

## ファクトシート

- **開発元:** OpenEuroLLMコンソーシアム（EU助成金番号101195233） [1]
- **モデルの種類:** 密な自己回帰型デコーダー専用Transformer [2]
- **パラメータ数:** 90億9500万 [4]
- **ベースアーキテクチャ:** Qwen3（36層、隠れ次元4,096） [2]
- **トークナイザー:** 256K規模のSentencePiece BPE（語彙数262,145） [2]
- **学習用計算資源:** CINECAのLeonardo、256ノード（GPU 1,024基） [2]
- **データ準備:** EuroHPCのスーパーコンピューターLUMI [3]
- **言語:** データ分析では35言語（対象は36言語） [4]
- **知識のカットオフ:** 2025年末 [1]
- **ライセンス:** Apache 2.0 [2]

## Prelude 9Bのアーキテクチャと学習構成

Prelude 9Bは、90億9500万パラメータを持つテキスト専用の密な自己回帰型Transformerである。Qwen3のアーキテクチャに準拠し、入力と出力の埋め込みの重みは共有しない。[2][4] 36層、隠れ次元4,096、SwiGLUフィードフォワード層の中間次元12,288、32個のアテンションヘッドと8個のキー・バリューグループ（ヘッド次元128）を備え、回転位置埋め込み（RoPE、基数100,000）、QK-normを併用したRMSNorm、BF16精度を採用している。[2]

OpenEuroLLMは、欧州の言語に合わせて、256K規模の語彙を持つ独自のSentencePiece BPEトークナイザーを学習した。語彙は262,145トークンで、パディング後のサイズは262,272となる。128K/131K版も提供されている。[1][2] 学習にはCINECAのスーパーコンピューターLeonardoの256ノード（GPU 1,024基）を使用し、合計約10兆トークンで1,192,093反復を実施した。学習率にはウォームアップ・安定・減衰（warmup-stable-decay、WSD）スケジュールを採用し、8兆トークンのウォームアップ・安定フェーズと2兆トークンのアニーリングフェーズを経た後、コンテキスト長を4Kトークンから256Kトークンに拡張した。[1][2][3]

## Prelude 9Bの学習データと欧州言語の構成

Prelude 9Bの学習コーパスは、EuroHPCのスーパーコンピューターLUMI上で準備された。準備段階では、ベンチマークデータの混入除去と、個人を特定できる情報（personally identifiable information、PII）のマスキングが行われた。[3] OpenEuroLLMの対話型データ分析によると、公開データは11のデータセット群と35の言語グループにまたがり、約9.79兆トークン（9,786,924,145,585トークン）を含む。プロジェクト概要では対象となる欧州の言語を36とし、モデルカードには言語・文字体系のコードが41件記載されている。[2][4][5]

| データセット群 | 公開トークン数 | 割合 |
| --- | --- | --- |
| `dclm-1.0` | 3.49兆 | 35.7% |
| `nemotron-cc-1.0` | 2.50兆 | 25.6% |
| `finepdfs-1.0.0` | 1.31兆 | 13.3% |
| `hplt-3.0` | 9,797億 | 10.0% |
| `nemotron-cc-tower+-0.1` | 4,558億 | 4.7% |
| `nemotron-cc-opus-1.1` | 3,547億 | 3.6% |
| `finepdfs-edu-1.0.0` | 2,842億 | 2.9% |
| `starcoder-0.0.0` | 2,769億 | 2.8% |
| `olmo-mix-1124` / `megamath` / `finemath` | 合計1,338億 | 1.4% |

学習データ全体の約80%は英語テキスト、数学、コードで構成され、残りの約20%はその他の欧州の言語に配分されている。[1][2]

## Prelude 9Bの公開資料とコンソーシアムによる評価

OpenEuroLLMは、Prelude 9BをApache 2.0ライセンスで公開した。あわせて、モデルの`pre-anneal`および`post-anneal`ブランチ、2,400反復ごとに保存した中間チェックポイント、ウォームアップ・安定フェーズで使用した学習データ集`baby`、データパッキング用リポジトリ`training-data-packer`、Weights & Biasesのログ、評価スコアも公開した。[1][2][6][8][9] コンソーシアムによると、アニーリングとコンテキスト拡張に使用したデータ集`flag`はパッキング作業中であり、2026年12月に公開予定である。[1][3]

OpenEuroLLMの評価ダッシュボードによると、学習データへの混入を除去した7つの多言語ベンチマーク群での`Prelude-base 9B`の平均スコアは、0から1の尺度で0.67だった。内訳は、ARC Challenge MTが0.48、Belebeleが0.87、Global MMLUが0.66、INCLUDEが0.62、MultiBLiMPが0.94、XCSQAが0.44、xHellaSwagが0.65である。同コンソーシアムが報告した他モデルの平均スコアは、Apertus 8Bが0.63、EuroLLM 9Bが0.58、Llama 3.1 8Bが0.59、Qwen3.5 9Bが0.67だった。[7] OpenEuroLLMは英語、ドイツ語、ノルウェー語（NorEval）、フィンランド語（FIN-bench）向けの個別の評価スイートも公開している。また、Preludeは`transformers`、`vLLM`、`SGLang`で動作するとしている。[1][2][7]

## Prelude 9Bの制約と今後の公開予定

OpenEuroLLMによると、Prelude 9Bは次のトークンを予測するための事前学習済み基盤モデルであり、指示チューニング、アラインメント、安全性フィルタリングは施されていない。[1] 要求を拒否するための挙動は備えておらず、対話向けの調整も行われていない。リアルタイムの情報へのアクセスやツールの使用には対応せず、知識のカットオフは2025年末である。追加のファインチューニングや安全対策を行わずに、そのままチャットボットとして導入したり、重大な影響を伴う意思決定に用いたりすることは推奨されない。[1]

2026年12月4日時点では、指示チューニング版のモデル（`prelude-instruct`）は開発中とされており、プロジェクトページでは320億パラメータの密なモデルも今後公開予定とされている。[1][4] コンソーシアムの告知ページには告知自体の公開日が明記されておらず、`prelude-instruct`の公開日、アニーリングとコンテキスト拡張に用いた残りのデータの公開完了時期、および独立した第三者によるベンチマーク結果の再現は、いずれも未確認である。[1][3]

## よくある質問

### Prelude 9Bとは何か？

Prelude 9Bは、EUの共同資金提供を受けるOpenEuroLLMコンソーシアムが初めて公式に公開したオープンソースの基盤言語モデルである。90億9500万パラメータを持つテキスト専用の密なモデルで、Apache 2.0ライセンスで公開されている。 [1][2][4]

### Prelude 9Bはそのままチャットボットとして使えるか？

OpenEuroLLMは、そのまま使うことを推奨していない。Prelude 9Bは事前学習済みの基盤モデルであり、指示チューニング、アラインメント、安全性フィルタリングは施されていない。利用者向けに提供する前に、用途に応じたファインチューニングと安全対策を行うことが推奨されている。 [1]

### Prelude 9Bの学習には何言語、何トークンが使われたか？

学習には約10兆トークンが使われた。内訳は、ウォームアップ・安定フェーズが8兆トークン、アニーリングフェーズが2兆トークンである。データの約80%は英語、数学、コードで、約20%はその他の欧州の言語である。データ分析ページでは35の言語グループが集計され、プロジェクト概要では対象言語が36とされている。 [1][3][4][5]

### すでに公開されているものと、今後公開されるものは何か？

基盤モデル、アニーリング前後のチェックポイント、中間チェックポイント、ウォームアップ・安定フェーズのデータ、データパッキング用コード、評価スコアは、Apache 2.0ライセンスで公開されている。アニーリングとコンテキスト拡張に使用したデータ集（`flag`）と`prelude-instruct`は今後公開予定とされている。 [1][3][8][9]

## 引用できる文

- Prelude 9Bは、Qwen3のアーキテクチャに準拠した90億9500万パラメータの密なデコーダー専用Transformerであり、Apache 2.0ライセンスで公開されている。 [2][4]
- OpenEuroLLMは、CINECAのスーパーコンピューターLeonardoの256ノード（GPU 1,024基）を使用し、約10兆トークンでPrelude 9Bを学習した。 [1][2]
- Prelude 9Bは4Kトークンのコンテキスト長で学習され、その後256Kトークンに対応するよう拡張された。 [1][2]
- OpenEuroLLMの事前学習データ分析によると、公開データは11のデータセット群と35言語にまたがる約9.79兆トークンで、英語、数学、コードが約80%を占める。 [1][5]
- OpenEuroLLMが学習データへの混入を除去した7つの多言語ベンチマーク群で、Prelude-base 9Bの平均スコアは0.67だった。 [7]

## 年表

- 2025-12: Prelude 9Bの事前学習データにおける知識のカットオフ（2025年末）。 [1]
- 2026-12: OpenEuroLLMがPrelude 9Bの基盤モデルの重み、アニーリング前後のチェックポイント、ウォームアップ・安定フェーズのデータ、評価結果を公開。`flag`データは2026年12月に公開予定。 [1][3][8][9]

## 出典

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (閲覧 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (閲覧 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (閲覧 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (閲覧 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (閲覧 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (閲覧 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (閲覧 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (閲覧 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (閲覧 2026-12-04; tier 3: official site)

## このページを引用する

Mimirwiki. "Prelude 9B." 版 12bfe017, 2026-12-04. https://mimirwiki.com/ja/wiki/prelude-9b

---
title: "llama.cpp"
subtitle: "ggml-org が保守する、CPU と GPU のハードウェア上で大規模言語モデルをローカル実行するためのオープンソース C/C++ 推論エンジン"
canonical_url: https://mimirwiki.com/ja/wiki/llama-cpp
language: ja
page_class: entity
revision_sha256: c5fbfd3402de9aa00baecf2e71fc059b3ebd3fb0d60cd2148e6f6fb57045e10f
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/llama-cpp.md
  txt: https://mimirwiki.com/ja/wiki/llama-cpp.txt
  json: https://mimirwiki.com/ja/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/ja/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp は、ggml-org が保守するオープンソースの C/C++ 推論エンジンで、一般向けおよびワークステーション向けのハードウェア上で大規模言語モデルをローカル実行するためのものです。2026年11月26日、ggml-org は Hugging Face 上で AMD Ryzen および Radeon 向けのベンチマークダッシュボードを公開しました。このダッシュボードは、モデル、ビルド、量子化形式ごとに、コンテキスト深度ゼロからの PP512 プロンプト処理と TG128 トークン生成を個別に測定します。

llama.cpp は、パーソナルコンピュータ、ワークステーション、GPU 上で大規模言語モデルをローカルに実行するため、ggml-org のもとで開発されているオープンソースの C/C++ 推論エンジンです。標準化されたスループット測定のためのユーティリティ `llama-bench` を含み、`llama-install.sh` を通じて配布されるビルド済みのローカルインストールや、別途提供される Llama デスクトップアプリケーションを支えています。2026年11月26日、ggml-org は Hugging Face 上で AMD Ryzen および Radeon 向けの公開ベンチマークダッシュボードを公開しました。このダッシュボードは、モデル、ビルド、量子化形式ごとに、プロンプト処理（PP512）とトークン生成（TG128）のスループットを個別に追跡します。

**別名:** llama.cpp, 라마닷시피피

## 主要な事実

- **保守者 / リポジトリ:** ggml-org (github.com/ggml-org/llama.cpp) (時点 2026-11-28) [3]
- **実装言語:** C / C++ (時点 2026-11-28) [3]
- **AMD ベンチマークダッシュボードの公開:** 2026年11月26日（Radeon 8060S gfx1151 および Radeon AI Pro R9700S gfx1201） (時点 2026-11-26) [1]
- **主要なベンチマーク指標:** PP512（512 入力トークン、生成なし）および TG128（128 出力トークン、深度 0） (時点 2026-11-26) [1]

## ファクトシート

- **ソフトウェアの種類:** オープンソースのローカル LLM 推論エンジン [3]
- **組織:** ggml-org [3]
- **プログラミング言語:** C および C++ [3]
- **ベンチマークツール:** llama-bench [4]
- **AMD ダッシュボードの対象ハードウェア（2026年11月）:** Radeon 8060S（gfx1151）および Radeon AI Pro R9700S（gfx1201） [1]
- **関連デスクトップアプリ:** Llama アプリ（llama-install.sh 経由で配布） [6]

## llama.cpp のアーキテクチャとローカル推論エコシステム

llama.cpp は、`ggml-org` の下でホストされているオープンソースの C/C++ プロジェクトで、クラウド API に頼らずにローカルハードウェア上で大規模言語モデルの推論を可能にします。[3] コア推論エンジンと並んで、このリポジトリは、量子化形式およびハードウェアバックエンド全体で再現可能なコマンドラインベンチマークを行うための `llama-bench` を保守しています。[4] ビルド済みバイナリは `llama-install.sh` を通じてパッケージ化されており、これは別個のローカルデスクトップアプリケーション `llama.app` も支えています。[1][6]

## PP512 プロンプト処理と TG128 トークン生成を個別に測定する方法

2026年11月26日、ggml-org は Hugging Face Spaces 上で「llama.cpp x AMD Benchmark」ダッシュボードを公開しました。これは、AMD Ryzen および Radeon ハードウェア上でのローカル推論性能を経時的に追跡するためのもので、当初は Radeon 8060S（`gfx1151`）および Radeon AI Pro R9700S（`gfx1201`）を対象としています。[1][2] 性能を単一のスコアにまとめるのではなく、このダッシュボードは、2つの異なるワークロードを、どちらもコンテキスト深度ゼロ（`n_depth=0`）から開始し、トークン毎秒（平均スループット、`avg_ts`）で報告します。[1]

| ベンチマーク指標 | 測定されるワークロード | 開始コンテキスト深度 | 示すもの |
| --- | --- | --- | --- |
| PP512 | テキスト生成を行わずに 512 入力トークンを処理 | 0（`n_depth=0`） | プロンプトの取り込み（プリフィル）速度 |
| TG128 | 既存のコンテキストなしで 128 出力トークンを生成 | 0（`n_depth=0`） | 自己回帰デコーディング速度 |
| Context scaling タブ | コンテキスト長が増加する際のトークン生成スループット | 増加するコンテキスト | より長いコンテキストでのメモリ帯域幅の影響 |

ユーザーは、ハードウェア、モデル、llama.cpp のビルド、量子化形式で結果を絞り込むことができます。[1][2]

## 公開されている定期ベンチマークのワークフロー

ggml-org は、基盤となるベンチマーク結果と、`llama-install.sh` 内の `bench-gfx1151.yml` などの自動化された GitHub Actions ワークフローの両方を公開しています。これらは毎週、ビルド済みバイナリに対して `llama-bench` を実行します。[1][5] ワークフローを公開することで、開発者は、カーネル、ビルド、モデルの更新が AMD のローカル推論スループットに時間の経過とともにどう影響するかを検証できます。[1]

## 2026年11月時点のベンチマーク数値の限界

2026年11月28日時点で、AMD ダッシュボードのスループット数値は、特定の参照ハードウェア上での管理されたゼロ深度およびコンテキストスケーリングのテスト構成を反映したものであり、個々のユーザーのデバイスや実際のアプリケーション環境での速度を保証するものではありません。[1] さらに、トークン毎秒のスループットは実行速度のみを測定し、モデルの回答の正確性や品質は評価できません。[1][4]

## よくある質問

### llama.cpp とは何ですか？

llama.cpp は、ggml-org が保守するオープンソースの C/C++ 推論エンジンで、一般向けおよびワークステーション向けの CPU と GPU 上で大規模言語モデルをローカル実行するためのものです。 [3]

### プロンプト処理と応答生成の速度はどのように個別に測定されますか？

ggml-org の2026年11月26日付 AMD ベンチマークダッシュボードでは、PP512 は生成を行わずに 512 入力トークンを処理する速度を測定し、TG128 は先行コンテキストなしで 128 出力トークンを生成する速度を測定します。どちらもコンテキスト深度ゼロから開始し、平均トークン毎秒を報告します。一方、別の Context scaling タブでは、コンテキストが増えるにつれて生成速度がどう変化するかを追跡します。 [1][2]

### ベンチマークダッシュボード公開時に含まれていた AMD GPU はどれですか？

Hugging Face のダッシュボードで最初に選択可能なハードウェアは、AMD Radeon 8060S（gfx1151）と Radeon AI Pro R9700S（gfx1201）で、公開された GitHub ワークフローを通じて毎週テストされています。 [1][5]

### トークン毎秒の値が高いほど、回答品質が高いということですか？

いいえ。PP512 と TG128 は、特定のハードウェア、ビルド、量子化設定の下での実行スループットを測定するものであり、モデルの推論の正確性や出力品質を測定するものではありません。 [1][4]

## 引用できる文

- 2026年11月26日、ggml-org は Radeon 8060S（gfx1151）および Radeon AI Pro R9700S（gfx1201）を対象とする「llama.cpp x AMD Benchmark」ダッシュボードを Hugging Face 上で公開しました。 [1][2]
- AMD ベンチマークダッシュボードは PP512（生成を行わず 512 入力トークンを処理）と TG128（先行コンテキストなしで 128 トークンを生成）を分けており、どちらもコンテキスト深度ゼロから開始します。 [1]
- ggml-org は、llama-install.sh を通じて配布されるビルド済みバイナリに対して、毎週の定期公開ベンチマークワークフローを実行しています。このインストールプロジェクトは llama.app の基盤です。 [1][5][6]
- llama.cpp は ggml-org の下で C および C++ により保守されており、llama-bench ベンチマークユーティリティを含みます。 [3][4]

## 年表

- 2026-11-26: ggml-org が、AMD Ryzen および Radeon ハードウェア向けに、Hugging Face 上で公開の llama.cpp x AMD Benchmark ダッシュボードを公開します。 [1][2]

## 出典

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). 公開 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (閲覧 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (閲覧 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (閲覧 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (閲覧 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (閲覧 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (閲覧 2026-11-28; tier 3: official site)

## このページを引用する

Mimirwiki. "llama.cpp." 版 c5fbfd34, 2026-11-28. https://mimirwiki.com/ja/wiki/llama-cpp

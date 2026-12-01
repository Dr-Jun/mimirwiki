---
title: "Bel-0"
subtitle: "完全準同型暗号を用いて、暗号化された入力に対しMetaのLlama 3.1 8B Instructを実行するBelfort Labsの研究プレビュー"
canonical_url: https://mimirwiki.com/ja/wiki/bel-0
language: ja
page_class: entity
revision_sha256: 8b5060b9c0fb116caa91217c401d8bb84ae3cf8d3130d2f0f1337bc6dec3a60d
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/bel-0.md
  txt: https://mimirwiki.com/ja/wiki/bel-0.txt
  json: https://mimirwiki.com/ja/wiki/bel-0.json
  jsonld: https://mimirwiki.com/ja/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0は、Belfort Labsが2026年11月30日に公開した研究プレビューで、128ビットの安全性を持つ完全準同型暗号（FHE）を用いて、暗号化された入力に対しMetaのLlama 3.1 8B Instructを実行する。同社の測定では、NVIDIA B200 GPU 8基で最初のトークンまで4.8秒、その後の生成速度は毎秒1.7トークンだった。入力は最大128トークン、入出力の合計は最大513トークンで、共有秘密鍵を使うためテストデータ専用である。計算の正しさを証明する機能はない。

Bel-0は、Belfort Labsが2026年11月30日に公開した研究プレビューである。完全準同型暗号（FHE）を用いて、暗号化されたプロンプトに対し、Metaの大規模言語モデルLlama 3.1 8B Instructを直接実行する。クライアントはプロンプトを暗号化してから送信し、サーバーはプロンプト、中間活性値、回答の平文にアクセスせず、暗号文のままTransformerの推論を行う。返されたトークンはクライアントが復号する。公開プレビューでは全利用者が単一の秘密鍵を共有し、一度に処理できるリクエストは1件に限られる。プロンプトは最大128トークン、入出力の合計は最大513トークンであり、Belfort Labsはテストデータのみに使用するよう明記している。

**別名:** Belfort Bel-0, Bel-Zero

## 主要な事実

- **開発元・公開日:** Belfort Labs（2026年11月30日に研究プレビューを公開） [1]
- **ベース言語モデル:** Meta Llama 3.1 8B Instruct（2024年7月23日公開） [2]
- **暗号方式:** 完全準同型暗号（FHE、128ビットの安全性） [4]
- **報告された処理速度（B200 8基）:** 最初のトークンまで4.8秒、その後の生成速度は毎秒1.7トークン（Belfort Labsの測定） (時点 2026-11-30) [4]
- **プレビューのトークン上限:** 同時処理は1リクエスト、プロンプトは最大128トークン、入出力の合計は最大513トークン、鍵は共有 (時点 2026-11-30) [5]

## ファクトシート

- **開発元:** Belfort Labs [1]
- **公開日:** 2026年11月30日（研究プレビュー） [1]
- **ベースモデル:** Meta Llama 3.1 8B Instruct [7]
- **暗号方式:** 完全準同型暗号（FHE、128ビットの安全性） [4]
- **測定に使用したハードウェア:** NVIDIA B200 GPU 8基 [4]
- **鍵の構成（プレビュー）:** 単一の共有秘密鍵（テストデータ専用。秘密鍵1個あたりの評価鍵は約45 GB） [5]

## 完全準同型暗号を用いたBel-0の暗号化推論アーキテクチャ

Bel-0は、暗号文を復号せずに直接計算できる暗号技術である完全準同型暗号（FHE）を、MetaのLlama 3.1 8B Instructに適用している。FHEは、米国国立標準技術研究所（NIST）のプライバシー強化暗号技術（Privacy-Enhancing Cryptography）プロジェクトでも研究されている。[2][6][7] Bel-0のクライアント・サーバー構成（Belfort Labsの技術報告書の図6）では、クライアントが手元でプロンプトを暗号化する。サーバーは、プロンプト、中間活性値、出力の平文にアクセスせず、暗号文のままTransformerのプリフィルとトークン生成を行う。最終的な応答はクライアントが復号する。[2][3]

Belfort Labsによると、FHEはクラウドサーバーに対するデータの機密性を保つが、リクエストのタイミング、ネットワークアドレス、ペイロードのサイズなど、一般的なクラウドのメタデータはサーバーから見える。また、利用者は鍵と暗号化前の平文を扱うクライアントソフトウェアを信頼する必要がある。[5]

## Belfort Labsが報告したBel-0の性能、精度、コスト試算の条件

Belfort Labsが**NVIDIA B200 GPU 8基**を用い、**128ビットの安全性レベル**でサーバー側の処理時間を測定したところ、Bel-0は最初の暗号化トークンを**4.8秒**で生成し（プリフィル）、その後は**毎秒1.7トークン**の速度で出力を生成した。これは1トークンあたり約590ミリ秒、100トークンの応答で約1分に相当する。[4] これらはB200を8基用いた構成での測定値であり、単位は単語数ではなくトークン数である。[4]

Belfort Labsによると、Bel-0の暗号化推論は平文で実行したLlama 3.1 8Bの推論とほぼ一致し、テストで選択された次のトークンが異なった割合は0.028%だった（ロジットの差は最大0.015）。[4] コスト比較（図9）では、プレビューのような1件ずつのリクエスト処理を前提にせず、複数の利用者が1基のB200 GPUを共有する構成を想定し、**1ドルあたり最大2,800トークン**と試算した。この構成は2027年の本番リリースに向けて計画されている。[4][5]

## Bel-0公開プレビューの制限とセキュリティ上の保護範囲

Belfort Labsの制限事項に関する文書と、2026年11月30日付のWIREDの報道は、Bel-0の公開プレビューにおける4つの厳格な制約を指摘している。[5][8] - **同時処理数とトークン数の上限**：プレビューは一度に1件のリクエストを処理する。暗号化されたKVキャッシュが使用するGPUメモリが増えるため、プロンプトは最大**128トークン**、入出力を合わせたコンテキストは最大**513トークン**に制限される。会話履歴は保持しない。[5] - **共有秘密鍵**：利用者ごとに約45 GBの評価鍵を保存する必要をなくすため、公開プレビューの全利用者が単一の秘密鍵を共有する。その鍵の生成に使うシードは付録で公開されている。プレビューの暗号文を入手した人は誰でも復号できるため、利用は機密性のないテストデータに限られる。[5] - **データの機密性と計算の検証**：Bel-0はデータの機密性を保つ。サーバーはプロンプトや出力を読み取れないが、プレビューには、サーバーが指定された計算を正しく実行したことを暗号学的に証明する機能はない。[5]

## Bel-0の記事の対象範囲と未確認事項

本記事に記載した技術的な測定値とプレビューの制限は、Belfort Labsが2026年11月30日に公開したブログ記事と研究報告書、NISTのFHEプロジェクトページ、MetaのLlama 3.1 8B Instructのモデルカード、および2026年12月1日に確認したWIREDの報道に基づく。[1][2][3][4][5][6][7][8] 利用者ごとに鍵を割り当てる複数利用者向けの運用、独立した第三者による性能の再現、商用価格と提供開始日、長いコンテキストでの複数ターンの会話への対応、およびエンドツーエンドで暗号化された初の大規模言語モデル（LLM）であるというBelfort Labsの主張については、独立した確認が得られていない。[4][5]

## よくある質問

### Bel-0とは何か。どのベースモデルを実行するのか。

Bel-0はBelfort Labsが2026年11月30日に公開した研究プレビューである。128ビットの安全性を持つ完全準同型暗号（FHE）を用いて、暗号化されたプロンプトに対しMetaのLlama 3.1 8B Instructを直接実行する。 [1][2][4]

### Bel-0の公開プレビューに機微な個人データや企業の機密データを入力できるか。

入力すべきではない。Belfort Labsは、公開プレビューの全利用者が単一の秘密鍵を共有し、その生成シードも公開されていると明記している。暗号文を入手した人は誰でも復号できるため、プレビューはテストデータ専用である。 [2][5]

### Belfort Labsが公表したベンチマークで、Bel-0の処理速度はどの程度か。

Belfort Labsの測定では、NVIDIA B200 GPU 8基を用いた128ビットの安全性レベルで、最初のトークンまで4.8秒、その後の生成速度は毎秒1.7トークン（100トークンで約1分）だった。平文で実行したLlama 3.1 8Bと次のトークンの選択が異なった割合は0.028%だった。 [4]

### Bel-0は、サーバーがモデルを指定どおりに実行したことを証明できるか。

証明できない。Belfort Labsは機密性と検証可能性を区別している。サーバーはプロンプトや出力を読み取れないが、現行のプレビューは、サーバーが要求されたとおりに計算を実行したことを示す暗号学的な証明を提供しない。 [5]

## 引用できる文

- 2026年11月30日、Belfort Labsは、128ビットの安全性を持つ完全準同型暗号（FHE）を用いて、暗号化された入力に対しMetaのLlama 3.1 8B Instructを実行する研究プレビュー、Bel-0を公開した。 [1][2][4]
- Belfort LabsがNVIDIA B200 GPU 8基で測定したところ、Bel-0は最初のトークンまで4.8秒、その後の生成速度は毎秒1.7トークンだった。 [4]
- Bel-0の公開プレビューは、一度に1件のリクエストを処理する。上限はプロンプトが128トークン、コンテキスト全体が513トークンで、会話履歴は保持しない。 [5]
- Bel-0の公開プレビューでは、全利用者が単一の秘密鍵を共有することで、利用者1人あたり約45 GBの評価鍵の保存を省いている。利用はテストデータに限られ、計算の正しさを証明する機能はない。 [5]

## 年表

- 2024-07-23: MetaがLlama 3.1 8B Instructを公開。後にBel-0のベースモデルに採用される。 [7]
- 2026-11-30: Belfort Labsが、完全準同型暗号（FHE）を用いる大規模言語モデルの研究プレビューとしてBel-0を一般公開し、性能測定結果と制限事項を発表する。 [1][4][5][8]

## 出典

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. 公開 2026-11-30. https://belfortlabs.com/blog/bel-0 (閲覧 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. 公開 2026-11-30. https://bel.belfortlabs.com/about/introduction (閲覧 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. 公開 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (閲覧 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. 公開 2026-11-30. https://bel.belfortlabs.com/about/results (閲覧 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. 公開 2026-11-30. https://bel.belfortlabs.com/about/limitations (閲覧 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (閲覧 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). 公開 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (閲覧 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. 公開 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (閲覧 2026-12-01; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Bel-0." 版 8b5060b9, 2026-12-01. https://mimirwiki.com/ja/wiki/bel-0

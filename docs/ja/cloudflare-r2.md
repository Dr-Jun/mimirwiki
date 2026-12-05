---
title: "Cloudflare R2"
subtitle: "インターネットへのデータ転送料が無料の、CloudflareのマネージドS3互換オブジェクトストレージサービス"
canonical_url: https://mimirwiki.com/ja/wiki/cloudflare-r2
language: ja
page_class: entity
revision_sha256: c5b1dd06703a3765fde087da6956c98a479acc51c6cfdc4b1ee6998b46eec5de
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/ja/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/ja/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/ja/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare R2は、Cloudflareが2021年9月28日に発表し、2022年9月21日に一般提供を開始したマネージドオブジェクトストレージサービスである。バケット内のオブジェクトには、Amazon S3互換APIまたはCloudflare Workersのネイティブバインディングからアクセスできる。インターネットへのデータ転送は無料で、保存容量とクラスA・Bの操作に課金される。低頻度アクセスではデータ取り出し料金もかかる。R2に対する直接のオブジェクト操作には、世界全体で強い整合性が保証される。

Cloudflare R2は、非構造化データをバケットに保存するマネージド型の分散オブジェクトストレージサービスである。Amazon S3互換APIとCloudflare Workersのバインディングを提供し、インターネットへのデータ転送料はかからない。

**別名:** R2, Cloudflare R2 Storage

## 主要な事実

- **提供元:** Cloudflare [1]
- **発表日／一般提供開始日:** 2021年9月28日／2022年9月21日 [2]
- **インターネットへのデータ転送料:** 無料（0米ドル） [4]
- **標準ストレージの料金:** 1 GB・月あたり0.015米ドル [4]
- **低頻度アクセスの料金:** 1 GB・月あたり0.01米ドル＋取り出し1 GBあたり0.01米ドル [4]
- **整合性モデル:** 直接操作は世界全体で強い整合性を持つ [7]

## ファクトシート

- **カテゴリ:** クラウドオブジェクトストレージ [3]
- **開発元:** Cloudflare, Inc. [1]
- **インターフェース:** S3互換API、WorkersのR2バインディング [5]
- **クラスA操作（標準）:** 100万リクエストあたり4.50米ドル（状態を変更する操作） [4]
- **クラスB操作（標準）:** 100万リクエストあたり0.36米ドル（読み取り操作） [4]
- **ストレージクラス:** 標準（Standard）、低頻度アクセス（Infrequent Access） [9]

## 概要と提供開始までの経緯

Cloudflareは2021年9月28日、高額な外向きデータ転送料（エグレス料金）がかかるクラウドオブジェクトストレージの代替としてR2 Object Storageを発表し、2022年9月21日に一般提供を開始した。[1][2]

R2は非構造化データをバケットとオブジェクトに整理し、Cloudflareのグローバルネットワークと直接統合されている。アプリケーションは、アセット、バックアップ、データセット、アプリケーションファイルを、インターネットへの転送量に応じた料金を負担せずに配信できる。[3][4]

## 料金体系とストレージクラス

すべてのストレージクラスでインターネットへのデータ転送は無料である。Cloudflare R2では、月ごとの保存容量と、クラスA操作（アップロードなどの状態変更操作や一覧取得）、クラスB操作（読み取り操作）の2種類のリクエストに課金される。[4]

Cloudflareの料金ドキュメント（2026年10月30日更新）によると、**標準ストレージ**の料金は、保存容量が1 GB・月あたり0.015米ドル、クラスA操作が100万回あたり4.50米ドル、クラスB操作が100万回あたり0.36米ドルで、取り出し料金はかからない。**低頻度アクセスストレージ**では、保存容量の料金は1 GB・月あたり0.01米ドルに下がる一方、クラスA操作は100万回あたり9.00米ドル、クラスB操作は100万回あたり0.90米ドルで、データ取り出しの処理料金として1 GBあたり0.01米ドルがかかる。[4][9] 1アカウントあたり最初の10万バケットは追加料金なしで利用でき、それを超える分には1バケット・月あたり0.10米ドルがかかる。[4]

## S3 APIとの互換性とWorkersバインディング

開発者は、既存のS3 SDKやツールを使ってAmazon S3互換のHTTP API経由でR2にアクセスできる。Cloudflare Workers内からネイティブのR2バケットバインディングを使って直接アクセスすることもできる。[3][5][6]

CloudflareのS3互換性一覧によると、対応状況はS3の操作やヘッダーごとに異なる。AWS S3からアプリケーションを移行する際は、必要な機能の対応状況を個別に確認する必要がある。[5] Workersのバインディングを使うと、get、put、delete、head、listなどの低遅延のメソッドをサーバーレスのコードから直接呼び出せる。[6]

## 強い整合性と公開バケットのキャッシュ

R2のバケットとオブジェクトに対する直接操作には、世界全体で強い整合性が保証される。書き込み、更新、削除のいずれかが成功すると、その後の直接読み取りには世界中で直ちに最新の状態が反映される。結果整合性のモデルでは、一時的に古い状態が読み取られることがある。[7]

ただし、カスタムドメインでバケットを公開し、R2の手前でCloudflareのキャッシュを有効にしている場合、キャッシュの有効期限が切れるか、パージされるまで、エッジキャッシュが以前のレスポンスを返し続けることがある。[7][8] 実際の請求総額と移行費用は、ワークロードで利用するストレージクラス、リクエストの内訳、外部プロバイダーのエグレス料金によって異なる。[4][9]

## よくある質問

### データの外向き転送が無料なら、Cloudflare R2では何に課金されますか？

保存容量（標準は1 GB・月あたり0.015米ドル、低頻度アクセスは1 GB・月あたり0.01米ドル）、状態を変更するクラスAリクエスト、読み取りを行うクラスBリクエストに課金される。低頻度アクセスでは、データの取り出しにも1 GBあたり0.01米ドルがかかる。 [4][9]

### Cloudflare R2はAmazon S3 APIのすべての機能と完全に互換性がありますか？

完全互換ではない。R2は一般的なバケット操作やオブジェクト操作に対応するS3互換APIを提供しており、操作やヘッダーごとの差異はCloudflareの互換性一覧に記載されている。 [5]

### 公開バケットを使う場合、R2の整合性はどうなりますか？

R2への直接の読み取りと書き込みには、世界全体で強い整合性が保証される。キャッシュを有効にしたカスタムドメイン経由でバケットを公開する場合は、有効期限が切れるか、パージされるまで、キャッシュ済みのレスポンスが返されることがある。 [7][8]

### Cloudflare WorkersからR2に接続するにはどうすればよいですか？

Workersでは、ネイティブのR2バインディングを通じて、get、put、delete、head、listなどのメソッドでバケットに直接アクセスできる。S3のHTTPリクエスト署名は不要である。 [6]

## 引用できる文

- Cloudflareは2021年9月28日にR2を発表し、2022年9月21日に一般提供を開始した。 [1][2]
- Cloudflare R2ではインターネットへのデータ転送は無料で、保存容量（標準は1 GB・月あたり0.015米ドル、低頻度アクセスは1 GB・月あたり0.01米ドル）とクラスA・Bの操作に課金される。低頻度アクセスでは取り出し1 GBあたり0.01米ドルもかかる。 [4][9]
- R2はAmazon S3互換APIと、Cloudflare Workersのネイティブバケットバインディングを提供する。S3との互換性は操作やヘッダーによって異なる。 [5][6]
- R2に対する直接のオブジェクト操作には、世界全体で強い整合性が保証される。公開バケットの手前でCDNキャッシュを有効にすると、有効期限が切れるか、パージされるまで、キャッシュ済みのレスポンスが返されることがある。 [7][8]

## 年表

- 2021-09-28: Cloudflareが外向きデータ転送料のかからないR2 Object Storageを発表。 [1]
- 2022-09-21: Cloudflare R2の一般提供が始まる。 [2]
- 2026-04-21: Cloudflareが標準と低頻度アクセスを扱うストレージクラスのドキュメントを更新。 [9]
- 2026-10-30: CloudflareがR2の料金ドキュメントを更新。標準は1 GB・月あたり0.015米ドル、低頻度アクセスは1 GB・月あたり0.01米ドルで、外向きデータ転送は無料。 [4]

## 出典

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. 公開 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (閲覧 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. 公開 2022-09-21. https://blog.cloudflare.com/r2-ga/ (閲覧 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. 公開 2026-10-01. https://developers.cloudflare.com/r2/ (閲覧 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. 公開 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (閲覧 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. 公開 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (閲覧 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. 公開 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (閲覧 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. 公開 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (閲覧 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. 公開 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (閲覧 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. 公開 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (閲覧 2026-12-04; tier 3: official site)

## このページを引用する

Mimirwiki. "Cloudflare R2." 版 c5b1dd06, 2026-12-04. https://mimirwiki.com/ja/wiki/cloudflare-r2

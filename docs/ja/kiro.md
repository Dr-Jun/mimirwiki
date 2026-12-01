---
title: "Kiro"
subtitle: "IDE、VS Code、CLI、Web、モバイル、Shared Kiro Crewを網羅するAmazon Web Servicesのエージェント型AIソフトウェア開発スイート"
canonical_url: https://mimirwiki.com/ja/wiki/kiro
language: ja
page_class: entity
revision_sha256: 6eab96f9469886f4ed37f0b1c7f0cfa086cc3f4288a1b2a7a7848332d3b41532
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/kiro.md
  txt: https://mimirwiki.com/ja/wiki/kiro.txt
  json: https://mimirwiki.com/ja/wiki/kiro.json
  jsonld: https://mimirwiki.com/ja/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiroは、IDE、VS Code、CLI、Web、モバイル、Kiro CrewにわたるAWSのエージェント型AIソフトウェア開発スイートである。2026年11月30日および12月1日に、AWSは共有メモリとユーザーごとの帰属記録を備えたチーム向けワークスペースであるShared Kiro Crew、クロスデバイスメモリ同期、Kiro Governance Language（KGL）ポリシーとOpenTelemetryメトリクスを備えた一般提供のエンタープライズ管理機能を発表した。

Kiroは、Amazon Web Services（AWS）が開発したエージェント型AIソフトウェア開発スイートであり、スタンドアロンのKiro IDE、Visual Studio Codeのネイティブ拡張機能、コマンドラインインターフェース（CLI）、Kiro Web、iOSおよびAndroidアプリ、そしてKiro Crewと呼ばれる永続的エージェントワークスペースにまたがって動作する。このプラットフォームは、仕様駆動開発（spec-driven development）、ステアリングファイル、Model Context Protocol（MCP）連携、ワークフロー、クロスデバイスメモリを組み合わせることで、AIエージェントがセッションをまたいでコードの計画、実装、テストを行えるようにする。2026年11月30日および12月1日のAWS re:Inventにおいて、AWSはチームコラボレーション向けのShared Kiro Crew（バージョン0.14.0）、クライアント間でのアカウント全体メモリ同期、Kiro Governance Language（KGL）とOpenTelemetryオブザーバビリティを備えたKiroエンタープライズ管理の一般提供を発表した。

**別名:** AWS Kiro, Kiro IDE, Kiro Crew

## 主要な事実

- **開発元:** Amazon Web Services（AWS） [1]
- **対応クライアント:** Kiro IDE、VS Code拡張機能、CLI、Web、iOS、Android、Kiro Crew (時点 2026-12-01) [1]
- **Shared Kiro Crew:** バージョン0.14.0を2026年11月30日〜12月1日に公開（Crew APIキー対応） (時点 2026-12-01) [2]
- **エンタープライズガバナンス:** 2026年12月1日に一般提供開始（KGL Policy-as-CodeとOpenTelemetryメトリクス） (時点 2026-12-01) [3]
- **VS Code拡張機能:** 2026年11月20日にmacOS、Windows、Linux向けに一般提供開始 [6]

## ファクトシート

- **開発元:** Amazon Web Services（AWS） [1]
- **カテゴリ:** エージェント型AIソフトウェア開発環境 [1]
- **主要コンポーネント:** Kiro IDE、Kiro for VS Code、Kiro CLI、Kiro Web、モバイル、Kiro Crew [1]
- **ワークスペース形式:** 共通の.kiroフォルダ（仕様、ステアリングファイル、スキル、フック、MCP） [6]
- **ポリシー言語:** Kiro Governance Language（KGL） [3]
- **オブザーバビリティ:** OpenTelemetryメトリクスおよびリアルタイムイベント（VPC対応） [3]

## Kiro製品スイートとVS Code拡張機能

**Kiro**は、迅速な対話型変更（vibeセッション）と、機能要件を要件定義書、設計ドキュメント、追跡可能なタスクリストへと変換する構造化された仕様駆動開発の両方をサポートするように設計された、Amazon Web ServicesのAI開発プラットフォームである。[1][6] 2026年を通じて、AWSはKiroをKiro IDE、Kiro CLI、Kiro Web、iOSおよびAndroid向けKiro、Kiro Crewへと拡大するとともに、コードレビューやイシューのトリアージといった継続的タスクのために独自のスレッド、メモリ、ワークスペースを保持する永続的なKiroボットも提供した。[1]

2026年11月20日、AWSはmacOS、Windows、Linux向けの**Kiro for VS Code**を、請求体系を変更することなくすべてのKiroプランを対象にVS Code MarketplaceおよびOpen VSXで一般提供開始した。[6] Kiro for VS CodeはKiro IDEと同じ`.kiro`プロジェクトフォルダを読み込むため、チームは仕様、ステアリングファイル、スキル、フック、パワー、MCPサーバー設定をエディタ間で共有できる。[6]

## チーム向けKiro Crewと共有ワークスペース

2026年11月30日および12月1日、AWSは**Shared Kiro Crew**（Kiro Crewバージョン0.14.0）を発表し、Kiro Crewを単一開発者向けの永続環境からエンジニアリングチーム全体向けの共有ワークスペースへと拡張した。[1][2][5] 共有クルーでは、チームメンバーがメモリ、スキル、スケジュール、Webhook、接続ツール、ツール権限、推論予算を共有する一方、個々の開発者は個人作業用に独立したプライベートセッションを維持する。[2]

各共有クルーは、AWSコンソールで作成したCrew APIキーを用いて独自のIDのもとで顧客が選択したハードウェア上で動作するため、利用料金は個人ユーザーではなくクルーのシートに対して請求される。[5] 共有クルー内のすべてのタスク割り当て、修正、承認は実行した本人に帰属して記録され、AWSコンソールではクルーの稼働状態、最終ハートビート、接続ユーザー数が表示される。[2][5]

## Kiroのアカウント全体メモリ同期

2026年10月のKiro IDEおよびCLIにおけるローカルメモリ導入に続き、AWSは2026年11月30日および12月1日にアカウント全体の**Kiro**メモリ同期を開始した。[4][5] ステアリングファイルが開発者によって記述された明示的なルールを保存するのに対し、Kiroメモリは作業中に学習された規約、リポジトリコマンド、修正内容を記録する。[4][6]

アカウント同期を有効にすると（CLI 3.8.0のローカルV3セッションおよびKiro IDEを含む）、メモリは開発者の作業に合わせて複数のマシン、Kiro Web、iOSおよびAndroid向けKiro、Kiro Crewへと引き継がれ、Kiro Webから検索、フィルタリング、インポート、エクスポート、削除を行うことができる。[4][5] AWS IAM Identity Centerまたは外部IDプロバイダー経由で管理されるプロファイルでは、まず管理者がアカウントメモリ同期を有効にする必要がある。[5]

## Kiroエンタープライズ管理、KGL、オブザーバビリティ

2026年12月1日、AWSは**Kiroエンタープライズ管理**の一般提供を開始した。新規のKiro顧客にはデフォルトで有効化され、既存の顧客はKiroコンソールからオプトインで利用できる。[3] このリリースは3つのガバナンス領域に焦点を当てている。プロファイル、グループ、ユーザーにわたるきめ細かな制御、**Kiro Governance Language（KGL）**とAPIによるPolicy as Code、そしてVPC対応の**OpenTelemetry**メトリクスおよびリアルタイムイベントによる準リアルタイムの可視性である。[3]

管理者は、特定のAIモデル、承認済みMCPレジストリおよびツール、Web検索と取得、シェルコマンド、ファイルの読み取りと書き込み、ステアリングファイルの配布、サブエージェント、メモリ、クラウドセッション、サンドボックスルール、APIキーの作成、デバイスコードサインイン、プロンプトのログ記録、コスト管理について、許可、拒否、または開発者の確認要求を設定できる。[3]

## Kiroの記載範囲と未確認事項

この**Kiro**記事における機能、バージョン番号、リリース日は、2026年12月1日に確認されたAWS News BlogおよびKiro公式ブログ記事と変更履歴に基づいている。[1][2][3][4][5][6] 組織における実際の導入率、独立した生産性ベンチマーク、およびShared Kiro Crewの階層別エンタープライズシート料金は、2026年12月1日時点で未確認である。[2][5]

## よくある質問

### Shared Kiro Crewはチームの知識、権限、使用量をどのように管理しますか？

Shared Kiro Crewでは、チームメンバーが個人のエージェントセッションを分離したまま、1つのワークスペース内でメモリ、スキル、スケジュール、Webhook、接続ツール、推論予算を共有します。各クルーはAWSコンソールで設定された独自のCrew APIキーとシート課金単位で接続し、すべてのリクエスト、修正、承認は実行したチームメンバー個人に紐づけて記録されます。 [2][5]

### Kiroエンタープライズ管理はどのように組織ポリシーを適用しますか？

2026年12月1日に一般提供が開始されたKiroエンタープライズ管理により、管理者はKiro Governance Language（KGL）とAPIを使用して組織、グループ、ユーザー単位のポリシーを定義できます。ポリシーはモデル、MCPサーバー、シェルコマンド、ファイルアクセス、メモリ、コスト管理に対して許可、拒否、または確認要求を設定でき、OpenTelemetryメトリクスとリアルタイムイベントが組み合わされます。 [3]

### KiroのステアリングファイルとKiroメモリの違いは何ですか？

ステアリングファイルは開発者が作成して保守する明示的なルールを保存するのに対し、メモリはセッション中に発見された設定、リポジトリコマンド、修正内容を自動的に記録します。2026年11月30日および12月1日以降、メモリはKiro IDE、CLI、Web、モバイルアプリ、Kiro Crewの間で同期できるようになりました。 [4][5]

### 同じプロジェクトでKiro IDEとVisual Studio Codeを併用できますか？

はい。2026年11月20日にmacOS、Windows、Linux向けに一般提供されたKiro for VS CodeはKiro IDEと同じ.kiroフォルダを読み込むため、仕様、ステアリングファイル、スキル、フック、パワー、MCPサーバー設定を変更なしで双方向に共有できます。 [6]

## 引用できる文

- AWSは2026年11月20日にmacOS、Windows、Linux向けのKiro for VS Codeを一般提供開始し、Kiro IDEと同じ.kiroプロジェクトフォルダを共有するようにした。 [6]
- Shared Kiro Crew（バージョン0.14.0）により、エンジニアリングチームは1つの永続的エージェントワークスペース、メモリ、スキル、接続ツール、推論予算を共有しつつ、各アクションをその作成者に帰属させることができる。 [2][5]
- Shared Kiro CrewはAWSコンソールで設定されたCrew APIキーを介して接続し、個人の開発者シートとは別に独自の課金対象シートを保持する。 [5]
- アカウント全体のKiroメモリ同期はKiro IDE、Kiro CLI（3.8.0）、Kiro Web、iOSおよびAndroid向けKiro、Kiro Crewを接続し、IAM Identity Centerまたは外部IDプロバイダーでは管理者によるオプトインが必要となる。 [4][5]
- Kiroエンタープライズ管理は2026年12月1日に一般提供に達し、Kiro Governance Language（KGL）によるPolicy-as-Code、プロファイル・グループ・ユーザー単位のきめ細かな制御、OpenTelemetryオブザーバビリティを提供する。 [3]
- 2026年12月1日時点で、Kiroエンタープライズ管理は新規のKiro顧客にはデフォルトで有効化され、既存の顧客はコンソールからオプトインで利用できる。 [3]

## 年表

- 2026-10-01: AWSがKiro IDEおよびKiro CLIにローカルメモリ機能を導入した。 [4]
- 2026-11-20: AWSがVS Code MarketplaceおよびOpen VSX経由でmacOS、Windows、Linux向けのKiro for VS Codeを一般提供開始した。 [6]
- 2026-11-30: AWS re:Inventにおいて、AWSがShared Kiro Crew（0.14.0）、Kiro CLI 3.8.0メモリ同期、Kiro Webメモリ管理を発表した。 [1][5]
- 2026-12-01: KiroがShared Kiro Crew、クロスデバイスメモリ同期、およびKGLとOpenTelemetryを備えた一般提供のKiroエンタープライズ管理に関する詳細な発表を公開した。 [2][3][4]

## 出典

1. AWS builds new paths from idea to app for developers. AWS News Blog. 公開 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (閲覧 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). 公開 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (閲覧 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). 公開 2026-12-01. https://kiro.dev/blog/enterprise-management/ (閲覧 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). 公開 2026-12-01. https://kiro.dev/blog/memory/ (閲覧 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). 公開 2026-11-30. https://kiro.dev/changelog/ (閲覧 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). 公開 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (閲覧 2026-12-01; tier 3: official site)

## このページを引用する

Mimirwiki. "Kiro." 版 6eab96f9, 2026-12-01. https://mimirwiki.com/ja/wiki/kiro

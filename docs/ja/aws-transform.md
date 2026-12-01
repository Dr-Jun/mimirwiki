---
title: "AWS Transform"
subtitle: "Amazon Web Services によるエージェント型クラウド移行および継続的ソフトウェアモダナイゼーションサービス"
canonical_url: https://mimirwiki.com/ja/wiki/aws-transform
language: ja
page_class: entity
revision_sha256: 0dc84fb595d0286afc94c8d967db5fc4dc17a65c908e4a09e95d0834bd8946b1
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/aws-transform.md
  txt: https://mimirwiki.com/ja/wiki/aws-transform.txt
  json: https://mimirwiki.com/ja/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/ja/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform は、レガシーワークロードのクラウド移行、メインフレームおよび Windows のモダナイゼーション、GitHub・GitLab・Bitbucket リポジトリ全体の継続的な技術的負債修復を行う AWS サービスです。継続的モダナイゼーションは2026年8月3日に一般提供され、2026年11月の re:Invent アップデートではアプリケーション中心の移行、AWS Health ライフサイクルイベント連携、メインフレームビルドエージェントのプレビュー、2026年11月30日の Amazon EBS Adaptive Volumes (gp3a および io2a) サポートが追加されました。

AWS Transform は、Amazon Web Services (AWS) が提供するエージェント型のクラウド移行およびソフトウェアモダナイゼーションサービスです。企業がデータセンターからレガシーワークロードを移行し、メインフレームや Windows アプリケーションをモダナイズし、コードリポジトリ全体の技術的負債を継続的に分析して修復するのを支援します。2026年6月15日、AWS は AWS Transform の継続的モダナイゼーションのプレビューを発表し、2026年8月3日に GitHub、GitLab、Bitbucket リポジトリ連携を備えて対応 AWS リージョンで一般提供 (GA) を開始しました。2026年11月の AWS re:Invent 前後には、ライフサイクル全体にわたるアプリケーション中心の移行、OAuth オンボーディングと AWS Health ライフサイクルイベント連携、Model Context Protocol (MCP) コーディングエージェントに対応するメインフレームモダナイゼーションビルドエージェント (プレビュー)、移行テストおよびカットオーバーインスタンス向けの Amazon EBS Adaptive Volumes サポートを追加して AWS Transform を拡張しました。

**別名:** Amazon Web Services Transform, AWS Transform 継続的モダナイゼーション

## 主要な事実

- **提供元:** Amazon Web Services (AWS) [5]
- **継続的モダナイゼーション:** 2026年6月15日 プレビュー、2026年8月3日 一般提供 [5]
- **対応コードホスト:** GitHub、GitLab、Bitbucket (OAuth オンボーディング対応) (時点 2026-12-01) [1]
- **2026年11月29日 更新:** メインフレームモダナイゼーションビルドエージェント (プレビュー、MCP 対応) (時点 2026-12-01) [2]
- **2026年11月30日 更新:** テストおよびカットオーバー向け Amazon EBS Adaptive Volumes (gp3a、io2a) (時点 2026-12-01) [2]

## ファクトシート

- **開発元:** Amazon Web Services (AWS) [5]
- **サービス分類:** クラウド移行および継続的コードモダナイゼーション [6]
- **主な対象ワークロード:** データセンター移行、メインフレーム、Windows、エンタープライズコードベース [6]
- **リポジトリ連携:** GitHub Organization、GitLab グループ、Bitbucket ワークスペース [5]
- **インターフェース:** Web アプリケーション、CLI、Kiro Power、MCP 対応コーディングエージェント [2]
- **セキュリティ連携:** AWS Security Agent および AWS Health 計画ライフサイクルイベント (PLE) [1]

## AWS Transform の継続的モダナイゼーション機能

**AWS Transform** は 2026年6月15日に継続的モダナイゼーションのプレビューを導入し、2026年8月3日に AWS Transform がサポートされているすべての AWS リージョンで一般提供を開始しました。[5][6] この機能は GitHub Organization、GitLab グループ、Bitbucket ワークスペースに接続し、オンデマンドまたはスケジュール実行でエンタープライズリポジトリ全体の技術的負債、セキュリティ問題 (AWS Security Agent と連携)、エージェント対応準備状況、モダナイゼーション準備状況、およびカスタム基準を分析します。[5][6]

修復が可能な場合、**AWS Transform** は顧客の AWS アカウント内で分析とコード変更を実行し、人間によるレビューのために検証済みアップデートを含むプルリクエストまたはマージリクエストを作成します。[5] 2026年11月19日の AWS re:Invent に先立つ発表では、OAuth 接続と自動実行ロール作成によるオンボーディングの簡素化、リポジトリあたり1つのプルリクエストへの修復統合、カスタム変換定義 (スキル) の追加、および AWS Lambda ランタイムのサポート終了通知などの **AWS Health** 計画ライフサイクルイベント (PLE) と影響を受けるコードの直接連携が導入されました。[1]

## AWS Transform のアプリケーション中心移行とメインフレームビルドエージェント

2026年11月19日、AWS は **AWS Transform** を拡張し、ライフサイクル全体にわたるアプリケーション中心の移行機能を追加しました。これにより、チームは個々のサーバーを個別に管理するのではなく、アプリケーションの境界と依存関係を検出し、ビジネスアプリケーション単位で計画、移行、検証、追跡できるようになりました。[4]

2026年11月29日には、**AWS Transform for mainframe** が対応リージョンで追加料金なしのプレビューとしてモダナイゼーションビルドエージェントを導入しました。[2] 承認された要件とアーキテクトがレビューしたアーキテクチャを基に、このエージェントは単一のビジネス機能または完全にモダナイズされたアプリケーションの構築を自動化し、生成されたコードと要件カバレッジレポートを Amazon S3 に出力します。また、AWS Transform Web アプリ、Kiro、Claude Code、OpenAI Codex、Cursor、または Model Context Protocol (MCP) に対応する任意のコーディングエージェントから起動できます。[2]

## AWS Transform の Amazon EBS Adaptive Volumes サポート

2026年11月30日の **AWS Transform** 公式変更履歴によると、AWS Transform for migrations に移行テストおよびカットオーバーインスタンス向けの **Amazon EBS Adaptive Volumes** サポートが追加されました。[2][3] チームは起動テンプレート内で汎用 SSD Adaptive (`gp3a`) またはプロビジョンド IOPS SSD Adaptive (`io2a`) ボリュームタイプを直接選択でき、プロビジョニングされた容量ではなく実際に使用されたストレージ量に応じて課金されます。[2]

IT Pro による AWS re:Invent 2026 の業界報道でも、このリリースはカンファレンス期間中の AWS の広範なエンタープライズモダナイゼーション推進の一環として取り上げられました。[7]

## AWS Transform の適用範囲と未確認事項

この **AWS Transform** の記事における機能タイムラインと技術的詳細は、2026年12月1日時点で確認された AWS DevOps Blog の発表、AWS What's New のリリース情報、AWS Transform ユーザーガイドの変更履歴およびドキュメント履歴、ならびに IT Pro の報道に基づいています。[1][2][3][4][5][6][7] 顧客ごとの移行成果、独立したコスト削減ベンチマーク、およびメインフレームモダナイゼーションビルドエージェント (プレビュー) の一般提供時期は、2026年12月1日時点で未確認です。[2]

## よくある質問

### AWS Transform は移行と技術的負債管理をどこまで自動化できますか？

AWS Transform はリポジトリ全体の技術的負債、セキュリティ、準備状況の分析をオンデマンドまたはスケジュールで自動化し、顧客の AWS アカウント内で検証済みの修復プルリクエストを生成して人間のレビューに回します。また、サーバーをアプリケーション中心の移行ワークフローにまとめ、プレビュー版では要件カバレッジレポート付きのモダナイズされたメインフレームコードを構築します。 [1][2][4][5]

### AWS Transform の継続的モダナイゼーションはいつ一般提供されましたか？

AWS は 2026年6月15日に継続的モダナイゼーションのプレビューを発表し、2026年8月3日に AWS Transform がサポートされているすべての AWS リージョンで一般提供を開始しました。 [5][6]

### 2026年11月29日と11月30日に AWS Transform へ何が追加されましたか？

2026年11月29日には、AWS Transform for mainframe に Web アプリ、Kiro、MCP 対応コーディングエージェントと連携するモダナイゼーションビルドエージェントのプレビューが追加されました。2026年11月30日には、AWS Transform for migrations にテストおよびカットオーバーインスタンス向けの Amazon EBS Adaptive Volumes (gp3a および io2a) サポートが追加されました。 [2]

### どのソースコードプラットフォームと開発者ツールが AWS Transform と連携しますか？

AWS Transform の継続的モダナイゼーションは OAuth 経由で GitHub、GitLab、Bitbucket に接続します。開発者は AWS Transform Web アプリケーション、CLI、Kiro Power、および MCP 対応コーディングエージェントを通じても利用できます。 [1][2][5]

## 引用できる文

- AWS は 2026年6月15日に AWS Transform の継続的モダナイゼーションをプレビューとして導入し、2026年8月3日に一般提供を開始しました。 [5][6]
- AWS Transform の継続的モダナイゼーションは OAuth 経由で GitHub、GitLab、Bitbucket に接続し、顧客の AWS アカウント内で実行された検証済み修復を含むプルリクエストまたはマージリクエストを作成します。 [1][5]
- 2026年11月19日、AWS Transform は検出、計画、移行、検証、追跡にわたるアプリケーション中心の移行機能と、AWS Health 計画ライフサイクルイベント連携を追加しました。 [1][4]
- 2026年11月29日、AWS Transform for mainframe はコードとカバレッジレポートを Amazon S3 に出力するモダナイゼーションビルドエージェントのプレビューを追加料金なしで公開しました。 [2]
- AWS Transform のメインフレームビルドエージェントは、AWS Transform Web アプリ、Kiro、Claude Code、OpenAI Codex、Cursor、または MCP 対応コーディングエージェントから呼び出すことができます。 [2]
- 2026年11月30日、AWS Transform for migrations はテストおよびカットオーバーインスタンス向けの起動テンプレートで Amazon EBS Adaptive Volumes (gp3a および io2a) のサポートを追加しました。 [2]

## 年表

- 2026-06-15: AWS が自律的な技術的負債の検出と修復を目的とした AWS Transform の継続的モダナイゼーションのプレビューを発表。 [6]
- 2026-08-03: AWS Transform の継続的モダナイゼーションが対応 AWS リージョン全体で一般提供に到達。 [5]
- 2026-11-19: AWS が re:Invent 2026 向けアップデートとして、アプリケーション中心の移行、OAuth リポジトリオンボーディング、カスタムスキル、AWS Health ライフサイクルイベント連携を発表。 [1][4]
- 2026-11-29: AWS Transform for mainframe が MCP 対応コーディングエージェントをサポートするモダナイゼーションビルドエージェントのプレビューを公開。 [2]
- 2026-11-30: AWS Transform for migrations がテストおよびカットオーバーインスタンス向けに Amazon EBS Adaptive Volumes (gp3a および io2a) のサポートを追加。 [2]

## 出典

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. 公開 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (閲覧 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. 公開 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (閲覧 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. 公開 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (閲覧 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. 公開 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (閲覧 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. 公開 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (閲覧 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. 公開 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (閲覧 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. 公開 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (閲覧 2026-12-01; tier 2: academic or news)

## このページを引用する

Mimirwiki. "AWS Transform." 版 0dc84fb5, 2026-12-01. https://mimirwiki.com/ja/wiki/aws-transform

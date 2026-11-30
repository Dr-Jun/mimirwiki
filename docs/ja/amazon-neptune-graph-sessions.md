---
title: "Amazon Neptune Graph Sessions"
subtitle: "AIエージェントや断続的なワークロード向けに設計された、Amazon Neptune Analyticsのスケール・トゥ・ゼロ対応マネージドグラフコンピューティングモード"
canonical_url: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
language: ja
page_class: entity
revision_sha256: 11e90f7102163f9f55b7494c789e3ac75695ec87842561f435333359644cf4af
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessionsは、2026年11月27日に提供が始まった、Amazon Neptune Analyticsのスケール・トゥ・ゼロ対応グラフコンピューティングモードである。初期容量は4 s-NCUまたは8 s-NCUで、メモリはその2倍まで拡張できる。15分間アクセスがないと計算処理を自動停止し、グラフデータとベクトルインデックスを保持したまま20秒未満で再開する。

Amazon Neptune Graph Sessionsは、Amazon Web Services（AWS）が2026年11月27日に一般提供を開始した、Amazon Neptune Analyticsのマネージドコンピューティングモードである。比較的小規模なグラフを対象とし、メモリ容量を自動で調整する。15分間アクセスがなければコンピューティング容量を自動的にゼロにし、次のクエリを受信すると自動で再開する。プロビジョンドNeptune Analyticsグラフには最低16 m-NCUの容量と常時稼働する専用コンピューティングリソースが必要だが、グラフセッションは4 s-NCUまたは8 s-NCUから開始でき、停止中もグラフデータ、ベクトルインデックス、設定を保持する。AWSはこのモードを、AIエージェント、GraphRAGアシスタント、テナント単位または断続的な分析ワークロード向けに設計した。

**別名:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## 主要な事実

- **一般提供開始日:** 2026年11月27日（AWS） [1]
- **初期容量と拡張上限:** 4 s-NCU（最大8 s-NCU）または8 s-NCU（最大16 s-NCU） (時点 2026-11-30) [1]
- **自動停止と再開:** 15分間アクセスがないと停止。作成に約30秒、再開に20秒未満 (時点 2026-11-30) [2]
- **提供対象のAWSリージョン:** 10リージョン（米国東部・西部、アジアパシフィック、欧州） (時点 2026-11-30) [4]
- **リージョンごとのデフォルトクォータ:** 合計最大25セッション、同時稼働は最大10セッション（調整可能） (時点 2026-11-30) [4]

## ファクトシート

- **提供元:** Amazon Web Services（AWS） [1]
- **親サービス:** Amazon Neptune Analytics [2]
- **提供開始日:** 2026年11月27日 [6]
- **容量単位:** s-NCU（セッション用Neptune容量単位） [1]
- **自動停止までの無通信時間:** 15分 [3]
- **グラフスナップショット:** グラフセッションでは非対応 [4]
- **設定パラメータ:** computeConfiguration（非推奨となったprovisionedMemoryに代わるパラメータ） [6]

## Amazon Neptune Graph Sessionsのアーキテクチャとスケーリング

Amazon Neptune Graph Sessionsは、プロビジョンドNeptune Analyticsグラフと同じNeptune Analyticsエンジン、API、コンソール、AWS Identity and Access Management（IAM）の権限を使用する。コンピューティングリソースの割り当て方法と課金方法は異なる。[2][5] 開発者は必須パラメータの`computeConfiguration`で、プロビジョンドグラフとグラフセッションのいずれかを選択する。このパラメータは2026年11月27日に導入され、同日に`provisionedMemory`は非推奨となった。[5][6]

各グラフセッションの作業用メモリは、4 s-NCU（セッション用Neptune容量単位）または8 s-NCUから開始し、初期容量の2倍まで拡張できる。4 s-NCUで開始した場合は最大8 s-NCU、8 s-NCUで開始した場合は最大16 s-NCUとなる。[1] AWSによると、グラフセッションは約30秒で作成され、AIエージェントのワークロード、GraphRAGアシスタント、アクセスが断続的または予測困難な環境でテナントごとに分離したグラフを対象としている。[1][2]

## Amazon Neptune Graph Sessionsの自動停止、再開、課金

Amazon Neptune Graph Sessionsは、コンピューティングリソースの起動と停止を自動で管理するため、手動で起動や停止を呼び出す必要はない。[3] 稼働中のセッションはエンジンの性能をフルに使ってクエリを処理し、Amazon CloudWatchメトリクスを出力する。コンピューティング料金はメモリ使用量に基づいて秒単位で計算され、課金対象の容量は選択した初期容量を下回らない。これにストレージ料金が加わる。[3]

15分間アクセスがないと、セッションは自動停止し、コンピューティング容量がゼロになる。[1][3] 停止中もAWSはセッションのグラフデータ、ベクトルインデックス、設定を保持するため、再開時にデータを読み込み直す必要はない。停止中の課金は保持しているストレージに限られ、コンピューティング料金は発生しない。[3][5] 新しいクエリを受信すると、セッションは20秒未満で自動的に再開する。[2][5]

## Amazon Neptune Graph Sessionsとプロビジョンドグラフの比較

AWSの文書では、ワークロードが継続的かどうか、最小容量、対応機能の違いに基づき、Amazon Neptune Graph SessionsとプロビジョンドNeptune Analyticsグラフを区別している。[1][4][5]

| 項目 | Neptune Graph Sessions | プロビジョンドグラフ |
| --- | --- | --- |
| 最小容量 | 4 s-NCUまたは8 s-NCU | 最低16 m-NCU |
| コンピューティングリソースの動作 | 15分間アクセスがないと容量がゼロになり、20秒未満で再開 | 停止または削除されるまで専用リソースが稼働 |
| 適したワークロード | AIエージェント、GraphRAG、テナント単位の処理、断続的なクエリ | 24時間365日安定稼働するパイプライン、大容量メモリを要する処理、初回クエリの遅延要件が厳しい処理 |
| グラフスナップショット | 非対応 | 対応（デフォルトクォータはリージョンごとに50） |
| リージョンごとのデフォルトクォータ | 合計25セッション、同時稼働10セッション（調整可能） | プロビジョンドグラフ10個（調整可能） |

2026年11月30日時点で、Amazon Neptune Graph Sessionsは`us-east-1`、`us-east-2`、`us-west-2`、`ap-south-1`、`ap-southeast-1`、`ap-southeast-2`、`ap-northeast-1`、`eu-central-1`、`eu-west-1`、`eu-north-1`の10のAWSリージョンで利用できる。[4] スループットはvCPU数に応じて増え、4 vCPUでは毎秒約40リクエストに達する。アカウントの稼働中グラフセッション数がクォータ（デフォルトは10）に達すると、クエリを受信しても停止中のセッションは自動起動できない。[4]

## Amazon Neptune Graph Sessionsの記述範囲と未確認事項

本記事に記載したAmazon Neptune Graph Sessionsの仕様は、AWSの2026年11月27日の発表と、2026年11月30日に確認したNeptune Analyticsユーザーガイドに基づく。[1][2][3][4][5][6] 実際のワークロードでの請求総額、独立したクエリ遅延ベンチマーク、グラフの規模ごとの正確な再開時間については、AWSの文書以外では確認されていない。[1][2]

## よくある質問

### Amazon Neptune Graph SessionsとプロビジョンドNeptune Analyticsグラフの違いは何か。

Neptune Graph Sessionsは4 s-NCUまたは8 s-NCUから開始し、15分間アクセスがなければコンピューティングリソースを自動停止し、20秒未満で再開する。プロビジョンドグラフの最小容量は16 m-NCUで、専用のコンピューティングリソースが継続して稼働し、グラフスナップショットに対応する。 [1][4][5]

### Neptuneのグラフセッションのコンピューティング容量がゼロになると、グラフデータは失われるか。

15分間アクセスがなく自動停止した後も、AWSはグラフデータ、ベクトルインデックス、設定を保持する。再開時にデータを読み込み直す必要はなく、停止中はストレージ料金のみが発生する。 [3][5]

### Amazon Neptune Graph SessionsはどのAWSリージョンで利用できるか。

2026年11月30日時点で、Neptune Graph Sessionsはus-east-1、us-east-2、us-west-2、ap-south-1、ap-southeast-1、ap-southeast-2、ap-northeast-1、eu-central-1、eu-west-1、eu-north-1の10リージョンで利用できる。 [4]

### Amazon Neptune Graph Sessionsにはどのようなクォータが適用されるか。

リージョンごとのデフォルトクォータでは、合計25セッションまで作成でき、同時稼働は10セッションまでとなる。これらのクォータは調整可能である。同時稼働数が上限に達すると、クエリを受信しても停止中のセッションは自動起動できない。 [4]

## 引用できる文

- AWSは2026年11月27日にAmazon Neptune Graph Sessionsの一般提供を開始した。 [1][6]
- Neptune Graph Sessionsは4 s-NCU（最大8 s-NCU）または8 s-NCU（最大16 s-NCU）から開始する。プロビジョンドグラフの最小容量は16 m-NCUである。 [1]
- Neptuneのグラフセッションは約30秒で作成され、15分間アクセスがないと自動停止し、クエリを受信すると20秒未満で再開する。 [2][3]
- Neptune Graph Sessionsは停止中もグラフデータ、ベクトルインデックス、設定を保持する。コンピューティング料金は発生せず、ストレージ料金のみが発生する。 [3][5]
- 2026年11月30日時点で、Neptune Graph Sessionsは10のAWSリージョンで利用できる。グラフスナップショットには対応していない。リージョンごとのデフォルトクォータは合計25セッション、同時稼働10セッションで、いずれも調整可能である。 [4]

## 年表

- 2026-03-09: AWSはAmazon Neptune Analyticsの提供対象をさらに14のAWSリージョンに拡大した。 [6]
- 2026-10-30: AWSはNeptune Analyticsに、bfs.path、ライデン法によるコミュニティ検出、固有ベクトル中心性の各アルゴリズムを追加した。 [6]
- 2026-11-27: AWSはAmazon Neptune Graph Sessionsの一般提供を開始し、computeConfigurationパラメータを導入した。 [1][6]

## 出典

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). 公開 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (閲覧 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (閲覧 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (閲覧 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (閲覧 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (閲覧 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "Amazon Neptune Graph Sessions." 版 11e90f71, 2026-11-30. https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions

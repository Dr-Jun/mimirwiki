---
title: "Pydantic Pax"
subtitle: "Pydantic AI Harness SDK（ベータ版）上に構築された、プラグイン中心のターミナル型コーディングエージェント。Pydantic チームが2026年11月25日に公開"
canonical_url: https://mimirwiki.com/ja/wiki/pydantic-pax
language: ja
page_class: entity
revision_sha256: 5bc94d1bdbf9d15ed89ba4e783192f38baa9af373fdc1194fdb4e46958776bc2
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/ja/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/ja/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/ja/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax（pydantic-ai-pax）は、ベータ版の Pydantic AI Harness SDK 上に構築された公式のターミナル型コーディングエージェントで、Pydantic チームにより2026年11月25日に公開されました。モジュール化されたプラグイン中心の設計を採用し、既定の Coder 機能バンドルとサンドボックス化されたワークスペースツールを備えるほか、独自の Pydantic AI エージェント、MCP サーバー、Logfire トレーシング、切り替え可能なモデルプロバイダーに対応します。

Pydantic Pax（Python パッケージ名は pydantic-ai-pax）は、2026年11月25日に発表された、ベータ版の Pydantic AI Harness SDK（pydantic-ai-harness）上に Pydantic チームが開発した公式のターミナル型コーディングエージェントです。モジュール化されたプラグイン中心のターミナルユーザーインターフェース（TUI）を基盤とし、ローカルファイルの編集、検索、シェルコマンド、ワークスペース管理を担う既定の Coder 機能バンドルを読み込みます。一方で、サンドボックス、Model Context Protocol（MCP）連携、Logfire トレーシングは、オンオフを切り替え可能なプラグインとして扱います。開発者は --agent フラグで独自の Pydantic AI エージェントを指定することもでき、セッション中に Pydantic AI が対応する任意のモデルプロバイダーへ切り替えたり、ターミナルセッションを保存、再開、分岐したりできます。

**別名:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## 主要な事実

- **リリース日と SDK の状態:** 2026年11月25日発表。基盤となる Pydantic AI Harness SDK はベータ版として公開 (時点 2026-11-25) [1]
- **アーキテクチャと機能ライブラリ:** pydantic-ai-harness 上に構築された、プラグイン中心のターミナル UI（100 を超える組み合わせ可能な機能） (時点 2026-11-25) [3]
- **ワークスペースとプラグインの制御:** Coder バンドル（ファイル/grep/シェル）、ローカルまたはクラウドのサンドボックス（例: E2B、Modal）、MCP、Logfire を /plugins で切り替え (時点 2026-11-25) [2]
- **インストール要件:** Python 3.11 以上。uvx pydantic-ai-pax または uv tool install pydantic-ai-pax で導入 (時点 2026-11-28) [7]

## ファクトシート

- **開発元:** Pydantic チーム [1]
- **初回公開:** 2026年11月25日（ベータ版の Pydantic AI Harness SDK とともに） [1]
- **パッケージ:** pydantic-ai-pax（ターミナルエージェント）、pydantic-ai-harness（SDK） [5]
- **実行環境の要件:** Python 3.11 以上 [7]
- **拡張性のモデル:** モジュール式の /plugins システムと、独自の Pydantic AI エージェント用の --agent フラグ [2]
- **対応するサンドボックスとトレーシング:** ローカルおよびクラウドのサンドボックス（E2B、Modal）、MCP サーバー、Pydantic Logfire [3]

## Pax のワークスペース実行とプラグインシステムの仕組み

固定されたコーディングループをハードコードするのではなく、Pax は Pydantic AI Harness SDK（pydantic-ai-harness）の上にターミナルユーザーインターフェースを重ねた構成になっています。この SDK は、ファイルやシェルのツール、メモリ、サブエージェント、ガードレール、モデルのフォールバック、E2B や Modal などのローカルおよびクラウドのサンドボックスを含む、100 を超えるモジュール式の機能を提供します。[1][3][4] Pax 内部では、主要なサブシステムはすべてプラグインとして管理されており、ユーザーは /plugins メニューから動的にオンオフや入れ替えができます。[2][6][7]

| レイヤー | コンポーネント | 動作 |
| --- | --- | --- |
| 既定のコーディングワークスペース | Coder 機能バンドル | ローカルリポジトリ向けに、ファイル編集、grep/検索、シェル実行、コンテキスト管理を提供[4] |
| プラグインシステム（/plugins） | Coder、サンドボックス、MCP 連携、Logfire トレーシング | 実行時に有効化/無効化できるモジュール式プラグイン。Coder を無効にすると、Pax は単純なチャットクライアントになる[2][7] |
| カスタムエージェントの注入 | --agent フラグ（例: module:agent） | 同じターミナル UI 内で、既定のコーディングエージェントをユーザー独自の Pydantic AI エージェントに置き換える[1][2] |

## モデルの切り替えとセッション管理

Pax は Pydantic AI の上に直接構築されているため、フレームワークが対応する任意のモデルプロバイダーで動作し、会話の途中でモデルを切り替えたり、レート制限に達した際のフォールバック用アカウントを設定したりできます。[2] ターミナルセッションは自動的に保存されるため、開発者は以前の作業を再開したり、会話をバックグラウンドで分岐させたり、プロンプトを巻き戻したり、Claude Code や Codex などのツールから既存のセッションを読み込んだりできます。[2]

## uv によるインストールと macOS の名称に関する注意

Pax には Python 3.11 以上が必要で、uvx pydantic-ai-pax で恒久的なインストールなしに起動することも、uv tool install pydantic-ai-pax でグローバルにインストールすることもできます。[5][7] ドキュメントや開発者向けガイドでは、macOS には /bin/pax に無関係の組み込みアーカイブユーティリティがあると指摘されているため、macOS のユーザーは pydantic-ai-pax を直接実行するか、PATH の優先順位を確認することが推奨されています。[7]

## 2026年11月時点で未検証の安定性とベンチマーク精度

2026年11月28日時点では、基盤となる Pydantic AI Harness SDK がベータ版であるため、正式版以降の API との最終的な互換性や、Pax の実際のタスクに対する独立したベンチマーク精度は、まだ検証されていません。[1][6]

## よくある質問

### Pydantic Pax ではワークスペースとプラグインはどのように機能しますか？

Pax は Pydantic AI Harness SDK 上で動作し、既定の Coder ワークスペースツール（ファイル編集、grep、シェル）、サンドボックス（E2B や Modal など）、MCP サーバー、Logfire トレーシングを、/plugins メニューから切り替え可能なモジュール式プラグインとして扱います。 [2][3][4][7]

### 開発者は Pax 内で独自の Pydantic AI エージェントを実行できますか？

はい。--agent フラグ（例: --agent my_module:agent）を指定すると、既定の Coder プラグインの代わりに、独自の Pydantic AI エージェントを Pax のターミナルインターフェースに直接読み込めます。 [1][2]

### Pax と Pydantic AI Harness の関係は何ですか？

Pydantic AI Harness（pydantic-ai-harness）は、100 を超える構成要素を持つベータ版の機能およびエージェント基盤 SDK です。Pax（pydantic-ai-pax）は、その SDK の上に構築された公式のターミナル型コーディングエージェントです。 [1][3][5]

### Pydantic Pax はどのようにインストールまたは実行しますか？

Python 3.11 以上と uv があれば、uvx pydantic-ai-pax を直接実行するか、uv tool install pydantic-ai-pax でインストールできます（macOS では pydantic-ai-pax を使うと /bin/pax との競合を避けられます）。 [7]

## 引用できる文

- 2026年11月25日、Pydantic チームは、ベータ版の Pydantic AI Harness SDK（pydantic-ai-harness）上に構築されたターミナル型コーディングエージェント Pax（pydantic-ai-pax）を公開しました。 [1][5][6]
- Pydantic AI Harness は、Coder バンドル、メモリ、サブエージェント、ガードレール、ローカルおよびクラウドのサンドボックス（E2B、Modal）を含む、100 を超えるモジュール式の機能を提供します。 [3][4]
- Pax は、Coder、サンドボックス、MCP 連携、Logfire トレーシングを、/plugins を通じて実行時に切り替え可能なプラグインとして管理し、--agent により独自の Pydantic AI エージェントに対応します。 [1][2][7]
- 2026年11月28日時点で、Pax の正式版以降の SDK 互換性と、独立した実タスクでの正確性のベンチマークは、いずれも未検証のままです。 [1][6]

## 年表

- 2026-11-25: Pydantic チームが Pax（pydantic-ai-pax）を発表し、ベータ版の Pydantic AI Harness SDK を公開する。 [1][6]

## 出典

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. 公開 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (閲覧 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (閲覧 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (閲覧 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (閲覧 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (閲覧 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. 公開 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (閲覧 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. 公開 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (閲覧 2026-11-28; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Pydantic Pax." 版 5bc94d1b, 2026-11-28. https://mimirwiki.com/ja/wiki/pydantic-pax

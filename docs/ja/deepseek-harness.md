---
title: "DeepSeek Harness"
subtitle: "DeepSeek AIが開発したプラグインベースのオープンソースAIエージェント実行環境。実験的なメッセージングコネクターを備える"
canonical_url: https://mimirwiki.com/ja/wiki/deepseek-harness
language: ja
page_class: entity
revision_sha256: 34060659a0729b6f6ff421b63fae215c952b07a6676dfe47fc0688f8b16e2a4a
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/ja/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/ja/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/ja/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness（dsh）は、DeepSeek AIが開発したCordisベースのオープンソースAIエージェント実行環境で、開発者プレビューとして提供されている。2026年11月28日のプレリリース（dsh-v0.2.3-alpha.3）では、Feishu/LarkとQQに対応する実験的なIMパッケージ（@deepseek-ai/dsh-im、@deepseek-ai/dsh-im-bundle）、MCPコネクター管理、音声プラグインが追加された。

DeepSeek Harness（`dsh`）は、DeepSeek AIが開発したオープンソースのAIエージェント実行環境および実行フレームワークである。Cordisを基盤とし、すべての機能をプラグインとして構成する設計を採用している。開発者プレビューとしてnpm（`npx @deepseek-ai/dsh web`）とGitHubで配布され、基盤となる言語モデルを、エージェントセッションのホスティング、ツールコネクター、ユーザーインターフェースから分離している。2026年11月28日（UTC）に公開されたプレリリース `dsh-v0.2.3-alpha.3` では、実験的なインスタントメッセージング（IM）プラグイン、音声入力と音声合成、Office文書のネイティブプレビュー、Model Context Protocol（MCP）サーバー用の「Connectors」タブが追加された。

**別名:** dsh, @deepseek-ai/dsh

## 主要な事実

- **開発元:** DeepSeek AI [1]
- **アーキテクチャ:** Cordisを基盤とし、すべての機能をプラグインとして構成する実行環境 [1]
- **最新プレリリース:** dsh-v0.2.3-alpha.3（2026年11月28日公開、UTC） (時点 2026-11-30) [2]
- **開発段階:** 開発者プレビュー（互換性を損なう変更が見込まれる） (時点 2026-11-30) [1]
- **ローカルWeb UIの既定アドレス:** npx @deepseek-ai/dsh web で起動すると http://127.0.0.1:3080 (時点 2026-11-30) [1]

## ファクトシート

- **プロジェクト名:** DeepSeek Harness（dsh） [1]
- **開発元:** DeepSeek AI [1]
- **プラグインフレームワーク:** Cordis [1]
- **動作要件:** Node.js（npm / pnpm） [1]
- **プレリリースタグ:** dsh-v0.2.3-alpha.3（2026年11月28日、UTC） [2]
- **実験的なIMパッケージ:** @deepseek-ai/dsh-im、@deepseek-ai/dsh-im-bundle [3]
- **文書に記載されたIMアダプター:** Feishu/Lark（設定して利用可能）、QQ（同梱、既定では無効） [4]

## DeepSeek Harnessのアーキテクチャとモデルの分離

DeepSeek Harness（`dsh`）は、DeepSeek AIが開発したオープンソースのエージェント実行環境である。Cordisを基盤とし、すべての機能をプラグインとして構成する設計を採用している。[1][6] AIシステム内では、基盤モデルとは別の実行基盤として機能する。エージェントセッションをホストし、ワークスペースのファイルツリーとGitワークツリーを管理し、外部ツールやModel Context Protocol（MCP）サーバーに接続する。また、ローカルWeb UIやデスクトップ画面など、セッションを操作するインターフェースを表示する。[1][2]

リポジトリでは、DeepSeek Harnessが開発者プレビュー段階にあり、互換性を損なう変更を伴いながら急速に更新されていることを明記している。[1] Node.jsがあれば、`npx @deepseek-ai/dsh web` でローカルWeb UIを `http://127.0.0.1:3080` に起動できる。ブラウザーを自動で開かない場合は `--no-open` を指定する。ソースからビルドして起動する場合は、`pnpm install`、`pnpm run build`、`pnpm dsh web` を順に実行する。[1]

## DeepSeek Harness v0.2.3-alpha.3で追加された機能

2026年11月28日（UTC）に公開されたプレリリース `dsh-v0.2.3-alpha.3`（コミット `841f76d`）では、複数の新しいプラグインが導入され、ワークフローが更新された。[2][5] リリースノートに記載された主な追加機能には、DeepSeekのクラウド音声認識を使った音声入力、生成が完了したアシスタントの応答をDeepSeekの音声合成で読み上げる実験的なプラグイン、デスクトップでOffice文書をネイティブにプレビューする実験的なプラグイン、グループチャットやダイレクトチャットからエージェントのタスクを開始して応答を受け取る実験的なインスタントメッセージング（IM）プラグインがある。[2]

同じリリースでは、公式コネクターのインストールやカスタムMCPサーバーの設定・テストを行う「Connectors」タブがプラグイン管理画面に追加された。サブエージェントへの入力に関する機能も拡張され、モデルの切り替えと画像の添付に対応した。また、関連付けられたGitワークツリーでのステージングとコミットが可能になり、GitHubのプルリクエストとGitLabのマージリクエストを共通の仕組みでレビューできるようになった。[2]

## DeepSeek Harnessの実験的なIMパッケージとアダプター

タグ `dsh-v0.2.3-alpha.3` の文書では、DeepSeek Harnessの実験的なメッセージング機能は `@deepseek-ai/dsh-im` と `@deepseek-ai/dsh-im-bundle` の2つのパッケージに分かれている。[3][4] `@deepseek-ai/dsh-im` は特定のプラットフォームに依存しないIMホストである。ルールに基づいてチャットの受け入れを判定し、受け入れたメッセージをチャットごとの連番付きで保存する。メッセージは `im/message` のウォーターフォール処理を通じて、ホストされているエージェントセッションに渡される。また、受信トレイへの配信を永続的に管理し、外部への送信結果を記録するとともに、`im_*` ツールを提供する。[3]

`@deepseek-ai/dsh-im-bundle` は、このホストにSatoriのIMコア、Feishu/LarkおよびQQのアダプター、チャット用のスラッシュコマンドを組み合わせ、受け入れたチャットを共有の永続エージェントセッションに接続する。[4] 文書によると、このバンドルは標準構成には含まれず、明示的にインストールする必要がある。Feishuアプリケーションと永続的なローカルストレージが必要で、送信者の許可リストと書き込み権限はプロファイルへのパッチで設定する。QQアダプターは同梱されているが、既定では無効である。[4]

## DeepSeek Harnessの記述範囲と未確認事項

本記事で扱うDeepSeek Harnessの機能は、公開GitHubリポジトリ、`dsh-v0.2.3-alpha.3` のリリースノート、実験的パッケージのREADME、および2026年11月30日に確認したDeepSeekの公式Harnessページに基づく。[1][2][3][4][5][6] 安定版の一般提供に向けたスケジュール、文書に記載された実験的な範囲を超えるチャネルアダプターの長期保守、本番環境での長期運用における信頼性の独立した検証結果は、いずれも未確認である。[1][4]

## よくある質問

### AIモデル、DeepSeek Harness、実験的なIMプラグインはどう違いますか？

AIモデルは推論を行い、テキストを生成します。DeepSeek HarnessはCordisに基づく実行環境で、エージェントセッション、ワークスペース、MCPツールを管理します。実験的なIMパッケージ（@deepseek-ai/dsh-im、@deepseek-ai/dsh-im-bundle）は、接続を許可されたチャットチャネルを、その実行環境がホストするセッションにつなぎます。 [1][2][3][4]

### DeepSeek Harnessをローカルで起動するにはどうすればよいですか？

Node.jsをインストールした環境で npx @deepseek-ai/dsh web を実行すると、http://127.0.0.1:3080 でローカルWeb UIが起動します。GitHubリポジトリをクローンし、pnpm install、pnpm run build、pnpm dsh web を順に実行する方法もあります。 [1]

### @deepseek-ai/dsh-im-bundle の文書には、どのメッセージングプラットフォームが記載されていますか？

タグ dsh-v0.2.3-alpha.3 の @deepseek-ai/dsh-im-bundle には、SatoriのIMコアとFeishu/LarkおよびQQのアダプターが含まれます。Feishuを利用するには、Feishuアプリと永続的なローカルストレージが必要です。QQアダプターは同梱されていますが、既定では無効です。 [4]

### DeepSeek Harnessは本番運用に適した安定版ですか？

開発者プレビュー段階です。リポジトリには、互換性を損なう変更を伴いながら急速に更新されていると記載されています。IMバンドルも実験的な扱いで、既定ではインストールされません。 [1][4]

## 引用できる文

- DeepSeek Harness（dsh）は、DeepSeek AIがCordisのプラグインアーキテクチャを基盤として開発したオープンソースのAIエージェント実行基盤である。 [1]
- npx @deepseek-ai/dsh web を実行すると、DeepSeek HarnessのWeb UIが既定で http://127.0.0.1:3080 に起動する。 [1]
- プレリリース dsh-v0.2.3-alpha.3（2026年11月28日、UTC）では、実験的なIM機能、音声入力、音声合成、Office文書のデスクトッププレビュー、MCPサーバー用の「Connectors」タブが追加された。 [2]
- @deepseek-ai/dsh-im は特定のプラットフォームに依存しないIMホストであり、ルールに基づくチャットの受け入れ、チャットごとの連番付きメッセージの保存、受領記録の永続化、ホストされるエージェントセッションの管理を担う。 [3]
- @deepseek-ai/dsh-im-bundle は、明示的なインストールが必要な実験的パッケージであり、SatoriのIMコア、Feishu/Larkアダプター、既定で無効になっているQQアダプターをまとめて提供する。 [4]

## 年表

- 2026-11-28: DeepSeek AIがプレリリース dsh-v0.2.3-alpha.3 を公開し、実験的なIMプラグイン、MCP用の「Connectors」タブ、音声機能、Office文書のプレビューを追加した。 [2][5]

## 出典

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (閲覧 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). 公開 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (閲覧 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (閲覧 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (閲覧 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (閲覧 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "DeepSeek Harness." 版 34060659, 2026-11-30. https://mimirwiki.com/ja/wiki/deepseek-harness

---
title: "OpenAI Codex"
subtitle: "ローカル環境とクラウド環境で利用できるOpenAIのソフトウェア開発向けAIエージェント製品群"
canonical_url: https://mimirwiki.com/ja/wiki/openai-codex
language: ja
page_class: entity
revision_sha256: 6c38bf0f602d6d63ba7758aff34b764920f3c363eb40bc3f089334d85723798d
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/openai-codex.md
  txt: https://mimirwiki.com/ja/wiki/openai-codex.txt
  json: https://mimirwiki.com/ja/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/ja/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codexは、Codex CLI、ChatGPTデスクトップアプリ、IDEでの開発作業、Codex Cloudのリモートワークスペースで利用できるOpenAIのソフトウェア開発向けAIエージェント製品群である。2025年5月に公開され、同年10月に一般提供が始まった。コーディング、デバッグ、プルリクエスト関連の作業を分離環境に委任でき、クラウドのブラウザーやデスクトップパネルを使えば、手元でPlaywrightをセットアップせずに稼働中のアプリをテストできる。

OpenAI Codexは、OpenAIが開発したソフトウェア開発向けAIエージェント製品群である。ローカルのエディター、ターミナル、リモートのクラウドワークスペースで、コードベースの読み取りと編集、テストやターミナルコマンドの実行、プルリクエストの提案を行う。2025年5月16日にcodex-1を用いたクラウド版の研究プレビューとして公開され、同年10月6日にSlack連携、Codex SDK、ワークスペース管理ツールを備えて一般提供が始まった。リモート実行モードのCodex Cloudでは、タスクごとに分離されたクラウドワークスペースで処理を行い、再利用可能な公開済み環境、リポジトリのチェックアウト、実行中のWebアプリやデスクトップアプリをテストするための組み込み機能Browser UseとComputer Useを利用できる。2026年12月時点で、プランとワークスペースの設定に応じて、GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1およびGPT-6シリーズのモデルに対応している。

**別名:** Codex, Codex Cloud, Codex CLI

## 主要な事実

- **研究プレビューの公開日:** 2025-05-16 [1]
- **一般提供の開始日:** 2025-10-06 [2]
- **現行の主力モデル:** GPT-6.2 AstraとGPT-6.2 Sol（CLI 0.166.0以降） (時点 2026-12-03) [7]
- **GPT-6.1 Solのコンテキストウィンドウ:** 既定で50万トークン (時点 2026-12-03) [7]
- **クラウドでのアプリテスト:** 組み込みのBrowser Use、Desktopパネル、非公開のHTTPプレビュー (時点 2026-12-03) [5]

## ファクトシート

- **開発元:** OpenAI [1]
- **分類:** ソフトウェア開発向けAIエージェント [1]
- **利用方法:** Codex CLI、ChatGPTデスクトップアプリ、Codex Cloud（Web、デスクトップ、モバイル）、Slack、SDK (時点 2026-12-03) [2]
- **対応リポジトリホスティング:** GitHubとGitLab（リポジトリ不要の既定環境も利用可能） (時点 2026-12-03) [3]
- **対応モデル:** GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Sol、GPT-6.1 Terra、GPT-6 Sol、GPT-6 Luna (時点 2026-12-03) [7]
- **CLIのインストールコマンド:** npm i -g @openai/codex [2]
- **企業向け管理機能:** 管理コンソール（Admin Console）のAgent Securityとrequirements.toml (時点 2026-12-03) [5]

## OpenAI Codexの公開と一般提供までの経緯

[OpenAI](https://mimirwiki.com/ja/wiki/openai)は2025年5月16日、[ChatGPT](https://mimirwiki.com/ja/wiki/chatgpt)内で利用できるクラウド型ソフトウェア開発エージェントの研究プレビューとして、OpenAI Codexを公開した。[1] 初期のプレビューでは、OpenAI o3を強化学習によってコーディング作業向けに調整した`codex-1`を使用していた。当初はChatGPT Pro、Business、Enterpriseの利用者が対象で、2025年6月3日にはChatGPT Plusの利用者にも対象が広がり、タスク実行時にインターネット接続を任意で有効にできるようになった。[1]

2025年10月6日、OpenAIは、利用者のChatGPTアカウントを通じてエディター、ターミナル（`@openai/codex`）、クラウドで利用できるOpenAI Codexの一般提供を発表した。[2] このリリースでは、チャンネルやスレッドからコーディング作業を委任できるSlack連携、独自のワークフローにCLIエージェントを組み込むためのCodex SDK、環境設定、監視、分析ダッシュボードなどのワークスペース管理ツールが追加された。[2]

## OpenAI Codexのローカル環境とCodex Cloudの比較

OpenAI Codexには、利用者の端末上でCodex CLIやChatGPTデスクトップアプリを動かすローカル開発環境と、分離されたリモートのクラウドワークスペースでコーディング作業を実行する**Codex Cloud**がある。[3][7] Codex Cloudでは、タスクごとに専用のワークスペースが割り当てられ、利用者のコンピューターがスリープ中でも実行が続く。開発者はWeb、デスクトップ、モバイルの各アプリから作業を開始したり、結果を確認したりできる。[3]

Codex Cloudは、既定環境を使ってリポジトリなしで実行できるほか、接続済みのGitHubまたはGitLabリポジトリを、再利用可能な公開済み環境にチェックアウトできる。この環境には、依存関係、ツール、環境変数、アクセスを許可したHTTPSサービスに接続するためのシークレットが保持される。[3][4] 編集を終え、テストハーネス、リンター、型チェッカーなどを実行すると、Codexは確認可能なターミナルログとファイルの差分を提示する。利用者は修正を依頼したり、変更をコミットしたり、プルリクエストを作成したりできる。[1][3]

| 比較項目 | ローカルのCodex（CLIとデスクトップアプリ） | Codex Cloud（リモートワークスペース） |
| --- | --- | --- |
| 実行環境 | 利用者の端末 | タスクごとに分離されたリモートのクラウドワークスペース |
| 実行の継続 | 利用者の端末が稼働している必要がある | 利用者の端末がスリープ中でも実行を継続できる |
| 環境の再利用 | ローカルのファイルシステムとインストール済みツールを使用 | 保存した状態とネットワーク接続用シークレットを保持する公開済み環境を再利用できる |
| アプリの動作確認 | ローカルのブラウザーと開発者ツール | クラウドのBrowser Use、Computer UseのDesktopパネル、非公開のHTTPプレビュー |

## OpenAI Codex Cloudのブラウザー、Desktopパネル、アプリのテスト

OpenAI Codex Cloudには、**Browser Use**と**Computer Use**が組み込まれている。エージェントは、Playwrightをインストールせずに、クラウド上のコンピューターでWebアプリを起動し、`http://localhost:3000`などのURLを開いて画面上の操作を行い、再読み込み後もUIの状態が保持されるかを確認できる。[5] 2026年12月1日、OpenAIは公式のDeveloper Communityで、クラウドのブラウザーとデスクトップを使ったこれらの動作確認機能を紹介した。[6]

タスクでサイドパネルの**Desktop**が開くと、開発者はCodexがクラウドのブラウザーやデスクトップアプリを操作する様子を確認できる。**Take over**を選択するとマウスとキーボードで手動操作でき、**Return control**を選択するとエージェントが実行を再開する。[5] 利用者は、非公開のHTTPプレビューを通じて自分のブラウザーから稼働中のアプリを直接確認することも、必要に応じて繰り返し実行できるPlaywrightテストを行うこともできる。[5] Enterpriseワークスペースでは、Codex CloudのBrowser UseとComputer UseにGlobal Agent Securityの要件が引き継がれる。管理者は、**Admin Console** > **Agent Security** > **Codex Cloud**で`requirements.toml`を使って設定を調整できる。[5]

## OpenAI Codexの対応モデル、ChatGPT Workとの連携、利用範囲

OpenAI Codexは、ChatGPT Workと同じ利用体系を採用しており、ソフトウェア開発や技術的な作業に特化している。[7] 2026年12月3日時点のOpenAIヘルプセンターの文書によると、利用者はCodexのモデル選択画面で、複数のサービスにまたがる複雑なコーディング向けの[GPT-6.2](https://mimirwiki.com/ja/wiki/gpt-6-2) Astra、またはテキスト、画像、ツールを扱うGPT-6.2 Solを選択できる。Codex CLIでGPT-6.2 AstraまたはGPT-6.2 Solを使用するには、CLIのバージョン`0.166.0`以降が必要である。[7]

プラン、利用枠（シート）、ワークスペースの設定に応じて、GPT-6.1 Sol、GPT-6.1 Terra、GPT-6 Sol、GPT-6 Lunaも利用できる。GPT-6.1 Solのコンテキストウィンドウは既定で50万トークンであり、契約に含まれる利用枠の範囲内では長いコンテキストの使用に追加料金はかからない。[7] ChatGPTデスクトップアプリでは、ChatGPT Voiceを使ってリアルタイムの音声でCodexを操作でき、[ChatGPT Dots](https://mimirwiki.com/ja/wiki/chatgpt-dots)からCodexのスレッドにコーディング作業を委任できる。[7] 2026年12月3日時点で、個々の更新が各アカウントに適用される時期と、Codex Cloudで任意のサードパーティー製Webアプリを対象とした場合のベンチマーク精度は確認されていない。[5][7]

## よくある質問

### Codex CloudとローカルのOpenAI Codexはどう違うか。

ローカルのCodexは、Codex CLIまたはデスクトップアプリを通じて開発者の端末上で動作する。Codex Cloudは、タスクごとに分離されたリモートのクラウドワークスペースで処理を行うため、手元の端末がスリープ中でも実行を続けられ、公開済み環境を再利用できる。 [3][7]

### Codex Cloudは稼働中のWebアプリをブラウザーでテストできるか。

できる。Codex Cloudには、タスクのクラウド環境で使えるBrowser UseとComputer Useが組み込まれている。Codexはlocalhost:3000などでローカルサーバーを起動し、ページを操作できる。利用者はDesktopパネルで手動操作に切り替えたり、非公開のHTTPプレビューを開いたりできる。 [5][6]

### 2026年12月時点で、OpenAI Codexではどのモデルを利用できるか。

契約プランとワークスペースの設定に応じて、GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Sol、GPT-6.1 Terra、GPT-6 Sol、GPT-6 Lunaを利用できる。GPT-6.2 AstraとGPT-6.2 SolをCodex CLIで使うには、バージョン0.166.0以降が必要である。GPT-6.1 Solのコンテキストウィンドウは既定で50万トークンである。 [7]

### Enterpriseの管理者はCodex Cloudのブラウザーとデスクトップの操作機能をどのように管理するか。

Enterpriseワークスペースでは、Browser UseとComputer UseにGlobal Agent Securityの設定が引き継がれる。管理者はAdmin Console > Agent Security > Codex Cloudで、requirements.tomlを使って設定を調整できる。 [5]

## 引用できる文

- OpenAIは2025年5月16日に、クラウド型ソフトウェア開発エージェントCodexの研究プレビューを公開し、同年10月6日に一般提供を発表した。 [1][2]
- Codex Cloudはコーディング作業をタスクごとに分離されたリモートワークスペースで実行し、GitHubとGitLabのリポジトリ、再利用可能な公開済み環境、ネットワーク接続用シークレットに対応する。 [3][4]
- Codex Cloudは、クラウド上のBrowser UseとComputer Useを提供する。Playwrightをインストールせずに利用でき、DesktopパネルのTake overで手動操作に切り替え、Return controlでエージェントに操作を戻せる。 [5]
- 2026年12月時点で、OpenAI CodexはGPT-6.2 AstraとGPT-6.2 Sol、および既定で50万トークンのコンテキストウィンドウを持つGPT-6.1 Solに対応する。GPT-6.2 AstraとGPT-6.2 SolをCLIで使うには、Codex CLIのバージョン0.166.0以降が必要である。 [7]
- Enterpriseワークスペースでは、管理コンソールのGlobal Agent Securityとrequirements.tomlを通じてCodex CloudのBrowser UseとComputer Useを管理する。 [5]

## 年表

- 2025-05-16: OpenAIは、codex-1を使用するCodexの研究プレビューをChatGPT Pro、Business、Enterpriseの利用者向けに公開した。 [1]
- 2025-06-03: OpenAIはCodexの提供対象をChatGPT Plusの利用者に広げ、クラウドでのタスク実行時にインターネット接続を任意で有効にできるようにした。 [1]
- 2025-10-06: OpenAIはCodexの一般提供を発表し、Slack連携、Codex SDK、ワークスペース管理者向けの分析機能を追加した。 [2]
- 2026-12-01: OpenAIは公式コミュニティの告知で、Codex Cloudに組み込まれたクラウドのブラウザーとデスクトップによるテスト機能を紹介した。 [5][6]

## 出典

1. Introducing Codex | OpenAI. OpenAI. 公開 2025-05-16. https://openai.com/index/introducing-codex/ (閲覧 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. 公開 2025-10-06. https://openai.com/index/codex-now-generally-available/ (閲覧 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (閲覧 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (閲覧 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (閲覧 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. 公開 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (閲覧 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (閲覧 2026-12-03; tier 3: official site)

## このページを引用する

Mimirwiki. "OpenAI Codex." 版 6c38bf0f, 2026-12-03. https://mimirwiki.com/ja/wiki/openai-codex

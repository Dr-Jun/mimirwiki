---
title: "Grok Bot"
subtitle: "SlackやMicrosoft Teamsなどの業務アプリと連携し、ルーティンとスキルを実行する職場向けAIエージェント製品"
canonical_url: https://mimirwiki.com/ja/wiki/grok-bot
language: ja
page_class: entity
revision_sha256: 4a9ba0d388f1e1249372faa4069b3ec81de72f8970403ccec9e73b8d7b5e7078
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/grok-bot.md
  txt: https://mimirwiki.com/ja/wiki/grok-bot.txt
  json: https://mimirwiki.com/ja/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/ja/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> 2026年11月30日に公開されたGrok Bot 1.4.0では、固定スケジュールのポーリングではなく、メール、Slackメッセージ、GitHubの更新、またはWebhookの受信時にルーティンを即座に開始できるイベントトリガーとフィルターが追加された。続いて2026年12月1日にルーティンおよび音声通話の改善を含むバージョン1.6.0が公開され、メディア報道ではイベントトリガーがユーザーの10%から段階的に展開されていると伝えられた。公式ドキュメントには対応アプリのトリガーが記載されている一方、Slackのダイレクトメッセージでは即時トリガーを発火できず、一定間隔でのチェックが使われると記されている。全体展開の完了時期やプラン別の提供範囲は未確認である。

Grok Bot（GrokBotとも表記）は、Slack、Microsoft Teams、Gmail、GitHubなどのツールと連携し、クラウドコンピュータ、再利用可能なスキル、自動化されたルーティンを用いて、個人やチームの複数ステップにわたるワークフローを実行する職場向けAIエージェント製品である。

**別名:** GrokBot, グロックボット

## 主要な事実

- **製品タイプ:** 個人およびチーム向けの職場用AIエージェント [1]
- **主なアップデート:** v1.4.0（2026年11月30日）でイベントトリガーとフィルターを追加 [2]
- **確認された最新バージョン:** v1.6.0（2026年12月1日） [2]
- **対応トリガーアプリ:** Slack、GitHub、Teams、Linear、Sentry、PagerDuty、Gmail、Webhook [3]
- **主な制限事項:** SlackのDMは即時トリガー非対応で定期チェックを使用 [3]

## ファクトシート

- **製品名:** Grok Bot（GrokBot） [1]
- **カテゴリー:** 職場向けAIエージェント / ワークフロー自動化 [1]
- **インターフェース:** チャット、音声通話、音声メモ、Slack、Microsoft Teams [5]
- **実行モデル:** Botごとのクラウドコンピュータ、スキルとルーティン、MCP/API [5]
- **イベントトリガー公開版:** v1.4.0（2026年11月30日） [2]
- **後続リリース:** v1.6.0（2026年12月1日） [2]
- **トリガー対応サービス:** Slack、GitHub、Teams、Linear、Sentry、PagerDuty、Gmail、Botメール、Webhook [3]
- **展開状況:** 段階的展開と報道（初期10%、拡大中） [7]

## Grok Botの概要と職場向けエージェント設計

Grok Botは、Slack、Microsoft Teams、Googleドライブ、Googleカレンダー、Gmail、Notionなどの日常的なコミュニケーションおよび生産性アプリの中で、個人やチームと並んで動作するよう設計された能動的な職場向けAIエージェント製品である。公式ドキュメントによると、各Botはウェブサイトや企業アプリケーションを操作するための専用のクラウドコンピュータにアクセスでき、MCPやAPIを通じたカスタムツール連携に対応し、共有チャンネル内で他のBotと協働することも可能である。[1][5]

ユーザーは主にチャット、音声通話、または音声メモを通じてGrok Botとやり取りでき、Google Meet、Zoom、Teamsの会議にBotを招待することもできる。2026年11月16日の導入事例で、提供元はSpaceXSIにおいて役割を限定した5体のTeam Bot（Provisioning、Billing、Billing Support、Cash Applications、Collections）を配備し、エンドツーエンドの会計業務を担わせつつ、判断や承認が必要な場合にのみ人間にエスカレーションする運用を紹介した。[1][6]

## Grok Botのスキル、ルーティン、実演ワークフロー

Grok Botは反復作業を「スキル（skills）」と「ルーティン（routines）」という2つの基本要素で整理する。スキルは再利用可能な指示、必要な入力、検証手順、出力形式、承認境界を保存するもので、ユーザー自身のBot間で共有する非公開ライブラリに保管したり、説明を追加してチームメンバー向けに公開したりできる。[4]

ルーティンは、チャットでの依頼や保存済みのワークフローを、スケジュールまたはイベントに応じて実行される自動化ジョブへと変換する。また、ユーザーはすべての手順を文章で記述する代わりに、「Teach a task」機能を使ってブラウザ操作を実演して教えることもできる。[1][4]

## Grok Bot 1.4.0のイベントトリガーと技術的制限

Grok Botの公式変更履歴によると、2026年11月30日付のバージョン1.4.0では、支出上限付きのルーティン購入権限とあわせて、イベントベースのルーティントリガーおよび条件フィルターが導入された。一定のポーリング間隔（たとえば15分ごとの受信トレイ確認など）で起動する代わりに、イベントトリガー付きルーティンは条件に一致するイベントが到着したときのみ実行されるため、遅延が減り、空振り確認による利用クレジットの消費を避けられる。[2][7]

公式のルーティントリガードキュメントでは、即時イベント対応としてSlack、GitHub、Microsoft Teams、Linear、Sentry、PagerDuty、Gmail、Bot自身のメール受信トレイ、Webhookに加え、スケジュール確認やアプリ・ウェブページの監視が挙げられている。ドキュメントは主な制約として、トリガーは新しいアクティビティにのみ反応すること、Gmailまたはアプリ監視トリガーは1つのルーティンにおける唯一のトリガーでなければならないこと、Slackトリガーはダイレクトメッセージ（DM）を検知できないためBotは引き続き一定間隔でSlack DMを確認することを明記している。2026年12月1日のバージョン1.6.0では、ルーティンのGmailトリガーがメールを読み取れない場合のフォールバック処理が追加された。[2][3]

## Grok Botの段階的展開と未確認事項

2026年12月1日、TeslaNorthはSpaceX Super IntelligenceがGrok Bot 1.4.0のイベントトリガーを段階的に展開していると報じ、初期展開率10%を示すリリーススライドや、展開が急速に拡大しておりユーザーはBotに既存ルーティンの更新を依頼できるとするEric Zakariassonの発言を伝えた。[7]

2026年12月2日時点で、全アカウントへの100%提供完了時期およびサブスクリプションプランごとのイベントトリガー利用可否の内訳は公式に確認されていない。同様に、Grok BotとOpenBotなどの他のエージェントプラットフォーム間でタスクやスキルを手動移行したとする非公式のコミュニティ報告は、公式のクロスプラットフォーム互換性や自動移行サポートを裏付けるものではない。[7]

## よくある質問

### Grok Bot 1.4.0では何が変わりましたか？

2026年11月30日に公開されたGrok Bot 1.4.0では、固定のポーリングスケジュールで動作する代わりに連携アプリでイベントが発生した際すぐルーティンを開始できるイベントトリガーとフィルター、および任意のルーティン決済権限が導入されました。 [2]

### Grok Botで即時イベントトリガーに対応しているサービスは何ですか？

Grok Botの公式ドキュメントでは、Slack、GitHub、Microsoft Teams、Linear、Sentry、PagerDuty、Gmail、Bot自身のメール受信トレイ、Webhookがイベントトリガーとして挙げられており、スケジュールトリガーやアプリ・ウェブページの監視も併記されています。 [3]

### SlackのダイレクトメッセージでGrok Botのルーティンは即座に起動しますか？

いいえ。公式ドキュメントには、Slackトリガーはダイレクトメッセージを検知できないため、Grok Botは代わりに一定間隔のチェックでSlackのダイレクトメッセージを確認すると記載されています。 [3]

### Grok Botのイベントトリガーはすでに全ユーザーが利用できますか？

2026年12月1日のメディア報道では、イベントトリガーがユーザーの10%から展開を開始し拡大中であると伝えられましたが、完全展開の完了日とプラン別の提供状況は未確認です。 [7]

## 引用できる文

- Grok BotはSlack、Microsoft Teams、Googleドライブ、Gmail、Notionなどの業務ツールと連携し、各BotにクラウドコンピュータとMCP/APIサポートを提供する。 [1][5]
- Grok Bot 1.4.0（2026年11月30日）では、定時確認で利用量を消費する代わりにイベント到着時にルーティンを実行できるよう、イベントトリガーとフィルターが導入された。 [2][7]
- 公式ドキュメントはSlack、GitHub、Teams、Linear、Sentry、PagerDuty、Gmail、Botメール、Webhookをトリガーとして記載し、Slackトリガーはダイレクトメッセージを検知できないと明記している。 [3]
- Grok Botは再利用可能な指示を非公開またはチーム公開のスキルとして整理し、自動実行処理をルーティンとして管理する。 [4]
- 2026年11月16日の導入事例では、SpaceXSIにおける5体のTeam Botが人間の承認チェックポイントを伴いながらProvisioning、Billing、Billing Support、Cash Applications、Collectionsを処理したことが紹介された。 [6]
- Grok Bot 1.6.0（2026年12月1日）ではGmailトリガーがメールを読めない場合のフォールバック動作が追加され、メディアは1.4.0のイベントトリガーが初期10%のユーザーから展開中であると報じた。 [2][7]

## 年表

- 2026-11-16: Grokが、SpaceXSIで人間の承認ステップを挟みつつエンドツーエンドの会計ワークフローを実行する5体のTeam Botを詳述した会計事例を公開する。 [6]
- 2026-11-30: Grok Bot 1.4.0がイベントベースのルーティントリガー、条件フィルター、ルーティン購入権限を備えて公開される。 [2]
- 2026-12-01: Grok Bot 1.6.0がGmailトリガーのフォールバックや音声通話の修正を含めて公開され、メディアがイベントトリガーの段階的展開拡大を報じる。 [2][7]

## 出典

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (閲覧 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. 公開 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (閲覧 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (閲覧 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (閲覧 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (閲覧 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. 公開 2026-11-16. https://grok.com/news/grok-bot-accounting (閲覧 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. 公開 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (閲覧 2026-12-02; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Grok Bot." 版 4a9ba0d3, 2026-12-02. https://mimirwiki.com/ja/wiki/grok-bot

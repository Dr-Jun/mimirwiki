---
title: "Microsoft 365"
subtitle: "Office アプリ、Exchange Online、Teams を統合した Microsoft のクラウド生産性スイート"
canonical_url: https://mimirwiki.com/ja/wiki/microsoft-365
language: ja
page_class: entity
revision_sha256: dea52361b8f459bc4e4cb993c8b7ca0a77cac4c6350b79fb4ef4ffb8df52ceb8
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/microsoft-365.md
  txt: https://mimirwiki.com/ja/wiki/microsoft-365.txt
  json: https://mimirwiki.com/ja/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/ja/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 は、Office アプリと Exchange Online、Teams などのクラウドサービスを束ねたものです。Microsoft の2026年11月20日付 Post Incident Report の公開写しによると、2026年11月12日の障害（EX1550543/MO1550821）は、メンテナンスの重なり、Teams トラフィックの移行、ピーク時の負荷が重なった際に、Exchange Online のゲートウェイサーバーに潜在していた Windows の欠陥によるものとされています。サービスの状況は、Microsoft 365 管理センター、Microsoft の公開サービスステータスページ、または X の @MSFT365status で確認できます。

Microsoft 365 は、組織および個人向けの Microsoft のクラウド生産性スイートであり、Office on the web、Microsoft Teams、Exchange Online、SharePoint Online、OneDrive for Business、Microsoft 365 Copilot を統合しています。2026年11月12日、Exchange Online のネットワークゲートウェイサーバーに潜在していた Windows の欠陥が Microsoft 365 の大規模な障害の引き金となりました。その後、2026年11月24日付のロイターの報道によると、Microsoft は障害の予防と復旧を見直すため、社内で「Code Red」を宣言しました。

**別名:** M365, Office 365

## 主要な事実

- **開発元:** Microsoft Corporation [1]
- **サービスヘルスの確認先:** Microsoft 365 管理センター（admin.microsoft.com）、公開サービスステータスページ、X の @MSFT365status [2]
- **2026年11月の障害ID:** EX1550543 / MO1550821（2026年11月12日に開始、影響は同年11月13日午後4時10分に終了） (時点 2026-11-25) [4]
- **報じられた社内対応:** 2026年11月24日、ロイターは社内メモを引用し、Microsoft が「Code Red」を宣言したと報じました (時点 2026-11-25) [5]

## ファクトシート

- **製品名:** Microsoft 365 [1]
- **開発元:** Microsoft Corporation [1]
- **中核となるクラウドサービス:** Exchange Online、Microsoft Teams、Office on the web、SharePoint Online、OneDrive for Business、Copilot [2]
- **メッセージング基盤:** Exchange Online（メール、予定表、連絡先、タスク。Microsoft Entra ID と統合） [3]
- **管理者向けステータスポータル:** https://admin.microsoft.com（サービスヘルスページ） [2]
- **2026年11月の Post Incident Report:** EX1550543 / MO1550821（2026年11月20日付） [4]

## Microsoft 365 のプラットフォーム概要

Microsoft 365 は、組織におけるコミュニケーション、共同作業、文書作成を支えるために Microsoft が構築したサブスクリプション型のクラウドソリューションです。[1][2] Microsoft 365 で監視される中核サービスには、Office on the web、Microsoft Teams、Exchange Online、SharePoint Online、OneDrive for Business、Microsoft 365 Copilot が含まれます。[2][4]

Exchange Online は Microsoft 365 のホスト型メッセージングサービスであり、PC、Web ブラウザー、モバイル端末を通じてメール、予定表、連絡先、タスクを提供します。また、ID とポリシーの管理には Microsoft Entra ID と統合されています。[3]

## Microsoft 365 の2026年11月12日 Exchange Online 障害

Microsoft 365 は、2026年11月12日から広範囲にわたるサービス障害を経験しました。この障害は、インシデントID EX1550543 および MO1550821 で追跡されています。[4] Microsoft が2026年11月20日付で公表した Post Incident Report の公開写しによると、Exchange Online の構成に固有の潜在的な Windows の欠陥（標準的な Windows の導入環境には存在しないもの）により、Exchange Online が利用する Microsoft 365 のネットワークゲートウェイサーバーが、負荷時に応答不能となりました。[4]

同報告書は、3つの運用上の条件が重なって欠陥が顕在化したと述べています。すなわち、計画メンテナンスによる本番環境の処理能力の低下、Microsoft Teams のトラフィックの Exchange Online ゲートウェイへの移行、そして北米のピーク時トラフィックです。[4] その後、自動的なトラフィック再配分により、残りの正常なサーバーに世界中で負荷が広がり、Exchange Online のメールボックスへのアクセスや、Copilot、Teams、SharePoint Online、OneDrive for Business、Defender、Purview、Fabric、Intune、Planner、Power Apps、To Do、Power BI、Universal Print などの依存機能に支障が生じました。[4]

Microsoft は、キューに入ったメッセージが配信不能として返送されないよう、Exchange Online のメール再試行配信期間を48時間に延長しました。また、顧客への実質的な影響は11月13日午後4時10分に終了したことを確認し、11月14日午前4時15分に最終的な顧客向け更新を発表しました。[4] 報告書に記載された今後の是正項目は、2026年第4四半期（CY26 Q4）および2027年第1四半期（CY27 Q1）を対象としており、ワークロードごとのネットワークゲートウェイプールの分離、Teams のフェイルオーバーの影響地域への限定、ピーク負荷テストの拡充などが含まれます。[4]

## Microsoft 365 の「Code Red」に関する報道

2026年11月24日と25日、Microsoft 365 は改めて注目を集めました。ロイターが社内メモを引用して、Microsoft が大規模障害の予防と対応の方法を見直すため「Code Red」を宣言したと報じたことを受けてのことです。[5][7] ロイターの独占記事を報じた The Next Web と 9to5Mac の記事によると、M365 Core 社長の Jason Henderson は、この障害が Exchange Online の歴史上で最も顧客に影響を与えたインシデントだと述べ、「Code Red」によりこの取り組みがチームの最優先事項になったと語りました。[5][6]

同じ報道では、Corporate Vice President の Amanda Silver によるメモも引用されています。そこでは、インシデント対応中の「fog of war（情報が錯綜する混乱状態）」が説明されており、対応者が11の Teams チャットで1万1千件を超えるメッセージをやり取りする一方、診断データは別々の社内追跡システムに置かれていたとされています。[5] 9to5Mac はまた、ピーク時にゲートウェイサーバーの80%を超えるものが応答不能になったこと、そして Microsoft は今後のインシデントを1時間未満で解決することを目指していると報じました。[6] Microsoft は、社内メモの全文や影響を受けたユーザーの総数を公表していません。[5]

## Microsoft 365 のサービスヘルス監視

Microsoft 365 の管理者は、Microsoft 365 管理センター（admin.microsoft.com）内のサービスヘルスページで、ある問題が既知のサービスインシデントであるかどうかを確認できます。[2] Microsoft のドキュメントによると、Service Support 管理者または Helpdesk 管理者のロールが割り当てられたアカウントは、管理センターでサービスヘルスの更新情報を直接確認できます。[2]

障害中に Microsoft 365 管理センターへサインインできない場合、Microsoft はユーザーと管理者に対し、既知のサインインの問題について公開の Microsoft サービスステータスページを確認し、特定の事象に関する更新情報については X の @MSFT365status をフォローするよう案内しています。[2]

## よくある質問

### 2026年11月12日の Microsoft 365 障害時に、Outlook、Teams、Copilot が同時に影響を受けたのはなぜですか？

Microsoft の2026年11月20日付 Post Incident Report の公開写し（EX1550543/MO1550821）によると、潜在していた Windows の欠陥により、メンテナンスの重なり、Teams トラフィックの移行、北米のピーク時負荷が重なった際に Exchange Online のネットワークゲートウェイサーバーが機能不全に陥りました。その結果、Exchange Online と、Teams、Copilot、SharePoint、OneDrive などの Microsoft 365 サービスの依存機能が影響を受けました。 [4]

### Microsoft 365 の障害状況はどこで確認できますか？

管理者は Microsoft 365 管理センター（admin.microsoft.com）のサービスヘルスページを確認できます。管理センターにサインインできない場合、Microsoft は公開のサービスステータスページまたは X の @MSFT365status を確認するよう推奨しています。 [2]

### 2026年11月に報じられた Microsoft 365 の「Code Red」とは何ですか？

ロイターは2026年11月24日、社内メモを引用して、Microsoft が11月12日から13日にかけての Exchange Online 障害の後、障害の予防、診断、復旧速度の改善を目的とした最優先のエンジニアリング取り組みとして「Code Red」を宣言したと報じました。社内メモの全文は公表されていません。 [5][6][7]

### Microsoft の2026年11月20日付 Post Incident Report に記載された長期的な是正策は何ですか？

報告書の公開写しには、2026年第4四半期（CY26 Q4）および2027年第1四半期（CY27 Q1）のエンジニアリング施策が記載されています。内容は、ネットワークゲートウェイの処理能力プールのワークロード別分離、Teams のフェイルオーバーの影響地域への限定、リージョン間トラフィックの連鎖障害の修正、ピーク負荷テストの拡充などです。 [4]

## 引用できる文

- Microsoft の2026年11月20日付 Post Incident Report の公開写し（EX1550543/MO1550821）は、Exchange Online のゲートウェイサーバーに潜在していた Windows の欠陥が、Exchange Online および依存する Microsoft 365 サービスに影響した2026年11月12日の障害を引き起こしたと記載しています。 [4]
- Microsoft は、顧客への実質的な影響が2026年11月13日午後4時10分に終了したことを確認し、2026年11月14日午前4時15分に最終的なインシデント更新を発表しました。 [4]
- ロイターは2026年11月24日、社内メモを引用して、障害の後に Microsoft が「Code Red」を宣言したと報じました。社内メモの全文と影響を受けたユーザーの総数は、Microsoft により公表されていません。 [5][6][7]
- Microsoft 365 の管理者は、Microsoft 365 管理センター（admin.microsoft.com）のサービスヘルスページ、公開サービスステータスページ、または X の @MSFT365status で既知のサービスインシデントを監視できます。 [2]

## 出典

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (閲覧 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (閲覧 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (閲覧 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). 公開 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (閲覧 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. 公開 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (閲覧 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. 公開 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (閲覧 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). 公開 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (閲覧 2026-11-25; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Microsoft 365." 版 dea52361, 2026-11-25. https://mimirwiki.com/ja/wiki/microsoft-365

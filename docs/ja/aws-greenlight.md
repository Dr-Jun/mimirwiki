---
title: "AWS Greenlight"
subtitle: "業務ルールを検証済みの外部ポリシーに変換してAIエージェントを制御するAWSの自動推論サービス"
canonical_url: https://mimirwiki.com/ja/wiki/aws-greenlight
language: ja
page_class: entity
revision_sha256: 264927d0986f88dc872eef41e8dcf407e09d9474a1417659de5b5b58f189454e
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/ja/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/ja/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/ja/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> 2026年12月1日の AWS re:Invent でプレビュー版が発表された AWS Greenlight は、自然言語や文書化された手順を形式論理に変換し、ポリシー有効化前に Dogwood analyzer を用いてセッション内で起こり得るすべてのツール呼び出し順序を探索・検証する。記述された例のみを確認する単体テストとは異なり、ルールが Verified、Not verified（反例トレース付き）、または Inconclusive のいずれかを判定して報告し、過去の呼び出しログを再生して適用時の影響を事前確認できる。一般提供（GA）の時期やプレビュー後の提供範囲は未発表である。

AWS Greenlight（公式ドキュメント上の表記は AWS Greenlight for Agents）は、文書化された業務ルールをAIエージェントが実行できるツール呼び出しを制御する外部ポリシーへと変換する、Amazon Web Services（AWS）の自動推論サービスである。

**別名:** AWS Greenlight for Agents

## 主要な事実

- **提供元:** Amazon Web Services (AWS) [1]
- **プレビュー公開:** 2026年12月1日 (AWS re:Invent) [1]
- **中核技術:** 自動推論 / 形式論理 (Dogwood analyzer) [5]
- **検証結果:** Verified、Not verified (トレース付き)、または Inconclusive [5]
- **ステータス (2026-12-02時点):** AWS サービス規約に基づくプレビュー版 (時点 2026-12-02) [5]

## ファクトシート

- **サービス名:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **提供元:** Amazon Web Services (AWS) [1]
- **発表日:** 2026年12月1日 [1]
- **リリース段階:** プレビュー (変更される可能性あり) [5]
- **検証エンジン:** Dogwood analyzer (形式論理ソルバー) [6]
- **適用方式:** 外部の決定論的ツール呼び出しポリシー [3]
- **関連AWS技術:** IAM Access Analyzer と同系統の自動推論技術 [5]
- **初期検討企業:** Accenture、Datadog、Delta、PwC、Salesforce、ServiceNow [3]

## AWS Greenlight の概要と2026年12月のプレビュー発表

AWS Greenlight（AWS Greenlight for Agents）は、2026年12月1日に AWS re:Invent の会期中に Amazon Web Services からプレビュー版として発表された。[1][2][3] AWS は本サービスを自律型AIエージェント向けの外部の決定論的制御レイヤーと位置づけており、IAM Access Analyzer などのシステムでAWSが10年にわたり使用してきた形式自動推論技術を適用している。[3][5]

Amazon は発表に際して、社内に形式手法の専門家を置かずに自律型エージェントへ業務上の境界を強制する手段として AWS Greenlight の活用を検討している組織として、Accenture、Datadog、Delta Air Lines、PwC、Salesforce、ServiceNow の名を挙げた。[3]

## AWS Greenlight によるルール変換とエージェントポリシーの検証方法

各組織が文書化された手順や自然言語の業務ルールを AWS Greenlight に提供すると、同サービスはそれらをAIエージェントのツール呼び出しを制御する実行可能なポリシーへと変換する。[5] 有効化する前に、Greenlight はそれらのポリシーを形式論理へ変換し、セッション内で起こり得るすべてのツール呼び出し順序に対してソルバーを実行して、意図したルールに違反する経路がないかを検証する。[5]

AWS が示した返金の例では、500.00ドルを超える返金にマネージャーの承認を必須とする社内ルールがある場合、Greenlight は承認ツール呼び出しが行われるまで高額な返金を拒否するポリシーを生成し、過去の呼び出し履歴を再生してどの履歴呼び出しがブロックされていたかを示したうえで、セッション内のどの呼び出し順序でも承認を回避できないことを検証する。[5]

## Dogwood analyzer の判定結果と文書化された制限事項

AWS Greenlight ユーザーガイドによると、ポリシーの検証はポリシーセット、生成されたツールスキーマ、およびプラットフォームによる呼び出し記録方法に関する前提条件を用いて Dogwood analyzer が実行する。[6] 各チェックは前提条件とともに明示的なステータスを返し、Verified、Verified assuming（ツールの戻り値の挙動を直接検査できない場合）、Verified not replayed、Holds only for these spellings（完全一致文字列またはパターンルールの場合）、Not verified（反例となる呼び出しトレースを返却）、または Inconclusive のいずれかが報告される。[5][6]

AWS はポリシー分析、権限チェック、ネットワークチェックに関する制限事項を個別に文書化しており、完全一致文字列ルールは同じ値の別表記を自動的には網羅しないこと、および外部ツール呼び出しの戻り値内部のロジックを Greenlight は直接検査できないことを明記している。[6]

## AWS Greenlight のプレビュー状況と未確認事項

AWS Greenlight for Agents は AWS サービス規約に基づくプレビュー版として提供されており、仕様が変更される可能性がある。[5]

2026年12月2日時点で、AWS は一般提供（GA）の開始日、プレビュー後の料金体系や対応プラットフォームの拡張範囲、導入企業における本番環境でのコンプライアンス実績の独立した測定結果を公表していない。[1][5][7]

## よくある質問

### AWS Greenlight は自然言語の業務ルールをAIエージェントにどのように適用しますか。

AWS Greenlight は文書化または自然言語で記述された業務ルールをエージェントのツール呼び出しを制御する形式ポリシーに変換し、過去の呼び出しログを再生して影響を事前確認したうえで、適用前に形式論理検証によって起こり得るすべての呼び出し順序を検査します。 [5]

### AWS Greenlight の Dogwood analyzer とは何ですか。

Dogwood analyzer は AWS Greenlight の自動推論エンジンであり、ポリシーセット、ツールスキーマ、プラットフォームの記録前提条件を読み込んで、Verified、Not verified（反例トレース付き）、Inconclusive などのステータスを返します。 [5][6]

### AWS が公式文書で挙げている AWS Greenlight の制限事項は何ですか。

AWS は、外部ツール呼び出しが内部で実際に返す値を Greenlight が直接確認できないこと、完全一致文字列またはパターンポリシーは指定された表記に対してのみ成立すること、およびプレビュー機能は変更される可能性があることを記載しています。 [5][6]

### AWS Greenlight は一般提供（GA）されていますか。

いいえ。2026年12月2日時点で、AWS Greenlight for Agents は AWS サービス規約に基づくプレビュー公開の段階にあり、一般提供日は発表されていません。 [1][5]

## 引用できる文

- AWS は2026年12月1日の AWS re:Invent において、AWS Greenlight for Agents のプレビュー版を発表した。 [1][2][3]
- AWS Greenlight は業務ルールをAIエージェントのツール呼び出しを制御する外部ポリシーに変換し、形式論理を用いた自動推論で検証する。 [3][5]
- AWS Greenlight は Dogwood analyzer を使用し、明示的な前提条件を付記したうえで Verified、反例トレース付きの Not verified、または Inconclusive などのステータスを返す。 [5][6]
- AWS Greenlight はポリシーを有効化する前に過去の呼び出しログを再生し、過去のどの操作がブロックされていたかを表示できる。 [5]
- Amazon は AWS Greenlight の活用を検討している企業として、Accenture、Datadog、Delta Air Lines、PwC、Salesforce、ServiceNow を挙げた。 [3]

## 年表

- 2026-12-01: AWS が AWS re:Invent で AWS Greenlight for Agents のプレビュー公開を発表し、ユーザードキュメントと制限事項を公開した。 [1][2][3][5]

## 出典

1. AWS Greenlight Preview Announcement. Amazon Web Services. 公開 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (閲覧 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. 公開 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (閲覧 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). 公開 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (閲覧 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (閲覧 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (閲覧 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (閲覧 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (閲覧 2026-12-02; tier 3: official site)

## このページを引用する

Mimirwiki. "AWS Greenlight." 版 264927d0, 2026-12-02. https://mimirwiki.com/ja/wiki/aws-greenlight

---
title: "Google Antigravity CLI"
subtitle: "SkillsとMCPを活用し、ソフトウェア開発作業をコーディングエージェントに委ねるためのGoogleのコマンドラインインターフェース（`agy`）"
canonical_url: https://mimirwiki.com/ja/wiki/google-antigravity-cli
language: ja
page_class: entity
revision_sha256: a53e0b01b3bd33d0edc6f2cb93a482064d72154ad52ca457bd6618a9ea1fda79
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/ja/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/ja/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/ja/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLIは、Google Cloud連携とともにGoogle Antigravityの開発エコシステムを構成し、ターミナルでのコーディング作業、カスタムSkills、仕様駆動型のエージェントワークフローに対応する。2026年11月26日、ユーザーがGitHub Issue #1890を作成し、`agy acp --agent`でカスタムエージェントを呼び出すと、v1.5.17でのGeminiの利用枠消費量がv1.5.16の約4倍になったと報告した。メンテナーはカスタムエージェントには高い消費率が設定されていると説明したが、全アカウントと全モデルに共通する固定倍率は公表されていない。

Google Antigravity CLI（`agy`）は、Googleのコーディングエージェント基盤であるAntigravityのコマンドラインインターフェースである。開発者は、定められた手順に沿ったソフトウェア開発ワークフローを実行し、再利用可能なSkillsやModel Context Protocol（MCP）による連携をターミナルから直接利用できる。

**別名:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## 主要な事実

- **開発元とエコシステム:** Google（Google Antigravityプラットフォーム、Google Cloud Codelabs） (時点 2026-11-29) [7]
- **CLIの実行ファイルとリポジトリ:** `agy`（`github.com/google-antigravity/antigravity-cli`） (時点 2026-11-29) [1]
- **主なワークフロー機能:** ターミナルで動作するコーディングエージェント、再利用可能なSkills、仕様駆動開発、Model Context Protocol（MCP）ツール (時点 2026-11-29) [5]
- **2026年11月の利用枠に関する議論:** GitHub Issue #1890（2026年11月26日作成）で、v1.5.17とv1.5.16におけるカスタムエージェントの利用枠消費量を比較 (時点 2026-11-29) [1]

## ファクトシート

- **製品名:** Google Antigravity CLI（`agy`） [1]
- **開発元:** Google [7]
- **分類:** AIコーディングエージェント用コマンドラインインターフェース [2]
- **拡張機能:** Antigravity Skills、Model Context Protocol（MCP）、カスタムエージェント [4]
- **公式サイト:** antigravity.google [7]

## 概要とGoogle Antigravityプラットフォームでの役割

**Google Antigravity CLI**（`agy`）は、AIエージェントを活用する開発プラットフォーム**Google Antigravity**（`antigravity.google`）のターミナル用インターフェースである。開発者はコマンドライン上で、コーディングやデバッグ、プロジェクトの作業手順をAIエージェントに委ねられる [2][3][7]。

Googleは公式の**Google Codelabs**で、CLIの基本的な使い方を扱う教材（*Accelerating Development with Antigravity CLI*、*Hands-on with Antigravity CLI*）と、Google Cloudでの利用開始を案内する教材（*Get Started with Antigravity on Google Cloud*）を公開している [2][3][6]。

## Skills、MCP連携、仕様駆動開発

GoogleのCodelabsでは、Antigravity CLIで作業を組み立てるための3つの主要な構成パターンを紹介している [4][5]。 - **Antigravity Skills**：チームが作成する再利用可能な指示のまとまり。リポジトリが異なっても、エージェントが一貫した作業手順、規約、検証手順に従えるようにする [4]。 - **Model Context Protocol（MCP）**：ターミナルで動作するエージェントが外部の開発ツールやコンテキスト情報源を利用するための、構造化された連携の仕組み [5]。 - **仕様駆動開発（Spec-Driven Development）**：仕様書、Skills、MCPツールを組み合わせた複数段階のターミナルワークフロー。エージェントの実行が想定した手順に沿うようにする [5]。

## 2026年11月のカスタムエージェントの利用枠消費に関する議論（Issue #1890）

**2026年11月26日**、ある開発者は `google-antigravity/antigravity-cli` に **GitHub Issue #1890** を作成した。件名は「`[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16`」（1.5.17では1.5.16と比べ、同コマンドでトークン当たりのGemini利用枠消費量が4倍になる）だった [1]。

公式リポジトリのスレッドで、プロジェクトのメンテナーは、`--agent` で呼び出したカスタムエージェントには、デフォルトのエージェントより高い利用枠消費率が設定されていると説明した [1]。報告された**約4倍**という値は、特定のユーザーが自身のテスト条件で `1.5.17` と `1.5.16` を比較したときの観測値である。全アカウントと全モデルに共通する倍率として公式に公表された値ではない [1]。

## 確認できる範囲と未公表の利用枠ルール

2026年11月29日現在、GitHub Issue #1890でのメンテナーの回答により、カスタムエージェントに高い利用枠消費率が設定されていることは確認できる。全アカウントと全モデルに共通する固定倍率、各利用区分に適用されるルールの詳細、カスタムエージェントの利用枠算定方法を見直す予定時期を示した公式資料は公表されていない [1]。

## よくある質問

### Google Antigravity CLIとは何か。

Google Antigravity CLI（コマンド名 `agy`）は、ターミナルからAntigravityのコーディングエージェントにソフトウェア開発作業を委ねるための、Googleのコマンドラインインターフェースである。再利用可能なSkills、MCPツール、Google Cloudのワークフローに対応する。 [2][4][5][6][7]

### Antigravity CLIでは、デフォルトのエージェントとカスタムエージェントで利用枠の消費率はどう異なるか。

2026年11月26日に作成されたGitHub Issue #1890では、ユーザーがv1.5.17でのGeminiの利用枠消費量がv1.5.16の約4倍になったと報告した。これに対し、リポジトリのメンテナーは、カスタムエージェントにはデフォルトのエージェントより高い消費率が設定されていると説明した。 [1]

### 「利用枠を4倍消費する」という数値は、Antigravity CLIの全ユーザーに適用される公式の固定倍率か。

いいえ。4倍という値は、あるユーザーが自身のテスト条件でv1.5.17とv1.5.16を比較したバグ報告に基づく。全アカウントと全モデルに共通する固定倍率は、公式には公表されていない。 [1]

### Antigravity CLIを学ぶための公式チュートリアルには何があるか。

Google Codelabsでは、Antigravity CLIの基本、ターミナルでの実践的な操作、Antigravity Skillsの作成、SkillsとMCPを使った仕様駆動型のワークフロー、Google Cloudでの利用開始を扱う公式チュートリアルを公開している。 [2][3][4][5][6]

## 引用できる文

- Google Antigravity CLI（`agy`）は、ターミナルでコーディングエージェントを利用するためのGoogleのツールであり、公式のGoogle Codelabsとantigravity.googleに解説がある。 [2][3][6][7]
- Antigravity CLIでは、再利用可能なSkillsの作成や、Model Context Protocol（MCP）ツールと連携する仕様駆動型のエージェントワークフローの実行が可能である。 [4][5]
- 2026年11月26日、google-antigravity/antigravity-cliのGitHub Issue #1890で、`agy acp --agent <custom-agent>` を実行した際に、v1.5.17でのトークン当たりのGemini利用枠消費量がv1.5.16の約4倍になったと報告された。 [1]
- Issue #1890でメンテナーは、カスタムエージェントには高い利用枠消費率が設定されていると説明した。全アカウントと全モデルに共通する固定倍率は確認されていない。 [1]

## 年表

- 2026-11-26: google-antigravity/antigravity-cliにGitHub Issue #1890が作成され、カスタムエージェント（`agy acp --agent`）のGemini利用枠消費量がv1.5.16に比べてv1.5.17で増えたと報告された。 [1]

## 出典

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). 公開 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (閲覧 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (閲覧 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (閲覧 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (閲覧 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (閲覧 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (閲覧 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (閲覧 2026-11-29; tier 3: official site)

## このページを引用する

Mimirwiki. "Google Antigravity CLI." 版 a53e0b01, 2026-11-29. https://mimirwiki.com/ja/wiki/google-antigravity-cli

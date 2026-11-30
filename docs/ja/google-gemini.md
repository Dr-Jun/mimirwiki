---
title: "Google Gemini"
subtitle: "GoogleとGoogle DeepMindが展開するネイティブマルチモーダルAIモデル群、開発者向けAPI基盤、一般ユーザー向けアプリのエコシステム"
canonical_url: https://mimirwiki.com/ja/wiki/google-gemini
language: ja
page_class: entity
revision_sha256: b0285bbd1a69357c2642adbe90c01b1c951dbd7145027df8570a29bcd36c8eec
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ja/wiki/google-gemini.md
  txt: https://mimirwiki.com/ja/wiki/google-gemini.txt
  json: https://mimirwiki.com/ja/wiki/google-gemini.json
  jsonld: https://mimirwiki.com/ja/wiki/google-gemini.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gemini
  ko: https://mimirwiki.com/ko/wiki/google-gemini
  zh: https://mimirwiki.com/zh/wiki/google-gemini
  es: https://mimirwiki.com/es/wiki/google-gemini
  de: https://mimirwiki.com/de/wiki/google-gemini
  fr: https://mimirwiki.com/fr/wiki/google-gemini
  pt: https://mimirwiki.com/pt/wiki/google-gemini
  ru: https://mimirwiki.com/ru/wiki/google-gemini
  it: https://mimirwiki.com/it/wiki/google-gemini
  hi: https://mimirwiki.com/hi/wiki/google-gemini
  ar: https://mimirwiki.com/ar/wiki/google-gemini
---

# Google Gemini

> Google Geminiは、Google DeepMindが開発したネイティブマルチモーダルAIモデル群とその関連製品の総称で、個人向けのGoogle One AIプラン、法人向けのGoogle Workspace、開発者向けのGoogle AI StudioとGemini Developer APIに展開されている。2026年11月時点で、Gemini 4の4モデル（Carbon、Neon、Argon、Hydrogen）は100万トークンのコンテキストに対応する。Googleは法人導入も拡大しており、同年11月24日にはゴールデンステートとの提携拡大を発表した。

Google Geminiは、Google DeepMindとAlphabet Inc.が開発した、ネイティブマルチモーダルAIの基盤モデルとアシスタントアプリの主力シリーズである。2023年12月にGemini 1.0が初めて公開され、その後Gemini 1.5、2.5、3、さらに化学元素名を冠したGemini 4世代（`gemini-4-carbon`、`gemini-4-neon`、`gemini-4-argon`、`gemini-4-hydrogen`）へと拡充された。Geminiは、ユーザー数が5億人を超えるGoogleの全15製品（うち7製品は20億人超）に加え、Google AI Studio、Gemini Developer API、Google CloudのGemini Enterprise Agent Platformにも使われている。

**別名:** Google Gemini, Google DeepMind, Gemini 4 Carbon, Gemini 4 Neon, マルチモーダルAI, Google AI Studio

## 主要な事実

- **開発元・親会社:** Google DeepMind / Alphabet Inc.（CIK 0001652044、Nasdaq: GOOGL、GOOG） [1]
- **製品への導入規模:** ユーザー数5億人以上のGoogle全15製品に導入（うち7製品は20億人以上） [1]
- **Gemini 4の主力モデル:** Gemini 4 Carbon、Gemini 4 Neon、Gemini 4 Argon、Gemini 4 Hydrogen（コンテキスト100万トークン、最大出力6万4,000／100万トークン） [3]
- **Gemini 3／4の特化型モデル:** Gemini 3.8 Flash／Live／TTS、Nano Banana 2.1（画像）、Gemini Omni Flash（15秒の動画）、Genie 4（24 fpsの仮想世界） [3]
- **個人向けサブスクリプション:** Google AI Plus（400 GB、Hydrogen）、Google AI Pro（5 TB、Neon）、Google AI Ultra（20 TB以上、Carbon） [2]

## ファクトシート

- **開発元:** Google DeepMind（Alphabet Inc.） [1]
- **初公開:** 2023年12月（Gemini 1.0の技術報告書は2023年12月19日提出） [7]
- **現行世代:** Gemini 4（Carbon、Neon、Argon、Hydrogen）および特化型のGemini 3.8／Omni／Genie 4 [3]
- **対応モダリティ:** 入力はテキスト、画像、音声、動画、PDF。出力はテキスト、音声、画像、動画、インタラクティブな仮想世界 [3]
- **コンテキストと最大出力:** コンテキストウィンドウは100万トークン、最大出力は6万4,000／100万トークン（Gemini 4シリーズ） [3]
- **CarbonとArgonのAPI料金:** 2026年11月30日まで、100万トークンあたり入力2.00ドル、出力10.00ドル、キャッシュ0.10ドル。2026年12月1日からは順に4ドル、20ドル、0.20ドル [4]
- **APIの利用ティア:** 無料、Tier 1（上限250ドル）、Tier 2（上限2,000ドル）、Tier 3（上限2万～10万ドル以上） [5]
- **直近10分間の支出上限:** Tier 1は10分あたり10ドル、Tier 2とTier 3は10分あたり200ドル [5]
- **個人向けGoogle Oneプラン:** Google AI Plus（400 GB）、Google AI Pro（5 TB）、Google AI Ultra（20 TB以上、150か国以上で提供） [2]
- **開発者向けプラットフォーム:** Google AI Studio、Gemini Developer API、Gemini Enterprise Agent Platform、Google Antigravity [2]

## Gemini 1.0からGemini 4への進化とAlphabet傘下での導入規模

Google DeepMindは2023年12月、画像、音声、動画、テキストを当初からまとめて学習したモデル群として、Geminiのアーキテクチャを発表した（`arXiv:2312.11805`、2023年12月19日提出）。[7] 2024年3月に公開したGemini 1.5（`arXiv:2403.05530`、2024年3月8日提出）では、数百万トークンに及ぶ長いコンテキストで、複数のモダリティにまたがる情報を理解できるようになった。[8] 2025年7月には、思考トークン、高度な推論、次世代のエージェント機能を統合したGemini 2.5（`arXiv:2507.06261`、2025年7月7日提出）が続いた。その後のGemini 3世代は、Alphabet Inc.が2026年2月5日に提出した2025会計年度の年次報告書（Form 10-K）で取り上げられた。[1][9]

Alphabet Inc.が米国証券取引委員会（SEC）に提出したForm 10-Kによると、Geminiモデルは、ユーザー数が5億人を超えるGoogleの全15製品（うち7製品は20億人超）のほか、Gemini EnterpriseやGemini for Google Workspaceなどの法人向けサービスにも組み込まれている。[1] 2026年11月までに、Google DeepMindはGemini 4シリーズで最先端モデルの公開ペースを速め、従来の規模別の名称から、化学元素にちなんだ名称（`Carbon`、`Neon`、`Argon`、`Hydrogen`）に切り替えた。[3][10]

## Gemini 4とGemini 3の特化型モデル一覧

Gemini Developer APIとGoogle AI Studioの現行カタログには、主力のGemini 4シリーズに加え、Gemini 3.xの特化型モデルやインタラクティブメディア向けのエンドポイントが掲載されている。Gemini 4シリーズの各モデルは、100万トークンのコンテキストウィンドウ、6万4,000／100万トークンの最大出力に対応し、テキスト、画像、音声、動画、PDFをネイティブに扱う。[3]

| モデル名 | APIエンドポイントコード | モデルの位置づけと主な用途 |
| --- | --- | --- |
| Gemini 4 Carbon | `gemini-4-carbon` | 最も高性能な最先端の推論モデル。複数回の検証と思考トークンを使い、高度なソフトウェア開発、サイバーセキュリティ防御、難度の高い数学・科学の課題、100万トークンに及ぶ長い出力の生成に対応 |
| Gemini 4 Neon | `gemini-4-neon` | 最先端の性能を備え、ソフトウェア開発、複数のモダリティを扱う知的作業、科学分野のワークフローで、タスクを開始から完了まで迅速に処理できるよう最適化 |
| Gemini 4 Argon | `gemini-4-argon` | Gemini 4の性能を備えた効率重視の最先端推論モデル。Carbonより応答が速く、1ターンあたりのトークン消費量が少ない |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | 日常的なコーディング、高スループットのタスク、AIエージェントが実行するワークフロー向けの高速で費用効率の高いGemini 4モデル |
| Gemini 3.8 Flash | `gemini-3.8-flash` | ソフトウェア開発や自律的な業務ワークフローに対応する、前世代のFlash安定版 |
| Gemini 3.8 LiveおよびExtended Thinking | `gemini-3.8-live` / `gemini-3.8-live-extended-thinking` | Live API向けの低遅延音声エージェントモデル。標準版と、バックグラウンドでより高度な推論を行う版がある |
| Gemini 3.8 Flash TTSおよびFlash-Lite TTS | `gemini-3.8-flash-tts` / `gemini-3.8-flash-lite-tts` | スタジオ品質および大量処理向けの音声合成モデル。表現豊かな演技、声の設計、声の再現に対応 |
| Nano Banana 2.1 / 2 / Pro | `gemini-nano-banana-2.1` / `gemini-3.1-flash-image` / `gemini-3-pro-image` | ネイティブな画像生成・編集モデル。文字表現、複数ターンにわたる一貫性、大量の画像制作に最適化 |
| Gemini Omni Flash | `gemini-omni-flash` (`gemini-omni-1.2-flash`) | 音声付きの最長15秒の動画を生成・編集するモデル。キーフレーム補間、動画の延長、登場人物の一貫性維持に対応 |
| Genie 4 | `genie-4` | 操作可能な24 fpsの仮想環境を、同期した48 kHzステレオ音声とともにWebRTCおよびWebSocketで配信するリアルタイムのインタラクティブ世界モデル |
| Gemini Decision 1 | `gemini-decision-1` | Decisions APIで提供される高スループットの意思決定モデル。Tier 3では最大で毎分1万5,000リクエスト（RPM）、毎分1,000万トークン（TPM）に対応 |

カタログでは、`gemini-3.6-flash`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3.5-transcribe`（発話単位の言語検出と話者分離に対応する低遅延の音声文字起こし）、`gemini-3.5-live-translate-preview`（70以上の言語に対応するリアルタイム音声翻訳）も安定版エンドポイントとして引き続き提供されている。[3]

## Gemini Developer APIの料金、利用ティア、レート制限

Gemini Developer APIには、一部のモデルを対象とする無料ティアと、顧客データをモデルの学習に使用しない有料ティアがある。無料ティアで送信したコンテンツは、Google製品の改善に使われる場合がある。[4] `gemini-4-carbon`と`gemini-4-argon`は、いずれも無料ティアでは利用できない。これらのモデルが処理するトークンはすべて課金対象であり、内部の思考トークンのほか、Google検索によるグラウンディングの使用時に処理されるツールのシステム指示や関数宣言も含まれる。このグラウンディングには、有料ティアで月5,000件の無料検索リクエスト枠があり、プロジェクトのデフォルト割り当ては1日1,500件である。[4][5]

Googleは`gemini-4-carbon`と`gemini-4-argon`の両方について、2026年11月30日まで提供開始時の特別料金を適用し、2026年12月1日に標準料金へ移行する。[4]

- **入力料金（有料ティア）**：2026年11月30日までは100万トークンあたり2.00ドル、2026年12月1日からは4.00ドル。[4]
- **出力料金（思考トークンを含む）**：2026年11月30日までは100万トークンあたり10.00ドル、2026年12月1日からは20.00ドル。[4]
- **コンテキストキャッシュ料金（暗黙的キャッシュのみ）**：2026年11月30日までは100万トークンあたり0.10ドル、2026年12月1日からは0.20ドル。CarbonとArgonは明示的キャッシュに対応していない。[4]

Gemini APIのレート制限はAPIキー単位ではなく、Google Cloudのプロジェクト単位で適用される。1日あたりのリクエスト数（RPD）の割り当ては、太平洋時間の午前0時にリセットされる。[5] RPM、TPM、RPDの割り当てに加え、GoogleはプロジェクトのGoogle Cloudでの累積支払い実績に応じて、直近10分間の支出額に上限を設けている。上限に達すると`429 RESOURCE_EXHAUSTED`が返される。[5]

| 利用ティア | 適用条件 | 月間請求額の上限 | 直近10分間の支出上限 | Gemini Omni Flash（RPM／RPD） | Genie 4（同時セッション数／RPD） | Gemini Decision 1（RPM／TPM／RPD） |
| --- | --- | --- | --- | --- | --- | --- |
| 無料 | 有効なプロジェクトまたは無料トライアル | 該当なし | 該当なし | 非対応 | 非対応 | 200／5万／1万 |
| Tier 1 | 有効な請求先アカウントの紐付け | 250ドル | 10分あたり10ドル | 8／40 | 2／50 | 1,500／100万／5万 |
| Tier 2 | 累積支出100ドル以上、かつ初回支払いから3日経過 | 2,000ドル | 10分あたり200ドル | 16／200 | 5／250 | 5,000／400万／無制限 |
| Tier 3 | 累積支出1,000ドル以上、かつ初回支払いから30日経過 | 2万～10万ドル以上 | 10分あたり200ドル | 40／2,000 | 10／1,000 | 1万5,000／1,000万／無制限 |

Interactions APIで`genie-4`を利用する場合、セッション中のリアルタイム制御メッセージ（`user_action`とセッション途中の`input`イベント）は、個別のRPMやRPDとしてカウントされない。Genie 4はBatch API、Flex推論、Priority推論には対応していない。[5] Google AI Studioの提供対象外の地域にいる開発者も、Google CloudのGemini Enterprise Agent Platformを通じてGeminiモデルを利用できる。[6]

## Google OneのAIプランとGoogle Workspaceとの連携

Googleは、一般ユーザー、クリエイター、個人開発者向けに、Geminiの機能とGoogle Oneのクラウドストレージを組み合わせた3段階のサブスクリプションを提供している。いずれも、本人に加えて最大5人の家族と共有できる。[2]

1. **Google AI Plus（ストレージ400 GB）**：Gemini 4 Hydrogen、Deep Research、GeminiのTasks、Chromeの自動ブラウジング、Gemini Notebook、Gmailの文章校正、AndroidおよびiOSのGmail Live（米国のみ）を利用できる。[2] 2. **Google AI Pro（ストレージ5 TB）**：Geminiの利用枠が4倍になり、Geminiアプリ、Google Antigravity、Google AI StudioでGemini 4 Neonを利用できる。さらに、Google Colabのコンピューティングユニットが月200単位、Google Developer Program経由のGoogle Cloudクレジットが月10ドル分付与される。Android StudioでのAIエージェント支援の拡充、Google ドキュメントとGoogle スプレッドシートのGeminiおよびDocs Live（米国のみ）、Google Flowでの動画制作、YouTube Premium Lite（個人向け）、Google Health Premium、Google Home Premium Standard（30日間のイベント履歴、月額10ドル相当）も含まれる。[2] 学生資格の確認を受けた学生は、Google AI Proを1年間無料で利用するか、通常版のYouTube Premiumとのセットを月額8.99ドルで利用できる。[2] 3. **Google AI Ultra（ストレージ20 TBから、150か国以上で提供）**：利用上限はAI Proの5倍で、GeminiアプリとGoogle検索のAIモードでGemini 4 Carbonを利用できる。Project Genieによるインタラクティブな仮想世界のリアルタイム生成、Google Colabのコンピューティングユニット月2,000単位、Google Cloudクレジット月40ドル分、YouTube Premiumのファミリープラン（100か国以上）、Google Health Premium、Google Home Premium Advanced（24時間365日のイベント履歴と説明、月額20ドル相当）も含まれる。[2]

Geminiのアプリ群では、Deep Researchが数百のウェブサイトをリアルタイムで自動的に閲覧し、収集した情報を数ページの調査レポートにまとめる。GeminiのTasksは、複数の手順を伴うウェブ上の作業をユーザーに代わってバックグラウンドで実行する。[2]

## Google Geminiの法人導入とゴールデンステートとの提携

Googleは、Google WorkspaceのAIツール（Gemini、Gemini Notebook、Studioによる自動化、カスタムエージェントなど）と、Google CloudのGemini Enterprise Agent Platformを通じて、企業や組織に**Google Gemini**を提供している。[1][12]

**2026年11月24日**、Googleは**ゴールデンステート**との提携拡大を発表した。Google Geminiは、NBAのゴールデンステート・ウォリアーズ、2026年のWNBA王者ゴールデンステート・バルキリーズ、および**チェイス・センター**の**公式AIアシスタントパートナー**および**公式生成AI・企業向けLLMパートナー**に就任した。Googleは2019年からチェイス・センターの創設パートナーを務めている。[11] Googleによると、提携にはチェイス・センターの大型映像スクリーンで試合当日に利用できるインタラクティブ機能、自宅から観戦するファン向けのデジタルチャネル、事業運営とバスケットボール部門の業務に使うカスタムAIエージェントを構築するための法人向けGeminiの社内導入が含まれる。[11] **2026年11月30日**時点で、各機能の提供開始日、導入効果の測定結果、ゴールデンステートが使用する具体的なGeminiモデルは、発表では明らかにされていない。[11]

## よくある質問

### Gemini 4 Carbon、Neon、Argon、Hydrogenの違いは何ですか？

Gemini 4の4モデルはいずれも、100万トークンのコンテキストウィンドウ、6万4,000／100万トークンの最大出力、テキスト、画像、音声、動画、PDFの入力に対応する。Gemini 4 CarbonはGoogleの最先端の推論モデルの中で最も高性能で、複数回の検証と思考トークンを使い、ソフトウェア開発、サイバーセキュリティ、科学分野の特に難しい課題に対応する。Gemini 4 Neonは最先端の性能を備え、タスクを開始から完了まで迅速に処理できるよう最適化されている。Gemini 4 Argonは効率重視の最先端推論モデルで、Carbonに比べて1ターンあたりのトークン消費量と応答時間を抑える。Gemini 4 Hydrogenは、日常的なコーディングや大量の処理を伴うAIエージェントのワークフロー向けに設計された、高速で費用効率の高いモデルである。 [3]

### Gemini Developer APIでGemini 4 CarbonとGemini 4 Argonを使う場合、料金はいくらですか？

Gemini 4 CarbonとGemini 4 Argonはいずれも無料ティアの対象外である。有料ティアでは両モデルに同じ特別料金が適用され、2026年11月30日までは100万トークンあたり入力2.00ドル、出力10.00ドル（思考トークンを含む）、暗黙的にキャッシュされたトークンは0.10ドルである。2026年12月1日からは標準料金に移行し、両モデルとも100万トークンあたり順に4.00ドル、20.00ドル、0.20ドルとなる。 [4]

### Gemini 4 CarbonとGemini 4 Neonは、Google OneのどのAIプランで利用できますか？

Google AI Plus（ストレージ400 GB）にはGemini 4 Hydrogenが含まれる。Google AI Pro（ストレージ5 TB）では、Geminiアプリ、Google Antigravity、Google AI StudioでGemini 4 Neonを利用できるほか、Colabのコンピューティングユニットが月200単位、Google Cloudクレジットが月10ドル分付与される。Google AI Ultra（ストレージ20 TBから）では、GeminiアプリとGoogle検索のAIモードでGemini 4 Carbonを利用できる。利用上限はAI Proの5倍で、Project Genieのインタラクティブな仮想世界、Colabのコンピューティングユニット月2,000単位、Google Cloudクレジット月40ドル分、YouTube Premiumのファミリープランも含まれる。 [2]

### Gemini APIの利用ティアと支出額に基づくレート制限は、どのように適用されますか？

Gemini APIはGoogle Cloudのプロジェクト単位でRPM、TPM、RPDを制限し、RPDは太平洋時間の午前0時にリセットされる。これに加え、直近10分間の支出額にも上限がある。請求先アカウントを紐付けるとTier 1（月250ドル、10分あたり10ドルの上限）を利用できる。Google Cloudで累積100ドルを支出し、初回支払いから3日が経過するとTier 2（月2,000ドル、10分あたり200ドルの上限）、累積1,000ドルを支出し、初回支払いから30日が経過するとTier 3（月2万～10万ドル以上、10分あたり200ドルの上限）を利用できる。 [5]

### 2026年11月に発表されたゴールデンステートとの提携では、Google Geminiはどのように使われますか？

2026年11月24日に発表されたゴールデンステート・ウォリアーズ、バルキリーズ、チェイス・センターとの提携では、Google Geminiが大型映像スクリーンのインタラクティブ機能やファン向けのデジタル体験を支える。ゴールデンステートは法人向けGeminiも導入し、事業運営とバスケットボール部門の業務に使うカスタムAIエージェントを構築する。発表では、使用する具体的なGeminiモデルは明らかにされていない。 [11]

## 引用できる文

- Alphabet Inc.が2026年2月に提出した2025会計年度のForm 10-Kによると、Geminiモデルは、ユーザー数が5億人を超えるGoogleの全15製品に組み込まれており、そのうち7製品は20億人を超えるユーザーを抱える。 [1]
- Gemini 4シリーズには4つの主要エンドポイント（gemini-4-carbon、gemini-4-neon、gemini-4-argon、gemini-4-hydrogen）がある。いずれも100万トークンのコンテキストウィンドウ、6万4,000／100万トークンの最大出力、テキスト、画像、音声、動画、PDFの入力に対応する。 [3]
- Gemini Developer APIでは、Gemini 4 CarbonとGemini 4 Argonは無料ティアで利用できない。2026年11月30日までは100万トークンあたり入力2.00ドル、出力10.00ドル（思考トークンを含む）、暗黙的にキャッシュされたトークンは0.10ドルで、2026年12月1日に順に4.00ドル、20.00ドル、0.20ドルへ倍増する。 [4]
- Googleの特化型APIには、Genie 4（操作可能な24 fpsのインタラクティブな仮想世界を48 kHzステレオ音声付きでWebRTC／WebSocket経由で配信）、Gemini Omni Flash（音声付きの最長15秒の動画を生成・編集）、Nano Banana 2.1（画像生成）、Gemini Decision 1がある。 [3][5]
- Gemini Developer APIでは、直近10分間の支出上限がTier 1で10ドル（月間上限250ドル）、Tier 2で200ドル（月間上限2,000ドル、累積支出100ドル以上が条件）、Tier 3で200ドル（月間上限2万～10万ドル以上、累積支出1,000ドル以上と30日の経過が条件）に設定されている。 [5]
- Google Oneの個人向けAIプランは、Gemini 4のモデルごとに対応している。Google AI Plus（400 GB）ではGemini 4 Hydrogen、Google AI Pro（5 TB、Colabコンピューティングユニット200単位、月10ドル分のCloudクレジット）ではGemini 4 Neon、Google AI Ultra（20 TB以上、Colabコンピューティングユニット2,000単位、月40ドル分のCloudクレジット）ではGemini 4 CarbonとProject Genieを利用できる。 [2]
- 2026年11月24日、Googleはゴールデンステートとの提携を拡大し、Google Geminiはウォリアーズ、バルキリーズ、チェイス・センターの公式AIアシスタントパートナーおよび公式生成AI・企業向けLLMパートナーに就任した。 [11]

## 年表

- 2023-12-19: Google DeepMindがGemini 1.0の技術報告書（arXiv:2312.11805）を提出し、ネイティブマルチモーダルのモデル群を発表した。 [7]
- 2024-03-08: Google DeepMindがGemini 1.5の技術報告書（arXiv:2403.05530）を提出し、数百万トークンのコンテキストにわたって複数のモダリティの情報を理解できることを示した。 [8]
- 2025-07-07: Google DeepMindがGemini 2.5の技術報告書（arXiv:2507.06261）を提出し、思考トークンとAIエージェントの推論機能を進展させた。 [9]
- 2026-02-05: Alphabet Inc.が2025会計年度のForm 10-Kで、Geminiがユーザー数5億人以上のGoogle全15製品に使われており、うち7製品は20億人以上のユーザーを抱えると報告した。 [1]
- 2026-11-18: Google DeepMindがGoogle AI StudioとGoogle Antigravityで、Gemini 4 NeonをGemini 4 Carbon、Argon、Hydrogenとともに公開した。 [10]
- 2026-11-24: Googleがゴールデンステートとの提携を拡大し、Geminiはウォリアーズ、バルキリーズ、チェイス・センターの公式AIアシスタントおよび企業向けLLMのパートナーに就任した。 [11]

## 出典

1. Alphabet Inc. Form 10-K for the Fiscal Year Ended December 31, 2025 (CIK 0001652044). U.S. Securities and Exchange Commission (EDGAR). 公開 2026-02-05. https://www.sec.gov/Archives/edgar/data/1652044/000165204426000018/goog-20251231.htm (閲覧 2026-11-30; tier 1: government or public registry)
2. Google AI plans with Cloud Storage - Google One. Google. https://one.google.com/about/google-ai-plans/ (閲覧 2026-11-30; tier 3: official site)
3. Models - Gemini API | Google AI Studio. Google. https://aistudio.google.com/docs/models?auto_signin=false (閲覧 2026-11-30; tier 3: official site)
4. Gemini Developer API pricing - Gemini API | Google AI Studio. Google. https://aistudio.google.com/docs/pricing?auto_signin=false (閲覧 2026-11-30; tier 3: official site)
5. Rate limits - Gemini API | Google AI Studio. Google. https://aistudio.google.com/docs/rate-limits?auto_signin=false (閲覧 2026-11-30; tier 3: official site)
6. Available regions for Google AI Studio and Gemini API. Google. https://aistudio.google.com/docs/available-regions?auto_signin=false (閲覧 2026-11-30; tier 3: official site)
7. Gemini: A Family of Highly Capable Multimodal Models (arXiv:2312.11805). arXiv / Gemini Team Google. 公開 2023-12-19. https://arxiv.org/abs/2312.11805 (閲覧 2026-11-30; tier 2: academic or news)
8. Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context (arXiv:2403.05530). arXiv / Gemini Team Google. 公開 2024-03-08. https://arxiv.org/abs/2403.05530 (閲覧 2026-11-30; tier 2: academic or news)
9. Gemini 2.5: Pushing the Frontier with Advanced Reasoning, Multimodality, Long Context, and Next Generation Agentic Capabilities (arXiv:2507.06261). arXiv / Google DeepMind. 公開 2025-07-07. https://arxiv.org/abs/2507.06261 (閲覧 2026-11-30; tier 2: academic or news)
10. Introducing Gemini 4 Neon. Google. 公開 2026-11-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/ (閲覧 2026-11-30; tier 3: official site)
11. Google Gemini partnership with Golden State. Google. 公開 2026-11-24. https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/ (閲覧 2026-11-30; tier 3: official site)
12. AI Tools for Business | Google Workspace. Google. https://workspace.google.com/solutions/ai/ (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "Google Gemini." 版 b0285bbd, 2026-11-30. https://mimirwiki.com/ja/wiki/google-gemini

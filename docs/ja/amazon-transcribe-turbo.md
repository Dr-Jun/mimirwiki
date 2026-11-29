---
title: "Amazon Transcribe Turbo"
subtitle: "バッチ、ストリーミング、音声エージェントのワークロード向けにパブリックプレビューされた、AWSの次世代音声認識モデル"
canonical_url: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
language: ja
page_class: entity
revision_sha256: 27120511287ffd2a16b3e18284fabb4075ecf75d506a59b8ca0e071eaf989ad1
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> 2026年11月25日に米国東部（オハイオ）リージョンでパブリックプレビューとして提供が始まった Amazon Transcribe Turbo は、バッチとストリーミングの両方で文字起こし精度と音声エージェントの応答性の向上を目指す。AWSは、バッチ処理でポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語の単語誤りが約16%、中国語、日本語、韓国語の文字誤りが約6%減少したと報告している。ストリーミングのプレビューでは、英語と5つの欧州言語向けにセマンティック・ターンテイキングとランタイムASRヒントが追加された。

Amazon Transcribe Turbo は、Amazon Web Services（AWS）の Amazon Transcribe 内で提供される次世代の自動音声認識（ASR）モデルであり、2026年11月25日にパブリックプレビューとして発表された。コンタクトセンター、音声自動応答（IVR）、会話型音声エージェントのワークロードを対象とする。

**別名:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## 主要な事実

- **提供元とサービス:** Amazon Web Services（AWS）、Amazon Transcribe の一部 (時点 2026-11-29) [1]
- **パブリックプレビューの日付とリージョン:** 2026年11月25日、米国東部（オハイオ）リージョン（バッチ処理の英語は、ほとんどのAWSリージョンですでに一般提供） (時点 2026-11-29) [2]
- **バッチとストリーミングのプレビュー対応言語:** バッチでは、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語、中国語、日本語、韓国語が追加される。ストリーミングでは、英語、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語が対象となる (時点 2026-11-29) [2]
- **音声エージェント向けストリーミング機能:** セマンティック・ターンテイキングとランタイムASRヒント（インラインのカスタム語彙） (時点 2026-11-29) [2]

## ファクトシート

- **製品名:** Amazon Transcribe Turbo [1]
- **開発元:** Amazon Web Services（AWS） [1]
- **親サービス:** Amazon Transcribe [3]
- **リリース状況:** パブリックプレビュー（2026年11月25日、米国東部オハイオ）、バッチ処理の英語はほとんどのリージョンで一般提供 [2]
- **主な用途:** コンタクトセンター、IVRシステム、リアルタイム音声エージェント [2]

## Amazon Transcribe 内での概要

**Amazon Transcribe Turbo** は、AWSのマネージド型自動音声認識（ASR）サービスである **Amazon Transcribe** の次世代音声テキスト変換モデルであり、音声ファイルやライブ音声ストリームをテキストに変換する [1][3][7]。2026年11月25日に米国東部（オハイオ）のAWSリージョンでパブリックプレビューとして発表された Turbo は、コンタクトセンター、音声自動応答（IVR）のパイプライン、AI音声エージェント向けに設計されている [1][2]。

Amazon Transcribe 全体のアーキテクチャの中で、開発者は非同期の **バッチ文字起こし**（保存された音声ファイルの処理）と、リアルタイムの **ストリーミング文字起こし**（HTTP/2またはWebSocket接続によるライブ音声の送信）を選択できる。利用料金は、Amazon Transcribe の従量課金モデルに従って請求される [3][4][6][7]。

## バッチとストリーミングの言語対応と報告された精度

2026年11月25日のパブリックプレビュー発表にあたり、AWSはバッチとストリーミングのモードごとに、言語対応範囲と報告された精度向上を分けて示した [2][5]：

| モード | プレビュー時の言語対応 | 従来の本番モデルと比較したAWS報告の精度向上 |
| --- | --- | --- |
| **バッチ文字起こし** | 英語（ほとんどのAWSリージョンで Turbo はすでに一般提供）。プレビューでは、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語、中国語、日本語、韓国語が追加 | ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語で単語誤りが約**16%**減少。中国語、日本語、韓国語で文字誤りが約**6%**減少 [2] |
| **ストリーミング文字起こし** | 英語、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語 | 英語で単語誤りが約**14%**減少。ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語で単語誤りが約**11%**減少 [2] |

バッチモードとストリーミングモードの両方について、AWSは Turbo が電話番号、日付、数値などの、話し言葉から書き言葉へ変換すべき要素を標準的な書式で整形すると述べている [2]。プレビュー発表時点では、**韓国語** は初期のストリーミングプレビューの言語セットではなく、バッチプレビューの対象に含まれている [2][5]。

## 音声エージェント向け機能：セマンティック・ターンテイキングとランタイムASRヒント

リアルタイムのストリーミング音声エージェント向けに、Amazon Transcribe Turbo は標準のストリーミング文字起こしに加えて、2つの専用機能を導入している [1][2][4]： - **セマンティック・ターンテイキング**：固定の無音タイムアウトだけに頼るのではなく、話された内容と話し方に基づいて、発話者が話し終えたタイミングを音声エージェントが検出できるようにする [1][2]。 - **ランタイムASRヒント**：クライアントアプリケーションが対話の各ターンでインラインのカスタム語彙と会話の文脈を渡せるようにし、想定される名前、コード、ドメイン用語に対して認識器が動的に適応できるようにする [2]。

## リージョンでの提供状況、料金の文脈、未確認事項

バッチ処理の英語版 Turbo はほとんどのAWSリージョンですでに一般提供されているが、多言語のバッチおよびストリーミングの Turbo 機能のパブリックプレビューは、2026年11月25日に **米国東部（オハイオ）** で開始された。一般的な Amazon Transcribe の料金と機能の提供状況は、AWSのサービス料金表と言語別の対応表に記載されている [2][5][6]。

2026年11月29日時点で、AWSのパブリックプレビュー発表では、プレビュー機能の一般提供（GA）の日程、Turbo のストリーミングを韓国語や追加言語へ拡大する時期、AWS社内の比較を超える第三者による独立したベンチマーク精度の測定結果は、確認されていない [1][2]。

## よくある質問

### Amazon Transcribe Turbo のパブリックプレビューにおいて、バッチモードとストリーミングモードで言語対応はどう異なりますか？

2026年11月25日のパブリックプレビュー開始時点では、バッチの Turbo は英語（ほとんどのAWSリージョンですでに一般提供）に加え、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語、中国語、日本語、韓国語に対応しています。ストリーミングの Turbo プレビューは、英語、ポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語に対応しているため、韓国語は当初バッチモードでのみ対応しています。 [2][5]

### AWSは Amazon Transcribe Turbo でどのような精度向上を報告していますか？

従来の本番モデルと比較して、AWSはバッチ文字起こしでポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語の単語誤りが約16%、中国語、日本語、韓国語の文字誤りが約6%減少したと報告しています。ストリーミングについては、英語で単語誤りが約14%、5つの欧州言語で約11%減少したとしています。 [2]

### Amazon Transcribe Turbo はストリーミング用にどのような新しい音声エージェント機能を追加しますか？

Turbo は、無音だけでなく意味と話し方に基づいて話者の発話終了を検出する「セマンティック・ターンテイキング」と、アプリケーションがインラインのカスタム語彙とターン単位の文脈を注入できる「ランタイムASRヒント」を追加します。 [1][2]

### Amazon Transcribe Turbo のパブリックプレビューはどこで利用できますか？

パブリックプレビューは2026年11月25日に AWS の米国東部（オハイオ）リージョンで開始されました。バッチ処理の英語版 Turbo は、ほとんどのAWSリージョンですでに一般提供されています。 [2]

## 引用できる文

- 2026年11月25日、AWSは米国東部（オハイオ）リージョンで、バッチおよびストリーミング文字起こし向けの Amazon Transcribe Turbo をパブリックプレビューとして発表した。 [1][2]
- AWSは、バッチの Amazon Transcribe Turbo がポルトガル語、フランス語、イタリア語、ドイツ語、スペイン語、アラビア語で単語誤りを約16%、中国語、日本語、韓国語で文字誤りを約6%減らし、ストリーミングでは英語で単語誤りを約14%、5つの欧州言語で約11%減らすと報告している。 [2]
- Amazon Transcribe Turbo のストリーミングは、音声エージェント向けにセマンティック・ターンテイキングとインラインのカスタム語彙を伴うランタイムASRヒントを導入する。 [1][2][4]
- Amazon Transcribe は、文書化された言語別機能と従量課金制の料金体系を備えた、マネージド型のバッチおよびリアルタイムのストリーミング音声テキスト変換サービスを提供している。 [3][5][6][7]

## 年表

- 2026-11-25: AWSは、米国東部（オハイオ）で Amazon Transcribe Turbo をパブリックプレビューとして開始した。多言語のバッチおよびストリーミングの改善、セマンティック・ターンテイキング、ランタイムASRヒントを含む。 [1][2]

## 出典

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). 公開 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (閲覧 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. 公開 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (閲覧 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (閲覧 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (閲覧 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (閲覧 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (閲覧 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (閲覧 2026-11-29; tier 3: official site)

## このページを引用する

Mimirwiki. "Amazon Transcribe Turbo." 版 27120511, 2026-11-29. https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo

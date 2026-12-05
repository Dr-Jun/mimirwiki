---
title: "MAI-Transcribe-2.5"
subtitle: "Microsoft AIが自社開発した多言語音声文字起こしモデル"
canonical_url: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
language: ja
page_class: entity
revision_sha256: 7e50b57ddab13c65b97ffacd2a03591105991c9a4fafc8fc398d70becb3230ae
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5は、Microsoft AIが自社開発した多言語自動音声認識（ASR）モデルで、MAI-Transcribe-2の後継にあたる。2026年12月1日付のモデルカードによると、65言語に対応し、言語の自動識別、話者分離、単語単位のタイムスタンプ、最大1万語のキーワード優先認識を備える。Microsoftの21言語ベンチマークにおける平均単語誤り率（WER）は7.45%だった。OpenRouterは2026年12月3日にAPIを音声1時間あたり0.10米ドルで公開し、対応言語数を60と記載した。

MAI-Transcribe-2.5は、Microsoft AIがMAI-Transcribe-2の後継として自社開発した多言語自動音声認識（ASR）モデルである。

**別名:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## 主要な事実

- **開発元:** Microsoft AI [1]
- **モデルカードの日付:** 2026年12月1日 [1]
- **OpenRouterでの提供開始:** 2026年12月3日（音声1時間あたり0.10米ドル） [2]
- **対応言語数:** 65（モデルカード）／60（OpenRouterの掲載情報） [1]
- **21言語での平均単語誤り率（WER）:** 7.45%（MAI-Transcribe-2は9.50%） [1]
- **キーワード優先認識の登録上限:** 最大1万語 [1]

## ファクトシート

- **分類:** 音声文字起こし（ASR）AIモデル [1]
- **前身モデル:** MAI-Transcribe-2 [1]
- **主な機能:** 話者分離、単語単位のタイムスタンプ、Verbatim／Cleanの文字起こし形式 [2]
- **21言語での平均順位:** 1.05位（Microsoft社内ベンチマーク） [1]
- **長時間音声の処理速度:** 推論速度が最大10倍（モデルカード） [1]
- **モデルの重みの公開状況:** 非公開（API提供モデル） [2]

## 概要と主な機能

MAI-Transcribe-2.5は、Microsoft AIが自社開発した独自の音声文字起こし（STT）モデルである。字幕作成、会議の文字起こし、アクセシビリティ支援ツール、通話分析、コンテンツ制作工程、音声エージェントなどの用途を想定している。[1] 2026年12月1日付のモデルカードによると、評価対象の全言語でMAI-Transcribe-2より誤り率が低く、長時間音声では推論速度が最大10倍になった。[1]

主な機能には、複数の言語を含む録音での言語の自動識別、精度を改善した話者分離（発話を話者ごとに区別してラベルを付ける処理）、単語単位のタイムスタンプ、Verbatim（逐語）とClean（整文）の文字起こし形式の切り替えがある。キーワード優先認識では、製品カタログや顧客一覧に含まれる名称、臨床分野の専門用語など、分野固有の語句を最大1万語まで登録できる。[1][2]

## 認識精度のベンチマークと評価条件

モデルカードに掲載されたMicrosoft AIの21言語の認識精度ベンチマークで、MAI-Transcribe-2.5の平均順位は1.05位、平均単語誤り率（WER、参照文の単語数に対する置換・削除・挿入の合計件数の割合）は7.45%だった。MAI-Transcribe-2の平均WERは9.50%で、誤りはこれに比べて約22%減少した。[1]

Hugging FaceとArtificial Analysisによる独立したASR評価ガイドは、WERや話者分離の評価結果が、テスト用データセット、音声の条件、テキストの正規化、分野固有の語彙に大きく左右されると指摘している。[4][5] 2026年12月4日時点で、Microsoftの社内ベンチマークの数値は開発元自身が公表したものであり、第三者の独立したリーダーボードでは、Microsoft独自の21言語ベンチマークとは別に評価が行われている。[1][6]

## APIでの利用と対応言語数の相違

2026年12月3日、MAI-Transcribe 2.5は、モデルID microsoft/mai-transcribe-2.5でOpenRouterから利用可能になった。掲載価格は音声1時間あたり0.10米ドルである。[2][3] OpenRouterでは、verbose_jsonとtimestamp_granularitiesで区間単位と単語単位のタイムスタンプを要求し、provider.options.azure.diarization.enabledで話者分離を有効にできる。provider.options.azure.phraseList.phrasesではフレーズリストを指定でき、transcribeStyleではVerbatimまたはCleanの出力形式を選択できる。[2]

対応言語数の記載は提供元によって異なる。Microsoftの公式モデルカード（2026年12月1日更新）には65言語、OpenRouterのモデルページには60言語と記載されている。[1][2] モデルのアーキテクチャの詳細、パラメーター数、学習データセットの構成は公開されていない。[1]

## 用途と非公開の技術情報

Microsoft AIは、MAI-Transcribe-2.5を、動画の字幕作成、会議の議事録作成、アクセシビリティ支援ツール、顧客サポートの通話分析、音声エージェントのリアルタイム処理やバッチ処理といった本番環境での利用に向けたモデルと位置付けている。[1][2] 複数の言語が混在する発話での言語の切り替え（コードスイッチング）に対応し、最大1万語のフレーズリストを利用できる。これらの機能は、企業で使われる固有の用語を正確に認識することを目的としている。[1][2]

2026年12月4日時点で、Microsoftはモデルの重み、パラメーター数、学習コーパスの詳細を公開していない。OpenRouterには音声1時間あたり0.10米ドルと掲載されているが、Azure Foundryで直接利用する場合の料金区分は公表されていない。[1][2]

## よくある質問

### MAI-Transcribe-2.5は何言語に対応しているか？

Microsoft AIの2026年12月1日付のモデルカードには、言語の自動識別を備え、65言語に対応すると記載されている。OpenRouterの掲載情報では60言語とされている。 [1][2]

### MAI-Transcribe-2.5の認識精度はMAI-Transcribe-2と比べてどうか？

Microsoft AIの21言語ベンチマークで、MAI-Transcribe-2.5の平均WERは7.45%だった。MAI-Transcribe-2の9.50%に比べ、誤りは約22%減少した。 [1]

### APIの料金はいくらで、話者分離やキーワード優先認識はどう設定するか？

OpenRouterの掲載価格は音声1時間あたり0.10米ドルである。provider.options.azureのパラメーターで、話者分離、最大1万語のフレーズリスト、VerbatimまたはCleanの文字起こし形式を指定できる。 [2]

### MAI-Transcribe-2.5の重みやアーキテクチャの仕様は公開されているか？

公開されていない。2026年12月4日時点で、MAI-Transcribe-2.5はAPIで提供される独自モデルであり、Microsoft AIは重み、パラメーター数、学習データセットの構成を公開していない。 [1][2]

## 引用できる文

- Microsoft AIの2026年12月1日付のモデルカードによると、MAI-Transcribe-2.5は65言語に対応し、話者分離、単語単位のタイムスタンプ、最大1万語のキーワード優先認識を備える。 [1]
- Microsoftの21言語ベンチマークで、MAI-Transcribe-2.5の平均WERは7.45%、平均順位は1.05位だった。平均WERが9.50%だったMAI-Transcribe-2に比べ、誤りは約22%減少した。 [1]
- OpenRouterは2026年12月3日にmicrosoft/mai-transcribe-2.5を音声1時間あたり0.10米ドルで掲載し、対応言語数を60と記載した。Microsoftのモデルカードでは65言語とされている。 [1][2]
- Hugging FaceとArtificial Analysisによる独立したASR評価ガイドは、WERと話者分離の精度がデータセットや評価手法によって大きく異なると指摘している。 [4][5]

## 年表

- 2026-12-01: Microsoft AIがMAI-Transcribe-2.5のモデルカードを更新し、65言語への対応と平均WERが7.45%であることを記載した。 [1]
- 2026-12-03: OpenRouterがmicrosoft/mai-transcribe-2.5を音声1時間あたり0.10米ドルで掲載し、Azureプロバイダーの設定オプションを案内した。 [2][3]

## 出典

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. 公開 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (閲覧 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. 公開 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (閲覧 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. 公開 2026-12-03. https://openrouter.ai/microsoft/ (閲覧 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. 公開 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (閲覧 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. 公開 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (閲覧 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. 公開 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (閲覧 2026-12-04; tier 2: academic or news)

## このページを引用する

Mimirwiki. "MAI-Transcribe-2.5." 版 7e50b57d, 2026-12-04. https://mimirwiki.com/ja/wiki/mai-transcribe-2-5

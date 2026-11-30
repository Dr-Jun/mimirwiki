---
title: "DeepL Aure v2"
subtitle: "提供開始時の6言語でDeepL Voiceを支えるエンドツーエンドのリアルタイム音声間翻訳モデル"
canonical_url: https://mimirwiki.com/ja/wiki/deepl-aure-v2
language: ja
page_class: entity
revision_sha256: 0cd35c619baf6723e5cf63e5c7d723c1085fa1dfc9e8bb551b08913056d97eae
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/ja/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/ja/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/ja/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> Aure v2は、文字起こし、テキスト翻訳、音声合成の3段階を単一の音声間翻訳モデルに統合した。強化学習により、翻訳音声の出力を始めるのに十分な文脈がそろった時点を判断する。2026年11月26日に英語、ドイツ語、フランス語、スペイン語、日本語、韓国語で提供が始まり、DeepL Voice for Online Meetings、DeepL Voice for In-Person Conversations、DeepL Voice APIで自動的に有効になる。

DeepL Aure v2は、DeepLが2026年11月26日に東京で開催したUnmute Summitで公開した、エンドツーエンドのリアルタイム音声間翻訳モデルである。DeepL Voice製品とDeepL API for Voiceに採用されている。

**別名:** Aure v2, DeepL Voice Aure v2

## 主要な事実

- **公開日:** 2026年11月26日（東京、Unmute Summit） (時点 2026-11-30) [1]
- **提供開始時の対応言語（Aure v2）:** 英語、ドイツ語、フランス語、スペイン語、日本語、韓国語の6言語（入力・出力ともに対応） (時点 2026-11-30) [1]
- **アーキテクチャ:** 強化学習で最適化した単一ステップのエンドツーエンド音声間翻訳モデル (時点 2026-11-30) [1]
- **社内ベンチマークでの遅延:** 遅延の中央値はAure比で50%減（DeepLの2026年11月の試験では、単語単位の遅延の中央値は3.3秒） (時点 2026-11-30) [3]

## ファクトシート

- **開発元:** DeepL SE（2017年設立、CEOはJarek Kutylowski、CTOはSebastian Enderlein） [1]
- **公開日:** 2026年11月26日（Aure v1は2026年11月11日公開） [1]
- **モデルの種類:** エンドツーエンドのリアルタイム音声間翻訳モデル [1]
- **Aure v2の対応言語:** 英語、ドイツ語、フランス語、スペイン語、日本語、韓国語（入力言語を明示的に選択する必要がある） [3]
- **対応製品:** DeepL Voice for Online Meetings、DeepL Voice for In-Person Conversations、DeepL Voice API [1]
- **企業向けセキュリティ:** ISO 27001、SOC 2 Type II、GDPR。セッションデータはメモリ内で一時的に処理し、モデルの学習には使用しない。 [1]

## DeepL Aure v2のエンドツーエンド構成と翻訳音声の出力タイミングの最適化

**DeepL Aure v2**は、DeepLが**2026年11月26日**に東京で初開催したUnmute Summitで発表したモデルで、同年**11月11日**に公開された初代音声モデル**Aure**を発展させたものである [1][2]。11月11日公開のAureは、話者の声の特徴を固定せず、声の調子、感情、強調、話す速さに合わせて翻訳音声を随時調整することに重点を置いていた。Aure v2は、音声の文字起こし、テキスト翻訳、テキストからの音声合成という従来の3段階の処理を、単一の**エンドツーエンドの音声間翻訳**アーキテクチャに統合した [1][2]。

同時通訳では、文法的な文脈が十分にそろった時点を判断する必要がある。これは、ドイツ語や日本語のように動詞が文末に置かれる言語で特に重要となる。DeepLは、訳が正確で、かつ出力を早く始められる場合に報酬を与える**強化学習**でAure v2を訓練した [1]。DeepLによると、これにより話者固有の声の特徴と表現力を保ちながら、Aureに比べて翻訳遅延の中央値を**50%**短縮できる [1][3]。

## DeepL Aure v2の提供開始時の対応言語とDeepL Voice全体の対応範囲

DeepLは、**Aure v2**、**Aure（v1）**、**DeepL Voice**プラットフォーム全体で対応する言語の範囲を区別している [3][4]。 - **Aure v2（提供開始時は6言語）**：**英語、ドイツ語、フランス語、スペイン語、日本語、韓国語**に対応する [1][3]。入力音声と翻訳音声の両方がこの6言語のいずれかである必要がある。Aure v2は言語の自動検出にまだ対応していないため、入力言語は明示的に選択する必要がある [3]。 - **Aure（v1、出力は8言語）**：DeepL Voiceが音声入力に対応するどの言語からでも、英語、ドイツ語、スペイン語、フランス語、イタリア語、日本語、ポルトガル語、韓国語の8言語に音声で翻訳できる [2][3]。 - **DeepL Voiceプラットフォーム全体**：Microsoft Teams、Zoom Meetings、Google Meet、対面会話向けのiOS・Android・ウェブアプリ、およびWebSocketベースの**DeepL Voice API**を通じて、30言語の音声間翻訳と40を超える言語のリアルタイム字幕を提供する。APIはJSONまたはMessagePackによるストリーミング、発話中の用語、リアルタイムの用語集に対応する。Aure v2の対応範囲外の言語ペアでは、DeepLの従来の音声モデルに自動で切り替わる [3][4][5][6]。

対応する言語ペアでは、DeepL Voice for Online Meetings、DeepL Voice for In-Person Conversations、DeepL Voice APIで、追加設定なしでAure v2が自動的に有効になる [1][3]。

## DeepL Aure v2の社内ベンチマーク、プライバシー保護、利用状況

DeepLは2026年11月の**社内調査**で、**10の言語ペアにわたる実際の発話の1分間録音**と、人が確認した文字起こしを用いた。試験には**公開APIを使用し、アプリケーション側の処理負荷を含めなかった**。DeepLの報告では、Aure v2はAureに比べて翻訳遅延の中央値を**50%**短縮した。翻訳された単語の半数は**3.3秒**以内に聞こえ、1分間連続で処理した際の遅延の増加は**0.1秒**だった。また、同社独自のTQE指標で評価した競合6システムを上回り、英語から日本語への翻訳ではGoogle Gemini 3.5 Live Translateより**誤りが32%少なかった** [1][3]。DeepLは、実際の会話では結果が異なる可能性があると明記している [1][3]。

DeepLによると、2026年第3四半期のDeepL Voiceの総利用量は前年同期の**8倍超**となった。翻訳された会議の総時間はおよそ7倍となり、日本では7倍超、韓国では5倍だった [1]。企業向けのプライバシー保護について、DeepLは、音声データ、文字起こし、翻訳をメモリ内で一時的に処理し、保持設定に従ってセッション終了時に削除するとしている。これらのデータは転送中に暗号化され、DeepLのモデル学習には使われない。同社は**ISO 27001**と**SOC 2 Type II**の認証を取得している [1][3][4]。

## DeepL Aure v2の評価範囲と未公表の情報

現時点でAure v2の遅延と誤り率に関する比較はすべて、DeepLが2026年11月に実施した自社ベンチマークに基づく。このベンチマークは、1分間の録音を公開APIで処理し、利用者向けアプリケーションの処理負荷を含めずに測定したものである [1][3]。**2026年11月30日**時点で、韓国語のリアルタイム会話における遅延と精度の独立した第三者による測定結果、会議アプリの処理全体に伴う追加負荷の数値、Aure v2の対応言語の追加や言語自動検出の具体的な提供日は公表されていない [1][3]。

## よくある質問

### DeepL Aure v2は提供開始時にどの言語に対応していますか？

2026年11月26日の提供開始時点では、英語、ドイツ語、フランス語、スペイン語、日本語、韓国語の6言語に対応しています。入力音声と翻訳音声の両方がこの6言語のいずれかである必要があり、入力言語は明示的に選択する必要があります。 [1][3]

### DeepL Aure v2の対応言語はDeepL Voice全体の対応言語とどう違いますか？

DeepL Voice全体では30言語の音声間翻訳と40を超える言語のリアルタイム字幕を提供しています。Aure v2は対応する6言語の範囲内で使われます。範囲外の言語ペアでは、出力8言語に対応するAureまたはDeepLの従来の音声モデルが自動的に使われます。 [3][4]

### どの製品でDeepL Aure v2を使えますか？

DeepL Voice for Online Meetings（Microsoft Teams、Zoom、Google Meet）、DeepL Voice for In-Person Conversations（iOS、Android、ウェブ）、WebSocketベースのDeepL Voice APIで、追加設定なしで自動的に有効になります。 [1][4][5][6]

### DeepLは利用者の声のプロファイルを保存したり、会議の音声を学習に使ったりしますか？

いいえ。DeepLによると、AureとAure v2は、セッション中にメモリ内で翻訳音声を話者の声に随時合わせ、声のプロファイルを恒久的に保存しません。通話終了時にセッションデータを削除し、法人顧客の音声や文字起こしをモデルの学習に使用しないとしています。 [1][3][4]

## 引用できる文

- DeepLは2026年11月26日、東京のUnmute Summitで、強化学習で訓練し、音声を直接翻訳音声に変換するエンドツーエンドモデルAure v2を公開した。 [1]
- 提供開始時のDeepL Aure v2は、入力・出力ともに英語、ドイツ語、フランス語、スペイン語、日本語、韓国語の6言語に対応し、入力言語を明示的に選択する必要がある。 [1][3]
- DeepLが2026年11月に10の言語ペアの1分間録音を用いて実施した社内APIベンチマークでは、Aure v2の翻訳遅延の中央値はAure比で50%減の3.3秒となり、英語から日本語への翻訳の誤りはGoogle Gemini 3.5 Live Translateより32%少なかった。 [1][3]
- Aure v2は、対応言語について、DeepL Voice for Online Meetings、DeepL Voice for In-Person Conversations、WebSocketベースのDeepL Voice APIで自動的に有効になる。 [1][6]

## 年表

- 2026-11-11: DeepLが、話者の表現を反映するAI音声翻訳モデルAureを発表。当初は韓国語を含む8言語への音声出力に対応した。 [2]
- 2026-11-26: DeepLが東京のUnmute Summitで、6言語に対応するエンドツーエンドの音声間翻訳モデルAure v2を公開。 [1]

## 出典

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. 公開 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (閲覧 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. 公開 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (閲覧 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (閲覧 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (閲覧 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (閲覧 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "DeepL Aure v2." 版 0cd35c61, 2026-11-30. https://mimirwiki.com/ja/wiki/deepl-aure-v2

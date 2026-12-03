---
title: "Gemini 4 Live"
subtitle: "Google DeepMindのリアルタイム音声・マルチモーダルAIモデル"
canonical_url: https://mimirwiki.com/ja/wiki/gemini-4-live
language: ja
page_class: entity
revision_sha256: ba3105abcc2a3eac18d7313b784722a55afa08a16ab06fbbf18188465c4fdc16
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/ja/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/ja/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/ja/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> Gemini 4 Liveは、Google DeepMindが2026年12月2日に別モデルのGemini 4 Live Translateと同時に公開したリアルタイムの音声対話・マルチモーダルAIモデルである。Googleによると、応答音声が出始めるまでの時間は0.39秒で、推論レベルの調整、プロアクティブな動画分析、2,000種類を超えるプリセット音声に対応する。提供先はGoogle AI Studio、Gemini Live API、Geminiアプリ、Search Live、Antigravityである。

Gemini 4 Liveは、GoogleとGoogle DeepMindが2026年12月2日にGemini 4 Audioファミリーの一部として発表した、リアルタイムの音声対話に対応するマルチモーダルAIモデルである。音声から音声へ翻訳する別モデルのGemini 4 Live Translateと同時に発表された。音声、画像、動画、テキストをストリーミングで処理し、低遅延で音声応答を返す。Googleによると、応答音声が出始めるまでの時間は0.39秒で、Gemini 3.8 Liveと比べて3倍以上高速化した。さらに、調整可能な推論レベル、プロアクティブ動画機能、開発者向けの2,000種類を超えるプリセット音声が追加された。両モデルは生成音声に人間の耳では知覚できないSynthIDの電子透かしを埋め込み、一般向け製品や開発者向けプレビューAPIで順次提供されている。

**別名:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## 主要な事実

- **発表日:** 2026-12-02 [1]
- **応答音声が出始めるまでの時間:** 0.39秒（Googleのベンチマーク） (時点 2026-12-03) [1]
- **コンテキストウィンドウ:** 入力は最大128Kトークン、出力は最大64Kトークン (時点 2026-12-03) [2]
- **Tau Voice v2スコア:** 推論レベル「高」で79.6%（従来は65.1%） (時点 2026-12-03) [1]
- **開発者向けプリセット音声:** 2,000種類以上 (時点 2026-12-03) [1]

## ファクトシート

- **開発元:** Google DeepMind [2]
- **モデルファミリー:** Gemini 4 Audio（LiveとLive Translate） [2]
- **基盤モデルと拡張機能:** Gemini 3 ProにGemini 4 Hydrogenの機能を追加 [2]
- **リアルタイム入力の種類:** 音声、画像、動画、テキスト [2]
- **出力の種類:** 音声とテキスト（音声にはSynthIDの電子透かしを埋め込み） (時点 2026-12-03) [1]
- **APIの通信方式:** ステートフルなWebSocket（WSS）、PCM音声は入力16 kHz、出力24 kHz [3]
- **知識のカットオフ:** 2025年1月 [2]
- **関連モデル:** Gemini 4 Live Translate（70以上の言語に対応、入力は音声のみ） [2]
- **提供先:** Geminiアプリ、Search Live、Antigravity、AI Studio、Gemini Live API (時点 2026-12-03) [2]

## Gemini 4 Liveの概要とモデル構成

Gemini 4 Liveは、[Google Gemini](https://mimirwiki.com/ja/wiki/google-gemini)シリーズに属するGoogle DeepMindのリアルタイム音声対話モデルである。翻訳モデルのGemini 4 Live Translateとともに、**Gemini 4 Audio**という共通のモデルカードにまとめられている。[1][2] Gemini 4 Liveは2026年12月2日に発表されたGemini 3.8 Liveの後継モデルで、Gemini 4 Live TranslateはGemini 3.5 Live Translateの後継モデルである。[1]

Google DeepMindのモデルカードによると、Gemini 4 Audioの各モデルは主にGemini 3 Proをベースとし、Gemini 4 Hydrogenの機能で拡張されている。知識のカットオフは2025年1月である。[2] Gemini 4 Liveは最大128Kトークンのコンテキストウィンドウ内で音声、画像、動画、テキストを受け付け、最大64Kトークンの音声およびテキストを生成する。[2] Gemini Live APIのセッションは、状態を保持するWebSocket（`WSS`）接続上で動作する。入力には16 kHzの16ビット・リトルエンディアンの生PCM音声、毎秒最大1フレームのJPEG画像、テキストを受け付け、出力には24 kHzの16ビット・リトルエンディアンの生PCM音声を返す。[3]

## Gemini 4 Liveの応答遅延、推論、音声、プロアクティブ動画機能

Gemini 4 Liveは、音声対話で応答が始まるまでの待ち時間を短縮するよう設計されている。Googleは2026年12月2日の発表で、応答音声が出始めるまでの時間が、Gemini 3.8 Liveの1秒超からGemini 4 Liveでは0.39秒に短縮されたと報告した。[1] この0.39秒はGoogleの評価で発話が始まるまでの時間を測った値であり、応答が完了するまでの時間や、あらゆるネットワークや端末で保証されるエンドツーエンドの遅延を示す値ではない。[1][5]

開発者はGemini 4 Liveの推論レベルを調整できる。単純なやり取りでは応答の速さを保ち、複数の手順を要する依頼ではより深い推論を行える。[1][7] バックグラウンドでツールの呼び出しが必要な場合、モデルは話者にすぐ応答し、ツールの実行と並行して会話を続けられる。[1] Googleによると、推論レベルを「高」に設定したGemini 4 LiveのTau Voice v2ベンチマークのスコアは79.6%で、Gemini 3.8 Liveの65.1%から向上した。[1]

Googleは音声をカスタマイズできるよう、Google AI StudioとGemini Live APIでGemini 4 LiveとGemini 4 Live Translateの両方に、表現力のあるプリセット音声を2,000種類以上追加した。また、Geminiアプリには、米国、英国、インド、インドネシア、韓国、ブラジルの現地のアクセントを反映した音声を追加した。[1][7] Gemini 4 Liveで特定の話者の声を再現する機能は、口頭での同意の確認と安全対策を条件に、Tier 3のGemini APIプロジェクトで利用できる。[1]

Gemini 4 Liveでは、**プロアクティブ動画機能**も導入された。Google AI Studioでは切り替えスイッチで有効化でき、Gemini Live APIではプレビューとして提供される。[1] この機能を使うと、エージェントはカメラ映像や画面のライブ配信を監視し、関連する視覚的な変化が起きたときに、ユーザーからの指示を待たずに発話できる。[1][7] Googleが挙げた事例では、視覚情報の説明サービスAiraが、全盲または弱視の利用者に周囲の様子やカメラに映り込んだ物体を説明する試作機能を検証している。[1][7] Googleは、Google DeepMindが実施したプロアクティブ動画のベンチマーク評価で、ストリーミング対応システムの中で最高水準のスコアを記録したと報告した。評価にはOmniInteractと、ProactiveVideoQAの全ターンの82.7%を占めるWEBおよびEGOのサブセットが用いられた。[1][5]

## Gemini 4 LiveとGemini 4 Live Translateの比較

Gemini 4 LiveとGemini 4 Live Translateは、Gemini Live APIの基盤とGemini 4 Audioのモデルカードを共有し、用途は異なる。[2][4] 開発者向け文書では、`gemini-4-live`を使うLive Agentは、ターン制のマルチモーダルアシスタントとされている。ユーザーが応答中に割り込んで話すことができ、関数呼び出しとGoogle検索に対応する。`gemini-4-live-translate`は、連続した音声ストリームを処理する通訳モデルで、入力は音声に限られ、ツール呼び出しには対応しない。[4]

| 比較項目 | Gemini 4 Live（`gemini-4-live`） | Gemini 4 Live Translate（`gemini-4-live-translate`） |
| --- | --- | --- |
| 主な用途 | 対話型マルチモーダルアシスタント | リアルタイムの音声対音声通訳 |
| 対話方式 | ターン制で、発話中の割り込みや中断に対応 | 発話の順番を待たずに連続処理 |
| 入力の種類 | 音声、画像、動画、テキスト（最大128Kトークン） | 音声のみ（最大128Kトークン） |
| ツールの利用 | 関数呼び出し、Google検索、システム指示 | 翻訳のみ（システム指示に対応、ツールは使用不可） |
| 対応言語 | 70言語 | 70以上の言語 |

Googleによると、Gemini 4 Live Translateは翻訳が始まるまでの待ち時間（Start Offset）を3秒超から2秒未満に短縮し、スピーカーやウェアラブル端末での再生時にエコーを自動で抑える機能を追加した。[1][7] Google DeepMindの評価報告書では、FLORAS、ACL 60/60、MCIFの12言語ペアにわたる1,500の音声区間を用い、Gemini 4 Live TranslateをGemini 3.5 Live Translate、OpenAI GPT Realtime Translate、OpenAI GPT Live 1、Qwen 3.8 LiveTranslateと比較した。評価指標には、AutoMQM、UTMOSv2、WavLM SimilarityおよびConsistency、Start Offset、S2S ASR-StreamYAALが用いられた。[6]

## Gemini 4 Liveの提供状況、安全性、現時点での利用範囲

Gemini 4 Liveは2026年12月2日から、一般向け製品と開発者向けプレビューで順次提供され始めた。製品への導入とAPIプレビューは別々に進められている。[1][2] 2026年12月3日現在、Geminiアプリと[Google Antigravity](https://mimirwiki.com/ja/wiki/google-antigravity-cli)（デスクトップアプリとCLIの音声モード）で利用できる。Search Liveでは画面上にリアルタイムで視覚的な応答を表示する機能とともに順次提供され、Google AI StudioとGemini Live APIではプレビューとして提供されている。[1][2] Gemini 4 Live Translateは、AndroidおよびiOSのGoogle翻訳アプリ、対象となるGoogle AI契約者向けのGoogle Meet、Google AI Studio、Gemini Live APIで順次提供されている。[1][2] 両モデルは2026年12月10日発売予定のGoogleのスマートグラスに搭載される予定で、Live Translateの当初の提供地域は米国と韓国である。また、APIを通じて法人向けGemini（Gemini for business）にも提供される予定である。[1][7] リアルタイムの電話通話やストリーミング向けの連携先には、LiveKit、Agora、Streamがある。[1][3]

Gemini 4 LiveとGemini 4 Live Translateのすべての音声出力には、AI生成音声を検出するため、人間の耳では知覚できないSynthIDの電子透かしが埋め込まれる。[1][7] Google DeepMindは、Frontier Safety Frameworkに基づくGemini 4 Audioの安全性評価で、Gemini 3.7 FlashとGemini 4 Hydrogenの評価結果を参照した。どちらも追跡対象または重大とされる能力水準（Tracked or Critical Capability Levels、T/CCLs）に達しておらず、GoogleはGemini 4 AudioもいずれのT/CCLにも達する可能性は低いと結論付けた。[2] 2026年12月3日現在、APIと企業向けプランの一般提供開始日、言語別の実利用環境での精度、独立した第三者による遅延の測定結果は確認されていない。[1][2]

## よくある質問

### Gemini 4 LiveとGemini 4 Live Translateの違いは何ですか？

Gemini 4 Liveはターン制のマルチモーダル対話アシスタントで、音声、動画、画像、テキストを受け付け、ツール呼び出しに対応する。Gemini 4 Live Translateは、70を超える言語で連続した音声を処理する別の音声対音声通訳モデルである。入力は音声に限られ、ツール呼び出しには対応しない。 [2][4]

### Googleが公表したGemini 4 Liveの遅延0.39秒は、何を測った値ですか？

0.39秒は、GoogleがGemini 3.8 Liveとの比較ベンチマークで測定した、モデルが発話を始めるまでの待ち時間である。応答が完了するまでの時間や、すべてのネットワークや端末で保証される遅延を示す値ではない。 [1][5]

### Gemini 4 Liveのプロアクティブ動画機能とは何ですか？

Gemini 4 Liveがカメラ映像や画面のライブ配信を監視し、関連する視覚的な変化が起きたときに、指示を待たずに発話できる開発者向け機能である。Google AI Studioでは切り替えスイッチで有効化でき、Gemini Live APIではプレビューとして提供されている。 [1][7]

### 2026年12月時点で、開発者や一般利用者はどこでGemini 4 Liveを利用できますか？

GeminiアプリとAntigravityで利用でき、Search Liveでは順次提供されている。Google AI StudioとGemini Live APIではプレビューとして利用できる。今後の提供予定として、APIを通じた法人向けGeminiでの利用と、2026年12月10日発売のスマートグラスへの搭載が発表されている。 [1][2]

### Gemini 4 Liveの音声出力には電子透かしが入っていますか？

Googleによると、Gemini 4 LiveとGemini 4 Live Translateが生成するすべての音声ストリームには、AI生成音声を検出できるよう、人間の耳では知覚できないSynthIDの電子透かしが埋め込まれる。 [1][7]

## 引用できる文

- GoogleとGoogle DeepMindは2026年12月2日に、Gemini 4 Audioのモデルカードのもとで、Gemini 4 LiveとGemini 4 Live Translateを発表した。 [1][2]
- Googleによると、Gemini 4 Liveは応答音声が出始めるまでの時間を0.39秒に短縮し、Gemini 3.8 Liveと比べて3倍以上高速化した。 [1]
- Gemini 4 Liveは最大128Kトークンのコンテキストウィンドウで音声、画像、動画、テキストを受け付け、出力は最大64Kトークンである。知識のカットオフは2025年1月である。 [2]
- Googleによると、推論レベルを「高」に設定したGemini 4 LiveのTau Voice v2スコアは79.6%で、Gemini 3.8 Liveの65.1%を上回った。 [1]
- Googleによると、Gemini 4 Live Translateは70を超える言語で音声のみの連続ストリームを処理し、翻訳が始まるまでの待ち時間を3秒超から2秒未満に短縮する。 [1][4]
- Gemini 4 LiveとGemini 4 Live Translateが生成するすべての音声ストリームには、人間の耳では知覚できないSynthIDの電子透かしが埋め込まれる。 [1][7]

## 年表

- 2025-01: Gemini 4 Audioのモデルカードに記載された知識のカットオフ時点。 [2]
- 2026-12-02: GoogleとGoogle DeepMindがGemini 4 LiveとGemini 4 Live Translateを発表し、Gemini 4 Audioのモデルカードと評価報告書を公開。製品とAPIプレビューでの順次提供を開始。 [1][2][5][6]
- 2026-12-10: Gemini 4 LiveとGemini 4 Live Translateを搭載したGoogleのスマートグラスの発売予定日。 [1][7]

## 出典

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. 公開 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (閲覧 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. 公開 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (閲覧 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (閲覧 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (閲覧 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. 公開 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (閲覧 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. 公開 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (閲覧 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. 公開 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (閲覧 2026-12-03; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Gemini 4 Live." 版 ba3105ab, 2026-12-03. https://mimirwiki.com/ja/wiki/gemini-4-live

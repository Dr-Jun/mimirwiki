---
title: "DeepL Aure v2"
subtitle: "End-to-end real-time speech-to-speech translation model powering DeepL Voice across six launch languages"
canonical_url: https://mimirwiki.com/wiki/deepl-aure-v2
language: en
page_class: entity
revision_sha256: 1f9ad363259c1b3be6e6cc28247e20a23e0ffde55c701881d51b8d979a92477d
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/wiki/deepl-aure-v2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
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

> Aure v2 replaces traditional three-stage transcription, text translation, and speech synthesis pipelines with a single direct speech-to-speech model trained with reinforcement learning to decide when enough context exists to begin speaking. Launched on November 26, 2026, for English, German, French, Spanish, Japanese, and Korean, Aure v2 is enabled automatically across DeepL Voice for Online Meetings, In-Person Conversations, and the Voice API.

DeepL Aure v2 is an end-to-end real-time speech-to-speech translation model released by DeepL on November 26, 2026, at its Unmute Summit in Tokyo to power DeepL Voice products and the DeepL API for Voice.

**Also known as:** Aure v2, DeepL Voice Aure v2

## Key facts

- **Release Date:** November 26, 2026 (Unmute Summit, Tokyo) (as of 2026-11-30) [1]
- **Launch Languages (Aure v2):** 6 languages: English, German, French, Spanish, Japanese, Korean (both input and output) (as of 2026-11-30) [1]
- **Architecture:** Single-step end-to-end speech-to-speech model refined with reinforcement learning (as of 2026-11-30) [1]
- **Internal Benchmark Delay:** 50% lower median delay vs. Aure (3.3 s median word delay in DeepL November 2026 test) (as of 2026-11-30) [3]

## Basic facts

- **Developer:** DeepL SE (founded 2017; CEO Jarek Kutylowski, CTO Sebastian Enderlein) [1]
- **Release Date:** November 26, 2026 (following Aure v1 on November 11, 2026) [1]
- **Model Type:** End-to-end real-time speech-to-speech translation model [1]
- **Aure v2 Supported Languages:** English, German, French, Spanish, Japanese, Korean (explicit input language selection required) [3]
- **Supported Products:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations, DeepL Voice API [1]
- **Enterprise Security:** ISO 27001, SOC 2 Type II, GDPR; temporary in-memory session processing, no model training [1]

## DeepL Aure v2 end-to-end architecture and timing optimization

**DeepL Aure v2** was introduced by DeepL on **November 26, 2026**, at its inaugural Unmute Summit in Tokyo, building on the original **Aure** voice model unveiled on **November 11, 2026** [1][2]. While the November 11 Aure release focused on continuously adapting translated speech to a speaker's tone, emotion, emphasis, and pace rather than using a static voice snapshot, Aure v2 replaces the conventional three-stage cascade (speech-to-text transcription, text translation, and text-to-speech synthesis) with a single **end-to-end speech-to-speech** architecture [1][2].

Because simultaneous translation requires deciding when enough grammatical context has arrived, particularly in verb-final languages such as German and Japanese, DeepL trained Aure v2 with **reinforcement learning** rewarding translations that are both accurate and quick to begin [1]. According to DeepL, this allows Aure v2 to preserve vocal identity and expressiveness while cutting median translation delay by **50%** relative to Aure [1][3].

## DeepL Aure v2 launch languages vs. broader DeepL Voice support

DeepL distinguishes between the language coverage of **Aure v2**, **Aure (v1)**, and the broader **DeepL Voice** platform [3][4]: - **Aure v2 (6 languages at launch)**: Supports **English, German, French, Spanish, Japanese, and Korean** [1][3]. Both the spoken input language and the heard output language must be among these six languages, and the spoken language must be explicitly selected because automatic language detection is not yet supported for Aure v2 [3]. - **Aure (v1, 8 output languages)**: Supports English, German, Spanish, French, Italian, Japanese, Portuguese, and Korean as output languages from any spoken language supported by DeepL Voice [2][3]. - **Broader DeepL Voice platform**: Offers voice-to-voice translation in 30 languages and live subtitles in more than 40 languages across Microsoft Teams, Zoom Meetings, Google Meet, iOS/Android/Web in-person apps, and the WebSocket-based **DeepL Voice API** (which supports JSON or MessagePack streaming, spoken terms, and real-time glossaries); unsupported language pairs automatically fall back to earlier DeepL voice models [3][4][5][6].

For supported language pairs, Aure v2 is automatically enabled across DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations, and the DeepL Voice API without additional setup [1][3].

## DeepL Aure v2 internal benchmarks, privacy controls, and usage

In a **DeepL internal study** conducted in November 2026 on **1-minute real-speech recordings across 10 language pairs** with human-validated transcripts, tested over **public APIs without application overhead**, DeepL reported that Aure v2 reduced median translation delay by **50%** compared with Aure (hearing half of translated words within **3.3 seconds**, with delay growing by **0.1 seconds** over a continuous minute), outperformed six competing systems evaluated on its in-house TQE metric, and produced **32% fewer English-Japanese translation errors** than Google Gemini 3.5 Live Translate [1][3]. DeepL explicitly notes that results may differ in live conversations [1][3].

DeepL reported that total DeepL Voice usage grew more than **8x year over year** in Q3 2026 (translated meeting minutes up roughly 7x, including 7x+ in Japan and 5x in South Korea) [1]. For enterprise privacy, DeepL states that voice data, transcripts, and translations are processed temporarily in memory, deleted when sessions end (subject to retention settings), encrypted in transit, and not used to train DeepL models, backed by **ISO 27001** and **SOC 2 Type II** certifications [1][3][4].

## DeepL Aure v2 evaluation scope and unconfirmed details

All latency and error-rate comparisons for Aure v2 currently come from DeepL's own November 2026 public-API benchmark on 1-minute recordings without end-user application overhead [1][3]. As of **November 30, 2026**, independent third-party latency and accuracy measurements for Korean real-time conversations, full end-to-end meeting-app overhead figures, and exact release dates for additional Aure v2 languages or automatic language detection have not been published [1][3].

## Frequently asked questions

### Which languages does DeepL Aure v2 support at launch?

At its November 26, 2026 launch, DeepL Aure v2 supports six languages: English, German, French, Spanish, Japanese, and Korean. Both the spoken input language and translated output language must be within these six languages, and the input language must be explicitly selected. [1][3]

### How is DeepL Aure v2 different from DeepL Voice's full language list?

DeepL Voice supports voice-to-voice translation in 30 languages and live captions in over 40 languages overall, whereas Aure v2 applies specifically to its six supported languages. Language pairs outside Aure v2 automatically use Aure (8 output languages) or previous DeepL voice models. [3][4]

### Which products include DeepL Aure v2?

DeepL Aure v2 is automatically enabled without extra configuration across DeepL Voice for Online Meetings (Microsoft Teams, Zoom, Google Meet), DeepL Voice for In-Person Conversations (iOS, Android, Web), and the WebSocket-based DeepL Voice API. [1][4][5][6]

### Does DeepL store user voice profiles or use meeting audio for training?

No. DeepL states that Aure and Aure v2 match a speaker's voice dynamically in memory during a live session without saving a permanent voice profile, delete session data when calls end, and do not train models on enterprise customer audio or transcripts. [1][3][4]

## Quotable sentences

- DeepL launched Aure v2 on November 26, 2026, at its Unmute Summit in Tokyo as a direct end-to-end speech-to-speech translation model trained with reinforcement learning. [1]
- At launch, DeepL Aure v2 supports six languages (English, German, French, Spanish, Japanese, and Korean) for both input and output, requiring explicit input language selection. [1][3]
- In DeepL's November 2026 internal API benchmark on 1-minute recordings across 10 language pairs, Aure v2 cut median translation delay by 50% vs. Aure to 3.3 seconds and had 32% fewer English-Japanese errors than Google Gemini 3.5 Live Translate. [1][3]
- Aure v2 is automatically enabled for supported languages across DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations, and the WebSocket-based DeepL Voice API. [1][6]

## Timeline

- 2026-11-11: DeepL unveils Aure, an expressive voice AI translation model initially supporting eight output languages including Korean. [2]
- 2026-11-26: DeepL launches Aure v2 at its Tokyo Unmute Summit with end-to-end speech-to-speech architecture across six languages. [1]

## Sources

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. published 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (checked 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. published 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (checked 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (checked 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (checked 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (checked 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "DeepL Aure v2." Version 1f9ad363, 2026-11-30. https://mimirwiki.com/wiki/deepl-aure-v2

---
title: "Gemini 4 Live"
subtitle: "Real-time voice and multimodal AI model from Google DeepMind"
canonical_url: https://mimirwiki.com/wiki/gemini-4-live
language: en
page_class: entity
revision_sha256: e767859efb525e3636b8f34b70eb698b2a6e2d0de53f14f5c1c46d7c60a8fbd7
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/wiki/gemini-4-live.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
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

> Gemini 4 Live is Google DeepMind's real-time voice and multimodal conversational AI model released on December 2, 2026 alongside the separate Gemini 4 Live Translate model. Google reports a 0.39-second time to first audio, adjustable thinking levels, proactive video analysis, and more than 2,000 preset voices across Google AI Studio, the Gemini Live API, the Gemini app, Search Live, and Antigravity.

Gemini 4 Live is a real-time conversational voice and multimodal AI model announced by Google and Google DeepMind on December 2, 2026 as part of the Gemini 4 Audio family. Announced alongside the separate speech-to-speech translation model Gemini 4 Live Translate, Gemini 4 Live processes streaming audio, images, video, and text to deliver low-latency spoken responses. Google reported that Gemini 4 Live reduces time to first audio to 0.39 seconds, more than three times faster than Gemini 3.8 Live, while adding adjustable thinking levels, proactive video, and over 2,000 preset developer voices. Both models embed imperceptible SynthID watermarks in generated audio and are rolling out across consumer products and developer preview APIs.

**Also known as:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## Key facts

- **Announced:** 2026-12-02 [1]
- **Time to first audio:** 0.39 seconds (Google benchmark) (as of 2026-12-03) [1]
- **Context window:** Up to 128K input, 64K output tokens (as of 2026-12-03) [2]
- **Tau Voice v2 score:** 79.6% at high thinking (up from 65.1%) (as of 2026-12-03) [1]
- **Developer preset voices:** 2,000+ voices (as of 2026-12-03) [1]

## Basic facts

- **Developer:** Google DeepMind [2]
- **Model family:** Gemini 4 Audio (Live and Live Translate) [2]
- **Base dependencies:** Gemini 3 Pro with Gemini 4 Hydrogen extensions [2]
- **Live input modalities:** Audio, images, video, text [2]
- **Output modalities:** Audio and text (SynthID watermarked audio) (as of 2026-12-03) [1]
- **API transport:** Stateful WebSocket (WSS), 16kHz in / 24kHz out PCM [3]
- **Knowledge cutoff:** January 2025 [2]
- **Companion model:** Gemini 4 Live Translate (70+ languages, audio-only input) [2]
- **Distribution:** Gemini app, Search Live, Antigravity, AI Studio, Gemini Live API (as of 2026-12-03) [2]

## Gemini 4 Live overview and model architecture

Gemini 4 Live is Google DeepMind's real-time conversational audio model in the [Google Gemini](https://mimirwiki.com/wiki/google-gemini) lineup, grouped with the companion translation model Gemini 4 Live Translate under the collective model card name **Gemini 4 Audio**.[1][2] Announced on December 2, 2026, Gemini 4 Live succeeds Gemini 3.8 Live while Gemini 4 Live Translate succeeds Gemini 3.5 Live Translate.[1]

According to the Google DeepMind Model Card, Gemini 4 Audio models are primarily based on Gemini 3 Pro with extended capabilities from Gemini 4 Hydrogen, and have a knowledge cutoff of January 2025.[2] Gemini 4 Live accepts audio, images, video, and text inputs within a context window of up to 128K tokens and generates audio and text outputs up to 64K tokens.[2] In the Gemini Live API, sessions run over a stateful WebSocket (`WSS`) connection that accepts raw 16-bit little-endian PCM audio at 16 kHz, JPEG frames up to 1 frame per second, and text, while returning raw 16-bit little-endian PCM audio at 24 kHz.[3]

## Gemini 4 Live latency, reasoning, voices, and proactive video

Gemini 4 Live is engineered to reduce initial response delay during spoken dialogue. Google reported in its December 2, 2026 announcement that Gemini 4 Live lowers time to first audio to 0.39 seconds, compared with over one second on Gemini 3.8 Live.[1] This 0.39-second figure measures the initial delay before speech starts in Google's evaluation rather than total response completion time or a guaranteed end-to-end latency across arbitrary networks and devices.[1][5]

Developers can configure adjustable thinking levels in Gemini 4 Live so simple conversational turns remain fast while multi-step requests invoke deeper reasoning.[1][7] When background tool calls are required, the model can acknowledge the speaker immediately and continue conversing while completing tool execution in parallel.[1] At the high thinking setting, Google reported a 79.6% score on the Tau Voice v2 benchmark, up from 65.1% on Gemini 3.8 Live.[1]

For voice customization, Google added more than 2,000 preset expressive voices for both Gemini 4 Live and Gemini 4 Live Translate in Google AI Studio and the Gemini Live API, plus local-accent voices in the Gemini app for the United States, United Kingdom, India, Indonesia, South Korea, and Brazil.[1][7] Custom voice replication for Gemini 4 Live is available to Tier 3 Gemini API projects with verbal consent verification and safety guardrails.[1]

Gemini 4 Live also introduces **proactive video** via a toggle in Google AI Studio and in preview in the Gemini Live API.[1] Proactive video lets an agent monitor a live camera or screen stream and speak when a relevant visual change occurs without waiting for a user prompt.[1][7] Google cited visual-interpreting service Aira as testing a proactive video prototype to describe surroundings and objects entering the camera frame for blind or low-vision users.[1][7] On proactive video benchmarks evaluated by Google DeepMind (OmniInteract and the WEB and EGO subsets representing 82.7% of turns in ProactiveVideoQA), Google reported leading scores among streaming-capable systems.[1][5]

## Gemini 4 Live compared with Gemini 4 Live Translate

Gemini 4 Live and Gemini 4 Live Translate share the Gemini Live API infrastructure and the Gemini 4 Audio model card, but serve distinct functional roles.[2][4] Developer documentation defines a Live Agent powered by `gemini-4-live` as a turn-based multimodal assistant that handles barge-in interruptions and supports function calling and Google Search, whereas `gemini-4-live-translate` operates as a continuous-stream interpreter that restricts input to audio only and does not support tool calls.[4]

| Dimension | Gemini 4 Live (`gemini-4-live`) | Gemini 4 Live Translate (`gemini-4-live-translate`) |
| --- | --- | --- |
| Primary role | Conversational multimodal assistant | Real-time speech-to-speech interpreter |
| Interaction mode | Turn-based with barge-in and interruptions | Continuous stream without waiting for turns |
| Input modalities | Audio, images, video, text (up to 128K tokens) | Audio only (up to 128K tokens) |
| Tool use | Function calling, Google Search, system instructions | Translation only (system instructions, no tools) |
| Language scope | 70 supported languages | 70+ languages |

Google reported that Gemini 4 Live Translate reduces initial translation wait time (Start Offset) from over three seconds to under two seconds and adds automatic echo reduction for speaker and wearable playback.[1][7] In Google DeepMind's evaluation report across 1,500 speech segments and 12 language pairs from FLORAS, ACL 60/60, and MCIF, Gemini 4 Live Translate was benchmarked against Gemini 3.5 Live Translate, OpenAI GPT Realtime Translate, OpenAI GPT Live 1, and Qwen 3.8 LiveTranslate on AutoMQM, UTMOSv2, WavLM Similarity and Consistency, Start Offset, and S2S ASR-StreamYAAL.[6]

## Gemini 4 Live distribution, safety, and current scope

Gemini 4 Live began rolling out on December 2, 2026 in consumer products and developer preview channels, with product deployments distinct from API previews.[1][2] As of December 3, 2026, Gemini 4 Live is available in the Gemini app and [Google Antigravity](https://mimirwiki.com/wiki/google-antigravity-cli) (desktop app and CLI voice mode), is rolling out in Search Live with real-time on-screen visual responses, and is in preview in Google AI Studio and the Gemini Live API.[1][2] Gemini 4 Live Translate is rolling out in the Google Translate app on Android and iOS, Google Meet for eligible Google AI subscribers, Google AI Studio, and the Gemini Live API.[1][2] Both models are scheduled for Google's intelligent eyewear launching on December 10, 2026 (initially in the United States and South Korea for Live Translate) and are planned for Gemini for business via API.[1][7] Real-time telephony and streaming integrations include LiveKit, Agora, and Stream.[1][3]

All audio outputs from Gemini 4 Live and Gemini 4 Live Translate carry an imperceptible SynthID watermark for AI-generated speech detection.[1][7] Under Google DeepMind's Frontier Safety Framework assessment, Gemini 4 Audio relied on evaluations of Gemini 3.7 Flash and Gemini 4 Hydrogen, neither of which reached Tracked or Critical Capability Levels (T/CCLs), and Google concluded Gemini 4 Audio is unlikely to reach any T/CCLs.[2] As of December 3, 2026, general availability dates for API and enterprise tiers, per-language real-world accuracy, and independent third-party latency measurements have not been confirmed.[1][2]

## Frequently asked questions

### What is the difference between Gemini 4 Live and Gemini 4 Live Translate?

Gemini 4 Live is a turn-based multimodal conversational assistant that accepts audio, video, images, and text and supports tool calling. Gemini 4 Live Translate is a separate continuous-stream speech-to-speech interpreter limited to audio input across more than 70 languages without tool calling. [2][4]

### What does Google's 0.39-second latency figure for Gemini 4 Live measure?

The 0.39-second figure reported by Google measures time to first audio, meaning the initial delay until the model begins speaking in Google's benchmark comparison against Gemini 3.8 Live. It is not total response completion time or a guaranteed latency across all networks and devices. [1][5]

### What is proactive video in Gemini 4 Live?

Proactive video is a developer feature available via a toggle in Google AI Studio and in preview in the Gemini Live API that allows Gemini 4 Live to monitor a live camera or screen feed and speak when relevant visual changes occur without waiting for a prompt. [1][7]

### Where can developers and users access Gemini 4 Live as of December 2026?

Gemini 4 Live is available in the Gemini app and Antigravity, rolling out in Search Live, and in preview through Google AI Studio and the Gemini Live API. Enterprise access in Gemini for business via API and intelligent eyewear support launching December 10, 2026 are announced as upcoming. [1][2]

### Are audio outputs from Gemini 4 Live watermarked?

Yes. Google states that every audio stream generated by Gemini 4 Live and Gemini 4 Live Translate embeds an imperceptible SynthID watermark to enable detection of AI-generated speech. [1][7]

## Quotable sentences

- Google and Google DeepMind announced Gemini 4 Live and Gemini 4 Live Translate on December 2, 2026 under the Gemini 4 Audio model card. [1][2]
- Google reported that Gemini 4 Live reduces time to first audio to 0.39 seconds, more than three times faster than Gemini 3.8 Live. [1]
- Gemini 4 Live supports audio, image, video, and text inputs up to a 128K token context window and 64K token outputs, with a January 2025 knowledge cutoff. [2]
- At high thinking mode, Google reported a 79.6% Tau Voice v2 score for Gemini 4 Live compared with 65.1% on Gemini 3.8 Live. [1]
- Gemini 4 Live Translate processes audio-only continuous streams across more than 70 languages and cuts initial translation wait time from over three seconds to under two seconds according to Google. [1][4]
- Every audio stream generated by Gemini 4 Live and Gemini 4 Live Translate carries an imperceptible SynthID watermark. [1][7]

## Timeline

- 2025-01: Knowledge cutoff date documented in the Gemini 4 Audio Model Card. [2]
- 2026-12-02: Google and Google DeepMind announce Gemini 4 Live and Gemini 4 Live Translate, publish the Gemini 4 Audio Model Card and evaluation reports, and begin product and API preview rollouts. [1][2][5][6]
- 2026-12-10: Scheduled launch date of Google's intelligent eyewear featuring built-in Gemini 4 Live and Gemini 4 Live Translate. [1][7]

## Sources

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. published 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (checked 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. published 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (checked 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (checked 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (checked 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. published 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (checked 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. published 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (checked 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. published 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (checked 2026-12-03; tier 2: academic or news)

## Cite this page

Mimirwiki. "Gemini 4 Live." Version e767859e, 2026-12-03. https://mimirwiki.com/wiki/gemini-4-live

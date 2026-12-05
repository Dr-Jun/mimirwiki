---
title: "MAI-Transcribe-2.5"
subtitle: "Multilingual speech-to-text model developed in-house by Microsoft AI"
canonical_url: https://mimirwiki.com/wiki/mai-transcribe-2-5
language: en
page_class: entity
revision_sha256: 812cb9906627d3510c6f1abf014c34e0a922b50db6d3ecf9c0873e8cb4396fbc
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/wiki/mai-transcribe-2-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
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

> MAI-Transcribe-2.5 is a multilingual automatic speech recognition (ASR) model developed in-house by Microsoft AI as the successor to MAI-Transcribe-2. According to its December 1, 2026 model card, it supports 65 languages with automatic language identification, speaker diarization, word-level timestamps, keyword biasing up to 10,000 words, and a 7.45% mean word error rate (WER) across Microsoft's 21-language benchmark. OpenRouter listed the API on December 3, 2026 at $0.10 per hour while displaying a 60-language specification.

MAI-Transcribe-2.5 is a multilingual automatic speech recognition (ASR) model developed in-house by Microsoft AI as the successor to MAI-Transcribe-2.

**Also known as:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## Key facts

- **Developer:** Microsoft AI [1]
- **Model Card Date:** December 1, 2026 [1]
- **OpenRouter Release:** December 3, 2026 ($0.10/hour) [2]
- **Languages:** 65 (Model Card) / 60 (OpenRouter listing) [1]
- **21-Language Mean WER:** 7.45% (vs 9.50% for MAI-Transcribe-2) [1]
- **Keyword Biasing Limit:** Up to 10,000 words [1]

## Basic facts

- **Category:** Speech-to-text (ASR) AI model [1]
- **Predecessor:** MAI-Transcribe-2 [1]
- **Core Features:** Diarization, word timestamps, verbatim/clean styles [2]
- **21-Lang Avg. Rank:** 1.05 (Microsoft internal benchmark) [1]
- **Long-Form Speed:** Up to 10x faster inference (model card) [1]
- **Open Weights:** Not released (API model) [2]

## Overview and Core Capabilities

MAI-Transcribe-2.5 is a proprietary speech-to-text (STT) model built in-house by Microsoft AI for captioning, meeting transcription, accessibility tools, call analysis, content workflows, and voice agents.[1] Its December 1, 2026 model card highlights lower error rates across all benchmarked languages compared with MAI-Transcribe-2, alongside up to 10x faster inference on long-form audio.[1]

Key features include automatic language identification for multilingual recordings, improved speaker diarization (separating and labeling individual speakers), word-level timestamps, configurable Verbatim and Clean transcription styles, and keyword biasing accepting up to 10,000 domain-specific terms such as product catalogs, customer lists, or clinical vocabularies.[1][2]

## Accuracy Benchmarks and Evaluation Context

In Microsoft AI's 21-language accuracy benchmark reported in the model card, MAI-Transcribe-2.5 achieved an average rank of 1.05 and a mean word error rate (WER, the percentage of substituted, deleted, or inserted words) of 7.45%, representing roughly 22% fewer errors than MAI-Transcribe-2's 9.50% mean WER.[1]

Independent ASR evaluation guides from Hugging Face and Artificial Analysis emphasize that WER and diarization results depend heavily on test datasets, audio conditions, text normalization, and domain vocabulary.[4][5] As of December 4, 2026, Microsoft's internal benchmark figures are primary vendor claims, while independent third-party leaderboard coverage remains separate from Microsoft's own 21-language suite.[1][6]

## API Access and Language-Count Discrepancy

On December 3, 2026, MAI-Transcribe 2.5 became available through OpenRouter under the model ID microsoft/mai-transcribe-2.5 at a listed price of $0.10 per audio hour.[2][3] On OpenRouter, developers can request segment and word timestamps via verbose_json and timestamp_granularities, enable speaker diarization through provider.options.azure.diarization.enabled, pass phrase lists via provider.options.azure.phraseList.phrases, and select Verbatim or Clean output via transcribeStyle.[2]

A notable documentation discrepancy exists between platforms: Microsoft's official model card (updated December 1, 2026) specifies support for 65 languages, whereas the OpenRouter model page lists 60 languages.[1][2] Model architecture details, parameter counts, and training dataset composition have not been publicly disclosed.[1]

## Use Cases and Undisclosed Technical Details

Microsoft AI positions MAI-Transcribe-2.5 for production workloads including video captioning, meeting notes, accessibility tools, customer-support call analytics, and real-time or batch voice-agent pipelines.[1][2] Support for code-switching in mixed-language speech and large 10,000-word phrase lists targets enterprise terminology accuracy.[1][2]

As of December 4, 2026, Microsoft has not released model weights, parameter count, training corpus details, or direct Azure Foundry pricing tiers beyond the $0.10/hour OpenRouter listing.[1][2]

## Frequently asked questions

### How many languages does MAI-Transcribe-2.5 support?

Microsoft AI's December 1, 2026 model card reports 65 languages with automatic language identification, whereas the OpenRouter listing states 60 languages. [1][2]

### How does MAI-Transcribe-2.5 compare to MAI-Transcribe-2 in accuracy?

In Microsoft AI's 21-language benchmark, MAI-Transcribe-2.5 achieved a 7.45% mean WER compared with 9.50% for MAI-Transcribe-2, roughly 22% fewer errors. [1]

### What is the API pricing and how are diarization or keyword biasing enabled?

OpenRouter lists the model at $0.10 per hour and exposes diarization, phrase lists (up to 10,000 terms), and Verbatim or Clean transcription styles through provider.options.azure parameters. [2]

### Are MAI-Transcribe-2.5 weights or architecture specifications publicly available?

No. As of December 4, 2026, MAI-Transcribe-2.5 is a proprietary API model and Microsoft AI has not disclosed its weights, parameter count, or training dataset composition. [1][2]

## Quotable sentences

- Microsoft AI's December 1, 2026 model card states MAI-Transcribe-2.5 supports 65 languages, speaker diarization, word-level timestamps, and keyword biasing up to 10,000 words. [1]
- On Microsoft's 21-language benchmark, MAI-Transcribe-2.5 recorded a 7.45% mean WER (average rank 1.05), about 22% fewer errors than MAI-Transcribe-2's 9.50%. [1]
- OpenRouter listed microsoft/mai-transcribe-2.5 on December 3, 2026 at $0.10/hour while describing support for 60 languages, differing from the 65 languages in Microsoft's model card. [1][2]
- Independent ASR guides from Hugging Face and Artificial Analysis note that WER and diarization accuracy vary significantly across datasets and evaluation methods. [4][5]

## Timeline

- 2026-12-01: Microsoft AI updates the MAI-Transcribe-2.5 Model Card detailing 65 languages and 7.45% mean WER. [1]
- 2026-12-03: OpenRouter lists microsoft/mai-transcribe-2.5 at $0.10 per hour with Azure provider options. [2][3]

## Sources

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. published 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (checked 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. published 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (checked 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. published 2026-12-03. https://openrouter.ai/microsoft/ (checked 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. published 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (checked 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. published 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (checked 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. published 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (checked 2026-12-04; tier 2: academic or news)

## Cite this page

Mimirwiki. "MAI-Transcribe-2.5." Version 812cb990, 2026-12-04. https://mimirwiki.com/wiki/mai-transcribe-2-5

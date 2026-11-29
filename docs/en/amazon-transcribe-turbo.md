---
title: "Amazon Transcribe Turbo"
subtitle: "Next-generation AWS speech-to-text model in public preview for batch, streaming, and voice agent workloads"
canonical_url: https://mimirwiki.com/wiki/amazon-transcribe-turbo
language: en
page_class: entity
revision_sha256: 5d8c65707f7b4a4c1dabd714f40940224ed0d79df7ef8b5162dd5058fd21d4b7
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/wiki/amazon-transcribe-turbo.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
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

> Launched in public preview in the US East (Ohio) Region on November 25, 2026, Amazon Transcribe Turbo targets higher transcription accuracy and voice agent responsiveness across batch and streaming modes. AWS reports roughly 16% fewer word errors in six European and Arabic languages and 6% fewer character errors in Chinese, Japanese, and Korean for batch jobs, while streaming preview adds Semantic Turn-Taking and Runtime ASR Hints for English and five European languages.

Amazon Transcribe Turbo is Amazon Web Services' next-generation automatic speech recognition (ASR) model within Amazon Transcribe, introduced in public preview on November 25, 2026 for contact center, interactive voice response (IVR), and conversational voice agent workloads.

**Also known as:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## Key facts

- **Provider & Service:** Amazon Web Services (AWS), part of Amazon Transcribe (as of 2026-11-29) [1]
- **Public Preview Date & Region:** November 25, 2026; US East (Ohio) Region (batch English already GA in most AWS Regions) (as of 2026-11-29) [2]
- **Batch vs. Streaming Preview Languages:** Batch adds Portuguese, French, Italian, German, Spanish, Arabic, Chinese, Japanese, and Korean; Streaming covers English, Portuguese, French, Italian, German, and Spanish (as of 2026-11-29) [2]
- **Voice Agent Streaming Features:** Semantic Turn-Taking and Runtime ASR Hints (inline custom vocabulary) (as of 2026-11-29) [2]

## Basic facts

- **Product Name:** Amazon Transcribe Turbo [1]
- **Developer:** Amazon Web Services (AWS) [1]
- **Parent Service:** Amazon Transcribe [3]
- **Release Status:** Public preview (Nov 25, 2026, US East Ohio); batch English GA in most regions [2]
- **Primary Use Cases:** Contact centers, IVR systems, and real-time voice agents [2]

## Overview Within Amazon Transcribe

**Amazon Transcribe Turbo** is the next-generation speech-to-text model for **Amazon Transcribe**, AWS's managed automatic speech recognition (ASR) service for converting audio files and live audio streams into text [1][3][7]. Announced in public preview on **November 25, 2026** in the **US East (Ohio)** AWS Region, Turbo is engineered for contact centers, interactive voice response (IVR) pipelines, and AI voice agents [1][2].

Within the broader Amazon Transcribe architecture, developers choose between asynchronous **batch transcription** (processing stored audio files) and real-time **streaming transcription** (sending live audio over HTTP/2 or WebSocket connections), with usage billed according to Amazon Transcribe's pay-as-you-go pricing model [3][4][6][7].

## Batch vs. Streaming Language Availability and Reported Accuracy

At the November 25, 2026 public preview launch, AWS separated language coverage and reported accuracy improvements between batch and streaming modes [2][5]:

| Mode | Preview Language Coverage | AWS-Reported Accuracy Gain vs. Prior Production Model |
| --- | --- | --- |
| **Batch Transcription** | English (already GA on Turbo in most AWS Regions); preview adds Portuguese, French, Italian, German, Spanish, Arabic, Chinese, Japanese, and Korean | Roughly **16% fewer word errors** in Portuguese, French, Italian, German, Spanish, and Arabic; roughly **6% fewer character errors** in Chinese, Japanese, and Korean [2] |
| **Streaming Transcription** | English, Portuguese, French, Italian, German, and Spanish | Roughly **14% fewer word errors** in English; roughly **11% fewer word errors** in Portuguese, French, Italian, German, and Spanish [2] |

In both batch and streaming modes, AWS states that Turbo formats spoken-to-written elements such as phone numbers, dates, and numbers into standard written form [2]. At preview launch, **Korean** is included in batch preview coverage rather than the initial streaming preview language set [2][5].

## Voice Agent Features: Semantic Turn-Taking and Runtime ASR Hints

For real-time streaming voice agents, Amazon Transcribe Turbo introduces two specialized capabilities alongside standard streaming transcription [1][2][4]: - **Semantic Turn-Taking**: Enables voice agents to detect when a caller has finished speaking based on what was said and how it was spoken, rather than relying solely on fixed silence timeouts [1][2]. - **Runtime ASR Hints**: Allows client applications to pass inline custom vocabulary and conversational context on each turn of a dialogue so the recognizer adapts dynamically to expected names, codes, or domain terms [2].

## Regional Availability, Pricing Context, and Open Questions

While batch English on Turbo is already generally available across most AWS Regions, the November 25, 2026 public preview for multilingual batch and streaming Turbo features launched in **US East (Ohio)**, with general Amazon Transcribe pricing and feature availability documented in AWS's service pricing and language tables [2][5][6].

As of November 29, 2026, AWS's public preview announcement has not confirmed a general availability (GA) date for the preview features, a timeline for expanding Turbo streaming to Korean or additional languages, or independent third-party benchmark accuracy measurements beyond AWS's internal comparisons [1][2].

## Frequently asked questions

### How does language support differ between batch and streaming modes in the Amazon Transcribe Turbo preview?

At the November 25, 2026 public preview launch, batch Turbo covers English (already GA in most AWS Regions) plus Portuguese, French, Italian, German, Spanish, Arabic, Chinese, Japanese, and Korean. Streaming Turbo preview covers English, Portuguese, French, Italian, German, and Spanish, so Korean is initially covered in batch mode. [2][5]

### What accuracy improvements did AWS report for Amazon Transcribe Turbo?

Compared with its prior production model, AWS reported roughly 16% fewer word errors for batch transcription in Portuguese, French, Italian, German, Spanish, and Arabic, roughly 6% fewer character errors in Chinese, Japanese, and Korean, and for streaming roughly 14% fewer word errors in English and 11% fewer in the five European languages. [2]

### What new voice agent features does Amazon Transcribe Turbo add for streaming?

Turbo adds Semantic Turn-Taking, which detects when a speaker has finished based on meaning and delivery rather than silence alone, and Runtime ASR Hints, which let applications inject inline custom vocabulary and turn-level context. [1][2]

### Where is the Amazon Transcribe Turbo public preview available?

The public preview launched on November 25, 2026 in the AWS US East (Ohio) Region, while batch English on Turbo is already generally available in most AWS Regions. [2]

## Quotable sentences

- On November 25, 2026, AWS launched Amazon Transcribe Turbo in public preview in the US East (Ohio) Region for batch and streaming transcription. [1][2]
- AWS reports that batch Amazon Transcribe Turbo reduces word errors by roughly 16% in Portuguese, French, Italian, German, Spanish, and Arabic and character errors by roughly 6% in Chinese, Japanese, and Korean, while streaming reduces word errors by roughly 14% in English and 11% in five European languages. [2]
- Amazon Transcribe Turbo streaming introduces Semantic Turn-Taking and Runtime ASR Hints with inline custom vocabulary for voice agents. [1][2][4]
- Amazon Transcribe provides managed batch and real-time streaming speech-to-text services with documented language-specific features and pay-as-you-go pricing. [3][5][6][7]

## Timeline

- 2026-11-25: AWS launches Amazon Transcribe Turbo in public preview in US East (Ohio) with multilingual batch and streaming improvements, Semantic Turn-Taking, and Runtime ASR Hints. [1][2]

## Sources

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). published 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (checked 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. published 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (checked 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (checked 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (checked 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (checked 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (checked 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (checked 2026-11-29; tier 3: official site)

## Cite this page

Mimirwiki. "Amazon Transcribe Turbo." Version 5d8c6570, 2026-11-29. https://mimirwiki.com/wiki/amazon-transcribe-turbo

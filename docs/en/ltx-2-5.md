---
title: "LTX-2.5"
subtitle: "Lightricks' audio-video generative model family supporting up to 4K multi-shot output via hosted API, open weights, and ComfyUI"
canonical_url: https://mimirwiki.com/wiki/ltx-2-5
language: en
page_class: entity
revision_sha256: f3af155116093bb6181ef282be723e7dc4893616b7ec371b97977474a205b4d7
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/wiki/ltx-2-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 introduces a Diffusion Video Decoder, native multi-shot scene generation keeping characters and voices consistent across cuts, and video output up to 4K in multiple aspect ratios (16:9, 9:16, 1:1, 3:2, and 2:3) across text-, image-, and audio-to-video tasks. Lightricks distributes open weights under the LTX-2.x Community License alongside ComfyUI and LTX-Desktop workflows, while a November 27, 2026 Hugging Face engineering post demonstrated generating a 10-second audio-video clip in 22 to 23 seconds on half of an AWS Trainium3 instance.

LTX-2.5 is a synchronized video-and-audio generative AI model family developed by Lightricks, distributed through hosted API variants (ltx-2-5-fast and ltx-2-5-pro) as well as open-weight checkpoints on Hugging Face and local workflow integrations.

**Also known as:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## Key facts

- **Developer & License:** Lightricks; open weights distributed under ltx-2.x-community-license-agreement on Hugging Face (as of 2026-11-29) [2]
- **Hosted API Variants:** `ltx-2-5-fast` (speed and lower cost) and `ltx-2-5-pro` (higher fidelity), up to 4K (as of 2026-11-29) [1]
- **Core Capabilities:** Synchronized audio-video generation, Diffusion Video Decoder, native multi-shot scenes, text/image/audio-to-video (as of 2026-11-29) [1]
- **AWS Trainium3 Benchmark (Nov 27, 2026):** Hugging Face engineering team generated a 10-second audio-video clip in 22 to 23 seconds on half of a `trn3.48xlarge` (64 NeuronCores) machine once loaded (as of 2026-11-29) [3]

## Basic facts

- **Model Family:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, open weights) [1]
- **Developer:** Lightricks [2]
- **Modalities:** Text/Image/Audio/Video to synchronized Audio-Video [2]
- **Supported Aspect Ratios:** 16:9, 9:16, 1:1, 3:2, 2:3 (up to 4K) [1]
- **Open-Weight Repository:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **License (Open Weights):** ltx-2.x-community-license-agreement [2]

## Model Architecture, Variants, and Multi-Shot Capabilities

**LTX-2.5** is Lightricks' joint video-and-audio generative model family built around a **Diffusion Video Decoder**, an improved distilled model, and **native multi-shot generation** that produces multiple connected shots in a single pass while keeping characters, lighting, visual style, and voice consistent across cuts [1][2].

In Lightricks' hosted API documentation, LTX-2.5 is offered in two tiers [1][5]: - **`ltx-2-5-fast`**: Optimized for speed and lower cost, supporting 720p and 1080p at 24/25 FPS (6 to 20 seconds) and 48/50 FPS (6 to 10 seconds), as well as higher resolutions up to 4K [1]. - **`ltx-2-5-pro`**: Positioned for higher visual fidelity up to 4K across landscape, portrait, and square aspect ratios (`16:9`, `9:16`, `1:1`, `3:2`, and `2:3`) [1].

Both variants handle text-to-video, image-to-video, and audio-to-video workflows (where output duration follows the input audio length) [1].

## Open Weights, ComfyUI, and LTX-Desktop Distribution

Separately from the hosted LTX API and its API changelog, Lightricks distributes open-weight **LTX-2.5** checkpoints on **Hugging Face** (`Lightricks/LTX-2.5`, tagged with `arxiv:2601.03233`) under the `ltx-2.x-community-license-agreement`, covering text-, image-, audio-, and video-conditioned generation pipelines [2][4][5].

Developers running LTX-2.5 locally or self-hosted can use Lightricks' open-source LTX documentation, dedicated **ComfyUI-LTXVideo** version 2.5 example workflows, and the **LTX-Desktop** model and LoRA documentation [4][6][7].

## November 2026 AWS Trainium3 Execution Case Study

On **November 27, 2026**, Hugging Face engineers (David Corvoysier, Jingya Huang, and Sayak Paul) published a technical blog post (*Taking Trainium3 to the Track: Generating Videos with LTX-2.5*) documenting how they ported and optimized LTX-2.5 on an AWS **Trainium3** instance (`trn3.48xlarge`, equipped with 64 NeuronCores) [3].

According to the post, after adapting the pipeline and loading the models into memory, the team generated a **10-second video clip with synchronized sound in 22 to 23 seconds** using half of the `trn3.48xlarge` machine [3]. This engineering showcase demonstrates custom-accelerator execution of open-weight LTX-2.5 rather than a hosted Lightricks API pricing tier [1][3].

## Comparing Usage Paths and Unconfirmed Benchmarks

From a user perspective, the three distribution paths serve distinct trade-offs: the **hosted LTX API** (`ltx-2-5-fast`/`pro`) abstracts infrastructure behind managed endpoints; **open weights** (`Lightricks/LTX-2.5`, ComfyUI, LTX-Desktop) enable local or self-hosted customization and LoRAs under the community license; and the **AWS Trainium3** study is an engineering demonstration on dedicated cloud accelerators [1][2][3][6][7].

As of November 29, 2026, independent apples-to-apples benchmarks comparing Trainium3 against competing GPU accelerators on LTX-2.5, full cross-version compatibility matrices, and real-world production service cost comparisons remain unconfirmed [3][5].

## Frequently asked questions

### How do LTX-2.5's hosted API, open weights, and AWS Trainium3 case differ?

The hosted API provides managed ltx-2-5-fast and ltx-2-5-pro endpoints up to 4K; the Hugging Face open weights (under ltx-2.x-community-license-agreement) support self-hosted Python, ComfyUI, and LTX-Desktop workflows; and the November 27, 2026 Hugging Face Trainium3 blog is a custom-accelerator execution case study. [1][2][3][6][7]

### What is native multi-shot generation in LTX-2.5?

According to Lightricks documentation, native multi-shot allows a single LTX-2.5 generation pass to output multiple connected camera shots while maintaining consistent characters, scene lighting, visual style, and voice across cuts. [1]

### What did Hugging Face report when running LTX-2.5 on AWS Trainium3?

In a November 27, 2026 post, Hugging Face engineers reported generating a 10-second LTX-2.5 clip with synchronized audio in 22 to 23 seconds (once models were loaded) using half of an AWS trn3.48xlarge (64 NeuronCores) machine. [3]

### What license applies to the open-weight LTX-2.5 repository on Hugging Face?

The Lightricks/LTX-2.5 repository on Hugging Face is distributed under the ltx-2.x-community-license-agreement. [2][4]

## Quotable sentences

- Lightricks' LTX-2.5 offers hosted API variants ltx-2-5-fast and ltx-2-5-pro supporting synchronized audio-video output up to 4K across five aspect ratios and native multi-shot scenes. [1][5]
- Open-weight LTX-2.5 checkpoints are published on Hugging Face (Lightricks/LTX-2.5) under the ltx-2.x-community-license-agreement alongside open-source docs, ComfyUI 2.5 workflows, and LTX-Desktop model/LoRA docs. [2][4][6][7]
- On November 27, 2026, Hugging Face engineers reported generating a 10-second LTX-2.5 audio-video clip in 22 to 23 seconds (after model loading) on half of an AWS Trainium3 trn3.48xlarge (64 NeuronCores) instance. [3]
- Independent cross-accelerator benchmarks, complete cross-version compatibility, and real-world service cost comparisons for LTX-2.5 remain unconfirmed as of November 29, 2026. [3][5]

## Timeline

- 2026-11-27: Hugging Face engineers publish a technical post demonstrating 10-second LTX-2.5 audio-video generation in 22 to 23 seconds on half of an AWS Trainium3 trn3.48xlarge instance. [3]

## Sources

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (checked 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (checked 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. published 2026-11-27. https://huggingface.co/blog/video-trainium3 (checked 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (checked 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (checked 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (checked 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (checked 2026-11-29; tier 3: official site)

## Cite this page

Mimirwiki. "LTX-2.5." Version f3af1551, 2026-11-29. https://mimirwiki.com/wiki/ltx-2-5

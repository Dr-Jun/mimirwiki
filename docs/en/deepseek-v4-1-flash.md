---
title: "DeepSeek-V4.1-Flash"
subtitle: "Open-weights multimodal Mixture-of-Experts model by DeepSeek with 552B base and 196B Engram parameters"
canonical_url: https://mimirwiki.com/wiki/deepseek-v4-1-flash
language: en
page_class: entity
revision_sha256: 0fe5bfdc17c05f49f613ffa519a73b8d7f870ffcd7cf778e04f706eadeb551ce
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/wiki/deepseek-v4-1-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> DeepSeek-V4.1-Flash is a multimodal Mixture-of-Experts (MoE) model with MIT-licensed open weights released by DeepSeek on September 10, 2026, followed by its technical report on September 17 (arXiv:2609.19969) and the 1017 update on October 17, 2026 (API name: deepseek-flash). Its asymmetric Causal Encoder-Decoder architecture combines 552B base parameters (8B active input, 16B active output) and 196B Engram parameters (748B total) with a 1M-token context window. On December 3, 2026, Axel Labs demonstrated running the 1017 weights on one 24GB RTX 4090 plus 468.1 GiB of server RAM.

DeepSeek-V4.1-Flash is an open-weights multimodal Mixture-of-Experts (MoE) model released by DeepSeek under the MIT license on September 10, 2026.

**Also known as:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Key facts

- **Developer:** DeepSeek [1]
- **Initial Release:** September 10, 2026 (1017 update: Oct 17, 2026) [1]
- **Architecture:** Asymmetric Causal Encoder-Decoder MoE + Engram [1]
- **Parameter Count:** 552B base + 196B Engram (748B total) [2]
- **Active Parameters:** 8B for input, 16B for output [1]
- **License / Context:** MIT license / up to 1M tokens [3]

## Basic facts

- **Category:** Multimodal MoE language model [1]
- **License:** MIT (open weights) [3]
- **Technical Report:** arXiv:2609.19969 (September 17, 2026) [2]
- **API Model Name:** deepseek-flash [5]
- **Updated Checkpoint:** DeepSeek-V4.1-Flash-1017 (October 17, 2026) [4]
- **Dec 2026 Demo:** Axel Labs: 1x RTX 4090 + 468.1 GiB host RAM [7]

## Asymmetric MoE Architecture and Parameter Breakdown

DeepSeek introduced DeepSeek-V4.1-Flash on September 10, 2026 as the smallest member of its new multimodal architecture family with native visual understanding, publishing the accompanying technical report on September 17, 2026 (arXiv:2609.19969).[1][2]

The model uses an asymmetric Causal Encoder-Decoder Mixture-of-Experts (MoE) design, activating 8 billion parameters for input processing and 16 billion parameters for output generation while reducing KV-cache memory requirements.[1] The technical report distinguishes **552 billion base network parameters** from **196 billion Engram parameters** (748 billion combined total), with a maximum context window of 1 million tokens.[2]

## Open Weights, 1017 Update, and API Access

DeepSeek published the initial DeepSeek-V4.1-Flash weights on Hugging Face under the MIT license.[3] On October 17, 2026, the company released an updated checkpoint, `DeepSeek-V4.1-Flash-1017`, alongside API documentation identifying `deepseek-flash` as the hosted API model name.[4][5][6] Open-weight self-hosting and DeepSeek's hosted API serve as separate deployment channels.[4][5]

## December 3, 2026 Single-RTX 4090 Server Demonstration

DeepSeek-V4.1-Flash returned to industry headlines in early December 2026 after Axel Labs published a December 3 demonstration running `deepseek-ai/DeepSeek-V4.1-Flash-1017` (748B combined parameters in original FP8 + MXFP4 release precision without re-quantization) on a single 24GB NVIDIA GeForce RTX 4090 GPU paired with an AMD EPYC 9534 server CPU.[7]

Axel Labs reported 468.1 GiB of resident host RAM usage via its Axel Engine and a recorded run generating 6,862 output tokens in 91.61 seconds (78.76 tokens/sec decode, 74.91 tokens/sec end to end including a 4.50-second time to first token) for a single non-thinking chat prompt.[7]

## Scope Caveats and Unverified Claims

Throughput reported in Axel Labs' demonstration is bound to that specific server CPU, 468.1 GiB host memory footprint, single-request setting, and prompt.[7] As of December 5, 2026, independent third-party reproduction or equivalent throughput on standard consumer desktop PCs has not been verified.

## Frequently asked questions

### Why is DeepSeek-V4.1-Flash described as both 552B and 748B parameters?

DeepSeek's technical report distinguishes 552 billion base MoE parameters (8B active on input, 16B on output) from 196 billion Engram parameters; 748 billion is the combined total of both components. [1][2][7]

### Is DeepSeek-V4.1-Flash open source and how is it accessed via API?

DeepSeek released the original and 1017 checkpoints on Hugging Face under the MIT license, while hosted API access uses the model name deepseek-flash. [3][4][5]

### Does Axel Labs' December 2026 demo mean DeepSeek-V4.1-Flash runs on a standard gaming PC?

No. Although the demo used a single 24GB RTX 4090 GPU, it relied on an AMD EPYC 9534 server CPU and 468.1 GiB of resident host RAM, which far exceeds typical consumer PC memory. [7]

### What changed in DeepSeek-V4.1-Flash-1017?

Released on October 17, 2026, DeepSeek-V4.1-Flash-1017 is an updated checkpoint published on Hugging Face alongside updated DeepSeek API release notes. [4][5][6]

## Quotable sentences

- DeepSeek released DeepSeek-V4.1-Flash on September 10, 2026 under the MIT license with native visual understanding and an asymmetric Causal Encoder-Decoder MoE architecture. [1][3]
- Technical report arXiv:2609.19969 distinguishes 552B base parameters (8B active input, 16B active output) and 196B Engram parameters (748B combined) with a 1M-token context window. [1][2]
- DeepSeek released the updated DeepSeek-V4.1-Flash-1017 checkpoint on October 17, 2026 and maps hosted API access to the model name deepseek-flash. [4][5][6]
- On December 3, 2026, Axel Labs demonstrated running the 748B FP8+MXFP4 weights on one 24GB RTX 4090 and an AMD EPYC 9534 CPU with 468.1 GiB resident host RAM. [7]

## Timeline

- 2026-09-10: DeepSeek announces DeepSeek-V4.1-Flash with MIT-licensed multimodal MoE weights. [1][3]
- 2026-09-17: DeepSeek submits technical report arXiv:2609.19969 detailing 552B base + 196B Engram parameters and 1M context. [2]
- 2026-10-17: DeepSeek releases DeepSeek-V4.1-Flash-1017 checkpoint and updates API docs for deepseek-flash. [4][5][6]
- 2026-12-03: Axel Labs demonstrates running DeepSeek-V4.1-Flash-1017 (748B) on one 24GB RTX 4090 + AMD EPYC 9534 using 468.1 GiB host RAM. [7]

## Sources

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. published 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (checked 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. published 2026-09-17. https://arxiv.org/html/2609.19969 (checked 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. published 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (checked 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. published 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (checked 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. published 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (checked 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. published 2026-10-17. https://api-docs.deepseek.com/updates/ (checked 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. published 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (checked 2026-12-05; tier 3: official site)

## Cite this page

Mimirwiki. "DeepSeek-V4.1-Flash." Version 0fe5bfdc, 2026-12-05. https://mimirwiki.com/wiki/deepseek-v4-1-flash

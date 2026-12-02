---
title: "AWS Trainium"
subtitle: "Custom data-center AI training and inference accelerator family designed by Amazon Web Services"
canonical_url: https://mimirwiki.com/wiki/aws-trainium
language: en
page_class: entity
revision_sha256: 324a3382939ed0d10366865ac99f8faf7147c6414170f403c6403672f68f56b0
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/aws-trainium.md
  txt: https://mimirwiki.com/wiki/aws-trainium.txt
  json: https://mimirwiki.com/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/wiki/aws-trainium.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Spanning Trn1, Trn2, and the 3nm Trainium3 generation (scaling up to 144 chips per Trn3 UltraServer), AWS Trainium is programmed through the AWS Neuron SDK supporting PyTorch, JAX, HuggingFace, and vLLM. On December 1, 2026, at AWS re:Invent, Amazon introduced Trainium3SR in limited preview, pairing Trainium3 for prompt prefill with a specialized SRAM-based chip for token decode, reporting up to 2,200 output tokens per second on Amazon Ergo. Amazon also stated that Trainium4 targets 10x Trainium3 compute ahead of a planned 2027 launch.

AWS Trainium is a family of custom data-center artificial intelligence accelerators designed by Amazon Web Services (AWS) for deep learning training and inference workloads on Amazon EC2 and Amazon Bedrock.

**Also known as:** Trainium, Trainium3, Trainium3SR, Trainium4

## Key facts

- **Designer:** Amazon Web Services (AWS) [1]
- **Trn3 UltraServer scale:** Up to 144 3nm Trainium3 chips (362 FP8 PFLOPs) [4]
- **Trainium3SR announcement:** December 1, 2026 (SRAM decode companion chip) [1]
- **Trainium4 target:** 10x Trainium3 compute; planned 2027 launch (as of 2026-12-02) [1]
- **Software stack:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Basic facts

- **Product family:** AWS Trainium [1]
- **Developer:** Amazon Web Services (AWS) [1]
- **Category:** Data-center AI training and inference accelerators [4]
- **Generations:** Trn1, Trn2, Trainium3 (3nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** Up to 144 chips; NeuronSwitch-v1; 2 TB/s per chip [4]
- **Trainium3SR role:** Trainium3 prefill + SRAM-based chip decode [1]
- **Trainium4 forecast:** 10x Trainium3 compute (supplier target, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## AWS Trainium overview and AWS custom-silicon portfolio

AWS Trainium is Amazon Web Services' purpose-built AI accelerator family for training and serving large-scale machine learning and generative AI models.[1][4] Together with Graviton processors for general-purpose compute and Nitro chips for security and networking, Trainium is part of Amazon's custom-silicon portfolio, which Amazon reported exceeded a $25 billion annual revenue run rate in the second quarter of 2026.[1]

Across generations, AWS has deployed Trn1 instances (up to 16 Trainium chips and 100 Gbps networking), Trn2 UltraServers, and Trn3 UltraServers built on AWS's first 3nm AI chip, Trainium3.[4][6]

## AWS Trainium3 UltraServers and AWS Neuron SDK

According to AWS EC2 documentation, Amazon EC2 Trn3 UltraServers scale up to 144 Trainium3 chips delivering up to 362 FP8 PFLOPs and connect via NeuronSwitch-v1 and NeuronLink-v4 at 2 TB/s of bandwidth per chip, scaling across EC2 UltraClusters 3.0.[4] AWS states that Trn3 UltraServers deliver up to 4.4x higher performance, 3.9x higher memory bandwidth, and 4x better performance per watt than Trn2 UltraServers.[4]

Workloads on Trainium run through the AWS Neuron SDK, which provides an open-source-based compiler, runtime, profiling tools (Neuron Explorer), and the Neuron Kernel Interface (NKI) with native support for PyTorch, JAX, HuggingFace Optimum Neuron, and vLLM without code rewrites.[4][5]

## AWS Trainium3SR inference architecture and Trainium4 roadmap

On December 1, 2026, at AWS re:Invent, Amazon unveiled Trainium3SR in limited preview to address the memory-bandwidth bottleneck of token generation.[1][2][3] In Trainium3SR's disaggregated inference stack, Trainium3 handles compute-intensive prompt prefill while a specialized on-chip SRAM-based companion chip handles the decode phase, tied together by one high-speed scale-out network and SDK.[1] Amazon reported that its Amazon Ergo open-weight model generates over 400 output tokens per second on Trainium3 alone and up to 2,200 output tokens per second when paired with Trainium3SR.[1][7]

In the same December 1 announcement, Amazon stated that its next-generation Trainium4 accelerator targets 10x the compute of Trainium3 for training and inference ahead of a planned 2027 launch (forecast for the second half of 2027).[1]

## AWS Trainium unconfirmed performance and availability details

All performance comparisons for Trainium3, Trainium3SR (including the 2,200 tokens per second Amazon Ergo figure), and Trainium4's 10x compute goal are supplier-reported specifications or targets as of December 2, 2026.[1][4]

Independent third-party benchmarks for Trainium3SR, general availability dates, supply volumes, and public on-demand pricing for Trainium3SR and Trainium4 remain unconfirmed.[1][2]

## Frequently asked questions

### How do Trainium3 and Trainium3SR divide AI inference work?

Trainium3 handles the compute-intensive prefill phase (reading the prompt), while Trainium3SR's specialized SRAM-based chip handles the memory-bandwidth-bound decode phase (generating output tokens) within a single integrated stack. [1]

### What performance did Amazon report for Trainium3SR?

Amazon reported that its Amazon Ergo model runs at over 400 output tokens per second on Trainium3 alone and reaches up to 2,200 output tokens per second when paired with Trainium3SR. [1][7]

### What is the current status of AWS Trainium4?

Amazon stated on December 1, 2026, that Trainium4 targets 10x the compute of Trainium3 and is planned for launch in 2027, with production and general availability still ahead. [1]

### What software frameworks work with AWS Trainium?

Developers use the AWS Neuron SDK, which supports PyTorch, JAX, HuggingFace Transformers and Optimum Neuron, vLLM, and custom kernels via the Neuron Kernel Interface (NKI). [4][5]

## Quotable sentences

- Amazon's custom-silicon portfolio (Trainium, Graviton, and Nitro) exceeded a $25 billion annual revenue run rate in Q2 2026. [1]
- Amazon EC2 Trn3 UltraServers scale up to 144 3nm Trainium3 chips (362 FP8 PFLOPs) with 2 TB/s per-chip NeuronLink-v4 bandwidth. [4]
- On December 1, 2026, Amazon introduced Trainium3SR, pairing Trainium3 for prefill with a specialized SRAM-based chip for decode. [1][2][3]
- Amazon reported that Amazon Ergo achieves up to 2,200 output tokens per second on Trainium3 and Trainium3SR combined, versus over 400 tokens per second on Trainium3 alone. [1][7]
- Amazon stated that Trainium4 targets 10x the compute of Trainium3 ahead of a planned 2027 launch. [1]

## Timeline

- 2026-Q2: AWS custom-silicon portfolio (Trainium, Graviton, Nitro) exceeds a $25 billion annual revenue run rate. [1]
- 2026-12-01: Amazon unveils Trainium3SR (SRAM-based decode companion chip) at AWS re:Invent and updates Trainium4's 10x compute target for 2027. [1][2][3]
- 2027: Planned launch window for AWS Trainium4. [1]

## Sources

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). published 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (checked 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. published 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (checked 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). published 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (checked 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (checked 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (checked 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (checked 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). published 2026-12-01. https://www.aboutamazon.com/amazon-ergo (checked 2026-12-02; tier 3: official site)

## Cite this page

Mimirwiki. "AWS Trainium." Version 324a3382, 2026-12-02. https://mimirwiki.com/wiki/aws-trainium

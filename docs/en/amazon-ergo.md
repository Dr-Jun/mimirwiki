---
title: "Amazon Ergo"
subtitle: "Open-weight mixture-of-experts language model by Amazon Frontier Model Research for coding and enterprise agents"
canonical_url: https://mimirwiki.com/wiki/amazon-ergo
language: en
page_class: entity
revision_sha256: 3edcb0360d78d496109dfde6bae8152d06152c510e4dc9cfe4961f46d81afc7f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/wiki/amazon-ergo.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Announced on December 1, 2026, Amazon Ergo is Amazon's first internally developed open-weight model, built with 1.1 trillion total parameters and 55 billion active parameters per token. It supports a 1 million token context window and up to 131,072 output tokens. Weights are downloadable from Hugging Face under the Amazon Ergo Open-Weights License, and AWS offers managed hosting on Amazon Bedrock at $1.00 per million input tokens and $3.00 per million output tokens (Global CRIS Standard tier). SGLang and Miles released day-zero runtime and post-training support alongside the launch.

Amazon Ergo (Amazon Ergo-1.0) is an open-weight mixture-of-experts (MoE) language model developed by Amazon Frontier Model Research (FMR) for software engineering and multi-step enterprise agent workflows.

**Also known as:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo

## Key facts

- **Developer:** Amazon Frontier Model Research (FMR) [1]
- **Release date:** December 1, 2026 [1]
- **Architecture:** MoE transformer (1.1T total, 55B active per token) [2]
- **Context and output:** 1M token context; 128K (131,072) max output [3]
- **Bedrock pricing:** $1.00 input / $3.00 output per 1M tokens (Global CRIS) [3]

## Basic facts

- **Model name:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **Developer:** Amazon Frontier Model Research (FMR) [1]
- **Release date:** December 1, 2026 [1]
- **Model type:** Open-weight text-to-text MoE transformer [3]
- **Total parameters:** 1.1 trillion [2]
- **Active parameters:** 55 billion per token (256 routed top-8 + 1 shared) [2]
- **Context window:** 1,000,000 tokens [3]
- **Max output tokens:** 131,072 tokens (128K) [3]
- **License:** Amazon Ergo Open-Weights License (effective Dec 1, 2026) [4]
- **Knowledge cutoff:** May 2026 (AWS card) / June 2026 (Hugging Face card) [3]

## Amazon Ergo overview and December 2026 release

Amazon Ergo (officially listed on Amazon Bedrock as Amazon Ergo-1.0) was announced on December 1, 2026, by Amazon Frontier Model Research (FMR) during AWS re:Invent. TechCrunch reported that Ergo is Amazon's first internally developed open-weight AI model, designed for long-horizon software engineering and enterprise agent workflows.[1][7]

Unlike proprietary-only releases, Amazon published the model weights on Hugging Face under the repository Amazon-FMR/Ergo in MXFP4, MXFP8, and BF16 precisions while simultaneously launching managed inference on Amazon Bedrock. On the same day, the SGLang and Miles teams, collaborating with Amazon FMR and NVIDIA, announced day-zero serving support on NVIDIA Vera Rubin, GB300, B300, and B200 hardware as well as day-zero reinforcement learning post-training support.[2][3][6]

## Amazon Ergo architecture and technical specifications

Amazon Ergo uses a sparse mixture-of-experts (MoE) transformer architecture containing 1.1 trillion total parameters, of which 55 billion are activated for each token. According to the Hugging Face model card and SGLang technical blog, each layer comprises 256 routed experts (with 8 active per token) plus 1 shared expert, combined with hybrid sliding-window and global attention.[2][6]

Amazon Ergo is a text-in, text-out model supporting a 1 million token input context window and up to 128K (131,072) output tokens. AWS documentation lists primary use cases in software engineering (feature implementation, refactoring, migration, and DevOps automation) and professional workflows such as invoice processing and support triage, with compatibility for coding harnesses including Claude Code (via LiteLLM proxy), Codex, Kiro, and OpenCode.[3][5]

Documentation across Amazon's own channels contains a minor discrepancy regarding the model's knowledge cutoff: the AWS Bedrock model card states May 2026, whereas the Hugging Face Amazon-FMR/Ergo model card lists June 2026. Neither source resolves the difference as of December 2, 2026.[2][3]

## Amazon Ergo reported benchmarks, speed, and pricing

In its launch announcement, Amazon FMR reported that Amazon Ergo ranked first among U.S. open-weight models across seven coding benchmarks it evaluated, and first or second among all compared open-weight models. On DeepSWE (pass@1), Amazon reported 74.2 for Ergo (second to Kimi K3.1 Pro at 77.9), and on the independently run AutomationBench-AA leaderboard, Amazon reported a score of 70.0.[1]

On Amazon Bedrock, AWS states that Amazon Ergo-1.0 runs at over 400 output tokens per second on AWS Trainium3 infrastructure, and AWS chips vice president Ron Diamant told TechCrunch that a turbo mode reaches over 2,000 output tokens per second (2,200 output tokens per second). Separately, SGLang reported up to 76,115 tokens per second per GPU on NVIDIA Vera Rubin and 43,874 tokens per second per GPU on GB300 using MXFP4 weights on SemiAnalysis AgentX coding-agent traces.[3][6][7]

On-demand Bedrock pricing is listed at $1.00 per million input tokens and $3.00 per million output tokens for Global CRIS Standard tier ($1.10 input and $3.30 output for US CRIS), with Standard, Flex, and Batch tiers offered at the same rate. These figures reflect managed Bedrock rates and benchmark test conditions rather than verified total cost of ownership for self-hosted deployments or independent enterprise-wide superiority.[3]

## Amazon Ergo licensing, privacy, and responsible AI

Amazon Ergo is distributed under the Amazon Ergo Open-Weights License, effective December 1, 2026. The license grants free permission to use, run, deploy, modify, fine-tune, distribute, sublicense, and sell copies of the model, subject to retaining the license notice and complying with the attached Exhibit A Acceptable Use Policy.[4]

The license includes a commercial threshold for hosted inference providers: if a licensee or its affiliates operate a Model as a Service business (providing third-party API or hosted endpoint access) with aggregate gross revenue exceeding $20 million in any consecutive 12-month period, a separate written agreement with Amazon is required. Internal use, research, and using Ergo to power features within a licensee's own products are excluded from that clause.[4]

According to the AWS Bedrock model card and the AWS Responsible AI Service Card for Amazon Ergo 1.0, managed Bedrock deployments operate with Zero Data Retention (ZDR) and Zero Operator Access (ZOA), meaning customer prompts and outputs are not stored or used for training. AWS notes that not all service-card protections apply when organizations self-host downloaded Hugging Face weights or deploy customized variants via SageMaker AI, where operational responsibility shifts to the deploying organization.[3][5]

## Frequently asked questions

### Is Amazon Ergo fully open source?

Amazon Ergo is an open-weight model released under the Amazon Ergo Open-Weights License rather than an OSI-approved open-source license. It allows free use, modification, distribution, and commercial deployment, but requires compliance with an Acceptable Use Policy and a separate written agreement for Model as a Service providers exceeding $20 million in annual gross revenue. [4]

### How large is Amazon Ergo and what context length does it support?

Amazon Ergo is a mixture-of-experts transformer with 1.1 trillion total parameters and 55 billion active parameters per token (8 of 256 routed experts plus 1 shared expert per layer). It supports a 1 million token context window and up to 131,072 output tokens. [2][3]

### How much does Amazon Ergo cost on Amazon Bedrock?

On Amazon Bedrock, Amazon Ergo-1.0 is priced at $1.00 per million input tokens and $3.00 per million output tokens under the Global CRIS Standard tier, or $1.10 input and $3.30 output under the US CRIS Standard tier. Self-hosting costs depend on the user's own hardware and serving stack. [3]

### Why do Amazon's documents list two different knowledge cutoff dates for Amazon Ergo?

The AWS Bedrock model card lists a May 2026 knowledge cutoff, while the Hugging Face Amazon-FMR/Ergo model card lists June 2026. As of December 2, 2026, Amazon has not publicly reconciled the one-month difference. [2][3]

## Quotable sentences

- Amazon Frontier Model Research announced Amazon Ergo on December 1, 2026, releasing open weights on Hugging Face and managed hosting on Amazon Bedrock. [1][2][3]
- Amazon Ergo uses a 1.1 trillion total / 55 billion active parameter MoE architecture with 1 million token context and 131,072 maximum output tokens. [2][3][6]
- Amazon Bedrock lists Amazon Ergo-1.0 at $1.00 per million input tokens and $3.00 per million output tokens (Global CRIS) with Zero Data Retention and Zero Operator Access. [3][5]
- The Amazon Ergo Open-Weights License permits commercial use and distribution but requires a separate written agreement for Model as a Service providers exceeding $20 million in 12-month gross revenue. [4]
- SGLang and Miles launched day-zero serving and RL post-training support for Amazon Ergo on NVIDIA Vera Rubin and Blackwell GPUs on December 1, 2026. [6]
- AWS Bedrock documentation lists a May 2026 knowledge cutoff for Amazon Ergo-1.0, while the Hugging Face model card lists June 2026. [3][2]

## Timeline

- 2026-12-01: Amazon Frontier Model Research announces Amazon Ergo (Ergo-1.0), publishing open weights on Hugging Face, launching managed inference on Amazon Bedrock, and enacting the Amazon Ergo Open-Weights License. [1][2][3][4]
- 2026-12-01: SGLang and Miles teams announce day-zero serving and reinforcement learning post-training support for Amazon Ergo across NVIDIA Vera Rubin, GB300, B300, and B200 GPUs. [6]

## Sources

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). published 2026-12-01. https://www.aboutamazon.com/amazon-ergo (checked 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. published 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (checked 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. published 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (checked 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. published 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (checked 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. published 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (checked 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. published 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (checked 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. published 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (checked 2026-12-02; tier 2: academic or news)

## Cite this page

Mimirwiki. "Amazon Ergo." Version 3edcb036, 2026-12-02. https://mimirwiki.com/wiki/amazon-ergo

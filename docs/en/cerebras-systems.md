---
title: "Cerebras Systems"
subtitle: "American AI hardware company developing wafer-scale processors and inference systems"
canonical_url: https://mimirwiki.com/wiki/cerebras-systems
language: en
page_class: entity
revision_sha256: 5443000978f00672447db2acf7e7c904ae59d156c984c6688cbb402388b1a494
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/wiki/cerebras-systems.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems is a Sunnyvale, California AI semiconductor and systems company (NASDAQ: CBRS) known for its Wafer-Scale Engine processors and CS-3 systems. On December 1, 2026, Cerebras and NVIDIA announced a multiyear collaboration combining NVIDIA GB300 NVL72 racks for prompt processing with Cerebras CS-3 systems for token generation via NVIDIA Dynamo.

Cerebras Systems (NASDAQ: CBRS) is an American artificial intelligence hardware company headquartered in Sunnyvale, California, that designs wafer-scale AI chips known as the Wafer-Scale Engine (WSE) and rack-scale computing systems. Its systems are built for neural network training and low-latency inference, including disaggregated inference deployments that separate prompt processing from token generation. On December 1, 2026, Cerebras Systems and NVIDIA announced a multiyear collaboration pairing NVIDIA accelerated computing and Dynamo software with Cerebras systems for agentic inference.

**Also known as:** Cerebras, CBRS

## Key facts

- **Headquarters:** Sunnyvale, California, US [5]
- **Ticker symbol:** NASDAQ: CBRS (as of 2026-12-01) [1]
- **Core processor:** Wafer-Scale Engine (WSE-3) (as of 2026-12-03) [6]
- **NVIDIA collaboration:** Announced December 1, 2026 (as of 2026-12-01) [1]

## Basic facts

- **Company name:** Cerebras Systems [1]
- **Ticker:** NASDAQ: CBRS (as of 2026-12-01) [1]
- **Headquarters:** 1237 E. Arques Ave, Sunnyvale, CA [5]
- **Co-founder and CTO:** Sean Lie (as of 2026-12-01) [1]
- **Current system:** CS-3 (WSE-3) (as of 2026-12-03) [6]
- **2027 roadmap systems:** CS-4 and CS-5 (as of 2026-12-01) [1]
- **Cluster components:** CS-X, MemoryX, SwarmX [6]
- **Key software partner:** NVIDIA Dynamo (disaggregated) (as of 2026-12-01) [1]

## Cerebras Systems wafer-scale architecture and cluster design

Cerebras Systems builds AI compute clusters around its Wafer-Scale Engine (WSE) processors housed in rack-mounted CS-series nodes.[6] In its developer documentation, Cerebras describes the CS-3 system as incorporating the WSE-3 processor, introducing a new instruction set architecture, expanding SIMD (Single Instruction, Multiple Data) width, increasing core count by 20%, and raising ingress/egress bandwidth by 30% compared with the CS-2 system.[6]

A Cerebras Wafer-Scale Cluster combines CS-series compute nodes with MemoryX technology for storing and streaming model weights, SwarmX technology for interconnecting multiple CS nodes, input preprocessing servers, and management servers.[6] The architecture is designed to scale neural network training and inference across large numbers of cores without traditional distributed GPU memory partitioning.[6]

## Cerebras Systems approach to disaggregated inference

Cerebras Systems introduced disaggregated inference in a November 17, 2026 technical blog post to separate the two stages of AI model inference across different hardware types.[4] In an inference request, prompt processing (prefill) ingests the input and generates intermediate model state, while response generation (decode) produces output tokens sequentially.[4]

According to Cerebras Systems, pairing GPUs for prefill with Cerebras systems for decode allows operators to increase token throughput per megawatt in power-constrained data centers while maintaining Cerebras generation speeds.[4] Cerebras reported that its production disaggregated deployment delivered five times more tokens per megawatt at the same generation speeds on Cerebras Inference Cloud, while noting that observed speedups vary by workload, configuration, date, and tested models.[4][5]

## Cerebras Systems and NVIDIA multiyear collaboration

On December 1, 2026, Cerebras Systems and NVIDIA jointly announced a multiyear strategic collaboration to accelerate agentic inference through disaggregated architecture.[1][2] NVIDIA Vice President Ian Buck also highlighted the partnership during his GTC Washington, D.C. presentation on December 1, 2026, noting that NVIDIA Dynamo software splits inference work between NVIDIA and Cerebras systems.[3]

Under the initial deployment announced by both companies, NVIDIA GB300 NVL72 rack-scale systems handle prompt processing (prefill) and Cerebras CS-3 systems handle token generation (decode), with NVIDIA Dynamo coordinating both stages and transferring key-value (KV) state across an interconnected cluster.[1][2] Cerebras co-founder and CTO Sean Lie stated that reasoning models generate more tokens and agents carry larger contexts across steps, making heterogeneous disaggregated setups suited for agentic services.[1]

## Cerebras Systems 2027 roadmap and deployment status

Cerebras Systems and NVIDIA stated on December 1, 2026 that the joint disaggregated inference solution will become available in Cerebras Cloud in 2026 and that deployments in customer data centers have begun.[1][2] Their 2027 roadmap covers pairing NVIDIA Vera Rubin NVL72 systems with upcoming Cerebras CS-4 and CS-5 systems, while both companies explore NVIDIA NVLink Fusion and the open NVIDIA MGX rack-scale architecture.[1][2]

As of December 3, 2026, public announcements from Cerebras Systems and NVIDIA have not disclosed exact customer installation dates, pricing, customer adoption scope, or independent third-party benchmarks of the combined GB300 NVL72 and CS-3 deployment.[1][2][5]

## Frequently asked questions

### What does Cerebras Systems build?

Cerebras Systems builds wafer-scale AI processors called Wafer-Scale Engines (WSE) and complete computing systems such as the CS-3, along with MemoryX and SwarmX cluster infrastructure for AI training and inference. [6]

### What is disaggregated inference in the Cerebras and NVIDIA collaboration?

Disaggregated inference splits an AI request into two stages handled by different hardware: NVIDIA GB300 NVL72 systems process the input prompt (prefill), and Cerebras CS-3 systems generate output tokens (decode), coordinated by NVIDIA Dynamo software. [1][4]

### What is included in the 2027 Cerebras and NVIDIA roadmap?

The 2027 roadmap includes pairing NVIDIA Vera Rubin NVL72 systems with Cerebras CS-4 and CS-5 systems, as well as exploring NVIDIA NVLink Fusion and the open NVIDIA MGX rack-scale architecture. [1][2]

### Is the joint Cerebras and NVIDIA solution already deployed?

Both companies announced on December 1, 2026 that customer data center deployments have begun and that the solution will be available in Cerebras Cloud during 2026, though specific installation dates and pricing were not disclosed. [1][2]

## Quotable sentences

- Cerebras Systems (NASDAQ: CBRS) is headquartered at 1237 E. Arques Ave in Sunnyvale, California. [1][5]
- The Cerebras CS-3 system uses the WSE-3 processor, expanding core count by 20% and ingress/egress bandwidth by 30% over the CS-2. [6]
- On November 17, 2026, Cerebras reported that its production disaggregated inference setup delivered five times more tokens per megawatt. [4]
- On December 1, 2026, Cerebras Systems and NVIDIA announced a multiyear collaboration pairing NVIDIA GB300 NVL72 for prefill with Cerebras CS-3 for decode via NVIDIA Dynamo. [1][2]
- The 2027 Cerebras and NVIDIA roadmap includes NVIDIA Vera Rubin NVL72 alongside Cerebras CS-4 and CS-5 systems. [1][2]

## Timeline

- 2026-11-17: Cerebras publishes its disaggregated inference blog detailing GPU prefill paired with Cerebras decode in production. [4]
- 2026-12-01: Cerebras Systems and NVIDIA announce a multiyear collaboration on disaggregated agentic inference using GB300 NVL72, CS-3, and NVIDIA Dynamo. [1][2][3]

## Sources

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. published 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (checked 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. published 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (checked 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. published 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (checked 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. published 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (checked 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (checked 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (checked 2026-12-03; tier 3: official site)

## Cite this page

Mimirwiki. "Cerebras Systems." Version 54430009, 2026-12-03. https://mimirwiki.com/wiki/cerebras-systems

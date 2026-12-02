---
title: "DR Tulu 2"
subtitle: "Open 4-billion-parameter deep research agent by the Allen Institute for AI trained in simulated search environments"
canonical_url: https://mimirwiki.com/wiki/dr-tulu-2
language: en
page_class: entity
revision_sha256: e3b1b161f404455c04ae5b48fd2ca3927da855a71b4bcc8bbd26b798aaaa958f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/wiki/dr-tulu-2.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> Announced on December 1, 2026, DR Tulu 2 pairs the 4-billion-parameter model DR-Tulu2-4B (post-trained directly from Qwen3.5-4B via reinforcement learning without supervised fine-tuning or distillation) with DR-Anything, a separate framework that builds local simulated search environments. Ai2 released weights under Apache 2.0, training and evaluation code on GitHub, a technical report, and three ODC-By domain datasets (general web, science, and finance). Ai2 reported state-of-the-art scores among compared open DR agents on 9 of 10 benchmarks and no observed sim-to-real gap.

DR Tulu 2 (released as the model DR-Tulu2-4B) is an open deep research (DR) agent developed by the Allen Institute for AI (Ai2) and academic collaborators to perform multi-turn search, reading, and synthesis across web and domain corpora.

**Also known as:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## Key facts

- **Developer:** Allen Institute for AI (Ai2) and university collaborators [4]
- **Release date:** December 1, 2026 [1]
- **Base model and size:** Qwen3.5-4B (4B dense parameters, 128K context) [4]
- **Training method:** Direct RL in simulated environments via DR-Anything [1]
- **Model license:** Apache 2.0 (datasets licensed separately under ODC-By) [4]

## Basic facts

- **Project name:** DR Tulu 2 (model: DR-Tulu2-4B) [1]
- **Framework:** DR-Anything (simulated search environment generator) [1]
- **Developer:** Ai2, UW, University of Waterloo, CMU [4]
- **Release date:** December 1, 2026 [1]
- **Base model:** Qwen3.5-4B [4]
- **Parameters:** 4 billion (dense) [4]
- **Training rollout:** 128K-token context; up to 150 tool calls per rollout [4]
- **Released domains:** General web, scientific literature, financial filings [1]
- **Model license:** Apache 2.0 [4]
- **Dataset license:** ODC-By (web, science, and finance corpora) [5]

## DR Tulu 2 overview and December 2026 release

DR Tulu 2 was released on December 1, 2026, by the Allen Institute for AI (Ai2) together with researchers from the University of Washington, the University of Waterloo, and Carnegie Mellon University as the second of four open releases in Ai2's Beyond the Model event. The release comprises the 4-billion-parameter agent model DR-Tulu2-4B, the DR-Anything environment-generation framework, open evaluation and training code, a technical report, and three domain search environments.[1][4]

Ai2 distinguishes the agent model from the environment framework: DR-Tulu2-4B is the model that iteratively issues search queries, opens pages, and synthesizes answers over multiple turns, whereas DR-Anything is the separate framework used to synthesize research questions, verifiers, and local document corpora for training.[1][2]

## DR Tulu 2, DR-Anything, and simulated reinforcement learning

Training deep research agents with reinforcement learning (RL) against live commercial web search APIs is constrained by per-query fees, rate limits, and network latency. DR-Anything addresses this bottleneck by taking a document collection and a small set of seed questions, synthesizing grounded research questions and grading verifiers, and expanding a local searchable corpus (served via local BM25 indexes) with web pages an agent is likely to query.[1][2][3]

DR-Tulu2-4B is post-trained with reinforcement learning applied directly to Qwen3.5-4B, with no supervised fine-tuning (SFT) and no distillation from a larger teacher model. According to the Hugging Face model card, the dense 4B model is trained with a 128K-token context window and up to 150 tool calls per rollout, interacting with local search and web-terminal tools.[4]

## DR Tulu 2 reported benchmarks and training efficiency

In its technical report and launch post, Ai2 reported that DR-Tulu2-4B achieved state-of-the-art accuracy among compared open deep research agents on 9 of 10 benchmarks spanning general web, financial, and scientific research. Ai2 stated that DR-Tulu2-4B outperformed the strongest open baseline it evaluated (Tongyi DeepResearch with a page summarizer) by 9.7 points on average across the ten benchmarks, and outperformed an agent built on the much larger Nemotron 3 Super 120B-A12B by more than 8 points on average.[1][2]

In Figure 4(a) of the technical report, Ai2 compared live-web training against simulated training across three tasks at 200 training updates, reporting an average accuracy of 38.2 for simulated training versus 35.4 for live-web training, indicating no observed sim-to-real gap in those experiments. The authors also reported 233x faster search wait time per rollout (0.8 seconds versus 186 seconds) and 260x lower experimental search cost ($17.52 versus $4,548) when moving search offline.[2]

## DR Tulu 2 open artifacts, licensing, and unverified limits

Ai2 published DR-Tulu2-4B weights on Hugging Face and its Prime-RL training recipes, Verifiers evaluation client, and local BM25 index builder on GitHub under the Apache 2.0 license, subject to Ai2's Responsible Use Guidelines for research and educational use. The three accompanying domain datasets on Hugging Face (allenai/dr-tulu2-web, allenai/dr-tulu2-science, and allenai/dr-tulu2-finance) are distributed separately under the ODC-By license.[3][4][5][6][7]

As of December 2, 2026, all accuracy and cost figures originate from Ai2's own technical report and controlled experimental setup. Independent third-party replication, generalization to non-English languages or unseen document distributions, and end-to-end production serving costs (as opposed to experimental search API fees) remain unverified.[2]

## Frequently asked questions

### What is the difference between DR Tulu 2 and DR-Anything?

DR Tulu 2 (released as DR-Tulu2-4B) is the 4-billion-parameter deep research agent model that searches and synthesizes answers. DR-Anything is the separate framework Ai2 built to automatically generate training questions, verifiers, and local simulated search environments. [1][2]

### What base model and training method does DR-Tulu2-4B use?

DR-Tulu2-4B is post-trained directly from Qwen3.5-4B using reinforcement learning in simulated search environments, without supervised fine-tuning (SFT) or distillation from a teacher model. [4]

### How did simulated training compare with live web search training in Ai2's tests?

In Figure 4(a) of Ai2's technical report at 200 updates across three tasks, simulated training reached 38.2 average accuracy versus 35.4 for live-web training, while cutting search wait time 233-fold and experimental search costs from $4,548 to $17.52. [2]

### What licenses apply to DR Tulu 2 weights, code, and datasets?

The DR-Tulu2-4B model weights and GitHub repository are licensed under Apache 2.0, while the three released Hugging Face datasets (web, science, and finance) carry the ODC-By license. [3][4][5][6][7]

## Quotable sentences

- Ai2 released DR Tulu 2 (DR-Tulu2-4B) and DR-Anything on December 1, 2026, along with code, a technical report, and web, science, and finance environments. [1][2][3]
- DR-Tulu2-4B is post-trained directly from Qwen3.5-4B via reinforcement learning without SFT or distillation, using a 128K context and up to 150 tool calls per rollout. [4][1]
- Ai2 reported state-of-the-art results among compared open deep research agents on 9 of 10 benchmarks and an average 9.7-point gain over Tongyi DeepResearch. [1][2]
- In Ai2's Figure 4(a) comparison at 200 updates across three tasks, simulated training scored 38.2 versus 35.4 for live-web training, with 233x faster and 260x cheaper experimental search. [2]
- DR-Tulu2-4B weights and GitHub code are released under Apache 2.0, while the web, science, and finance Hugging Face datasets are licensed under ODC-By. [4][3][5][6][7]

## Timeline

- 2026-12-01: Allen Institute for AI (Ai2) and university collaborators release DR Tulu 2 (DR-Tulu2-4B), DR-Anything, technical report, Apache 2.0 code and weights, and three ODC-By simulated search datasets. [1][2][3][4]

## Sources

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). published 2026-12-01. https://allenai.org/blog/dr-tulu2 (checked 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). published 2026-12-01. https://allenai.org/papers/dr-tulu2 (checked 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). published 2026-12-01. https://github.com/allenai/dr-tulu2 (checked 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. published 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (checked 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. published 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (checked 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. published 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (checked 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. published 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (checked 2026-12-02; tier 3: official site)

## Cite this page

Mimirwiki. "DR Tulu 2." Version e3b1b161, 2026-12-02. https://mimirwiki.com/wiki/dr-tulu-2

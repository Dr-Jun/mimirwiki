---
title: "Step 5"
subtitle: "Multimodal agentic reasoning language model developed by StepFun with a 1M-token context window"
canonical_url: https://mimirwiki.com/wiki/step-5
language: en
page_class: entity
revision_sha256: 260d93a4a668d3af8b839a32b1b9f32c103604ce8e27a3b38b10a171e02d7707
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/step-5.md
  txt: https://mimirwiki.com/wiki/step-5.txt
  json: https://mimirwiki.com/wiki/step-5.json
  jsonld: https://mimirwiki.com/wiki/step-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5 is StepFun's flagship multimodal reasoning model for coding, agentic workflows, and long-context analysis. Under API model ID `step-5`, it supports a 1M-token context window, 64K max output tokens, and text, image, and video inputs at $1.00 input ($0.10 cache hit) and $2.70 output per 1M tokens. On Artificial Analysis, Step 5 improved to an Intelligence Index score of 40 and 112 tokens/s compared with 29 and 78 tokens/s for Step 5 Preview.

Step 5 is a flagship multimodal reasoning and agentic language model developed by Chinese AI company StepFun for software engineering, knowledge work, web design, scientific reasoning, and tool-driven workflows. Available through StepFun's API under model ID `step-5`, the model supports a 1 million-token context window, up to 64K output tokens, and text, image, and video inputs, with official pricing of $1.00 per 1 million cache-miss input tokens, $0.10 per 1 million cache-hit input tokens, and $2.70 per 1 million output tokens. Following the September 2026 Step 5 Preview release, the general Step 5 release showed higher benchmark scores and faster speed in independent Artificial Analysis evaluations as of December 3, 2026.

**Also known as:** step-5, StepFun Step 5, Step 5 Preview

## Key facts

- **Developer:** StepFun [2]
- **Context & output:** 1M context / 64K max output (as of 2026-12-03) [2]
- **API pricing (per 1M):** $1.00 in ($0.10 cache) / $2.70 out (as of 2026-12-03) [3]
- **Artificial Analysis:** Score 40 (vs. 29 for Preview) (as of 2026-12-03) [5]

## Basic facts

- **Developer:** StepFun [2]
- **Model ID:** step-5 [2]
- **Input modalities:** Text, image, video [2]
- **Output modality:** Text [2]
- **Context window:** 1M tokens (as of 2026-12-03) [2]
- **Max output tokens:** 64K tokens (as of 2026-12-03) [2]
- **API input / output:** $1.00 / $2.70 per 1M tokens (as of 2026-12-03) [3]
- **Preview architecture:** 92 blocks, Gated SWA + Sparse GQA [7]

## Step 5 technical specifications and multimodal input limits

Step 5 (`step-5`) is StepFun's flagship model for agentic workloads, software engineering, web design, 3D scenes, interactive prototypes, scientific reasoning, cybersecurity, and AI research.[1][2] According to StepFun developer documentation, Step 5 provides a 1 million-token context window, up to 64K output tokens, and accepts text, image, and video inputs while returning text outputs.[2]

For image inputs, Step 5 accepts up to 60 images per request via URL or Base64 in JPG/JPEG, PNG, WebP, or static GIF formats with configurable `low` and `high` detail levels.[2] For video inputs, the API accepts MP4, QuickTime, or Matroska files via URL, Base64, or `stepfile://` Files API references, with a URL limit of one MP4 file under 128 MB and a recommended duration of five minutes or shorter.[2] StepFun also provides dedicated reasoning guidance for Step 5 in its platform cookbook.[4]

## Architectural background documented in Step 5 Preview

In its technical blog post on Step 5 Preview, the StepFun Team detailed the architectural choices designed for long, tool-heavy agentic trajectories.[7] Step 5 Preview used a narrow-but-deep 92-transformer-block architecture interleaving Gated Sliding Window Attention (SWA) with sparse full-attention layers employing Sparse Grouped-Query Attention (Sparse GQA) to support efficient long-context training and inference.[7]

StepFun also described an agent-native data construction system guided by expert-defined principles and reinforcement learning improvements targeting long-rollout challenges including training-inference mismatch, rollout efficiency, context management, and credit assignment.[7]

## API pricing and prompt caching structure

According to StepFun's official pricing documentation as of December 3, 2026, both `step-5` and `step-5-preview` are priced at $1.00 per 1 million cache-miss input tokens, $0.10 per 1 million cache-hit input tokens (a 90% cache discount), and $2.70 per 1 million output tokens.[3][5]

StepFun notes that for `step-5` and `step-5-preview`, the cache-miss input rate includes writing new content to the prompt cache, output tokens bill both the model's reasoning process and final answer, and image inputs are billed as tokens (169 tokens per image by default, or scaled by image size when `detail` is enabled).[3]

## Artificial Analysis comparison between Step 5 and Step 5 Preview

Independent benchmarking platform Artificial Analysis evaluates the general Step 5 release and the deprecated September 2026 Step 5 Preview on separate pages.[5][6] As of December 3, 2026, Step 5 recorded an Artificial Analysis Intelligence Index score of 40 (up from 29 for Step 5 Preview), output speed of 112 tokens per second (up from 78 tokens per second), time to first answer token of 27.67 seconds (down from 51.31 seconds), average task time of 7.9 minutes (down from 24.1 minutes), and average evaluation cost of $1.48 per task (down from $3.94), using 79.8M output tokens across the suite versus 129M for Preview.[5][6]

Service availability via StepFun's API is distinct from downloadable model weight distribution: while Artificial Analysis lists Step 5 Preview as an open-weights release from September 2026, the exact completion timeline and licensing conditions for downloadable general-release Step 5 weight files, along with long-term external evaluations, remain unconfirmed as of December 3, 2026.[2][5][6]

## Frequently asked questions

### What are Step 5's context window, output limit, and supported modalities?

Step 5 (`step-5`) supports a 1 million-token context window, up to 64K output tokens, and text, image (up to 60 per request), and video inputs, producing text output. [2]

### How much does the Step 5 API cost?

As of December 3, 2026, StepFun lists Step 5 at $1.00 per 1 million cache-miss input tokens, $0.10 per 1 million cache-hit input tokens, and $2.70 per 1 million output tokens, with reasoning tokens included in billed output tokens. [3]

### How does the general Step 5 release compare with Step 5 Preview on Artificial Analysis?

As of December 3, 2026, Artificial Analysis reports Step 5 scoring 40 on its Intelligence Index at 112 tokens/s and $1.48 per task, compared with 29 at 78 tokens/s and $3.94 per task for the deprecated September 2026 Step 5 Preview. [5][6]

### Does API access mean downloadable Step 5 model weights are finalized?

API availability and public weight distribution are separate. As of December 3, 2026, Step 5 is live on StepFun's API, while the final public release schedule and conditions for general-release downloadable weights are not confirmed in the reviewed documentation. [2][6]

## Quotable sentences

- Step 5 (`step-5`) is StepFun's flagship multimodal reasoning model supporting a 1 million-token context window, 64K max output tokens, and text, image, and video inputs. [2]
- Step 5 accepts up to 60 images per request and MP4, QuickTime, or Matroska video inputs via URL, Base64, or Files API references. [2]
- As of December 3, 2026, StepFun prices `step-5` at $1.00 per 1M cache-miss input tokens, $0.10 per 1M cache-hit input tokens, and $2.70 per 1M output tokens. [3]
- StepFun's technical report on Step 5 Preview describes a 92-transformer-block architecture interleaving Gated Sliding Window Attention with sparse full-attention layers using Sparse GQA. [7]
- On Artificial Analysis as of December 3, 2026, Step 5 scored 40 on the Intelligence Index with 112 tokens/s output speed and $1.48 average cost per task. [5]
- Compared with the deprecated September 2026 Step 5 Preview (Intelligence Index 29, 78 tokens/s, 24.1 minutes/task), Step 5 reduced average task time to 7.9 minutes and output verbosity from 129M to 79.8M tokens. [5][6]

## Timeline

- 2026-09: StepFun releases Step 5 Preview featuring a 92-block Gated Sliding Window Attention and Sparse GQA architecture. [6][7]
- 2026-12: StepFun launches the general Step 5 (`step-5`) release on its platform with 1M-token multimodal context and updated Artificial Analysis benchmarks. [1][2][5]

## Sources

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (checked 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (checked 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (checked 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (checked 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (checked 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (checked 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (checked 2026-12-03; tier 3: official site)

## Cite this page

Mimirwiki. "Step 5." Version 260d93a4, 2026-12-03. https://mimirwiki.com/wiki/step-5

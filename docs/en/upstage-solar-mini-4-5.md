---
title: "Upstage Solar Mini 4.5"
subtitle: "Compact 35B/3B-active language model by Upstage offered in API preview ahead of its scheduled December 3, 2026 release"
canonical_url: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
language: en
page_class: entity
revision_sha256: 67d138485fd1f7d69df84d5efbe81b0ccde837ee438f34597accb88f6ca077fc
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/wiki/upstage-solar-mini-4-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

# Upstage Solar Mini 4.5

> Released in early-access preview on November 23, 2026, ahead of its scheduled December 3, 2026 general release, Upstage Solar Mini 4.5 supports English, Korean, and Japanese across a 512K context length and 128K maximum output tokens. It supports chat, configurable reasoning, JSON Schema structured outputs, tool calling, and the stateless Responses API at a 90% preview discount ($0.01 input / $0.04 output per 1M tokens).

Upstage Solar Mini 4.5 is a compact large language model developed by South Korean AI company Upstage, initially released in API preview as `solar-mini-4-5-preview` on November 23, 2026, with 35 billion total parameters (3 billion active) and a 512K-token context window.

**Also known as:** Solar Mini 4.5, solar-mini-4-5-preview, Solar Mini 4.5 Preview

## Key facts

- **Parameters & Context:** 35B total / 3B active parameters; 512K context window; 128K max output tokens (as of 2026-11-30) [1]
- **Preview & GA Schedule:** Preview released Nov 23, 2026; official release scheduled Dec 3, 2026 (auto-routing to `solar-mini-4-5`) (as of 2026-11-30) [1]
- **API Pricing (Preview vs. List):** Preview (90% off): $0.01 input / $0.04 output / $0.001 cached per 1M tokens (list: $0.10 / $0.40 / $0.01) (as of 2026-11-30) [1]
- **Supported Languages:** English, Korean, and Japanese (input and output; Aug 2026 training cut-off) (as of 2026-11-30) [1]

## Basic facts

- **Developer:** Upstage [1]
- **Model IDs:** `solar-mini-4-5-preview` (auto-routes to `solar-mini-4-5` from Dec 3, 2026) [1]
- **Parameter Count:** 35B total / 3B active [1]
- **Context & Output Limits:** 512K context length / 128K maximum output tokens [1]
- **Training Data Cut-Off:** August 2026 [1]
- **Available Platforms:** Upstage Console, Playground, OpenRouter, On-premises [1]

## Upstage Solar Mini 4.5 specifications and release schedule

**Upstage Solar Mini 4.5** is the next generation of Upstage's compact Solar language model line, launched in early-access preview as `solar-mini-4-5-preview` on **November 23, 2026** [1][2]. According to Upstage Console documentation, the model uses a sparse architecture with **35 billion total parameters and 3 billion active parameters**, supports a **512K-token context window** and up to **128K output tokens**, has an **August 2026** training data cut-off, and handles input and output in **English, Korean, and Japanese** [1].

Upstage's model card and changelog state that **Solar Mini 4.5** is scheduled for official release on **December 3, 2026**, from which date all API requests sent to `solar-mini-4-5-preview` will be automatically routed to `solar-mini-4-5` [1][2]. Distribution channels listed by Upstage include **Upstage Console**, the browser **Playground** (free to try without an API key), **OpenRouter**, and **On-premises** deployment [1].

## Upstage Solar Mini 4.5 reasoning, structured outputs, tool calling, and Responses API

Upstage documents four core generation capabilities for `solar-mini-4-5-preview` across Chat Completions and its stateless OpenAI-compatible **Responses API (`POST /v1/responses`)** [1][3][4][5][6]: - **Configurable Reasoning (`reasoning_effort`)**: Reasoning is **off by default** when `reasoning_effort` is omitted or set to `none`. Setting `low`, `medium`, `high`, `xhigh`, or `max` enables step-by-step reasoning and returns visible thought traces in `message.reasoning` [3]. - **Structured Outputs**: Supports constraining responses to a developer-supplied **JSON Schema** for deterministic machine-readable parsing [1][4]. - **Tool Calling**: Supports defining custom functions and external tool schemas for multi-step agentic workflows [1][5]. - **Stateless Responses API**: `solar-mini-4-5-preview` is accepted as a model identifier on `/v1/responses`, where callers pass single strings or replayed typed conversation item arrays [6].

## Upstage Solar Mini 4.5 preview pricing and API data privacy

During the preview period, Upstage offers `solar-mini-4-5-preview` at **90% off list price**: **$0.01 per 1M input tokens**, **$0.04 per 1M output tokens**, and **$0.001 per 1M cached tokens**, compared with published list rates of **$0.10 input**, **$0.40 output**, and **$0.01 cached** per 1M tokens [1][2].

On data privacy, Upstage's model documentation states that input data sent to the `solar-mini-4-5-preview` API is **not collected**, **not used for model training**, and **not stored** unless required for service delivery and explicitly stated [1].

## Upstage Solar Mini 4.5 documentation scope and unconfirmed details

All model parameters, capability flags, pricing figures, and release dates above come from Upstage Console's official model card, changelog, and API capability guides as of **November 30, 2026** [1][2][3][4][5][6]. Actual execution of the December 3, 2026 general-availability transition, any post-GA pricing adjustments, and independent third-party accuracy and latency benchmarks remain unconfirmed [1][2].

## Frequently asked questions

### What are the parameter count and context length of Upstage Solar Mini 4.5?

According to Upstage Console documentation, Solar Mini 4.5 Preview has 35 billion total parameters with 3 billion active parameters, a 512K-token context window, and up to 128K output tokens. [1]

### When does Solar Mini 4.5 transition from preview to general release?

Upstage announced that Solar Mini 4.5 is scheduled for official release on December 3, 2026, after which requests to `solar-mini-4-5-preview` will automatically route to `solar-mini-4-5`. [1][2]

### How is reasoning controlled on `solar-mini-4-5-preview`?

Reasoning is off when `reasoning_effort` is omitted or set to `none`, and turns on with visible `message.reasoning` output when set to `low`, `medium`, `high`, `xhigh`, or `max`. [3]

### How much does Solar Mini 4.5 Preview cost via API?

During the preview period, Upstage applies a 90% discount to list prices ($0.10 input / $0.40 output / $0.01 cached per 1M tokens), billing $0.01 input, $0.04 output, and $0.001 cached per 1M tokens. [1]

## Quotable sentences

- Upstage released `solar-mini-4-5-preview` on November 23, 2026, with 35B total / 3B active parameters, a 512K context window, and 128K max output tokens. [1][2]
- Solar Mini 4.5 is scheduled for official release on December 3, 2026, when requests to `solar-mini-4-5-preview` will automatically route to `solar-mini-4-5`. [1][2]
- On `solar-mini-4-5-preview`, reasoning is off by default (omitted or `none`) and enabled via `reasoning_effort` values `low` through `max`, alongside structured outputs, tool calling, and `/v1/responses` support. [1][3][4][5][6]
- Preview API pricing is 90% off list rates at $0.01 input, $0.04 output, and $0.001 cached per 1M tokens, and Upstage states API input data is not used for training. [1]

## Timeline

- 2026-11-23: Upstage releases `solar-mini-4-5-preview` (35B/3B active, 512K context) at 90% off list price on Upstage Console, Playground, and OpenRouter. [1][2]
- 2026-12-03: Scheduled official release date for `solar-mini-4-5`, with automatic routing from `solar-mini-4-5-preview`. [1][2]

## Sources

1. Solar Mini 4.5 Preview | Upstage Console. Upstage. published 2026-11-23. https://console.upstage.ai/docs/models/solar-mini-4-5-preview (checked 2026-11-30; tier 3: official site)
2. Changelog | Upstage Console Updates and New Features. Upstage. published 2026-11-23. https://console.upstage.ai/docs/resources/changelog (checked 2026-11-30; tier 3: official site)
3. Reasoning with Solar | Upstage reasoning_effort Guide. Upstage. https://console.upstage.ai/docs/capabilities/generate/reasoning (checked 2026-11-30; tier 3: official site)
4. Get Structured JSON from LLMs | Upstage Output Control. Upstage. https://console.upstage.ai/docs/capabilities/generate/structured-outputs (checked 2026-11-30; tier 3: official site)
5. Enable Tool Calling with LLMs | Upstage AI Agents. Upstage. https://console.upstage.ai/docs/capabilities/generate/tool-calling (checked 2026-11-30; tier 3: official site)
6. Responses API for Developers | Upstage OpenAI-Compatible Responses. Upstage. https://console.upstage.ai/api/responses (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "Upstage Solar Mini 4.5." Version 67d13848, 2026-11-30. https://mimirwiki.com/wiki/upstage-solar-mini-4-5

---
title: "Claude Opus 5.5"
subtitle: "Anthropic's Claude 5.5 family model released September 22, 2026 with a 1M-token context window, 128K max output, and API model ID claude-opus-5-5"
canonical_url: https://mimirwiki.com/wiki/claude-opus-5-5
language: en
page_class: entity
revision_sha256: f14a6b2e233a198a612f55f2477ece086b14d3581ac5610dd8d3d52f428e16a7
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/wiki/claude-opus-5-5.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> Claude Opus 5.5 (API ID: claude-opus-5-5) is a Claude 5.5 family model released by Anthropic on September 22, 2026 supporting text and image inputs, text outputs, a 1 million token context window, and up to 128,000 output tokens. In November 2026, a preliminary coding study on nanoGPT debugging tasks observed 19% more model turns under altered task framing, distinct from API rate limits.

Claude Opus 5.5 (Claude API model ID: claude-opus-5-5) is a frontier language model in Anthropic's Claude 5.5 family, officially released on September 22, 2026. According to Anthropic's official model documentation, Claude Opus 5.5 accepts text and image inputs, produces text outputs, supports a 1 million token context window, and allows up to 128,000 output tokens per response. In late November 2026, the model drew renewed technical discussion following a preliminary coding experiment by researcher Xinya Du on nanoGPT debugging tasks (where all 81 runs reached correct fixes while model turns rose 19% under altered task framing) alongside separate developer discussions comparing personal subscription usage limits.

**Also known as:** claude-opus-5-5, Anthropic Claude Opus 5.5, 클로드 오퍼스 5.5

## Key facts

- **Release date and API model ID:** Released September 22, 2026; API model ID: claude-opus-5-5 (as of 2026-09-22) [1]
- **Modalities supported:** Text and image inputs; text outputs (as of 2026-11-29) [2]
- **Context window and output limit:** 1,000,000-token context window; up to 128,000 maximum output tokens (as of 2026-11-29) [2]
- **November 2026 preliminary coding study:** 81/81 nanoGPT debugging runs reached correct fixes; model turns rose 19% depending on task framing (as of 2026-11-29) [6]

## Basic facts

- **Developer:** Anthropic [1]
- **Model family:** Claude 5.5 [1]
- **Release date:** September 22, 2026 [1]
- **Claude API model ID:** claude-opus-5-5 [2]
- **Input / Output:** Text and image inputs / Text output [2]
- **Context / Max output:** 1,000,000 tokens / 128,000 tokens [2]

## Supported inputs, outputs, and API specifications

Introduced by Anthropic on September 22, 2026, Claude Opus 5.5 is exposed on the Claude Developer Platform under the model identifier `claude-opus-5-5`.[1][2] Official model documentation specifies support for text and image inputs with text outputs, a 1 million token context window, and a maximum output length of 128,000 tokens.[2][3] Anthropic's engineering documentation also outlines controls for steering extended thinking and managing token cost, alongside workspace-level API rate limits measured by requests and tokens per minute.[4][5]

## How to interpret model turns in coding experiments versus usage limits

In November 2026, two separate discussions involving Claude Opus 5.5 circulated across AI engineering communities: a preliminary coding study by researcher Xinya Du examining how task-framing wording affects Claude Code behavior, and anecdotal community posts regarding personal subscription consumption.[5][6] Reading these reports accurately requires separating three distinct metrics.[4][5][6]

| Metric | What It Measures | Observed Scope as of November 2026 |
| --- | --- | --- |
| Experimental model turns | Number of agentic reasoning/tool-call steps taken to finish a benchmark task | In Xinya Du's Nov 2026 preliminary study on nanoGPT debugging, 81/81 runs achieved correct fixes, while model turns increased 19% under specific task-framing conditions[6] |
| API rate limits & token cost | Requests/tokens per minute and billed input/output/thinking tokens on the Claude API | Governed by Anthropic's documented API tiers and thinking-steering controls[4][5] |
| Consumer subscription usage | Anecdotal session limits reported by individual users on consumer plans | Individual user experiences; not interchangeable with controlled API or benchmark metrics[5] |

## Scope of the November 2026 nanoGPT task-framing study

In the November 2026 preliminary study *Does Task Framing Change How Claude Code Works?*, Xinya Du tested Claude Opus 5.5 across 81 nanoGPT debugging runs.[6] All 81 runs produced correct bug fixes, but altering how the task prompt was framed led to a 19% increase in the number of model turns required.[6] Because the measurement was conducted on one model, one codebase family (nanoGPT), and a specific prompt-framing protocol, the 19% turn difference applies strictly to those experimental conditions rather than generalizing across all coding workloads.[6]

## Unverified replication and billing impact as of November 2026

As of November 29, 2026, independent replication of the 19% turn increase across other models or long-horizon repositories, actual real-world API billing differences under varied task framing, and the underlying plan or session settings behind anecdotal community subscription posts remain unverified.[5][6]

## Frequently asked questions

### What inputs, outputs, and limits does Claude Opus 5.5 support?

Released on September 22, 2026 under API ID claude-opus-5-5, Claude Opus 5.5 supports text and image inputs, text outputs, a 1 million token context window, and up to 128,000 output tokens. [1][2][3]

### What did the November 2026 coding experiment find about Claude Opus 5.5?

In Xinya Du's preliminary study on nanoGPT debugging tasks, all 81 runs reached correct fixes, while model turn counts increased by 19% depending on task-framing wording. The finding applies strictly to that model, task, and experimental setup. [6]

### Are model turn counts in an experiment the same as API rate limits or subscription caps?

No. Experimental model turns count agent steps in a specific test, whereas API rate limits govern requests and tokens per minute on the Claude Platform, and consumer subscription posts reflect individual account experiences. [4][5][6]

### How can developers manage reasoning token usage on the Claude API?

Anthropic provides documentation on steering extended thinking and cost controls alongside published API rate-limit guidelines. [4][5]

## Quotable sentences

- Anthropic released Claude Opus 5.5 (API model ID: claude-opus-5-5) on September 22, 2026 as part of the Claude 5.5 model family. [1][2]
- Official Claude Platform documentation lists text and image inputs, text outputs, a 1 million token context window, and a 128,000-token maximum output limit for Claude Opus 5.5. [2][3]
- In Xinya Du's November 2026 preliminary study on nanoGPT debugging tasks, 81 out of 81 runs achieved correct fixes while model turns rose 19% depending on task-framing wording. [6]
- As of November 29, 2026, independent cross-model replication, real-world billing differences, and individual plan conditions behind community usage anecdotes remain unverified. [5][6]

## Timeline

- 2026-09-22: Anthropic officially introduces Claude Opus 5.5 (claude-opus-5-5) with a 1M-token context window and 128K max output. [1][2]
- 2026-11: Researcher Xinya Du publishes a preliminary study on task-framing effects in Claude Code using Claude Opus 5.5 on nanoGPT debugging tasks. [6]

## Sources

1. Introducing Claude Opus 5.5. Anthropic. published 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (checked 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (checked 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (checked 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (checked 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (checked 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. published 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (checked 2026-11-29; tier 2: academic or news)

## Cite this page

Mimirwiki. "Claude Opus 5.5." Version f14a6b2e, 2026-11-29. https://mimirwiki.com/wiki/claude-opus-5-5

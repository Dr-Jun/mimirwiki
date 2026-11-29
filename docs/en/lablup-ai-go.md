---
title: "Lablup AI:GO"
subtitle: "Local desktop AI application by Lablup running open-weight models and sandboxed Cowork file agents directly on personal PCs, updated to version 2.0 on November 27, 2026"
canonical_url: https://mimirwiki.com/wiki/lablup-ai-go
language: en
page_class: entity
revision_sha256: dcdd5dd7c44500fa309837db157480df3fca50285d28199dece6e68148253a4b
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/wiki/lablup-ai-go.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GO is a local desktop application from South Korean AI infrastructure firm Lablup that runs open-weight AI models and autonomous agents directly on personal computers without cloud servers. Released as AI:GO 2.0 on November 27, 2026, it introduces Cowork for folder-scoped file operations protected by an OS-level Microsoft Execution Containers (MXC) sandbox and Squad multi-agent workflows.

Lablup AI:GO (evolved from Backend.AI:GO, first unveiled at CES 2026) is a local desktop application developed by South Korean AI infrastructure software company Lablup that runs open-weight language, vision, image, and speech models directly on personal computers without relying on external cloud servers. Launched as AI:GO 2.0 on November 27, 2026 as a free, no-login download for individuals and teams alongside AI:GO Enterprise for organizations, the release introduces Cowork, an action-oriented agent that reads and edits files inside user-designated folders, and Squad for multi-agent team workflows. To limit local execution risks, AI:GO 2.0 integrates an OS-level sandbox based on Microsoft Execution Containers (MXC) that blocks unauthorized filesystem and network access by default.

**Also known as:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## Key facts

- **AI:GO 2.0 release date:** November 27, 2026 (successor to Backend.AI:GO unveiled at CES 2026) (as of 2026-11-27) [1]
- **Local model support:** Open-weight language, vision, image, and speech models (e.g., Gemma, Qwen, GPT-OSS) with quantization (as of 2026-11-27) [1]
- **Agent and workspace features:** Cowork (folder-scoped file reading/editing) and Squad (role-based multi-agent collaboration) (as of 2026-11-27) [2]
- **Security isolation:** OS-level Microsoft Execution Containers (MXC) sandbox blocking outside folders and unauthorized network access (as of 2026-11-27) [4]

## Basic facts

- **Developer:** Lablup Inc. (South Korea) [1]
- **Category:** Local on-device AI desktop application and agent harness [1]
- **Major release:** AI:GO 2.0 (November 27, 2026; formerly Backend.AI:GO at CES 2026) [1]
- **Core agent features:** Cowork (designated folder workspace) and Squad (multi-agent workflows) [2]
- **Sandbox architecture:** Microsoft Execution Containers (MXC) OS-level sandbox [4]
- **Editions and pricing:** Free (no login required) for individuals/teams; AI:GO Enterprise for organizations [6]

## How local execution and designated-folder Cowork operations work

AI:GO 2.0 runs open-weight AI models directly on a user's personal computer without sending files to external cloud APIs, supporting quantized models and hardware speed benchmarking so users can match model sizes to local PC memory.[1][3][5] According to Lablup's Cowork documentation and launch materials, folder-scoped agent work is isolated inside an OS-level sandbox.[2][4]

| Capability | Execution Environment | Security & Permission Boundary |
| --- | --- | --- |
| Local open-weight models | Runs Gemma, Qwen, GPT-OSS, vision, image, and speech models offline on local PC hardware | No cloud account or login required; data remains on-device for local workflows[1][5] |
| Cowork (designated folder agent) | Reads and modifies files inside a user-attached workspace folder for batch organizing, code refactoring, and analysis | Protected by Microsoft Execution Containers (MXC) sandbox blocking access outside the workspace and unauthorized network calls[2][4] |
| Squad (multi-agent mode) | Coordinates role-specialized local agents on complex multi-step tasks | Sensitive actions such as deletion or external transactions require explicit user approval[3][4] |

## Evolution from Backend.AI:GO (CES 2026) to AI:GO 2.0

Lablup first unveiled its on-device desktop product under the name Backend.AI:GO at CES 2026 in January 2026 before formalizing the product name as AI:GO with the version 2.0 release on November 27, 2026.[1][7] Version 2.0 expands the app from single-turn local chat into an execution-focused desktop agent environment combining text chat, image generation, speech transcription, real-time document translation, Cowork workspace automation, and Squad collaboration.[3][5]

## Free edition and AI:GO Enterprise

Lablup distributes AI:GO 2.0 free of charge without mandatory sign-in via its official website for individual and team users.[1][6] For enterprises and research institutions, Lablup offers a commercial edition, AI:GO Enterprise, supporting centralized organizational policy distribution and air-gapped (closed-network) operation.[1][6]

## Unverified benchmarks and external-connector handling as of November 2026

As of November 28, 2026, independent cross-OS performance benchmarks across specific hardware configurations and models, as well as detailed data-handling flows when optional external connections are enabled, have not been independently verified.[1][2]

## Frequently asked questions

### In what environment can Lablup AI:GO run local models and folder-scoped Cowork tasks?

AI:GO 2.0 runs open-weight models locally on personal PCs without cloud servers. When a user attaches a specific workspace folder to Cowork, the agent reads and edits files only inside that folder under an OS-level Microsoft Execution Containers (MXC) sandbox. [1][2][4]

### How does AI:GO 2.0 prevent local AI agents from harming system files?

AI:GO 2.0 integrates an OS-level sandbox built on Microsoft Execution Containers (MXC) that blocks access outside designated folders and restricts unauthorized network connections by default, while requiring user approval for sensitive actions. [4]

### Is Lablup AI:GO 2.0 free to use?

Yes. Individuals and teams can download and use AI:GO 2.0 free without logging in, while organizations needing policy management and air-gapped deployment can use the commercial AI:GO Enterprise edition. [1][6]

### How is AI:GO 2.0 related to Backend.AI:GO?

AI:GO 2.0 (released November 27, 2026) is the formal successor to Backend.AI:GO, which Lablup first showcased as an on-device AI solution at CES 2026. [1][7]

## Quotable sentences

- On November 27, 2026, Lablup officially released AI:GO 2.0, the successor to Backend.AI:GO unveiled at CES 2026. [1][7]
- AI:GO 2.0 runs open-weight language, vision, image, and speech models locally on personal PCs without cloud servers or mandatory login. [1][5]
- AI:GO 2.0 introduces Cowork for designated-folder file operations and Squad for multi-agent workflows, isolated by an OS-level Microsoft Execution Containers (MXC) sandbox. [2][3][4]
- Alongside the free edition, Lablup provides AI:GO Enterprise for organizational policy distribution and closed-network deployment. [1][6]

## Timeline

- 2026-01: Lablup unveils its on-device AI desktop solution Backend.AI:GO at CES 2026. [7]
- 2026-11-27: Lablup launches AI:GO 2.0 with Cowork workspace agents, Squad multi-agent mode, and MXC sandboxing. [1][3][4]

## Sources

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. published 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (checked 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (checked 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. published 2026-11-27. https://www.etnews.com/20261127000331 (checked 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. published 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (checked 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. published 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (checked 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. published 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (checked 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). published 2026-01. https://www.mk.co.kr/news/business/11923297 (checked 2026-11-28; tier 2: academic or news)

## Cite this page

Mimirwiki. "Lablup AI:GO." Version dcdd5dd7, 2026-11-28. https://mimirwiki.com/wiki/lablup-ai-go

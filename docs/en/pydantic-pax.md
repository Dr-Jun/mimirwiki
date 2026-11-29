---
title: "Pydantic Pax"
subtitle: "Plugin-first terminal coding agent built on the beta Pydantic AI Harness SDK, launched by the Pydantic team on November 25, 2026"
canonical_url: https://mimirwiki.com/wiki/pydantic-pax
language: en
page_class: entity
revision_sha256: 5269f60716ea1295b5dee3e2e308b518e104021d177fee9a73a0ec2c1b9170f9
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/wiki/pydantic-pax.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) is the official terminal coding agent built on the beta Pydantic AI Harness SDK, released by the Pydantic team on November 25, 2026. Designed with a modular plugin-first architecture, it pairs a default Coder capability bundle and sandboxed workspace tools with support for custom Pydantic AI agents, MCP servers, Logfire tracing, and switchable model providers.

Pydantic Pax (distributed as the Python package pydantic-ai-pax) is the official terminal coding agent developed by the Pydantic team on top of the beta Pydantic AI Harness SDK (pydantic-ai-harness), announced on November 25, 2026. Built around a modular plugin-first terminal user interface (TUI), Pax loads a default Coder capability bundle for local file editing, search, shell commands, and workspace management while treating sandboxes, Model Context Protocol (MCP) integrations, and Logfire tracing as toggleable plugins. Developers can also supply their own custom Pydantic AI agents via the --agent flag, switch between any Pydantic AI-supported model provider mid-session, and save, resume, or fork terminal sessions.

**Also known as:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Key facts

- **Release date and SDK status:** Announced November 25, 2026; underlying Pydantic AI Harness SDK released in beta (as of 2026-11-25) [1]
- **Architecture and capability library:** Plugin-first terminal UI built on pydantic-ai-harness (>100 composable capabilities) (as of 2026-11-25) [3]
- **Workspace and plugin controls:** Coder bundle (file/grep/shell), local or cloud sandboxes (e.g., E2B, Modal), MCP, Logfire toggled via /plugins (as of 2026-11-25) [2]
- **Installation requirement:** Python 3.11+ via uvx pydantic-ai-pax or uv tool install pydantic-ai-pax (as of 2026-11-28) [7]

## Basic facts

- **Developer:** Pydantic team [1]
- **Initial public release:** November 25, 2026 (with beta Pydantic AI Harness SDK) [1]
- **Packages:** pydantic-ai-pax (terminal agent), pydantic-ai-harness (SDK) [5]
- **Runtime requirement:** Python 3.11 or newer [7]
- **Extensibility model:** Modular /plugins system and --agent flag for custom Pydantic AI agents [2]
- **Supported sandboxes & tracing:** Local and cloud sandboxes (E2B, Modal), MCP servers, Pydantic Logfire [3]

## How Pax's workspace execution and plugin system work

Rather than hard-coding a fixed coding loop, Pax layers a terminal user interface over the Pydantic AI Harness SDK (pydantic-ai-harness), which supplies more than 100 modular capabilities including file/shell tools, memory, sub-agents, guardrails, model fallbacks, and local or cloud sandboxes such as E2B and Modal.[1][3][4] Inside Pax, every major subsystem is managed as a plugin that users can toggle or swap dynamically via the /plugins menu.[2][6][7]

| Layer | Component | Operational Behavior |
| --- | --- | --- |
| Default coding workspace | Coder capability bundle | Provides file editing, grep/search, shell execution, and context management for local repositories[4] |
| Plugin system (/plugins) | Coder, sandboxes, MCP integrations, Logfire tracing | Modular plugins that can be enabled or disabled at runtime; disabling Coder turns Pax into a plain chat client[2][7] |
| Custom agent injection | --agent flag (e.g., module:agent) | Replaces the default coding agent with a user's own Pydantic AI agent inside the same terminal UI[1][2] |

## Model switching and session management

Because Pax builds directly on Pydantic AI, it works with any model provider supported by the framework and allows switching models mid-conversation or configuring fallback accounts when rate limits occur.[2] Terminal sessions are saved automatically so developers can resume prior work, fork conversations into the background, rewind prompts, or import existing sessions from tools such as Claude Code and Codex.[2]

## Installation via uv and macOS naming note

Pax requires Python 3.11 or newer and can be launched without permanent installation using uvx pydantic-ai-pax or installed globally with uv tool install pydantic-ai-pax.[5][7] Documentation and developer guides note that macOS includes an unrelated built-in archiving utility at /bin/pax, so macOS users should invoke pydantic-ai-pax directly or verify PATH precedence.[7]

## Unverified stability and benchmark accuracy as of November 2026

As of November 28, 2026, because the underlying Pydantic AI Harness SDK is in beta, final stable API compatibility and independent real-world coding benchmark accuracy for Pax have not yet been verified.[1][6]

## Frequently asked questions

### How do workspaces and plugins work in Pydantic Pax?

Pax runs on the Pydantic AI Harness SDK and treats its default Coder workspace tools (file editing, grep, shell), sandboxes (such as E2B or Modal), MCP servers, and Logfire tracing as modular plugins that can be toggled from the /plugins menu. [2][3][4][7]

### Can developers run their own custom Pydantic AI agents inside Pax?

Yes. Passing the --agent flag (such as --agent my_module:agent) loads a custom Pydantic AI agent directly into Pax's terminal interface instead of the default Coder plugin. [1][2]

### What is the relationship between Pax and Pydantic AI Harness?

Pydantic AI Harness (pydantic-ai-harness) is the beta capability and agent-infrastructure SDK with over 100 building blocks, while Pax (pydantic-ai-pax) is the official terminal coding agent built on top of that SDK. [1][3][5]

### How do you install or run Pydantic Pax?

With Python 3.11+ and uv, you can run uvx pydantic-ai-pax directly or install it via uv tool install pydantic-ai-pax (using pydantic-ai-pax on macOS avoids conflict with /bin/pax). [7]

## Quotable sentences

- On November 25, 2026, the Pydantic team released Pax (pydantic-ai-pax), a terminal coding agent built on the beta Pydantic AI Harness SDK (pydantic-ai-harness). [1][5][6]
- Pydantic AI Harness provides over 100 modular capabilities including the Coder bundle, memory, sub-agents, guardrails, and local or cloud sandboxes (E2B, Modal). [3][4]
- Pax manages Coder, sandboxes, MCP integrations, and Logfire tracing as runtime-toggleable plugins via /plugins and supports custom Pydantic AI agents via --agent. [1][2][7]
- As of November 28, 2026, stable post-beta SDK compatibility and independent real-world task accuracy benchmarks for Pax remain unverified. [1][6]

## Timeline

- 2026-11-25: Pydantic team announces Pax (pydantic-ai-pax) and releases the Pydantic AI Harness SDK in beta. [1][6]

## Sources

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. published 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (checked 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (checked 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (checked 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (checked 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (checked 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. published 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (checked 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. published 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (checked 2026-11-28; tier 2: academic or news)

## Cite this page

Mimirwiki. "Pydantic Pax." Version 5269f607, 2026-11-28. https://mimirwiki.com/wiki/pydantic-pax

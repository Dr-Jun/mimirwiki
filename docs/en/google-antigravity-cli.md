---
title: "Google Antigravity CLI"
subtitle: "Google's terminal command-line interface (agy) for delegating software development tasks to coding agents with Skills and MCP"
canonical_url: https://mimirwiki.com/wiki/google-antigravity-cli
language: en
page_class: entity
revision_sha256: 0a1eebf3f3e40e2943f2863c511042d3d97f9e10499020af1ee9d7451aeecbf0
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/wiki/google-antigravity-cli.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Part of the Google Antigravity developer ecosystem alongside Google Cloud integrations, Antigravity CLI supports terminal-driven coding tasks, custom Skills, and spec-driven agent workflows. On November 26, 2026, a user filed GitHub Issue #1890 reporting roughly 4x higher Gemini quota consumption when invoking custom agents via `agy acp --agent` in v1.5.17 compared with v1.5.16, prompting a maintainer explanation that custom agents carry a higher quota deduction rate, though no universal fixed multiplier across all accounts and models has been published.

Google Antigravity CLI (`agy`) is Google's command-line interface for its Antigravity coding-agent platform, enabling developers to run structured software development workflows, reusable Skills, and Model Context Protocol (MCP) integrations directly from a terminal.

**Also known as:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Key facts

- **Developer & Ecosystem:** Google (Google Antigravity platform and Google Cloud Codelabs) (as of 2026-11-29) [7]
- **CLI Binary & Repository:** `agy` (`github.com/google-antigravity/antigravity-cli`) (as of 2026-11-29) [1]
- **Key Workflow Features:** Terminal coding agents, reusable Skills, Spec-Driven Development, and Model Context Protocol (MCP) tools (as of 2026-11-29) [5]
- **Nov 2026 Quota Discussion:** GitHub Issue #1890 (opened Nov 26, 2026) comparing custom-agent quota consumption in v1.5.17 vs. v1.5.16 (as of 2026-11-29) [1]

## Basic facts

- **Product Name:** Google Antigravity CLI (`agy`) [1]
- **Developer:** Google [7]
- **Category:** Terminal AI Coding Agent CLI [2]
- **Extensibility:** Antigravity Skills, Model Context Protocol (MCP), custom agents [4]
- **Official Portal:** antigravity.google [7]

## Overview and Role in the Google Antigravity Platform

**Google Antigravity CLI** (`agy`) is the terminal interface for the **Google Antigravity** agentic development platform (`antigravity.google`), allowing engineers to delegate coding, debugging, and project workflows to AI agents without leaving the command line [2][3][7].

Google publishes a series of official **Google Codelabs** covering introductory CLI usage (*Accelerating Development with Antigravity CLI* and *Hands-on with Antigravity CLI*) as well as Google Cloud onboarding (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, MCP Integration, and Spec-Driven Development

Google's Codelabs highlight three core architectural patterns for organizing work with Antigravity CLI [4][5]: - **Antigravity Skills**: Reusable instruction packages authored by teams so agents follow consistent procedures, conventions, and verification steps across repositories [4]. - **Model Context Protocol (MCP)**: Structured tool connections allowing terminal agents to interact with external developer tools and context sources [5]. - **Spec-Driven Development**: Multi-step terminal workflows combining specifications, Skills, and MCP tools to guide agent execution predictably [5].

## November 2026 Custom-Agent Quota Consumption Discussion (Issue #1890)

On **November 26, 2026**, a developer opened **GitHub Issue #1890** on `google-antigravity/antigravity-cli` titled `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1].

In the official repository thread, a project maintainer explained that custom agents invoked via `--agent` are configured with a higher quota deduction rate than default agent execution [1]. Importantly, the reported roughly **4x** figure represents a specific user's observed comparison between versions `1.5.17` and `1.5.16` under their particular test conditions rather than an officially published universal multiplier across all accounts and models [1].

## Scope Limits and Unconfirmed Policy Details

As of November 29, 2026, while the maintainer response on GitHub Issue #1890 confirms that custom-agent usage is subject to a higher deduction setting, no official public schedule specifies a fixed cross-account and cross-model multiplier, exact tier-by-tier policy boundaries, or any planned timeline for revising custom-agent quota accounting [1].

## Frequently asked questions

### What is Google Antigravity CLI?

Google Antigravity CLI (command `agy`) is Google's command-line interface for delegating software development tasks to Antigravity coding agents from a terminal, supporting reusable Skills, MCP tools, and Google Cloud workflows. [2][4][5][6][7]

### How does quota deduction differ between default agents and custom agents in Antigravity CLI?

In GitHub Issue #1890 (opened November 26, 2026), a repository maintainer explained that custom agents run with a higher quota deduction rate than default agents, after a user observed roughly 4x higher Gemini quota usage in v1.5.17 versus v1.5.16. [1]

### Is the '4x quota' figure an official fixed multiplier for all Antigravity CLI users?

No. The 4x figure comes from a specific user's bug report comparing v1.5.17 and v1.5.16 under their test conditions; no universal fixed multiplier across all accounts and models has been officially published. [1]

### What official tutorials exist for learning Antigravity CLI?

Google Codelabs publishes official walkthroughs covering Antigravity CLI basics, hands-on terminal usage, authoring Antigravity Skills, spec-driven workflows with Skills and MCP, and getting started on Google Cloud. [2][3][4][5][6]

## Quotable sentences

- Google Antigravity CLI (`agy`) is Google's terminal coding-agent tool documented across official Google Codelabs and antigravity.google. [2][3][6][7]
- Antigravity CLI supports authoring reusable Skills and running spec-driven agent workflows integrated with Model Context Protocol (MCP) tools. [4][5]
- On November 26, 2026, GitHub Issue #1890 on google-antigravity/antigravity-cli reported roughly 4x Gemini quota consumption per token for `agy acp --agent <custom-agent>` in v1.5.17 compared with v1.5.16. [1]
- A maintainer response in Issue #1890 stated that custom agents use a higher quota deduction setting, while a universal fixed multiplier across all accounts and models remains unconfirmed. [1]

## Timeline

- 2026-11-26: GitHub Issue #1890 is filed on google-antigravity/antigravity-cli reporting higher Gemini quota consumption for custom agents (`agy acp --agent`) in v1.5.17 versus v1.5.16. [1]

## Sources

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). published 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (checked 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (checked 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (checked 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (checked 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (checked 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (checked 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (checked 2026-11-29; tier 3: official site)

## Cite this page

Mimirwiki. "Google Antigravity CLI." Version 0a1eebf3, 2026-11-29. https://mimirwiki.com/wiki/google-antigravity-cli

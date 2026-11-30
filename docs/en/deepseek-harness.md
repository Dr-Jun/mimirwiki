---
title: "DeepSeek Harness"
subtitle: "Open-source plugin-based AI agent runtime developed by DeepSeek AI with experimental messaging connectors"
canonical_url: https://mimirwiki.com/wiki/deepseek-harness
language: en
page_class: entity
revision_sha256: 64128e2054e60114777f63c0521e273df60327d622df52a6468da346124d80fc
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/wiki/deepseek-harness.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) is DeepSeek AI's open-source, Cordis-powered plugin-based agent harness in developer preview. Its November 28, 2026 pre-release (dsh-v0.2.3-alpha.3) introduced experimental instant-messaging packages (@deepseek-ai/dsh-im and @deepseek-ai/dsh-im-bundle for Feishu/Lark and QQ), MCP connector management, and voice plugins.

DeepSeek Harness (`dsh`) is an open-source AI agent runtime and execution framework developed by DeepSeek AI on an everything-is-a-plugin architecture powered by Cordis. Distributed in developer preview via npm (`npx @deepseek-ai/dsh web`) and GitHub, it separates the underlying language model from agent session hosting, tool connectors, and user interfaces. Its pre-release `dsh-v0.2.3-alpha.3` (published November 28, 2026 UTC) added experimental instant-messaging (IM) plugins, voice input and speech synthesis, native Office preview, and a Connectors tab for Model Context Protocol (MCP) servers.

**Also known as:** dsh, @deepseek-ai/dsh

## Key facts

- **Developer:** DeepSeek AI [1]
- **Architecture:** Everything-is-a-plugin runtime powered by Cordis [1]
- **Latest Pre-release:** dsh-v0.2.3-alpha.3 (released November 28, 2026 UTC) (as of 2026-11-30) [2]
- **Development Stage:** Developer preview (compatibility-breaking changes expected) (as of 2026-11-30) [1]
- **Default Local Web UI:** http://127.0.0.1:3080 via npx @deepseek-ai/dsh web (as of 2026-11-30) [1]

## Basic facts

- **Project Name:** DeepSeek Harness (dsh) [1]
- **Developer:** DeepSeek AI [1]
- **Plugin Framework:** Cordis [1]
- **Runtime Requirement:** Node.js (npm / pnpm) [1]
- **Pre-release Tag:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Experimental IM Packages:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Documented IM Adapters:** Feishu/Lark (active setup), QQ (included, disabled by default) [4]

## DeepSeek Harness architecture and separation from models

DeepSeek Harness (`dsh`) is an open-source agent execution runtime created by DeepSeek AI using an everything-is-a-plugin design powered by Cordis.[1][6] Within an AI stack, DeepSeek Harness acts as the execution harness rather than the foundation model itself: it hosts agent sessions, manages workspace file trees and Git worktrees, connects external tools and Model Context Protocol (MCP) servers, and renders session interfaces such as its local Web UI or desktop views.[1][2]

The repository explicitly marks DeepSeek Harness as a developer preview iterating rapidly with compatibility-breaking changes.[1] Users with Node.js can launch the local Web UI at `http://127.0.0.1:3080` via `npx @deepseek-ai/dsh web` (with `--no-open` to suppress auto-opening a browser) or build from source with `pnpm install`, `pnpm run build`, and `pnpm dsh web`.[1]

## DeepSeek Harness v0.2.3-alpha.3 release capabilities

Published on November 28, 2026 UTC, pre-release `dsh-v0.2.3-alpha.3` (commit `841f76d`) introduced several new plugins and workflow updates.[2][5] Key additions documented in the release notes include DeepSeek cloud speech-to-text voice input, an experimental text-to-speech plugin using DeepSeek synthesis for completed assistant replies, an experimental native Office desktop preview plugin, and an experimental instant-messaging (IM) plugin for starting agent tasks and receiving replies in group and direct chats.[2]

The same release added a Connectors tab on the plugin management page for installing official connectors and configuring or testing custom MCP servers, expanded subagent input support (model switching and image attachments), enabled staging and committing in linked Git worktrees, and added unified review support for GitHub pull requests and GitLab merge requests.[2]

## DeepSeek Harness experimental IM packages and adapters

DeepSeek Harness separates its experimental messaging stack into two documented packages at tag `dsh-v0.2.3-alpha.3`: `@deepseek-ai/dsh-im` and `@deepseek-ai/dsh-im-bundle`.[3][4] `@deepseek-ai/dsh-im` is a platform-neutral IM host that admits chats by rule, stores admitted messages with per-chat sequence numbers, routes messages on the `im/message` waterfall to hosted agent sessions, manages durable inbox deliveries and outbound publication receipts, and exposes `im_*` tools.[3]

`@deepseek-ai/dsh-im-bundle` packages this host with the Satori IM core, Feishu/Lark and QQ adapters, and chat slash commands to connect admitted chats to a shared persistent agent session.[4] Its documentation specifies that the bundle is not shipped by default and must be installed explicitly, requires a Feishu application and durable local storage, configures sender allowlists and write permissions through a profile patch, and includes the QQ adapter disabled by default.[4]

## DeepSeek Harness scope and unconfirmed details

Capabilities described in this DeepSeek Harness article are grounded in the public GitHub repository, `dsh-v0.2.3-alpha.3` release notes, experimental package READMEs, and DeepSeek's official harness page verified on November 30, 2026.[1][2][3][4][5][6] General-availability stabilization timelines, long-term channel adapter maintenance beyond the documented experimental scope, and independent long-running production reliability results remain unconfirmed.[1][4]

## Frequently asked questions

### How do the AI model, DeepSeek Harness, and experimental IM plugins differ?

The AI model generates reasoning and text, DeepSeek Harness is the Cordis-based runtime that manages agent sessions, workspaces, and MCP tools, and the experimental IM packages (@deepseek-ai/dsh-im and @deepseek-ai/dsh-im-bundle) bridge admitted chat channels into those hosted sessions. [1][2][3][4]

### How is DeepSeek Harness run locally?

With Node.js installed, users can run npx @deepseek-ai/dsh web to start the local Web UI on http://127.0.0.1:3080, or clone the GitHub repository and run pnpm install, pnpm run build, and pnpm dsh web. [1]

### What messaging platforms are documented in @deepseek-ai/dsh-im-bundle?

At tag dsh-v0.2.3-alpha.3, @deepseek-ai/dsh-im-bundle includes the Satori IM core with Feishu/Lark and QQ adapters; Feishu requires a Feishu app and durable local storage, while the QQ adapter is included but disabled by default. [4]

### Is DeepSeek Harness considered production-stable?

No. The repository states that DeepSeek Harness is in developer preview and iterating rapidly with compatibility-breaking changes, and the IM bundle is marked experimental and not installed by default. [1][4]

## Quotable sentences

- DeepSeek Harness (dsh) is an open-source AI agent harness built by DeepSeek AI on a Cordis plugin architecture. [1]
- Running npx @deepseek-ai/dsh web launches the DeepSeek Harness Web UI at http://127.0.0.1:3080 by default. [1]
- Pre-release dsh-v0.2.3-alpha.3 (November 28, 2026 UTC) added experimental IM, voice input, speech synthesis, Office desktop preview, and a Connectors tab for MCP servers. [2]
- @deepseek-ai/dsh-im acts as a platform-neutral IM host managing rule-based chat admission, per-chat sequence storage, durable receipts, and hosted agent sessions. [3]
- @deepseek-ai/dsh-im-bundle is an opt-in experimental package combining Satori IM core, Feishu/Lark, and a disabled-by-default QQ adapter. [4]

## Timeline

- 2026-11-28: DeepSeek AI publishes pre-release dsh-v0.2.3-alpha.3 adding experimental IM plugins, MCP Connectors tab, voice features, and Office preview. [2][5]

## Sources

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (checked 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). published 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (checked 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (checked 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (checked 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (checked 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "DeepSeek Harness." Version 64128e20, 2026-11-30. https://mimirwiki.com/wiki/deepseek-harness

---
title: "OpenAI Codex"
subtitle: "Software engineering AI agent suite by OpenAI across local and cloud environments"
canonical_url: https://mimirwiki.com/wiki/openai-codex
language: en
page_class: entity
revision_sha256: 8c3ce1fc0946798e1008754ee8f528d10225f6f09916b27f4aa00861a0fff245
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/openai-codex.md
  txt: https://mimirwiki.com/wiki/openai-codex.txt
  json: https://mimirwiki.com/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/wiki/openai-codex.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codex is OpenAI's software engineering agent suite spanning the Codex CLI, ChatGPT desktop app, IDE workflows, and Codex Cloud remote workspaces. Launched in May 2025 and generally available since October 2025, Codex delegates coding, debugging, and pull-request tasks to isolated environments, including cloud browser and desktop panels for testing live applications without local Playwright setup.

OpenAI Codex is a software engineering AI agent product suite developed by OpenAI that reads and edits codebases, runs tests and terminal commands, and proposes pull requests across local editors, the terminal, and remote cloud workspaces. Originally launched as a cloud research preview on May 16, 2025 powered by codex-1, OpenAI Codex reached general availability on October 6, 2025 with Slack integration, the Codex SDK, and workspace administration tools. Its remote execution mode, Codex Cloud, runs each task in an isolated cloud workspace with reusable published environments, repository checkouts, and built-in Browser Use and Computer Use for testing running web and desktop applications. As of December 2026, OpenAI Codex supports GPT-6.2 Astra and GPT-6.2 Sol alongside GPT-6.1 and GPT-6 series models depending on plan and workspace settings.

**Also known as:** Codex, Codex Cloud, Codex CLI

## Key facts

- **Research preview launch:** 2025-05-16 [1]
- **General availability:** 2025-10-06 [2]
- **Current flagship models:** GPT-6.2 Astra and GPT-6.2 Sol (CLI 0.166.0+) (as of 2026-12-03) [7]
- **GPT-6.1 Sol context window:** 500,000 tokens default (as of 2026-12-03) [7]
- **Cloud app testing:** Built-in Browser Use, Desktop panel, private HTTP preview (as of 2026-12-03) [5]

## Basic facts

- **Developer:** OpenAI [1]
- **Category:** AI software engineering agent [1]
- **Surfaces:** Codex CLI, ChatGPT desktop app, Codex Cloud (web/desktop/mobile), Slack, SDK (as of 2026-12-03) [2]
- **Repository hosts:** GitHub and GitLab (plus repository-free default environment) (as of 2026-12-03) [3]
- **Supported models:** GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol/Terra, GPT-6 Sol/Luna (as of 2026-12-03) [7]
- **CLI install command:** npm i -g @openai/codex [2]
- **Enterprise controls:** Admin Console Agent Security and requirements.toml (as of 2026-12-03) [5]

## OpenAI Codex launch history and general availability

OpenAI Codex was introduced by [OpenAI](https://mimirwiki.com/wiki/openai) on May 16, 2025 as a research preview of a cloud-based software engineering agent inside [ChatGPT](https://mimirwiki.com/wiki/chatgpt).[1] The initial preview ran on `codex-1`, a reinforcement-learning version of OpenAI o3 tuned for coding tasks, and launched for ChatGPT Pro, Business, and Enterprise users before expanding to ChatGPT Plus users with optional task internet access on June 3, 2025.[1]

On October 6, 2025, OpenAI announced the general availability of OpenAI Codex across editors, the terminal (`@openai/codex`), and the cloud, connected through a user's ChatGPT account.[2] That release added a Slack integration for delegating coding tasks from channels or threads, the Codex SDK for embedding the CLI agent in custom workflows, and workspace administration tools including environment controls, monitoring, and analytics dashboards.[2]

## OpenAI Codex local workflows compared with Codex Cloud

OpenAI Codex distinguishes between local development workflows (such as the Codex CLI and ChatGPT desktop app operating on a user's machine) and **Codex Cloud**, which executes coding tasks in isolated remote cloud workspaces.[3][7] In Codex Cloud, each task runs in its own workspace and continues executing even when the user's computer is asleep, allowing developers to start or review work from web, desktop, or mobile apps.[3]

Codex Cloud can run without a repository using a default environment, or check out connected GitHub or GitLab repositories into reusable published environments that preserve dependencies, tools, environment variables, and network secrets for allowed HTTPS services.[3][4] After completing edits and running test harnesses, linters, or type checkers, Codex presents verifiable terminal logs and file diffs so users can request revisions, commit changes, or open pull requests.[1][3]

| Dimension | Local Codex (CLI and desktop app) | Codex Cloud (remote workspace) |
| --- | --- | --- |
| Execution host | User's local machine | Isolated remote cloud workspace per task |
| Continuity | Requires local machine to stay active | Continues running while local computer sleeps |
| Setup reuse | Uses local filesystem and installed tools | Reusable published environments with saved state and network secrets |
| App verification | Local browser and developer tools | Cloud Browser Use, Computer Use Desktop panel, private HTTP preview |

## OpenAI Codex Cloud browser, desktop panel, and app testing

OpenAI Codex Cloud includes built-in **Browser Use** and **Computer Use** capabilities that allow the agent to start a web application inside its cloud computer, open a URL such as `http://localhost:3000`, interact with page controls, and verify that UI state persists across reloads without requiring Playwright to be installed.[5] On December 1, 2026, OpenAI highlighted these cloud browser and desktop verification tools in an official Developer Community announcement.[6]

When a task opens the **Desktop** side panel, developers can watch Codex interact with the cloud browser or desktop apps, select **Take over** to control the mouse and keyboard manually, and select **Return control** to resume agent execution.[5] Users can also inspect a running app directly in their own browser via a private HTTP preview or run repeatable Playwright tests when needed.[5] In Enterprise workspaces, Browser Use and Computer Use in Codex Cloud inherit Global Agent Security requirements and can be tailored by administrators via `requirements.toml` under **Admin Console** > **Agent Security** > **Codex Cloud**.[5]

## OpenAI Codex models, ChatGPT Work integration, and scope

OpenAI Codex shares its usage structure with ChatGPT Work while remaining dedicated to software development and technical workflows.[7] According to OpenAI Help Center documentation as of December 3, 2026, users can select [GPT-6.2](https://mimirwiki.com/wiki/gpt-6-2) Astra (for complex coding across services) or GPT-6.2 Sol (for text, images, and tools) in the Codex model selector; using GPT-6.2 Astra or GPT-6.2 Sol in Codex CLI requires CLI version `0.166.0` or later.[7]

Depending on plan, seat, and workspace settings, Codex also exposes GPT-6.1 Sol (with a default 500,000-token context window and no extra long-context surcharge within included subscription allowances), GPT-6.1 Terra, GPT-6 Sol, and GPT-6 Luna.[7] In the ChatGPT desktop app, ChatGPT Voice also provides a live voice interface for Codex, and [ChatGPT Dots](https://mimirwiki.com/wiki/chatgpt-dots) can delegate coding tasks into Codex threads.[7] As of December 3, 2026, account-level rollout timing for individual updates and benchmark accuracy across arbitrary third-party web applications in Codex Cloud remain unconfirmed.[5][7]

## Frequently asked questions

### How does Codex Cloud differ from local OpenAI Codex?

Local Codex runs on a developer's machine through the Codex CLI or desktop app, whereas Codex Cloud executes each task in an isolated remote cloud workspace that keeps running while the local computer is asleep and supports reusable published environments. [3][7]

### Can Codex Cloud test a running web application in a browser?

Yes. Codex Cloud provides built-in Browser Use and Computer Use on the task's cloud computer, letting Codex launch a local server such as localhost:3000, interact with the page, and display a Desktop panel where users can take over or open a private HTTP preview. [5][6]

### Which models are available in OpenAI Codex as of December 2026?

Depending on subscription plan and workspace settings, OpenAI Codex supports GPT-6.2 Astra, GPT-6.2 Sol (requiring Codex CLI 0.166.0 or later), GPT-6.1 Sol (500,000-token default context window), GPT-6.1 Terra, GPT-6 Sol, and GPT-6 Luna. [7]

### How do Enterprise administrators govern Codex Cloud browser and desktop tools?

In Enterprise workspaces, Browser Use and Computer Use inherit Global Agent Security settings and can be customized through requirements.toml under Admin Console > Agent Security > Codex Cloud. [5]

## Quotable sentences

- OpenAI launched Codex as a cloud software engineering agent research preview on May 16, 2025 and announced general availability on October 6, 2025. [1][2]
- Codex Cloud runs each coding task in an isolated remote workspace supporting GitHub and GitLab repositories, reusable published environments, and network secrets. [3][4]
- Codex Cloud provides cloud-hosted Browser Use and Computer Use with a Desktop panel supporting manual Take over and Return control without requiring Playwright installation. [5]
- As of December 2026, OpenAI Codex supports GPT-6.2 Astra and GPT-6.2 Sol (requiring Codex CLI version 0.166.0 or later) and GPT-6.1 Sol with a 500,000-token default context window. [7]
- Enterprise workspaces govern Codex Cloud Browser Use and Computer Use under Global Agent Security and requirements.toml in the Admin Console. [5]

## Timeline

- 2025-05-16: OpenAI launches a research preview of Codex powered by codex-1 for ChatGPT Pro, Business, and Enterprise users. [1]
- 2025-06-03: OpenAI expands Codex to ChatGPT Plus users and adds optional internet access during cloud task execution. [1]
- 2025-10-06: OpenAI announces general availability of Codex alongside Slack integration, the Codex SDK, and workspace admin analytics. [2]
- 2026-12-01: OpenAI highlights Codex Cloud's built-in cloud browser and desktop testing capabilities in an official community notice. [5][6]

## Sources

1. Introducing Codex | OpenAI. OpenAI. published 2025-05-16. https://openai.com/index/introducing-codex/ (checked 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. published 2025-10-06. https://openai.com/index/codex-now-generally-available/ (checked 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (checked 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (checked 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (checked 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. published 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (checked 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (checked 2026-12-03; tier 3: official site)

## Cite this page

Mimirwiki. "OpenAI Codex." Version 8c3ce1fc, 2026-12-03. https://mimirwiki.com/wiki/openai-codex

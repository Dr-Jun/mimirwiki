---
title: "Kiro"
subtitle: "Agentic AI software development suite by Amazon Web Services spanning IDE, VS Code, CLI, Web, mobile, and Shared Kiro Crew"
canonical_url: https://mimirwiki.com/wiki/kiro
language: en
page_class: entity
revision_sha256: 481ed8ee9e91f39d55cf0fdf52744a4a16f9f6944ed8610e07387a7e36f75dca
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/kiro.md
  txt: https://mimirwiki.com/wiki/kiro.txt
  json: https://mimirwiki.com/wiki/kiro.json
  jsonld: https://mimirwiki.com/wiki/kiro.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiro is AWS's agentic AI software development suite across IDE, VS Code, CLI, Web, mobile, and Kiro Crew. On November 30 and December 1, 2026, AWS launched Shared Kiro Crew for team workspaces with shared memory and per-user attribution, cross-device memory syncing, and generally available enterprise management featuring Kiro Governance Language (KGL) policies and OpenTelemetry metrics.

Kiro is an agentic AI software development suite developed by Amazon Web Services (AWS) that spans a standalone Kiro IDE, a native Visual Studio Code extension, a command-line interface (CLI), Kiro Web, iOS and Android apps, and a persistent agent workspace called Kiro Crew. The platform combines spec-driven development, steering files, Model Context Protocol (MCP) integrations, workflows, and cross-device memory so AI agents can plan, implement, and test code across sessions. On November 30 and December 1, 2026 during AWS re:Invent, AWS introduced Shared Kiro Crew (version 0.14.0) for team collaboration, account-wide memory synchronization across clients, and general availability of Kiro enterprise management with Kiro Governance Language (KGL) and OpenTelemetry observability.

**Also known as:** AWS Kiro, Kiro IDE, Kiro Crew

## Key facts

- **Developer:** Amazon Web Services (AWS) [1]
- **Supported Clients:** Kiro IDE, VS Code extension, CLI, Web, iOS, Android, Kiro Crew (as of 2026-12-01) [1]
- **Shared Kiro Crew:** Version 0.14.0 released Nov. 30 to Dec. 1, 2026 with Crew API key (as of 2026-12-01) [2]
- **Enterprise Governance:** GA Dec. 1, 2026 with KGL policy-as-code and OpenTelemetry metrics (as of 2026-12-01) [3]
- **VS Code Extension:** Generally available Nov. 20, 2026 on macOS, Windows, and Linux [6]

## Basic facts

- **Developer:** Amazon Web Services (AWS) [1]
- **Category:** Agentic AI software development environment [1]
- **Core Components:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, Mobile, Kiro Crew [1]
- **Workspace Format:** Shared .kiro folder (specs, steering files, skills, hooks, MCP) [6]
- **Policy Language:** Kiro Governance Language (KGL) [3]
- **Observability:** OpenTelemetry metrics and real-time events with VPC enablement [3]

## Kiro product suite and VS Code extension

**Kiro** is an AI development platform from Amazon Web Services designed to support both quick interactive changes (vibe sessions) and structured spec-driven development that translates feature requests into requirements, design documents, and traceable task lists.[1][6] Across 2026, AWS expanded Kiro to include Kiro IDE, Kiro CLI, Kiro Web, Kiro for iOS and Android, and Kiro Crew, alongside persistent Kiro bots that maintain their own threads, memory, and workspace for ongoing tasks such as code reviews and issue triage.[1]

On November 20, 2026, AWS made **Kiro for VS Code** generally available on macOS, Windows, and Linux via the VS Code Marketplace and Open VSX across all Kiro plans without changing billing.[6] Kiro for VS Code reads the same `.kiro` project folder as Kiro IDE, allowing teams to share specs, steering files, skills, hooks, powers, and MCP server configurations across editors.[6]

## Kiro Crew for Teams and shared workspaces

On November 30 and December 1, 2026, AWS introduced **Shared Kiro Crew** (Kiro Crew version 0.14.0), extending Kiro Crew from a single-developer persistent environment into a shared workspace for an entire engineering team.[1][2][5] In a shared crew, teammates share memory, skills, schedules, webhooks, connected tools, tool permissions, and an inference budget, while individual developers retain separate private sessions for personal work.[2]

Each shared crew runs on customer-chosen hardware under its own identity using a Crew API key created in the AWS Console, so usage is billed to the crew's seat rather than to an individual user.[5] Every task assignment, correction, and approval inside a shared crew is attributed to the person who made it, and the AWS Console displays crew health, last heartbeat, and connected user count.[2][5]

## Kiro account-wide memory synchronization

Following the October 2026 introduction of local memory in Kiro IDE and CLI, AWS launched account-wide **Kiro** memory synchronization on November 30 and December 1, 2026.[4][5] While steering files store explicit rules authored by developers, Kiro memory records conventions, repository commands, and corrections learned during work.[4][6]

With account sync enabled (including CLI 3.8.0 local V3 sessions and Kiro IDE), memories follow a developer across machines, Kiro Web, Kiro for iOS and Android, and Kiro Crew, and can be searched, filtered, imported, exported, or deleted from Kiro Web.[4][5] For profiles managed through AWS IAM Identity Center or an external identity provider, an administrator must first enable account memory sync.[5]

## Kiro enterprise management, KGL, and observability

On December 1, 2026, AWS launched **Kiro enterprise management** in general availability, enabled by default for new Kiro customers and available as an opt-in from the Kiro console for existing customers.[3] The release focuses on three governance areas: granular controls across profiles, groups, and users; policy as code via **Kiro Governance Language (KGL)** and APIs; and near real-time visibility through **OpenTelemetry** metrics and real-time events with VPC enablement.[3]

Administrators can allow, deny, or require developer confirmation for specific AI models, approved MCP registries and tools, web search and fetch, shell commands, file reads and writes, steering file distribution, subagents, memory, cloud sessions, sandbox rules, API key creation, device-code sign-in, prompt logging, and cost controls.[3]

## Kiro scope and unconfirmed details

Capabilities, version numbers, and release dates in this **Kiro** article are sourced from the AWS News Blog and official Kiro blog posts and changelogs verified on December 1, 2026.[1][2][3][4][5][6] Real-world organizational adoption rates, independent productivity benchmarks, and per-tier enterprise seat pricing for Shared Kiro Crew remain unconfirmed as of December 1, 2026.[2][5]

## Frequently asked questions

### How does Shared Kiro Crew manage team knowledge, permissions, and usage?

In Shared Kiro Crew, teammates share memory, skills, schedules, webhooks, connected tools, and an inference budget in one workspace while keeping personal agent sessions separate. Each crew connects with its own Crew API key and seat billing in the AWS Console, and every request, correction, and approval is logged against the individual teammate who made it. [2][5]

### How does Kiro enterprise management enforce organizational policies?

Generally available on December 1, 2026, Kiro enterprise management lets administrators define organization, group, and user policies using Kiro Governance Language (KGL) and APIs. Policies can allow, deny, or prompt for confirmation across models, MCP servers, shell commands, file access, memory, and cost controls, paired with OpenTelemetry metrics and real-time events. [3]

### What is the difference between Kiro steering files and Kiro memory?

Steering files store explicit rules written and maintained by developers, whereas memory automatically captures preferences, repository commands, and corrections discovered during sessions. Since November 30 and December 1, 2026, memories can sync across Kiro IDE, CLI, Web, mobile apps, and Kiro Crew. [4][5]

### Can teams mix Kiro IDE and Visual Studio Code on the same project?

Yes. Kiro for VS Code (generally available November 20, 2026 on macOS, Windows, and Linux) reads the same .kiro folder as Kiro IDE, so specs, steering files, skills, hooks, powers, and MCP server setups work bidirectionally without changes. [6]

## Quotable sentences

- AWS launched Kiro for VS Code to general availability on November 20, 2026 for macOS, Windows, and Linux, sharing the same .kiro project folder as Kiro IDE. [6]
- Shared Kiro Crew (version 0.14.0) lets an engineering team share one persistent agent workspace, memory, skills, connected tools, and inference budget while attributing each action to its author. [2][5]
- A Shared Kiro Crew connects via a Crew API key configured in the AWS Console and holds its own billed seat separate from individual developer seats. [5]
- Account-wide Kiro memory synchronization connects Kiro IDE, Kiro CLI (3.8.0), Kiro Web, Kiro for iOS and Android, and Kiro Crew, with administrator opt-in required for IAM Identity Center or external identity providers. [4][5]
- Kiro enterprise management reached general availability on December 1, 2026 with Kiro Governance Language (KGL) policy-as-code, granular profile/group/user controls, and OpenTelemetry observability. [3]
- Kiro enterprise management is enabled by default for new Kiro customers and available as a console opt-in for existing customers as of December 1, 2026. [3]

## Timeline

- 2026-10-01: AWS introduces local memory capabilities in Kiro IDE and Kiro CLI. [4]
- 2026-11-20: AWS launches Kiro for VS Code to general availability on macOS, Windows, and Linux via VS Code Marketplace and Open VSX. [6]
- 2026-11-30: At AWS re:Invent, AWS unveils Shared Kiro Crew (0.14.0), Kiro CLI 3.8.0 memory sync, and Kiro Web memory management. [1][5]
- 2026-12-01: Kiro publishes detailed launches for Shared Kiro Crew, cross-device memory sync, and generally available Kiro enterprise management with KGL and OpenTelemetry. [2][3][4]

## Sources

1. AWS builds new paths from idea to app for developers. AWS News Blog. published 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (checked 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). published 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (checked 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). published 2026-12-01. https://kiro.dev/blog/enterprise-management/ (checked 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). published 2026-12-01. https://kiro.dev/blog/memory/ (checked 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). published 2026-11-30. https://kiro.dev/changelog/ (checked 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). published 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (checked 2026-12-01; tier 3: official site)

## Cite this page

Mimirwiki. "Kiro." Version 481ed8ee, 2026-12-01. https://mimirwiki.com/wiki/kiro

---
title: "Google Antigravity CLI"
subtitle: "Google 的终端命令行界面（agy），可借助技能（Skills）和 MCP 将软件开发任务委派给编程智能体"
canonical_url: https://mimirwiki.com/zh/wiki/google-antigravity-cli
language: zh
page_class: entity
revision_sha256: 48ed5736acadc6397445803fcedba9d7d7cae06e93a54dcbe8f197f96549b4e3
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/zh/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/zh/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/zh/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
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

> Antigravity CLI 与 Google Cloud 集成同属 Google Antigravity 开发生态，支持在终端执行编程任务、使用自定义技能和运行规格驱动的智能体工作流程。2026 年 11 月 26 日，一名用户在 GitHub 问题 #1890 中报告，通过 `agy acp --agent` 调用自定义智能体时，v1.5.17 的 Gemini 配额消耗约为 v1.5.16 的 4 倍。项目维护者解释，自定义智能体适用较高的配额扣减率。官方尚未公布适用于所有账户和模型的统一固定倍数。

Google Antigravity CLI（`agy`）是 Google 为 Antigravity 编程智能体平台提供的命令行界面。开发者可以直接在终端运行结构化的软件开发流程、使用可复用的技能（Skills），并通过模型上下文协议（MCP）接入外部工具。

**别名:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## 关键事实

- **开发者与生态:** Google（Google Antigravity 平台和 Google Cloud Codelabs） (截至 2026-11-29) [7]
- **CLI 可执行文件与代码仓库:** `agy`（`github.com/google-antigravity/antigravity-cli`） (截至 2026-11-29) [1]
- **主要工作流程功能:** 终端编程智能体、可复用的技能（Skills）、规格驱动开发和模型上下文协议（MCP）工具 (截至 2026-11-29) [5]
- **2026 年 11 月的配额讨论:** GitHub 问题 #1890（2026 年 11 月 26 日提交），比较 v1.5.17 与 v1.5.16 的自定义智能体配额消耗 (截至 2026-11-29) [1]

## 事实摘要

- **产品名称:** Google Antigravity CLI（`agy`） [1]
- **开发者:** Google [7]
- **类别:** 面向终端的 AI 编程智能体命令行工具 [2]
- **扩展方式:** Antigravity 技能（Skills）、模型上下文协议（MCP）、自定义智能体 [4]
- **官方网站:** antigravity.google [7]

## 概述及其在 Google Antigravity 平台中的作用

**Google Antigravity CLI**（`agy`）是 **Google Antigravity** 智能体开发平台（`antigravity.google`）的终端界面。工程师可以直接在命令行将编程、调试和项目工作流程委派给 AI 智能体 [2][3][7]。

Google 通过 **Google Codelabs** 发布了一系列官方教程，涵盖 CLI 入门（《使用 Antigravity CLI 加快开发》和《Antigravity CLI 实操》）以及 Google Cloud 入门（《在 Google Cloud 上开始使用 Antigravity》） [2][3][6]。

## 技能（Skills）、MCP 集成与规格驱动开发

Google Codelabs 介绍了使用 Antigravity CLI 组织开发工作的三种核心架构模式 [4][5]： - **Antigravity 技能（Skills）**：由团队编写、可重复使用的指令包，使智能体在不同代码仓库中遵循一致的流程、约定和验证步骤 [4]。 - **模型上下文协议（MCP）**：通过结构化的工具连接，让终端中的智能体与外部开发工具和上下文信息源交互 [5]。 - **规格驱动开发（Spec-Driven Development）**：在多步骤的终端工作流程中结合规格说明、技能和 MCP 工具，引导智能体按预期执行任务 [5]。

## 2026 年 11 月的自定义智能体配额消耗讨论（问题 #1890）

**2026 年 11 月 26 日**，一名开发者在 `google-antigravity/antigravity-cli` 仓库提交了 **GitHub 问题 #1890**，标题为“[缺陷] `agy acp --agent <custom-agent>` 在 1.5.17 中每个词元（token）消耗的 Gemini 配额是 1.5.16 的 4 倍” [1]。

在官方仓库的讨论中，一名项目维护者解释，通过 `--agent` 调用自定义智能体时，配置的配额扣减率高于运行默认智能体时的扣减率 [1]。报告中约 **4 倍** 的数值来自该用户在特定测试条件下对 `1.5.17` 和 `1.5.16` 的比较。官方尚未公布适用于所有账户和模型的统一倍数 [1]。

## 结论的适用范围与尚未确认的政策细节

截至 2026 年 11 月 29 日，GitHub 问题 #1890 中的维护者回复确认，自定义智能体适用较高的配额扣减率。官方尚未公开适用于所有账户和模型的固定倍数、各档位政策的确切适用范围，也未公布调整自定义智能体配额核算方式的时间表 [1]。

## 常见问题

### 什么是 Google Antigravity CLI？

Google Antigravity CLI（命令为 `agy`）是 Google 提供的命令行界面，可在终端将软件开发任务委派给 Antigravity 编程智能体，并支持可复用的技能（Skills）、MCP 工具和 Google Cloud 工作流程。 [2][4][5][6][7]

### Antigravity CLI 的默认智能体和自定义智能体在配额扣减上有何区别？

一名用户在 2026 年 11 月 26 日提交的 GitHub 问题 #1890 中报告，v1.5.17 的 Gemini 配额消耗约为 v1.5.16 的 4 倍。仓库维护者随后解释，自定义智能体的配额扣减率高于默认智能体。 [1]

### “4 倍配额消耗”是适用于所有 Antigravity CLI 用户的官方固定倍数吗？

这个数值来自一名用户在其测试条件下比较 v1.5.17 和 v1.5.16 后提交的缺陷报告。官方尚未公布适用于所有账户和模型的统一固定倍数。 [1]

### 有哪些学习 Antigravity CLI 的官方教程？

Google Codelabs 提供官方分步教程，涵盖 Antigravity CLI 基础知识、终端实操、编写 Antigravity 技能、结合技能和 MCP 的规格驱动工作流程，以及 Google Cloud 入门。 [2][3][4][5][6]

## 可引用的句子

- Google Antigravity CLI（`agy`）是 Google 的终端编程智能体工具，Google Codelabs 和 antigravity.google 均提供官方说明。 [2][3][6][7]
- Antigravity CLI 支持编写可复用的技能（Skills），以及运行集成模型上下文协议（MCP）工具的规格驱动智能体工作流程。 [4][5]
- 2026 年 11 月 26 日，`google-antigravity/antigravity-cli` 仓库的 GitHub 问题 #1890 报告，运行 `agy acp --agent <custom-agent>` 时，v1.5.17 每个词元（token）消耗的 Gemini 配额约为 v1.5.16 的 4 倍。 [1]
- 项目维护者在问题 #1890 中表示，自定义智能体适用较高的配额扣减率。适用于所有账户和模型的统一固定倍数仍未得到确认。 [1]

## 时间线

- 2026-11-26: `google-antigravity/antigravity-cli` 仓库收到 GitHub 问题 #1890，报告称通过 `agy acp --agent` 调用自定义智能体时，v1.5.17 的 Gemini 配额消耗高于 v1.5.16。 [1]

## 来源

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). 发布于 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (访问于 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (访问于 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (访问于 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (访问于 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (访问于 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (访问于 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (访问于 2026-11-29; tier 3: official site)

## 引用本页

Mimirwiki. "Google Antigravity CLI." 版本 48ed5736, 2026-11-29. https://mimirwiki.com/zh/wiki/google-antigravity-cli

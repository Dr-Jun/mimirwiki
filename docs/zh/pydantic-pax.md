---
title: "Pydantic Pax"
subtitle: "基于测试版 Pydantic AI Harness SDK 构建的插件优先终端编程智能体，由 Pydantic 团队于 2026 年 11 月 25 日推出"
canonical_url: https://mimirwiki.com/zh/wiki/pydantic-pax
language: zh
page_class: entity
revision_sha256: db54c2548bdcd401a05e7283369c3bc9a21359f99f225c593acdc1a0c0a86cbf
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/zh/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/zh/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/zh/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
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

> Pydantic Pax（pydantic-ai-pax）是基于测试版 Pydantic AI Harness SDK 构建的官方终端编程智能体，由 Pydantic 团队于 2026 年 11 月 25 日发布。它采用模块化、插件优先的架构，提供默认的 Coder 能力包和沙箱化工作区工具，并支持自定义 Pydantic AI 智能体、MCP 服务器、Logfire 追踪以及可切换的模型提供商。

Pydantic Pax（以 Python 包 pydantic-ai-pax 分发）是 Pydantic 团队基于测试版 Pydantic AI Harness SDK（pydantic-ai-harness）开发的官方终端编程智能体，于 2026 年 11 月 25 日发布。Pax 围绕模块化、插件优先的终端用户界面（TUI）构建，默认加载 Coder 能力包，用于本地文件编辑、搜索、Shell 命令和工作区管理，同时将沙箱、模型上下文协议（MCP）集成以及 Logfire 追踪视为可开关的插件。开发者还可以通过 --agent 参数接入自定义的 Pydantic AI 智能体，在会话中随时切换 Pydantic AI 支持的任意模型提供商，并保存、恢复或分叉终端会话。

**别名:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## 关键事实

- **发布日期与 SDK 状态:** 2026 年 11 月 25 日发布；底层 Pydantic AI Harness SDK 以测试版形式推出 (截至 2026-11-25) [1]
- **架构与能力库:** 基于 pydantic-ai-harness 构建的插件优先终端界面（100 多项可组合能力） (截至 2026-11-25) [3]
- **工作区与插件控制:** Coder 能力包（文件、grep、Shell），本地或云端沙箱（如 E2B、Modal），MCP、Logfire 均可通过 /plugins 开关 (截至 2026-11-25) [2]
- **安装要求:** 需要 Python 3.11 及以上版本，可通过 uvx pydantic-ai-pax 或 uv tool install pydantic-ai-pax 安装 (截至 2026-11-28) [7]

## 事实摘要

- **开发者:** Pydantic 团队 [1]
- **首次公开发布:** 2026 年 11 月 25 日（与测试版 Pydantic AI Harness SDK 同步） [1]
- **软件包:** pydantic-ai-pax（终端智能体）、pydantic-ai-harness（SDK） [5]
- **运行环境要求:** Python 3.11 或更高版本 [7]
- **扩展模型:** 模块化 /plugins 系统，以及用于接入自定义 Pydantic AI 智能体的 --agent 参数 [2]
- **支持的沙箱与追踪:** 本地和云端沙箱（E2B、Modal）、MCP 服务器、Pydantic Logfire [3]

## Pax 的工作区执行与插件系统如何运作

Pax 并非硬编码固定的编程循环，而是在 Pydantic AI Harness SDK（pydantic-ai-harness）之上叠加了一层终端用户界面。该 SDK 提供 100 多项模块化能力，包括文件与 Shell 工具、记忆、子智能体、护栏、模型回退，以及 E2B、Modal 等本地或云端沙箱。[1][3][4] 在 Pax 内部，每个主要子系统都作为插件进行管理，用户可通过 /plugins 菜单随时开关或替换。[2][6][7]

| 层级 | 组件 | 运行行为 |
| --- | --- | --- |
| 默认编程工作区 | Coder 能力包 | 为本地代码仓库提供文件编辑、grep/搜索、Shell 执行和上下文管理[4] |
| 插件系统（/plugins） | Coder、沙箱、MCP 集成、Logfire 追踪 | 模块化插件，可在运行时启用或禁用；禁用 Coder 后，Pax 将变为普通聊天客户端[2][7] |
| 自定义智能体注入 | --agent 参数（如 module:agent） | 在同一终端界面中，用用户自己的 Pydantic AI 智能体替换默认编程智能体[1][2] |

## 模型切换与会话管理

由于 Pax 直接构建于 Pydantic AI 之上，它可与该框架支持的任意模型提供商配合使用，允许在对话过程中切换模型，或在触发速率限制时配置备用账户。[2] 终端会话会自动保存，开发者可以恢复之前的工作、将对话分叉到后台、回退提示词，或导入 Claude Code、Codex 等工具中的既有会话。[2]

## 通过 uv 安装与 macOS 命名说明

Pax 需要 Python 3.11 或更高版本，无需永久安装即可通过 uvx pydantic-ai-pax 直接运行，也可以通过 uv tool install pydantic-ai-pax 进行全局安装。[5][7] 开发文档和开发者指南指出，macOS 内置了一个与之无关的归档工具，位于 /bin/pax，因此 macOS 用户应直接调用 pydantic-ai-pax，或确认 PATH 中的优先级。[7]

## 截至 2026 年 11 月的稳定性与基准准确性尚未验证

截至 2026 年 11 月 28 日，由于底层 Pydantic AI Harness SDK 仍处于测试阶段，Pax 与 SDK 正式稳定版的 API 兼容性，以及其在真实编程任务中的独立基准准确率，尚未得到验证。[1][6]

## 常见问题

### Pydantic Pax 中的工作区和插件如何工作？

Pax 运行于 Pydantic AI Harness SDK 之上，将其默认的 Coder 工作区工具（文件编辑、grep、Shell）、沙箱（如 E2B 或 Modal）、MCP 服务器和 Logfire 追踪均视为模块化插件，可通过 /plugins 菜单开关。 [2][3][4][7]

### 开发者能否在 Pax 中运行自己的自定义 Pydantic AI 智能体？

可以。传入 --agent 参数（如 --agent my_module:agent）即可将自定义 Pydantic AI 智能体直接加载到 Pax 的终端界面中，替代默认的 Coder 插件。 [1][2]

### Pax 与 Pydantic AI Harness 是什么关系？

Pydantic AI Harness（pydantic-ai-harness）是处于测试阶段的能力与智能体基础设施 SDK，包含 100 多个构建模块；Pax（pydantic-ai-pax）则是基于该 SDK 构建的官方终端编程智能体。 [1][3][5]

### 如何安装或运行 Pydantic Pax？

在安装有 Python 3.11+ 和 uv 的环境中，可直接运行 uvx pydantic-ai-pax，或通过 uv tool install pydantic-ai-pax 安装（在 macOS 上使用 pydantic-ai-pax 可避免与 /bin/pax 冲突）。 [7]

## 可引用的句子

- 2026 年 11 月 25 日，Pydantic 团队发布了 Pax（pydantic-ai-pax），这是一款基于测试版 Pydantic AI Harness SDK（pydantic-ai-harness）构建的终端编程智能体。 [1][5][6]
- Pydantic AI Harness 提供 100 多项模块化能力，包括 Coder 能力包、记忆、子智能体、护栏，以及本地或云端沙箱（E2B、Modal）。 [3][4]
- Pax 将 Coder、沙箱、MCP 集成和 Logfire 追踪作为可在运行时通过 /plugins 开关的插件进行管理，并支持通过 --agent 接入自定义 Pydantic AI 智能体。 [1][2][7]
- 截至 2026 年 11 月 28 日，Pax 在 SDK 正式稳定版之后的兼容性，以及独立的真实任务准确率基准，仍未得到验证。 [1][6]

## 时间线

- 2026-11-25: Pydantic 团队宣布推出 Pax（pydantic-ai-pax），并以测试版形式发布 Pydantic AI Harness SDK。 [1][6]

## 来源

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. 发布于 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (访问于 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (访问于 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (访问于 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (访问于 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (访问于 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. 发布于 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (访问于 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. 发布于 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (访问于 2026-11-28; tier 2: academic or news)

## 引用本页

Mimirwiki. "Pydantic Pax." 版本 db54c254, 2026-11-28. https://mimirwiki.com/zh/wiki/pydantic-pax

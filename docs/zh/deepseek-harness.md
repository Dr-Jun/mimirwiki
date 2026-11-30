---
title: "DeepSeek Harness"
subtitle: "DeepSeek AI 开发的开源插件式 AI 智能体运行时，提供实验性即时通信连接器"
canonical_url: https://mimirwiki.com/zh/wiki/deepseek-harness
language: zh
page_class: entity
revision_sha256: abcd442e37f0ad4f2a84bc6af55c41e614e2baf285679f5660ee0cbdbc428671
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/zh/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/zh/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/zh/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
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

> DeepSeek Harness（dsh）是 DeepSeek AI 开发的开源插件式智能体运行时，基于 Cordis，目前处于开发者预览阶段。2026 年 11 月 28 日发布的预发行版本 dsh-v0.2.3-alpha.3 新增实验性即时通信软件包（@deepseek-ai/dsh-im 和 @deepseek-ai/dsh-im-bundle，可连接飞书、Lark 和 QQ）、MCP 连接器管理及语音插件。

DeepSeek Harness（`dsh`）是 DeepSeek AI 开发的开源 AI 智能体运行时和执行框架，基于 Cordis 采用「一切皆插件」的架构。它以开发者预览版的形式通过 npm（`npx @deepseek-ai/dsh web`）和 GitHub 发布，将底层语言模型与智能体会话托管、工具连接器及用户界面分离。2026 年 11 月 28 日（UTC）发布的预发行版本 `dsh-v0.2.3-alpha.3` 新增了实验性即时通信（IM）插件、语音输入与语音合成、Office 原生预览，以及用于管理模型上下文协议（MCP）服务器的「连接器」选项卡。

**别名:** dsh, @deepseek-ai/dsh

## 关键事实

- **开发方:** DeepSeek AI [1]
- **架构:** 基于 Cordis 的「一切皆插件」运行时 [1]
- **最新预发行版本:** dsh-v0.2.3-alpha.3（2026 年 11 月 28 日 UTC 发布） (截至 2026-11-30) [2]
- **开发阶段:** 开发者预览（预计会有破坏兼容性的变更） (截至 2026-11-30) [1]
- **默认本地 Web 界面:** 通过 npx @deepseek-ai/dsh web 启动，地址为 http://127.0.0.1:3080 (截至 2026-11-30) [1]

## 事实摘要

- **项目名称:** DeepSeek Harness（dsh） [1]
- **开发方:** DeepSeek AI [1]
- **插件框架:** Cordis [1]
- **运行环境要求:** Node.js（npm / pnpm） [1]
- **预发行版本标签:** dsh-v0.2.3-alpha.3（2026-11-28 UTC） [2]
- **实验性即时通信软件包:** @deepseek-ai/dsh-im、@deepseek-ai/dsh-im-bundle [3]
- **文档所列即时通信适配器:** 飞书 / Lark（提供配置说明）、QQ（已包含，默认禁用） [4]

## DeepSeek Harness 的架构及其与模型的分离

DeepSeek Harness（`dsh`）是 DeepSeek AI 开发的开源智能体运行时，基于 Cordis 采用「一切皆插件」的设计。[1][6] 在 AI 技术栈中，基础模型与执行框架各司其职。DeepSeek Harness 负责托管智能体会话、管理工作区文件树和 Git 工作树、连接外部工具和模型上下文协议（MCP）服务器，并呈现本地 Web 界面或桌面视图等会话界面。[1][2]

项目仓库明确将 DeepSeek Harness 标为开发者预览版。项目迭代迅速，期间会有破坏兼容性的变更。[1] 安装 Node.js 后，用户可运行 `npx @deepseek-ai/dsh web`，在 `http://127.0.0.1:3080` 启动本地 Web 界面（可加上 `--no-open` 禁止自动打开浏览器），也可依次运行 `pnpm install`、`pnpm run build` 和 `pnpm dsh web`，从源代码构建并启动。[1]

## DeepSeek Harness v0.2.3-alpha.3 的新增功能

预发行版本 `dsh-v0.2.3-alpha.3`（提交 `841f76d`）于 2026 年 11 月 28 日（UTC）发布，引入了多项新插件和工作流程更新。[2][5] 发布说明列出的主要新增功能包括使用 DeepSeek 云端语音转文本服务的语音输入、使用 DeepSeek 语音合成朗读助手完整回复的实验性文本转语音插件、实验性 Office 原生桌面预览插件，以及可在群聊和私聊中发起智能体任务并接收回复的实验性即时通信（IM）插件。[2]

该版本还在插件管理页面新增了「连接器」选项卡，可用于安装官方连接器，以及配置或测试自定义 MCP 服务器。针对子智能体的输入功能也有所扩展，支持切换模型和添加图片附件。此外，该版本支持在关联的 Git 工作树中暂存和提交更改，并提供统一的审查功能，支持 GitHub 拉取请求（Pull Request）和 GitLab 合并请求（Merge Request）。[2]

## DeepSeek Harness 的实验性即时通信软件包和适配器

在 `dsh-v0.2.3-alpha.3` 标签对应的版本中，DeepSeek Harness 的实验性即时通信功能分为两个有文档说明的软件包：`@deepseek-ai/dsh-im` 和 `@deepseek-ai/dsh-im-bundle`。[3][4] `@deepseek-ai/dsh-im` 是独立于具体平台的即时通信宿主。它按规则决定哪些聊天可以接入，为接入的消息按聊天分别分配序号并存储，通过 `im/message` 的瀑布式处理流程将消息路由到托管的智能体会话，管理收件箱的持久化投递和出站消息的发布回执，并提供 `im_*` 工具。[3]

`@deepseek-ai/dsh-im-bundle` 将该宿主与 Satori 即时通信核心、飞书 / Lark 和 QQ 适配器以及聊天斜杠命令打包在一起，使获准接入的聊天可以连接到同一个持久化智能体会话。[4] 文档说明，该软件包需单独安装，使用时需要飞书应用和持久化本地存储。发送者允许名单和写入权限通过配置档补丁设置。软件包包含 QQ 适配器，该适配器默认禁用。[4]

## DeepSeek Harness 的功能范围和尚未确认的事项

本文所述的 DeepSeek Harness 功能依据 2026 年 11 月 30 日核验的资料，包括公开的 GitHub 仓库、`dsh-v0.2.3-alpha.3` 发布说明、实验性软件包的 README 文件和 DeepSeek 官方 Harness 页面。[1][2][3][4][5][6] 达到稳定并正式开放使用的时间表、超出文档所述实验范围的渠道适配器长期维护安排，以及对生产环境中长期运行可靠性的独立验证结果，仍有待确认。[1][4]

## 常见问题

### AI 模型、DeepSeek Harness 和实验性即时通信插件各有什么作用？

AI 模型负责推理和生成文本。DeepSeek Harness 是基于 Cordis 的运行时，负责管理智能体会话、工作区和 MCP 工具。实验性即时通信软件包（@deepseek-ai/dsh-im 和 @deepseek-ai/dsh-im-bundle）负责将获准接入的聊天渠道连接到这些托管会话。 [1][2][3][4]

### 如何在本地运行 DeepSeek Harness？

安装 Node.js 后，可运行 npx @deepseek-ai/dsh web，在 http://127.0.0.1:3080 启动本地 Web 界面。也可以克隆 GitHub 仓库，依次运行 pnpm install、pnpm run build 和 pnpm dsh web。 [1]

### @deepseek-ai/dsh-im-bundle 的文档列出了哪些即时通信平台？

在 dsh-v0.2.3-alpha.3 标签对应的版本中，@deepseek-ai/dsh-im-bundle 包含 Satori 即时通信核心，以及飞书 / Lark 和 QQ 适配器。接入飞书需要飞书应用和持久化本地存储。QQ 适配器已包含在软件包中，默认禁用。 [4]

### DeepSeek Harness 是否已达到可在生产环境中稳定使用的阶段？

尚未达到。项目仓库说明，DeepSeek Harness 处于开发者预览阶段，迭代迅速，期间会有破坏兼容性的变更。即时通信整合包标为实验性功能，需单独安装。 [1][4]

## 可引用的句子

- DeepSeek Harness（dsh）是 DeepSeek AI 基于 Cordis 插件架构开发的开源 AI 智能体执行框架。 [1]
- 运行 npx @deepseek-ai/dsh web 后，DeepSeek Harness 的 Web 界面默认在 http://127.0.0.1:3080 启动。 [1]
- 预发行版本 dsh-v0.2.3-alpha.3（2026 年 11 月 28 日 UTC）新增了实验性即时通信、语音输入、语音合成、Office 桌面预览，以及用于管理 MCP 服务器的「连接器」选项卡。 [2]
- @deepseek-ai/dsh-im 是独立于具体平台的即时通信宿主，负责按规则接入聊天、按聊天为消息编号并存储、管理持久化回执，以及托管智能体会话。 [3]
- @deepseek-ai/dsh-im-bundle 是需单独安装的实验性软件包，集成了 Satori 即时通信核心、飞书 / Lark 适配器和默认禁用的 QQ 适配器。 [4]

## 时间线

- 2026-11-28: DeepSeek AI 发布预发行版本 dsh-v0.2.3-alpha.3，新增实验性即时通信插件、MCP「连接器」选项卡、语音功能和 Office 预览。 [2][5]

## 来源

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (访问于 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). 发布于 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (访问于 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (访问于 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (访问于 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (访问于 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (访问于 2026-11-30; tier 3: official site)

## 引用本页

Mimirwiki. "DeepSeek Harness." 版本 abcd442e, 2026-11-30. https://mimirwiki.com/zh/wiki/deepseek-harness

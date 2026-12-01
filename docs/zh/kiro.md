---
title: "Kiro"
subtitle: "Amazon Web Services推出的智能体AI软件开发套件，覆盖IDE、VS Code、CLI、Web、移动端与Shared Kiro Crew"
canonical_url: https://mimirwiki.com/zh/wiki/kiro
language: zh
page_class: entity
revision_sha256: 29ae1e454b777d8e038033ad8d2a24322cb98b9256d8b892c87067e3f09dd09a
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/kiro.md
  txt: https://mimirwiki.com/zh/wiki/kiro.txt
  json: https://mimirwiki.com/zh/wiki/kiro.json
  jsonld: https://mimirwiki.com/zh/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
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

> Kiro是AWS推出的智能体AI软件开发套件，涵盖IDE、VS Code、CLI、Web、移动端和Kiro Crew。2026年11月30日至12月1日，AWS发布了支持共享记忆与按用户归属记录的团队工作区Shared Kiro Crew、跨设备记忆同步，以及提供Kiro治理语言（KGL）策略和OpenTelemetry指标的企业管理正式版。

Kiro是由Amazon Web Services（AWS）开发的智能体AI软件开发套件，涵盖独立版Kiro IDE、原生Visual Studio Code扩展、命令行界面（CLI）、Kiro Web、iOS和Android应用，以及名为Kiro Crew的持久化智能体工作区。该平台结合了规范驱动开发（spec-driven development）、引导文件（steering files）、模型上下文协议（MCP）集成、工作流以及跨设备记忆功能，使AI智能体能够跨会话规划、实现并测试代码。在2026年11月30日至12月1日的AWS re:Invent大会期间，AWS推出了面向团队协作的Shared Kiro Crew（0.14.0版）、跨客户端的账户级记忆同步，以及配备Kiro治理语言（KGL）和OpenTelemetry可观测性的Kiro企业管理正式版。

**别名:** AWS Kiro, Kiro IDE, Kiro Crew

## 关键事实

- **开发者:** Amazon Web Services（AWS） [1]
- **支持客户端:** Kiro IDE、VS Code扩展、CLI、Web、iOS、Android、Kiro Crew (截至 2026-12-01) [1]
- **Shared Kiro Crew:** 2026年11月30日至12月1日发布0.14.0版，支持Crew API密钥 (截至 2026-12-01) [2]
- **企业治理:** 2026年12月1日正式发布，支持KGL策略即代码与OpenTelemetry指标 (截至 2026-12-01) [3]
- **VS Code扩展:** 2026年11月20日在macOS、Windows和Linux平台正式发布 [6]

## 事实摘要

- **开发者:** Amazon Web Services（AWS） [1]
- **类别:** 智能体AI软件开发环境 [1]
- **核心组件:** Kiro IDE、Kiro for VS Code、Kiro CLI、Kiro Web、移动端、Kiro Crew [1]
- **工作区格式:** 共享.kiro文件夹（规范、引导文件、技能、钩子、MCP） [6]
- **策略语言:** Kiro治理语言（KGL） [3]
- **可观测性:** OpenTelemetry指标与实时事件（支持VPC启用） [3]

## Kiro产品套件与VS Code扩展

**Kiro**是Amazon Web Services推出的AI开发平台，旨在同时支持快速交互式修改（vibe会话）以及将功能需求转化为需求文档、设计文档和可追踪任务列表的结构化规范驱动开发。[1][6] 2026年期间，AWS将Kiro扩展至Kiro IDE、Kiro CLI、Kiro Web、iOS和Android版Kiro以及Kiro Crew，同时还推出了持久化Kiro机器人，后者拥有独立线程、记忆和工作区，用于执行代码审查和问题分类等持续性任务。[1]

2026年11月20日，AWS通过VS Code Marketplace和Open VSX在macOS、Windows和Linux上正式发布了**Kiro for VS Code**，面向所有Kiro订阅方案开放且不改变计费方式。[6] Kiro for VS Code与Kiro IDE读取相同的`.kiro`项目文件夹，使团队能够在不同编辑器之间共享规范、引导文件、技能、钩子、功能组件以及MCP服务器配置。[6]

## 面向团队的Kiro Crew与共享工作区

2026年11月30日至12月1日，AWS推出了**Shared Kiro Crew**（Kiro Crew 0.14.0版），将Kiro Crew从单开发者持久化环境扩展为面向整个工程团队的共享工作区。[1][2][5] 在共享Crew中，团队成员共享记忆、技能、定时任务、Webhook、已连接工具、工具权限和推理预算，同时每位开发者仍保留各自独立的私人会话用于个人工作。[2]

每个共享Crew使用在AWS控制台中创建的Crew API密钥，以自身独立身份运行在客户选择的硬件上，因此用量按Crew席位而非个人用户计费。[5] 共享Crew中的每一项任务分配、修改和审批都会归属到具体执行成员，AWS控制台还会显示Crew健康状态、最后心跳和已连接用户数。[2][5]

## Kiro账户级记忆同步

继2026年10月在Kiro IDE和CLI中引入本地记忆功能后，AWS于2026年11月30日至12月1日推出了账户级**Kiro**记忆同步功能。[4][5] 引导文件保存由开发者编写的明确规则，而Kiro记忆则会记录工作过程中习得的规范、代码库命令和修正内容。[4][6]

启用账户同步后（包括CLI 3.8.0本地V3会话和Kiro IDE），记忆可跟随开发者跨设备同步至Kiro Web、iOS和Android版Kiro以及Kiro Crew，并可在Kiro Web中进行搜索、筛选、导入、导出或删除。[4][5] 对于通过AWS IAM Identity Center或外部身份提供商管理的配置文件，必须先由管理员启用账户记忆同步。[5]

## Kiro企业管理、KGL与可观测性

2026年12月1日，AWS正式推出**Kiro企业管理**正式版，新Kiro客户默认启用，现有客户可在Kiro控制台中选择启用。[3] 该版本聚焦于三大治理领域：跨配置文件、群组和用户的精细化控制；通过**Kiro治理语言（KGL）**与API实现策略即代码；以及借助支持VPC启用的**OpenTelemetry**指标和实时事件实现近实时可见性。[3]

管理员可以针对特定AI模型、已批准的MCP注册表与工具、网页搜索与抓取、Shell命令、文件读写、引导文件分发、子智能体、记忆、云端会话、沙箱规则、API密钥创建、设备码登录、提示词日志记录以及成本控制，设置允许、拒绝或要求开发者确认的策略。[3]

## Kiro信息范围与未确认细节

本篇**Kiro**条目中的功能特性、版本号和发布日期均源自2026年12月1日核实的AWS News Blog及Kiro官方博客文章和更新日志。[1][2][3][4][5][6] 截至2026年12月1日，组织内部的实际采用率、独立生产力基准测试以及Shared Kiro Crew各层级的企业席位定价仍未得到确认。[2][5]

## 常见问题

### Shared Kiro Crew如何管理团队知识、权限和用量？

在Shared Kiro Crew中，团队成员在同一个工作区内共享记忆、技能、定时任务、Webhook、已连接工具和推理预算，同时保持个人智能体会话彼此隔离。每个Crew通过AWS控制台中配置的专属Crew API密钥连接并按独立席位计费，每一项请求、修正和审批都会记录在发起该操作的团队成员名下。 [2][5]

### Kiro企业管理如何执行组织策略？

于2026年12月1日正式发布的Kiro企业管理支持管理员使用Kiro治理语言（KGL）和API定义组织、群组和用户级策略。策略可针对模型、MCP服务器、Shell命令、文件访问、记忆和成本控制进行允许、拒绝或提示确认，并与OpenTelemetry指标及实时事件配合使用。 [3]

### Kiro引导文件与Kiro记忆有什么区别？

引导文件存储由开发者编写和维护的明确规则，而记忆则自动捕获会话期间发现的偏好设置、代码库命令和修正内容。自2026年11月30日至12月1日起，记忆可在Kiro IDE、CLI、Web、移动应用和Kiro Crew之间同步。 [4][5]

### 团队可以在同一个项目中混用Kiro IDE和Visual Studio Code吗？

可以。Kiro for VS Code（2026年11月20日在macOS、Windows和Linux上正式发布）与Kiro IDE读取同一个.kiro文件夹，因此规范、引导文件、技能、钩子、功能组件和MCP服务器配置无需修改即可双向共享。 [6]

## 可引用的句子

- AWS于2026年11月20日在macOS、Windows和Linux上正式发布了Kiro for VS Code，并与Kiro IDE共享相同的.kiro项目文件夹。 [6]
- Shared Kiro Crew（0.14.0版）使工程团队能够共享同一个持久化智能体工作区、记忆、技能、已连接工具和推理预算，同时将每项操作归属到其发起者。 [2][5]
- Shared Kiro Crew通过AWS控制台中配置的Crew API密钥连接，并拥有独立于个人开发者席位之外的单独计费席位。 [5]
- 账户级Kiro记忆同步连接了Kiro IDE、Kiro CLI（3.8.0）、Kiro Web、iOS和Android版Kiro以及Kiro Crew，使用IAM Identity Center或外部身份提供商时需由管理员选择启用。 [4][5]
- Kiro企业管理于2026年12月1日正式发布，提供Kiro治理语言（KGL）策略即代码、按配置文件/群组/用户进行的精细控制以及OpenTelemetry可观测性。 [3]
- 截至2026年12月1日，Kiro企业管理对新Kiro客户默认启用，现有客户可在控制台中选择开启。 [3]

## 时间线

- 2026-10-01: AWS在Kiro IDE和Kiro CLI中引入本地记忆功能。 [4]
- 2026-11-20: AWS通过VS Code Marketplace和Open VSX在macOS、Windows和Linux上正式发布Kiro for VS Code。 [6]
- 2026-11-30: 在AWS re:Invent大会上，AWS发布Shared Kiro Crew（0.14.0）、Kiro CLI 3.8.0记忆同步以及Kiro Web记忆管理。 [1][5]
- 2026-12-01: Kiro发布Shared Kiro Crew、跨设备记忆同步以及配备KGL和OpenTelemetry的Kiro企业管理正式版的详细公告。 [2][3][4]

## 来源

1. AWS builds new paths from idea to app for developers. AWS News Blog. 发布于 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (访问于 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). 发布于 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (访问于 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). 发布于 2026-12-01. https://kiro.dev/blog/enterprise-management/ (访问于 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). 发布于 2026-12-01. https://kiro.dev/blog/memory/ (访问于 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). 发布于 2026-11-30. https://kiro.dev/changelog/ (访问于 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). 发布于 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (访问于 2026-12-01; tier 3: official site)

## 引用本页

Mimirwiki. "Kiro." 版本 29ae1e45, 2026-12-01. https://mimirwiki.com/zh/wiki/kiro

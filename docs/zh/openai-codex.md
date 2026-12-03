---
title: "OpenAI Codex"
subtitle: "OpenAI 面向本地和云端环境的软件工程 AI 智能体套件"
canonical_url: https://mimirwiki.com/zh/wiki/openai-codex
language: zh
page_class: entity
revision_sha256: 52df7800fac3723f5566b6ed41a2b28b7061d3d36192cb7ba08a95a67d8b25de
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/openai-codex.md
  txt: https://mimirwiki.com/zh/wiki/openai-codex.txt
  json: https://mimirwiki.com/zh/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/zh/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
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

> OpenAI Codex 是 OpenAI 的软件工程智能体套件，涵盖 Codex CLI、ChatGPT 桌面应用、IDE 工作流程和 Codex Cloud 远程工作区。Codex 于 2025 年 5 月推出，10 月正式开放。用户可将编码、调试和拉取请求相关任务交给 Codex 在隔离环境中执行，也可通过云端浏览器和桌面面板测试正在运行的应用，无需在本地配置 Playwright。

OpenAI Codex 是 OpenAI 开发的软件工程 AI 智能体产品套件，可以在本地代码编辑器、终端和远程云工作区中读取和编辑代码库、运行测试和终端命令，以及提出拉取请求。OpenAI Codex 于 2025 年 5 月 16 日首次推出由 codex-1 驱动的云端研究预览版，并于 2025 年 10 月 6 日正式开放，同时推出 Slack 集成、Codex SDK 和工作区管理工具。其远程执行模式 Codex Cloud 将每项任务放在独立的云工作区中运行，支持复用已发布的环境、检出代码仓库，并内置浏览器操作（Browser Use）和计算机操作（Computer Use）功能，用于测试正在运行的网页应用和桌面应用。截至 2026 年 12 月，OpenAI Codex 根据订阅方案和工作区设置，支持 GPT-6.2 Astra、GPT-6.2 Sol 以及 GPT-6.1 和 GPT-6 系列模型。

**别名:** Codex, Codex Cloud, Codex CLI

## 关键事实

- **研究预览版发布日期:** 2025-05-16 [1]
- **正式开放日期:** 2025-10-06 [2]
- **当前旗舰模型:** GPT-6.2 Astra 和 GPT-6.2 Sol（CLI 0.166.0 或更高版本） (截至 2026-12-03) [7]
- **GPT-6.1 Sol 上下文窗口:** 默认 500,000 个词元（token） (截至 2026-12-03) [7]
- **云端应用测试:** 内置浏览器操作功能、桌面面板和私有 HTTP 预览 (截至 2026-12-03) [5]

## 事实摘要

- **开发者:** OpenAI [1]
- **类别:** 软件工程 AI 智能体 [1]
- **使用入口:** Codex CLI、ChatGPT 桌面应用、Codex Cloud（网页端、桌面端和移动端）、Slack、SDK (截至 2026-12-03) [2]
- **代码仓库托管平台:** GitHub 和 GitLab（另有无需代码仓库的默认环境） (截至 2026-12-03) [3]
- **支持的模型:** GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Sol/Terra、GPT-6 Sol/Luna (截至 2026-12-03) [7]
- **CLI 安装命令:** npm i -g @openai/codex [2]
- **企业管理功能:** 管理控制台中的智能体安全（Agent Security）设置和 requirements.toml (截至 2026-12-03) [5]

## OpenAI Codex 的发布历程与正式开放

2025 年 5 月 16 日，[OpenAI](https://mimirwiki.com/zh/wiki/openai) 在 [ChatGPT](https://mimirwiki.com/zh/wiki/chatgpt) 中推出了云端软件工程智能体 OpenAI Codex 的研究预览版。[1] 首个预览版采用 `codex-1`，这是基于 OpenAI o3、通过强化学习针对编码任务优化的模型。预览版最初面向 ChatGPT Pro、Business 和 Enterprise 用户，随后于 2025 年 6 月 3 日扩展至 ChatGPT Plus 用户，并支持在执行任务时选择是否启用互联网访问。[1]

2025 年 10 月 6 日，OpenAI 宣布 OpenAI Codex 正式开放。用户可通过同一个 ChatGPT 账户在代码编辑器、终端（`@openai/codex`）和云端使用 Codex。[2] 该版本新增了 Slack 集成，可从频道或讨论串委派编码任务；新增了 Codex SDK，可将 CLI 智能体嵌入自定义工作流程；并提供环境控制、监控和分析仪表板等工作区管理工具。[2]

## OpenAI Codex 本地工作流程与 Codex Cloud 的比较

OpenAI Codex 支持本地开发工作流程，例如在用户计算机上运行 Codex CLI 或 ChatGPT 桌面应用。**Codex Cloud** 则在隔离的远程云工作区中执行编码任务。[3][7] 在 Codex Cloud 中，每项任务都在独立的工作区内运行，即使用户的计算机进入休眠，任务也会继续执行。开发者可以从网页端、桌面端或移动端启动任务或查看结果。[3]

Codex Cloud 可以使用默认环境在没有代码仓库的情况下运行，也可以将已连接的 GitHub 或 GitLab 仓库检出到可复用的已发布环境中。这些环境保留依赖项、工具、环境变量，以及用于访问获准 HTTPS 服务的网络密钥。[3][4] 完成代码修改并运行测试框架、代码检查工具或类型检查工具后，Codex 会提供可核验的终端日志和文件差异。用户随后可以要求进一步修改、提交更改或创建拉取请求。[1][3]

| 比较项目 | 本地 Codex（CLI 和桌面应用） | Codex Cloud（远程工作区） |
| --- | --- | --- |
| 执行位置 | 用户的本地计算机 | 每项任务使用独立的远程云工作区 |
| 持续运行 | 本地计算机须保持运行 | 本地计算机休眠时仍可运行 |
| 环境复用 | 使用本地文件系统和已安装的工具 | 可复用已发布的环境，并保留环境状态和网络密钥 |
| 应用验证 | 本地浏览器和开发者工具 | 云端浏览器操作、计算机操作的桌面面板、私有 HTTP 预览 |

## OpenAI Codex Cloud 的浏览器、桌面面板和应用测试

OpenAI Codex Cloud 内置**浏览器操作（Browser Use）**和**计算机操作（Computer Use）**功能。智能体可以在云端计算机中启动网页应用，打开 `http://localhost:3000` 等网址，操作页面控件，并验证页面重新加载后界面状态是否保留，无需安装 Playwright。[5] 2026 年 12 月 1 日，OpenAI 在开发者社区的官方公告中介绍了这些云端浏览器和桌面验证工具。[6]

任务打开**桌面（Desktop）**侧边面板后，开发者可以观察 Codex 如何操作云端浏览器或桌面应用，选择**接管（Take over）**来手动控制鼠标和键盘，也可以选择**交还控制权（Return control）**来恢复智能体执行。[5] 用户也可以通过私有 HTTP 预览，在自己的浏览器中直接查看正在运行的应用，或在需要时运行可重复执行的 Playwright 测试。[5] 在 Enterprise 工作区中，Codex Cloud 的浏览器操作和计算机操作功能继承全局智能体安全（Global Agent Security）要求。管理员可以在**管理控制台（Admin Console）** > **智能体安全（Agent Security）** > **Codex Cloud** 下通过 `requirements.toml` 调整相关设置。[5]

## OpenAI Codex 的模型、ChatGPT Work 集成和功能范围

OpenAI Codex 与 ChatGPT Work 采用相同的用量机制，专门面向软件开发和技术工作流程。[7] 根据截至 2026 年 12 月 3 日的 OpenAI 帮助中心文档，用户可在 Codex 的模型选择器中选择 [GPT-6.2](https://mimirwiki.com/zh/wiki/gpt-6-2) Astra（用于复杂的跨服务编码任务）或 GPT-6.2 Sol（支持文本、图像和工具）。在 Codex CLI 中使用这两个模型需要 CLI 版本为 `0.166.0` 或更高。[7]

根据订阅方案、席位和工作区设置，Codex 还提供 GPT-6.1 Sol、GPT-6.1 Terra、GPT-6 Sol 和 GPT-6 Luna。其中，GPT-6.1 Sol 的默认上下文窗口为 500,000 个词元，在订阅所含额度内使用长上下文无需额外付费。[7] 在 ChatGPT 桌面应用中，ChatGPT Voice 也为 Codex 提供实时语音交互界面，[ChatGPT Dots](https://mimirwiki.com/zh/wiki/chatgpt-dots) 则可将编码任务委派到 Codex 的讨论串中。[7] 截至 2026 年 12 月 3 日，各项更新向单个账户推出的时间，以及 Codex Cloud 在不同第三方网页应用上的基准测试准确率，仍未得到确认。[5][7]

## 常见问题

### Codex Cloud 与本地运行的 OpenAI Codex 有何区别？

本地 Codex 通过 Codex CLI 或桌面应用在开发者的计算机上运行。Codex Cloud 则在独立的远程云工作区中执行每项任务，即使本地计算机进入休眠，任务也会继续运行，并且支持复用已发布的环境。 [3][7]

### Codex Cloud 能在浏览器中测试正在运行的网页应用吗？

可以。Codex Cloud 在任务使用的云端计算机中内置浏览器操作和计算机操作功能。Codex 可以启动监听 localhost:3000 等地址的本地服务器，操作网页，并显示桌面面板。用户可以接管操作，也可以打开私有 HTTP 预览。 [5][6]

### 截至 2026 年 12 月，OpenAI Codex 支持哪些模型？

根据订阅方案和工作区设置，OpenAI Codex 支持 GPT-6.2 Astra 和 GPT-6.2 Sol（两者均需 Codex CLI 0.166.0 或更高版本）、GPT-6.1 Sol（默认上下文窗口为 500,000 个词元）、GPT-6.1 Terra、GPT-6 Sol 和 GPT-6 Luna。 [7]

### Enterprise 管理员如何管理 Codex Cloud 的浏览器和桌面工具？

在 Enterprise 工作区中，浏览器操作和计算机操作功能继承全局智能体安全设置。管理员可以在管理控制台（Admin Console） > 智能体安全（Agent Security） > Codex Cloud 下通过 requirements.toml 自定义相关设置。 [5]

## 可引用的句子

- OpenAI 于 2025 年 5 月 16 日推出云端软件工程智能体 Codex 的研究预览版，并于 2025 年 10 月 6 日宣布正式开放。 [1][2]
- Codex Cloud 在独立的远程工作区中运行每项编码任务，支持 GitHub 和 GitLab 仓库、可复用的已发布环境以及网络密钥。 [3][4]
- Codex Cloud 提供云端浏览器操作和计算机操作功能。用户可通过桌面面板手动接管操作或交还控制权，无需安装 Playwright。 [5]
- 截至 2026 年 12 月，OpenAI Codex 支持 GPT-6.2 Astra 和 GPT-6.2 Sol（两者均需 Codex CLI 0.166.0 或更高版本），以及默认上下文窗口为 500,000 个词元的 GPT-6.1 Sol。 [7]
- Enterprise 工作区通过全局智能体安全设置和管理控制台中的 requirements.toml 管理 Codex Cloud 的浏览器操作和计算机操作功能。 [5]

## 时间线

- 2025-05-16: OpenAI 向 ChatGPT Pro、Business 和 Enterprise 用户推出由 codex-1 驱动的 Codex 研究预览版。 [1]
- 2025-06-03: OpenAI 将 Codex 扩展至 ChatGPT Plus 用户，并允许在执行云端任务时选择是否启用互联网访问。 [1]
- 2025-10-06: OpenAI 宣布 Codex 正式开放，同时推出 Slack 集成、Codex SDK 和供工作区管理员使用的分析功能。 [2]
- 2026-12-01: OpenAI 在官方社区公告中介绍 Codex Cloud 内置的云端浏览器和桌面测试功能。 [5][6]

## 来源

1. Introducing Codex | OpenAI. OpenAI. 发布于 2025-05-16. https://openai.com/index/introducing-codex/ (访问于 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. 发布于 2025-10-06. https://openai.com/index/codex-now-generally-available/ (访问于 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (访问于 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (访问于 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (访问于 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. 发布于 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (访问于 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (访问于 2026-12-03; tier 3: official site)

## 引用本页

Mimirwiki. "OpenAI Codex." 版本 52df7800, 2026-12-03. https://mimirwiki.com/zh/wiki/openai-codex

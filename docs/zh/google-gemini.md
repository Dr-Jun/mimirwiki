---
title: "Google Gemini"
subtitle: "谷歌和谷歌 DeepMind 的原生多模态人工智能模型系列、开发者 API 平台及消费级应用生态"
canonical_url: https://mimirwiki.com/zh/wiki/google-gemini
language: zh
page_class: entity
revision_sha256: 46415628379d92f63f04fb19af68ca3637f36a9fa1a0e44c29dc0a370845f4a3
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/zh/wiki/google-gemini.md
  txt: https://mimirwiki.com/zh/wiki/google-gemini.txt
  json: https://mimirwiki.com/zh/wiki/google-gemini.json
  jsonld: https://mimirwiki.com/zh/wiki/google-gemini.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gemini
  ko: https://mimirwiki.com/ko/wiki/google-gemini
  ja: https://mimirwiki.com/ja/wiki/google-gemini
  es: https://mimirwiki.com/es/wiki/google-gemini
  de: https://mimirwiki.com/de/wiki/google-gemini
  fr: https://mimirwiki.com/fr/wiki/google-gemini
  pt: https://mimirwiki.com/pt/wiki/google-gemini
  ru: https://mimirwiki.com/ru/wiki/google-gemini
  it: https://mimirwiki.com/it/wiki/google-gemini
  hi: https://mimirwiki.com/hi/wiki/google-gemini
  ar: https://mimirwiki.com/ar/wiki/google-gemini
---

# Google Gemini

> Google Gemini 是谷歌 DeepMind 开发的原生多模态 AI 模型系列及产品生态，涵盖消费级 Google One AI 订阅、面向企业的 Google Workspace，以及 Google AI Studio 和 Gemini 开发者 API。截至 2026 年 11 月，Gemini 4 系列（Carbon、Neon、Argon、Hydrogen）支持 100 万词元的上下文窗口。谷歌扩大了企业部署，其中包括 2026 年 11 月 24 日宣布的与金州体育集团的合作。

Google Gemini 是由谷歌 DeepMind 和 Alphabet 公司开发的旗舰原生多模态人工智能基础模型及助手应用系列。该系列于 2023 年 12 月首次推出 Gemini 1.0，随后扩展至 Gemini 1.5、2.5、3，以及以化学元素命名的 Gemini 4（`gemini-4-carbon`、`gemini-4-neon`、`gemini-4-argon` 和 `gemini-4-hydrogen`）。Gemini 为谷歌全部 15 款用户超过 5 亿的产品提供支持，其中 7 款的用户超过 20 亿，同时也为 Google AI Studio、Gemini 开发者 API 和 Google Cloud 的 Gemini 企业智能体平台提供支持。

**别名:** Google Gemini, 谷歌 DeepMind, Gemini 4 Carbon, Gemini 4 Neon, 多模态人工智能, Google AI Studio

## 关键事实

- **开发方与母公司:** 谷歌 DeepMind / Alphabet 公司（CIK 0001652044；纳斯达克：GOOGL、GOOG） [1]
- **产品集成规模:** 集成到谷歌全部 15 款用户超过 5 亿的产品中，其中 7 款用户超过 20 亿 [1]
- **Gemini 4 旗舰阵容:** Gemini 4 Carbon、Gemini 4 Neon、Gemini 4 Argon 和 Gemini 4 Hydrogen（100 万词元上下文，最大输出 6.4 万或 100 万词元） [3]
- **Gemini 3/4 专用模型:** Gemini 3.8 Flash/Live/TTS、Nano Banana 2.1（图像）、Gemini Omni Flash（15 秒视频）、Genie 4（24 帧/秒的交互式世界） [3]
- **消费级订阅档位:** Google AI Plus（400 GB，Hydrogen）、Google AI Pro（5 TB，Neon）、Google AI Ultra（20 TB 起，Carbon） [2]

## 事实摘要

- **开发方:** 谷歌 DeepMind（Alphabet 公司） [1]
- **首次发布:** 2023 年 12 月（Gemini 1.0 技术报告于 2023 年 12 月 19 日提交） [7]
- **当前世代:** Gemini 4（Carbon、Neon、Argon、Hydrogen）及 Gemini 3.8、Omni、Genie 4 专用模型 [3]
- **支持的模态:** 输入支持文本、图像、音频、视频和 PDF；输出支持文本、音频、图像、视频和交互式世界 [3]
- **上下文窗口与最大输出:** 上下文窗口为 100 万词元；最大输出为 6.4 万或 100 万词元（Gemini 4 系列） [3]
- **Carbon 与 Argon 的 API 定价:** 截至 2026 年 11 月 30 日，每百万输入词元 2.00 美元、每百万输出词元 10.00 美元、每百万缓存词元 0.10 美元；自 2026 年 12 月 1 日起分别为 4、20 和 0.20 美元 [4]
- **API 使用档位:** 免费档、第 1 档（上限 250 美元）、第 2 档（上限 2,000 美元）、第 3 档（上限从 20,000 美元至 100,000 美元以上） [5]
- **滚动时间窗口内的支出上限:** 第 1 档每 10 分钟 10 美元；第 2 档和第 3 档每 10 分钟 200 美元 [5]
- **面向消费者的 Google One 订阅:** Google AI Plus（400 GB）、Google AI Pro（5 TB）、Google AI Ultra（20 TB 起，覆盖 150 多个国家） [2]
- **开发者平台:** Google AI Studio、Gemini 开发者 API、Gemini 企业智能体平台、Google Antigravity [2]

## 从 Gemini 1.0 到 Gemini 4 的演进及其在 Alphabet 生态中的应用规模

谷歌 DeepMind 于 2023 年 12 月推出 Gemini 架构（`arXiv:2312.11805`，于 2023 年 12 月 19 日提交）。该系列模型从训练之初就对图像、音频、视频和文本等模态进行联合训练。[7] 2024 年 3 月，谷歌 DeepMind 发布 Gemini 1.5（`arXiv:2403.05530`，于 2024 年 3 月 8 日提交），实现了对长达数百万词元的多模态上下文的理解。[8] 随后于 2025 年 7 月推出的 Gemini 2.5（`arXiv:2507.06261`，于 2025 年 7 月 7 日提交）引入了思考词元、高级推理和新一代智能体能力。之后推出的 Gemini 3 在 Alphabet 公司于 2026 年 2 月 5 日提交的 2025 财年 10-K 年报中得到重点介绍。[1][9]

根据 Alphabet 公司向美国证券交易委员会提交的 10-K 年报，Gemini 模型已集成到谷歌全部 15 款服务超过 5 亿用户的产品中，其中 7 款服务超过 20 亿用户。Gemini Enterprise 和 Gemini for Google Workspace 等企业产品也集成了这些模型。[1] 到 2026 年 11 月，谷歌 DeepMind 随着 Gemini 4 系列的推出加快了前沿模型的发布节奏，并改用化学元素名称（`Carbon`、`Neon`、`Argon` 和 `Hydrogen`）替代传统的规模标签。[3][10]

## Gemini 4 与 Gemini 3 专用模型目录

Gemini 开发者 API 和 Google AI Studio 的现行模型目录包括旗舰 Gemini 4 系列、Gemini 3.x 专用模型和交互媒体端点。Gemini 4 的各个型号均支持 100 万词元的上下文窗口，最大输出为 6.4 万或 100 万词元，原生支持文本、图像、音频、视频和 PDF。[3]

| 模型名称 | API 端点代码 | 定位与主要用途 |
| --- | --- | --- |
| Gemini 4 Carbon | `gemini-4-carbon` | 推理能力最强的前沿模型；采用更长的验证循环和思考词元，适用于复杂的软件工程、网络安全防御、高难度数学和科学问题，以及长达 100 万词元的解码生成 |
| Gemini 4 Neon | `gemini-4-neon` | 具备前沿模型能力，针对端到端任务的快速完成进行了优化，适用于软件工程、多模态知识工作和科研工作流 |
| Gemini 4 Argon | `gemini-4-argon` | 高效的前沿推理模型，具备 Gemini 4 的能力，响应速度比 Carbon 更快，每轮交互消耗的词元更少 |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | 高速、成本较低的 Gemini 4 模型，适用于日常编程、高吞吐量任务和智能体工作流 |
| Gemini 3.8 Flash | `gemini-3.8-flash` | 上一代稳定版 Flash 模型，适用于软件工程和自主运行的企业工作流 |
| Gemini 3.8 Live 与 Extended Thinking | `gemini-3.8-live` / `gemini-3.8-live-extended-thinking` | 低延迟的 Live API 语音智能体模型，分为标准版和后台推理能力更强的版本 |
| Gemini 3.8 Flash TTS 与 Flash-Lite TTS | `gemini-3.8-flash-tts` / `gemini-3.8-flash-lite-tts` | 分别面向录音棚级制作和大批量处理的文本转语音模型，支持富有表现力的演绎、声音设计和声音复刻 |
| Nano Banana 2.1 / 2 / Pro | `gemini-nano-banana-2.1` / `gemini-3.1-flash-image` / `gemini-3-pro-image` | 原生图像生成和编辑模型，针对文字排版、多轮交互中的一致性以及大批量视觉内容创作进行了优化 |
| Gemini Omni Flash | `gemini-omni-flash`（`gemini-omni-1.2-flash`） | 视频生成和编辑模型，可生成最长 15 秒的原生带音频视频，支持关键帧插值、视频延长和角色一致性 |
| Genie 4 | `genie-4` | 实时交互式世界模型，通过 WebRTC 和 WebSocket 串流可操控的 24 帧/秒环境，并同步传输 48 kHz 立体声音频 |
| Gemini Decision 1 | `gemini-decision-1` | 通过 Decisions API 提供的高吞吐量决策模型，第 3 档最高支持每分钟 15,000 次请求和 1,000 万词元 |

目录还保留了以下稳定端点：`gemini-3.6-flash`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3.5-transcribe`（低延迟语音转文本，支持逐话语识别语言并区分说话人）和 `gemini-3.5-live-translate-preview`（支持 70 多种语言的实时语音到语音翻译）。[3]

## Gemini 开发者 API 的定价、使用档位及速率限制

谷歌为 Gemini 开发者 API 提供免费档和付费档。免费档适用于部分模型，提交的内容可能被用于改进谷歌产品。付费档的客户数据不用于训练模型。[4] 免费档不提供 `gemini-4-carbon` 或 `gemini-4-argon`。这两款模型处理的所有词元均计费，包括内部思考词元，以及使用谷歌搜索作为回答依据（Grounding with Google Search）时涉及的工具系统指令或函数声明。该搜索功能在付费档每月提供 5,000 次免费搜索请求，默认项目配额为每天 1,500 次请求。[4][5]

谷歌为 `gemini-4-carbon` 和 `gemini-4-argon` 提供截至 2026 年 11 月 30 日的首发优惠价格，并于 2026 年 12 月 1 日起改按标准标价收费。[4]

- **输入价格（付费档）**：截至 2026 年 11 月 30 日，每百万词元 2.00 美元；自 2026 年 12 月 1 日起，每百万词元 4.00 美元。[4]
- **输出价格（含思考词元）**：截至 2026 年 11 月 30 日，每百万词元 10.00 美元；自 2026 年 12 月 1 日起，每百万词元 20.00 美元。[4]
- **上下文缓存价格（仅限隐式缓存）**：截至 2026 年 11 月 30 日，每百万词元 0.10 美元；自 2026 年 12 月 1 日起，每百万词元 0.20 美元。Carbon 和 Argon 均不支持显式缓存。[4]

Gemini API 按 Google Cloud 项目实施速率限制，同一项目的 API 密钥共享配额。每日请求配额（RPD）在太平洋时间午夜重置。[5] 除每分钟请求数（RPM）、每分钟词元数（TPM）和 RPD 配额外，谷歌还根据项目在 Google Cloud 的累计账单记录，设置滚动 10 分钟支出上限。达到上限时会返回 `429 RESOURCE_EXHAUSTED`。[5]

| 使用档位 | 适用条件 | 月度计费上限 | 滚动 10 分钟支出上限 | Gemini Omni Flash（RPM / RPD） | Genie 4（并发会话数 / RPD） | Gemini Decision 1（RPM / TPM / RPD） |
| --- | --- | --- | --- | --- | --- | --- |
| 免费档 | 有效项目或免费试用 | 不适用 | 不适用 | 不支持 | 不支持 | 200 / 50,000 / 10,000 |
| 第 1 档 | 已关联有效的结算账号 | 250 美元 | 每 10 分钟 10 美元 | 8 / 40 | 2 / 50 | 1,500 / 100 万 / 50,000 |
| 第 2 档 | 累计支出至少 100 美元，且距首次付款已满 3 天 | 2,000 美元 | 每 10 分钟 200 美元 | 16 / 200 | 5 / 250 | 5,000 / 400 万 / 不限 |
| 第 3 档 | 累计支出至少 1,000 美元，且距首次付款已满 30 天 | 20,000 至 100,000 美元以上 | 每 10 分钟 200 美元 | 40 / 2,000 | 10 / 1,000 | 15,000 / 1,000 万 / 不限 |

在 `genie-4` 的 Interactions API 中，会话内的实时控制消息（`user_action` 和会话进行期间的 `input` 事件）不单独占用 RPM 或 RPD 配额。Genie 4 不支持 Batch API、Flex 推理或 Priority 推理。[5] 在 Google AI Studio 尚未提供服务的地区，开发者可以通过 Google Cloud 的 Gemini 企业智能体平台访问 Gemini 模型。[6]

## Google One AI 订阅与 Workspace 集成

谷歌通过三个订阅档位向消费者、创作者和独立开发者提供 Gemini 功能和 Google One 云存储。所有档位均支持家庭共享，最多可与另外五名成员共享。[2]

1. **Google AI Plus（400 GB 存储空间）**：包含 Gemini 4 Hydrogen、Deep Research（深度研究）、Gemini 中的 Tasks（任务）、Chrome 自动浏览、Gemini Notebook、Gmail 校对，以及 Android 和 iOS 上的 Gmail Live（仅限美国）。[2] 2. **Google AI Pro（5 TB 存储空间）**：将 Gemini 使用额度提高至原来的 4 倍，可在 Gemini 应用、Google Antigravity 和 Google AI Studio 中使用 Gemini 4 Neon。还包括每月 200 个 Google Colab 计算单元、通过 Google Developer Program 每月获得 10 美元的 Google Cloud 抵扣额度、Android Studio 中扩展的 AI 智能体辅助功能、Google 文档和表格中的 Gemini 以及 Docs Live（仅限美国）、Google Flow 视频创作、YouTube Premium Lite（个人版）、Google Health Premium 和 Google Home Premium Standard（提供 30 天事件记录，价值每月 10 美元）。[2] 通过资格验证的学生可免费使用 Google AI Pro 一年，或以每月 8.99 美元订阅包含完整版 YouTube Premium 的组合方案。[2] 3. **Google AI Ultra（20 TB 起，覆盖 150 多个国家）**：使用上限为 AI Pro 的 5 倍，可在 Gemini 应用和谷歌搜索的 AI 模式中使用 Gemini 4 Carbon。还包括通过 Project Genie 实时生成交互式世界、每月 2,000 个 Google Colab 计算单元、每月 40 美元的 Google Cloud 抵扣额度、YouTube Premium 家庭方案（覆盖 100 多个国家）、Google Health Premium 和 Google Home Premium Advanced（提供全天候事件记录及事件描述，价值每月 20 美元）。[2]

在 Gemini 应用生态中，Deep Research 可自主实时浏览数百个网站，汇总信息并生成多页研究报告。Gemini 中的 Tasks 可代表用户在后台执行多步骤网页工作流。[2]

## Google Gemini 的企业部署及与金州体育集团的合作

谷歌通过 Google Workspace 的 AI 工具（包括 Gemini、Gemini Notebook、Studio 自动化功能和定制智能体）以及 Google Cloud 的 Gemini 企业智能体平台，为企业和其他组织部署 **Google Gemini**。[1][12]

**2026 年 11 月 24 日**，谷歌宣布扩大与**金州体育集团（Golden State）**的合作。Google Gemini 成为 NBA 金州勇士队、2026 年 WNBA 总冠军金州女武神队（Golden State Valkyries）及**大通中心（Chase Center）**的**官方 AI 助手合作伙伴**和**官方生成式 AI 与企业级大语言模型合作伙伴**。谷歌自 2019 年起就是大通中心的创始合作伙伴。[11] 据谷歌介绍，合作内容包括在比赛日为大通中心场内的大屏幕提供互动功能，为在家观赛的球迷提供数字互动渠道，以及在内部部署面向企业的 Gemini，为商业运营和篮球运营构建定制 AI 智能体。[11] 截至 **2026 年 11 月 30 日**，公告尚未披露各项功能的上线日期、运营成效的实测数据，以及金州体育集团实际使用的 Gemini 模型型号。[11]

## 常见问题

### Gemini 4 Carbon、Neon、Argon 和 Hydrogen 有什么区别？

四款 Gemini 4 模型均支持 100 万词元的上下文窗口、6.4 万或 100 万词元的最大输出，以及文本、图像、音频、视频和 PDF 输入。Gemini 4 Carbon 是谷歌推理能力最强的前沿模型，使用更长的验证循环和思考词元来处理难度最高的软件工程、网络安全和科学问题。Gemini 4 Neon 具备前沿模型能力，针对端到端任务的快速完成进行了优化。Gemini 4 Argon 是注重效率的前沿推理型号，每轮交互的词元消耗和延迟均低于 Carbon。Gemini 4 Hydrogen 速度快、成本低，适用于日常编程和大批量智能体工作流。 [3]

### 通过 Gemini 开发者 API 使用 Gemini 4 Carbon 和 Gemini 4 Argon 如何收费？

免费档不提供 Gemini 4 Carbon 或 Gemini 4 Argon。两款模型在付费档采用相同的定价。截至 2026 年 11 月 30 日，优惠价为每百万输入词元 2.00 美元、每百万输出词元（含思考词元）10.00 美元、每百万隐式缓存词元 0.10 美元。自 2026 年 12 月 1 日起，两款模型的标准价格分别上调至每百万输入词元 4.00 美元、每百万输出词元 20.00 美元、每百万隐式缓存词元 0.20 美元。 [4]

### 哪些 Google One AI 订阅方案可使用 Gemini 4 Carbon 和 Gemini 4 Neon？

Google AI Plus（400 GB 存储空间）包含 Gemini 4 Hydrogen。Google AI Pro（5 TB 存储空间）可在 Gemini 应用、Google Antigravity 和 Google AI Studio 中使用 Gemini 4 Neon，并提供每月 200 个 Colab 计算单元和 10 美元的 Google Cloud 抵扣额度。Google AI Ultra（20 TB 存储空间起）可在 Gemini 应用和谷歌搜索的 AI 模式中使用 Gemini 4 Carbon，使用上限为 AI Pro 的 5 倍，并提供 Project Genie 交互式世界、每月 2,000 个 Colab 计算单元、每月 40 美元的 Google Cloud 抵扣额度及 YouTube Premium 家庭方案。 [2]

### Gemini API 如何划分使用档位并按支出限流？

Gemini API 按 Google Cloud 项目设置每分钟请求数（RPM）、每分钟词元数（TPM）和每日请求数（RPD）限制。每日配额于太平洋时间午夜重置。每个项目还受滚动 10 分钟支出上限约束。关联结算账号即可进入第 1 档（月度上限 250 美元，每 10 分钟支出上限 10 美元）。Google Cloud 累计支出达到 100 美元且距首次付款满 3 天，可进入第 2 档（月度上限 2,000 美元，每 10 分钟支出上限 200 美元）。累计支出达到 1,000 美元且距首次付款满 30 天，可进入第 3 档（月度上限从 20,000 美元至 100,000 美元以上，每 10 分钟支出上限 200 美元）。 [5]

### 在 2026 年 11 月宣布的金州体育集团合作中，Google Gemini 将如何使用？

根据 2026 年 11 月 24 日宣布的与金州勇士队、金州女武神队及大通中心的合作，Google Gemini 为场馆大屏幕互动和球迷线上互动体验提供支持。金州体育集团还将部署面向企业的 Gemini，为商业运营和篮球运营构建定制 AI 智能体。公告未说明使用的是哪一款 Gemini 模型。 [11]

## 可引用的句子

- 根据 Alphabet 公司于 2026 年 2 月提交的 2025 财年 10-K 年报，Gemini 模型已集成到谷歌全部 15 款用户超过 5 亿的产品中，其中 7 款用户超过 20 亿。 [1]
- Gemini 4 系列包含四个主要端点（gemini-4-carbon、gemini-4-neon、gemini-4-argon 和 gemini-4-hydrogen）。各端点均支持 100 万词元的上下文窗口、6.4 万或 100 万词元的最大输出，以及文本、图像、音频、视频和 PDF 输入。 [3]
- Gemini 开发者 API 的免费档不提供 Gemini 4 Carbon 或 Gemini 4 Argon。截至 2026 年 11 月 30 日，两款模型的价格均为每百万输入词元 2.00 美元、每百万输出词元（含思考词元）10.00 美元，以及每百万隐式缓存词元 0.10 美元。2026 年 12 月 1 日起，三项价格分别翻倍至 4.00 美元、20.00 美元和 0.20 美元。 [4]
- 谷歌的专用 API 模型包括 Genie 4（通过 WebRTC 或 WebSocket 串流可操控的 24 帧/秒交互式世界及 48 kHz 立体声音频）、Gemini Omni Flash（生成和编辑最长 15 秒的原生带音频视频）、Nano Banana 2.1（图像生成）和 Gemini Decision 1。 [3][5]
- Gemini 开发者 API 采用滚动 10 分钟支出上限。第 1 档为 10 美元（月度上限 250 美元）；第 2 档和第 3 档均为 200 美元。第 2 档月度上限为 2,000 美元，要求累计支出至少 100 美元；第 3 档月度上限从 20,000 美元至 100,000 美元以上，要求累计支出至少 1,000 美元且距首次付款已满 30 天。 [5]
- 面向消费者的 Google One AI 订阅对应不同的 Gemini 4 模型档位。Google AI Plus（400 GB）包含 Gemini 4 Hydrogen；Google AI Pro（5 TB、200 个 Colab 计算单元、每月 10 美元的 Google Cloud 抵扣额度）包含 Gemini 4 Neon；Google AI Ultra（20 TB 起、2,000 个 Colab 计算单元、每月 40 美元的 Google Cloud 抵扣额度）提供 Gemini 4 Carbon 和 Project Genie。 [2]
- 2026 年 11 月 24 日，谷歌扩大了与金州体育集团的合作，Google Gemini 成为金州勇士队、金州女武神队和大通中心的官方 AI 助手合作伙伴及官方生成式 AI 与企业级大语言模型合作伙伴。 [11]

## 时间线

- 2023-12-19: 谷歌 DeepMind 提交 Gemini 1.0 技术报告（arXiv:2312.11805），介绍其原生多模态模型系列。 [7]
- 2024-03-08: 谷歌 DeepMind 提交 Gemini 1.5 技术报告（arXiv:2403.05530），展示模型理解长达数百万词元的多模态上下文的能力。 [8]
- 2025-07-07: 谷歌 DeepMind 提交 Gemini 2.5 技术报告（arXiv:2507.06261），推进了思考词元的应用和智能体推理能力的发展。 [9]
- 2026-02-05: Alphabet 公司在 2025 财年 10-K 年报中披露，Gemini 为谷歌全部 15 款用户超过 5 亿的产品提供支持，其中 7 款用户超过 20 亿。 [1]
- 2026-11-18: 谷歌 DeepMind 在 Google AI Studio 和 Google Antigravity 中发布 Gemini 4 Neon，与 Gemini 4 Carbon、Argon 和 Hydrogen 共同组成 Gemini 4 产品阵容。 [10]
- 2026-11-24: 谷歌扩大与金州体育集团的合作，宣布 Gemini 成为金州勇士队、金州女武神队和大通中心的官方 AI 助手及企业级大语言模型合作伙伴。 [11]

## 来源

1. Alphabet Inc. Form 10-K for the Fiscal Year Ended December 31, 2025 (CIK 0001652044). U.S. Securities and Exchange Commission (EDGAR). 发布于 2026-02-05. https://www.sec.gov/Archives/edgar/data/1652044/000165204426000018/goog-20251231.htm (访问于 2026-11-30; tier 1: government or public registry)
2. Google AI plans with Cloud Storage - Google One. Google. https://one.google.com/about/google-ai-plans/ (访问于 2026-11-30; tier 3: official site)
3. Models - Gemini API | Google AI Studio. Google. https://aistudio.google.com/docs/models?auto_signin=false (访问于 2026-11-30; tier 3: official site)
4. Gemini Developer API pricing - Gemini API | Google AI Studio. Google. https://aistudio.google.com/docs/pricing?auto_signin=false (访问于 2026-11-30; tier 3: official site)
5. Rate limits - Gemini API | Google AI Studio. Google. https://aistudio.google.com/docs/rate-limits?auto_signin=false (访问于 2026-11-30; tier 3: official site)
6. Available regions for Google AI Studio and Gemini API. Google. https://aistudio.google.com/docs/available-regions?auto_signin=false (访问于 2026-11-30; tier 3: official site)
7. Gemini: A Family of Highly Capable Multimodal Models (arXiv:2312.11805). arXiv / Gemini Team Google. 发布于 2023-12-19. https://arxiv.org/abs/2312.11805 (访问于 2026-11-30; tier 2: academic or news)
8. Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context (arXiv:2403.05530). arXiv / Gemini Team Google. 发布于 2024-03-08. https://arxiv.org/abs/2403.05530 (访问于 2026-11-30; tier 2: academic or news)
9. Gemini 2.5: Pushing the Frontier with Advanced Reasoning, Multimodality, Long Context, and Next Generation Agentic Capabilities (arXiv:2507.06261). arXiv / Google DeepMind. 发布于 2025-07-07. https://arxiv.org/abs/2507.06261 (访问于 2026-11-30; tier 2: academic or news)
10. Introducing Gemini 4 Neon. Google. 发布于 2026-11-18. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/ (访问于 2026-11-30; tier 3: official site)
11. Google Gemini partnership with Golden State. Google. 发布于 2026-11-24. https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/ (访问于 2026-11-30; tier 3: official site)
12. AI Tools for Business | Google Workspace. Google. https://workspace.google.com/solutions/ai/ (访问于 2026-11-30; tier 3: official site)

## 引用本页

Mimirwiki. "Google Gemini." 版本 46415628, 2026-11-30. https://mimirwiki.com/zh/wiki/google-gemini

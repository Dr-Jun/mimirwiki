---
title: "Upstage Solar Mini 4.5"
subtitle: "Upstage 开发的紧凑型语言模型，总参数量为 350 亿，激活参数量为 30 亿，计划于 2026 年 12 月 3 日正式发布，此前已开放 API 预览"
canonical_url: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
language: zh
page_class: entity
revision_sha256: 19bfaa0437cbe159668bc7effeece2a3b008fc16d46c3f3174964ee7540527ee
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

# Upstage Solar Mini 4.5

> Upstage Solar Mini 4.5 于 2026 年 11 月 23 日开放提前体验预览，计划于 2026 年 12 月 3 日正式发布。模型支持英语、韩语和日语，上下文长度为 512K 个词元，最多可输出 128K 个词元。它支持聊天、可配置推理、基于 JSON Schema 的结构化输出、工具调用和无状态 Responses API。预览价格为标价的一折，每百万输入和输出词元分别收费 0.01 和 0.04 美元。

Upstage Solar Mini 4.5 是韩国人工智能公司 Upstage 开发的紧凑型大语言模型，于 2026 年 11 月 23 日以 `solar-mini-4-5-preview` 为模型标识符首次开放 API 预览。模型共有 350 亿个参数，其中 30 亿个为激活参数，上下文窗口为 512K 个词元。

**别名:** Solar Mini 4.5, solar-mini-4-5-preview, Solar Mini 4.5 预览版

## 关键事实

- **参数与上下文:** 总参数量 350 亿，激活参数量 30 亿；上下文窗口为 512K 个词元，最多可输出 128K 个词元 (截至 2026-11-30) [1]
- **预览与正式发布时间:** 预览版于 2026 年 11 月 23 日发布；计划于 2026 年 12 月 3 日正式发布，届时请求将自动转发至 `solar-mini-4-5` (截至 2026-11-30) [1]
- **API 价格（预览价与标价）:** 预览价为标价的一折。每百万词元的输入、输出和缓存价格分别为 0.01、0.04 和 0.001 美元，对应标价分别为 0.10、0.40 和 0.01 美元 (截至 2026-11-30) [1]
- **支持的语言:** 英语、韩语和日语（均支持输入和输出；训练数据截至 2026 年 8 月） (截至 2026-11-30) [1]

## 事实摘要

- **开发者:** Upstage [1]
- **模型标识符:** `solar-mini-4-5-preview`（自 2026 年 12 月 3 日起，请求自动转发至 `solar-mini-4-5`） [1]
- **参数量:** 总参数量 350 亿，激活参数量 30 亿 [1]
- **上下文与输出上限:** 上下文长度为 512K 个词元，最多可输出 128K 个词元 [1]
- **训练数据截止时间:** 2026 年 8 月 [1]
- **可用平台:** Upstage Console、Playground、OpenRouter，也支持本地部署 [1]

## Upstage Solar Mini 4.5 的模型规格与发布时间

**Upstage Solar Mini 4.5** 是 Upstage Solar 紧凑型语言模型系列的新一代模型，于 **2026 年 11 月 23 日**以 `solar-mini-4-5-preview` 为模型标识符开放提前体验预览 [1][2]。据 Upstage Console 文档，该模型采用稀疏架构，拥有 **350 亿个总参数和 30 亿个激活参数**，支持 **512K 个词元的上下文窗口**，最多可输出 **128K 个词元**。训练数据截至 **2026 年 8 月**，支持以**英语、韩语和日语**进行输入和输出 [1]。

Upstage 的模型卡和更新日志显示，**Solar Mini 4.5** 计划于 **2026 年 12 月 3 日**正式发布，自该日起，发送至 `solar-mini-4-5-preview` 的所有 API 请求将自动转发至 `solar-mini-4-5` [1][2]。Upstage 列出的访问和部署方式包括 **Upstage Console**、网页版 **Playground**（无需 API 密钥即可免费试用）、**OpenRouter** 和**本地部署** [1]。

## Upstage Solar Mini 4.5 的推理、结构化输出、工具调用与 Responses API

Upstage 文档列出了 `solar-mini-4-5-preview` 通过 Chat Completions 和兼容 OpenAI 的无状态 **Responses API（`POST /v1/responses`）**提供的四项核心生成能力 [1][3][4][5][6]： - **可配置推理（`reasoning_effort`）**：省略 `reasoning_effort` 或将其设为 `none` 时，推理**默认关闭**。将其设为 `low`、`medium`、`high`、`xhigh` 或 `max` 可启用逐步推理，并通过 `message.reasoning` 返回可见的推理过程 [3]。 - **结构化输出**：可用开发者提供的 **JSON Schema** 约束响应格式，使程序能够按确定的规则解析响应 [1][4]。 - **工具调用**：支持定义自定义函数和外部工具的模式，用于多步骤智能体工作流 [1][5]。 - **无状态 Responses API**：`/v1/responses` 接受 `solar-mini-4-5-preview` 作为模型标识符。调用方可传入单个字符串，也可重传由带类型的对话条目组成的数组 [6]。

## Upstage Solar Mini 4.5 的预览价格与 API 数据隐私

预览期间，Upstage 以**标价的一折**提供 `solar-mini-4-5-preview`：**每百万输入词元 0.01 美元**、**每百万输出词元 0.04 美元**、**每百万缓存词元 0.001 美元**。公布的对应标价分别为每百万**输入词元 0.10 美元**、**输出词元 0.40 美元**、**缓存词元 0.01 美元** [1][2]。

关于数据隐私，Upstage 的模型文档称，发送至 `solar-mini-4-5-preview` API 的输入数据**不会被收集**，**不会用于模型训练**，也**不会被存储**，除非为提供服务确有必要且已明确说明 [1]。

## Upstage Solar Mini 4.5 的文档依据与待确认事项

上述模型参数、功能支持情况、价格和发布日期均来自截至 **2026 年 11 月 30 日**的 Upstage Console 官方模型卡、更新日志和 API 功能指南 [1][2][3][4][5][6]。2026 年 12 月 3 日是否实际完成从预览版到正式版的切换、正式发布后是否调整价格，以及独立第三方对准确率和延迟的基准测试结果，均有待确认 [1][2]。

## 常见问题

### Upstage Solar Mini 4.5 的参数量和上下文长度是多少？

据 Upstage Console 文档，Solar Mini 4.5 预览版共有 350 亿个参数，其中 30 亿个为激活参数，上下文窗口为 512K 个词元，最多可输出 128K 个词元。 [1]

### Solar Mini 4.5 何时从预览版切换至正式版？

Upstage 宣布，Solar Mini 4.5 计划于 2026 年 12 月 3 日正式发布。此后，发送至 `solar-mini-4-5-preview` 的请求将自动转发至 `solar-mini-4-5`。 [1][2]

### 如何控制 `solar-mini-4-5-preview` 的推理功能？

省略 `reasoning_effort` 或将其设为 `none` 时，推理功能关闭。将其设为 `low`、`medium`、`high`、`xhigh` 或 `max` 时，推理功能开启，并通过 `message.reasoning` 返回可见的推理过程。 [3]

### 通过 API 使用 Solar Mini 4.5 预览版如何收费？

预览期间，Upstage 按标价的一折收费。每百万词元的输入、输出和缓存标价分别为 0.10、0.40 和 0.01 美元，预览价分别为 0.01、0.04 和 0.001 美元。 [1]

## 可引用的句子

- Upstage 于 2026 年 11 月 23 日发布 `solar-mini-4-5-preview`。该模型的总参数量为 350 亿，激活参数量为 30 亿，上下文窗口为 512K 个词元，最多可输出 128K 个词元。 [1][2]
- Solar Mini 4.5 计划于 2026 年 12 月 3 日正式发布，届时发送至 `solar-mini-4-5-preview` 的请求将自动转发至 `solar-mini-4-5`。 [1][2]
- `solar-mini-4-5-preview` 的推理功能默认关闭（省略 `reasoning_effort` 或将其设为 `none`），将 `reasoning_effort` 设为 `low` 至 `max` 的任一支持档位即可启用。该模型还支持结构化输出、工具调用和 `/v1/responses`。 [1][3][4][5][6]
- 预览期 API 价格为标价的一折，每百万词元的输入、输出和缓存价格分别为 0.01、0.04 和 0.001 美元。Upstage 表示，API 输入数据不会用于模型训练。 [1]

## 时间线

- 2026-11-23: Upstage 在 Upstage Console、Playground 和 OpenRouter 上推出 `solar-mini-4-5-preview`（总参数量 350 亿，激活参数量 30 亿，上下文长度为 512K 个词元），价格为标价的一折。 [1][2]
- 2026-12-03: `solar-mini-4-5` 的计划正式发布日期。届时，发送至 `solar-mini-4-5-preview` 的请求将自动转发至该模型。 [1][2]

## 来源

1. Solar Mini 4.5 Preview | Upstage Console. Upstage. 发布于 2026-11-23. https://console.upstage.ai/docs/models/solar-mini-4-5-preview (访问于 2026-11-30; tier 3: official site)
2. Changelog | Upstage Console Updates and New Features. Upstage. 发布于 2026-11-23. https://console.upstage.ai/docs/resources/changelog (访问于 2026-11-30; tier 3: official site)
3. Reasoning with Solar | Upstage reasoning_effort Guide. Upstage. https://console.upstage.ai/docs/capabilities/generate/reasoning (访问于 2026-11-30; tier 3: official site)
4. Get Structured JSON from LLMs | Upstage Output Control. Upstage. https://console.upstage.ai/docs/capabilities/generate/structured-outputs (访问于 2026-11-30; tier 3: official site)
5. Enable Tool Calling with LLMs | Upstage AI Agents. Upstage. https://console.upstage.ai/docs/capabilities/generate/tool-calling (访问于 2026-11-30; tier 3: official site)
6. Responses API for Developers | Upstage OpenAI-Compatible Responses. Upstage. https://console.upstage.ai/api/responses (访问于 2026-11-30; tier 3: official site)

## 引用本页

Mimirwiki. "Upstage Solar Mini 4.5." 版本 19bfaa04, 2026-11-30. https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5

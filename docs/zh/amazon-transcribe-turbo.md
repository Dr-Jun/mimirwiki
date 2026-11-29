---
title: "Amazon Transcribe Turbo"
subtitle: "面向批量、流式及语音智能体工作负载的亚马逊云科技新一代语音转文字模型，目前处于公开预览阶段"
canonical_url: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
language: zh
page_class: entity
revision_sha256: e732506d3fb1948c0c1f208744120697b33b31601294289e2f359e23a24916a1
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> Amazon Transcribe Turbo 于 2026 年 11 月 25 日在美国东部（俄亥俄）地区以公开预览形式推出，旨在提升批量和流式模式下的转录准确率及语音智能体的响应速度。AWS 报告称，批量作业在六种欧洲语言及阿拉伯语中的词错误减少约 16%，在中文、日语和韩语中的字符错误减少约 6%；流式预览则为英语及五种欧洲语言新增了语义轮次检测（Semantic Turn-Taking）和运行时 ASR 提示（Runtime ASR Hints）。

Amazon Transcribe Turbo 是亚马逊云科技（Amazon Web Services，AWS）Amazon Transcribe 中的新一代自动语音识别（ASR）模型，于 2026 年 11 月 25 日以公开预览形式推出，面向呼叫中心、交互式语音应答（IVR）和对话式语音智能体工作负载。

**别名:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## 关键事实

- **服务提供方与所属服务:** 亚马逊云科技（AWS），隶属于 Amazon Transcribe (截至 2026-11-29) [1]
- **公开预览日期与地区:** 2026 年 11 月 25 日；美国东部（俄亥俄）地区（批量英语功能已在大多数 AWS 地区正式可用） (截至 2026-11-29) [2]
- **批量与流式预览语言:** 批量模式新增葡萄牙语、法语、意大利语、德语、西班牙语、阿拉伯语、中文、日语和韩语；流式模式涵盖英语、葡萄牙语、法语、意大利语、德语和西班牙语 (截至 2026-11-29) [2]
- **语音智能体流式功能:** 语义轮次检测（Semantic Turn-Taking）和运行时 ASR 提示（Runtime ASR Hints，支持内联自定义词汇） (截至 2026-11-29) [2]

## 事实摘要

- **产品名称:** Amazon Transcribe Turbo [1]
- **开发者:** 亚马逊云科技（AWS） [1]
- **上级服务:** Amazon Transcribe [3]
- **发布状态:** 公开预览（2026 年 11 月 25 日，美国东部俄亥俄）；批量英语功能已在大多数地区正式可用 [2]
- **主要应用场景:** 呼叫中心、IVR 系统和实时语音智能体 [2]

## Amazon Transcribe 内的概述

**Amazon Transcribe Turbo** 是 **Amazon Transcribe** 的新一代语音转文字模型。Amazon Transcribe 是 AWS 提供的托管式自动语音识别（ASR）服务，可将音频文件和实时音频流转换为文本 [1][3][7]。该模型于 **2026 年 11 月 25 日**在 AWS **美国东部（俄亥俄）**地区以公开预览形式发布，专为呼叫中心、交互式语音应答（IVR）流程和 AI 语音智能体设计 [1][2]。

在 Amazon Transcribe 的整体架构中，开发者可以在异步的 **批量转录**（处理已存储的音频文件）与实时的 **流式转录**（通过 HTTP/2 或 WebSocket 连接发送实时音频）之间进行选择，费用按照 Amazon Transcribe 的按需付费（pay-as-you-go）定价模式计算 [3][4][6][7]。

## 批量与流式的语言可用性及报告准确率对比

在 2026 年 11 月 25 日的公开预览发布时，AWS 分别说明了批量与流式模式的语言覆盖范围及报告的准确率提升 [2][5]：

| 模式 | 预览语言覆盖 | AWS 报告的相对于此前生产模型的准确率提升 |
| --- | --- | --- |
| **批量转录** | 英语（Turbo 在大多数 AWS 地区已正式可用）；预览新增葡萄牙语、法语、意大利语、德语、西班牙语、阿拉伯语、中文、日语和韩语 | 葡萄牙语、法语、意大利语、德语、西班牙语和阿拉伯语的词错误减少约 **16%**；中文、日语和韩语的字符错误减少约 **6%** [2] |
| **流式转录** | 英语、葡萄牙语、法语、意大利语、德语和西班牙语 | 英语的词错误减少约 **14%**；葡萄牙语、法语、意大利语、德语和西班牙语的词错误减少约 **11%** [2] |

在批量和流式两种模式下，AWS 均表示 Turbo 会将口语中的电话号码、日期和数字等内容规范为标准书面格式 [2]。在预览发布时，**韩语**被纳入批量预览的语言覆盖范围，而未列入最初的流式预览语言集 [2][5]。

## 语音智能体功能：语义轮次检测与运行时 ASR 提示

针对实时流式语音智能体，Amazon Transcribe Turbo 在标准流式转录之外新增了两项专门功能 [1][2][4]： - **语义轮次检测（Semantic Turn-Taking）**：使语音智能体能够根据说话内容及说话方式判断呼叫者是否已说完，而不只依赖固定的静音超时 [1][2]。 - **运行时 ASR 提示（Runtime ASR Hints）**：允许客户端应用在对话的每一轮中传入内联自定义词汇和对话上下文，使识别器能够动态适应预期中的人名、代码或领域术语 [2]。

## 地区可用性、定价背景与待确认事项

虽然 Turbo 的批量英语功能已在大多数 AWS 地区正式可用，但面向多语言批量和流式 Turbo 功能的公开预览于 2026 年 11 月 25 日在 AWS **美国东部（俄亥俄）**地区推出。Amazon Transcribe 的通用定价及功能可用性，请参阅 AWS 的服务定价页面和语言支持表 [2][5][6]。

截至 2026 年 11 月 29 日，AWS 的公开预览公告尚未确认预览功能的正式发布（GA）日期、将 Turbo 流式转录扩展至韩语或其他语言的时间表，也未提供 AWS 内部对比之外的独立第三方基准准确率测试结果 [1][2]。

## 常见问题

### Amazon Transcribe Turbo 公开预览版中，批量与流式模式的语言支持有何不同？

在 2026 年 11 月 25 日的公开预览发布时，批量 Turbo 涵盖英语（在大多数 AWS 地区已正式可用），以及葡萄牙语、法语、意大利语、德语、西班牙语、阿拉伯语、中文、日语和韩语。Turbo 流式预览涵盖英语、葡萄牙语、法语、意大利语、德语和西班牙语，因此韩语最初在批量模式中获得支持。 [2][5]

### AWS 报告的 Amazon Transcribe Turbo 准确率提升是多少？

与此前的生产模型相比，AWS 报告称：批量转录中，葡萄牙语、法语、意大利语、德语、西班牙语和阿拉伯语的词错误减少约 16%，中文、日语和韩语的字符错误减少约 6%；流式转录中，英语的词错误减少约 14%，五种欧洲语言的词错误减少约 11%。 [2]

### Amazon Transcribe Turbo 为流式传输新增了哪些语音智能体功能？

Turbo 新增了语义轮次检测功能，可根据语义和说话方式（而非仅依据静音）判断说话者是否已说完；同时新增运行时 ASR 提示功能，允许应用注入内联自定义词汇和轮次级上下文。 [1][2]

### Amazon Transcribe Turbo 公开预览在哪里可用？

公开预览于 2026 年 11 月 25 日在 AWS 美国东部（俄亥俄）地区推出，而 Turbo 的批量英语功能已在大多数 AWS 地区正式可用。 [2]

## 可引用的句子

- 2026 年 11 月 25 日，AWS 在美国东部（俄亥俄）地区以公开预览形式推出了 Amazon Transcribe Turbo，支持批量和流式转录。 [1][2]
- AWS 报告称，批量 Amazon Transcribe Turbo 在葡萄牙语、法语、意大利语、德语、西班牙语和阿拉伯语中的词错误减少约 16%，在中文、日语和韩语中的字符错误减少约 6%；流式转录在英语中的词错误减少约 14%，在五种欧洲语言中减少约 11%。 [2]
- Amazon Transcribe Turbo 流式转录为语音智能体引入了语义轮次检测，以及支持内联自定义词汇的运行时 ASR 提示。 [1][2][4]
- Amazon Transcribe 提供托管式批量和实时流式语音转文字服务，具有特定语言功能的文档说明，并采用按需付费定价。 [3][5][6][7]

## 时间线

- 2026-11-25: AWS 在美国东部（俄亥俄）地区以公开预览形式推出 Amazon Transcribe Turbo，带来多语言批量和流式改进、语义轮次检测及运行时 ASR 提示。 [1][2]

## 来源

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). 发布于 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (访问于 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. 发布于 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (访问于 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (访问于 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (访问于 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (访问于 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (访问于 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (访问于 2026-11-29; tier 3: official site)

## 引用本页

Mimirwiki. "Amazon Transcribe Turbo." 版本 e732506d, 2026-11-29. https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo

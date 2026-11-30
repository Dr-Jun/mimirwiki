---
title: "DeepL Aure v2"
subtitle: "为 DeepL Voice 提供支持的端到端实时语音到语音翻译模型，首发支持六种语言"
canonical_url: https://mimirwiki.com/zh/wiki/deepl-aure-v2
language: zh
page_class: entity
revision_sha256: 0d05a356fb067b03434126966cd1ed63b7431c8ca49dc4a520a9ea3ab0cea439
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/zh/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/zh/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/zh/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> Aure v2 用单一模型直接进行语音到语音翻译，取代传统的语音转写、文本翻译和语音合成三个阶段。该模型通过强化学习判断何时已有足够的上下文来开始输出译文。Aure v2 于 2026 年 11 月 26 日发布，首发支持英语、德语、法语、西班牙语、日语和韩语，并在 DeepL Voice 在线会议版、面对面交谈版和语音 API 中自动启用。

DeepL Aure v2 是 DeepL 于 2026 年 11 月 26 日在东京 Unmute 峰会上发布的端到端实时语音到语音翻译模型，为 DeepL Voice 产品和 DeepL 语音 API（DeepL API for Voice）提供支持。

**别名:** Aure v2, DeepL Voice Aure v2

## 关键事实

- **发布日期:** 2026 年 11 月 26 日（东京 Unmute 峰会） (截至 2026-11-30) [1]
- **Aure v2 首发支持的语言:** 共 6 种：英语、德语、法语、西班牙语、日语和韩语（均支持输入和输出） (截至 2026-11-30) [1]
- **架构:** 经强化学习优化的单步端到端语音到语音模型 (截至 2026-11-30) [1]
- **内部基准测试延迟:** 延迟中位数较 Aure 降低 50%（DeepL 2026 年 11 月测试中的词级延迟中位数为 3.3 秒） (截至 2026-11-30) [3]

## 事实摘要

- **开发商:** DeepL SE（成立于 2017 年；首席执行官为 Jarek Kutylowski，首席技术官为 Sebastian Enderlein） [1]
- **发布日期:** 2026 年 11 月 26 日（Aure v1 于 2026 年 11 月 11 日发布） [1]
- **模型类型:** 端到端实时语音到语音翻译模型 [1]
- **Aure v2 支持的语言:** 英语、德语、法语、西班牙语、日语和韩语（须明确选择输入语言） [3]
- **支持的产品:** DeepL Voice 在线会议版（DeepL Voice for Online Meetings）、DeepL Voice 面对面交谈版（DeepL Voice for In-Person Conversations）、DeepL Voice API [1]
- **企业级安全:** ISO 27001、SOC 2 Type II、GDPR；会话数据在内存中临时处理，不用于模型训练 [1]

## DeepL Aure v2 的端到端架构与输出时机优化

**DeepL Aure v2** 由 DeepL 于 **2026 年 11 月 26 日**在东京举行的首届 Unmute 峰会上发布，基于 **2026 年 11 月 11 日**亮相的初代语音模型 **Aure** 开发 [1][2]。11 月 11 日发布的 Aure 侧重于根据说话者的语气、情绪、重音和语速持续调整译文语音，而非使用固定的声音样本。Aure v2 则采用单一的**端到端语音到语音**架构，取代传统的三级级联流程（语音转写为文本、文本翻译、文本合成为语音） [1][2]。

同声翻译需要判断何时已经获得足够的语法上下文，这在德语和日语等动词常置于句末的语言中尤为重要。为此，DeepL 采用**强化学习**训练 Aure v2，对准确且能较早开始输出的翻译给予奖励 [1]。据 DeepL 介绍，这使 Aure v2 能够保留说话者的声音特征和表现力，同时将翻译延迟中位数较 Aure 降低 **50%** [1][3]。

## DeepL Aure v2 首发语言与 DeepL Voice 平台的语言覆盖范围

DeepL 分别说明了 **Aure v2**、**Aure（v1）**和 **DeepL Voice** 整体平台的语言覆盖范围 [3][4]： - **Aure v2（首发支持 6 种语言）**：支持**英语、德语、法语、西班牙语、日语和韩语** [1][3]。语音输入和语音输出均须使用这六种语言之一。由于 Aure v2 尚不支持自动语言检测，须明确选择输入语言 [3]。 - **Aure（v1，支持 8 种输出语言）**：可将 DeepL Voice 支持的任一语音输入语言翻译成英语、德语、西班牙语、法语、意大利语、日语、葡萄牙语或韩语 [2][3]。 - **DeepL Voice 整体平台**：在 Microsoft Teams、Zoom Meetings、Google Meet、iOS、Android 和网页版面对面交谈应用，以及基于 WebSocket 的 **DeepL Voice API** 中，提供 30 种语言的语音到语音翻译和 40 多种语言的实时字幕。该 API 支持 JSON 或 MessagePack 流式传输、口语术语和实时术语表。Aure v2 不支持的语言对会自动改用较早的 DeepL 语音模型 [3][4][5][6]。

对于受支持的语言对，DeepL Voice 在线会议版、DeepL Voice 面对面交谈版和 DeepL Voice API 均会自动启用 Aure v2，无需额外配置 [1][3]。

## DeepL Aure v2 的内部基准测试、隐私措施及使用情况

在 2026 年 11 月的一项 **DeepL 内部研究**中，DeepL 使用涵盖 **10 个语言对、每段 1 分钟的真实语音录音**，并人工核验转写文本。测试**通过公开 API 进行，不计应用程序开销**。DeepL 报告称，Aure v2 的翻译延迟中位数较 Aure 降低 **50%**，即一半的译文词语可在 **3.3 秒**内听到，连续翻译 1 分钟后延迟增加 **0.1 秒**。在 DeepL 自有的 TQE 指标评估中，Aure v2 优于六个竞品系统，英日翻译错误数也比 Google Gemini 3.5 Live Translate **少 32%** [1][3]。DeepL 指出，实际交谈中的结果可能有所不同 [1][3]。

据 DeepL 报告，2026 年第三季度，DeepL Voice 的总使用量超过上一年同期的 **8 倍**，翻译的会议分钟数约为上一年同期的 7 倍，其中日本超过 7 倍，韩国为 5 倍 [1]。在企业隐私方面，DeepL 表示，语音数据、转写文本和译文均在内存中临时处理，在会话结束时按保留设置删除，在传输过程中加密，且不用于训练 DeepL 模型。这些措施有 **ISO 27001** 和 **SOC 2 Type II** 认证支持 [1][3][4]。

## DeepL Aure v2 的评估范围与尚未确认的细节

目前，Aure v2 的所有延迟和错误率对比均来自 DeepL 于 2026 年 11 月开展的公开 API 基准测试。该测试使用每段 1 分钟的录音，不计终端用户应用程序的开销 [1][3]。截至 **2026 年 11 月 30 日**，尚未公布针对韩语实时对话的独立第三方延迟和准确率测量结果、会议应用的完整端到端开销数据，以及 Aure v2 新增语言或自动语言检测功能的确切发布日期 [1][3]。

## 常见问题

### DeepL Aure v2 首发支持哪些语言？

DeepL Aure v2 于 2026 年 11 月 26 日发布，首发支持英语、德语、法语、西班牙语、日语和韩语。语音输入和译文输出均须使用这六种语言之一，且须明确选择输入语言。 [1][3]

### DeepL Aure v2 支持的语言与 DeepL Voice 的完整语言列表有何不同？

DeepL Voice 整体支持 30 种语言的语音到语音翻译和 40 多种语言的实时字幕。Aure v2 仅适用于其支持的六种语言。超出 Aure v2 支持范围的语言对会自动使用 Aure（支持 8 种输出语言）或更早的 DeepL 语音模型。 [3][4]

### 哪些产品使用 DeepL Aure v2？

DeepL Voice 在线会议版（Microsoft Teams、Zoom、Google Meet）、DeepL Voice 面对面交谈版（iOS、Android 和网页端）以及基于 WebSocket 的 DeepL Voice API 均会自动启用 Aure v2，无需额外配置。 [1][4][5][6]

### DeepL 会保存用户的声音档案，或将会议音频用于训练吗？

不会。DeepL 表示，Aure 和 Aure v2 在实时会话期间于内存中动态匹配说话者的声音，不保存永久声音档案。通话结束后会删除会话数据，企业客户的音频和转写文本也不会用于模型训练。 [1][3][4]

## 可引用的句子

- DeepL 于 2026 年 11 月 26 日在东京 Unmute 峰会上发布 Aure v2。这是一款通过强化学习训练、直接进行语音到语音翻译的端到端模型。 [1]
- DeepL Aure v2 首发支持英语、德语、法语、西班牙语、日语和韩语六种语言的输入与输出，并要求明确选择输入语言。 [1][3]
- 在 DeepL 于 2026 年 11 月开展的内部 API 基准测试中，测试录音每段 1 分钟，涵盖 10 个语言对。Aure v2 的翻译延迟中位数较 Aure 降低 50%，降至 3.3 秒，英日翻译错误数比 Google Gemini 3.5 Live Translate 少 32%。 [1][3]
- 对于受支持的语言，DeepL Voice 在线会议版、DeepL Voice 面对面交谈版以及基于 WebSocket 的 DeepL Voice API 均会自动启用 Aure v2。 [1][6]

## 时间线

- 2026-11-11: DeepL 发布 Aure，这是一款能够保留说话者表现力的 AI 语音翻译模型，最初支持包括韩语在内的八种输出语言。 [2]
- 2026-11-26: DeepL 在东京 Unmute 峰会上发布 Aure v2，采用端到端语音到语音架构，支持六种语言。 [1]

## 来源

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. 发布于 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (访问于 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. 发布于 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (访问于 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (访问于 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (访问于 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (访问于 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (访问于 2026-11-30; tier 3: official site)

## 引用本页

Mimirwiki. "DeepL Aure v2." 版本 0d05a356, 2026-11-30. https://mimirwiki.com/zh/wiki/deepl-aure-v2

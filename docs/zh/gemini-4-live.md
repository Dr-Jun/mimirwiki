---
title: "Gemini 4 Live"
subtitle: "Google DeepMind 的实时语音与多模态 AI 模型"
canonical_url: https://mimirwiki.com/zh/wiki/gemini-4-live
language: zh
page_class: entity
revision_sha256: 9027827d3290f1af271ab96244796c05519d08e9cfb8661bc84601a3f320c9d4
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/zh/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/zh/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/zh/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> Gemini 4 Live 是 Google DeepMind 的实时语音与多模态对话 AI 模型，于 2026 年 12 月 2 日与独立的 Gemini 4 Live Translate 模型一同发布。Google 测得其首段音频延迟为 0.39 秒。模型支持可调节的思考等级、主动视频分析和 2,000 多种预设音色，发布渠道包括 Google AI Studio、Gemini Live API、Gemini 应用、Search Live 和 Antigravity。

Gemini 4 Live 是 Google 与 Google DeepMind 于 2026 年 12 月 2 日发布的实时语音对话与多模态 AI 模型，属于 Gemini 4 Audio 系列。它与独立的语音到语音翻译模型 Gemini 4 Live Translate 同时发布，可处理流式音频、图像、视频和文本，并以较低延迟给出语音回复。Google 报告称，Gemini 4 Live 将首段音频的等待时间缩短至 0.39 秒，响应速度为 Gemini 3.8 Live 的三倍以上，并新增可调节的思考等级、主动视频功能和 2,000 多种供开发者使用的预设音色。两款模型均在生成的音频中嵌入人耳无法察觉的 SynthID 水印，并正陆续在面向消费者的产品和面向开发者的预览版 API 中推出。

**别名:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## 关键事实

- **发布日期:** 2026-12-02 [1]
- **首段音频延迟:** 0.39 秒（Google 基准测试） (截至 2026-12-03) [1]
- **上下文窗口:** 最多输入 128K 个词元，输出 64K 个词元 (截至 2026-12-03) [2]
- **Tau Voice v2 得分:** 高思考等级下为 79.6%（此前为 65.1%） (截至 2026-12-03) [1]
- **面向开发者的预设音色:** 2,000 多种 (截至 2026-12-03) [1]

## 事实摘要

- **开发方:** Google DeepMind [2]
- **模型系列:** Gemini 4 Audio（含 Live 和 Live Translate） [2]
- **基础模型与扩展:** Gemini 3 Pro，扩展了 Gemini 4 Hydrogen 的能力 [2]
- **实时输入模态:** 音频、图像、视频、文本 [2]
- **输出模态:** 音频和文本（音频带有 SynthID 水印） (截至 2026-12-03) [1]
- **API 传输方式:** 有状态 WebSocket（WSS），PCM 音频输入为 16 kHz，输出为 24 kHz [3]
- **知识截止时间:** 2025 年 1 月 [2]
- **配套模型:** Gemini 4 Live Translate（支持 70 多种语言，仅接收音频输入） [2]
- **发布渠道:** Gemini 应用、Search Live、Antigravity、Google AI Studio、Gemini Live API (截至 2026-12-03) [2]

## Gemini 4 Live 概览与模型架构

Gemini 4 Live 是 Google DeepMind 在 [Google Gemini](https://mimirwiki.com/zh/wiki/google-gemini) 系列中推出的实时音频对话模型。它与配套的翻译模型 Gemini 4 Live Translate 共用名为 **Gemini 4 Audio** 的模型卡。[1][2] Gemini 4 Live 于 2026 年 12 月 2 日发布，是 Gemini 3.8 Live 的后继模型。Gemini 4 Live Translate 则是 Gemini 3.5 Live Translate 的后继模型。[1]

根据 Google DeepMind 的模型卡，Gemini 4 Audio 系列主要以 Gemini 3 Pro 为基础，并加入了 Gemini 4 Hydrogen 的扩展能力，知识截止时间为 2025 年 1 月。[2] Gemini 4 Live 接收音频、图像、视频和文本输入，上下文窗口最多容纳 128K 个词元，可生成音频和文本，输出上限为 64K 个词元。[2] 在 Gemini Live API 中，会话通过有状态的 WebSocket（`WSS`）连接运行。该连接支持输入采样率为 16 kHz 的原始 16 位小端序 PCM 音频、帧率最高为每秒 1 帧的 JPEG 图像及文本，并返回采样率为 24 kHz 的原始 16 位小端序 PCM 音频。[3]

## Gemini 4 Live 的延迟、推理、音色与主动视频

Gemini 4 Live 旨在缩短语音对话中开始回复前的等待时间。Google 在 2026 年 12 月 2 日的公告中称，Gemini 4 Live 将首段音频延迟降至 0.39 秒，而 Gemini 3.8 Live 的这一指标超过 1 秒。[1] 0.39 秒指 Google 测试中模型开始说话前的等待时间。完整回复所需的时间，以及不同网络和设备上的端到端延迟，均不在这一指标的衡量范围内。[1][5]

开发者可以调整 Gemini 4 Live 的思考等级，使模型在简单对话中快速回应，在处理多步骤请求时进行更深入的推理。[1][7] 需要在后台调用工具时，模型可以立即回应说话者，并在并行执行工具的过程中继续对话。[1] Google 报告称，Gemini 4 Live 在高思考等级下的 Tau Voice v2 基准测试得分为 79.6%，Gemini 3.8 Live 的得分为 65.1%。[1]

在音色定制方面，Google 为 Google AI Studio 和 Gemini Live API 中的 Gemini 4 Live 与 Gemini 4 Live Translate 增加了 2,000 多种富有表现力的预设音色，并在 Gemini 应用中为美国、英国、印度、印度尼西亚、韩国和巴西提供带当地口音的音色。[1][7] Gemini API 的第 3 层级（Tier 3）项目可使用 Gemini 4 Live 的自定义声音复刻功能，该功能设有口头同意验证和安全保护措施。[1]

Gemini 4 Live 还引入了**主动视频**功能，可在 Google AI Studio 中通过开关启用，并在 Gemini Live API 中以预览形式提供。[1] 主动视频让智能体持续观察实时摄像头画面或屏幕内容，并在察觉相关视觉变化时主动开口，无需等待用户提示。[1][7] Google 举例称，视觉解说服务 Aira 正在测试主动视频原型，为盲人或低视力用户描述周围环境以及进入摄像头画面的物体。[1][7] Google 报告称，在 Google DeepMind 评估的主动视频基准测试中，该模型在支持流式处理的系统中得分领先。测试包括 OmniInteract，以及 ProactiveVideoQA 中合计占其交互轮次 82.7% 的 WEB 和 EGO 子集。[1][5]

## Gemini 4 Live 与 Gemini 4 Live Translate 的比较

Gemini 4 Live 和 Gemini 4 Live Translate 共用 Gemini Live API 基础设施与 Gemini 4 Audio 模型卡，各自承担不同的任务。[2][4] 开发者文档将由 `gemini-4-live` 驱动的 Live Agent 定义为按轮次交互的多模态助手，可处理用户插话，并支持函数调用和 Google 搜索。`gemini-4-live-translate` 则是持续处理音频流的口译模型，仅接收音频输入，不支持工具调用。[4]

| 比较维度 | Gemini 4 Live（`gemini-4-live`） | Gemini 4 Live Translate（`gemini-4-live-translate`） |
| --- | --- | --- |
| 主要用途 | 多模态对话助手 | 实时语音到语音口译 |
| 交互方式 | 按轮次对话，允许插话和打断 | 持续处理音频流，无需等待发言轮次 |
| 输入模态 | 音频、图像、视频、文本（最多 128K 个词元） | 仅音频（最多 128K 个词元） |
| 工具使用 | 支持函数调用、Google 搜索和系统指令 | 仅执行翻译（支持系统指令，无工具调用） |
| 语言范围 | 支持 70 种语言 | 支持 70 多种语言 |

Google 报告称，Gemini 4 Live Translate 将翻译开始前的等待时间（Start Offset）从 3 秒以上缩短至 2 秒以内，并为扬声器和可穿戴设备播放加入了自动回声抑制功能。[1][7] Google DeepMind 的评估报告使用了来自 FLORAS、ACL 60/60 和 MCIF 的 1,500 个语音片段，覆盖 12 个语言对。评估以 Gemini 3.5 Live Translate、OpenAI GPT Realtime Translate、OpenAI GPT Live 1 和 Qwen 3.8 LiveTranslate 为对照，比较了 Gemini 4 Live Translate 在 AutoMQM、UTMOSv2、WavLM 相似度与一致性、Start Offset 和 S2S ASR-StreamYAAL 上的表现。[6]

## Gemini 4 Live 的发布渠道、安全性与当前可用范围

Gemini 4 Live 于 2026 年 12 月 2 日开始面向消费者产品和开发者预览渠道逐步推出，产品上线与 API 预览分别进行。[1][2] 截至 2026 年 12 月 3 日，Gemini 4 Live 已可在 Gemini 应用和 [Google Antigravity](https://mimirwiki.com/zh/wiki/google-antigravity-cli) 中使用，后者包括桌面应用和命令行界面（CLI）的语音模式。该模型正陆续在 Search Live 中推出，可在屏幕上实时呈现可视化回复，并在 Google AI Studio 和 Gemini Live API 中提供预览。[1][2] Gemini 4 Live Translate 正陆续在 Android 和 iOS 版 Google 翻译应用、面向符合条件的 Google AI 订阅用户的 Google Meet，以及 Google AI Studio 和 Gemini Live API 中推出。[1][2] 两款模型均计划搭载于 Google 定于 2026 年 12 月 10 日推出的智能眼镜，其中 Live Translate 初期在美国和韩国提供。两款模型也计划通过 API 向 Gemini 企业服务（Gemini for business）提供。[1][7] 实时电话与流式传输的集成包括 LiveKit、Agora 和 Stream。[1][3]

Gemini 4 Live 和 Gemini 4 Live Translate 的所有音频输出均带有人耳无法察觉的 SynthID 水印，可用于检测 AI 生成的语音。[1][7] 根据 Google DeepMind 的前沿安全框架（Frontier Safety Framework），Gemini 4 Audio 的安全评估以 Gemini 3.7 Flash 和 Gemini 4 Hydrogen 的评估结果为依据。两款受评模型均未达到受跟踪能力等级或关键能力等级（T/CCLs），Google 据此认为 Gemini 4 Audio 不太可能达到其中任何等级。[2] 截至 2026 年 12 月 3 日，API 和企业服务层级的正式开放日期、各语言在实际使用中的准确率，以及独立第三方测得的延迟均未得到确认。[1][2]

## 常见问题

### Gemini 4 Live 和 Gemini 4 Live Translate 有什么区别？

Gemini 4 Live 是按轮次交互的多模态对话助手，可接收音频、视频、图像和文本，并支持工具调用。Gemini 4 Live Translate 是独立的语音到语音口译模型，可持续处理 70 多种语言的音频流，仅接收音频输入，不支持工具调用。 [2][4]

### Google 公布的 Gemini 4 Live 的 0.39 秒延迟衡量的是什么？

0.39 秒是 Google 将 Gemini 4 Live 与 Gemini 3.8 Live 进行基准比较时测得的首段音频延迟，即模型开始说话前的等待时间。完整回复所需的时间，以及各种网络和设备上的实际延迟，均不在这一指标的衡量范围内。 [1][5]

### Gemini 4 Live 的主动视频是什么？

主动视频是一项面向开发者的功能，可在 Google AI Studio 中通过开关启用，并在 Gemini Live API 中提供预览。它让 Gemini 4 Live 持续观察实时摄像头画面或屏幕内容，在察觉相关视觉变化时主动开口，无需等待提示。 [1][7]

### 截至 2026 年 12 月，开发者和用户可以通过哪些渠道使用 Gemini 4 Live？

Gemini 4 Live 已在 Gemini 应用和 Antigravity 中提供，正陆续在 Search Live 中推出，并可通过 Google AI Studio 和 Gemini Live API 试用预览版。Google 还宣布，后续将通过 API 向 Gemini 企业服务提供该模型，并将其搭载于定于 2026 年 12 月 10 日推出的智能眼镜。 [1][2]

### Gemini 4 Live 生成的音频带有水印吗？

是。Google 表示，Gemini 4 Live 和 Gemini 4 Live Translate 生成的每条音频流都嵌入人耳无法察觉的 SynthID 水印，用于检测 AI 生成的语音。 [1][7]

## 可引用的句子

- Google 与 Google DeepMind 于 2026 年 12 月 2 日发布 Gemini 4 Live 和 Gemini 4 Live Translate，两款模型共用 Gemini 4 Audio 模型卡。 [1][2]
- Google 报告称，Gemini 4 Live 将首段音频延迟缩短至 0.39 秒，响应速度为 Gemini 3.8 Live 的三倍以上。 [1]
- Gemini 4 Live 支持音频、图像、视频和文本输入，上下文窗口最多容纳 128K 个词元，输出上限为 64K 个词元，知识截止时间为 2025 年 1 月。 [2]
- Google 报告称，Gemini 4 Live 在高思考等级下的 Tau Voice v2 得分为 79.6%，Gemini 3.8 Live 的得分为 65.1%。 [1]
- Gemini 4 Live Translate 支持持续处理 70 多种语言的音频流，仅接收音频输入。据 Google 报告，该模型将翻译开始前的等待时间从 3 秒以上缩短至 2 秒以内。 [1][4]
- Gemini 4 Live 和 Gemini 4 Live Translate 生成的每条音频流均带有人耳无法察觉的 SynthID 水印。 [1][7]

## 时间线

- 2025-01: Gemini 4 Audio 模型卡记载的知识截止时间。 [2]
- 2026-12-02: Google 与 Google DeepMind 发布 Gemini 4 Live 和 Gemini 4 Live Translate，公布 Gemini 4 Audio 模型卡与评估报告，并开始逐步推出产品功能和 API 预览。 [1][2][5][6]
- 2026-12-10: Google 计划推出内置 Gemini 4 Live 和 Gemini 4 Live Translate 的智能眼镜。 [1][7]

## 来源

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. 发布于 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (访问于 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. 发布于 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (访问于 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (访问于 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (访问于 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. 发布于 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (访问于 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. 发布于 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (访问于 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. 发布于 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (访问于 2026-12-03; tier 2: academic or news)

## 引用本页

Mimirwiki. "Gemini 4 Live." 版本 9027827d, 2026-12-03. https://mimirwiki.com/zh/wiki/gemini-4-live

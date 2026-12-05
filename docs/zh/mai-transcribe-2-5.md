---
title: "MAI-Transcribe-2.5"
subtitle: "微软 AI 自主研发的多语言语音转文本模型"
canonical_url: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
language: zh
page_class: entity
revision_sha256: b51834c0f6d4a987a93191311e5edb976b223046e37c52a41bc4ba055fc1ef1d
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 是微软 AI 自主研发的多语言自动语音识别（ASR）模型，接替 MAI-Transcribe-2。根据 2026 年 12 月 1 日发布的模型卡，该模型支持 65 种语言，具备自动语种识别、说话人区分、词级时间戳和最多 10,000 个词的关键词偏置功能，在微软的 21 语种基准测试中平均词错误率（WER）为 7.45%。OpenRouter 于 2026 年 12 月 3 日上线该模型的 API，标价为每小时 0.10 美元，页面注明支持 60 种语言。

MAI-Transcribe-2.5 是微软 AI 自主研发的多语言自动语音识别（ASR）模型，是 MAI-Transcribe-2 的后继版本。

**别名:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## 关键事实

- **开发方:** 微软 AI（Microsoft AI） [1]
- **模型卡日期:** 2026 年 12 月 1 日 [1]
- **OpenRouter 上线日期:** 2026 年 12 月 3 日（每小时 0.10 美元） [2]
- **支持语种数:** 65 种（模型卡）／60 种（OpenRouter 页面） [1]
- **21 语种平均词错误率:** 7.45%（MAI-Transcribe-2 为 9.50%） [1]
- **关键词偏置上限:** 最多 10,000 个词 [1]

## 事实摘要

- **类别:** 语音转文本（ASR）模型 [1]
- **前代模型:** MAI-Transcribe-2 [1]
- **核心功能:** 说话人区分、词级时间戳、逐字或清理式转写 [2]
- **21 语种平均排名:** 1.05（微软内部基准测试） [1]
- **长音频处理速度:** 推理速度最高可达前代的 10 倍（据模型卡） [1]
- **开放权重:** 未发布（通过 API 提供） [2]

## 概述与核心功能

MAI-Transcribe-2.5 是微软 AI 自主研发的专有语音转文本（STT）模型，用于字幕生成、会议转写、无障碍工具、通话分析、内容处理流程和语音智能体。[1] 其 2026 年 12 月 1 日的模型卡指出，与 MAI-Transcribe-2 相比，该模型在基准测试涵盖的所有语种中错误率均有所下降，处理长音频时的推理速度最高可达前代的 10 倍。[1]

主要功能包括多语种录音的自动语种识别、改进的说话人区分（区分并标记各个说话人）、词级时间戳、可配置的逐字转写（Verbatim）和清理式转写（Clean），以及支持最多 10,000 个领域专用词条的关键词偏置功能。词条可来自产品目录、客户名单或临床术语表等。[1][2]

## 准确率基准测试与评估背景

在模型卡公布的微软 AI 21 语种准确率基准测试中，MAI-Transcribe-2.5 的平均排名为 1.05，平均词错误率（WER，即替换、删除或插入的词数合计占参考文本总词数的比例）为 7.45%，较 MAI-Transcribe-2 的 9.50% 约低 22%。[1]

Hugging Face 和 Artificial Analysis 发布的独立 ASR 评估指南指出，词错误率和说话人区分结果在很大程度上取决于测试数据集、音频条件、文本规范化方式和领域词汇。[4][5] 截至 2026 年 12 月 4 日，微软的内部基准数据由模型供应商直接公布，第三方独立排行榜的评测与微软自身的 21 语种基准测试分开进行。[1][6]

## API 接入与支持语种数量差异

2026 年 12 月 3 日，OpenRouter 上线 MAI-Transcribe 2.5，模型 ID 为 microsoft/mai-transcribe-2.5，标价为每小时音频 0.10 美元。[2][3] 开发者可在 OpenRouter 上通过 verbose_json 和 timestamp_granularities 请求片段级和词级时间戳，通过 provider.options.azure.diarization.enabled 启用说话人区分，通过 provider.options.azure.phraseList.phrases 传入短语列表，并通过 transcribeStyle 选择逐字转写（Verbatim）或清理式转写（Clean）。[2]

两个平台的文档对支持语种数量的说明有所不同。微软于 2026 年 12 月 1 日更新的官方模型卡注明支持 65 种语言，OpenRouter 的模型页面则注明支持 60 种语言。[1][2] 模型架构细节、参数量和训练数据集的构成均未公开。[1]

## 应用场景与未公开的技术细节

微软 AI 将 MAI-Transcribe-2.5 定位于生产环境中的视频字幕生成、会议纪要、无障碍工具、客服通话分析，以及实时或批量语音智能体处理流程。[1][2] 该模型支持识别混合语言语音中的语码转换（code-switching），并支持最多包含 10,000 个词条的短语列表，以提高企业专用术语的识别准确率。[1][2]

截至 2026 年 12 月 4 日，微软尚未公开模型权重、参数量或训练语料详情。已知的 OpenRouter 标价为每小时 0.10 美元，微软尚未公布通过 Azure Foundry 直接使用该模型的定价档位。[1][2]

## 常见问题

### MAI-Transcribe-2.5 支持多少种语言？

微软 AI 于 2026 年 12 月 1 日发布的模型卡注明支持 65 种语言，并具备自动语种识别功能。OpenRouter 页面注明支持 60 种语言。 [1][2]

### MAI-Transcribe-2.5 的准确率与 MAI-Transcribe-2 相比如何？

在微软 AI 的 21 语种基准测试中，MAI-Transcribe-2.5 的平均词错误率为 7.45%，较 MAI-Transcribe-2 的 9.50% 约低 22%。 [1]

### API 如何收费？如何启用说话人区分或关键词偏置？

OpenRouter 标价为每小时 0.10 美元，并通过 provider.options.azure 下的参数提供说话人区分、短语列表（最多 10,000 个词条），以及逐字转写（Verbatim）或清理式转写（Clean）选项。 [2]

### MAI-Transcribe-2.5 的权重或架构规格是否公开？

尚未公开。截至 2026 年 12 月 4 日，MAI-Transcribe-2.5 是通过 API 提供的专有模型，微软 AI 尚未披露其权重、参数量或训练数据集的构成。 [1][2]

## 可引用的句子

- 微软 AI 于 2026 年 12 月 1 日发布的模型卡称，MAI-Transcribe-2.5 支持 65 种语言，具备说话人区分、词级时间戳和最多 10,000 个词的关键词偏置功能。 [1]
- 在微软的 21 语种基准测试中，MAI-Transcribe-2.5 的平均词错误率为 7.45%，平均排名为 1.05。与 MAI-Transcribe-2 的 9.50% 相比，错误率约降低 22%。 [1]
- OpenRouter 于 2026 年 12 月 3 日上线 microsoft/mai-transcribe-2.5，标价为每小时 0.10 美元，注明支持 60 种语言。微软的模型卡注明支持 65 种语言。 [1][2]
- Hugging Face 和 Artificial Analysis 发布的独立 ASR 评估指南指出，词错误率和说话人区分准确率会随数据集和评估方法的不同而显著变化。 [4][5]

## 时间线

- 2026-12-01: 微软 AI 更新 MAI-Transcribe-2.5 模型卡，注明支持 65 种语言，平均词错误率为 7.45%。 [1]
- 2026-12-03: OpenRouter 上线 microsoft/mai-transcribe-2.5，标价为每小时 0.10 美元，并提供 Azure 供应商配置选项。 [2][3]

## 来源

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. 发布于 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (访问于 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. 发布于 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (访问于 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. 发布于 2026-12-03. https://openrouter.ai/microsoft/ (访问于 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. 发布于 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (访问于 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. 发布于 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (访问于 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. 发布于 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (访问于 2026-12-04; tier 2: academic or news)

## 引用本页

Mimirwiki. "MAI-Transcribe-2.5." 版本 b51834c0, 2026-12-04. https://mimirwiki.com/zh/wiki/mai-transcribe-2-5

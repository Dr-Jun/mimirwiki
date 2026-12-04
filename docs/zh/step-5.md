---
title: "Step 5"
subtitle: "阶跃星辰开发的多模态智能体推理语言模型，支持 100 万 token 的上下文窗口"
canonical_url: https://mimirwiki.com/zh/wiki/step-5
language: zh
page_class: entity
revision_sha256: 2bd7f9a0feb0de2dc2f19cb63f1117c2c5dcc264caf60d901f0c954dccd38a47
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/step-5.md
  txt: https://mimirwiki.com/zh/wiki/step-5.txt
  json: https://mimirwiki.com/zh/wiki/step-5.json
  jsonld: https://mimirwiki.com/zh/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5 是阶跃星辰面向编程、智能体工作流和长上下文分析的旗舰多模态推理模型。其 API 模型 ID 为 `step-5`，支持 100 万 token 的上下文窗口、最多 64K token 的输出，以及文本、图像和视频输入。每 100 万 token 的输入费用为 1.00 美元（缓存命中时为 0.10 美元），输出费用为 2.70 美元。在 Artificial Analysis 评测中，正式版的智能指数和输出速度分别为 40 分和 112 token/秒，预览版分别为 29 分和 78 token/秒。

Step 5 是中国人工智能公司阶跃星辰（StepFun）开发的旗舰多模态语言模型，具备推理和智能体能力，面向软件工程、知识工作、网页设计、科学推理和工具驱动的工作流。该模型通过阶跃星辰的 API 提供，模型 ID 为 `step-5`，支持 100 万 token 的上下文窗口，最多可输出 64K token，并接受文本、图像和视频输入。官方定价按每 100 万 token 计算，缓存未命中的输入为 1.00 美元，缓存命中的输入为 0.10 美元，输出为 2.70 美元。Step 5 Preview 于 2026 年 9 月发布。截至 2026 年 12 月 3 日，独立评测平台 Artificial Analysis 的结果显示，Step 5 正式版的基准测试得分和输出速度均高于预览版。

**别名:** step-5, 阶跃星辰 Step 5, Step 5 Preview

## 关键事实

- **开发者:** 阶跃星辰 [2]
- **上下文与输出:** 上下文 100 万 token，最多输出 64K token (截至 2026-12-03) [2]
- **API 定价（每 100 万 token）:** 输入 1.00 美元（缓存命中时为 0.10 美元），输出 2.70 美元 (截至 2026-12-03) [3]
- **Artificial Analysis:** 40 分（预览版为 29 分） (截至 2026-12-03) [5]

## 事实摘要

- **开发者:** 阶跃星辰 [2]
- **模型 ID:** step-5 [2]
- **输入模态:** 文本、图像、视频 [2]
- **输出模态:** 文本 [2]
- **上下文窗口:** 100 万 token (截至 2026-12-03) [2]
- **最大输出 token 数:** 64K token (截至 2026-12-03) [2]
- **API 输入与输出价格:** 每 100 万 token 分别为 1.00 美元和 2.70 美元 (截至 2026-12-03) [3]
- **预览版架构:** 92 个模块，门控滑动窗口注意力（Gated SWA）与稀疏分组查询注意力（Sparse GQA） [7]

## Step 5 的技术规格与多模态输入限制

Step 5（`step-5`）是阶跃星辰的旗舰模型，适用于智能体任务、软件工程、网页设计、3D 场景、交互式原型、科学推理、网络安全和人工智能研究。[1][2] 根据阶跃星辰的开发者文档，Step 5 支持 100 万 token 的上下文窗口，最多可输出 64K token，接受文本、图像和视频输入，并以文本形式输出。[2]

对于图像输入，Step 5 每次请求最多接受 60 张图像，可通过 URL 或 Base64 提供，支持 JPG/JPEG、PNG、WebP 和静态 GIF 格式，细节级别可设为 `low` 或 `high`。[2] 对于视频输入，API 支持通过 URL、Base64 或 Files API 的 `stepfile://` 引用提供 MP4、QuickTime 或 Matroska 文件。通过 URL 输入时，仅限一个小于 128 MB 的 MP4 文件，建议时长不超过 5 分钟。[2] 阶跃星辰还在平台实践指南中提供了专门针对 Step 5 的推理使用指南。[4]

## Step 5 Preview 技术文档中的架构说明

阶跃星辰团队在介绍 Step 5 Preview 的技术博客中，详细说明了针对长程、频繁调用工具的智能体执行轨迹所做的架构选择。[7] Step 5 Preview 采用由 92 个 Transformer 模块组成的窄而深的架构，交错布置门控滑动窗口注意力（Gated Sliding Window Attention，SWA）与采用稀疏分组查询注意力（Sparse Grouped-Query Attention，Sparse GQA）的稀疏全局注意力层，以支持高效的长上下文训练和推理。[7]

阶跃星辰还介绍了一套以专家制定的原则为指导、面向智能体的数据构建体系，以及针对长轨迹采样（rollout）难题的强化学习改进，涉及训练与推理不一致、轨迹采样效率、上下文管理和信用分配。[7]

## API 定价与提示词缓存计费

根据截至 2026 年 12 月 3 日的阶跃星辰官方定价文档，`step-5` 和 `step-5-preview` 的定价相同：每 100 万个缓存未命中的输入 token 收费 1.00 美元，每 100 万个缓存命中的输入 token 收费 0.10 美元（较未命中费率低 90%），每 100 万个输出 token 收费 2.70 美元。[3][5]

阶跃星辰指出，对于 `step-5` 和 `step-5-preview`，缓存未命中的输入费率包含将新内容写入提示词缓存的费用。模型推理过程和最终答案产生的 token 均按输出计费。图像输入按 token 计费，默认每张图像计为 169 个 token，启用 `detail` 后则根据图像尺寸调整。[3]

## Artificial Analysis 对 Step 5 与 Step 5 Preview 的评测比较

独立基准评测平台 Artificial Analysis 分别在不同页面评测了 Step 5 正式版和于 2026 年 9 月发布、现已弃用的 Step 5 Preview。[5][6] 截至 2026 年 12 月 3 日，Step 5 在 Artificial Analysis 智能指数（Intelligence Index）中获得 40 分，预览版为 29 分。输出速度从每秒 78 个 token 提升至 112 个 token，生成首个答案 token 的时间从 51.31 秒缩短至 27.67 秒，平均任务耗时从 24.1 分钟缩短至 7.9 分钟，平均评测成本从每项任务 3.94 美元降至 1.48 美元。整套评测共输出 7980 万个 token，预览版为 1.29 亿个。[5][6]

阶跃星辰的 API 服务与可下载模型权重的发布是两回事。Artificial Analysis 将 Step 5 Preview 列为 2026 年 9 月发布的开放权重模型。截至 2026 年 12 月 3 日，Step 5 正式版可下载权重文件何时完成、适用何种许可条款，以及长期外部评测情况，仍有待确认。[2][5][6]

## 常见问题

### Step 5 的上下文窗口和输出上限是多少？支持哪些模态？

Step 5（`step-5`）支持 100 万 token 的上下文窗口，最多可输出 64K token，接受文本、图像（每次请求最多 60 张）和视频输入，并以文本形式输出。 [2]

### Step 5 的 API 如何收费？

截至 2026 年 12 月 3 日，阶跃星辰公布的 Step 5 定价为：每 100 万个缓存未命中的输入 token 收费 1.00 美元，每 100 万个缓存命中的输入 token 收费 0.10 美元，每 100 万个输出 token 收费 2.70 美元。推理 token 计入输出费用。 [3]

### 在 Artificial Analysis 的评测中，Step 5 正式版与 Step 5 Preview 相比表现如何？

截至 2026 年 12 月 3 日，Artificial Analysis 报告称，Step 5 的智能指数为 40 分，输出速度为 112 token/秒，平均每项任务成本为 1.48 美元。2026 年 9 月发布且现已弃用的 Step 5 Preview 对应指标分别为 29 分、78 token/秒和 3.94 美元。 [5][6]

### API 已开放是否意味着 Step 5 的可下载模型权重已经定稿？

API 上线与公开发布模型权重是两个独立事项。截至 2026 年 12 月 3 日，Step 5 已在阶跃星辰的 API 上线，所查阅的文档尚未确认正式版可下载权重的最终公开发布时间和发布条件。 [2][6]

## 可引用的句子

- Step 5（`step-5`）是阶跃星辰的旗舰多模态推理模型，支持 100 万 token 的上下文窗口，最多可输出 64K token，并接受文本、图像和视频输入。 [2]
- Step 5 每次请求最多接受 60 张图像，并支持通过 URL、Base64 或 Files API 引用提供 MP4、QuickTime 或 Matroska 格式的视频输入。 [2]
- 截至 2026 年 12 月 3 日，阶跃星辰对 `step-5` 的定价为：每 100 万个缓存未命中的输入 token 收费 1.00 美元，每 100 万个缓存命中的输入 token 收费 0.10 美元，每 100 万个输出 token 收费 2.70 美元。 [3]
- 阶跃星辰关于 Step 5 Preview 的技术报告描述了一种由 92 个 Transformer 模块组成的架构，其中门控滑动窗口注意力与采用稀疏分组查询注意力（Sparse GQA）的稀疏全局注意力层交错布置。 [7]
- 截至 2026 年 12 月 3 日，在 Artificial Analysis 的评测中，Step 5 的智能指数为 40 分，输出速度为 112 token/秒，平均每项任务成本为 1.48 美元。 [5]
- 与 2026 年 9 月发布、现已弃用的 Step 5 Preview（智能指数 29 分、输出速度 78 token/秒、平均每项任务耗时 24.1 分钟）相比，Step 5 将平均任务耗时缩短至 7.9 分钟，输出总量从 1.29 亿个 token 降至 7980 万个。 [5][6]

## 时间线

- 2026-09: 阶跃星辰发布 Step 5 Preview，采用由 92 个模块组成的架构，结合门控滑动窗口注意力和稀疏分组查询注意力（Sparse GQA）。 [6][7]
- 2026-12: 阶跃星辰在其平台上线 Step 5（`step-5`）正式版，支持 100 万 token 的多模态上下文，Artificial Analysis 的基准评测结果随之更新。 [1][2][5]

## 来源

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (访问于 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (访问于 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (访问于 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (访问于 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (访问于 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (访问于 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (访问于 2026-12-03; tier 3: official site)

## 引用本页

Mimirwiki. "Step 5." 版本 2bd7f9a0, 2026-12-03. https://mimirwiki.com/zh/wiki/step-5

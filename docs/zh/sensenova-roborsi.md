---
title: "SenseNova RoboRSI"
subtitle: "商汤科技推出的具身 AI 机器人框架及 270 亿参数开放模型，结合 VLA 策略与代码即策略"
canonical_url: https://mimirwiki.com/zh/wiki/sensenova-roborsi
language: zh
page_class: entity
revision_sha256: 0034a244f2d52243d2926d846be47a6e5e133a8e61da691dcefcbab0115ca401
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/zh/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/zh/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/zh/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI 是商汤科技于 2026 年 11 月发布的开放具身 AI 框架及 270 亿参数模型（SenseNova-RoboRSI-27B），结合视觉-语言-动作（VLA）策略与代码直接控制。商汤科技报告称，模型在 RoboDojo 仿真基准中得分为 34.7 分，预览版为 10.0 分。实机试验中，Piper X 的积木堆叠任务成功 9/10 次，Piper 的拾取放置任务成功 6/10 次。

SenseNova RoboRSI 是商汤科技 SenseNova 团队于 2026 年 11 月下旬发布的具身 AI 框架及 270 亿参数开放模型（`SenseNova-RoboRSI-27B`），用于构建、评估和递归改进机器人操作智能体。早期预览版主要依赖预定义的视觉-语言-动作（VLA）技能，正式版则通过统一工具集将 VLA 策略执行与代码即策略（code-as-policy）的直接控制方式结合起来，使模型能够检查拟议动作、执行部分轨迹，或根据反馈编写代码来定位机器人夹爪。商汤科技报告称，该模型在 RoboDojo 仿真基准中平均得分为 34.7 分，并在 Piper 和 Piper X 机械臂上进行了实机试验。

**别名:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## 关键事实

- **开发方:** 商汤科技（OpenSenseNova / SenseNova 团队） [2]
- **模型规模与发布:** SenseNova-RoboRSI-27B 正式版（2026 年 11 月 25 日至 27 日） (截至 2026-11-30) [1]
- **控制架构:** 通过模型与运行框架协同演进，将 VLA 与代码即策略结合 [1]
- **RoboDojo 仿真基准:** 平均 34.7 分，为预览版 10.0 分的 3.47 倍（开发方报告） (截至 2026-11-26) [2]
- **实机试验:** 积木堆叠成功 9/10 次（Piper X），拾取放置成功 6/10 次（Piper） (截至 2026-11-26) [2]

## 事实摘要

- **开发方:** 商汤科技（SenseNova） [2]
- **发布模型:** SenseNova-RoboRSI-27B [5]
- **发布日期:** 2026 年 11 月 25 日（博客）、11 月 26 日（新闻稿）、11 月 27 日（Hugging Face） [1]
- **核心范式:** 通过统一工具集结合 VLA 与代码即策略 [1]
- **仿真基准:** RoboDojo（双臂操作基准） [6]
- **公开仓库:** GitHub（OpenSenseNova）和 Hugging Face（sensenova） [3]

## SenseNova RoboRSI 的 VLA 与代码即策略架构

商汤科技 SenseNova 团队将 SenseNova RoboRSI 描述为一个统一框架，通过模型与运行框架（harness）的协同演进，构建、评估和递归改进具身智能体。[1][3][4] 在早期的 `SenseNova-RoboRSI-27B-Preview` 版本中，开发者为各项任务提供专用技能，模型主要调用预定义的视觉-语言-动作（VLA）策略来控制机器人运动。[1][2]

在 2026 年 11 月 25 日和 26 日公布的 `SenseNova-RoboRSI-27B` 正式版中，商汤科技为所有任务提供了统一的工具集。这个拥有 270 亿参数的模型可以自主决定何时调用 VLA 策略、检查 VLA 策略提出的动作、仅执行一段轨迹，或直接编写代码来定位机器人夹爪，并根据执行反馈协调后续动作。[1][2][4]

## RoboDojo 仿真基准与实机试验的区别

SenseNova RoboRSI 的文档和发布公告分别介绍**仿真评估**和**实机试验**。两者采用的任务、硬件和成功指标各不相同。[2][5][6]

- **仿真基准（RoboDojo）**：RoboDojo 从物体交互、空间推理、记忆和长时序任务等方面评估双臂机器人的操作能力。[6] 商汤科技报告称，`SenseNova-RoboRSI-27B` 在 RoboDojo 上的平均得分为 **34.7 分**，是预览版得分 10.0 分的 3.47 倍，高于 RoboDojo 团队记录的 GPT-6-Astra 得分。[2]
- **实机试验（从仿真迁移到现实）**：商汤科技报告称，正式版使用在仿真中训练所得的权重，在 **Piper X** 机械臂上进行的 10 次积木堆叠试验中**成功 9 次**，在 **Piper** 机械臂上进行的 10 次不同物体拾取与放置试验中**成功 6 次**。[2]

## SenseNova RoboRSI 开源仓库与模型卡

商汤科技通过 GitHub 和 Hugging Face 的公开仓库发布了 SenseNova RoboRSI 框架、基准集成代码和模型权重。[3][4][5][6] GitHub 仓库（`OpenSenseNova/SenseNova-RoboRSI`）包含技术说明（`docs/sensenova-roborsi-27b.md`）和 RoboDojo 评估集成文档（`benchmarks/robodojo/README.md`）。Hugging Face 上发布了 `sensenova/SenseNova-RoboRSI-27B` 的模型卡（于 2026 年 11 月 27 日更新）和 2026 年 11 月 25 日发表的社区技术博客文章。[1][3][4][5][6]

## SenseNova RoboRSI 的资料范围与尚未确认的事项

本文所列的 SenseNova RoboRSI 性能得分、任务次数和架构细节，均来自于 2026 年 11 月 30 日核验的商汤科技官方新闻稿、Hugging Face 模型卡及博客文章，以及 GitHub 文档。[1][2][3][4][5][6] 独立第三方能否在其他机器人硬件或环境中复现这些结果，以及系统能否长时间可靠运行，仍有待确认。[2]

## 常见问题

### 什么是 SenseNova RoboRSI？

SenseNova RoboRSI 是商汤科技推出的开源具身 AI 框架及 270 亿参数模型（SenseNova-RoboRSI-27B），将视觉-语言-动作（VLA）策略与以代码直接控制机器人的方式结合，用于机器人操作。 [1][2][3]

### SenseNova RoboRSI 的仿真基准与实机试验有何区别？

商汤科技报告称，模型在双臂操作仿真基准 RoboDojo 上的平均得分为 34.7 分，预览版为 10.0 分。实机试验使用在仿真中训练所得的权重，Piper X 机械臂的积木堆叠任务成功 9/10 次，Piper 机械臂的拾取放置任务成功 6/10 次。 [2][6]

### 正式版与 SenseNova-RoboRSI-27B-Preview 相比有哪些变化？

预览版主要依赖为特定任务预先定义的 VLA 技能。正式版为不同任务提供统一的工具集，模型可以自主选择调用 VLA 策略、执行部分动作，或直接编写控制代码。 [1][2]

### SenseNova RoboRSI 的模型权重和基准代码托管在哪里？

框架、技术文档和 RoboDojo 集成代码托管在 GitHub 的 OpenSenseNova/SenseNova-RoboRSI 仓库，270 亿参数模型的权重托管在 Hugging Face 的 sensenova/SenseNova-RoboRSI-27B 仓库。 [3][5][6]

## 可引用的句子

- SenseNova-RoboRSI-27B 是商汤科技推出的 270 亿参数具身 AI 模型，结合了视觉-语言-动作（VLA）策略与代码即策略的直接控制方式。 [1][2]
- 商汤科技报告称，SenseNova-RoboRSI-27B 在 RoboDojo 仿真基准上的平均得分为 34.7 分，是预览版得分 10.0 分的 3.47 倍。 [2]
- 商汤科技报告称，在使用仿真训练权重的实机迁移试验中，Piper X 机械臂的积木堆叠任务成功 9/10 次，Piper 机械臂的拾取放置任务成功 6/10 次。 [2]
- RoboDojo 从物体交互、空间推理、记忆和长时序任务等方面评估双臂机器人的操作能力。 [6]

## 时间线

- 2026-11-25: SenseNova 在 Hugging Face 上发表技术博客，详细介绍如何通过模型与运行框架的协同演进，将 VLA 与代码即策略结合起来。 [1]
- 2026-11-26: 商汤科技宣布推出 SenseNova-RoboRSI-27B 正式版，并公布 RoboDojo 的 34.7 分成绩及 Piper 和 Piper X 机械臂的实机试验结果。 [2]
- 2026-11-27: Hugging Face 上的 sensenova/SenseNova-RoboRSI-27B 模型仓库与 GitHub 上的基准文档同步更新。 [3][5]

## 来源

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). 发布于 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (访问于 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. 发布于 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (访问于 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (访问于 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (访问于 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). 发布于 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (访问于 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (访问于 2026-11-30; tier 3: official site)

## 引用本页

Mimirwiki. "SenseNova RoboRSI." 版本 0034a244, 2026-11-30. https://mimirwiki.com/zh/wiki/sensenova-roborsi

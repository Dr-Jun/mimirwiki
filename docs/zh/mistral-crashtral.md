---
title: "Mistral Crash Dynamics（Crashtral）"
subtitle: "Mistral AI 开发的面向整车正面碰撞仿真的物理基础模型"
canonical_url: https://mimirwiki.com/zh/wiki/mistral-crashtral
language: zh
page_class: entity
revision_sha256: d7888adffce0a714243d1c01044710bca8a0933c151e8bb52e01a51418e1d435
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/zh/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/zh/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/zh/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics（Crashtral）

> Mistral Crash Dynamics 又称 Crashtral，是 Mistral AI 的首个物理基础模型，与 Timestral 和 Clipstral 同属面向专门用途的 Forged 模型系列。该模型于 2026 年 12 月 3 日以早期预览版形式公布，配套论文见 arXiv（2612.04257v1）。它可在数秒内预测正面碰撞中整车结构随时间的变形过程，并将学到的碰撞规律推广至不同车型。模型权重计划于 2027 年 1 月在 Hugging Face 公开发布。

Mistral Crash Dynamics（Crashtral）是 Mistral AI 的首个物理基础模型，用于预测正面碰撞仿真中的整车结构变形。

**别名:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## 关键事实

- **开发者:** Mistral AI [2]
- **模型系列:** Mistral Forged 模型 [2]
- **公布日期:** 2026 年 12 月 3 日（早期预览） [2]
- **研究论文:** arXiv:2612.04257v1（2026 年 12 月 2 日） [5]
- **架构:** Armadillo 多尺度 Transformer [5]
- **权重公开发布:** 计划于 2027 年 1 月在 Hugging Face 发布 [2]

## 事实摘要

- **类别:** 物理基础模型 [2]
- **所列参数规模:** 15 亿参数（预览版条目） [3]
- **主要任务:** 预测整车正面碰撞中的结构变形 [2]
- **训练数据:** 有限元分析（FEA）碰撞仿真数据 [5]
- **适配效率:** 适配新车型所需的仿真次数降至原来的 1/6.8 至 1/27 [5]
- **认证状态:** 研究与工程预览版，不属于法规试验 [6]

## 概述及 Forged 模型系列

Mistral Crash Dynamics（Crashtral）是 Mistral AI 的首个物理基础模型，于 2026 年 12 月 3 日推出，与 Timestral 和 Clipstral 同属该公司面向专门用途的 Forged 模型系列。[1][2] Mistral AI 将该模型定位于汽车和工业工程团队，面向那些需要借助主权人工智能系统模拟实体产品的物理行为、同时保护知识产权的团队。[2]

Crashtral 以早期预览版形式公布，模型追踪目录列出的参数量为 15 亿。它能在数秒内预测正面碰撞过程中整车结构如何随时间变形，而传统求解器通常需要运行数小时。[2][3][4] Mistral AI 表示，模型权重将于 2027 年 1 月在 Hugging Face 公开发布。[2]

## Armadillo 架构与有限元仿真中的泛化能力

在技术论文《Crashtral：用于整车碰撞仿真的基础模型》（Crashtral: A Foundation Model for Full-Vehicle Crash Simulation，arXiv:2612.04257v1，2026 年 12 月 2 日发布）中，Mistral 的研究人员详细介绍了 Armadillo 架构。这是一种多尺度 Transformer，以从车辆网格单元、零部件和连接件中提取并编码为词元（token）的测地线分块为输入。[5]

该模型以一批整车有限元分析（FEA）碰撞仿真数据为训练基础，在不同车辆几何结构上表现出尺度定律，并能将学到的碰撞规律推广到训练中未见过的车辆。[2][5] 据论文报告，通过微调 Crashtral 适配新车型设计时，所需的仿真次数可降至原来的 1/6.8 至 1/27。该模型还支持碰撞脉冲和乘员舱侵入量等耐撞性研究指标。[5]

## 与实车碰撞试验的关系及待明确事项

Crashtral 面向早期工程仿真，实际车辆的安全评级与法规合规性仍以标准化的实车碰撞试验为依据，例如美国公路安全保险协会（Insurance Institute for Highway Safety，IIHS）等机构开展的正面碰撞和中等重叠率碰撞评估。[6][7] IIHS 的试验规程是正面碰撞试验的背景参考，不构成对 Crashtral 的官方验证或认证。[6][7]

截至 2026 年 12 月 4 日，Crashtral 的开放权重、具体软件许可证、商业使用条款及独立第三方工程基准测试结果均尚未公布。[2][3]

## 企业应用背景与 2027 年 1 月权重公开发布计划

Mistral AI 将 Crashtral 与其 Mistral Forge 企业计划联系起来，并指出，2026 年有十家来自汽车、航空航天、半导体和制造业的领先企业与 Mistral 合作，将主权人工智能用于工程领域，其中包括欧洲十大工业企业中的五家。[1][2]

Mistral 计划于 2027 年 1 月在 Hugging Face 公开发布模型权重，旨在让工程团队能够使用专有的车辆几何结构测试和微调整车碰撞仿真模型，无需向外部云服务披露内部的计算机辅助设计（CAD）或有限元分析（FEA）数据集。[2]

## 常见问题

### Mistral Crash Dynamics（Crashtral）有什么用途？

Crashtral 是一种使用有限元分析（FEA）碰撞仿真数据训练的物理基础模型，可在数秒内预测正面碰撞中整车结构随时间的变形过程。 [2][5]

### Crashtral 的模型权重何时公开？

Mistral AI 于 2026 年 12 月 3 日宣布，Crashtral 处于早期预览阶段，模型权重将于 2027 年 1 月在 Hugging Face 公开发布。 [2]

### Crashtral 能取代 IIHS 安全评级所依据的实车碰撞试验吗？

不能。Crashtral 是一款旨在加快车辆设计流程的工程仿真预览版。IIHS 正面碰撞评估等标准化实车碰撞试验仍是实际车辆安全评级的基准。 [6][7]

### Crashtral 采用什么神经网络架构？

据 arXiv:2612.04257v1，Crashtral 采用 Armadillo 架构。这是一种多尺度 Transformer，以从车辆网格单元、零部件和连接件中提取并编码为词元的测地线分块为输入。 [5]

## 可引用的句子

- Mistral AI 于 2026 年 12 月 3 日公布 Mistral Crash Dynamics（Crashtral），将其列为 Forged 模型系列中的首个物理基础模型，并计划于 2027 年 1 月在 Hugging Face 公开发布权重。 [1][2][4]
- Crashtral 采用处理测地线分块的 Armadillo 多尺度 Transformer 架构，并使用有限元分析碰撞仿真数据训练。通过微调适配新车型时，所需仿真次数可降至原来的 1/6.8 至 1/27。 [5]
- 截至 2026 年 12 月 4 日，Crashtral 仍处于早期预览阶段，开放权重和最终许可条款尚未公布，也未获认证可替代 IIHS 正面碰撞评估等实车安全试验。 [2][3][6][7]
- Mistral AI 表示，2026 年，汽车、航空航天、半导体和制造业的十家领先企业与 Mistral 合作，将主权人工智能用于工程领域。 [2]

## 时间线

- 2026-12-02: Mistral 的研究人员在 arXiv 发布《Crashtral：用于整车碰撞仿真的基础模型》（Crashtral: A Foundation Model for Full-Vehicle Crash Simulation，2612.04257v1）。 [5]
- 2026-12-03: Mistral AI 公布 Forged 模型系列中的 Mistral Crash Dynamics（Crashtral）早期预览版。 [1][2]
- 2027-01: Crashtral 的模型权重计划在 Hugging Face 公开发布。 [2]

## 来源

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. 发布于 2026-12-03. https://mistral.ai/products/forge/ (访问于 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. 发布于 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (访问于 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. 发布于 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (访问于 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). 发布于 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (访问于 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. 发布于 2026-12-02. https://arxiv.org/html/2612.04257v1 (访问于 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). 发布于 2026-01-01. https://www.iihs.org/ratings/about-our-tests (访问于 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). 发布于 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (访问于 2026-12-04; tier 2: academic or news)

## 引用本页

Mimirwiki. "Mistral Crash Dynamics（Crashtral）." 版本 d7888adf, 2026-12-04. https://mimirwiki.com/zh/wiki/mistral-crashtral

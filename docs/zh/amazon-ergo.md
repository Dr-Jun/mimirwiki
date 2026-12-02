---
title: "Amazon Ergo"
subtitle: "Amazon Frontier Model Research 面向编程和企业智能体开发的开放权重混合专家语言模型"
canonical_url: https://mimirwiki.com/zh/wiki/amazon-ergo
language: zh
page_class: entity
revision_sha256: 409374740d19f76ad1a288d5ea64f74184bb4aa6acda99943549df17a9fab853
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/zh/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/zh/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/zh/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Amazon Ergo 于 2026 年 12 月 1 日发布，是亚马逊首个自主研发的开放权重模型，总参数量为 1.1 万亿，每个 token 的激活参数量为 550 亿。它支持 100 万 token 的上下文窗口和最多 131,072 个输出 token。模型权重依据 Amazon Ergo Open-Weights License 在 Hugging Face 上提供下载，AWS 在 Amazon Bedrock 上提供托管服务，Global CRIS Standard 层级的定价为每百万输入 token 1.00 美元、每百万输出 token 3.00 美元。SGLang 和 Miles 也在发布当天同步推出了 Day-0 运行时和后训练支持。

Amazon Ergo（Amazon Ergo-1.0）是由 Amazon Frontier Model Research（FMR）开发的开放权重混合专家（MoE）语言模型，面向软件工程和多步骤企业智能体工作流。

**别名:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo, 亚马逊 Ergo

## 关键事实

- **开发方:** Amazon Frontier Model Research (FMR) [1]
- **发布日期:** 2026 年 12 月 1 日 [1]
- **架构:** MoE Transformer（总参数 1.1 万亿，每 token 激活 550 亿） [2]
- **上下文与输出:** 100 万 token 上下文；最大输出 128K（131,072）token [3]
- **Bedrock 定价:** 每百万 token 输入 1.00 美元 / 输出 3.00 美元（Global CRIS） [3]

## 事实摘要

- **模型名称:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **开发方:** Amazon Frontier Model Research (FMR) [1]
- **发布日期:** 2026 年 12 月 1 日 [1]
- **模型类型:** 开放权重文本输入输出 MoE Transformer [3]
- **总参数量:** 1.1 万亿 [2]
- **激活参数量:** 每个 token 550 亿（256 个路由专家选前 8 + 1 个共享专家） [2]
- **上下文窗口:** 1,000,000 token [3]
- **最大输出 token 数:** 131,072 token（128K） [3]
- **许可证:** Amazon Ergo Open-Weights License（2026 年 12 月 1 日生效） [4]
- **知识截止日期:** 2026 年 5 月（AWS 卡片）/ 2026 年 6 月（Hugging Face 卡片） [3]

## Amazon Ergo 概述与 2026 年 12 月发布情况

Amazon Ergo（在 Amazon Bedrock 上正式列名为 Amazon Ergo-1.0）由 Amazon Frontier Model Research（FMR）于 2026 年 12 月 1 日在 AWS re:Invent 大会期间发布。TechCrunch 报道称，Ergo 是亚马逊首个内部研发的开放权重 AI 模型，专为长周期软件工程和企业智能体工作流设计。[1][7]

与仅提供专有闭源服务的发布不同，亚马逊在 Hugging Face 的 Amazon-FMR/Ergo 仓库中以 MXFP4、MXFP8 和 BF16 精度发布了模型权重，同时在 Amazon Bedrock 上线了托管推理服务。同一天，SGLang 和 Miles 团队宣布与 Amazon FMR 和 NVIDIA 合作，在 NVIDIA Vera Rubin、GB300、B300 和 B200 硬件上提供 Day-0 推理服务支持以及 Day-0 强化学习后训练支持。[2][3][6]

## Amazon Ergo 架构与技术规格

Amazon Ergo 采用稀疏混合专家（MoE）Transformer 架构，总参数量为 1.1 万亿，其中每个 token 激活 550 亿参数。根据 Hugging Face 模型卡片和 SGLang 技术博客，每一层包含 256 个路由专家（每个 token 激活 8 个）和 1 个共享专家，并结合了混合滑动窗口注意力与全局注意力机制。[2][6]

Amazon Ergo 是一款文本输入、文本输出的模型，支持 100 万 token 的输入上下文窗口和最多 128K（131,072）个输出 token。AWS 文档列出的主要应用场景包括软件工程（功能实现、重构、迁移和 DevOps 自动化）以及发票处理、客服分流等专业工作流，并兼容 Claude Code（通过 LiteLLM 代理）、Codex、Kiro 和 OpenCode 等编程工具框架。[3][5]

亚马逊官方渠道文档中关于模型知识截止日期存在轻微差异：AWS Bedrock 模型卡片标注为 2026 年 5 月，而 Hugging Face 的 Amazon-FMR/Ergo 模型卡片标注为 2026 年 6 月。截至 2026 年 12 月 2 日，两个来源均未对这一差异作出说明。[2][3]

## Amazon Ergo 公布的基准测试、速度与定价

在发布公告中，Amazon FMR 报告称 Amazon Ergo 在其评估的七项编程基准测试中位居美国开放权重模型第一，并在所有对比的开放权重模型中排名第一或第二。在 DeepSWE（pass@1）上，亚马逊报告 Ergo 得分为 74.2（仅次于 77.9 分的 Kimi K3.1 Pro）；在独立运行的 AutomationBench-AA 排行榜上，亚马逊报告其得分为 70.0。[1]

在 Amazon Bedrock 上，AWS 表示 Amazon Ergo-1.0 在 AWS Trainium3 基础设施上的输出速度超过每秒 400 个 token，AWS 芯片副总裁 Ron Diamant 向 TechCrunch 透露，加速模式（turbo mode）可达到每秒 2,000 个输出 token 以上（每秒 2,200 个输出 token）。此外，SGLang 报告称在 SemiAnalysis AgentX 编程智能体轨迹测试中，使用 MXFP4 权重在 NVIDIA Vera Rubin 上单卡速度最高可达每秒 76,115 个 token，在 GB300 上达到单卡每秒 43,874 个 token。[3][6][7]

Bedrock 按需计费定价为 Global CRIS Standard 层级每百万输入 token 1.00 美元、每百万输出 token 3.00 美元（US CRIS 为输入 1.10 美元、输出 3.30 美元），Standard、Flex 和 Batch 层级采用相同费率。这些数字反映的是托管 Bedrock 费率和基准测试条件，并不代表自托管部署的已验证总拥有成本或独立评测下的全面企业领先优势。[3]

## Amazon Ergo 许可协议、隐私与负责任 AI

Amazon Ergo 依据于 2026 年 12 月 1 日生效的 Amazon Ergo Open-Weights License 分发。该协议免费授予使用、运行、部署、修改、微调、分发、再许可及销售模型副本的权限，前提是保留许可声明并遵守随附的 Exhibit A 可接受使用政策（Acceptable Use Policy）。[4]

该许可证包含针对托管推理服务提供商的商业门槛条款：如果被许可方或其关联方运营模型即服务（Model as a Service）业务（向第三方提供 API 或托管端点访问），且在任何连续 12 个月内的总收入超过 2,000 万美元，则必须与亚马逊另行签订书面协议。内部使用、研究以及使用 Ergo 驱动被许可方自身产品内的功能均不受该条款限制。[4]

根据 AWS Bedrock 模型卡片及 Amazon Ergo 1.0 的 AWS Responsible AI Service Card，托管 Bedrock 部署遵循零数据保留（ZDR）和零运维人员访问（ZOA）机制，不会存储客户提示词或输出结果，也不会将其用于模型训练。AWS 指出，当组织自行托管下载的 Hugging Face 权重或通过 SageMaker AI 部署定制变体时，并非所有服务卡保护措施都会适用，运营责任将转移至部署方组织。[3][5]

## 常见问题

### Amazon Ergo 是完全开源的吗？

Amazon Ergo 是依据 Amazon Ergo Open-Weights License 发布的开放权重模型，而非经 OSI 批准的开源许可证。它允许免费使用、修改、分发和商业部署，但要求遵守可接受使用政策，且年总收入超过 2,000 万美元的模型即服务提供商需另行签订书面协议。 [4]

### Amazon Ergo 的参数规模和支持的上下文长度是多少？

Amazon Ergo 是一款混合专家 Transformer 模型，总参数量为 1.1 万亿，每个 token 激活 550 亿参数（每层 256 个路由专家中激活 8 个，另加 1 个共享专家）。它支持 100 万 token 的上下文窗口和最多 131,072 个输出 token。 [2][3]

### Amazon Ergo 在 Amazon Bedrock 上的定价是多少？

在 Amazon Bedrock 上，Amazon Ergo-1.0 在 Global CRIS Standard 层级的定价为每百万输入 token 1.00 美元、每百万输出 token 3.00 美元；在 US CRIS Standard 层级为输入 1.10 美元、输出 3.30 美元。自托管成本则取决于用户自身的硬件与推理服务栈。 [3]

### 为什么亚马逊文档中列出了两个不同的 Amazon Ergo 知识截止日期？

AWS Bedrock 模型卡片列出的知识截止日期为 2026 年 5 月，而 Hugging Face 的 Amazon-FMR/Ergo 模型卡片列出的日期为 2026 年 6 月。截至 2026 年 12 月 2 日，亚马逊尚未公开解释这一个月的差异。 [2][3]

## 可引用的句子

- Amazon Frontier Model Research 于 2026 年 12 月 1 日发布 Amazon Ergo，在 Hugging Face 公开开放权重并在 Amazon Bedrock 上线托管服务。 [1][2][3]
- Amazon Ergo 采用总参数 1.1 万亿、激活参数 550 亿的 MoE 架构，支持 100 万 token 上下文和最多 131,072 个输出 token。 [2][3][6]
- Amazon Bedrock 为 Amazon Ergo-1.0 列出的定价为每百万输入 token 1.00 美元和每百万输出 token 3.00 美元（Global CRIS），并提供零数据保留（ZDR）和零运维人员访问（ZOA）。 [3][5]
- Amazon Ergo Open-Weights License 允许商业使用和分发，但要求 12 个月总收入超过 2,000 万美元的模型即服务提供商另行签订书面协议。 [4]
- SGLang 和 Miles 于 2026 年 12 月 1 日推出了针对 NVIDIA Vera Rubin 和 Blackwell GPU 的 Amazon Ergo Day-0 推理服务与强化学习后训练支持。 [6]
- AWS Bedrock 文档列出 Amazon Ergo-1.0 的知识截止日期为 2026 年 5 月，而 Hugging Face 模型卡片列出的日期为 2026 年 6 月。 [3][2]

## 时间线

- 2026-12-01: Amazon Frontier Model Research 发布 Amazon Ergo（Ergo-1.0），在 Hugging Face 公布开放权重、在 Amazon Bedrock 启动托管推理服务，并实施 Amazon Ergo Open-Weights License。 [1][2][3][4]
- 2026-12-01: SGLang 和 Miles 团队宣布在 NVIDIA Vera Rubin、GB300、B300 和 B200 GPU 上推出针对 Amazon Ergo 的 Day-0 推理服务与强化学习后训练支持。 [6]

## 来源

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/amazon-ergo (访问于 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. 发布于 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (访问于 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. 发布于 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (访问于 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. 发布于 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (访问于 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. 发布于 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (访问于 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. 发布于 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (访问于 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. 发布于 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (访问于 2026-12-02; tier 2: academic or news)

## 引用本页

Mimirwiki. "Amazon Ergo." 版本 40937474, 2026-12-02. https://mimirwiki.com/zh/wiki/amazon-ergo

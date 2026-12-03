---
title: "AWS AI Factories"
subtitle: "部署在客户数据中心内、由 AWS 管理的专用 AI 基础设施"
canonical_url: https://mimirwiki.com/zh/wiki/aws-ai-factories
language: zh
page_class: entity
revision_sha256: 912f9b072e6fb85f42e5deddfaca95cc428657bf2c2a0dced0f99e2b91ad421a
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/zh/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/zh/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/zh/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories 在客户数据中心内部署由 AWS 全托管的专用 AI 硬件和服务。客户提供场地、电力和冷却设施，AWS 负责运行 Trainium 和 NVIDIA GPU 集群、网络及 Amazon Bedrock。2026 年 12 月 2 日起，该服务通过 Amazon Bedrock 支持在本地运行 Anthropic Claude 和 OpenAI 模型。

AWS AI Factories 是亚马逊云科技（Amazon Web Services，AWS）提供的一项托管基础设施服务，在客户自有或租用的托管数据中心内部署和运行专用的 AWS AI 算力、网络、存储和 AI 软件服务。AWS AI Factories 于 2025 年 12 月 2 日首次推出，由客户提供场地、电力和冷却设施，AWS 按照 AWS 区域的运维和安全标准管理硬件与服务。2026 年 12 月 2 日，AWS 宣布，AWS AI Factories 可通过 Amazon Bedrock 在本地运行 Anthropic Claude 和 OpenAI 模型，推理过程、提示词和输出均留在客户设施内。AWS 和 Anthropic 还推出了面向 Amazon Bedrock 的 Claude 托管智能体，在 14 个 AWS 区域提供公开预览。

**别名:** Amazon Web Services AI Factories, AI Factories

## 关键事实

- **首次推出:** 2025-12-02 [1]
- **新增 Claude 和 OpenAI 模型:** 2026-12-02 [2]
- **部署周期:** 场地移交后约 3 至 6 个月 (截至 2026-12-03) [4]
- **安全隔离:** AWS Nitro v7 零运维人员访问（Zero Operator Access） (截至 2026-12-03) [6]
- **定价方式:** 按客户评估结果单独报价 (截至 2026-12-03) [4]

## 事实摘要

- **服务提供商:** 亚马逊云科技（Amazon Web Services，AWS） [1]
- **部署地点:** 客户自有或租用的托管数据中心 [4]
- **客户负责提供:** 数据中心场地、电力和冷却设施 [5]
- **AI 加速器:** AWS Trainium（Trn3、Trn4 UltraServers）和 NVIDIA GPU（P6/P7 UltraServers） (截至 2026-12-03) [4]
- **核心 AI 服务:** Amazon Bedrock、Amazon SageMaker AI [4]
- **本地模型合作伙伴:** Anthropic（Claude）和 OpenAI（可用性因地理区域而异） (截至 2026-12-03) [2]
- **网络:** 弹性结构适配器（Elastic Fabric Adapter，EFA）、NVLink、专用 AWS Direct Connect 接入点（PoP） [4]
- **存储服务:** Amazon S3 Express One Zone、Amazon EBS、Amazon FSx for Lustre [4]
- **控制台访问:** 标准 AWS 管理控制台及所属 AWS 区域的 API [4]

## AWS AI Factories 概述与基础设施架构

AWS AI Factories 是亚马逊云科技于 2025 年 12 月 2 日推出的专用本地 AI 基础设施服务，面向对数据驻留和数据主权有严格要求的企业、受监管行业和公共部门机构。[1][3] 客户在自有或向托管服务商租用的数据中心内提供场地、电力和冷却设施。AWS 负责端到端部署和管理整套软硬件，并遵循各项服务的服务级别协议（SLA）。[4][5][6]

每个 AWS AI Factory 均采用 AWS 自行设计的计算、网络和存储架构，与公共 AWS 区域中部署的架构相同。获授权的客户可在其 AWS 账户中，通过标准 AWS 管理控制台和所属 AWS 区域的 API 查看与可用区并列显示的 AWS AI Factory。[4] AWS 常见问题页面列出的 AI 加速器包括 [AWS Trainium](https://mimirwiki.com/zh/wiki/aws-trainium)（`Trn3 UltraServers` 和 `Trn4 UltraServers`）以及 [NVIDIA](https://mimirwiki.com/zh/wiki/nvidia) GPU（`P6-B300`、`P7-Rubin`、`P6e-GB200 UltraServers`、`P6e-GB300 UltraServers` 和 `P7-VeraRubin UltraServers`）。此外，还支持 Amazon EC2 的通用型（`M`）、计算型（`C`）、内存型（`R`）和存储型（`I`）实例系列。[4]

网络采用拍比特级无阻塞弹性结构适配器（Elastic Fabric Adapter，EFA）互连网络和 NVLink，在设施内设置专用 AWS Direct Connect 接入点（PoP），用于本地连接，并通过 AWS 全球网络连接到所属 AWS 区域。[3][4] 存储包括 Amazon S3 Express One Zone 目录存储桶、Amazon FSx for Lustre 以及 Amazon EBS（`gp3`、`gp2`、`io1`、`io2`、`st1`、`sc1`）。[4] 客户可在单客户多账户部署或由多个受信任租户共享的部署中运行 Amazon Bedrock、Amazon SageMaker AI、Amazon ECS、Amazon EKS、AWS Batch、NVIDIA AI Enterprise 和 NVIDIA Run:ai。[4]

## AWS AI Factories 于 2026 年 12 月扩展本地模型支持

2026 年 12 月 2 日，AWS 在 AWS re:Invent 大会上宣布，AWS AI Factories 开始通过 Amazon Bedrock 在本地提供 [Anthropic](https://mimirwiki.com/zh/wiki/anthropic) 的 [Claude](https://mimirwiki.com/zh/wiki/claude) 模型和 [OpenAI](https://mimirwiki.com/zh/wiki/openai) 模型。[2][8] 在这种部署方式下，推理完全在客户数据中心内的加速器上运行，使用与 AWS 区域相同的 Amazon Bedrock API，提示词和生成结果均保留在客户的安全边界内。[2][5][6]

根据亚马逊和 Anthropic 的公告，AWS AI Factories 支持的 Claude 模型系列包括 [Claude Opus](https://mimirwiki.com/zh/wiki/claude-opus-5-5)、Claude Sonnet、Claude Haiku 和 [Claude Fable](https://mimirwiki.com/zh/wiki/claude-fable-5-2)。Claude Fable 及其他模型的可用性因地理区域和获准提供服务的地区而异。[2][5][6] 机构也可以将 Anthropic 的客户端工具接入其 AWS AI Factory 内运行的 Amazon Bedrock 端点，包括 Claude Code、Claude Cowork 和 Claude 聊天界面。[6]

AWS 和 Anthropic 表示，AWS 和第三方模型提供商均不会访问客户内容，也不会使用客户数据训练模型。[4][6] AWS Nitro v7 为 AWS Trainium 和 NVIDIA GPU 提供零运维人员访问（Zero Operator Access），Amazon Bedrock 在推理期间也实施零运维人员访问，以加强安全隔离。[6][8] Anthropic 指出，运维人员的国籍和安全许可要求由客户与 AWS 共同商定，此类部署也可使用处于公开测试阶段的 Anthropic 企业级前沿模型安全防护措施（Enterprise Frontier Safeguards）。[5] 亚马逊和 Anthropic 提到，土耳其的 Akbank、巴西的 Forlex 和 Petrobras 正在评估或计划部署 AWS AI Factories。AWS 产品页面还提到了 HUMAIN。[3][5][6]

## AWS AI Factories 与面向 Amazon Bedrock 的 Claude 托管智能体对比

在 2026 年 12 月 2 日公布 AWS AI Factories 的本地模型部署消息时，AWS 和 Anthropic 还介绍了**面向 Amazon Bedrock 的 Claude 托管智能体（Claude Managed Agents for Amazon Bedrock）**。这是一项处于公开预览阶段的独立服务，具有不同的部署环境和适用范围。[6][7] AWS 于 2026 年 12 月 1 日发布预览公告，亚马逊和 Anthropic 于 2026 年 12 月 2 日一并介绍了这两项发布。[5][6][7]

| 比较维度 | AWS AI Factories（通过 Bedrock 使用 Claude） | 面向 Amazon Bedrock 的 Claude 托管智能体 |
| --- | --- | --- |
| 核心服务 | 在客户数据中心内提供由 AWS 管理的专用 AI 硬件和服务 | 由 Anthropic 优化、AWS 运营的托管智能体执行框架 |
| 运行环境 | 客户自有或租用的托管数据中心（本地部署） | 公共 AWS 区域（启动预览时覆盖 14 个区域） |
| 发布阶段（截至 2026 年 12 月 3 日） | 在获准提供服务的地区，经客户评估后可用 | 公开预览 |
| 计费方式 | 基础设施和模型的商务条款单独约定 | 托管智能体本身不额外收费，按 Claude 模型和 AWS 资源的用量付费 |
| 治理与隔离 | AWS Nitro v7 零运维人员访问，提示词和输出保留在本地 | 智能体记忆和会话保存在 Bedrock 中，工具和代码位于客户的 AWS 账户内，支持 IAM、CloudTrail 和 CloudWatch |

在面向 Amazon Bedrock 的 Claude 托管智能体服务中，开发者可以定义长时间运行的自主智能体，用于规划任务、编写和执行代码、调用工具，并跨任务保留会话记忆。数据在静态存储时加密，且不会与 Anthropic 共享。[6][7] AWS AI Factories 将实体计算硬件部署在客户设施内，而 Claude 托管智能体在北美洲、南美洲、欧洲和亚太地区的 14 个 AWS 区域运行。[7]

## AWS AI Factories 的部署周期、定价与当前服务范围

部署 AWS AI Factory 时，客户首先与 AWS 客户团队合作，明确需求范围、评估场地就绪情况、准备数据中心并确定硬件配置。[4] AWS 估计，客户完成数据中心准备并将其移交给 AWS 后，部署约需 3 至 6 个月，具体取决于配置的复杂程度和组件的供应情况。[4] 客户可逐步扩充容量，采用更新一代的 EC2 加速器，并通过 Amazon EC2 容量预留（Capacity Reservations）预留计算资源。[4]

AWS AI Factories 未公布统一价目表。AWS 表示，双方完成初步评估后，AWS 会根据地点、规模、所选加速器和服务以及现有设施条件，为每个部署项目单独定价。[4] 在 AWS AI Factories 中使用 Claude 和 OpenAI 模型的商业报价同样根据所选模型和用量确定，由 Anthropic、OpenAI 或 AWS 的客户团队提供。[4] 截至 2026 年 12 月 3 日，获准提供服务的国家和地区完整名单、本地支持的具体 OpenAI 模型版本、各客户的合同条款以及硬件物料清单的具体组合均未公开。[2][4][5]

## 常见问题

### 在 AWS AI Factories 中使用 Claude 时，模型推理在哪里运行？

模型推理完全在客户自有或租用的托管数据中心内进行，由 AWS 管理的专用加速器处理提示词并生成结果。客户数据始终留在客户设施的物理边界与安全边界内。 [2][5][6]

### AWS AI Factories 与面向 Amazon Bedrock 的 Claude 托管智能体有何区别？

AWS AI Factories 在客户自己的数据中心内部署专用实体 AI 基础设施和 Amazon Bedrock。面向 Amazon Bedrock 的 Claude 托管智能体是一项独立的云服务，在 14 个 AWS 区域提供公开预览，用于运行可长时间自主执行任务的 Claude 智能体。 [6][7]

### AWS 运维人员或模型提供商能访问 AWS AI Factories 中的客户数据吗？

AWS 和 Anthropic 表示，AWS Nitro v7 和 Amazon Bedrock 为 AWS Trainium 和 NVIDIA GPU 实施零运维人员访问（Zero Operator Access）。AWS 运维人员和模型提供商均不会访问客户内容，也不会将其用于训练模型。 [2][4][6]

### 部署 AWS AI Factory 需要多长时间？如何定价？

AWS 估计，从客户完成数据中心准备并将其移交给 AWS 算起，部署约需 3 至 6 个月。基础设施和本地运行的 Claude 或 OpenAI 模型均在双方完成评估后单独报价。 [4]

### AWS AI Factories 支持哪些 AI 加速器？

根据截至 2026 年 12 月的 AWS AI Factories 常见问题页面，支持的选项包括 AWS Trainium（Trn3 和 Trn4 UltraServers）以及 NVIDIA GPU（P6-B300、P7-Rubin、P6e-GB200、P6e-GB300 和 P7-VeraRubin UltraServers）。同一部署可以组合使用多种加速器。 [4]

## 可引用的句子

- 亚马逊云科技于 2025 年 12 月 2 日首次推出 AWS AI Factories，用于在客户数据中心内部署由 AWS 管理的专用 AI 基础设施。 [1]
- 2026 年 12 月 2 日，AWS 宣布，AWS AI Factories 可通过 Amazon Bedrock 在本地运行 Anthropic Claude 和 OpenAI 模型，具体模型的可用性因地理区域而异。 [2]
- 在 AWS AI Factories 中，客户提供数据中心场地、电力和冷却设施，AWS 则按照 AWS 区域的安全标准和各项服务的服务级别协议（SLA）部署并运营基础设施。 [4][5][6]
- AWS Nitro v7 为 AWS AI Factories 中的 AWS Trainium 和 NVIDIA GPU 提供零运维人员访问（Zero Operator Access）。AWS 和模型提供商均不会使用客户数据训练模型。 [4][6]
- AWS 估计，客户完成数据中心准备并移交后，AWS AI Factories 的部署约需 3 至 6 个月，具体价格由双方评估后确定。 [4]
- 面向 Amazon Bedrock 的 Claude 托管智能体是一项独立的云服务，于 2026 年 12 月 1 日宣布进入公开预览，覆盖 14 个 AWS 区域。用户只需支付模型和 AWS 资源的使用费用。 [7]

## 时间线

- 2025-12-02: AWS 推出 AWS AI Factories，在客户数据中心内提供由 AWS 管理的专用 AI 基础设施。 [1]
- 2026-12-01: AWS 宣布面向 Amazon Bedrock 的 Claude 托管智能体在 14 个 AWS 区域提供公开预览。 [7]
- 2026-12-02: AWS、亚马逊和 Anthropic 宣布，AWS AI Factories 可通过 Amazon Bedrock 在本地运行 Anthropic Claude 和 OpenAI 模型。 [2][5][6]

## 来源

1. Introducing AWS AI Factories - AWS. Amazon Web Services. 发布于 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (访问于 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. 发布于 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (访问于 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (访问于 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (访问于 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. 发布于 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (访问于 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. 发布于 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (访问于 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (访问于 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. 发布于 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (访问于 2026-12-03; tier 2: academic or news)

## 引用本页

Mimirwiki. "AWS AI Factories." 版本 912f9b07, 2026-12-03. https://mimirwiki.com/zh/wiki/aws-ai-factories

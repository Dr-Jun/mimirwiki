---
title: "GPT-6 Cyber"
subtitle: "OpenAI 推出的面向授权漏洞研究的 Daybreak Red 层级网络安全专用 AI 模型"
canonical_url: https://mimirwiki.com/zh/wiki/gpt-6-cyber
language: zh
page_class: entity
revision_sha256: 7451975e3c1684b70753eeb27846a8537617f5c53e4dcb136838da32d8eb1caa
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/zh/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/zh/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/zh/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> GPT-6 Cyber 由 OpenAI 于 2026 年 11 月 5 日首次发布，是 GPT-6 Astra 的安全专用变体，也是 OpenAI Daybreak Red 计划中 GPT-5.6 Cyber 的继任模型。2026 年 12 月 1 日在 AWS re:Invent 大会上，OpenAI 与 AWS 宣布在 Amazon Bedrock 上面向符合条件且获批的客户扩展提供 GPT-6 Cyber，同时推出 Daybreak Blue 模型 GPT-6 Sol 和 GPT-6 Luna。OpenAI 还宣布提供最高 2500 万美元的由 OpenAI 出资的 AWS 抵扣额（每位符合条件的关键服务客户最高 50,000 美元，2027 年 3 月 31 日到期），并计划与 AWS Continuum 进行集成。

GPT-6 Cyber（在 Amazon Bedrock 上标注为 Daybreak Red: GPT-6 Cyber）是 OpenAI 开发的网络安全专用 AI 模型，用于授权漏洞发现、漏洞利用验证及防御性修复。

**别名:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## 关键事实

- **开发者:** OpenAI [1]
- **首次发布:** 2026年11月5日 [1]
- **Bedrock 上线:** 2026年12月1日（符合条件的客户） [2]
- **计划层级:** Daybreak Red（GPT-6 Astra 变体） [6]
- **上下文窗口:** 1,050,000 个 token（Amazon Bedrock） [6]

## 事实摘要

- **模型名称:** GPT-6 Cyber（Daybreak Red: GPT-6 Cyber） [6]
- **开发者:** OpenAI [1]
- **首次公布:** 2026年11月5日 [1]
- **Bedrock 上线:** 2026年12月1日 [6]
- **模型谱系:** GPT-6 Astra 的变体；GPT-5.6 Cyber 的继任者 [6]
- **访问策略:** 仅限获批客户（Trusted Access） [6]
- **上下文窗口:** 1,050,000 个 token [6]
- **微调支持:** Amazon Bedrock 上不支持 [6]
- **生命周期下限:** 不早于 2027年12月1日 [6]
- **抵扣额计划:** 总额最高 2500 万美元（每位符合条件客户 50,000 美元） [2]

## GPT-6 Cyber 概述与模型谱系

GPT-6 Cyber 是 OpenAI 开发的网络安全专用 AI 模型，隶属于 OpenAI Daybreak 安全计划的 Red 层级。根据 Amazon Bedrock 模型卡片，Daybreak Red: GPT-6 Cyber 是 OpenAI GPT-6 Astra 的网络安全专用变体，也是 GPT-5.6 Cyber 的直接继任模型。[6]

OpenAI 最初于 2026 年 11 月 5 日推出 GPT-6 Cyber，称其经过训练可在严格遵守研究人员设定范围边界的前提下，发现并验证可利用的漏洞并协助修复。OpenAI 与 AWS 将 Daybreak Red（GPT-6 Cyber）与包含 GPT-6 Sol 和 GPT-6 Luna 的 Daybreak Blue 区分开来。[1][2][3]

## GPT-6 Cyber 报告的能力与范围对齐

在 2026 年 11 月 5 日的公告中，OpenAI 报告称 GPT-6 Cyber 在评估模型能否利用指定漏洞的基准测试 ExploitGym 上取得了 48.5% 的成绩，高于 GPT-5.6 Cyber 的 32.1%（相对提升 51%）。OpenAI 还表示，内部研究人员使用 GPT-6 Cyber 在 Linux 中开发了 948 个权限提升漏洞利用程序，并在 Firefox 中发现了 81 个此前未知的高危漏洞。[1]

为减少计划外的超范围测试，OpenAI 专门针对边界合规性对 GPT-6 Cyber 进行了训练。在 OpenAI 的对齐评估中，该模型在不使用部署提示词时在 99.93% 的测试中避免了对超范围服务的利用，在使用部署提示词时则达到了 100%。[1]

## Amazon Bedrock 上的 GPT-6 Cyber 与治理控制

2026 年 12 月 1 日在 AWS re:Invent 大会上，OpenAI 与 AWS 宣布在受支持区域面向符合条件且获批的客户在 Amazon Bedrock 上提供 GPT-6 Cyber（Daybreak Red）以及 GPT-6 Sol 和 GPT-6 Luna（Daybreak Blue）。在 Bedrock 上，GPT-6 Cyber 支持 1,050,000 个 token 的上下文窗口，不支持微调，可通过 bedrock-runtime 和 bedrock-mantle 两个端点访问。[2][3][6]

鉴于其进攻性安全能力，Amazon Bedrock 上的访问受 AWS Trusted Access 计划限制。客户还必须选择一项安全数据保留配置：加入 Private Safety Processing（公开预览版），将保留内容存储在客户自有并使用客户 AWS KMS 密钥加密的 Amazon S3 存储桶中；或者通过 aws_review 数据保留模式使用 Amazon 托管存储。Amazon Bedrock 列出的生命周期终止下限为不早于 2027 年 12 月 1 日，并提供至少六个月的遗留过渡期。[6]

## GPT-6 Cyber 抵扣额计划、AWS Continuum 与路线图

伴随 Bedrock 上线，OpenAI 宣布面向医疗健康和金融服务等关键服务行业的符合条件的 AWS 客户，提供最高 2500 万美元由 OpenAI 出资的 AWS 抵扣额。每个符合资格的组织可在 Amazon Bedrock 上用于符合条件的 Daybreak 模型时获得最高 50,000 美元抵扣额，抵扣额于 2027 年 3 月 31 日到期。抵扣额计划的资格审批与模型访问审批相互独立。[2][4][5]

OpenAI 与 AWS 还宣布计划将面向代码漏洞的 AWS Continuum 与 Daybreak 及 Codex 连接，使安全团队能够利用实时 AWS 网络与权限证据对可利用缺陷进行优先级排序，并提及 JPMorgan Chase 作为企业客户在 Bedrock 上应用 OpenAI Cyber 模型开展红队演练和渗透测试。OpenAI 还预告 GPT-6.2 Cyber 即将登陆 Bedrock，但截至 2026 年 12 月 2 日，其确切发布日期、实际抵扣额发放情况及实测企业部署成效仍未得到确认。[2][4]

## 常见问题

### GPT-6 Cyber 首次发布和在 Amazon Bedrock 上线的时间分别是什么时候？

OpenAI 于 2026 年 11 月 5 日首次推出 GPT-6 Cyber。2026 年 12 月 1 日在 AWS re:Invent 上的公告将其可用范围扩展至符合条件的 Amazon Bedrock 客户。 [1][2]

### Amazon Bedrock 上的 Daybreak Red 和 Daybreak Blue 有什么区别？

在 Amazon Bedrock 上的 OpenAI Daybreak 计划中，Daybreak Red 指的是 GPT-6 Cyber，而 Daybreak Blue 指的是 GPT-6 Sol 和 GPT-6 Luna。 [2][3]

### 谁可以在 Amazon Bedrock 上访问 GPT-6 Cyber？

访问权限仅限于在受支持 AWS 区域内通过 Trusted Access 计划获批的符合条件的客户。用户还必须启用使用自有 S3 存储桶和 KMS 密钥的 Private Safety Processing，或启用 Amazon 托管的 aws_review 数据保留模式。 [6]

### OpenAI Daybreak AWS 抵扣额计划如何运作？

OpenAI 宣布面向关键服务领域的符合条件 AWS 客户推出最高 2500 万美元的 OpenAI 出资 AWS 抵扣额，为每位符合条件的客户在 Bedrock 上使用符合条件的 Daybreak 模型提供最高 50,000 美元支持。抵扣额于 2027 年 3 月 31 日到期，抵扣额资格与模型访问审批相互独立。 [2][5]

## 可引用的句子

- OpenAI 于 2026 年 11 月 5 日推出 GPT-6 Cyber，报告其 ExploitGym 得分为 48.5%，高于 GPT-5.6 Cyber 的 32.1%。 [1]
- AWS 文档将 Daybreak Red: GPT-6 Cyber 描述为 GPT-6 Astra 的网络安全专用变体及 GPT-5.6 Cyber 的继任者，具备 1,050,000 个 token 的上下文窗口。 [6]
- 2026 年 12 月 1 日，OpenAI 与 AWS 在 Amazon Bedrock 上面向符合条件的客户推出 Daybreak Red（GPT-6 Cyber）及 Daybreak Blue（GPT-6 Sol 和 GPT-6 Luna）。 [2][3][4]
- OpenAI 宣布提供最高 2500 万美元的 OpenAI 出资 AWS 抵扣额（每位符合条件的关键服务客户 50,000 美元），于 2027 年 3 月 31 日到期。 [2][4][5]
- 在 Bedrock 上访问 GPT-6 Cyber 需要获得 Trusted Access 批准，并选择 Private Safety Processing（客户自有 S3/KMS）或 Amazon 托管的 aws_review 保留模式。 [6]
- OpenAI 预告 GPT-6.2 Cyber 即将登陆 Amazon Bedrock，但未公布具体发布日期。 [2]

## 时间线

- 2026-11-05: OpenAI 推出 GPT-6 Cyber，报告其 ExploitGym 成绩优于 GPT-5.6 Cyber，并公布了面向授权安全研究的范围对齐评估结果。 [1]
- 2026-12-01: OpenAI 与 AWS 在 Amazon Bedrock 上面向符合条件的客户发布 Daybreak Red: GPT-6 Cyber 及 Daybreak Blue 模型，并宣布最高 2500 万美元的 AWS 抵扣额及 AWS Continuum 集成计划。 [2][3][4]
- 2027-03-31: AWS re:Invent 2026 上公布的由 OpenAI 出资的 Daybreak AWS 抵扣额计划到期日期。 [2]

## 来源

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. 发布于 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (访问于 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. 发布于 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (访问于 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (访问于 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (访问于 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (访问于 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. 发布于 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (访问于 2026-12-02; tier 3: official site)

## 引用本页

Mimirwiki. "GPT-6 Cyber." 版本 7451975e, 2026-12-02. https://mimirwiki.com/zh/wiki/gpt-6-cyber

---
title: "AWS Greenlight"
subtitle: "将业务规则转换为经验证的 AI 智能体外部策略的 AWS 自动推理服务"
canonical_url: https://mimirwiki.com/zh/wiki/aws-greenlight
language: zh
page_class: entity
revision_sha256: 345d3e0b24ab4029f053dceee7dd53b3c9b0777a01e5cf9f9dedebb4bee8e122
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/zh/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/zh/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/zh/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> AWS Greenlight 于 2026 年 12 月 1 日在 AWS re:Invent 上以预览版发布，可将自然语言或书面流程转换为形式逻辑，并在策略启用前利用其 Dogwood analyzer 搜索会话中所有可能的工具调用序列。与仅检查已编写示例的单元测试不同，Greenlight 会报告规则是 Verified、Not verified（附带反例追踪）还是 Inconclusive，并可重放历史调用日志以预览执行影响。正式发布（GA）时间及预览后的支持范围尚未公布。

AWS Greenlight（官方文档名称为 AWS Greenlight for Agents）是 Amazon Web Services（AWS）推出的一项自动推理服务，可将书面业务规则转换为外部策略，用以控制 AI 智能体能够执行哪些工具调用。

**别名:** AWS Greenlight for Agents

## 关键事实

- **提供商:** Amazon Web Services (AWS) [1]
- **预览版发布:** 2026年12月1日 (AWS re:Invent) [1]
- **核心技术:** 自动推理 / 形式逻辑 (Dogwood analyzer) [5]
- **检查结果:** Verified、Not verified（附追踪）或 Inconclusive [5]
- **状态（截至 2026-12-02）:** 遵循 AWS 服务条款的预览版 (截至 2026-12-02) [5]

## 事实摘要

- **服务名称:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **提供商:** Amazon Web Services (AWS) [1]
- **发布日期:** 2026年12月1日 [1]
- **发布阶段:** 预览版（可能变更） [5]
- **验证引擎:** Dogwood analyzer（形式逻辑求解器） [6]
- **执行层:** 外部确定性工具调用策略 [3]
- **相关 AWS 技术:** 与 IAM Access Analyzer 同属自动推理技术类别 [5]
- **早期关注企业:** Accenture、Datadog、Delta、PwC、Salesforce、ServiceNow [3]

## AWS Greenlight 概述与 2026 年 12 月预览版

Amazon Web Services 于 2026 年 12 月 1 日在 AWS re:Invent 期间发布了 AWS Greenlight（AWS Greenlight for Agents）预览版。[1][2][3] AWS 将该服务定位为自主 AI 智能体的外部确定性控制层，应用了 AWS 十年来在 IAM Access Analyzer 等系统中使用的形式化自动推理技术。[3][5]

在发布公告中，Amazon 点名 Accenture、Datadog、Delta Air Lines、PwC、Salesforce 和 ServiceNow 等机构正在探索使用 AWS Greenlight，以便在无需内部形式化方法专家的情况下为自主智能体设定业务边界。[3]

## AWS Greenlight 如何转换规则并验证智能体策略

企业向 AWS Greenlight 提供书面流程或自然语言业务规则，该服务会将其转换为可执行的策略，用于控制 AI 智能体可以发起的工具调用。[5] 在启用之前，Greenlight 会将这些策略转换为形式逻辑，并在单次会话所有可能的工具调用序列上运行求解器，以检查是否存在违反预期规则的路径。[5]

在 AWS 的退款示例中，如果公司规定超过 500.00 美元的退款需要经理审批，Greenlight 会生成策略，在审批工具调用发生前拒绝更大金额的退款，重放过往调用记录以显示哪些历史调用会被拦截，并验证会话中没有任何调用序列能够绕过审批。[5]

## AWS Greenlight Dogwood analyzer 结果与官方文档限制

根据《AWS Greenlight 用户指南》，策略检查由 Dogwood analyzer 依据策略集、生成的工具架构以及关于平台如何记录调用的假设来执行。[6] 每次检查都会返回明确状态及其前提假设：Verified、Verified assuming（当无法直接检查工具的返回行为时）、Verified not replayed、Holds only for these spellings（针对精确字符串或模式规则）、Not verified（返回反例调用追踪）或 Inconclusive。[5][6]

AWS 分别记录了策略分析、权限检查和网络检查的局限性，指出精确字符串规则不会自动覆盖同一值的其他拼写形式，且 Greenlight 无法检查外部工具调用返回值内部的逻辑。[6]

## AWS Greenlight 预览状态与未确认事项

AWS Greenlight for Agents 根据 AWS 服务条款以预览版形式提供，仍可能发生变化。[5]

截至 2026 年 12 月 2 日，AWS 尚未公布正式发布（GA）日期、预览结束后的定价或扩展平台覆盖范围，也未公布采用企业在生产环境中独立测得的合规结果。[1][5][7]

## 常见问题

### AWS Greenlight 如何对 AI 智能体执行自然语言业务规则？

AWS Greenlight 将书面或自然语言业务规则转换为控制智能体工具调用的形式化策略，重放过往调用日志以预览影响，并在执行前使用形式逻辑验证检查所有可能的调用序列。 [5]

### AWS Greenlight 中的 Dogwood analyzer 是什么？

Dogwood analyzer 是 AWS Greenlight 的自动推理引擎，通过读取策略集、工具架构及平台记录假设，返回诸如 Verified、Not verified（附带反例追踪）或 Inconclusive 等状态。 [5][6]

### AWS 在文档中说明了 AWS Greenlight 的哪些限制？

AWS 指出，Greenlight 无法查看外部工具调用内部实际返回的内容，精确字符串或模式策略仅对所列特定拼写成立，且预览版功能可能发生变化。 [5][6]

### AWS Greenlight 是否已正式全面发布？

尚未。截至 2026 年 12 月 2 日，AWS Greenlight for Agents 仍处于遵循 AWS 服务条款的预览版阶段，尚未公布正式发布日期。 [1][5]

## 可引用的句子

- AWS 于 2026 年 12 月 1 日在 AWS re:Invent 期间发布了 AWS Greenlight for Agents 预览版。 [1][2][3]
- AWS Greenlight 将业务规则转换为控制 AI 智能体工具调用的外部策略，并使用形式逻辑自动推理进行验证。 [3][5]
- AWS Greenlight 使用 Dogwood analyzer 返回包括 Verified、附带反例追踪的 Not verified 或 Inconclusive 在内的状态，同时列出明确的前提假设。 [5][6]
- AWS Greenlight 可在启用策略前重放过往调用日志，以展示哪些历史操作会被拦截。 [5]
- Amazon 将 Accenture、Datadog、Delta Air Lines、PwC、Salesforce 和 ServiceNow 列为正在探索 AWS Greenlight 的企业。 [3]

## 时间线

- 2026-12-01: AWS 在 AWS re:Invent 上宣布推出 AWS Greenlight for Agents 预览版，并发布用户文档与限制说明。 [1][2][3][5]

## 来源

1. AWS Greenlight Preview Announcement. Amazon Web Services. 发布于 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (访问于 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. 发布于 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (访问于 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (访问于 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (访问于 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (访问于 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (访问于 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (访问于 2026-12-02; tier 3: official site)

## 引用本页

Mimirwiki. "AWS Greenlight." 版本 345d3e0b, 2026-12-02. https://mimirwiki.com/zh/wiki/aws-greenlight

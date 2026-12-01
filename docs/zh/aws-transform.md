---
title: "AWS Transform"
subtitle: "Amazon Web Services 推出的智能体云迁移与持续软件现代化服务"
canonical_url: https://mimirwiki.com/zh/wiki/aws-transform
language: zh
page_class: entity
revision_sha256: 77ddaafa9fa026c696de62a6d555bf2c94bf83f378cce83ec3bc03ed33a11fd4
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/aws-transform.md
  txt: https://mimirwiki.com/zh/wiki/aws-transform.txt
  json: https://mimirwiki.com/zh/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/zh/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform 是一项用于传统工作负载云迁移、大型机和 Windows 现代化以及跨 GitHub、GitLab 和 Bitbucket 仓库持续修复技术债务的 AWS 服务。持续现代化功能于2026年8月3日正式发布；2026年11月 re:Invent 更新新增了以应用为中心的迁移、AWS Health 生命周期事件关联、大型机构建智能体预览版，并于2026年11月30日新增了对 Amazon EBS Adaptive Volumes (gp3a 和 io2a) 的支持。

AWS Transform 是 Amazon Web Services (AWS) 提供的一项智能体云迁移与软件现代化服务，帮助企业将传统工作负载迁出数据中心，对大型机和 Windows 应用程序进行现代化改造，并在代码仓库中持续分析和修复技术债务。2026年6月15日，AWS 在 AWS Transform 中推出了持续现代化预览版，该功能于2026年8月3日在受支持的 AWS 区域正式发布 (GA)，支持与 GitHub、GitLab 和 Bitbucket 仓库集成。在2026年11月 AWS re:Invent 之前和期间，AWS 进一步扩展了 AWS Transform，增加了覆盖全生命周期的以应用为中心的迁移、OAuth 接入与 AWS Health 生命周期事件集成、支持 Model Context Protocol (MCP) 编程智能体的大型机现代化构建智能体预览版，以及面向迁移测试和割接实例的 Amazon EBS Adaptive Volumes 支持。

**别名:** Amazon Web Services Transform, AWS Transform 持续现代化

## 关键事实

- **服务提供商:** Amazon Web Services (AWS) [5]
- **持续现代化:** 2026年6月15日预览，2026年8月3日正式发布 [5]
- **支持的代码托管平台:** GitHub、GitLab 和 Bitbucket (支持 OAuth 接入) (截至 2026-12-01) [1]
- **2026年11月29日更新:** 大型机现代化构建智能体 (预览版，兼容 MCP) (截至 2026-12-01) [2]
- **2026年11月30日更新:** 用于测试和割接的 Amazon EBS Adaptive Volumes (gp3a、io2a) (截至 2026-12-01) [2]

## 事实摘要

- **开发者:** Amazon Web Services (AWS) [5]
- **服务类别:** 云迁移与持续代码现代化 [6]
- **核心工作负载:** 数据中心迁移、大型机、Windows 和企业代码库 [6]
- **仓库连接器:** GitHub 组织、GitLab 群组、Bitbucket 工作区 [5]
- **交互方式:** Web 应用、CLI、Kiro Power 及兼容 MCP 的编程智能体 [2]
- **安全集成:** AWS Security Agent 与 AWS Health 计划生命周期事件 (PLE) [1]

## AWS Transform 持续现代化能力

**AWS Transform** 于2026年6月15日推出持续现代化预览版，并于2026年8月3日在所有支持 AWS Transform 的 AWS 区域正式发布。[5][6] 该功能连接到 GitHub 组织、GitLab 群组和 Bitbucket 工作区，按需或按计划对企业仓库运行分析，排查技术债务、安全问题 (与 AWS Security Agent 集成)、智能体就绪度、现代化就绪度以及自定义标准。[5][6]

在具备修复条件时，**AWS Transform** 会在客户的 AWS 账户内运行分析和代码更改，并创建包含已验证更新的拉取请求或合并请求供人工审查。[5] 在2026年11月19日 AWS re:Invent 之前，AWS 通过 OAuth 连接和自动创建执行角色简化了接入流程，将修复内容合并为每个仓库一个拉取请求，增加了自定义转换定义 (技能)，并将 AWS Lambda 运行时停止支持通知等 **AWS Health** 计划生命周期事件 (PLE) 直接关联到受影响的代码。[1]

## AWS Transform 以应用为中心的迁移与大型机构建智能体

2026年11月19日，AWS 扩展了 **AWS Transform**，新增覆盖全生命周期的以应用为中心的迁移功能，使团队能够发现应用边界和依赖关系，按业务应用而非孤立的单个服务器进行规划、迁移、验证和跟踪。[4]

2026年11月29日，**AWS Transform for mainframe** 在受支持区域免费推出了现代化构建智能体预览版。[2] 基于已批准的需求和经架构师审查的架构，该智能体可自动构建单个业务功能或完整的现代化应用，将生成的代码和需求覆盖率报告交付至 Amazon S3，并可通过 AWS Transform Web 应用、Kiro、Claude Code、OpenAI Codex、Cursor 或任何支持 Model Context Protocol (MCP) 的编程智能体触发。[2]

## AWS Transform 对 Amazon EBS Adaptive Volumes 的支持

根据2026年11月30日的 **AWS Transform** 官方更新日志，AWS Transform for migrations 为迁移测试和割接实例新增了对 **Amazon EBS Adaptive Volumes** 的支持。[2][3] 团队可以直接在启动模板中选择通用型 SSD Adaptive (`gp3a`) 或预配置 IOPS SSD Adaptive (`io2a`) 卷类型，从而使计费与实际使用的存储空间而非预配置容量保持一致。[2]

IT Pro 对 AWS re:Invent 2026 的行业报道指出，该发布是 AWS 在大会期间推进更广泛企业现代化计划的一部分。[7]

## AWS Transform 适用范围与未确认细节

本文中的 **AWS Transform** 功能时间线与技术细节均来自截至2026年12月1日核实的 AWS DevOps Blog 公告、AWS What's New 发布说明、AWS Transform 用户指南更新日志与文档历史记录，以及 IT Pro 的报道。[1][2][3][4][5][6][7] 截至2026年12月1日，具体客户的迁移成效、独立成本节约基准以及大型机现代化构建智能体预览版的正式发布日期仍未确认。[2]

## 常见问题

### AWS Transform 能多大程度自动化迁移和技术债务管理？

AWS Transform 可按需或按计划自动对整个仓库进行技术债务、安全性和就绪度分析，在客户的 AWS 账户内生成经过验证的修复拉取请求供人工审查，将服务器分组纳入以应用为中心的迁移工作流，并在预览版中构建附带需求覆盖率报告的现代化大型机代码。 [1][2][4][5]

### AWS Transform 持续现代化何时正式发布？

AWS 于2026年6月15日宣布推出持续现代化预览版，并于2026年8月3日在所有支持 AWS Transform 的 AWS 区域正式发布。 [5][6]

### AWS Transform 在2026年11月29日和11月30日新增了哪些功能？

2026年11月29日，AWS Transform for mainframe 新增了现代化构建智能体预览版，支持与 Web 应用、Kiro 及兼容 MCP 的编程智能体协同工作。2026年11月30日，AWS Transform for migrations 为测试和割接实例新增了对 Amazon EBS Adaptive Volumes (gp3a 和 io2a) 的支持。 [2]

### 哪些源代码平台和开发工具可以与 AWS Transform 集成？

AWS Transform 持续现代化通过 OAuth 连接到 GitHub、GitLab 和 Bitbucket。开发者还可以通过 AWS Transform Web 应用、CLI、Kiro Power 以及兼容 MCP 的编程智能体进行使用。 [1][2][5]

## 可引用的句子

- AWS 于2026年6月15日在 AWS Transform 中推出持续现代化预览版，并于2026年8月3日正式发布。 [5][6]
- AWS Transform 持续现代化通过 OAuth 连接到 GitHub、GitLab 和 Bitbucket，并在客户的 AWS 账户中运行修复后创建包含已验证修复的拉取或合并请求。 [1][5]
- 2026年11月19日，AWS Transform 新增了覆盖发现、规划、迁移、验证和跟踪的以应用为中心的迁移功能，以及 AWS Health 计划生命周期事件集成。 [1][4]
- 2026年11月29日，AWS Transform for mainframe 免费推出了现代化构建智能体预览版，可将代码和覆盖率报告输出到 Amazon S3。 [2]
- AWS Transform 大型机构建智能体可从 AWS Transform Web 应用、Kiro、Claude Code、OpenAI Codex、Cursor 或任何兼容 MCP 的编程智能体中调用。 [2]
- 2026年11月30日，AWS Transform for migrations 在测试和割接实例的启动模板中新增了对 Amazon EBS Adaptive Volumes (gp3a 和 io2a) 的支持。 [2]

## 时间线

- 2026-06-15: AWS 宣布在 AWS Transform 中推出持续现代化预览版，用于自主检测和修复技术债务。 [6]
- 2026-08-03: AWS Transform 持续现代化在受支持的 AWS 区域全面正式发布。 [5]
- 2026-11-19: AWS 公布 re:Invent 2026 更新，包括以应用为中心的迁移、OAuth 仓库接入、自定义技能以及 AWS Health 生命周期事件集成。 [1][4]
- 2026-11-29: AWS Transform for mainframe 推出支持兼容 MCP 编程智能体的现代化构建智能体预览版。 [2]
- 2026-11-30: AWS Transform for migrations 为测试和割接实例新增 Amazon EBS Adaptive Volumes (gp3a 和 io2a) 支持。 [2]

## 来源

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. 发布于 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (访问于 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. 发布于 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (访问于 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. 发布于 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (访问于 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. 发布于 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (访问于 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. 发布于 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (访问于 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. 发布于 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (访问于 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. 发布于 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (访问于 2026-12-01; tier 2: academic or news)

## 引用本页

Mimirwiki. "AWS Transform." 版本 77ddaafa, 2026-12-01. https://mimirwiki.com/zh/wiki/aws-transform

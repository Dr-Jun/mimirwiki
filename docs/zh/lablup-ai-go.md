---
title: "Lablup AI:GO"
subtitle: "由 Lablup 开发的本地桌面 AI 应用，可直接在个人电脑上运行开源权重模型和沙箱化的 Cowork 文件代理，于 2026 年 11 月 27 日更新至 2.0 版本"
canonical_url: https://mimirwiki.com/zh/wiki/lablup-ai-go
language: zh
page_class: entity
revision_sha256: 3c4b3bcc5c0ff726cb8389ef5baea4e18095625222e44a84c69d886f6c555de3
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/zh/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/zh/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/zh/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GO 是韩国 AI 基础设施公司 Lablup 推出的本地桌面应用，可在个人电脑上直接运行开源权重 AI 模型和自主代理，无需云服务器。该产品于 2026 年 11 月 27 日以 AI:GO 2.0 发布，推出了由操作系统级 Microsoft Execution Containers (MXC) 沙箱保护的文件夹范围文件操作功能 Cowork，以及多代理工作流 Squad。

Lablup AI:GO（前身为 Backend.AI:GO，于 2026 年 CES 首次亮相）是由韩国 AI 基础设施软件公司 Lablup 开发的本地桌面应用，可直接在个人电脑上运行开源权重的语言、视觉、图像和语音模型，无需依赖外部云服务器。该产品于 2026 年 11 月 27 日以 AI:GO 2.0 的名称发布，面向个人和团队提供免费、无需登录的下载版本，同时面向组织提供 AI:GO Enterprise 版本。此次发布引入了 Cowork，这是一种面向操作的代理，可读取和编辑用户指定文件夹内的文件，并推出了用于多代理团队工作流的 Squad。为降低本地执行的风险，AI:GO 2.0 集成了基于 Microsoft Execution Containers (MXC) 的操作系统级沙箱，默认阻止未经授权的文件系统和网络访问。

**别名:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## 关键事实

- **AI:GO 2.0 发布日期:** 2026 年 11 月 27 日（继 2026 年 CES 上亮相的 Backend.AI:GO 之后推出） (截至 2026-11-27) [1]
- **本地模型支持:** 开源权重语言、视觉、图像和语音模型（例如 Gemma、Qwen、GPT-OSS），支持量化 (截至 2026-11-27) [1]
- **代理与工作区功能:** Cowork（文件夹范围内的文件读取与编辑）和 Squad（基于角色的多代理协作） (截至 2026-11-27) [2]
- **安全隔离:** 操作系统级 Microsoft Execution Containers (MXC) 沙箱，阻止访问外部文件夹和未经授权的网络访问 (截至 2026-11-27) [4]

## 事实摘要

- **开发者:** Lablup Inc.（韩国） [1]
- **类别:** 本地端侧 AI 桌面应用与代理运行框架 [1]
- **主要版本:** AI:GO 2.0（2026 年 11 月 27 日；前身为 2026 年 CES 上的 Backend.AI:GO） [1]
- **核心代理功能:** Cowork（指定文件夹工作区）和 Squad（多代理工作流） [2]
- **沙箱架构:** Microsoft Execution Containers (MXC) 操作系统级沙箱 [4]
- **版本与定价:** 个人和团队免费（无需登录）；面向组织的 AI:GO Enterprise [6]

## 本地执行与指定文件夹 Cowork 操作的工作方式

AI:GO 2.0 直接在用户的个人电脑上运行开源权重 AI 模型，不会将文件发送到外部云 API，支持量化模型和硬件速度基准测试，使用户能够根据本地 PC 内存匹配模型大小。[1][3][5] 根据 Lablup 的 Cowork 文档和发布材料，文件夹范围内的代理工作在操作系统级沙箱中隔离运行。[2][4]

| 功能 | 执行环境 | 安全与权限边界 |
| --- | --- | --- |
| 本地开源权重模型 | 在本地 PC 硬件上离线运行 Gemma、Qwen、GPT-OSS、视觉、图像和语音模型 | 无需云账户或登录；本地工作流的数据保留在设备上[1][5] |
| Cowork（指定文件夹代理） | 读取并修改用户附加的工作区文件夹中的文件，用于批量整理、代码重构和分析 | 受 Microsoft Execution Containers (MXC) 沙箱保护，阻止访问工作区外部及未经授权的网络调用[2][4] |
| Squad（多代理模式） | 协调具有不同专业角色的本地代理处理复杂的多步骤任务 | 删除或外部交易等敏感操作需要用户明确批准[3][4] |

## 从 Backend.AI:GO（2026 年 CES）到 AI:GO 2.0 的演变

Lablup 于 2026 年 1 月的 CES 2026 上首次以 Backend.AI:GO 的名称展示其端侧桌面产品，之后在 2026 年 11 月 27 日发布 2.0 版本时正式将产品名称确定为 AI:GO。[1][7] 2.0 版本将应用从单轮本地聊天扩展为以执行为核心的桌面代理环境，整合了文本聊天、图像生成、语音转录、实时文档翻译、Cowork 工作区自动化和 Squad 协作。[3][5]

## 免费版与 AI:GO Enterprise

Lablup 通过其官方网站免费发布 AI:GO 2.0，个人和团队用户无需强制登录即可使用。[1][6] 面向企业和研究机构，Lablup 提供商业版 AI:GO Enterprise，支持集中分发组织策略以及气隙（封闭网络）运行。[1][6]

## 截至 2026 年 11 月未经验证的基准测试与外部连接器处理

截至 2026 年 11 月 28 日，跨操作系统在特定硬件配置和模型上的独立性能基准测试，以及启用可选外部连接时的详细数据处理流程，尚未经过独立验证。[1][2]

## 常见问题

### Lablup AI:GO 可在哪些环境中运行本地模型和文件夹范围的 Cowork 任务？

AI:GO 2.0 可在个人电脑上本地运行开源权重模型，无需云服务器。用户将特定工作区文件夹附加到 Cowork 后，代理仅在该文件夹内读取和编辑文件，并受操作系统级 Microsoft Execution Containers (MXC) 沙箱约束。 [1][2][4]

### AI:GO 2.0 如何防止本地 AI 代理损害系统文件？

AI:GO 2.0 集成了基于 Microsoft Execution Containers (MXC) 构建的操作系统级沙箱，默认阻止访问指定文件夹之外的内容并限制未经授权的网络连接，同时要求用户批准敏感操作。 [4]

### Lablup AI:GO 2.0 是否免费使用？

是的。个人和团队无需登录即可免费下载和使用 AI:GO 2.0；需要策略管理和气隙部署的组织可以使用商业版 AI:GO Enterprise。 [1][6]

### AI:GO 2.0 与 Backend.AI:GO 有何关系？

AI:GO 2.0（2026 年 11 月 27 日发布）是 Backend.AI:GO 的正式继任产品，Lablup 曾于 2026 年 CES 上将后者作为端侧 AI 解决方案首次展示。 [1][7]

## 可引用的句子

- 2026 年 11 月 27 日，Lablup 正式发布 AI:GO 2.0，它是 2026 年 CES 上亮相的 Backend.AI:GO 的继任产品。 [1][7]
- AI:GO 2.0 可在个人电脑上本地运行开源权重的语言、视觉、图像和语音模型，无需云服务器或强制登录。 [1][5]
- AI:GO 2.0 推出了用于指定文件夹文件操作的 Cowork 和用于多代理工作流的 Squad，并由操作系统级 Microsoft Execution Containers (MXC) 沙箱隔离。 [2][3][4]
- 除免费版外，Lablup 还提供 AI:GO Enterprise，用于组织策略分发和封闭网络部署。 [1][6]

## 时间线

- 2026-01: Lablup 在 2026 年 CES 上发布端侧 AI 桌面解决方案 Backend.AI:GO。 [7]
- 2026-11-27: Lablup 推出 AI:GO 2.0，包含 Cowork 工作区代理、Squad 多代理模式和 MXC 沙箱隔离。 [1][3][4]

## 来源

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. 发布于 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (访问于 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (访问于 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. 发布于 2026-11-27. https://www.etnews.com/20261127000331 (访问于 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. 发布于 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (访问于 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. 发布于 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (访问于 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. 发布于 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (访问于 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). 发布于 2026-01. https://www.mk.co.kr/news/business/11923297 (访问于 2026-11-28; tier 2: academic or news)

## 引用本页

Mimirwiki. "Lablup AI:GO." 版本 3c4b3bcc, 2026-11-28. https://mimirwiki.com/zh/wiki/lablup-ai-go

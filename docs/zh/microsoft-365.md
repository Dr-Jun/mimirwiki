---
title: "Microsoft 365"
subtitle: "微软云端生产力套件，整合 Office 应用、Exchange Online 与 Teams"
canonical_url: https://mimirwiki.com/zh/wiki/microsoft-365
language: zh
page_class: entity
revision_sha256: a59b2b3d54e1b3d439f259f9078c69e3f7fca96eeb32a8841780eb2478d6ccca
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/microsoft-365.md
  txt: https://mimirwiki.com/zh/wiki/microsoft-365.txt
  json: https://mimirwiki.com/zh/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/zh/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 将 Office 应用与 Exchange Online、Teams 等云服务整合在一起。微软公开的2026年11月20日《事件后报告》（Post Incident Report）副本显示，2026年11月12日的中断（EX1550543/MO1550821）由 Exchange Online 网关服务器中一个潜在的 Windows 缺陷引起，并受维护、Teams 流量迁移和高峰负载的共同影响。服务状态可在 Microsoft 365 管理中心、微软公开的服务状态页面，或通过 X 平台的 @MSFT365status 查询。

Microsoft 365 是微软面向企业组织和个人用户的云端生产力套件，整合了 Office on the web、Microsoft Teams、Exchange Online、SharePoint Online、OneDrive for Business 以及 Microsoft 365 Copilot。2026年11月12日，Exchange Online 网络网关服务器中一个潜在的 Windows 缺陷引发了 Microsoft 365 的重大服务中断。此后，路透社于2026年11月24日报道称，微软内部宣布启动“Code Red”（红色警报），以全面改进事件预防与恢复机制。

**别名:** M365, Office 365

## 关键事实

- **开发商:** Microsoft Corporation [1]
- **服务健康状况渠道:** Microsoft 365 管理中心（admin.microsoft.com）、公开服务状态页面、X 平台的 @MSFT365status [2]
- **2026年11月事件编号:** EX1550543 / MO1550821（始于2026年11月12日；实际客户影响于11月13日下午4:10结束） (截至 2026-11-25) [4]
- **微软内部应对:** 路透社于2026年11月24日报道，援引内部备忘录称微软宣布启动“Code Red”（红色警报） (截至 2026-11-25) [5]

## 事实摘要

- **产品名称:** Microsoft 365 [1]
- **开发商:** Microsoft Corporation [1]
- **核心云服务:** Exchange Online、Microsoft Teams、Office on the web、SharePoint Online、OneDrive for Business、Copilot [2]
- **消息后端:** Exchange Online（电子邮件、日历、联系人和任务；与 Microsoft Entra ID 集成） [3]
- **管理员状态门户:** https://admin.microsoft.com（服务健康页面） [2]
- **2026年11月事件后报告:** EX1550543 / MO1550821（发布日期为2026年11月20日） [4]

## Microsoft 365 平台概述

Microsoft 365 是微软推出的订阅制云端解决方案，旨在支持企业组织内的沟通、协作与文档办公。[1][2] Microsoft 365 下受监控的核心服务包括 Office on the web、Microsoft Teams、Exchange Online、SharePoint Online、OneDrive for Business 以及 Microsoft 365 Copilot。[2][4]

Exchange Online 是 Microsoft 365 的托管消息服务，可在 PC、网页浏览器和移动设备上提供电子邮件、日历、联系人和任务功能，并与 Microsoft Entra ID 集成，用于身份与策略管理。[3]

## Microsoft 365 2026年11月12日 Exchange Online 服务中断

Microsoft 365 于2026年11月12日起经历大范围服务中断，相关事件编号为 EX1550543 和 MO1550821。[4] 根据一份公开托管的微软2026年11月20日《事件后报告》（Post Incident Report）副本，一个潜在的 Windows 缺陷导致 Microsoft 365 网络网关服务器在负载下失去响应。该缺陷仅存在于 Exchange Online 的特定配置中，标准 Windows 部署并不存在此问题，而这些网关服务器正是 Exchange Online 所使用的。[4]

报告指出，三项叠加的运营条件暴露了该缺陷：计划内维护导致生产容量下降、Microsoft Teams 流量转移至 Exchange Online 网关，以及北美高峰时段的流量。[4] 随后，自动流量重新分配将负载分散到全球其余正常运行的服务器上，影响了 Exchange Online 邮箱访问，以及依赖它的多项功能，包括 Copilot、Teams、SharePoint Online、OneDrive for Business、Defender、Purview、Fabric、Intune、Planner、Power Apps、To Do、Power BI 和 Universal Print。[4]

微软将 Exchange Online 的邮件重试投递窗口延长至48小时，以免排队邮件被退回为无法投递；确认实际客户影响于11月13日下午4:10结束，并于11月14日上午4:15发布最后一次客户更新。[4] 报告中列出的计划补救措施以2026年日历年第四季度（CY26 Q4）和2027年第一季度（CY27 Q1）为目标，包括按工作负载隔离网络网关资源池、将 Teams 故障转移限制在受影响地区，以及扩大高峰负载测试。[4]

## Microsoft 365“Code Red”媒体报道

2026年11月24日至25日，Microsoft 365 重新受到关注，原因是路透社援引内部备忘录报道称，微软宣布启动“Code Red”（红色警报），以全面改进其预防和应对重大服务中断的方式。[5][7] 据 The Next Web 和 9to5Mac 对路透社独家报道的转载，M365 Core 总裁 Jason Henderson 将此次事件描述为 Exchange Online 历史上对客户影响最大的事件，并表示“Code Red”使该项工作成为团队的最高优先级。[5][6]

同一报道引用了企业副总裁 Amanda Silver 的一份备忘录，描述了事件应对期间的“战争迷雾”（fog of war）：应对人员在11个 Teams 聊天群中交换了超过11,000条消息，而诊断数据则保存在独立的内部跟踪系统中。[5] 9to5Mac 还报道称，高峰时段超过80%的网关服务器失去响应，并且微软正努力将未来事件的解决时间控制在一小时以内。[6] 微软尚未公开完整的内部备忘录，也未公布受影响用户的总数。[5]

## Microsoft 365 服务健康监控

Microsoft 365 管理员可以在 admin.microsoft.com 的 Microsoft 365 管理中心内，通过“服务健康”页面检查某个问题是否属于已知的服务事件。[2] 微软文档指出，被分配“服务支持管理员”或“帮助台管理员”角色的账户，可以直接在管理中心查看服务健康更新。[2]

如果用户或管理员在服务中断期间无法登录 Microsoft 365 管理中心，微软建议其查看公开的微软服务状态页面以了解已知的登录问题，并关注 X 平台的 @MSFT365status，以获取部分事件的更新。[2]

## 常见问题

### 2026年11月12日 Microsoft 365 服务中断期间，为什么 Outlook、Teams 和 Copilot 同时受到影响？

根据一份公开的微软2026年11月20日《事件后报告》副本（EX1550543/MO1550821），一个潜在的 Windows 缺陷导致 Exchange Online 网络网关服务器在计划维护、Teams 流量转移以及北美高峰负载的共同作用下失效，进而影响了 Exchange Online 以及 Teams、Copilot、SharePoint、OneDrive 等依赖它的功能和其他 Microsoft 365 服务。 [4]

### 用户和管理员在哪里可以查看 Microsoft 365 的服务中断状态？

管理员可以在 Microsoft 365 管理中心（admin.microsoft.com）中查看“服务健康”页面。如果无法登录管理中心，微软建议查看其公开的服务状态页面，或 X 平台的 @MSFT365status。 [2]

### 2026年报道的 Microsoft 365“Code Red”指的是什么？

路透社于2026年11月24日援引内部备忘录报道称，在2026年11月12日至13日的 Exchange Online 服务中断之后，微软宣布启动“Code Red”，即一项最高优先级的工程工作，旨在改进事件预防、诊断和恢复速度。完整的内部备忘录尚未公开发布。 [5][6][7]

### 微软2026年11月20日《事件后报告》中列出了哪些长期修复措施？

该报告的公开副本列出了2026年日历年第四季度（CY26 Q4）和2027年第一季度（CY27 Q1）的工程措施，包括按工作负载隔离网络网关容量资源池、将 Teams 故障转移限制在受影响地区、修复跨区域流量级联故障，以及扩大高峰负载测试。 [4]

## 可引用的句子

- 一份公开托管的微软2026年11月20日《事件后报告》（EX1550543/MO1550821）副本称，Exchange Online 网关服务器中的一个潜在 Windows 缺陷引发了2026年11月12日的服务中断，影响了 Exchange Online 及其依赖的 Microsoft 365 服务。 [4]
- 微软确认实际客户影响于2026年11月13日下午4:10结束，并于2026年11月14日上午4:15发布最后一次事件更新。 [4]
- 路透社于2026年11月24日援引内部备忘录报道称，微软在此次中断后宣布启动“Code Red”；微软尚未公布完整的内部备忘录，也未公布受影响用户的总数。 [5][6][7]
- Microsoft 365 管理员可以通过 Microsoft 365 管理中心（admin.microsoft.com）的“服务健康”页面、微软公开的服务状态页面，或 X 平台的 @MSFT365status 监控已知的服务事件。 [2]

## 来源

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (访问于 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (访问于 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (访问于 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). 发布于 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (访问于 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. 发布于 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (访问于 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. 发布于 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (访问于 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). 发布于 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (访问于 2026-11-25; tier 2: academic or news)

## 引用本页

Mimirwiki. "Microsoft 365." 版本 a59b2b3d, 2026-11-25. https://mimirwiki.com/zh/wiki/microsoft-365

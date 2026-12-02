---
title: "Grok Bot"
subtitle: "在Slack、Microsoft Teams及已连接业务应用中运行例程与技能的职场AI智能体产品"
canonical_url: https://mimirwiki.com/zh/wiki/grok-bot
language: zh
page_class: entity
revision_sha256: 285119e536cffb112e0113ea761fd50a935817639088f00e7702358b8abf1a8f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/grok-bot.md
  txt: https://mimirwiki.com/zh/wiki/grok-bot.txt
  json: https://mimirwiki.com/zh/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/zh/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> 在2026年11月30日发布的Grok Bot 1.4.0中，Grok新增了事件触发器和过滤器，使例程能够在收到邮件、Slack消息、GitHub更新或Webhook时立即启动，而无需按固定周期轮询。2026年12月1日推出的1.6.0版本进一步优化了例程和语音通话功能，同时媒体报道称事件触发器正从10%的用户起步分阶段推送。官方文档列出了受支持的应用触发器，并指出Slack私信无法触发即时响应，而是采用间隔检查机制。全面推送完成时间及各套餐的可用范围尚待确认。

Grok Bot（也写作GrokBot）是一款职场AI智能体产品，可与Slack、Microsoft Teams、Gmail和GitHub等工具连接，利用云端计算机、可复用技能和自动化例程执行个人与团队的多步骤工作流。

**别名:** GrokBot

## 关键事实

- **产品类型:** 面向个人和团队的职场AI智能体 [1]
- **关键更新:** v1.4.0（2026年11月30日）新增事件触发器与过滤器 [2]
- **已知最新版本:** v1.6.0（2026年12月1日） [2]
- **支持触发的应用:** Slack、GitHub、Teams、Linear、Sentry、PagerDuty、Gmail、Webhook [3]
- **主要限制:** Slack私信采用间隔检查，不支持即时触发 [3]

## 事实摘要

- **产品名称:** Grok Bot（GrokBot） [1]
- **类别:** 职场AI智能体 / 工作流自动化 [1]
- **交互方式:** 聊天、语音通话、语音备忘、Slack、Microsoft Teams [5]
- **执行模型:** 每个Bot配备云端计算机；技能与例程；MCP/API [5]
- **事件触发器发布版:** v1.4.0（2026年11月30日） [2]
- **后续版本:** v1.6.0（2026年12月1日） [2]
- **触发服务:** Slack、GitHub、Teams、Linear、Sentry、PagerDuty、Gmail、Bot邮箱、Webhook [3]
- **推送状态:** 据报道分阶段推送（初始10%，持续扩大） [7]

## Grok Bot概述与职场智能体设计

Grok Bot是一款主动式职场AI智能体产品，旨在融入Slack、Microsoft Teams、Google Drive、Google Calendar、Gmail和Notion等日常沟通与办公应用，与个人和团队协同工作。根据官方文档，每个Bot都可使用专属的云端计算机来操作网站和企业应用，支持通过MCP或API接入自定义工具，并能在共享频道中与其他Bot协作。[1][5]

用户主要通过聊天、语音通话或语音备忘与Grok Bot互动，也可邀请Bot加入Google Meet、Zoom或Teams会议。在2026年11月16日的一篇案例研究中，厂商介绍了在SpaceXSI部署五个职责明确的Team Bot，分别负责端到端会计流程（Provisioning、Billing、Billing Support、Cash Applications和Collections），仅在需要判断或审批时才升级交由人工处理。[1][6]

## Grok Bot技能、例程与演示工作流

Grok Bot围绕“技能”（skills）和“例程”（routines）两项核心原语来组织可重复工作。技能用于保存可复用的指令、所需输入、验证步骤、输出格式以及审批边界，既可以保存在供用户本人名下各Bot共享的私有库中，也可以在补充说明后发布给团队成员使用。[4]

例程则将聊天请求或已保存的工作流转化为按计划或响应事件运行的自动化任务。此外，用户不必用文字逐一编写全部步骤，还可以通过“Teach a task”功能直接演示浏览器操作流程来教导Bot。[1][4]

## Grok Bot 1.4.0事件触发器与技术限制

根据Grok Bot官方更新日志，日期为2026年11月30日的1.4.0版本引入了基于事件的例程触发器和条件过滤器，同时增加了带支出限额的例程购买权限。相比按固定轮询周期唤醒（例如每15分钟检查一次收件箱），事件触发的例程仅在匹配事件到达时运行，从而降低延迟并避免空检查消耗使用额度。[2][7]

官方例程触发器文档列出了Slack、GitHub、Microsoft Teams、Linear、Sentry、PagerDuty、Gmail、Bot自有邮箱收件箱和Webhook的即时事件支持，以及定时检查和应用或网页监控。文档明确了几项关键限制：触发器仅针对新活动生效；Gmail或应用监控触发器必须作为例程的唯一触发器；Slack触发器无法监听私信（DM），因此Bot仍会按固定间隔检查Slack私信。2026年12月1日发布的1.6.0版本新增了当例程的Gmail触发器无法读取邮件时的回退处理机制。[2][3]

## Grok Bot分阶段推送与未确认事项

2026年12月1日，TeslaNorth报道称SpaceX Super Intelligence正在逐步推送Grok Bot 1.4.0的事件触发器功能，文章提及发布幻灯片中标注了初始10%的推送比例，并引述Eric Zakariasson的说法称推送范围正在快速扩大，用户可让自己的Bot更新现有例程。[7]

截至2026年12月2日，实现100%账户覆盖的具体完成时间表以及事件触发器在各订阅方案中的具体分配尚未得到官方确认。同样，社区中关于在Grok Bot与OpenBot等其他智能体平台之间手动迁移任务或技能的非正式报告，并不能证明存在官方跨平台兼容性或自动化迁移支持。[7]

## 常见问题

### Grok Bot 1.4.0有哪些主要变化？

2026年11月30日发布的Grok Bot 1.4.0引入了事件触发器和过滤器，使例程能在已连接应用发生事件时立即启动，而无需依赖固定轮询计划，同时还加入了可选的例程结账权限。 [2]

### Grok Bot中有哪些服务支持即时事件触发器？

Grok Bot官方文档列出了Slack、GitHub、Microsoft Teams、Linear、Sentry、PagerDuty、Gmail、Bot自有邮箱收件箱和Webhook作为事件触发器，同时还提供定时触发器以及应用或网页监控。 [3]

### Slack私信会立即触发Grok Bot例程吗？

不会。官方文档指出Slack触发器无法监听私信，因此Grok Bot改为按定期时间间隔检查Slack私信。 [3]

### Grok Bot的事件触发器是否已向所有用户开放？

2026年12月1日的媒体报道称，事件触发器已从10%的用户开始推送并正在扩大范围，但全面完成日期和各套餐的具体可用情况尚未确认。 [7]

## 可引用的句子

- Grok Bot可连接Slack、Microsoft Teams、Google Drive、Gmail和Notion等职场工具，为每个Bot提供云端计算机及MCP/API支持。 [1][5]
- Grok Bot 1.4.0（2026年11月30日）引入了事件触发器和过滤器，使例程在事件到达时运行，而不必在定时检查上消耗用量。 [2][7]
- 官方文档将Slack、GitHub、Teams、Linear、Sentry、PagerDuty、Gmail、Bot邮箱和Webhook列为触发器，并说明Slack触发器无法监听私信。 [3]
- Grok Bot将可复用指令组织为私有或团队发布的技能，并将自动化执行任务管理为例程。 [4]
- 2026年11月16日的案例研究介绍了SpaceXSI的五个Team Bot在人工审批检查点配合下处理Provisioning、Billing、Billing Support、Cash Applications和Collections工作。 [6]
- Grok Bot 1.6.0（2026年12月1日）新增了Gmail触发器无法读取邮件时的回退行为，而媒体报道称1.4.0事件触发器正从最初10%的用户起步逐步推送。 [2][7]

## 时间线

- 2026-11-16: Grok发布会计案例研究，详细说明五个Team Bot在SpaceXSI配合人工审批步骤运行端到端会计工作流。 [6]
- 2026-11-30: Grok Bot 1.4.0上线，带来基于事件的例程触发器、条件过滤器以及例程购买权限。 [2]
- 2026-12-01: Grok Bot 1.6.0发布，包含Gmail触发器回退处理和语音通话修复，同时媒体报道事件触发器分阶段推送正在扩大。 [2][7]

## 来源

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (访问于 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. 发布于 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (访问于 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (访问于 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (访问于 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (访问于 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. 发布于 2026-11-16. https://grok.com/news/grok-bot-accounting (访问于 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. 发布于 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (访问于 2026-12-02; tier 2: academic or news)

## 引用本页

Mimirwiki. "Grok Bot." 版本 285119e5, 2026-12-02. https://mimirwiki.com/zh/wiki/grok-bot

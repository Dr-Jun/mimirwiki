---
title: "Claude Opus 5.5"
subtitle: "Anthropic 于 2026 年 9 月 22 日发布的 Claude 5.5 系列模型，具备 100 万 token 上下文窗口、12.8 万 token 最大输出，API 模型 ID 为 claude-opus-5-5"
canonical_url: https://mimirwiki.com/zh/wiki/claude-opus-5-5
language: zh
page_class: entity
revision_sha256: 453ebe4f0d0e4e76ee51070d625938505f53946a0a5303ffa10d120a9148d437
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/zh/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/zh/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/zh/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> Claude Opus 5.5（API ID：claude-opus-5-5）是 Anthropic 于 2026 年 9 月 22 日发布的 Claude 5.5 系列模型，支持文本和图像输入、文本输出，具备 100 万 token 上下文窗口，最多可输出 128,000 个 token。2026 年 11 月，一项关于 nanoGPT 调试任务的初步编码研究发现，在改变任务表述后，模型轮次增加了 19%；该结果不同于 API 速率限制。

Claude Opus 5.5（Claude API 模型 ID：claude-opus-5-5）是 Anthropic Claude 5.5 系列中的一款前沿语言模型，于 2026 年 9 月 22 日正式发布。根据 Anthropic 官方模型文档，Claude Opus 5.5 接受文本和图像输入，输出文本，支持 100 万 token 的上下文窗口，单次回复最多可输出 128,000 个 token。2026 年 11 月下旬，研究者 Xinya Du 基于 nanoGPT 调试任务开展的一项初步编码实验（其中全部 81 次运行均得出正确修复，但在改变任务表述方式后，模型轮次增加了 19%），以及开发者之间关于个人订阅用量上限的另一场讨论，使该模型再次引发技术界关注。

**别名:** claude-opus-5-5, Anthropic Claude Opus 5.5, 클로드 오퍼스 5.5

## 关键事实

- **发布日期与 API 模型 ID:** 2026 年 9 月 22 日发布；API 模型 ID：claude-opus-5-5 (截至 2026-09-22) [1]
- **支持的模态:** 文本和图像输入；文本输出 (截至 2026-11-29) [2]
- **上下文窗口与输出上限:** 100 万 token 上下文窗口；最多 128,000 个输出 token (截至 2026-11-29) [2]
- **2026 年 11 月初步编码研究:** nanoGPT 调试运行共 81 次，81 次均得出正确修复；根据任务表述不同，模型轮次增加 19% (截至 2026-11-29) [6]

## 事实摘要

- **开发者:** Anthropic [1]
- **模型系列:** Claude 5.5 [1]
- **发布日期:** 2026 年 9 月 22 日 [1]
- **Claude API 模型 ID:** claude-opus-5-5 [2]
- **输入 / 输出:** 文本和图像输入 / 文本输出 [2]
- **上下文 / 最大输出:** 100 万 token / 128,000 token [2]

## 支持的输入、输出与 API 规格

Anthropic 于 2026 年 9 月 22 日推出 Claude Opus 5.5，其模型标识符为 `claude-opus-5-5`，可通过 Claude Developer Platform 调用。[1][2] 官方模型文档规定，该模型支持文本和图像输入、文本输出，上下文窗口为 100 万 token，最大输出长度为 128,000 个 token。[2][3] Anthropic 的工程文档还介绍了引导扩展思考（extended thinking）以及控制 token 成本的方法，同时说明了以每分钟请求数和 token 数衡量的工作区级 API 速率限制。[4][5]

## 如何区分编码实验中的模型轮次与用量指标

2026 年 11 月，与 Claude Opus 5.5 相关的两项讨论在 AI 工程社区中流传：一是研究者 Xinya Du 的初步编码研究，考察任务表述措辞如何影响 Claude Code 的行为；二是个人用户关于订阅消耗的经验性帖子。[5][6] 准确解读这些报告，需要区分三种不同的指标。[4][5][6]

| 指标 | 衡量内容 | 截至 2026 年 11 月的观察范围 |
| --- | --- | --- |
| 实验性模型轮次 | 完成一项基准任务所需的智能体推理/工具调用步骤数 | 在 Xinya Du 2026 年 11 月关于 nanoGPT 调试的初步研究中，81 次运行均得出正确修复；在特定任务表述条件下，模型轮次增加了 19%[6] |
| API 速率限制与 token 成本 | Claude API 上每分钟的请求数/token 数，以及计费的输入、输出和思考 token | 受 Anthropic 公开文档中的 API 层级与思考控制选项约束[4][5] |
| 消费者订阅用量 | 个人用户在消费级套餐中报告的会话上限（经验数据） | 个人使用体验；不能与受控的 API 或基准测试指标等同看待[5] |

## 2026 年 11 月 nanoGPT 任务表述研究的范围

在 2026 年 11 月的初步研究《Does Task Framing Change How Claude Code Works?》中，Xinya Du 基于 81 次 nanoGPT 调试运行测试了 Claude Opus 5.5。[6] 所有 81 次运行均产生了正确的错误修复，但改变任务提示的表述方式后，所需的模型轮次增加了 19%。[6] 由于该测量仅基于一个模型、一个代码库系列（nanoGPT）以及一种特定的提示表述方案，这 19% 的轮次差异严格仅适用于上述实验条件，不能推广到所有编码工作负载。[6]

## 截至 2026 年 11 月尚未核实的复现情况与计费影响

截至 2026 年 11 月 29 日，以下事项仍未经核实：在其他模型或长周期代码仓库上独立复现 19% 的轮次增幅；不同任务表述下实际的 API 计费差异；以及个人用户订阅帖子背后的套餐或会话设置。[5][6]

## 常见问题

### Claude Opus 5.5 支持哪些输入、输出和限制？

该模型于 2026 年 9 月 22 日发布，API ID 为 claude-opus-5-5，支持文本和图像输入、文本输出，上下文窗口为 100 万 token，最多可输出 128,000 个 token。 [1][2][3]

### 2026 年 11 月的编码实验对 Claude Opus 5.5 有何发现？

在 Xinya Du 关于 nanoGPT 调试任务的初步研究中，81 次运行均得出正确修复，而模型轮次数根据任务表述措辞增加了 19%。该结论严格仅适用于该模型、该任务和该实验设置。 [6]

### 实验中的模型轮次与 API 速率限制或订阅上限是同一回事吗？

不是。实验中的模型轮次统计的是特定测试中智能体的步骤数，而 API 速率限制规定的是 Claude Platform 上每分钟的请求数和 token 数，消费者订阅帖子反映的则是个人账户的使用体验。 [4][5][6]

### 开发者如何管理 Claude API 上的推理 token 用量？

Anthropic 提供了关于引导扩展思考和成本控制的文档，并公布了 API 速率限制指南。 [4][5]

## 可引用的句子

- Anthropic 于 2026 年 9 月 22 日发布 Claude Opus 5.5（API 模型 ID：claude-opus-5-5），作为 Claude 5.5 模型系列的一员。 [1][2]
- 官方 Claude Platform 文档列出 Claude Opus 5.5 支持文本和图像输入、文本输出、100 万 token 上下文窗口以及 128,000 token 的最大输出上限。 [2][3]
- 在 Xinya Du 2026 年 11 月关于 nanoGPT 调试任务的初步研究中，81 次运行中有 81 次得出正确修复，而模型轮次根据任务表述措辞增加了 19%。 [6]
- 截至 2026 年 11 月 29 日，跨模型独立复现、实际计费差异以及社区用量传闻背后的个人套餐条件仍未经核实。 [5][6]

## 时间线

- 2026-09-22: Anthropic 正式推出 Claude Opus 5.5（claude-opus-5-5），上下文窗口为 100 万 token，最大输出为 12.8 万 token。 [1][2]
- 2026-11: 研究者 Xinya Du 发布初步研究，使用 Claude Opus 5.5 在 nanoGPT 调试任务上考察 Claude Code 中任务表述的影响。 [6]

## 来源

1. Introducing Claude Opus 5.5. Anthropic. 发布于 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (访问于 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (访问于 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (访问于 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (访问于 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (访问于 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. 发布于 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (访问于 2026-11-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "Claude Opus 5.5." 版本 453ebe4f, 2026-11-29. https://mimirwiki.com/zh/wiki/claude-opus-5-5

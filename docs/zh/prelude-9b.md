---
title: "Prelude 9B"
subtitle: "OpenEuroLLM 联盟发布的 90 亿参数开源多语言基础语言模型"
canonical_url: https://mimirwiki.com/zh/wiki/prelude-9b
language: zh
page_class: entity
revision_sha256: 9acc341a16464ac6f3e62e405745f50aa963a94b99b1dc6a73c38c06c2b43a51
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/prelude-9b.md
  txt: https://mimirwiki.com/zh/wiki/prelude-9b.txt
  json: https://mimirwiki.com/zh/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/zh/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9B 是 OpenEuroLLM 联盟以 Apache 2.0 许可证开源的稠密基础语言模型，拥有 90.95 亿参数。该模型在 CINECA 的 Leonardo 超级计算机上使用约 10 万亿个词元训练，涵盖以欧洲语言为主的 35 种语言，并公开检查点、训练数据、配置和评测结果，供后续微调使用。

Prelude 9B 是一款拥有 90.95 亿参数的稠密纯文本基础语言模型，由欧盟共同资助的 OpenEuroLLM 联盟以 Apache 2.0 许可证发布。该模型沿用 Qwen3 的仅解码器 Transformer 架构，内部代号为 baby，在 CINECA 的 Leonardo 超级计算机上使用 1,024 块 GPU，以约 10 万亿个词元完成训练。该模型定位为供下游微调使用的研究基础，不面向聊天助手场景。随模型公开的材料包括模型检查点、预热与稳定阶段的训练数据、数据打包代码、训练日志和基准评测结果。

**别名:** Prelude 9B 基础版, openeurollm/prelude-base, OpenEuroLLM Prelude

## 关键事实

- **开发者:** OpenEuroLLM 联盟 [1]
- **参数量:** 90.95 亿（稠密模型） [4]
- **训练词元数:** 约 10 万亿 [1]
- **上下文长度:** 训练时为 4K，后扩展至 256K [1]
- **许可证:** Apache 2.0 [2]

## 事实摘要

- **开发者:** OpenEuroLLM 联盟（欧盟资助编号 101195233） [1]
- **模型类型:** 稠密自回归仅解码器 Transformer [2]
- **参数量:** 90.95 亿 [4]
- **基础架构:** Qwen3（36 层，隐藏维度为 4,096） [2]
- **分词器:** 256K SentencePiece BPE（词表含 262,145 个词元） [2]
- **训练算力:** CINECA 的 Leonardo 超级计算机，256 个节点、1,024 块 GPU [2]
- **数据准备平台:** EuroHPC LUMI 超级计算机 [3]
- **语言:** 数据分析涵盖 35 个语言组（目标语言为 36 种） [4]
- **知识截止时间:** 2025 年底 [1]
- **许可证:** Apache 2.0 [2]

## Prelude 9B 的架构与训练配置

Prelude 9B 是一款拥有 90.95 亿参数的稠密纯文本自回归 Transformer，整体沿用 Qwen3 架构，输入嵌入与输出嵌入不共享权重。[2][4] 模型共有 36 层，隐藏维度为 4,096，SwiGLU 前馈网络的隐藏维度为 12,288。模型采用 32 个注意力头和 8 个键值组（每个头的维度为 128），使用旋转位置嵌入（RoPE，基数为 100,000）、RMSNorm 与查询和键归一化（QK-norm），以及 BF16 精度。[2]

OpenEuroLLM 针对欧洲语言训练了一个定制的 256K 词表 SentencePiece BPE 分词器。其词表包含 262,145 个词元，填充后为 262,272 个，另提供 128K/131K 版本。[1][2] 训练在 CINECA 的 Leonardo 超级计算机上使用 256 个节点（1,024 块 GPU），共进行了 1,192,093 次迭代，处理约 10 万亿个词元。训练采用预热、稳定、衰减（WSD）学习率调度，其中预热与稳定阶段使用 8 万亿个词元，退火阶段使用 2 万亿个词元，随后将上下文长度从 4K 个词元扩展至 256K 个词元。[1][2][3]

## Prelude 9B 的训练数据与欧洲语言构成

Prelude 9B 的训练语料在 EuroHPC LUMI 超级计算机上制备，处理过程包括去除与评测基准重叠的数据，以及遮蔽个人可识别信息（PII）。[3] OpenEuroLLM 的交互式数据分析显示，公开数据共包含约 9.79 万亿个词元（9,786,924,145,585），分布在 11 个数据集系列和 35 个语言组中。项目概览列出 36 种目标欧洲语言，模型卡则列出 41 个语言与书写系统代码。[2][4][5]

| 数据集系列 | 公开数据词元数 | 占比 |
| --- | --- | --- |
| `dclm-1.0` | 3.49 万亿 | 35.7% |
| `nemotron-cc-1.0` | 2.50 万亿 | 25.6% |
| `finepdfs-1.0.0` | 1.31 万亿 | 13.3% |
| `hplt-3.0` | 9,797 亿 | 10.0% |
| `nemotron-cc-tower+-0.1` | 4,558 亿 | 4.7% |
| `nemotron-cc-opus-1.1` | 3,547 亿 | 3.6% |
| `finepdfs-edu-1.0.0` | 2,842 亿 | 2.9% |
| `starcoder-0.0.0` | 2,769 亿 | 2.8% |
| `olmo-mix-1124` / `megamath` / `finemath` | 合计 1,338 亿 | 1.4% |

从整体构成来看，英语文本、数学和代码约占训练数据的 80%，其余约 20% 分布于其他欧洲语言。[1][2]

## Prelude 9B 的公开资源与联盟评测

OpenEuroLLM 以 Apache 2.0 许可证发布了 Prelude 9B，同时公开了退火前（`pre-anneal`）和退火后（`post-anneal`）模型分支、每隔 2,400 次迭代保存的中间检查点、预热与稳定阶段使用的 `baby` 训练数据集、数据打包代码仓库 `training-data-packer`、Weights & Biases 日志及评测得分。[1][2][6][8][9] 据联盟介绍，用于退火和上下文扩展的 `flag` 数据集仍在打包，计划于 2026 年 12 月发布。[1][3]

根据 OpenEuroLLM 自有评测面板的数据，在 7 组经过数据去污染处理的多语言基准测试中（评分范围为 0 至 1），`Prelude-base 9B` 的平均得分为 0.67（ARC Challenge MT 为 0.48、Belebele 为 0.87、Global MMLU 为 0.66、INCLUDE 为 0.62、MultiBLiMP 为 0.94、XCSQA 为 0.44、xHellaSwag 为 0.65）。联盟公布的其他模型平均得分为 Apertus 8B 0.63、EuroLLM 9B 0.58、Llama 3.1 8B 0.59，以及 Qwen3.5 9B 0.67。[7] OpenEuroLLM 还分别发布了英语、德语、挪威语（NorEval）和芬兰语（FIN-bench）评测套件，并指出 Prelude 兼容 `transformers`、`vLLM` 和 `SGLang`。[1][2][7]

## Prelude 9B 的局限与待发布项目

OpenEuroLLM 表示，Prelude 9B 仅是用于预测下一个词元的预训练基础模型，未经过指令微调、对齐或安全过滤。[1] 模型没有拒答机制，未经过对话微调，也不具备实时信息访问或工具调用能力。其知识截止时间为 2025 年底。在进一步微调并采取安全缓解措施之前，不应将其直接部署为聊天机器人或用于高风险决策。[1]

截至 2026 年 12 月 4 日，指令微调模型（`prelude-instruct`）仍在开发中，项目页面还列出了一款即将推出的 320 亿参数稠密模型。[1][4] 由于联盟公告页面未单独注明发布日期，`prelude-instruct` 的公开发布日期、其余退火及上下文扩展数据何时全部发布，以及是否已有独立第三方复现基准评测结果，均尚未得到确认。[1][3]

## 常见问题

### 什么是 Prelude 9B？

Prelude 9B 是欧盟共同资助的 OpenEuroLLM 联盟首款正式发布的开源基础语言模型。该模型拥有 90.95 亿参数，采用稠密架构，仅处理文本，并以 Apache 2.0 许可证发布。 [1][2][4]

### Prelude 9B 可以直接用作聊天机器人吗？

不可以。OpenEuroLLM 指出，Prelude 9B 是预训练基础模型，未经过指令微调、对齐或安全过滤。联盟建议在面向用户部署前进行下游微调并采取安全缓解措施。 [1]

### Prelude 9B 的训练使用了多少种语言和多少个词元？

Prelude 9B 使用约 10 万亿个词元训练，其中预热与稳定阶段使用 8 万亿个，退火阶段使用 2 万亿个。英语文本、数学和代码约占 80%，其他欧洲语言约占 20%。数据分析页面统计了 35 个语言组，项目概览列出了 36 种目标语言。 [1][3][4][5]

### 哪些资源已经公开，哪些仍待发布？

基础模型、退火前后检查点、中间检查点、预热与稳定阶段的数据、数据打包代码和评测得分均已按 Apache 2.0 许可证公开。用于退火和上下文扩展的 `flag` 数据集与 `prelude-instruct` 仍待发布。 [1][3][8][9]

## 可引用的句子

- Prelude 9B 是一款拥有 90.95 亿参数的稠密仅解码器 Transformer，沿用 Qwen3 架构，并以 Apache 2.0 许可证发布。 [2][4]
- OpenEuroLLM 在 CINECA 的 Leonardo 超级计算机上使用 256 个节点（1,024 块 GPU）训练 Prelude 9B，处理了约 10 万亿个词元。 [1][2]
- Prelude 9B 训练时的上下文长度为 4K 个词元，之后扩展至支持 256K 个词元。 [1][2]
- OpenEuroLLM 的预训练数据分析显示，公开数据包含约 9.79 万亿个词元，涵盖 11 个数据集系列和 35 种语言，其中英语文本、数学和代码约占 80%。 [1][5]
- Prelude-base 9B 在 OpenEuroLLM 经过数据去污染处理的 7 组多语言基准测试中，平均得分为 0.67。 [7]

## 时间线

- 2025-12: Prelude 9B 预训练数据的知识截止时间为 2025 年底。 [1]
- 2026-12: OpenEuroLLM 发布 Prelude 9B 的基础模型权重、退火前后检查点、预热与稳定阶段的数据及评测结果，并计划于 2026 年 12 月发布 `flag` 数据。 [1][3][8][9]

## 来源

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (访问于 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (访问于 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (访问于 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (访问于 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (访问于 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (访问于 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (访问于 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (访问于 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (访问于 2026-12-04; tier 3: official site)

## 引用本页

Mimirwiki. "Prelude 9B." 版本 9acc341a, 2026-12-04. https://mimirwiki.com/zh/wiki/prelude-9b

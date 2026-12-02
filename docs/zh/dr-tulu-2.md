---
title: "DR Tulu 2"
subtitle: "艾伦人工智能研究所推出的 40 亿参数开源深度研究智能体，在模拟搜索环境中训练"
canonical_url: https://mimirwiki.com/zh/wiki/dr-tulu-2
language: zh
page_class: entity
revision_sha256: ea31a1ffb05e8306859d6de9eb60239802f0d6503ef9eba9fd5739e9a5afd33d
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/zh/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/zh/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/zh/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> DR Tulu 2 于 2026 年 12 月 1 日发布，将 40 亿参数模型 DR-Tulu2-4B（直接基于 Qwen3.5-4B 通过强化学习进行后训练，未使用监督微调或蒸馏）与用于构建本地模拟搜索环境的独立框架 DR-Anything 结合在一起。Ai2 以 Apache 2.0 协议发布了模型权重，在 GitHub 上公开了训练与评估代码，并发布了技术报告及三个采用 ODC-By 协议的领域数据集（通用网络、科学与金融）。Ai2 报告称，在所对比的开源 DR 智能体中，该模型在 10 项基准测试中的 9 项取得最优成绩，且未观察到模拟到现实（sim-to-real）的差距。

DR Tulu 2（发布模型为 DR-Tulu2-4B）是由艾伦人工智能研究所（Allen Institute for AI，Ai2）与高校合作者共同开发的开源深度研究（deep research，DR）智能体，用于在网络与领域语料库中执行多轮搜索、阅读与信息综合。

**别名:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## 关键事实

- **开发方:** 艾伦人工智能研究所（Ai2）及高校合作者 [4]
- **发布日期:** 2026 年 12 月 1 日 [1]
- **基座模型与规模:** Qwen3.5-4B（40 亿稠密参数，128K 上下文） [4]
- **训练方法:** 通过 DR-Anything 在模拟环境中直接强化学习 [1]
- **模型许可协议:** Apache 2.0（数据集另按 ODC-By 协议许可） [4]

## 事实摘要

- **项目名称:** DR Tulu 2（模型：DR-Tulu2-4B） [1]
- **框架:** DR-Anything（模拟搜索环境生成器） [1]
- **开发方:** Ai2、华盛顿大学、滑铁卢大学、卡内基梅隆大学 [4]
- **发布日期:** 2026 年 12 月 1 日 [1]
- **基座模型:** Qwen3.5-4B [4]
- **参数量:** 40 亿（稠密） [4]
- **训练展开配置:** 128K token 上下文；每次展开最多 150 次工具调用 [4]
- **发布领域:** 通用网络、科学文献、金融文件 [1]
- **模型许可协议:** Apache 2.0 [4]
- **数据集许可协议:** ODC-By（网络、科学与金融语料库） [5]

## DR Tulu 2 概述与 2026 年 12 月发布

DR Tulu 2 于 2026 年 12 月 1 日由艾伦人工智能研究所（Ai2）联合华盛顿大学、滑铁卢大学和卡内基梅隆大学的研究人员发布，是 Ai2“Beyond the Model”活动四项开源发布中的第二项。此次发布包含 40 亿参数智能体模型 DR-Tulu2-4B、环境生成框架 DR-Anything、开源评估与训练代码、技术报告以及三个领域搜索环境。[1][4]

Ai2 将智能体模型与环境框架区分开来：DR-Tulu2-4B 是通过多轮迭代发起搜索查询、打开网页并综合答案的模型，而 DR-Anything 则是用于为训练合成研究问题、验证器（verifier）和本地文档语料库的独立框架。[1][2]

## DR Tulu 2、DR-Anything 与模拟强化学习

使用实时商业网络搜索 API 通过强化学习（RL）训练深度研究智能体时，往往会受到按次计费、速率限制和网络延迟的制约。DR-Anything 通过读取文档集合与少量种子问题，合成有依据的研究问题和评分验证器，并利用智能体可能查询的网页扩展本地可搜索语料库（通过本地 BM25 索引提供服务），从而解决了这一瓶颈。[1][2][3]

DR-Tulu2-4B 直接在 Qwen3.5-4B 上应用强化学习进行后训练，未进行监督微调（SFT），也未从更大的教师模型进行蒸馏。根据 Hugging Face 模型卡信息，该 40 亿稠密参数模型在 128K token 上下文窗口下训练，每次展开最多支持 150 次工具调用，并与本地搜索和网页终端工具交互。[4]

## DR Tulu 2 公布的基准测试与训练效率

Ai2 在其技术报告与发布博文中指出，在涵盖通用网络、金融和科学研究的 10 项基准测试中，DR-Tulu2-4B 在 9 项上取得了所对比开源深度研究智能体中的最先进准确率。Ai2 表示，DR-Tulu2-4B 在这 10 项基准上的平均分比其评估的最强开源基线（带页面摘要器的 Tongyi DeepResearch）高出 9.7 分，并比基于规模大得多的 Nemotron 3 Super 120B-A12B 构建的智能体平均高出 8 分以上。[1][2]

在技术报告的图 4(a) 中，Ai2 对比了在 200 次训练更新时三项任务上的实时网络训练与模拟训练，报告显示模拟训练平均准确率为 38.2，而实时网络训练为 35.4，表明在这些实验中未观察到模拟到现实（sim-to-real）的差距。作者还报告称，将搜索移至离线后，每次展开的搜索等待时间加快了 233 倍（0.8 秒对比 186 秒），实验搜索成本降低了 260 倍（17.52 美元对比 4,548 美元）。[2]

## DR Tulu 2 开源产出、许可协议与未验证局限

Ai2 在 Hugging Face 发布了 DR-Tulu2-4B 模型权重，并在 GitHub 上以 Apache 2.0 协议发布了 Prime-RL 训练配方、Verifiers 评估客户端和本地 BM25 索引构建器，同时需遵循 Ai2 针对研究与教育用途的《负责任使用指南》（Responsible Use Guidelines）。Hugging Face 上配套发布的三个领域数据集（allenai/dr-tulu2-web、allenai/dr-tulu2-science 和 allenai/dr-tulu2-finance）则另行依据 ODC-By 协议分发。[3][4][5][6][7]

截至 2026 年 12 月 2 日，所有准确率与成本数据均来自 Ai2 自身的技术报告与受控实验设置。独立第三方复现、向非英语语言或未见文档分布的泛化能力，以及端到端生产部署服务成本（不同于实验性搜索 API 费用）尚待验证。[2]

## 常见问题

### DR Tulu 2 和 DR-Anything 有什么区别？

DR Tulu 2（发布为 DR-Tulu2-4B）是负责执行搜索并综合答案的 40 亿参数深度研究智能体模型。DR-Anything 则是 Ai2 构建的独立框架，用于自动生成训练问题、验证器和本地模拟搜索环境。 [1][2]

### DR-Tulu2-4B 使用了什么基座模型和训练方法？

DR-Tulu2-4B 直接从 Qwen3.5-4B 出发，在模拟搜索环境中通过强化学习进行后训练，没有使用监督微调（SFT）或来自教师模型的蒸馏。 [4]

### 在 Ai2 的测试中，模拟训练与实时网络搜索训练相比表现如何？

在 Ai2 技术报告图 4(a) 针对三项任务 200 次更新的对比中，模拟训练达到 38.2 的平均准确率，高于实时网络训练的 35.4，同时将搜索等待时间缩短了 233 倍，并将实验搜索成本从 4,548 美元降至 17.52 美元。 [2]

### DR Tulu 2 的权重、代码和数据集适用哪些许可协议？

DR-Tulu2-4B 模型权重和 GitHub 代码库采用 Apache 2.0 协议许可，而发布的三个 Hugging Face 数据集（网络、科学和金融）则采用 ODC-By 协议。 [3][4][5][6][7]

## 可引用的句子

- Ai2 于 2026 年 12 月 1 日发布了 DR Tulu 2（DR-Tulu2-4B）和 DR-Anything，并同步公开了代码、技术报告以及网络、科学与金融环境。 [1][2][3]
- DR-Tulu2-4B 直接基于 Qwen3.5-4B 通过强化学习进行后训练，未使用 SFT 或蒸馏，采用 128K 上下文且每次展开最多调用工具 150 次。 [4][1]
- Ai2 报告称，在所对比的开源深度研究智能体中，其在 10 项基准测试的 9 项上取得最优成绩，并比 Tongyi DeepResearch 平均高出 9.7 分。 [1][2]
- 在 Ai2 图 4(a) 于 200 次更新时针对三项任务的对比中，模拟训练得分为 38.2，实时网络训练为 35.4，且实验搜索速度加快 233 倍、成本降低 260 倍。 [2]
- DR-Tulu2-4B 权重和 GitHub 代码以 Apache 2.0 协议发布，而网络、科学和金融 Hugging Face 数据集则采用 ODC-By 协议许可。 [4][3][5][6][7]

## 时间线

- 2026-12-01: 艾伦人工智能研究所（Ai2）及高校合作者发布 DR Tulu 2（DR-Tulu2-4B）、DR-Anything、技术报告、Apache 2.0 协议代码与权重，以及三个 ODC-By 协议模拟搜索数据集。 [1][2][3][4]

## 来源

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). 发布于 2026-12-01. https://allenai.org/blog/dr-tulu2 (访问于 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). 发布于 2026-12-01. https://allenai.org/papers/dr-tulu2 (访问于 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). 发布于 2026-12-01. https://github.com/allenai/dr-tulu2 (访问于 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. 发布于 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (访问于 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. 发布于 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (访问于 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. 发布于 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (访问于 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. 发布于 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (访问于 2026-12-02; tier 3: official site)

## 引用本页

Mimirwiki. "DR Tulu 2." 版本 ea31a1ff, 2026-12-02. https://mimirwiki.com/zh/wiki/dr-tulu-2

---
title: "Cerebras Systems"
subtitle: "开发晶圆级处理器和推理系统的美国人工智能硬件公司"
canonical_url: https://mimirwiki.com/zh/wiki/cerebras-systems
language: zh
page_class: entity
revision_sha256: f8da0aa6ea19d0739d2fcc31718fe68dfc7336cf4274f236df64d41752383c87
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/zh/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/zh/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/zh/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems（纳斯达克股票代码：CBRS）是一家总部位于加利福尼亚州森尼韦尔的人工智能芯片和计算系统公司，以晶圆级引擎处理器和 CS-3 系统闻名。2026年12月1日，Cerebras 与英伟达宣布开展多年合作，由 NVIDIA Dynamo 协调 GB300 NVL72 机架处理提示词，并由 CS-3 系统生成词元。

Cerebras Systems（纳斯达克股票代码：CBRS）是一家总部位于美国加利福尼亚州森尼韦尔的人工智能硬件公司，设计名为晶圆级引擎（Wafer-Scale Engine，WSE）的人工智能芯片，以及机架级计算系统。其系统面向神经网络训练和低延迟推理，支持将提示词处理与词元生成分开的解耦式推理部署。2026年12月1日，Cerebras Systems 与英伟达（NVIDIA）宣布开展多年合作，将英伟达的加速计算技术和 Dynamo 软件与 Cerebras 系统结合，用于智能体推理。

**别名:** Cerebras, CBRS

## 关键事实

- **总部:** 美国加利福尼亚州森尼韦尔 [5]
- **股票代码:** 纳斯达克：CBRS (截至 2026-12-01) [1]
- **核心处理器:** 晶圆级引擎（Wafer-Scale Engine，WSE-3） (截至 2026-12-03) [6]
- **与英伟达的合作:** 于2026年12月1日宣布 (截至 2026-12-01) [1]

## 事实摘要

- **公司名称:** Cerebras Systems [1]
- **股票代码:** 纳斯达克：CBRS (截至 2026-12-01) [1]
- **总部:** 美国加利福尼亚州森尼韦尔市东阿克斯大道1237号（1237 E. Arques Ave） [5]
- **联合创始人兼首席技术官:** Sean Lie (截至 2026-12-01) [1]
- **当前系统:** CS-3（WSE-3） (截至 2026-12-03) [6]
- **2027年路线图中的系统:** CS-4 和 CS-5 (截至 2026-12-01) [1]
- **集群组件:** CS-X、MemoryX、SwarmX [6]
- **主要合作软件:** NVIDIA Dynamo（用于解耦式推理） (截至 2026-12-01) [1]

## Cerebras Systems 的晶圆级架构与集群设计

Cerebras Systems 以晶圆级引擎（WSE）处理器为核心构建人工智能计算集群，这些处理器安装在上架式 CS 系列节点中。[6] Cerebras 的开发者文档指出，CS-3 系统采用 WSE-3 处理器，引入了新的指令集架构。与 CS-2 系统相比，CS-3 扩大了单指令多数据（SIMD）的处理宽度，核心数量增加了 20%，输入和输出带宽提高了 30%。[6]

Cerebras 晶圆级集群由 CS 系列计算节点、用于存储和流式传输模型权重的 MemoryX 技术、用于互连多个 CS 节点的 SwarmX 技术，以及输入预处理服务器和管理服务器组成。[6] 该架构旨在将神经网络训练和推理扩展到大量计算核心，无需采用传统的分布式 GPU 显存切分方式。[6]

## Cerebras Systems 的解耦式推理方案

Cerebras Systems 在2026年11月17日发布的一篇技术博客文章中介绍了解耦式推理，即将人工智能模型推理的两个阶段交由不同类型的硬件执行。[4] 处理一项推理请求时，预填充（prefill）阶段读取输入提示词并生成模型的中间状态，解码（decode）阶段则逐个生成输出词元。[4]

据 Cerebras Systems 介绍，由 GPU 执行预填充、Cerebras 系统执行解码，可以让供电受限的数据中心提高每兆瓦功率下的词元吞吐量，同时保持 Cerebras 系统的生成速度。[4] Cerebras 报告称，其生产环境中的解耦式部署在 Cerebras Inference Cloud 上保持了相同的生成速度，每兆瓦功率下的词元吞吐量达到原来的五倍。该公司同时指出，实际观测到的提速幅度因工作负载、配置、测试日期和所测模型而异。[4][5]

## Cerebras Systems 与英伟达的多年合作

2026年12月1日，Cerebras Systems 与英伟达共同宣布开展为期多年的战略合作，通过解耦式架构加速智能体推理。[1][2] 同日，英伟达副总裁伊恩·巴克（Ian Buck）在华盛顿特区举行的 GTC 大会上介绍了这项合作，指出 NVIDIA Dynamo 软件将推理任务分配给英伟达和 Cerebras 的系统。[3]

根据两家公司公布的初期部署方案，NVIDIA GB300 NVL72 机架级系统负责提示词处理（预填充），Cerebras CS-3 系统负责词元生成（解码）。NVIDIA Dynamo 协调两个阶段，并在互连集群中传输键值（KV）状态。[1][2] Cerebras 联合创始人兼首席技术官 Sean Lie 表示，推理模型会生成更多词元，智能体也会在不同步骤之间保留更大的上下文，因此结合不同类型硬件的解耦式部署适合智能体服务。[1]

## Cerebras Systems 的2027年路线图与部署进展

Cerebras Systems 与英伟达于2026年12月1日表示，双方的解耦式推理方案将于2026年在 Cerebras Cloud 上提供，客户数据中心的部署工作也已启动。[1][2] 双方的2027年路线图包括将 NVIDIA Vera Rubin NVL72 系统与即将推出的 Cerebras CS-4 和 CS-5 系统搭配使用。两家公司也在探索 NVIDIA NVLink Fusion 和开放式 NVIDIA MGX 机架级架构。[1][2]

截至2026年12月3日，Cerebras Systems 与英伟达的公开公告尚未披露客户的具体安装日期、定价、客户采用范围，或 GB300 NVL72 与 CS-3 联合部署的独立第三方基准测试结果。[1][2][5]

## 常见问题

### Cerebras Systems 开发哪些产品？

Cerebras Systems 开发名为晶圆级引擎（Wafer-Scale Engine，WSE）的晶圆级人工智能处理器、CS-3 等完整计算系统，以及用于人工智能训练和推理的 MemoryX 和 SwarmX 集群基础设施。 [6]

### Cerebras 与英伟达合作中的解耦式推理是什么？

解耦式推理将一项人工智能推理请求分成两个阶段，由不同的硬件处理。NVIDIA GB300 NVL72 系统处理输入提示词（预填充），Cerebras CS-3 系统生成输出词元（解码），两个阶段由 NVIDIA Dynamo 软件协调。 [1][4]

### Cerebras 与英伟达的2027年路线图有哪些内容？

路线图包括将 NVIDIA Vera Rubin NVL72 系统与 Cerebras CS-4 和 CS-5 系统搭配使用，并探索 NVIDIA NVLink Fusion 和开放式 NVIDIA MGX 机架级架构。 [1][2]

### Cerebras 与英伟达的联合方案已经部署了吗？

两家公司于2026年12月1日宣布，客户数据中心的部署工作已经启动，该方案将于2026年在 Cerebras Cloud 上提供。公告未披露具体安装日期和定价。 [1][2]

## 可引用的句子

- Cerebras Systems（纳斯达克股票代码：CBRS）的总部位于美国加利福尼亚州森尼韦尔市东阿克斯大道1237号（1237 E. Arques Ave）。 [1][5]
- Cerebras CS-3 系统采用 WSE-3 处理器，与 CS-2 相比，核心数量增加了 20%，输入和输出带宽提高了 30%。 [6]
- 2026年11月17日，Cerebras 报告称，其生产环境中的解耦式推理部署使每兆瓦功率下的词元吞吐量达到原来的五倍。 [4]
- 2026年12月1日，Cerebras Systems 与英伟达宣布开展多年合作，通过 NVIDIA Dynamo 协调 NVIDIA GB300 NVL72 执行预填充、Cerebras CS-3 执行解码。 [1][2]
- Cerebras 与英伟达的2027年路线图包括将 NVIDIA Vera Rubin NVL72 与 Cerebras CS-4 和 CS-5 系统搭配使用。 [1][2]

## 时间线

- 2026-11-17: Cerebras 发布关于解耦式推理的博客文章，详细介绍其在生产环境中由 GPU 执行预填充、由 Cerebras 系统执行解码的方案。 [4]
- 2026-12-01: Cerebras Systems 与英伟达宣布开展多年合作，使用 GB300 NVL72、CS-3 和 NVIDIA Dynamo 实现解耦式智能体推理。 [1][2][3]

## 来源

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. 发布于 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (访问于 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. 发布于 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (访问于 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. 发布于 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (访问于 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. 发布于 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (访问于 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (访问于 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (访问于 2026-12-03; tier 3: official site)

## 引用本页

Mimirwiki. "Cerebras Systems." 版本 f8da0aa6, 2026-12-03. https://mimirwiki.com/zh/wiki/cerebras-systems

---
title: "基于SSD的GPU内存扩展"
subtitle: "通过高速NVMe固态硬盘与细粒度数据访问软件，将有效GPU内存空间扩展到高带宽内存（HBM）之外的架构"
canonical_url: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
language: zh
page_class: concept
revision_sha256: b91d11ea54923348632dd5dca63fc3699a39d5b4844fe25db5674499c6b914aa
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# 基于SSD的GPU内存扩展

> 基于SSD的GPU内存扩展通过让GPU访问存储在高速NVMe SSD上的细粒度数据，将有效GPU内存扩展到高带宽内存（HBM）之外。2026年11月下旬，铠侠与英伟达演示了一项概念验证：使用NVIDIA GB200 NVL72机架、144块铠侠XD8 7.68 TB SSD（原始SSD容量约1.1 PB）以及NVIDIA SCADA软件，目标规模为2万亿向量。

基于SSD的GPU内存扩展是一种数据中心存储与内存架构，它将大型AI数据集存放在可由GPU直接访问的高速NVMe固态硬盘（SSD）上，从而在不替换高带宽内存（HBM）的前提下，将有效内存空间扩展到HBM容量限制之外。2026年11月25日至27日的地区公告（北美、日本和欧洲）显示，铠侠（Kioxia）与英伟达（NVIDIA）披露了一项机架级概念验证（PoC）：采用一个NVIDIA GB200 NVL72机架（18个服务器节点）、144块铠侠XD8系列7.68 TB E1.S NVMe SSD，原始SSD存储容量合计约1.1 PB，并使用支持512字节细粒度访问的NVIDIA SCADA（Scaled Accelerated Data Access，规模化加速数据访问）软件，目标是支撑一个2万亿向量的数据库。

**别名:** 基于SSD的GPU内存（SSD-backed GPU memory）, SSD 기반 GPU 메모리 확장

## 关键事实

- **PoC机架平台:** NVIDIA GB200 NVL72（18个服务器节点） (截至 2026-11-26) [1]
- **原始SSD存储容量:** 约1.1 PB（144块铠侠XD8 7.68 TB E1.S NVMe SSD） (截至 2026-11-26) [1]
- **软件层与访问粒度:** NVIDIA SCADA（Scaled Accelerated Data Access）；512字节细粒度访问 (截至 2026-11-27) [5]
- **厂商公布的目标规模:** 理论上可处理2万亿向量的数据库 (截至 2026-11-26) [1]

## 事实摘要

- **架构类型:** 由NVMe SSD扩展的有效GPU内存层 [1]
- **合作企业:** 铠侠株式会社（Kioxia Corporation）与英伟达（NVIDIA） [1]
- **机架系统:** NVIDIA GB200 NVL72（18个服务器节点） [4]
- **SSD硬件:** 144块铠侠XD8系列7.68 TB EDSFF E1.S NVMe SSD（原始容量约1.1 PB） [6]
- **软件框架:** NVIDIA SCADA（Scaled Accelerated Data Access）/ Storage-Next计划 [1]
- **相对HBM的角色:** 补充HBM的容量限制；不替代已安装的HBM [5]

## AI系统为何要将GPU内存扩展到HBM之外

现代AI服务器将GPU与高带宽内存（HBM）配对使用，而HBM的物理容量限制了机架能直接在内存中容纳的数据量。[1][5] 随着AI数据集和向量数据库不断增长，仅依靠HBM处理时，工作负载必须被拆分为更小的块，并在GPU内存与速度较慢的存储层之间反复搬运。[1]

基于SSD的GPU内存扩展通过将高密度企业级NVMe闪存驱动器与细粒度GPU数据访问软件相结合来解决这一瓶颈，使SSD能够承载工作数据集中占用大量容量的部分，而HBM继续满足超高速计算内存的需求。[1][5]

## 2026年11月铠侠与英伟达概念验证中“1.1 PB”数字的含义

2026年11月25日至27日，铠侠分别在北美（11月25日）、日本（11月26日）和欧洲（11月27日）发布地区新闻稿，详细介绍其与英伟达在后者Storage-Next计划（Storage-Next initiative）下开展的一项联合概念验证合作。[1][2][3]

| PoC组件 | 规格 | 重要区别 |
| --- | --- | --- |
| 机架架构 | NVIDIA GB200 NVL72（18个服务器节点） | 机架级AI服务器平台 |
| SSD阵列 | 144块铠侠XD8系列7.68 TB E1.S NVMe SSD | 约1.1 PB为原始SSD存储容量，而非已安装的HBM |
| 访问软件 | NVIDIA SCADA（Scaled Accelerated Data Access） | 支持细粒度512字节数据请求 |
| 目标工作负载 | 2万亿向量的数据库 | 厂商公布的潜在处理规模 |

约1.1 PB的容量数字是144块EDSFF E1.S NVMe SSD（按OCP数据中心NVMe SSD规范设计，单盘最高7.68 TB）的原始存储容量总和，而非已安装HBM的容量。[1][5][6]

## NVIDIA SCADA与512字节细粒度GPU访问

传统存储路径会读取大块数据，而当AI工作负载只需要极小的记录时，这些大块读取会浪费带宽。[5] 据铠侠与TrendForce的报道，NVIDIA的规模化加速数据访问（SCADA，Scaled Accelerated Data Access）库使GPU能够以512字节为单位直接向NVMe SSD请求数据，仅检索所需部分，适用于大规模向量数据库及类似的知识密集型AI工作负载。[1][5]

## 截至2026年11月未经证实的延迟与商业化状态

截至2026年11月28日，铠侠与英伟达的合作仍处于概念验证演示阶段；生产环境延迟数据、端到端应用基准测试以及商业可用性时间表尚未公布。[1][5]

## 常见问题

### 什么是基于SSD的GPU内存扩展？

这是一种架构，将企业级NVMe SSD与细粒度GPU数据访问软件相结合，以扩展GPU机架可寻址的有效数据集空间，突破HBM容量限制。 [1][5]

### 铠侠与英伟达演示中的1.1 PB是什么容量？

约1.1 PB是安装在NVIDIA GB200 NVL72机架中的144块铠侠XD8系列7.68 TB E1.S NVMe SSD的原始闪存存储容量。它不是已安装的HBM容量，也不能消除对HBM的需求。 [1][5][6]

### NVIDIA SCADA如何访问SSD上的数据？

NVIDIA的规模化加速数据访问（SCADA，Scaled Accelerated Data Access）软件库使GPU能够向NVMe SSD发出细粒度的512字节数据请求，从而只检索向量数据库等大型数据集中必要的部分。 [1][5]

### 是否有生产延迟基准测试或商业发布日期？

没有。截至2026年11月28日，铠侠与英伟达将此项目作为概念验证演示推出，尚未公布生产服务延迟数据或商业化时间表。 [1][5]

## 可引用的句子

- 在2026年11月25日至27日的地区公告中，铠侠与英伟达披露了一项机架级概念验证，结合了NVIDIA GB200 NVL72机架、144块铠侠XD8 7.68 TB E1.S NVMe SSD（约1.1 PB原始SSD容量）以及NVIDIA SCADA软件。 [1][2][3][4]
- 约1.1 PB的数字代表的是补充HBM的原始NVMe SSD存储容量，而非已安装的HBM容量。 [1][5]
- NVIDIA SCADA支持对NVMe SSD进行细粒度的512字节数据访问，面向2万亿向量数据库等工作负载。 [1][5]
- 铠侠XD8系列SSD采用EDSFF E1.S形态规格，遵循OCP数据中心NVMe SSD规范，单盘容量最高7.68 TB。 [6]

## 时间线

- 2026-11-25: 铠侠美国公司宣布了铠侠与英伟达联合开展的机架级SSD扩展GPU内存概念验证。 [2]
- 2026-11-26: 铠侠株式会社在日本发布相应公告，详细介绍了144块XD8 SSD和NVIDIA SCADA。 [1]
- 2026-11-27: 铠侠欧洲发布地区新闻稿，并公布了TrendForce关于1.1 PB概念验证测试的报道。 [3][5]

## 来源

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). 发布于 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (访问于 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. 发布于 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (访问于 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. 发布于 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (访问于 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (访问于 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. 发布于 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (访问于 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (访问于 2026-11-28; tier 3: official site)

## 引用本页

Mimirwiki. "基于SSD的GPU内存扩展." 版本 b91d11ea, 2026-11-28. https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory

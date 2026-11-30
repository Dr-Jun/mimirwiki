---
title: "3D NAND 闪存"
subtitle: "通过垂直堆叠存储单元提高存储密度的非易失性闪存架构"
canonical_url: https://mimirwiki.com/zh/wiki/3d-nand-flash
language: zh
page_class: concept
revision_sha256: e47bd1235c565ec1f6f41c906aa7c03e0a98a79752eff5ed4984ea203d63b6e9
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/zh/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/zh/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# 3D NAND 闪存

> 3D NAND 闪存通过垂直堆叠存储单元提高单位面积的存储密度，断电后仍可保留数据。SK 海力士 321 层 QLC 客户端 SSD（1 TB 和 2 TB）已商业供货。ISSCC 2027 预告议程列出的研究论文涉及 SK 海力士的 375 层器件、三星的 5XX 层器件和 Solidigm 的 240 层 PLC 器件。

3D NAND 闪存是一种非易失性半导体存储架构，通过将存储单元垂直堆叠成数十至数百层，突破仅靠平面微缩提高密度的限制。三星电子、SK 海力士、铠侠（KIOXIA）和 Solidigm 等主要制造商将垂直堆叠与多比特单元编码相结合，例如 TLC（每单元 3 比特）、QLC（每单元 4 比特）和 PLC（每单元 5 比特），以提高客户端和 AI 数据中心固态硬盘（SSD）的比特密度。截至 2026 年 11 月 30 日，行业进展既包括 SK 海力士 321 层 QLC 客户端 SSD 等产品的商业出货，也包括 ISSCC 2027 预告议程所列的研究论文。

**别名:** 3D NAND, V-NAND, BiCS FLASH

## 关键事实

- **存储器类型:** 垂直堆叠的非易失性 NAND 闪存 [6]
- **存储单元编码:** SLC（1 比特）、MLC（2 比特）、TLC（3 比特）、QLC（4 比特）、PLC（5 比特） [3]
- **SK 海力士 321 层 QLC 供货:** 自 2026 年 4 月起向戴尔供应 PQC21 客户端 SSD（1 TB 和 2 TB） (截至 2026-11-30) [3]
- **ISSCC 2027 第 30 场会议论文:** SK 海力士 375 层、三星 5XX 层、Solidigm 240 层 PLC (截至 2026-11-23) [1]
- **QLC 在客户端 SSD 中的预计占比:** IDC 预计将从 2025 年的 22% 升至 2027 年的 61% (截至 2026-04-08) [3]

## 事实摘要

- **技术类别:** 三维非易失性闪存 [6]
- **早期 3D 闪存发布（铠侠）:** 2007 年推出 BiCS FLASH [6]
- **主要制造商:** 三星电子、SK 海力士、铠侠（KIOXIA）、Solidigm [1]
- **每单元存储比特数:** 1（SLC）、2（MLC）、3（TLC）、4（QLC）、5（PLC） [3]
- **相关学术会议:** IEEE ISSCC 2027（第 30 场会议，2027 年 2 月 17 日） [1]
- **商业 QLC 产品示例:** SK 海力士 PQC21（321 层 QLC，1 TB 和 2 TB） [3]

## 3D NAND 闪存的垂直堆叠、每单元比特数与 SSD 容量

3D NAND 闪存通过垂直堆叠存储单元和缩小横向尺寸来提高存储密度。铠侠于 2007 年随 BiCS FLASH 推出了这一设计构想。[6] 在闪存设计中，三个指标各有含义：垂直堆叠层数表示单个裸片包含多少层存储单元；每单元比特数表示每个存储单元能存储多少比特；成品固态硬盘（SSD）的容量则是由多个 NAND 裸片、控制器和固件组成的整盘所提供的存储容量。[1][3]

SK 海力士的技术文档将 NAND 存储单元分为单层单元（SLC，1 比特）、多层单元（MLC，2 比特）、三层单元（TLC，3 比特）、四层单元（QLC，4 比特）和五层单元（PLC，5 比特）。[3] 每单元存储的比特数越多，相同物理体积可容纳的数据就越多。SLC 缓存等技术会先以每单元 1 比特的模式写入数据，再将数据转移到密度更高的存储单元，以提升写入性能。[3]

## ISSCC 2027 预告议程中的 3D NAND 闪存论文

2026 年 11 月 23 日发布的 ISSCC 2027 预告议程在第 30 场会议（“3D NAND 与 RRAM 存储器”）中列出了四篇 3D NAND 研究论文。该场会议定于 2027 年 2 月 17 日举行。[1] 这些论文属于学术会议上披露的研究成果，商业量产尚未得到确认。[1]

- **论文 30.1（SK 海力士）**：375 层、1 Tb、每单元 3 比特（TLC）的 3D NAND 闪存，I/O 速率为 4.8 Gbps，能效提升 60%。[1]
- **论文 30.2（铠侠）**：128 Gb SLC（每单元 1 比特）3D 闪存，可选 8 kB、4 kB 和 1 kB 页大小，能效为每瓦 440 万次输入/输出操作每秒（4.4M IOPS/W）。[1]
- **论文 30.3（三星电子）**：采用晶圆键合（WF-Bonding）的 5XX 层、1.5 Tb、每单元 3 比特的 3D NAND 闪存，比特密度为 42 Gb/mm²，写入吞吐量为 290 MB/s，I/O 速率为每引脚 6.8 Gb/s。[1]
- **论文 30.4（Solidigm）**：面向超大规模环境中的 SSD 部署，采用浮栅结构的 240 层、2.5 Tb、每单元 5 比特（PLC）3D NAND 闪存，比特密度达到 31 Gb/mm²。[1]

## 3D NAND 闪存的商业供货与 AI 基础设施路线图

除会议论文外，存储器供应商也会公布商业产品的进展，以及面向 AI 工作负载的系统级路线图。[2][3][4][5] 2026 年 4 月 8 日，SK 海力士宣布开始向戴尔科技集团（Dell Technologies）大规模供应 PQC21 客户端固态硬盘（cSSD）。该产品采用 321 层 QLC NAND，提供 1 TB 和 2 TB 两种容量。SK 海力士援引 IDC 的预测称，QLC 在全球客户端 SSD 中的占比将从 2025 年的 22% 升至 2027 年的 61%。[3]

在 2026 年 8 月 4 日至 6 日于美国加利福尼亚州圣克拉拉举行的 FMS 2026（Future of Memory and Storage）上，三星电子介绍了涵盖 zHBM、zNAND-O 和 V10 BV-NAND 的 3D 存储架构构想，旨在应对 AI 上下文长度增加、键值缓存（KV cache）扩大以及数据搬运的能耗瓶颈。[2] SK 海力士还在 2026 年 10 月 28 日发布的第三季度财报中表示，已停止评估 Solidigm 的首次公开募股（IPO），同时继续扩充高附加值服务器存储器产品。[5]

## 3D NAND 闪存条目的资料范围与未确认事项

本文所列技术参数依据 2026 年 11 月 23 日发布的 ISSCC 2027 预告议程，以及截至 2026 年 11 月 30 日已核实的三星电子、SK 海力士和铠侠的官方披露。[1][2][3][4][5][6] ISSCC 2027 的论文在报告前是否会修订，以及 375 层、5XX 层和 240 层 PLC 器件的量产时间、制造良率和商业定价，仍未得到确认。[1]

## 常见问题

### 在 3D NAND 闪存中，堆叠层数、每单元比特数和 SSD 容量有何区别？

堆叠层数表示单个芯片中垂直堆叠了多少层存储单元；每单元比特数表示每个存储单元能存储多少数据，例如 TLC 为 3 比特，QLC 为 4 比特；SSD 容量表示由多个 NAND 裸片和控制器组成的成品固态硬盘的总存储容量。 [1][3]

### ISSCC 2027 预告议程列出了哪些 3D NAND 论文？

ISSCC 2027 预告议程的第 30 场会议列出了 SK 海力士的 375 层 1 Tb TLC 论文、铠侠的 128 Gb SLC 论文、三星电子采用晶圆键合的 5XX 层 1.5 Tb TLC 论文，以及 Solidigm 的 240 层 2.5 Tb PLC 论文。 [1]

### ISSCC 2027 的 3D NAND 论文是否等同于量产公告？

ISSCC 2027 预告议程列出的是计划于 2027 年 2 月在学术会议上发布的研究成果。商业供货另有公告，例如 SK 海力士于 2026 年 4 月公布的 321 层 QLC PQC21 客户端 SSD 出货消息。 [1][3]

### QLC 3D NAND 固态硬盘中的 SLC 缓存是什么？

SLC 缓存将采用多比特 NAND 闪存的固态硬盘中的一部分存储单元暂时设为每单元 1 比特（SLC 模式），以快速写入数据，再将数据转移到密度更高的 QLC 存储区域。 [3]

## 可引用的句子

- 铠侠于 2007 年推出 BiCS FLASH 3D 闪存，采用存储单元垂直堆叠与横向微缩技术。 [6]
- NAND 闪存存储单元按每单元存储的比特数分为 SLC（1 比特）、MLC（2 比特）、TLC（3 比特）、QLC（4 比特）和 PLC（5 比特）。 [3]
- 2026 年 4 月，SK 海力士开始向戴尔科技集团供应采用 321 层 QLC NAND 的 PQC21 客户端 SSD，容量为 1 TB 和 2 TB。 [3]
- 在 2026 年 8 月举办的 FMS 2026 上，三星电子介绍了涵盖 zHBM、zNAND-O 和 V10 BV-NAND 的 3D 存储架构路线图。 [2]
- ISSCC 2027 预告议程的第 30 场会议列出了 SK 海力士（375 层 TLC）、三星电子（5XX 层晶圆键合 TLC）、铠侠（128 Gb SLC）和 Solidigm（240 层 PLC）的论文。 [1]

## 时间线

- 2007: 铠侠推出采用存储单元垂直堆叠技术的 BiCS FLASH 3D 闪存。 [6]
- 2026-04-08: SK 海力士宣布向戴尔科技集团供应 321 层 QLC PQC21 客户端 SSD（1 TB 和 2 TB）。 [3]
- 2026-08-04: 三星电子在 FMS 2026 上介绍涵盖 zNAND-O 和 V10 BV-NAND 的 3D 存储架构构想。 [2]
- 2026-11-23: ISSCC 2027 发布预告议程，列出 SK 海力士 375 层、三星 5XX 层和 Solidigm 240 层 PLC 的 3D NAND 论文。 [1]

## 来源

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. 发布于 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (访问于 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. 发布于 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (访问于 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (访问于 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (访问于 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (访问于 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (访问于 2026-11-30; tier 3: official site)

## 引用本页

Mimirwiki. "3D NAND 闪存." 版本 e47bd123, 2026-11-30. https://mimirwiki.com/zh/wiki/3d-nand-flash

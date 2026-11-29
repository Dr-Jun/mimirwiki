---
title: "GGUF（GGML Universal File，GGML 通用文件格式）"
subtitle: "一种单文件二进制模型格式，用于存储量化张量和推理元数据，供 llama.cpp 等基于 GGML 的运行时使用"
canonical_url: https://mimirwiki.com/zh/wiki/gguf
language: zh
page_class: concept
revision_sha256: 4f2df2bea8e4a10bea037baadbe7198f00fa34dba710888bcb3916f1af6051a7
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/gguf.md
  txt: https://mimirwiki.com/zh/wiki/gguf.txt
  json: https://mimirwiki.com/zh/wiki/gguf.json
  jsonld: https://mimirwiki.com/zh/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF（GGML Universal File，GGML 通用文件格式）

> GGUF（GGML Universal File）是一种单文件二进制格式，用于存储模型张量和 llama.cpp 等基于 GGML 运行时的推理元数据。2026 年 11 月 27 日，Malspark 报告称 Hugging Face 上有五个恶意 GGUF 仓库，扫描时记录的下载次数合计 2,428 次；但平台下载计数可能因多文件获取而重复计算，实际感染数量尚未证实。

GGUF（GGML Universal File）是由 GGML 项目开发的单文件二进制格式，用于存储神经网络模型张量，以及 llama.cpp 等运行时进行本地推理所需的全部键值元数据。GGUF 取代了早期的 GGML 格式，采用可扩展的文件头、元数据区和对齐的张量数据布局，并已在 Hugging Face Hub 等平台上广泛分发。2026 年 11 月 27 日，安全研究平台 Malspark 报告称，其扫描 Hugging Face 后发现五个恶意 GGUF 仓库，截至该报告，这些仓库累计记录 2,428 次下载。此事凸显了文件格式安全与分发者可信度之间的区别。

**别名:** GGUF, GGML Universal File, GGUF 模型文件格式

## 关键事实

- **文件结构:** 单一二进制文件，包含文件头、可扩展的键值元数据、张量信息和张量数据 (截至 2026-11-29) [1]
- **主要生态用途:** 本地量化大语言模型推理（如 llama.cpp），以及 Hugging Face Hub 上的 GGUF 模型元数据展示 (截至 2026-11-29) [2]
- **2026 年 11 月 27 日 Malspark 扫描报告:** Hugging Face 上 5 个恶意 GGUF 仓库，报告发布时合计 2,428 次下载 (截至 2026-11-27) [7]
- **下载计数注意事项:** 当多个 GGUF 文件被一同获取时，Hugging Face 下载次数可能重复计算；实际感染数量尚未证实 (截至 2026-11-29) [3]

## 事实摘要

- **全称:** GGML Universal File（GGUF） [1]
- **来源 / 维护方:** GGML 项目（ggml-org） [1]
- **文件类型:** 自包含的二进制模型与元数据格式 [1]
- **核心组成部分:** 文件头、键值元数据（包括聊天模板）、张量信息、张量数据 [1]
- **分发平台:** Hugging Face Hub 及本地模型仓库 [2]
- **安全背景（2026 年 11 月）:** Malspark 报告了 5 个恶意仓库（扫描时 2,428 次下载）；实际感染数量未经核实 [7]

## GGUF 文件结构与模型分发者可信度的区别

GGML 规范将 GGUF 定义为一种自包含的二进制布局，由文件头、键值元数据对（包括分词器定义和聊天模板）、张量描述符以及原始张量数据组成。[1] Hugging Face Hub 会为 GGUF 仓库原生解析并展示这些元数据。[2] 由于 GGUF 不依赖 Python 的任意代码 pickle 反序列化机制，用户有时会认为 GGUF 文件天然安全，但文件格式特性与上传者可信度是两个不同的安全层面。[4][6][7]

| 安全层面 | 涵盖内容 | 局限与风险 |
| --- | --- | --- |
| 文件格式（GGUF 与 pickle 对比） | GGUF 存储张量和结构化元数据，不执行 Python pickle 字节码 | 诸如 `tokenizer.chat_template` 的元数据字段，以及张量数据之后未解析的尾部字节，仍可能被滥用[1][6][7] |
| 平台扫描 | Hugging Face 对托管仓库运行自动化恶意软件与 pickle 扫描器 | 自动化扫描有其既定的检测范围，无法保证上传内容零恶意[4][5] |
| 分发者与运行时信任 | 核验仓库发布者身份、检查模板，并限制智能体或 shell 的执行权限 | 复制生成的 shell 命令，或在无沙箱环境中运行编程智能体，可能执行攻击者注入的指令[4][7] |

## 2026 年 11 月 27 日 Malspark 调查与下载次数的局限

2026 年 11 月 27 日，安全研究平台 Malspark 发布了对 Hugging Face GGUF 仓库的扫描结果，报告称有五个恶意仓库与两个账户相关，截至报告日期累计下载 2,428 次。[7] 据该报告称，这些仓库结合了被投毒的 Jinja2 `tokenizer.chat_template` 元数据（诱导模型输出或编程智能体的工具调用转向 shell 命令），以及附加在最后一个张量边界之后、被标准运行时忽略的额外载荷。[7]

关键在于，2,428 这一数字是调查时平台记录的下载总量，而非经核实的受感染设备数量。[3][7] Hugging Face 官方下载统计文档明确指出，从同一仓库获取多个 GGUF 文件时，可能按文件计数，相对于独立用户而言会造成计数偏高。[3]

## 平台扫描范围与用户验证做法

Hugging Face 记录了其 Hub 上的多项安全机制，包括恶意软件扫描和 pickle 扫描，同时强调用户仍应评估模型来源、核查发布者账户，并了解本地运行时中的执行权限。[4][5][6] 即使模型文件采用 GGUF 这类非 pickle 的二进制格式，审查内嵌的聊天模板并隔离本地智能体的 shell 权限，仍可降低暴露风险。[4][7]

## 截至 2026 年 11 月的感染规模未经核实

截至 2026 年 11 月 29 日，实际受感染设备数量、这五个被报告仓库在第三方中被再分发或镜像的完整范围，以及对不同本地推理客户端的具体行为影响，仍未得到证实。[3][7]

## 常见问题

### GGUF 文件格式是什么？

GGUF（GGML Universal File）是由 GGML 项目定义的单文件二进制格式，将模型权重（张量）与分词器、聊天模板等推理元数据打包在一起，供 llama.cpp 等运行时使用。 [1][2]

### 为什么 GGUF 格式并不能自动保证模型安全？

虽然 GGUF 避免了 Python pickle 反序列化，但不可信的上传者仍可能滥用聊天模板等元数据字段，或在张量边界之后附加隐藏载荷，因此发布者可信度和运行时执行权限至关重要。 [4][6][7]

### 2026 年 11 月 Malspark 报告中的 2,428 次下载，是否意味着有 2,428 名用户受感染？

不是。2,428 是 Malspark 于 2026 年 11 月 27 日报告时各仓库的下载总计。Hugging Face 文档指出，多文件 GGUF 下载可能导致计数重复，实际感染数量仍未证实。 [3][7]

### Hugging Face 对托管模型记录了哪些安全扫描？

Hugging Face 记录了其 Hub 的安全实践，包括恶意软件扫描和 pickle 扫描，并指导用户核验仓库来源和运行时权限。 [4][5][6]

## 可引用的句子

- GGML GGUF 规范将其定义为单一二进制文件，包含文件头、键值元数据、张量描述符和张量数据，用于本地推理。 [1][2]
- 2026 年 11 月 27 日，Malspark 报告了 Hugging Face 上五个恶意 GGUF 仓库，报告时合计下载 2,428 次，并滥用聊天模板元数据和张量边界之后的尾部数据。 [7]
- Hugging Face 下载统计文档解释，下载多个 GGUF 文件可能产生重复的按文件计数，因此下载总数并不等于独立受感染用户数。 [3]
- 截至 2026 年 11 月 29 日，实际感染数量、完整再分发范围以及跨运行时的影响仍未得到证实。 [3][7]

## 时间线

- 2026-11-27: Malspark 发布调查报告，称 Hugging Face 上有五个恶意 GGUF 仓库，扫描时记录的下载总数为 2,428 次。 [7]

## 来源

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (访问于 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (访问于 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (访问于 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (访问于 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (访问于 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (访问于 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. 发布于 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (访问于 2026-11-29; tier 2: academic or news)

## 引用本页

Mimirwiki. "GGUF（GGML Universal File，GGML 通用文件格式）." 版本 4f2df2be, 2026-11-29. https://mimirwiki.com/zh/wiki/gguf

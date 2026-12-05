---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeek 推出的开放权重多模态混合专家模型，具有 5520 亿基础参数和 1960 亿 Engram 参数"
canonical_url: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
language: zh
page_class: entity
revision_sha256: f56e8b7ab16593a1de6c6c73d2433b20d7044236265a3398da7ea3d5bc54bcf6
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> DeepSeek 于 2026 年 9 月 10 日发布多模态混合专家（MoE）模型 DeepSeek-V4.1-Flash，以 MIT 许可证开放权重，随后于 9 月 17 日发布技术报告（arXiv:2609.19969），并于 10 月 17 日发布 1017 更新（API 模型名为 deepseek-flash）。该模型采用非对称因果编码器–解码器架构，含 5520 亿基础参数（输入激活 80 亿，输出激活 160 亿）和 1960 亿 Engram 参数，共 7480 亿参数，上下文窗口为 100 万个词元。2026 年 12 月 3 日，Axel Labs 演示了使用单块 24 GB RTX 4090 和 468.1 GiB 服务器内存运行 1017 版权重。

DeepSeek-V4.1-Flash 是 DeepSeek 于 2026 年 9 月 10 日发布的开放权重多模态混合专家（MoE）模型，权重采用 MIT 许可证。

**别名:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## 关键事实

- **开发者:** DeepSeek [1]
- **首次发布:** 2026 年 9 月 10 日（1017 更新于 2026 年 10 月 17 日发布） [1]
- **架构:** 非对称因果编码器–解码器混合专家（MoE）架构 + Engram [1]
- **参数量:** 5520 亿基础参数 + 1960 亿 Engram 参数（共 7480 亿） [2]
- **激活参数量:** 输入 80 亿，输出 160 亿 [1]
- **许可证 / 上下文:** MIT 许可证 / 最多 100 万个词元 [3]

## 事实摘要

- **类别:** 多模态混合专家（MoE）语言模型 [1]
- **许可证:** MIT（开放权重） [3]
- **技术报告:** arXiv:2609.19969（2026 年 9 月 17 日） [2]
- **API 模型名称:** deepseek-flash [5]
- **更新版检查点:** DeepSeek-V4.1-Flash-1017（2026 年 10 月 17 日） [4]
- **2026 年 12 月演示:** Axel Labs：单块 RTX 4090 + 468.1 GiB 主机内存 [7]

## 非对称混合专家架构与参数构成

DeepSeek 于 2026 年 9 月 10 日推出 DeepSeek-V4.1-Flash。它是 DeepSeek 新一代多模态架构系列中规模最小的模型，具备原生视觉理解能力。配套技术报告于 2026 年 9 月 17 日发布（arXiv:2609.19969）。[1][2]

该模型采用非对称因果编码器–解码器混合专家（MoE）架构，处理输入时激活 80 亿参数，生成输出时激活 160 亿参数，同时降低键值缓存（KV cache）的内存需求。[1] 技术报告将参数划分为 **5520 亿基础网络参数**和 **1960 亿 Engram 参数**，合计 7480 亿，上下文窗口最长为 100 万个词元。[2]

## 开放权重、1017 更新与 API 访问

DeepSeek 在 Hugging Face 上以 MIT 许可证发布了 DeepSeek-V4.1-Flash 的初始权重。[3] 2026 年 10 月 17 日，DeepSeek 发布了更新版检查点 `DeepSeek-V4.1-Flash-1017`，同时发布 API 文档，注明托管 API 的模型名称为 `deepseek-flash`。[4][5][6] 使用开放权重自行部署和使用 DeepSeek 的托管 API 是两种独立的部署方式。[4][5]

## 2026 年 12 月 3 日的单块 RTX 4090 服务器演示

2026 年 12 月初，DeepSeek-V4.1-Flash 再度登上行业新闻头条。Axel Labs 于 12 月 3 日发布演示，展示了如何使用单块 24 GB NVIDIA GeForce RTX 4090 显卡和一颗 AMD EPYC 9534 服务器处理器运行 `deepseek-ai/DeepSeek-V4.1-Flash-1017`。演示使用了总计 7480 亿参数的权重，沿用发布时的 FP8 + MXFP4 精度，未进行重新量化。[7]

Axel Labs 报告称，使用其 Axel Engine 运行模型时，主机常驻内存占用为 468.1 GiB。在一次有记录的运行中，模型针对单条非思考模式的聊天提示，在 91.61 秒内生成了 6,862 个输出词元。解码速度为每秒 78.76 个词元，端到端速度为每秒 74.91 个词元，后者计入了 4.50 秒的首词元延迟。[7]

## 演示结果的适用范围与尚未验证的说法

Axel Labs 演示报告的吞吐量对应于特定的服务器处理器、468.1 GiB 的主机内存占用、单请求设置及所用提示。[7] 截至 2026 年 12 月 5 日，尚未证实有独立第三方复现该结果，也未证实普通消费级台式电脑能达到同等吞吐量。

## 常见问题

### 为什么 DeepSeek-V4.1-Flash 的参数量有 5520 亿和 7480 亿两种说法？

DeepSeek 的技术报告将 5520 亿基础混合专家（MoE）参数（输入时激活 80 亿，输出时激活 160 亿）与 1960 亿 Engram 参数分开统计。7480 亿是两部分的参数总量。 [1][2][7]

### DeepSeek-V4.1-Flash 是开源的吗？如何通过 API 访问？

DeepSeek 在 Hugging Face 上以 MIT 许可证发布了初始版和 1017 版检查点。访问托管 API 时使用的模型名称为 deepseek-flash。 [3][4][5]

### Axel Labs 在 2026 年 12 月的演示是否表明 DeepSeek-V4.1-Flash 能在普通游戏电脑上运行？

不能据此得出这一结论。演示使用了单块 24 GB RTX 4090 显卡，同时依赖 AMD EPYC 9534 服务器处理器，且主机常驻内存占用达 468.1 GiB，远超普通消费级电脑的典型内存容量。 [7]

### DeepSeek-V4.1-Flash-1017 有哪些变化？

DeepSeek-V4.1-Flash-1017 是 2026 年 10 月 17 日在 Hugging Face 上发布的更新版检查点。DeepSeek 同时更新了 API 发布说明。 [4][5][6]

## 可引用的句子

- DeepSeek 于 2026 年 9 月 10 日以 MIT 许可证发布 DeepSeek-V4.1-Flash。该模型具备原生视觉理解能力，采用非对称因果编码器–解码器混合专家（MoE）架构。 [1][3]
- 技术报告 arXiv:2609.19969 将参数划分为 5520 亿基础参数（输入时激活 80 亿，输出时激活 160 亿）和 1960 亿 Engram 参数，共 7480 亿。模型的上下文窗口为 100 万个词元。 [1][2]
- DeepSeek 于 2026 年 10 月 17 日发布更新版检查点 DeepSeek-V4.1-Flash-1017，托管 API 使用的模型名称为 deepseek-flash。 [4][5][6]
- 2026 年 12 月 3 日，Axel Labs 演示了使用单块 24 GB RTX 4090 显卡和一颗 AMD EPYC 9534 处理器运行 7480 亿参数的 FP8 + MXFP4 权重，主机常驻内存占用为 468.1 GiB。 [7]

## 时间线

- 2026-09-10: DeepSeek 发布 DeepSeek-V4.1-Flash，以 MIT 许可证开放该多模态混合专家（MoE）模型的权重。 [1][3]
- 2026-09-17: DeepSeek 提交技术报告 arXiv:2609.19969，详细介绍 5520 亿基础参数、1960 亿 Engram 参数以及 100 万词元的上下文窗口。 [2]
- 2026-10-17: DeepSeek 发布 DeepSeek-V4.1-Flash-1017 检查点，并更新 deepseek-flash 的 API 文档。 [4][5][6]
- 2026-12-03: Axel Labs 演示使用单块 24 GB RTX 4090 显卡、一颗 AMD EPYC 9534 处理器和 468.1 GiB 主机内存运行 DeepSeek-V4.1-Flash-1017（7480 亿参数）。 [7]

## 来源

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. 发布于 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (访问于 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 发布于 2026-09-17. https://arxiv.org/html/2609.19969 (访问于 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. 发布于 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (访问于 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. 发布于 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (访问于 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. 发布于 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (访问于 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. 发布于 2026-10-17. https://api-docs.deepseek.com/updates/ (访问于 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. 发布于 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (访问于 2026-12-05; tier 3: official site)

## 引用本页

Mimirwiki. "DeepSeek-V4.1-Flash." 版本 f56e8b7a, 2026-12-05. https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash

---
title: "Inkling 2 Mini"
subtitle: "Thinking Machines Lab 为笔记本电脑和工作站本地推理设计的开放权重循环混合专家视觉语言模型"
canonical_url: https://mimirwiki.com/zh/wiki/inkling-2-mini
language: zh
page_class: entity
revision_sha256: 0b2b047199b79ecfefc3c798e0a0d974a2718d31cd73a6c521e3bb65c8f45d53
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/zh/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/zh/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/zh/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/zh/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  ja: https://mimirwiki.com/ja/wiki/inkling-2-mini
  es: https://mimirwiki.com/es/wiki/inkling-2-mini
  de: https://mimirwiki.com/de/wiki/inkling-2-mini
  fr: https://mimirwiki.com/fr/wiki/inkling-2-mini
  pt: https://mimirwiki.com/pt/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  it: https://mimirwiki.com/it/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Inkling 2 Mini（`thinkingmachines/Inkling-2-Mini`）于 2026 年 11 月 20 日以 Apache 2.0 许可证发布，是一个拥有 264 亿参数的循环 MoE 视觉语言模型。每个词元涉及 34 亿个不同的活跃参数和 54 亿次有效权重激活，上下文窗口为 100 万词元。模型原生采用 NVFP4/MXFP8 训练，约占 20 GB，在 DeepSWE v1.1 上得分 48.2%，在 AAv5 上得分 20.1。社区部署包括 Mia's AI Lab 的 DGX Spark TensorFold v3 方案，以及 10.10 GB、每权重 2.5 位的 EXL3 量化版本。

Inkling 2 Mini 是 Thinking Machines Lab 于 2026 年 11 月 20 日发布的开放权重视觉语言模型。Thinking Machines Lab 是由 OpenAI 前首席技术官米拉·穆拉蒂（Mira Murati）领导的人工智能研究公司。该模型采用 24 层循环混合专家（Mixture-of-Experts，MoE）Transformer 架构，共有 264 亿个参数。处理每个词元时，中间 12 层执行三遍，使总层执行次数达到 48 次，涉及 34 亿个不同的活跃参数，折合 54 亿次有效权重激活。模型采用 Apache 2.0 许可证，使用 NVFP4/MXFP8 混合精度，本地运行约占用 20 GB 内存。

**别名:** Inkling 2 Mini, Thinking Machines Lab, 循环 Transformer, 混合专家模型, 开放权重人工智能, 本地大语言模型

## 关键事实

- **发布日期与许可证:** 2026 年 11 月 20 日，Apache 2.0（附可接受使用政策） [1]
- **架构:** 24 层循环 MoE（执行 48 次层运算，每次从 128 个 SwiGLU 专家中选用 8 个） [2]
- **参数规模:** 总计 264 亿个参数，每个词元激活 34 亿个不同的参数，折合 54 亿次有效权重激活 [1]
- **原生精度与占用空间:** 前 20 层采用 NVFP4，后 4 层采用 MXFP8；检查点约 20 GB（4 位 GGUF 为 17.5 GB） [3]
- **主要基准成绩:** DeepSWE v1.1 为 48.2%，SWE-bench Verified 为 79.2%，SWE-bench Pro v2 困难版为 77.9%，AAv5 为 20.1 [1]

## 事实摘要

- **开发者:** Thinking Machines Lab [1]
- **发布日期:** 2026 年 11 月 20 日 [1]
- **模型 ID:** thinkingmachines/Inkling-2-Mini [2]
- **配套研究模型:** thinkingmachines/TML-d24-varloop-research（循环遍数可在 1 至 5 遍之间调整） [2]
- **架构:** 循环稀疏混合专家 Transformer（24 个物理层，48 个逻辑层） [2]
- **参数:** 总计 264 亿个参数，每个词元激活 34 亿个不同的参数，折合 54 亿次有效权重激活 [1]
- **上下文窗口:** 100 万词元 [5]
- **模态:** 支持文本和图像输入，输出文本 [5]
- **数值精度:** 原生 NVFP4（第 0 至 19 层）和 MXFP8（第 20 至 23 层） [1]
- **内存要求:** 原生检查点约 20 GB（建议内存或显存为 32 GB；4 位 GGUF 需要 17 至 18 GB） [5]
- **官方 API 定价:** Tinker 平台上每百万输入词元 0.15 美元、每百万输出词元 0.50 美元、每百万缓存命中词元 0.015 美元 [4]
- **许可证:** Apache 2.0（附模型可接受使用政策） [5]

## 概述与循环混合专家架构

Thinking Machines Lab 是一家位于旧金山的人工智能研究公司，由 OpenAI 前首席技术官米拉·穆拉蒂（Mira Murati）创立并领导。该公司于 2026 年 11 月 20 日发布 Inkling 2 Mini，这是一款面向笔记本电脑和台式工作站本地运行以及自主编程智能体的开放权重视觉语言模型。[1][3] Inkling 2 Mini 源于 Thinking Machines 主线模型的预测性规模扩展序列，定位低于规模更大的 Inkling 2 Small。该模型采用 Apache 2.0 许可证，并附有模型可接受使用政策，支持在 100 万词元的上下文窗口内输入文本和图像。[1][2][5]

Inkling 2 Mini 引入了循环混合专家（Mixture-of-Experts，MoE）Transformer 架构，因而无需单靠输出冗长的思维链（chain of thought，CoT）文本或增加参数量来提升推理能力。[1][2][3] 文本解码器存储 24 个物理层，隐藏维度为 2,304，是 Inkling 2 Small 的 4,608 维的一半。专家的中间层宽度为 1,152。每执行一层，每个词元都会被路由到 128 个 SwiGLU 专家中的 8 个；Inkling 2 Small 则从 384 个专家中选用 8 个。[2] 这 24 个物理层分为四组，每组六层，处理每个词元时共执行 48 次层运算：[1][2]

- **前导块（第 0 至 5 层）**：对每个词元执行一次，将嵌入向量投影为内部表示。[1][2]
- **循环核心块（第 6 至 17 层）**：中间两个六层块对每个词元连续执行三遍，三遍共用同一套存储权重（层执行次数为 `6 + 3 * 12 + 6 = 48`）。[1][2] 在涵盖 28 项评测的内部规模扩展研究中，循环执行中间 12 层在 27 项任务上优于循环执行最后 12 层。在训练第 2,000 步，按损失折算的等效算力增益为 1.51 至 1.91 倍。在 512K 词元的智能体运行轨迹上，无循环的基线模型需要多用 140% 的推理算力，才能达到相同的损失。[1][3]
- **末端块（第 18 至 23 层）**：对每个词元执行一次，对经过迭代细化的内部表示进行解码。[1][2]

每个六层块由五个滑动窗口注意力层（局部窗口为 1,024 个词元）和一个全局注意力层组成。全局注意力层包含对键和值的动态短卷积、24 个查询头、8 个键值头、可学习的相对位置对数分数（logits）、一个可学习的注意力汇聚点（attention sink）和一个输出门控。[2] 第 6 至 17 层的三遍运算共用同一套权重，但 48 次层执行各自拥有独立的键值缓存（KV cache）和短卷积状态。[2] 为在迭代间传递信息，Inkling 2 Mini 在 Kimi 团队于 2026 年提出的注意力残差方案基础上实现了注意力残差。循环核心每一遍都以前导块的输出为起点；第 2 遍和第 3 遍还通过可学习的查询，对上一遍的两个残差块（即“跨遍消息”）执行注意力运算，并利用四个秩为 64 的门控控制器，将上一遍的消息分别混入查询、键、值和 MoE 的输入。[1][2]

Inkling 2 Mini 共存储 264 亿个物理参数，单遍运算激活 34 亿个不同的参数（每个文本词元涉及 31 亿个不同的权重）。三遍循环合计每个词元产生 54 亿次有效权重激活。[1][4][5]

## 专家剪枝、蒸馏修复与原生 NVFP4 训练

为了将具备前沿推理能力的架构压缩到约 20 GB，使其能够装入消费级笔记本电脑的内存，Thinking Machines 调整了主线训练流程，在训练中途对专家进行剪枝，并采用原生低位宽精度训练：[1][3]

1. **剪去三分之二的专家并进行蒸馏修复**：Thinking Machines 从每层有 384 个专家的较宽主线检查点出发，剪去三分之二的专家，使每层只保留 128 个。[1][2][3] 随后，团队使用更大的内部 Inkling 模型对剪枝后的网络进行 1 万亿词元的知识蒸馏，以修复其性能，再进行监督微调（SFT）和使用 2.2 万亿词元的强化学习（RL）。[3] 2. **原生 NVFP4 和 MXFP8 精度**：为避免训练后量化可能降低智能体编程任务的准确率，Thinking Machines 以原生 4 位 NVFP4 精度训练和部署前 20 个物理层，以 8 位 MXFP8 精度训练和部署最后四层。[1][3] 发布的权重与训练时使用相同的数值格式，因此上游混合精度检查点约需 20 GB 内存，且没有训练后量化造成的损失。[3][5] 3. **可用数值配置的推理强度**：模型的聊天模板接受 `reasoning_effort` 参数，可传入具名档位，也可传入 `0.0` 至 `0.99` 的连续浮点值。该值以系统消息的形式加入提示：`none`（`0.0`）、`minimal`（`0.1`）、`low`（`0.2`）、`medium`（`0.7`）、`high`（`0.9`，默认值）、`xhigh`（`0.99`）和 `max`（`0.99`）。[2] 即使设为最低档，内部推理也不会完全关闭。[5]

## 基准测试表现与能效

在以千亿参数以下的开放权重模型为比较对象的 48 项标准化基准测试中，Inkling 2 Mini 在 32 项评测中排名第一。参评模型包括阿里巴巴的稠密模型 Qwen3.8-27B、Google DeepMind 的 Gemma 4 31B、Meta 的 Muse Glimmer，以及 NVIDIA 的 1,245 亿参数模型 Nemotron 3.5 Super VL。[1][2] 在 Artificial Analysis 智能指数 v5.0（AAv5）上，Inkling 2 Mini 得分 20.1，与稠密模型 Qwen3.8-27B 并列。前者的活跃参数约为后者的五分之一，总计算量（活跃参数量乘以词元数）约为后者的 1/2.8，单项任务的实际耗时约为四分之一（9.0 分钟对 38.2 分钟），成本约为六分之一（0.59 美元对 3.53 美元）。成本按 Thinking Machines 官方 Tinker API 费率计算：每百万输入词元 0.15 美元、每百万输出词元 0.50 美元、每百万缓存命中词元 0.015 美元。[1][3][4]

| 基准测试 | 类别 | Inkling 2 Mini（54 亿有效 / 264 亿总计） | Qwen3.8-27B（270 亿，稠密） | Gemma 4 31B（307 亿，稠密） | Muse Glimmer（300 亿，稠密） | Nemotron 3.5 Super VL（120 亿 / 1,245 亿） |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | 综合智能 | 20.1（并列第一） | 20.1（并列第一） | 4.4 | 6.3 | 13.6 |
| Vals Index v2.2 | 企业应用与编程综合能力 | 46.5% | - | - | - | 29.8% |
| DeepSWE v1.1 | 智能体软件工程 | 48.2% | 42.2% | 0.3% | 4.4% | 24.7% |
| SWE-bench Pro v2（困难版） | 高难度软件工程（51 项任务） | 77.9% | 73.8% | 14.2% | 44.3% | 44.1% |
| SWE-bench Verified | 仅使用 Bash 的软件工程 | 79.2% | 77.8% | 46.1% | 76.0% | 71.1% |
| FrontierCode v2.0 | 开源拉取请求（PR）合并 | 15.1% | 14.9% | 0.0% | 1.5% | 6.1% |
| Terminal Bench v4.0 | 终端智能体执行 | 5.6%（并列第一） | 5.6%（并列第一） | 0.0% | 0.5% | 0.0% |
| BrowseComp | 智能体网页浏览（启用上下文压缩） | 79.0% | 61.6% | 37.0% | 63.9% | 78.9% |
| DeepSearchQA | 深度搜索问答 | 85.3% | 79.7% | 61.7% | 74.6% | 77.7% |
| MCP Atlas Public | 模型上下文协议（MCP）工具使用 | 82.7% | 77.3% | 54.2% | 75.5% | 67.7% |
| OmniDocBench v1.6 | 文档视觉理解 | 92.8% | 91.5% | 82.5% | 90.4% | 77.9% |
| LongBench v2 | 长上下文推理 | 66.9% | 52.3% | 52.9% | 33.1% | 62.1% |
| AA-Omniscience v1.1 | 参数化知识的事实准确性与无幻觉表现 | -8.6（63.4%） | -6.4（71.4%） | -48.5（14.5%） | -32.2（16.4%） | -2.9（69.5%） |

斯坦福大学 Hazy Research Lab 和 Scaling Intelligence Lab 的研究人员在 NVIDIA DGX Spark（128 GB）上，采用每瓦智能（Intelligence per Watt）方法进行能效测试。Inkling 2 Mini 在 MXFP8 精度和低推理强度下，每焦耳智能得分为 0.703，高于 Qwen3.6-35B-A3B（NVFP4 下为 0.430）、Gemma-4-26B-A4B（NVFP4 下为 0.159）和 Qwen3.5-27B（INT4 下为 0.036）。[1][3]

循环运算增加了每个词元的顺序推理计算量，而存储的参数总数保持不变，因此模型依靠参数回忆事实的能力仍受其 264 亿权重的容量限制。在 AA-Omniscience v1.1 上，Inkling 2 Mini 得分为 -8.6，无幻觉率为 63.4%；禁用搜索工具后，其表现落后于更稠密的模型。[1][3] 它在多轮对话约束任务上也落后于 Qwen3.8-27B，在 MultiChallenge 和 ComplexConstraints v1.1 上的成绩分别为 50.0% 和 33.4%。在长时间调试过程中，它还可能反复进行相同的推理。[1][5]

## 思维链的可监测性与可变循环研究

循环 Transformer 涉及一个核心人工智能安全问题：模型能否借助潜在空间中的多遍内部循环，在不把推理过程写成文本的情况下完成推理，从而降低思维链（CoT）的可监测性？[1][3] 为支持系统性的监督研究，Thinking Machines 发布了配套的可变循环研究检查点 `thinkingmachines/TML-d24-varloop-research`。该模型经过训练，可对中间 12 层执行 1 至 5 遍运算，推理时可通过 `text_config={"loop_num_passes": N}` 配置循环遍数。Thinking Machines 还与 National Deep Inference Fabric（NDIF）及 Goodfire 合作开展机制可解释性研究。[1][2][3]

Thinking Machines 对可变循环模型进行的可监测性实验得到以下结果：[1][3]

- **无可见思维链时，潜在推理的任务时间跨度扩大**：在禁止模型输出可见思维链词元的情况下，循环从 1 遍增加到 3 遍后，模型的有效任务时间跨度从 16 秒增至 37 秒，超过原来的两倍。循环遍数增至 10 遍（训练中所见最大深度的两倍）时，顺序推理任务的准确率仍在提高。[1][3]
- **思维链压缩与可读性**：随着循环深度增加，模型输出的可见思维链缩短了 50% 以上。人工和自动监测均发现，保留下来的思维链依然可读，并能如实反映推理过程。[1][3]
- **破坏行为与不当行为评测**：在 LinuxArena 控制能力基准测试中，增加循环遍数后，智能体的隐蔽破坏行为未呈上升趋势。[1][3] 在内部安全评测中，Inkling 2 Mini 的一般不当行为率（9.8%）、隐蔽不当行为率（8.3%）和破坏性操作率（10.2%）均低于 Gemma 4 31B、Muse Glimmer、Qwen3.8-27B 和 Nemotron 3.5 Super VL。它在 FORTRESS（对抗测试）和 StrongREJECT 上分别获得 89.5% 和 97.8% 的成绩。[1]

## 本地部署、硬件要求与运行时生态

Inkling 2 Mini 发布当天即获多种云端和本地运行时支持，包括 Thinking Machines 的 Tinker 平台、Hugging Face `transformers`（`AutoModelForMultimodalLM`）、`llama.cpp` 和 Llama App、LM Studio、Unsloth Desktop、面向 Apple 芯片的 MLX、Ollama、EXO，以及面向数据中心 GPU 的 SGLang。同时还提供了用于推测解码的 DSpark 草稿模型。[1][2][3][5][6] Thinking Machines 演示了模型在一台配备 Apple M5 Pro 芯片和 48 GB 统一内存的 MacBook Pro 上，以飞行模式完全离线运行。模型在几分钟内构建了一个可玩的 3D 飞行模拟器，并同时驱动了“Thinkyville”小镇模拟中的 20 个持续运行的自主 AI 村民。[1][3]

| 量化方式或格式 | 约计文件大小 | 最低内存或显存 | 说明与运行时兼容性 |
| --- | --- | --- | --- |
| 上游混合精度（NVFP4 + MXFP8） | 约 20.0 GB | 建议 32 GB | 采用训练时的原生精度，适合统一内存至少为 32 GB 的 Apple 芯片 Mac，或显存至少为 32 GB 的 GPU |
| 8 位 GGUF（`UD-Q8_K_XL` / `Q8_0`） | 约 24.0 GB | 24 GB | 无损等效于完整精度，适用于 llama.cpp 和 Unsloth |
| 4 位 GGUF（`UD-Q4_K_XL` / `IQ4_NL`） | 17.5 至 17.6 GB | 17 至 18 GB | 建议本地运行时采用的 GGUF 量化版本，约需 18 GB 系统内存 |
| 3 位 / 2 位 / 1 位动态 GGUF | 9.0 至 15.0 GB | 9 至 15 GB | 面向配备 16 GB 内存的消费级笔记本电脑的 Unsloth Dynamic 3.0 GGUF 版本 |
| 视觉投影器（`mmproj-F16.gguf`） | 额外 639 MB | 额外 0.7 GB | 以 GGUF 格式处理图像和文档等多模态输入时，需要加装该投影器 |

在 `llama.cpp` 或 Unsloth 中以 GGUF 格式本地运行时，建议将采样参数设为 `temperature = 1.0`、`top_p = 1.0`、`top_k = 0` 和 `min_p = 0.0`，并选用支持循环层布局及逐专家 NVFP4 缩放因子的版本，例如 `ggml-org/Inkling-2-Mini-GGUF` 或 `unsloth/Inkling-2-Mini-GGUF`。[2][6]

## Inkling 2 Mini 的社区部署：DGX Spark TensorFold v3 与 10.10 GB EXL3

上游发布 **Inkling 2 Mini** 后，独立发布者陆续推出优化过的本地推理服务方案和压缩后的衍生检查点。这些方案展示了上游权重、磁盘文件大小、运行时内存占用和特定硬件上的吞吐量之间的区别。[7][8][9][11]

- **采用 TensorFold Zig 引擎的 NVIDIA DGX Spark（Mia's AI Lab，v3 方案，2026 年 11 月 29 日）**：该方案面向单台 NVIDIA DGX Spark（GB10，128 GB 统一内存），使用包含 49 个补丁的 TensorFold Zig/CUDA 引擎、FP8 键值缓存、原生 CUDA 视觉处理，以及 Inco AI 的 `Inkling-2-Mini-DFlash2` 推测解码草稿模型，支持 8 路并发流，每路 262,144 个词元。[7][8][10] 发布者使用本地衍生检查点 `Inkling-2-Mini-Derisked` 进行 `sparkDash` 自然文本测试（温度为 0.7，开启思考，top_k 为 20），报告单流吞吐量为 **72.5 词元/秒**，8 路流合计为 **229.9 词元/秒**（每路 30.5 词元/秒），32K 词元提示的预填充速度为 **5,624.8 词元/秒**。发布者还指出，默认上游检查点在相同设置下的单流吞吐量约为 **69 词元/秒**。[7][8]
- **10.10 GB EXL3 衍生量化版本（`grant-ai/Inkling-2-Mini-EXL3`，2026 年 11 月 29 日更新）**：将 264 亿参数 MoE 模型的专家权重压缩为每权重 `2.49` 位（bpw）的 EXL3，与采用 Block-FP8 的稠密权重及视觉权重、随附的 NVFP4 DFlash2 草稿模型一起打包，总大小为 **10.10 GB（9.41 GiB）**。[9][11] 发布者在 Apple 芯片 **M5 Ultra（64 核）** 上进行的基准测试中开启了思考功能，报告单流解码速度为 **259.8 词元/秒**（代码）、**156.5 词元/秒**（自然文本）和 **182.7 词元/秒**（合并统计），8 路流合计为 **556.3 词元/秒**（合并统计）。[9]

压缩检查点的文件大小与运行时内存峰值是不同的指标。运行时内存还包括随上下文长度和并发数变化的键值缓存及激活值。[7][11] 截至 **2026 年 11 月 30 日**，这些衍生版本仍缺少经确认的同提示、同硬件独立受控复现结果、运行时内存峰值实测数据，以及涵盖多种下游任务的质量对比。[8][9]

## 常见问题

### Inkling 2 Mini 的循环 Transformer 架构如何工作？

Inkling 2 Mini 将解码器的 24 个物理层分成四个六层块。第一个块（第 0 至 5 层）执行一次，中间两个块（第 6 至 17 层）循环执行三遍并共用同一套存储权重，最后一个块（第 18 至 23 层）执行一次。带门控的注意力残差消息在各遍循环之间传递中间信息。每个词元共经历 48 次层运算和 54 亿次有效权重激活，而模型只需存储 24 层，总计 264 亿个参数，其中每个词元涉及 34 亿个不同的活跃参数。 [2]

### 本地运行 Inkling 2 Mini 需要什么硬件？

上游混合精度检查点采用 4 位 NVFP4 和 8 位 MXFP8 原生训练，大小约为 20 GB。Thinking Machines Lab 建议使用至少配备 32 GB 统一内存的 Apple 芯片 Mac，或至少配备 32 GB 显存的 GPU。使用 LM Studio、llama.cpp 或 Unsloth Desktop 加载 4 位 GGUF 量化版（如 UD-Q4_K_XL 或 IQ4_NL，约 17.5 至 17.6 GB）时，模型可在配备 16 至 18 GB 内存的系统上运行；8 位无损 GGUF 需要 24 GB 内存。 [5]

### Inkling 2 Mini 与 Qwen3.8-27B 相比表现如何？

在 Artificial Analysis 智能指数 v5.0 上，Inkling 2 Mini 与阿里巴巴的稠密模型 Qwen3.8-27B 同得 20.1 分。Inkling 2 Mini 在智能体编程和搜索基准测试中表现更好，包括 DeepSWE v1.1（48.2% 对 42.2%）、SWE-bench Verified（79.2% 对 77.8%）和 BrowseComp（79.0% 对 61.6%）。Inkling 2 Mini 每个词元的有效激活参数量为 54 亿，而 Qwen 稠密模型为 270 亿，因此所用计算量约为后者的 1/2.8，完成智能指数任务的耗时约为四分之一（9.0 分钟对 38.2 分钟），单项任务成本约为六分之一（0.59 美元对 3.53 美元）。Qwen3.8-27B 在不借助工具、仅依靠参数回忆事实的测试（AA-Omniscience）及带多项约束的聊天指令任务上得分更高。 [4]

### 与 Inkling 2 Mini 一同发布的 TML-d24-varloop-research 是什么模型？

TML-d24-varloop-research 是一个开放权重研究检查点，采用与 Inkling 2 Mini 相同的 24 层 MoE 架构。它经过可变循环遍数训练，可通过 `loop_num_passes` 参数让中间 12 层执行 1 至 5 遍，测试时最多执行了 10 遍。Thinking Machines Lab 发布该模型，供安全和可解释性研究人员测量潜在空间中的循环运算如何影响思维链长度、可监测性和推理深度。 [2]

### DGX Spark TensorFold v3 部署方案和 10.10 GB EXL3 版本与上游 Inkling 2 Mini 检查点有什么区别？

上游以 NVFP4/MXFP8 混合精度发布检查点，大小约为 20 GB。Mia's AI Lab 的 v3 方案使用 TensorFold 的 Zig 引擎和 DFlash2 草稿模型，在单台配备 128 GB 内存的 NVIDIA DGX Spark 上提供 Inkling 2 Mini 推理服务。其自然文本测试报告的吞吐量为单流 72.5 词元/秒、8 路流合计 229.9 词元/秒。grant-ai 的 EXL3 版本则将模型与随附的草稿模型压缩到 10.10 GB。这是磁盘文件大小，与运行时内存峰值是不同的指标。 [7][8][9][11]

## 可引用的句子

- Thinking Machines Lab 于 2026 年 11 月 20 日以 Apache 2.0 许可证发布 Inkling 2 Mini。该模型采用循环混合专家视觉语言架构，拥有 264 亿个参数，支持 100 万词元的上下文窗口。 [1][2][5]
- Inkling 2 Mini 的解码器有 24 个物理层，每个词元共经历 48 次逻辑层运算。第 0 至 5 层执行一次，第 6 至 17 层使用共享权重和跨遍注意力残差消息循环执行三遍，第 18 至 23 层执行一次。每个词元涉及 34 亿个不同的活跃参数，折合 54 亿次有效权重激活。 [1][2][5]
- 模型经过压缩，每层剪去三分之二的专家，专家数从 384 个减至 128 个。团队使用更大的 Inkling 模型进行 1 万亿词元的蒸馏修复，随后使用 2.2 万亿词元进行强化学习。前 20 层以原生 NVFP4 训练，最后 4 层以 MXFP8 训练，使模型占用约 20 GB。 [1][2][3]
- 在标准化评测中，Inkling 2 Mini 在 DeepSWE v1.1（48.2%）、SWE-bench Pro v2 困难版（77.9%）、SWE-bench Verified（79.2%）、BrowseComp（79.0%）、DeepSearchQA（85.3%）和 OmniDocBench v1.6（92.8%）上领先所有千亿参数以下的开放权重模型，并在 Artificial Analysis 智能指数 v5.0 上与 Qwen3.8-27B 同得 20.1 分。 [1][3][4]
- 在斯坦福大学使用 NVIDIA DGX Spark 开展的每瓦智能评测中，Inkling 2 Mini 的每焦耳智能得分为 0.703，高于 Qwen3.6-35B-A3B（0.430）、Gemma-4-26B-A4B（0.159）和 Qwen3.5-27B（0.036）。 [1][3]
- 配套可变循环检查点 TML-d24-varloop-research 的实验表明，循环从 1 遍增加到 3 遍后，无可见思维链条件下的推理时间跨度从 16 秒增至 37 秒，思维链的可读性得以保持，且未观察到智能体破坏行为增加。 [1][2][3]
- 2026 年 11 月 29 日公布的社区部署包括 Mia's AI Lab 的 DGX Spark TensorFold v3 方案和 grant-ai 的 10.10 GB、每权重 2.5 位的 EXL3 版本。前者使用 Derisked 检查点进行自然文本测试，单流吞吐量为 72.5 词元/秒，8 路流合计为 229.9 词元/秒，上游检查点的单流吞吐量约为 69 词元/秒。后者在 M5 Ultra 上进行了测试。 [7][8][9]

## 时间线

- 2018: Dehghani 等人发表《Universal Transformers》，提出共享权重的循环 Transformer 层的基础概念，后来被 Thinking Machines Lab 引用。 [1]
- 2026-11-20: Thinking Machines Lab 以 Apache 2.0 许可证发布 Inkling 2 Mini 及配套检查点 TML-d24-varloop-research。Transformers、llama.cpp、MLX、SGLang、LM Studio 和 Unsloth 在发布当天即提供支持。 [1]
- 2026-11-21: 独立基准分析确认，Inkling 2 Mini 以 20.1 分位于 Artificial Analysis 智能指数 v5.0 的帕累托前沿。 [3]
- 2026-11-29: Mia's AI Lab 发布 DGX Spark TensorFold v3 部署方案，grant-ai 更新 Inkling 2 Mini 的 10.10 GB、每权重 2.5 位的 EXL3 衍生版本。 [8][9]

## 来源

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. 发布于 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (访问于 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. 发布于 2026-11-20. https://huggingface.co/blog/inkling2mini (访问于 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). 发布于 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (访问于 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. 发布于 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (访问于 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (访问于 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (访问于 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (访问于 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). 发布于 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (访问于 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). 发布于 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (访问于 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (访问于 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (访问于 2026-11-30; tier 2: academic or news)

## 引用本页

Mimirwiki. "Inkling 2 Mini." 版本 0b2b0471, 2026-11-30. https://mimirwiki.com/zh/wiki/inkling-2-mini

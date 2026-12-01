---
title: "Bel-0"
subtitle: "Belfort Labs 推出的研究预览版，通过全同态加密在加密输入上运行 Meta 的 Llama 3.1 8B Instruct"
canonical_url: https://mimirwiki.com/zh/wiki/bel-0
language: zh
page_class: entity
revision_sha256: 03ac8de31632a525d6dd69155d484a01cfb99da100db248c5f1ac39a7308b55d
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/bel-0.md
  txt: https://mimirwiki.com/zh/wiki/bel-0.txt
  json: https://mimirwiki.com/zh/wiki/bel-0.json
  jsonld: https://mimirwiki.com/zh/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 是 Belfort Labs 于 2026 年 11 月 30 日发布的研究预览版，使用具备 128 位安全性的全同态加密（FHE），在加密输入上运行 Meta 的 Llama 3.1 8B Instruct。据 Belfort 测量，使用 8 块 NVIDIA B200 GPU 时，首个词元耗时 4.8 秒，解码速度为每秒 1.7 个词元。预览版的提示词上限为 128 个词元，总上限为 513 个词元，采用共享秘密密钥，仅供测试数据使用，且不提供计算正确性证明。

Bel-0 是 Belfort Labs 于 2026 年 11 月 30 日发布的公开研究预览版。它使用全同态加密（FHE），让 Meta 的 Llama 3.1 8B Instruct 大语言模型直接对加密提示词进行推理。客户端先加密提示词，再将其发送给服务器；服务器直接对密文执行 Transformer 推理，无法读取提示词、中间激活值或回答；客户端收到返回的词元后进行解密。由于公开预览版的所有用户共用一把秘密密钥，且每次只能处理一个请求（提示词最多 128 个词元，总计最多 513 个词元），Belfort 明确规定该预览版仅用于测试数据。

**别名:** Belfort Bel-0, Bel-Zero

## 关键事实

- **开发方与发布日期:** Belfort Labs（2026 年 11 月 30 日发布公开研究预览版） [1]
- **基础语言模型:** Meta 的 Llama 3.1 8B Instruct（2024 年 7 月 23 日发布） [2]
- **加密方案:** 具备 128 位安全性的全同态加密（FHE） [4]
- **公布的速度（8 块 B200）:** 首个词元耗时 4.8 秒，解码速度为每秒 1.7 个词元（Belfort 测量） (截至 2026-11-30) [4]
- **预览版词元限制:** 每次仅处理一个请求，提示词最多 128 个词元，总计最多 513 个词元，使用共享密钥 (截至 2026-11-30) [5]

## 事实摘要

- **开发方:** Belfort Labs [1]
- **发布日期:** 2026 年 11 月 30 日（研究预览版） [1]
- **基础模型:** Meta 的 Llama 3.1 8B Instruct [7]
- **密码学方案:** 全同态加密（FHE，128 位安全性） [4]
- **测试硬件:** 8 块 NVIDIA B200 GPU [4]
- **密钥方案（预览版）:** 共用一把秘密密钥（仅用于测试数据，每把秘密密钥对应约 45 GB 的求值密钥） [5]

## Bel-0 的全同态加密推理架构

Bel-0 将全同态加密（FHE）应用于 Meta 的 Llama 3.1 8B Instruct 模型。全同态加密是美国国家标准与技术研究院（NIST）隐私增强密码学项目研究的一类密码技术，允许在不解密的情况下直接对密文进行计算。[2][6][7] 在 Bel-0 的客户端与服务器架构中（见 Belfort 技术报告图 6），客户端在本地加密提示词，服务器在密文上执行 Transformer 的预填充和词元生成，无法访问明文提示词、中间激活值或输出，最后由客户端解密回答。[2][3]

Belfort 指出，全同态加密可以防止云服务器读取数据内容，但服务器仍能看到请求时间、网络地址和请求载荷大小等常规云服务元数据。用户也仍需信任客户端软件，因为该软件持有密钥，并在加密前接触明文。[5]

## Bel-0 开发方公布的性能、准确性和成本估算条件

Belfort Labs 在 **8 块 NVIDIA B200 GPU** 上自行进行了服务器端测量。在 **128 位安全级别**下，Bel-0 生成首个加密词元耗时 **4.8 秒**（预填充阶段），后续输出的生成速度为**每秒 1.7 个词元**（每个词元约 590 毫秒，生成 100 个词元的回答约需一分钟）。[4] 这些数据对应 8 块 B200 GPU 的硬件配置，计量单位是词元，而非单词。[4]

Belfort 报告称，Bel-0 的加密推理结果与 Llama 3.1 8B 的明文推理结果高度一致。在测试用例中，有 0.028% 选出了不同的下一个词元，这些情况下未归一化分数（logits）的差值最大为 0.015。[4] 在成本比较中（图 9），Belfort 估算，在预计于 2027 年正式发布的多用户服务配置下，每美元最多可处理 **2,800 个词元**。该估算基于多名用户共用一块 B200 GPU 的配置，与公开预览版每次仅处理一个请求的配置不同。[4][5]

## Bel-0 公开预览版的限制和安全边界

Belfort Labs 的限制说明和《连线》（WIRED）于 2026 年 11 月 30 日发布的报道强调了 Bel-0 公开预览版的四项严格限制：[5][8] - **单请求处理与词元上限**：预览版每次只处理一个请求，提示词最多 **128 个词元**，输入与输出合计的上下文最多 **513 个词元**。设置词元上限是因为加密键值缓存（KV cache）占用的 GPU 显存会随上下文增长。预览版不保留对话历史。[5] - **共享秘密密钥**：所有公开预览版用户共用一把秘密密钥，生成该密钥的种子已在附录中公开。这一做法避免了为每位用户存储约 45 GB 的求值密钥。任何获得预览版密文的人都能将其解密，因此该预览版仅适用于非敏感测试数据。[5] - **数据保密与计算证明**：Bel-0 能保护数据的机密性，服务器无法读取提示词或输出，但预览版无法通过密码学手段证明服务器确实按请求执行了计算。[5]

## Bel-0 的资料范围与尚待独立证实的事项

本文所述的 Bel-0 技术测量结果和预览版限制，依据 Belfort Labs 于 2026 年 11 月 30 日发布的博客文章和研究报告、NIST 的全同态加密项目页面、Meta 的 Llama 3.1 8B Instruct 模型卡，以及《连线》（WIRED）的报道。上述来源于 2026 年 12 月 1 日核实。[1][2][3][4][5][6][7][8] 为每位用户分配独立密钥的多用户部署、第三方对性能结果的独立复现、商业定价与上线日期、对长上下文多轮对话的支持，以及 Belfort 关于其为首个端到端加密大语言模型的说法，均尚未得到独立证实。[4][5]

## 常见问题

### Bel-0 是什么？它使用哪个基础模型？

Bel-0 是 Belfort Labs 于 2026 年 11 月 30 日发布的公开研究预览版。它采用具备 128 位安全性的全同态加密（FHE），让 Meta 的 Llama 3.1 8B Instruct 模型直接对加密提示词进行推理。 [1][2][4]

### 可以在 Bel-0 公开预览版中输入敏感的个人或企业数据吗？

不可以。Belfort 明确说明，所有公开预览版用户共用一把秘密密钥，且生成该密钥的种子已公开。任何获得密文的人都能将其解密，因此该预览版仅用于测试数据。 [2][5]

### Belfort 公布的基准测试中，Bel-0 的速度如何？

在使用 8 块 NVIDIA B200 GPU、达到 128 位安全性的条件下，Belfort 测得首个词元耗时 4.8 秒，解码速度为每秒 1.7 个词元（生成 100 个词元约需一分钟）。与 Llama 3.1 8B 的明文推理相比，有 0.028% 的测试用例选出了不同的下一个词元。 [4]

### Bel-0 能证明服务器按要求运行了模型吗？

不能。Belfort 区分了机密性与可验证性。服务器无法读取提示词或输出，但当前预览版不提供密码学证明来确认服务器确实执行了所请求的计算。 [5]

## 可引用的句子

- 2026 年 11 月 30 日，Belfort Labs 发布了 Bel-0 研究预览版。它采用具备 128 位安全性的全同态加密（FHE），在加密输入上运行 Meta 的 Llama 3.1 8B Instruct。 [1][2][4]
- Belfort 使用 8 块 NVIDIA B200 GPU 测得，Bel-0 生成首个词元耗时 4.8 秒，解码速度为每秒 1.7 个词元。 [4]
- Bel-0 公开预览版每次只处理一个请求，提示词最多 128 个词元，上下文总计最多 513 个词元，且不保留对话历史。 [5]
- Bel-0 公开预览版的所有用户共用一把秘密密钥，因此可省去为每位用户存储约 45 GB 的求值密钥，但只能用于测试数据。该预览版也不提供计算正确性证明。 [5]

## 时间线

- 2024-07-23: Meta 发布 Llama 3.1 8B Instruct，后来该模型被用作 Bel-0 的基础模型。 [7]
- 2026-11-30: Belfort Labs 发布采用全同态加密（FHE）的大语言模型 Bel-0 的公开研究预览版，并公布性能测试结果和使用限制。 [1][4][5][8]

## 来源

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. 发布于 2026-11-30. https://belfortlabs.com/blog/bel-0 (访问于 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. 发布于 2026-11-30. https://bel.belfortlabs.com/about/introduction (访问于 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. 发布于 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (访问于 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. 发布于 2026-11-30. https://bel.belfortlabs.com/about/results (访问于 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. 发布于 2026-11-30. https://bel.belfortlabs.com/about/limitations (访问于 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (访问于 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). 发布于 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (访问于 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. 发布于 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (访问于 2026-12-01; tier 2: academic or news)

## 引用本页

Mimirwiki. "Bel-0." 版本 03ac8de3, 2026-12-01. https://mimirwiki.com/zh/wiki/bel-0

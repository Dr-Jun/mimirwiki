---
title: "AWS Trainium"
subtitle: "由亚马逊云科技设计的定制化数据中心AI训练与推理加速器系列"
canonical_url: https://mimirwiki.com/zh/wiki/aws-trainium
language: zh
page_class: entity
revision_sha256: b7d8d25ad71970f9d61d4fba4fd7aeb5170c6f9b5418993dc9245fc8a9b492b5
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/aws-trainium.md
  txt: https://mimirwiki.com/zh/wiki/aws-trainium.txt
  json: https://mimirwiki.com/zh/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/zh/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> 涵盖Trn1、Trn2及3nm工艺的Trainium3代（每台Trn3 UltraServer最多可扩展至144颗芯片），AWS Trainium通过支持PyTorch、JAX、HuggingFace和vLLM的AWS Neuron SDK进行编程。2026年12月1日，在AWS re:Invent大会上，亚马逊推出了限量预览版Trainium3SR，将负责提示词预填充（prefill）的Trainium3与专为词元解码（decode）设计的SRAM芯片配对，据报告在Amazon Ergo模型上每秒最高可输出2,200个词元。亚马逊还表示，Trainium4计划于2027年推出，算力目标是Trainium3的10倍。

AWS Trainium是由亚马逊云科技（AWS）专为Amazon EC2和Amazon Bedrock上的深度学习训练与推理工作负载设计的定制化数据中心人工智能加速器系列。

**别名:** Trainium, Trainium3, Trainium3SR, Trainium4

## 关键事实

- **设计方:** 亚马逊云科技（AWS） [1]
- **Trn3 UltraServer规模:** 最多144颗3nm Trainium3芯片（362 FP8 PFLOPs） [4]
- **Trainium3SR发布日期:** 2026年12月1日（SRAM解码配套芯片） [1]
- **Trainium4目标:** 10倍于Trainium3的算力；计划2027年推出 (截至 2026-12-02) [1]
- **软件栈:** AWS Neuron SDK（PyTorch、JAX、vLLM、NKI） [5]

## 事实摘要

- **产品系列:** AWS Trainium [1]
- **开发商:** 亚马逊云科技（AWS） [1]
- **类别:** 数据中心AI训练与推理加速器 [4]
- **代际演进:** Trn1、Trn2、Trainium3（3nm）、Trainium3SR、Trainium4 [1]
- **Trn3 UltraServer:** 最多144颗芯片；NeuronSwitch-v1；每颗芯片2 TB/s [4]
- **Trainium3SR分工:** Trainium3预填充 + SRAM芯片解码 [1]
- **Trainium4规划:** Trainium3算力的10倍（厂商目标，2027年） [1]
- **SDK:** AWS Neuron SDK [5]

## AWS Trainium概述与AWS自研芯片产品组合

AWS Trainium是亚马逊云科技专门打造的AI加速器系列，用于训练和部署大规模机器学习及生成式AI模型。[1][4] 与面向通用计算的Graviton处理器以及负责安全和网络的Nitro芯片一起，Trainium构成了亚马逊的自研芯片产品组合；亚马逊报告称，该产品组合在2026年第二季度的年化收入运行率已超过250亿美元。[1]

历经多代演进，AWS已先后部署了Trn1实例（最多16颗Trainium芯片及100 Gbps网络）、Trn2 UltraServer，以及基于AWS首款3nm AI芯片Trainium3构建的Trn3 UltraServer。[4][6]

## AWS Trainium3 UltraServer与AWS Neuron SDK

根据AWS EC2官方文档，Amazon EC2 Trn3 UltraServer最多可扩展至144颗Trainium3芯片，提供高达362 FP8 PFLOPs的算力，并通过NeuronSwitch-v1和NeuronLink-v4以每颗芯片2 TB/s的带宽互联，可在EC2 UltraClusters 3.0中横向扩展。[4] AWS表示，与Trn2 UltraServer相比，Trn3 UltraServer可提供最高4.4倍的性能、3.9倍的内存带宽以及4倍的每瓦性能。[4]

Trainium上的工作负载通过AWS Neuron SDK运行，该SDK提供基于开源构建的编译器、运行时、性能分析工具（Neuron Explorer）以及Neuron Kernel Interface（NKI），无需重写代码即可原生支持PyTorch、JAX、HuggingFace Optimum Neuron和vLLM。[4][5]

## AWS Trainium3SR推理架构与Trainium4路线图

2026年12月1日，在AWS re:Invent大会上，亚马逊推出了限量预览版Trainium3SR，旨在解决词元生成阶段的内存带宽瓶颈。[1][2][3] 在Trainium3SR的分离式推理架构中，计算密集型的提示词预填充由Trainium3处理，而专为解码阶段设计的片上SRAM配套芯片负责词元生成，两者通过统一的高速横向扩展网络与SDK协同工作。[1] 亚马逊报告称，其开源权重模型Amazon Ergo在单独使用Trainium3时每秒可生成超过400个输出词元，而与Trainium3SR配对时每秒最高可生成2,200个输出词元。[1][7]

在12月1日的同一场发布中，亚马逊表示，下一代Trainium4加速器计划于2027年推出（预计在2027年下半年），其训练和推理算力目标是Trainium3的10倍。[1]

## AWS Trainium尚未确认的性能与供应细节

截至2026年12月2日，Trainium3、Trainium3SR（包括Amazon Ergo每秒2,200个词元的测试数据）以及Trainium4的10倍算力目标的所有性能对比，均为供应商披露的规格或开发目标。[1][4]

Trainium3SR的独立第三方基准测试、全面上市（GA）日期、实际供应规模，以及Trainium3SR和Trainium4的公开按需定价均尚未得到确认。[1][2]

## 常见问题

### Trainium3和Trainium3SR如何分配AI推理工作负载？

在单一集成软件栈中，Trainium3负责计算密集型的预填充阶段（读取提示词），而Trainium3SR的专用SRAM芯片则负责受内存带宽限制的解码阶段（生成输出词元）。 [1]

### 亚马逊公布的Trainium3SR性能表现如何？

亚马逊报告称，其Amazon Ergo模型在单独使用Trainium3时每秒可输出超过400个词元，与Trainium3SR配对使用时每秒最高可达2,200个输出词元。 [1][7]

### AWS Trainium4目前的进展如何？

亚马逊于2026年12月1日表示，Trainium4的算力目标是Trainium3的10倍，计划于2027年推出，目前尚未进入量产和全面上市阶段。 [1]

### 哪些软件框架支持AWS Trainium？

开发者可使用AWS Neuron SDK，该工具包支持PyTorch、JAX、HuggingFace Transformers与Optimum Neuron、vLLM，以及通过Neuron Kernel Interface（NKI）编写的自定义内核。 [4][5]

## 可引用的句子

- 亚马逊的自研芯片产品组合（Trainium、Graviton和Nitro）在2026年第二季度的年化收入运行率已超过250亿美元。 [1]
- Amazon EC2 Trn3 UltraServer最多可扩展至144颗3nm Trainium3芯片（362 FP8 PFLOPs），单芯片NeuronLink-v4带宽达2 TB/s。 [4]
- 2026年12月1日，亚马逊推出了Trainium3SR，将用于预填充的Trainium3与用于解码的专用SRAM芯片相结合。 [1][2][3]
- 亚马逊报告称，Amazon Ergo在Trainium3与Trainium3SR组合上每秒最高可输出2,200个词元，而单独使用Trainium3时超过每秒400个词元。 [1][7]
- 亚马逊表示，Trainium4计划于2027年推出，其算力目标是Trainium3的10倍。 [1]

## 时间线

- 2026-Q2: AWS自研芯片产品组合（Trainium、Graviton、Nitro）年化收入运行率突破250亿美元。 [1]
- 2026-12-01: 亚马逊在AWS re:Invent上发布Trainium3SR（基于SRAM的解码配套芯片），并更新了Trainium4在2027年实现10倍算力的目标。 [1][2][3]
- 2027: AWS Trainium4的计划发布窗口。 [1]

## 来源

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (访问于 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. 发布于 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (访问于 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (访问于 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (访问于 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (访问于 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (访问于 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). 发布于 2026-12-01. https://www.aboutamazon.com/amazon-ergo (访问于 2026-12-02; tier 3: official site)

## 引用本页

Mimirwiki. "AWS Trainium." 版本 b7d8d25a, 2026-12-02. https://mimirwiki.com/zh/wiki/aws-trainium

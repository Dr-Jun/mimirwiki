---
title: "LTX-2.5"
subtitle: "Lightricks 开发的音视频生成模型系列，通过托管 API、开放权重和 ComfyUI 支持最高 4K 的多镜头输出"
canonical_url: https://mimirwiki.com/zh/wiki/ltx-2-5
language: zh
page_class: entity
revision_sha256: 0f94fbc9a1487304929800dc573af6838c6d0a4633f799ddc95db155a50430db
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/zh/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/zh/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/zh/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 引入了扩散视频解码器和原生多镜头生成，可在切换镜头时保持角色和声音一致。它支持从文本、图像或音频生成最高 4K 的视频，宽高比包括 16:9、9:16、1:1、3:2 和 2:3。Lightricks 按 LTX-2.x 社区许可协议发布开放权重，并提供 ComfyUI 和 LTX-Desktop 工作流。Hugging Face 于 2026 年 11 月 27 日发布的技术文章展示了如何使用 AWS Trainium3 实例的一半资源，在 22 至 23 秒内生成一段 10 秒的音视频片段。

LTX-2.5 是 Lightricks 开发的同步音视频生成式 AI 模型系列，通过托管 API 提供 ltx-2-5-fast 和 ltx-2-5-pro 两个版本，也在 Hugging Face 上发布开放权重的模型检查点，并支持集成本地工作流。

**别名:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## 关键事实

- **开发者与许可协议:** Lightricks 在 Hugging Face 上按 ltx-2.x-community-license-agreement 发布开放权重 (截至 2026-11-29) [2]
- **托管 API 版本:** `ltx-2-5-fast`（速度更快、成本更低）和 `ltx-2-5-pro`（保真度更高），最高支持 4K (截至 2026-11-29) [1]
- **核心能力:** 同步音视频生成、扩散视频解码器、原生多镜头场景生成，以及从文本、图像或音频生成视频 (截至 2026-11-29) [1]
- **AWS Trainium3 基准测试（2026 年 11 月 27 日）:** 模型加载后，Hugging Face 工程团队使用一台配有 64 个 NeuronCore 的 `trn3.48xlarge` 实例的一半资源，在 22 至 23 秒内生成了一段 10 秒的音视频片段 (截至 2026-11-29) [3]

## 事实摘要

- **模型系列:** LTX-2.5（`ltx-2-5-fast`、`ltx-2-5-pro`、开放权重） [1]
- **开发者:** Lightricks [2]
- **输入与输出模态:** 输入为文本、图像、音频或视频，输出为同步音视频 [2]
- **支持的宽高比:** 16:9、9:16、1:1、3:2、2:3（最高 4K） [1]
- **开放权重存储库:** Hugging Face（`Lightricks/LTX-2.5`） [2]
- **开放权重许可协议:** ltx-2.x-community-license-agreement [2]

## 模型架构、版本与多镜头生成能力

**LTX-2.5** 是 Lightricks 开发的音视频联合生成模型系列，采用**扩散视频解码器（Diffusion Video Decoder）**和改进的蒸馏模型，并支持**原生多镜头生成**。模型可在一次生成过程中输出多个连贯的镜头，让角色、光照、视觉风格和声音在镜头切换时保持一致 [1][2]。

根据 Lightricks 的托管 API 文档，LTX-2.5 提供两个版本 [1][5]： - **`ltx-2-5-fast`**：针对生成速度和成本进行优化。在 720p 和 1080p 分辨率下，以 24 或 25 帧/秒生成的视频时长为 6 至 20 秒，以 48 或 50 帧/秒生成的视频时长为 6 至 10 秒。该版本也支持更高的分辨率，最高可达 4K [1]。 - **`ltx-2-5-pro`**：侧重更高的画面保真度，最高支持 4K，涵盖横屏、竖屏和方形画幅，宽高比包括 `16:9`、`9:16`、`1:1`、`3:2` 和 `2:3` [1]。

两个版本均支持文本生成视频、图像生成视频和音频生成视频。在音频生成视频的工作流中，输出时长由输入音频的长度决定 [1]。

## 开放权重、ComfyUI 与 LTX-Desktop

除了提供托管 LTX API 及其更新日志，Lightricks 还在 **Hugging Face** 上按 `ltx-2.x-community-license-agreement` 发布了开放权重的 **LTX-2.5** 模型检查点（`Lightricks/LTX-2.5`，带有 `arxiv:2601.03233` 标签）。这些检查点支持以文本、图像、音频或视频作为条件输入的生成流程 [2][4][5]。

在本地或自托管环境中运行 LTX-2.5 的开发者，可以参考 Lightricks 的开源 LTX 文档、**ComfyUI-LTXVideo** 的 2.5 版专用示例工作流，以及 **LTX-Desktop** 的模型和 LoRA 文档 [4][6][7]。

## 2026 年 11 月 AWS Trainium3 运行案例

**2026 年 11 月 27 日**，Hugging Face 工程师 David Corvoysier、Jingya Huang 和 Sayak Paul 发表技术博客文章 *Taking Trainium3 to the Track: Generating Videos with LTX-2.5*，介绍了如何在配有 64 个 NeuronCore 的 AWS **Trainium3** 实例（`trn3.48xlarge`）上移植和优化 LTX-2.5 [3]。

据该文介绍，团队在适配生成流程并将模型加载到内存后，使用 `trn3.48xlarge` 实例的一半资源，**在 22 至 23 秒内生成了一段带同步音频的 10 秒视频** [3]。该案例展示了开放权重版 LTX-2.5 在定制加速器上的运行情况，与 Lightricks 托管 API 的定价档位无关 [1][3]。

## 使用方式比较与尚未证实的基准结果

从用户角度看，这三种途径各有侧重。**托管 LTX API**（`ltx-2-5-fast`／`ltx-2-5-pro`）提供由服务方管理的 API 端点，用户无须自行管理底层基础设施。**开放权重**（`Lightricks/LTX-2.5`、ComfyUI、LTX-Desktop）允许用户在社区许可协议下，于本地或自托管环境中进行定制并使用 LoRA。**AWS Trainium3** 案例则是使用专用云端加速器的工程演示 [1][2][3][6][7]。

截至 2026 年 11 月 29 日，关于 LTX-2.5 的以下信息仍未得到确认：在相同条件下比较 Trainium3 与其他厂商 GPU 加速器的独立基准测试、完整的跨版本兼容性矩阵，以及实际生产环境中的服务成本比较 [3][5]。

## 常见问题

### LTX-2.5 的托管 API、开放权重和 AWS Trainium3 案例有何区别？

托管 API 提供由服务方管理的 ltx-2-5-fast 和 ltx-2-5-pro 端点，最高支持 4K。Hugging Face 上的开放权重按 ltx-2.x-community-license-agreement 发布，支持自托管的 Python、ComfyUI 和 LTX-Desktop 工作流。Hugging Face 于 2026 年 11 月 27 日发布的 Trainium3 博客文章介绍了在定制加速器上运行该模型的案例。 [1][2][3][6][7]

### LTX-2.5 的原生多镜头生成是什么？

根据 Lightricks 的文档，原生多镜头生成让 LTX-2.5 在一次生成过程中输出多个连贯的镜头，并在镜头切换时保持角色、场景光照、视觉风格和声音一致。 [1]

### Hugging Face 报告了 LTX-2.5 在 AWS Trainium3 上的哪些运行结果？

Hugging Face 工程师在 2026 年 11 月 27 日发布的文章中报告，模型加载后，他们使用一台配有 64 个 NeuronCore 的 AWS trn3.48xlarge 实例的一半资源，在 22 至 23 秒内生成了一段带同步音频的 10 秒 LTX-2.5 视频。 [3]

### Hugging Face 上开放权重的 LTX-2.5 存储库采用什么许可协议？

Hugging Face 上的 Lightricks/LTX-2.5 存储库按 ltx-2.x-community-license-agreement 发布。 [2][4]

## 可引用的句子

- Lightricks 的 LTX-2.5 提供 ltx-2-5-fast 和 ltx-2-5-pro 两个托管 API 版本，支持五种宽高比、最高 4K 的同步音视频输出，以及原生多镜头场景生成。 [1][5]
- 开放权重的 LTX-2.5 模型检查点按 ltx-2.x-community-license-agreement 发布在 Hugging Face（Lightricks/LTX-2.5），同时提供开源文档、ComfyUI 2.5 工作流和 LTX-Desktop 的模型及 LoRA 文档。 [2][4][6][7]
- 2026 年 11 月 27 日，Hugging Face 工程师报告，模型加载后，他们使用一台配有 64 个 NeuronCore 的 AWS Trainium3 trn3.48xlarge 实例的一半资源，在 22 至 23 秒内生成了一段 10 秒的 LTX-2.5 音视频片段。 [3]
- 截至 2026 年 11 月 29 日，LTX-2.5 的独立跨加速器基准测试、完整的跨版本兼容性和实际服务成本比较仍未得到确认。 [3][5]

## 时间线

- 2026-11-27: Hugging Face 工程师发表技术文章，展示如何使用一台 AWS Trainium3 trn3.48xlarge 实例的一半资源，在 22 至 23 秒内生成一段 10 秒的 LTX-2.5 音视频片段。 [3]

## 来源

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (访问于 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (访问于 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. 发布于 2026-11-27. https://huggingface.co/blog/video-trainium3 (访问于 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (访问于 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (访问于 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (访问于 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (访问于 2026-11-29; tier 3: official site)

## 引用本页

Mimirwiki. "LTX-2.5." 版本 0f94fbc9, 2026-11-29. https://mimirwiki.com/zh/wiki/ltx-2-5

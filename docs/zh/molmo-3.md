---
title: "Molmo 3"
subtitle: "艾伦人工智能研究所推出的开源视觉语言模型系列，融合二维和三维视觉定位与空间推理"
canonical_url: https://mimirwiki.com/zh/wiki/molmo-3
language: zh
page_class: entity
revision_sha256: c53e6ebc7a4caa3f6230d0de6674c0c20139915b4644379f96e135be32d55819
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/molmo-3.md
  txt: https://mimirwiki.com/zh/wiki/molmo-3.txt
  json: https://mimirwiki.com/zh/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/zh/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  es: https://mimirwiki.com/es/wiki/molmo-3
  de: https://mimirwiki.com/de/wiki/molmo-3
  fr: https://mimirwiki.com/fr/wiki/molmo-3
  pt: https://mimirwiki.com/pt/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  it: https://mimirwiki.com/it/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3 是艾伦人工智能研究所（Ai2）于 2026 年 12 月 3 日以 Apache 2.0 许可证发布的开放视觉语言模型系列，提供 40 亿和 80 亿参数两个版本。它配备专用点定位头和分割头，支持二维和三维视觉定位、实际尺度深度估计、表面法线估计、视频跟踪和空间推理，并保留通用图像和视频理解能力。

Molmo 3 是艾伦人工智能研究所（Allen Institute for AI，Ai2）于 2026 年 12 月 3 日以 Apache 2.0 许可证发布的开放视觉语言模型（VLM）系列。该系列兼具通用图像和视频理解、三维场景几何理解、二维和三维视觉定位，以及空间推理和具身推理能力。Molmo 3 提供 40 亿和 80 亿参数两个版本（`Molmo3-4B` 和 `Molmo3-8B`），将预训练语言模型和视觉编码器与专用的点定位头和分割头相结合，可输出结构化 JSON 坐标、以实际尺度表示的深度、表面法线、分割掩码和三维边界框。它是 Ai2 开放研究系列 Beyond the Model 的第四项成果，也是该系列的最后一项成果。

**别名:** Molmo3, Molmo3-4B, Molmo3-8B

## 关键事实

- **开发机构:** 艾伦人工智能研究所（Ai2） [1]
- **发布日期:** 2026-12-03 [1]
- **模型规模:** Molmo3-4B 和 Molmo3-8B [4]
- **许可证:** Apache 2.0 [5]
- **主要语言:** 英语 [5]

## 事实摘要

- **开发机构:** 艾伦人工智能研究所（Ai2）及参与合作的高校 [5]
- **发布日期:** 2026-12-03 [1]
- **模型类型:** 视觉语言模型（VLM） [1]
- **已发布的模型权重:** Molmo3-4B、Molmo3-8B [4]
- **输入:** 文本、单张图像、多张图像、视频、点坐标及可选的深度图 [5]
- **视觉定位输出:** 二维和三维点、掩码、深度、法线、轨迹及三维边界框 [5]
- **语言:** 英语 [5]
- **许可证:** Apache 2.0 [5]
- **分发渠道:** Hugging Face、GitHub、vLLM、Ollama [5]

## Molmo 3 概述与发布内容

2026 年 12 月 3 日，艾伦人工智能研究所（Ai2）宣布推出 Molmo 3，作为其由四部分组成的开放研究系列 Beyond the Model 的最后一项成果。[1] Molmo 3 由 Ai2 研究人员与首尔大学、佐治亚理工学院、华盛顿大学、伊利诺伊大学厄巴纳-香槟分校（UIUC）、Thinking Machines Lab、约翰斯·霍普金斯大学及北卡罗来纳大学教堂山分校的研究人员合作开发，将三维几何感知与 Molmo 2 的单图像、多图像及视频通用理解能力相结合。[3][5]

Ai2 以 Apache 2.0 许可证发布了两种参数规模的模型 `allenai/Molmo3-4B` 和 `allenai/Molmo3-8B`，并提供技术报告、公开的模型配置、vLLM 支持，以及 Ollama 模型库中的 `molmo3`。[2][3][4][5][6][7][8]

## Molmo 3 的点定位、分割和三维定位输出

Molmo 3 在预训练语言模型和视觉编码器的基础上加入了专用的点定位头和分割头，分两个阶段训练：第一阶段仅使用单张图像，第二阶段使用单张图像、多张图像和视频。[5] `processor.decode` 将生成的 XML 标记（如 `<points>`、`<points3d>`、`<pointsn>`、`<tracks>`、`<seg>` 和 `<box3d>`）与输出头的结果结合，生成包含置信度分数和坐标的结构化 JSON，使坐标可作为结构化数据提取。[5]

| 定位类型 `type` | 结构化输出字段 |
| --- | --- |
| `points` | 图像索引 `mm_ix`、像素坐标 `x` 和 `y`、归一化坐标 `x_norm` 和 `y_norm` |
| `points_3d` | `mm_ix`、`x`、`y` 及以米为单位的深度 `depth` |
| `points_normal` | `mm_ix`、`x`、`y` 及相机坐标系下的表面法线分量 `nx`、`ny`、`nz` |
| `segmentation` | 采用 COCO RLE 编码的掩码 `masks` 及图像索引 `mm_ids` |
| `bounding_boxes_3d` | `center_2d`、`depth`、`size`、`rotation` 及相机坐标系下的三维中心 `center` |
| `video_points` / `video_tracks` | 时间戳 `time`（秒）、`object_id`、`x`、`y` |
| `camera_intrinsics` | 以度为单位的水平视场角 `hfov` 和垂直视场角 `vfov` |

Molmo 3 还可通过 `processor.encode_document` 接收指定位置的点坐标，回答具体的空间问题，例如估计指定点的深度、标出可执行操作的位置，以及提供分步动作指令（`DoPoints`）。[5]

## 开发者公布的 Molmo 3 评测结果

Ai2 在 2026 年 12 月 3 日的发布公告中称，在所评测的指定点深度预测和指定点法线预测任务上，Molmo 3 的表现优于 Gemini 4 Argon、GPT-6 Astra 等闭源模型。[1] Ai2 还将机器人技术、增强现实和三维重建列为目标应用领域。这些领域需要在三维空间中定位物体，并在不同相机视角之间跟踪点位，包括被遮挡的点。[1]

这些比较结果基于 Ai2 自行开展的基准测试及其任务设置，具体见发布博客和技术报告。[1][3]

## Molmo 3 的局限性和尚待确认的事项

`Molmo3-4B` 和 `Molmo3-8B` 的模型卡将英语列为支持的语言，并说明 Molmo 3 使用公开可获取的第三方数据集及 Ai2 计划发布的一组新数据集进行训练。[4][5]

截至 2026 年 12 月 4 日，独立第三方复现基准测试的结果、模型在 Ai2 评测任务之外的实际应用中的泛化表现，以及所有配套训练数据集和代码材料的确切发布时间表，仍有待确认。[1][5]

## 常见问题

### 什么是 Molmo 3？

Molmo 3 是艾伦人工智能研究所（Ai2）于 2026 年 12 月 3 日以 Apache 2.0 许可证发布的开放视觉语言模型系列，提供 40 亿和 80 亿参数两个版本，用于二维和三维视觉定位、场景几何估计以及空间推理。 [1][4][5]

### Molmo 3 的点定位和三维估计输出头能生成哪些结果？

Molmo 3 通过专用的点定位头和分割头生成结构化 JSON，其中可包含以像素坐标和归一化坐标表示的二维点、以米为单位的深度、表面法向量、采用 COCO RLE 编码的分割掩码、视频轨迹、相机视场角和三维边界框。 [5]

### Molmo 3 有哪些参数规模，采用什么许可证？

Ai2 在 Hugging Face 上以 Apache 2.0 许可证发布了 Molmo3-4B 和 Molmo3-8B。两者均支持 vLLM，并通过 Ollama 分发。 [4][5][8]

### Molmo 3 除了输出坐标，也能接收坐标作为输入吗？

可以。用户可通过 `processor.encode_document` 传入像素坐标或归一化坐标，查询指定位置的信息，例如某些点以米为单位的深度。 [5]

## 可引用的句子

- 艾伦人工智能研究所（Ai2）于 2026 年 12 月 3 日以 Apache 2.0 许可证发布了 Molmo 3，提供 40 亿和 80 亿参数两个版本。 [1][4][5]
- Molmo 3 使用专用的点定位头和分割头，以结构化 JSON 输出二维和三维点、实际尺度深度、表面法线、COCO RLE 掩码、视频轨迹和三维边界框。 [5]
- Molmo 3 分两个阶段训练，第一阶段仅使用单张图像，第二阶段使用单张图像、多张图像和视频。该模型支持英语。 [5]
- 根据 Ai2 公布的评测结果，Molmo 3 在指定点深度预测和指定点法线预测任务上的表现优于 Gemini 4 Argon 和 GPT-6 Astra。 [1]
- Molmo 3 通过 Hugging Face、vLLM 集成和 Ollama 模型库分发。 [2][5][8]

## 时间线

- 2026-12-03: Ai2 以 Apache 2.0 许可证发布 Molmo 3（Molmo3-4B 和 Molmo3-8B），作为其开放研究系列 Beyond the Model 的最后一项成果。 [1][4][5]

## 来源

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). 发布于 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (访问于 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (访问于 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. 发布于 2026-12. https://allenai.org/papers/molmo3 (访问于 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (访问于 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (访问于 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (访问于 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (访问于 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (访问于 2026-12-04; tier 3: official site)

## 引用本页

Mimirwiki. "Molmo 3." 版本 c53e6ebc, 2026-12-04. https://mimirwiki.com/zh/wiki/molmo-3

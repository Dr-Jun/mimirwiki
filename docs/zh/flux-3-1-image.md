---
title: "FLUX 3.1 Image"
subtitle: "Black Forest Labs 开发的文生图与图像编辑模型"
canonical_url: https://mimirwiki.com/zh/wiki/flux-3-1-image
language: zh
page_class: entity
revision_sha256: 318791caf3b3e2f5546d3d3f5d5e50f7c45a2135faa8fff19def5e3e35c42815
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/zh/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/zh/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/zh/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  es: https://mimirwiki.com/es/wiki/flux-3-1-image
  de: https://mimirwiki.com/de/wiki/flux-3-1-image
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-image
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  it: https://mimirwiki.com/it/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Image 是 Black Forest Labs 于 2026 年 12 月 3 日发布的图像生成与编辑模型。它支持 1K（100 万像素）至 4K（1600 万像素）的分辨率、最多 10 张参考图像、绘制式编辑蒙版和最多 32 个边界框。Fast 和 Quality 两种模式均按分辨率档位逐张计费。

FLUX 3.1 Image 是由 Black Forest Labs（BFL）开发的基于文本的图像生成与编辑模型，于 2026 年 12 月 3 日公布。该模型支持最高 4K（1600 万像素）的图像生成与编辑，最多可接收 10 张参考图像，并提供文字指令、绘制的黑白蒙版和结构化边界框等编辑控制方式。模型提供 Fast（快速）和 Quality（高质量）两种模式，可通过 Black Forest Labs 的 Image Studio、BFL API 以及 OpenRouter 和 Vercel AI Gateway 等第三方网关使用。

**别名:** FLUX 3.1, flux-3.1-image

## 关键事实

- **开发者:** Black Forest Labs [1]
- **公布日期:** 2026-12-03 [1]
- **最高分辨率:** 4K（1600 万像素） [1]
- **参考图像数量上限:** 10 张输入图像 [3]
- **1K API 标准价格:** 0.015 美元（Fast）/ 0.030 美元（Quality） (截至 2026-12-04) [2]

## 事实摘要

- **开发者:** Black Forest Labs [1]
- **发布日期:** 2026-12-03 [1]
- **模型类型:** 图像生成与编辑模型 [1]
- **API 端点:** POST /v1/flux-3.1-image [5]
- **模式:** Fast（快速）和 Quality（高质量） [2]
- **分辨率档位:** 6 档：1K、1.5K、2K、2.5K、3.5K、4K [2]
- **编辑控制方式:** 指令、绘制的蒙版、边界框 [4]
- **参考图像输入:** 最多 10 张图像 [3]
- **使用渠道:** Image Studio、BFL API、OpenRouter、Vercel [1]

## FLUX 3.1 Image 概览与功能

Black Forest Labs 于 2026 年 12 月 3 日推出 FLUX 3.1 Image，用于文生图和多参考图像编辑。[1] 该模型支持以 1K（100 万像素）至 4K（1600 万像素）的六个分辨率档位生成和编辑图像，也支持视频帧尺寸预设（`hd` 至 `uhd`）和精确指定的像素尺寸，宽高无需为 16 的倍数。[2][3]

Black Forest Labs 的文档列出的功能包括在单次请求中使用最多 10 张参考图像、使用十六进制颜色代码重新着色、编辑和翻译图像中的文字，以及可选的网络信息检索功能（`grounding`），用于查找明确指名的主体、地标和物种。[1][3] Black Forest Labs 在发布公告中称，FLUX 3.1 Image 生成 100 万像素图像需 3 秒，生成 1600 万像素图像用时不到 15 秒，并称该模型在第三方 Elo 排行榜上比 FLUX 3 Image 高 14 位。[1]

## FLUX 3.1 Image 的编辑控制：蒙版与边界框

FLUX 3.1 Image 提供三种主要的编辑控制方式：不使用蒙版的文字指令、绘制的黑白蒙版，以及结构化边界框。[4] 将 `resolution` 和 `aspect_ratio` 均设为 `match_first_image`，可保留第一张输入图像的尺寸。[4]

| 控制方式 | 参数 | 行为 |
| --- | --- | --- |
| 指令编辑 | `prompt` | 修改或添加元素，或调整元素风格，同时保留未编辑区域，且不会截断投影或伸出的部分 |
| 绘制蒙版 | `mask` | 黑色（`0`）逐像素保留 `images[0]` 的原始值；白色（`255`）允许编辑；灰色按灰度值对原始像素和编辑后的像素进行线性 Alpha 混合 |
| 边界框 | `bounding_boxes` | 接收 1 至 32 个采用归一化坐标 `[y_min, x_min, y_max, x_max]` 的边界框，可在提示词中引用这些边界框来放置、保留、移动、缩放、替换或移除对象 |

使用 `bounding_boxes` 编辑现有图像时，请求通过 `from`、`src_bbox` 和 `tgt_bbox` 指定对象的定位、移动、替换或移除操作。将 `tgt_bbox` 设为 `null` 会移除对象并填补背景。[6]

## FLUX 3.1 Image 的运行模式与 API 定价

FLUX 3.1 Image 有两种模式，功能相同。Fast 模式适用于大批量处理，Quality 模式侧重文字排版、精细细节和多张参考图像之间的一致性。[1][2] 截至 2026 年 12 月 4 日，Black Forest Labs 按模式和分辨率档位列出固定的单张图像价格，输入参考图像包含在费用中，五折优惠持续至 2026 年 12 月 17 日。[2]

| 分辨率档位 | Fast 标准价（括号内为截至 12 月 17 日的优惠价） | Quality 标准价（括号内为截至 12 月 17 日的优惠价） |
| --- | --- | --- |
| 1K | $0.015 ($0.0075) | $0.030 ($0.015) |
| 1.5K | $0.024 ($0.012) | $0.042 ($0.021) |
| 2K | $0.040 ($0.020) | $0.060 ($0.030) |
| 2.5K | $0.066 ($0.033) | $0.130 ($0.065) |
| 3.5K | $0.089 ($0.0445) | $0.203 ($0.1015) |
| 4K | $0.110 ($0.055) | $0.280 ($0.140) |

BFL API（`POST https://api.bfl.ai/v1/flux-3.1-image`）以异步方式处理请求。客户端轮询返回的 `polling_url`，直至状态变为 `Ready`，再通过 `result.sample` 中的签名 URL 下载输出。该 URL 一小时后失效。[3][5]

## FLUX 3.1 Image 的第三方接入与待确认事项

除 Black Forest Labs 的 Image Studio 和直连 API 外，FLUX 3.1 Image 也通过第三方 API 网关提供，各服务商开放的模式与费率有所不同。[1][7][8] 截至 2026 年 12 月 4 日，OpenRouter 提供 `black-forest-labs/flux-3-1-image`，支持 `low`（Fast）和 `high`（Quality，默认）两种模式，每张图像最低 0.0075 美元。Vercel AI Gateway 列出的 `bfl/flux-3.1-image` 以 Quality 模式提供，每张图像收费 0.01 美元。[7][8]

Black Forest Labs 还表示，企业客户可获得 FLUX 模型权重的使用许可，用于微调和自托管部署。[1] 截至 2026 年 12 月 4 日，公开资料尚未提供不同服务商和排队条件下实际延迟的独立基准测试、蒙版外像素能否保持不变的独立验证，以及自托管权重许可的具体合同条款。[1][4]

## 常见问题

### 什么是 FLUX 3.1 Image？

FLUX 3.1 Image 是 Black Forest Labs 于 2026 年 12 月 3 日发布的文生图与图像编辑模型，支持最高 4K 分辨率、最多 10 张参考图像，以及绘制的蒙版和边界框。 [1][3]

### FLUX 3.1 Image 的 Fast 和 Quality 模式有何区别？

两种模式支持相同的生成和编辑功能。Fast 模式价格较低，适用于大批量处理（1K 标准价为每张 0.015 美元）。Quality 模式侧重文字排版、精细细节和多张参考图像之间的一致性（1K 标准价为每张 0.030 美元）。 [1][2]

### FLUX 3.1 Image 如何使用蒙版编辑图像？

开发者传入一张与第一张输入图像宽高比相同的黑白蒙版。黑色像素（0）对应的原图像素保持不变，白色像素（255）对应的原图像素可以编辑，灰色则按灰度值对原始像素和编辑后的像素进行线性混合。 [4]

### FLUX 3.1 Image 可接收多少个边界框和多少张参考图像？

根据 Black Forest Labs 的文档，FLUX 3.1 Image 每次请求最多可接收 10 张参考图像，并可接收 1 至 32 个结构化边界框。 [3][6]

## 可引用的句子

- Black Forest Labs 于 2026 年 12 月 3 日公布 FLUX 3.1 Image，并通过 Image Studio 和 BFL API 提供该模型。 [1]
- FLUX 3.1 Image 支持 1K（100 万像素）至 4K（1600 万像素）的六档输出分辨率，最多可接收 10 张参考图像。 [2][3][7]
- 在 FLUX 3.1 Image 的绘制蒙版编辑中，黑色（0）逐像素保留 images[0] 的原始值，白色（255）允许修改，灰色则按灰度值对像素进行线性 Alpha 混合。 [4]
- FLUX 3.1 Image 支持 1 至 32 个结构化的 bounding_boxes 条目，用于在画面中放置和编辑对象。 [6]
- 截至 2026 年 12 月 4 日，Black Forest Labs 公布的 1K API 标准价格为 Fast 模式每张 0.015 美元、Quality 模式每张 0.030 美元，五折优惠持续至 2026 年 12 月 17 日。 [1][2]

## 时间线

- 2026-12-03: Black Forest Labs 公布 FLUX 3.1 Image，并通过 Image Studio 和 BFL API 提供该模型。OpenRouter 也将其列入模型目录。 [1][7]
- 2026-12-04: Black Forest Labs 公布 API 五折优惠，优惠持续至 2026 年 12 月 17 日。该模型也可通过 OpenRouter 和 Vercel AI Gateway 使用。 [2][7][8]

## 来源

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. 发布于 2026-12-03. https://bfl.ai/blog/flux-3-1 (访问于 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (访问于 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (访问于 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (访问于 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (访问于 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (访问于 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (访问于 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (访问于 2026-12-04; tier 3: official site)

## 引用本页

Mimirwiki. "FLUX 3.1 Image." 版本 318791ca, 2026-12-04. https://mimirwiki.com/zh/wiki/flux-3-1-image

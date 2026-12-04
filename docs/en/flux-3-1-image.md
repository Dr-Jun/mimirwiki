---
title: "FLUX 3.1 Image"
subtitle: "Text-to-image generation and editing model developed by Black Forest Labs"
canonical_url: https://mimirwiki.com/wiki/flux-3-1-image
language: en
page_class: entity
revision_sha256: c6d3ab4a3784cea9a3a94ed0d81b2e51ae3c66759eade26e94ac87f247d1952f
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/wiki/flux-3-1-image.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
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

> FLUX 3.1 Image is an image generation and editing model released by Black Forest Labs on December 3, 2026. It supports resolutions from 1K (1 MP) to 4K (16 MP), up to 10 reference images, painted edit masks, and up to 32 bounding boxes, with Fast and Quality modes priced per image by resolution tier.

FLUX 3.1 Image is a text-based image generation and editing model developed by Black Forest Labs (BFL) and announced on December 3, 2026. It supports image generation and editing at resolutions up to 4K (16 megapixels), accepts up to 10 reference images, and provides edit controls including written instructions, painted black-and-white masks, and structured bounding boxes. The model is offered in two modes, Fast and Quality, through Black Forest Labs' Image Studio, the BFL API, and third-party gateways such as OpenRouter and Vercel AI Gateway.

**Also known as:** FLUX 3.1, flux-3.1-image

## Key facts

- **Developer:** Black Forest Labs [1]
- **Announced:** 2026-12-03 [1]
- **Max resolution:** 4K (16 megapixels) [1]
- **Max reference images:** 10 input images [3]
- **Base 1K API price:** $0.015 (Fast) / $0.030 (Quality) (as of 2026-12-04) [2]

## Basic facts

- **Developer:** Black Forest Labs [1]
- **Release date:** 2026-12-03 [1]
- **Model type:** Image generation and editing model [1]
- **API endpoint:** POST /v1/flux-3.1-image [5]
- **Modes:** Fast and Quality [2]
- **Resolution tiers:** 6 tiers: 1K, 1.5K, 2K, 2.5K, 3.5K, 4K [2]
- **Edit controls:** Instructions, painted mask, bounding boxes [4]
- **Reference inputs:** Up to 10 images [3]
- **Availability:** Image Studio, BFL API, OpenRouter, Vercel [1]

## FLUX 3.1 Image overview and capabilities

FLUX 3.1 Image was introduced by Black Forest Labs on December 3, 2026, for both text-to-image generation and multi-reference image editing.[1] The model generates and edits images across six resolution tiers from 1K (1 megapixel) to 4K (16 megapixels), as well as video frame presets (`hd` to `uhd`) and exact pixel dimensions without a divisible-by-16 constraint.[2][3]

Black Forest Labs' documentation lists support for up to 10 reference images in a single request, hex color codes for recoloring, text editing and translation within images, and optional web grounding (`grounding`) for named subjects, landmarks, and species.[1][3] In its launch announcement, Black Forest Labs stated that FLUX 3.1 Image generates 1 MP outputs in 3 seconds and 16 MP outputs in under 15 seconds, and reported a 14-place rise over FLUX 3 Image in third-party Elo rankings.[1]

## FLUX 3.1 Image edit controls: masks and bounding boxes

FLUX 3.1 Image provides three primary mechanisms for steering edits: unmasked text instructions, painted black-and-white masks, and structured bounding boxes.[4] Setting `resolution` and `aspect_ratio` to `match_first_image` preserves the dimensions of the primary input image.[4]

| Control | Parameter | Behavior |
| --- | --- | --- |
| Instruction edit | `prompt` | Modifies, adds, or restyles elements while preserving untouched areas without clipping cast shadows or overhangs |
| Painted mask | `mask` | Black (`0`) locks pixels verbatim to `images[0]`; white (`255`) permits edits; gray linearly alpha-blends original and edited pixels |
| Bounding boxes | `bounding_boxes` | Accepts 1 to 32 normalized `[y_min, x_min, y_max, x_max]` boxes referenced in the prompt to place, keep, move, resize, replace, or remove objects |

When editing an existing image with `bounding_boxes`, requests specify `from`, `src_bbox`, and `tgt_bbox` to anchor, relocate, replace, or clear objects (setting `tgt_bbox` to `null` removes an object and fills the background).[6]

## FLUX 3.1 Image modes and API pricing

FLUX 3.1 Image operates in two modes that share the same feature set: Fast mode for high-volume workflows and Quality mode for typography, fine detail, and multi-reference consistency.[1][2] As of December 4, 2026, Black Forest Labs lists flat per-image pricing by mode and resolution tier, with input reference images included and a 50% promotional discount through December 17, 2026.[2]

| Resolution tier | Fast standard (promo until Dec 17) | Quality standard (promo until Dec 17) |
| --- | --- | --- |
| 1K | $0.015 ($0.0075) | $0.030 ($0.015) |
| 1.5K | $0.024 ($0.012) | $0.042 ($0.021) |
| 2K | $0.040 ($0.020) | $0.060 ($0.030) |
| 2.5K | $0.066 ($0.033) | $0.130 ($0.065) |
| 3.5K | $0.089 ($0.0445) | $0.203 ($0.1015) |
| 4K | $0.110 ($0.055) | $0.280 ($0.140) |

Requests to the BFL API (`POST https://api.bfl.ai/v1/flux-3.1-image`) run asynchronously: clients poll a returned `polling_url` until status becomes `Ready` and download the output from a signed `result.sample` URL that expires after one hour.[3][5]

## FLUX 3.1 Image third-party availability and open questions

Alongside Black Forest Labs' Image Studio and direct API, FLUX 3.1 Image is distributed through third-party API gateways whose exposed modes and rates vary by provider.[1][7][8] As of December 4, 2026, OpenRouter exposes `black-forest-labs/flux-3-1-image` with both `low` (Fast) and `high` (Quality, default) modes starting from $0.0075 per image, while Vercel AI Gateway lists `bfl/flux-3.1-image` served in Quality mode at $0.01 per image.[7][8]

Black Forest Labs also states that enterprise customers can license FLUX weights for fine-tuning and self-hosted deployment.[1] As of December 4, 2026, independent benchmarks of real-world latency across providers and queue conditions, independent verification of outside-mask pixel preservation, and contract-specific terms for self-hosted weight licenses have not been publicly documented.[1][4]

## Frequently asked questions

### What is FLUX 3.1 Image?

FLUX 3.1 Image is a text-to-image generation and editing model released by Black Forest Labs on December 3, 2026, supporting up to 4K resolution, up to 10 reference images, painted masks, and bounding boxes. [1][3]

### How do Fast mode and Quality mode differ in FLUX 3.1 Image?

Both modes support the same editing and generation features, but Fast mode is priced lower for high-volume workloads ($0.015 standard at 1K) while Quality mode targets typography, fine detail, and multi-reference consistency ($0.030 standard at 1K). [1][2]

### How does mask-based editing work in FLUX 3.1 Image?

Developers pass a black-and-white mask matching the aspect ratio of the first input image: black pixels (0) are locked verbatim to the original image, white pixels (255) can be edited, and gray values linearly blend original and edited pixels. [4]

### How many bounding boxes and reference images does FLUX 3.1 Image accept?

According to Black Forest Labs' documentation, FLUX 3.1 Image accepts up to 10 reference images and between 1 and 32 structured bounding boxes per request. [3][6]

## Quotable sentences

- Black Forest Labs announced FLUX 3.1 Image on December 3, 2026, via Image Studio and the BFL API. [1]
- FLUX 3.1 Image supports output resolutions across six tiers from 1K (1 MP) to 4K (16 MP) and accepts up to 10 reference images. [2][3][7]
- In FLUX 3.1 Image painted mask editing, black (0) locks pixels verbatim to images[0], white (255) allows changes, and gray linearly alpha-blends pixels. [4]
- FLUX 3.1 Image supports 1 to 32 structured bounding_boxes entries for layout placement and object editing. [6]
- As of December 4, 2026, Black Forest Labs lists standard 1K API rates of $0.015 per image in Fast mode and $0.030 in Quality mode, with 50% off through December 17, 2026. [1][2]

## Timeline

- 2026-12-03: Black Forest Labs announces FLUX 3.1 Image in Image Studio and the BFL API, and OpenRouter lists the model. [1][7]
- 2026-12-04: Black Forest Labs lists 50% promotional API pricing through December 17, 2026, alongside availability on OpenRouter and Vercel AI Gateway. [2][7][8]

## Sources

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. published 2026-12-03. https://bfl.ai/blog/flux-3-1 (checked 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (checked 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (checked 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (checked 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (checked 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (checked 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (checked 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (checked 2026-12-04; tier 3: official site)

## Cite this page

Mimirwiki. "FLUX 3.1 Image." Version c6d3ab4a, 2026-12-04. https://mimirwiki.com/wiki/flux-3-1-image

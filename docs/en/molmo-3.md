---
title: "Molmo 3"
subtitle: "Open-source vision-language model family from the Allen Institute for AI unifying 2D/3D grounding and spatial reasoning"
canonical_url: https://mimirwiki.com/wiki/molmo-3
language: en
page_class: entity
revision_sha256: 60c4b632c15469a60fb199641b71c2a5f44697e73f5bd693ff2acdd2ce4b98fe
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/molmo-3.md
  txt: https://mimirwiki.com/wiki/molmo-3.txt
  json: https://mimirwiki.com/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/wiki/molmo-3.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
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

> Molmo 3 is an Apache 2.0 open vision-language model family (4B and 8B) released by the Allen Institute for AI (Ai2) on December 3, 2026. Equipped with dedicated pointing and segmentation heads, it performs 2D/3D grounding, metric depth and surface-normal estimation, video tracking, and spatial reasoning while retaining general image and video understanding.

Molmo 3 is a family of open vision-language models (VLMs) released on December 3, 2026, by the Allen Institute for AI (Ai2) under the Apache 2.0 license, combining 3D scene geometry understanding, 2D and 3D visual grounding, and spatial and embodied reasoning alongside general image and video comprehension. Published in 4B and 8B parameter sizes (`Molmo3-4B` and `Molmo3-8B`), Molmo 3 pairs a pretrained language model and vision encoder with dedicated pointing and segmentation heads to emit structured JSON coordinates, metric depth, surface normals, segmentation masks, and 3D bounding boxes. It was released as the fourth and final installment of Ai2's Beyond the Model open research package.

**Also known as:** Molmo3, Molmo3-4B, Molmo3-8B

## Key facts

- **Developer:** Allen Institute for AI (Ai2) [1]
- **Release date:** 2026-12-03 [1]
- **Model sizes:** Molmo3-4B and Molmo3-8B [4]
- **License:** Apache 2.0 [5]
- **Primary language:** English [5]

## Basic facts

- **Developer:** Allen Institute for AI (Ai2) and university collaborators [5]
- **Release date:** 2026-12-03 [1]
- **Model family:** Vision-language model (VLM) [1]
- **Published checkpoints:** Molmo3-4B, Molmo3-8B [4]
- **Inputs:** Text, images, multi-image, video, points, optional depth map [5]
- **Grounded outputs:** 2D/3D points, masks, depth, normals, tracks, 3D boxes [5]
- **Language:** English [5]
- **License:** Apache 2.0 [5]
- **Distribution:** Hugging Face, GitHub, vLLM, Ollama [5]

## Molmo 3 overview and release scope

Molmo 3 was announced on December 3, 2026, by the Allen Institute for AI (Ai2) as the final release of its four-part Beyond the Model open research series.[1] Built by researchers at Ai2 alongside collaborators from Seoul National University, Georgia Tech, the University of Washington, UIUC, Thinking Machines Lab, Johns Hopkins University, and UNC Chapel Hill, Molmo 3 unifies geometric 3D perception with the general image, multi-image, and video understanding of Molmo 2.[3][5]

Ai2 published two model sizes under the Apache 2.0 license, `allenai/Molmo3-4B` and `allenai/Molmo3-8B`, along with a technical report, public model configurations, vLLM support, and an Ollama library distribution (`molmo3`).[2][3][4][5][6][7][8]

## Molmo 3 pointing, segmentation, and 3D grounding outputs

Molmo 3 augments a pretrained language model and vision encoder with dedicated pointing and segmentation heads trained in two stages (image-only, then image, multi-image, and video).[5] Rather than emitting raw coordinates only in prose, `processor.decode` combines generated XML markers (such as `<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>`, and `<box3d>`) with head outputs to produce structured JSON containing confidence scores and coordinates.[5]

| Grounding `type` | Structured output fields |
| --- | --- |
| `points` | Image index (`mm_ix`), pixel `x`, `y` and normalized `x_norm`, `y_norm` |
| `points_3d` | `mm_ix`, `x`, `y`, and metric `depth` in meters |
| `points_normal` | `mm_ix`, `x`, `y`, and camera-coordinate surface normal (`nx`, `ny`, `nz`) |
| `segmentation` | COCO RLE `masks` and image indices (`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation`, and 3D camera-frame `center` |
| `video_points` / `video_tracks` | Timestamped `time` (seconds), `object_id`, `x`, `y` |
| `camera_intrinsics` | Horizontal and vertical field of view (`hfov`, `vfov`) in degrees |

Molmo 3 also accepts grounded points as input via `processor.encode_document` to answer targeted spatial queries such as point-to-depth estimation, affordance pointing, and step-by-step motion instructions (`DoPoints`).[5]

## Molmo 3 developer-reported evaluations

In its December 3, 2026 announcement, Ai2 reported that Molmo 3 outperformed closed models including Gemini 4 Argon and GPT-6 Astra on evaluated point-to-depth and point-to-normal prediction tasks.[1] Ai2 also highlighted robotics, augmented reality, and 3D reconstruction as target domains where locating objects in 3D space and tracking points across camera viewpoints (including occluded points) is required.[1]

These comparative evaluations reflect Ai2's own benchmark suites and task settings reported in the launch blog and technical report.[1][3]

## Molmo 3 limitations and unconfirmed aspects

The `Molmo3-4B` and `Molmo3-8B` model cards specify English as the supported language and note that Molmo 3 was trained on publicly available third-party datasets plus a set of new Ai2 datasets slated for release.[4][5]

As of December 4, 2026, independent third-party benchmark reproductions, real-world generalization performance outside Ai2's evaluation tasks, and exact release schedules for all companion training datasets and code artifacts remain unconfirmed.[1][5]

## Frequently asked questions

### What is Molmo 3?

Molmo 3 is an Apache 2.0 open vision-language model family (4B and 8B) released by the Allen Institute for AI (Ai2) on December 3, 2026, designed for 2D/3D visual grounding, scene geometry estimation, and spatial reasoning. [1][4][5]

### What kind of outputs do Molmo 3's pointing and 3D estimation heads produce?

Through dedicated pointing and segmentation heads, Molmo 3 outputs structured JSON containing pixel and normalized 2D points, metric depth in meters, surface normal vectors, COCO RLE segmentation masks, video tracks, camera field of view, and 3D bounding boxes. [5]

### What model sizes and license does Molmo 3 use?

Ai2 released Molmo3-4B and Molmo3-8B under the Apache 2.0 license on Hugging Face, with support for vLLM and distribution on Ollama. [4][5][8]

### Can Molmo 3 take coordinates as input in addition to outputting them?

Yes. Users can pass input points (in pixels or normalized coordinates) via `processor.encode_document` to query specific locations, such as asking for the metric depth at given points. [5]

## Quotable sentences

- The Allen Institute for AI (Ai2) released Molmo 3 in 4B and 8B versions under the Apache 2.0 license on December 3, 2026. [1][4][5]
- Molmo 3 uses dedicated pointing and segmentation heads to output structured JSON for 2D/3D points, metric depth, surface normals, COCO RLE masks, video tracks, and 3D bounding boxes. [5]
- Molmo 3 was trained in two stages (image-only, followed by image, multi-image, and video) and supports English. [5]
- In Ai2's reported evaluations, Molmo 3 outperformed Gemini 4 Argon and GPT-6 Astra on point-to-depth and point-to-normal prediction. [1]
- Molmo 3 is distributed via Hugging Face, vLLM integration, and the Ollama model library. [2][5][8]

## Timeline

- 2026-12-03: Ai2 releases Molmo 3 (Molmo3-4B and Molmo3-8B) under Apache 2.0 as the final release in its Beyond the Model open research series. [1][4][5]

## Sources

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). published 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (checked 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (checked 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. published 2026-12. https://allenai.org/papers/molmo3 (checked 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (checked 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (checked 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (checked 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (checked 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (checked 2026-12-04; tier 3: official site)

## Cite this page

Mimirwiki. "Molmo 3." Version 60c4b632, 2026-12-04. https://mimirwiki.com/wiki/molmo-3

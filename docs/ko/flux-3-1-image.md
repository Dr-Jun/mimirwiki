---
title: "플럭스 3.1 이미지 (FLUX 3.1 Image)"
subtitle: "블랙 포레스트 랩스(Black Forest Labs)가 개발한 텍스트 기반 이미지 생성 및 편집 모델"
canonical_url: https://mimirwiki.com/ko/wiki/flux-3-1-image
language: ko
page_class: entity
revision_sha256: 73f92ce8f7d4892deb5a003470d7399fae088b182ae1804ae46eec200594d37d
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/ko/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/ko/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/ko/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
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

# 플럭스 3.1 이미지 (FLUX 3.1 Image)

> 플럭스 3.1 이미지(FLUX 3.1 Image)는 블랙 포레스트 랩스가 2026년 12월 3일 발표한 이미지 생성·편집 모델이다. 1K(1MP)부터 4K(16MP)까지 6단계 해상도, 최대 10개 참조 이미지, 편집 마스크, 최대 32개 경계 상자를 지원하며, 빠른 모드와 품질 모드별로 해상도에 따른 이미지당 정액 요금이 적용된다.

플럭스 3.1 이미지(FLUX 3.1 Image)는 블랙 포레스트 랩스(Black Forest Labs, BFL)가 개발해 2026년 12월 3일 발표한 텍스트 기반 이미지 생성·편집 모델이다. 최대 4K(1,600만 화소) 해상도와 최대 10개의 참조 이미지를 지원하며, 텍스트 지시, 흑백 편집 마스크(painted mask), 구조화된 경계 상자(bounding box)로 편집 영역을 제어할 수 있다. 빠른 모드(Fast)와 품질 모드(Quality) 두 가지로 제공되며, BFL의 이미지 스튜디오(Image Studio)와 공식 API 외에 오픈라우터(OpenRouter)와 버셀 AI 게이트웨이(Vercel AI Gateway) 등 외부 공급자에서도 이용할 수 있다.

**다른 이름:** FLUX 3.1, flux-3.1-image, 플럭스 3.1

## 핵심 정보

- **개발사:** 블랙 포레스트 랩스 (Black Forest Labs) [1]
- **발표일:** 2026-12-03 [1]
- **최대 해상도:** 4K (16MP) [1]
- **최대 참조 이미지:** 10장 [3]
- **1K 기본 API 요금:** $0.015(Fast) / $0.030(Quality) (기준 2026-12-04) [2]

## 기본 정보

- **개발사:** 블랙 포레스트 랩스 (Black Forest Labs) [1]
- **발표일:** 2026-12-03 [1]
- **모델 유형:** 이미지 생성 및 편집 모델 [1]
- **API 엔드포인트:** POST /v1/flux-3.1-image [5]
- **처리 모드:** 빠른 모드(Fast), 품질 모드(Quality) [2]
- **해상도 단계:** 6단계: 1K, 1.5K, 2K, 2.5K, 3.5K, 4K [2]
- **편집 제어 방식:** 지시문, 흑백 마스크, 경계 상자 [4]
- **참조 이미지 입력:** 최대 10장 [3]
- **제공 경로:** Image Studio, BFL API, OpenRouter, Vercel [1]

## 플럭스 3.1 이미지 개요와 주요 기능

플럭스 3.1 이미지(FLUX 3.1 Image)는 블랙 포레스트 랩스가 2026년 12월 3일 텍스트 기반 이미지 생성과 다중 참조 이미지 편집 용도로 발표한 모델이다.[1] 1K(1MP)부터 4K(16MP)까지 6단계 해상도는 물론 영상 프레임 프리셋(`hd`~`uhd`)과 16배수 제약이 없는 사용자 지정 픽셀 크기를 지원한다.[2][3]

공식 문서에 따르면 단일 요청에서 최대 10장의 참조 이미지를 입력할 수 있고, 16진수 색상 코드(hex code)를 활용한 색상 변경, 이미지 내 문자 편집·번역, 특정 대상이나 지명을 참조하는 웹 그라운딩(`grounding`) 기능을 제공한다.[1][3] 블랙 포레스트 랩스는 출시 발표에서 1MP 생성에 3초, 16MP 생성에 15초 미만이 걸리며 제3자 엘로(Elo) 순위에서 이전 FLUX 3 Image보다 14계단 상승했다고 밝혔다.[1]

## 플럭스 3.1 이미지 편집 제어: 마스크와 경계 상자

플럭스 3.1 이미지는 마스크 없는 텍스트 지시 편집, 흑백 마스크(painted mask) 편집, 구조화된 경계 상자(bounding box) 편집의 세 가지 제어 방식을 지원한다.[4] `resolution`과 `aspect_ratio`를 `match_first_image`로 지정하면 첫 번째 입력 이미지의 크기를 유지한다.[4]

| 제어 방식 | 매개변수 | 동작 방식 |
| --- | --- | --- |
| 지시문 편집 | `prompt` | 그림자나 외곽선 확장을 자르지 않고 비편집 영역을 유지하며 객체 교체·추가·스타일 변경 |
| 흑백 마스크 | `mask` | 검은색(`0`)은 `images[0]` 픽셀을 그대로 고정, 흰색(`255`)은 편집 허용, 회색은 원본과 편집본을 선형 알파 블렌딩 |
| 경계 상자 | `bounding_boxes` | 0~1 정규화 좌표 `[y_min, x_min, y_max, x_max]` 상자 1~32개를 프롬프트에서 참조해 배치·유지·이동·크기 조절·교체·삭제 |

기존 이미지를 `bounding_boxes`로 편집할 때는 `from`, `src_bbox`, `tgt_bbox`를 조합해 객체를 고정·이동·교체하거나 `tgt_bbox`를 `null`로 지정해 배경을 채우며 삭제할 수 있다.[6]

## 플럭스 3.1 이미지 처리 모드와 API 요금

플럭스 3.1 이미지는 동일한 기능을 제공하는 빠른 모드(Fast)와 품질 모드(Quality)로 나뉜다. 빠른 모드는 대량 생성·편집에 맞추어 비용을 낮췄고, 품질 모드는 타이포그래피·세부 묘사·다중 참조 일관성에 초점을 맞춘다.[1][2] 2026년 12월 4일 기준 블랙 포레스트 랩스는 입력 참조 이미지 비용을 포함한 이미지당 정액 요금을 책정하며, 2026년 12월 17일까지 50% 할인 요금을 적용한다.[2]

| 해상도 단계 | 빠른 모드 정상가 (12/17까지 할인가) | 품질 모드 정상가 (12/17까지 할인가) |
| --- | --- | --- |
| 1K | $0.015 ($0.0075) | $0.030 ($0.015) |
| 1.5K | $0.024 ($0.012) | $0.042 ($0.021) |
| 2K | $0.040 ($0.020) | $0.060 ($0.030) |
| 2.5K | $0.066 ($0.033) | $0.130 ($0.065) |
| 3.5K | $0.089 ($0.0445) | $0.203 ($0.1015) |
| 4K | $0.110 ($0.055) | $0.280 ($0.140) |

BFL API(`POST https://api.bfl.ai/v1/flux-3.1-image`)는 비동기 방식으로 동작하며, 응답으로 받은 `polling_url`을 조회해 상태가 `Ready`가 되면 1시간 뒤 만료되는 서명된 주소(`result.sample`)에서 결과 이미지를 내려받는다.[3][5]

## 플럭스 3.1 이미지 외부 공급자 현황과 미확인 사항

블랙 포레스트 랩스의 이미지 스튜디오와 공식 API 외에도 외부 API 게이트웨이가 FLUX 3.1 Image를 제공하며, 지원하는 모드와 요금은 공급자마다 다르다.[1][7][8] 2026년 12월 4일 기준 오픈라우터는 `black-forest-labs/flux-3-1-image`에서 `low`(Fast)와 기본값 `high`(Quality) 모드를 모두 지원하며 이미지당 $0.0075부터 과금하고, 버셀 AI 게이트웨이는 `bfl/flux-3.1-image`를 품질 모드로 이미지당 $0.01에 제공한다.[7][8]

블랙 포레스트 랩스는 기업 고객이 가중치 라이선스를 받아 자체 인프라에서 미세조정(fine-tuning)해 운영할 수 있다고 안내한다.[1] 다만 2026년 12월 4일 기준 해상도·대기열·공급자별 실제 처리 시간의 독립 실측, 마스크 외부 픽셀 보존에 대한 독립 검증, 자체 운영 라이선스의 계약별 세부 조건은 공개 확인되지 않았다.[1][4]

## 자주 묻는 질문

### 플럭스 3.1 이미지(FLUX 3.1 Image)는 어떤 모델인가요?

블랙 포레스트 랩스가 2026년 12월 3일 발표한 텍스트 기반 이미지 생성·편집 모델로, 최대 4K 해상도, 최대 10장 참조 이미지, 흑백 편집 마스크, 경계 상자 제어를 지원합니다. [1][3]

### 빠른 모드(Fast)와 품질 모드(Quality)의 차이는 무엇인가요?

두 모드 모두 동일한 생성·편집 기능을 제공하지만, 빠른 모드는 대량 처리용 저비용 모드(1K 정상가 $0.015)이고 품질 모드는 타이포그래피·세부 묘사·다중 참조 일관성에 강점이 있는 모드(1K 정상가 $0.030)입니다. [1][2]

### 편집 마스크(mask)는 어떻게 작동하나요?

첫 번째 입력 이미지와 같은 종횡비의 흑백 마스크를 전달하면 검은색(0)은 원본 픽셀을 그대로 고정하고, 흰색(255)은 편집을 허용하며, 회색 영역은 원본과 편집 결과를 선형 블렌딩합니다. [4]

### 참조 이미지와 경계 상자는 최대 몇 개까지 넣을 수 있나요?

블랙 포레스트 랩스 공식 문서 기준으로 요청당 참조 이미지는 최대 10장, 구조화된 경계 상자(`bounding_boxes`)는 1개에서 최대 32개까지 입력할 수 있습니다. [3][6]

## 인용 문장

- 블랙 포레스트 랩스는 2026년 12월 3일 이미지 스튜디오와 BFL API를 통해 FLUX 3.1 Image를 발표했다. [1]
- FLUX 3.1 Image는 1K(1MP)부터 4K(16MP)까지 6단계 해상도와 최대 10장의 참조 이미지 입력을 지원한다. [2][3][7]
- FLUX 3.1 Image의 흑백 마스크 편집에서 검은색(0)은 images[0] 픽셀을 고정하고, 흰색(255)은 변경을 허용하며, 회색은 선형 알파 블렌딩을 수행한다. [4]
- FLUX 3.1 Image는 레이아웃 배치와 객체 편집을 위해 1~32개의 구조화된 bounding_boxes 항목을 지원한다. [6]
- 2026년 12월 4일 기준 BFL 공식 1K 정상 요금은 빠른 모드 $0.015, 품질 모드 $0.030이며 2026년 12월 17일까지 50% 할인이 적용된다. [1][2]

## 연표

- 2026-12-03: 블랙 포레스트 랩스가 Image Studio와 BFL API에서 FLUX 3.1 Image를 발표하고, 오픈라우터가 해당 모델을 등록한다. [1][7]
- 2026-12-04: BFL이 12월 17일까지 50% 할인 요금을 게시하고, 오픈라우터와 버셀 AI 게이트웨이가 API 제공 사양을 안내한다. [2][7][8]

## 출처

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. 게시일 2026-12-03. https://bfl.ai/blog/flux-3-1 (확인일 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (확인일 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (확인일 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (확인일 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (확인일 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (확인일 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (확인일 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (확인일 2026-12-04; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "플럭스 3.1 이미지 (FLUX 3.1 Image)." 버전 73f92ce8, 2026-12-04. https://mimirwiki.com/ko/wiki/flux-3-1-image

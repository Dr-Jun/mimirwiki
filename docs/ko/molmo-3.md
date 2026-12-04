---
title: "몰모 3 (Molmo 3)"
subtitle: "미국 앨런 AI 연구소(Ai2)가 공개한 2D·3D 그라운딩 및 공간 추론 통합 오픈소스 시각언어 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/molmo-3
language: ko
page_class: entity
revision_sha256: 50f7f69b25fead5eebff0d9566f333c37b5150fca51ca050d34755fd804b9aa0
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/molmo-3.md
  txt: https://mimirwiki.com/ko/wiki/molmo-3.txt
  json: https://mimirwiki.com/ko/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/ko/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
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

# 몰모 3 (Molmo 3)

> 몰모 3(Molmo 3)는 앨런 AI 연구소(Ai2)가 2026년 12월 3일 아파치 2.0 라이선스로 공개한 4B·8B 규모 오픈소스 시각언어 모델 계열이다. 전용 포인팅·분할 헤드로 2D·3D 물체 가리키기, 미터 단위 깊이·표면 법선 추정, 분할 마스크, 3D 경계 상자 출력과 공간 추론을 수행한다.

몰모 3(Molmo 3)는 미국 앨런 AI 연구소(Allen Institute for AI, Ai2)가 2026년 12월 3일 아파치 2.0(Apache 2.0) 라이선스로 공개한 오픈소스 시각언어 모델(vision-language model, VLM) 계열이다. 4B(`Molmo3-4B`)와 8B(`Molmo3-8B`) 두 가지 크기로 제공되며, 기존 Molmo 2의 이미지·영상 이해 능력을 유지하면서 3차원 장면 기하학 이해, 2D·3D 시각적 그라운딩(visual grounding), 공간·체화 추론(embodied reasoning)을 통합했다. 전용 포인팅·분할 헤드를 통해 2D·3D 좌표, 미터 단위 깊이, 표면 법선, 분할 마스크, 3차원 경계 상자를 구조화된 JSON으로 출력한다.

**다른 이름:** Molmo3, Molmo3-4B, Molmo3-8B

## 핵심 정보

- **개발 기관:** 앨런 AI 연구소 (Ai2) [1]
- **공개일:** 2026-12-03 [1]
- **공개 모델 크기:** Molmo3-4B, Molmo3-8B [4]
- **라이선스:** Apache 2.0 [5]
- **지원 언어:** 영어 [5]

## 기본 정보

- **개발 주체:** 앨런 AI 연구소(Ai2) 및 협력 대학 연구진 [5]
- **공개일:** 2026-12-03 [1]
- **모델 유형:** 시각언어 모델 (VLM) [1]
- **공개 체크포인트:** Molmo3-4B, Molmo3-8B [4]
- **입력 형식:** 텍스트, 이미지, 다중 이미지, 영상, 좌표, 깊이 지도 [5]
- **그라운딩 출력:** 2D·3D 좌표, 마스크, 깊이, 법선, 추적, 3D 상자 [5]
- **언어:** 영어 [5]
- **라이선스:** Apache 2.0 [5]
- **배포 경로:** Hugging Face, GitHub, vLLM, Ollama [5]

## 몰모 3 개요와 공개 범위

몰모 3(Molmo 3)는 앨런 AI 연구소(Ai2)가 2026년 12월 3일 공개한 4부작 오픈 연구 패키지 'Beyond the Model'의 마지막 공개 모델이다.[1] Ai2와 서울대학교, 조지아공과대학교, 워싱턴대학교, UIUC, 싱킹머신스랩, 존스홉킨스대학교, UNC 채플힐 연구진이 참여했으며, Molmo 2의 범용 이미지·다중 이미지·영상 이해 역량에 3차원 기하학 인식과 공간 추론을 결합했다.[3][5]

Ai2는 아파치 2.0 라이선스로 `allenai/Molmo3-4B`와 `allenai/Molmo3-8B` 가중치, 기술 보고서, 모델 설정 파일, vLLM 연동 코드를 공개했으며 올라마(Ollama) 라이브러리(`molmo3`)에서도 배포된다.[2][3][4][5][6][7][8]

## 몰모 3 물체 가리키기·분할 및 3차원 추정 출력

몰모 3는 사전학습된 언어 모델과 비전 인코더에 전용 포인팅(pointing)·분할(segmentation) 헤드를 결합해 2단계(단일 이미지 학습 후 이미지·다중 이미지·영상 학습)로 훈련되었다.[5] `processor.decode`는 생성된 XML 태그(`<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>`, `<box3d>`)와 헤드 출력을 결합해 신뢰도(confidence)와 좌표를 담은 구조화 JSON 문서를 생성한다.[5]

| 그라운딩 `type` | 구조화 출력 항목 |
| --- | --- |
| `points` | 이미지 번호(`mm_ix`), 픽셀 좌표(`x`, `y`) 및 정규화 좌표(`x_norm`, `y_norm`) |
| `points_3d` | `mm_ix`, `x`, `y` 및 미터 단위 깊이(`depth`) |
| `points_normal` | `mm_ix`, `x`, `y` 및 카메라 좌표계 표면 법선 벡터(`nx`, `ny`, `nz`) |
| `segmentation` | COCO RLE 인코딩 분할 마스크(`masks`)와 이미지 번호(`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation` 및 3차원 중심 좌표(`center`) |
| `video_points` / `video_tracks` | 초 단위 시각(`time`), 객체 ID(`object_id`), `x`, `y` |
| `camera_intrinsics` | 카메라 수평·수직 시야각(`hfov`, `vfov`, 도 단위) |

또한 `processor.encode_document`를 통해 특정 좌표를 입력으로 전달해 해당 지점의 깊이 추정, 어포던스(affordance) 포인팅, 단계별 동작 방향(`DoPoints`) 질의를 수행할 수 있다.[5]

## 몰모 3 개발사 자체 평가 결과

Ai2는 2026년 12월 3일 공개 블로그에서 자체 평가한 점 기반 깊이 추정(point-to-depth)과 표면 법선 추정(point-to-normal) 과제에서 몰모 3가 Gemini 4 Argon과 GPT-6 Astra 등 비공개 모델을 앞섰다고 밝혔다.[1] Ai2는 로보틱스, 증강현실(AR), 3D 재구성과 같이 다른 카메라 시점에서도 동일 지점을 추적하고 가려짐 여부를 판단해야 하는 분야를 주요 활용 영역으로 제시했다.[1]

이러한 비교 평가는 Ai2가 공식 발표와 기술 보고서에서 제시한 자체 벤치마크 조건에 한정된 결과이다.[1][3]

## 몰모 3 한계와 미확인 사항

`Molmo3-4B`와 `Molmo3-8B` 공식 모델 카드는 지원 언어를 영어로 명시하며, 공개 제3자 데이터셋과 추후 공개 예정인 신규 Ai2 데이터셋으로 학습되었다고 안내한다.[4][5]

2026년 12월 4일 기준 외부 독립 연구진의 벤치마크 재현 결과, 실제 환경 장면에서의 일반화 성능, 동반 학습 데이터셋 및 개별 코드 아티팩트의 세부 공개 일정은 확인되지 않았다.[1][5]

## 자주 묻는 질문

### 몰모 3(Molmo 3)는 어떤 모델인가요?

미국 앨런 AI 연구소(Ai2)가 2026년 12월 3일 아파치 2.0 라이선스로 공개한 4B·8B 규모 오픈소스 시각언어 모델(VLM) 계열로, 2D·3D 시각적 그라운딩과 공간 추론을 통합합니다. [1][4][5]

### 몰모 3의 물체 가리키기와 3차원 위치·깊이 추정은 어떤 형태로 출력되나요?

전용 포인팅·분할 헤드 출력을 `processor.decode`로 변환해 픽셀·정규화 2D 좌표, 미터 단위 깊이, 표면 법선 벡터, COCO RLE 분할 마스크, 영상 추적 좌표, 3D 경계 상자를 구조화된 JSON으로 제공합니다. [5]

### 몰모 3의 공개 크기와 라이선스는 어떻게 되나요?

4B(`Molmo3-4B`)와 8B(`Molmo3-8B`) 두 모델이 아파치 2.0 라이선스로 Hugging Face에 공개되었으며, vLLM 연동과 Ollama 라이브러리 배포를 지원합니다. [4][5][8]

### 몰모 3에 특정 좌표를 입력해 깊이나 정보를 질의할 수도 있나요?

네. `processor.encode_document`로 픽셀 또는 정규화 좌표를 프롬프트에 포함해 입력하면 지정한 지점의 미터 단위 깊이 등 공간 질의에 응답할 수 있습니다. [5]

## 인용 문장

- 앨런 AI 연구소(Ai2)는 2026년 12월 3일 아파치 2.0 라이선스로 Molmo3-4B와 Molmo3-8B를 공개했다. [1][4][5]
- 몰모 3는 전용 포인팅·분할 헤드로 2D·3D 좌표, 미터 단위 깊이, 표면 법선, COCO RLE 마스크, 영상 추적, 3D 경계 상자를 JSON으로 출력한다. [5]
- 몰모 3는 단일 이미지 학습 후 이미지·다중 이미지·영상 학습의 2단계로 훈련되었으며 지원 언어는 영어이다. [5]
- Ai2 자체 평가에서 몰모 3는 점 기반 깊이 추정과 표면 법선 추정 과제에서 Gemini 4 Argon 및 GPT-6 Astra보다 높은 성능을 기록했다. [1]
- 몰모 3는 Hugging Face, vLLM 연동 저장소, Ollama 모델 라이브러리를 통해 배포된다. [2][5][8]

## 연표

- 2026-12-03: Ai2가 Beyond the Model 오픈 연구 패키지의 마지막 공개로 Molmo 3(4B·8B)를 아파치 2.0 라이선스로 발표한다. [1][4][5]

## 출처

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). 게시일 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (확인일 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (확인일 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. 게시일 2026-12. https://allenai.org/papers/molmo3 (확인일 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (확인일 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (확인일 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (확인일 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (확인일 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (확인일 2026-12-04; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "몰모 3 (Molmo 3)." 버전 50f7f69b, 2026-12-04. https://mimirwiki.com/ko/wiki/molmo-3

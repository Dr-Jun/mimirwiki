---
title: "LTX-2.5"
subtitle: "최대 4K 다중 컷 동기화 영상·음향 생성을 지원하는 라이트릭스(Lightricks)의 생성 AI 모델 계열"
canonical_url: https://mimirwiki.com/ko/wiki/ltx-2-5
language: ko
page_class: entity
revision_sha256: 9ca325527942b2dd1488ada8aa6954cf8fc3009a88022e5cab3d04b89e2b63e6
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/ko/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/ko/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/ko/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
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

> LTX-2.5는 확산 비디오 디코더(Diffusion Video Decoder)와 컷 전환 간 인물·조명·음성을 일관되게 유지하는 네이티브 멀티샷(native multi-shot) 생성을 지원하며, 5개 화면비로 최대 4K 영상을 생성한다. 공개 가중치는 LTX-2.x 커뮤니티 라이선스로 Hugging Face에 배포되어 ComfyUI·LTX-Desktop에서 실행할 수 있으며, 2026년 11월 27일 Hugging Face 엔지니어링 블로그는 AWS Trainium3 장비 절반으로 10초 음향 포함 영상을 22~23초 만에 생성한 사례를 공개했다.

LTX-2.5는 라이트릭스(Lightricks)가 개발한 영상·음향 동시 생성 AI 모델 계열로, 호스팅 API 변형(ltx-2-5-fast, ltx-2-5-pro)과 Hugging Face 공개 가중치 및 로컬 워크플로 형태로 제공된다.

**다른 이름:** Lightricks LTX-2.5, LTX-2.5 영상·음향 생성 모델, ltx-2-5-fast, ltx-2-5-pro

## 핵심 정보

- **개발사 및 라이선스:** Lightricks; Hugging Face 공개 가중치는 ltx-2.x-community-license-agreement 적용 (기준 2026-11-29) [2]
- **호스팅 API 모델 변형:** `ltx-2-5-fast`(속도·저비용) 및 `ltx-2-5-pro`(고화질), 최대 4K 지원 (기준 2026-11-29) [1]
- **핵심 생성 기능:** 영상·음향 동시 생성, 확산 비디오 디코더, 네이티브 멀티샷, 텍스트·이미지·오디오 입력 (기준 2026-11-29) [1]
- **AWS Trainium3 실행 사례 (2026-11-27):** Hugging Face 팀이 `trn3.48xlarge`(64 NeuronCores) 절반 자원으로 10초 음향 포함 영상을 22~23초 만에 생성 (기준 2026-11-29) [3]

## 기본 정보

- **모델 계열:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, 공개 가중치) [1]
- **개발사:** 라이트릭스 (Lightricks) [2]
- **지원 모달리티:** 텍스트·이미지·오디오·비디오 입력 기반 동기화 영상·음향 생성 [2]
- **지원 화면비:** 16:9, 9:16, 1:1, 3:2, 2:3 (최대 4K) [1]
- **공개 가중치 저장소:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **공개 가중치 라이선스:** ltx-2.x-community-license-agreement [2]

## 모델 구조, 변형 및 멀티샷 기능

**LTX-2.5**는 라이트릭스(Lightricks)의 영상·음향 동시 생성 모델 계열로, **확산 비디오 디코더(Diffusion Video Decoder)**, 개선된 증류 모델, 그리고 한 번의 생성으로 여러 연결된 컷을 만들면서 인물·장면·조명·화풍·음성을 유지하는 **네이티브 멀티샷(native multi-shot)** 기능을 제공한다 [1][2].

라이트릭스 공식 API 문서에서는 두 가지 호스팅 변형을 구분한다 [1][5]: - **`ltx-2-5-fast`**: 속도와 비용 효율에 초점을 맞춘 변형으로 720p·1080p에서 24/25 FPS(6~20초) 및 48/50 FPS(6~10초)를 포함해 최대 4K 출력을 지원한다 [1]. - **`ltx-2-5-pro`**: 더 높은 화질을 겨냥한 변형으로 5개 화면비(`16:9`, `9:16`, `1:1`, `3:2`, `2:3`)에서 최대 4K 출력을 지원한다 [1].

두 변형 모두 텍스트-비디오, 이미지-비디오, 오디오-비디오(입력 오디오 길이에 맞춰 영상 길이 결정) 작업을 지원한다 [1].

## 공개 가중치, ComfyUI 및 LTX-Desktop 생태계

호스팅 API 및 API 변경 이력(Changelog)과 별도로 라이트릭스는 **Hugging Face**(`Lightricks/LTX-2.5`, `arxiv:2601.03233` 연동)에 `ltx-2.x-community-license-agreement` 라이선스로 공개 가중치를 배포한다 [2][4][5].

직접 설치·운영하려는 개발자와 크리에이터는 오픈소스 LTX 문서, **ComfyUI-LTXVideo** 2.5 전용 예제 워크플로, 그리고 **LTX-Desktop** 모델·LoRA 안내 문서를 활용해 로컬이나 자체 서버에서 파이프라인을 구성할 수 있다 [4][6][7].

## 2026년 11월 AWS Trainium3 실행 사례

2026년 **11월 27일** Hugging Face 엔지니어(David Corvoysier, Jingya Huang, Sayak Paul)는 기술 블로그(*Taking Trainium3 to the Track: Generating Videos with LTX-2.5*)를 통해 AWS의 맞춤형 AI 가속기 **Trainium3** 인스턴스(`trn3.48xlarge`, 64 NeuronCores)에서 LTX-2.5를 구동·최적화한 결과를 공개했다 [3].

해당 사례에 따르면 모델을 메모리에 적재한 뒤 `trn3.48xlarge` 장비의 절반 자원을 사용해 **음향이 포함된 10초 분량 영상을 22~23초 만에 생성**했다 [3]. 이는 호스팅 API 요금제가 아니라 공개 가중치 LTX-2.5를 클라우드 전용 가속기에서 최적화 실행한 엔지니어링 실증 사례다 [1][3].

## 이용 방식 비교 및 미확인 사항

이용 관점에서 세 경로는 성격이 다르다. **호스팅 API**(`ltx-2-5-fast`/`pro`)는 인프라 관리 없이 바로 호출하는 서비스이고, **공개 모델**(`Lightricks/LTX-2.5`, ComfyUI, LTX-Desktop)은 커뮤니티 라이선스 범위 내에서 로컬·자체 호스팅과 LoRA 확장이 가능하며, **Trainium3 사례**는 특정 클라우드 가속기에서의 성능 실증 기록이다 [1][2][3][6][7].

2026년 11월 29일 기준 타 GPU 가속기 대비 독립 동일 조건 비교 벤치마크, 세부 버전별 호환성 범위 및 실제 상용 서비스 운영 비용 비교는 확인되지 않았다 [3][5].

## 자주 묻는 질문

### LTX-2.5의 호스팅 API, 공개 모델, AWS Trainium3 실행 사례는 어떻게 다른가요?

호스팅 API는 관리형 엔드포인트(ltx-2-5-fast/pro)로 최대 4K 생성을 제공하고, Hugging Face 공개 가중치는 커뮤니티 라이선스 하에 ComfyUI·LTX-Desktop·자체 서버 실행을 지원하며, 11월 27일 Hugging Face 블로그는 AWS Trainium3 가속기에서의 최적화 실행 사례입니다. [1][2][3][6][7]

### LTX-2.5의 네이티브 멀티샷(native multi-shot) 기능이란 무엇인가요?

라이트릭스 문서에 따르면 단일 생성 과정에서 여러 연결된 컷을 생성하면서 컷 간 인물, 장면, 조명, 시각 스타일 및 음성을 일관되게 유지하는 기능입니다. [1]

### AWS Trainium3에서 LTX-2.5를 실행한 결과는 어떠했나요?

2026년 11월 27일 Hugging Face 엔지니어링 블로그는 모델 적재 후 trn3.48xlarge(64 NeuronCores) 장비의 절반 자원으로 음향이 포함된 10초 영상을 22~23초 만에 생성했다고 보고했습니다. [3]

### Hugging Face 공개 가중치 LTX-2.5의 라이선스는 무엇인가요?

Lightricks/LTX-2.5 저장소에는 ltx-2.x-community-license-agreement 라이선스가 명시되어 있습니다. [2][4]

## 인용 문장

- 라이트릭스 LTX-2.5는 호스팅 API 변형 ltx-2-5-fast와 ltx-2-5-pro를 통해 5개 화면비, 최대 4K, 네이티브 멀티샷 기반의 동기화 영상·음향 생성을 지원한다. [1][5]
- LTX-2.5 공개 가중치는 Hugging Face(Lightricks/LTX-2.5)에 ltx-2.x-community-license-agreement로 배포되며 오픈소스 문서, ComfyUI 2.5 워크플로, LTX-Desktop 모델·LoRA 문서가 함께 제공된다. [2][4][6][7]
- 2026년 11월 27일 Hugging Face 엔지니어링 블로그는 AWS Trainium3(trn3.48xlarge, 64 NeuronCores) 절반 자원에서 모델 적재 후 10초 음향 포함 LTX-2.5 영상을 22~23초 만에 생성했다고 밝혔다. [3]
- 다른 가속기 대비 독립 성능 비교, 버전별 전체 호환성 및 실제 상용 서비스 비용은 2026년 11월 29일 기준 확인되지 않았다. [3][5]

## 연표

- 2026-11-27: Hugging Face 엔지니어링 팀이 AWS Trainium3 trn3.48xlarge 절반 자원에서 10초 LTX-2.5 영상·음향을 22~23초 만에 생성한 기술 사례 공개. [3]

## 출처

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (확인일 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (확인일 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. 게시일 2026-11-27. https://huggingface.co/blog/video-trainium3 (확인일 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (확인일 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (확인일 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (확인일 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (확인일 2026-11-29; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "LTX-2.5." 버전 9ca32552, 2026-11-29. https://mimirwiki.com/ko/wiki/ltx-2-5

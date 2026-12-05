---
title: "딥시크 V4.1 플래시"
subtitle: "딥시크가 MIT 라이선스로 가중치를 공개한 5,520억 기본망·1,960억 Engram 멀티모달 MoE 모델"
canonical_url: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
language: ko
page_class: entity
revision_sha256: 6e257e9e006c612d2dc7dc6865e629be2489621ac7bc0d767ea174e1ca1826ff
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# 딥시크 V4.1 플래시

> 딥시크 V4.1 플래시(DeepSeek-V4.1-Flash)는 딥시크가 2026년 9월 10일 공개한 MIT 라이선스 멀티모달 혼합전문가(MoE) 모델이다. 9월 17일 기술 보고서(arXiv:2609.19969)는 기본망 5,520억 개(입력 활성 80억·출력 활성 160억)와 Engram 1,960억 개 파라미터(합계 7,480억 개), 최대 100만 토큰 문맥을 기술한다. 10월 17일 1017 갱신판(API명 deepseek-flash)이 나왔으며, 12월 3일 Axel Labs가 단일 RTX 4090과 468.1GiB 서버 RAM 구동 시연을 공개했다.

딥시크 V4.1 플래시(DeepSeek-V4.1-Flash)는 딥시크(DeepSeek)가 2026년 9월 10일 MIT 라이선스로 가중치를 공개한 멀티모달 혼합전문가(Mixture-of-Experts, MoE) 모델이다.

**다른 이름:** DeepSeek-V4.1-Flash, DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## 핵심 정보

- **개발사:** 딥시크(DeepSeek) [1]
- **출시 / 갱신:** 2026-09-10 발표 / 2026-10-17 1017판 [1]
- **아키텍처:** 비대칭 Causal Encoder-Decoder MoE + Engram [1]
- **파라미터 규모:** 기본망 5,520억 + Engram 1,960억(합계 7,480억) [2]
- **활성 파라미터:** 입력 80억, 출력 160억 [1]
- **라이선스 / 문맥:** MIT 라이선스 / 최대 100만 토큰 [3]

## 기본 정보

- **분류:** 멀티모달 MoE 언어 모델 [1]
- **라이선스:** MIT(공개 가중치) [3]
- **기술 보고서:** arXiv:2609.19969(2026-09-17) [2]
- **API 모델명:** deepseek-flash [5]
- **갱신 체크포인트:** DeepSeek-V4.1-Flash-1017(2026-10-17) [4]
- **2026년 12월 시연:** Axel Labs: RTX 4090 1장 + 호스트 RAM 468.1GiB [7]

## 비대칭 MoE 구조와 파라미터 구성

딥시크는 2026년 9월 10일 네이티브 시각 이해를 갖춘 새 아키텍처 계열의 소형 모델로 DeepSeek-V4.1-Flash를 발표했고, 9월 17일 기술 보고서(arXiv:2609.19969)를 제출했다.[1][2]

이 모델은 입력마다 내부 계산 경로 일부만 선택하는 혼합전문가(MoE) 기반 비대칭 Causal Encoder-Decoder 구조를 채택해 입력 처리 시 80억 개, 출력 생성 시 160억 개 파라미터를 활성화하며 KV 캐시 사용량을 줄였다.[1] 기술 보고서는 **기본망 파라미터 5,520억 개**와 **Engram 파라미터 1,960억 개**를 구분해 기술하며(합계 7,480억 개), 최대 문맥 길이는 100만 토큰이다.[2]

## 공개 가중치, 1017 갱신판 및 API 제공

원판 가중치는 허깅페이스(Hugging Face)에 MIT 라이선스로 공개됐다.[3] 이어 2026년 10월 17일 갱신 체크포인트 `DeepSeek-V4.1-Flash-1017`이 공개됐으며, 딥시크 API 문서는 호스팅 API 모델명으로 `deepseek-flash`를 안내한다.[4][5][6] 공개 가중치 자체 구동과 호스팅 API는 별개의 이용 경로이다.[4][5]

## 2026년 12월 3일 Axel Labs 단일 RTX 4090 시연

이 모델이 2026년 12월 초 다시 주목받은 계기는 12월 3일 Axel Labs가 공개한 시연이다. Axel Labs는 `deepseek-ai/DeepSeek-V4.1-Flash-1017`(합계 7,480억 파라미터)의 원본 FP8 + MXFP4 배포 정밀도 가중치를 재양자화 없이 단일 24GB NVIDIA RTX 4090 GPU와 AMD EPYC 9534 서버 CPU 환경에서 구동했다고 발표했다.[7]

회사가 공개한 Axel Engine 상주 호스트 RAM 사용량은 468.1GiB였으며, 단일 비추론(thinking off) 요청에서 6,862개 출력 토큰을 91.61초에 생성해 디코드 초당 78.76토큰, 첫 토큰 대기 4.50초를 포함한 종단 간 초당 74.91토큰을 기록했다고 보고했다.[7]

## 시연 해석 시 유의점과 미확인 사항

Axel Labs가 보고한 처리량은 해당 서버용 EPYC CPU, 468.1GiB 대용량 호스트 메모리, 단일 요청 프롬프트 조건에 묶인 수치이다.[7] 2026년 12월 5일 기준으로 제3자의 독립 재현이나 일반 소비자용 PC에서의 동일 성능은 확인되지 않았다.

## 자주 묻는 질문

### DeepSeek-V4.1-Flash의 파라미터 수가 5,520억 개와 7,480억 개로 다르게 표기되는 이유는 무엇인가요?

기술 보고서가 기본망 MoE 파라미터 5,520억 개와 Engram 파라미터 1,960억 개를 구분해 적기 때문이며, 7,480억 개는 두 부분을 합산한 전체 크기입니다. [1][2][7]

### 가중치 라이선스와 호스팅 API 모델명은 무엇인가요?

허깅페이스에 공개된 원판 및 1017 갱신판 가중치는 MIT 라이선스이며, 딥시크 호스팅 API에서는 deepseek-flash 모델명으로 제공됩니다. [3][4][5]

### Axel Labs의 RTX 4090 시연은 일반 가정용 PC에서도 같은 속도로 돌아간다는 뜻인가요?

아닙니다. GPU는 24GB RTX 4090 한 장이었지만 AMD EPYC 9534 서버 CPU와 468.1GiB의 대용량 호스트 RAM을 사용한 결과이며, 일반 PC에서의 동일 성능이나 독립 재현은 확인되지 않았습니다. [7]

### 1017 갱신판은 언제 공개됐나요?

2026년 10월 17일 허깅페이스에 DeepSeek-V4.1-Flash-1017 체크포인트로 공개됐으며 같은 날 딥시크 API 문서에도 반영됐습니다. [4][5][6]

## 인용 문장

- 딥시크는 2026년 9월 10일 네이티브 시각 이해를 지원하는 비대칭 Causal Encoder-Decoder MoE 모델 DeepSeek-V4.1-Flash를 MIT 라이선스로 공개했다. [1][3]
- 기술 보고서 arXiv:2609.19969는 기본망 파라미터 5,520억 개(입력 활성 80억·출력 활성 160억)와 Engram 파라미터 1,960억 개(합계 7,480억 개), 최대 100만 토큰 문맥을 구분해 기술한다. [1][2]
- 2026년 10월 17일 1017 갱신판(DeepSeek-V4.1-Flash-1017)이 공개됐으며 호스팅 API 모델명은 deepseek-flash이다. [4][5][6]
- 2026년 12월 3일 Axel Labs는 원본 FP8+MXFP4 정밀도의 7,480억 파라미터 가중치를 단일 24GB RTX 4090과 AMD EPYC 9534·호스트 RAM 468.1GiB 환경에서 구동했다고 보고했다. [7]

## 연표

- 2026-09-10: 딥시크가 MIT 라이선스 멀티모달 MoE 모델 DeepSeek-V4.1-Flash를 발표했다. [1][3]
- 2026-09-17: 기본망 5,520억·Engram 1,960억 파라미터와 100만 토큰 문맥을 담은 기술 보고서(arXiv:2609.19969)가 제출됐다. [2]
- 2026-10-17: DeepSeek-V4.1-Flash-1017 갱신판과 API 모델명 deepseek-flash 안내가 공개됐다. [4][5][6]
- 2026-12-03: Axel Labs가 RTX 4090 1장과 AMD EPYC 9534·호스트 RAM 468.1GiB 환경 구동 시연을 공개했다. [7]

## 출처

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. 게시일 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (확인일 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 게시일 2026-09-17. https://arxiv.org/html/2609.19969 (확인일 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. 게시일 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (확인일 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. 게시일 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (확인일 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. 게시일 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (확인일 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. 게시일 2026-10-17. https://api-docs.deepseek.com/updates/ (확인일 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. 게시일 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (확인일 2026-12-05; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "딥시크 V4.1 플래시." 버전 6e257e9e, 2026-12-05. https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash

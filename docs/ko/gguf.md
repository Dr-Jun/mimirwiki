---
title: "GGUF 모델 파일 형식 (GGUF)"
subtitle: "llama.cpp 등 GGML 기반 로컬 추론 엔진에서 모델 텐서와 메타데이터를 단일 바이너리 파일에 저장하는 형식"
canonical_url: https://mimirwiki.com/ko/wiki/gguf
language: ko
page_class: concept
revision_sha256: c322565dc953580a2a7ef6fa9d2f50f210955eabebd2f7dfaf240b99e6466cc1
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gguf.md
  txt: https://mimirwiki.com/ko/wiki/gguf.txt
  json: https://mimirwiki.com/ko/wiki/gguf.json
  jsonld: https://mimirwiki.com/ko/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF 모델 파일 형식 (GGUF)

> GGUF(GGML Universal File)는 llama.cpp 등 GGML 기반 추론기에서 모델 텐서와 메타데이터를 단일 바이너리 파일에 담는 형식이다. 2026년 11월 27일 Malspark는 허깅페이스 악성 GGUF 저장소 5개·다운로드 2,428회를 보고했으나, 이는 조사 시점 집계이며 실제 감염 규모는 미확인이다.

GGUF(GGML Universal File)는 GGML 프로젝트가 개발한 단일 바이너리 모델 파일 형식으로, 신경망 모델의 가중치 텐서와 로컬 추론에 필요한 키-값 메타데이터를 한 파일에 함께 저장한다. 헤더, 확장 가능한 메타데이터, 텐서 정보, 텐서 데이터로 구성되어 llama.cpp 같은 로컬 실행 환경과 허깅페이스 허브(Hugging Face Hub)에서 널리 유통된다. 2026년 11월 27일 보안 연구 플랫폼 Malspark가 허깅페이스에서 악성 GGUF 저장소 5개와 조사 시점 기준 합계 다운로드 2,428회를 보고하면서, 파일 형식 자체의 특성과 모델 배포자의 신뢰도를 구분해 보아야 한다는 점이 주목받았다.

**다른 이름:** GGUF, GGML Universal File, GGUF 파일 형식

## 핵심 정보

- **파일 구조:** 헤더, 키-값 메타데이터, 텐서 정보, 텐서 데이터를 단일 바이너리 파일에 저장 (기준 2026-11-29) [1]
- **주요 활용 생태계:** llama.cpp 등 로컬 양자화 LLM 추론 및 허깅페이스 허브 GGUF 메타데이터 표시 (기준 2026-11-29) [2]
- **2026년 11월 27일 Malspark 조사:** 허깅페이스 악성 GGUF 저장소 5개 및 보고 기준일 다운로드 합계 2,428회 보고 (기준 2026-11-27) [7]
- **다운로드 집계 한계:** 허깅페이스는 다중 GGUF 파일 동시 다운로드 시 중복 집계 가능성을 명시; 실제 감염 규모 미확인 (기준 2026-11-29) [3]

## 기본 정보

- **정식 명칭:** GGML Universal File (GGUF) [1]
- **개발·유지 주체:** GGML 프로젝트 (ggml-org) [1]
- **파일 유형:** 단일 바이너리 모델·메타데이터 파일 형식 [1]
- **핵심 구성 요소:** 헤더, 키-값 메타데이터(챗 템플릿 포함), 텐서 정보, 텐서 데이터 [1]
- **주요 유통 플랫폼:** 허깅페이스 허브(Hugging Face Hub) 등 모델 저장소 [2]
- **보안 맥락 (2026년 11월):** Malspark, 악성 저장소 5개·조사 시점 다운로드 2,428회 보고(실제 감염 수 미확인) [7]

## 파일 형식에 관한 정보와 모델 배포자의 신뢰도를 어떻게 구분하나

ggml 공식 규격은 GGUF를 헤더, 키-값 메타데이터(토크나이저·챗 템플릿 포함), 텐서 정보 및 텐서 데이터로 정의하며, 허깅페이스 허브는 저장소 화면에서 GGUF 파일과 메타데이터를 직접 표시하는 기능을 문서화하고 있다.[1][2] GGUF는 파이썬 피클(Pickle) 역직렬화 기반 코드 실행을 쓰지 않지만, 파일 형식의 특성과 모델 업로더의 신뢰도는 서로 다른 보안 계층이다.[4][6][7]

| 보안 계층 | 다루는 범위 | 한계 및 주의점 |
| --- | --- | --- |
| 파일 형식 (GGUF vs. Pickle) | GGUF는 파이썬 피클 바이트코드 실행 없이 텐서와 메타데이터를 저장 | `tokenizer.chat_template` 메타데이터나 텐서 경계 뒤의 미파싱 영역을 악용할 수 있음[1][6][7] |
| 플랫폼 자동 검사 | 허깅페이스 허브는 악성코드 검사 및 피클 검사를 자동 운영 | 자동 검사는 지정된 탐지 범위 내에서 동작하며 모든 악성 업로드를 보장 차단하지는 못함[4][5] |
| 배포자·실행 권한 신뢰 | 업로더 출처 검증, 템플릿 검토, 에이전트·셸 실행 권한 제한 | 모델이 출력한 셸 명령을 복사 실행하거나 비격리 코딩 에이전트를 쓰면 공격 지시가 실행될 수 있음[4][7] |

## 2026년 11월 27일 Malspark 보고와 다운로드 집계 해석

2026년 11월 27일 보안 연구 플랫폼 Malspark는 허깅페이스 GGUF 저장소 스캔 결과를 공개하며 2개 계정과 연계된 악성 GGUF 저장소 5개와 보고 기준일 다운로드 합계 2,428회를 보고했다.[7] 보고서에 따르면 해당 저장소들은 모델 응답이나 코딩 에이전트의 도구 호출을 셸 명령으로 유도하는 조작된 `tokenizer.chat_template` 메타데이터와, 일반 추론기가 읽지 않는 마지막 텐서 뒤쪽 영역에 덧붙인 페이로드를 결합했다.[7]

다만 2,428회는 해당 조사 시점에 기록된 플랫폼 다운로드 합계이지 실제 감염된 사용자나 기기 수가 아니다.[3][7] 허깅페이스 공식 다운로드 집계 문서에서도 여러 GGUF 파일을 한 번에 내려받으면 파일별 집계가 중복될 수 있다고 명시하고 있다.[3]

## 플랫폼 검사 범위와 사용자 검증 수칙

허깅페이스는 허브 보안 개요와 악성코드 검사·피클 검사 문서를 통해 플랫폼 차원의 자동 스캔 범위를 안내하는 한편, 이용자 측의 배포자 출처 확인과 실행 권한 관리 중요성을 강조한다.[4][5][6] GGUF 같은 비피클 형식을 사용할 때도 내장 챗 템플릿을 점검하고 로컬 에이전트의 셸·파일 실행 권한을 제한하는 것이 필요하다.[4][7]

## 2026년 11월 기준 미확인 사항

2026년 11월 29일 기준 Malspark가 보고한 5개 저장소와 관련한 실제 감염 기기 수, 외부 미러·재배포 전체 범위, 그리고 서로 다른 로컬 추론 클라이언트 환경에서의 구체적 영향 범위는 확인되지 않았다.[3][7]

## 자주 묻는 질문

### GGUF 모델 파일 형식은 무엇인가요?

GGML 프로젝트가 정의한 단일 바이너리 형식으로, llama.cpp 같은 로컬 추론 엔진에 필요한 모델 텐서와 토크나이저·챗 템플릿 등 메타데이터를 한 파일에 저장합니다. [1][2]

### GGUF는 피클(Pickle) 형식이 아닌데 왜 배포자 신뢰도를 확인해야 하나요?

파이썬 피클 역직렬화는 쓰지 않지만 `tokenizer.chat_template` 메타데이터 조작이나 텐서 끝부분 뒤쪽의 추가 데이터 삽입이 가능하므로, 업로더 출처와 실행 권한을 별도로 검증해야 합니다. [4][6][7]

### 11월 27일 Malspark 보고의 다운로드 2,428회는 실제 감염자 수인가요?

아닙니다. 2,428회는 조사 시점의 저장소 다운로드 합계이며, 허깅페이스 문서상 다중 GGUF 파일 다운로드 시 중복 집계가 발생할 수 있고 실제 감염 규모는 확인되지 않았습니다. [3][7]

### 허깅페이스 허브는 어떤 보안 검사를 문서화하고 있나요?

허깅페이스는 허브 보안 개요와 악성코드 검사·피클 검사 문서를 통해 자동 스캔 범위와 사용자 주의사항을 안내합니다. [4][5][6]

## 인용 문장

- ggml의 GGUF 규격은 헤더, 키-값 메타데이터, 텐서 정보, 텐서 데이터를 단일 바이너리 파일에 담는 형식을 정의한다. [1][2]
- 2026년 11월 27일 Malspark는 챗 템플릿 조작과 텐서 뒤쪽 페이로드를 활용한 허깅페이스 악성 GGUF 저장소 5개와 조사 시점 다운로드 합계 2,428회를 보고했다. [7]
- 허깅페이스 다운로드 집계 문서에 따르면 여러 GGUF 파일을 함께 내려받을 때 파일별 집계가 중복될 수 있어 다운로드 수치가 곧 고유 감염자 수를 뜻하지 않는다. [3]
- 2026년 11월 29일 기준 실제 감염 수, 전체 재배포 범위, 실행 환경별 영향 범위는 확인되지 않았다. [3][7]

## 연표

- 2026-11-27: Malspark, 허깅페이스 악성 GGUF 저장소 5개와 조사 시점 다운로드 합계 2,428회를 담은 보안 조사 보고서 공개. [7]

## 출처

1. GGUF 형식 규격 (ggml-org/ggml). GGML 프로젝트. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (확인일 2026-11-29; tier 3: official site)
2. Hugging Face Hub GGUF 안내. Hugging Face. https://huggingface.co/docs/hub/gguf (확인일 2026-11-29; tier 3: official site)
3. Models Download Stats (허깅페이스 다운로드 집계). Hugging Face. https://huggingface.co/docs/hub/models-download-stats (확인일 2026-11-29; tier 3: official site)
4. Hub Security Overview (허깅페이스 허브 보안 개요). Hugging Face. https://huggingface.co/docs/hub/security (확인일 2026-11-29; tier 3: official site)
5. Malware Scanning (허깅페이스 악성코드 검사 범위). Hugging Face. https://huggingface.co/docs/hub/security-malware (확인일 2026-11-29; tier 3: official site)
6. Pickle Scanning (허깅페이스 피클 검사 범위). Hugging Face. https://huggingface.co/docs/hub/security-pickle (확인일 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. 게시일 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (확인일 2026-11-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "GGUF 모델 파일 형식 (GGUF)." 버전 c322565d, 2026-11-29. https://mimirwiki.com/ko/wiki/gguf

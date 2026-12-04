---
title: "프렐류드 9B (Prelude 9B)"
subtitle: "오픈유로LLM(OpenEuroLLM) 컨소시엄이 공개한 90억 매개변수 다국어 오픈소스 기초 언어 모델"
canonical_url: https://mimirwiki.com/ko/wiki/prelude-9b
language: ko
page_class: entity
revision_sha256: 8072346d0707c84a5c10050dbebd3f60f9f2066e3077c197d140f27124c14f16
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/prelude-9b.md
  txt: https://mimirwiki.com/ko/wiki/prelude-9b.txt
  json: https://mimirwiki.com/ko/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/ko/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# 프렐류드 9B (Prelude 9B)

> 프렐류드 9B(Prelude 9B)는 오픈유로LLM 컨소시엄이 아파치 2.0 라이선스로 공개한 90억 9,500만 매개변수 밀집형 기초 언어 모델이다. 레오나르도 슈퍼컴퓨터에서 35개 유럽 중심 언어 약 10조 토큰으로 학습했으며, 후속 미세조정 연구를 위해 모델 체크포인트·학습 자료·설정·평가 결과를 함께 제공한다.

프렐류드 9B(Prelude 9B)는 유럽연합(EU) 공동 재정 지원을 받는 오픈유로LLM(OpenEuroLLM) 컨소시엄이 아파치 2.0(Apache 2.0) 라이선스로 공개한 90억 9,500만(9.095B) 매개변수의 밀집형(dense) 텍스트 전용 기초 언어 모델(base language model)이다. 내부 코드명 `baby`로 개발되었으며, Qwen3 디코더 전용 트랜스포머 구조를 따르고 이탈리아 CINECA의 레오나르도(Leonardo) 슈퍼컴퓨터 GPU 1,024개로 약 10조 토큰을 학습했다. 대화형 비서가 아니라 후속 미세조정과 연구의 출발점으로 설계되었으며, 체크포인트·초기 학습 자료·데이터 처리 코드·학습 로그·자체 평가 결과를 함께 공개한다.

**다른 이름:** Prelude 9B base, openeurollm/prelude-base, 오픈유로LLM 프렐류드

## 핵심 정보

- **개발 주체:** OpenEuroLLM 컨소시엄 [1]
- **매개변수 규모:** 9.095B (밀집형) [4]
- **학습 토큰량:** 약 10조 토큰 [1]
- **문맥 길이:** 4K 학습 후 256K 확장 [1]
- **라이선스:** Apache 2.0 [2]

## 기본 정보

- **개발 주체:** OpenEuroLLM 컨소시엄 (EU 과제 101195233) [1]
- **모델 유형:** 밀집형 자기회귀 디코더 전용 트랜스포머 [2]
- **매개변수:** 90억 9,500만 (9.095B) [4]
- **기반 구조:** Qwen3 (36층, 은닉 차원 4096) [2]
- **토크나이저:** 256k SentencePiece BPE (어휘 262,145) [2]
- **학습 장비:** 256노드 / GPU 1,024개, 레오나르도(CINECA) [2]
- **데이터 전처리:** EuroHPC LUMI 슈퍼컴퓨터 [3]
- **지원 언어:** 데이터 분석 기준 35개 (목표 36개 언어) [4]
- **지식 기준 시점:** 2025년 말 [1]
- **라이선스:** Apache 2.0 [2]

## 프렐류드 9B 구조와 학습 환경

프렐류드 9B(Prelude 9B)는 입력·출력 임베딩을 분리한(untied embeddings) Qwen3 계열 구조를 따르는 90억 9,500만 매개변수의 밀집형 텍스트 전용 트랜스포머 모델이다.[2][4] 36개 레이어, 은닉 차원(hidden size) 4,096, SwiGLU 피드포워드 차원 12,288, 어텐션 헤드 32개 및 KV 그룹 8개(헤드 차원 128), 회전 위치 임베딩(RoPE, base 100,000), RMSNorm 및 QK-norm, BF16 정밀도를 사용한다.[2]

컨소시엄은 유럽 언어 처리 효율을 높이기 위해 자체 학습한 256k 어휘 규모의 SentencePiece BPE 토크나이저(실제 어휘 262,145개, 텐서 병렬화 효율을 위해 262,272로 패딩; 128k/131k 변형 포함)를 적용했다.[1][2] 학습은 CINECA의 레오나르도 슈퍼컴퓨터 256노드(GPU 1,024개)에서 총 1,192,093회 반복(약 10조 토큰)으로 진행되었으며, 8조 토큰의 워밍업-안정(warmup-stable) 단계와 2조 토큰의 어닐링(annealing) 단계를 거친 뒤 문맥 길이를 4K에서 256K 토큰으로 확장했다.[1][2][3]

## 프렐류드 9B 학습 자료와 유럽 언어 구성

프렐류드 9B의 학습 데이터는 유럽고성능컴퓨팅(EuroHPC) LUMI 슈퍼컴퓨터에서 벤치마크 오염 제거(decontamination)와 개인식별정보(PII) 마스킹을 거쳐 준비되었다.[3] 공식 데이터 분석 페이지는 11개 데이터셋 계열과 35개 언어 그룹에 걸쳐 9.79조 공개 토큰(9,786,924,145,585)을 집계하며, 프로젝트 개요 페이지는 목표 언어 36개, 모델 카드는 언어·문자 코드 41개를 표기한다.[2][4][5]

| 데이터셋 계열 | 공개 토큰량 | 비중 |
| --- | --- | --- |
| `dclm-1.0` | 3.49T | 35.7% |
| `nemotron-cc-1.0` | 2.50T | 25.6% |
| `finepdfs-1.0.0` | 1.31T | 13.3% |
| `hplt-3.0` | 979.7B | 10.0% |
| `nemotron-cc-tower+-0.1` | 455.8B | 4.7% |
| `nemotron-cc-opus-1.1` | 354.7B | 3.6% |
| `finepdfs-edu-1.0.0` | 284.2B | 2.9% |
| `starcoder-0.0.0` | 276.9B | 2.8% |
| `olmo-mix-1124` / `megamath` / `finemath` | 합산 133.8B | 1.4% |

상위 구성 기준으로 영어 텍스트·수학·코드 자료가 전체의 약 80%를 차지하며, 나머지 약 20%가 기타 유럽 언어 텍스트로 배분되어 있다.[1][2]

## 프렐류드 9B 공개 자료와 컨소시엄 자체 평가

오픈유로LLM은 아파치 2.0 라이선스 아래 최종 기초 모델(`prelude-base`), 어닐링 전후 브랜치(`pre-anneal`, `post-anneal`), 2,400회 반복마다 저장한 중간 체크포인트, 워밍업-안정 단계 학습 자료(`baby` 컬렉션), `training-data-packer` 패키징 코드, Weights & Biases 학습 로그, 평가 점수를 공개했다.[1][2][6][8][9] 어닐링과 문맥 확장에 쓰인 `flag` 데이터 컬렉션은 패키징 작업 중이며 2026년 12월 공개될 예정이라고 안내되어 있다.[1][3]

오픈유로LLM 공식 벤치마크 대시보드의 오염 제거 다국어 평가 7개 그룹(0~1 척도)에서 `Prelude-base 9B`는 평균 0.67(ARC Challenge MT 0.48, Belebele 0.87, Global MMLU 0.66, INCLUDE 0.62, MultiBLiMP 0.94, XCSQA 0.44, xHellaSwag 0.65)을 기록했다.[7] 같은 표에서 컨소시엄이 비교 제시한 평균은 Apertus 8B 0.63, EuroLLM 9B 0.58, Llama 3.1 8B 0.59, Qwen3.5 9B 0.67이다.[7] 영어·독일어·노르웨이어(NorEval)·핀란드어(FIN-bench) 평가도 함께 공개되며, 모델은 `transformers`, `vLLM`, `SGLang`에서 바로 실행할 수 있다.[1][2][7]

## 프렐류드 9B 한계와 추후 공개 예정 사항

오픈유로LLM은 프렐류드 9B가 다음 토큰 예측을 수행하는 순수 사전학습 기초 모델이며, 지시 학습(instruction tuning), 정렬(alignment), 안전 필터링을 거치지 않았다고 명시한다.[1] 거부 응답이나 대화 능력, 실시간 접근, 도구 호출 기능이 없고 지식 기준 시점은 2025년 말이므로, 추가 미세조정과 안전 조치 없이 챗봇이나 고위험 의사결정에 바로 투입해서는 안 된다.[1]

2026년 12월 4일 기준 지시 학습 버전인 `prelude-instruct`는 개발 중이며, 프로젝트 페이지에는 후속 32B 밀집형 모델이 예고되어 있다.[1][4] 공식 발표 페이지에 별도 게시일이 표기되지 않았고, `prelude-instruct` 배포 일정, 보류된 어닐링·문맥 확장 학습 자료 공개 완료 여부, 독립 제3자의 벤치마크 재현 결과는 아직 확인되지 않았다.[1][3]

## 자주 묻는 질문

### 프렐류드 9B(Prelude 9B)는 어떤 모델인가요?

유럽연합(EU) 공동 지원을 받는 오픈유로LLM 컨소시엄이 아파치 2.0 라이선스로 공개한 첫 공식 기초 언어 모델로, 90억 9,500만 매개변수의 밀집형 텍스트 전용 모델입니다. [1][2][4]

### 프렐류드 9B를 바로 챗봇으로 사용할 수 있나요?

아닙니다. 오픈유로LLM은 프렐류드 9B가 지시 학습이나 안전 정렬을 거치지 않은 사전학습 기초 모델이므로, 대화형 서비스에 쓰려면 후속 미세조정과 안전 장치가 필요하다고 안내합니다. [1]

### 프렐류드 9B는 어떤 언어와 규모로 학습되었나요?

약 10조 토큰(8조 워밍업-안정 + 2조 어닐링)으로 학습했으며, 영어·수학·코드가 약 80%, 기타 유럽 언어가 약 20%입니다. 공식 데이터 분석 페이지에는 35개 언어 그룹이 집계되어 있고 프로젝트 개요에는 36개 목표 언어가 표기되어 있습니다. [1][3][4][5]

### 현재 공개된 자료와 추후 공개 예정 자료는 어떻게 구분되나요?

기초 모델 가중치, 어닐링 전후 및 중간 체크포인트, 워밍업-안정 학습 자료, 데이터 패키징 코드, 평가 점수는 아파치 2.0으로 공개되었습니다. 어닐링·문맥 확장용 `flag` 데이터 컬렉션과 지시 학습 모델(`prelude-instruct`)은 추후 공개 예정입니다. [1][3][8][9]

## 인용 문장

- 프렐류드 9B는 Qwen3 구조를 따르는 90억 9,500만(9.095B) 매개변수의 밀집형 디코더 전용 트랜스포머이며 아파치 2.0 라이선스로 공개되었다. [2][4]
- 오픈유로LLM은 CINECA 레오나르도 슈퍼컴퓨터 256노드(GPU 1,024개)에서 약 10조 토큰으로 프렐류드 9B를 학습했다. [1][2]
- 프렐류드 9B는 4K 문맥 길이로 사전학습된 뒤 256K 토큰까지 지원하도록 확장되었다. [1][2]
- 오픈유로LLM 데이터 분석 페이지는 11개 데이터셋 계열과 35개 언어에 걸쳐 9.79조 공개 토큰을 집계하며, 전체의 약 80%가 영어·수학·코드이다. [1][5]
- 오픈유로LLM의 오염 제거 다국어 벤치마크 7개 그룹 평가에서 Prelude-base 9B는 평균 0.67을 기록했다. [7]

## 연표

- 2025-12: 프렐류드 9B 사전학습 데이터의 지식 기준 시점(2025년 말). [1]
- 2026-12: 오픈유로LLM이 프렐류드 9B 기초 모델, 어닐링 전후 체크포인트, 초기 학습 자료 및 평가를 공개하고 `flag` 자료의 12월 공개를 예고한다. [1][3][8][9]

## 출처

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (확인일 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (확인일 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (확인일 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (확인일 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (확인일 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (확인일 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (확인일 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (확인일 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (확인일 2026-12-04; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "프렐류드 9B (Prelude 9B)." 버전 8072346d, 2026-12-04. https://mimirwiki.com/ko/wiki/prelude-9b

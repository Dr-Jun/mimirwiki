---
title: "미스트랄 크래시 다이내믹스(Crashtral)"
subtitle: "미스트랄 AI가 발표한 차량 전면 충돌 시뮬레이션용 물리 파운데이션 모델"
canonical_url: https://mimirwiki.com/ko/wiki/mistral-crashtral
language: ko
page_class: entity
revision_sha256: 70a7151ee66259cb5628ce4b9d9f5399d4e779db5088d12b7a576f96b7696ecc
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/ko/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/ko/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/ko/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# 미스트랄 크래시 다이내믹스(Crashtral)

> 미스트랄 크래시 다이내믹스(Mistral Crash Dynamics, 별칭 Crashtral)는 미스트랄 AI(Mistral AI)가 타임스트랄(Timestral)·클립스트랄(Clipstral)과 함께 특화 모델군 '포지드 모델(Forged models)'로 선보인 첫 물리 파운데이션 모델이다. 2026년 12월 3일 얼리 프리뷰로 공개됐으며, 유한요소해석(FEA) 충돌 시뮬레이션 데이터를 학습해 차량 전면 충돌 시 전체 차체 변형 궤적을 수 초 만에 예측한다. 오픈 가중치는 2027년 1월 허깅페이스(Hugging Face) 공개 예정이다.

미스트랄 크래시 다이내믹스(Crashtral)는 미스트랄 AI가 차량 전면 충돌 시 전체 차체 변형을 수 초 만에 예측하기 위해 개발한 첫 물리 파운데이션 모델이다.

**다른 이름:** Crashtral, 크래시트랄, Mistral Crash Dynamics

## 핵심 정보

- **개발사:** 미스트랄 AI [2]
- **모델군:** 미스트랄 포지드 모델(Forged models) [2]
- **발표일:** 2026년 12월 3일(얼리 프리뷰) [2]
- **연구 논문:** arXiv:2612.04257v1(2026년 12월 2일) [5]
- **아키텍처:** 아르마딜로(Armadillo) 멀티스케일 트랜스포머 [5]
- **가중치 공개 예정:** 2027년 1월(허깅페이스) [2]

## 기본 정보

- **분류:** 물리 파운데이션 모델 [2]
- **보고된 규모:** 15억(1.5B) 파라미터(프리뷰 목록 기준) [3]
- **주요 과제:** 차량 전체 전면 충돌 변형 궤적 예측 [2]
- **학습 기반:** 유한요소해석(FEA) 충돌 시뮬레이션 [5]
- **신차 적응 효율:** 미세조정 시 시뮬레이션 6.8배~27배 절감 [5]
- **인증 상태:** 공학·연구 프리뷰(공식 안전 인증 아님) [6]

## 개요 및 포지드 모델군 배경

미스트랄 크래시 다이내믹스(Crashtral)는 미스트랄 AI가 2026년 12월 3일 공개한 첫 물리 파운데이션 모델로, 타임스트랄(Timestral)·클립스트랄(Clipstral)과 함께 산업 특화 '포지드 모델(Forged models)' 계열에 속한다.[1][2] 미스트랄 AI는 자동차·항공우주·제조 기업들이 지식재산(IP)을 보호하면서 제품 물리를 이해하는 소버린 AI를 구축하려는 수요를 겨냥했다고 설명했다.[2]

얼리 프리뷰 단계로 발표된 이 모델(모델 추적 카탈로그 기준 1.5B 파라미터)은 전면 충돌 시나리오에서 차량 전체 구조가 시간에 따라 어떻게 변형되는지 수 초 만에 예측하고, 서로 다른 차량 간 충돌 물리 법칙을 일반화한다.[2][3][4] 오픈 가중치는 2027년 1월 허깅페이스에 공개될 예정이다.[2]

## 아르마딜로 아키텍처와 FEA 일반화 성능

2026년 12월 2일 아카이브(arXiv)에 게시된 논문 'Crashtral: A Foundation Model for Full-Vehicle Crash Simulation'(2612.04257v1)은 차량 메시(mesh) 요소, 부품, 연결부에서 측지 패치(geodesic patches)를 토큰화하는 멀티스케일 트랜스포머 '아르마딜로(Armadillo)' 아키텍처를 소개한다.[5]

대규모 유한요소해석(Finite Element Analysis, FEA) 전면 충돌 시뮬레이션 데이터로 사전학습된 Crashtral은 차량 형상 전반에 걸쳐 스케일링 법칙(scaling laws)을 보였다.[2][5] 논문에 따르면 새로운 차량에 미세조정(fine-tuning)할 때 필요한 시뮬레이션 횟수를 6.8배에서 최대 27배까지 줄일 수 있으며, 충돌 펄스(crash pulse)와 실내 침입량(cabin intrusion) 같은 충돌 안전성 지표 분석을 지원한다.[5]

## 실물 충돌 시험과의 관계 및 미공개 사항

Crashtral은 설계 초기 단계의 물리 시뮬레이션 가속을 목표로 하며, 실제 차량 안전 등급과 규제 인증은 여전히 미국 고속도로안전보험협회(IIHS)의 전면 중첩 충돌 시험 같은 표준화된 실물 충돌 시험을 따른다.[6][7] IIHS 시험 자료는 전면 충돌 평가의 배경 참고 정보일 뿐 Crashtral의 공식 검증이나 안전 인증을 뜻하지 않는다.[6][7]

2026년 12월 4일 기준으로 Crashtral의 오픈 가중치, 최종 라이선스 및 상업적 이용 조건, 외부 완성차·공학 기관의 독립 검증 결과는 아직 공개되지 않았다.[2][3]

## 산업계 도입 맥락과 2027년 1월 오픈 가중치 계획

미스트랄 AI는 Crashtral을 기업 맞춤형 플랫폼 미스트랄 포지(Mistral Forge) 전략과 연결해 소개했다.[1][2] 회사는 2026년 한 해 동안 유럽 10대 산업 기업 중 5곳을 포함해 자동차·항공우주·반도체·제조 분야 선도 기업 10곳이 엔지니어링용 소버린 AI 파트너로 미스트랄을 선택했다고 밝혔다.[2]

2027년 1월 허깅페이스 오픈 가중치 공개를 통해 완성차 및 공학 팀이 내부 CAD·FEA 데이터를 외부 클라우드에 노출하지 않고 자체 차량 형상에 맞춰 모델을 미세조정·검증할 수 있도록 한다는 계획이다.[2]

## 자주 묻는 질문

### 미스트랄 크래시 다이내믹스(Crashtral)는 어떤 모델인가요?

유한요소해석(FEA) 충돌 시뮬레이션 데이터로 학습해 전면 충돌 시 차량 전체의 구조 변형 궤적을 수 초 만에 예측하는 미스트랄 AI의 물리 파운데이션 모델입니다. [2][5]

### Crashtral의 모델 가중치는 언제 공개되나요?

2026년 12월 3일 현재는 얼리 프리뷰 단계이며, 미스트랄 AI는 2027년 1월 허깅페이스(Hugging Face)를 통해 오픈 가중치를 공개할 예정이라고 밝혔습니다. [2]

### Crashtral이 IIHS 같은 실제 충돌 안전 시험을 대체할 수 있나요?

아닙니다. Crashtral은 차량 설계·시뮬레이션 효율을 높이기 위한 공학용 모델 프리뷰이며, 실제 차량 안전 등급과 법규 인증은 표준화된 실물 충돌 시험을 통해 이뤄집니다. [6][7]

### Crashtral은 어떤 신경망 아키텍처를 사용하나요?

기술 논문(arXiv:2612.04257v1)에 따르면 차량 메시 요소와 부품·연결부에서 측지 패치를 토큰화하는 멀티스케일 트랜스포머 아르마딜로(Armadillo) 아키텍처를 사용합니다. [5]

## 인용 문장

- 미스트랄 AI는 2026년 12월 3일 포지드 모델군의 첫 물리 파운데이션 모델로 Crashtral을 얼리 프리뷰 발표했으며, 2027년 1월 허깅페이스에 오픈 가중치를 공개할 예정이다. [1][2][4]
- Crashtral은 측지 패치 기반 아르마딜로(Armadillo) 멀티스케일 트랜스포머를 사용하며, 신차 미세조정 시 필요한 FEA 시뮬레이션을 6.8배~27배 절감한다. [5]
- 2026년 12월 4일 기준 Crashtral은 가중치와 라이선스가 미공개인 프리뷰 단계이며, IIHS 전면 충돌 시험 같은 실물 안전 인증을 대체하지 않는다. [2][3][6][7]
- 미스트랄 AI는 2026년 유럽 10대 산업 기업 중 5곳을 포함해 자동차·항공우주·반도체·제조 기업 10곳이 엔지니어링용 소버린 AI 파트너로 미스트랄을 선택했다고 밝혔다. [2]

## 연표

- 2026-12-02: 미스트랄 연구진이 아카이브(arXiv:2612.04257v1)에 Crashtral 기술 논문을 공개했다. [5]
- 2026-12-03: 미스트랄 AI가 포지드 모델군의 첫 물리 파운데이션 모델로 Crashtral 얼리 프리뷰를 발표했다. [1][2]
- 2027-01: 허깅페이스에 Crashtral 오픈 가중치가 공개될 예정이다. [2]

## 출처

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. 게시일 2026-12-03. https://mistral.ai/products/forge/ (확인일 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. 게시일 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (확인일 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. 게시일 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (확인일 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). 게시일 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (확인일 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. 게시일 2026-12-02. https://arxiv.org/html/2612.04257v1 (확인일 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). 게시일 2026-01-01. https://www.iihs.org/ratings/about-our-tests (확인일 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). 게시일 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (확인일 2026-12-04; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "미스트랄 크래시 다이내믹스(Crashtral)." 버전 70a7151e, 2026-12-04. https://mimirwiki.com/ko/wiki/mistral-crashtral

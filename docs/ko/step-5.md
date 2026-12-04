---
title: "스텝 5"
subtitle: "100만 토큰 문맥과 멀티모달 입력을 지원하는 중국 StepFun의 에이전트·범용 추론 모델"
canonical_url: https://mimirwiki.com/ko/wiki/step-5
language: ko
page_class: entity
revision_sha256: 8074c8063f399cfbe82c3c633d7aec585a85b579c1f499801b18cf2df302f853
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/step-5.md
  txt: https://mimirwiki.com/ko/wiki/step-5.txt
  json: https://mimirwiki.com/ko/wiki/step-5.json
  jsonld: https://mimirwiki.com/ko/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# 스텝 5

> 스텝 5(Step 5)는 StepFun이 코딩·에이전트 작업·장문 멀티모달 분석용으로 개발한 주력 추론 모델이다. API 모델 ID `step-5`로 1M 토큰 문맥, 최대 64K 출력, 텍스트·이미지·영상 입력을 지원하며 100만 토큰당 입력 $1.00(캐시 적중 $0.10)·출력 $2.70에 과금된다. Artificial Analysis 기준 정식판은 지능 지수 40, 초당 112토큰으로 프리뷰(29점, 초당 78토큰) 대비 향상되었다.

스텝 5(Step 5)는 중국 인공지능 기업 StepFun이 소프트웨어 공학, 지식 업무, 웹 디자인, 과학 추론 및 도구 기반 에이전트(agentic) 작업용으로 개발한 주력 멀티모달 추론 언어 모델이다. StepFun API에서 모델 ID `step-5`로 제공되며 100만(1M) 토큰 문맥 길이, 최대 64K 출력 토큰, 텍스트·이미지·영상 입력을 지원하고, 공식 API 요금은 100만 토큰당 입력 $1.00(캐시 적중 $0.10), 출력 $2.70이다. 2026년 9월 공개된 프리뷰(Step 5 Preview)에 이어 정식판 스텝 5는 2026년 12월 3일 기준 독립 평가 플랫폼 Artificial Analysis에서 향상된 지능 점수와 응답 속도를 기록했다.

**다른 이름:** Step 5, step-5, StepFun Step 5

## 핵심 정보

- **개발사:** StepFun [2]
- **문맥 및 출력 길이:** 입력 1M 토큰 / 출력 최대 64K (기준 2026-12-03) [2]
- **공식 API 요금 (1M당):** 입력 $1.00(캐시 $0.10) / 출력 $2.70 (기준 2026-12-03) [3]
- **Artificial Analysis:** 지능 지수 40 (프리뷰 29 대비 상승) (기준 2026-12-03) [5]

## 기본 정보

- **개발사:** StepFun [2]
- **API 모델 ID:** step-5 [2]
- **입력 모달리티:** 텍스트, 이미지, 영상 [2]
- **출력 모달리티:** 텍스트 [2]
- **문맥 길이:** 1M 토큰 (기준 2026-12-03) [2]
- **최대 출력 토큰:** 64K 토큰 (기준 2026-12-03) [2]
- **API 입력 / 출력 요금:** $1.00 / $2.70 (100만 토큰당) (기준 2026-12-03) [3]
- **프리뷰 아키텍처:** 92블록, Gated SWA + Sparse GQA [7]

## 스텝 5의 기술 사양과 멀티모달 입력 지원

스텝 5(`step-5`)는 소프트웨어 공학, 웹 디자인, 3D 장면, 대화형 프로토타입, 과학 추론, 사이버보안 및 AI 연구 등 복합 에이전트 작업을 겨냥한 StepFun의 주력 모델이다.[1][2] StepFun 개발자 문서에 따르면 스텝 5는 100만(1M) 토큰 문맥 길이와 최대 64K 출력 토큰을 제공하며 텍스트·이미지·영상 입력을 받아 텍스트를 출력한다.[2]

이미지는 요청당 최대 60장까지 URL 또는 Base64 형식으로 JPG/JPEG, PNG, WebP, 정적 GIF를 입력할 수 있으며 `low`·`high` 해상도 옵션을 지원한다.[2] 영상은 URL, Base64 또는 Files API의 `stepfile://` 참조로 MP4, QuickTime, Matroska 형식을 지원하며 URL 입력은 128MB 이하 MP4 파일 1개(5분 이내 권장)로 제한된다.[2] StepFun은 플랫폼 쿡북을 통해 스텝 5 추론 활용 지침도 함께 제공한다.[4]

## 스텝 5 프리뷰 기술 문서에 공개된 아키텍처 배경

StepFun 연구팀은 스텝 5 프리뷰(Step 5 Preview) 기술 블로그에서 도구 호출이 빈번한 장문 에이전트 작업에 맞춘 설계 방식을 공개했다.[7] 스텝 5 프리뷰는 92개 트랜스포머 블록으로 구성된 좁고 깊은(narrow-but-deep) 구조를 채택해 게이티드 슬라이딩 윈도 어텐션(Gated Sliding Window Attention)과 희소 그룹 쿼리 어텐션(Sparse GQA) 기반의 희소 전체 어텐션 계층을 교차 배치했다.[7]

학습 측면에서는 전문가 원칙과 품질 관리 아래 에이전트가 데이터 합성에 참여하는 에이전트 네이티브 데이터 구축 체계와, 긴 롤아웃에서 발생하는 학습-추론 불일치·문맥 관리·신용 할당 문제를 겨냥한 강화학습 기법을 적용했다.[7]

## 공식 API 요금과 프롬프트 캐싱 과금 방식

2026년 12월 3일 기준 StepFun 공식 요금표에 따르면 `step-5`와 `step-5-preview` 모두 100만 토큰당 캐시 미적중(cache miss) 입력 $1.00, 캐시 적중(cache hit) 입력 $0.10(90% 캐시 할인), 출력 $2.70으로 책정되어 있다.[3][5]

StepFun은 두 모델의 캐시 미적중 입력 단가에 신규 캐시 기록 비용이 포함되며, 출력 토큰에는 모델의 추론 과정과 최종 답변이 모두 합산 과금된다고 안내한다.[3] 이미지 입력도 텍스트와 동일하게 토큰으로 환산 과금되며 기본 이미지당 169토큰(세부 옵션 활성화 시 이미지 크기 비례 산정)이 적용된다.[3]

## Artificial Analysis 정식판·프리뷰 비교 및 미확인 사항

독립 벤치마크 플랫폼 Artificial Analysis는 정식판 스텝 5와 2026년 9월 공개 후 지원 종료(deprecated) 표시된 스텝 5 프리뷰를 별도 페이지로 평가한다.[5][6] 2026년 12월 3일 기준 스텝 5 정식판은 Artificial Analysis 지능 지수(Intelligence Index) 40점(프리뷰 29점), 출력 속도 초당 112토큰(프리뷰 78토큰), 첫 답변 토큰 지연 27.67초(프리뷰 51.31초), 과제당 평균 소요 시간 7.9분(프리뷰 24.1분), 과제당 평균 평가 비용 $1.48(프리뷰 $3.94), 전체 출력 토큰 7,980만 개(프리뷰 1억 2,900만 개)를 기록했다.[5][6]

API 서비스 제공과 다운로드 가능한 모델 가중치 파일 공개는 구분되는 단계이다. Artificial Analysis는 2026년 9월 스텝 5 프리뷰를 오픈웨이트 모델로 분류했으나, 2026년 12월 3일 기준 확인된 공식 문서에서는 정식판 스텝 5 가중치 파일의 공개 완료 시점과 배포 조건, 장기 외부 평가 결과가 확인되지 않았다.[2][5][6]

## 자주 묻는 질문

### 스텝 5의 문맥 길이, 출력 상한 및 지원 모달리티는 무엇인가요?

스텝 5(`step-5`)는 100만(1M) 토큰 문맥 길이와 최대 64K 출력 토큰을 지원하며 텍스트, 이미지(요청당 최대 60장), 영상 입력을 받아 텍스트를 출력합니다. [2]

### 스텝 5의 공식 API 이용 요금은 얼마인가요?

2026년 12월 3일 기준 100만 토큰당 캐시 미적중 입력 $1.00, 캐시 적중 입력 $0.10, 출력 $2.70이며 출력 토큰에는 추론 과정과 최종 답변이 함께 포함됩니다. [3]

### 정식판 스텝 5와 스텝 5 프리뷰는 외부 평가에서 어떤 차이가 있나요?

2026년 12월 3일 Artificial Analysis 기준 정식판은 지능 지수 40점, 초당 112토큰, 과제당 $1.48·7.9분을 기록해 프리뷰(29점, 초당 78토큰, 과제당 $3.94·24.1분) 대비 점수와 속도가 개선되었습니다. [5][6]

### API 공개와 별도로 정식판 모델 가중치 파일도 공개되었나요?

서비스 API 제공과 가중치 파일 배포는 별개입니다. 2026년 12월 3일 기준 정식판 API는 운영 중이나 확인된 공식 문서에는 정식판 가중치 공개 완료 시점과 라이선스 조건이 명시되지 않았습니다. [2][6]

## 인용 문장

- 스텝 5(`step-5`)는 1M 토큰 문맥 길이, 최대 64K 출력 토큰 및 텍스트·이미지·영상 입력을 지원하는 StepFun의 주력 멀티모달 추론 모델이다. [2]
- 스텝 5 API는 요청당 최대 60장의 이미지와 URL·Base64·Files API 기반 MP4·QuickTime·Matroska 영상 입력을 지원한다. [2]
- 2026년 12월 3일 기준 StepFun 공식 요금표는 `step-5`에 100만 토큰당 캐시 미적중 입력 $1.00, 캐시 적중 입력 $0.10, 출력 $2.70을 적용한다. [3]
- StepFun의 스텝 5 프리뷰 기술 문서는 Gated Sliding Window Attention과 Sparse GQA 기반 희소 전체 어텐션을 교차 배치한 92블록 구조를 설명했다. [7]
- 2026년 12월 3일 Artificial Analysis 기준 스텝 5 정식판은 지능 지수 40점, 출력 속도 초당 112토큰, 과제당 평균 평가 비용 $1.48을 기록했다. [5]
- 스텝 5 정식판은 프리뷰(지능 지수 29점, 초당 78토큰, 과제당 24.1분) 대비 과제당 평균 시간을 7.9분으로 단축하고 평가 출력 토큰을 1억 2,900만 개에서 7,980만 개로 줄였다. [5][6]

## 연표

- 2026-09: StepFun이 92블록 Gated Sliding Window Attention·Sparse GQA 구조의 스텝 5 프리뷰를 공개함. [6][7]
- 2026-12: StepFun이 1M 토큰 멀티모달 문맥을 지원하는 스텝 5(`step-5`) 정식판을 공개하고 Artificial Analysis 평가가 갱신됨. [1][2][5]

## 출처

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (확인일 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (확인일 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (확인일 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (확인일 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (확인일 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (확인일 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (확인일 2026-12-03; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "스텝 5." 버전 8074c806, 2026-12-03. https://mimirwiki.com/ko/wiki/step-5

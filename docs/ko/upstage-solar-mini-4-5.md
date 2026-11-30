---
title: "업스테이지 솔라 미니 4.5 (Upstage Solar Mini 4.5)"
subtitle: "업스테이지가 2026년 12월 3일 정식 출시를 앞두고 API 프리뷰로 공개한 총 35B·활성 3B 경량 언어 모델"
canonical_url: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
language: ko
page_class: entity
revision_sha256: 2b21f23496dece2cee05edaff41ebf70f4aede0e02595002b8c122b6ca8b8d48
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

# 업스테이지 솔라 미니 4.5 (Upstage Solar Mini 4.5)

> 2026년 12월 3일 정식 출시를 앞두고 11월 23일 프리뷰로 공개된 솔라 미니 4.5는 512K 컨텍스트 길이와 최대 128K 출력 토큰으로 영어·한국어·일본어를 지원한다. 채팅, 단계별 추론(`reasoning_effort`), JSON 스키마 기반 구조화 출력, 도구 호출 및 Responses API를 지원하며 프리뷰 기간 정가 대비 90% 할인(100만 토큰당 입력 $0.01·출력 $0.04)이 적용된다.

업스테이지 솔라 미니 4.5(Upstage Solar Mini 4.5)는 한국 AI 기업 업스테이지(Upstage)가 2026년 11월 23일 API 프리뷰(`solar-mini-4-5-preview`)로 공개한 총 350억(35B)·활성 30억(3B) 파라미터 규모의 경량 거대언어모델(LLM)이다.

**다른 이름:** Upstage Solar Mini 4.5, Solar Mini 4.5, solar-mini-4-5-preview

## 핵심 정보

- **파라미터 및 컨텍스트:** 총 35B / 활성 3B 파라미터, 512K 컨텍스트, 최대 128K 출력 토큰 (기준 2026-11-30) [1]
- **프리뷰·정식 출시 일정:** 2026년 11월 23일 프리뷰 공개, 12월 3일 정식 출시 및 `solar-mini-4-5` 자동 라우팅 예정 (기준 2026-11-30) [1]
- **API 요금 (프리뷰 / 정가):** 프리뷰(90% 할인): 입력 $0.01 / 출력 $0.04 / 캐시 $0.001 (정가 $0.10 / $0.40 / $0.01, 100만 토큰당) (기준 2026-11-30) [1]
- **지원 언어 및 학습 기준:** 영어·한국어·일본어 입출력 지원 (학습 데이터 기준 2026년 8월) (기준 2026-11-30) [1]

## 기본 정보

- **개발사:** 업스테이지 (Upstage) [1]
- **모델 식별자:** `solar-mini-4-5-preview` (12월 3일부터 `solar-mini-4-5`로 자동 라우팅) [1]
- **파라미터 규모:** 총 35B / 활성 3B [1]
- **컨텍스트·출력 한도:** 컨텍스트 512K / 최대 출력 128K 토큰 [1]
- **학습 데이터 기준일:** 2026년 8월 [1]
- **제공 플랫폼:** Upstage Console, Playground, OpenRouter, On-premises [1]

## 업스테이지 솔라 미니 4.5 모델 사양과 정식 전환 일정

**업스테이지 솔라 미니 4.5(Upstage Solar Mini 4.5)**는 업스테이지의 비용 효율형 경량 모델 Solar Mini의 차기 버전으로, **2026년 11월 23일** `solar-mini-4-5-preview` 얼리 액세스 프리뷰로 공개됐다 [1][2]. 업스테이지 콘솔 모델 카드에 따르면 총 **350억(35B) 파라미터 중 30억(3B) 활성 파라미터** 구조를 갖추고 **512K 컨텍스트 길이**와 최대 **128K 출력 토큰**, **2026년 8월** 학습 데이터 컷오프를 지원하며 **영어·한국어·일본어** 입출력을 처리한다 [1].

업스테이지 공식 모델 문서와 변경 기록(Changelog)은 **2026년 12월 3일** 정식 출시(`solar-mini-4-5`)를 예고하고 있으며, 해당 일자부터 `solar-mini-4-5-preview`로 들어오는 모든 요청은 `solar-mini-4-5`로 자동 라우팅된다 [1][2]. 제공 경로는 **Upstage Console**, API 키 없이 무료 체험 가능한 **Playground**, **OpenRouter**, **온프레미스(On-premises)**다 [1].

## 솔라 미니 4.5의 추론, 구조화 출력, 도구 호출 및 Responses API 지원

업스테이지 개발자 문서는 `solar-mini-4-5-preview`에 대해 Chat Completions와 OpenAI 호환 무상태 **Responses API(`POST /v1/responses`)** 전반에서 다음 4가지 핵심 기능을 안내한다 [1][3][4][5][6]: - **추론 모드 제어 (`reasoning_effort`)**: 매개변수를 생략하거나 `none`으로 지정하면 추론이 **꺼진 상태**로 동작하며, `low`, `medium`, `high`, `xhigh`, `max`를 지정하면 추론이 켜지고 사고 과정이 `message.reasoning` 필드로 반환된다 [3]. - **구조화 출력 (Structured Outputs)**: 개발자가 지정한 **JSON 스키마(JSON Schema)**에 맞춰 응답 형식을 강제할 수 있다 [1][4]. - **도구 호출 (Tool Calling)**: 외부 API·데이터베이스·사용자 정의 함수를 스키마로 선언해 에이전트 워크플로에 연동한다 [1][5]. - **무상태 Responses API**: `/v1/responses` 엔드포인트의 지원 모델 목록에 `solar-mini-4-5-preview`가 포함되어 단일 문자열 또는 이전 출력 항목 배열을 전달해 대화 상태를 유지할 수 있다 [6].

## 솔라 미니 4.5 프리뷰 요금과 API 데이터 개인정보 정책

프리뷰 기간 동안 `solar-mini-4-5-preview`에는 정가(100만 토큰당 입력 **$0.10**, 출력 **$0.40**, 캐시 **$0.01**) 대비 **90% 할인**이 적용되어 입력 **$0.01**, 출력 **$0.04**, 캐시 **$0.001**로 과금된다 [1][2].

API 개인정보 정책 측면에서 업스테이지는 해당 API에서 데이터를 수집하지 않으며, 입력 데이터를 모델 학습에 사용하지 않고 서비스 제공을 위해 명시된 경우를 제외하면 저장하지 않는다고 문서에 명시하고 있다 [1].

## 솔라 미니 4.5 문서 범위와 미확인 사항

이 문서의 모델 사양, 기능별 조건, 요금 및 출시 일정은 **2026년 11월 30일** 기준 업스테이지 콘솔 공식 문서와 변경 기록에 근거한다 [1][2][3][4][5][6]. 12월 3일 실제 정식 전환 완료 여부, 정식 전환 이후 최종 가격 변동 여부 및 독립 제3자 기관의 정확도·응답 지연 실측치는 아직 확인되지 않았다 [1][2].

## 자주 묻는 질문

### 업스테이지 솔라 미니 4.5의 파라미터 규모와 컨텍스트 길이는 얼마인가요?

업스테이지 콘솔 문서 기준 총 35B 파라미터(활성 3B), 512K 컨텍스트 길이 및 최대 128K 출력 토큰을 지원합니다. [1]

### 프리뷰 모델(`solar-mini-4-5-preview`)은 언제 정식 모델로 전환되나요?

업스테이지 변경 기록과 모델 카드에 따르면 2026년 12월 3일 정식 출시 예정이며, 그날부터 프리뷰 식별자로 들어오는 요청은 자동으로 `solar-mini-4-5`로 라우팅됩니다. [1][2]

### `solar-mini-4-5-preview`에서 추론 모드는 어떻게 켜고 끄나요?

`reasoning_effort`를 생략하거나 `none`으로 두면 추론이 꺼지고, `low`, `medium`, `high`, `xhigh`, `max` 중 하나를 지정하면 추론이 활성화되어 `message.reasoning`에 사고 과정이 표시됩니다. [3]

### 솔라 미니 4.5 프리뷰의 API 요금은 얼마인가요?

프리뷰 기간에는 정가($0.10 / $0.40 / $0.01)에서 90% 할인된 100만 토큰당 입력 $0.01, 출력 $0.04, 캐시 $0.001이 적용됩니다. [1]

## 인용 문장

- 업스테이지는 2026년 11월 23일 총 35B·활성 3B 파라미터, 512K 컨텍스트, 128K 최대 출력 토큰 사양의 `solar-mini-4-5-preview`를 공개했다. [1][2]
- 솔라 미니 4.5는 2026년 12월 3일 정식 출시 예정이며, 이후 `solar-mini-4-5-preview` 요청은 `solar-mini-4-5`로 자동 라우팅된다. [1][2]
- `solar-mini-4-5-preview`는 기본 추론 비활성(`none`·생략) 및 `low`~`max` 추론 제어, JSON 스키마 구조화 출력, 도구 호출 및 `/v1/responses` API를 지원한다. [1][3][4][5][6]
- 프리뷰 API 요금은 정가 대비 90% 할인된 100만 토큰당 입력 $0.01·출력 $0.04·캐시 $0.001이며, 업스테이지는 입력 데이터를 학습에 사용하지 않는다고 명시한다. [1]

## 연표

- 2026-11-23: 업스테이지, 정가 90% 할인 프리뷰 모델 `solar-mini-4-5-preview`(35B/3B 활성, 512K 컨텍스트) 공개. [1][2]
- 2026-12-03: `solar-mini-4-5` 정식 출시 및 `solar-mini-4-5-preview` 자동 라우팅 전환 예정일. [1][2]

## 출처

1. Solar Mini 4.5 Preview | Upstage Console. Upstage. 게시일 2026-11-23. https://console.upstage.ai/docs/models/solar-mini-4-5-preview (확인일 2026-11-30; tier 3: official site)
2. Changelog | Upstage Console Updates and New Features. Upstage. 게시일 2026-11-23. https://console.upstage.ai/docs/resources/changelog (확인일 2026-11-30; tier 3: official site)
3. Reasoning with Solar | Upstage reasoning_effort Guide. Upstage. https://console.upstage.ai/docs/capabilities/generate/reasoning (확인일 2026-11-30; tier 3: official site)
4. Get Structured JSON from LLMs | Upstage Output Control. Upstage. https://console.upstage.ai/docs/capabilities/generate/structured-outputs (확인일 2026-11-30; tier 3: official site)
5. Enable Tool Calling with LLMs | Upstage AI Agents. Upstage. https://console.upstage.ai/docs/capabilities/generate/tool-calling (확인일 2026-11-30; tier 3: official site)
6. Responses API for Developers | Upstage OpenAI-Compatible Responses. Upstage. https://console.upstage.ai/api/responses (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "업스테이지 솔라 미니 4.5 (Upstage Solar Mini 4.5)." 버전 2b21f234, 2026-11-30. https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5

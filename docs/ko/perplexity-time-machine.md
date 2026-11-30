---
title: "퍼플렉시티 타임머신 (Perplexity Time Machine)"
subtitle: "지정 과거 시점 이전에 저장된 웹페이지 사본만 검색·조회하는 Perplexity Search API·Context API 기능"
canonical_url: https://mimirwiki.com/ko/wiki/perplexity-time-machine
language: ko
page_class: concept
revision_sha256: d2628328bf2ebdd19fa27a833c85c16c66bfe598b6fda5296ea5f92c1c53cc9d
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/ko/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/ko/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/ko/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# 퍼플렉시티 타임머신 (Perplexity Time Machine)

> `POST /search`와 `POST /v1/context` 요청에 시간대가 포함된 RFC 3339 형식의 `snapshot_as_of`(미래 불가, 요청일 기준 최대 365일 과거)를 전달하면 에이전트 평가나 예측 백테스팅 시 미래 정보 유출 없이 과거 시점의 검색 결과와 저장 본문을 얻을 수 있다. 사용량 등급 Tier 1~5에서는 API별로 총 50회 별도 한도가 적용된다.

퍼플렉시티 타임머신(Perplexity Time Machine)은 Perplexity의 Search API와 Context API에 `snapshot_as_of` 기준 시각을 지정해 해당 시점 이전에 저장된 웹페이지 사본만을 검색하고 본문을 읽도록 제한하는 시점 기준 조회 기능이다.

**다른 이름:** Perplexity Time Machine, 퍼플렉시티 타임머신, snapshot_as_of

## 핵심 정보

- **핵심 매개변수:** `snapshot_as_of` (시간대 포함 RFC 3339 시각) (기준 2026-11-30) [1]
- **지원 시간 범위:** 요청일 기준 최대 365일 이전 과거 시각 (미래 시각은 HTTP 400 거부) (기준 2026-11-30) [1]
- **적용 엔드포인트:** Search API(`POST /search`), Context API(`POST /v1/context`), Agent API `web_search`·`fetch_url` 필터 (기준 2026-11-30) [1]
- **사용량 한도 (Tier 1~5):** Search API·Context API 각각 총 50회 (초과 시 HTTP 429) (기준 2026-11-30) [1]

## 기본 정보

- **제공사:** Perplexity AI [1]
- **매개변수명:** `snapshot_as_of` [1]
- **시각 형식:** 시간대 포함 RFC 3339 (Python `datetime`, TypeScript `Date`) [1]
- **최소 SDK 버전:** Python `perplexityai` 0.50.0 이상, TypeScript `@perplexity-ai/perplexity_ai` 0.45.0 이상 [1]
- **최대 소급 기간:** 요청 시점 기준 365일 [1]
- **기본 API 요금:** Search API 1,000건당 $5.00(Fast Search $1.00), Context API `ok`·`not_modified` URL당 과금 [3]

## 퍼플렉시티 타임머신 `snapshot_as_of` 작동 원리

**퍼플렉시티 타임머신(Perplexity Time Machine)**은 `POST /search`와 `POST /v1/context` 요청에 기준 시각 매개변수 `snapshot_as_of`를 추가해, 에이전트 평가나 예측 백테스팅처럼 특정 과거 시점에 알 수 있었던 정보만 다뤄야 하는 작업에서 미래 정보 혼입을 막는 기능이다 [1][6][7]. Perplexity는 웹 색인을 위해 페이지를 읽을 때마다 저장 시각과 함께 사본을 보관하며, `snapshot_as_of`가 주어지면 페이지 본문에 적힌 날짜가 아니라 **사본 저장 시각**을 기준으로 해당 시점 이전의 가장 최신 사본만 사용한다 [1].

`snapshot_as_of`는 `2026-11-01T00:00:00Z`처럼 시간대가 포함된 **RFC 3339** 값을 받으며, 미래 시각이나 요청일 기준 **365일**을 넘는 과거 시각은 HTTP 400(`invalid_request`) 오류로 거부되고 검색 응답에서 `last_updated` 필드가 생략된다 [1]. 공식 SDK에서는 Python `perplexityai` **0.50.0 이상**과 TypeScript `@perplexity-ai/perplexity_ai` **0.45.0 이상**이 필요하며, Agent API의 `web_search` 및 `fetch_url` 도구 필터에서도 동일한 매개변수를 설정할 수 있다 [1].

## Search API 과거 검색과 Context API 과거 사본 본문 조회

퍼플렉시티 타임머신은 과거 시점 검색과 전체 본문 조회를 두 API로 나누어 수행한다 [1][4][5]: - **Search API (`POST /search`)**: `snapshot_as_of` 이전 사본에서 추출한 `title`, `snippet`, `date`를 포함한 검색 결과 목록을 반환한다 [1][6]. `search_domain_filter` 및 `search_language_filter`와는 함께 쓸 수 있으나 `search_recency_filter`, 일반 날짜 필터, People Search(`search_type: "people"`)와는 병행할 수 없다 [1]. 기준 시점에 표시할 사본이 없는 페이지는 제외되므로 `max_results`보다 적은 결과나 0건이 반환될 수 있다 [1]. - **Context API (`POST /v1/context`)**: 1~50개 URL과 동일한 `snapshot_as_of`를 전달해 해당 시점 사본의 전체 본문을 `markdown`(기본값), `html`, `links`, 질의 기반 `highlights` 형식으로 가져온다 [1][2][7]. 검색으로 찾은 URL이라도 기준 시점 본문 사본이 없으면 전체 요청이 실패하는 대신 해당 항목에 `status.type: "no_content"`가 반환되므로 호출 측에서 `status.type === "ok"` 결과만 선별해 사용한다 [1][7].

## 퍼플렉시티 타임머신 요청 한도와 과금 기준

`snapshot_as_of`가 포함된 요청에는 일반 API 속도 제한과 별도의 전용 한도가 적용된다 [1]. 사용량 등급 **Tier 1~5**에서는 Search API와 Context API 각각 **총 50회**의 타임머신 요청이 허용되며, 한 요청에 여러 질의나 여러 URL이 들어 있어도 1단위로 계산되고 한도를 초과하면 HTTP `429` 오류가 반환된다(추가 한도는 영업팀 협의 필요) [1].

기본 과금은 Perplexity API 요금표를 따라 **Search API**는 성공 요청 1,000건당 **$5.00**(건당 $0.005, 최대 5개 질의 배열 포함 1건 과금; Fast Search는 1,000건당 $1.00), **Context API**는 `ok` 또는 `not_modified` 상태로 반환된 URL당 과금된다(선택적 `criteria` 평가 토큰은 Decisions API 입력 토큰 요금 별도 적용) [3].

## 퍼플렉시티 타임머신 적용 범위와 미확인 사항

퍼플렉시티 타임머신은 Perplexity 웹 색인 수집 시 저장된 사본을 기반으로 하므로, 기준 시각 이전에 색인·저장되지 않은 URL은 검색에서 제외되거나 `no_content` 상태로 반환된다 [1]. **2026년 11월 30일** 기준, 개별 도메인별 과거 사본 보존 밀도나 시점 누수 차단에 대한 독립 제3자 재현 평가 결과는 공식 개발자 문서에서 확인되지 않았다 [1][2].

## 자주 묻는 질문

### 퍼플렉시티 타임머신은 최대 얼마나 과거 시점까지 조회할 수 있나요?

요청일 기준 최대 365일 이전의 과거 시각까지 RFC 3339 형식으로 지정할 수 있습니다. 미래 시각이나 365일을 초과한 과거 시각은 HTTP 400 오류로 거부됩니다. [1]

### Search API와 Context API에서 타임머신은 각각 어떤 역할을 하나요?

Search API(`POST /search`)는 지정 시점 기준의 순위별 검색 결과와 요약 스니펫을 찾아주고, Context API(`POST /v1/context`)는 그 URL들의 과거 저장 사본 전체 본문을 Markdown·HTML·링크·하이라이트 형식으로 반환합니다. [1][2][7]

### `snapshot_as_of`와 함께 사용할 수 없는 검색 필터는 무엇인가요?

`search_domain_filter`와 `search_language_filter`는 함께 쓸 수 있지만, `search_recency_filter`, 일반 날짜 필터 및 People Search(`search_type: "people"`)와는 조합할 수 없습니다. [1]

### 지정한 시점에 저장된 사본이 없는 웹페이지는 어떻게 처리되나요?

Search API에서는 해당 페이지가 결과에서 생략되어 `max_results`보다 적은 결과가 나올 수 있으며, Context API에서는 해당 URL 항목의 `status.type`이 `no_content`로 반환됩니다. [1][7]

## 인용 문장

- 퍼플렉시티 타임머신은 `POST /search`와 `POST /v1/context`에 RFC 3339 형식의 `snapshot_as_of`를 전달해 해당 시점 이전에 저장된 웹페이지 사본만 검색·조회한다. [1][6][7]
- `snapshot_as_of` 매개변수는 미래 시각을 허용하지 않으며 요청일 기준 최대 365일 이전까지만 지원한다. [1]
- 사용량 등급 Tier 1~5에서 타임머신 요청은 Search API와 Context API 각각 총 50회로 제한되며 초과 시 HTTP 429 오류가 반환된다. [1]
- 공식 SDK에서 `snapshot_as_of`를 사용하려면 Python `perplexityai` 0.50.0 이상 또는 TypeScript `@perplexity-ai/perplexity_ai` 0.45.0 이상이 필요하다. [1]

## 연표

- 2026-11: Perplexity, Search API·Context API·Agent API 도구용 `snapshot_as_of` 타임머신 공식 문서 공개. [1]

## 출처

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (확인일 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (확인일 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (확인일 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (확인일 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (확인일 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (확인일 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "퍼플렉시티 타임머신 (Perplexity Time Machine)." 버전 d2628328, 2026-11-30. https://mimirwiki.com/ko/wiki/perplexity-time-machine

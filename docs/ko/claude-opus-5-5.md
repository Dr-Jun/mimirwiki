---
title: "클로드 오퍼스 5.5 (Claude Opus 5.5)"
subtitle: "2026년 9월 22일 앤트로픽(Anthropic)이 공개한 100만 토큰 컨텍스트·최대 출력 12만 8,000토큰 사양의 Claude 5.5 계열 모델"
canonical_url: https://mimirwiki.com/ko/wiki/claude-opus-5-5
language: ko
page_class: entity
revision_sha256: a1fb9e0fa8a6968537bc6bd123175ed2ca2901d5652361faa3f649f00d459d4b
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/ko/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/ko/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/ko/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# 클로드 오퍼스 5.5 (Claude Opus 5.5)

> 클로드 오퍼스 5.5(API ID: claude-opus-5-5)는 2026년 9월 22일 앤트로픽이 공개한 모델로 텍스트·이미지 입력, 텍스트 출력, 100만 토큰 컨텍스트 창, 최대 12만 8,000토큰 출력을 지원한다. 2026년 11월 예비 코딩 실험에서 작업 설명 조건에 따라 모델 턴 수가 19% 증가한 결과가 보고되었으며, 이는 API 속도 제한이나 구독 한도와는 별개 지표다.

클로드 오퍼스 5.5(Claude Opus 5.5, API 모델 ID: claude-opus-5-5)는 앤트로픽(Anthropic)이 2026년 9월 22일 공개한 Claude 5.5 계열의 개별 언어 모델이다. 공식 모델 문서에 따르면 텍스트와 이미지 입력, 텍스트 출력을 지원하며 컨텍스트 창 100만 토큰, 최대 출력 12만 8,000토큰 사양을 제공한다. 2026년 11월 하순에는 연구자 신야 두(Xinya Du)의 nanoGPT 오류 수정 예비 실험(81회 모두 올바른 수정에 도달했으나 작업 설명 조건에 따라 모델 턴 수가 19% 증가)과 커뮤니티의 개인 구독 사용량 사례가 함께 논의되며 주목받았다.

**다른 이름:** Claude Opus 5.5, claude-opus-5-5, Anthropic Claude Opus 5.5

## 핵심 정보

- **출시일 및 API 모델 ID:** 2026년 9월 22일 공개 / API 모델 ID: claude-opus-5-5 (기준 2026-09-22) [1]
- **지원 입출력 형식:** 텍스트 및 이미지 입력 / 텍스트 출력 (기준 2026-11-29) [2]
- **컨텍스트 창 및 최대 출력:** 컨텍스트 창 100만 토큰 / 최대 출력 12만 8,000토큰 (기준 2026-11-29) [2]
- **2026년 11월 예비 코딩 실험:** nanoGPT 오류 수정 과제 81회 전원 정답 도달, 작업 설명 조건에 따라 모델 턴 수 19% 증가 (기준 2026-11-29) [6]

## 기본 정보

- **개발사:** 앤트로픽 (Anthropic) [1]
- **모델 계열:** Claude 5.5 [1]
- **공개일:** 2026년 9월 22일 [1]
- **Claude API 모델 ID:** claude-opus-5-5 [2]
- **입출력 지원:** 텍스트·이미지 입력 / 텍스트 출력 [2]
- **컨텍스트 / 최대 출력:** 100만 토큰 / 12만 8,000토큰 [2]

## 지원 입출력 형식과 공식 API 사양

2026년 9월 22일 앤트로픽이 공개한 클로드 오퍼스 5.5는 Claude 개발자 플랫폼에서 `claude-opus-5-5` 모델 ID로 제공된다.[1][2] 공식 모델 사양 문서는 텍스트 및 이미지 입력과 텍스트 출력을 지원하며, 컨텍스트 창 100만 토큰과 최대 출력 12만 8,000토큰을 명시하고 있다.[2][3] 앤트로픽 플랫폼 문서는 확장 추론(thinking) 조정과 비용 관리 지침, 그리고 분당 요청·토큰 기준의 API 사용량 제한 기준도 별도로 안내한다.[4][5]

## 코딩 실험의 모델 턴 수와 API·구독 사용량 지표의 구분

2026년 11월 개발자 커뮤니티에서는 연구자 신야 두(Xinya Du)가 공개한 예비 코딩 실험 결과와 개인 구독자의 사용량 체감 사례가 동시에 회자되었다.[5][6] 이 수치들을 오해 없이 읽으려면 세 가지 서로 다른 지표를 구분해야 한다.[4][5][6]

| 지표 구분 | 측정 대상 | 2026년 11월 기준 확인 범위 |
| --- | --- | --- |
| 코딩 실험의 모델 턴 수 | 특정 과제 완료까지 에이전트가 수행한 추론·도구 호출 단계 수 | 신야 두의 11월 예비 연구(nanoGPT 오류 수정)에서 81회 모두 올바른 수정에 도달했으나 작업 설명 조건에 따라 턴 수가 19% 증가[6] |
| API 속도 제한 및 토큰 비용 | Claude API의 분당 요청·토큰 한도 및 입력·출력·추론 토큰 과금 | 앤트로픽 공식 API 등급과 추론 조정 문서 기준 적용[4][5] |
| 개인 구독 사용량 사례 | 소비자 요금제 이용자가 커뮤니티에 공유한 개인 경험 | 개별 요금제·세션 조건에 따른 경험담으로, 통제 실험·API 지표와 직접 동일시 불가[5] |

## 2026년 11월 nanoGPT 작업 설명 예비 연구의 적용 범위

신야 두의 2026년 11월 예비 연구(*Does Task Framing Change How Claude Code Works?*)는 nanoGPT 기반 오류 수정 과제 81회에서 클로드 오퍼스 5.5의 동작을 관찰했다.[6] 81회 모두 올바른 오류 수정에 도달했지만, 작업 설명 문구(task framing) 조건을 달리했을 때 모델의 응답 단계(턴) 수가 19% 늘어난 것으로 집계되었다.[6] 이 수치는 해당 모델·과제(nanoGPT)·실험 조건에 한정된 예비 관찰 결과다.[6]

## 2026년 11월 기준 미확인 사항

2026년 11월 29일 기준 다른 모델이나 장기 복합 코딩 과제에서의 19% 턴 증가 독립 재현 여부, 실제 API 과금 차이, 그리고 커뮤니티 사용량 사례에 담긴 개별 요금제·세션 조건은 확인되지 않았다.[5][6]

## 자주 묻는 질문

### 클로드 오퍼스 5.5는 어떤 입출력과 토큰 한도를 지원하나요?

2026년 9월 22일 공개된 `claude-opus-5-5`는 텍스트와 이미지 입력, 텍스트 출력을 지원하며 컨텍스트 창 100만 토큰, 최대 출력 12만 8,000토큰 사양을 제공합니다. [1][2][3]

### 2026년 11월 코딩 실험에서 보고된 19% 수치는 무엇을 뜻하나요?

신야 두의 nanoGPT 오류 수정 예비 연구에서 81회 모두 정답에 도달했으나 작업 설명 문구 조건에 따라 모델 턴 수가 19% 증가한 결과를 뜻하며, 해당 모델과 실험 조건에 한정됩니다. [6]

### 실험의 모델 턴 수와 API 할당량·구독 한도는 같은 지표인가요?

아닙니다. 모델 턴 수는 실험 과제 내 응답 단계 수이고, API 할당량·속도 제한과 소비자 구독 한도는 별도의 과금·사용량 정책 지표입니다. [4][5][6]

### Claude API에서 추론 비용과 사용량 제한은 어디서 확인할 수 있나요?

앤트로픽 Claude 플랫폼 공식 문서의 추론 조정·비용 가이드와 API 속도 제한 문서에서 확인할 수 있습니다. [4][5]

## 인용 문장

- 앤트로픽은 2026년 9월 22일 Claude 5.5 계열 모델인 클로드 오퍼스 5.5(API ID: claude-opus-5-5)를 공개했다. [1][2]
- 공식 모델 사양 문서에 따르면 클로드 오퍼스 5.5는 텍스트·이미지 입력, 텍스트 출력, 컨텍스트 창 100만 토큰, 최대 출력 12만 8,000토큰을 지원한다. [2][3]
- 신야 두의 2026년 11월 예비 연구(nanoGPT 오류 수정 과제)에서 81회 모두 올바른 수정에 도달했으나 작업 설명 조건에 따라 모델 턴 수가 19% 증가했다. [6]
- 2026년 11월 29일 기준 타 모델·장기 과제에서의 독립 재현, 실제 요금 차이, 커뮤니티 개인 사용량 사례의 세부 요금제·세션 조건은 미확인이다. [5][6]

## 연표

- 2026-09-22: 앤트로픽, 100만 토큰 컨텍스트 창과 최대 출력 12만 8,000토큰을 지원하는 Claude Opus 5.5(claude-opus-5-5) 공개. [1][2]
- 2026-11: 신야 두, nanoGPT 오류 수정 과제에서 작업 설명 문구와 모델 턴 수 관계를 다룬 예비 연구 공개. [6]

## 출처

1. Introducing Claude Opus 5.5 (앤트로픽 공식 모델 발표). Anthropic. 게시일 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (확인일 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (확인일 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (확인일 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (확인일 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (확인일 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. 게시일 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (확인일 2026-11-29; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "클로드 오퍼스 5.5 (Claude Opus 5.5)." 버전 a1fb9e0f, 2026-11-29. https://mimirwiki.com/ko/wiki/claude-opus-5-5

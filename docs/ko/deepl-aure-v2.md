---
title: "딥엘 오러 v2 (DeepL Aure v2)"
subtitle: "한국어 포함 6개 언어를 지원하는 DeepL Voice용 종단간 실시간 음성 번역 모델"
canonical_url: https://mimirwiki.com/ko/wiki/deepl-aure-v2
language: ko
page_class: entity
revision_sha256: dab93ce4862364b128e1e3b473d4550e9182b82e9a1116a35c7e25934e106e43
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/ko/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/ko/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/ko/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# 딥엘 오러 v2 (DeepL Aure v2)

> 오러 v2는 음성 인식·텍스트 번역·음성 합성의 3단계 파이프라인을 단일 음성 대 음성 구조로 통합하고 강화학습으로 발화 시작 시점을 최적화해 이전 모델 대비 중앙 지연 시간을 절반으로 줄였다. 2026년 11월 26일 영어·독일어·프랑스어·스페인어·일본어·한국어 6개 언어로 출시되어 온라인 회의, 대면 대화 및 Voice API에 자동 적용된다.

딥엘 오러 v2(DeepL Aure v2)는 딥엘(DeepL)이 2026년 11월 26일 도쿄 언뮤트 서밋(Unmute Summit)에서 공개한 종단간(end-to-end) 실시간 음성 대 음성(speech-to-speech) 번역 모델로, DeepL Voice 제품군과 DeepL Voice API에 적용된다.

**다른 이름:** DeepL Aure v2, Aure v2, 딥엘 오러 v2

## 핵심 정보

- **출시일:** 2026년 11월 26일 (도쿄 Unmute Summit 발표) (기준 2026-11-30) [1]
- **출시 지원 언어 (Aure v2):** 6개 언어: 영어·독일어·프랑스어·스페인어·일본어·한국어 (입력·출력 공통) (기준 2026-11-30) [1]
- **모델 구조:** 강화학습 기반 단일 단계 종단간 음성 대 음성(speech-to-speech) 아키텍처 (기준 2026-11-30) [1]
- **자체 평가 지연 시간:** Aure 대비 중앙 지연 50% 단축 (DeepL 2026년 11월 시험 기준 중앙 3.3초) (기준 2026-11-30) [3]

## 기본 정보

- **개발사:** DeepL SE (2017년 설립, CEO 야렉 쿠틸로프스키, CTO 세바스티안 엔더라인) [1]
- **출시일:** 2026년 11월 26일 (Aure 1세대는 2026년 11월 11일 공개) [1]
- **모델 유형:** 실시간 종단간 음성 대 음성(speech-to-speech) AI 번역 모델 [1]
- **Aure v2 지원 언어:** 영어, 독일어, 프랑스어, 스페인어, 일본어, 한국어 (발화 언어 수동 선택 필수) [3]
- **적용 제품:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations, DeepL Voice API [1]
- **기업 보안·개인정보:** ISO 27001, SOC 2 Type II, GDPR; 세션 종료 시 메모리 삭제 및 학습 미사용 [1]

## 딥엘 오러 v2의 종단간 아키텍처와 발화 시점 최적화

**딥엘 오러 v2(DeepL Aure v2)**는 2026년 11월 11일 공개된 1세대 **오러(Aure)** 모델에 이어 **2026년 11월 26일** 일본 도쿄에서 열린 첫 언뮤트 서밋(Unmute Summit)에서 발표된 실시간 음성 번역 모델이다 [1][2]. 1세대 오러가 화자의 어조·감정·강세·속도 변화를 대화 내내 반영하는 표현력에 초점을 맞췄다면, 오러 v2는 기존 실시간 음성 번역의 3단계(음성 받아쓰기, 텍스트 번역, 음성 합성) 직렬 구조를 제거하고 음성에서 음성으로 직접 변환하는 단일 **종단간(end-to-end) 모델 아키텍처**를 도입했다 [1][2].

동시통역에서는 독일어나 일본어처럼 핵심 동사나 정보가 문장 끝에 오는 언어에서 충분한 문맥을 기다리면서도 지연을 줄이는 판단이 중요하다 [1]. 딥엘은 정확성과 빠른 발화 개시를 동시에 보상하는 **강화학습(reinforcement learning)**으로 오러 v2를 학습시켜, 화자의 음색과 억양을 유지하면서도 이전 세대 오러 대비 중앙 번역 지연 시간을 **50%** 단축했다고 밝혔다 [1][3].

## 딥엘 오러 v2 지원 언어와 DeepL Voice 전체 지원 범위의 구분

딥엘은 **오러 v2**, **오러(1세대)**, 그리고 **DeepL Voice 플랫폼 전체**의 언어 지원 범위를 구분해 안내한다 [3][4]: - **오러 v2 (출시 시점 6개 언어)**: **영어, 독일어, 프랑스어, 스페인어, 일본어, 한국어**를 지원한다 [1][3]. 오러 v2를 쓰려면 말하는 언어(입력)와 듣는 언어(출력) 모두 이 6개 언어 안에 포함되어야 하며, 언어 자동 감지는 아직 지원되지 않아 발화 언어를 명시적으로 선택해야 한다 [3]. - **오러 1세대 (8개 출력 언어)**: 영어·독일어·스페인어·프랑스어·이탈리아어·일본어·포르투갈어·한국어를 출력 언어로 지원하며, 입력은 DeepL Voice가 지원하는 모든 언어를 받을 수 있다 [2][3]. - **DeepL Voice 전체 플랫폼**: 온라인 회의(Microsoft Teams, Zoom, Google Meet)와 대면 대화(iOS·Android·웹), WebSocket 기반 **DeepL Voice API**(JSON·MessagePack 스트리밍, 발화 용어 및 실시간 용어집 지원) 전반에서 음성 대 음성 번역 30개 언어와 실시간 자막 40개 이상 언어를 제공하며, 오러 v2 미지원 언어쌍에는 기존 음성 모델이 자동 적용된다 [3][4][5][6].

지원 언어쌍에서는 별도 설정 없이 온라인 회의용·대면 대화용 DeepL Voice와 DeepL Voice API에 오러 v2가 자동 활성화된다 [1][3].

## 딥엘 오러 v2 자체 평가 조건, 보안 및 도입 현황

딥엘이 **2026년 11월** 인간 검증 전사본이 포함된 **10개 언어쌍의 1분 분량 실제 발화 녹음**을 대상으로 **앱 부하 없이 공개 API로 직접 측정**한 자체 평가에 따르면, 오러 v2는 오러 대비 중앙 번역 지연을 **50%** 줄였으며(번역 단어의 절반이 **3.3초** 내 출력, 1분 연속 발화 시 지연 증가폭 **0.1초**), 자체 평가 지표(TQE) 기준 비교 대상 6개 시스템보다 높은 번역 품질을 보였고 영-일 쌍에서 Google Gemini 3.5 Live Translate 대비 번역 오류를 **32%** 줄였다 [1][3]. 딥엘은 실제 대화 환경에서는 결과가 달라질 수 있다고 명시했다 [1][3].

딥엘은 2026년 3분기 DeepL Voice 전체 사용량이 전년 동기 대비 **8배 이상** 늘었고(회의 번역 분량은 약 7배, 일본 7배 이상·한국 5배 증가) 기업 고객의 음성·전사·번역 데이터는 세션 동안 메모리에서 임시 처리된 뒤 통화 종료 시 삭제되며 모델 학습에 사용되지 않는다고 밝혔다(ISO 27001·SOC 2 Type II 인증 및 GDPR 준수) [1][3][4].

## 딥엘 오러 v2 평가 범위와 미확인 사항

오러 v2의 지연 시간과 오류율 비교 수치는 모두 1분 길이 녹음과 앱 부하 미포함 API 조건에서 수행된 딥엘 자체 평가 결과다 [1][3]. **2026년 11월 30일** 기준, 한국어 실시간 대화를 대상으로 한 독립 제3자 지연·정확도 평가, 화상회의 앱 종단간 부하를 포함한 실측치, 추가 지원 언어 및 언어 자동 감지 도입 일정은 공개된 1차 자료에서 확인되지 않았다 [1][3].

## 자주 묻는 질문

### 딥엘 오러 v2가 출시 시점에 지원하는 언어는 무엇인가요?

2026년 11월 26일 출시 기준 영어, 독일어, 프랑스어, 스페인어, 일본어, 한국어 6개 언어를 지원합니다. 입력과 출력 언어 모두 이 6개 언어에 해당해야 하며 발화 언어를 직접 선택해야 합니다. [1][3]

### 오러 v2 지원 언어와 DeepL Voice 전체 지원 언어는 어떻게 다른가요?

DeepL Voice 전체는 음성 번역 30개 언어와 실시간 자막 40개 이상 언어를 지원하지만, 오러 v2 모델은 6개 언어쌍에 적용됩니다. 그 외 언어쌍은 자동으로 오러 1세대(8개 출력 언어)나 기존 DeepL 음성 모델이 처리합니다. [3][4]

### 딥엘 오러 v2는 어떤 제품에서 사용할 수 있나요?

지원 언어쌍이라면 별도 설정 없이 DeepL Voice for Online Meetings(Teams·Zoom·Google Meet), DeepL Voice for In-Person Conversations(iOS·Android·웹), WebSocket 기반 DeepL Voice API에 자동 적용됩니다. [1][4][5][6]

### 딥엘은 사용자의 음성 프로필이나 회의 녹음을 저장해 학습에 쓰나요?

아니요. 딥엘은 오러와 오러 v2가 실시간 세션 중 메모리에서만 음성을 임시 처리하고 영구 음성 프로필을 저장하지 않으며, 세션 종료 시 데이터를 삭제하고 기업 고객 데이터를 모델 학습에 사용하지 않는다고 밝히고 있습니다. [1][3][4]

## 인용 문장

- 딥엘은 2026년 11월 26일 도쿄 언뮤트 서밋에서 강화학습을 결합한 종단간 실시간 음성 번역 모델 오러 v2(Aure v2)를 출시했다. [1]
- 오러 v2는 출시 기준 영어·독일어·프랑스어·스페인어·일본어·한국어 6개 언어의 입출력을 지원하며 발화 언어를 수동으로 지정해야 한다. [1][3]
- 딥엘의 2026년 11월 자체 평가(10개 언어쌍 1분 녹음, 앱 부하 제외 공개 API 기준)에서 오러 v2는 오러 대비 중앙 지연을 50%(3.3초) 줄였고 영-일 쌍에서 Google Gemini 3.5 Live Translate 대비 오류를 32% 낮췄다. [1][3]
- 오러 v2는 지원 언어에 대해 DeepL Voice for Online Meetings, In-Person Conversations 및 WebSocket 기반 DeepL Voice API에 자동 활성화된다. [1][6]

## 연표

- 2026-11-11: 딥엘, 한국어 포함 8개 출력 언어를 지원하는 표현력 강화 음성 번역 모델 오러(Aure) 공개. [2]
- 2026-11-26: 딥엘, 도쿄 Unmute Summit에서 6개 언어 지원 종단간 실시간 음성 번역 모델 오러 v2(Aure v2) 출시. [1]

## 출처

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. 게시일 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (확인일 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. 게시일 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (확인일 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (확인일 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (확인일 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (확인일 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "딥엘 오러 v2 (DeepL Aure v2)." 버전 dab93ce4, 2026-11-30. https://mimirwiki.com/ko/wiki/deepl-aure-v2

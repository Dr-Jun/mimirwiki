---
title: "아마존 트랜스크라이브 터보 (Amazon Transcribe Turbo)"
subtitle: "컨택센터·음성 에이전트용 배치 및 스트리밍 음성 인식을 지원하는 AWS의 차세대 음성 텍스트 변환 프리뷰 모델"
canonical_url: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
language: ko
page_class: entity
revision_sha256: f557832fdf2466c591f2a3143e7bfb2f098c15e06bfad1b7d6c69f1f0f84f666
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# 아마존 트랜스크라이브 터보 (Amazon Transcribe Turbo)

> 2026년 11월 25일 미국 동부(오하이오) 리전에서 공개 프리뷰를 시작한 아마존 트랜스크라이브 터보는 배치(파일)와 스트리밍 음성 인식 정확도를 높이고 음성 에이전트용 기능을 추가했다. AWS 발표 기준 배치 모드에서는 유럽 5개국어·아랍어 단어 오류가 약 16%, 한국어·중국어·일본어 문자 오류가 약 6% 줄었으며, 스트리밍 프리뷰는 영어 및 유럽 5개국어에 의미 기반 발화 전환(Semantic Turn-Taking)과 런타임 ASR 힌트를 제공한다.

아마존 트랜스크라이브 터보(Amazon Transcribe Turbo)는 아마존 웹 서비스(AWS)가 2026년 11월 25일 공개 프리뷰로 선보인 차세대 자동 음성 인식(ASR) 모델로, 컨택센터·자동응답(IVR)·음성 AI 에이전트 워크로드를 겨냥한다.

**다른 이름:** Amazon Transcribe Turbo, Transcribe Turbo, AWS 아마존 트랜스크라이브 터보

## 핵심 정보

- **제공사 및 상위 서비스:** 아마존 웹 서비스(AWS), Amazon Transcribe 내 차세대 모델 (기준 2026-11-29) [1]
- **공개 프리뷰 시점 및 리전:** 2026년 11월 25일, 미국 동부(오하이오) 리전 (배치 영어는 대부분 리전에서 정식 제공 중) (기준 2026-11-29) [2]
- **모드별 프리뷰 언어 범위:** 배치: 포르투갈·프랑스·이탈리아·독일·스페인·아랍·중국·일본·한국어 / 스트리밍: 영어 및 유럽 5개국어 (기준 2026-11-29) [2]
- **음성 에이전트 신규 기능:** 의미 기반 발화 전환(Semantic Turn-Taking) 및 런타임 ASR 힌트(인라인 사용자 사전) (기준 2026-11-29) [2]

## 기본 정보

- **제품명:** Amazon Transcribe Turbo [1]
- **개발사:** 아마존 웹 서비스 (AWS) [1]
- **상위 서비스:** Amazon Transcribe [3]
- **제공 상태:** 공개 프리뷰 (2026-11-25, 미국 동부 오하이오); 배치 영어는 대부분 리전 GA [2]
- **주요 활용 분야:** 컨택센터, IVR, 실시간 음성 AI 에이전트 [2]

## Amazon Transcribe 내 위치와 개요

**아마존 트랜스크라이브 터보(Amazon Transcribe Turbo)**는 AWS의 완전관리형 자동 음성 인식(ASR) 서비스인 **Amazon Transcribe**의 차세대 음성-텍스트 변환 모델이다 [1][3][7]. 2026년 **11월 25일** 미국 동부(오하이오) 리전에서 공개 프리뷰로 출시되었으며, 컨택센터, 자동응답(IVR), 대화형 음성 에이전트 애플리케이션을 주요 대상으로 설계되었다 [1][2].

Amazon Transcribe는 저장된 음성 파일을 처리하는 비동기 **배치(batch) 전사**와 실시간 오디오를 처리하는 **스트리밍(streaming) 전사**를 함께 제공하며, 사용량 기반 과금 체계를 따른다 [3][4][6][7].

## 배치·스트리밍 언어 지원 범위와 AWS 발표 정확도

2026년 11월 25일 프리뷰 공개 시점 기준으로 배치 모드와 스트리밍 모드의 지원 언어와 AWS 발표 오류 감소 폭은 다음과 같이 구분된다 [2][5]:

| 처리 모드 | 프리뷰 지원 언어 | 기존 프로덕션 모델 대비 AWS 발표 개선 폭 |
| --- | --- | --- |
| **배치 (파일 전사)** | 영어(대부분 AWS 리전 GA 완료) 외 포르투갈어·프랑스어·이탈리아어·독일어·스페인어·아랍어·중국어·일본어·한국어 | 유럽 5개국어·아랍어 **단어 오류 약 16% 감소**, 중국어·일본어·한국어 **문자 오류 약 6% 감소** [2] |
| **스트리밍 (실시간)** | 영어·포르투갈어·프랑스어·이탈리아어·독일어·스페인어 | 영어 **단어 오류 약 14% 감소**, 유럽 5개국어 **단어 오류 약 11% 감소** [2] |

두 모드 모두 발화된 전화번호, 날짜, 숫자를 읽기 쉬운 서면 형식으로 자동 정규화한다 [2]. 공개 당시 **한국어**는 파일 단위 배치 프리뷰 대상에 포함되며, 초기 스트리밍 프리뷰 언어 목록에는 포함되지 않았다 [2][5].

## 음성 에이전트 기능: 의미 기반 발화 전환과 런타임 ASR 힌트

스트리밍 모드에서 아마존 트랜스크라이브 터보는 실시간 음성 에이전트 응답성을 높이기 위한 두 가지 기능을 새로 도입했다 [1][2][4]: - **의미 기반 발화 전환 (Semantic Turn-Taking)**: 단순 무음 시간(silence)에만 의존하지 않고 발화 내용과 말투를 바탕으로 통화자가 말을 마쳤는지 판단해 자연스러운 대화 전환을 지원한다 [1][2]. - **런타임 ASR 힌트 (Runtime ASR Hints)**: 클라이언트 애플리케이션이 대화 턴마다 인라인 사용자 지정 어휘와 문맥을 주입해 고유명사나 도메인 용어 인식 정확도를 높일 수 있게 한다 [2].

## 리전·요금 안내 및 미확인 사항

배치 영어 모델은 이미 대부분 AWS 리전에서 정식 제공(GA) 중이지만, 2026년 11월 25일 공개된 다국어 배치 및 스트리밍 터보 프리뷰는 **미국 동부(오하이오)** 리전에서 우선 제공되며 세부 요금과 언어별 기능은 Amazon Transcribe 공식 요금표와 지원 언어 문서에 안내된다 [2][5][6].

2026년 11월 29일 기준, 프리뷰 기능의 정식 출시(GA) 일정, 한국어 등 추가 언어의 스트리밍 확대 여부, 그리고 AWS 자체 발표 외의 독립 기관 실측 정확도는 확인되지 않았다 [1][2].

## 자주 묻는 질문

### 아마존 트랜스크라이브 터보 프리뷰에서 배치와 스트리밍 언어 지원은 어떻게 다른가요?

2026년 11월 25일 프리뷰 기준 배치 모드는 영어(기존 GA) 외 한국어·중국어·일본어·아랍어·유럽 5개국어를 지원하며, 스트리밍 모드는 영어와 포르투갈·프랑스·이탈리아·독일·스페인어를 지원해 한국어는 배치 작업 기준입니다. [2][5]

### AWS가 발표한 정확도 개선 수치는 얼마인가요?

기존 프로덕션 모델 대비 배치 모드에서 유럽 5개국어·아랍어 단어 오류 약 16% 감소, 한국어·중국어·일본어 문자 오류 약 6% 감소를, 스트리밍 모드에서 영어 단어 오류 약 14% 감소 및 유럽 5개국어 약 11% 감소를 발표했습니다. [2]

### 음성 에이전트용으로 추가된 스트리밍 기능 두 가지는 무엇인가요?

무음 시간뿐 아니라 발화 내용과 어조로 발화 종료를 감지하는 의미 기반 발화 전환(Semantic Turn-Taking)과, 대화 턴마다 인라인 사용자 어휘를 주입하는 런타임 ASR 힌트(Runtime ASR Hints)입니다. [1][2]

### 프리뷰는 어느 AWS 리전에서 사용할 수 있나요?

2026년 11월 25일 공개 프리뷰는 미국 동부(오하이오) 리전에서 제공되며, 배치 영어 터보는 이미 대부분의 AWS 리전에서 정식 제공되고 있습니다. [2]

## 인용 문장

- AWS는 2026년 11월 25일 미국 동부(오하이오) 리전에서 배치 및 스트리밍 전사용 아마존 트랜스크라이브 터보를 공개 프리뷰로 출시했다. [1][2]
- AWS 발표에 따르면 배치 터보는 유럽 5개국어·아랍어에서 단어 오류 약 16%, 한국어·중국어·일본어에서 문자 오류 약 6%를 줄이며, 스트리밍 터보는 영어에서 약 14%, 유럽 5개국어에서 약 11%의 단어 오류 감소를 기록했다. [2]
- 아마존 트랜스크라이브 터보 스트리밍은 음성 에이전트를 위해 의미 기반 발화 전환(Semantic Turn-Taking)과 인라인 사용자 어휘 기반 런타임 ASR 힌트를 추가했다. [1][2][4]
- Amazon Transcribe는 배치 및 실시간 스트리밍 음성 인식 서비스를 제공하며 언어별 지원 기능과 사용량 기반 요금 체계를 문서화하고 있다. [3][5][6][7]

## 연표

- 2026-11-25: AWS가 미국 동부(오하이오) 리전에서 다국어 배치·스트리밍 정확도 개선, 의미 기반 발화 전환, 런타임 ASR 힌트를 포함한 아마존 트랜스크라이브 터보 공개 프리뷰 출시. [1][2]

## 출처

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). 게시일 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (확인일 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. 게시일 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (확인일 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (확인일 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (확인일 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (확인일 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (확인일 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (확인일 2026-11-29; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "아마존 트랜스크라이브 터보 (Amazon Transcribe Turbo)." 버전 f557832f, 2026-11-29. https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo

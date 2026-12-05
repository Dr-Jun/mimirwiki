---
title: "MAI-Transcribe-2.5"
subtitle: "마이크로소프트 AI가 자체 개발한 다국어 음성-텍스트 변환(STT) 모델"
canonical_url: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
language: ko
page_class: entity
revision_sha256: 0aca3aa19991a37ee2fffb300eea7beac88a6146eb597e9305545822da5ad4ce
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5는 마이크로소프트 AI(Microsoft AI)가 MAI-Transcribe-2의 후속으로 자체 개발한 다국어 음성 인식(ASR) 모델이다. 2026년 12월 1일 모델 카드 기준 65개 언어 자동 언어 식별, 화자 분리(diarization), 단어 단위 타임스탬프, 최대 1만 단어 키워드 바이어싱을 지원하며 자체 21개 언어 벤치마크 평균 단어 오류율(WER)은 7.45%이다. 12월 3일 오픈라우터(OpenRouter)에 시간당 0.10달러로 등록됐으며, 오픈라우터 안내에는 60개 언어 지원으로 표기되어 있다.

MAI-Transcribe-2.5는 마이크로소프트 AI가 MAI-Transcribe-2의 후속으로 자체 개발한 다국어 음성 인식(ASR) 모델이다.

**다른 이름:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## 핵심 정보

- **개발사:** 마이크로소프트 AI [1]
- **모델 카드 갱신일:** 2026년 12월 1일 [1]
- **오픈라우터 출시:** 2026년 12월 3일(시간당 $0.10) [2]
- **지원 언어:** 65개(모델 카드) / 60개(오픈라우터) [1]
- **21개 언어 평균 WER:** 7.45%(전작 9.50% 대비 약 22% 개선) [1]
- **키워드 바이어싱:** 최대 10,000단어 [1]

## 기본 정보

- **분류:** 음성-텍스트 변환(STT/ASR) AI 모델 [1]
- **전작:** MAI-Transcribe-2 [1]
- **주요 기능:** 화자 분리, 단어 타임스탬프, Verbatim/Clean 스타일 [2]
- **21개 언어 평균 순위:** 1.05(마이크로소프트 자체 평가) [1]
- **장문 오디오 속도:** 최대 10배 빠른 추론(모델 카드 기준) [1]
- **가중치 공개 여부:** 비공개(API 제공) [2]

## 개요 및 핵심 기능

MAI-Transcribe-2.5는 영상 자막, 회의록 작성, 접근성 도구, 콜센터 분석, 음성 에이전트 등을 위해 마이크로소프트 AI 팀이 자체 구축한 음성-텍스트 변환(Speech-to-Text, STT) 모델이다.[1] 2026년 12월 1일 모델 카드에 따르면 전작 MAI-Transcribe-2보다 모든 평가 언어에서 오류율을 낮췄으며, 장문 오디오에서 최대 10배 빠른 추론 속도를 제공한다.[1]

주요 기능으로는 다국어 녹음의 자동 언어 식별, 여러 발화자를 구분하는 화자 분리(speaker diarization), 단어별 타임스탬프, 발화 그대로 옮기는 Verbatim 및 정제된 Clean 전사 스타일 선택, 제품 카탈로그·고객 명단·임상 용어 등 최대 1만 단어까지 반영하는 키워드 바이어싱(keyword biasing)이 포함된다.[1][2]

## 벤치마크 성능 및 평가 시 유의점

마이크로소프트 AI가 모델 카드에 공개한 21개 언어 정확도 벤치마크에서 MAI-Transcribe-2.5는 평균 순위 1.05, 평균 단어 오류율(Word Error Rate, WER: 치환·삭제·삽입 오류 비율) 7.45%를 기록했다. 이는 전작 MAI-Transcribe-2의 9.50%보다 오류를 약 22% 줄인 수치이다.[1]

다만 허깅페이스(Hugging Face)와 아티피셜 애널리시스(Artificial Analysis)의 음성 인식 평가 방법론이 지적하듯, WER과 화자 분리 성능은 데이터셋 구성, 소음 환경, 텍스트 정규화 기준에 따라 달라진다.[4][5] 2026년 12월 4일 기준 7.45% WER은 개발사 자체 21개 언어 평가 수치로, 독립 제3자 리더보드 결과와는 구분해 해석할 필요가 있다.[1][6]

## API 제공 및 언어 수 표기 차이

2026년 12월 3일 오픈라우터(OpenRouter)에 microsoft/mai-transcribe-2.5 모델이 시간당 0.10달러 요금으로 등록됐다.[2][3] 개발자는 verbose_json 응답 형식과 timestamp_granularities 옵션으로 구간·단어 타임스탬프를 받을 수 있으며, provider.options.azure 설정을 통해 화자 분리, 구문 목록(phraseList), 전사 스타일(transcribeStyle)을 제어할 수 있다.[2]

공식 문서와 유통 플랫폼 간 표기 차이도 확인된다. 마이크로소프트 공식 모델 카드는 65개 언어 지원을 명시하는 반면, 오픈라우터 모델 페이지는 60개 언어로 안내하고 있다.[1][2] 모델 아키텍처, 파라미터 규모, 학습 데이터 구성은 공개되지 않았다.[1]

## 주요 활용 분야와 미공개 기술 정보

마이크로소프트 AI는 MAI-Transcribe-2.5의 주요 활용처로 영상 자막, 회의 전사, 접근성 도구, 콜센터 통화 분석, 콘텐츠 제작 및 음성 에이전트 파이프라인을 제시했다.[1][2] 혼용 언어 발화(code-switching) 처리와 1만 단어 구문 목록은 산업별 전문 용어 인식률을 높이는 데 초점을 맞춘다.[1][2]

2026년 12월 4일 기준으로 모델 가중치, 파라미터 규모, 학습 데이터 구성, 오픈라우터(시간당 0.10달러) 외 직접 애저(Azure) 요금제 세부 내용은 공개되지 않았다.[1][2]

## 자주 묻는 질문

### MAI-Transcribe-2.5는 몇 개 언어를 지원하나요?

2026년 12월 1일 마이크로소프트 AI 공식 모델 카드는 자동 언어 식별 포함 65개 언어를 명시하고 있으며, 오픈라우터 페이지는 60개 언어로 안내하고 있습니다. [1][2]

### 전작 MAI-Transcribe-2보다 정확도가 얼마나 향상됐나요?

마이크로소프트 자체 21개 언어 벤치마크 기준 평균 WER이 9.50%에서 7.45%로 낮아져 오류가 약 22% 줄었습니다. [1]

### API 이용 요금과 주요 옵션은 어떻게 제공되나요?

오픈라우터 기준 오디오 시간당 0.10달러이며, provider.options.azure 설정을 통해 화자 분리, 최대 1만 단어 키워드 목록, Verbatim/Clean 전사 스타일을 지정할 수 있습니다. [2]

### MAI-Transcribe-2.5의 가중치나 파라미터 규모는 공개됐나요?

아니요. 2026년 12월 4일 기준 비공개 API 모델로 제공되며 가중치, 파라미터 규모, 학습 데이터 구성은 공개되지 않았습니다. [1][2]

## 인용 문장

- 2026년 12월 1일 마이크로소프트 AI 모델 카드는 MAI-Transcribe-2.5가 65개 언어, 화자 분리, 단어 단위 타임스탬프, 최대 1만 단어 키워드 바이어싱을 지원한다고 명시한다. [1]
- 마이크로소프트 21개 언어 벤치마크에서 MAI-Transcribe-2.5는 평균 WER 7.45%(평균 순위 1.05)로 MAI-Transcribe-2(9.50%) 대비 오류를 약 22% 줄였다. [1]
- 오픈라우터는 2026년 12월 3일 시간당 0.10달러로 모델을 등록하며 60개 언어 지원으로 표기해 공식 모델 카드(65개 언어)와 차이를 보였다. [1][2]
- 허깅페이스와 아티피셜 애널리시스의 ASR 평가 가이드는 WER과 화자 분리 성능이 데이터셋과 정규화 방식에 따라 크게 달라진다고 지적한다. [4][5]

## 연표

- 2026-12-01: 마이크로소프트 AI가 65개 언어 지원과 7.45% 평균 WER을 담은 MAI-Transcribe-2.5 모델 카드를 공개했다. [1]
- 2026-12-03: 오픈라우터가 microsoft/mai-transcribe-2.5를 시간당 0.10달러 요금으로 등록했다. [2][3]

## 출처

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. 게시일 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (확인일 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. 게시일 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (확인일 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. 게시일 2026-12-03. https://openrouter.ai/microsoft/ (확인일 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. 게시일 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (확인일 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. 게시일 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (확인일 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. 게시일 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (확인일 2026-12-04; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "MAI-Transcribe-2.5." 버전 0aca3aa1, 2026-12-04. https://mimirwiki.com/ko/wiki/mai-transcribe-2-5

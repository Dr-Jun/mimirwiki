---
title: "제미나이 4 라이브 (Gemini 4 Live)"
subtitle: "구글 딥마인드의 실시간 음성·멀티모달 대화 AI 모델"
canonical_url: https://mimirwiki.com/ko/wiki/gemini-4-live
language: ko
page_class: entity
revision_sha256: 769f110cfcfd6fdef6c17e6ab1bc091a66edad336af762d0ac9db857c1d770c8
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/ko/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/ko/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/ko/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# 제미나이 4 라이브 (Gemini 4 Live)

> 제미나이 4 라이브(Gemini 4 Live)는 구글 딥마인드가 2026년 12월 2일 별도의 실시간 번역 모델 Gemini 4 Live Translate와 함께 공개한 실시간 음성·멀티모달 대화 모델이다. 구글 발표 기준 0.39초의 첫 음성 응답 지연, 가변 사고 수준, 능동 영상 분석, 2,000개 이상 프리셋 음성을 지원하며 Gemini 앱, Search Live, Antigravity, Google AI Studio, Gemini Live API로 제공된다.

제미나이 4 라이브(Gemini 4 Live)는 구글(Google)과 구글 딥마인드(Google DeepMind)가 2026년 12월 2일 Gemini 4 Audio 모델군으로 발표한 실시간 음성·멀티모달 대화 인공지능 모델이다. 별도로 공개된 실시간 음성 번역 전용 모델 제미나이 4 라이브 번역(Gemini 4 Live Translate)과 함께 발표되었으며, 연속적인 오디오·이미지·영상·텍스트 입력을 처리해 저지연 음성 응답을 생성한다. 구글은 제미나이 4 라이브의 첫 음성 응답 지연(time to first audio)이 0.39초로 전작 Gemini 3.8 Live보다 3배 이상 빠르며, 가변 사고 수준(thinking level), 능동 영상 분석(proactive video), 2,000개 이상의 개발자용 프리셋 음성을 지원한다고 밝혔다. 두 모델의 생성 음성에는 모두 비가청 SynthID 워터마크가 삽입되며 소비자 제품과 개발자 API 프리뷰로 순차 제공된다.

**다른 이름:** Gemini 4 Live, Gemini 4 Audio, 제미나이 4 라이브 번역, Gemini 4 Live Translate

## 핵심 정보

- **발표일:** 2026-12-02 [1]
- **첫 음성 응답 지연:** 0.39초(구글 자사 비교 기준) (기준 2026-12-03) [1]
- **컨텍스트 창:** 입력 최대 128K, 출력 64K 토큰 (기준 2026-12-03) [2]
- **Tau Voice v2 점수:** 79.6%(고사고 모드, 전작 65.1%) (기준 2026-12-03) [1]
- **개발자 프리셋 음성:** 2,000개 이상 (기준 2026-12-03) [1]

## 기본 정보

- **개발 주체:** 구글 딥마인드 (Google DeepMind) [2]
- **모델군:** Gemini 4 Audio(Live·Live Translate) [2]
- **기반 모델:** Gemini 3 Pro 기반, Gemini 4 Hydrogen 확장 [2]
- **Live 입력 모달리티:** 오디오, 이미지, 영상, 텍스트 [2]
- **출력 모달리티:** 오디오·텍스트(음성 SynthID 워터마크 적용) (기준 2026-12-03) [1]
- **API 전송 규격:** 상태 유지 WebSocket(WSS), 입력 16kHz / 출력 24kHz PCM [3]
- **지식 기준 시점:** 2025년 1월 [2]
- **동반 번역 모델:** Gemini 4 Live Translate(70개 이상 언어, 오디오 전용 입력) [2]
- **배포 채널:** Gemini 앱, Search Live, Antigravity, AI Studio, Live API (기준 2026-12-03) [2]

## 제미나이 4 라이브 개요와 모델 구조

제미나이 4 라이브(Gemini 4 Live)는 [구글 제미나이](https://mimirwiki.com/ko/wiki/google-gemini) 계열의 실시간 대화형 오디오 모델로, 구글 딥마인드 모델 카드에서는 실시간 번역 전용 모델인 Gemini 4 Live Translate와 함께 **Gemini 4 Audio**로 묶어 기술한다.[1][2] 2026년 12월 2일 발표된 제미나이 4 라이브는 Gemini 3.8 Live의 후속이며, Gemini 4 Live Translate는 Gemini 3.5 Live Translate의 후속이다.[1]

구글 딥마인드 모델 카드에 따르면 Gemini 4 Audio 모델들은 주로 Gemini 3 Pro에 기반하며 Gemini 4 Hydrogen의 확장 역량을 결합했고, 지식 기준 시점(knowledge cutoff)은 2025년 1월이다.[2] 제미나이 4 라이브는 오디오·이미지·영상·텍스트를 최대 128K 토큰 컨텍스트 창으로 입력받아 최대 64K 토큰의 오디오와 텍스트 출력을 생성한다.[2] Gemini Live API에서는 상태 유지 웹소켓(WebSocket, `WSS`) 연결을 통해 16kHz 리틀엔디언 16비트 원시 PCM 오디오, 초당 1프레임 이하 JPEG 이미지, 텍스트를 입력받고 24kHz 16비트 원시 PCM 오디오를 출력한다.[3]

## 제미나이 4 라이브 응답 지연, 추론, 음성 및 능동 영상 기능

제미나이 4 라이브는 음성 대화 시 초기 대기 시간을 줄이는 데 초점을 맞췄다. 구글은 2026년 12월 2일 발표에서 첫 음성 응답 지연(time to first audio)을 전작 Gemini 3.8 Live의 1초 이상에서 0.39초로 3배 이상 단축했다고 밝혔다.[1] 다만 0.39초는 구글의 비교 평가에서 첫 음성이 시작되기까지의 지연 측정값이며, 전체 답변 완료 시간이나 임의의 네트워크·기기 환경에서의 보장 수치는 아니다.[1][5]

개발자는 제미나이 4 라이브의 사고 수준(thinking level)을 조절해 단순 발화는 빠르게 처리하고 다단계 추론이 필요한 요청에는 더 깊은 연산을 배정할 수 있다.[1][7] 백그라운드 도구 호출이 필요한 경우에도 모델이 즉시 응답하며 대화를 이어가는 동안 병렬로 작업을 수행한다.[1] 구글은 고사고(high thinking) 설정에서 Tau Voice v2 벤치마크 점수가 79.6%에 도달해 전작(65.1%) 대비 상승했다고 보고했다.[1]

음성 선택지 측면에서는 Google AI Studio와 Gemini Live API에서 제미나이 4 라이브와 라이브 번역 모두에 2,000개 이상의 프리셋 음성이 추가되었고, Gemini 앱에서는 미국·영국·인도·인도네시아·대한민국·브라질 억양 음성을 지원한다.[1][7] Gemini API Tier 3 프로젝트는 구두 동의 검증과 안전 가드레일이 적용된 맞춤형 음성 복제(custom voice replication)도 사용할 수 있다.[1]

또한 제미나이 4 라이브는 Google AI Studio 토글과 Gemini Live API 프리뷰를 통해 **능동 영상(proactive video)** 기능을 도입했다.[1] 능동 영상은 실시간 카메라나 화면 피드를 분석해 장면이 바뀔 때 사용자의 별도 질문 없이 먼저 안내하는 기능이다.[1][7] 구글은 시각장애인·저시력자 원격 시각 통역 앱을 운영하는 Aira가 카메라 화면에 들어오는 사물과 주변 환경을 자동 설명하는 프로토타입을 시험 중이라고 소개했다.[1][7] 구글 딥마인드 평가 보고서는 OmniInteract와 ProactiveVideoQA(전체 턴의 82.7%에 해당하는 WEB·EGO 하위 집합)에서 스트리밍 지원 시스템 중 선도 점수를 기록했다고 밝혔다.[1][5]

## 제미나이 4 라이브와 제미나이 4 라이브 번역의 구분

제미나이 4 라이브와 제미나이 4 라이브 번역은 동일한 Gemini Live API 인프라와 Gemini 4 Audio 모델 카드에 속하지만 작동 목적이 다르다.[2][4] 개발자 문서에 따르면 `gemini-4-live` 기반 라이브 에이전트는 발화 교대(turn-based)와 끼어들기(barge-in)를 처리하며 함수 호출과 구글 검색을 지원하는 멀티모달 비서인 반면, `gemini-4-live-translate`는 발화 종료를 기다리지 않고 연속 스트림을 번역하는 오디오 전용 통역 파이프라인으로 도구 호출을 지원하지 않는다.[4]

| 구분 | 제미나이 4 라이브 (`gemini-4-live`) | 제미나이 4 라이브 번역 (`gemini-4-live-translate`) |
| --- | --- | --- |
| 핵심 역할 | 대화형 멀티모달 비서 | 실시간 음성-음성 통역 파이프라인 |
| 상호작용 방식 | 발화 교대 및 끼어들기 처리 | 발화 도중 연속 스트림 처리 |
| 입력 모달리티 | 오디오·이미지·영상·텍스트(최대 128K) | 오디오 전용(최대 128K) |
| 도구 지원 | 함수 호출, Google Search, 시스템 지침 | 번역 전용(시스템 지침만 지원, 도구 미지원) |
| 지원 언어 | 70개 언어 | 70개 이상 언어 |

구글은 제미나이 4 라이브 번역이 초기 번역 시작 대기 시간(Start Offset)을 3초 이상에서 2초 미만으로 거의 절반 수준으로 줄였으며 스피커·웨어러블 환경의 자동 에코 저감을 지원한다고 발표했다.[1][7] 구글 딥마인드 평가 보고서는 FLORAS·ACL 60/60·MCIF의 1,500개 음성 구간과 12개 언어 쌍에서 Gemini 3.5 Live Translate, OpenAI GPT Realtime Translate·GPT Live 1, Qwen 3.8 LiveTranslate와 AutoMQM, UTMOSv2, WavLM 유사도·일관성, Start Offset, S2S ASR-StreamYAAL 지표를 비교했다.[6]

## 제미나이 4 라이브 배포 현황, 안전성 및 미확인 범위

제미나이 4 라이브는 2026년 12월 2일부터 소비자 제품 적용과 개발자 프리뷰가 구분되어 순차 제공되고 있다.[1][2] 2026년 12월 3일 기준으로 제미나이 4 라이브는 Gemini 앱과 [구글 앤티그래비티](https://mimirwiki.com/ko/wiki/google-antigravity-cli)(데스크톱 앱·CLI 음성 모드)에서 이용 가능하고, 실시간 화면 시각 응답을 결합한 Search Live에도 순차 적용 중이며, Google AI Studio와 Gemini Live API에서는 프리뷰로 제공된다.[1][2] Gemini 4 Live Translate는 Android·iOS용 Google Translate 앱, 적격 Google AI 구독자용 Google Meet 음성 번역, Google AI Studio, Gemini Live API에 순차 적용되고 있다.[1][2] 두 모델은 2026년 12월 10일 출시 예정인 구글 스마트 안경(라이브 번역은 미국·한국 우선 출시)과 기업용 Gemini for business API에도 순차 탑재될 예정이며, LiveKit·Agora·Stream 등 실시간 음성·통신 플랫폼과 연동된다.[1][3][7]

두 모델이 생성하는 모든 오디오 스트림에는 AI 생성 음성 식별을 위한 비가청 SynthID 워터마크가 포함된다.[1][7] 구글 딥마인드 프런티어 안전 프레임워크(Frontier Safety Framework) 평가에서 Gemini 4 Audio는 Gemini 3.7 Flash와 Gemini 4 Hydrogen의 평가 결과를 근거로 추적·핵심 역량 수준(T/CCLs)에 도달할 가능성이 낮다고 판단되었다.[2] 2026년 12월 3일 현재 API·기업용 정식 출시(GA) 일정, 언어·지역별 실사용 성능, 공급사 벤치마크와 독립 외부 실측 간 차이는 확인되지 않았다.[1][2]

## 자주 묻는 질문

### 제미나이 4 라이브와 제미나이 4 라이브 번역은 어떻게 다른가요?

제미나이 4 라이브는 오디오·영상·이미지·텍스트를 입력받고 도구 호출을 지원하는 대화형 멀티모달 비서입니다. 반면 제미나이 4 라이브 번역은 70개 이상 언어의 연속 음성을 실시간 통역하는 오디오 전용 모델이며 도구 호출을 지원하지 않습니다. [2][4]

### 구글이 발표한 0.39초 지연 수치는 무엇을 의미하나요?

0.39초는 구글의 자사 비교 평가에서 모델이 첫 음성을 시작하기까지의 지연(time to first audio)을 측정한 값입니다. 전체 응답 완료 시간이나 모든 네트워크·기기 환경에서의 보장 성능과는 범위가 다릅니다. [1][5]

### 제미나이 4 라이브의 능동 영상(proactive video) 기능은 무엇인가요?

Google AI Studio 토글과 Gemini Live API 프리뷰로 제공되는 기능으로, 실시간 카메라나 화면 스트림을 분석해 의미 있는 변화가 생겼을 때 사용자의 별도 질문 없이 먼저 음성으로 알려줍니다. [1][7]

### 2026년 12월 기준 어디에서 제미나이 4 라이브를 사용할 수 있나요?

Gemini 앱과 Antigravity에서 제공되며 Search Live에 순차 적용 중이고, 개발자는 Google AI Studio와 Gemini Live API 프리뷰로 이용할 수 있습니다. 기업용 Gemini for business API와 12월 10일 출시 스마트 안경 지원은 순차 예정입니다. [1][2]

### 제미나이 4 라이브의 생성 음성에도 AI 워터마크가 적용되나요?

네. 구글은 제미나이 4 라이브와 제미나이 4 라이브 번역이 출력하는 모든 오디오 스트림에 비가청 SynthID 워터마크가 삽입된다고 밝혔습니다. [1][7]

## 인용 문장

- 구글과 구글 딥마인드는 2026년 12월 2일 Gemini 4 Audio 모델군으로 제미나이 4 라이브와 제미나이 4 라이브 번역을 발표했다. [1][2]
- 구글은 제미나이 4 라이브의 첫 음성 응답 지연이 0.39초로 Gemini 3.8 Live보다 3배 이상 빠르다고 발표했다. [1]
- 제미나이 4 라이브는 오디오·이미지·영상·텍스트 입력(최대 128K 토큰)과 64K 토큰 출력을 지원하며 지식 기준 시점은 2025년 1월이다. [2]
- 구글 발표 기준 고사고 모드에서 제미나이 4 라이브의 Tau Voice v2 점수는 79.6%로 Gemini 3.8 Live의 65.1%보다 높다. [1]
- 제미나이 4 라이브 번역은 70개 이상 언어를 지원하는 오디오 전용 연속 통역 모델로, 구글 기준 초기 번역 대기 시간을 3초 이상에서 2초 미만으로 단축했다. [1][4]
- 제미나이 4 라이브와 제미나이 4 라이브 번역의 모든 오디오 출력에는 비가청 SynthID 워터마크가 삽입된다. [1][7]

## 연표

- 2025-01: Gemini 4 Audio 모델 카드에 명시된 지식 기준 시점(knowledge cutoff)이다. [2]
- 2026-12-02: 구글과 구글 딥마인드가 제미나이 4 라이브와 제미나이 4 라이브 번역을 발표하고 모델 카드와 평가 보고서를 공개했다. [1][2][5][6]
- 2026-12-10: 제미나이 4 라이브와 제미나이 4 라이브 번역이 탑재된 구글 스마트 안경의 출시 예정일이다. [1][7]

## 출처

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. 게시일 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (확인일 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. 게시일 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (확인일 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (확인일 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (확인일 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. 게시일 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (확인일 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. 게시일 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (확인일 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. 게시일 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (확인일 2026-12-03; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "제미나이 4 라이브 (Gemini 4 Live)." 버전 769f110c, 2026-12-03. https://mimirwiki.com/ko/wiki/gemini-4-live

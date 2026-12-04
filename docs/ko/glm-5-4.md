---
title: "GLM-5.4"
subtitle: "루프 트랜스포머 구조를 채택한 Z.ai의 멀티모달 코딩·추론 언어 모델"
canonical_url: https://mimirwiki.com/ko/wiki/glm-5-4
language: ko
page_class: entity
revision_sha256: 868ae6e9ade0dda00503310900f223ee51d61cd78dc192751126e6b8547e2611
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ko/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ko/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ko/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> GLM-5.4는 Z.ai가 코딩·추론·에이전트 작업용으로 개발한 멀티모달 주력 언어 모델이다. GLM-5의 28개 계층을 두 번 반복 실행하는 루프 트랜스포머 구조를 채택해 1M 토큰 문맥 길이, 최대 128K 출력, 네이티브 시각 입력을 지원한다. 2026년 12월 3일 기준 Z.ai API, ZCode, AutoClaw, Vercel AI Gateway, Mistral Cloud에서 이용할 수 있다.

GLM-5.4는 Z.ai가 소프트웨어 개발, 추론, 에이전트(agentic) 작업용으로 공개한 주력 멀티모달 언어 모델이자 루프 트랜스포머(Loop Transformer) 구조를 적용한 첫 GLM 모델이다. Z.ai 개발자 문서에 따르면 GLM-5.4는 순전파(forward pass) 과정에서 GLM-5 기반 모델의 28개 계층을 두 차례 반복 활용하며, 100만(1M) 토큰 문맥 길이와 최대 128K 출력 토큰, 텍스트·이미지·영상·파일 입력을 지원한다. 2026년 12월 초 Z.ai 자체 API, ZCode, AutoClaw와 함께 Vercel AI Gateway, Mistral Cloud 등 외부 플랫폼에서도 제공이 시작되었다.

**다른 이름:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## 핵심 정보

- **개발사:** Z.ai [1]
- **아키텍처:** 루프 트랜스포머 (28계층 2회 반복) [1]
- **문맥 및 출력 길이:** 입력 1M 토큰 / 출력 최대 128K (기준 2026-12-03) [1]
- **Vercel Gateway 요금:** 입력 $1.40 / 출력 $4.40 (100만 토큰당) (기준 2026-12-03) [4]

## 기본 정보

- **개발사:** Z.ai [1]
- **API 모델 코드:** glm-5.4 [1]
- **아키텍처:** 루프 트랜스포머(Loop Transformer) [1]
- **입력 모달리티:** 텍스트, 이미지, 영상, 파일 [1]
- **출력 모달리티:** 텍스트 [1]
- **문맥 길이:** 1M 토큰 (기준 2026-12-03) [1]
- **최대 출력 토큰:** 128K 토큰 (기준 2026-12-03) [1]
- **주요 파트너 플랫폼:** Vercel AI Gateway, Mistral Cloud (기준 2026-12-03) [2]

## GLM-5.4의 루프 트랜스포머 구조와 기술 사양

GLM-5.4는 Z.ai가 루프 트랜스포머(Loop Transformer) 구조를 처음 도입한 주력 모델로, 순전파 과정에서 GLM-5 기반 모델의 28개 계층을 두 번 반복 실행해 매개변수 수를 늘리지 않고도 추론 깊이를 확장하도록 설계되었다.[1][3] Z.ai 문서는 이 구조에 최적화된 KV 캐싱(KV caching)과 희소 어텐션(sparse attention)을 결합해 100만(1M) 토큰 문맥 길이에서도 배포 비용을 관리하며, 최대 128K 토큰 출력을 지원한다고 설명한다.[1]

Z.ai API에서 모델 코드 `glm-5.4`로 호출되는 GLM-5.4는 사고 모드(Thinking Mode), 실시간 스트리밍, 함수 호출(Function Calling), 문맥 캐싱(Context Caching), JSON 등 구조화 출력(Structured Output)을 지원한다.[1] Z.ai는 추론 과정의 일부가 명시적 출력 토큰에서 루프 내부 깊이로 이동한다고 밝히며, 스트리밍 속도는 비혼잡 시간대 최대 초당 200토큰, 혼잡 시간대 초당 70~80토큰으로 안내한다.[1][3]

## 멀티모달 입력과 범용 코딩(Generalized Coding)

AutoClaw 환경에서 텍스트 전용이던 이전 주력 모델 GLM-5.3과 달리, GLM-5.4는 텍스트·영상·파일과 함께 네이티브 시각 입력을 지원해 단일 모델 안에서 화면 캡처·차트·목업을 읽고 후속 분석과 코드 생성을 연속 수행할 수 있다.[1][6] Chat Completion API에서는 `image_url` 콘텐츠 블록에 이미지 URL 또는 Base64 데이터 URL을 전달하는 방식으로 복수 이미지를 입력한다.[1]

Z.ai는 GLM-5.4를 기존 소프트웨어 개발을 넘어 코드 작성으로 영상 생성·편집, 게임 제작, 3D 장면 구축, CAD 방식의 기계 설계까지 다루는 '범용 코딩(Generalized Coding)'의 출발점으로 규정한다.[1][3] Z.ai 개발자 문서는 API 권장 설정으로 `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled`, `thinking.clear_thinking: false`를 제시한다.[1]

## Z.ai 코딩 플랜, ZCode 및 AutoClaw 적용

Z.ai는 모델 API와 함께 개인·팀용 GLM 코딩 플랜(GLM Coding Plan) 구독자에게 GLM-5.4를 제공하며, 주간 할당량 요금제 이용자의 경우 GLM-5.4 가용 할당량을 GLM-5.3 대비 1.5배로 확대했다고 안내했다.[1] 2026년 12월 1일 출시된 ZCode v4.1.2에서는 메인 에이전트가 GLM-5.4를 사용하고 내장 하위 에이전트가 기본값(Default)으로 설정된 경우 GLM-5.3-Flash가 자동 조합되도록 지원이 추가되었다.[5]

2026년 12월 3일 AutoClaw 제품팀은 GLM-5.4의 AutoClaw 정식 적용을 발표하며, 웹 페이지나 보고서 스크린샷을 직접 받아 구현·검증하고 1M 토큰 문맥 창에 프로젝트 문서 전체를 일괄 투입해 교차 점검할 수 있다고 설명했다.[6]

## 외부 클라우드 제공 현황과 미확인 사항

2026년 12월 초 외부 클라우드 및 게이트웨이 플랫폼들도 GLM-5.4 제공을 잇달아 공지했다.[2][3] Vercel은 2026년 12월 1일 Vercel AI Gateway에서 데이터 비보존(Zero Data Retention, ZDR) 라우팅을 지원하는 GLM-5.4 제공을 시작했으며, 2026년 12월 3일 기준 Vercel AI Gateway 모델 페이지는 100만 토큰당 입력 $1.40, 출력 $4.40부터 시작하는 요금을 표시하고 있다.[3][4]

Mistral은 2026년 12월 2일 유럽 인프라 기반 Mistral Cloud에서 GLM-5.4를 출시 당일(day zero)부터 제공한다고 발표하며, 단일 API로 자사 모델과 선별된 제3자 오픈웨이트(open-weight) 모델을 함께 제공한다고 밝혔다.[2] 다만 2026년 12월 3일 기준 확인된 1차 문서에서는 다운로드 가능한 GLM-5.4 가중치 파일의 공식 공개 일자·배포 조건과 독립 제3자 환경의 성능 재현 결과는 확인되지 않았다.[1][2]

## 자주 묻는 질문

### GLM-5.4에 적용된 루프 트랜스포머(Loop Transformer) 구조는 무엇인가요?

Z.ai 개발자 문서에 따르면 순전파 과정에서 GLM-5 기반 모델의 28개 계층을 두 차례 반복 활용함으로써 매개변수를 늘리지 않고 추론 깊이를 높이는 구조입니다. [1][3]

### GLM-5.4의 문맥 길이와 입력 모달리티 사양은 어떻게 되나요?

최대 100만(1M) 토큰 문맥 길이와 128K 출력 토큰을 지원하며, 텍스트·이미지·영상·파일 입력을 받아 텍스트를 출력합니다. [1]

### 2026년 12월 3일 기준 GLM-5.4는 어디서 이용할 수 있나요?

Z.ai 모델 API, GLM 코딩 플랜, ZCode, AutoClaw는 물론 Vercel AI Gateway(100만 토큰당 입력 $1.40·출력 $4.40부터)와 Mistral Cloud를 통해 이용할 수 있습니다. [1][2][4][5][6]

### GLM-5.4의 모델 가중치 파일도 공개되었나요?

Mistral Cloud는 선별된 제3자 오픈웨이트 모델을 단일 API로 제공한다고 설명했으나, 2026년 12월 3일 기준 확인된 Z.ai 공식 문서에는 다운로드 가능한 GLM-5.4 가중치 파일의 공개 일자와 배포 조건이 명시되지 않았습니다. [1][2]

## 인용 문장

- GLM-5.4는 GLM-5 기반 모델의 28개 계층을 두 차례 반복 사용하는 루프 트랜스포머 구조를 채택한 Z.ai의 첫 주력 모델이다. [1]
- GLM-5.4는 1M 토큰 문맥 길이, 최대 128K 출력 토큰, 텍스트·이미지·영상·파일 입력을 지원한다. [1]
- Vercel은 2026년 12월 1일 Vercel AI Gateway에서 ZDR 지원 GLM-5.4 제공을 시작했으며 12월 3일 기준 100만 토큰당 입력 $1.40, 출력 $4.40부터 과금된다. [3][4]
- Mistral은 2026년 12월 2일 유럽 인프라 기반 Mistral Cloud에서 GLM-5.4의 출시 당일 제공을 발표했다. [2]
- 2026년 12월 1일 출시된 ZCode v4.1.2는 메인 에이전트 GLM-5.4와 기본 하위 에이전트 GLM-5.3-Flash 자동 조합을 지원한다. [5]
- 2026년 12월 3일 AutoClaw 제품팀은 네이티브 시각 입력을 지원하는 첫 주력 모델로 GLM-5.4의 AutoClaw 적용을 공지했다. [6]

## 연표

- 2026-12-01: Vercel AI Gateway가 ZDR 지원 GLM-5.4 제공을 공지하고, Z.ai가 GLM-5.4를 연동한 ZCode v4.1.2를 출시함. [3][5]
- 2026-12-02: Mistral이 유럽 인프라 기반 Mistral Cloud에서 GLM-5.4의 출시 당일 제공을 발표함. [2]
- 2026-12-03: AutoClaw 제품팀이 네이티브 시각 입력과 1M 토큰 문맥을 지원하는 GLM-5.4의 AutoClaw 적용을 발표함. [6]

## 출처

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (확인일 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. 게시일 2026-12-02. https://mistral.ai/news/glm-5-4/ (확인일 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. 게시일 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (확인일 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (확인일 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. 게시일 2026-12-01. https://zcode.z.ai/en/changelog (확인일 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 게시일 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (확인일 2026-12-03; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "GLM-5.4." 버전 868ae6e9, 2026-12-03. https://mimirwiki.com/ko/wiki/glm-5-4

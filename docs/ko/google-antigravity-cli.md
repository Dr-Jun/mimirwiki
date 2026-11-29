---
title: "구글 앤티그래비티 CLI (Google Antigravity CLI)"
subtitle: "터미널에서 스킬(Skills)과 MCP를 활용해 구글 코딩 에이전트에 개발 작업을 위임하는 명령줄 도구(agy)"
canonical_url: https://mimirwiki.com/ko/wiki/google-antigravity-cli
language: ko
page_class: entity
revision_sha256: 7eaf4b235ecbc4203178628f37d8135d98f6b5ea819a3ef8be3e202178278327
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/ko/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/ko/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/ko/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# 구글 앤티그래비티 CLI (Google Antigravity CLI)

> 구글 클라우드 연동과 공식 Google Codelabs 실습을 통해 제공되는 앤티그래비티 CLI는 터미널 코딩 에이전트, 맞춤 스킬 작성, 명세 주도 개발(Spec-Driven Development)을 지원한다. 2026년 11월 26일 공식 GitHub 저장소 이슈 #1890에서 v1.5.17의 맞춤 에이전트(`agy acp --agent`) 사용 시 v1.5.16 대비 약 4배의 Gemini 할당량이 소모된다는 제보가 올라왔고, 담당자는 맞춤 에이전트에 더 높은 차감률이 설정되어 있다고 설명했으나 전 계정·모델 공통 고정 배율은 공개되지 않았다.

구글 앤티그래비티 CLI(Google Antigravity CLI, 명령어 `agy`)는 구글의 앤티그래비티(Antigravity) 코딩 에이전트 플랫폼용 터미널 도구로, 개발자가 명령줄에서 재사용 가능한 스킬(Skills)과 모델 컨텍스트 프로토콜(MCP) 기반 개발 워크플로를 실행할 수 있게 한다.

**다른 이름:** Google Antigravity CLI, Antigravity CLI, agy CLI, 구글 앤티그래비티 명령줄 인터페이스

## 핵심 정보

- **개발사 및 플랫폼:** 구글 (Google Antigravity 플랫폼 및 Google Codelabs) (기준 2026-11-29) [7]
- **명령어 및 공식 저장소:** `agy` (`github.com/google-antigravity/antigravity-cli`) (기준 2026-11-29) [1]
- **핵심 워크플로 기능:** 터미널 코딩 에이전트, 재사용 스킬(Skills), 명세 주도 개발, MCP 연동 (기준 2026-11-29) [5]
- **2026년 11월 할당량 이슈:** GitHub 이슈 #1890 (2026-11-26 개설): v1.5.17 vs v1.5.16 맞춤 에이전트 사용량 차감 비교 (기준 2026-11-29) [1]

## 기본 정보

- **제품명:** Google Antigravity CLI (`agy`) [1]
- **개발사:** 구글 (Google) [7]
- **분류:** 터미널 기반 AI 코딩 에이전트 CLI [2]
- **확장 기능:** Antigravity Skills, Model Context Protocol (MCP), 맞춤 에이전트 [4]
- **공식 포털:** antigravity.google [7]

## 개요 및 구글 앤티그래비티 생태계 내 역할

**구글 앤티그래비티 CLI**(`agy`)는 구글의 에이전트 개발 플랫폼 **Google Antigravity**(`antigravity.google`)를 터미널 환경에서 직접 제어하는 명령줄 인터페이스다 [2][3][7]. 개발자는 IDE 밖 터미널에서 코딩, 디버깅, 자동화 작업을 에이전트에 위임할 수 있다 [2][3].

구글은 공식 **Google Codelabs**를 통해 CLI 입문 실습(*Accelerating Development with Antigravity CLI*, *Hands-on with Antigravity CLI*)과 구글 클라우드 시작 가이드(*Get Started with Antigravity on Google Cloud*)를 제공하고 있다 [2][3][6].

## 스킬(Skills), MCP 연동 및 명세 주도 개발

공식 Google Codelabs 문서는 앤티그래비티 CLI의 핵심 확장 구조로 세 가지를 제시한다 [4][5]: - **앤티그래비티 스킬 (Antigravity Skills)**: 팀이 반복 사용하는 절차와 검증 규칙을 재사용 가능한 스킬 패키지로 작성해 에이전트 동작을 표준화한다 [4]. - **모델 컨텍스트 프로토콜 (MCP)**: 터미널 에이전트가 외부 개발 도구와 데이터 소스에 구조화된 방식으로 접근하도록 연결한다 [5]. - **명세 주도 개발 (Spec-Driven Development)**: 사양서, 스킬, MCP 도구를 결합해 단계별 에이전트 워크플로를 예측 가능하게 실행한다 [5].

## 2026년 11월 맞춤 에이전트 사용량 차감 논의 (이슈 #1890)

2026년 **11월 26일** 공식 저장소(`google-antigravity/antigravity-cli`)에 `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` 제목의 **이슈 #1890**이 등록되었다 [1].

해당 스레드에서 저장소 담당자는 기본 에이전트와 달리 `--agent`로 호출하는 맞춤 에이전트에 더 높은 사용량 차감률이 설정되어 있다고 설명했다 [1]. 다만 제보자가 언급한 약 **4배** 수치는 특정 조건에서 v1.5.17과 v1.5.16을 비교한 개별 사용자 관측 사례이며, 모든 계정과 모델에 일괄 적용되는 공식 고정 배율로 확인된 것은 아니다 [1].

## 미확인 사항 및 정책 범위

2026년 11월 29일 기준 GitHub 이슈 #1890의 담당자 설명으로 맞춤 에이전트에 더 높은 차감 설정이 적용된다는 점은 확인되었으나, 계정 등급과 모델 전반을 아우르는 고정 차감률, 상세 정책 적용 범위 및 향후 변경 일정은 공식 문서에서 확인되지 않았다 [1].

## 자주 묻는 질문

### 구글 앤티그래비티 CLI는 어떤 도구인가요?

구글의 앤티그래비티 코딩 에이전트를 터미널(`agy`)에서 실행하는 명령줄 도구로, 재사용 가능한 스킬(Skills), MCP 연동, 구글 클라우드 기반 워크플로를 지원합니다. [2][4][5][6][7]

### 기본 에이전트와 맞춤 에이전트의 사용량 차감은 어떻게 다른가요?

2026년 11월 26일 개설된 공식 GitHub 이슈 #1890에서 사용자가 v1.5.17의 맞춤 에이전트 실행 시 v1.5.16 대비 약 4배 할당량 소모를 제보하자, 저장소 담당자는 맞춤 에이전트에 더 높은 차감률이 설정되어 있다고 설명했습니다. [1]

### '4배 차감'이 모든 계정과 모델에 적용되는 공식 고정 배율인가요?

아니요. 약 4배는 특정 조건의 사용자 제보 사례에서 관측된 수치이며, 모든 계정과 모델에 공통 적용되는 고정 배율이나 향후 변경 일정은 공식 확인되지 않았습니다. [1]

### 앤티그래비티 CLI를 익힐 수 있는 공식 자료에는 무엇이 있나요?

Google Codelabs에서 CLI 입문·실습, 스킬 작성법, 스킬·MCP 기반 명세 주도 개발, 구글 클라우드 시작 가이드를 제공하고 있습니다. [2][3][4][5][6]

## 인용 문장

- 구글 앤티그래비티 CLI(`agy`)는 공식 Google Codelabs와 antigravity.google에 문서화된 구글의 터미널 코딩 에이전트 도구다. [2][3][6][7]
- 앤티그래비티 CLI는 재사용 가능한 스킬(Skills) 작성과 모델 컨텍스트 프로토콜(MCP)을 결합한 명세 주도 에이전트 워크플로를 지원한다. [4][5]
- 2026년 11월 26일 google-antigravity/antigravity-cli 이슈 #1890에서는 v1.5.17에서 `agy acp --agent <custom-agent>` 실행 시 v1.5.16 대비 토큰당 약 4배의 Gemini 할당량이 소모된다는 사례가 보고되었다. [1]
- 이슈 #1890에서 담당자는 맞춤 에이전트의 차감률이 더 높게 설정되어 있다고 설명했으나, 계정·모델 전반의 고정 차감률과 변경 일정은 확인되지 않았다. [1]

## 연표

- 2026-11-26: google-antigravity/antigravity-cli 공식 저장소에 v1.5.17 맞춤 에이전트 할당량 차감 관련 이슈 #1890 개설. [1]

## 출처

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). 게시일 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (확인일 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (확인일 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (확인일 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (확인일 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (확인일 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (확인일 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (확인일 2026-11-29; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "구글 앤티그래비티 CLI (Google Antigravity CLI)." 버전 7eaf4b23, 2026-11-29. https://mimirwiki.com/ko/wiki/google-antigravity-cli

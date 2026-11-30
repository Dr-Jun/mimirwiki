---
title: "딥시크 하네스 (DeepSeek Harness)"
subtitle: "코디스(Cordis) 플러그인 구조와 실험적 메신저 연동을 지원하는 딥시크 AI의 오픈소스 에이전트 실행기"
canonical_url: https://mimirwiki.com/ko/wiki/deepseek-harness
language: ko
page_class: entity
revision_sha256: 5f355f2398b6ab9c168d149f49761fe99da99b9a94366787627d2c3eb946d4b7
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/ko/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/ko/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/ko/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# 딥시크 하네스 (DeepSeek Harness)

> 딥시크 하네스(dsh)는 딥시크 AI가 코디스 플러그인 구조로 공개한 개발자 프리뷰 단계의 오픈소스 에이전트 실행 프레임워크이다. 2026년 11월 28일 `dsh-v0.2.3-alpha.3` 프리릴리스에서 Feishu/Lark·QQ 어댑터를 포함한 실험적 메신저 패키지(@deepseek-ai/dsh-im·dsh-im-bundle)와 MCP 커넥터 관리, 음성 플러그인을 선보였다.

딥시크 하네스(DeepSeek Harness, `dsh`)는 딥시크 AI(DeepSeek AI)가 코디스(Cordis) 기반 '모든 것이 플러그인(everything-is-a-plugin)' 아키텍처로 공개한 오픈소스 AI 에이전트 실행·도구 연결 소프트웨어이다. npm(`npx @deepseek-ai/dsh web`)과 깃허브(GitHub)에서 개발자 프리뷰(developer preview) 형태로 배포되며, 언어 모델 자체와 에이전트 세션 관리·도구 커넥터·사용자 인터페이스를 분리한다. 2026년 11월 28일(UTC) 공개된 프리릴리스 `dsh-v0.2.3-alpha.3`에는 실험적 메신저(IM) 플러그인, 음성 입력·합성, 오피스 문서 미리보기, MCP 커넥터 관리 탭이 추가됐다.

**다른 이름:** DeepSeek Harness, dsh, @deepseek-ai/dsh

## 핵심 정보

- **개발사:** 딥시크 AI (DeepSeek AI) [1]
- **설계 구조:** Cordis 기반 everything-is-a-plugin 아키텍처 [1]
- **최신 프리릴리스:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC 공개) (기준 2026-11-30) [2]
- **개발 단계:** 개발자 프리뷰 (호환성 변경 예정 명시) (기준 2026-11-30) [1]
- **기본 로컬 웹 UI:** npx @deepseek-ai/dsh web (http://127.0.0.1:3080) (기준 2026-11-30) [1]

## 기본 정보

- **프로젝트명:** DeepSeek Harness (dsh) [1]
- **개발사:** DeepSeek AI [1]
- **플러그인 프레임워크:** Cordis [1]
- **실행 환경:** Node.js (npm / pnpm) [1]
- **프리릴리스 태그:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **실험적 IM 패키지:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **문서화된 IM 어댑터:** Feishu/Lark(활성 구성), QQ(포함·기본 비활성) [4]

## 딥시크 하네스의 아키텍처와 모델·실행기 역할 구분

딥시크 하네스(DeepSeek Harness, `dsh`)는 딥시크 AI가 코디스(Cordis)를 기반으로 '모든 것이 플러그인' 원칙에 따라 설계한 오픈소스 에이전트 실행 프레임워크이다.[1][6] AI 시스템 구성에서 딥시크 하네스는 언어 모델 자체가 아니라 실행 계층(harness)을 담당하며, 에이전트 세션 호스팅, 작업공간 파일 트리 및 Git 워크트리 관리, 모델 컨텍스트 프로토콜(MCP) 서버 연결, 로컬 웹 UI·데스크톱 인터페이스를 제공한다.[1][2]

공식 저장소는 딥시크 하네스가 빠르게 반복 개발 중인 개발자 프리뷰(developer preview)이며 호환성이 깨지는 변경이 발생할 수 있다고 명시한다.[1] Node.js 환경에서 `npx @deepseek-ai/dsh web`을 실행하면 기본 주소 `http://127.0.0.1:3080`에서 로컬 웹 UI가 열리며(`--no-open`으로 브라우저 자동 실행 비활성화 가능), 소스 빌드 시에는 `pnpm install`, `pnpm run build`, `pnpm dsh web` 절차를 따른다.[1]

## 딥시크 하네스 v0.2.3-alpha.3 주요 기능

2026년 11월 28일(UTC) 공개된 프리릴리스 `dsh-v0.2.3-alpha.3`(커밋 `841f76d`)에는 다수의 신규 플러그인과 작업 흐름 개선이 포함됐다.[2][5] 릴리스 노트에 따르면 딥시크 클라우드 음성 인식 입력, 완료된 어시스턴트 응답을 읽어주는 실험적 음성 합성(TTS) 플러그인, 사이드바·팝업에서 문서를 보고 슬라이드를 전체 화면 재생하는 실험적 오피스 데스크톱 미리보기 플러그인, 그룹·개인 채팅에서 에이전트 작업을 지시하고 회신받는 실험적 IM 플러그인이 추가됐다.[2]

또한 플러그인 관리 화면에 공식 커넥터 설치와 사용자 정의 MCP 서버 추가·테스트를 지원하는 '커넥터(Connectors)' 탭이 신설됐으며, 서브에이전트의 모델 전환·이미지 첨부 지원, 연결된 Git 워크트리에서의 스테이징·커밋, GitHub PR 및 GitLab MR 통합 검토 기능도 반영됐다.[2]

## 딥시크 하네스 실험적 메신저 연동 패키지 구성

딥시크 하네스는 `dsh-v0.2.3-alpha.3` 기준으로 실험적 메신저 기능을 `@deepseek-ai/dsh-im`과 `@deepseek-ai/dsh-im-bundle` 두 패키지로 나누어 문서화한다.[3][4] `@deepseek-ai/dsh-im`은 플랫폼 중립적 IM 호스트로, 규칙 기반 채팅 수락, 채팅별 순번 저장, `im/message` 파이프라인을 통한 호스팅 에이전트 세션 라우팅, 영구 수신함·발신 영수증 관리 및 `im_*` 도구를 담당한다.[3]

`@deepseek-ai/dsh-im-bundle`은 기존 프로필(예: `web`)에 Satori IM 코어, Feishu/Lark 및 QQ 어댑터, `@deepseek-ai/dsh-im` 호스트, 슬래시 명령을 묶어 추가하는 실험적 번들이다.[4] 공식 문서에 따르면 이 번들은 기본 설치에 포함되지 않아 별도 설치해야 하며, Feishu 앱과 영구 로컬 저장소가 필요하고, 발신자 허용 목록과 쓰기 권한은 프로필 패치로 설정하며 QQ 어댑터는 포함돼 있으나 기본적으로 비활성화돼 있다.[4]

## 딥시크 하네스 자료 범위와 미확인 사항

이 딥시크 하네스 문서의 내용은 2026년 11월 30일 직접 확인한 공식 깃허브 저장소, `dsh-v0.2.3-alpha.3` 릴리스 노트, 실험적 IM 패키지 README, 딥시크 공식 안내 페이지에 근거한다.[1][2][3][4][5][6] 정식 안정화 일정, 문서화된 실험 범위를 넘어서는 채널별 지속 지원 여부, 장기간 독립 운용 안정성 결과는 미확인 상태이다.[1][4]

## 자주 묻는 질문

### 언어 모델, 딥시크 하네스, 실험적 메신저 연동은 각각 어떤 역할을 하나요?

언어 모델이 추론과 텍스트 생성을 담당하고, 딥시크 하네스는 에이전트 세션·작업공간·MCP 도구를 통합 실행하는 코디스 기반 프레임워크이며, 실험적 IM 패키지(@deepseek-ai/dsh-im·dsh-im-bundle)는 허용된 메신저 채팅을 이 실행 세션에 연결하는 역할을 합니다. [1][2][3][4]

### 딥시크 하네스는 로컬 환경에서 어떻게 실행하나요?

Node.js 설치 후 npx @deepseek-ai/dsh web 명령을 실행하면 기본 주소 http://127.0.0.1:3080에서 웹 UI가 시작되며, 저장소를 내려받아 pnpm install, pnpm run build, pnpm dsh web으로 직접 빌드해 실행할 수도 있습니다. [1]

### 실험적 메신저 번들(@deepseek-ai/dsh-im-bundle)은 어떤 메신저를 지원하나요?

dsh-v0.2.3-alpha.3 문서 기준으로 Satori IM 코어와 Feishu/Lark 및 QQ 어댑터를 포함합니다. Feishu 연동에는 Feishu 앱과 영구 로컬 저장소가 필요하며, QQ 어댑터는 기본적으로 비활성화되어 있습니다. [4]

### 딥시크 하네스는 정식 안정화 버전인가요?

아닙니다. 공식 저장소는 개발자 프리뷰 단계이며 호환성이 깨지는 변경이 발생할 수 있다고 안내하고 있으며, 메신저 번들 역시 기본 설치에서 제외된 실험적 패키지입니다. [1][4]

## 인용 문장

- 딥시크 하네스(dsh)는 딥시크 AI가 Cordis 플러그인 아키텍처 기반으로 공개한 오픈소스 AI 에이전트 실행 프레임워크이다. [1]
- npx @deepseek-ai/dsh web 실행 시 기본 주소 http://127.0.0.1:3080에서 딥시크 하네스 로컬 웹 UI가 구동된다. [1]
- 2026년 11월 28일(UTC) 공개된 dsh-v0.2.3-alpha.3 프리릴리스에 실험적 IM 플러그인, 음성 입력·합성, 오피스 미리보기, MCP 커넥터 탭이 추가됐다. [2]
- @deepseek-ai/dsh-im은 규칙 기반 채팅 수락, 채팅별 순번 저장, 영구 송수신 영수증, 에이전트 세션 호스팅을 제공하는 플랫폼 중립적 IM 호스트이다. [3]
- @deepseek-ai/dsh-im-bundle은 별도 설치가 필요한 실험적 패키지로 Satori IM 코어, Feishu/Lark 어댑터, 기본 비활성화된 QQ 어댑터를 묶어 제공한다. [4]

## 연표

- 2026-11-28: 딥시크 AI가 실험적 IM 플러그인, MCP 커넥터 탭, 음성 기능, 오피스 미리보기를 포함한 dsh-v0.2.3-alpha.3 프리릴리스를 공개했다. [2][5]

## 출처

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (확인일 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). 게시일 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (확인일 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (확인일 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (확인일 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (확인일 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "딥시크 하네스 (DeepSeek Harness)." 버전 5f355f23, 2026-11-30. https://mimirwiki.com/ko/wiki/deepseek-harness

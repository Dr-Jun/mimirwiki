---
title: "파이댄틱 팍스 (Pydantic Pax)"
subtitle: "2026년 11월 25일 파이댄틱 팀이 베타 Pydantic AI Harness SDK 위에 공개한 플러그인 중심 터미널 코딩 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/pydantic-pax
language: ko
page_class: entity
revision_sha256: ecf70446ea7931a7bb83d3496f0e53a7d92e3cb335b53e8d7acb9a657d84db53
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/ko/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/ko/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/ko/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# 파이댄틱 팍스 (Pydantic Pax)

> 파이댄틱 팍스(Pydantic Pax)는 2026년 11월 25일 공개된 베타 Pydantic AI Harness SDK 기반의 공식 터미널 코딩 에이전트다. 파일·셸 작업공간을 다루는 Coder 번들과 샌드박스, MCP, Logfire 추적을 모듈형 플러그인으로 조합하며 사용자 정의 에이전트 로딩과 모델 전환을 지원한다.

파이댄틱 팍스(Pydantic Pax, 패키지명 pydantic-ai-pax)는 파이댄틱(Pydantic) 개발팀이 2026년 11월 25일 베타로 공개한 에이전트 인프라 라이브러리 Pydantic AI Harness SDK(pydantic-ai-harness) 위에 구축한 공식 터미널 코딩 에이전트다. 모든 주요 기능을 플러그인으로 다루는 터미널 사용자 인터페이스(TUI) 구조로 설계되어, 로컬 코드베이스 편집·검색·셸 실행을 담당하는 기본 'Coder' 역량 번들과 샌드박스, 모델 컨텍스트 프로토콜(MCP), 로그파이어(Logfire) 추적을 `/plugins` 메뉴에서 동적으로 켜고 끌 수 있다. 또한 `--agent` 옵션으로 사용자 정의 Pydantic AI 에이전트를 그대로 불러오고 대화 도중 모델 공급자를 전환할 수 있다.

**다른 이름:** Pydantic Pax, pydantic-ai-pax, Pydantic AI Harness

## 핵심 정보

- **공개일 및 SDK 단계:** 2026년 11월 25일 공개 (기반 Pydantic AI Harness SDK 베타) (기준 2026-11-25) [1]
- **아키텍처 및 역량 라이브러리:** 100개 이상의 조합형 역량을 제공하는 pydantic-ai-harness 기반 플러그인 우선 TUI (기준 2026-11-25) [3]
- **작업공간 및 플러그인 구성:** Coder(파일·검색·셸), 로컬·클라우드 샌드박스(E2B·Modal), MCP, Logfire를 /plugins에서 제어 (기준 2026-11-25) [2]
- **실행 요구사항:** Python 3.11 이상 (uvx pydantic-ai-pax 또는 uv tool install pydantic-ai-pax) (기준 2026-11-28) [7]

## 기본 정보

- **개발 주체:** Pydantic 개발팀 [1]
- **최초 공개일:** 2026년 11월 25일 (Harness SDK 베타 동시 공개) [1]
- **주요 패키지:** pydantic-ai-pax(터미널 앱), pydantic-ai-harness(SDK) [5]
- **실행 환경:** Python 3.11 이상 [7]
- **확장 방식:** /plugins 모듈 전환 및 --agent 플래그로 사용자 정의 에이전트 로드 [2]
- **연동 샌드박스·추적:** 로컬·클라우드 샌드박스(E2B·Modal), MCP 서버, Pydantic Logfire [3]

## 실행 환경의 작업공간 및 플러그인 구성이 어떻게 동작하나

팍스(Pax)는 고정된 단일 코딩 루프를 하드코딩하는 대신, 파일·셸 도구, 메모리, 하위 에이전트, 가드레일, 모델 폴백 및 E2B·Modal 같은 로컬·클라우드 샌드박스 등 100개 이상의 독립 역량(capability)을 제공하는 Pydantic AI Harness SDK 위에 터미널 인터페이스를 얹었다.[1][3][4] 코딩 에이전트 자체와 외부 연동은 모두 `/plugins` 메뉴에서 실행 중 켜고 끌 수 있는 플러그인으로 구성된다.[2][6][7]

| 구성 계층 | 핵심 요소 | 동작 방식 |
| --- | --- | --- |
| 기본 코딩 작업공간 | Coder 역량 번들 | 로컬 저장소의 파일 편집, grep 검색, 셸 실행, 컨텍스트 관리 기능 제공[4] |
| 플러그인 체계 (`/plugins`) | Coder, 샌드박스, MCP 연동, Logfire 추적 | 실행 중 동적으로 활성·비활성 전환 가능(Coder를 끄면 일반 채팅 클라이언트로 동작)[2][7] |
| 사용자 정의 에이전트 | `--agent` 플래그 (`module:agent`) | 기본 코딩 에이전트 대신 사용자가 작성한 Pydantic AI 에이전트를 터미널 UI에 직접 로드[1][2] |

## 모델 전환과 세션 관리 기능

Pydantic AI 프레임워크와 직결되어 지원되는 모든 모델 공급자를 사용할 수 있으며, 대화 도중 모델을 교체하거나 호출 한도 도달 시 폴백 계정을 연결할 수 있다.[2] 대화 세션은 자동 저장되어 재개, 백그라운드 분기(fork), 프롬프트 되감기가 가능하며 Claude Code나 Codex 등 다른 도구의 세션 가져오기 기능도 제공한다.[2]

## uv 설치 방법과 macOS 명령어 주의사항

팍스는 Python 3.11 이상 환경에서 `uvx pydantic-ai-pax`로 별도 설치 없이 바로 실행하거나 `uv tool install pydantic-ai-pax`로 전역 설치할 수 있다.[5][7] 다만 macOS에는 기존 시스템 아카이브 유틸리티인 `/bin/pax`가 기본 포함되어 있으므로 macOS 환경에서는 `pydantic-ai-pax` 명령을 직접 호출하거나 PATH 우선순위를 확인해야 한다.[7]

## 2026년 11월 기준 미확인 사항

2026년 11월 28일 기준 기반이 되는 Pydantic AI Harness SDK가 베타 단계이므로 정식 출시 시점의 API 호환성 변경 여부와 실제 대규모 코드베이스에서의 독립 작업 정확도 벤치마크는 아직 확인되지 않았다.[1][6]

## 자주 묻는 질문

### 파이댄틱 팍스의 작업공간과 플러그인은 어떻게 동작하나요?

Pydantic AI Harness SDK 위에서 기본 Coder(파일 편집·검색·셸), 로컬·클라우드 샌드박스(E2B·Modal), MCP 서버, Logfire 추적을 모두 모듈형 플러그인으로 다루며 `/plugins` 메뉴에서 실행 중 켜고 끌 수 있습니다. [2][3][4][7]

### 개발자가 직접 만든 Pydantic AI 에이전트도 팍스에서 쓸 수 있나요?

네. `--agent my_module:agent` 옵션을 전달하면 기본 코딩 에이전트 대신 사용자 정의 Pydantic AI 에이전트를 팍스 터미널 화면에 바로 불러와 실행할 수 있습니다. [1][2]

### Pax와 Pydantic AI Harness는 어떤 관계인가요?

Pydantic AI Harness(`pydantic-ai-harness`)는 100개 이상의 에이전트 구성 요소를 제공하는 베타 SDK이고, Pax(`pydantic-ai-pax`)는 이 SDK 위에 만들어진 공식 터미널 코딩 에이전트입니다. [1][3][5]

### 팍스를 설치하거나 실행하려면 어떻게 해야 하나요?

Python 3.11 이상과 `uv` 환경에서 `uvx pydantic-ai-pax`로 바로 실행하거나 `uv tool install pydantic-ai-pax`로 설치합니다(macOS에서는 `/bin/pax`와의 충돌을 피하기 위해 `pydantic-ai-pax` 사용 권장). [7]

## 인용 문장

- 2026년 11월 25일 파이댄틱 팀은 베타 Pydantic AI Harness SDK(`pydantic-ai-harness`) 기반의 터미널 코딩 에이전트 Pax(`pydantic-ai-pax`)를 공개했다. [1][5][6]
- Pydantic AI Harness는 Coder 번들, 메모리, 하위 에이전트, 가드레일, E2B·Modal 샌드박스 등 100개 이상의 모듈형 역량을 제공한다. [3][4]
- Pax는 Coder·샌드박스·MCP·Logfire를 `/plugins` 메뉴로 제어하고 `--agent` 옵션으로 사용자 정의 Pydantic AI 에이전트 로딩을 지원한다. [1][2][7]
- 2026년 11월 28일 기준 베타 SDK의 정식 호환성과 독립 실측 작업 정확도는 확인되지 않았다. [1][6]

## 연표

- 2026-11-25: 파이댄틱 팀, 터미널 코딩 에이전트 Pax(`pydantic-ai-pax`)와 베타 Pydantic AI Harness SDK 공개. [1][6]

## 출처

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. 게시일 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (확인일 2026-11-28; tier 3: official site)
2. Pax 공식 문서. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (확인일 2026-11-28; tier 3: official site)
3. Pydantic AI Harness 공식 문서. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (확인일 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (확인일 2026-11-28; tier 3: official site)
5. pydantic-ai-harness 패키지. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (확인일 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. 게시일 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (확인일 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. 게시일 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (확인일 2026-11-28; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "파이댄틱 팍스 (Pydantic Pax)." 버전 ecf70446, 2026-11-28. https://mimirwiki.com/ko/wiki/pydantic-pax

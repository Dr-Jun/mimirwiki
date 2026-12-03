---
title: "오픈AI 코덱스 (OpenAI Codex)"
subtitle: "로컬과 클라우드 실행 환경을 아우르는 오픈AI의 소프트웨어 개발 에이전트 제품군"
canonical_url: https://mimirwiki.com/ko/wiki/openai-codex
language: ko
page_class: entity
revision_sha256: ce120ff2f19aa4bbd12f51935bf582ac7eead4b60f5c7e58b3c66350ca552b84
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/openai-codex.md
  txt: https://mimirwiki.com/ko/wiki/openai-codex.txt
  json: https://mimirwiki.com/ko/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/ko/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# 오픈AI 코덱스 (OpenAI Codex)

> 오픈AI 코덱스(OpenAI Codex)는 Codex CLI, ChatGPT 데스크톱 앱, IDE, 원격 Codex Cloud를 아우르는 오픈AI의 소프트웨어 개발 에이전트 제품군이다. 2025년 5월 공개되고 10월 정식 출시되었으며, 격리된 클라우드 작업공간에서 코드 수정·테스트와 내장 브라우저·데스크톱 패널 기반 앱 동작 확인을 지원한다.

오픈AI 코덱스(OpenAI Codex)는 오픈AI(OpenAI)가 개발한 소프트웨어 엔지니어링 AI 에이전트 제품군으로, 로컬 에디터·터미널과 원격 클라우드 작업공간에서 코드베이스를 읽고 수정하며 테스트 실행과 풀 리퀘스트(pull request) 제안을 수행한다. 2025년 5월 16일 codex-1 기반 클라우드 연구 프리뷰로 처음 공개된 뒤 2025년 10월 6일 Slack 연동·Codex SDK·관리자 도구를 포함해 정식 출시(GA)되었다. 원격 실행 기능인 코덱스 클라우드(Codex Cloud)는 재사용 가능한 게시 환경과 저장소 체크아웃을 제공하며, 내장 브라우저 사용(Browser Use) 및 컴퓨터 사용(Computer Use) 기능으로 클라우드에서 실행 중인 웹·데스크톱 앱을 직접 검증할 수 있다. 2026년 12월 기준 요금제와 워크스페이스 설정에 따라 GPT-6.2 Astra·GPT-6.2 Sol과 GPT-6.1·GPT-6 계열 모델을 지원한다.

**다른 이름:** OpenAI Codex, 코덱스, Codex Cloud, Codex CLI

## 핵심 정보

- **연구 프리뷰 공개:** 2025-05-16 [1]
- **정식 출시(GA):** 2025-10-06 [2]
- **주력 지원 모델:** GPT-6.2 Astra·Sol(CLI 0.166.0 이상) (기준 2026-12-03) [7]
- **GPT-6.1 Sol 기본 컨텍스트:** 500,000 토큰 (기준 2026-12-03) [7]
- **클라우드 앱 검증:** 내장 Browser Use·Desktop 패널·비공개 HTTP 미리보기 (기준 2026-12-03) [5]

## 기본 정보

- **개발사:** 오픈AI (OpenAI) [1]
- **제품 분류:** AI 소프트웨어 엔지니어링 에이전트 [1]
- **제공 경로:** Codex CLI, ChatGPT 데스크톱 앱, Codex Cloud(웹·데스크톱·모바일), Slack, SDK (기준 2026-12-03) [2]
- **지원 저장소:** GitHub·GitLab(저장소 없는 기본 환경 지원) (기준 2026-12-03) [3]
- **지원 모델:** GPT-6.2 Astra·Sol, GPT-6.1 Sol·Terra, GPT-6 Sol·Luna (기준 2026-12-03) [7]
- **CLI 설치 명령:** npm i -g @openai/codex [2]
- **기업 보안 제어:** Admin Console Agent Security 및 requirements.toml (기준 2026-12-03) [5]

## 오픈AI 코덱스 출시 연혁과 정식 제공

오픈AI 코덱스(OpenAI Codex)는 [오픈AI](https://mimirwiki.com/ko/wiki/openai)가 2025년 5월 16일 [ChatGPT](https://mimirwiki.com/ko/wiki/chatgpt) 내 클라우드 기반 소프트웨어 엔지니어링 에이전트 연구 프리뷰로 처음 공개했다.[1] 초기 버전은 소프트웨어 개발에 최적화해 강화학습한 OpenAI o3 파생 모델 `codex-1`로 구동되었으며, Pro·Business·Enterprise 사용자에게 먼저 제공된 뒤 2025년 6월 3일 ChatGPT Plus 지원과 선택적 작업 인터넷 접근 기능이 추가되었다.[1]

2025년 10월 6일 오픈AI는 에디터, 터미널(`@openai/codex`), 클라우드를 하나의 ChatGPT 계정으로 연결하는 코덱스 정식 출시(GA)를 발표했다.[2] 정식 출시에는 팀 채널이나 스레드에서 작업을 위임하는 Slack 연동, 자체 워크플로에 CLI 에이전트를 통합하는 Codex SDK, 환경 제어·모니터링·분석 대시보드 등 기업 관리자 도구가 포함되었다.[2]

## 오픈AI 코덱스 로컬 편집과 코덱스 클라우드 비교

오픈AI 코덱스는 개발자의 기기에서 직접 코드를 다루는 로컬 워크플로(Codex CLI·ChatGPT 데스크톱 앱)와 격리된 원격 작업공간에서 작업을 수행하는 **코덱스 클라우드(Codex Cloud)**로 구분된다.[3][7] 코덱스 클라우드의 각 작업은 독립된 작업공간을 가지며 사용자 컴퓨터가 절전 상태여도 원격에서 계속 진행되므로 웹·데스크톱·모바일에서 결과를 검토하고 이어갈 수 있다.[3]

코덱스 클라우드는 저장소 없이 기본 환경으로 작업을 시작하거나, 연결된 GitHub·GitLab 저장소를 의존성·도구·환경 변수·허용 HTTPS 서비스용 네트워크 시크릿이 저장된 재사용 게시 환경으로 불러와 실행할 수 있다.[3][4] 작업 완료 후에는 터미널 로그와 변경 파일 차이를 근거로 제시해 수정 요청, 커밋, 풀 리퀘스트 생성을 지원한다.[1][3]

| 구분 | 로컬 코덱스(CLI·데스크톱 앱) | 코덱스 클라우드(원격 작업공간) |
| --- | --- | --- |
| 실행 위치 | 사용자 로컬 컴퓨터 | 작업별 격리된 원격 클라우드 작업공간 |
| 작업 연속성 | 로컬 기기 활성 상태 필요 | 로컬 컴퓨터 절전 중에도 계속 실행 |
| 환경 재사용 | 로컬 파일시스템과 설치 도구 사용 | 상태 저장·네트워크 시크릿 포함 게시 환경 재사용 |
| 앱 동작 검증 | 로컬 브라우저 및 개발자 도구 | 클라우드 Browser Use, Desktop 패널, 비공개 HTTP 미리보기 |

## 오픈AI 코덱스 클라우드 브라우저·데스크톱 앱 검증 기능

오픈AI 코덱스 클라우드는 별도의 Playwright 설치 없이 클라우드 컴퓨터 안에서 내장 **Browser Use**와 **Computer Use** 도구를 실행할 수 있다.[5] 예를 들어 코덱스가 클라우드 컴퓨터의 `http://localhost:3000`에서 앱을 실행하고 페이지를 열어 설정을 변경한 뒤 새로고침으로 상태 유지 여부를 직접 점검할 수 있다.[5] 2026년 12월 1일 오픈AI 개발자 커뮤니티에서도 코덱스 클라우드의 브라우저·데스크톱 검증 기능이 공식 소개되었다.[6]

작업 측면 패널에 **Desktop**이 표시되면 사용자는 코덱스의 브라우저·앱 조작 화면을 실시간으로 확인하고, **Take over**를 눌러 마우스와 키보드를 직접 제어한 뒤 **Return control**로 제어권을 돌려줄 수 있다.[5] 앱 화면만 본인 브라우저로 확인하려면 비공개 HTTP 미리보기를 사용할 수 있으며, 반복 회귀 테스트용 Playwright 실행도 지원된다.[5] Enterprise 워크스페이스에서는 Browser Use와 Computer Use가 전역 Agent Security 정책을 상속하며, 관리자가 **Admin Console** > **Agent Security** > **Codex Cloud**의 `requirements.toml`로 실행 요건을 맞춤 설정할 수 있다.[5]

## 오픈AI 코덱스 지원 모델, ChatGPT Work 연계 및 미확인 범위

오픈AI 코덱스는 ChatGPT Work와 동일한 사용량 구조를 따르면서 소프트웨어 개발과 기술 업무에 특화되어 있다.[7] 2026년 12월 3일 기준 OpenAI 도움말에 따르면 사용자는 요금제와 워크스페이스 설정에 따라 코덱스 모델 선택기에서 [GPT-6.2](https://mimirwiki.com/ko/wiki/gpt-6-2) Astra(복합 코딩·서비스 간 버그 추적용)와 GPT-6.2 Sol(텍스트·이미지·도구용)을 선택할 수 있으며, Codex CLI에서 두 모델을 쓰려면 버전 `0.166.0` 이상이 필요하다.[7]

또한 GPT-6.1 Sol(기본 500,000토큰 컨텍스트 창, 구독 기본 한도 내 장문 추가 과금 없음), GPT-6.1 Terra, GPT-6 Sol, GPT-6 Luna도 환경에 따라 제공된다.[7] ChatGPT 데스크톱 앱에서는 ChatGPT Voice로 코덱스와 실시간 음성 상호작용이 가능하며, [챗GPT 닷츠](https://mimirwiki.com/ko/wiki/chatgpt-dots)가 코딩 작업을 코덱스 스레드로 위임할 수도 있다.[7] 2026년 12월 3일 기준으로 계정별 세부 기능 적용 범위, 업데이트 완료 시점, 개별 앱 테스트 정확도는 확인되지 않았다.[5][7]

## 자주 묻는 질문

### 로컬 오픈AI 코덱스와 코덱스 클라우드는 어떻게 다른가요?

로컬 코덱스는 Codex CLI나 데스크톱 앱을 통해 개발자 컴퓨터에서 실행되며, 코덱스 클라우드는 작업별 격리 원격 환경에서 실행되어 로컬 PC가 꺼져 있어도 작업을 이어가고 재사용 환경을 공유할 수 있습니다. [3][7]

### 코덱스 클라우드에서 웹 앱을 직접 띄워 테스트할 수 있나요?

네. 클라우드 컴퓨터에 내장된 Browser Use와 Computer Use로 localhost 앱을 실행해 화면을 검증할 수 있으며, Desktop 패널에서 직접 제어권을 넘겨받거나 비공개 HTTP 미리보기로 확인할 수 있습니다. [5][6]

### 2026년 12월 기준 오픈AI 코덱스에서 어떤 모델을 쓸 수 있나요?

요금제와 워크스페이스 설정에 따라 GPT-6.2 Astra, GPT-6.2 Sol(CLI 0.166.0 이상 필요), 기본 500,000토큰 컨텍스트의 GPT-6.1 Sol, GPT-6.1 Terra, GPT-6 Sol, GPT-6 Luna를 사용할 수 있습니다. [7]

### 기업 관리자는 코덱스 클라우드의 브라우저·데스크톱 기능을 어떻게 통제하나요?

Enterprise 워크스페이스에서는 전역 Agent Security 정책이 상속되며, Admin Console의 Agent Security > Codex Cloud 메뉴에서 requirements.toml로 실행 요건을 조정할 수 있습니다. [5]

## 인용 문장

- 오픈AI는 2025년 5월 16일 코덱스 클라우드 연구 프리뷰를 공개하고 2025년 10월 6일 정식 출시(GA)를 발표했다. [1][2]
- 코덱스 클라우드는 GitHub·GitLab 저장소, 재사용 게시 환경, 네트워크 시크릿을 지원하는 작업별 격리 원격 작업공간을 제공한다. [3][4]
- 코덱스 클라우드는 Playwright 별도 설치 없이 내장 Browser Use·Computer Use와 수동 제어(Take over)가 가능한 Desktop 패널을 지원한다. [5]
- 2026년 12월 기준 오픈AI 코덱스는 GPT-6.2 Astra·Sol(CLI 0.166.0 이상)과 500,000토큰 기본 컨텍스트의 GPT-6.1 Sol을 지원한다. [7]
- Enterprise 워크스페이스에서는 Admin Console의 Agent Security와 requirements.toml을 통해 코덱스 클라우드 브라우저·데스크톱 실행 정책을 관리한다. [5]

## 연표

- 2025-05-16: 오픈AI가 codex-1 기반 클라우드 소프트웨어 엔지니어링 에이전트 코덱스 연구 프리뷰를 공개했다. [1]
- 2025-06-03: 오픈AI가 코덱스를 ChatGPT Plus 사용자로 확대하고 클라우드 작업 인터넷 접근 옵션을 추가했다. [1]
- 2025-10-06: 오픈AI가 Slack 연동, Codex SDK, 관리자 분석 도구를 포함해 코덱스 정식 출시를 발표했다. [2]
- 2026-12-01: 오픈AI 공식 커뮤니티가 코덱스 클라우드의 내장 브라우저·데스크톱 검증 기능을 공지했다. [5][6]

## 출처

1. Introducing Codex | OpenAI. OpenAI. 게시일 2025-05-16. https://openai.com/index/introducing-codex/ (확인일 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. 게시일 2025-10-06. https://openai.com/index/codex-now-generally-available/ (확인일 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (확인일 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (확인일 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (확인일 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. 게시일 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (확인일 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (확인일 2026-12-03; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "오픈AI 코덱스 (OpenAI Codex)." 버전 ce120ff2, 2026-12-03. https://mimirwiki.com/ko/wiki/openai-codex

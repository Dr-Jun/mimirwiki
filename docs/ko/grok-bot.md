---
title: "그록 봇"
subtitle: "Slack·Teams 등 업무용 앱과 연동해 스킬과 루틴으로 개인·팀 작업을 수행하는 AI 에이전트 제품"
canonical_url: https://mimirwiki.com/ko/wiki/grok-bot
language: ko
page_class: entity
revision_sha256: 23bcb5f30b03dacbef115b0d81aee54063ce6ad7b29799536f95ce675a43ca96
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/grok-bot.md
  txt: https://mimirwiki.com/ko/wiki/grok-bot.txt
  json: https://mimirwiki.com/ko/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/ko/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# 그록 봇

> 2026년 11월 30일 공개된 그록 봇 1.4.0 버전에는 앱에서 특정 신호가 발생할 때 정해진 작업을 즉시 시작하는 이벤트 트리거(event trigger)와 조건 필터가 추가됐다. 12월 1일에는 1.6.0 업데이트가 이어졌으며 외신은 초기 10% 사용자부터 순차 적용이 확대 중이라고 보도했다. 공식 문서는 Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, 웹훅(webhook) 등의 트리거를 지원하되 Slack 다이렉트 메시지(DM)는 즉시 트리거 대상이 아니어서 주기 확인으로 처리된다고 명시한다. 전 계정 적용 완료 시점과 요금제별 제공 범위는 미확인 상태다.

그록 봇(Grok Bot, GrokBot)은 슬랙(Slack), 마이크로소프트 팀즈(Microsoft Teams), 지메일(Gmail), 깃허브(GitHub) 등 업무 앱과 연결해 클라우드 컴퓨터, 스킬(skill), 루틴(routine)으로 개인과 팀 업무를 수행하는 AI 에이전트 제품이다.

**다른 이름:** Grok Bot, GrokBot

## 핵심 정보

- **제품 유형:** 개인·팀 업무용 AI 에이전트 [1]
- **핵심 업데이트:** 1.4.0 (2026-11-30) 이벤트 트리거·필터 도입 [2]
- **최신 확인 버전:** 1.6.0 (2026년 12월 1일) [2]
- **지원 트리거 앱:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, 웹훅 [3]
- **주요 제한 사항:** Slack DM은 즉시 트리거 미지원(주기 확인 적용) [3]

## 기본 정보

- **제품명:** 그록 봇 (Grok Bot, GrokBot) [1]
- **분류:** 업무용 AI 에이전트 / 워크플로 자동화 [1]
- **주요 접점:** 채팅, 음성 통화·메모, Slack, Microsoft Teams [5]
- **실행 구조:** 봇별 클라우드 컴퓨터, 스킬·루틴, MCP/API 연동 [5]
- **트리거 도입 버전:** 1.4.0 (2026년 11월 30일) [2]
- **후속 버전:** 1.6.0 (2026년 12월 1일) [2]
- **연동 트리거:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, 봇 이메일, 웹훅 [3]
- **배포 현황:** 순차 적용 보도(초기 10% 시작 후 확대 중) [7]

## 그록 봇 개요 및 업무용 에이전트 구조

그록 봇은 슬랙, 마이크로소프트 팀즈, 구글 드라이브, 구글 캘린더, 지메일, 노션(Notion) 등 일상 업무 도구에 연결해 팀원처럼 협업하는 AI 에이전트 제품이다. 공식 문서에 따르면 각 봇은 자체 클라우드 컴퓨터에 접근해 웹사이트와 사내 앱을 직접 조작하며, MCP와 API 기반 사용자 지정 도구를 지원하고 여러 봇이 채널 안에서 서로 업무를 넘기며 병렬로 작업할 수 있다.[1][5]

사용자는 채팅과 음성 통화·음성 메모로 봇에 지시할 수 있으며 Google Meet, Zoom, Teams 회의에 초대해 후속 조치를 맡길 수도 있다. 공급사는 2026년 11월 16일 사례 글에서 SpaceXSI 회계 팀이 계정 개설(Provisioning), 청구(Billing), 청구 지원(Billing Support), 입금 처리(Cash Applications), 수금(Collections) 5개 팀 봇을 배치해 사람 판단이나 승인이 필요한 단계만 개입하도록 운영한 사례를 소개했다.[1][6]

## 그록 봇 스킬, 루틴 및 시연 학습 기능

그록 봇의 반복 업무 자동화는 스킬(skill)과 루틴(routine) 두 가지 요소로 구성된다. 스킬은 작업 절차, 필수 입력과 접근 권한, 검증 기준, 출력 형식, 승인 필요 조건을 묶어 저장한 문서화된 지침으로, 개인 봇 전체가 공유하거나 설명을 붙여 팀 단위로 게시할 수 있다.[4]

루틴은 채팅 요청이나 저장된 절차를 일정 또는 특정 이벤트에 맞춰 자동 실행하는 작업 단위다. 텍스트로 모든 단계를 적는 대신 브라우저 작업을 직접 보여 주어 봇이 절차를 기억하게 하는 Teach a task 기능도 제공한다.[1][4]

## 그록 봇 1.4.0 이벤트 트리거 도입과 기술적 제한

공식 변경 기록에 따르면 2026년 11월 30일 배포된 그록 봇 1.4.0은 이벤트 트리거와 조건 필터, 그리고 한도 내 자동 결제 권한을 추가했다. 예를 들어 매 15분마다 받은편지함을 확인하는 주기 점검 방식 대신 특정 고객 이메일이나 풀 리퀘스트, 경보가 도착하는 순간 루틴을 시작할 수 있어 응답이 빨라지고 빈 점검에 쓰이는 사용량을 줄일 수 있다.[2][7]

공식 트리거 문서는 Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, 봇 전용 이메일 주소, 웹훅을 즉시 실행 트리거로 안내하며 일정(schedule)과 앱·웹페이지 감시(watch)도 함께 지원한다. 다만 트리거는 설정 이후 새로 발생한 활동에만 반응하고, Gmail이나 앱 감시 트리거는 한 루틴의 유일한 트리거여야 하며, Slack 트리거는 다이렉트 메시지(DM)를 감지하지 못해 DM은 주기 확인으로 처리된다. 이어 12월 1일 나온 1.6.0 버전에서는 Gmail 트리거가 메일을 읽지 못할 때 연결 안내나 감시·일정 전환을 제시하는 보완 기능이 추가됐다.[2][3]

## 그록 봇 순차 적용 현황 및 미확인 사항

2026년 12월 1일 테슬라노스(TeslaNorth) 보도에 따르면 SpaceX Super Intelligence는 그록 봇 1.4.0 이벤트 트리거를 초기 10% 사용자부터 순차 적용하기 시작했으며, 에릭 자카리아손(Eric Zakariasson)은 적용 범위가 빠르게 확대 중이고 사용자가 봇에게 기존 루틴 갱신을 요청할 수 있다고 설명했다.[7]

2026년 12월 2일 기준 전체 계정에 대한 적용 완료 시점과 요금제별 이벤트 트리거 제공 범위는 공식 확인되지 않았다. 또한 외부 커뮤니티에서 공유된 GrokBot과 OpenBot 간 작업·스킬 수동 이전 경험담은 개별 사용자 사례에 해당하며, 양 제품 간 완전한 호환성이나 공식 자동 이전 지원을 입증하지는 않는다.[7]

## 자주 묻는 질문

### 그록 봇 1.4.0에서 가장 크게 바뀐 기능은 무엇인가요?

2026년 11월 30일 발표된 1.4.0에서는 연결된 앱에 새 이벤트가 들어올 때 루틴을 즉시 실행하는 이벤트 트리거와 조건 필터, 그리고 설정 한도 내 자동 결제 권한이 추가됐습니다. [2]

### 그록 봇의 이벤트 트리거는 어떤 서비스를 지원하나요?

공식 문서 기준으로 Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, 봇 전용 이메일, 웹훅을 지원하며 일정 실행과 앱·웹페이지 감시 기능도 제공합니다. [3]

### Slack 다이렉트 메시지가 오면 그록 봇 루틴이 즉시 실행되나요?

아니요. 공식 트리거 문서에 따르면 Slack 트리거는 다이렉트 메시지(DM)를 감지하지 못하므로, DM 확인이 필요한 경우 주기적 간격 점검 방식으로 동작합니다. [3]

### 이벤트 트리거 기능은 모든 사용자에게 이미 적용됐나요?

2026년 12월 1일 외신 보도 기준 초기 10% 사용자부터 순차 적용이 확대되는 단계였으며, 전 계정 적용 완료 시점과 요금제별 제공 범위는 공식 확인되지 않았습니다. [7]

## 인용 문장

- 그록 봇은 Slack, Teams, Google Drive, Gmail, Notion 등과 연동되며 각 봇이 클라우드 컴퓨터와 MCP·API 도구를 활용할 수 있다. [1][5]
- 2026년 11월 30일 그록 봇 1.4.0에서 이벤트 트리거와 필터가 추가되어 주기 점검 대신 이벤트 발생 시 루틴을 즉시 실행할 수 있게 됐다. [2][7]
- 공식 문서는 Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, 봇 이메일, 웹훅 트리거를 명시하며 Slack DM은 즉시 트리거가 불가능하다고 안내한다. [3]
- 그록 봇은 재사용 지침을 개인·팀 공유 스킬로 저장하고 자동 실행 작업을 루틴으로 관리한다. [4]
- 2026년 11월 16일 사례 글은 SpaceXSI에서 5개 팀 봇이 계정 개설·청구·지원·입금·수금 회계 업무를 승인 절차와 함께 수행한 사례를 소개했다. [6]
- 2026년 12월 1일 1.6.0 버전은 Gmail 트리거 오류 대응을 추가했고, 외신은 1.4.0 이벤트 트리거가 초기 10%부터 순차 확대 중이라고 보도했다. [2][7]

## 연표

- 2026-11-16: 그록이 SpaceXSI 회계 팀에서 5개 팀 봇을 운영한 업무 자동화 사례를 공개한다. [6]
- 2026-11-30: 그록 봇 1.4.0이 이벤트 기반 루틴 트리거, 조건 필터, 루틴 결제 권한 기능을 포함해 배포된다. [2]
- 2026-12-01: 그록 봇 1.6.0이 Gmail 트리거 예외 처리와 음성 통화 개선을 담아 배포되며 이벤트 트리거 순차 적용 확대가 보도된다. [2][7]

## 출처

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (확인일 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. 게시일 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (확인일 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (확인일 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (확인일 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (확인일 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. 게시일 2026-11-16. https://grok.com/news/grok-bot-accounting (확인일 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. 게시일 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (확인일 2026-12-02; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "그록 봇." 버전 23bcb5f3, 2026-12-02. https://mimirwiki.com/ko/wiki/grok-bot

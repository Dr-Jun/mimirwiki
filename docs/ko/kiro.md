---
title: "키로"
subtitle: "IDE·VS Code·CLI·웹·모바일과 팀 공유 작업공간(Shared Kiro Crew)을 아우르는 AWS의 에이전트형 AI 개발 도구 제품군"
canonical_url: https://mimirwiki.com/ko/wiki/kiro
language: ko
page_class: entity
revision_sha256: ba5352834523a7adbc76f38bb63e9954e0e9143b97be4b71569bcd96b2d76b2b
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/kiro.md
  txt: https://mimirwiki.com/ko/wiki/kiro.txt
  json: https://mimirwiki.com/ko/wiki/kiro.json
  jsonld: https://mimirwiki.com/ko/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# 키로

> 키로(Kiro)는 IDE, VS Code, CLI, 웹, 모바일, 키로 크루로 구성된 AWS의 AI 개발 도구 제품군이다. 2026년 11월 30일~12월 1일 팀 공유 작업공간과 작성자 기록을 지원하는 Shared Kiro Crew, 기기 간 기억 동기화, KGL 코드형 정책과 OpenTelemetry 지표를 결합한 기업 관리 기능이 정식 공개되었다.

키로(Kiro)는 아마존웹서비스(AWS)가 제공하는 에이전트형 AI 소프트웨어 개발 도구 제품군으로, 독립형 키로 IDE, 비주얼 스튜디오 코드(VS Code) 네이티브 확장, 명령줄 인터페이스(CLI), 키로 웹, iOS·안드로이드 앱, 지속형 에이전트 작업공간인 키로 크루(Kiro Crew)를 포괄한다. 명세 기반 개발(spec-driven development), 스티어링 파일(steering files), 모델 컨텍스트 프로토콜(MCP) 연동, 워크플로, 기기 간 기억(memory) 동기화를 결합해 AI 에이전트가 세션을 넘나들며 코드를 계획·구현·테스트하도록 지원한다. AWS는 2026년 11월 30일~12월 1일 AWS re:Invent에서 팀 공유 작업공간인 Shared Kiro Crew(0.14.0), 계정 단위 기억 동기화, KGL(Kiro Governance Language)과 오픈텔레메트리(OpenTelemetry) 관측을 포함한 기업 관리(enterprise management) 정식 출시를 발표했다.

**다른 이름:** Kiro, AWS Kiro, Kiro Crew

## 핵심 정보

- **개발사:** 아마존웹서비스(AWS) [1]
- **지원 클라이언트:** Kiro IDE, VS Code 확장, CLI, 웹, iOS, 안드로이드, Kiro Crew (기준 2026-12-01) [1]
- **Shared Kiro Crew:** 2026년 11월 30일~12월 1일 0.14.0 공개(Crew API 키 연동) (기준 2026-12-01) [2]
- **기업 거버넌스:** 2026년 12월 1일 정식 출시(KGL 정책 언어, OpenTelemetry 지표) (기준 2026-12-01) [3]
- **VS Code 확장:** 2026년 11월 20일 macOS·Windows·Linux 정식 출시 [6]

## 기본 정보

- **개발사:** 아마존웹서비스(AWS) [1]
- **분류:** 에이전트형 AI 소프트웨어 개발 환경 [1]
- **주요 구성:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, 모바일, Kiro Crew [1]
- **프로젝트 설정 공유:** 공통 .kiro 폴더(명세, 스티어링 파일, 스킬, 훅, MCP) [6]
- **정책 언어:** Kiro Governance Language(KGL) [3]
- **관측 기능:** OpenTelemetry 지표 및 실시간 이벤트(VPC 지원) [3]

## 키로 제품군 구성과 VS Code 확장

**키로**(Kiro)는 빠른 대화형 수정(vibe 세션)과 요구사항·설계·작업 목록을 체계적으로 연결하는 명세 기반 개발(spec 세션)을 모두 지원하는 AWS의 AI 개발 도구이다.[1][6] AWS는 2026년 한 해 동안 Kiro IDE, Kiro CLI, Kiro Web, iOS·안드로이드용 앱, 지속형 개발 작업공간인 Kiro Crew와 함께 코드 리뷰·이슈 분류 같은 장기 업무를 맡는 Kiro 봇(bots)을 선보였다.[1]

2026년 11월 20일에는 macOS, Windows, Linux용 **Kiro for VS Code** 네이티브 확장이 VS Code 마켓플레이스와 Open VSX에 정식 출시되었으며, 기존 요금제 변경 없이 모든 Kiro 플랜에서 사용할 수 있다.[6] Kiro for VS Code는 Kiro IDE와 동일한 `.kiro` 프로젝트 폴더를 읽어 명세, 스티어링 파일, 스킬, 훅, 파워, MCP 서버 설정을 편집기 간 양방향으로 공유한다.[6]

## 키로 크루 팀 공유 작업공간(Shared Kiro Crew)

AWS는 2026년 11월 30일~12월 1일 **Shared Kiro Crew**(Kiro Crew 0.14.0)를 공개해, 개인용 지속 작업공간이던 Kiro Crew를 팀 전체가 함께 쓰는 환경으로 확장했다.[1][2][5] 공유 크루에서는 팀원 모두가 동일한 기억, 스킬, 일정, 웹훅, 연결된 도구와 권한, 추론 예산을 공유하며, 개인 업무용 에이전트 대화는 별도로 분리되어 유지된다.[2]

공유 크루는 고객이 선택한 장비에서 구동되며 AWS 콘솔에서 발급한 Crew API 키로 고유 신원을 부여받아 개인 사용자가 아닌 크루 자체의 좌석(seat) 단위로 과금된다.[5] 공유 크루에서 이루어진 모든 작업 요청, 수정, 승인에는 해당 팀원의 기록이 남고, AWS 콘솔에서 크루 상태, 마지막 하트비트, 연결된 인원 수를 확인할 수 있다.[2][5]

## 키로 계정 단위 기억(Memory) 동기화

2026년 10월 Kiro IDE와 CLI에 로컬 기억 기능을 도입한 데 이어, AWS는 2026년 11월 30일~12월 1일 계정 단위 **키로** 기억 동기화를 출시했다.[4][5] 스티어링 파일이 개발자가 직접 작성·관리하는 명시적 규칙이라면, 기억(memory)은 작업 과정에서 학습된 선호도, 저장소 명령어, 수정 이력을 저장한다.[4][6]

계정 동기화를 켜면(CLI 3.8.0 로컬 V3 세션 및 Kiro IDE 지원) 한 기기에서 학습된 기억이 다른 PC, Kiro Web, iOS·안드로이드 앱, Kiro Crew로 이어지며, Kiro Web에서 유형·범위별 검색, 가져오기·내보내기, 삭제가 가능하다.[4][5] IAM Identity Center나 외부 ID 공급자로 관리되는 프로필에서는 관리자가 먼저 동기화를 허용해야 한다.[5]

## 키로 기업 관리(Enterprise Management), KGL과 관측 기능

AWS는 2026년 12월 1일 **키로 기업 관리**(Kiro enterprise management) 기능을 정식 출시했다.[3] 신규 고객에게는 기본 제공되며 기존 고객은 Kiro 콘솔에서 선택 활성화할 수 있다.[3] 이 기능은 프로필·그룹·사용자 단위의 세밀한 제어, 선언형 정책 언어인 **KGL**(Kiro Governance Language)과 API 기반 코드형 정책(policy as code), VPC를 지원하는 **오픈텔레메트리**(OpenTelemetry) 지표 및 실시간 이벤트 관측의 세 축으로 구성된다.[3]

관리자는 AI 모델 선택, 승인된 MCP 레지스트리·도구, 웹 검색·조회, 셸 명령, 파일 읽기·쓰기, 스티어링 파일 배포, 서브에이전트, 기억, 클라우드 세션, 샌드박스 요건, API 키 생성, 기기 코드 로그인, 프롬프트 로깅, 비용 한도에 대해 허용·차단·개발자 확인 요청 정책을 설정할 수 있다.[3]

## 키로 자료 범위와 미확인 사항

이 문서의 **키로** 기능, 버전, 출시 일정은 2026년 12월 1일 직접 확인한 AWS 뉴스 블로그와 Kiro 공식 블로그·변경 이력을 근거로 작성되었다.[1][2][3][4][5][6] 기업별 실제 도입 범위, 독립적인 생산성 효과 검증 결과, Shared Kiro Crew의 세부 등급별 좌석 가격은 2026년 12월 1일 기준 확인되지 않았다.[2][5]

## 자주 묻는 질문

### 개인 코딩 도구에서 팀 공유 작업공간(Shared Kiro Crew)으로 옮기면 지식·권한·사용량은 어떻게 관리되나요?

Shared Kiro Crew에서는 팀원들이 하나의 작업공간에서 기억, 스킬, 일정, 웹훅, 연결 도구와 권한, 추론 예산을 공유하되 개인 에이전트 세션은 분리 유지됩니다. 각 크루는 AWS 콘솔에서 발급한 Crew API 키와 자체 좌석 과금 단위를 가지며, 모든 작업 지시·수정·승인은 실행한 팀원 기준으로 기록됩니다. [2][5]

### 키로 기업 관리(enterprise management)는 어떤 방식으로 조직 정책을 적용하나요?

2026년 12월 1일 정식 출시된 기업 관리 기능은 Kiro Governance Language(KGL)와 API를 통해 프로필·그룹·사용자 단위로 모델, MCP 서버, 셸 명령, 파일 접근, 기억, 비용 한도에 대한 허용·차단·승인 정책을 코드로 관리하며 OpenTelemetry 지표와 실시간 이벤트로 사용량과 비용을 관측합니다. [3]

### 키로의 스티어링 파일과 기억(memory)은 어떻게 다른가요?

스티어링 파일은 개발자가 직접 적어 유지하는 명시적 규칙이고, 기억(memory)은 작업 중 발생한 수정 사항과 저장소 관례를 에이전트가 학습해 보관하는 정보입니다. 2026년 11월 30일~12월 1일 업데이트로 기억을 Kiro IDE, CLI, 웹, 모바일, Kiro Crew 간에 동기화할 수 있게 되었습니다. [4][5]

### 같은 팀 안에서 Kiro IDE와 VS Code를 섞어 쓸 수 있나요?

네. 2026년 11월 20일 정식 출시된 Kiro for VS Code는 Kiro IDE와 같은 .kiro 폴더를 읽으므로 명세, 스티어링 파일, 스킬, 훅, 파워, MCP 서버 설정을 수정 없이 양방향으로 공유할 수 있습니다. [6]

## 인용 문장

- AWS는 2026년 11월 20일 macOS·Windows·Linux용 Kiro for VS Code를 정식 출시했으며, Kiro IDE와 동일한 .kiro 폴더를 공유한다. [6]
- Shared Kiro Crew(0.14.0)는 팀이 하나의 지속형 작업공간에서 기억·스킬·도구·추론 예산을 공유하게 하며 모든 요청·수정·승인을 작성자별로 기록한다. [2][5]
- Shared Kiro Crew는 AWS 콘솔에서 발급한 Crew API 키로 연결되며 개인 사용자 좌석과 별도의 크루 좌석 단위로 과금된다. [5]
- 계정 단위 Kiro 기억 동기화는 Kiro IDE, CLI(3.8.0), Kiro Web, iOS·안드로이드 앱, Kiro Crew를 연결하며, IAM Identity Center나 외부 ID 공급자 프로필은 관리자의 사전 허용이 필요하다. [4][5]
- 키로 기업 관리는 2026년 12월 1일 정식 출시되었으며 KGL 코드형 정책, 프로필·그룹·사용자 단위 제어, OpenTelemetry 관측 기능을 제공한다. [3]
- 2026년 12월 1일 기준 키로 기업 관리는 신규 고객에게 기본 적용되고 기존 고객은 콘솔에서 선택 활성화할 수 있다. [3]

## 연표

- 2026-10-01: AWS가 Kiro IDE와 Kiro CLI에 로컬 기억(memory) 기능을 도입했다. [4]
- 2026-11-20: AWS가 VS Code 마켓플레이스와 Open VSX를 통해 Kiro for VS Code를 정식 출시했다. [6]
- 2026-11-30: AWS re:Invent에서 Shared Kiro Crew(0.14.0), Kiro CLI 3.8.0 기억 동기화, Kiro Web 기억 관리 기능이 공개되었다. [1][5]
- 2026-12-01: Kiro가 Shared Kiro Crew, 기기 간 기억 동기화, KGL과 OpenTelemetry 기반 기업 관리 정식 출시를 상세 발표했다. [2][3][4]

## 출처

1. AWS builds new paths from idea to app for developers. AWS News Blog. 게시일 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (확인일 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). 게시일 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (확인일 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). 게시일 2026-12-01. https://kiro.dev/blog/enterprise-management/ (확인일 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). 게시일 2026-12-01. https://kiro.dev/blog/memory/ (확인일 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). 게시일 2026-11-30. https://kiro.dev/changelog/ (확인일 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). 게시일 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (확인일 2026-12-01; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "키로." 버전 ba535283, 2026-12-01. https://mimirwiki.com/ko/wiki/kiro

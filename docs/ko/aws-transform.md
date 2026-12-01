---
title: "AWS 트랜스폼"
subtitle: "레거시 애플리케이션 이전, 메인프레임·윈도우 현대화, 코드 저장소 기술 부채의 지속적 개선을 지원하는 AWS 서비스"
canonical_url: https://mimirwiki.com/ko/wiki/aws-transform
language: ko
page_class: entity
revision_sha256: 35aa4fe2a348575e0c8c9888a5a4894b66d22f8b019c58be6d8772b350317a57
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/aws-transform.md
  txt: https://mimirwiki.com/ko/wiki/aws-transform.txt
  json: https://mimirwiki.com/ko/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/ko/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS 트랜스폼

> AWS 트랜스폼은 레거시 클라우드 이전, 메인프레임·윈도우 현대화, GitHub·GitLab·Bitbucket 코드 저장소의 지속적 기술 부채 개선을 자동화하는 AWS 서비스이다. 지속적 현대화는 2026년 8월 3일 정식 출시되었고, 11월 re:Invent 업데이트로 애플리케이션 중심 이전, AWS Health 연동, 메인프레임 빌드 에이전트(프리뷰), 11월 30일 EBS Adaptive Volumes(gp3a·io2a) 지원이 추가되었다.

AWS 트랜스폼(AWS Transform)은 아마존웹서비스(AWS)가 제공하는 에이전트형 클라우드 이전 및 소프트웨어 현대화 서비스로, 데이터센터 워크로드 이전, 메인프레임·윈도우 애플리케이션 현대화, 코드 저장소의 지속적 기술 부채 분석·개선을 지원한다. 2026년 6월 15일 프리뷰로 공개된 지속적 현대화(continuous modernization) 기능은 2026년 8월 3일 지원 리전 전체에서 정식 출시(GA)되어 GitHub·GitLab·Bitbucket 저장소와 연동된다. 2026년 11월 AWS re:Invent 전후에는 전 주기 애플리케이션 중심 이전, OAuth 연동 및 AWS Health 수명주기 이벤트 연결, 모델 컨텍스트 프로토콜(MCP) 호환 메인프레임 현대화 빌드 에이전트(프리뷰), 이전 테스트·전환 인스턴스용 Amazon EBS Adaptive Volumes 지원이 추가되었다.

**다른 이름:** AWS Transform, AWS Transform 지속적 현대화

## 핵심 정보

- **제공사:** 아마존웹서비스(AWS) [5]
- **지속적 현대화:** 2026년 6월 15일 프리뷰, 8월 3일 정식 출시(GA) [5]
- **지원 코드 저장소:** GitHub, GitLab, Bitbucket(OAuth 연동 지원) (기준 2026-12-01) [1]
- **11월 29일 업데이트:** 메인프레임 현대화 빌드 에이전트 프리뷰(MCP 호환) (기준 2026-12-01) [2]
- **11월 30일 업데이트:** 이전 테스트·전환 인스턴스용 EBS Adaptive Volumes(gp3a·io2a) (기준 2026-12-01) [2]

## 기본 정보

- **개발사:** 아마존웹서비스(AWS) [5]
- **서비스 분류:** 클라우드 이전 및 지속적 코드 현대화 [6]
- **주요 대상:** 데이터센터 이전, 메인프레임, 윈도우, 기업 코드베이스 [6]
- **연동 저장소:** GitHub 조직, GitLab 그룹, Bitbucket 작업공간 [5]
- **사용 경로:** 웹 앱, CLI, Kiro Power, MCP 호환 코딩 에이전트 [2]
- **보안·운영 연동:** AWS Security Agent, AWS Health 계획 수명주기 이벤트(PLE) [1]

## AWS 트랜스폼 지속적 현대화 기능

**AWS 트랜스폼**은 2026년 6월 15일 지속적 현대화(continuous modernization) 프리뷰를 발표한 데 이어 2026년 8월 3일 지원 AWS 리전 전체에서 정식 제공을 시작했다.[5][6] 팀은 GitHub 조직, GitLab 그룹, Bitbucket 작업공간을 연결해 수시 또는 정기 일정으로 기술 부채, 보안 취약점(AWS Security Agent 연동), 에이전트 준비도, 현대화 준비도 및 사용자 지정 기준을 분석할 수 있다.[5][6]

개선 방안이 있는 항목에 대해 **AWS 트랜스폼**은 고객의 AWS 계정 내부에서 분석과 코드 수정을 실행한 뒤 검증된 변경 사항을 담은 풀 리퀘스트(PR) 또는 머지 리퀘스트(MR)를 생성해 사람 검토를 거치도록 한다.[5] 2026년 11월 19일 re:Invent 사전 발표에서는 OAuth 기반 간편 온보딩과 실행 역할 자동 생성, 저장소당 단일 PR 통합, 사용자 정의 변환 스킬(transformation definitions), AWS Lambda 런타임 지원 종료 같은 **AWS Health** 계획 수명주기 이벤트(PLE)와 영향 코드의 직접 연동이 추가되었다.[1]

## AWS 트랜스폼 애플리케이션 중심 이전과 메인프레임 빌드 에이전트

2026년 11월 19일 AWS는 **AWS 트랜스폼**에 전 주기 애플리케이션 중심 이전(application-centric migration)을 확장했다.[4] 개별 서버 단위가 아니라 탐색 자료를 바탕으로 애플리케이션 경계와 의존성을 식별하고, 계획·이전·검증·추적 전 과정을 비즈니스 애플리케이션 관점으로 묶어 관리할 수 있게 한다.[4]

2026년 11월 29일에는 **AWS Transform for mainframe**에 현대화 빌드 에이전트(modernization build agent) 프리뷰가 지원 리전에서 추가 비용 없이 도입되었다.[2] 승인된 요구사항과 아키텍트 검토를 거친 구조를 바탕으로 단일 업무 기능부터 전체 애플리케이션까지 자동 생성해 코드와 요구사항 충족 보고서를 Amazon S3에 전달하며, AWS Transform 웹 앱뿐 아니라 Kiro, Claude Code, OpenAI Codex, Cursor 등 모델 컨텍스트 프로토콜(MCP)을 지원하는 코딩 에이전트에서 실행할 수 있다.[2]

## AWS 트랜스폼 Amazon EBS Adaptive Volumes 지원

2026년 11월 30일 **AWS 트랜스폼** 공식 변경 이력에 따르면, 이전(migrations) 기능에 테스트 및 전환(cutover) 인스턴스용 **Amazon EBS Adaptive Volumes** 지원이 추가되었다.[2][3] 시작 템플릿에서 범용 SSD Adaptive(`gp3a`) 또는 프로비저닝 IOPS SSD Adaptive(`io2a`) 볼륨 유형을 선택하면 사전 할당량이 아니라 실제 사용 스토리지 기준으로 과금할 수 있다.[2]

IT Pro의 re:Invent 2026 보도는 이러한 업데이트를 AWS가 기업 워크로드 현대화 성숙도를 강조하는 흐름의 일환으로 전했다.[7]

## AWS 트랜스폼 자료 범위와 미확인 사항

이 문서의 **AWS 트랜스폼** 기능과 출시 일정은 2026년 12월 1일 직접 확인한 AWS DevOps 블로그, AWS What's New 공지, AWS Transform 사용자 가이드 변경 이력·문서 이력, IT Pro 보도를 근거로 작성되었다.[1][2][3][4][5][6][7] 신규 기능의 고객별 실제 성과, 독립적인 비용 절감 검증 결과, 메인프레임 빌드 에이전트 프리뷰의 정식 출시(GA) 일정은 2026년 12월 1일 기준 확인되지 않았다.[2]

## 자주 묻는 질문

### AWS 트랜스폼은 이전, 코드 변환, 지속적 기술 부채 관리를 어디까지 자동화하나요?

저장소 전반의 기술 부채·보안·현대화 준비도를 수시 또는 정기 분석해 고객 AWS 계정 안에서 검증된 수정 풀 리퀘스트를 자동 생성합니다. 또한 서버를 비즈니스 애플리케이션 단위로 묶어 이전 전 주기를 관리하며, 메인프레임 프리뷰에서는 승인된 요구사항을 바탕으로 코드와 충족 보고서를 자동 빌드합니다. [1][2][4][5]

### AWS 트랜스폼 지속적 현대화 기능은 언제 정식 출시되었나요?

2026년 6월 15일 프리뷰로 처음 공개되었고, 2026년 8월 3일 AWS Transform을 지원하는 모든 AWS 리전에서 정식 출시(GA)되었습니다. [5][6]

### 2026년 11월 29일과 30일에는 어떤 기능이 추가되었나요?

11월 29일에는 MCP 호환 코딩 에이전트와 연동되는 메인프레임 현대화 빌드 에이전트 프리뷰가 추가되었고, 11월 30일에는 이전 테스트·전환 인스턴스용 Amazon EBS Adaptive Volumes(gp3a·io2a) 지원이 변경 이력에 반영되었습니다. [2]

### 어떤 코드 저장소와 개발 도구에서 AWS 트랜스폼을 사용할 수 있나요?

GitHub, GitLab, Bitbucket 저장소를 OAuth로 연결할 수 있으며, AWS Transform 웹 앱, CLI, Kiro Power 및 MCP를 지원하는 외부 코딩 에이전트를 통해 작업을 실행할 수 있습니다. [1][2][5]

## 인용 문장

- AWS는 2026년 6월 15일 AWS 트랜스폼의 지속적 현대화 기능을 프리뷰로 공개했고, 2026년 8월 3일 정식 출시했다. [5][6]
- AWS 트랜스폼 지속적 현대화는 OAuth로 GitHub·GitLab·Bitbucket에 연결해 고객 AWS 계정 내에서 검증된 수정 풀·머지 리퀘스트를 생성한다. [1][5]
- 2026년 11월 19일 AWS 트랜스폼은 전 주기 애플리케이션 중심 이전과 AWS Health 계획 수명주기 이벤트(PLE) 직접 연동을 추가했다. [1][4]
- 2026년 11월 29일 AWS Transform for mainframe은 추가 비용 없이 코드와 요구사항 충족 보고서를 Amazon S3에 출력하는 현대화 빌드 에이전트 프리뷰를 도입했다. [2]
- AWS 트랜스폼 메인프레임 빌드 에이전트는 웹 앱, Kiro, Claude Code, OpenAI Codex, Cursor 등 MCP 호환 코딩 에이전트에서 시작할 수 있다. [2]
- 2026년 11월 30일 AWS Transform for migrations는 테스트 및 전환 인스턴스 시작 템플릿에 Amazon EBS Adaptive Volumes(gp3a·io2a) 지원을 추가했다. [2]

## 연표

- 2026-06-15: AWS가 자율적 기술 부채 탐지·개선을 위한 AWS 트랜스폼 지속적 현대화 프리뷰를 발표했다. [6]
- 2026-08-03: AWS 트랜스폼 지속적 현대화 기능이 지원 AWS 리전에서 정식 출시되었다. [5]
- 2026-11-19: AWS가 애플리케이션 중심 이전, OAuth 저장소 연결, 사용자 정의 스킬, AWS Health 수명주기 이벤트 연동을 발표했다. [1][4]
- 2026-11-29: AWS Transform for mainframe이 MCP 호환 코딩 에이전트를 지원하는 현대화 빌드 에이전트 프리뷰를 공개했다. [2]
- 2026-11-30: AWS Transform for migrations가 테스트 및 전환 인스턴스용 Amazon EBS Adaptive Volumes(gp3a·io2a) 지원을 추가했다. [2]

## 출처

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. 게시일 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (확인일 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. 게시일 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (확인일 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. 게시일 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (확인일 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. 게시일 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (확인일 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. 게시일 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (확인일 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. 게시일 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (확인일 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. 게시일 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (확인일 2026-12-01; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "AWS 트랜스폼." 버전 35aa4fe2, 2026-12-01. https://mimirwiki.com/ko/wiki/aws-transform

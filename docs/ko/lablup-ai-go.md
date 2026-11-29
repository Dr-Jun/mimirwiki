---
title: "래블업 에이아이고 (Lablup AI:GO)"
subtitle: "외부 클라우드 없이 개인 PC에서 오픈웨이트 AI 모델과 샌드박스 기반 코워크(Cowork) 에이전트를 실행하는 래블업의 로컬 데스크톱 앱"
canonical_url: https://mimirwiki.com/ko/wiki/lablup-ai-go
language: ko
page_class: entity
revision_sha256: f7443d5b835f70ac0702e923a819f69a512560e206b42c06245e85bd84c7d813
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/ko/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/ko/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/ko/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# 래블업 에이아이고 (Lablup AI:GO)

> 래블업 에이아이고(AI:GO)는 외부 클라우드 없이 개인 PC에서 오픈웨이트 AI 모델과 에이전트를 실행하는 로컬 데스크톱 앱이다. 2026년 11월 27일 출시된 AI:GO 2.0은 MXC 샌드박스로 보호되는 지정 폴더 작업 기능 '코워크(Cowork)'와 다중 에이전트 '스쿼드(Squad)'를 지원한다.

래블업 에이아이고(Lablup AI:GO)는 한국 AI 인프라 소프트웨어 기업 래블업(Lablup)이 개발한 로컬 데스크톱 애플리케이션으로, 외부 클라우드 서버에 의존하지 않고 개인 PC에서 오픈웨이트 언어·비전·이미지·음성 AI 모델과 실행형 에이전트를 직접 구동한다. 2026년 1월 CES 2026에서 'Backend.AI:GO'로 처음 공개된 뒤 2026년 11월 27일 'AI:GO 2.0'으로 정식 출시되었으며, 지정 폴더 내 파일을 직접 읽고 수정하는 '코워크(Cowork)'와 다중 에이전트 협업 기능 '스쿼드(Squad)'를 탑재했다. 로컬 실행 보안을 위해 마이크로소프트 실행 컨테이너(MXC) 기반 OS 수준 샌드박스를 기본 통합했으며, 개인·팀용 무료 버전과 기업·연구기관용 'AI:GO Enterprise'로 제공된다.

**다른 이름:** Lablup AI:GO, AI:GO 2.0, Backend.AI:GO

## 핵심 정보

- **AI:GO 2.0 출시일:** 2026년 11월 27일 (CES 2026 공개 'Backend.AI:GO' 정식 후속) (기준 2026-11-27) [1]
- **로컬 지원 모델:** 젬마(Gemma)·큐원(Qwen)·GPT-OSS 등 오픈웨이트 언어·비전·이미지·음성 모델(양자화 지원) (기준 2026-11-27) [1]
- **핵심 에이전트 기능:** 코워크(지정 폴더 파일 직접 읽기·수정) 및 스쿼드(역할별 다중 에이전트 협업) (기준 2026-11-27) [2]
- **보안 격리 구조:** 마이크로소프트 실행 컨테이너(MXC) 기반 OS 수준 샌드박스 기본 탑재 (기준 2026-11-27) [4]

## 기본 정보

- **개발사:** 래블업 (Lablup Inc.) [1]
- **제품 유형:** 온디바이스 로컬 AI 데스크톱 앱 및 에이전트 도구 [1]
- **최신 버전:** AI:GO 2.0 (2026년 11월 27일 출시, 구 Backend.AI:GO) [1]
- **주요 에이전트 기능:** 코워크(Cowork, 지정 폴더 작업), 스쿼드(Squad, 다중 에이전트) [2]
- **보안 샌드박스:** Microsoft Execution Containers (MXC) 기반 OS 수준 격리 [4]
- **에디션 및 이용 조건:** 개인·팀 무료(로그인 불필요) / 기업·기관용 AI:GO Enterprise [6]

## 로컬 실행과 지정 폴더 작업은 어떤 환경에서 가능한가

AI:GO 2.0은 외부 클라우드 API로 파일을 전송하지 않고 사용자 PC 하드웨어에서 오픈웨이트 AI 모델을 직접 실행하며, 메모리 절약을 위한 양자화 모델 구동과 PC 사양별 속도 벤치마크를 지원한다.[1][3][5] 공식 Cowork 매뉴얼과 발표 자료에 따르면 지정 폴더 내 파일 자동화 작업은 운영체제(OS) 수준의 샌드박스 안에서 격리 실행된다.[2][4]

| 기능 | 실행 환경 | 보안 및 권한 경계 |
| --- | --- | --- |
| 로컬 오픈웨이트 모델 구동 | 개인 PC에서 젬마·큐원·GPT-OSS 및 비전·이미지·음성 모델 오프라인 실행 | 로그인·클라우드 계정 없이 로컬 데이터 유지[1][5] |
| 코워크(Cowork, 지정 폴더 에이전트) | 채팅창에 지정한 작업 폴더 내부 파일을 직접 읽어 대량 정리·코드 수정·자료 분석 수행 | MXC 샌드박스로 지정 폴더 외 시스템 파일 접근 및 비허가 네트워크 연결 기본 차단[2][4] |
| 스쿼드(Squad, 다중 에이전트) | 역할별 AI 에이전트 팀이 복합 업무를 분담 협업 | 삭제·결제 등 민감한 작업은 매 단계 사용자 승인 요구[3][4] |

## CES 2026 'Backend.AI:GO'에서 AI:GO 2.0으로의 확장

래블업은 2026년 1월 CES 2026에서 온디바이스 AI 솔루션 'Backend.AI:GO'를 처음 공개한 뒤, 2026년 11월 27일 제품명을 'AI:GO'로 정립하며 2.0 버전을 정식 출시했다.[1][7] 2.0 버전은 텍스트 대화, 이미지 생성, 음성 받아쓰기, 실시간 문서 번역에 더해 실행형 파일 작업(코워크)과 다중 에이전트 협업(스쿼드)까지 통합한 것이 특징이다.[3][5]

## 무료 배포 버전과 AI:GO Enterprise

개인 및 팀 사용자는 래블업 공식 웹사이트에서 별도 회원가입이나 로그인 없이 AI:GO 2.0을 무료로 내려받아 사용할 수 있다.[1][6] 기업과 연구기관을 위해서는 조직 보안 정책 배포와 외부 인터넷이 차단된 폐쇄망 운영을 지원하는 상용 에디션 'AI:GO Enterprise'가 함께 제공된다.[1][6]

## 2026년 11월 기준 미확인 사항

2026년 11월 28일 기준 운영체제(OS)·하드웨어·모델 조합별 독립 실측 성능 지표와, 선택적으로 외부 연결 기능을 활성화했을 때의 세부 데이터 처리 흐름은 독립적으로 검증되지 않았다.[1][2]

## 자주 묻는 질문

### 래블업 AI:GO의 로컬 실행과 지정 폴더 작업(코워크)은 어떻게 작동하나요?

외부 클라우드 서버 없이 개인 PC에서 오픈웨이트 AI 모델을 구동하며, 코워크 기능에 작업 폴더를 지정하면 MXC OS 수준 샌드박스 안에서 허가된 폴더 내부 파일만 읽고 수정합니다. [1][2][4]

### 로컬 에이전트가 PC의 다른 파일에 임의로 접근하는 위험은 어떻게 막나요?

마이크로소프트 실행 컨테이너(MXC) 기반 OS 수준 샌드박스가 지정 폴더 외 시스템 파일 접근과 허가되지 않은 네트워크 연결을 기본 차단하며, 삭제·결제 같은 민감 작업은 사용자 승인을 거칩니다. [4]

### AI:GO 2.0은 무료로 이용할 수 있나요?

네. 개인과 팀은 공식 웹사이트에서 로그인 없이 무료로 내려받아 이용할 수 있으며, 조직 정책 관리와 폐쇄망 운영이 필요한 기관에는 상용 'AI:GO Enterprise'가 제공됩니다. [1][6]

### AI:GO 2.0과 기존 Backend.AI:GO는 어떤 관계인가요?

2026년 1월 CES 2026에서 'Backend.AI:GO'로 최초 공개된 온디바이스 AI 솔루션의 정식 후속 버전이 2026년 11월 27일 출시된 AI:GO 2.0입니다. [1][7]

## 인용 문장

- 래블업은 2026년 11월 27일 CES 2026 공개 제품(Backend.AI:GO)의 정식 후속인 로컬 AI 데스크톱 앱 'AI:GO 2.0'을 출시했다. [1][7]
- AI:GO 2.0은 외부 클라우드나 로그인 없이 개인 PC에서 오픈웨이트 언어·비전·이미지·음성 모델을 직접 구동한다. [1][5]
- 지정 폴더 내 파일을 읽고 수정하는 코워크(Cowork)와 다중 에이전트 스쿼드(Squad)를 지원하며 MXC 기반 OS 수준 샌드박스로 격리한다. [2][3][4]
- 개인·팀용 무료 버전과 함께 조직 정책 배포 및 폐쇄망 운영을 지원하는 상용 'AI:GO Enterprise'가 제공된다. [1][6]

## 연표

- 2026-01: 래블업, CES 2026에서 온디바이스 AI 제품 'Backend.AI:GO' 최초 공개. [7]
- 2026-11-27: 래블업, 코워크·스쿼드 및 MXC 샌드박스를 탑재한 'AI:GO 2.0' 정식 출시. [1][3][4]

## 출처

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. 래블업 (Lablup). 게시일 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (확인일 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO 공식 매뉴얼. 래블업 (Backend.AI:GO 문서). https://go.backend.ai/en/manual/cowork/overview/ (확인일 2026-11-28; tier 3: official site)
3. 래블업, 로컬 AI 앱 'AI:GO 2.0' 출시…PC서 에이전트 실행. 전자신문. 게시일 2026-11-27. https://www.etnews.com/20261127000331 (확인일 2026-11-28; tier 2: academic or news)
4. 클라우드 없이 내 PC서 AI 돌린다…래블업, 'AI:GO 2.0' 출시. 지디넷코리아 (ZDNet Korea). 게시일 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (확인일 2026-11-28; tier 2: academic or news)
5. 래블업, 클라우드 없이 개인 PC서 AI 에이전트 실행…'에이아이고 2.0' 출시. 인공지능신문. 게시일 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (확인일 2026-11-28; tier 2: academic or news)
6. 래블업, 클라우드 없는 로컬 AI 데스크톱 앱 AI:GO 2.0 출시. 헬로티 (HelloT). 게시일 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (확인일 2026-11-28; tier 2: academic or news)
7. 래블업, 온디바이스 제품 'Backend.AI:GO' CES서 공개 [CES2026]. 매일경제. 게시일 2026-01. https://www.mk.co.kr/news/business/11923297 (확인일 2026-11-28; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "래블업 에이아이고 (Lablup AI:GO)." 버전 f7443d5b, 2026-11-28. https://mimirwiki.com/ko/wiki/lablup-ai-go

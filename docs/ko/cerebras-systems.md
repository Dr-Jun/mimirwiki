---
title: "세레브라스 시스템즈"
subtitle: "웨이퍼 크기 AI 칩(Wafer-Scale Engine)과 추론 시스템을 개발하는 미국 기업"
canonical_url: https://mimirwiki.com/ko/wiki/cerebras-systems
language: ko
page_class: entity
revision_sha256: f55e4366ee9a1498845ea717bd0f02f79589ff600efd11ab15feb605b2f21147
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/ko/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/ko/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/ko/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# 세레브라스 시스템즈

> 세레브라스 시스템즈(NASDAQ: CBRS)는 웨이퍼 크기 AI 칩(WSE)과 CS-3 시스템을 개발하는 미국 캘리포니아주 서니베일 소재 기업이다. 2026년 12월 1일 엔비디아와 다년 협력을 발표해 엔비디아 GB300 NVL72가 입력 처리를, 세레브라스 CS-3가 토큰 생성을 맡고 엔비디아 다이나모가 이를 조율하는 분리형 추론을 추진한다.

세레브라스 시스템즈(Cerebras Systems, NASDAQ: CBRS)는 미국 캘리포니아주 서니베일에 본사를 두고 웨이퍼 크기 인공지능(AI) 칩인 웨이퍼 스케일 엔진(Wafer-Scale Engine, WSE)과 랙 단위 컴퓨팅 시스템을 개발하는 기업이다. 신경망 학습과 저지연 추론을 지원하며, 입력 처리와 출력 생성을 분리하는 분리형 추론(disaggregated inference) 구성을 제공한다. 2026년 12월 1일 세레브라스 시스템즈와 엔비디아(NVIDIA)는 엔비디아 가속 컴퓨팅 및 다이나모(Dynamo) 소프트웨어를 세레브라스 시스템과 결합하는 다년 협력을 발표했다.

**다른 이름:** Cerebras Systems, Cerebras, CBRS

## 핵심 정보

- **본사:** 미국 캘리포니아주 서니베일 [5]
- **상장 종목코드:** NASDAQ: CBRS (기준 2026-12-01) [1]
- **핵심 프로세서:** 웨이퍼 스케일 엔진(WSE-3) (기준 2026-12-03) [6]
- **엔비디아 협력 발표:** 2026년 12월 1일 (기준 2026-12-01) [1]

## 기본 정보

- **기업명:** 세레브라스 시스템즈(Cerebras Systems) [1]
- **종목코드:** NASDAQ: CBRS (기준 2026-12-01) [1]
- **본사 주소:** 1237 E. Arques Ave, Sunnyvale, CA [5]
- **공동창업자 겸 CTO:** 숀 리(Sean Lie) (기준 2026-12-01) [1]
- **현행 주력 시스템:** CS-3 (WSE-3 탑재) (기준 2026-12-03) [6]
- **2027년 로드맵:** CS-4 및 CS-5 (기준 2026-12-01) [1]
- **클러스터 구성요소:** CS-X, MemoryX, SwarmX [6]
- **협력 소프트웨어:** 엔비디아 다이나모(NVIDIA Dynamo) (기준 2026-12-01) [1]

## 세레브라스 시스템즈의 웨이퍼 스케일 구조와 클러스터 설계

세레브라스 시스템즈는 랙 장착형 CS 시리즈 노드에 탑재되는 웨이퍼 스케일 엔진(WSE) 프로세서를 중심으로 AI 컴퓨팅 클러스터를 구축한다.[6] 공식 개발자 문서에 따르면 CS-3 시스템은 WSE-3 프로세서를 탑재해 새로운 명령어 집합 구조(ISA)와 확장된 단일명령 다중데이터(SIMD) 폭을 도입했으며, 이전 세대인 CS-2 대비 코어 수를 20%, 입출력 대역폭을 30% 늘렸다.[6]

세레브라스 웨이퍼 스케일 클러스터(Wafer-Scale Cluster)는 연산을 담당하는 CS 시리즈 노드에 모델 가중치를 저장·스트리밍하는 MemoryX 기술, 여러 CS 노드를 연결하는 SwarmX 기술, 입력 전처리 서버 및 관리 서버를 결합해 구성한다.[6] 이를 통해 기존 분산 GPU 메모리 분할의 복잡성을 줄이면서 대규모 코어에서 신경망 학습과 추론을 확장한다.[6]

## 세레브라스 시스템즈의 분리형 추론 방식

세레브라스 시스템즈는 2026년 11월 17일 기술 블로그를 통해 AI 모델 추론의 두 단계를 서로 다른 하드웨어에 나누어 맡기는 분리형 추론(disaggregated inference)을 소개했다.[4] AI 추론 요청은 입력 프롬프트를 읽어 중간 상태를 만드는 프리필(prefill) 단계와 출력 토큰을 순차 생성하는 디코드(decode) 단계로 나뉜다.[4]

세레브라스 시스템즈에 따르면 프리필을 GPU에 맡기고 디코드를 세레브라스 시스템에 배치하면 전력 제약이 큰 데이터센터에서 메가와트(MW)당 토큰 처리량을 높이면서도 고속 생성 속도를 유지할 수 있다.[4] 회사는 자사 추론 클라우드(Cerebras Inference Cloud) 운영 환경에서 같은 생성 속도를 유지하며 메가와트당 토큰 처리량을 5배 높였다고 밝혔으며, 실제 속도 향상 폭은 워크로드·구성·시점·모델에 따라 달라질 수 있다고 명시했다.[4][5]

## 세레브라스 시스템즈와 엔비디아의 다년 전략 협력

2026년 12월 1일 세레브라스 시스템즈와 엔비디아는 분리형 추론으로 에이전트형 AI(agentic AI) 추론을 가속하는 다년 전략 협력을 공동 발표했다.[1][2] 엔비디아의 이언 벅(Ian Buck) 부사장도 같은 날 GTC 워싱턴 D.C. 발표에서 엔비디아 다이나모(Dynamo) 소프트웨어가 엔비디아와 세레브라스 시스템 간 추론 작업을 분담한다고 소개했다.[3]

양사가 발표한 초기 구성에서는 엔비디아 GB300 NVL72 랙 시스템이 프롬프트 입력 처리(프리필)를, 세레브라스 CS-3 시스템이 토큰 생성(디코드)을 담당하며 엔비디아 다이나모가 두 단계를 조율하고 상호 연결된 클러스터 내에서 키-값(KV) 상태를 전달한다.[1][2] 세레브라스 공동창업자 겸 최고기술책임자(CTO) 숀 리는 추론 모델이 더 많은 토큰을 생성하고 에이전트가 단계마다 더 긴 문맥을 유지해야 하므로 이기종 분리형 구성이 유리하다고 설명했다.[1]

## 세레브라스 시스템즈의 2027년 로드맵과 미확인 사항

세레브라스 시스템즈와 엔비디아는 2026년 12월 1일 공동 발표에서 결합 솔루션이 2026년 중 세레브라스 클라우드(Cerebras Cloud)에서 제공되며 고객사 데이터센터 배치도 시작됐다고 밝혔다.[1][2] 양사의 2027년 로드맵에는 엔비디아 베라 루빈(Vera Rubin) NVL72와 세레브라스 차세대 CS-4·CS-5 시스템의 결합이 포함되며, 엔비디아 NVLink Fusion과 개방형 NVIDIA MGX 랙 아키텍처 도입도 검토 중이다.[1][2]

2026년 12월 3일 기준 양사 공식 발표에서는 구체적인 고객사 설치 일정, 가격, 고객 적용 범위, 결합 구성에 대한 제3자 독립 성능 검증 결과는 공개되지 않았다.[1][2][5]

## 자주 묻는 질문

### 세레브라스 시스템즈는 어떤 제품을 개발하나요?

웨이퍼 크기 AI 프로세서인 웨이퍼 스케일 엔진(WSE)과 이를 탑재한 CS-3 시스템, 그리고 MemoryX·SwarmX 기반 AI 학습·추론 클러스터를 개발합니다. [6]

### 엔비디아와 협력하는 분리형 추론은 어떤 방식인가요?

AI 추론을 두 단계로 나누어 입력을 먼저 읽는 프리필(prefill)은 엔비디아 GB300 NVL72가, 출력 토큰을 생성하는 디코드(decode)는 세레브라스 CS-3가 맡고 엔비디아 다이나모가 이를 조율하는 방식입니다. [1][4]

### 세레브라스와 엔비디아의 2027년 로드맵에는 무엇이 포함되나요?

엔비디아 베라 루빈 NVL72와 세레브라스 CS-4·CS-5 시스템의 결합이 포함되며, NVLink Fusion과 개방형 NVIDIA MGX 랙 아키텍처 활용도 검토하고 있습니다. [1][2]

### 세레브라스와 엔비디아의 결합 솔루션은 이미 도입되었나요?

2026년 12월 1일 양사는 고객사 데이터센터 배치가 시작됐고 2026년 중 세레브라스 클라우드에서도 제공할 예정이라고 발표했습니다. 다만 상세 설치 일자와 비용은 공개되지 않았습니다. [1][2]

## 인용 문장

- 세레브라스 시스템즈(NASDAQ: CBRS)의 본사는 미국 캘리포니아주 서니베일(1237 E. Arques Ave)에 위치한다. [1][5]
- 세레브라스 CS-3 시스템은 WSE-3 프로세서를 탑재해 CS-2 대비 코어 수를 20%, 입출력 대역폭을 30% 확대했다. [6]
- 세레브라스는 2026년 11월 17일 운영 중인 분리형 추론 구성이 메가와트당 토큰 처리량을 5배 높였다고 밝혔다. [4]
- 2026년 12월 1일 세레브라스 시스템즈와 엔비디아는 GB300 NVL72(프리필), CS-3(디코드), 엔비디아 다이나모를 결합하는 다년 협력을 발표했다. [1][2]
- 양사의 2027년 로드맵에는 엔비디아 베라 루빈 NVL72와 세레브라스 CS-4·CS-5 시스템이 포함된다. [1][2]

## 연표

- 2026-11-17: 세레브라스가 GPU 프리필과 세레브라스 디코드를 결합한 분리형 추론 상용 적용을 블로그에 공개했다. [4]
- 2026-12-01: 세레브라스 시스템즈와 엔비디아가 GB300 NVL72, CS-3, 엔비디아 다이나모 기반 에이전트 추론 다년 협력을 발표했다. [1][2][3]

## 출처

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. 게시일 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (확인일 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. 게시일 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (확인일 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. 게시일 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (확인일 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. 게시일 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (확인일 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (확인일 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (확인일 2026-12-03; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "세레브라스 시스템즈." 버전 f55e4366, 2026-12-03. https://mimirwiki.com/ko/wiki/cerebras-systems

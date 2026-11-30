---
title: "아마존 넵튠 그래프 세션"
subtitle: "AI 에이전트와 간헐적 워크로드를 위해 유휴 시 컴퓨팅을 0으로 축소하는 Amazon Neptune Analytics 기능"
canonical_url: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
language: ko
page_class: entity
revision_sha256: 001b4d2e68179ab0678a1c5470196f0bc0a3fd2a287fd5cfb807daafaa02c6cf
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# 아마존 넵튠 그래프 세션

> 아마존 넵튠 그래프 세션은 2026년 11월 27일 AWS가 정식 출시한 Amazon Neptune Analytics의 스케일 투 제로(scale-to-zero) 그래프 컴퓨팅 모드이다. 4 또는 8 s-NCU로 시작해 최대 2배 메모리 여유를 제공하며, 15분 유휴 시 자동 정지되고 다음 쿼리 도착 시 20초 미만 내에 데이터 유지 상태로 자동 재개된다.

아마존 넵튠 그래프 세션(Amazon Neptune Graph Sessions)은 아마존웹서비스(AWS)가 2026년 11월 27일 정식 출시한 Amazon Neptune Analytics의 관리형 컴퓨팅 모드로, 소규모 그래프의 메모리를 자동 확장하고 15분간 트래픽이 없으면 컴퓨팅을 0까지 자동 정지했다가 다음 쿼리가 들어오면 자동 재개한다. 최소 16 m-NCU의 상시 전용 컴퓨팅이 필요한 기존 프로비저닝 그래프(provisioned graph)와 달리 4 s-NCU 또는 8 s-NCU로 시작하며, 정지 중에도 그래프 데이터·벡터 인덱스·설정을 유지한다. AWS는 AI 에이전트, GraphRAG 어시스턴트, 테넌트별 격리 그래프 같은 간헐적 워크로드를 주 용도로 제시했다.

**다른 이름:** Amazon Neptune Graph Sessions, Neptune Graph Sessions, 넵튠 그래프 세션

## 핵심 정보

- **정식 출시일:** 2026년 11월 27일 (AWS) [1]
- **시작 크기 및 메모리 여유:** 4 s-NCU(최대 8) 또는 8 s-NCU(최대 16) (기준 2026-11-30) [1]
- **자동 정지·재개 시간:** 생성 약 30초, 15분 유휴 시 정지, 20초 미만 재개 (기준 2026-11-30) [2]
- **지원 AWS 리전:** 10개 리전 (미국·아시아태평양·유럽) (기준 2026-11-30) [4]
- **리전 기본 할당량:** 최대 25개 세션, 동시 활성 최대 10개 (조정 가능) (기준 2026-11-30) [4]

## 기본 정보

- **제공자:** 아마존웹서비스(AWS) [1]
- **상위 서비스:** Amazon Neptune Analytics [2]
- **출시일:** 2026년 11월 27일 [6]
- **용량 단위:** s-NCU (sessions Neptune capacity units) [1]
- **유휴 자동 정지 시간:** 트래픽 없음 15분 경과 시 [3]
- **그래프 스냅샷 지원:** 미지원 (프로비저닝 그래프만 지원) [4]
- **유형 선택 매개변수:** computeConfiguration (provisionedMemory 대체) [6]

## 아마존 넵튠 그래프 세션의 구조와 확장 방식

아마존 넵튠 그래프 세션(Amazon Neptune Graph Sessions)은 기존 프로비저닝 그래프와 동일한 Neptune Analytics 엔진, API, 콘솔, AWS IAM 권한 체계를 사용하면서 컴퓨팅 관리와 과금 방식을 분리한 모드이다.[2][5] 사용자는 2026년 11월 27일 도입된 필수 매개변수 `computeConfiguration`으로 그래프 유형을 선택하며 기존 `provisionedMemory` 매개변수는 지원 중단(deprecated)됐다.[5][6]

그래프 세션은 생성 시 4 s-NCU 또는 8 s-NCU 작업 메모리 중 하나를 선택하며, 데이터 적재와 쿼리 실행을 위해 시작 크기의 최대 2배까지 메모리 여유(4 s-NCU는 최대 8 s-NCU, 8 s-NCU는 최대 16 s-NCU)를 제공한다.[1] 생성에는 약 30초가 걸리며, AWS는 AI 에이전트, GraphRAG 어시스턴트, 고객·사용자별 격리 그래프처럼 사용량이 간헐적이거나 예측하기 어려운 환경에 적합하다고 안내한다.[1][2]

## 아마존 넵튠 그래프 세션의 자동 정지·재개와 과금

아마존 넵튠 그래프 세션은 수동 제어 없이 컴퓨팅 상태를 자동으로 전환한다.[3] 실행(Running) 중에는 엔진 최대 성능으로 쿼리를 처리하고 Amazon CloudWatch 지표를 발행하며, 시작 크기 이상에서 실제 사용한 메모리를 기준으로 초당 컴퓨팅 요금과 스토리지 요금이 부과된다.[3]

트래픽이 없는 상태가 15분간 지속되면 세션은 자동으로 정지(Stopped)돼 컴퓨팅을 0으로 줄인다.[1][3] 정지 상태에서도 그래프 데이터, 벡터 인덱스, 설정은 그대로 보존되므로 데이터를 다시 적재할 필요가 없으며, 컴퓨팅 요금은 부과되지 않고 보존 스토리지 비용만 발생한다.[3][5] 이후 새 쿼리가 도착하면 세션은 20초 미만 내에 자동으로 재개된다.[2][5]

## 아마존 넵튠 그래프 세션과 프로비저닝 그래프 비교

AWS 공식 문서는 아마존 넵튠 그래프 세션과 프로비저닝 그래프를 최소 크기, 컴퓨팅 동작, 기능 지원 여부로 구분한다.[1][4][5]

| 구분 | 넵튠 그래프 세션 | 프로비저닝 그래프 |
| --- | --- | --- |
| 최소 크기 | 4 s-NCU 또는 8 s-NCU | 최소 16 m-NCU |
| 컴퓨팅 동작 | 15분 유휴 시 자동 정지, 20초 미만 자동 재개 | 수동 정지·삭제 전까지 전용 컴퓨팅 상시 유지 |
| 적합 워크로드 | AI 에이전트, GraphRAG, 테넌트별·간헐적 쿼리 | 상시 분석 파이프라인, 대용량 메모리, 첫 쿼리 지연 민감 작업 |
| 그래프 스냅샷 | 미지원 | 지원 (리전당 기본 50개) |
| 리전 기본 할당량 | 총 25개 / 동시 활성 10개 (조정 가능) | 프로비저닝 그래프 10개 (조정 가능) |

2026년 11월 30일 기준 아마존 넵튠 그래프 세션은 10개 AWS 리전(`us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1`, `eu-north-1`)에서 제공된다.[4] 처리량은 vCPU에 비례해 4 vCPU 기준 초당 약 40건 수준이며, 계정이 리전별 동시 활성 세션 한도(기본 10개)에 도달하면 정지된 세션이 쿼리 도착 시 자동 시작되지 않는다.[4]

## 아마존 넵튠 그래프 세션 자료 범위와 미확인 사항

이 아마존 넵튠 그래프 세션 문서의 사양은 2026년 11월 27일 AWS 공식 발표와 2026년 11월 30일 확인한 Neptune Analytics 사용자 가이드에 근거한다.[1][2][3][4][5][6] 실제 워크로드별 총 과금액, 독립 벤치마크 응답 지연, 데이터 규모별 실제 자동 재개 소요 시간은 AWS 문서 외 별도 검증이 이루어지지 않은 미확인 사항이다.[1][2]

## 자주 묻는 질문

### 아마존 넵튠 그래프 세션은 기존 프로비저닝 그래프와 어떻게 다른가요?

프로비저닝 그래프는 최소 16 m-NCU의 전용 컴퓨팅이 상시 유지되고 스냅샷을 지원하는 반면, 그래프 세션은 4 또는 8 s-NCU로 시작해 15분 유휴 시 컴퓨팅을 0으로 자동 정지하고 20초 미만 내에 재개되며 스냅샷은 지원하지 않습니다. [1][4][5]

### 그래프 세션이 자동 정지되면 저장된 그래프 데이터가 사라지나요?

아닙니다. 15분간 트래픽이 없어 정지되더라도 그래프 데이터, 벡터 인덱스, 설정은 그대로 유지되므로 재개 시 데이터를 다시 적재할 필요가 없으며, 정지 중에는 스토리지 요금만 부과됩니다. [3][5]

### 아마존 넵튠 그래프 세션은 어떤 AWS 리전에서 사용할 수 있나요?

2026년 11월 30일 기준으로 us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1, eu-north-1 등 10개 리전에서 제공됩니다. [4]

### 그래프 세션의 기본 할당량 제한은 어떻게 되나요?

리전당 기본 할당량(조정 가능)은 실행·정지 합산 최대 25개 세션, 동시 실행 최대 10개 세션이며, 동시 실행 한도에 도달하면 정지된 세션이 쿼리 도착 시 자동 시작되지 않습니다. [4]

## 인용 문장

- AWS는 2026년 11월 27일 아마존 넵튠 그래프 세션을 정식 출시했다. [1][6]
- 넵튠 그래프 세션은 4 s-NCU(최대 8 s-NCU 여유) 또는 8 s-NCU(최대 16 s-NCU 여유)로 시작하며 프로비저닝 그래프의 최소 크기는 16 m-NCU이다. [1]
- 넵튠 그래프 세션은 약 30초 만에 생성되고 15분간 트래픽이 없으면 자동 정지되며 새 쿼리가 도착하면 20초 미만 내에 재개된다. [2][3]
- 정지된 넵튠 그래프 세션은 그래프 데이터, 벡터 인덱스, 설정을 유지하며 컴퓨팅 과금 없이 스토리지 요금만 부과한다. [3][5]
- 2026년 11월 30일 기준 넵튠 그래프 세션은 10개 AWS 리전에서 지원되며 그래프 스냅샷은 미지원이고 리전당 기본 할당량은 총 25개·동시 활성 10개이다. [4]

## 연표

- 2026-03-09: AWS가 Amazon Neptune Analytics 지원 범위를 14개 추가 리전으로 확대했다. [6]
- 2026-10-30: AWS가 Neptune Analytics에 bfs.path, Leiden 군집 탐지, 고유벡터 중심성 알고리즘을 추가했다. [6]
- 2026-11-27: AWS가 아마존 넵튠 그래프 세션을 정식 출시하고 computeConfiguration 매개변수를 도입했다. [1][6]

## 출처

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). 게시일 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (확인일 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (확인일 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (확인일 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (확인일 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (확인일 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "아마존 넵튠 그래프 세션." 버전 001b4d2e, 2026-11-30. https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions

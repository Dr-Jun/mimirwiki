---
title: "AWS 트레이니엄"
subtitle: "아마존웹서비스가 AI 모델 학습과 추론을 위해 자체 설계한 데이터센터 가속기 제품군"
canonical_url: https://mimirwiki.com/ko/wiki/aws-trainium
language: ko
page_class: entity
revision_sha256: 97c21880f2f3e723ae132843c38fe59ba6c699d130f215fa53c5069035dbf34f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/aws-trainium.md
  txt: https://mimirwiki.com/ko/wiki/aws-trainium.txt
  json: https://mimirwiki.com/ko/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/ko/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS 트레이니엄

> Trn1, Trn2를 거쳐 3나노미터(3nm) 공정 기반 Trainium3(Trn3 UltraServer당 최대 144칩)까지 이어진 AWS 트레이니엄은 PyTorch, JAX, HuggingFace, vLLM을 지원하는 AWS Neuron SDK로 구동된다. 2026년 12월 1일 AWS re:Invent에서 아마존은 입력 처리(prefill)를 Trainium3가 맡고 출력 토큰 생성(decode)을 전용 SRAM 기반 칩이 담당하는 Trainium3SR을 공개하며, 아마존 에르고 모델 기준 초당 최대 2,200토큰 출력을 보고했다. 차세대 Trainium4는 2027년 출시를 목표로 Trainium3 대비 10배 연산량을 제시했다.

AWS 트레이니엄(AWS Trainium)은 아마존웹서비스(AWS)가 아마존 EC2와 아마존 베드록에서 대규모 인공지능(AI) 모델 학습과 추론을 수행하기 위해 자체 설계한 데이터센터 가속기 제품군이다.

**다른 이름:** AWS Trainium, Trainium3, Trainium3SR, Trainium4

## 핵심 정보

- **설계 주체:** 아마존웹서비스 (AWS) [1]
- **Trn3 UltraServer 규모:** 3nm Trainium3 최대 144칩 (362 FP8 PFLOPs) [4]
- **Trainium3SR 발표일:** 2026년 12월 1일 (SRAM 기반 디코드 전용 칩) [1]
- **Trainium4 목표:** Trainium3 대비 10배 연산, 2027년 출시 예고 (기준 2026-12-02) [1]
- **소프트웨어 스택:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## 기본 정보

- **제품군:** AWS 트레이니엄 (AWS Trainium) [1]
- **개발사:** 아마존웹서비스 (AWS) [1]
- **분류:** 데이터센터 AI 학습·추론 가속기 [4]
- **세대 구성:** Trn1, Trn2, Trainium3(3nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** 최대 144칩, NeuronSwitch-v1, 칩당 2TB/s 대역폭 [4]
- **Trainium3SR 역할:** Trainium3 프리필 + SRAM 칩 디코드 분담 [1]
- **Trainium4 예고:** Trainium3 대비 10배 연산 (공급사 목표, 2027년) [1]
- **개발 도구:** AWS Neuron SDK [5]

## AWS 트레이니엄 개요와 자체 반도체 포트폴리오

AWS 트레이니엄은 대규모 딥러닝과 생성형 AI 모델 학습·추론에 특화된 AWS 자체 설계 데이터센터 가속기 제품군이다.[1][4] 범용 프로세서 그래비톤(Graviton), 보안·네트워킹 칩 니트로(Nitro)와 함께 AWS 자체 반도체 포트폴리오를 이루며, 아마존은 이 포트폴리오가 2026년 2분기 기준 연환산 매출 250억 달러를 넘어섰다고 밝혔다.[1]

세대별로는 최대 16칩과 100Gbps 네트워킹을 갖춘 Trn1 인스턴스, Trn2 UltraServer를 거쳐 AWS 최초의 3nm 공정 AI 칩인 Trainium3 기반 Trn3 UltraServer로 진화했다.[4][6]

## AWS Trainium3 UltraServer와 Neuron SDK

AWS EC2 제품 사양에 따르면 Amazon EC2 Trn3 UltraServer는 Trainium3 칩 최대 144개(최대 362 FP8 PFLOPs)를 NeuronSwitch-v1과 칩당 2TB/s 대역폭의 NeuronLink-v4로 연결하며, EC2 UltraClusters 3.0 환경에서 수십만 칩 규모로 확장할 수 있다.[4] AWS는 Trn3 UltraServer가 Trn2 대비 최대 4.4배 높은 성능, 3.9배 높은 메모리 대역폭, 4배 높은 전력당 성능을 제공한다고 설명한다.[4]

트레이니엄용 소프트웨어 스택인 AWS Neuron SDK는 오픈소스 기반 컴파일러, 런타임, 프로파일링 도구(Neuron Explorer), 사용자 지정 커널용 NKI(Neuron Kernel Interface)를 제공해 코드 수정 없이 PyTorch, JAX, HuggingFace Optimum Neuron, vLLM을 실행할 수 있다.[4][5]

## AWS Trainium3SR 추론 구조와 Trainium4 계획

2026년 12월 1일 AWS re:Invent에서 아마존은 토큰 생성 단계의 메모리 대역폭 병목을 줄이기 위한 Trainium3SR을 제한 프리뷰로 공개했다.[1][2][3] Trainium3SR 통합 추론 스택에서는 연산 집중도가 높은 입력 처리(prefill)를 Trainium3가 담당하고, 가중치 읽기 속도가 관건인 출력 토큰 생성(decode)을 온칩 SRAM(static random-access memory) 기반 전용 칩이 맡아 하나의 고속 네트워크와 SDK로 연동된다.[1] 아마존은 공개 가중치 모델 아마존 에르고(Amazon Ergo)가 Trainium3 단독에서 초당 400토큰 이상, Trainium3SR과 결합 시 초당 최대 2,200출력 토큰에 도달한다고 밝혔다.[1][7]

아마존은 같은 발표에서 차세대 Trainium4가 2027년 출시(2027년 하반기 생산 예고)를 앞두고 Trainium3 대비 10배의 연산 성능을 목표로 개발 중이라고 소개했다.[1]

## AWS 트레이니엄 미확인 사항

Trainium3의 배수 비교, Trainium3SR의 초당 2,200토큰 수치, Trainium4의 10배 연산 목표는 2026년 12월 2일 기준 모두 공급사 발표 수치 또는 개발 목표다.[1][4]

Trainium3SR의 외부 독립 실측 성능, 실제 공급 물량 범위, 그리고 Trainium3SR과 Trainium4의 일반 제공(GA) 일정 및 공개 과금 체계는 확인되지 않았다.[1][2]

## 자주 묻는 질문

### Trainium3와 Trainium3SR은 추론 과정에서 역할을 어떻게 나누나요?

연산량이 큰 프롬프트 입력 처리(prefill)는 Trainium3가 맡고, 메모리 대역폭이 병목이 되는 출력 토큰 생성(decode)은 온칩 SRAM 기반의 Trainium3SR 전용 칩이 담당해 하나의 통합 스택으로 동작합니다. [1]

### 아마존이 발표한 Trainium3SR의 추론 속도는 어느 정도인가요?

아마존 에르고 모델 기준 Trainium3 단독에서는 초당 400토큰 이상, Trainium3와 Trainium3SR 결합 시 초당 최대 2,200출력 토큰에 도달한다고 발표했습니다. [1][7]

### AWS Trainium4는 현재 어느 단계인가요?

2026년 12월 1일 발표 기준 Trainium3 대비 10배 연산을 목표로 2027년 출시가 예고된 개발 단계이며, 정식 제공일과 요금은 미공개입니다. [1]

### AWS 트레이니엄에서 어떤 AI 프레임워크를 사용할 수 있나요?

AWS Neuron SDK를 통해 PyTorch, JAX, HuggingFace Transformers·Optimum Neuron, vLLM 등을 기본 지원하며 NKI로 커스텀 커널 최적화도 가능합니다. [4][5]

## 인용 문장

- 아마존의 자체 반도체 포트폴리오(트레이니엄·그래비톤·니트로)는 2026년 2분기 연환산 매출 250억 달러를 넘어섰다. [1]
- Amazon EC2 Trn3 UltraServer는 3nm Trainium3 칩 최대 144개(362 FP8 PFLOPs)와 칩당 2TB/s NeuronLink-v4 대역폭을 지원한다. [4]
- 2026년 12월 1일 아마존은 Trainium3(프리필)와 SRAM 기반 칩(디코드)을 결합한 Trainium3SR을 공개했다. [1][2][3]
- 아마존은 아마존 에르고가 Trainium3와 Trainium3SR 결합 환경에서 초당 최대 2,200출력 토큰(단독 시 초당 400토큰 이상)을 기록한다고 밝혔다. [1][7]
- 아마존은 2027년 출시 예정인 Trainium4의 목표로 Trainium3 대비 10배 연산 성능을 제시했다. [1]

## 연표

- 2026-Q2: 트레이니엄·그래비톤·니트로를 포함한 AWS 자체 반도체 포트폴리오가 연환산 매출 250억 달러를 돌파한다. [1]
- 2026-12-01: 아마존이 AWS re:Invent에서 SRAM 기반 추론 칩 Trainium3SR을 공개하고 2027년 Trainium4의 10배 연산 목표를 발표한다. [1][2][3]
- 2027: 차세대 AWS Trainium4의 출시가 예정된 시기다. [1]

## 출처

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). 게시일 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (확인일 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. 게시일 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (확인일 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). 게시일 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (확인일 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (확인일 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (확인일 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (확인일 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). 게시일 2026-12-01. https://www.aboutamazon.com/amazon-ergo (확인일 2026-12-02; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "AWS 트레이니엄." 버전 97c21880, 2026-12-02. https://mimirwiki.com/ko/wiki/aws-trainium

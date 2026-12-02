---
title: "아마존 에르고"
subtitle: "아마존 프론티어 모델 리서치가 소프트웨어 개발과 기업 에이전트 업무를 위해 공개한 오픈웨이트 전문가 혼합 언어 모델"
canonical_url: https://mimirwiki.com/ko/wiki/amazon-ergo
language: ko
page_class: entity
revision_sha256: 2802f96e5decc28c943bb4c097c6730ae46685bdd86ac5c91342d1ba32135b0c
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/ko/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/ko/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/ko/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# 아마존 에르고

> 2026년 12월 1일 발표된 아마존 에르고는 아마존이 자체 개발해 가중치를 공개한 첫 모델로, 전체 1.1조 매개변수 중 토큰당 550억 개만 활성화하는 전문가 혼합(mixture of experts, MoE) 구조를 사용한다. 최대 100만 토큰 입력 문맥과 131,072토큰 출력을 지원하며, 허깅페이스(Hugging Face)에서 가중치를 내려받아 자체 운영하거나 아마존 베드록(Amazon Bedrock)에서 100만 토큰당 입력 1달러, 출력 3달러(Global CRIS 표준 기준)로 이용할 수 있다. 같은 날 SGLang과 Miles 개발진도 출시 당일(Day-0) 추론 및 후속 학습 지원을 발표했다.

아마존 에르고(Amazon Ergo, 정식 표기 Amazon Ergo-1.0)는 아마존 프론티어 모델 리서치(Amazon Frontier Model Research, FMR)가 소프트웨어 개발과 다단계 기업 에이전트 업무에 맞춰 개발한 공개 가중치(open-weight) 언어 모델이다.

**다른 이름:** Amazon Ergo, Amazon Ergo-1.0, 에르고 1.0, Amazon-FMR/Ergo

## 핵심 정보

- **개발 주체:** Amazon Frontier Model Research (FMR) [1]
- **발표일:** 2026년 12월 1일 [1]
- **모델 구조:** MoE 트랜스포머 (전체 1.1조, 활성 550억) [2]
- **입출력 한도:** 입력 100만 토큰, 최대 출력 131,072토큰 [3]
- **Bedrock 요금:** 100만 토큰당 입력 1달러, 출력 3달러 (Global CRIS) [3]

## 기본 정보

- **모델명:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **개발사:** Amazon Frontier Model Research (FMR) [1]
- **출시일:** 2026년 12월 1일 [1]
- **유형:** 공개 가중치 텍스트 입출력 MoE 언어 모델 [3]
- **전체 매개변수:** 1.1조 개 [2]
- **활성 매개변수:** 토큰당 550억 개 (라우팅 전문가 256개 중 상위 8개 + 공유 1개) [2]
- **입력 문맥 길이:** 100만 토큰 [3]
- **최대 출력 길이:** 131,072토큰 (128K) [3]
- **라이선스:** Amazon Ergo Open-Weights License (2026-12-01 발효) [4]
- **지식 기준월:** 2026년 5월(AWS 문서) / 2026년 6월(허깅페이스 카드) [3]

## 아마존 에르고 개요 및 2026년 12월 출시

아마존 에르고(Amazon Ergo, 베드록 공식 표기 Amazon Ergo-1.0)는 2026년 12월 1일 AWS re:Invent 기조연설과 함께 아마존 프론티어 모델 리서치(FMR)가 공개한 공개 가중치 언어 모델이다. 테크크런치(TechCrunch) 보도에 따르면 에르고는 아마존이 내부적으로 개발해 가중치를 공개한 첫 AI 모델로, 장시간 수행되는 소프트웨어 공학과 기업 에이전트 작업에 초점을 맞췄다.[1][7]

아마존은 모델 가중치를 허깅페이스 저장소(Amazon-FMR/Ergo)에 MXFP4, MXFP8, BF16 정밀도로 공개하는 동시에 아마존 베드록 관리형 서비스로도 제공했다. 같은 날 SGLang과 Miles 팀은 아마존 FMR 및 엔비디아(NVIDIA)와의 협력을 통해 엔비디아 Vera Rubin, GB300, B300, B200 GPU에서 출시 당일 추론 및 강화학습(reinforcement learning, RL) 후속 학습 지원을 발표했다.[2][3][6]

## 아마존 에르고 모델 구조와 기술 사양

아마존 에르고는 토큰마다 일부 신경망 전문가만 선택해 연산하는 희소 전문가 혼합(sparse MoE) 트랜스포머 구조를 채택했다. 전체 매개변수는 1.1조 개이며 토큰당 550억 개가 활성화된다. 허깅페이스 모델 카드와 SGLang 기술 블로그에 따르면 각 계층은 256개의 라우팅 전문가(토큰당 8개 활성)와 1개의 공유 전문가로 구성되며, 슬라이딩 윈도(sliding-window)와 전역(global) 어텐션을 혼합해 사용한다.[2][6]

아마존 에르고는 텍스트 입력과 텍스트 출력을 지원하는 모델로 최대 100만 토큰의 입력 문맥과 128K(131,072)토큰의 출력을 처리한다. AWS 공식 문서는 주요 용도로 애플리케이션 기능 개발, 리팩터링·마이그레이션, 데브옵스(DevOps) 자동화 등 소프트웨어 공학 업무와 송장 처리, 고객 지원 분류 같은 기업 업무를 제시하며, Claude Code(LiteLLM 프록시 경유), Codex, Kiro, OpenCode 등의 코딩 하네스(harness)와 호환된다고 설명한다.[3][5]

지식 기준월(knowledge cutoff)은 공식 문서 사이에 한 달 차이가 있다. AWS 베드록 모델 카드는 2026년 5월로 표기한 반면, 허깅페이스 Amazon-FMR/Ergo 모델 카드는 2026년 6월로 기재해 2026년 12월 2일 기준 단일 날짜로 확정되지 않았다.[2][3]

## 아마존 에르고 공개 평가 지표, 속도 및 요금

아마존 FMR은 출시 발표에서 자체 보고한 7개 코딩 벤치마크 모두에서 미국 공개 가중치 모델 중 1위를 기록했고, 비교한 전체 공개 가중치 모델 가운데 1위 또는 2위에 올랐다고 밝혔다. DeepSWE(pass@1)에서는 74.2점으로 Kimi K3.1 Pro(77.9점)에 이어 2위를 기록했으며, 외부 독립 리더보드인 AutomationBench-AA에서는 70.0점을 보고했다.[1]

아마존 베드록에서 AWS 자체 칩인 Trainium3 기반으로 구동할 때 초당 400개 이상의 출력 토큰을 생성하며, AWS 칩 담당 부사장 론 디아만트(Ron Diamant)는 테크크런치 인터뷰에서 터보 모드(turbo mode)가 초당 2,000토큰 이상(2,200 출력 토큰/초)에 도달한다고 밝혔다. SGLang 팀은 별도로 SemiAnalysis AgentX 코딩 에이전트 트레이스 조건에서 MXFP4 가중치 기준 엔비디아 Vera Rubin GPU당 최대 초당 76,115토큰, GB300 GPU당 최대 43,874토큰을 보고했다.[3][6][7]

아마존 베드록 온디맨드 요금은 Global CRIS 표준 기준 100만 토큰당 입력 1.00달러, 출력 3.00달러(US CRIS 기준 입력 1.10달러, 출력 3.30달러)이며 Standard, Flex, Batch 등급에 동일 단가가 적용된다. 다만 이러한 성능과 요금은 발표 측 시험 조건과 관리형 API 단가 기준이며, 실제 기업 업무 전반에서의 우위나 자체 호스팅 총소유비용(TCO)은 별도로 확인되지 않았다.[3]

## 아마존 에르고 라이선스 조건과 책임 있는 AI 정책

아마존 에르고는 2026년 12월 1일 발효된 Amazon Ergo Open-Weights License 아래 배포된다. 이용자는 라이선스 고지를 유지하고 부속서 A(Exhibit A) 허용사용정책(Acceptable Use Policy)을 준수하는 조건으로 모델을 무료로 사용·실행·수정·미세조정·배포·재라이선스·판매할 수 있다.[4]

다만 제3자에게 API나 호스팅 엔드포인트로 모델 추론 또는 미세조정 접근을 제공하는 모델 서비스(Model as a Service, MaaS) 사업자의 경우, 이용자와 계열사의 연속 12개월 합산 총매출이 미화 2,000만 달러를 초과하면 아마존과 별도의 서면 계약을 체결해야 한다. 내부 업무 활용, 연구, 자사 제품 기능 구동 목적은 이 조항의 예외에 해당한다.[4]

AWS 베드록 모델 카드와 책임 있는 AI(Responsible AI) 서비스 카드에 따르면 베드록 관리형 환경에서는 데이터 무보존(Zero Data Retention, ZDR)과 운영자 무접근(Zero Operator Access, ZOA)이 적용되어 고객 프롬프트와 출력이 저장되거나 모델 학습에 쓰이지 않는다. 반면 허깅페이스 가중치를 내려받아 자체 호스팅하거나 SageMaker AI에서 맞춤형 모델을 운영할 때는 서비스 카드의 일부 보호 조항이 그대로 적용되지 않으며 운영 주체가 달라진다.[3][5]

## 자주 묻는 질문

### 아마존 에르고는 완전한 오픈소스 모델인가요?

아마존 에르고는 OSI 승인 오픈소스 라이선스가 아니라 전용 공개 가중치 라이선스(Amazon Ergo Open-Weights License)로 배포됩니다. 무료 이용·수정·상업 배포가 가능하지만 허용사용정책 준수가 필요하며, 연 매출 2,000만 달러를 초과하는 MaaS 사업자는 아마존과 별도 계약을 맺어야 합니다. [4]

### 아마존 에르고의 모델 크기와 문맥 처리 한도는 어느 정도인가요?

전체 매개변수는 1.1조 개이며 토큰당 550억 개가 활성화되는 전문가 혼합(MoE) 구조입니다. 입력 문맥은 최대 100만 토큰, 출력은 최대 131,072토큰(128K)까지 지원합니다. [2][3]

### 아마존 베드록에서 아마존 에르고를 사용할 때 요금은 얼마인가요?

Global CRIS 표준 기준으로 100만 토큰당 입력 1.00달러, 출력 3.00달러이며 US CRIS 기준은 입력 1.10달러, 출력 3.30달러입니다. 가중치를 내려받아 자체 서버에서 운영할 때는 별도의 인프라 비용이 발생합니다. [3]

### 아마존 에르고의 지식 기준월이 문서마다 다른 이유는 무엇인가요?

AWS 베드록 모델 카드는 2026년 5월로, 허깅페이스 Amazon-FMR/Ergo 모델 카드는 2026년 6월로 각각 표기하고 있습니다. 2026년 12월 2일 기준 아마존은 두 문서 간 차이에 대한 별도 정정 공지를 내지 않았습니다. [2][3]

## 인용 문장

- 아마존 프론티어 모델 리서치는 2026년 12월 1일 아마존 에르고를 발표하고 허깅페이스 가중치 공개와 아마존 베드록 관리형 제공을 동시에 시작했다. [1][2][3]
- 아마존 에르고는 전체 1.1조, 토큰당 활성 550억 매개변수 MoE 구조로 최대 100만 토큰 입력과 131,072토큰 출력을 지원한다. [2][3][6]
- 아마존 베드록은 Global CRIS 기준 100만 토큰당 입력 1.00달러, 출력 3.00달러 요금과 데이터 무보존(ZDR)·운영자 무접근(ZOA) 조건을 명시한다. [3][5]
- Amazon Ergo Open-Weights License는 상업 이용과 배포를 허용하되 연속 12개월 매출 2,000만 달러를 초과하는 MaaS 사업자에게 별도 서면 계약을 요구한다. [4]
- SGLang과 Miles 개발진은 2026년 12월 1일 엔비디아 Vera Rubin 및 Blackwell GPU용 출시 당일 추론·강화학습 지원을 공개했다. [6]
- 아마존 에르고의 지식 기준월은 AWS 베드록 모델 카드에서 2026년 5월, 허깅페이스 모델 카드에서 2026년 6월로 서로 다르게 표기되어 있다. [3][2]

## 연표

- 2026-12-01: 아마존 프론티어 모델 리서치가 아마존 에르고(Ergo-1.0)를 발표하고 허깅페이스 가중치 공개, 아마존 베드록 출시, 전용 공개 가중치 라이선스 발효를 동시에 진행했다. [1][2][3][4]
- 2026-12-01: SGLang 및 Miles 개발진이 엔비디아 Vera Rubin, GB300, B300, B200 환경에서 아마존 에르고의 출시 당일 추론 및 강화학습 지원을 발표했다. [6]

## 출처

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). 게시일 2026-12-01. https://www.aboutamazon.com/amazon-ergo (확인일 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. 게시일 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (확인일 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. 게시일 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (확인일 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. 게시일 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (확인일 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. 게시일 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (확인일 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. 게시일 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (확인일 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. 게시일 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (확인일 2026-12-02; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "아마존 에르고." 버전 2802f96e, 2026-12-02. https://mimirwiki.com/ko/wiki/amazon-ergo

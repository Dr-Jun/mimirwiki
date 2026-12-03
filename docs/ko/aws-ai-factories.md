---
title: "AWS AI 팩토리 (AWS AI Factories)"
subtitle: "고객 데이터센터 내부에 AWS가 구축·운영하는 전용 관리형 AI 인프라"
canonical_url: https://mimirwiki.com/ko/wiki/aws-ai-factories
language: ko
page_class: entity
revision_sha256: 219293a0dd9d881017e7b701915324a5fbb0d091ae0e9065255b10722fb148e3
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/ko/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/ko/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/ko/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI 팩토리 (AWS AI Factories)

> AWS AI 팩토리(AWS AI Factories)는 고객의 자체 데이터센터 내부에 AWS가 전용 AI 하드웨어와 클라우드 서비스를 직접 설치·운영하는 관리형 인프라 서비스이다. 고객은 공간·전력·냉각을 제공하고 AWS가 Trainium·NVIDIA GPU 클러스터와 Amazon Bedrock을 운영한다. 2026년 12월 2일 Anthropic Claude와 OpenAI 모델의 온프레미스 추론 지원이 추가되었다.

AWS AI 팩토리(AWS AI Factories)는 아마존 웹 서비스(Amazon Web Services, AWS)가 기업이나 공공기관의 자체·코로케이션 데이터센터 내부에 전용 AI 연산·네트워크·스토리지 인프라와 AWS AI 서비스를 구축하고 완전 관리형으로 운영하는 서비스이다. 2025년 12월 2일 처음 공개되었으며, 고객이 물리 공간·전력·냉각을 제공하면 AWS가 리전(Region)과 동일한 보안·운영 기준으로 설비를 관리한다. 2026년 12월 2일 AWS는 AWS AI 팩토리 내 아마존 베드록(Amazon Bedrock)을 통해 앤트로픽(Anthropic)의 클로드(Claude)와 오픈AI(OpenAI) 모델을 온프레미스(on-premises)로 제공해 모델 추론과 입출력이 고객 시설 안에 머물도록 확대한다고 발표했다. 별도로 AWS와 앤트로픽은 14개 AWS 리전에서 동작하는 Claude Managed Agents for Amazon Bedrock 공개 프리뷰도 선보였다.

**다른 이름:** AWS AI Factories, 아마존 웹 서비스 AI 팩토리, AI Factories

## 핵심 정보

- **최초 발표일:** 2025-12-02 [1]
- **Claude·OpenAI 추가일:** 2026-12-02 [2]
- **구축 소요 기간:** 시설 인계 후 약 3~6개월 (기준 2026-12-03) [4]
- **보안 격리 기반:** AWS Nitro v7 무운영자 접근 (기준 2026-12-03) [6]
- **가격 책정 방식:** 공동 초기 평가 후 고객별 맞춤 산정 (기준 2026-12-03) [4]

## 기본 정보

- **제공사:** 아마존 웹 서비스 (AWS) [1]
- **설치 위치:** 고객 보유 또는 코로케이션 임차 데이터센터 [4]
- **고객 제공 범위:** 데이터센터 물리 공간, 전력, 냉각 [5]
- **지원 AI 가속기:** AWS Trainium(Trn3·Trn4) 및 NVIDIA GPU(P6·P7 UltraServers) (기준 2026-12-03) [4]
- **핵심 AI 서비스:** Amazon Bedrock, Amazon SageMaker AI [4]
- **온프레미스 모델 파트너:** Anthropic(Claude), OpenAI(지역별 제공 모델 상이) (기준 2026-12-03) [2]
- **네트워크 구성:** Elastic Fabric Adapter(EFA), NVLink, 전용 Direct Connect PoP [4]
- **스토리지 구성:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx for Lustre [4]
- **접근 방식:** 표준 AWS Management Console 및 상위 리전 API [4]

## AWS AI 팩토리 개요와 인프라 구성

AWS AI 팩토리(AWS AI Factories)는 엄격한 데이터 상주(data residency)와 디지털 주권 규제를 받는 기업·규제 산업·공공기관을 위해 AWS가 2025년 12월 2일 선보인 전용 온프레미스 AI 인프라 서비스이다.[1][3] 고객이 직접 소유하거나 코로케이션으로 임차한 데이터센터의 공간·전력·냉각을 제공하면, AWS가 하드웨어와 소프트웨어 스택을 끝단까지 구축·운영하며 서비스별 서비스 수준 협약(SLA)을 제공한다.[4][5][6]

각 AWS AI 팩토리는 퍼블릭 AWS 리전에 투입되는 것과 동일한 AWS 설계 연산·네트워크·스토리지 아키텍처를 사용하며, 승인된 고객 계정의 표준 AWS Management Console과 상위 리전 API에서 다른 가용 영역(Availability Zone)과 나란히 표시된다.[4] AWS 공식 FAQ에 명시된 지원 가속기는 [AWS 트레이니엄](https://mimirwiki.com/ko/wiki/aws-trainium)(`Trn3 UltraServers`, `Trn4 UltraServers`)과 [엔비디아](https://mimirwiki.com/ko/wiki/nvidia) GPU(`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers`, `P7-VeraRubin UltraServers`)이며, 일반(`M`)·연산(`C`)·메모리(`R`)·스토리지(`I`) EC2 인스턴스군도 함께 제공된다.[4]

네트워크는 페타비트급 비차단 Elastic Fabric Adapter(EFA) 패브릭과 NVLink, 고객 사내망과 공용 인터넷을 거치지 않고 직접 연결하는 전용 AWS Direct Connect PoP, 상위 AWS 리전과의 AWS Global Network 연결로 구성된다.[3][4] 스토리지는 Amazon S3 Express One Zone 디렉터리 버킷, Amazon FSx for Lustre, Amazon EBS(`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`)를 포함한다.[4] 고객은 단일 기업 다중 계정 또는 신뢰 공동체 다중 테넌트 환경에서 Amazon Bedrock, Amazon SageMaker AI, Amazon ECS·EKS, AWS Batch, NVIDIA AI Enterprise, NVIDIA Run:ai를 운영할 수 있다.[4]

## AWS AI 팩토리의 2026년 12월 온프레미스 모델 확대

2026년 12월 2일 AWS re:Invent에서 AWS는 AWS AI 팩토리 내 Amazon Bedrock을 통해 [앤트로픽](https://mimirwiki.com/ko/wiki/anthropic)의 [Claude](https://mimirwiki.com/ko/wiki/claude) 모델과 [오픈AI](https://mimirwiki.com/ko/wiki/openai) 모델을 온프레미스로 제공한다고 발표했다.[2][8] 이 구성에서는 모델 추론(inference)이 고객 데이터센터 내부의 전용 가속기에서 실행되며, 프롬프트와 응답 출력이 고객 보안 경계 안에 머물면서 기존 AWS 리전과 동일한 Amazon Bedrock API를 사용할 수 있다.[2][5][6]

아마존과 앤트로픽 발표에 따르면 AWS AI 팩토리에서 제공하는 Claude 모델군은 [클로드 오퍼스](https://mimirwiki.com/ko/wiki/claude-opus-5-5)(Claude Opus), Claude Sonnet, Claude Haiku, [클로드 페이블](https://mimirwiki.com/ko/wiki/claude-fable-5-2)(Claude Fable)을 포함하며, Claude Fable을 포함한 구체적 제공 모델은 지역 및 승인 국가에 따라 다르다.[2][5][6] 기업 팀은 Claude Code, Claude Cowork, 일반 채팅 인터페이스도 고객의 AWS AI 팩토리 내 Amazon Bedrock 엔드포인트에 연결해 사용할 수 있다.[6]

AWS와 앤트로픽은 AWS와 제3자 모델 제공사 모두 고객 콘텐츠에 접근하지 않으며 고객 데이터를 모델 학습에 사용하지 않는다고 밝혔다.[4][6] 보안 격리는 AWS Trainium과 NVIDIA GPU에 무운영자 접근(Zero Operator Access)을 강제하는 AWS Nitro v7과 Amazon Bedrock 추론 단계의 무운영자 접근으로 뒷받침된다.[6][8] 앤트로픽은 고객과 AWS가 운영자 국적과 보안 인가 요건을 공동 합의하며, 앤트로픽의 Enterprise Frontier Safeguards(공개 베타)도 함께 제공된다고 설명했다.[5] 아마존과 앤트로픽은 튀르키예 Akbank, 브라질 Forlex·Petrobras를 도입 검토·추진 사례로 소개했고, AWS 제품 페이지는 HUMAIN의 협력 사례도 명시했다.[3][5][6]

## AWS AI 팩토리와 Claude Managed Agents for Amazon Bedrock 구분

2026년 12월 2일 온프레미스 AWS AI 팩토리 발표와 함께 AWS와 앤트로픽은 실행 환경과 단계가 다른 별도 서비스인 **Claude Managed Agents for Amazon Bedrock** 공개 프리뷰를 선보였다.[6][7] AWS의 별도 프리뷰 공지는 2026년 12월 1일, 아마존과 앤트로픽의 공동 발표는 12월 2일로 게시되었다.[5][6][7]

| 구분 | AWS AI 팩토리(Bedrock 경유 Claude) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| 핵심 제공 형태 | 고객 데이터센터에 설치·운영하는 전용 AI 인프라와 Bedrock | 앤트로픽이 조정하고 AWS가 운영하는 관리형 에이전트 실행 환경 |
| 실행 위치 | 고객 자체·코로케이션 데이터센터(온프레미스) | 퍼블릭 AWS 리전(프리뷰 기준 14개 리전) |
| 출시 단계(2026-12-03 기준) | 승인 지역에서 고객 평가 후 제공 | 공개 프리뷰(public preview) |
| 과금 구조 | 인프라·모델별 개별 맞춤 상업 조건 | Managed Agents 자체 추가 요금 없음(Claude 모델·AWS 자원만 과금) |
| 보안·통제 | AWS Nitro v7 무운영자 접근, 입출력 고객 시설 내 유지 | Bedrock 세션·메모리 관리, 도구·코드는 고객 AWS 계정 실행, IAM·CloudTrail·CloudWatch |

Claude Managed Agents for Amazon Bedrock은 계획 수립, 코드 작성·실행, 도구 호출, 세션 간 메모리 유지가 필요한 장기 자율 에이전트를 구축하기 위한 서비스로, 데이터는 저장 시 암호화되며 앤트로픽에 공유되지 않는다.[6][7] 고객 시설에 물리 장비를 배치하는 AWS AI 팩토리와 달리 북미·남미·유럽·아시아태평양의 14개 AWS 리전에서 클라우드 서비스로 제공된다.[7]

## AWS AI 팩토리 구축 절차, 가격 및 미확인 범위

AWS AI 팩토리 도입은 AWS 계정 팀과의 요구사항 협의, 현장 준비도 평가, 데이터센터 준비, 구성 확정 순으로 진행된다.[4] AWS는 데이터센터가 준비되어 AWS에 인계된 시점부터 구축까지 구성 복잡도와 부품 수급에 따라 약 3~6개월이 소요된다고 안내한다.[4] 도입 이후에도 용량 확장, 신세대 EC2 가속기 추가, Amazon EC2 Capacity Reservations를 통한 연산 예약이 가능하다.[4]

AWS AI 팩토리의 가격은 공개 정가표가 없으며 설치 지역, 규모, 선택한 가속기·서비스, 기존 고객 설비 조건을 반영한 공동 초기 평가 후 개별 산정된다.[4] 온프레미스 Claude 및 OpenAI 모델의 상업 가격 역시 선택 모델과 사용량에 따라 앤트로픽·오픈AI 또는 AWS 계정 팀을 통해 개별 협의한다.[4] 2026년 12월 3일 기준으로 전체 승인 국가·지역 목록, 온프레미스 지원 OpenAI 세부 모델 목록, 개별 고객 계약 조건 및 하드웨어 조합 단가는 공개되지 않았다.[2][4][5]

## 자주 묻는 질문

### AWS AI 팩토리에서 Claude를 쓰면 모델 추론은 어디에서 실행되나요?

프롬프트와 응답 출력을 포함한 모델 추론은 고객의 자체 또는 코로케이션 데이터센터 내부에 설치된 AWS 관리 전용 가속기에서 실행되며, 데이터는 고객 시설 보안 경계 안에 머뭅니다. [2][5][6]

### AWS AI 팩토리와 Claude Managed Agents for Amazon Bedrock은 어떻게 다른가요?

AWS AI 팩토리는 고객 데이터센터 안에 전용 AI 하드웨어와 Amazon Bedrock을 구축하는 온프레미스 서비스입니다. Claude Managed Agents for Amazon Bedrock은 14개 퍼블릭 AWS 리전에서 장기 실행 Claude 에이전트를 운영하는 별도 공개 프리뷰 서비스입니다. [6][7]

### AWS 운영자나 모델 제공사가 AWS AI 팩토리의 고객 데이터를 볼 수 있나요?

AWS와 앤트로픽은 AWS Nitro v7과 Amazon Bedrock이 Trainium 및 NVIDIA GPU에 무운영자 접근(Zero Operator Access)을 적용해 AWS 운영자와 모델 제공사 모두 고객 콘텐츠에 접근하거나 학습에 사용하지 않는다고 밝혔습니다. [2][4][6]

### AWS AI 팩토리 구축 기간과 가격 기준은 무엇인가요?

AWS는 데이터센터 준비 및 인계 후 약 3~6개월이 걸린다고 안내합니다. 인프라와 온프레미스 Claude·OpenAI 모델 가격 모두 공개 정가 없이 공동 평가와 사용량 조건에 따라 개별 산정됩니다. [4]

### AWS AI 팩토리에서 어떤 AI 가속기를 선택할 수 있나요?

2026년 12월 기준 AWS 공식 FAQ에는 AWS Trainium(Trn3·Trn4 UltraServers)과 NVIDIA GPU(P6-B300, P7-Rubin, P6e-GB200, P6e-GB300, P7-VeraRubin UltraServers)가 명시되어 있으며 단일 AI 팩토리에 복수 가속기를 조합할 수 있습니다. [4]

## 인용 문장

- AWS는 2025년 12월 2일 고객 데이터센터에 전용 관리형 AI 인프라를 구축하는 AWS AI 팩토리를 처음 발표했다. [1]
- 2026년 12월 2일 AWS는 AWS AI 팩토리 내 Amazon Bedrock을 통해 Anthropic Claude와 OpenAI 모델의 온프레미스 제공을 발표했으며 제공 모델은 지역에 따라 다르다. [2]
- AWS AI 팩토리에서 고객은 공간·전력·냉각을 제공하고 AWS가 리전 수준의 보안 기준과 서비스별 SLA로 인프라를 구축·운영한다. [4][5][6]
- AWS Nitro v7은 AWS AI 팩토리의 Trainium과 NVIDIA GPU에 무운영자 접근(Zero Operator Access)을 제공하며 AWS와 모델 제공사 모두 고객 데이터를 학습에 사용하지 않는다. [4][6]
- AWS AI 팩토리 구축에는 데이터센터 인계 후 약 3~6개월이 소요되며 가격은 공동 초기 평가 후 고객별로 산정된다. [4]
- Claude Managed Agents for Amazon Bedrock은 2026년 12월 1일 별도 공지된 공개 프리뷰 서비스로 14개 AWS 리전에서 추가 요금 없이 모델·AWS 자원 사용량 기준으로 제공된다. [7]

## 연표

- 2025-12-02: AWS가 고객 데이터센터용 전용 관리형 AI 인프라 서비스 AWS AI 팩토리를 처음 출시했다. [1]
- 2026-12-01: AWS가 14개 AWS 리전에서 Claude Managed Agents for Amazon Bedrock 공개 프리뷰를 공지했다. [7]
- 2026-12-02: AWS·아마존·앤트로픽이 AWS AI 팩토리 내 Amazon Bedrock을 통한 Claude 및 OpenAI 모델 온프레미스 제공을 발표했다. [2][5][6]

## 출처

1. Introducing AWS AI Factories - AWS. Amazon Web Services. 게시일 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (확인일 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. 게시일 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (확인일 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (확인일 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (확인일 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. 게시일 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (확인일 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. 게시일 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (확인일 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. 게시일 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (확인일 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. 게시일 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (확인일 2026-12-03; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "AWS AI 팩토리 (AWS AI Factories)." 버전 219293a0, 2026-12-03. https://mimirwiki.com/ko/wiki/aws-ai-factories

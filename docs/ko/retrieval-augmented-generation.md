---
title: "검색 증강 생성(RAG)"
subtitle: "질문과 관련된 외부 자료를 검색해 언어 모델의 생성 과정에 근거로 제공하는 AI 기법"
canonical_url: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
language: ko
page_class: concept
revision_sha256: 73287f6fb23bdaf166ade1c4dcdd5b2a7f8732847a7f1244ff7a88ce0f12bc8f
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# 검색 증강 생성(RAG)

> 검색 증강 생성(Retrieval-Augmented Generation, RAG)은 외부 정보 검색 단계와 생성형 언어 모델을 결합해 모델 가중치 밖의 최신·전문 지식을 답변에 반영하는 기법이다. 2020년 5월 Lewis 등의 논문이 밀집 패시지 검색(DPR)과 사전학습 생성 모델을 결합해 정립한 이후, 재학습 없는 인컨텍스트(In-Context) 방식, 자가 평가 기반 Self-RAG, 문서 그래프를 활용하는 GraphRAG로 발전했다. 실서비스에서는 검색 품질과 생성 답변의 근거 일치 여부를 분리해 평가한다.

검색 증강 생성(Retrieval-Augmented Generation, RAG)은 질의와 관련된 외부 문서나 구절을 검색해 언어 모델의 입력 문맥으로 제공함으로써 최신·전문 근거에 기반한 응답을 생성하는 기법이다.

**다른 이름:** RAG, Retrieval-Augmented Generation, 검색 증강 생성

## 핵심 정보

- **원논문:** Lewis 등(arXiv:2005.11401, 2020-05-22) [1]
- **기반 검색기:** 밀집 패시지 검색(DPR, 2020년 4월) [2]
- **핵심 동작:** 외부 문서 검색 -> 생성 모델 문맥 주입 [1]
- **주요 발전형:** In-Context RAG, Self-RAG, GraphRAG [4]
- **실서비스 사례:** Azure AI Search, AWS Bedrock Knowledge Bases [7]
- **평가 원칙:** 검색 관련성·최신성과 생성 근거 일치 분리 평가 [5]

## 기본 정보

- **분류:** 자연어 처리 / 생성형 AI 아키텍처 [5]
- **최초 제안:** Lewis 등(2020년) [1]
- **기억 구조:** 파라미터 기억(가중치) + 비파라미터 색인 [1]
- **프롬프트 방식:** In-Context RALM(Ram 등, 2023년 1월) [3]
- **자가 성찰형:** Self-RAG(Asai 등, 2023년 10월) [4]
- **그래프 확장형:** GraphRAG(Edge 등, 2024년 4월) [6]

## 기원과 기본 작동 원리

검색 증강 생성(RAG)은 학습 시점에 지식이 고정되고 출처 검증이 어려운 순수 파라미터 언어 모델의 한계를 보완하기 위해 2020년 5월 22일 Lewis 등의 논문에서 정립됐다.[1] 원논문은 사전학습 생성 모델에 밀집 패시지 검색(Dense Passage Retrieval, DPR) 기반 외부 벡터 색인을 결합하고, 문서 전체 시퀀스 단위로 조건화하는 방식(RAG-Sequence)과 토큰 단위로 조건화하는 방식(RAG-Token)을 비교했다.[1][2]

## 연구 발전: In-Context RAG·Self-RAG·GraphRAG

초기 공동 학습 방식 이후 RAG는 다양한 구조로 확장됐다. 2023년 1월 Ram 등의 인컨텍스트 검색 증강 언어 모델(In-Context RALM) 연구는 언어 모델을 재학습하지 않고 검색 문서를 프롬프트에 직접 넣는 것만으로 성능을 높일 수 있음을 보였다.[3]

이후 2023년 10월 **Self-RAG**(Asai 등)는 모델이 검색 필요 여부와 생성 응답의 타당성을 스스로 평가하는 구조를 제안했고,[4] 2024년 4월 **GraphRAG**(Edge 등)는 문서 집합에서 개체 그래프와 커뮤니티 요약을 구축해 전역 요약 질의에 대응했다.[6] 2023년 12월 종설(Gao 등)은 이러한 흐름을 단순(Naive)·고급(Advanced)·모듈형(Modular) RAG로 정리했다.[5]

## 실서비스 검색 색인과 지식 베이스 구현

마이크로소프트 런(Azure AI Search)과 AWS(Amazon Bedrock Knowledge Bases) 공식 문서에 소개된 실서비스 RAG 파이프라인은 기업 문서를 검색 색인이나 지식 베이스로 색인화한 뒤, 사용자 질의와 관련된 근거 구절을 추출해 언어 모델 프롬프트에 넣어 출처 기반 답변을 생성한다.[7][8]

## 검색과 생성의 분리 평가 및 구현 유의점

RAG 오류는 검색기가 관련·최신 문서를 찾지 못한 경우와, 올바른 문서를 찾고도 언어 모델이 근거와 어긋난 답변을 생성한 경우로 나뉜다.[5][7] 따라서 검색 자료의 관련성·재현율·최신성과 생성 답변의 근거 일치 여부(faithfulness)를 별도로 평가해야 한다.[5]

서로 다른 논문의 정확도 수치는 데이터셋과 평가 설정을 통일하지 않으면 직접 비교할 수 없으며, 실제 서비스에서는 문서 접근 권한(ACL) 준수와 색인 업데이트 지연 여부도 구현별로 검증해야 한다.[5][7][8]

## 자주 묻는 질문

### RAG는 무엇을 검색해 어떻게 답변에 반영하나요?

외부 검색 색인이나 지식 베이스에서 사용자 질문과 관련된 문서 구절을 찾아 언어 모델의 입력 문맥에 넣어 줌으로써 근거에 기반한 답변을 생성합니다. [1][7][8]

### 검색 성공 여부와 답변 정확성을 왜 따로 평가하나요?

검색기가 엉뚱하거나 오래된 자료를 가져온 오류와, 올바른 자료를 가져왔는데도 언어 모델이 근거를 무시·왜곡한 오류를 구분해야 원인을 고칠 수 있기 때문입니다. [5][7]

### In-Context RAG, Self-RAG, GraphRAG는 어떻게 다른가요?

In-Context RAG는 재학습 없이 검색 결과를 프롬프트에 넣고, Self-RAG는 모델이 검색 여부와 응답을 스스로 비평하며, GraphRAG는 문서 전체의 개체 그래프를 구축해 요약합니다. [3][4][6]

### 서로 다른 RAG 논문의 성능 수치를 바로 비교할 수 있나요?

아니요. 데이터셋, 검색기, 생성 모델, 평가 기준이 다르면 직접 비교할 수 없으며, 실서비스에서는 문서 접근 권한과 색인 갱신 지연도 별도로 확인해야 합니다. [5][7]

## 인용 문장

- 2020년 5월 22일 Lewis 등의 원논문은 사전학습 생성 모델과 밀집 벡터 색인(DPR)을 결합해 시퀀스·토큰 단위 검색 활용 방식을 비교했다. [1][2]
- 후속 연구로 재학습 없는 프롬프트 주입(In-Context RALM), 자가 평가형 Self-RAG, 문서 구조 기반 GraphRAG가 발표됐다. [3][4][6]
- Azure AI Search와 AWS Bedrock Knowledge Bases 등은 검색 색인이나 지식 베이스에서 관련 근거를 뽑아 언어 모델 답변에 반영한다. [7][8]
- RAG 평가에서는 검색 자료의 관련성·최신성과 생성 답변의 근거 일치 여부를 분리해 측정해야 한다. [5][7]

## 연표

- 2020-04-10: Karpukhin 등이 밀집 패시지 검색(DPR, arXiv:2004.04906) 논문을 공개했다. [2]
- 2020-05-22: Lewis 등이 검색 증강 생성(RAG, arXiv:2005.11401) 원논문을 발표했다. [1]
- 2023-01-31: Ram 등이 재학습 없는 In-Context RALM(arXiv:2302.00083)을 발표했다. [3]
- 2023-10-17: Asai 등이 자가 평가·검색 제어 기법인 Self-RAG(arXiv:2310.11511)를 발표했다. [4]
- 2024-04-24: Edge 등이 문서 그래프 기반 요약 기법인 GraphRAG(arXiv:2404.16130)를 발표했다. [6]

## 출처

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. 게시일 2020-05-22. https://arxiv.org/abs/2005.11401 (확인일 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. 게시일 2020-04-10. https://arxiv.org/abs/2004.04906 (확인일 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. 게시일 2023-01-31. https://arxiv.org/abs/2302.00083 (확인일 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. 게시일 2023-10-17. https://arxiv.org/abs/2310.11511 (확인일 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. 게시일 2023-12-18. https://arxiv.org/abs/2312.10997 (확인일 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. 게시일 2024-04-24. https://arxiv.org/abs/2404.16130 (확인일 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. 게시일 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (확인일 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). 게시일 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (확인일 2026-12-04; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "검색 증강 생성(RAG)." 버전 73287f6f, 2026-12-04. https://mimirwiki.com/ko/wiki/retrieval-augmented-generation

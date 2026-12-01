---
title: "벨제로 (Bel-0)"
subtitle: "완전 동형 암호(FHE)로 암호화된 입력에서 Meta Llama 3.1 8B Instruct를 실행하는 벨포트 랩스 연구 프리뷰"
canonical_url: https://mimirwiki.com/ko/wiki/bel-0
language: ko
page_class: entity
revision_sha256: e57d8f78c5939f6c1f462ea0a0b55d8e3253077e0601d6aeb37f78564e52ca56
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/bel-0.md
  txt: https://mimirwiki.com/ko/wiki/bel-0.txt
  json: https://mimirwiki.com/ko/wiki/bel-0.json
  jsonld: https://mimirwiki.com/ko/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# 벨제로 (Bel-0)

> 벨제로(Bel-0)는 2026년 11월 30일 벨포트 랩스가 공개한 128비트 완전 동형 암호(FHE) 기반 Llama 3.1 8B Instruct 연구 프리뷰이다. NVIDIA B200 GPU 8개 기준 첫 토큰 4.8초·초당 1.7토큰을 보고했으며, 입력 128토큰·총 513토큰 제한, 공유 키 사용(테스트 데이터용), 계산 정확성 증명 미제공이라는 한계를 갖는다.

벨제로(Bel-0)는 벨포트 랩스(Belfort Labs)가 2026년 11월 30일 공개한 연구 프리뷰로, 완전 동형 암호(fully homomorphic encryption, FHE)를 사용해 암호화된 프롬프트 상태에서 메타의 Llama 3.1 8B Instruct 대형언어모델을 직접 실행한다. 클라이언트가 질문을 암호화해 전송하면 서버가 평문 질문·중간 활성화값·응답을 보지 못한 채 암호문 상태로 추론을 수행하고 클라이언트가 결과를 복호화한다. 공개 프리뷰는 모든 사용자가 하나의 비밀 키를 공유하고 한 번에 요청 1건(입력 최대 128토큰, 입출력 합계 최대 513토큰)만 처리하므로 테스트 데이터 전용으로 안내된다.

**다른 이름:** Bel-0, Belfort Bel-0, Bel-Zero

## 핵심 정보

- **개발사 및 공개일:** 벨포트 랩스 (2026-11-30 공개 연구 프리뷰) [1]
- **기반 언어 모델:** Meta Llama 3.1 8B Instruct (2024-07-23 출시) [2]
- **적용 암호 기술:** 128비트 완전 동형 암호(FHE) [4]
- **자체 측정 속도 (B200 8개):** 첫 토큰 4.8초, 생성 초당 1.7토큰 (개발사 측정) (기준 2026-11-30) [4]
- **프리뷰 사용 제한:** 동시 1건, 입력 128·총 513토큰, 공유 비밀 키 (기준 2026-11-30) [5]

## 기본 정보

- **개발사:** 벨포트 랩스(Belfort Labs) [1]
- **공개일:** 2026년 11월 30일 (연구 프리뷰) [1]
- **기반 모델:** Meta Llama 3.1 8B Instruct [7]
- **암호화 방식:** 완전 동형 암호(FHE, 128비트 보안 수준) [4]
- **측정 하드웨어:** NVIDIA B200 GPU 8개 [4]
- **프리뷰 키 구조:** 단일 공유 비밀 키 (테스트 데이터 전용, 키당 평가키 ~45GB) [5]

## 벨제로(Bel-0)의 완전 동형 암호(FHE) 추론 원리

벨제로(Bel-0)는 미국 국립표준기술연구소(NIST) 개인정보 강화 암호 프로젝트에서 다루는 완전 동형 암호(FHE, 암호문을 복호화하지 않고 직접 연산하는 기술)를 메타의 Llama 3.1 8B Instruct 모델에 적용한다.[2][6][7] 벨포트 연구 보고서 그림 6의 작동 순서에 따르면, 클라이언트가 입력 프롬프트를 로컬에서 암호화해 보내면 서버가 평문 입력·중간 활성화값·응답을 전혀 읽지 못한 상태로 트랜스포머 연산을 수행하고, 암호화된 출력 토큰을 클라이언트에서 복호화한다.[2][3]

벨포트는 FHE가 서버로부터 내용의 기밀성을 보호하지만 요청 시각·네트워크 주소·크기 같은 일반 클라우드 메타데이터는 서버에 노출되며, 암호화 전 평문과 키를 다루는 클라이언트 소프트웨어에 대한 신뢰는 여전히 필요하다고 설명한다.[5]

## 벨제로 개발사 측정 성능·정확도 및 비용 조건

벨포트 랩스가 **NVIDIA B200 GPU 8개** 구성과 **128비트 보안 수준**에서 측정한 결과, 벨제로는 암호화 프롬프트 수신 후 **첫 토큰까지 4.8초**(prefill), 이후 **초당 1.7토큰**(토큰당 약 590ms, 100토큰 응답에 약 1분)의 생성 속도를 기록했다.[4] 이 수치는 단어가 아닌 토큰 기준이며 해당 B200 8개 구성의 특정 측정치로, 다른 하드웨어의 일반 성능과는 구분된다.[4]

출력 일치도 시험에서 벨제로는 평문 Llama 3.1 8B와 비교해 0.028%의 경우에서만 다른 다음 토큰을 선택했다(로짓 차이 0.015 이하 근접 사례).[4] 원문 결과 그림 9의 비용 비교(달러당 최대 2,800토큰 추정)는 단일 요청 프리뷰가 아니라 2027년 상용 배포를 목표로 여러 사용자가 B200 1개를 공유하는 다중 사용자 서빙 조건을 전제로 산출됐다.[4][5]

## 벨제로 공개 프리뷰의 제약 사항과 보안 경계

벨포트 랩스의 제한 사항 문서와 2026년 11월 30일 WIRED 취재는 현재 공개 프리뷰의 명확한 경계를 세 가지로 정리한다.[5][8] - **단일 요청 및 토큰 상한**: 암호화된 KV 캐시 메모리 증가 문제로 한 번에 요청 1건만 처리하며, 입력 최대 **128토큰**, 입출력 합계 최대 **513토큰**으로 제한되고 대화 기록은 유지되지 않는다.[5] - **공유 비밀 키 사용**: 키마다 약 45GB의 평가 키 저장이 필요한 부담을 줄이기 위해 공개 프리뷰의 모든 사용자가 동일한 비밀 키(생성 시드 공개)를 공유한다. 따라서 프리뷰 암호문을 확보한 누구나 복호화할 수 있어 테스트 데이터 전용이다.[5] - **계산 정확성 증명 부재**: 벨제로는 데이터 기밀성만 보장하며, 서버가 요청받은 모델을 실제로 정직하게 계산했음을 암호학적으로 검증하는 기능은 포함하지 않는다.[5]

## 벨제로 자료 범위와 미확인 사항

이 벨제로(Bel-0) 문서의 성능 수치와 제약 조건은 2026년 12월 1일 직접 확인한 벨포트 랩스 블로그·연구 보고서, NIST FHE 프로젝트 페이지, Meta Llama 3.1 8B Instruct 모델 카드, WIRED 보도에 근거한다.[1][2][3][4][5][6][7][8] 사용자별 개별 키를 적용한 다중 사용자 운영 결과, 독립 제3자 성능 재현, 상용 출시 일정과 가격, 긴 문맥·다중 대화 지원, 그리고 기업이 주장하는 최초 사례 여부는 독립적으로 확인되지 않은 미확인 사항이다.[4][5]

## 자주 묻는 질문

### 벨제로(Bel-0)는 무엇이며 어떤 모델을 기반으로 하나요?

2026년 11월 30일 벨포트 랩스가 공개한 연구 프리뷰로, 128비트 완전 동형 암호(FHE)를 이용해 암호화된 프롬프트 상태에서 Meta의 Llama 3.1 8B Instruct 모델을 실행합니다. [1][2][4]

### 벨제로 공개 프리뷰에 민감한 실제 데이터를 입력해도 안전한가요?

아닙니다. 공개 프리뷰는 모든 사용자가 시드가 공개된 단일 비밀 키를 공유하므로 암호문을 얻은 누구나 복호화할 수 있으며, 벨포트는 테스트 데이터 전용으로 안내합니다. [2][5]

### 벨제로의 암호화 추론 속도는 어느 정도인가요?

NVIDIA B200 GPU 8개·128비트 보안 기준 개발사 측정에서 첫 토큰까지 4.8초, 생성 속도 초당 1.7토큰(100토큰당 약 1분)이며 평문 Llama 3.1 8B 대비 다음 토큰 차이는 0.028%로 보고되었습니다. [4]

### 벨제로는 서버가 올바르게 계산했는지도 검증해 주나요?

아닙니다. 벨제로는 프롬프트와 응답의 기밀성을 보호하지만, 서버가 요청된 모델을 정확히 실행했음을 증명하는 계산 검증 기능은 현 프리뷰에 포함되어 있지 않습니다. [5]

## 인용 문장

- 2026년 11월 30일 벨포트 랩스는 128비트 완전 동형 암호(FHE)로 암호화된 입력에서 Meta Llama 3.1 8B Instruct를 실행하는 연구 프리뷰 Bel-0를 공개했다. [1][2][4]
- 개발사 측정에서 NVIDIA B200 GPU 8개 기준 Bel-0는 첫 토큰까지 4.8초, 이후 초당 1.7토큰의 속도를 기록했다. [4]
- Bel-0 공개 프리뷰는 한 번에 요청 1건만 처리하며 입력 최대 128토큰, 입출력 합계 최대 513토큰으로 제한되고 대화 기록을 유지하지 않는다. [5]
- Bel-0 공개 프리뷰는 모든 사용자가 동일한 비밀 키를 공유해 테스트 데이터 전용이며 계산 정확성을 암호학적으로 증명하지 않는다. [5]

## 연표

- 2024-07-23: 메타가 추후 Bel-0의 기반 모델로 사용된 Llama 3.1 8B Instruct를 출시했다. [7]
- 2026-11-30: 벨포트 랩스가 FHE 기반 암호화 LLM 연구 프리뷰 Bel-0를 공개하고 성능 측정 결과와 한계를 발표했다. [1][4][5][8]

## 출처

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. 게시일 2026-11-30. https://belfortlabs.com/blog/bel-0 (확인일 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. 게시일 2026-11-30. https://bel.belfortlabs.com/about/introduction (확인일 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. 게시일 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (확인일 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. 게시일 2026-11-30. https://bel.belfortlabs.com/about/results (확인일 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. 게시일 2026-11-30. https://bel.belfortlabs.com/about/limitations (확인일 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (확인일 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). 게시일 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (확인일 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. 게시일 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (확인일 2026-12-01; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "벨제로 (Bel-0)." 버전 e57d8f78, 2026-12-01. https://mimirwiki.com/ko/wiki/bel-0

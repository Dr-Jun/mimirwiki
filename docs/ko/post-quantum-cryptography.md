---
title: "양자내성암호 (Post-Quantum Cryptography)"
subtitle: "기존 컴퓨터와 미래 양자컴퓨터의 공격 모두에 견디도록 설계한 암호 알고리즘 체계"
canonical_url: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
language: ko
page_class: concept
revision_sha256: 7ce5a1928aebcf6a18149f9481acd18601ec663ddfe22168e297cfa4ee772c93
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/ko/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# 양자내성암호 (Post-Quantum Cryptography)

> 양자내성암호(PQC)는 기존 컴퓨터와 미래 대규모 양자컴퓨터의 공격에 견디도록 설계한 암호화 및 전자서명 알고리즘 체계이다. 미국 NIST는 2024년 8월 ML-KEM, ML-DSA, SLH-DSA를 최종 표준으로 발표했고 2035년까지 양자 취약 알고리즘을 표준에서 제외할 계획이며, 2026년 12월 미국 정부 기관과 주요 기술 기업들이 전환 가속을 촉구했다.

양자내성암호(Post-Quantum Cryptography, PQC)는 기존 컴퓨터뿐만 아니라 향후 등장할 대규모 양자컴퓨터의 공격에도 전자 정보를 안전하게 보호하도록 설계한 암호 알고리즘 체계이다. 통신에 필요한 공유 비밀키를 설정하는 키 캡슐화 메커니즘(key-encapsulation mechanism, KEM)과 데이터·서명자의 진위를 확인하는 전자서명(digital signature) 방식을 포함한다. 미국 국립표준기술연구소(NIST)는 2024년 8월 13일 핵심 최종 표준 3종(FIPS 203, FIPS 204, FIPS 205)을 공개했고, 2026년 10월 최종 보고서 NIST IR 8547을 통해 전환 원칙과 일정을 제시했다.

**다른 이름:** PQC, 포스트 양자 암호, 양자내성암호

## 핵심 정보

- **최초 NIST 최종 표준:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **NIST 전환 보고서:** NIST IR 8547 (2026년 10월) [2]
- **NIST 취약 알고리즘 종료:** 2035년까지 (고위험 시스템은 조기 전환) [1]
- **핵심 기능:** 키 캡슐화(KEM) 및 전자서명 [1]

## 기본 정보

- **약어:** PQC [1]
- **분류:** 공개키 암호(public-key cryptography) [3]
- **표준화 기관:** 미국 국립표준기술연구소(NIST) [1]
- **키 캡슐화 표준:** FIPS 203 (ML-KEM) [3]
- **격자 기반 서명 표준:** FIPS 204 (ML-DSA) [4]
- **해시 기반 서명 표준:** FIPS 205 (SLH-DSA) [5]
- **전환 지침:** NIST IR 8547 (2026년 10월) [2]
- **미국 관련 정책:** 행정명령 14412, OMB 각서 M-26-15 [2]
- **대응 위협:** 고전·양자 공격 및 선(先)수집·후(後)해독 위협 [8]

## 양자내성암호 개요와 위협 모델

양자내성암호(PQC)는 미래의 대규모 양자컴퓨터가 RSA와 타원곡선암호(elliptic curve cryptography) 등 널리 쓰이는 공개키 암호 체계를 무력화할 위험에 대응하기 위해 개발되었다.[1][9] 기존 컴퓨터가 0과 1의 이진 비트를 쓰는 반면, 양자컴퓨터는 양자비트(qubit)를 사용해 금융·정부·통신·기술 기반시설을 지키는 기존 암호 체계에 대한 공격 속도를 크게 높일 수 있다.[8]

보안 당국은 공격자가 현재 암호화된 데이터를 미리 수집해 두었다가 향후 충분한 연산 능력이나 해독 기법이 확보되면 복호화하는 '선수집·후해독(Harvest Now, Decrypt Later)' 전략도 주요 위협으로 지목한다.[8] 이에 NIST는 산업계·학계·정부와 다년간 국제 표준화 사업을 진행해 제품·서비스·프로토콜 전반에서 양자 취약 알고리즘을 교체하도록 안내하고 있다.[1]

## NIST 양자내성암호 표준

미국 국립표준기술연구소(NIST)는 2024년 8월 13일 양자내성암호 도입의 핵심 기반이 되는 연방정보처리표준(FIPS) 3종을 최종 확정했다.[1] NIST는 이 세 표준의 즉각적인 도입을 권고하는 한편, 예비·대체 알고리즘 확보를 위한 추가 평가 작업도 이어 가고 있다.[1]

| 표준 | 알고리즘 | 유형 | 기반 및 매개변수 세트 | 발표일 |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | 키 캡슐화 메커니즘 | 모듈 오차학습(Module-LWE); ML-KEM-512, ML-KEM-768, ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | 전자서명 | 모듈 격자 기반 전자서명 알고리즘 | 2024-08-13 |
| FIPS 205 | SLH-DSA | 전자서명 | SPHINCS+ 기반 무상태 해시 전자서명 | 2024-08-13 |

FIPS 203은 공개 채널에서 두 주체가 대칭키 암호화와 인증에 쓸 공유 비밀키를 안전하게 설정하는 ML-KEM을 규정한다.[3] FIPS 204(ML-DSA)와 FIPS 205(SLH-DSA)는 데이터의 무단 변조 탐지, 서명자 신원 확인, 부인방지(non-repudiation)를 지원하는 전자서명 알고리즘을 규정한다.[4][5]

## 양자내성암호 전환 일정과 NIST IR 8547

NIST는 2026년 10월 최종 보고서 NIST IR 8547(Transition to Post-Quantum Cryptography Standards)을 발간해 양자 취약 암호 알고리즘에서 양자내성암호 표준으로 넘어가는 전환 방안을 제시했다.[2] 이 보고서는 연방 기관이 가장 민감한 시스템의 PQC 전환을 우선 추진하도록 지시한 미국 행정명령 14412와 예산관리국(OMB) 각서 M-26-15의 이행을 뒷받침한다.[2]

NIST IR 8547 전환 일정에 따라 NIST는 2035년까지 양자 취약 알고리즘의 사용을 중단하고 표준에서 완전히 제외할 예정이며, 고위험 시스템은 이보다 훨씬 앞서 전환해야 한다.[1] 또한 NIST 산하 국가사이버보안우수센터(NCCoE)는 취약 시스템 식별 도구 시연, 상호운용성 지원, 전환 지침 개발을 담당하는 양자내성암호 전환 사업을 운영하고 있다.[1]

## 2026년 12월 미국 정부 권고와 업계 대응

2026년 12월 초 미국 국가안보국(NSA)이 암호 방어 체계 강화와 양자내성암호 전환 가속을 촉구하고 즉각 조치가 어려운 시스템은 격리·감시하라고 권고하면서 PQC 전환이 주목받았다.[8][9] 2026년 12월 2일 백악관은 암호 및 사이버보안 역량의 최근 진전에 관한 공동성명을 게시했고, CBS 뉴스와 타임(TIME)은 NSA·국가사이버국장실(ONCD)·사이버보안 및 인프라 보안국(CISA)의 별도 공동성명이 최근 AI 발전이 배포된 암호 체계에 즉각적이고 광범위한 위협을 제기하지는 않는다고 평가했다고 보도했다.[7][8][9]

같은 날인 2026년 12월 2일 아마존(Amazon), 앤트로픽(Anthropic), 애플(Apple), 클라우드플레어(Cloudflare), 구글(Google), 마이크로소프트(Microsoft), 오픈AI(OpenAI), 오라클(Oracle) 등 기술 기업 8곳은 NIST PQC 표준 채택과 전환 가속을 촉구하는 미국 정부 지침을 지지한다는 공동성명을 발표했다.[6] 이후 클라우드플레어의 매튜 프린스 최고경영자(CEO)는 RSA와 타원곡선암호의 위험 가능성을 언급하며 자사 PQC 전환 목표를 2027년으로 앞당긴다고 밝혔고, CISA는 전력·수자원·교통·통신 등 주요 기반시설 보호를 위한 협력 안내서를 공개했다.[9]

2026년 12월 4일 기준 권고 배경으로 언급된 비공개 연구의 구체적 내용과 개별 기관의 실제 전환 완료 일정은 공개되지 않았다.[8][9]

## 자주 묻는 질문

### 양자내성암호(PQC)란 무엇인가요?

양자내성암호(PQC)는 기존 컴퓨터와 미래의 대규모 양자컴퓨터 공격 모두에서 데이터와 전자서명을 안전하게 지키도록 설계한 공개키 암호 알고리즘 체계입니다. [1][8]

### NIST가 최종 확정한 양자내성암호 표준은 무엇인가요?

NIST는 2024년 8월 13일 키 캡슐화 표준인 FIPS 203(ML-KEM), 모듈 격자 기반 전자서명 표준인 FIPS 204(ML-DSA), 무상태 해시 기반 전자서명 표준인 FIPS 205(SLH-DSA)를 최종 발표했습니다. [1][3][4][5]

### NIST는 양자 취약 암호 알고리즘을 언제까지 표준에서 제외하나요?

NIST IR 8547 전환 일정에 따라 NIST는 2035년까지 양자 취약 알고리즘의 사용을 중단하고 표준에서 제외할 계획이며, 고위험 시스템은 이보다 먼저 전환하도록 권고합니다. [1][2]

### 2026년 12월 미국 정부는 AI가 현재 암호를 이미 뚫었다고 밝혔나요?

아닙니다. NSA가 양자내성암호 전환 가속을 권고한 것과 별개로, NSA·ONCD·CISA 공동성명은 최근 AI 발전이 배포된 암호 체계에 즉각적이고 광범위한 위협을 제기하지는 않는다고 밝혔습니다. [7][8][9]

### 2026년 12월 2일 기술기업 공동성명에 참여한 기업은 어디인가요?

아마존, 앤트로픽, 애플, 클라우드플레어, 구글, 마이크로소프트, 오픈AI, 오라클 등 8개 기업이 미국 정부의 NIST PQC 전환 지침을 지지하는 공동성명을 발표했습니다. [6]

## 인용 문장

- 미국 NIST는 2024년 8월 13일 최초의 양자내성암호 최종 표준 3종인 FIPS 203(ML-KEM), FIPS 204(ML-DSA), FIPS 205(SLH-DSA)를 발표했다. [1][3][4][5]
- FIPS 203은 ML-KEM의 매개변수 세트로 ML-KEM-512, ML-KEM-768, ML-KEM-1024 세 가지를 규정한다. [3]
- NIST는 2026년 10월 발간한 최종 보고서 IR 8547의 전환 일정에 따라 2035년까지 양자 취약 알고리즘을 표준에서 제외할 계획이다. [1][2]
- 2026년 12월 2일 아마존·앤트로픽·애플·클라우드플레어·구글·마이크로소프트·오픈AI·오라클 8개사는 NIST PQC 표준 전환 가속을 지지하는 공동성명을 냈다. [6]
- NSA·ONCD·CISA 공동성명은 최근 AI 발전이 배포된 암호 체계에 즉각적이고 광범위한 위협을 제기하지는 않는다고 밝혔다. [7][8][9]

## 연표

- 2023-08-24: NIST가 FIPS 203, FIPS 204, FIPS 205 초안을 공개한다. [3][4][5]
- 2024-08-13: NIST가 핵심 양자내성암호 표준 FIPS 203(ML-KEM), FIPS 204(ML-DSA), FIPS 205(SLH-DSA)를 최종 확정한다. [1][3][4][5]
- 2026-10: NIST가 양자내성암호 전환 지침을 담은 최종 보고서 IR 8547을 발간한다. [2]
- 2026-12-02: 백악관이 암호 역량 진전 관련 공동성명을 게시하고, 기술기업 8곳이 NIST PQC 전환 가속을 지지하는 공동성명을 발표한다. [6][7]
- 2026-12-03: CBS 뉴스와 타임이 NSA 전환 권고, ONCD·NSA·CISA 공동 평가, 클라우드플레어의 2027년 전환 목표를 보도한다. [8][9]

## 출처

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (확인일 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. 게시일 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (확인일 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. 게시일 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (확인일 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. 게시일 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (확인일 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. 게시일 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (확인일 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. 게시일 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (확인일 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 게시일 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (확인일 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. 게시일 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (확인일 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. 게시일 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (확인일 2026-12-04; tier 2: academic or news)

## 이 문서 인용하기

Mimirwiki. "양자내성암호 (Post-Quantum Cryptography)." 버전 7ce5a192, 2026-12-04. https://mimirwiki.com/ko/wiki/post-quantum-cryptography

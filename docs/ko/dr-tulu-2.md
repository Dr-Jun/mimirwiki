---
title: "DR Tulu 2"
subtitle: "앨런 인공지능 연구소가 모의 검색 환경 강화학습으로 훈련해 공개한 40억 매개변수 심층 조사 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/dr-tulu-2
language: ko
page_class: entity
revision_sha256: c371fba16a5aeaadbb6b732009bcdfb8f01d260c085770333d5f1cacd70ea826
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/ko/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/ko/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/ko/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> 2026년 12월 1일 발표된 DR Tulu 2는 Qwen3.5-4B 기반의 40억 매개변수 모델 DR-Tulu2-4B를 지도 미세조정(SFT)이나 증류(distillation) 없이 강화학습(reinforcement learning, RL)으로 직접 후속 훈련한 에이전트이며, 학습용 모의 검색 환경을 자동 생성하는 별도 프레임워크 DR-Anything과 함께 공개됐다. 모델 가중치와 코드는 Apache 2.0으로, 범용 웹·과학 문헌·금융공시 3개 데이터셋은 ODC-By 라이선스로 배포됐다. Ai2는 비교한 공개 심층 조사 에이전트 중 벤치마크 10개 가운데 9개에서 최고 성적을 기록했고 모의 환경과 실시간 웹 간 성능 격차가 관찰되지 않았다고 보고했다.

DR Tulu 2(공개 모델명 DR-Tulu2-4B)는 앨런 인공지능 연구소(Allen Institute for AI, Ai2)와 대학 연구진이 개발한 공개 심층 조사 에이전트(deep research agent)로, 검색어를 여러 차례 수정하며 문서를 읽고 답변을 종합한다.

**다른 이름:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## 핵심 정보

- **개발 주체:** Allen Institute for AI (Ai2) 및 대학 공동 연구진 [4]
- **발표일:** 2026년 12월 1일 [1]
- **기반 모델 및 규모:** Qwen3.5-4B (밀집 40억 매개변수, 128K 문맥) [4]
- **학습 방식:** DR-Anything 모의 검색 환경 직접 강화학습(RL) [1]
- **라이선스:** 모델·코드 Apache 2.0 (데이터셋 ODC-By 별도) [4]

## 기본 정보

- **프로젝트명:** DR Tulu 2 (모델: DR-Tulu2-4B) [1]
- **환경 프레임워크:** DR-Anything (모의 검색 환경 생성기) [1]
- **개발 기관:** Ai2, 워싱턴대, 워털루대, 카네기멜런대 [4]
- **발표일:** 2026년 12월 1일 [1]
- **기반 모델:** Qwen3.5-4B [4]
- **매개변수:** 40억 개 (밀집형) [4]
- **학습 롤아웃 조건:** 128K 토큰 문맥, 롤아웃당 최대 150회 도구 호출 [4]
- **공개 환경 분야:** 범용 웹, 과학 문헌, 금융공시 [1]
- **모델 라이선스:** Apache 2.0 [4]
- **데이터셋 라이선스:** ODC-By (웹·과학·금융 3종) [5]

## DR Tulu 2 개요 및 2026년 12월 공개

DR Tulu 2는 2026년 12월 1일 앨런 인공지능 연구소(Ai2)가 워싱턴대학교, 워털루대학교, 카네기멜런대학교 연구진과 함께 공개한 심층 조사 에이전트 프로젝트로, Ai2의 Beyond the Model 주간 4건의 공개 연구 발표 중 두 번째다. 이번 공개에는 40억 매개변수 모델 DR-Tulu2-4B, 모의 환경 생성 프레임워크 DR-Anything, 훈련·평가 코드, 기술 보고서, 3개 도메인 조사 환경이 포함됐다.[1][4]

Ai2는 에이전트 모델과 환경 프레임워크를 구분해 설명한다. DR-Tulu2-4B는 여러 차례 검색 질의를 던지고 문서를 열어 근거를 종합하는 모델이며, DR-Anything은 해당 모델을 훈련할 질문·채점 검증기(verifier)·로컬 문서 저장소를 자동으로 구축하는 별도 프레임워크다.[1][2]

## DR Tulu 2와 DR-Anything 모의 검색 환경 강화학습

심층 조사 에이전트를 실시간 상용 웹 검색 API로 강화학습하면 질의당 API 비용, 호출 속도 제한(rate limit), 네트워크 지연이 병목으로 작용한다. DR-Anything은 문서 집합과 소수의 초기(seed) 질문만으로 근거 기반 훈련 질문과 검증기를 합성하고, 에이전트가 조회할 만한 웹 페이지를 로컬 BM25 색인 저장소로 미리 확장해 오프라인에서 검색을 모의한다.[1][2][3]

DR-Tulu2-4B는 교사 모델 증류나 지도 미세조정(SFT)을 거치지 않고 Qwen3.5-4B에 강화학습을 직접 적용해 훈련했다. 허깅페이스 모델 카드에 따르면 밀집 40억 매개변수 구조로 128K 토큰 문맥과 롤아웃당 최대 150회 도구 호출 조건에서 로컬 검색 및 웹 터미널 도구를 사용하도록 학습됐다.[4]

## DR Tulu 2 공개 벤치마크 성적과 학습 효율

Ai2 연구진은 기술 보고서(Figure 1, Table 1)와 공식 블로그에서 DR-Tulu2-4B가 범용 웹·금융·과학 분야 10개 벤치마크 가운데 9개에서 비교한 공개 심층 조사 에이전트 중 최고 성적을 기록했다고 밝혔다. 10개 벤치마크 평균에서 페이지 요약기를 포함한 Tongyi DeepResearch보다 9.7점 높았고, 규모가 훨씬 큰 Nemotron 3 Super 120B-A12B 기반 에이전트보다 평균 8점 이상 앞섰다고 보고했다.[1][2]

기술 보고서 Figure 4(a)의 3개 과제 비교에서 200회 학습 업데이트 기준 모의 환경 학습은 평균 38.2점, 실시간 웹 학습은 35.4점을 기록해 모의 환경에서 실시간 웹으로 옮길 때의 성능 저하(sim-to-real gap)가 관찰되지 않았다고 설명했다. 또한 오프라인 검색 전환으로 롤아웃당 검색 대기 시간은 233배 단축(186초에서 0.8초)되고 실험 검색 API 비용은 260배 절감(4,548달러에서 17.52달러)됐다고 보고했다.[2]

## DR Tulu 2 공개 산출물, 라이선스 및 미확인 한계

DR-Tulu2-4B 가중치와 GitHub 저장소의 Prime-RL 훈련 레시피, Verifiers 평가 클라이언트, 로컬 BM25 색인 도구는 Apache 2.0 라이선스로 공개됐으며 연구·교육 목적의 Ai2 책임 있는 사용 지침을 따른다. 허깅페이스에 함께 공개된 3개 환경 데이터셋(allenai/dr-tulu2-web, allenai/dr-tulu2-science, allenai/dr-tulu2-finance)은 개별 카드 기준 ODC-By 라이선스가 적용된다.[3][4][5][6][7]

2026년 12월 2일 기준 모든 벤치마크 수치와 비용 절감 폭은 Ai2 자체 기술 보고서와 실험 환경에서 나온 결과다. 외부 기관의 독립 재현, 영어 외 언어와 새로운 문서 조건에 대한 일반화 성능, 실험용 검색 API 비용을 제외한 실제 서비스 총운영비용은 아직 확인되지 않았다.[2]

## 자주 묻는 질문

### DR Tulu 2와 DR-Anything은 어떻게 다른가요?

DR Tulu 2(모델명 DR-Tulu2-4B)는 검색과 문서 읽기를 반복해 답을 작성하는 40억 매개변수 심층 조사 에이전트 모델입니다. DR-Anything은 이 모델을 훈련하기 위한 질문, 채점 검증기, 로컬 모의 검색 환경을 자동으로 만드는 별도 프레임워크입니다. [1][2]

### DR-Tulu2-4B는 어떤 기반 모델과 학습 방식을 사용했나요?

Qwen3.5-4B를 출발점으로 지도 미세조정(SFT)이나 대형 교사 모델의 증류 없이 모의 검색 환경에서 강화학습(RL)을 직접 적용해 훈련했습니다. [4]

### 모의 환경 학습이 실시간 웹 학습과 비교해 어떤 차이를 보였나요?

Ai2 기술 보고서 Figure 4(a)의 3개 과제 200회 업데이트 기준 모의 환경 학습은 평균 38.2점, 실시간 웹 학습은 35.4점을 기록했습니다. 보고서는 검색 대기 시간이 233배 줄고 실험 검색 비용이 4,548달러에서 17.52달러로 낮아졌다고 밝혔습니다. [2]

### 모델과 데이터셋의 라이선스는 동일한가요?

다릅니다. DR-Tulu2-4B 가중치와 GitHub 코드는 Apache 2.0 라이선스이지만, 허깅페이스에 공개된 웹·과학·금융 3개 데이터셋은 각각 ODC-By 라이선스가 적용됩니다. [3][4][5][6][7]

## 인용 문장

- Ai2는 2026년 12월 1일 DR Tulu 2(DR-Tulu2-4B)와 DR-Anything을 공개하며 코드, 기술 보고서, 웹·과학·금융 3개 조사 환경을 함께 배포했다. [1][2][3]
- DR-Tulu2-4B는 Qwen3.5-4B에 SFT와 증류 없이 강화학습을 직접 적용했으며 128K 문맥과 롤아웃당 최대 150회 도구 호출 조건으로 훈련됐다. [4][1]
- Ai2는 비교한 공개 심층 조사 에이전트 기준 벤치마크 10개 중 9개에서 최고 성적을 기록했고 Tongyi DeepResearch보다 평균 9.7점 높았다고 보고했다. [1][2]
- 기술 보고서 Figure 4(a)의 200회 업데이트 비교에서 모의 환경 학습은 38.2점, 실시간 웹 학습은 35.4점이었고 실험 검색 속도는 233배, 비용은 260배 절감됐다. [2]
- DR-Tulu2-4B 가중치와 코드는 Apache 2.0, 웹·과학·금융 3개 데이터셋은 ODC-By 라이선스로 배포된다. [4][3][5][6][7]

## 연표

- 2026-12-01: 앨런 인공지능 연구소(Ai2)와 대학 공동 연구진이 DR Tulu 2(DR-Tulu2-4B), DR-Anything, 기술 보고서, Apache 2.0 코드·가중치 및 ODC-By 데이터셋 3종을 공개했다. [1][2][3][4]

## 출처

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). 게시일 2026-12-01. https://allenai.org/blog/dr-tulu2 (확인일 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). 게시일 2026-12-01. https://allenai.org/papers/dr-tulu2 (확인일 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). 게시일 2026-12-01. https://github.com/allenai/dr-tulu2 (확인일 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. 게시일 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (확인일 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. 게시일 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (확인일 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. 게시일 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (확인일 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. 게시일 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (확인일 2026-12-02; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "DR Tulu 2." 버전 c371fba1, 2026-12-02. https://mimirwiki.com/ko/wiki/dr-tulu-2

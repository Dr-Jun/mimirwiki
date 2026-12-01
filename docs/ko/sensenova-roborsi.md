---
title: "센스노바 로보RSI (SenseNova RoboRSI)"
subtitle: "시각·언어·행동(VLA) 정책과 코드 기반 제어를 결합한 센스타임의 27B 오픈소스 로봇 AI 프레임워크"
canonical_url: https://mimirwiki.com/ko/wiki/sensenova-roborsi
language: ko
page_class: entity
revision_sha256: 488d65da7e33ee1bef5ea687cddfb8f05dffef660dff12c23b354e7dccce015d
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/ko/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/ko/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/ko/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# 센스노바 로보RSI (SenseNova RoboRSI)

> 센스노바 로보RSI는 2026년 11월 센스타임이 공개한 27B 매개변수 오픈 로봇 모델(SenseNova-RoboRSI-27B)과 실행 프레임워크로, VLA 정책과 코드 기반 직접 제어를 결합한다. 개발사 발표 기준 RoboDojo 모의 벤치마크 34.7점(프리뷰 10.0점 대비 3.47배), 실물 Piper X 블록 쌓기 10회 중 9회·Piper 집기-놓기 10회 중 6회 성공을 기록했다.

센스노바 로보RSI(SenseNova RoboRSI)는 센스타임(SenseTime) 산하 센스노바 팀이 2026년 11월 말 공개한 체화 AI(embodied AI) 로봇 연구 프레임워크이자 270억(27B) 매개변수 오픈 모델(`SenseNova-RoboRSI-27B`)이다. 과제별 사전 정의 시각·언어·행동(VLA) 기술에 주로 의존했던 이전 프리뷰 버전과 달리, 정식 공개판은 통합 도구 세트를 통해 VLA 호출과 코드 기반 정책(Code as Policy) 직접 제어를 결합해 모델이 제안된 동작을 검토하거나 직접 코드를 작성해 그리퍼를 제어할 수 있도록 설계됐다. 센스타임은 RoboDojo 모의 평가 평균 34.7점과 함께 Piper·Piper X 실물 로봇 팔 시험 결과를 공개했다.

**다른 이름:** SenseNova RoboRSI, SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## 핵심 정보

- **개발사:** 센스타임 (SenseTime / OpenSenseNova) [2]
- **모델 규모 및 공개일:** SenseNova-RoboRSI-27B 정식판 (2026-11-25~27) (기준 2026-11-30) [1]
- **제어 아키텍처:** 모델-하네스 공진화 기반 VLA + 코드 정책 통합 [1]
- **RoboDojo 모의 평가:** 평균 34.7점 (프리뷰 10.0점의 3.47배, 개발사 발표) (기준 2026-11-26) [2]
- **실물 로봇 시험 결과:** Piper X 블록 쌓기 9/10회, Piper 집기-놓기 6/10회 (기준 2026-11-26) [2]

## 기본 정보

- **개발사:** 센스타임 (SenseTime / SenseNova) [2]
- **공개 모델명:** SenseNova-RoboRSI-27B [5]
- **공개 일정:** 2026-11-25(블로그), 11-26(보도), 11-27(HF 모델카드) [1]
- **핵심 방식:** 통합 도구 세트 기반 VLA + Code as Policy [1]
- **모의 벤치마크:** RoboDojo (양팔 로봇 조작 평가) [6]
- **공개 저장소:** GitHub (OpenSenseNova) 및 Hugging Face (sensenova) [3]

## 센스노바 로보RSI의 VLA와 코드 기반 정책 결합 구조

센스노바 로보RSI(SenseNova RoboRSI)는 센스타임 센스노바 팀이 모델과 실행 하네스의 공진화(model-harness co-evolution)를 통해 체화 에이전트를 구축·평가·개선하기 위해 공개한 통합 프레임워크이다.[1][3][4] 이전 `SenseNova-RoboRSI-27B-Preview` 버전은 개별 과제별로 작성된 기술에 맞춰 시각·언어·행동(vision-language-action, VLA) 정책을 호출하는 방식에 주로 의존했다.[1][2]

2026년 11월 25~26일 공개된 `SenseNova-RoboRSI-27B` 정식판에서는 모든 과제에 동일한 통합 도구 세트를 부여했다.[1][2] 이에 따라 27B 모델은 실행 피드백을 보며 언제 VLA 정책을 호출할지, VLA가 제안한 궤적 중 필요한 구간만 실행할지, 아니면 직접 제어 코드를 작성해 로봇 그리퍼를 이동하고 후속 동작을 조율할지 자율적으로 선택할 수 있다.[1][2][4]

## RoboDojo 모의 평가와 실물 로봇 시험 결과 구분

센스노바 로보RSI 공식 자료는 **시뮬레이션 평가**와 **실물 로봇 시험**을 장비와 평가 조건에 따라 구분해 제시한다.[2][5][6]

- **모의 벤치마크(RoboDojo)**: RoboDojo는 물체 상호작용, 공간 추론, 기억, 장기(long-horizon) 과제를 아우르는 양팔 로봇 조작 시뮬레이션 벤치마크이다.[6] 센스타임 발표에 따르면 `SenseNova-RoboRSI-27B` 정식판은 RoboDojo 평균 **34.7점**을 기록해 프리뷰 버전(10.0점)의 3.47배에 도달했으며, RoboDojo 팀이 기록한 GPT-6-Astra 점수를 웃돌았다.[2]
- **실물 로봇 시험(sim-to-real)**: 시뮬레이션에서 학습한 가중치를 그대로 적용한 실물 시험에서 **Piper X** 로봇 팔의 블록 쌓기 과제 **10회 중 9회**, **Piper** 로봇 팔의 다양한 물체 집기-놓기(pick and place) 과제 **10회 중 6회** 성공을 보고했다.[2]

## 센스노바 로보RSI 공개 저장소와 모델 카드

센스타임은 센스노바 로보RSI 프레임워크 코드, 벤치마크 연동 도구, 27B 모델 가중치를 깃허브와 허깅페이스에 공개했다.[3][4][5][6] 깃허브 저장소(`OpenSenseNova/SenseNova-RoboRSI`)에는 기술 문서(`docs/sensenova-roborsi-27b.md`)와 RoboDojo 평가 연동 안내(`benchmarks/robodojo/README.md`)가 수록돼 있으며, 허깅페이스에는 `sensenova/SenseNova-RoboRSI-27B` 모델 카드(2026년 11월 27일 갱신)와 11월 25일자 기술 블로그가 게시됐다.[1][3][4][5][6]

## 센스노바 로보RSI 자료 범위와 미확인 사항

이 센스노바 로보RSI 문서의 성능 수치와 구조 설명은 2026년 11월 30일 직접 확인한 센스타임 공식 보도자료, 허깅페이스 블로그·모델 카드, 깃허브 문서에 근거한다.[1][2][3][4][5][6] 다른 현장 환경·로봇 하드웨어에서의 독립 제3자 재현 결과와 장기간 연속 운용 안정성은 미확인 상태이다.[2]

## 자주 묻는 질문

### 센스노바 로보RSI(SenseNova RoboRSI)는 어떤 프레임워크인가요?

센스타임이 공개한 체화 AI 프레임워크이자 27B 매개변수 오픈 모델(SenseNova-RoboRSI-27B)로, 시각·언어·행동(VLA) 정책 호출과 코드 기반 직접 로봇 제어를 하나의 도구 세트로 결합합니다. [1][2][3]

### 공개 자료에서 모의 시험과 실물 로봇 시험은 어떻게 구분되나요?

시뮬레이션에서는 양팔 조작 벤치마크인 RoboDojo 평균 34.7점(프리뷰 10.0점 대비 상승)을 기록했고, 실물 로봇에서는 시뮬레이션 가중치를 적용해 Piper X 블록 쌓기 9/10회, Piper 집기-놓기 6/10회 성공을 보고했습니다. [2][6]

### 프리뷰 버전과 정식 공개판(Full Release)의 핵심 차이는 무엇인가요?

프리뷰 버전은 과제별로 사전 정의된 VLA 기술 호출에 주로 의존했으나, 정식판은 통합 도구 세트를 제공해 모델이 VLA 호출, 일부 궤적 실행, 직접 코드 작성 제어를 상황에 맞게 자율 선택합니다. [1][2]

### 센스노바 로보RSI 모델 가중치와 평가 코드는 어디서 확인할 수 있나요?

프레임워크와 RoboDojo 연동 문서는 GitHub(OpenSenseNova/SenseNova-RoboRSI)에, 27B 모델 가중치와 모델 카드는 Hugging Face(sensenova/SenseNova-RoboRSI-27B)에 공개되어 있습니다. [3][5][6]

## 인용 문장

- SenseNova-RoboRSI-27B는 센스타임이 공개한 27B 매개변수 체화 AI 모델로 VLA 정책과 코드 기반 제어를 통합한다. [1][2]
- 센스타임은 SenseNova-RoboRSI-27B가 RoboDojo 모의 벤치마크에서 평균 34.7점(프리뷰 10.0점의 3.47배)을 기록했다고 발표했다. [2]
- 시뮬레이션 학습 가중치를 적용한 실물 시험에서 Piper X 로봇 팔 블록 쌓기 10회 중 9회, Piper 로봇 팔 집기-놓기 10회 중 6회 성공이 보고됐다. [2]
- RoboDojo는 물체 상호작용, 공간 추론, 기억, 장기 과제를 대상으로 양팔 로봇 조작을 평가하는 벤치마크이다. [6]

## 연표

- 2026-11-25: 센스노바 팀이 VLA와 코드 기반 정책 통합을 다룬 허깅페이스 기술 블로그를 공개했다. [1]
- 2026-11-26: 센스타임이 RoboDojo 34.7점 및 Piper·Piper X 실물 시험 결과를 담은 SenseNova-RoboRSI-27B 정식 공개를 발표했다. [2]
- 2026-11-27: 허깅페이스 sensenova/SenseNova-RoboRSI-27B 모델 카드와 깃허브 벤치마크 문서가 갱신됐다. [3][5]

## 출처

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). 게시일 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (확인일 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. 게시일 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (확인일 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (확인일 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (확인일 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). 게시일 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (확인일 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "센스노바 로보RSI (SenseNova RoboRSI)." 버전 488d65da, 2026-11-30. https://mimirwiki.com/ko/wiki/sensenova-roborsi

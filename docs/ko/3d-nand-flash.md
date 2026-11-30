---
title: "3차원 낸드 플래시 (3D NAND)"
subtitle: "메모리 셀을 수직으로 적층해 저장 밀도를 높이는 비휘발성 플래시 메모리 구조"
canonical_url: https://mimirwiki.com/ko/wiki/3d-nand-flash
language: ko
page_class: concept
revision_sha256: 18d25e99491821d6d9c529b929beef11692f3f9e43bed0c95c3f6d33a4744105
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/ko/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/ko/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/ko/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# 3차원 낸드 플래시 (3D NAND)

> 3차원 낸드 플래시(3D NAND)는 메모리 셀을 수직 적층해 저장 밀도를 높이는 비휘발성 메모리 기술이다. SK하이닉스의 321단 QLC 클라이언트 SSD(1TB·2TB) 상용 공급과 별개로, ISSCC 2027 사전 프로그램에는 SK하이닉스 375단, 삼성전자 5XX단, 솔리다임 240단 PLC 연구 논문이 등재됐다.

3차원 낸드 플래시(3D NAND flash)는 평면 미세화에만 의존하지 않고 메모리 셀을 수직으로 수십~수백 단 쌓아 단위 면적당 저장 용량을 높이는 비휘발성 반도체 메모리 구조이다. 삼성전자, SK하이닉스, 키옥시아(KIOXIA), 솔리다임(Solidigm) 등 주요 제조사는 수직 적층과 셀당 다중 비트 저장 방식(TLC 3비트, QLC 4비트, PLC 5비트)을 결합해 AI PC와 데이터센터용 솔리드스테이트드라이브(SSD) 밀도를 높이고 있다. 2026년 11월 30일 기준 시장 동향은 SK하이닉스의 321단 QLC 클라이언트 SSD 상용 공급과 ISSCC 2027 사전 프로그램에 수록된 차세대 적층 학회 발표로 구분된다.

**다른 이름:** 3D NAND Flash, 3D NAND, V-NAND, BiCS FLASH

## 핵심 정보

- **메모리 분류:** 수직 적층형 비휘발성 낸드 플래시 [6]
- **셀당 비트 구분:** SLC(1비트), MLC(2), TLC(3), QLC(4), PLC(5) [3]
- **SK하이닉스 321단 QLC 공급:** PQC21 cSSD(1TB·2TB), 2026년 4월 델 공급 개시 (기준 2026-11-30) [3]
- **ISSCC 2027 세션 30 논문:** SK하이닉스 375단, 삼성 5XX단, 솔리다임 240단 PLC (기준 2026-11-23) [1]
- **cSSD 내 QLC 비중 전망:** IDC 전망 2025년 22%에서 2027년 61%로 확대 (기준 2026-04-08) [3]

## 기본 정보

- **기술 분류:** 3차원 비휘발성 플래시 메모리 [6]
- **초기 3D 상용화 (키옥시아):** 2007년 BiCS FLASH 발표 [6]
- **주요 제조사:** 삼성전자, SK하이닉스, 키옥시아(KIOXIA), 솔리다임(Solidigm) [1]
- **셀당 저장 비트:** 1(SLC), 2(MLC), 3(TLC), 4(QLC), 5(PLC) [3]
- **주요 학회 발표 일정:** IEEE ISSCC 2027 세션 30 (2027년 2월 17일) [1]
- **상용 QLC 제품 사례:** SK하이닉스 PQC21 (321단 QLC, 1TB·2TB) [3]

## 3차원 낸드 플래시의 적층 수·셀당 비트 수·SSD 용량 구분

3차원 낸드 플래시(3D NAND flash)는 메모리 셀을 수직으로 쌓고 수평 미세화를 병행해 단위 면적당 셀 수를 늘리는 구조로, 키옥시아(KIOXIA)가 2007년 BiCS FLASH를 통해 초기 3D 적층 개념을 선보였다.[6] 낸드 메모리 사양에서는 세 가지 개념이 서로 다르다. 적층 단수(layer count)는 단일 칩 안에서 셀을 수직으로 쌓은 층수이며, 셀당 비트 수(bits per cell)는 하나의 셀이 저장하는 데이터 비트 양이고, 완제품 SSD 용량은 여러 개의 낸드 다이(die)와 컨트롤러·펌웨어를 결합한 최종 저장 공간이다.[1][3]

SK하이닉스 기술 자료에 따르면 낸드 플래시는 셀당 저장 비트 수에 따라 SLC(1비트), MLC(2비트), TLC(3비트), QLC(4비트), PLC(5비트)로 나뉜다.[3] 셀당 비트 수가 많을수록 같은 부피에 더 많은 데이터를 담을 수 있으며, 저장 공간 일부를 1비트 SLC 모드로 먼저 기록한 뒤 원래 형식으로 옮기는 SLC 캐싱(SLC caching) 기술로 쓰기 성능을 보완한다.[3]

## 3차원 낸드 플래시 ISSCC 2027 사전 프로그램 발표 목록

2026년 11월 23일자 ISSCC 2027 사전 프로그램(Advance Program)의 세션 30('3D NAND and RRAM Memories', 2027년 2월 17일 예정)에는 3D NAND 관련 연구 논문 4편이 수록됐다.[1] 이는 학술 연구 발표 목록이며 상용 양산 개시 발표와는 구분된다.[1]

- **논문 30.1 (SK하이닉스)**: 4.8 Gbps 입출력 속도와 60% 향상된 에너지 효율을 구현한 375단 1Tb 3비트/셀(TLC) 3D NAND 플래시.[1]
- **논문 30.2 (키옥시아)**: 8kB·4kB·1kB 페이지 크기 선택과 4.4M IOPS/W 효율을 갖춘 128Gb SLC(1비트/셀) 3D 플래시 메모리.[1]
- **논문 30.3 (삼성전자)**: 웨이퍼 본딩(WF-Bonding)을 적용해 42 Gb/mm2 밀도, 290 MB/s 쓰기 처리량, 6.8 Gb/s/pin 입출력을 구현한 5XX단 1.5Tb 3비트/셀 3D NAND 플래시.[1]
- **논문 30.4 (솔리다임)**: 하이퍼스케일 SSD용 31 Gb/mm2 밀도의 240단 2.5Tb 5비트/셀(PLC) 플로팅게이트 3D NAND 플래시.[1]

## 3차원 낸드 플래시 상용 공급과 AI 인프라 로드맵

학회 발표와 별도로 제조사들은 상용 제품 공급과 AI 인프라용 메모리 로드맵을 공식 발표하고 있다.[2][3][4][5] SK하이닉스는 2026년 4월 8일 자사 최초의 321단 QLC 낸드 기반 클라이언트 SSD(cSSD)인 PQC21(1TB·2TB)을 델 테크놀로지스(Dell Technologies)에 본격 공급하기 시작했다고 밝혔으며, IDC 전망을 인용해 전 세계 cSSD 시장 내 QLC 비중이 2025년 22%에서 2027년 61%로 커질 것이라고 전했다.[3]

삼성전자는 2026년 8월 4~6일 미국 캘리포니아 산타클라라에서 열린 FMS 2026(Future of Memory and Storage) 기조연설에서 AI 입력 문맥 길이와 KV 캐시 확대에 따른 데이터 이동 병목을 해소하기 위한 3D 메모리 아키텍처 비전과 zHBM, zNAND-O, V10 BV-NAND를 소개했다.[2] SK하이닉스는 2026년 10월 28일 3분기 실적 발표에서 솔리다임(Solidigm) 기업공개(IPO) 검토 중단 배경과 고부가가치 서버 제품군 확대 방침을 설명했다.[5]

## 3차원 낸드 플래시 자료 범위와 미확인 사항

이 3차원 낸드 플래시 문서의 수치는 2026년 11월 23일자 ISSCC 2027 사전 프로그램과 2026년 11월 30일 직접 확인한 삼성전자·SK하이닉스·키옥시아 공식 자료에 근거한다.[1][2][3][4][5][6] ISSCC 2027 본 발표 전 논문 내용 변경 가능성과 375단·5XX단·240단 PLC 소자의 상용 양산 시점, 수율, 가격은 미확인 상태이다.[1]

## 자주 묻는 질문

### 3D NAND에서 셀 적층 수, QLC의 셀당 비트 수, 완제품 SSD 용량은 어떻게 다른가요?

적층 수는 단일 칩 안에 메모리 셀을 수직으로 쌓은 층수이고, QLC 같은 셀당 비트 수는 셀 하나에 저장하는 비트 수(4비트)를 뜻하며, 완제품 SSD 용량은 여러 개의 낸드 칩과 컨트롤러를 조합한 최종 저장 공간입니다. [1][3]

### ISSCC 2027 사전 프로그램에 수록된 주요 3D NAND 발표는 무엇인가요?

세션 30에 SK하이닉스의 375단 1Tb TLC, 키옥시아의 128Gb SLC, 삼성전자의 5XX단 1.5Tb 웨이퍼 본딩 TLC, 솔리다임의 240단 2.5Tb PLC 3D NAND 논문이 등재되었습니다. [1]

### ISSCC 2027 발표 등재가 곧 상용 양산을 의미하나요?

아닙니다. ISSCC 2027 사전 프로그램은 2027년 2월 학회 연구 발표 일정이며, 2026년 4월 델에 공급을 시작한 SK하이닉스 321단 QLC PQC21 같은 상용 양산 발표와는 구분됩니다. [1][3]

### QLC 3D NAND SSD에 적용되는 SLC 캐싱은 어떤 역할을 하나요?

SLC 캐싱은 저장 공간 일부를 1비트 SLC 모드로 활용해 데이터를 빠르게 먼저 기록한 뒤 원래 QLC 영역으로 옮겨 저장함으로써 쓰기 성능을 높이는 기술입니다. [3]

## 인용 문장

- 키옥시아는 2007년 수직 적층과 수평 미세화를 결합한 BiCS FLASH 3D 플래시 메모리를 선보였다. [6]
- 낸드 플래시는 셀당 저장 비트 수에 따라 SLC(1비트), MLC(2비트), TLC(3비트), QLC(4비트), PLC(5비트)로 분류된다. [3]
- SK하이닉스는 2026년 4월 321단 QLC 낸드 기반 PQC21 클라이언트 SSD(1TB·2TB)의 델 테크놀로지스 공급을 시작했다. [3]
- 삼성전자는 2026년 8월 FMS 2026에서 zHBM, zNAND-O, V10 BV-NAND를 포함한 3D 메모리 아키텍처 비전을 발표했다. [2]
- ISSCC 2027 사전 프로그램 세션 30에는 SK하이닉스 375단 TLC, 삼성전자 5XX단 웨이퍼 본딩 TLC, 키옥시아 128Gb SLC, 솔리다임 240단 PLC 논문이 수록됐다. [1]

## 연표

- 2007: 키옥시아가 수직 셀 적층 구조를 적용한 BiCS FLASH 3D 플래시 메모리를 공개했다. [6]
- 2026-04-08: SK하이닉스가 321단 QLC PQC21 클라이언트 SSD(1TB·2TB)의 델 테크놀로지스 공급 개시를 발표했다. [3]
- 2026-08-04: 삼성전자가 FMS 2026에서 zNAND-O와 V10 BV-NAND를 포함한 3D 메모리 아키텍처 비전을 공개했다. [2]
- 2026-11-23: ISSCC 2027 사전 프로그램에 SK하이닉스 375단, 삼성전자 5XX단, 솔리다임 240단 PLC 3D NAND 논문이 등재됐다. [1]

## 출처

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. 게시일 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (확인일 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. 게시일 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (확인일 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (확인일 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (확인일 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (확인일 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (확인일 2026-11-30; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "3차원 낸드 플래시 (3D NAND)." 버전 18d25e99, 2026-11-30. https://mimirwiki.com/ko/wiki/3d-nand-flash

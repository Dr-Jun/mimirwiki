---
title: "확장 가능 기업보고 언어(XBRL)"
subtitle: "재무·기업 보고 항목을 기계가 식별·처리할 수 있게 태그로 구조화하는 공개 보고 표준"
canonical_url: https://mimirwiki.com/ko/wiki/xbrl
language: ko
page_class: concept
revision_sha256: 416e521970380f44804802789ec3d8bc2af9ba7b484de77afa917306b71b09da
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/ko/wiki/xbrl.md
  txt: https://mimirwiki.com/ko/wiki/xbrl.txt
  json: https://mimirwiki.com/ko/wiki/xbrl.json
  jsonld: https://mimirwiki.com/ko/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  zh: https://mimirwiki.com/zh/wiki/xbrl
  es: https://mimirwiki.com/es/wiki/xbrl
  de: https://mimirwiki.com/de/wiki/xbrl
  fr: https://mimirwiki.com/fr/wiki/xbrl
  pt: https://mimirwiki.com/pt/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  it: https://mimirwiki.com/it/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# 확장 가능 기업보고 언어(XBRL)

> 확장 가능 기업보고 언어(Extensible Business Reporting Language, XBRL)는 기업 보고 항목을 기계가 식별·처리할 수 있게 태그로 표시하는 국제 표준이다. 분류체계(taxonomy)가 보고 개념과 관계를 정의하고, 개별 보고서가 그 개념에 값·기간·단위 등의 사실(fact)을 연결한다. 인라인 XBRL(iXBRL)은 HTML/XHTML 문서 안에 태그를 내장해 사람과 프로그램이 한 문서를 함께 읽게 하며, 미국 SEC(17 CFR §232.405)와 EU ESEF(규정 2019/815) 등에서 의무 적용된다.

확장 가능 기업보고 언어(Extensible Business Reporting Language, XBRL)는 기업·재무 보고서의 각 항목에 기계 판독 가능한 태그와 맥락 정보를 붙여 자동 처리와 비교를 지원하는 공개 표준이다.

**다른 이름:** XBRL, Extensible Business Reporting Language, iXBRL, 인라인 XBRL

## 핵심 정보

- **표준 관리 기구:** XBRL International [1]
- **핵심 구조:** 분류체계(개념) + 개별 보고 값(fact) [2]
- **인라인 XBRL 1.1:** 2013년 11월 18일 권고안 발표 [1]
- **미국 SEC 규정:** 2009년 도입, 2018년 iXBRL 전환(17 CFR §232.405) [3]
- **EU 의무화:** ESEF 위임규정 2019/815(XHTML + iXBRL) [5]
- **국제 회계 분류체계:** IFRS Foundation의 IFRS Accounting Taxonomy [7]

## 기본 정보

- **분류:** 디지털 기업보고 표준 [2]
- **주요 형식:** 인라인 XBRL(iXBRL, HTML/XHTML 내장) [1]
- **미국 관련 조문:** 17 CFR §232.405(대화형 데이터 제출) [4]
- **EU 관련 규정:** 위임규정(EU) 2019/815(ESEF) [5]
- **EU 감독 기구:** 유럽증권시장청(ESMA) [6]
- **회계 분류체계:** IFRS Accounting Taxonomy [7]

## 분류체계(Taxonomy)와 개별 보고 값(Fact)의 연결

XBRL은 공통 보고 개념 사전과 개별 기업의 수치를 분리한다. **분류체계(taxonomy)**는 매출, 자산총계 같은 보고 항목의 정의, 명칭, 참조 기준, 항목 간 산술·표시 관계를 규정한다.[2][7]

개별 보고서는 분류체계의 개념에 보고 주체, 회계 기간, 통화·단위, 실제 수치를 결합한 **보고 값(fact)**을 부여한다. 이를 통해 분석 프로그램이 비정형 문서에서 숫자를 수동 추출하지 않고도 표준화된 데이터를 자동 수집·검증할 수 있다.[2]

## 인라인 XBRL(iXBRL)의 역할

초기 XBRL은 기계 처리용 별도 XML 파일로 작성되어, 기업이 사람이 읽는 HTML 보고서와 기계용 XBRL 파일을 이중으로 제출해야 했다.[2] XBRL International이 2013년 11월 18일 권고안으로 확정한 **인라인 XBRL(iXBRL 1.1)**은 HTML 또는 XHTML 문서 내부에 XBRL 태그를 직접 삽입한다.[1][2]

그 결과 하나의 공시 파일만으로 투자자는 브라우저에서 정돈된 재무제표를 열람하고, 소프트웨어는 문서 속에 내장된 구조화 태그를 그대로 추출할 수 있다.[1][2]

## 미국 SEC와 유럽연합(ESEF)의 의무 적용

미국 증권거래위원회(SEC)는 2009년 2월 10일 최종 규칙으로 XBRL 대화형 데이터 재무보고를 도입했고, 2018년 8월 16일 최종 규칙을 통해 적용 대상 공시의 재무 데이터를 인라인 XBRL로 단계 전환했다.[3][8] 구체적인 제출 요건은 연방규정 17 CFR §232.405에 규정되어 있다.[4]

유럽연합(EU)은 2019년 5월 29일 관보에 게재된 위임규정(EU) 2019/815를 통해 유럽 단일 전자공시 형식(ESEF)을 도입했다. EU 규제시장 상장사는 연차 재무보고서를 XHTML로 작성하고, IFRS 연결재무제표에 IFRS 재단이 발행하는 IFRS Accounting Taxonomy 기반 XBRL 태그를 포함해야 한다.[5][6][7]

## 관할별 적용 차이 및 검증 유의점

XBRL 제출 의무 범위, 적용 보고서 종류, 확장 태그 허용 기준은 관할 당국과 회계 기간에 따라 다르다.[4][5][6] 또한 문법적으로 유효한 XBRL 파일이라도 개별 항목의 태깅 정확성과 기업 간 비교 가능성은 별도의 품질 검증이 필요하다.[2][7]

## 자주 묻는 질문

### XBRL 분류체계(taxonomy)와 개별 보고 값(fact)은 어떻게 연결되나요?

분류체계가 매출·자산 같은 표준 보고 개념과 관계를 정의하면, 개별 기업 보고서가 각 개념에 실제 수치, 회계 기간, 통화·단위 정보를 붙여 사실(fact)로 기록합니다. [2][7]

### 인라인 XBRL(iXBRL)은 기존 XBRL과 무엇이 다른가요?

iXBRL은 사람이 브라우저로 읽는 HTML/XHTML 문서 내부에 기계 판독용 XBRL 태그를 직접 삽입해, 별도 XML 파일을 이중 작성할 필요 없이 한 파일로 공시하게 합니다. [1][2]

### 미국 SEC와 EU에서는 XBRL을 어떻게 의무화하고 있나요?

미국 SEC는 17 CFR §232.405에 따라 인라인 XBRL 제출을 요구하며, EU는 ESEF 규정(2019/815)으로 XHTML 연차보고서와 IFRS 연결재무제표 XBRL 태깅을 의무화합니다. [3][4][5][6]

### XBRL 태그가 붙은 재무 데이터는 자동으로 100% 비교 가능한가요?

아닙니다. 형식은 표준화되지만 기업별 확장 태그 사용이나 개념 매핑 오류 가능성이 있어 개별 파일의 태그 정확성과 비교 가능성은 별도 검증이 필요합니다. [2][7]

## 인용 문장

- XBRL은 분류체계(taxonomy)가 정의한 보고 개념에 개별 보고서의 값·기간·단위(fact)를 연결하는 공개 기업보고 표준이다. [2][7]
- 인라인 XBRL(iXBRL 1.1, 2013년 11월 18일 권고안)은 HTML/XHTML 문서 내부에 태그를 포함해 사람과 프로그램이 단일 문서를 함께 처리하게 한다. [1][2]
- 미국 SEC는 2009년 XBRL을 도입한 데 이어 2018년 8월 16일 규칙으로 인라인 XBRL로 전환했으며, 세부 요건은 17 CFR §232.405에 규정되어 있다. [3][4][8]
- EU ESEF 위임규정 2019/815는 연차 재무보고서를 XHTML로 작성하고 IFRS 연결재무제표에 XBRL 태그를 포함하도록 요구한다. [5][6][7]

## 연표

- 2009-02-10: 미국 SEC가 XBRL 대화형 데이터 재무보고 도입 최종 규칙(74 FR 6776)을 관보에 게재했다. [8]
- 2013-11-18: XBRL International이 인라인 XBRL(iXBRL) 1.1 규범 권고안을 발표했다. [1]
- 2018-08-16: 미국 SEC가 인라인 XBRL 단계적 의무화 최종 규칙(83 FR 40846)을 관보에 게재했다. [3]
- 2019-05-29: EU가 유럽 단일 전자공시 형식(ESEF) 위임규정(EU) 2019/815를 관보에 게재했다. [5]

## 출처

1. Inline XBRL Part 1: Specification 1.1. XBRL International. 게시일 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (확인일 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. 게시일 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (확인일 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). 게시일 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (확인일 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). 게시일 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (확인일 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). 게시일 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (확인일 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). 게시일 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (확인일 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. 게시일 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (확인일 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). 게시일 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (확인일 2026-12-04; tier 1: government or public registry)

## 이 문서 인용하기

Mimirwiki. "확장 가능 기업보고 언어(XBRL)." 버전 416e5219, 2026-12-04. https://mimirwiki.com/ko/wiki/xbrl

---
title: "클라우드플레어 R2"
subtitle: "인터넷 전송(egress) 요금이 없는 클라우드플레어의 S3 호환 관리형 객체 저장소"
canonical_url: https://mimirwiki.com/ko/wiki/cloudflare-r2
language: ko
page_class: entity
revision_sha256: 30f4a83d9e93c070a7e9f81f35b3770601c3c515bcf492553ff9bb866c3a102b
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/ko/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/ko/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/ko/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/ko/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# 클라우드플레어 R2

> 클라우드플레어 R2(Cloudflare R2)는 클라우드플레어가 2021년 9월 28일 발표하고 2022년 9월 21일 일반 제공(GA)을 시작한 관리형 객체 저장소이다. 아마존 S3 호환 API와 Cloudflare Workers 바인딩을 지원하며 인터넷 전송(egress) 대역폭 요금이 무료이다. 과금은 저장 용량과 Class A·B 요청 수에 따르며 Infrequent Access 등급에는 데이터 검색 처리 비용이 추가된다. 직접 객체 작업은 전역 강한 일관성(strong consistency)을 보장한다.

클라우드플레어 R2(Cloudflare R2)는 버킷에 객체를 저장하고 아마존 S3 호환 API와 클라우드플레어 워커스(Workers) 바인딩을 제공하며 인터넷 전송(egress) 대역폭 요금을 부과하지 않는 관리형 객체 저장소이다.

**다른 이름:** Cloudflare R2, R2, 클라우드플레어 R2 스토리지

## 핵심 정보

- **제공사:** 클라우드플레어(Cloudflare) [1]
- **발표 / 일반 제공:** 2021-09-28 / 2022-09-21 [2]
- **인터넷 전송(egress) 요금:** 무료($0) [4]
- **Standard 저장 요금:** GB·월당 $0.015 [4]
- **Infrequent Access 요금:** 저장 $0.01/GB·월 + 검색 $0.01/GB [4]
- **일관성 모델:** 직접 객체 작업 전역 강한 일관성 [7]

## 기본 정보

- **분류:** 클라우드 객체 저장소 [3]
- **개발사:** Cloudflare, Inc. [1]
- **접근 방식:** S3 호환 API, Workers R2 바인딩 [5]
- **Class A 작업(Standard):** 100만 건당 $4.50(상태 변경) [4]
- **Class B 작업(Standard):** 100만 건당 $0.36(읽기) [4]
- **저장 등급:** Standard, Infrequent Access [9]

## 개요 및 출시 연혁

클라우드플레어는 기존 클라우드 객체 저장소의 높은 외부 전송(egress) 대역폭 비용을 없앤 대안으로 2021년 9월 28일 R2를 최초 발표했고, 2022년 9월 21일 일반 제공(GA)으로 전환했다.[1][2]

R2는 비정형 데이터를 버킷(bucket)과 객체 단위로 저장하며 클라우드플레어 전역 네트워크와 연동해 정적 자산, 백업, 데이터셋, 애플리케이션 파일을 전송량 과금 없이 배포할 수 있게 한다.[3][4]

## 요금 체계 및 저장 등급

R2는 모든 저장 등급에서 인터넷 전송(egress) 대역폭 요금을 받지 않는 대신 월간 저장 용량과 두 가지 작업 유형으로 과금한다. 상태를 변경하는 요청은 Class A 작업, 기존 상태를 읽는 요청은 Class B 작업으로 분류된다.[4]

2026년 10월 30일 갱신된 공식 요금표 기준 **Standard** 등급은 저장 GB·월당 $0.015, Class A 100만 건당 $4.50, Class B 100만 건당 $0.36이며 데이터 검색 비용이 없다. **Infrequent Access** 등급은 저장 요금이 GB·월당 $0.01로 낮아지는 대신 Class A $9.00, Class B $0.90(100만 건당) 및 GB당 $0.01의 데이터 검색 처리 비용이 부과된다.[4][9] 계정당 기본 버킷 10만 개가 포함되며 초과 버킷은 월 $0.10이다.[4]

## S3 API 호환성과 Workers 바인딩

R2는 기존 아마존 S3용 SDK와 도구를 활용할 수 있는 S3 호환 HTTP API와, 클라우드플레어 워커스(Workers) 코드 내부에서 직접 호출하는 R2 바인딩(binding)을 모두 제공한다.[3][5][6]

클라우드플레어 공식 S3 호환성 표에 따르면 S3 호환 범위는 개별 작업과 HTTP 헤더마다 다르므로 기존 S3 워크로드를 이전할 때는 사용하는 API 지원 여부를 사전에 확인해야 한다.[5] Workers 바인딩은 get, put, delete, head, list 등의 메서드로 낮은 지연 시간에 버킷에 접근한다.[6]

## 강한 일관성과 공개 버킷 캐시 동작

R2 버킷과 객체에 대한 직접 작업은 전역 강한 일관성(strong consistency)을 따른다. 객체 쓰기·갱신·삭제가 완료되면 전 세계 모든 클라이언트가 지연 없이 즉시 최신 상태를 읽을 수 있다.[7]

다만 사용자 지정 도메인으로 공개 버킷(public bucket)을 노출하고 앞단에 캐시를 구성한 경우, 객체가 바뀌더라도 캐시가 만료되거나 퍼지(purge)되기 전까지는 이전 응답이 반환될 수 있다.[7][8] 실제 청구액과 타 클라우드 이전 비용은 저장 등급, 요청 패턴, 외부 서비스의 전송 요금에 따라 달라진다.[4][9]

## 자주 묻는 질문

### 클라우드플레어 R2는 전송 요금이 무료인데 어떤 항목에 과금되나요?

저장 용량(Standard GB·월당 $0.015, Infrequent Access $0.01), 상태 변경 요청(Class A), 읽기 요청(Class B), 그리고 Infrequent Access 등급의 데이터 검색 처리 비용($0.01/GB)에 과금됩니다. [4][9]

### R2는 아마존 S3의 모든 API 기능과 100% 호환되나요?

아닙니다. 주요 버킷·객체 작업을 S3 호환 API로 제공하지만 작업과 헤더별로 지원 여부가 다르므로 공식 S3 호환성 표를 확인해야 합니다. [5]

### 강한 일관성을 보장하는데 공개 버킷에서 예전 파일이 보일 수 있나요?

R2 직접 작업 자체는 전역 강한 일관성을 보장하지만, 공개 버킷에 사용자 지정 도메인과 캐시를 연결한 경우 캐시가 만료되거나 삭제될 때까지 이전 응답이 유지될 수 있습니다. [7][8]

### Cloudflare Workers에서 R2는 어떻게 사용하나요?

Workers에 R2 버킷 바인딩을 연결해 get, put, delete, head, list 등의 API로 직접 객체에 접근할 수 있습니다. [6]

## 인용 문장

- 클라우드플레어는 2021년 9월 28일 R2를 발표하고 2022년 9월 21일 일반 제공(GA)을 시작했다. [1][2]
- R2는 인터넷 전송(egress) 요금이 무료이며 저장 용량(Standard $0.015/GB·월, Infrequent Access $0.01/GB·월), Class A·B 작업, Infrequent Access 데이터 검색($0.01/GB)에 과금한다. [4][9]
- S3 호환 API는 작업과 헤더별로 지원 범위가 다르며, Cloudflare Workers에서는 전용 R2 바인딩으로 버킷에 접근할 수 있다. [5][6]
- R2 직접 객체 작업은 전역 강한 일관성을 제공하지만, 공개 버킷 앞단에 캐시를 구성하면 만료·삭제 전까지 이전 응답이 남을 수 있다. [7][8]

## 연표

- 2021-09-28: 클라우드플레어가 인터넷 전송 요금이 없는 객체 저장소 R2를 최초 발표했다. [1]
- 2022-09-21: 클라우드플레어 R2의 일반 제공(GA)이 시작됐다. [2]
- 2026-04-21: Standard 및 Infrequent Access 저장 등급 조건 문서가 갱신됐다. [9]
- 2026-10-30: 공식 R2 요금표(Standard $0.015/GB·월, Infrequent Access $0.01/GB·월, egress 무료)가 갱신됐다. [4]

## 출처

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. 게시일 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (확인일 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. 게시일 2022-09-21. https://blog.cloudflare.com/r2-ga/ (확인일 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. 게시일 2026-10-01. https://developers.cloudflare.com/r2/ (확인일 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. 게시일 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (확인일 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. 게시일 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (확인일 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. 게시일 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (확인일 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. 게시일 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (확인일 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. 게시일 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (확인일 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. 게시일 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (확인일 2026-12-04; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "클라우드플레어 R2." 버전 30f4a83d, 2026-12-04. https://mimirwiki.com/ko/wiki/cloudflare-r2

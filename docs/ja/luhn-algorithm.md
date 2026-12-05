---
title: "Luhnアルゴリズム"
subtitle: "10進数の識別番号の入力誤りを検出する、10を法とするチェックディジットの計算式"
canonical_url: https://mimirwiki.com/ja/wiki/luhn-algorithm
language: ja
page_class: concept
revision_sha256: 0db695350b8a36ab57c7b49c1a6b85c0d82a792699abff34ee6ff16a10b478da
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/ja/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/ja/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/ja/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  zh: https://mimirwiki.com/zh/wiki/luhn-algorithm
  es: https://mimirwiki.com/es/wiki/luhn-algorithm
  de: https://mimirwiki.com/de/wiki/luhn-algorithm
  fr: https://mimirwiki.com/fr/wiki/luhn-algorithm
  pt: https://mimirwiki.com/pt/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  it: https://mimirwiki.com/it/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# Luhnアルゴリズム

> Luhnアルゴリズムは、数字からなる識別番号の入力誤りを検出する、10を法とするチェックディジット方式である。IBMのハンス・ペーター・ルーンが特許を出願した（US2950048A、1954年7月20日出願、1960年8月23日付与）。右から1桁おきに数字を2倍し、得られた各桁の数字を合計して、総和が10で割り切れるかを確認する。決済カードのPAN、携帯端末のIMEI、米国の医療提供者識別番号（NPI）に用いられ、確認できるのは形式上の妥当性に限られる。

Luhnアルゴリズム（10を法とする倍加・加算方式）は、10進数の識別番号の末尾に付けたチェックディジットを使って、転記時の誤りを検出する簡易なチェックサム方式である。ハンス・ペーター・ルーンが考案した。

**別名:** Luhn公式, モジュラス10アルゴリズム, モジュラス10チェック

## 主要な事実

- **考案者:** ハンス・ペーター・ルーン（IBM） [1]
- **米国特許:** US2950048A（1954年7月20日出願、1960年8月23日付与） [1]
- **方式:** 10を法とする倍加・加算方式のチェックディジット [5]
- **主な用途:** 決済カードのPAN、携帯端末のIMEI、米国のNPI [2]
- **NPIの接頭番号規則:** 先頭に80840が付くものとして計算（定数24を加算） [5]
- **検証の範囲:** 形式の確認に限られ、発行の事実は証明できない [2]

## ファクトシート

- **分類:** チェックサム／チェックディジットのアルゴリズム [6]
- **考案者:** ハンス・ペーター・ルーン [1]
- **特許番号:** US2950048A [1]
- **法:** 10 [5]
- **電気通信規格:** ETSI TS 123 003 附属書B（IMEI） [4]
- **医療分野の仕様:** CMSのNPIチェックディジット仕様 [5]

## 考案と特許の経緯

Luhnアルゴリズムはハンス・ペーター・ルーンが考案した。米国特許US2950048A（「番号を検証する計算機」、原題「Computer for Verifying Numbers」）は1954年7月20日に出願され、1960年8月23日に付与された。[1] 数字で構成される記録の誤りを迅速かつ低コストで検出するために設計されたこの計算式は、パブリックドメインに入り、金融、電気通信、医療の各分野で標準的なチェックディジット方式となった。[1][4][5]

## 10を法とする計算手順

末尾にチェックディジットを含む既存の数字列を検証するには、右から2桁目を起点として、左に向かって1桁おきに数字を2倍する。2倍した値が2桁（10から18）になった場合は、その十の位と一の位の数字を足す。これは、2倍した値から9を引くことと等しい。[1][5][6]

こうして得られた値と、2倍しなかった桁の数字をすべて足す。総和を10で割った余りが0なら、Luhnチェックに合格する。[5][6] チェックディジットのない数字列に新たに付ける場合は、元の数字列の右端から1桁おきに2倍する。総和を10の倍数にするために加える値がチェックディジットとなる。[5]

## 用途：決済カード、IMEI、米国のNPI

Luhn方式のチェックディジットは、標準化された識別番号体系で広く利用されている。

- **決済カードの主口座番号（Primary Account Number、PAN）**：決済ネットワークや加盟店は、決済の承認処理に先立ち、Luhnチェックでカード番号の入力誤りを検出する。[2]
- **携帯端末のIMEI**：GSMAの『IMEI Database User Guide』とETSI TS 123 003の附属書Bは、国際移動体装置識別番号（International Mobile Equipment Identity、IMEI）の15桁目に当たるチェックディジットの計算にLuhn公式を指定している。[3][4]
- **米国の医療提供者識別番号（National Provider Identifier、NPI）**：米国のメディケア・メディケイドサービスセンター（CMS）は、10桁のNPIの先頭に`80840`（医療用途を示すコードと米国の国コード）が付くものとしてLuhn公式を適用する。接頭番号を含まない10桁のNPIを検証する際は、定数24を加算することで、この処理と同じ結果を得る。[5]

## 誤り検出の限界と形式・発行の確認

Luhnアルゴリズムは、1桁だけの転記誤りをすべて検出し、隣接する桁の入れ替えも大半を検出する。ただし、`09`と`90`の入れ替えは検出できない。暗号学的ハッシュではなく、意図的な偽造を防ぐ機能もない。[1][6]

PCIセキュリティ基準協議会（PCI SSC）がFAQ 1137で明示しているように、Luhnチェックへの合格が示すのは、番号が所定の形式に適合することだけである。決済カード番号が実際に発行されたか、現在利用可能か、有効な口座に紐づいているかは確認できない。[2] 有料のISO/IEC 7812-1の全文は直接確認しておらず、本項目は米国特許商標庁（USPTO）、PCI SSC、GSMA、ETSI、CMS、Apacheの資料に基づいている。[1][2][4][5]

## よくある質問

### Luhnアルゴリズムはどのような誤りを検出できますか？

1桁だけの入力誤りをすべて検出し、隣接する桁の入れ替えも大半を検出します。これにより、処理前に入力ミスを見つけることができます。 [1][6]

### Luhnチェックに合格すれば、クレジットカード番号が実在し、利用可能であると確認できますか？

いいえ。Luhnチェックで確認できるのは所定の形式に適合することだけです。実際にカードが発行されたか、口座がどのような状態にあるかは、カード発行会社または決済ネットワークが確認する必要があります。 [2]

### 米国のNPIでは、Luhnアルゴリズムをどのように適用しますか？

CMSは、9桁の本体の先頭に接頭番号80840（医療用途と米国を示す番号）が付くものとしてチェックディジットを計算します。接頭番号を省いて計算する場合は、各桁から求めた合計に定数24を加えます。 [5]

### 決済カード以外に、Luhnアルゴリズムはどこで使われていますか？

携帯端末のIMEI（GSMAおよびETSI TS 123 003の附属書B）と、米国の医療提供者識別番号（NPI）で、チェックディジットの計算方式として標準化されています。 [3][4][5]

## 引用できる文

- ハンス・ペーター・ルーンは1954年7月20日に米国特許US2950048Aを出願し、1960年8月23日に特許が付与された。 [1]
- Luhnチェックでは、右から1桁おきに数字を2倍し、積が2桁ならその各桁の数字を足す。得られた値と2倍しなかった桁の数字の総和を10で割った余りが0なら、検証に合格する。 [1][5][6]
- このアルゴリズムは、決済カードのPAN、携帯端末のIMEI（GSMAおよびETSI TS 123 003の附属書B）、米国のNPI（CMS仕様では接頭番号80840に相当する定数24を加算）のチェックディジットに用いられる。 [2][3][4][5]
- Luhnチェックへの合格が示すのは形式上の妥当性に限られ、決済カードや識別番号が実際に発行されたか、現在利用可能かは確認できない。 [2]

## 年表

- 1954-07-20: ハンス・ペーター・ルーンが番号を検証する計算機について、米国特許US2950048Aを出願する。 [1]
- 1960-08-23: 米国特許US2950048Aが公開され、特許が付与される。 [1]
- 2004-01-23: CMSが、接頭番号80840に相当する定数（24）を用いたLuhn公式を組み込んだNPIチェックディジット仕様を公表する。 [5]
- 2024-09: ETSIがTS 123 003 V18.7.0を公表する。附属書Bには、携帯端末のIMEIに用いるLuhn方式のチェックディジットが詳述されている。 [4]

## 出典

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). 公開 1960-08-23. https://patents.google.com/patent/US2950048A/en (閲覧 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. 公開 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (閲覧 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. 公開 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (閲覧 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). 公開 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (閲覧 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). 公開 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (閲覧 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. 公開 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (閲覧 2026-12-04; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Luhnアルゴリズム." 版 0db69535, 2026-12-04. https://mimirwiki.com/ja/wiki/luhn-algorithm

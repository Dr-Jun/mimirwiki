---
title: "XBRL（拡張可能な事業報告言語）"
subtitle: "財務・事業データに機械可読なタグを付けるためのオープンな電子報告標準"
canonical_url: https://mimirwiki.com/ja/wiki/xbrl
language: ja
page_class: concept
revision_sha256: 49a9a4b1cde30929e2621405ba2c03cf15e5d962ae50ff95861db30ff63ad4d7
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/ja/wiki/xbrl.md
  txt: https://mimirwiki.com/ja/wiki/xbrl.txt
  json: https://mimirwiki.com/ja/wiki/xbrl.json
  jsonld: https://mimirwiki.com/ja/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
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

# XBRL（拡張可能な事業報告言語）

> XBRLは、財務・事業の開示情報にタグを付け、ソフトウェアで報告値を自動的に読み取り、検証・比較できるようにするオープンな電子報告標準である。タクソノミが報告項目とその関係を定義し、インスタンス文書が各項目に値、期間、単位を対応付ける。インラインXBRL（iXBRL）はHTMLやXHTML文書にXBRLタグを直接埋め込む方式で、米国証券取引委員会（SEC）の規則や欧州連合（EU）のESEFなど、主要な開示制度で義務付けられている。

拡張可能な事業報告言語（Extensible Business Reporting Language、XBRL）は、報告値に機械可読なタグ、定義、文脈情報を付与し、事業報告や財務報告を構造化するためのオープンな国際標準である。

**別名:** Extensible Business Reporting Language, iXBRL, インラインXBRL

## 主要な事実

- **標準の管理団体:** XBRL International [1]
- **主要な構成要素:** タクソノミ（報告項目）とインスタンス文書内のファクト（報告値） [2]
- **インラインXBRL 1.1:** 2013年11月18日に勧告を公表 [1]
- **米国SECの規則:** 2009年にXBRL規則、2018年にiXBRL規則（17 CFR §232.405） [3]
- **EUの開示義務:** ESEFに関する規則（EU）2019/815（XHTMLとiXBRL） [5]
- **国際的なタクソノミ:** IFRS会計タクソノミ（IFRS財団） [7]

## ファクトシート

- **分類:** 事業報告の電子化に関する標準 [2]
- **主な派生形式:** HTMLやXHTMLに埋め込むインラインXBRL（iXBRL） [1]
- **米国の規則:** 17 CFR §232.405（インタラクティブ・データ・ファイル） [4]
- **EUの規則:** 欧州委員会委任規則（EU）2019/815 [5]
- **EUの監督機関:** 欧州証券市場監督局（ESMA、電子報告を監督） [6]
- **会計タクソノミ:** IFRS会計タクソノミ [7]

## タクソノミと報告値の関係

XBRLでは、報告に共通する定義と企業ごとの数値を分けて扱う。**タクソノミ**は構造化された辞書に相当し、売上高や総資産などの報告項目、表示名、参照情報、計算や表示上の項目間の関係を定義する。[2][7]

各企業の報告書は、個々の報告値をタクソノミの項目に結び付けた**ファクト**を収録する。各ファクトには、報告主体、会計期間、通貨または測定単位、報告値の精度などの文脈情報が付く。この構造により、ソフトウェアは非構造化テキストをスクレイピングせずに、比較可能な指標を自動抽出できる。[2]

## 人と機械の両方で読めるインラインXBRL（iXBRL）

従来のXBRLインスタンス文書はコンピューター処理用の独立したXMLファイルだったため、提出者は人が読めるHTML報告書と、別添のXBRLファイルの両方を用意する必要があった。[2] XBRL Internationalが2013年11月18日に公表したインラインXBRL 1.1勧告で標準化された**インラインXBRL（iXBRL）**は、機械可読なXBRLタグをHTML文書またはXHTML文書に直接埋め込む。[1][2]

表示内容と構造化データが一つのファイルに収まるため、規制当局や投資家は整形された財務諸表をブラウザーで閲覧でき、ソフトウェアはその文書からタグ付けされたファクトを正確に抽出できる。[1][2]

## 米国SECと欧州連合（ESEF）の提出義務

米国では、証券取引委員会（SEC）が2009年2月10日の最終規則で、財務報告におけるXBRL形式のインタラクティブ・データの提出を初めて義務付けた。その後、2018年8月16日の最終規則で、対象となる事業会社とファンドを段階的にインラインXBRLへ移行させることを定めた。[3][8] 提出要件の詳細は、米国連邦規則集17 CFR §232.405に規定されている。[4]

欧州連合（EU）では、欧州委員会委任規則（EU）2019/815により、欧州統一電子報告様式（European Single Electronic Format、ESEF）が定められた。欧州証券市場監督局（ESMA）がこれを監督する。EUの規制市場の発行体は、年次財務報告書をXHTMLで作成し、IFRSに基づく連結財務諸表に、IFRS財団のIFRS会計タクソノミに沿ったXBRLタグを付けなければならない。[5][6][7]

## 法域ごとの適用範囲とデータ品質の留意点

提出義務の具体的な範囲、段階的な適用の時期、使用が認められる企業独自の拡張タグは、法域、提出書類の種類、会計期間によって異なる。[4][5][6] 提出書類がXBRLの構文に適合していても、タグ付けの正確さと企業間の比較可能性は、適切な報告項目が選ばれているかどうかに左右されるため、独立した検証が必要である。[2][7]

## よくある質問

### XBRLのタクソノミと報告ファクトはどのように結び付くのか。

タクソノミは、IFRSや米国会計基準（US GAAP）の項目など、標準化された報告項目とその関係を定義する。個々の報告書は、それらの項目に具体的な数値、報告期間、単位を対応付ける。 [2][7]

### インラインXBRL（iXBRL）では、従来のXBRLにどのような機能が加わったのか。

iXBRLは、人が読めるHTMLまたはXHTMLファイルに機械可読なXBRLタグを直接埋め込む。これにより、閲覧用文書とXMLデータ文書を別々に管理する必要がなくなる。 [1][2]

### 米国SECと欧州連合はXBRLをどのように利用しているのか。

SECは17 CFR §232.405に基づき、インラインXBRL形式でインタラクティブ・データを提出することを義務付けている。EUのESEF規則（2019/815）は、年次財務報告書をXHTMLで作成し、IFRSに基づく連結財務諸表にXBRLタグを付けるよう求めている。 [3][4][5][6]

### XBRLを使えば、2社のタグ付き数値を比較できることが自動的に保証されるのか。

保証されない。XBRLはデータ構造を標準化するが、タグ付けの正確さや独自の拡張タグの使い方は提出者によって異なるため、比較可能性は別途検証する必要がある。 [2][7]

## 引用できる文

- XBRLは、タクソノミで定義された報告項目を、値、期間、単位を持つ企業ごとのファクトに結び付ける。 [2][7]
- インラインXBRL（iXBRL 1.1、2013年11月18日公表）は、HTMLやXHTMLにXBRLタグを埋め込む方式で、一つの文書を人による閲覧とソフトウェアによる自動解析の両方に利用できる。 [1][2]
- 米国SECは2009年にXBRLを採用し、2018年8月16日の規則に基づき、対象となる提出者をインラインXBRLへ移行させた。この規則は17 CFR §232.405に規定されている。 [3][4][8]
- EUの委任規則2019/815（ESEF）に基づき、規制市場の発行体は年次財務報告書をXHTMLで作成し、IFRSに基づく連結財務諸表にXBRLタグを付ける。 [5][6][7]

## 年表

- 2009-02-10: 米国SECが、財務報告にXBRL形式のインタラクティブ・データを採用する最終規則（74 FR 6776）を公表。 [8]
- 2013-11-18: XBRL InternationalがインラインXBRL 1.1勧告を公表。 [1]
- 2018-08-16: 米国SECが、対象となる提出者にインラインXBRLを段階的に導入する最終規則（83 FR 40846）を公表。 [3]
- 2019-05-29: EUが、ESEFを定める欧州委員会委任規則（EU）2019/815を公表。 [5]

## 出典

1. Inline XBRL Part 1: Specification 1.1. XBRL International. 公開 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (閲覧 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. 公開 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (閲覧 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). 公開 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (閲覧 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). 公開 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (閲覧 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). 公開 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (閲覧 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). 公開 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (閲覧 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. 公開 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (閲覧 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). 公開 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (閲覧 2026-12-04; tier 1: government or public registry)

## このページを引用する

Mimirwiki. "XBRL（拡張可能な事業報告言語）." 版 49a9a4b1, 2026-12-04. https://mimirwiki.com/ja/wiki/xbrl

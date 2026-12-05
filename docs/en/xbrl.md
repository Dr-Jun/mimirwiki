---
title: "XBRL (Extensible Business Reporting Language)"
subtitle: "Open digital reporting standard for tagging financial and business data in machine-readable form"
canonical_url: https://mimirwiki.com/wiki/xbrl
language: en
page_class: concept
revision_sha256: 2077b2db9e9102504631b105c64ee9ee7c27653945eecb6bafecdc156aa08600
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/xbrl.md
  txt: https://mimirwiki.com/wiki/xbrl.txt
  json: https://mimirwiki.com/wiki/xbrl.json
  jsonld: https://mimirwiki.com/wiki/xbrl.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/xbrl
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

# XBRL (Extensible Business Reporting Language)

> Extensible Business Reporting Language (XBRL) is an open digital reporting standard that tags financial and business disclosures so software can parse, validate, and compare reported figures automatically. A taxonomy defines reporting concepts and relationships, while an instance report attaches values, periods, and units to those concepts. Inline XBRL (iXBRL) embeds XBRL tags directly inside HTML/XHTML documents and is required by major regimes including the U.S. SEC and the EU's ESEF.

Extensible Business Reporting Language (XBRL) is an open global standard for structuring business and financial reports by attaching machine-readable tags, definitions, and context to reported values.

**Also known as:** Extensible Business Reporting Language, iXBRL, Inline XBRL

## Key facts

- **Standard Steward:** XBRL International [1]
- **Core Components:** Taxonomy (concepts) + Instance facts (values) [2]
- **Inline XBRL 1.1:** Recommendation published November 18, 2013 [1]
- **U.S. SEC Rules:** 2009 XBRL rule; 2018 iXBRL rule (17 CFR §232.405) [3]
- **EU Mandate:** ESEF Regulation (EU) 2019/815 (XHTML + iXBRL) [5]
- **Global Taxonomy:** IFRS Accounting Taxonomy (IFRS Foundation) [7]

## Basic facts

- **Category:** Digital business reporting standard [2]
- **Key Variant:** Inline XBRL (iXBRL) inside HTML/XHTML [1]
- **U.S. Regulation:** 17 CFR §232.405 (Interactive Data File) [4]
- **EU Regulation:** Commission Delegated Regulation (EU) 2019/815 [5]
- **EU Oversight:** ESMA (Electronic Reporting) [6]
- **Accounting Taxonomy:** IFRS Accounting Taxonomy [7]

## How Taxonomies and Reported Facts Connect

XBRL separates shared reporting definitions from company-specific numbers. A **taxonomy** acts as a structured dictionary defining reporting concepts (such as revenue or total assets), labels, references, and mathematical or presentation relationships.[2][7]

An individual company report supplies **facts**, linking each reported value to a taxonomy concept along with contextual metadata such as the reporting entity, accounting period, currency or unit of measure, and precision. This structure allows automated software to extract comparable metrics without scraping unstructured text.[2]

## Inline XBRL (iXBRL) for Human and Machine Readability

Traditional XBRL instance documents were separate XML files intended for computers, requiring filers to prepare both a human-readable HTML report and a separate XBRL exhibit.[2] **Inline XBRL (iXBRL)**, standardized in XBRL International's Inline XBRL 1.1 Recommendation (November 18, 2013), embeds machine-readable XBRL tags directly inside an HTML or XHTML document.[1][2]

Because both presentation and structured data live in a single file, regulators and investors can read the formatted financial statement in a browser while software extracts the exact tagged facts underneath.[1][2]

## U.S. SEC and European Union (ESEF) Mandates

In the United States, the Securities and Exchange Commission (SEC) first mandated XBRL interactive data for financial reporting in its February 10, 2009 final rule and later adopted its August 16, 2018 final rule transitioning covered operating companies and funds to Inline XBRL in phases.[3][8] Detailed submission requirements are codified in 17 CFR §232.405.[4]

In the European Union, Commission Delegated Regulation (EU) 2019/815 established the European Single Electronic Format (ESEF), overseen by ESMA. Issuers on EU regulated markets must prepare annual financial reports in XHTML and mark up IFRS consolidated financial statements using XBRL tags aligned with the IFRS Foundation's IFRS Accounting Taxonomy.[5][6][7]

## Jurisdictional Scope and Data Quality Considerations

Exact filing scope, phase-in dates, and permitted company-specific extension tags vary by jurisdiction, filing type, and accounting period.[4][5][6] Even when a filing conforms to XBRL syntax, tagging accuracy and cross-company comparability depend on proper concept selection and require independent validation.[2][7]

## Frequently asked questions

### How do an XBRL taxonomy and reported facts work together?

A taxonomy defines standardized reporting concepts and relationships (such as IFRS or US GAAP items), while an individual report attaches specific numeric values, reporting periods, and units to those concepts. [2][7]

### What does Inline XBRL (iXBRL) add over classic XBRL?

iXBRL embeds machine-readable XBRL tags directly inside a human-readable HTML or XHTML file, eliminating the need to maintain separate visual and XML data documents. [1][2]

### How do the U.S. SEC and the European Union use XBRL?

The SEC requires Inline XBRL interactive data submissions under 17 CFR §232.405, and the EU's ESEF regulation (2019/815) requires XHTML annual reports with XBRL-tagged IFRS consolidated financial statements. [3][4][5][6]

### Does XBRL automatically guarantee that two companies' tagged numbers are comparable?

No. While XBRL standardizes data structure, tagging accuracy and custom extension usage vary by filer and require separate validation for comparability. [2][7]

## Quotable sentences

- XBRL links reporting concepts defined in a taxonomy with company-specific facts carrying values, periods, and units. [2][7]
- Inline XBRL (iXBRL 1.1, published November 18, 2013) embeds XBRL tags inside HTML/XHTML so one document serves both human readers and automated parsers. [1][2]
- The U.S. SEC adopted XBRL in 2009 and transitioned covered filers to Inline XBRL under its August 16, 2018 rule, codified in 17 CFR §232.405. [3][4][8]
- Under EU Delegated Regulation 2019/815 (ESEF), regulated-market issuers prepare annual financial reports in XHTML with XBRL tags for IFRS consolidated financial statements. [5][6][7]

## Timeline

- 2009-02-10: U.S. SEC publishes its final rule adopting XBRL interactive data for financial reporting (74 FR 6776). [8]
- 2013-11-18: XBRL International publishes the Inline XBRL 1.1 Recommendation. [1]
- 2018-08-16: U.S. SEC publishes its final rule phasing in Inline XBRL for covered filers (83 FR 40846). [3]
- 2019-05-29: EU publishes Commission Delegated Regulation (EU) 2019/815 establishing ESEF. [5]

## Sources

1. Inline XBRL Part 1: Specification 1.1. XBRL International. published 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (checked 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. published 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (checked 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). published 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (checked 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). published 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (checked 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). published 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (checked 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). published 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (checked 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. published 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (checked 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). published 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (checked 2026-12-04; tier 1: government or public registry)

## Cite this page

Mimirwiki. "XBRL (Extensible Business Reporting Language)." Version 2077b2db, 2026-12-04. https://mimirwiki.com/wiki/xbrl

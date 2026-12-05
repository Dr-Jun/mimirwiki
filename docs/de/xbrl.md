---
title: "XBRL (Extensible Business Reporting Language)"
subtitle: "Offener Standard für die digitale Berichterstattung zur maschinenlesbaren Auszeichnung von Finanz- und Geschäftsdaten"
canonical_url: https://mimirwiki.com/de/wiki/xbrl
language: de
page_class: concept
revision_sha256: 785b2eda2c6afad49167abb690bc211f59a09dec40ee1c70a77a76eac2009f96
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/xbrl.md
  txt: https://mimirwiki.com/de/wiki/xbrl.txt
  json: https://mimirwiki.com/de/wiki/xbrl.json
  jsonld: https://mimirwiki.com/de/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  zh: https://mimirwiki.com/zh/wiki/xbrl
  es: https://mimirwiki.com/es/wiki/xbrl
  fr: https://mimirwiki.com/fr/wiki/xbrl
  pt: https://mimirwiki.com/pt/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  it: https://mimirwiki.com/it/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# XBRL (Extensible Business Reporting Language)

> XBRL ist ein offener Standard für die digitale Berichterstattung. Er zeichnet Finanz- und Geschäftsangaben so aus, dass Software die gemeldeten Zahlen automatisch auslesen, validieren und vergleichen kann. Eine Taxonomie definiert Berichtsbegriffe und ihre Beziehungen. Ein Instanzdokument ordnet diesen Begriffen Werte, Berichtszeiträume und Einheiten zu. Inline XBRL (iXBRL) bettet die Kennzeichnungen direkt in HTML- oder XHTML-Dokumente ein und ist unter anderem nach den Vorschriften der US-Börsenaufsicht SEC und dem europäischen ESEF-Regelwerk vorgeschrieben.

Die Extensible Business Reporting Language (XBRL) ist ein offener, weltweit eingesetzter Standard zur Strukturierung von Geschäfts- und Finanzberichten. Er verknüpft gemeldete Werte mit maschinenlesbaren Kennzeichnungen, Definitionen und Kontextangaben.

**Auch bekannt als:** Extensible Business Reporting Language, iXBRL, Inline XBRL

## Wichtige Fakten

- **Für den Standard zuständige Organisation:** XBRL International [1]
- **Kernbestandteile:** Taxonomie (Berichtsbegriffe) und Fakten im Instanzdokument (Werte) [2]
- **Inline XBRL 1.1:** Empfehlung am 18. November 2013 veröffentlicht [1]
- **Vorschriften der US-Börsenaufsicht SEC:** XBRL-Vorschrift von 2009 und iXBRL-Vorschrift von 2018 (17 CFR §232.405) [3]
- **Vorgaben der EU:** ESEF-Verordnung (EU) 2019/815 (XHTML und iXBRL) [5]
- **Internationale Taxonomie:** IFRS-Rechnungslegungstaxonomie (IFRS Accounting Taxonomy) der IFRS Foundation [7]

## Grunddaten

- **Kategorie:** Standard für die digitale Unternehmensberichterstattung [2]
- **Wichtige Variante:** Inline XBRL (iXBRL) in HTML oder XHTML [1]
- **US-Vorschrift:** 17 CFR §232.405 (interaktive Datendatei, Interactive Data File) [4]
- **EU-Verordnung:** Delegierte Verordnung (EU) 2019/815 der Kommission [5]
- **Aufsicht in der EU:** ESMA (elektronische Berichterstattung) [6]
- **Rechnungslegungstaxonomie:** IFRS-Rechnungslegungstaxonomie (IFRS Accounting Taxonomy) [7]

## Zusammenspiel von Taxonomien und gemeldeten Fakten

XBRL trennt gemeinsame Berichtsdefinitionen von unternehmensspezifischen Zahlen. Eine **Taxonomie** dient als strukturiertes Wörterbuch. Sie definiert Berichtsbegriffe wie Umsatzerlöse oder Bilanzsumme sowie Bezeichnungen, Verweise und Beziehungen für Berechnungen oder die Darstellung.[2][7]

Ein einzelner Unternehmensbericht enthält **Fakten**. Jeder gemeldete Wert ist mit einem Begriff aus der Taxonomie und mit Kontextangaben verknüpft. Dazu gehören etwa das berichtende Unternehmen, die Rechnungslegungsperiode, die Währung oder Maßeinheit und die Genauigkeit des Werts. So kann Software vergleichbare Kennzahlen automatisch auslesen, ohne sie aus unstrukturiertem Text extrahieren zu müssen.[2]

## Inline XBRL (iXBRL) für Menschen und Maschinen lesbar

Klassische XBRL-Instanzdokumente waren separate XML-Dateien zur maschinellen Verarbeitung. Berichtspflichtige mussten daher sowohl einen für Menschen lesbaren HTML-Bericht als auch eine separate XBRL-Anlage erstellen.[2] **Inline XBRL (iXBRL)** wurde mit der Empfehlung zu Inline XBRL 1.1 von XBRL International am 18. November 2013 standardisiert. Es bettet maschinenlesbare XBRL-Kennzeichnungen direkt in ein HTML- oder XHTML-Dokument ein.[1][2]

Da Darstellung und strukturierte Daten in derselben Datei vorliegen, können Aufsichtsbehörden und Anleger den formatierten Abschluss im Browser lesen, während Software die zugrunde liegenden, ausgezeichneten Einzelangaben exakt ausliest.[1][2]

## Vorgaben der US-Börsenaufsicht SEC und der Europäischen Union (ESEF)

In den Vereinigten Staaten schrieb die Börsenaufsicht Securities and Exchange Commission (SEC) mit ihrer endgültigen Regelung vom 10. Februar 2009 erstmals interaktive XBRL-Daten für die Finanzberichterstattung vor. Mit ihrer endgültigen Regelung vom 16. August 2018 beschloss sie die schrittweise Umstellung der erfassten operativ tätigen Unternehmen und Fonds auf Inline XBRL.[3][8] Die genauen Einreichungsanforderungen sind in 17 CFR §232.405 festgelegt.[4]

In der Europäischen Union führte die Delegierte Verordnung (EU) 2019/815 der Kommission das einheitliche europäische elektronische Berichtsformat (European Single Electronic Format, ESEF) ein, das der Aufsicht der ESMA unterliegt. Emittenten an geregelten Märkten in der EU müssen ihre Jahresfinanzberichte in XHTML erstellen und ihre IFRS-Konzernabschlüsse mit XBRL-Kennzeichnungen auszeichnen, die der IFRS-Rechnungslegungstaxonomie der IFRS Foundation entsprechen.[5][6][7]

## Geltungsbereich der Vorschriften und Datenqualität

Der genaue Umfang der Einreichungspflichten, die Termine für die schrittweise Einführung und die zulässigen unternehmensspezifischen Erweiterungen der Auszeichnung hängen von der jeweiligen Rechtsordnung, der Art der Einreichung und der Rechnungslegungsperiode ab.[4][5][6] Auch wenn eine Einreichung der XBRL-Syntax entspricht, hängen die korrekte Auszeichnung und die Vergleichbarkeit zwischen Unternehmen von der richtigen Auswahl der Berichtsbegriffe ab und müssen unabhängig geprüft werden.[2][7]

## Häufig gestellte Fragen

### Wie greifen eine XBRL-Taxonomie und die gemeldeten Fakten ineinander?

Eine Taxonomie definiert standardisierte Berichtsbegriffe und ihre Beziehungen, etwa für Posten nach IFRS oder US-GAAP. Ein einzelner Bericht ordnet diesen Begriffen konkrete Zahlenwerte, Berichtszeiträume und Einheiten zu. [2][7]

### Was ergänzt Inline XBRL (iXBRL) gegenüber klassischem XBRL?

iXBRL bettet maschinenlesbare XBRL-Kennzeichnungen direkt in eine für Menschen lesbare HTML- oder XHTML-Datei ein. Dadurch entfällt die getrennte Pflege eines Dokuments für die Darstellung und einer XML-Datei für die Daten. [1][2]

### Wie setzen die US-Börsenaufsicht SEC und die Europäische Union XBRL ein?

Die SEC verlangt nach 17 CFR §232.405 die Einreichung interaktiver Daten in Inline XBRL. Die ESEF-Verordnung (EU) 2019/815 schreibt Jahresfinanzberichte in XHTML vor, in denen die IFRS-Konzernabschlüsse mit XBRL-Kennzeichnungen ausgezeichnet sind. [3][4][5][6]

### Gewährleistet XBRL automatisch, dass die ausgezeichneten Zahlen zweier Unternehmen vergleichbar sind?

Nein. XBRL standardisiert die Datenstruktur. Die Genauigkeit der Auszeichnung und die Verwendung eigener Erweiterungen können sich je nach Berichtspflichtigem unterscheiden. Die Vergleichbarkeit muss daher gesondert geprüft werden. [2][7]

## Zitierfähige Sätze

- XBRL verknüpft die in einer Taxonomie definierten Berichtsbegriffe mit unternehmensspezifischen Fakten, die Werte, Berichtszeiträume und Einheiten enthalten. [2][7]
- Inline XBRL (iXBRL 1.1, veröffentlicht am 18. November 2013) bettet XBRL-Kennzeichnungen in HTML oder XHTML ein, sodass dasselbe Dokument von Menschen gelesen und von Software automatisch ausgewertet werden kann. [1][2]
- Die US-Börsenaufsicht SEC führte XBRL 2009 ein und stellte die erfassten Berichtspflichtigen mit ihrer Regelung vom 16. August 2018 auf Inline XBRL um. Die Vorschrift ist in 17 CFR §232.405 festgelegt. [3][4][8]
- Nach der Delegierten Verordnung (EU) 2019/815 (ESEF) erstellen Emittenten an geregelten Märkten ihre Jahresfinanzberichte in XHTML und zeichnen ihre IFRS-Konzernabschlüsse mit XBRL-Kennzeichnungen aus. [5][6][7]

## Zeitleiste

- 2009-02-10: Die US-Börsenaufsicht SEC veröffentlicht ihre endgültige Regelung zur Einführung interaktiver XBRL-Daten für die Finanzberichterstattung (74 FR 6776). [8]
- 2013-11-18: XBRL International veröffentlicht die Empfehlung zu Inline XBRL 1.1. [1]
- 2018-08-16: Die US-Börsenaufsicht SEC veröffentlicht ihre endgültige Regelung zur schrittweisen Einführung von Inline XBRL für die erfassten Berichtspflichtigen (83 FR 40846). [3]
- 2019-05-29: Die EU veröffentlicht die Delegierte Verordnung (EU) 2019/815 der Kommission zur Einführung von ESEF. [5]

## Quellen

1. Inline XBRL Part 1: Specification 1.1. XBRL International. veröffentlicht 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (geprüft 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. veröffentlicht 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (geprüft 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). veröffentlicht 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (geprüft 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). veröffentlicht 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (geprüft 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). veröffentlicht 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (geprüft 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). veröffentlicht 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (geprüft 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. veröffentlicht 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (geprüft 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). veröffentlicht 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (geprüft 2026-12-04; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "XBRL (Extensible Business Reporting Language)." Version 785b2eda, 2026-12-04. https://mimirwiki.com/de/wiki/xbrl

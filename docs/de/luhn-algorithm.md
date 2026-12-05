---
title: "Luhn-Algorithmus"
subtitle: "Modulo-10-Prüfzifferverfahren zur Erkennung von Eingabefehlern in dezimalen Identifikationsnummern"
canonical_url: https://mimirwiki.com/de/wiki/luhn-algorithm
language: de
page_class: concept
revision_sha256: 827b40e5d9c031ccfbb5a52621d03a60a2a30a616860e5feb5ae288f72245b32
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/de/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/de/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/de/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  ja: https://mimirwiki.com/ja/wiki/luhn-algorithm
  zh: https://mimirwiki.com/zh/wiki/luhn-algorithm
  es: https://mimirwiki.com/es/wiki/luhn-algorithm
  fr: https://mimirwiki.com/fr/wiki/luhn-algorithm
  pt: https://mimirwiki.com/pt/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  it: https://mimirwiki.com/it/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# Luhn-Algorithmus

> Der Luhn-Algorithmus ist ein Modulo-10-Prüfzifferverfahren zur Erkennung versehentlicher Tippfehler in numerischen Kennungen. Der IBM-Wissenschaftler Hans Peter Luhn meldete das US-Patent US2950048A am 20. Juli 1954 an. Es wurde am 23. August 1960 erteilt. Das Verfahren verdoppelt von rechts aus jede zweite Ziffer, addiert die daraus entstehenden Einzelziffern und prüft, ob die Summe durch 10 teilbar ist. Es dient ausschließlich der Formatprüfung von Zahlungskartennummern (PANs), IMEIs von Mobilgeräten und US-amerikanischen National Provider Identifiers (NPIs).

Der Luhn-Algorithmus (Modulo-10-Formel nach dem Prinzip Verdoppeln, Addieren, Verdoppeln) ist ein einfaches, von Hans Peter Luhn entwickeltes Prüfsummenverfahren. Mithilfe einer angehängten Prüfziffer erkennt es versehentliche Übertragungsfehler in dezimalen Identifikationsnummern.

**Auch bekannt als:** Luhn-Formel, Modulo-10-Algorithmus, Mod-10-Prüfung

## Wichtige Fakten

- **Erfinder:** Hans Peter Luhn (IBM) [1]
- **US-Patent:** US2950048A (angemeldet am 20. Juli 1954, erteilt am 23. August 1960) [1]
- **Verfahren:** Modulo-10-Prüfziffer nach dem Prinzip Verdoppeln, Addieren, Verdoppeln [5]
- **Wichtige Anwendungen:** Zahlungskartennummern (PANs), IMEIs von Mobilgeräten, US-amerikanische NPIs [2]
- **Präfixregel für NPIs:** Berechnung mit dem Präfix 80840 (entspricht der Addition der Konstanten 24) [5]
- **Aussagekraft der Prüfung:** Reine Formatprüfung ohne Nachweis der tatsächlichen Vergabe [2]

## Grunddaten

- **Kategorie:** Prüfsummen- und Prüfzifferalgorithmus [6]
- **Erfinder:** Hans Peter Luhn [1]
- **Patentnummer:** US2950048A [1]
- **Modul:** 10 [5]
- **Telekommunikationsstandard:** ETSI TS 123 003, Anhang B (IMEI) [4]
- **Standard im Gesundheitswesen:** Spezifikation der CMS zur NPI-Prüfziffer [5]

## Entstehung und Patentgeschichte

Hans Peter Luhn erfand den Luhn-Algorithmus. Sein US-Patent US2950048A („Computer for Verifying Numbers“) wurde am 20. Juli 1954 angemeldet und am 23. August 1960 erteilt.[1] Die Formel wurde zur schnellen und kostengünstigen Fehlererkennung in numerischen Datensätzen entwickelt. Sie wurde gemeinfrei und etablierte sich als Standardverfahren für Prüfziffern im Finanzwesen, in der Telekommunikation und im Gesundheitswesen.[1][4][5]

## Berechnungsschritte für die Modulo-10-Prüfung

Zur Prüfung einer Ziffernfolge mit angehängter Prüfziffer verdoppelt der Algorithmus von rechts nach links jede zweite Ziffer, beginnend mit der vorletzten. Ergibt die Verdopplung eine zweistellige Zahl (10 bis 18), werden deren beide Ziffern addiert. Das entspricht dem Abziehen von 9.[1][5][6]

Die so erhaltenen Werte werden mit den unveränderten Ziffern addiert. Ist die Gesamtsumme modulo 10 gleich 0, besteht die Nummer die Luhn-Prüfung.[5][6] Bei der Berechnung einer neuen Prüfziffer für eine Ziffernfolge beginnt die Verdopplung mit deren letzter Ziffer. Die Prüfziffer ist der Betrag, der bis zum nächsten Vielfachen von 10 fehlt.[5]

## Anwendungen bei Zahlungskarten, IMEIs und US-amerikanischen NPIs

Die Luhn-Prüfziffer ist in standardisierten Kennungssystemen weit verbreitet.

- **Zahlungskartennummern (Primary Account Numbers, PANs)**. Zahlungsnetzwerke und Händler nutzen die Luhn-Prüfung, um falsch eingegebene Kartennummern vor der Autorisierung zu erkennen.[2]
- **IMEIs von Mobilgeräten**. Sowohl das Benutzerhandbuch zur IMEI-Datenbank der GSMA als auch ETSI TS 123 003, Anhang B, schreiben die Luhn-Formel zur Berechnung der 15. Stelle vor, die bei der International Mobile Equipment Identity (IMEI) als Prüfziffer dient.[3][4]
- **US-amerikanische National Provider Identifiers (NPIs)**. Die Centers for Medicare & Medicaid Services (CMS) wenden die Luhn-Formel auf zehnstellige NPIs so an, als wäre ihnen das Präfix `80840` für die Anwendung im Gesundheitswesen und den US-Ländercode vorangestellt. Bei der Prüfung einer zehnstelligen NPI ohne dieses Präfix wird dazu die Konstante 24 addiert.[5]

## Grenzen der Fehlererkennung und Aussagekraft der Formatprüfung

Der Luhn-Algorithmus erkennt jeden Übertragungsfehler, der eine einzelne Ziffer betrifft, sowie die meisten Vertauschungen benachbarter Ziffern. Eine Ausnahme ist die Vertauschung von `09` und `90`. Das Verfahren ist keine kryptografische Hashfunktion und bietet keinen Schutz vor absichtlicher Fälschung.[1][6]

Wie der PCI Security Standards Council in FAQ 1137 betont, bestätigt eine bestandene Luhn-Prüfung lediglich die Einhaltung der syntaktischen Formatvorgaben. Ob eine Zahlungskartennummer tatsächlich vergeben wurde, aktiv ist oder zu einem gültigen Konto gehört, lässt sich daraus nicht ableiten.[2] Der kostenpflichtige Volltext von ISO/IEC 7812-1 wurde nicht direkt eingesehen. Dieser Eintrag stützt sich auf die Dokumentation von USPTO, PCI SSC, GSMA, ETSI, CMS und Apache.[1][2][4][5]

## Häufig gestellte Fragen

### Welche Fehler erkennt der Luhn-Algorithmus?

Er erkennt jeden Eingabefehler, der eine einzelne Ziffer betrifft, und die meisten Vertauschungen benachbarter Ziffern. So lassen sich versehentliche Tippfehler vor der Verarbeitung erkennen. [1][6]

### Beweist eine bestandene Luhn-Prüfung, dass eine Kreditkartennummer tatsächlich vergeben wurde oder aktiv ist?

Nein. Eine bestandene Luhn-Prüfung bestätigt lediglich, dass die Nummer den syntaktischen Formatvorgaben entspricht. Ob die Karte tatsächlich ausgegeben wurde und welchen Status das Konto hat, muss der Kartenaussteller oder das Zahlungsnetzwerk prüfen. [2]

### Wie wird der Luhn-Algorithmus bei US-amerikanischen NPIs angewendet?

Die CMS berechnen die NPI-Prüfziffer so, als stünde vor der neunstelligen Grundnummer das Präfix 80840 für das Gesundheitswesen und die Vereinigten Staaten. Wird das Präfix weggelassen, wird stattdessen die Konstante 24 zur Ziffernsumme addiert. [5]

### Wo wird der Luhn-Algorithmus außer bei Zahlungskarten eingesetzt?

Er ist als Verfahren zur Berechnung der Prüfziffer von IMEIs für Mobilgeräte (GSMA und ETSI TS 123 003, Anhang B) und von National Provider Identifiers (NPIs) im US-Gesundheitswesen standardisiert. [3][4][5]

## Zitierfähige Sätze

- Hans Peter Luhn meldete das US-Patent US2950048A am 20. Juli 1954 an. Es wurde am 23. August 1960 erteilt. [1]
- Bei der Luhn-Prüfung wird von rechts aus jede zweite Ziffer verdoppelt. Bei zweistelligen Ergebnissen werden deren Ziffern addiert. Die Prüfung ist bestanden, wenn die Gesamtsumme modulo 10 gleich null ist. [1][5][6]
- Der Algorithmus wird für die Prüfziffern von Zahlungskartennummern (PANs), IMEIs von Mobilgeräten (GSMA und ETSI TS 123 003, Anhang B) und US-amerikanischen NPIs (CMS, mit der Konstanten 24 für das Präfix 80840) verwendet. [2][3][4][5]
- Eine bestandene Luhn-Prüfung bestätigt lediglich die Gültigkeit des Formats. Sie gibt keine Auskunft darüber, ob eine Zahlungskarte tatsächlich ausgegeben oder eine Kennung tatsächlich vergeben wurde oder ob die Karte beziehungsweise Kennung aktiv ist. [2]

## Zeitleiste

- 1954-07-20: Hans Peter Luhn reicht die US-Patentanmeldung US2950048A für einen Computer zur Überprüfung von Nummern ein. [1]
- 1960-08-23: Das US-Patent US2950048A wird veröffentlicht und erteilt. [1]
- 2004-01-23: Die CMS veröffentlichen die Spezifikation zur NPI-Prüfziffer, die die Luhn-Formel mit der Konstanten 24 für das Präfix 80840 verwendet. [5]
- 2024-09: ETSI veröffentlicht TS 123 003 V18.7.0. Anhang B beschreibt die Luhn-Prüfziffer für IMEIs von Mobilgeräten. [4]

## Quellen

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). veröffentlicht 1960-08-23. https://patents.google.com/patent/US2950048A/en (geprüft 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. veröffentlicht 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (geprüft 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. veröffentlicht 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (geprüft 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). veröffentlicht 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (geprüft 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). veröffentlicht 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (geprüft 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. veröffentlicht 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (geprüft 2026-12-04; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Luhn-Algorithmus." Version 827b40e5, 2026-12-04. https://mimirwiki.com/de/wiki/luhn-algorithm

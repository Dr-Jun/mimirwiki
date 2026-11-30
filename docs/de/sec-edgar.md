---
title: "SEC EDGAR"
subtitle: "System der US-Wertpapieraufsichtsbehörde (U.S. Securities and Exchange Commission) zur elektronischen Einreichung und Veröffentlichung von Unterlagen"
canonical_url: https://mimirwiki.com/de/wiki/sec-edgar
language: de
page_class: anchor
revision_sha256: 79f8dab71f68fecabe3616ecd1213af902b16d6913f5ec2e57645306b10e6abf
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/sec-edgar.md
  txt: https://mimirwiki.com/de/wiki/sec-edgar.txt
  json: https://mimirwiki.com/de/wiki/sec-edgar.json
  jsonld: https://mimirwiki.com/de/wiki/sec-edgar.jsonld
translations:
  en: https://mimirwiki.com/wiki/sec-edgar
  ko: https://mimirwiki.com/ko/wiki/sec-edgar
  ja: https://mimirwiki.com/ja/wiki/sec-edgar
  zh: https://mimirwiki.com/zh/wiki/sec-edgar
  es: https://mimirwiki.com/es/wiki/sec-edgar
  fr: https://mimirwiki.com/fr/wiki/sec-edgar
  pt: https://mimirwiki.com/pt/wiki/sec-edgar
  ru: https://mimirwiki.com/ru/wiki/sec-edgar
  it: https://mimirwiki.com/it/wiki/sec-edgar
  hi: https://mimirwiki.com/hi/wiki/sec-edgar
  ar: https://mimirwiki.com/ar/wiki/sec-edgar
---

# SEC EDGAR

> EDGAR (Electronic Data Gathering, Analysis, and Retrieval) ist das zentrale System der US-Wertpapieraufsicht SEC für die Einreichung von Wertpapierunterlagen wie den Formularen 10-K, 10-Q und 8-K. Die öffentliche Datenbank ist kostenlos durchsuchbar. Jeder Einreichende wird durch einen Central Index Key (CIK) identifiziert. Die JSON-APIs auf data.sec.gov erfordern keinen API-Schlüssel. Der automatisierte Zugriff ist auf 10 Anfragen pro Sekunde begrenzt.

EDGAR (Electronic Data Gathering, Analysis, and Retrieval) ist das zentrale System der US-Wertpapieraufsichtsbehörde (U.S. Securities and Exchange Commission, SEC), über das Unternehmen und andere Einreichende Unterlagen nach dem Securities Act von 1933, dem Securities Exchange Act von 1934, dem Trust Indenture Act von 1939 und dem Investment Company Act von 1940 einreichen. Der Zugang zur öffentlichen EDGAR-Datenbank ist kostenlos. EDGAR weist jedem Einreichenden einen Central Index Key (CIK) und jeder angenommenen Einreichung eine eindeutige Einreichungsnummer (Accession Number) zu. Auf data.sec.gov veröffentlicht die SEC außerdem Einreichungsverläufe und aus den Unterlagen extrahierte XBRL-Finanzdaten im JSON-Format über REST-APIs. Diese erfordern weder eine Authentifizierung noch einen API-Schlüssel.

**Auch bekannt als:** EDGAR, Electronic Data Gathering, Analysis, and Retrieval, SEC-EDGAR-Datenbank, EDGAR-Einreichungssystem, data.sec.gov

## Wichtige Fakten

- **Betreiber:** U.S. Securities and Exchange Commission (EDGAR Business Office) [1]
- **Kennung des Einreichenden:** Central Index Key (CIK), in API-URLs mit führenden Nullen auf 10 Stellen aufgefüllt [2]
- **Anfragelimit:** 10 Anfragen pro Sekunde je Nutzer (Stand 2026-11-21) [3]
- **API-Authentifizierung:** Keine Authentifizierung und kein API-Schlüssel erforderlich (Stand 2026-11-21) [2]
- **Umfang der Volltextsuche:** Elektronische Einreichungen seit 2001 (Stand 2026-11-21) [6]

## Grunddaten

- **Vollständiger Name:** Electronic Data Gathering, Analysis, and Retrieval [1]
- **Betreiber:** U.S. Securities and Exchange Commission [1]
- **Zuständige Stelle:** EDGAR Business Office [1]
- **Kennung des Einreichenden:** Central Index Key (CIK) [3]
- **Kennung der Einreichung:** Einreichungsnummer (Accession Number), zum Beispiel 0001193125-15-118890 [3]
- **Öffentlicher Zugang:** Kostenlos [1]
- **Daten-APIs:** REST-APIs auf data.sec.gov mit JSON-Ausgabe für Einreichungen (Submissions), einzelne XBRL-Berichtspositionen eines Unternehmens (Company Concept), sämtliche XBRL-Berichtspositionen eines Unternehmens (Company Facts) und kalenderperiodenbezogene Daten (Frames) [2]
- **API-Authentifizierung:** Keine erforderlich (Stand 21. November 2026) [2]
- **Anfragelimit:** 10 Anfragen pro Sekunde (Stand 21. November 2026) [3]
- **Einreichungszeiten:** An Geschäftstagen von 6:00 bis 22:00 Uhr US-Ostküstenzeit (Eastern Time) [3]
- **Umfang der Volltextsuche:** Elektronische Einreichungen seit 2001 [6]
- **Anmeldung für Einreichende:** Zugangsdaten eines persönlichen Login.gov-Kontos mit Mehrfaktor-Authentifizierung [7]

## SEC EDGAR und seine Nutzer

Die SEC bezeichnet EDGAR (Electronic Data Gathering, Analysis, and Retrieval) als ihr zentrales System für Unternehmen und andere Einreichende, die Unterlagen nach dem Securities Act von 1933, dem Securities Exchange Act von 1934, dem Trust Indenture Act von 1939 und dem Investment Company Act von 1940 vorlegen.[1] Laut einer zuletzt am 28. November 2025 überprüften Seite der SEC verarbeitet das System täglich etwa 4.700 Einreichungen, stellt der Öffentlichkeit jährlich 3.000 Terabyte an Daten zur Verfügung und nimmt im Jahresdurchschnitt 40.000 neue Einreichende auf.[1] Das EDGAR Business Office trägt die fachliche Verantwortung für das System. Zu seinen Aufgaben gehören die Steuerung des Systems, die strategische Planung und die Unterstützung der Einreichenden.[1]

Nach Angaben der SEC müssen sowohl US-amerikanische als auch ausländische Unternehmen Registrierungserklärungen, regelmäßige Berichte und andere Formulare elektronisch über EDGAR einreichen. Alle Interessierten können die Informationen kostenlos abrufen und herunterladen.[3] Neben Unternehmensunterlagen enthält die öffentliche Datenbank Angaben von Investmentfonds, börsengehandelten Fonds (ETFs), Anbietern variabler Rentenversicherungen und Einzelpersonen.[1] EDGAR nimmt an Geschäftstagen von Montag bis Freitag zwischen 6:00 und 22:00 Uhr US-Ostküstenzeit neue Einreichungen entgegen. Manche Einreichungen werden erst am nächsten Geschäftstag veröffentlicht, wenn die Übermittlung nach 17:30 Uhr US-Ostküstenzeit beginnt. Bei den Formularen 3, 4 und 5 zu Wertpapierbeteiligungen gilt dafür 22:00 Uhr.[3]

Die SEC begann 1983 mit der Entwicklung eines elektronischen Offenlegungssystems und stellte das funktionsfähige EDGAR-System am 15. Juli 1992 für freiwillige Einreichungen bereit. Die am 23. Februar 1993 erlassenen Vorschriften machten die elektronische Einreichung verpflichtend. Die schrittweise Einführung begann am 26. April 1993. Die Vorschriften, die ausländische Emittenten zur Einreichung über EDGAR verpflichteten, traten am 4. November 2002 in Kraft.[9] Auf ihrer Seite zum Datenzugang gibt die SEC an, dass EDGAR 1994/1995 startete und seine Indexdateien alle öffentlichen Einreichungen ab dem dritten Quartal 1994 aufführen.[3]

## EDGAR-Kennungen für Einreichende und Einreichungen

Bei der Registrierung für Einreichungen bei der SEC vergibt EDGAR an jeden Einreichenden eine eindeutige numerische Kennung, den Central Index Key (CIK). Ein CIK bleibt seinem Inhaber eindeutig zugeordnet und wird nicht erneut vergeben.[3] Zu den Einreichenden gehören Unternehmen, Fonds und Einzelpersonen. Ein CIK kann mehreren Namen zugeordnet sein, wenn ein Unternehmen oder Fonds seinen Namen geändert hat.[3] In den API-URLs auf data.sec.gov wird der CIK mit führenden Nullen auf 10 Stellen aufgefüllt.[2]

EDGAR weist jeder angenommenen Einreichung automatisch eine eindeutige Einreichungsnummer (Accession Number) zu. Im Beispiel der SEC, 0001193125-15-118890, entsprechen die ersten zehn Ziffern dem CIK der Stelle, die die Unterlagen übermittelt hat. Das kann das Unternehmen selbst oder ein mit der Einreichung beauftragter Dritter sein. Die nächsten zwei Ziffern geben das Jahr an. Die letzte Zifferngruppe ist die laufende Nummer der Einreichungen unter diesem CIK. Die Zählung beginnt meist zu Beginn jedes Kalenderjahres von Neuem.[3] Die folgende Tabelle fasst beide Kennungsformate zusammen.[2][3]

| Kennung | Schreibweise in der SEC-Dokumentation | Identifiziert |
| --- | --- | --- |
| Central Index Key (CIK) | `CIK##########` in API-URLs, mit führenden Nullen auf 10 Stellen aufgefüllt | Ein einreichendes Unternehmen, einen Fonds oder eine Einzelperson |
| Einreichungsnummer (Accession Number) | `0001193125-15-118890` (CIK der übermittelnden Stelle, zweistellige Jahreszahl, laufende Nummer) | Eine angenommene Einreichung |

Die Dokumente werden unter Pfaden gespeichert, die aus beiden Kennungen gebildet werden. Im Beispielpfad der SEC, `/Archives/edgar/data/1122304/000119312515118890/`, entspricht das erste Unterverzeichnis dem CIK und das zweite der Einreichungsnummer ohne Bindestriche. Diese Pfadform steht für Einreichungen nach dem 26. Mai 2000 zur Verfügung. Die Verzeichnisse zu einzelnen CIKs und Einreichungsnummern lassen sich durchsuchen. Für das übergeordnete Verzeichnis `/Archives/edgar/data/` ist kein Verzeichnisinhalt abrufbar.[3] Die SEC veröffentlicht außerdem die Datei `company_tickers.json`, die Börsenkürzel, CIKs und Unternehmensnamen einander zuordnet. Sie aktualisiert die Datei regelmäßig und übernimmt keine Gewähr für die Richtigkeit oder den Umfang der Angaben.[3]

## Häufige EDGAR-Formulartypen

EDGAR ordnet jede Einreichung einem Formulartyp zu. Der Zusatz „/A“, etwa bei 10-K/A, kennzeichnet eine Änderung zu einer früheren Einreichung.[5] Die folgende Tabelle enthält Formulartypen, die die SEC in ihren Hinweisen zur Recherche in Einreichungen und zum Formular D beschreibt.[5][11]

| Formulartyp | Beschreibung |
| --- | --- |
| 10-K | Jahresbericht mit geprüftem Jahresabschluss |
| 10-Q | Quartalsbericht mit ungeprüftem Quartalsabschluss |
| 8-K | Bericht über wesentliche Ereignisse oder Informationen, der vor dem nächsten regulären Bericht veröffentlicht wird |
| S-1 | Registrierungserklärung für das öffentliche Angebot und den Verkauf von Wertpapieren, häufig bei einem Börsengang |
| 4 | Meldung über Änderungen am wirtschaftlichen Eigentum eines Unternehmensinsiders an Wertpapieren, einzureichen innerhalb von zwei Geschäftstagen nach der Transaktion |
| 20-F | Jahresbericht oder Registrierungserklärung eines ausländischen privaten Emittenten (Foreign Private Issuer) |
| D | Anzeige eines nach Regulation D von der Registrierungspflicht befreiten Wertpapierangebots |

Mit dem Formular D wird der SEC über EDGAR ein nach Regulation D von der Registrierungspflicht befreites Angebot angezeigt. Die Anzeige muss innerhalb von 15 Tagen nach dem ersten Verkauf von Wertpapieren eingereicht werden. Laut einer zuletzt am 24. April 2026 überprüften Seite erhebt die SEC keine Gebühren für die Eröffnung oder Führung eines EDGAR-Kontos oder für die Einreichung einer Anzeige oder Änderung mit Formular D.[11] Ein Unternehmen benötigt ein EDGAR-Konto und damit einen CIK, bevor es ein Formular D einreichen kann.[11]

Die Finanzabschlüsse aus mehreren EDGAR-Formulartypen stehen auch als strukturierte Daten zur Verfügung. Die XBRL-APIs auf data.sec.gov decken die Formulare 10-Q, 10-K, 8-K, 20-F, 40-F und 6-K sowie deren Varianten ab. Laut SEC wurde XBRL erstmals 2009 verpflichtend.[2] Die SEC beschreibt XBRL als XML-basiertes Format für die Übermittlung von Finanzabschlüssen. Die Daten werden entweder als separate XML-Datei eingereicht oder als Inline XBRL in HTML-Berichte eingebettet.[2]

## APIs auf data.sec.gov, XBRL-Frames und Zugriffsregeln der SEC

Die SEC stellt auf data.sec.gov REST-APIs bereit, die EDGAR-Daten im JSON-Format liefern. Stand 21. November 2026 erfordern diese APIs weder eine Authentifizierung noch einen API-Schlüssel. Sie decken den Einreichungsverlauf jedes Einreichenden und die XBRL-Daten aus Finanzabschlüssen ab.[2] Die dokumentierten Endpunkte sind in der folgenden Tabelle aufgeführt.[2]

| Endpunkt | Rückgabe |
| --- | --- |
| `https://data.sec.gov/submissions/CIK##########.json` | Einreichungsverlauf eines Einreichenden mit Metadaten wie aktuellem Namen, früheren Namen, Börsen und Börsenkürzeln |
| `https://data.sec.gov/api/xbrl/companyconcept/CIK##########/us-gaap/AccountsPayableCurrent.json` | Alle XBRL-Angaben eines Unternehmens zu einer bestimmten Berichtsposition |
| `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | Daten zu sämtlichen XBRL-Berichtspositionen eines Unternehmens in einem einzigen Aufruf |
| `https://data.sec.gov/api/xbrl/frames/us-gaap/AccountsPayableCurrent/USD/CY2019Q1I.json` | Je eine Angabe pro berichtender Einheit für den abgefragten Kalenderzeitraum |

Der Submissions-Endpunkt liefert die Einreichungen aus mindestens einem Jahr oder die 1.000 neuesten Einreichungen, je nachdem, welche Menge größer ist. Für ältere Einreichungen verweist er auf zusätzliche Dateien. Der Frames-Endpunkt erwartet `CY####` für Jahresdaten, `CY####Q#` für Quartalsdaten oder `CY####Q#I` für Stichtagsdaten. Er gibt für jede Einheit die Angabe zurück, die am besten zur abgefragten Kalenderperiode passt. Die XBRL-Endpunkte fassen nur Angaben zusammen, die auf einer nicht unternehmensspezifischen Taxonomie wie us-gaap, ifrs-full, dei oder srt beruhen und für die gesamte einreichende Einheit gelten.[2] Die APIs werden bei der Veröffentlichung von Einreichungen in Echtzeit aktualisiert. Die Verarbeitung dauert in der Regel weniger als eine Sekunde bei Einreichungen und weniger als eine Minute bei XBRL-Daten. Die vollständigen Archive beider Datensätze (`submissions.zip` und `companyfacts.zip`) werden jede Nacht gegen 3:00 Uhr US-Ostküstenzeit neu veröffentlicht.[2]

Für den automatisierten Zugriff auf EDGAR gelten die Regeln der SEC für den fairen Zugang (Fair Access). Stand 21. November 2026 sind höchstens 10 Anfragen pro Sekunde zulässig. Die SEC bittet darum, dass automatisierte Clients in ihren Anfrage-Headern einen User Agent angeben. Der von der SEC als Beispiel angegebene Wert für `User-Agent` besteht aus einem Unternehmensnamen, gefolgt von der E-Mail-Adresse eines administrativen Ansprechpartners.[3] Das Limit gilt je Nutzer unabhängig von der Zahl der eingesetzten Rechner. Die SEC behält sich vor, IP-Adressen zu sperren, von denen zu viele Anfragen ausgehen.[4] data.sec.gov unterstützt kein Cross-Origin Resource Sharing (CORS). Die SEC gibt an, bei der Entwicklung oder Fehlerbehebung von Skripten für automatisierte Downloads keinen technischen Support leisten zu können.[2]

## EDGAR Next und die Änderungen bei Zugang und Kontoverwaltung

Unter dem Namen EDGAR Next fasst die SEC Änderungen an Vorschriften und Formularen für den Zugang der Einreichenden und die Verwaltung ihrer EDGAR-Konten zusammen, die sie am 27. September 2024 beschloss.[8] Die Änderungen verpflichten Einreichende, namentlich benannte Personen zur Verwaltung ihrer EDGAR-Konten zu berechtigen. Wer im Namen eines Einreichenden handelt, muss die Zugangsdaten eines persönlichen Login.gov-Kontos verwenden. Die SEC überarbeitete außerdem das Formular ID für die Beantragung des EDGAR-Zugangs und führte optionale APIs ein, über die Einreichende Unterlagen übermitteln, Informationen abrufen und ihre Konten verwalten können.[8] Das geänderte Formular ID war ab dem 24. März 2025 zu verwenden. An diesem Tag traten sämtliche Änderungen in Kraft. Ab dem 15. September 2025 war die Einhaltung aller Änderungen verpflichtend.[8]

Laut der zuletzt am 22. Dezember 2025 überprüften EDGAR-Next-Seite der SEC können Unterlagen nur unter Einhaltung der EDGAR-Next-Vorgaben eingereicht werden. Die Frist für die Umstellung bestehender Konten ist abgelaufen. Einreichende müssen sich entweder für EDGAR Next angemeldet haben oder über einen Antrag mit Formular ID verfügen, der am oder nach dem 24. März 2025 genehmigt wurde. Wer keinen Zugang hat, beantragt ihn mit Formular ID auf der Website EDGAR Filer Management.[7] Für die Anmeldung auf jeder der drei EDGAR-Websites (EDGAR Filer Management, EDGAR Online Forms und EDGAR Filing) sind die Zugangsdaten eines persönlichen Login.gov-Kontos und eine Mehrfaktor-Authentifizierung erforderlich. Die früheren Anmeldeverfahren wurden eingestellt.[7] Die APIs für Einreichende werden getrennt von den öffentlichen APIs auf data.sec.gov dokumentiert. Die zugehörigen Anleitungen behandeln API-Token für Einreichende und für einzelne Nutzer.[2]

## Aussagekraft und Grenzen von EDGAR-Einreichungen

Die Veröffentlichung einer Einreichung in SEC EDGAR belegt keine Prüfung ihres Inhalts durch die SEC. Die Division of Corporation Finance der SEC prüft Einreichungen gezielt und erklärt, dass ihr Prüfverfahren keine Gewähr für die Vollständigkeit und Richtigkeit der offengelegten Informationen bietet. Die Verantwortung dafür liegt beim Unternehmen und den übrigen Personen, die an der Erstellung der Unterlagen beteiligt sind.[10] Nach dem Sarbanes-Oxley Act von 2002 prüft die Abteilung die Unterlagen jedes berichtspflichtigen Unternehmens mindestens einmal alle drei Jahre in einem gewissen Umfang. Die Abteilung weist außerdem darauf hin, dass sie weder die Vorzüge einer Transaktion beurteilt noch entscheidet, ob eine Anlage für einen bestimmten Anleger geeignet ist.[10]

Eine Einreichung in EDGAR ist auch kein Nachweis einer Registrierung oder Genehmigung. Auf ihrem Anlegerinformationsportal Investor.gov erklärt die SEC, dass eine Einreichung bei der Behörde keine Registrierung der betreffenden Person oder Firma bei der SEC bewirkt und dass die SEC keine Registrierungsbescheinigungen ausstellt.[12] Dieselbe Seite weist darauf hin, dass die Einreichung eines Formulars D keine Aussage darüber zulässt, ob eine Person oder Firma bei der SEC registriert ist oder über eine Zulassung der SEC verfügt.[12]

Auch der Umfang der öffentlichen EDGAR-Suchwerkzeuge ist begrenzt. Die Volltextsuche erfasst ausschließlich seit 2001 elektronisch eingereichte Unterlagen einschließlich beigefügter Anlagen.[6] Einige Unterlagen werden weiterhin auf Papier eingereicht und sind über EDGAR nicht zugänglich. Die SEC kann eine Einreichung nach ihrer Annahme auf Antrag des Einreichenden entfernen oder korrigieren, etwa wenn ein Dokument dem falschen Einreichenden zugeordnet wurde oder eine frühere Einreichung doppelt übermittelt wurde.[3]

## Häufig gestellte Fragen

### Was ist ein CIK?

Der Central Index Key (CIK) ist die eindeutige numerische Kennung, die EDGAR bei der Registrierung für Einreichungen bei der SEC vergibt. Ein CIK wird nicht erneut vergeben. In den APIs auf data.sec.gov wird er mit führenden Nullen auf 10 Stellen aufgefüllt. [3][2]

### Erfordern die SEC-EDGAR-APIs einen API-Schlüssel?

Stand 21. November 2026 erfordern die APIs auf data.sec.gov laut SEC weder eine Authentifizierung noch einen API-Schlüssel. Automatisierte Anfragen sind auf 10 pro Sekunde begrenzt. Die SEC bittet Clients, in den Anfrage-Headern einen User Agent anzugeben. [2][3]

### Prüft die SEC die Richtigkeit der Einreichungen in EDGAR?

Die Division of Corporation Finance der SEC prüft ausgewählte Einreichungen. Laut der Abteilung bietet dieses Verfahren keine Gewähr für die Vollständigkeit und Richtigkeit der offengelegten Informationen. Dafür sind das Unternehmen und die übrigen Personen verantwortlich, die an der Erstellung der Unterlagen beteiligt sind. [10]

### Wie weit reichen die Einreichungen in EDGAR zurück?

Laut SEC startete EDGAR 1994/1995. Die Indexdateien führen öffentliche Einreichungen ab dem dritten Quartal 1994 auf. Die Volltextsuche erfasst seit 2001 elektronisch eingereichte Unterlagen. [3][6]

### Was ist EDGAR Next?

EDGAR Next umfasst Änderungen an Vorschriften und Formularen für den Zugang zu EDGAR und die Kontoverwaltung, die die SEC am 27. September 2024 beschloss. Die Änderungen traten am 24. März 2025 in Kraft und waren ab dem 15. September 2025 vollständig einzuhalten. Für die Anmeldung bei EDGAR sind nun die Zugangsdaten eines persönlichen Login.gov-Kontos mit Mehrfaktor-Authentifizierung erforderlich. [8][7]

### Worin unterscheiden sich die Formulare 10-K, 10-Q und 8-K?

Formular 10-K ist der Jahresbericht mit geprüftem Jahresabschluss. Formular 10-Q ist der Quartalsbericht mit ungeprüftem Quartalsabschluss. Mit Formular 8-K werden wesentliche Ereignisse oder Informationen vor dem nächsten planmäßigen Quartals- oder Jahresbericht offengelegt. [5]

## Zitierfähige Sätze

- EDGAR steht für Electronic Data Gathering, Analysis, and Retrieval. [1]
- Die von EDGAR vergebenen CIKs bleiben den Einreichenden eindeutig zugeordnet und werden nicht erneut vergeben. [3]
- Stand 21. November 2026 erfordern die APIs der SEC auf data.sec.gov weder eine Authentifizierung noch einen API-Schlüssel. [2]
- Stand 21. November 2026 erlaubt die SEC beim automatisierten Zugriff auf EDGAR höchstens 10 Anfragen pro Sekunde. [3]
- Die EDGAR-Volltextsuche erfasst seit 2001 elektronisch eingereichte Unterlagen. [6]
- Die SEC beschloss die Änderungen an Vorschriften und Formularen für EDGAR Next am 27. September 2024. [8]
- Laut der Division of Corporation Finance der SEC bietet das Prüfverfahren keine Gewähr für die Vollständigkeit und Richtigkeit der offengelegten Informationen. [10]
- Formular D ist innerhalb von 15 Tagen nach dem ersten Verkauf von Wertpapieren einzureichen. [11]

## Zeitleiste

- 1992-07-15: Das funktionsfähige EDGAR-System wird für freiwillige Einreichungen bereitgestellt. [9]
- 1993-02-23: Die SEC veröffentlicht Mitteilungen über den Erlass vorläufiger Vorschriften, die elektronische Einreichungen verpflichtend machen. [9]
- 1993-04-26: Die schrittweise Umstellung der Einreichenden auf EDGAR beginnt. [9]
- 1994-12-19: Mit SEC Release No. 33-7122 werden die vorläufigen EDGAR-Vorschriften endgültig und gelten für alle in den USA ansässigen registrierten Unternehmen und Personen. [9]
- 1999-06-28: EDGAR beginnt im laufenden Betrieb mit der Annahme von Einreichungen im HTML-Format. [9]
- 2002-11-04: Die Vorschriften, nach denen ausländische Emittenten ihre SEC-Unterlagen über EDGAR einreichen müssen, treten in Kraft. [9]
- 2024-09-27: Die SEC beschließt die Änderungen an Vorschriften und Formularen für den Zugang zu EDGAR und die Kontoverwaltung im Rahmen von EDGAR Next. [8]
- 2025-03-24: Die Änderungen für EDGAR Next treten in Kraft. Das geänderte Formular ID ist ab diesem Zeitpunkt verpflichtend. [8]
- 2025-09-15: Alle Änderungen an Vorschriften und Formularen für EDGAR Next sind verbindlich einzuhalten. [8]

## Quellen

1. SEC.gov | About EDGAR. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/about-edgar (geprüft 2026-11-21; tier 1: government or public registry)
2. SEC.gov | EDGAR Application Programming Interfaces (APIs). U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-application-programming-interfaces (geprüft 2026-11-21; tier 1: government or public registry)
3. SEC.gov | Accessing EDGAR Data. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data (geprüft 2026-11-21; tier 1: government or public registry)
4. SEC.gov | Developer Resources. U.S. Securities and Exchange Commission. https://www.sec.gov/about/developer-resources (geprüft 2026-11-21; tier 1: government or public registry)
5. SEC.gov | Using EDGAR to Research Investments. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/using-edgar-research-investments (geprüft 2026-11-21; tier 1: government or public registry)
6. SEC.gov | EDGAR Full Text Search FAQ. U.S. Securities and Exchange Commission. https://www.sec.gov/edgar/search/efts-faq.html (geprüft 2026-11-21; tier 1: government or public registry)
7. SEC.gov | EDGAR Next: Improving Filer Access and Account Management. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/improving-edgar/edgar-next-improving-filer-access-account-management (geprüft 2026-11-21; tier 1: government or public registry)
8. SEC.gov | SEC Adopts Improvements to EDGAR System to Enhance Security, Filer Access, and Account Management. U.S. Securities and Exchange Commission. veröffentlicht 2024-09-27. https://www.sec.gov/newsroom/press-releases/2024-155 (geprüft 2026-11-21; tier 1: government or public registry)
9. Electronic Filing and EDGAR (October 2006). U.S. Securities and Exchange Commission. veröffentlicht 2006-10-03. https://www.sec.gov/info/edgar/regoverview.htm (geprüft 2026-11-21; tier 1: government or public registry)
10. SEC.gov | Filing Review Process. U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/corpfin/cffilingreview.htm (geprüft 2026-11-21; tier 1: government or public registry)
11. SEC.gov | What is Form D?. U.S. Securities and Exchange Commission. https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/what-form-d (geprüft 2026-11-21; tier 1: government or public registry)
12. False Claims of SEC Registration | Investor.gov. U.S. Securities and Exchange Commission, Investor.gov. https://www.investor.gov/protect-your-investments/fraud/types-fraud/false-claims-sec-registration (geprüft 2026-11-21; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "SEC EDGAR." Version 79f8dab7, 2026-11-21. https://mimirwiki.com/de/wiki/sec-edgar

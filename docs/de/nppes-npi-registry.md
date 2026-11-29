---
title: "NPPES und der National Provider Identifier (NPI)"
subtitle: "US-amerikanisches Bundessystem, das zehnstellige Kennnummern an Gesundheitsdienstleister vergibt und sie im NPI-Register veröffentlicht"
canonical_url: https://mimirwiki.com/de/wiki/nppes-npi-registry
language: de
page_class: anchor
revision_sha256: 7125044c2d991602bff4271273f5cb78923e1b6fb1c67399543e021d0cebfa52
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/nppes-npi-registry.md
  txt: https://mimirwiki.com/de/wiki/nppes-npi-registry.txt
  json: https://mimirwiki.com/de/wiki/nppes-npi-registry.json
  jsonld: https://mimirwiki.com/de/wiki/nppes-npi-registry.jsonld
translations:
  en: https://mimirwiki.com/wiki/nppes-npi-registry
  ko: https://mimirwiki.com/ko/wiki/nppes-npi-registry
  ja: https://mimirwiki.com/ja/wiki/nppes-npi-registry
  zh: https://mimirwiki.com/zh/wiki/nppes-npi-registry
  es: https://mimirwiki.com/es/wiki/nppes-npi-registry
  fr: https://mimirwiki.com/fr/wiki/nppes-npi-registry
  pt: https://mimirwiki.com/pt/wiki/nppes-npi-registry
  ru: https://mimirwiki.com/ru/wiki/nppes-npi-registry
  it: https://mimirwiki.com/it/wiki/nppes-npi-registry
  hi: https://mimirwiki.com/hi/wiki/nppes-npi-registry
  ar: https://mimirwiki.com/ar/wiki/nppes-npi-registry
---

# NPPES und der National Provider Identifier (NPI)

> NPPES ist das US-Bundessystem der Centers for Medicare & Medicaid Services, das National Provider Identifier (NPI) vergibt, die zehnstelligen HIPAA-Standardkennungen für Gesundheitsdienstleister. Die öffentlichen Daten sind im NPI-Register durchsuchbar, über eine schreibgeschützte API abfragbar und als monatliche und wöchentliche Dateien herunterladbar. Ein NPI bestätigt nicht, dass ein Anbieter lizenziert oder credentialed ist.

Das National Plan and Provider Enumeration System (NPPES) ist das System, über das die US-amerikanischen Centers for Medicare & Medicaid Services (CMS) National Provider Identifier (NPI) an Gesundheitsdienstleister vergeben. Der NPI ist der nach dem Health Insurance Portability and Accountability Act von 1996 (HIPAA) verbindliche einheitliche Gesundheitsidentifikator für Gesundheitsdienstleister: eine numerische Kennung mit zehn Stellen, deren zehnte Stelle eine Prüfziffer ist, und die keine Informationen über den Anbieter kodiert. Die CMS veröffentlichen den öffentlich zugänglichen Teil jedes NPPES-Datensatzes über die Suchseite des NPI-Registers (NPI Registry), eine schreibgeschützte API und herunterladbare Dateien. Die CMS stellen klar, dass die Ausstellung eines NPI nicht gewährleistet oder bestätigt, dass ein Anbieter lizenziert oder credentialed (fachlich überprüft) ist.

**Auch bekannt als:** NPPES, National Plan and Provider Enumeration System, NPI, National Provider Identifier, NPI-Register, NPPES NPI-Register

## Wichtige Fakten

- **Format der Kennung:** 10 numerische Stellen, die letzte eine Luhn-Prüfziffer [4]
- **Betreiber:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Version der öffentlichen API:** 2.1 (Versionen 1.0 und 2.0 außer Betrieb) (Stand 2026-11-21) [5]
- **Ergebnisgrenze der API:** 200 Datensätze pro Anfrage, 1.200 pro Suche mit skip (Stand 2026-11-21) [5]
- **Rhythmus der Massendateien:** vollständige Ersatzdatei monatlich, inkrementelle Datei wöchentlich (Stand 2026-11-21) [8]

## Grunddaten

- **Vollständiger Name:** National Plan and Provider Enumeration System [6]
- **Betrieben von:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Ausgestellte Kennung:** National Provider Identifier (NPI) [1]
- **Format der Kennung:** 10-stellig numerisch, Prüfziffer an Stelle 10 [3]
- **Algorithmus der Prüfziffer:** Luhn-Formel (Modulus 10 „double-add-double“) [4]
- **Rechtsgrundlage:** HIPAA-Verwaltungsvereinfachung, 45 CFR Teil 162 Unterabschnitt D [2]
- **Schlussregel:** 69 FR 3434, veröffentlicht am 23.01.2004 [2]
- **Organisationstypen:** Typ 1 (Einzelpersonen), Typ 2 (Organisationen) [10]
- **Öffentliche Suche:** NPI-Register, npiregistry.cms.hhs.gov [6]
- **API:** Schreibgeschützte JSON-API, Version 2.1 (Stand 21.11.2026) [5]
- **Massendaten:** monatliche vollständige Ersatzdatei, wöchentliche inkrementelle Dateien, monatliche Deaktivierungsdatei, alle Version 2 (Stand 21.11.2026) [7]
- **Fachgebietsschlüssel:** Health Care Provider Taxonomy, gepflegt vom National Uniform Claim Committee (NUCC) [11]

## Format des National Provider Identifier und Prüfziffer

Der über NPPES vergebene National Provider Identifier (NPI) ist in der Bundesverordnung als numerische Kennung mit zehn Stellen definiert, wobei die zehnte Stelle eine Prüfziffer ist. Die Kennung enthält keine Informationen über den Gesundheitsdienstleister.[3] Die CMS beschreiben den NPI als intelligenzfrei: Die Ziffern kodieren keine Angaben wie den Bundesstaat, in dem ein Anbieter wohnt, oder seine medizinische Fachrichtung.[1]

Ein CMS-Anforderungsdokument vom 23. Januar 2004 legt fest, dass der NPI aus neun numerischen Ziffern und einer Prüfziffer besteht und dass NPIs anfangs mit einer ersten Ziffer von 1 oder 2 ausgegeben werden, damit sie nicht mit Kennungen anderer Kartenaussteller kollidieren.[4] Die Prüfziffer wird mit der Luhn-Formel für die Modulus-10-Prüfziffer „double-add-double“ berechnet. Wird ein NPI als Kennung des Kartenausstellers auf einer standardisierten Krankenversicherungskarte verwendet, wird ihm das Präfix 80840 vorangestellt, wobei 80 für Gesundheitsanwendungen und 840 für die Vereinigten Staaten steht. Die Prüfziffer wird stets so berechnet, als wäre dieses Präfix vorhanden. Bei einem NPI ohne Präfix geschieht dies, indem die Konstante 24 zur Luhn-Summe addiert wird.[4] Im Rechenbeispiel der CMS ergibt die neunstellige Kennung 123456789 die Prüfziffer 3 und damit den NPI 1234567893.[4]

Die Formatregeln des CMS-Dokuments sind nachfolgend zusammengefasst.[4]

| Eigenschaft | Wert |
| --- | --- |
| Länge | 10 numerische Stellen |
| Struktur | 9-stellige Kennung, gefolgt von 1 Prüfziffer |
| Erste Ziffer bei der Erstausgabe | 1 oder 2 |
| Algorithmus der Prüfziffer | Luhn-Formel (Modulus 10 „double-add-double“) |
| Präfix des Kartenausstellers | 80840 |
| Konstante, wenn das Präfix fehlt | 24 |

## Wer einen National Provider Identifier beschaffen und verwenden muss

Den National Provider Identifier muss jeder gedeckte Gesundheitsdienstleister (Covered Entity) beschaffen. Die NPI-Schlussregel versteht darunter Gesundheitsdienstleister, die im Zusammenhang mit einer Transaktion, für die die Leitung des Department of Health and Human Services (HHS) einen Standard erlassen hat, Gesundheitsinformationen in elektronischer Form übermitteln.[2] Nach 45 CFR 162.410 muss ein gedeckter Anbieter seinen NPI verwenden, um sich bei Standardtransaktionen zu identifizieren, den NPI auf Anfrage jeder Stelle mitteilen, die ihn für eine Standardtransaktion benötigt, und Änderungen seiner erforderlichen Angaben innerhalb von 30 Tagen melden.[3] Krankenversicherer und Clearingstellen für Gesundheitsdaten müssen bei Standardtransaktionen den NPI jedes Anbieters verwenden, dem bereits einer zugewiesen wurde. Ein Krankenversicherer darf von einem Anbieter, der bereits einen NPI besitzt, nicht verlangen, einen weiteren zu beantragen.[3]

Ein Gesundheitsdienstleister, der keine gedeckte Stelle ist, kann ebenfalls einen NPI beantragen.[3] Die Verordnung verpflichtet außerdem eine Organisation, die ein gedeckter Anbieter ist, dafür zu sorgen, dass verordnende Ärztinnen und Ärzte, die ihre Mitglieder, Angestellten oder Auftragnehmer sind und selbst keine gedeckten Stellen darstellen, einen NPI über NPPES erhalten.[3] Die Begründung der Schlussregel nennt registrierte Pflegekräfte, Dentalhygienikerinnen und Dentalhygieniker sowie technische Assistenzkräfte als Beispiele für Personen, die Gesundheitsleistungen erbringen, ohne notwendigerweise standardisierte Transaktionen durchzuführen, und dennoch für einen NPI infrage kommen.[2]

Die NPI-Schlussregel wurde am 23. Januar 2004 veröffentlicht und trat am 23. Mai 2005 in Kraft, dem ersten Tag, an dem Anbieter einen Antrag stellen konnten. Gedeckte Anbieter, Clearingstellen für Gesundheitsdaten und Krankenversicherer mit Ausnahme kleiner Krankenversicherer mussten bis zum 23. Mai 2007 die Vorgaben erfüllen, kleine Krankenversicherer bis zum 23. Mai 2008.[2] Die Begründung der Schlussregel beschreibt den NPI als dauerhafte Kennung. Für Einzelpersonen ist sie dauerhaft angelegt, und bei Organisationen ist nach einem Eigentümerwechsel oder einer Änderung von Name, Adresse oder Taxonomieeinstufung kein neuer NPI erforderlich.[2] Ein deaktivierter NPI wird keinem anderen Anbieter zugewiesen.[3]

## NPPES-Organisationstypen: NPIs vom Typ 1 und Typ 2

NPPES vergibt jeden National Provider Identifier unter einem von zwei Organisationstypen, die im NPI-Antrag gewählt werden. Der Organisationstyp 1 umfasst Einzelpersonen, die Gesundheitsleistungen erbringen, etwa Ärztinnen und Ärzte, Zahnärztinnen und Zahnärzte, Pflegekräfte, Chiropraktikerinnen und Chiropraktiker, Apothekerinnen und Apotheker sowie Physiotherapeutinnen und Physiotherapeuten. Der Organisationstyp 2 umfasst Organisationen, die Gesundheitsleistungen erbringen oder Gesundheitsbedarf bereitstellen, etwa Krankenhäuser, Pflegedienste für die häusliche Versorgung, Rettungsdienste, Gemeinschaftspraxen, Health Maintenance Organizations (HMOs), Anbieter langlebiger medizinischer Hilfsmittel und Apotheken.[10]

Das Antragsformular CMS-10114 hält fest, dass ein Einzelunternehmen als Einzelperson vom Typ 1 gilt und nur einen NPI erhalten darf, während eine Einzelperson mit eigener Gesellschaft einen Typ-1-NPI persönlich und einen Typ-2-NPI für die Gesellschaft erhalten kann.[10] Eine Organisation kann außerdem getrennte NPIs für Teilbereiche (Subparts) erhalten, die das Formular als Bestandteile eines organisatorischen Anbieters beschreibt, die sich an einem anderen Standort befinden oder eine andere Art von Gesundheitsleistung erbringen können.[3][10] In der API des NPI-Registers erscheinen die beiden Typen als Werte `NPI-1` und `NPI-2`.[5]

Gesundheitsdienstleister können auf drei Wegen einen NPI beantragen: online über NPPES, über eine Electronic-File-Interchange-Organisation, die mit Zustimmung des Anbieters Antragsdaten gebündelt übermittelt, oder durch Versand des Papierformulars CMS-10114 an den NPI Enumerator.[12] Ein primärer Healthcare Provider Taxonomy-Code ist erforderlich, und es können bis zu 15 Taxonomiecodes angegeben werden.[9] Das Taxonomie-Verzeichnis wird vom National Uniform Claim Committee (NUCC) gepflegt. Jeder Code ist ein alphanumerischer Wert mit zehn Zeichen, der in drei Ebenen gegliedert ist: Anbietergruppe, Klassifikation und Spezialisierungsbereich.[11]

## Suche im NPI-Register und NPPES-API (Version 2.1)

Das NPI-Register unter npiregistry.cms.hhs.gov wird von den CMS als kostenloses Verzeichnis aller aktiven National-Provider-Identifier-Datensätze beschrieben. Es zeigt die Teile eines NPI-Datensatzes, denen die CMS öffentliche Bedeutung beimessen, darunter Name des Anbieters, Fachgebiet (Taxonomie) und Praxisadresse.[6] Datensätze lassen sich nach NPI-Nummer, NPI-Typ, Taxonomiebezeichnung, Name des Anbieters oder der Organisation, Name des bevollmächtigten Vertreters, Stadt, Bundesstaat, Land und Postleitzahl suchen. Die Suche liefert nur die ersten 2.100 passenden Ergebnisse. Seit dem 25. Juni 2024 begrenzt NPPES die Zahl der Registerabfragen, die pro Stunde abgeschlossen werden können, wobei die Suchseite den stündlichen Grenzwert nicht nennt. Dieselbe Seite schreibt vor, dass Massenabfragen die Datenverbreitungsdatei verwenden müssen.[6]

Die NPPES-API ist eine schreibgeschützte Schnittstelle, die Registerdaten als JSON zurückgibt und ihre Daten täglich aus NPPES abruft.[5] Stand 21.11.2026 wird ausschließlich Version 2.1 unterstützt. Die CMS erklären, dass die Versionen 1.0 und 2.0 außer Betrieb sind und Anfragen ohne Versionskennzeichen nicht mehr funktionieren. Als geplantes Auslaufdatum für Version 2.1 nennen sie „TBD“ (noch offen).[5] Der Endpunkt lautet `https://npiregistry.cms.hhs.gov/api/?version=2.1`.[5] Die auf der API-Hilfeseite dokumentierten Anfragegrenzen lauten wie folgt.[5]

| Merkmal | Wert zum Stand 21.11.2026 |
| --- | --- |
| Unterstützte Version | 2.1 |
| Standardwert von `limit` | 10 |
| Höchstwert von `limit` | 200 Ergebnisse pro Anfrage |
| Höchstwert von `skip` | 1.000 Datensätze |
| Höchstzahl an Datensätzen für einen Satz von Suchkriterien | 1.200, verteilt auf sechs Anfragen |
| Antwortformat | JSON |

Zu den für Version 2.1 dokumentierten Suchparametern gehören `number`, `enumeration_type`, `taxonomy_description`, `first_name`, `last_name`, `organization_name`, `city`, `state`, `postal_code`, `country_code`, `limit` und `skip`. Die dokumentierte Liste enthält weder einen API-Schlüssel noch einen Authentifizierungsparameter. Name- und Postleitzahlfelder akzeptieren nach mindestens zwei Zeichen einen nachgestellten Platzhalter (Wildcard).[5] Die JSON-Antwort enthält ein Array `addresses`, dessen erster Eintrag den primären Praxisstandort und dessen zweiter Eintrag die Postanschrift angibt, ein Array `taxonomies` mit bis zu 15 Einträgen, ein Array `other identifiers` mit bis zu 50 Einträgen sowie Arrays für weitere Namen, Endpunkte und zusätzliche Praxisstandorte.[5]

## Herunterladbare Datenverbreitungsdateien (Data Dissemination Files) von NPPES

NPPES-Daten werden auch als herunterladbare Dateien veröffentlicht. Die CMS begannen im September 2007, nach dem Freedom of Information Act (FOIA) offenlegbare NPPES-Anbieterdaten in zwei Formen bereitzustellen: das NPI-Register, eine nur abfragbare Datenbank, die täglich aktualisiert wird, und die herunterladbare Datei. Die CMS verlangen kein Entgelt für das Ansehen oder Herunterladen der Daten.[8] Es werden drei Dateiarten erstellt: eine monatliche NPI-Datei als vollständige Ersatzdatei, eine wöchentliche inkrementelle NPI-Datei und eine vollständige Ersatzdatei für NPI-Deaktivierungen. Die wöchentliche Datei enthält nur die Daten einer bestimmten Woche, darunter neu vergebene NPIs, Aktualisierungen und neu deaktivierte NPIs, und ist zusammen mit der jeweils neuesten monatlichen Datei zu verwenden.[8]

Der monatliche Download ist ein ZIP-Archiv mit einem Readme-Dokument, einem Dokument mit Codewerten, einer Kopfdatei und einer kommagetrennten Datendatei, in der jeder Wert in doppelte Anführungszeichen gesetzt ist. Die CMS weisen darauf hin, dass die Datendatei mehr als 4 GB umfasst und für das Herunterladen und die Nutzung weder ein Helpdesk noch technischer Support angeboten wird.[8] Seit dem 18. Juni 2018 enthält jedes Archiv außerdem drei Referenzdateien: Other Name, Practice Location und Endpoint.[8] Bei einem deaktivierten NPI legen die Dateien nur die NPI-Nummer und das Datum der Deaktivierung offen.[8]

Stand 21.11.2026 bietet die Seite NPI Files nur noch Version-2-Dateien an. NPPES hat die Unterstützung für Version 1 der monatlichen und wöchentlichen Dateien mit Wirkung zum 3. März 2026 eingestellt. Version 2 hat erweiterte Zeichengrenzen für die Felder First Name und Legal Business Name.[7] Am 21.11.2026 listete die Seite eine monatliche Datei mit dem Datum 9. November 2026 (ein ZIP-Archiv mit 1.079,11 MB), eine monatliche Deaktivierungsaktualisierung mit demselben Datum sowie wöchentliche Aktualisierungen für den Zeitraum 2. bis 8. November und 9. bis 15. November 2026.[7]

## Was NPPES und das NPI-Register nicht prüfen

NPPES und das NPI-Register prüfen weder die Zulassung noch die Qualifikationsnachweise eines Anbieters. Die Suchseite des Registers, die API-Hilfeseite und die Seite NPI Files tragen alle denselben Hinweis der CMS: „Die Ausstellung eines NPI gewährleistet nicht und bestätigt nicht, dass der Gesundheitsdienstleister lizenziert oder credentialed ist.“[5][6][7] Die Daten im Register und in den herunterladbaren Dateien stammen von den Anbietern selbst, von Personen, die im Auftrag des Anbieters handeln, oder von den bevollmächtigten Vertretern einer Organisation. Die CMS bitten Anbieter, fehlerhafte Angaben zu korrigieren.[8]

Mehrere NPPES-Felder, die Qualifikationsnachweisen ähneln, werden von den Anbietern selbst angegeben. Zu den für einzelne Anbieter offengelegten Datenelementen gehören eine Lizenznummer und ein Lizenzstaatscode.[9] Taxonomiecodes wählt der Anbieter selbst aus, und das NUCC stellt klar, dass der Umfang der Zulassung nicht in den Zuständigkeitsbereich des Taxonomie-Verzeichnisses fällt.[11] Der NPI selbst enthält keine Angaben zu Fachgebiet oder Standort.[1]

Manche NPPES-Daten werden nie veröffentlicht. Sozialversicherungsnummern, IRS-Individual-Taxpayer-Identification-Nummern (ITIN) und Geburtsdaten wurden als nach FOIA nicht offenlegbar eingestuft und werden daher nicht herausgegeben.[9] Umgekehrt kann ein Anbieter mit aktivem NPI sich nicht von der Offenlegung abmelden oder seinen Datensatz unterdrücken lassen.[8] Die Begründung der Schlussregel von 2004 hielt außerdem fest, dass Verknüpfungen zwischen den verschiedenen NPI-Typen im Vergabesystem nicht gepflegt werden und dass Angaben zu Eigentum und Gesellschaftsform darin nicht enthalten sind.[2]

## Häufig gestellte Fragen

### Was ist eine NPI-Nummer?

Ein National Provider Identifier (NPI) ist die nach HIPAA verbindliche einheitliche Kennung für Gesundheitsdienstleister in den Vereinigten Staaten. Sie besteht aus zehn Ziffern, deren letzte eine Prüfziffer ist, und enthält keine kodierten Angaben über den Anbieter. Vergeben wird sie über NPPES, das Vergabesystem der Centers for Medicare & Medicaid Services. [1][3][6]

### Bedeutet ein NPI, dass ein Anbieter lizenziert ist?

Nein. Die CMS erklären im NPI-Register, dass die Ausstellung eines NPI nicht gewährleistet und nicht bestätigt, dass ein Gesundheitsdienstleister lizenziert oder credentialed ist. NPPES-Daten werden von den Anbietern selbst gemeldet, und Taxonomiecodes wählen sie selbst aus. [6][8][11]

### Wie wird die Prüfziffer des NPI berechnet?

Die zehnte Ziffer ist eine Luhn-Prüfziffer (Modulus 10 „double-add-double“), die so berechnet wird, als stünde das Präfix 80840 vor der Nummer. Wird das Präfix nicht mitgeschrieben, wird die Konstante 24 zur Luhn-Summe addiert. Im Beispiel der CMS ergibt 123456789 die Prüfziffer 3 und damit den NPI 1234567893. [4]

### Worin unterscheidet sich ein NPI vom Typ 1 von einem vom Typ 2?

NPIs vom Typ 1 werden Einzelpersonen zugeteilt, die Gesundheitsleistungen erbringen, einschließlich Einzelunternehmen, die nur einen NPI erhalten dürfen. NPIs vom Typ 2 werden Organisationen zugeteilt, etwa Krankenhäusern, Gemeinschaftspraxen und Apotheken, sowie deren Teilbereichen. [10]

### Welche Grenzen hat die API des NPI-Registers?

Stand 21.11.2026 unterstützt die API nur Version 2.1, liefert höchstens 200 Ergebnisse pro Anfrage und kann mit dem Parameter skip bis zu 1.000 Datensätze überspringen, sodass höchstens 1.200 Datensätze je Satz von Suchkriterien abrufbar sind. Die CMS verweisen Massennutzer auf die herunterladbare Datenverbreitungsdatei. [5][6]

### Wie oft werden die öffentlichen NPPES-Daten aktualisiert?

Die CMS beschreiben das NPI-Register als täglich aktualisiert, und die API ruft die Daten täglich aus NPPES ab. Die vollständige Ersatzdatei zum Herunterladen erscheint monatlich, inkrementelle Dateien erscheinen wöchentlich. [5][8]

## Zitierfähige Sätze

- Der National Provider Identifier ist eine numerische Kennung mit zehn Stellen, deren Prüfziffer an zehnter Stelle steht. [3]
- Die NPI-Prüfziffer wird mit der Luhn-Formel berechnet, als stünde das Präfix 80840 vor der Nummer. [4]
- Die CMS erklären, dass die Ausstellung eines NPI nicht gewährleistet oder bestätigt, dass ein Gesundheitsdienstleister lizenziert oder credentialed ist. [6]
- Stand 21.11.2026 unterstützt die NPPES-API des NPI-Registers ausschließlich Version 2.1. [5]
- Stand 21.11.2026 liefert eine Abfrage der NPPES-API des NPI-Registers höchstens 200 Ergebnisse pro Anfrage. [5]
- NPPES veröffentlicht monatlich eine vollständige Ersatzdatei des NPI und wöchentlich eine inkrementelle NPI-Datei. [8]
- Die NPI-Schlussregel wurde am 23. Januar 2004 im Federal Register unter 69 FR 3434 veröffentlicht. [2]
- Sozialversicherungsnummern, IRS-Individual-Taxpayer-Identification-Nummern und Geburtsdaten in NPPES werden nicht an die Öffentlichkeit herausgegeben. [9]

## Zeitleiste

- 2004-01-23: Das Department of Health and Human Services veröffentlicht die NPI-Schlussregel (69 FR 3434), die den National Provider Identifier als einheitliche Standardkennung für Gesundheitsdienstleister festlegt. [2]
- 2005-05-23: Die NPI-Schlussregel tritt in Kraft, und Gesundheitsdienstleister können einen NPI beantragen. [2]
- 2006-05-01: Das Electronic-File-Interchange-Verfahren für die Massenvergabe steht zur Verfügung. [9]
- 2007-05-23: Stichtag für gedeckte Gesundheitsdienstleister, Clearingstellen für Gesundheitsdaten und Krankenversicherer mit Ausnahme kleiner Krankenversicherer. [2]
- 2007-05-30: Die CMS veröffentlichen die NPPES-Datenverbreitungsmitteilung (CMS-6060-N) im Federal Register. [9]
- 2008-05-23: Stichtag für kleine Krankenversicherer. [2]
- 2018-06-18: Die gezippte NPPES-Downloaddatei enthält erstmals die Referenzdateien Other Name, Practice Location und Endpoint. [8]
- 2024-06-25: NPPES beginnt, die Zahl der NPI-Registerabfragen pro Stunde zu begrenzen. [6]
- 2026-03-03: NPPES stellt die Unterstützung für Version 1 der herunterladbaren monatlichen und wöchentlichen Dateien ein. [7]

## Quellen

1. National Provider Identifier Standard (NPI) | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand (geprüft 2026-11-21; tier 1: government or public registry)
2. HIPAA Administrative Simplification: Standard Unique Health Identifier for Health Care Providers. Federal Register, Department of Health and Human Services. veröffentlicht 2004-01-23. https://www.federalregister.gov/documents/2004/01/23/04-1149/hipaa-administrative-simplification-standard-unique-health-identifier-for-health-care-providers (geprüft 2026-11-21; tier 1: government or public registry)
3. 45 CFR Part 162 Subpart D: Standard Unique Health Identifier for Health Care Providers. Electronic Code of Federal Regulations (eCFR). https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-162/subpart-D (geprüft 2026-11-21; tier 1: government or public registry)
4. Requirements for National Provider Identifier (NPI) and NPI Check Digit. Centers for Medicare & Medicaid Services. veröffentlicht 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (geprüft 2026-11-21; tier 1: government or public registry)
5. NPPES NPI Registry: NPPES API Help. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/api-page (geprüft 2026-11-21; tier 1: government or public registry)
6. NPPES NPI Registry: Search NPI Records. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/search (geprüft 2026-11-21; tier 1: government or public registry)
7. NPI Files. Centers for Medicare & Medicaid Services. https://download.cms.gov/nppes/NPI_Files.html (geprüft 2026-11-21; tier 1: government or public registry)
8. Data Dissemination | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/data-dissemination (geprüft 2026-11-21; tier 1: government or public registry)
9. HIPAA Administrative Simplification: National Plan and Provider Enumeration System Data Dissemination. Federal Register, Centers for Medicare & Medicaid Services. veröffentlicht 2007-05-30. https://www.federalregister.gov/documents/2007/05/30/07-2651/hipaa-administrative-simplification-national-plan-and-provider-enumeration-system-data-dissemination (geprüft 2026-11-21; tier 1: government or public registry)
10. CMS-10114 National Provider Identifier (NPI) Application/Update Form. Centers for Medicare & Medicaid Services. https://www.cms.gov/Medicare/CMS-Forms/CMS-Forms/downloads/CMS10114.pdf (geprüft 2026-11-21; tier 1: government or public registry)
11. National Uniform Claim Committee - Provider Taxonomy. National Uniform Claim Committee. https://www.nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40 (geprüft 2026-11-21; tier 3: official site)
12. How to Apply | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/how-apply (geprüft 2026-11-21; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "NPPES und der National Provider Identifier (NPI)." Version 7125044c, 2026-11-24. https://mimirwiki.com/de/wiki/nppes-npi-registry

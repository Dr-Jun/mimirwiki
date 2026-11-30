---
title: "JSON-LD"
subtitle: "W3C-Standardformat zur Serialisierung von Linked Data in JSON"
canonical_url: https://mimirwiki.com/de/wiki/json-ld
language: de
page_class: anchor
revision_sha256: c972c9f97e9e6f965d8ee1811a7fe3439cfe2f0e62e3e0072d1eed2ff94e7dc6
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/json-ld.md
  txt: https://mimirwiki.com/de/wiki/json-ld.txt
  json: https://mimirwiki.com/de/wiki/json-ld.json
  jsonld: https://mimirwiki.com/de/wiki/json-ld.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-ld
  ko: https://mimirwiki.com/ko/wiki/json-ld
  ja: https://mimirwiki.com/ja/wiki/json-ld
  zh: https://mimirwiki.com/zh/wiki/json-ld
  es: https://mimirwiki.com/es/wiki/json-ld
  fr: https://mimirwiki.com/fr/wiki/json-ld
  pt: https://mimirwiki.com/pt/wiki/json-ld
  ru: https://mimirwiki.com/ru/wiki/json-ld
  it: https://mimirwiki.com/it/wiki/json-ld
  hi: https://mimirwiki.com/hi/wiki/json-ld
  ar: https://mimirwiki.com/ar/wiki/json-ld
---

# JSON-LD

> JSON-LD ist eine W3C-Empfehlung zur Serialisierung von Linked Data in gültigem JSON. Ein Kontext ordnet Objektschlüssel globalen Bezeichnern zu, sodass Anwendungen Daten über Websites hinweg interpretieren und verknüpfen können. JSON-LD wurde 2014 standardisiert und 2020 auf Version 1.1 aktualisiert. Es unterstützt RDF-Graphen, programmatische Transformationen und strukturierte Daten in HTML, etwa mit Schema.org.

JSON-LD (JSON for Linking Data) ist eine Empfehlung des World Wide Web Consortiums (W3C), die eine schlanke JSON-basierte Syntax zur Serialisierung von Linked Data im Web definiert. Jedes JSON-LD-Dokument ist gültiges JSON gemäß RFC 8259 und lässt sich daher mit herkömmlichen JSON-Parsern, Webdiensten und JSON-basierten Speicher-Engines verarbeiten. JSON-LD ergänzt JSON um globale Ressourcenbezeichner, Kontexte, Sprachkennzeichnungen, Datentypen und gerichtete Graphen. Das W3C veröffentlichte JSON-LD 1.0 am 16. Januar 2014 und löste es am 16. Juli 2020 durch die Spezifikationsreihe JSON-LD 1.1 ab, die die Syntax, Verarbeitungsalgorithmen und die API sowie Framing abdeckt. Anwendungen verarbeiten JSON-LD direkt als JSON, konvertieren es in Graphen und Datensätze des Resource Description Framework (RDF) und zurück oder betten es in HTML-Dokumente ein, um strukturierte Daten mit Vokabularen wie Schema.org auszuzeichnen.

**Auch bekannt als:** JSON for Linked Data, JSON for Linking Data, JSON-LD 1.0, JSON-LD 1.1

## Wichtige Fakten

- **Normungsgremium:** World Wide Web Consortium (W3C) [1]
- **Erste W3C-Empfehlung:** JSON-LD 1.0 (2014-01-16) [4]
- **Aktuelle W3C-Empfehlung:** JSON-LD 1.1 (2020-07-16) (Stand 2026-11-23) [1]
- **Basissyntax:** JSON (RFC 8259) [1]
- **Typ des HTML-Skriptelements:** application/ld+json [8]

## Grunddaten

- **Typ:** JSON-basiertes Serialisierungsformat für Linked Data [1]
- **Normungsorganisation:** World Wide Web Consortium (W3C) [1]
- **Zuständige Arbeitsgruppe:** W3C JSON-LD Working Group (Mandat bis Januar 2028) (Stand 2026-11-23) [7]
- **Erste Empfehlung:** JSON-LD 1.0 (2014-01-16, am 2020-11-03 als abgelöst eingestuft) [4]
- **Aktuelle Empfehlung:** JSON-LD 1.1 (2020-07-16) (Stand 2026-11-23) [1]
- **Begleitende Empfehlungen zu Version 1.1:** Processing Algorithms and API sowie Framing [1]
- **Redaktion von Version 1.1:** Gregg Kellogg, Pierre-Antoine Champin, Dave Longley [1]
- **Redaktion von Version 1.0:** Manu Sporny, Gregg Kellogg, Markus Lanthaler [4]
- **Basisformat:** JSON (IETF RFC 8259) [5]
- **Kompatible Datenmodelle:** RDF-1.1-Graphen und RDF-Datensätze [6]
- **Repository der Spezifikation:** github.com/w3c/json-ld-syntax [10]

## Was ist JSON-LD?

JSON-LD (JSON for Linking Data) ist eine vom World Wide Web Consortium (W3C) standardisierte schlanke Syntax zur Serialisierung von Linked Data in JSON.[1][7] Linked Data verknüpft maschinenlesbare Daten über Dokumente und Websites hinweg. Eine Anwendung kann dadurch eingebetteten Verweisen aus einem Datensatz zu zugehörigen Ressourcen auf anderen Websites folgen.[1][7] JSON-LD ist für webbasierte Programmierumgebungen, interoperable REST-Webdienste und JSON-basierte Speicher-Engines wie Apache CouchDB und MongoDB ausgelegt.[1][7]

Jedes JSON-LD-Dokument ist gültiges JSON gemäß IETF RFC 8259, der RFC 7159 und den älteren RFC 4627 ablöste. Bestehende JSON-Parser und -Bibliotheken können JSON-LD-Dokumente daher direkt einlesen.[1][4][5] JSON-LD 1.0 verwies ursprünglich auf RFC 4627. Mit JSON-LD 1.1 wurde die Referenz für das zugrunde liegende JSON-Format auf RFC 8259 aktualisiert.[1][4] JSON-LD ergänzt die primitiven Typen von JSON (Zeichenketten, Zahlen, boolesche Werte und `null`) und seine strukturierten Typen (Objekte und Arrays) um universelle Objektbezeichner in Form von IRIs, die Zuordnung von Begriffen zu IRIs über Kontexte, websiteübergreifende Ressourcenverweise, Sprachkennzeichnungen für Zeichenketten, Wertdatentypen wie Datum und Uhrzeit sowie Darstellungen gerichteter Graphen.[1][5]

Die Spezifikation von JSON-LD 1.0 nannte sechs Entwurfsziele: Einfachheit, Kompatibilität, Ausdrucksstärke, eine knappe Schreibweise, möglichst geringe Änderungen an bestehenden JSON-Systemen und Verwendbarkeit als RDF.[4] Für die grundlegende Nutzung genügen Kenntnisse von JSON und den beiden Schlüsselwörtern `@context` und `@id`. Ein spezieller JSON-LD-Prozessor ist dafür nicht erforderlich.[4] Bei bestehenden JSON-APIs können Server JSON-Dokumenten auch über eine Link-Relation in der HTTP-Antwort einen JSON-LD-Kontext zuordnen. So lassen sich vorhandene JSON-Nutzdaten mit minimalen Änderungen als JSON-LD interpretieren.[1][4]

## Syntax, Kontexte und Schlüsselwörter von JSON-LD

JSON-LD baut auf JSON-Objekten und -Arrays auf und führt eigene Strukturregeln sowie reservierte Schlüsselwörter mit dem Präfix `@` ein.[1] In JSON-LD müssen die Namen der Mitglieder eines JSON-Objekts eindeutig sein. RFC 8259 gibt für JSON-Objekte lediglich vor, dass diese Namen eindeutig sein sollten.[1][5] In gewöhnlichem JSON sind Arrays geordnete Folgen von Werten. In JSON-LD werden die in Arrays zusammengefassten Werte standardmäßig als ungeordnet behandelt, sofern sie nicht ausdrücklich als Listen definiert sind.[1][5]

Die Syntax von JSON-LD beruht vor allem auf Kontexten und Schlüsselwörtern, die JSON-Daten im gesamten Web eine eindeutige Bedeutung geben.[1][4]

- `@context` ordnet kurze Eigenschaftsbezeichnungen in einem JSON-Dokument vollständigen IRIs zu. Dadurch erhalten Schlüssel, die in verschiedenen JSON-Dokumenten vorkommen, klar unterscheidbare und eindeutige Definitionen. Auf einen Kontext kann über eine URL verwiesen werden, etwa `https://schema.org/` oder `https://json-ld.org/contexts/person.jsonld`. Wird einem Begriff oder seinem `@id` innerhalb eines Kontexts der Wert `null` zugewiesen, wird die Zuordnung dieses Begriffs zu einer IRI ausdrücklich aufgehoben.[1][7][8]
- `@id` weist einem Knotenobjekt einen universellen Bezeichner in Form einer IRI zu, sodass andere Objekte oder externe Dokumente auf dieselbe Ressource verweisen können.[1][4][7]
- `@type` gibt den Typ eines Knotenobjekts an, etwa `Recipe` oder `Person` in Schema.org-Markup, oder ordnet einem typisierten Wert einen Datentyp zu. Es lässt sich auch mit `@set` kombinieren.[1][8]
- `null` setzt Werte im Dokumentinhalt zurück oder bewirkt, dass sie ignoriert werden. Innerhalb von `@context` hebt es Begriffszuordnungen auf.[1]

JSON-LD 1.1 ist eine Obermenge von JSON-LD 1.0 und bleibt mit Dokumenten der Version 1.0 kompatibel, sofern die Spezifikation keine Ausnahme nennt.[1] Die Spezifikation beschreibt einen Verarbeitungsmodus für JSON-LD 1.1, Standardvokabulare, Basis-IRIs, kompakte IRIs, Aliasse für Schlüsselwörter, lokal begrenzte Kontexte, die Weitergabe von Kontexten, importierte Kontexte, geschützte Begriffsdefinitionen, JSON-Literale, implizite Typkonvertierung, die Internationalisierung von Zeichenketten mit Angabe der Grundschreibrichtung, verschachtelte Eigenschaften, inverse Eigenschaften, eingebundene Knoten, verschiedene Formen indizierter Werte (Datenindizierung sowie Indizierung nach Eigenschaft, Sprache, Knotenbezeichner und Knotentyp) und benannte Graphen mit Graphcontainern.[1]

## JSON-LD-Dokumentformen, Verarbeitungs-API und Framing

JSON-LD stellt gerichtete Graphen dar. Dieselben zugrunde liegenden Informationen können daher in unterschiedlichen Formen serialisiert werden.[1][3] Für eine deterministische programmatische Verarbeitung definiert die Spezifikationsreihe JSON-LD 1.1 vier Dokumentformen: expandiert (Expanded), kompaktiert (Compacted), abgeflacht (Flattened) und durch Framing strukturiert (Framed).[1]

Die begleitende W3C-Empfehlung JSON-LD 1.1 Processing Algorithms and API definiert Algorithmen für die Umwandlung zwischen den Dokumentformen und die Konvertierung von Daten in RDF und zurück. Sie beschreibt außerdem die Programmierschnittstelle (API) `JsonLdProcessor` und den Konfigurationstyp `JsonLdOptions` in Web IDL.[2] Zu den zentralen Funktionen gehören die Kontextverarbeitung (Erstellen von Begriffsdefinitionen, Erzeugen inverser Kontexte und Auswählen von Begriffen), die Expansion (Ausschreiben von IRIs und Erweitern von Werten), die Kompaktierung (Verkürzen von IRIs und Kompaktieren von Werten), die Abflachung (Erzeugen und Zusammenführen von Knotenzuordnungen sowie Vergeben von Bezeichnern für leere Knoten), das Abrufen entfernter Dokumente und Kontexte, Algorithmen zur Verarbeitung von HTML-Inhalten sowie die RDF-Serialisierung und -Deserialisierung mit Hin- und Rückkonvertierung der Daten.[2]

Eine dritte W3C-Empfehlung, JSON-LD 1.1 Framing, erweitert `JsonLdProcessor` und `JsonLdOptions`. Damit können Entwickler Abfragen anhand eines Beispiels formulieren und einem JSON-LD-Graphen eine bestimmte Baumstruktur vorgeben.[3] Linked-Data-Graphen bestehen aus eigenständigen Aussagen (Tripeln), während Anwendungen häufig verschachtelte Bäume aus JSON-Objekten erwarten. Ein Frame legt fest, wie Aussagen über ein Subjekt zwischen den Begrenzungszeichen `{` und `}` gebündelt und wie zusammengehörige Subjekte ineinander verschachtelt werden.[3] Die Framing-Spezifikation unterstützt den Abgleich anhand von Eigenschaften, Platzhaltern, fehlenden Eigenschaften, Werten und `@id`. Sie unterstützt außerdem leere Frames, Standardinhalte, inverses Framing, Framing für benannte Graphen und fünf Optionen zur Steuerung von Objekteinbettung, expliziter Aufnahme, Weglassen von Standardwerten, Weglassen der Graphhülle und der Anforderung, dass alle Kriterien erfüllt sein müssen.[3]

## JSON-LD und das RDF-Datenmodell

JSON-LD ist sowohl für Entwickler ausgelegt, die ohne Kenntnisse des Resource Description Framework (RDF) direkt mit JSON arbeiten, als auch für Systeme, die RDF-Daten verarbeiten.[1][4] Die am 25. Februar 2014 veröffentlichte W3C-Empfehlung RDF 1.1 Concepts and Abstract Syntax nennt JSON-LD neben Turtle ausdrücklich als Serialisierungssyntax zum Speichern und Austauschen von RDF-Daten und stellt den Zusammenhang mit RDF Schema und der Abfragesprache SPARQL her.[6]

In der abstrakten Syntax von RDF 1.1 sind Informationen in RDF-Graphen und RDF-Datensätzen organisiert. RDF-Graphen sind Mengen von Subjekt-Prädikat-Objekt-Tripeln, deren Knoten IRIs, Literale (typisierte Werte oder Zeichenketten mit Sprachkennzeichnung) oder leere Knoten sein können. RDF-Datensätze fassen einen Standardgraphen mit null oder mehr benannten Graphen zusammen.[6] IRIs gelten in RDF global. Mehrere Vorkommen derselben IRI bezeichnen daher dieselbe Ressource, und IRIs können als Ausgangspunkte für den Abruf im Web dienen.[6]

JSON-LD 1.1 und die zugehörige Spezifikation Processing Algorithms and API definieren deterministische Algorithmen, um JSON-LD-Dokumente in RDF-Datensätze zu deserialisieren und RDF-Datensätze wieder als JSON-LD zu serialisieren. JSON-LD steht damit neben Formaten wie Turtle und TriG zur Verfügung.[1][2] Um Funktionen von JSON-LD 1.1 in RDF zu unterstützen, definiert die Syntaxspezifikation den Datentyp `rdf:JSON`, den Namensraum `i18n` und die Klasse `rdf:CompoundLiteral` mit den Eigenschaften `rdf:language` und `rdf:direction`.[1] Die Spezifikation zu JSON-LD 1.1 beschreibt auch das Verhältnis zu anderen Formaten für Linked Data und strukturierte Auszeichnung, darunter Turtle, RDFa und Microdata. JSON-LD 1.0 enthielt zusätzlich einen Vergleich mit Mikroformaten.[1][4]

## JSON-LD in HTML, Schema.org und Suchmaschinen

JSON-LD-Dokumente lassen sich direkt in HTML-Seiten einbetten. Diese Möglichkeit ist sowohl in JSON-LD 1.0 als auch in JSON-LD 1.1 definiert.[1][4] Die Spezifikation zu JSON-LD 1.1 beschreibt das Einbetten von JSON-LD in HTML-`script`-Elemente, das Übernehmen der Basis-IRI aus dem `base`-Element eines HTML-Dokuments, die inhaltlichen Einschränkungen für JSON-LD-`script`-Elemente und das Auffinden eines bestimmten JSON-LD-`script`-Elements.[1] Die Spezifikationen enthalten außerdem Anhänge zu IANA-relevanten Aspekten. Der Leitfaden von Google Search Central zu strukturierten Daten zeigt die Einbettung in HTML anhand eines `script`-Elements mit `type="application/ld+json"` im `head` des Dokuments.[1][4][8]

Im öffentlichen Web wird JSON-LD zusammen mit [Schema.org](https://mimirwiki.com/de/wiki/schema-org) eingesetzt. Dieses gemeinsame Vokabular dient zur Auszeichnung von Entitäten auf Webseiten, damit große Suchmaschinen (Google, Microsoft, Yandex und Yahoo!) die Bedeutung der Seiteninhalte erfassen können.[9] Schema.org unterstützt drei Auszeichnungsformate, nämlich Microdata, RDFa und JSON-LD, und veröffentlicht die meisten Beispiele auf seiner Website in allen drei Formaten.[9] Die Typhierarchie beginnt bei `Thing` (mit den Eigenschaften `name`, `description`, `url` und `image`) und verzweigt sich in Untertypen wie `CreativeWork` (darunter `Book`, `Movie`, `MusicRecording`, `Recipe` und `TVSeries`), `Event`, `Organization`, `Person`, `Place`, `LocalBusiness`, `Product` und `Review`.[9]

Google Search Central beschreibt, wie die Google-Suche in Webseiten eingebettete strukturierte JSON-LD-Daten liest, etwa ein Schema.org-Objekt vom Typ `Recipe` mit einem verschachtelten `Person`-Objekt als Autor. Damit ordnet sie Seiteninhalte ein, erfasst Informationen über Entitäten wie Personen, Bücher oder Unternehmen und zeigt Rich-Suchergebnisse an.[8] Sowohl Schema.org als auch Google Search Central geben vor, dass strukturierte Daten Inhalte beschreiben sollen, die für Nutzer auf der jeweiligen Seite sichtbar sind. Sie raten von leeren Seiten ab, die ausschließlich für die Auszeichnung angelegt werden, sowie von der Auszeichnung verborgener Inhalte.[8][9] Betreiber von Websites mit Content-Management-Systemen wie Wix, WordPress oder Shopify können strukturierte Daten über die Einstellungen der Plattform oder über Plugins konfigurieren. Entwickler können die Auszeichnung mit Googles Test für Rich-Suchergebnisse validieren und eine Vorschau der dafür infrage kommenden Suchfunktionen anzeigen lassen.[8]

## JSON-LD-Versionen, Zuständigkeiten und Implementierungen

JSON-LD entstand in der JSON for Linking Data Community Group. Anschließend übernahm die W3C RDF Working Group die Arbeit und veröffentlichte JSON-LD 1.0 und JSON-LD 1.0 Processing Algorithms and API am 16. Januar 2014 als W3C-Empfehlungen. Die Redaktion lag bei Manu Sporny, Gregg Kellogg und Markus Lanthaler, mit Dave Longley und Niklas Lindström als Mitautoren.[2][4] Die Arbeit an JSON-LD 1.1 ging daraufhin an die W3C JSON-LD Working Group über, die auf dem Abschlussbericht der JSON-LD Community Group aufbaute.[1] Nach den Kandidatenfassungen (Candidate Releases) vom 12. Dezember 2019 und den vorgeschlagenen Empfehlungen (Proposed Recommendations) vom 7. Mai 2020 veröffentlichte die Arbeitsgruppe am 16. Juli 2020 drei W3C-Empfehlungen, redigiert von Gregg Kellogg, Pierre-Antoine Champin und Dave Longley.[1][2][3] Am 3. November 2020 stufte das W3C JSON-LD 1.0 offiziell als abgelöste Empfehlung (Superseded Recommendation) ein und verwies für neue Implementierungen auf JSON-LD 1.1. Die Lizenzverpflichtungen für Version 1.0 gemäß der W3C-Patentrichtlinie blieben bestehen.[4]

| Spezifikation | Veröffentlichungsdatum | Umfang | Repository |
| --- | --- | --- | --- |
| JSON-LD 1.1 | 2020-07-16 | Linked-Data-Syntax, Kontexte, Schlüsselwörter, HTML-Einbettung, RDF-Abbildung | `w3c/json-ld-syntax` |
| JSON-LD 1.1 Processing Algorithms and API | 2020-07-16 | Expansion, Kompaktierung, Abflachung, RDF-Konvertierung, `JsonLdProcessor`-API | `w3c/json-ld-api` |
| JSON-LD 1.1 Framing | 2020-07-16 | Graphabgleich anhand von Beispielabfragen und deterministische Baumstruktur | `w3c/json-ld-framing` |

Die drei Spezifikationen bilden zusammen die offizielle Reihe von Empfehlungen zu JSON-LD 1.1, die von der W3C JSON-LD Working Group erarbeitet wurde.[1][2][3][10]

Mit Stand vom 23. November 2026 ist die W3C JSON-LD Working Group gemäß ihrem bis Januar 2028 laufenden Mandat formell für die Spezifikationen zuständig. Die offene JSON-LD Community Group koordiniert Entwürfe der Community, Diskussionsrunden und Mailinglisten.[7] Im öffentlichen GitHub-Repository `w3c/json-ld-syntax` weist die Arbeitsgruppe darauf hin, dass der Funktionsumfang der JSON-LD-1.1-Entwürfe feststeht. Tickets im Repository sind deshalb auf Fehlermeldungen, Klarstellungen zu bestehenden Funktionen und redaktionelle Korrekturen beschränkt.[10]

Mit Stand vom 23. November 2026 betreibt json-ld.org den webbasierten JSON-LD Playground zur Fehlersuche und Visualisierung von Markup, dokumentiert die Konformität anhand offizieller Testsammlungen und eines Implementierungsberichts und listet konforme JSON-LD-1.1-Bibliotheken für JavaScript (`json-ld.js`, `jsonld-streaming-parser.js`, `jsonld-streaming-serializer.js`, `rdf-parse.js`), Python (`PyLD`, `RDFLib`, `TRLD`), Ruby (`JSON-LD for RDF.rb`), Go (`JSON-goLD`), Java (`Titanium`), C# (`dotNetRDF`), Erlang und Elixir (`JSON-LD.ex`) sowie Rust (`sophia`, `oxjsonld`). Die Website führt außerdem Kommandozeilenwerkzeuge (`jsonld-cli`, `ld-cli`) sowie JSON-LD-1.0-Implementierungen in PHP (`php-json-ld`, `JsonLD`), Java (`JSONLD-JAVA`) und C# (`json-ld.net`) auf.[7] Community-Entwürfe übertragen das JSON-LD-Datenmodell auf verwandte Spezifikationen. Dazu gehören YAML-LD für das Schreiben von YAML von Hand, CBOR-LD für die komprimierte binäre Serialisierung bei begrenztem Platz, etwa in QR-Codes, PDF417-Barcodes und NFC-Tags, sowie Entwürfe zu Streaming und JSON-LD-star.[7]

## Häufig gestellte Fragen

### Was ist JSON-LD?

JSON-LD (JSON for Linking Data) ist eine W3C-Empfehlung, die eine schlanke JSON-basierte Syntax zur Serialisierung von Linked Data im Web definiert. Jedes JSON-LD-Dokument ist gültiges JSON gemäß RFC 8259 und kann zusätzlich Kontexte, globale IRI-Bezeichner, Datentypen, Sprachkennzeichnungen und gerichtete Graphstrukturen enthalten. [1][5][7]

### Welche Funktion haben @context, @id und @type in JSON-LD?

In JSON-LD ordnet @context kurze JSON-Eigenschaftsnamen vollständigen IRIs zu, damit die Schlüssel dokumentübergreifend eine eindeutige Bedeutung haben. Das Schlüsselwort @id weist einem Knotenobjekt einen globalen Bezeichner in Form einer IRI zu. @type gibt den Typ eines Knotenobjekts oder den Datentyp eines Werts an. [1][4][8]

### Was änderte sich mit JSON-LD 1.1 gegenüber JSON-LD 1.0?

JSON-LD 1.1 wurde am 16. Juli 2020 in Form von drei W3C-Empfehlungen veröffentlicht und löste die JSON-LD-1.0-Spezifikation von 2014 ab. Es bleibt mit Dokumenten der Version 1.0 kompatibel, sofern die Spezifikation keine Ausnahme nennt. Version 1.1 aktualisierte die Referenz für das zugrunde liegende JSON-Format auf RFC 8259, standardisierte JSON-LD Framing als W3C-Empfehlung und ergänzte Funktionen wie lokal begrenzte Kontexte, JSON-Literale, die Grundschreibrichtung von Zeichenketten und zusätzliche Indizierungsarten. [1][2][3][4]

### Setzt JSON-LD Kenntnisse von RDF voraus?

Nein. Laut den W3C-Spezifikationen lässt sich JSON-LD ohne RDF-Kenntnisse direkt als gewöhnliches JSON verwenden. Zugleich dient es als standardisierte RDF-Serialisierungssyntax und lässt sich in RDF-1.1-Graphen und -Datensätze und zurück konvertieren, etwa für die Verarbeitung mit SPARQL. [1][4][6]

### Was definieren die Spezifikationen zur JSON-LD-Verarbeitungs-API und zum Framing?

JSON-LD 1.1 Processing Algorithms and API definiert die Schnittstelle JsonLdProcessor sowie Algorithmen für Expansion, Kompaktierung, Abflachung und RDF-Konvertierung. JSON-LD 1.1 Framing erweitert diese API, sodass Entwickler Abfragen anhand eines Beispiels formulieren und einem gerichteten Graphen eine deterministische, verschachtelte Baumstruktur vorgeben können. [2][3]

### Wie wird JSON-LD für Suchmaschinen in HTML-Seiten eingebettet?

JSON-LD lässt sich in einem HTML-Skriptelement mit dem Attributwert type="application/ld+json" einbetten, häufig im head-Element des Dokuments und unter Verwendung eines Vokabulars wie Schema.org. Die Google-Suche liest eingebettetes JSON-LD, das sichtbare Seiteninhalte beschreibt, um Entitäten zu erkennen und Rich-Suchergebnisse anzuzeigen. Zur Validierung stellt Google den Test für Rich-Suchergebnisse bereit. [1][8][9]

## Zitierfähige Sätze

- Die W3C RDF Working Group veröffentlichte JSON-LD 1.0 am 16. Januar 2014 als W3C-Empfehlung. [4]
- Die W3C JSON-LD Working Group veröffentlichte JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API und JSON-LD 1.1 Framing am 16. Juli 2020 als W3C-Empfehlungen. [1][2][3]
- Das W3C stufte JSON-LD 1.0 am 3. November 2020 als durch JSON-LD 1.1 abgelöste Empfehlung ein. [4]
- Jedes JSON-LD-1.1-Dokument ist gültiges JSON gemäß IETF RFC 8259. Die Namen der Objektmitglieder sind eindeutig und Arrays werden standardmäßig als ungeordnet behandelt. [1][5]
- RDF 1.1 Concepts and Abstract Syntax nennt JSON-LD neben Turtle als Serialisierungssyntax zum Speichern und Austauschen von RDF-Daten. [6]
- Mit JSON-LD 1.1 Framing können Entwickler Abfragen anhand eines Beispiels formulieren und einem JSON-LD-Graphen eine deterministische Baumstruktur vorgeben. [3]
- Schema.org unterstützt JSON-LD neben Microdata und RDFa als Auszeichnungsformate, die Google, Microsoft, Yandex und Yahoo! interpretieren können. [9]
- Mit Stand vom 23. November 2026 läuft das Mandat der W3C JSON-LD Working Group bis Januar 2028. Das GitHub-Repository w3c/json-ld-syntax weist darauf hin, dass der Funktionsumfang der JSON-LD-1.1-Entwürfe feststeht. [7][10]

## Zeitleiste

- 2014-01-16: Die W3C RDF Working Group veröffentlicht JSON-LD 1.0 und JSON-LD 1.0 Processing Algorithms and API als W3C-Empfehlungen. [2][4]
- 2014-02-25: Die W3C RDF Working Group veröffentlicht RDF 1.1 Concepts and Abstract Syntax als W3C-Empfehlung und führt JSON-LD darin als RDF-Serialisierungssyntax auf. [6]
- 2017-12: Die IETF veröffentlicht RFC 8259, der das in JSON-LD 1.1 referenzierte Datenaustauschformat JSON definiert. [1][5]
- 2019-12-12: Die W3C JSON-LD Working Group veröffentlicht Kandidatenfassungen für JSON-LD 1.1, Processing Algorithms and API sowie Framing. [1][2][3]
- 2020-07-16: Die W3C JSON-LD Working Group veröffentlicht JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API und JSON-LD 1.1 Framing als W3C-Empfehlungen. [1][2][3]
- 2020-11-03: Das W3C stuft JSON-LD 1.0 als durch JSON-LD 1.1 abgelöste Empfehlung ein. [4]

## Quellen

1. JSON-LD 1.1. World Wide Web Consortium (W3C). veröffentlicht 2020-07-16. https://www.w3.org/TR/json-ld11/ (geprüft 2026-11-23; tier 1: government or public registry)
2. JSON-LD 1.1 Processing Algorithms and API. World Wide Web Consortium (W3C). veröffentlicht 2020-07-16. https://www.w3.org/TR/json-ld11-api/ (geprüft 2026-11-23; tier 1: government or public registry)
3. JSON-LD 1.1 Framing. World Wide Web Consortium (W3C). veröffentlicht 2020-07-16. https://www.w3.org/TR/json-ld11-framing/ (geprüft 2026-11-23; tier 1: government or public registry)
4. JSON-LD 1.0. World Wide Web Consortium (W3C). veröffentlicht 2014-01-16. https://www.w3.org/TR/2014/REC-json-ld-20140116/ (geprüft 2026-11-23; tier 1: government or public registry)
5. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). veröffentlicht 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (geprüft 2026-11-23; tier 1: government or public registry)
6. RDF 1.1 Concepts and Abstract Syntax. World Wide Web Consortium (W3C). veröffentlicht 2014-02-25. https://www.w3.org/TR/rdf11-concepts/ (geprüft 2026-11-23; tier 1: government or public registry)
7. JSON-LD - JSON for Linked Data. JSON-LD Community Group. https://json-ld.org/ (geprüft 2026-11-23; tier 3: official site)
8. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (geprüft 2026-11-23; tier 3: official site)
9. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (geprüft 2026-11-23; tier 3: official site)
10. GitHub - w3c/json-ld-syntax: JSON-LD 1.1 Specification · GitHub. W3C (GitHub). https://github.com/w3c/json-ld-syntax (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "JSON-LD." Version c972c9f9, 2026-11-23. https://mimirwiki.com/de/wiki/json-ld

---
title: "Schema.org"
subtitle: "Gemeinsames Vokabular für strukturierte Daten zur Auszeichnung von Webseiten für Suchmaschinen und andere Anwendungen"
canonical_url: https://mimirwiki.com/de/wiki/schema-org
language: de
page_class: anchor
revision_sha256: f25c831cd7592841bb3c86d6aefb0eb55e84594d01e0c733c71cd435b8871815
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/schema-org.md
  txt: https://mimirwiki.com/de/wiki/schema-org.txt
  json: https://mimirwiki.com/de/wiki/schema-org.json
  jsonld: https://mimirwiki.com/de/wiki/schema-org.jsonld
translations:
  en: https://mimirwiki.com/wiki/schema-org
  ko: https://mimirwiki.com/ko/wiki/schema-org
  ja: https://mimirwiki.com/ja/wiki/schema-org
  zh: https://mimirwiki.com/zh/wiki/schema-org
  es: https://mimirwiki.com/es/wiki/schema-org
  fr: https://mimirwiki.com/fr/wiki/schema-org
  pt: https://mimirwiki.com/pt/wiki/schema-org
  ru: https://mimirwiki.com/ru/wiki/schema-org
  it: https://mimirwiki.com/it/wiki/schema-org
  hi: https://mimirwiki.com/hi/wiki/schema-org
  ar: https://mimirwiki.com/ar/wiki/schema-org
---

# Schema.org

> Schema.org ist ein gemeinsames Vokabular für strukturierte Daten, das 2011 von Google, Microsoft, Yahoo und Yandex gegründet wurde, um Entitäten wie Produkte, Rezepte, Veranstaltungen und Organisationen auf Webseiten zu beschreiben. Die Auszeichnung erfolgt mit JSON-LD, Microdata oder RDFa. Ab Version 30.1 (2026-09-16) umfasst das Vokabular 826 Typen und 1.540 Eigenschaften und steht unter der Lizenz CC BY-SA 3.0.

Schema.org ist ein gemeinschaftlich entwickeltes Vokabular aus Typen und Eigenschaften, mit dem strukturierte Daten in Webseiten für Suchmaschinen und andere Anwendungen eingebettet werden. Das Projekt wurde 2011 von Google, Microsoft, Yahoo und Yandex gegründet, pflegt eine gemeinsame Typhierarchie mit Mehrfachvererbung, die von RDF Schema abgeleitet ist, und veröffentlicht seine kanonische maschinenlesbare Repräsentation in RDF/Turtle. Webverantwortliche kodieren Schema.org-Begriffe in HTML-Seiten mit JSON-LD, Microdata oder RDFa. Ab Version 30.1 (veröffentlicht am 2026-09-16) umfasst das Vokabular 826 Typen, 1.540 Eigenschaften, 19 Datentypen, 96 Enumerationen und 544 Enumerationswerte. Die laufende Weiterentwicklung koordiniert die W3C Schema.org Community Group mit ihrem öffentlichen GitHub-Repository, während eine Steering Group formale Veröffentlichungen genehmigt.

**Auch bekannt als:** schema.org, Schema.org-Vokabular, Schema-Markup

## Wichtige Fakten

- **Gegründet:** 2011 (Google, Microsoft, Yahoo, Yandex) [4]
- **Neueste Version:** Version 30.1 (2026-09-16) (Stand 2026-11-23) [2]
- **Umfang des Vokabulars:** 826 Typen, 1.540 Eigenschaften, 19 Datentypen, 96 Enumerationen, 544 Enumerationswerte (Stand 2026-11-23) [3]
- **Unterstützte Kodierungen:** JSON-LD, Microdata, RDFa [5]
- **Lizenz des Schemas:** Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0) [6]

## Grunddaten

- **Typ:** Gemeinsames Vokabular für strukturierte Daten im Web [1]
- **Gegründet:** 2011 [4]
- **Gründungsunternehmen:** Google, Microsoft, Yahoo, Yandex [1]
- **Governance:** Schema.org Steering Group und W3C Schema.org Community Group [1]
- **Vorsitz der Steering Group:** R.V. Guha (Stand 2026-11-23) [1]
- **Community Group:** W3C Schema.org Community Group (510 Teilnehmende; gestartet am 2015-03-31) (Stand 2026-11-23) [7]
- **Neueste Version:** Version 30.1 (2026-09-16) (Stand 2026-11-23) [2]
- **Umfang des Vokabulars:** 826 Typen, 1.540 Eigenschaften, 19 Datentypen, 96 Enumerationen, 544 Enumerationswerte (Stand 2026-11-23) [3]
- **Kanonische Repräsentation:** RDF/Turtle [4]
- **Auszeichnungsformate:** JSON-LD, Microdata, RDFa [5]
- **Lizenzen:** CC BY-SA 3.0 (Schemata, Dokumentation, Beispiele); Apache-2.0 (Website-Software) [6]
- **Repository:** github.com/schemaorg/schemaorg (5.741 Commits, 6,3 Tsd. Sterne) (Stand 2026-11-23) [8]

## Was Schema.org ist

Schema.org ist eine gemeinschaftliche Initiative, die Schemata für strukturierte Daten im Internet erstellt, pflegt und verbreitet.[1] Google, Microsoft, Yahoo und Yandex gründeten Schema.org 2011 als gemeinsames Projekt nach dem Vorbild von [sitemaps](https://mimirwiki.com/de/wiki/sitemaps) (`sitemaps.org`), damit Webmaster ein einheitliches Auszeichnungsvokabular übernehmen können, das von den großen Suchmaschinen verstanden wird.[4][6] Der Domainname `schema.org` wurde vom OpenDomain-Projekt beigesteuert.[6]

Standard-HTML-Elemente geben Browsern vor, wie Seiteninhalte dargestellt werden, etwa indem eine Überschrift mit dem Element `h1` formatiert wird, lassen den zugrunde liegenden Entitätstyp jedoch offen.[5] Schema.org ergänzt explizite, maschinenlesbare Bezeichnungen für Entitäten wie Filme, Personen, Organisationen, Produkte und Veranstaltungen, damit Suchmaschinen und andere Software Seiteninhalte websiteübergreifend einheitlich interpretieren können und weniger auf fehleranfällige automatische Extraktion angewiesen sind.[5][6] Viele frühe Begriffe wurden von älteren Ansätzen wie Microformats, FOAF und OpenCyc inspiriert.[6]

Schema.org arbeitet als kollaborative Initiative, die Schemata dokumentiert, welche von teilnehmenden Suchmaschinen unterstützt werden, und ist getrennt von formellen Standardisierungsgremien wie W3C oder IETF.[6] Webseiten in beliebiger Sprache können Schema.org-Auszeichnungen enthalten, während die Vokabularbegriffe selbst und die Dokumentation der Schema.org-Website auf Englisch verfasst sind.[6] Neben Protokollen wie Facebook Open Graph bietet Schema.org eine feingranulare Auszeichnung, mit der mehrere unterschiedliche Entitäten und Komponenten auf einer einzigen Webseite beschrieben werden können.[6]

## Datenmodell und Struktur des Vokabulars

Schema.org verwendet ein generisches Datenmodell, das von RDF Schema abgeleitet ist, welches wiederum auf CycL basiert.[4] Seine Schemata sind als Typhierarchie mit Mehrfachvererbung organisiert, in der jeder Typ Eigenschaften von mehreren übergeordneten Typen erben kann.[4] Die allgemeinste Wurzel ist `Thing`, die grundlegende Eigenschaften wie `name`, `description`, `url` und `image` bereitstellt. Spezifischere Typen erben von allgemeineren Oberbegriffen. So ist `LocalBusiness` sowohl ein Untertyp von `Place` als auch von `Organization`.[5]

Eigenschaften in Schema.org können mehrere Domänen (`domainIncludes`) und mehrere Wertebereiche (`rangeIncludes`) haben. Dies ist eine pragmatische Gestaltungsentscheidung, die künstliche Zwischentypen vermeidet, die allein zur Gruppierung von Eigenschaften dienen würden.[4] Über Metatypen wie `Class` und `Property` unterstützt das Schema Reflexion und kann seine eigenen Definitionen abbilden.[4] Die kanonische maschinenlesbare Repräsentation von Schema.org wird in RDF/Turtle veröffentlicht. Weitere maschinenlesbare Formate wie RDF und [JSON-LD](https://mimirwiki.com/de/wiki/json-ld) stehen auf der Entwicklerdokumentationsseite zur Verfügung.[3][4]

Ab Version 30.1, veröffentlicht am 2026-09-16 (abgerufen am 2026-11-23), definiert Schema.org die folgenden Vokabularkomponenten.[2][3]

| Komponente | Anzahl (Version 30.1, Stand 2026-11-23) |
| --- | --- |
| Typen | 826 |
| Eigenschaften | 1.540 |
| Datentypen | 19 |
| Enumerationen | 96 |
| Enumerationswerte | 544 |

Häufig verwendete Typgruppen von Schema.org sind Werke (`CreativeWork`, `Book`, `Movie`, `MusicRecording`, `Recipe`, `TVSeries`), eingebettete Medienobjekte (`AudioObject`, `ImageObject`, `VideoObject`), `Event`, Gesundheits- und Medizinentitäten (`MedicalEntity`), `Organization`, `Person`, `Place` (`LocalBusiness`, `Restaurant`), `Product` und `Offer` (`AggregateOffer`), `Review` und `AggregateRating` sowie `Action`. Hinzu kommen primitive Datentypen für Werte wie Text und Zahlen.[3] Allgemeine Verknüpfungseigenschaften sind `mainEntity` und `mainEntityOfPage`, die die Hauptentität einer Seite kennzeichnen, sowie `url`, `sameAs` und `about`.[4]

Schema.org folgt einem pragmatischen Konformitätsmodell auf Grundlage des Postelschen Gesetzes (Postel's Law) und behandelt Zuordnungen zwischen Typen und Eigenschaften als Richtlinien.[4] Eine einzelne Entitätsbeschreibung kann Eigenschaften mehrerer unabhängiger Typen kombinieren, etwa `Book` und `Product`. Auszeichnende verwenden häufig einfache Textzeichenketten oder URLs dort, wo strukturierte Entitätstypen vorgesehen sind. Typen wie `Role` und `URL` können mit jeder Eigenschaft verwendet werden.[4][5] Jede Eigenschaft kann mehrere Werte haben, die im RDF-Modell standardmäßig eine ungeordnete Menge bilden.[4] Wenn Reihenfolge oder Sammlungssemantik benötigt wird, können Auszeichnende RDF-Listen (`rdf:List`, in JSON-LD mit `@list` ausgedrückt) oder RDF-Container (`rdf:Seq`, `rdf:Bag`, `rdf:Alt`) verwenden. Dabei gilt der erwartete Wertebereich der Eigenschaft für die einzelnen Elemente der Sammlung, sofern Parser dies unterstützen.[4]

Schema.org gliedert spezialisierte Bereiche in gehostete Abschnitte (`auto`, `bib`, `health-lifesci`, `meta` und `pending`), die als Sichten auf eine einzige Sammlung von Definitionen dienen.[3] Begriffe, die aktiv diskutiert werden, befinden sich in `pending` und können sich vor Erreichen eines Konsenses noch ändern. `meta` enthält internes Vokabular für technische Definitionen und Funktionen der Website. `attic` archiviert veraltete oder nicht angenommene Begriffe, von deren Verwendung Auszeichnende abgeraten wird.[3] Anders als Kernbegriffe können `pending`, `meta` und `attic` ohne vollständige Veröffentlichung aktualisiert werden.[3] Unabhängige externe Erweiterungen wie der GS1 Web Vocabulary und Croissant (ein Community-Metadatenvokabular für Machine-Learning-Datensätze) erweitern Schema.org ohne offizielle Genehmigung durch die Steering Group.[3]

## Kodierungen und Bezeichner in Schema.org

Schema.org-Begriffe können mit drei primären Serialisierungsformaten in Webseiten eingebettet werden: [JSON-LD](https://mimirwiki.com/de/wiki/json-ld), Microdata und RDFa.[4][5][6] Bei der Gründung des Projekts setzte Schema.org zunächst pragmatisch auf Microdata. Anschließend erweiterte es die Dokumentation und die Beispiele um RDFa und JSON-LD und wies darauf hin, dass Aufgaben wie das Mischen von Vokabularen oder das Umkehren von Eigenschaftsbeziehungen in Microdata schwieriger sind.[6]

| Format | Kodierungsmechanismus | Spezifikation und Hinweise |
| --- | --- | --- |
| JSON-LD | JSON-Objekt, eingebettet in HTML-`script`-Elemente mit `type="application/ld+json"`, unter Verwendung von `@context` und `@type` | W3C-Empfehlung (`JSON-LD 1.1` veröffentlicht am 2020-07-16, ersetzt `JSON-LD 1.0` vom 2014-01-16); vollständig kompatibel mit JSON (RFC 8259) und interoperabel mit RDF-Graphen |
| Microdata | HTML5-Attribute `itemscope`, `itemtype` und `itemprop` direkt an Inhaltselementen, wobei für eingebettete Objekte neue `itemscope`-Blöcke verschachtelt werden | Mit HTML5 eingeführt; Objekttypen werden als Schema.org-URLs angegeben, etwa `https://schema.org/Movie` |
| RDFa (RDFa Lite) | HTML-Attribute `vocab="https://schema.org/"`, `typeof` und `property` direkt an Inhaltselementen | Nahezu isomorph zu Microdata (`itemprop` wird zu `property`, `itemtype` wird zu `typeof`, `itemscope` entfällt) |

Die obige Tabelle fasst Kodierungsdetails zusammen, die in der Dokumentation von Schema.org, Google Search Central und den W3C-Spezifikationen beschrieben sind.[4][5][9][10] Im HTML-Markup beschreibt Schema.org außerdem maschinenlesbare Muster zur eindeutigen Zuordnung: HTML-`time`-Elemente mit `datetime`-Attributen im Format `YYYY-MM-DD` (optional gefolgt von `T` und `hh:mm` oder `hh:mm:ss`) für Datums- und Zeitangaben, HTML-`link`-Elemente mit `href` für Enumerationen und kanonische Verweise sowie HTML-`meta`-Elemente mit `content` für implizite Werte.[5]

Schema.org startete mit einer `http:`-Website und RDF-Begriffsbezeichnern mit URLs der Form `http://schema.org/`. Später wurden die öffentliche Website und die bevorzugten Dokumentationsbeispiele auf `https://schema.org/` umgestellt.[7] Die Schema.org-Dokumentation hält fest, dass sowohl `https://schema.org` als auch `http://schema.org` weiterhin gültig sind und in Strukturdatenauszeichnungen weithin verstanden werden.[7] Nach dem Umstieg auf statisches Dateihosting ersetzte Schema.org die HTTP-Inhaltsaushandlung für seinen entfernten JSON-LD-Kontext durch einen HTTP-`Link`-Header. Dieser verweist mit `rel="alternate"` und `type="application/ld+json"` auf `/docs/jsonldcontext.jsonld`.[7] Da dieses Kontextdokument weiterhin `http:` als Basis-URL verwendet, damit bestehende RDF-Parser weltweit ihre ausgegebenen Tripel nicht stillschweigend ändern, merkte Dan Brickley am 2026-10-30 an, dass JSON-LD-Parser auch dann `http://`-Tripel ausgeben, wenn das Markup auf `https://schema.org` verweist. Er riet Datenkonsumenten, Bezeichner beim Aggregieren von Schema.org-Daten zu kanonisieren.[7]

## Governance, Repository und Lizenzierung von Schema.org

Schema.org wird über eine zweistufige Struktur aus einer Steering Group und der W3C Schema.org Community Group gesteuert.[1] Die Steering Group übernimmt die übergeordnete Aufsicht, trifft operative Entscheidungen und genehmigt formale Veröffentlichungen.[1] Mitbegründer R.V. Guha, der Schema.org bei Google initiierte, leitet die Steering Group in persönlicher Funktion (Stand 2026-11-23). Ihm zur Seite stehen Vertreter der Gründungsunternehmen Google, Microsoft, Yahoo und Yandex, ein Vertreter des W3C sowie maßgebliche Community-Beitragende.[1] Im April 2015 erweiterte die Steering Group ihre Mitgliedschaft einstimmig um Stéphane Corlosquet, Martin Hepp (Autor von GoodRelations) und einen Sitz für das W3C.[1] Die Diskussionen der Steering Group sind öffentlich. Die Sitzungsprotokolle werden auf GitHub veröffentlicht und von Issue #1 aus verlinkt.[1]

Die W3C Schema.org Community Group wurde von Dan Brickley vorgeschlagen und am 2015-03-31 gestartet. Sie wurde im April 2015 zum zentralen öffentlichen Forum für die tägliche Schemadiskussion, die Vorbereitung von Vorschlägen und die Prüfung von Erweiterungen.[1][7] Teilnehmen kann jede Person mit einem W3C-Konto, die die W3C Community Contributor License Agreement unterzeichnet. Das W3C weist darauf hin, dass die Bereitstellung der Gruppe keine Billigung durch die W3C-Mitgliedschaft oder das W3C-Personal bedeutet.[1][7] Stand 2026-11-23 hat die Community Group 510 Teilnehmende und sechs aufgeführte Vorsitzende: Dan Brickley, Dan Scott, Stéphane Corlosquet, Phil Barker, Phil Archer und Ryan Levering.[7] Dan Brickley leitet außerdem den täglichen Betrieb und ist Projekt-Webmaster. Er führt die Community Group im Namen von Schema.org, unabhängig von seiner Rolle als Google-Vertreter in der Steering Group.[1] Diskussionen finden auf der Mailingliste `public-schemaorg@w3.org` und auf GitHub statt. Verwandte W3C Community Groups koordinieren Domänenarbeit in Bereichen wie Gesundheit und Medizin, Sport, Archive, Bibliografie und Automobil.[1][7]

Schema.org pflegt seine Schemata (`data`), Dokumentation (`docs`), Vorlagen, `versions.json` und Website-Software (`software`, teilweise aus dem Submodul `sdopythonapp` übernommen) im öffentlichen GitHub-Repository `github.com/schemaorg/schemaorg`.[8] Stand 2026-11-23 verzeichnet das Repository 5.741 Commits, 6,3 Tsd. Sterne, 975 Forks, 388 Beobachter, 301 offene Issues und 14 offene Pull Requests.[8] Issue #1 dient als Planungsindex für Veröffentlichungen, die Issues #2 und #3 organisieren die Arbeit an Vokabular und Werkzeugen, Continuous-Integration-Tests prüfen Pull Requests, und Entwurfsversionen werden auf `staging.schema.org` bereitgestellt.[1][2][8] Die Beitragsrichtlinien des Projekts setzen auf schrittweise Korrekturen und Ergänzungen, die durch reale Anwendungen gestützt werden. Dazu zählen neben Suchmaschinen auch Webanalyse, Browser-Erweiterungen und Cloud-Werkzeuge. Betont werden lokale Nutzbarkeit und Abstimmung mit externen Standards wie GoodRelations, GS1, IPTC rNews, MARC, BibFrame, FRBR, BBC, der European Broadcasting Union, Music Ontology und MusicBrainz.[8]

Schema.org veröffentlicht seine Schemadefinitionen, Website-Dokumentation, Blogbeiträge und Markup-Beispiele unter der Lizenz Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0).[6] Die Software, mit der die Schema.org-Website betrieben wird, steht unter der Open-Source-Lizenz Apache-2.0.[6][8]

## Veröffentlichungshistorie von Schema.org

Schema.org veröffentlicht versionierte formale Releases nach Prüfung durch die Steering Group und die breitere Community. Eine Zusammenfassung des aktuellen Releases ist unter `https://schema.org/version/latest` abrufbar.[2][8] Stand 2026-11-23 ist die neueste veröffentlichte Version Version 30.1, herausgegeben am 2026-09-16.[2]

Version 30.1 (2026-09-16) führte Vokabular zur Auffindbarkeit von EU-Digital-Product-Passports ein. Dazu gehören die Klasse `DigitalProductPassport`, `hasDigitalProductPassport`, `EnvironmentalProductDeclaration` und `DeclarationOfConformity` (als Untertypen von `Certification`) sowie die Produkteigenschaften `authorizedRepresentative`, `importer`, `recycledContentPercentage` und `substanceOfConcern`.[2] Im selben Release kamen Eigenschaften für Handels-Feeds hinzu, darunter `consumerNotice`, `isOftenBoughtWith`, `specification`, `valueGroup`, `itemPopularity`, `minimumOrderValue` und der Enumerationswert `MaximumRetailPrice`. Außerdem wurde die Unterstützung für geordnete Listen explizit dokumentiert, die Nutzungsstatistiken der Begriffe aktualisiert, `Ophthalmology` und `Audiology` zu `MedicalSpecialty` hinzugefügt und angenommene `pending`-Begriffe in die allgemeine Verfügbarkeit überführt.[2]

Wichtige Releases vor Version 30.1 sind folgende Meilensteine.[2]

| Version | Veröffentlichungsdatum | Wichtige Ergänzungen und Änderungen |
| --- | --- | --- |
| 30.1 | 2026-09-16 | EU-Digital-Product-Passport-Typen und -Eigenschaften, Vokabular für Handels-Feeds, Dokumentation geordneter Listen, Überführung von pending-Begriffen in die allgemeine Verfügbarkeit |
| 30.0 | 2026-03-19 | Äquivalenzannotationen und Exporte für GS1, Dublin Core und Open Graph; EU-Digital-Product-Passport-Beispiele an UN/CEFACT angepasst; Klassen `Credential` und `Error`; `Quantity` erbt nun von `DataType` |
| 29.4 | 2025-12-08 | `ConferenceEvent`, `PerformingArtsEvent`, `InstantaneousEvent`, Authentifizierungsaktionen (`AuthenticateAction`, `LoginAction`, `ResetPasswordAction`), `OperatingSystem`, `RuntimePlatform`, `SequentialArt` (mit Ablösung von `GraphicNovel`), OWL-Äquivalenzen für UN/CEFACT, OWL, OMG und GS1 |
| 29.3 | 2025-09-04 | Erweiterter Wertebereich von `recipeIngredient`; `OnlineMarketplace` sowie `hasStore` / `isStoreOn` hinzugefügt |
| 29.0 | 2025-03-24 | Vokabular für `FinancialIncentive`, Eigenschaften der European Legislation Identifier (ELI) für `Legislation`, überarbeitete Versandtypen (`ShippingConditions`, `ShippingService`, mit Ablösung von `DeliveryTimeSettings`) |
| 28.0 | 2024-09-17 | Typen für Treue- und Mitgliedschaftsprogramme (`MemberProgram`, `MemberProgramTier`, `TierBenefitEnumeration`) |
| 27.02 | 2024-07-01 | Editorielle Staging-Website von `webschemas.org` auf `staging.schema.org` umgezogen |
| 27.01 | 2024-06-24 | Neugestaltung der Schema.org-Website |
| 27.0 | 2024-05-20 | `hasGS1DigitalLink` und `certificationRating` hinzugefügt |

Patch-Releases Version 29.1 (2025-04-25) und Version 29.2 (2025-05-13) behoben Regressionen aus Version 29.0 und ergänzten Eigenschaften und Typen wie `pronouns`, `companyRegistration`, `Cooperative` und `referee`.[2] Begriffe in `pending`, `meta` und `attic` können auch zwischen vollständigen Releases aktualisiert werden.[3]

## Nutzung und Grenzen von Schema.org in Suchmaschinen

Schema.org-Auszeichnungen werden von Suchmaschinen wie Google, Microsoft, Yahoo und Yandex genutzt, um Entitäten auf Seiten zu interpretieren und umfangreiche Suchergebnisse zu ermöglichen.[5][6][9] Google Search Central dokumentiert Funktionen für strukturierte Daten zu Inhaltstypen wie Article, Breadcrumb, Kursliste, Dataset, Diskussionsforum, Event, Faktencheck, Bildmetadaten, Stellenanzeige, lokales Unternehmen, Organization, Produktausschnitt, Händlerangebot, Profilseite, Q&A, Recipe, Bewertungsausschnitt, Softwareanwendung, Speakable, Abonnement- und Paywall-Inhalte, Ferienunterkunft und Video.[9] Bei Rezeptseiten kennzeichnen strukturierte Daten beispielsweise Zutaten, Kalorien und Garzeiten, damit die Google-Suche umfangreiche Ergebnisse anzeigen und nach einzelnen Attributen filtern kann.[9] Content-Management-Systeme wie Wix, WordPress und Shopify bieten integrierte Einstellungen oder Plugins, mit denen strukturierte Daten ohne direkte HTML-Bearbeitung ergänzt werden können.[9]

Auszeichnende können Syntax und Struktur mit zwei primären Validierungswerkzeugen prüfen, die in den Quellen beschrieben werden. Der Schema.org Markup Validator prüft Schema.org-Strukturen und kennzeichnet RDF-Sammlungen (`List`, `Bag`, `Seq`, `Alt`). Google Rich Results Test validiert strukturierte Daten und zeigt eine Vorschau der für die Google-Suche infrage kommenden Funktionen.[4][9]

Schema.org und die Dokumentation der Suchmaschinen nennen mehrere praktische Grenzen für die Nutzung strukturierter Daten:

- **Selektive Anzeige von Funktionen**: Die Schema.org-FAQ stellt klar, dass Suchmaschinen nicht jede Art von Information anzeigen, die in Schema.org definiert ist. Auszeichnende müssen die Dokumentation der jeweiligen Suchmaschine für unterstützte Funktionen konsultieren.[6]
- **Anforderung an sichtbaren Inhalt**: Sowohl die Richtlinien von Schema.org als auch Google Search Central verlangen, dass nur Inhalte ausgezeichnet werden, die für Nutzende auf der Seite sichtbar sind. Leere Seiten, die allein der Aufnahme strukturierter Daten dienen, sowie versteckte Auszeichnungen sind auch dann unzulässig, wenn die zugrunde liegenden Daten korrekt sind.[5][6][9]
- **Optionale und unvollständige Auszeichnung**: Die Auszeichnung jeder Eigenschaft eines Objekts ist optional. Wenn kein exakter Untertyp existiert, können Auszeichnende den Inhalt unausgezeichnet lassen, einen übergeordneten Typ wie `Person` verwenden oder eine Erweiterung definieren.[6]
- **Begrenzter ontologischer Umfang**: Schema.org vereinfacht Webinhalte für die praktische Veröffentlichung und überlässt umfassende Domänenontologien unabhängigen Vokabularen und externen Erweiterungen.[4][8]
- **Heterogenität bei Parsern und Bezeichnern**: Schema.org verlangt nicht, dass alle Parser RDF-Sammlungen oder -Container implementieren. Im Web mischen sich `http://`- und `https://`-Bezeichner über Microdata, RDFa und JSON-LD hinweg. Datenkonsumenten müssen daher Kanonisierung und verkürzte Zeichenkettenwerte selbst behandeln.[4][7]

## Häufig gestellte Fragen

### Was ist Schema.org?

Schema.org ist ein gemeinschaftlich entwickeltes Vokabular aus Typen und Eigenschaften, mit dem Webseiten maschinenlesbare strukturierte Daten hinzugefügt werden. Google, Microsoft, Yahoo und Yandex gründeten die Initiative 2011, damit Websites ein einheitliches Auszeichnungsvokabular für die großen Suchmaschinen und andere Anwendungen nutzen können. [1][4]

### Ist Schema.org eine formelle Standardisierungsorganisation wie das W3C?

Nein. Schema.org beschreibt sich selbst als gemeinschaftliche Initiative, die Schemata dokumentiert, welche von großen Suchmaschinen unterstützt werden. Sie ist getrennt von formellen Standardisierungsgremien wie W3C oder IETF. Das W3C beherbergt die Schema.org Community Group als öffentliches Diskussionsforum, wobei die Bereitstellung durch das W3C keine Billigung durch die W3C-Mitgliedschaft oder das W3C-Personal bedeutet. [6][7]

### Welche Auszeichnungsformate können mit Schema.org verwendet werden?

Auszeichnende können Schema.org-Begriffe in Webseiten mit JSON-LD, Microdata oder RDFa (einschließlich RDFa Lite) kodieren. Die kanonische maschinenlesbare Repräsentation des Schema.org-Vokabulars selbst wird in RDF/Turtle veröffentlicht. [4][5][6]

### Wie umfangreich ist das Vokabular von Schema.org?

Ab Version 30.1, veröffentlicht am 2026-09-16 (abgerufen am 2026-11-23), umfasst das Vokabular von Schema.org 826 Typen, 1.540 Eigenschaften, 19 Datentypen, 96 Enumerationen und 544 Enumerationswerte. Außerdem gibt es gehostete Abschnitte wie pending für Begriffe in Prüfung und ein Archiv attic für veraltete Begriffe. [2][3]

### Unter welchen Lizenzen werden die Vokabulare und die Software von Schema.org veröffentlicht?

Schemata, Website-Dokumentation, Blogbeiträge und Markup-Beispiele von Schema.org stehen unter der Lizenz Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0). Die Software, mit der die Website veröffentlicht wird, steht unter der Open-Source-Lizenz Apache-2.0. [6][8]

### Wird jeder Schema.org-Typ in Suchergebnissen angezeigt?

Nein. Laut der Schema.org-FAQ zeigen Suchmaschinen nicht jede im Vokabular definierte Informationsart an. Jede Suchmaschine dokumentiert, welche Funktionen und Typen sie unterstützt. Auch Google Search Central stellt klar, dass strukturierte Daten auf einer Seite den für Besuchende sichtbaren Inhalt dieser Seite beschreiben müssen. [6][9]

## Zitierfähige Sätze

- Schema.org wurde 2011 von Google, Microsoft, Yahoo und Yandex gegründet, um ein gemeinsames Vokabular für strukturierte Daten auf Webseiten bereitzustellen. [1][4]
- Die W3C Schema.org Community Group wurde am 2015-03-31 vorgeschlagen und gestartet, als öffentliches Forum für die Diskussion von Änderungen und Erweiterungen von Schema.org. [7]
- Stand 2026-11-23 ist die neueste veröffentlichte Version von Schema.org Version 30.1, veröffentlicht am 2026-09-16. [2]
- Stand 2026-11-23 umfasst das Vokabular von Schema.org 826 Typen, 1.540 Eigenschaften, 19 Datentypen, 96 Enumerationen und 544 Enumerationswerte. [3]
- Schema.org-Auszeichnungen können in Webseiten mit JSON-LD, Microdata oder RDFa kodiert werden, während die kanonische maschinenlesbare Repräsentation des Schemas in RDF/Turtle vorliegt. [4][5]
- Schemata, Website-Dokumentation, Blogbeiträge und Markup-Beispiele von Schema.org stehen unter der Lizenz Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0). Die unterstützende Website-Software verwendet die Lizenz Apache-2.0. [6][8]
- JSON-LD 1.1 wurde am 2020-07-16 als W3C-Empfehlung veröffentlicht und ersetzt die JSON-LD-1.0-Empfehlung vom 2014-01-16. [10]
- Die Dokumentation von Google Search Central besagt, dass strukturierte Daten auf einer Seite den für Nutzende sichtbaren Inhalt dieser Seite beschreiben müssen. [9]

## Zeitleiste

- 2011: Google, Microsoft, Yahoo und Yandex starten Schema.org, um ein gemeinsames Vokabular für strukturierte Daten auf Webseiten bereitzustellen. [4][8]
- 2014-01-16: Das W3C veröffentlicht JSON-LD 1.0 als W3C-Empfehlung. [10]
- 2015-03-31: Dan Brickley schlägt die W3C Schema.org Community Group vor und startet sie. [7]
- 2015-04: Die Steering Group von Schema.org wird um die Community-Beitragenden Stéphane Corlosquet und Martin Hepp sowie einen Vertreter des W3C erweitert. Die W3C Community Group wird zum zentralen Forum für die Zusammenarbeit. [1]
- 2020-07-16: Das W3C veröffentlicht JSON-LD 1.1 als W3C-Empfehlung und ersetzt damit JSON-LD 1.0. [10]
- 2024-07-01: Schema.org veröffentlicht Version 27.02 und zieht die editorielle Staging-Website von webschemas.org auf staging.schema.org um. [2]
- 2025-03-24: Schema.org veröffentlicht Version 29.0 mit neuem Vokabular für finanzielle Anreize, Eigenschaften der European Legislation Identifier (ELI) und überarbeiteten Versandschemata. [2]
- 2026-03-19: Schema.org veröffentlicht Version 30.0 mit Äquivalenzannotationen für GS1, Dublin Core und Open Graph sowie EU-Digital-Product-Passport-Beispielen. [2]
- 2026-09-16: Schema.org veröffentlicht Version 30.1 mit EU-Digital-Product-Passport-Typen, Eigenschaften für Handels-Feeds und einer expliziten Dokumentation geordneter Listen. [2]

## Quellen

1. About - Schema.org. Schema.org. https://schema.org/docs/about.html (geprüft 2026-11-23; tier 3: official site)
2. Release listing - schema.org. Schema.org. veröffentlicht 2026-09-16. https://schema.org/docs/releases.html (geprüft 2026-11-23; tier 3: official site)
3. Schemas - Schema.org. Schema.org. https://schema.org/docs/schemas.html (geprüft 2026-11-23; tier 3: official site)
4. Data model - Schema.org. Schema.org. https://schema.org/docs/datamodel.html (geprüft 2026-11-23; tier 3: official site)
5. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (geprüft 2026-11-23; tier 3: official site)
6. FAQ - schema.org. Schema.org. https://schema.org/docs/faq.html (geprüft 2026-11-23; tier 3: official site)
7. Schema.org Community Group. World Wide Web Consortium (W3C). https://www.w3.org/community/schemaorg/ (geprüft 2026-11-23; tier 1: government or public registry)
8. GitHub - schemaorg/schemaorg: Schema.org - schemas and supporting software · GitHub. Schema.org (GitHub). https://github.com/schemaorg/schemaorg (geprüft 2026-11-23; tier 3: official site)
9. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (geprüft 2026-11-23; tier 3: official site)
10. JSON-LD 1.1. World Wide Web Consortium (W3C). veröffentlicht 2020-07-16. https://www.w3.org/TR/json-ld11/ (geprüft 2026-11-23; tier 1: government or public registry)

## Diese Seite zitieren

Mimirwiki. "Schema.org." Version f25c831c, 2026-11-24. https://mimirwiki.com/de/wiki/schema-org

---
title: "Sitemaps"
subtitle: "XML-basiertes Protokoll zur Auflistung von Website-URLs und Metadaten für Suchmaschinen-Crawler"
canonical_url: https://mimirwiki.com/de/wiki/sitemaps
language: de
page_class: anchor
revision_sha256: dc56a9359413e903de8a48686d126f0d7d042b1c84c3e3536cc88a0c69baf72d
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/sitemaps.md
  txt: https://mimirwiki.com/de/wiki/sitemaps.txt
  json: https://mimirwiki.com/de/wiki/sitemaps.json
  jsonld: https://mimirwiki.com/de/wiki/sitemaps.jsonld
translations:
  en: https://mimirwiki.com/wiki/sitemaps
  ko: https://mimirwiki.com/ko/wiki/sitemaps
  ja: https://mimirwiki.com/ja/wiki/sitemaps
  zh: https://mimirwiki.com/zh/wiki/sitemaps
  es: https://mimirwiki.com/es/wiki/sitemaps
  fr: https://mimirwiki.com/fr/wiki/sitemaps
  pt: https://mimirwiki.com/pt/wiki/sitemaps
  ru: https://mimirwiki.com/ru/wiki/sitemaps
  it: https://mimirwiki.com/it/wiki/sitemaps
  hi: https://mimirwiki.com/hi/wiki/sitemaps
  ar: https://mimirwiki.com/ar/wiki/sitemaps
---

# Sitemaps

> Sitemaps ist ein von Google, Yahoo und Microsoft unterstütztes XML-Protokoll, mit dem Websites Suchmaschinen crawlbare URLs und Metadaten bereitstellen können. Stand 23. November 2026 erlaubt Version 0.9 pro Sitemap oder Indexdatei höchstens 50.000 Einträge und unkomprimiert 50 MB. Das Protokoll unterstützt RSS, Atom und Textdateien und lässt Erweiterungen zu. Die Auflistung erleichtert das Auffinden der URLs. Über die Indexierung entscheidet die Suchmaschine.

Sitemaps ist ein XML-basiertes Webprotokoll, mit dem Websitebetreiber Suchmaschinen mitteilen können, welche Seiten, Bilder, Videos und sonstigen Dateien für das Crawling verfügbar sind. Dabei lassen sich auch Metadaten wie das Datum der letzten Änderung angeben. Die von Google, Inc., Yahoo, Inc. und Microsoft Corporation über sitemaps.org unterstützte Protokollversion 0.9 definiert XML-Schemata für einzelne Sitemap-Dateien (urlset) und Sitemap-Indexdateien (sitemapindex). Sie unterstützt außerdem Feeds und URL-Listen im Klartextformat. Stand 23. November 2026 sind pro Sitemap-Datei höchstens 50.000 URLs und unkomprimiert höchstens 50 MB (52.428.800 Byte) zulässig. XML-Erweiterungen der Suchmaschinen unterstützen spezielle Inhalte wie Bilder und Nachrichtenartikel. Eine veröffentlichte Sitemap hilft Suchmaschinen-Crawlern, URLs zu entdecken. Jede Suchmaschine entscheidet selbst, ob sie die angegebenen URLs crawlt oder indexiert.

**Auch bekannt als:** Sitemaps-Protokoll, XML-Sitemap, sitemap.xml, Sitemaps 0.9

## Wichtige Fakten

- **Protokollversion:** 0.9 (http://www.sitemaps.org/schemas/sitemap/0.9) (Stand 2026-11-23) [1]
- **Sponsoren:** Google, Inc., Yahoo, Inc. und Microsoft Corporation [3]
- **Grenzwerte pro Datei:** 50.000 URLs und unkomprimiert 50 MB (52.428.800 Byte) (Stand 2026-11-23) [1]
- **Zeichenkodierung:** UTF-8 [1]
- **Lizenz der Spezifikation:** Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen (Version 2.5) [3]

## Grunddaten

- **Typ:** Webprotokoll zur Übermittlung crawlbarer URLs an Suchmaschinen-Crawler [1]
- **Sponsoren:** Google, Inc., Yahoo, Inc. und Microsoft Corporation [3]
- **Protokollversion:** 0.9 (Stand 2026-11-23) [1]
- **XML-Namensraum:** http://www.sitemaps.org/schemas/sitemap/0.9 (Stand 2026-11-23) [1]
- **XML-Schemata:** sitemap.xsd (Sitemaps) und siteindex.xsd (Sitemap-Indexdateien) (Stand 2026-11-23) [2]
- **Unterstützte Formate:** XML, RSS 2.0, Atom 0.3 oder 1.0 und UTF-8-Klartext (Stand 2026-11-23) [1]
- **Höchstzahl der Einträge pro Datei:** 50.000 URLs pro Sitemap bzw. 50.000 Sitemaps pro Sitemap-Index (Stand 2026-11-23) [1]
- **Maximale Dateigröße:** Unkomprimiert 50 MB (52.428.800 Byte), gzip-Komprimierung wird unterstützt (Stand 2026-11-23) [1]
- **Maximale Länge von loc:** Weniger als 2.048 Zeichen (Stand 2026-11-23) [1]
- **Limit für Indexdateien in der Google Search Console:** Bis zu 500 Sitemap-Indexdateien pro Website [3]
- **Google Search Console index quota:** Up to 500 sitemap index files per site (Stand 2025-12-10) [7]

## Überblick über das Sitemaps-Protokoll

Das Sitemaps-Protokoll ist eine XML-basierte Spezifikation, mit der Websitebetreiber Suchmaschinen mitteilen können, welche Seiten, Bilder, Videos und sonstigen Dateien für das Crawling verfügbar sind.[1][5] Google, Inc., Yahoo, Inc. und Microsoft Corporation unterstützen Sitemaps.org als Sponsoren und lizenzieren ihre urheberrechtlichen Rechte an der Spezifikation unter der Creative-Commons-Lizenz Namensnennung – Weitergabe unter gleichen Bedingungen (Version 2.5).[3] Nach den Nutzungsbedingungen von Sitemaps.org ist kein Sponsor verpflichtet, veröffentlichte Sitemaps zu lesen, zu indexieren oder zu verwenden. Jeder Sponsor kann seine Unterstützung für das Protokoll jederzeit ändern oder einstellen.[3]

Neben URLs kann eine Sitemap auch Beziehungen und Dateimetadaten angeben, etwa das Datum der letzten Änderung und [alternative Sprachversionen](https://mimirwiki.com/de/wiki/hreflang) von Seiten.[5] Das XML-Schema bildet das Hauptformat. Das Sitemaps-Protokoll und die Google-Suche akzeptieren auch Feeds und URL-Listen im Klartextformat.[1][6]

- **XML-Sitemap**: Erweiterbares Format für Metadaten zu Bildern, Videos, Nachrichtenartikeln und lokalisierten Seitenversionen. Viele Content-Management-Systeme (CMS) erzeugen XML-Sitemaps automatisch oder mithilfe von Plug-ins. Auf großen Websites oder bei häufigen Änderungen kann die Pflege der XML-Zuordnungen aufwendig sein.[1][6]
- **RSS-, mRSS- und Atom-Feeds**: Sitemaps.org unterstützt RSS 2.0 und Atom 0.3 oder 1.0. Das Feld `link` wird als URL gelesen, das optionale Feld `pubDate` (RSS) oder `updated` (Atom) als Änderungsdatum.[1] Feeds führen häufig nur aktuelle URLs auf und sollten im obersten Verzeichnis liegen, das gecrawlt werden soll.[1] Google unterstützt RSS-, mRSS- und Atom-1.0-Feeds für HTML, indexierbare Textinhalte und Videometadaten. Metadaten zu Bildern und Nachrichtenartikeln erfordern XML-Erweiterungen.[6]
- **Klartext-Sitemap**: UTF-8-Textdatei mit einer vollständigen URL pro Zeile, ohne Kopf- oder Fußzeile und ohne zusätzliche Metadaten. Das Format ist auf HTML-Seiten und andere indexierbare Textseiten beschränkt.[1][6]

Content-Management-Systeme wie WordPress, Wix und Blogger erzeugen üblicherweise automatisch eine Sitemap.[5] Laut der am 10. Dezember 2025 aktualisierten Dokumentation von Google Search Central sind Sitemaps besonders hilfreich für große Websites, auf denen neue Seiten möglicherweise noch nicht intern verlinkt sind, für neue Websites mit wenigen externen Links sowie für Websites mit vielen Videos, Bildern oder Google-News-Inhalten.[5] Kleine Websites mit etwa 500 Seiten oder weniger, deren Seiten von der Startseite aus über interne Links vollständig erreichbar sind und die nur wenige Medien- oder Nachrichtenseiten haben, benötigen möglicherweise keine Sitemap.[5]

## XML-Format und Elemente von Sitemaps

Version 0.9 des Sitemaps-Protokolls definiert ein UTF-8-kodiertes XML-Dokumentformat mit dem Namensraum `http://www.sitemaps.org/schemas/sitemap/0.9`.[1] Zur Validierung stehen zwei offizielle XML-Schemadateien zur Verfügung: `http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd` für Sitemap-Dateien und `http://www.sitemaps.org/schemas/sitemap/0.9/siteindex.xsd` für Sitemap-Indexdateien.[2]

Für alle XML-Werte einschließlich der URLs gelten RFC 3986 (URIs), RFC 3987 (IRIs) und der XML-Standard. Nicht-ASCII-Zeichen in URLs werden per Prozentkodierung dargestellt. Für fünf reservierte Zeichen sind XML-Entitätsreferenzen zu verwenden: kaufmännisches Und (`&` als `&amp;`), einfaches Anführungszeichen (`'` als `&apos;`), doppeltes Anführungszeichen (`"` als `&quot;`), Größer-als-Zeichen (`>` als `&gt;`) und Kleiner-als-Zeichen (`<` als `&lt;`).[1][2] Stand 23. November 2026 definiert das Sitemaps-Protokoll 0.9 sechs grundlegende Elemente für eine Sitemap-Datei.[1]

| Element | Pflichtangabe | Werte und Funktion |
| --- | --- | --- |
| `urlset` | Ja | Wurzelelement, das den Dateiinhalt umschließt und den XML-Namensraum der Protokollversion 0.9 deklariert.[1] |
| `url` | Ja | Übergeordnetes Element für jeden URL-Eintrag. Alle übrigen Tags sind seine Kindelemente.[1] |
| `loc` | Ja | Vollständige Seiten-URL mit vorangestelltem Protokoll (etwa `http` oder `https`) und weniger als 2.048 Zeichen. Falls der Server es verlangt, endet die URL mit einem Schrägstrich.[1][2] |
| `lastmod` | Nein | Datum der letzten Änderung der Seite im Format W3C Datetime (`YYYY-MM-DD` oder vollständiges Datum mit Uhrzeit und Zeitzone nach ISO 8601). Das Änderungsdatum ist unabhängig vom Erstellungszeitpunkt der Sitemap und von HTTP-Headern `If-Modified-Since` (304).[1][2] |
| `changefreq` | Nein | Grobe Schätzung, wie oft sich die Seite voraussichtlich ändert. Zulässige Werte sind `always` (bei jedem Zugriff veränderte Dokumente), `hourly`, `daily`, `weekly`, `monthly`, `yearly` und `never` (archivierte URLs).[1] |
| `priority` | Nein | Relative Bedeutung der URL im Vergleich zu anderen URLs derselben Website. Der Wertebereich reicht von `0.0` bis `1.0`, der Standardwert ist `0.5`.[1] |

Die Spezifikation und die Dokumentation der Google-Suche legen weitere Regeln für die aufgeführten URLs fest. Die Einträge müssen vollständige, absolute URLs sein. Relative Pfade wie `/mypage.html` sind ungültig. Google versucht, die URLs exakt in der angegebenen Form zu crawlen.[2][6] Sind sowohl HTTP- als auch HTTPS-URLs vorhanden, sollten Websitebetreiber nur eine Protokollvariante aufführen. Sie sollten außerdem Sitzungs-IDs entfernen, um unvollständiges und redundantes Crawling zu vermeiden, und bei Seiten mit Frames sowohl die URLs der Framesets als auch die URLs der Frame-Inhalte aufnehmen.[2] Die Reihenfolge der URLs in einer Sitemap hat keinen Einfluss darauf, wie Suchmaschinen sie verarbeiten.[2] Google weist darauf hin, dass Sitemaps die Wahl der kanonischen URL beeinflussen können. Bei getrennten Desktop- und Mobil-URLs empfiehlt Google, entweder eine einzige Version aufzuführen oder beide Versionen mit entsprechenden Angaben zu versehen.[6]

## Sitemap-Indexdateien und Größenbeschränkungen

Stand 23. November 2026 sind bei Sitemaps im XML- oder Klartextformat pro Datei höchstens 50.000 URLs und unkomprimiert höchstens 50 MB (52.428.800 Byte) zulässig.[1][2][6] Um Bandbreite zu sparen, können Websitebetreiber Sitemap-Dateien mit gzip komprimieren. Die unkomprimierte Datei muss innerhalb der Grenze von 50 MB bleiben. Die FAQ von sitemaps.org geben gzip als Komprimierungsformat für Sitemaps vor.[1][2]

Überschreitet eine Website die Grenze von 50.000 URLs oder 50 MB, müssen die URLs auf mehrere Sitemap-Dateien verteilt werden. Diese lassen sich in einer oder mehreren Sitemap-Indexdateien zusammenfassen.[1][2][7] Eine Sitemap-Indexdatei verwendet dieselbe UTF-8-Kodierung und denselben Namensraum `http://www.sitemaps.org/schemas/sitemap/0.9` wie eine einzelne Sitemap.[1][7] Stand 23. November 2026 darf jede Sitemap-Indexdatei bis zu 50.000 Sitemaps aufführen und unkomprimiert höchstens 50 MB (52.428.800 Byte) groß sein. Die Komprimierung mit gzip wird unterstützt.[1][2][7]

Eine Sitemap-Indexdatei verwendet vier in der Protokollversion 0.9 definierte XML-Elemente.[1][7]

- `sitemapindex` (erforderlich): Wurzelelement, das alle aufgeführten Sitemap-Einträge umschließt.[1][7]
- `sitemap` (erforderlich): Übergeordnetes Element für jede einzelne Sitemap und einziger zulässiger Typ eines direkten Kindelements von `sitemapindex`.[1][7]
- `loc` (erforderlich): URL mit XML-Entitätsreferenzen für reservierte Zeichen, die den Speicherort einer Sitemap angibt. Die Sitemap kann als XML-Sitemap, RSS-Datei, Atom-Datei oder Klartextdatei vorliegen.[1][7]
- `lastmod` (optional): Zeitstempel im Format W3C Datetime, der angibt, wann die referenzierte Sitemap-Datei selbst geändert wurde. Er ist unabhängig davon, wann sich einzelne in dieser Sitemap aufgeführte Seiten geändert haben.[1][7]

Die Angabe von `lastmod` in einem Sitemap-Index ermöglicht einen inkrementellen Abruf, bei dem Crawler nur kürzlich aktualisierte Sitemaps abrufen können.[1][2] Bei Websites mit mehreren zehn Millionen URLs können Suchmaschinen Änderungen schneller erkennen, wenn häufig veränderte URLs in wenigen Sitemaps gebündelt und diese im Sitemap-Index mit `lastmod` versehen werden.[1][2] Stand 10. Dezember 2025 können Websiteinhaber in der Google Search Console bis zu 500 Sitemap-Indexdateien pro Website einreichen. Durch das Einreichen separater Sitemaps lässt sich deren Leistung in der Search Console einzeln verfolgen.[6][7]

## Speicherort, Geltungsbereich und Auffinden von Sitemap-Dateien

Der Speicherort einer Sitemap-Datei bestimmt, welche URLs darin zulässig sind.[1] Nach der Pfadpräfix-Regel des Protokolls darf eine unter `http://example.com/catalog/sitemap.xml` bereitgestellte Sitemap URLs aufführen, die mit `http://example.com/catalog/` beginnen. URLs aus benachbarten Verzeichnissen wie `http://example.com/images/` oder mit einem anderen URL-Schema wie `https://example.com/catalog/page1.php` gelten als ungültig und werden verworfen.[1] Alle URLs in einer Sitemap müssen dasselbe Protokoll, denselben Host und dieselbe Portnummer wie die Sitemap-Datei verwenden. Eine Sitemap unter `http://www.example.com/sitemap.xml` darf keine URLs von `http://subdomain.example.com` enthalten. Bei einer Sitemap unter `http://www.example.com:100/sitemap.xml` muss jede aufgeführte URL dieselbe Portnummer enthalten.[1][2]

Da sich der Geltungsbereich auf das Verzeichnis der Sitemap und dessen Unterverzeichnisse erstreckt, empfehlen sitemaps.org und Google, Sitemaps im Stammverzeichnis des Webservers abzulegen (`http://example.com/sitemap.xml`). So lässt sich die gesamte Website mit einer einzigen Sitemap-Adresse abdecken.[1][2][6] Separate Sitemaps für einzelne Verzeichnisse sind weiterhin zulässig, wenn die Sicherheitsrichtlinien einer Organisation Schreibrechte nach Verzeichnissen trennen.[1][2] Für die Google-Suche entfällt die Beschränkung auf das übergeordnete Verzeichnis, wenn die Sitemap direkt über die Google Search Console eingereicht wird.[6]

Für Sitemap-Indexdateien gelten entsprechende Regeln für Host und Verzeichnishierarchie. Referenzierte Sitemaps müssen auf demselben Host und im selben Verzeichnis wie die Sitemap-Indexdatei oder in einem tiefer liegenden Unterverzeichnis liegen.[1][7] Bei der hostübergreifenden Einreichung, bei der ein einzelner Host Sitemaps für mehrere unterschiedliche Hosts bereitstellt, muss die Inhaberschaft für jeden Zielhost nachgewiesen werden.[1][7]

Für die Benachrichtigung von Suchmaschinen nach der Veröffentlichung einer Sitemap nennen die FAQ von sitemaps.org drei Verfahren: die direkte Einreichung über Suchmaschinen-Werkzeuge, die Benachrichtigung per Ping und die Angabe der Sitemap-Adresse in [robots.txt](https://mimirwiki.com/de/wiki/robots-txt).[2] Die Spezifikation des Robots Exclusion Protocol, die die Internet Engineering Task Force (IETF) im September 2022 als RFC 9309 veröffentlichte, weist in Abschnitt 2.2 („Formal Syntax“) darauf hin, dass Entwickler von `robots.txt`-Parsern zusätzliche Zeilen wie etwa Sitemap-Angaben definieren können.[4] Im Juni 2023 kündigte Google im Google Search Central Blog an, seinen Endpunkt für Sitemap-Pings einzustellen.[10]

## Sitemap-Erweiterungen für Bilder, Nachrichten und andere Inhalte

XML-Sitemap-Dateien unterstützen Protokollerweiterungen für spezielle Inhaltstypen über zusätzliche XML-Namensräume.[1][6] Google Search Central dokumentiert Erweiterungen für Bilder, Nachrichtenartikel, Videos und [lokalisierte Seitenversionen](https://mimirwiki.com/de/wiki/hreflang). Sie können in eigenen Sitemaps verwendet oder in einer bestehenden XML-Sitemap zusammengeführt werden.[5][6][8][9]

| Erweiterung | XML-Namensraum | Erforderliche Elemente | Dokumentierte Grenzwerte |
| --- | --- | --- | --- |
| Sitemaps 0.9 (Basisprotokoll) | `http://www.sitemaps.org/schemas/sitemap/0.9` | `urlset`, `url`, `loc` (oder `sitemapindex`, `sitemap`, `loc`) | 50.000 URLs bzw. Sitemaps, unkomprimiert 50 MB[1][7] |
| Google-Bilder-Sitemaps | `http://www.google.com/schemas/sitemap-image/1.1` | `image:image`, `image:loc` | Bis zu 1.000 `image:image`-Tags pro `url`[8] |
| Google-News-Sitemaps | `http://www.google.com/schemas/sitemap-news/0.9` | `news:news`, `news:publication`, `news:name`, `news:language`, `news:publication_date` | Ein `news:news`-Tag pro `url`, bis zu 1.000 `news:news`-Tags pro Sitemap, Artikel aus den vergangenen zwei Tagen[9] |

Googles Erweiterung für Bilder-Sitemaps hilft dem Googlebot, Bilder zu finden, die ihm sonst entgehen könnten, etwa Bilder, die über JavaScript geladen werden.[8] Stand 10. Dezember 2025 kann jedes `url`-Element bis zu 1.000 `image:image`-Kindelemente enthalten, die jeweils eine URL im erforderlichen Element `image:loc` enthalten.[8] Bild-URLs dürfen auf einer anderen Domain liegen, etwa in einem [Content Delivery Network](https://mimirwiki.com/de/wiki/content-delivery-network), sofern beide Domains in der Google Search Console bestätigt sind und `robots.txt` das Crawling erlaubt.[8] Google entfernte vier zuvor dokumentierte Bild-Tags (`image:caption`, `image:geo_location`, `image:title` und `image:license`) aus der Dokumentation für Bilder-Sitemaps. Im Mai 2022 hatte das Unternehmen im Google Search Central Blog angekündigt, ausgewählte Tags für Sitemap-Erweiterungen zu entfernen.[8][10]

Googles Erweiterung für News-Sitemaps übermittelt Artikelmetadaten für Nachrichtenanbieter. Diese können eine allgemeine Sitemap erweitern oder eine eigene News-Sitemap pflegen, um sie in der Search Console separat auszuwerten.[9] Nachrichtenanbieter aktualisieren ihre bestehende News-Sitemap, sobald neue Artikel erscheinen. Google News crawlt News-Sitemaps ebenso häufig wie den Rest der Website.[9] Die Einträge sind auf Artikel beschränkt, die innerhalb der vergangenen zwei Tage veröffentlicht wurden. Danach werden ältere URLs oder deren `news:news`-Blöcke entfernt. Ist eine News-Sitemap vorübergehend leer, weist die Search Console mit einer Warnung für leere Sitemaps darauf hin. Dies hat keine Auswirkungen auf die Google-Suche.[9] Jedes `url`-Element kann ein `news:news`-Tag enthalten, und eine einzelne Sitemap kann bis zu 1.000 `news:news`-Tags aufnehmen.[9] Innerhalb von `news:publication` muss `news:name` mit dem Publikationsnamen auf `news.google.com` übereinstimmen, wobei Zusätze in Klammern entfallen. `news:language` verwendet einen zwei- oder dreibuchstabigen ISO-639-Code, mit `zh-cn` für vereinfachtes und `zh-tw` für traditionelles Chinesisch.[9] Das Tag `news:publication_date` erfasst das ursprüngliche Veröffentlichungsdatum auf der Website im Format W3C Datetime (`YYYY-MM-DD`, `YYYY-MM-DDThh:mmTZD` oder `YYYY-MM-DDThh:mm:ssTZD`).[9]

Google Search Central weist außerdem darauf hin, dass Videoeinträge in Sitemaps die Laufzeit, die Bewertung und die Altersfreigabe eines Videos angeben können. RSS-, mRSS- und Atom-1.0-Feeds können neben HTML und indexierbaren Textinhalten auch Videometadaten bereitstellen.[5][6]

## Verarbeitung von Sitemap-Metadaten und Grenzwerte bei Suchmaschinen

Suchmaschinen gehen unterschiedlich mit optionalen Sitemap-Metadaten um. Das Sitemaps-Protokoll verpflichtet Crawler weder zum Lesen noch zur Indexierung aufgeführter URLs.[1][3] In Protokollversion 0.9 sind `urlset`, `url` und `loc` Pflicht. Laut sitemaps.org hängt die Unterstützung der optionalen Elemente `lastmod`, `changefreq` und `priority` von der jeweiligen Suchmaschine ab. Die Website verweist auf die Dokumentation der jeweiligen Anbieter.[1][2]

Die Protokollspezifikation definiert `changefreq` als allgemeinen Hinweis für das Crawling.[1] Crawler können mit `hourly` gekennzeichnete Seiten seltener als einmal pro Stunde und mit `yearly` gekennzeichnete Seiten häufiger als einmal pro Jahr besuchen. Mit `never` gekennzeichnete URLs können sie regelmäßig auf unerwartete Änderungen prüfen.[1] `priority` gibt die relative Bedeutung von URLs innerhalb einer einzelnen Website auf einer Skala von `0.0` bis `1.0` an (Standardwert `0.5`). Das Element dient keinem Vergleich zwischen Seiten verschiedener Domains. Hohe Werte für sämtliche URLs ergeben keine relative Abstufung. Laut Spezifikation und FAQ ist kein Einfluss von `priority` auf die Reihenfolge der Suchergebnisse zu erwarten.[1][2]

Laut Protokoll ist `lastmod` unabhängig von den HTTP-Serverheadern `If-Modified-Since` (304). Suchmaschinen können beide Signale miteinander kombinieren oder unterschiedlich auswerten.[1] Laut den FAQ von sitemaps.org helfen genaue Änderungszeitstempel für statische Dateien oder aus Daten abgeleitete Schätzwerte für dynamische Seiten den Crawlern, unveränderte URLs zu überspringen. Dadurch sinken der Bandbreitenbedarf und die CPU-Last des Servers.[2] Laut der am 10. Dezember 2025 aktualisierten Dokumentation von Google Search Central kann `lastmod` in Sitemap-Indexdateien Google helfen, das Crawling von Sitemaps zu planen.[7]

Google gibt an, XML-Sitemaps, RSS-, mRSS- und Atom-1.0-Feeds sowie Klartext-Sitemaps gleich zu behandeln, was die Formatpräferenz betrifft.[6] Google nutzt Sitemaps als Hilfe beim Auffinden von URLs und als Signal, das die Wahl der kanonischen URL beeinflussen kann. Die Aufnahme einer URL in eine Sitemap garantiert laut Google weder Crawling noch Indexierung.[5][6] Sitemaps werden neben [robots.txt](https://mimirwiki.com/de/wiki/robots-txt) verwendet. Diese Datei teilt gemäß RFC 9309 mit, auf welche Inhalte Crawler zugreifen dürfen. Der Zugriff auf in Sitemaps aufgeführte Inhalte muss durch `robots.txt` erlaubt sein.[4][8] Nach den Nutzungsbedingungen von Sitemaps.org behalten sich Google, Yahoo und Microsoft jeweils das Recht vor, das Protokoll nur teilweise zu verwenden oder seine Unterstützung in einem beliebigen Dienst einzustellen.[3]

## Häufig gestellte Fragen

### Was ist eine Sitemap?

Eine Sitemap ist eine maschinenlesbare Datei, in der eine Website Seiten, Videos, Bilder und sonstige Dateien aufführt, die für das Crawling verfügbar sind. Sie kann auch Metadaten wie das Datum der letzten Änderung und alternative Sprachversionen enthalten. Suchmaschinen lesen Sitemaps, um URLs effizienter zu entdecken und zu crawlen. [1][5]

### Wie viele URLs darf eine Sitemap enthalten und wie groß darf die Datei sein?

Stand 23. November 2026 darf eine XML- oder Klartext-Sitemap bis zu 50.000 URLs enthalten und unkomprimiert höchstens 50 MB (52.428.800 Byte) groß sein. Eine Sitemap-Indexdatei darf bei derselben unkomprimierten Höchstgröße bis zu 50.000 Sitemaps referenzieren. Die Dateien können mit gzip komprimiert werden. [1][2][6][7]

### Welche XML-Elemente sind in einer Sitemap und einer Sitemap-Indexdatei erforderlich?

Eine XML-Sitemap benötigt das Wurzelelement urlset, das den Namensraum der Version 0.9 deklariert, für jeden Eintrag ein übergeordnetes Element url und das Kindelement loc mit der vollständigen URL. Eine Sitemap-Indexdatei benötigt die Elemente sitemapindex, sitemap und loc. Das Kindelement lastmod ist optional. [1][7]

### Ändert das Tag priority die Reihenfolge der Suchergebnisse?

Laut Sitemaps-Protokoll und FAQ gibt priority die Bedeutung einer URL im Verhältnis zu anderen URLs derselben Website auf einer Skala von 0.0 bis 1.0 an (Standardwert 0.5). Das Tag dient keinem Vergleich von Seiten verschiedener Websites und dürfte die Reihenfolge der Suchergebnisse nicht beeinflussen. [1][2]

### Wie finden Suchmaschinen eine Sitemap-Datei?

Die FAQ von sitemaps.org beschreiben die direkte Einreichung bei Suchmaschinen, die Benachrichtigung per Ping und die Angabe der Sitemap-Adresse in robots.txt. RFC 9309 weist darauf hin, dass Parser für robots.txt Zeilen mit Sitemap-Angaben unterstützen können. Im Juni 2023 kündigte Google im Google Search Central Blog an, seinen Endpunkt für Sitemap-Pings einzustellen. Die Google Search Console steht weiterhin für die direkte Einreichung zur Verfügung. [2][4][6][10]

### Braucht jede Website eine Sitemap?

Laut der am 10. Dezember 2025 aktualisierten Dokumentation von Google Search Central sind Sitemaps für große Websites, neue Websites mit wenigen externen Links sowie Websites mit umfangreichen Video-, Bild- oder Nachrichteninhalten hilfreich. Kleine Websites mit etwa 500 Seiten oder weniger, deren Seiten umfassend intern verlinkt sind und die keine umfangreichen Medien- oder Nachrichtenbereiche haben, benötigen möglicherweise keine Sitemap. [5]

## Zitierfähige Sätze

- Sitemaps.org wird von Google, Inc., Yahoo, Inc. und Microsoft Corporation unterstützt. Die Protokollspezifikation steht unter der Lizenz Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen (Version 2.5). [3]
- Stand 23. November 2026 verlangt das Sitemaps-Protokoll 0.9 die Kodierung UTF-8, den XML-Namensraum http://www.sitemaps.org/schemas/sitemap/0.9 sowie die Elemente urlset, url und loc. Der Wert von loc muss kürzer als 2.048 Zeichen sein. [1]
- Stand 23. November 2026 darf eine einzelne Sitemap-Datei höchstens 50.000 URLs enthalten und unkomprimiert höchstens 50 MB (52.428.800 Byte) groß sein. Eine Sitemap-Indexdatei darf bei derselben unkomprimierten Höchstgröße höchstens 50.000 Sitemaps aufführen. [1][2]
- Das Sitemaps-Protokoll 0.9 stellt mit sitemap.xsd und siteindex.xsd XML-Schemata zur Validierung bereit und unterstützt RSS 2.0, Atom 0.3 oder 1.0 sowie UTF-8-Klartextdateien als alternative Formate. [1][2]
- RFC 9309, im September 2022 von der IETF veröffentlicht, weist in der formalen ABNF-Syntax für robots.txt darauf hin, dass Parser-Entwickler zusätzliche Zeilen wie etwa Sitemap-Angaben definieren können. [4]
- Stand 10. Dezember 2025 erlaubt die Google Search Console bis zu 500 Sitemap-Indexdateien pro Website. Bei der Einreichung über die Search Console entfällt für die Sitemap die standardmäßige Beschränkung auf das übergeordnete Verzeichnis. [6][7]
- Stand 10. Dezember 2025 erlaubt Googles Erweiterung für Bilder-Sitemaps (http://www.google.com/schemas/sitemap-image/1.1) bis zu 1.000 image:image-Tags pro url-Element. Google hat image:caption, image:geo_location, image:title und image:license aus seiner Dokumentation entfernt. [8]
- Googles Erweiterung für News-Sitemaps (http://www.google.com/schemas/sitemap-news/0.9) erlaubt bis zu 1.000 news:news-Einträge pro Sitemap und beschränkt die Einträge auf Artikel, die innerhalb der vergangenen zwei Tage veröffentlicht wurden. [9]

## Zeitleiste

- 2008-02-27: Sitemaps.org aktualisiert seine Nutzungsbedingungen, nennt darin Google, Inc., Yahoo, Inc. und Microsoft Corporation als Sponsoren und legt für die Spezifikation die Lizenz Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 2.5 fest. [3]
- 2016-11-21: Sitemaps.org aktualisiert seine FAQ und dokumentiert die Grenzwerte von 50 MB (52.428.800 Byte) und 50.000 URLs sowie die XML-Schemata sitemap.xsd und siteindex.xsd. [2]
- 2022-05: Google kündigt im Google Search Central Blog an, ausgewählte Tags für Sitemap-Erweiterungen zu entfernen. [8][10]
- 2022-09: Die IETF veröffentlicht RFC 9309 (Robots Exclusion Protocol) und weist in dessen formaler ABNF-Syntax darauf hin, dass Parser für robots.txt zusätzliche Zeilen wie etwa Sitemap-Angaben definieren können. [4]
- 2023-06: Google kündigt im Google Search Central Blog an, seinen Endpunkt für Sitemap-Pings einzustellen. [10]
- 2025-12-10: Google Search Central aktualisiert den Überblick über Sitemaps und die Dokumentation zu Sitemap-Indexdateien und Bilder-Sitemaps. [5][7][8]

## Quellen

1. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (geprüft 2026-11-23; tier 3: official site)
2. sitemaps.org - FAQ. sitemaps.org. veröffentlicht 2016-11-21. https://www.sitemaps.org/faq.html (geprüft 2026-11-23; tier 3: official site)
3. sitemaps.org - Terms of service. sitemaps.org. veröffentlicht 2008-02-27. https://www.sitemaps.org/terms.html (geprüft 2026-11-23; tier 3: official site)
4. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (geprüft 2026-11-23; tier 1: government or public registry)
5. What Is a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. veröffentlicht 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview (geprüft 2026-11-23; tier 3: official site)
6. Build and Submit a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap (geprüft 2026-11-23; tier 3: official site)
7. Manage Your Sitemaps With Sitemap Index Files | Google Search Central | Documentation | Google for Developers. Google Search Central. veröffentlicht 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps (geprüft 2026-11-23; tier 3: official site)
8. Image Sitemaps | Google Search Central | Documentation | Google for Developers. Google Search Central. veröffentlicht 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps (geprüft 2026-11-23; tier 3: official site)
9. Create a News Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap (geprüft 2026-11-23; tier 3: official site)
10. Sitemaps ping endpoint is going away | Google Search Central Blog | Google for Developers. Google Search Central Blog. veröffentlicht 2023-06. https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Sitemaps." Version dc56a935, 2026-11-23. https://mimirwiki.com/de/wiki/sitemaps

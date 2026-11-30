---
title: "Well-Known URIs"
subtitle: "IETF-Standard zur Reservierung des Pfadpräfixes /.well-known/ für ursprungsweite Metadaten und Dienstermittlung"
canonical_url: https://mimirwiki.com/de/wiki/well-known-uri
language: de
page_class: anchor
revision_sha256: bb589a25cb450a029a31c025d414da3790e507ecb88b51bfd30652e4a810d65b
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/well-known-uri.md
  txt: https://mimirwiki.com/de/wiki/well-known-uri.txt
  json: https://mimirwiki.com/de/wiki/well-known-uri.json
  jsonld: https://mimirwiki.com/de/wiki/well-known-uri.jsonld
translations:
  en: https://mimirwiki.com/wiki/well-known-uri
  ko: https://mimirwiki.com/ko/wiki/well-known-uri
  ja: https://mimirwiki.com/ja/wiki/well-known-uri
  zh: https://mimirwiki.com/zh/wiki/well-known-uri
  es: https://mimirwiki.com/es/wiki/well-known-uri
  fr: https://mimirwiki.com/fr/wiki/well-known-uri
  pt: https://mimirwiki.com/pt/wiki/well-known-uri
  ru: https://mimirwiki.com/ru/wiki/well-known-uri
  it: https://mimirwiki.com/it/wiki/well-known-uri
  hi: https://mimirwiki.com/hi/wiki/well-known-uri
  ar: https://mimirwiki.com/ar/wiki/well-known-uri
---

# Well-Known URIs

> Well-Known URIs sind Uniform Resource Identifiers, deren Pfad mit /.well-known/ beginnt und die ursprungsweite Metadaten und Dienstermittlung ermöglichen. Sie sind in IETF RFC 8615 (Mai 2019) spezifiziert, die RFC 5785 ersetzt, und gelten für HTTP, HTTPS, WS und WSS. Die IANA führt das Register unter der Richtlinie Specification Required, unter anderem für security.txt, acme-challenge und openid-configuration.

Well-Known URIs sind Uniform Resource Identifiers, deren Pfadkomponente mit dem reservierten Präfix /.well-known/ beginnt, auf URI-Schemata, die solche Orte ausdrücklich unterstützen, darunter HTTP, HTTPS, WS und WSS. Die Internet Engineering Task Force (IETF) veröffentlichte die Spezifikation im Mai 2019 als RFC 8615. Sie ersetzt RFC 5785 (April 2010) und standardisiert einen vorhersagbaren Ort für ursprungsweite Metadaten und die Erkennung von Protokollen, wobei Pfadkollisionen vermieden werden. Die Internet Assigned Numbers Authority (IANA) pflegt das Register der Well-Known URIs unter der Richtlinie Specification Required mit Prüfung durch einen Designated Expert. Es enthält permanente und provisorische Suffixe wie security.txt, acme-challenge, oauth-authorization-server, oauth-protected-resource und openid-configuration. Well-Known URIs gelten nur an der obersten Ebene der Pfadhierarchie eines Ursprungs. Einzelne Anwendungen legen ihr eigenes Metadatenformat, ihre Medientypen und ihren Geltungsbereich fest.

**Auch bekannt als:** /.well-known/, Well-Known Uniform Resource Identifiers, RFC 8615, RFC 5785, .well-known

## Wichtige Fakten

- **Aktuelle Spezifikation:** RFC 8615 (Mai 2019, Standards Track) (Stand 2026-11-23) [1]
- **Reserviertes Pfadpräfix:** /.well-known/ an der Wurzel des Ursprungs [1]
- **Vorherige Spezifikation:** RFC 5785 (April 2010, durch RFC 8615 ersetzt) [2]
- **Register:** IANA Well-Known URIs (angelegt 2010-01-20, aktualisiert 2026-10-26) (Stand 2026-11-23) [3]
- **Registrierungsrichtlinie:** Specification Required mit Prüfung durch Designated Expert (RFC 8126) [1]

## Grunddaten

- **Typ:** Internetstandard für ein reserviertes URI-Pfadpräfix [1]
- **Pfadpräfix:** /.well-known/ [1]
- **Aktuelle Spezifikation:** RFC 8615 (Mai 2019, Standards Track) (Stand 2026-11-23) [1]
- **Autor (RFC 8615):** Mark Nottingham [1]
- **Ersetzt:** RFC 5785 (April 2010, Mark Nottingham und E. Hammer-Lahav) [2]
- **Aktualisiert:** RFC 7230 und RFC 7595 [1]
- **Unterstützte URI-Schemata:** http, https, ws, wss und weitere Schemata, die Well-Known URIs ausdrücklich unterstützen [1]
- **Register:** IANA Well-Known URIs (iana.org/assignments/well-known-uris) [3]
- **Registerstatus:** Angelegt 2010-01-20; zuletzt aktualisiert 2026-10-26 (Stand 2026-11-23) [3]
- **Registrierungsrichtlinie:** Specification Required [3]
- **Designated Expert:** Mark Nottingham (Stand 2026-11-23) [3]
- **Suffix-Syntax:** RFC 3986 segment-nz (ohne Zeichen /) [1]

## Was Well-Known URIs sind

Well-Known URIs sind Uniform Resource Identifiers, deren Pfadkomponente mit `/.well-known/` beginnt, auf URI-Schemata, die well-known-Orte ausdrücklich unterstützen.[1] Die Internet Engineering Task Force (IETF) veröffentlichte die aktuelle Spezifikation im Standards-Track-Status, RFC 8615, im Mai 2019. Autor ist Mark Nottingham.[1] RFC 8615 ersetzt RFC 5785, den Mark Nottingham und E. Hammer-Lahav im April 2010 veröffentlichten, um das Pfadpräfix `/.well-known/` und das Register der Internet Assigned Numbers Authority (IANA) einzuführen.[1][2] RFC 8615 aktualisiert außerdem RFC 7230, um das Präfix in `http`- und `https`-URIs zu reservieren, und aktualisiert RFC 7595, sodass das IANA-Register der URI-Schemata erfasst, welche Schemata Well-Known URIs unterstützen.[1]

Webanwendungen benötigen häufig standortweite Metadaten über einen Ursprung, bevor sie eine Anfrage stellen, etwa beim [Robots-Exclusion-Protokoll](https://mimirwiki.com/de/wiki/robots-txt) und der Platform for Privacy Preferences (P3P).[1][2] Ressourcenbezogene Mechanismen wie HTTP-Header-Felder oder WebDAV PROPFIND können in diesen Szenarien zu wahrnehmbarer Latenz oder Schwierigkeiten bei der Bereitstellung führen.[1][2] HTTP dient außerdem als Grundlage für Nicht-Web-Protokolle, die Ressourcen auf einem Host finden müssen.[1] Beliebige feste Pfade an der Wurzel einer Website zu vergeben, birgt die Gefahr von Kollisionen mit anderen Protokollorten und mit Ressourcen des Ursprungs und greift zugleich in dessen Kontrolle über den eigenen URI-Raum ein.[1]

Das Reservieren des einzelnen Präfixes `/.well-known/` isoliert protokolldefinierte Erkennungsorte und verlangt, dass Spezifikationen Suffixe über die IANA registrieren, um Namenskonflikte zu vermeiden.[1][2] Neben `http` und `https` reserviert RFC 8615 `/.well-known/` auch für WebSocket-URIs (`ws`) und Secure-WebSocket-URIs (`wss`), aktualisiert durch RFC 8307. Anderen URI-Schemata erlaubt sie, Well-Known URIs zu übernehmen, wenn ihre Schemadefinitionen dies ausdrücklich vorsehen.[1] RFC 5785 hielt fest, dass Well-Known URIs geschaffen wurden, um standortweite Richtlinien und Metadaten offenzulegen, direkt oder durch Verweise auf andere URIs, wenn mehrere Roundtrips oder ressourcenbezogene Prüfungen unpraktisch sind. Allgemeiner Informationsabruf und große URI-Namensräume lagen außerhalb ihres vorgesehenen Anwendungsbereichs.[2]

## Syntax und Geltungsregeln für Well-Known URIs

Well-Known URIs folgen einer strengen Syntax und strukturellen Vorgaben, die in RFC 8615 definiert sind.[1] Für eine Anwendung, die das Suffix `example` auf `http://www.example.com/` registriert, lautet der zugehörige Well-Known URI `http://www.example.com/.well-known/example`.[1] Jedes registrierte Suffix muss der Produktion `segment-nz` aus RFC 3986 entsprechen, die das Zeichen `/` innerhalb des registrierten Namens ausschließt.[1] RFC 8615 rät Anwendungen, präzise Namen zu wählen, und davon ab, generische Begriffe zu registrieren. Als bevorzugte Beispiele nennt sie `example-metadata` oder `example.com-metadata` statt `metadata`.[1]

Eine Registrierung muss auf eine Spezifikation verweisen, die Format, zugehörige Medientypen und anwendbare URI-Schemata für die Ressource definiert, die beim Dereferenzieren des URI abgerufen wird.[1] Lässt eine Registrierung URI-Schemata ungenannt, werden `http` und `https` angenommen.[1] Anwendungen verwenden den Standardport des Schemas, sofern die Spezifikation nicht ausdrücklich einen anderen Port vorsieht.[1] Registrierungen können außerdem Syntax für zusätzliche Pfadkomponenten, Abfragezeichenketten, Fragmentbezeichner oder protokollspezifisches Verhalten definieren, etwa die Behandlung von HTTP-Methoden.[1]

RFC 8615 lässt Format und Medientyp des Basispfads `/.well-known/` undefiniert. Clients sollten nicht erwarten, dass an diesem Ort eine Ressource existiert.[1] Well-Known URIs sind strikt an der Wurzel der Pfadhierarchie eines URI verankert. Ein am Root beginnender Pfad wie `/.well-known/example` qualifiziert sich als Well-Known URI, ein verschachtelter Pfad wie `/foo/.well-known/example` dagegen nicht.[1] RFC 8615 überlässt sowohl die Bestimmung des Hostnamens als auch den Umfang der aus einem Well-Known URI abgerufenen Metadaten der jeweiligen Anwendungsspezifikation.[1]

## Das IANA-Register der Well-Known URIs und die Registrierungsrichtlinie

Well-Known URIs müssen im IANA-Register der Well-Known URIs eingetragen werden, bevor Anwendungen neue Suffixe unter `/.well-known/` prägen.[1] Das Register wurde durch RFC 5785 eingeführt und am 2010-01-20 angelegt. Es wird von der IANA gepflegt, die im Auftrag der ICANN die Namensräume der IETF-Protokollparameter koordiniert, um widersprüchliche Zuweisungen zu verhindern und die Interoperabilität zu sichern.[2][3][8] Stand 2026-11-23 vermerkt die Registerseite als letzte Aktualisierung den 2026-10-26, nennt Mark Nottingham als Designated Expert und stellt Downloads in den Formaten XML, HTML, TXT und CSV bereit.[3]

Nach RFC 8615 folgen Registrierungen der in RFC 8126 definierten Richtlinie Specification Required (BCP 26, Juni 2017, die RFC 5226 ersetzte). Sie erfordern eine Genehmigung auf Empfehlung eines oder mehrerer Designated Experts.[1][3][8] Anträge werden über die IANA-Registrierungsoberfläche oder per E-Mail an die Mailingliste `wellknown-uri-review@ietf.org` eingereicht.[1][3] Als RFC 5785 den Prüfablauf ursprünglich festlegte, sah er für Designated Experts ein Prüfziel von 14 Tagen vor. Ungelöste Anträge durften nach 21 Tagen an die Internet Engineering Steering Group (IESG) unter `iesg@iesg.org` eskaliert werden.[2]

RFC 8615 verlangt, dass jeder Registrierungsantrag vier Pflichtfelder sowie optionale verwandte Angaben enthält:[1]

- **URI-Suffix**: der Name relativ zu `/.well-known/`
- **Change Controller**: `IETF` für RFCs im Standards Track, sonst die verantwortliche Stelle der jeweiligen Spezifikation
- **Spezifikationsdokument(e)**: ein Verweis, vorzugsweise mit abrufbarer URI, auf die definierende Spezifikation
- **Status**: entweder `permanent` oder `provisional`
- **Verwandte Informationen** (optional): Verweise auf weitere Dokumente

RFC 8615 ergänzte die ursprünglich in RFC 5785 definierte Vorlage mit vier Feldern um die Unterscheidung des Status.[1][2] Werte, die von Standards-Track-RFCs und anderen offenen Standards definiert werden (nach RFC 2026, Abschnitt 7.1.1), erhalten den Status `permanent`. Experten können anderen Werten, die nachweislich in Gebrauch sind, ebenfalls den Status `permanent` gewähren, nachdem sie die für das URI-Schema zuständige Community konsultiert haben, typischerweise auf der einschlägigen Arbeitsgruppen-Mailingliste oder unter `art@ietf.org`.[1] Andere Einträge erhalten den Status `provisional`. Experten können ihn später zu `permanent` heraufstufen, wenn er breit übernommen wird, oder ihn nach Rücksprache mit der Community entfernen, wenn er ungenutzt bleibt.[1] Experten oder andere Dritte dürfen zudem weit verbreitete, nicht registrierte Suffixe registrieren, sofern eine Referenzspezifikation existiert.[1] Seit 2026-10-26 markiert die IANA-Registertabelle ausgemusterte Einträge als `deprecated` (etwa `privacy-sandbox-attestations.json`, `related-website-set.json` und `tpcd`) oder als `obsoleted` (etwa `http-opportunistic` und `mud`).[3]

## Bekannte registrierte Suffixe für Well-Known URIs

Well-Known URIs unterstützen Sicherheitsmeldungen, automatisierte Zertifikatsausstellung, Identitäts- und Autorisierungsmetadaten sowie Protokollerkennung in Standardisierungsgremien wie IETF, W3C, OpenID Foundation, OASIS und ETSI.[3] Fünf permanente Suffixe im IANA-Register decken Sicherheitsmeldungen, Zertifikatsautomatisierung sowie Identitäts- und Autorisierungserkennung ab:[3]

| URI-Suffix | Definierende Spezifikation | Status | Change Controller | Registrierungsdatum |
| --- | --- | --- | --- | --- |
| `openid-configuration` | OpenID Connect Discovery 1.0 | permanent | OpenID Foundation Artifact Binding Working Group | 2013-08-27 |
| `acme-challenge` | RFC 8555, Abschnitt 8.3 | permanent | IETF | 2016-08-18 |
| `oauth-authorization-server` | RFC 8414, Abschnitt 3 | permanent | IESG | 2018-03-27 |
| `security.txt` | RFC 9116 | permanent | IETF | 2021-07-13 |
| `oauth-protected-resource` | RFC 9728, Abschnitt 3 | permanent | IETF | 2024-10-22 |

`security.txt` wurde in RFC 9116 (Informational, April 2022) von E. Foudil und Y. Shafranovich spezifiziert. Es definiert eine maschinenlesbare Klartextdatei, in der Organisationen ihre Praxis zur Offenlegung von Schwachstellen und Meldekanäle für Sicherheitsforscher veröffentlichen.[4] Das Format verwendet zeilenbasierte Schlüssel-Wert-Felder (darunter `Contact`, `Expires`, `Encryption`, `Canonical`, `Policy`, `Acknowledgments`, `Preferred-Languages` und `Hiring`), unterstützt `#`-Kommentare und empfiehlt OpenPGP-Klartextsignaturen (RFC 4880) zusammen mit dem Feld `Canonical`, um den Speicherort der Datei zu authentifizieren.[4]

`acme-challenge` ist unter RFC 8555 (Standards Track, März 2019) registriert und unterstützt die HTTP-Challenge des Automatic Certificate Management Environment (ACME)-Protokolls.[3][5] ACME automatisiert die Verifizierung der Domänenkontrolle für X.509-Zertifikate mit Domain Validation (DV) sowie die Ausstellung und den Widerruf von Zertifikaten zwischen Zertifizierungsstellen und Antragstellern. Dabei ersetzt es ad hoc durchgeführte manuelle Prüfschritte.[5]

Drei verwandte Suffixe dienen der Erkennung für [OAuth](https://mimirwiki.com/de/wiki/oauth) 2.0 und OpenID Connect. `openid-configuration` wird durch OpenID Connect Discovery 1.0 definiert (im Februar 2014 finalisiert, Errata-Set 2 am 2023-12-15 veröffentlicht). Es stellt ein JSON-Dokument mit der Konfiguration eines OpenID Providers und den OAuth-2.0-Endpunkten bereit und folgt optional der Issuer-Erkennung über WebFinger (RFC 7033).[3][9] `oauth-authorization-server` ist in RFC 8414 (Standards Track, Juni 2018) spezifiziert. Es verallgemeinert dieses JSON-Metadatenformat für OAuth-2.0-Autorisierungsserver und enthält Felder wie `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `scopes_supported` und `response_types_supported`, entweder über HTTPS oder innerhalb eines signierten JSON Web Token (JWT).[3][6] `oauth-protected-resource` ist in RFC 9728 (Standards Track, April 2025) spezifiziert. Es stellt ein paralleles JSON-Metadatendokument für geschützte OAuth-2.0-Ressourcen bereit (mit `resource`, `authorization_servers`, `jwks_uri`, `scopes_supported` und `bearer_methods_supported`), das deterministisch aus jedem Ressourcenbezeichner abgeleitet wird. Ressourcenserver können Metadaten-URLs über den Header `WWW-Authenticate` mitteilen.[3][7]

Stand 2026-10-26 enthält das IANA-Register außerdem permanente Einträge wie `webfinger` (RFC 7033), `caldav` und `carddav` (RFC 6764), `host-meta` und `host-meta.json` (RFC 6415), `assetlinks.json` (Google Inc.), `pki-validation` (CA/Browser Forum), `mta-sts.txt` (RFC 8461), `jmap` (RFC 8620), `sbom` (RFC 9472), `api-catalog` (RFC 9727), `agent-card.json` (Linux Foundation) und `webauthn` (W3C). Daneben stehen provisorische Einträge wie `gpc.json`, `change-password`, `did.json` und `tdmrep.json`.[3]

## Sicherheitsaspekte von Well-Known URIs

Well-Known URIs bringen sowohl für Protokollentwickler als auch für Serverbetreiber Sicherheitsaspekte mit sich, weil Ressourcen unter `/.well-known/` faktisch einen gesamten Ursprung repräsentieren.[1] RFC 8615 benennt allgemeine Bedrohungen, darunter die Offenlegung sensibler Daten, Denial-of-Service-Angriffe, Fehler bei der Server- und Client-Authentifizierung, DNS-Rebinding-Angriffe sowie Szenarien, in denen eingeschränkter Serverzugriff einem Angreifer erlaubt, die Auslieferung von Well-Known URIs zu verändern.[1] Serverbetreiber müssen Schreibzugriffe auf Well-Known-Orte sowohl über die Serverkonfiguration als auch über Dateisystemrechte beschränken, besonders auf gemeinsam genutzten Ursprüngen, auf denen mehrere Stellen angesiedelt sind.[1] RFC 8615 weist außerdem darauf hin, dass Betriebssysteme, die mit einem Punkt beginnende Verzeichnisse ausblenden, unbefugte Änderungen innerhalb eines `.well-known`-Verzeichnisses vor Administratoren verbergen können.[1]

Bei `http`- und `https`-URIs sind Well-Known-Ressourcen für Webbrowser zugänglich. Sie teilen sich mit Cookies (RFC 6265), Web Storage und Skripten, die aus anderen Pfaden desselben Ursprungs geladen werden, die Sicherheitsgrenze des Ursprungs.[1] Ein Angreifer, der an anderer Stelle des Ursprungs eine Cross-Site-Scripting-(XSS-)Schwachstelle ausnutzt, kann beliebige Anfragen an Well-Known-Ressourcen stellen.[1] RFC 8615 nennt Gegenmaßnahmen und Praktiken für browserzugängliche Well-Known-Endpunkte:[1]

- Verschlüsselung sensibler Informationen und Verzicht auf Komprimierung bei sensiblen Werten wie Authentifizierungstoken oder Passwörtern, um browserbasierte Kompressionsangriffe zu verhindern
- Verwendung flexibler Bezeichner wie Cookie-Namen, um Kollisionen mit anderen Anwendungen desselben Ursprungs zu vermeiden, sowie Setzen der Cookie-Attribute `HttpOnly` und `Path`
- Senden von `X-Content-Type-Options: nosniff`, Durchsetzung eines anwendungsspezifischen `Content-Type`-Medientyps sowie Einsatz der Header `Content-Security-Policy` und `Referrer-Policy`

Anwendungsspezifikationen müssen sowohl die Erkennungsregeln als auch den Umfang der Metadaten ausdrücklich festlegen, um Verwechslungen über Ursprungsgrenzen hinweg zu vermeiden.[1] RFC 8615 warnt, dass die Anwendung von Metadaten aus `https://example.com/.well-known/example` auf einen anderen Host oder Port, etwa `https://department.example.com`, `https://www.example.com` oder `https://www.example.com:8000`, eine administrative Beziehung voraussetzt, die möglicherweise nicht besteht, und einem Angreifer Kontrolle verschaffen kann.[1] Ebenso kann die Nutzung eines Well-Known-HTTPS-URI auf einem Hostnamen zur Einrichtung eines separaten Dienstes wie E-Mail große Mengen unerwünschter HTTP-Anfragen an Webserver erzeugen, die diesen URI nicht implementieren. Das ähnelt einem Denial-of-Service-Angriff.[1]

## Beschränkung auf die Ursprungswurzel und llms.txt

Well-Known URIs sind unter RFC 8615 strikt an die Wurzel der Pfadhierarchie eines Ursprungs gebunden. Verschachtelte Pfade wie `/foo/.well-known/example` gelten daher nicht als Well-Known URIs.[1] Diese Beschränkung auf den Ursprung entspricht standortweiten Erkennungsdateien wie `/robots.txt` und `/sitemap.xml` (siehe [Sitemaps](https://mimirwiki.com/de/wiki/sitemaps)). Sie schafft jedoch praktische Einschränkungen für Konventionen, die Metadaten pro Verzeichnis oder die Veröffentlichung auf gemeinsam genutzten Hosts benötigen.[1][10]

Der Vorschlag [llms.txt](https://mimirwiki.com/de/wiki/llms-txt) wurde am 2024-09-03 von Jeremy Howard veröffentlicht und am 2026-08-10 als Version 2 überarbeitet. Er veranschaulicht diesen architektonischen Zielkonflikt.[10] llms.txt sieht vor, eine Markdown-Übersichtsdatei namens `llms.txt` an der Wurzel der Website (`/llms.txt`) oder an einem beliebigen Unterpfad (etwa `/docs/llms.txt`) abzulegen. Jede Datei deckt die URLs in ihrem eigenen Verzeichnis ab, und Agenten wenden bei mehreren Dateien die jeweils spezifischste an.[10] Für die programmatische Erkennung empfiehlt llms.txt v2 Standard-Linkbeziehungen (`rel="alternate"` mit `type="text/markdown"` für Markdown-Versionen von Seiten und `rel="describedby"` für die zuständige `llms.txt`-Datei). Diese werden über HTML-`link`-Elemente oder HTTP-`Link`-Header übermittelt.[10]

Bei der Diskussion bestehender Standards stellt die llms.txt-Spezifikation ihr Unterpfad-Modell ausdrücklich dem Standard RFC 8615 für Well-Known URIs gegenüber.[10] Da Well-Known URIs ausschließlich an der Wurzel des Ursprungs existieren, können Autoren, die nur ein Unterverzeichnis auf einem gemeinsam genutzten Host kontrollieren (etwa eine GitHub-Pages-Projektseite), Dateien in ihrem eigenen Verzeichnis veröffentlichen. Einträge im Raum `/.well-known/` des Hosts können sie jedoch nicht hinzufügen.[10] Da `llms.txt` wie `index.html` an jedem Pfad funktioniert, kann jeder Herausgeber mit Schreibzugriff auf einen Pfad genau diesen Abschnitt einer Website beschreiben. Dieser Geltungsbereich pro Pfad lässt sich mit einem einzigen Speicherort an der Ursprungswurzel nicht ausdrücken.[10]

## Häufig gestellte Fragen

### Was sind Well-Known URIs?

Well-Known URIs sind Uniform Resource Identifiers, deren Pfad mit /.well-known/ beginnt, auf URI-Schemata, die sie ausdrücklich unterstützen, etwa HTTP, HTTPS, WS und WSS. Sie sind in IETF RFC 8615 spezifiziert und bieten einen standardisierten Ort für ursprungsweite Metadaten und Dienstermittlung, ohne mit dem URI-Raum eines Ursprungs zu kollidieren. [1]

### Worin unterscheidet sich RFC 8615 von RFC 5785?

RFC 8615 (Mai 2019) ersetzt RFC 5785 (April 2010), aktualisiert RFC 7230 für die Schemata http und https und aktualisiert RFC 7595, sodass das IANA-Register der URI-Schemata erfasst, welche Schemata Well-Known URIs unterstützen. Außerdem führt es die Registrierungsstatus permanent und provisional ein, nennt die Beschränkung auf die Pfadwurzel des Ursprungs ausdrücklich und erweitert die Sicherheitshinweise zu Browserinteraktion, Geltungsbereich und versteckten Verzeichnissen. [1][2]

### Wie werden neue Suffixe für Well-Known URIs registriert?

Anwendungen müssen neue Suffixe im IANA-Register der Well-Known URIs unter der Richtlinie Specification Required aus RFC 8126 registrieren, vorbehaltlich der Prüfung durch einen Designated Expert. Anträge werden über die IANA-Registrierungsoberfläche oder die Mailingliste wellknown-uri-review@ietf.org eingereicht. Sie müssen das URI-Suffix, den Change Controller, das definierende Spezifikationsdokument und den Status permanent oder provisional enthalten. [1][3][8]

### Welche bekannten Suffixe für Well-Known URIs sind registriert?

Zu den permanenten Suffixen im IANA-Register gehören security.txt (RFC 9116) für die Offenlegung von Schwachstellen, acme-challenge (RFC 8555) für die automatisierte Domänenvalidierung bei der Zertifikatsausstellung, oauth-authorization-server (RFC 8414) und oauth-protected-resource (RFC 9728) für OAuth-2.0-Metadaten sowie openid-configuration für OpenID Connect Discovery 1.0. [3][4][5][6][7][9]

### Kann ein Well-Known URI in einem Unterverzeichnis wie /app/.well-known/ liegen?

Nein. Nach RFC 8615 sind Well-Known URIs strikt an der Wurzel der Pfadhierarchie verankert. /.well-known/example qualifiziert sich als Well-Known URI, ein verschachtelter Pfad wie /foo/.well-known/example dagegen nicht. [1]

### Warum legt der llms.txt-Vorschlag Dateien außerhalb von /.well-known/ ab?

Die llms.txt-Spezifikation weist darauf hin, dass RFC 8615 Well-Known URIs auf die Ursprungswurzel beschränkt. Dadurch können Autoren, die nur ein Unterverzeichnis auf einem gemeinsam genutzten Host wie GitHub Pages kontrollieren, nicht unter /.well-known/ veröffentlichen. Wird llms.txt an der Wurzel oder einem beliebigen Unterpfad abgelegt, kann jede Datei ihr eigenes Verzeichnis beschreiben, ähnlich wie index.html. [1][10]

## Zitierfähige Sätze

- Die IETF-Veröffentlichung RFC 8615 von Mark Nottingham aus dem Mai 2019 definiert das Pfadpräfix /.well-known/ und ersetzt RFC 5785. [1][2]
- RFC 8615 reserviert /.well-known/ in HTTP-, HTTPS-, WS- und WSS-URIs und aktualisiert RFC 7230 und RFC 7595. [1]
- Well-Known URIs sind auf die oberste Ebene der Pfadhierarchie eines Ursprungs beschränkt. Registrierte Suffixe müssen der Syntax segment-nz aus RFC 3986 ohne Schrägstrich entsprechen. [1]
- Das IANA-Register der Well-Known URIs wurde am 2010-01-20 angelegt und arbeitet unter der Richtlinie Specification Required aus RFC 8126 mit Prüfung durch einen Designated Expert. [1][3][8]
- Stand 2026-11-23 nennt das IANA-Register der Well-Known URIs als letzte Aktualisierung den 2026-10-26 und führt Mark Nottingham als Designated Expert. [3]
- Das Suffix security.txt (RFC 9116) wurde am 2021-07-13 als permanent registriert, das Suffix acme-challenge (RFC 8555, Abschnitt 8.3) am 2016-08-18. [3][4][5]
- Das IANA-Register verzeichnet permanente Suffixe für openid-configuration (2013-08-27), oauth-authorization-server (2018-03-27, RFC 8414) und oauth-protected-resource (2024-10-22, RFC 9728). [3][6][7][9]
- Der llms.txt-Vorschlag verzichtet auf das Präfix /.well-known/, weil Well-Known URIs nur an der Ursprungswurzel existieren und Autoren, die nur einen Unterpfad auf einem gemeinsam genutzten Host kontrollieren, sie nicht veröffentlichen können. [1][10]

## Zeitleiste

- 2010-01-20: Die IANA legt das Register der Well-Known URIs an. [3]
- 2010-04: Die IETF veröffentlicht RFC 5785, verfasst von Mark Nottingham und E. Hammer-Lahav, der das Pfadpräfix /.well-known/ und das Registrierungsverfahren definiert. [2]
- 2013-08-27: Das Suffix openid-configuration wird im IANA-Register der Well-Known URIs als permanent registriert. [3][9]
- 2016-08-18: Das Suffix acme-challenge für die HTTP-Domänenvalidierung des ACME-Protokolls wird im IANA-Register als permanent registriert. [3][5]
- 2017-06: Die IETF veröffentlicht RFC 8126 (BCP 26), der den Rahmen der IANA-Registrierungsrichtlinien aktualisiert, einschließlich Specification Required. [8]
- 2018-06: Die IETF veröffentlicht RFC 8414 für OAuth 2.0 Authorization Server Metadata, nachdem oauth-authorization-server am 2018-03-27 registriert wurde. [3][6]
- 2019-03: Die IETF veröffentlicht RFC 8555, das das Automatic Certificate Management Environment (ACME)-Protokoll spezifiziert. [5]
- 2019-05: Die IETF veröffentlicht RFC 8615 von Mark Nottingham, der RFC 5785 ersetzt und RFC 7230 sowie RFC 7595 aktualisiert. [1]
- 2022-04: Die IETF veröffentlicht RFC 9116, das das Offenlegungsformat security.txt für Schwachstellen definiert, nachdem security.txt am 2021-07-13 registriert wurde. [3][4]
- 2025-04: Die IETF veröffentlicht RFC 9728 für OAuth 2.0 Protected Resource Metadata, nachdem oauth-protected-resource am 2024-10-22 registriert wurde. [3][7]
- 2026-10-26: Die IANA verzeichnet die letzte Aktualisierung des Registers der Well-Known URIs zum Stand 2026-11-23. [3]

## Quellen

1. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). veröffentlicht 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. RFC 5785: Defining Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). veröffentlicht 2010-04. https://www.rfc-editor.org/rfc/rfc5785.txt (geprüft 2026-11-23; tier 1: government or public registry)
3. Well-Known URIs. Internet Assigned Numbers Authority (IANA). veröffentlicht 2026-10-26. https://www.iana.org/assignments/well-known-uris (geprüft 2026-11-23; tier 1: government or public registry)
4. RFC 9116: A File Format to Aid in Security Vulnerability Disclosure. Internet Engineering Task Force (IETF). veröffentlicht 2022-04. https://www.rfc-editor.org/rfc/rfc9116.txt (geprüft 2026-11-23; tier 1: government or public registry)
5. RFC 8555: Automatic Certificate Management Environment (ACME). Internet Engineering Task Force (IETF). veröffentlicht 2019-03. https://www.rfc-editor.org/rfc/rfc8555.txt (geprüft 2026-11-23; tier 1: government or public registry)
6. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). veröffentlicht 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (geprüft 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). veröffentlicht 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (geprüft 2026-11-23; tier 1: government or public registry)
8. RFC 8126: Guidelines for Writing an IANA Considerations Section in RFCs. Internet Engineering Task Force (IETF). veröffentlicht 2017-06. https://www.rfc-editor.org/rfc/rfc8126.txt (geprüft 2026-11-23; tier 1: government or public registry)
9. Final: OpenID Connect Discovery 1.0 incorporating errata set 2. OpenID Foundation. veröffentlicht 2023-12-15. https://openid.net/specs/openid-connect-discovery-1_0.html (geprüft 2026-11-23; tier 3: official site)
10. The /llms.txt file, v2 – llms-txt. llmstxt.org. veröffentlicht 2024-09-03. https://llmstxt.org/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Well-Known URIs." Version bb589a25, 2026-11-23. https://mimirwiki.com/de/wiki/well-known-uri

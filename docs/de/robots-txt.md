---
title: "robots.txt"
subtitle: "Reintextdatei nach dem Robots Exclusion Protocol (RFC 9309), die Webcrawlern mitteilt, auf welche URIs sie zugreifen dürfen"
canonical_url: https://mimirwiki.com/de/wiki/robots-txt
language: de
page_class: anchor
revision_sha256: 50cdfa95328bec0ab8cbe983c3919ed2f4d1d2eb8819d9769e6dd6a9607936ba
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/robots-txt.md
  txt: https://mimirwiki.com/de/wiki/robots-txt.txt
  json: https://mimirwiki.com/de/wiki/robots-txt.json
  jsonld: https://mimirwiki.com/de/wiki/robots-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/robots-txt
  ko: https://mimirwiki.com/ko/wiki/robots-txt
  ja: https://mimirwiki.com/ja/wiki/robots-txt
  zh: https://mimirwiki.com/zh/wiki/robots-txt
  es: https://mimirwiki.com/es/wiki/robots-txt
  fr: https://mimirwiki.com/fr/wiki/robots-txt
  pt: https://mimirwiki.com/pt/wiki/robots-txt
  ru: https://mimirwiki.com/ru/wiki/robots-txt
  it: https://mimirwiki.com/it/wiki/robots-txt
  hi: https://mimirwiki.com/hi/wiki/robots-txt
  ar: https://mimirwiki.com/ar/wiki/robots-txt
---

# robots.txt

> robots.txt ist eine Reintextdatei im Stammverzeichnis einer Website (/robots.txt). Nach dem Robots Exclusion Protocol (RFC 9309) gibt sie an, auf welche URIs automatisierte Crawler zugreifen dürfen. Martijn Koster legte die Konvention 1994 erstmals fest, die IETF standardisierte sie im September 2022. Die Regeln sind unverbindlich und erteilen keine Zugriffsberechtigungen.

robots.txt ist eine UTF-8-kodierte Reintextdatei, die ein Web- oder FTP-Dienst unter dem Pfad /robots.txt im Stammverzeichnis bereitstellt. Sie legt nach dem Robots Exclusion Protocol (REP) fest, auf welche URIs automatisierte Clients, sogenannte Crawler, zugreifen dürfen und auf welche nicht. Martijn Koster dokumentierte die Konvention erstmals im Juni 1994 nach einer Einigung auf einer Mailingliste. Die Internet Engineering Task Force (IETF) veröffentlichte sie im September 2022 als RFC 9309 auf dem Standards Track. Die Datei enthält nach User-agent gruppierte Pfadregeln mit Allow und Disallow sowie optionale Einträge wie Sitemap. RFC 9309 definiert die Regeln als unverbindliche Vorgaben, die Crawler beachten sollen. Das Protokoll erteilt keine Zugriffsberechtigungen und setzt die Regeln technisch nicht durch.

**Auch bekannt als:** /robots.txt, Robots Exclusion Protocol, REP, RFC 9309, Robots Exclusion Standard

## Wichtige Fakten

- **Standard:** RFC 9309 (IETF Standards Track, September 2022) [1]
- **Ursprünglicher Autor und Datum:** Martijn Koster (Einigung auf der Mailingliste am 30. Juni 1994) [4]
- **Vorgesehener Speicherort:** /robots.txt im Stammverzeichnis des Dienstes (UTF-8, text/plain) [1]
- **Kerndirektiven:** User-agent, Allow, Disallow (zusätzlich optional Sitemap) [1]
- **Dateigrößenlimit bei Google:** 500 KiB. Darüber hinausgehende Inhalte werden ignoriert. (Stand 2026-11-23) [6]

## Grunddaten

- **Protokollname:** Robots Exclusion Protocol (REP) [1]
- **IETF-Spezifikation:** RFC 9309 (Proposed Standard, September 2022) [3]
- **Verfasser von RFC 9309:** Martijn Koster, Gary Illyes, Henner Zeller, Lizzi Sassman [3]
- **Datum der ursprünglichen Einigung:** 1994-06-30 [4]
- **Dateipfad:** /robots.txt (nur Kleinbuchstaben, Stammverzeichnis) [1]
- **Zeichenkodierung und Medientyp:** UTF-8, text/plain [1]
- **Standardisierte Direktiven:** User-agent, Allow, Disallow [1]
- **Sonderzeichen:** # (Kommentar), * (Platzhalter), $ (Ende des Suchmusters) [1]
- **Dateigrößenlimit bei Google:** 500 KiB (Stand 2026-11-23) [6]
- **Übliche Cache-Dauer bei Google:** Bis zu 24 Stunden (Stand 2026-11-23) [6]
- **Referenzparser in C++:** github.com/google/robotstxt (Apache-2.0-Lizenz) [8]
- **Verwandte IETF-Arbeitsgruppe:** AI Preferences (aipref), aktiv gemäß charter-ietf-aipref-01 (Stand 2026-11-23) [2]

## Funktion und Entstehung von robots.txt

robots.txt ist eine Reintextdatei, die eine Website oder ein FTP-Host im Stammverzeichnis bereitstellt. Sie gibt gemäß dem Robots Exclusion Protocol (REP) an, auf welche URIs automatisierte Crawler zugreifen dürfen.[1][5] Betreiber veröffentlichen die Datei, damit automatisierte Clients vor dem Abruf von Ressourcen erkennen können, welche Pfade sie auslassen sollen. Dazu gehören etwa Suchmaschinen-Crawler, die zur Indexierung Links folgen.[1][7]

Martijn Koster dokumentierte das Protokoll erstmals in „A Standard for Robot Exclusion“. Das Dokument hielt die Einigung vom 30. Juni 1994 auf der Mailingliste `robots` (`robots-request@nexor.co.uk`) fest, die auch auf der Mailingliste Technical World Wide Web (`www-talk@info.cern.ch`) erörtert wurde.[1][4] Anlass waren Vorfälle in den Jahren 1993 und 1994, bei denen Webroboter (auch Wanderers oder Spider genannt) Server durch schnell aufeinanderfolgende Anfragen überlasteten, dieselben Dateien wiederholt abriefen, tief verschachtelte virtuelle Verzeichnisbäume durchliefen, temporäre oder doppelt vorhandene Inhalte abriefen oder CGI-Skripte mit Nebenwirkungen wie der Abgabe einer Stimme aufriefen.[4] Die Wahl fiel auf eine einzelne Datei unter `/robots.txt`, weil jeder bestehende Webserver sie ohne zusätzliche Konfiguration ausliefern konnte, Crawler die Regeln mit einer einzigen Anfrage abrufen konnten und der Dateiname bei minimaler Kollisionsgefahr den Namensregeln der Betriebssysteme entsprach.[4]

Das REP diente 25 Jahre lang als informeller De-facto-Standard ohne formelle Unterstützung durch eine Normungsorganisation. Es war in der Spezifikation von 1994 und im Internet-Draft „A Method for Web Robots Control“ von 1997 dokumentiert.[4][5][8] Das ursprüngliche Format von 1994 kannte nur die Felder `User-agent` und `Disallow`. Es sah weder ein `Allow`-Feld noch den Abgleich mit Platzhaltern vor.[4][5] Im September 2022 veröffentlichte die Internet Engineering Task Force (IETF) RFC 9309 („Robots Exclusion Protocol“) als Proposed Standard auf dem Standards Track. Martijn Koster, Gary Illyes, Henner Zeller und Lizzi Sassman verfassten die Spezifikation auf Grundlage des Einzelentwurfs `draft-koster-rep`. Zuständiger Area Director war Murray Kucherawy.[1][3] RFC 9309 führte eine formale Protokollgrammatik ein, standardisierte `Allow` und Platzhalterzeichen und legte Regeln für die Fehlerbehandlung und Zwischenspeicherung fest.[1]

## Dateipfad, Format und Geltungsbereich von robots.txt

Eine robots.txt-Datei muss im Stammverzeichnis eines Dienstes unter dem vollständig kleingeschriebenen Pfad `/robots.txt` liegen. Die URI hat die Form `scheme:[//authority]/robots.txt`, etwa `https://www.example.com/robots.txt` oder `ftp://ftp.example.com/robots.txt`.[1][5] RFC 9309 verlangt die Kodierung in UTF-8 (RFC 3629), den Internet-Medientyp `text/plain` (RFC 2046) und Zeilenenden mit CR, LF oder CRLF.[1][6] Die Google-Suche unterstützt HTTP und HTTPS mit einer unbedingten HTTP-GET-Anfrage sowie FTP mit einem anonymen `RETR`-Befehl.[6]

Die Regeln einer robots.txt-Datei gelten nur für den Host, das Protokoll und die Portnummer, über die die Datei abgerufen wird.[6] Laut Google gelten dabei folgende Grenzen:[6]

- **Subdomains und Unterverzeichnisse.** Die Datei unter `https://example.com/robots.txt` gilt nicht für `https://other.example.com/`. Eine Datei in einem Unterverzeichnis wie `/folder/robots.txt` ist ungültig.
- **Protokolle und Ports.** Regeln für `https://example.com/` gelten weder für `http://example.com/` noch für `ftp://example.com/`. Die Standardports (80 für HTTP, 443 für HTTPS und 21 für FTP) entsprechen den jeweiligen Hostangaben ohne explizite Portnummer. Andere Ports wie `:8181` erfordern eine eigene Datei.
- **IDNs und IP-Adressen.** Internationalisierte Domainnamen (IDNs) sind ihren Punycode-Formen (RFC 3492) gleichwertig. Wenn als Hostname eine IP-Adresse verwendet wird, gilt die dort bereitgestellte Datei nur für Crawl-Zugriffe über diese IP-Adresse.

Mit Stand vom 23. November 2026 begrenzt Google die Größe einer robots.txt-Datei auf 500 Kibibyte (KiB) und ignoriert alle darüber hinausgehenden Inhalte.[6] Der Google-Parser ignoriert auch ungültige Zeilen sowie eine Unicode-Byte-Reihenfolgemarkierung (Byte Order Mark, BOM) am Dateianfang und wendet die in der Antwort gefundenen gültigen Regeln an.[6]

## Direktiven, Syntax und Pfadabgleich in robots.txt

RFC 9309 beschreibt die Syntax von robots.txt in der erweiterten Backus-Naur-Form (Augmented Backus-Naur Form, ABNF, RFC 5234). Die Zeilen mit Schlüssel-Wert-Paaren sind in Gruppen gegliedert, die aus einer oder mehreren `User-agent`-Zeilen und den darauf folgenden `Allow`- und `Disallow`-Regeln bestehen.[1] Bei Feldnamen spielt die Groß- und Kleinschreibung keine Rolle. Kommentare beginnen mit `#`. Crawler sollen `Allow`- und `Disallow`-Regeln vor der ersten `User-agent`-Zeile ignorieren.[1][4][6]

| Direktive oder Kennung | Funktion nach RFC 9309 und in Crawler-Implementierungen |
| --- | --- |
| `User-agent` | Gibt den Crawler anhand seiner Produktkennung (ASCII-Buchstaben, `_`, `-`) an. `*` steht für die Standardregeln. Beim Abgleich spielt die Groß- und Kleinschreibung keine Rolle.[1] |
| `Disallow` | Gibt ein mit `/` beginnendes URI-Pfadpräfix an, auf das der betreffende Crawler nicht zugreifen soll. Ein leerer Wert führt zu keiner Einschränkung.[1][6] |
| `Allow` | Gibt ein mit `/` beginnendes URI-Pfadpräfix an, auf das der betreffende Crawler zugreifen darf. Damit lassen sich untergeordnete Pfade in gesperrten Verzeichnissen freigeben.[1][6] |
| `Sitemap` | Optionaler Eintrag außerhalb der Kerndirektiven, den RFC 9309 zulässt und der eine Gruppe nicht beendet. Google unterstützt den Eintrag mit der vollständigen URL einer Sitemap.[1][6] |

Jeder Crawler wählt seine Produktkennung, die als Teilzeichenfolge in seinem HTTP-Header `User-Agent` (RFC 9110) vorkommen soll, und fasst die Regeln aller Gruppen zusammen, deren Kennung übereinstimmt.[1] Gibt es keine passende spezifische Gruppe, folgt der Crawler der Gruppe `User-agent: *`, sofern sie vorhanden ist. Fehlen beide Gruppen oder ist die Datei leer, gelten keine Regeln.[1][4] Der Pfadabgleich beginnt beim ersten Oktett und soll die Groß- und Kleinschreibung berücksichtigen.[1] Vor dem Vergleich müssen Nicht-ASCII-Oktette und nach RFC 3986 reservierte Zeichen prozentkodiert werden. Prozentkodierte, nicht reservierte ASCII-Zeichen müssen dekodiert werden.[1] RFC 9309 verlangt die Unterstützung dreier Sonderzeichen. `#` leitet Kommentare ein, `*` steht für null oder mehr beliebige Zeichen, und `$` markiert das Ende des Suchmusters. Die Zeichen `*` und `$` selbst werden beim Abgleich als `%2A` beziehungsweise `%24` dargestellt.[1]

Treffen mehrere Regeln auf eine URI zu, müssen Crawler die spezifischste Regel anwenden, also die mit den meisten Oktetten im Suchmuster.[1] Sind eine `Allow`- und eine `Disallow`-Regel gleich spezifisch, soll die `Allow`-Regel gelten. Die URI `/robots.txt` ist implizit freigegeben.[1] Nach RFC 9309 dürfen Crawler weitere Einträge wie Sitemaps auswerten, sofern diese die Auswertung der Gruppen nicht beeinträchtigen.[1] Google unterstützt `user-agent`, `allow`, `disallow` und `sitemap`. `crawl-delay` wird nicht unterstützt.[6] Nach dem Sitemaps-Protokoll ist eine XML-Sitemap ein UTF-8-kodiertes `<urlset>`-Dokument mit `<url>`- und `<loc>`-Einträgen. Pro Datei sind höchstens 50.000 URLs und unkomprimiert 50 MB (52.428.800 Byte) zulässig. Mehrere Sitemaps können in einer `<sitemapindex>`-Datei aufgeführt werden.[10]

Um Unterschiede bei der Auswertung zwischen Implementierungen zu verringern, veröffentlichte Google die im Produktivbetrieb eingesetzte C++-Bibliothek zum Parsen und Abgleichen von robots.txt-Regeln in `github.com/google/robotstxt` unter der Apache-2.0-Lizenz.[8] Das Repository enthält das Kommandozeilenprogramm `robots_main`, das einen User-Agent und eine URI nach RFC 3986 anhand einer lokalen robots.txt-Datei prüft. Es liefert den Exitcode 0 für erlaubte und 1 für untersagte Zugriffe.[8]

## HTTP-Statuscodes und Zwischenspeicherung bei robots.txt

Wie Crawler die robots.txt-Regeln anwenden, hängt vom HTTP-Statuscode oder vom Ergebnis der Netzwerkanfrage beim Abruf von `/robots.txt` ab.[1][6] RFC 9309 unterscheidet grundsätzlich zwischen erfolgreichem Zugriff, Weiterleitungen, einer nicht verfügbaren Datei und Fehlern, bei denen die Datei nicht erreichbar ist. Suchmaschinen veröffentlichen ergänzende Vorgaben zu Wartezeiten und zur Zwischenspeicherung.[1][6]

| Antwortklasse | Vorgabe nach RFC 9309 | Verhalten der Google-Crawler (Stand 23. November 2026) |
| --- | --- | --- |
| `2xx` (Erfolg) | Die Datei auswerten und die gültigen Regeln befolgen.[1] | Die robots.txt-Datei wie bereitgestellt verarbeiten.[6] |
| `3xx` (Weiterleitung) | Mindestens fünf aufeinanderfolgenden Weiterleitungen folgen (etwa 301 oder 302), auch über verschiedene URI-Authorities hinweg. Abgerufene Regeln auf die ursprüngliche Authority anwenden. Nach mehr als fünf Weiterleitungen dürfen Crawler die Datei als nicht verfügbar behandeln.[1] | Mindestens fünf Weiterleitungen folgen, dann abbrechen und die Antwort wie einen 404-Fehler behandeln. Logischen Weiterleitungen über Frames, JavaScript oder Meta-Refresh folgt Google nicht.[6] |
| `4xx` (Nicht verfügbar) | HTTP 400 bis 499 zeigt an, dass die Datei nicht verfügbar ist. Crawler dürfen auf alle Ressourcen des Servers zugreifen.[1] | Alle 4xx-Fehler außer 429 so behandeln, als gäbe es keine robots.txt und somit keine Crawling-Beschränkungen. Andere 4xx-Codes als 429, darunter 401 und 403, senken die Crawling-Rate nicht.[6] |
| `5xx` und Netzwerkfehler (Nicht erreichbar) | Bei HTTP 500 bis 599 oder Netzwerkfehlern gilt die Datei als nicht definiert. Crawler müssen von einer vollständigen Sperre ausgehen.[1] | Das Crawling für 12 Stunden aussetzen und den Abruf erneut versuchen. In den folgenden 30 Tagen die letzte gültige Kopie aus dem Cache verwenden oder, falls keine vorliegt, von fehlenden Beschränkungen ausgehen. Nach 30 Tagen eine im Allgemeinen erreichbare Website ohne Einschränkungen crawlen oder das Crawling bei allgemeinen Verfügbarkeitsproblemen einstellen.[6] |

Google behandelt DNS-Fehler, Zeitüberschreitungen, ungültige Antworten, zurückgesetzte oder unterbrochene Verbindungen und Fehler bei der blockweisen HTTP-Übertragung (Chunked Encoding) wie 5xx-Serverfehler.[6] Bei HTTP-503-Antworten versucht Google häufiger, die robots.txt-Datei erneut abzurufen.[6]

Mit Stand vom 23. November 2026 speichert Google den Inhalt einer robots.txt-Datei in der Regel bis zu 24 Stunden zwischen. Scheitern Aktualisierungsversuche aufgrund von Zeitüberschreitungen oder 5xx-Fehlern, kann Google die gespeicherte Version länger behalten. Mehrere Google-Crawler können dieselben zwischengespeicherten Regeln verwenden.[6] Google kann die Cache-Dauer auch anhand der `max-age`-Direktive im HTTP-Antwortheader `Cache-Control` verlängern oder verkürzen.[6]

## Verbindlichkeit, Sicherheit und Indexierung bei robots.txt

Laut RFC 9309 stellen robots.txt-Regeln keine Zugriffsberechtigung dar. Die Einhaltung hängt davon ab, ob der jeweilige Crawler dem Protokoll folgt.[1][7] Schon die ursprüngliche Spezifikation von 1994 hielt fest, dass niemand die Regeln durchsetzt und dass es keine Garantie dafür gibt, dass alle gegenwärtigen oder künftigen Roboter sie beachten.[4] Schädliche automatisierte Clients wie Schwachstellenscanner oder Programme, mit denen Spammer E-Mail-Adressen sammeln, ignorieren robots.txt regelmäßig.[5]

Da `/robots.txt` für jeden Client öffentlich abrufbar ist, gibt die Auflistung von Pfaden preis, welche Serververzeichnisse der Administrator vom Crawling ausnehmen möchte.[5] Sowohl robotstxt.org als auch Google weisen darauf hin, dass sich vertrauliche Inhalte mit robots.txt nicht verbergen lassen. Private Dateien erfordern Zugriffskontrollen wie einen Passwortschutz.[5][7] Laut Google gilt das REP außerdem weder für durch Nutzer ausgelöste Abrufe wie Feed-Abonnements noch für Crawler, die der Sicherheit von Nutzern dienen, etwa bei der Malware-Analyse.[6]

Bei Suchmaschinen steuert robots.txt den Crawling-Verkehr und den Bandbreitenverbrauch. Das Indexierungsverhalten hängt vom Dateityp und von separaten Direktiven ab.[7][9] Das Sperren einer HTML-Seite, einer PDF-Datei oder eines anderen textbasierten Dokuments in robots.txt verhindert, dass Google die Seite crawlt. Wenn externe Seiten mit aussagekräftigem Linktext auf die URL verweisen, kann Google sie auch ohne Abruf indexieren und als Suchergebnis ohne Beschreibung anzeigen.[7] Um eine crawlbare Seite aus den Suchergebnissen auszuschließen, sind Direktiven auf Seitenebene erforderlich, etwa das HTML-Element `<meta name="robots">` mit `noindex` oder der HTTP-Antwortheader `X-Robots-Tag`. Alternativ lässt sich der Zugriff durch Authentifizierung beschränken.[7][9] Bei Mediendateien wie Bildern, Videos und Audiodateien verhindert eine Sperre in robots.txt laut Google, dass die Dateien in den Google-Suchergebnissen erscheinen. Werden notwendige Stylesheets oder Skripte gesperrt, kann Google die darauf angewiesenen Seiten unter Umständen nicht korrekt darstellen und analysieren.[7]

## robots.txt, IETF AIPREF und Präferenzen für KI-Crawler

Über das Crawling durch Suchmaschinen hinaus wird robots.txt in der Standardisierungsarbeit zur Angabe von Präferenzen für die Nutzung von Inhalten bei der Entwicklung, Bereitstellung und Verwendung von Modellen der künstlichen Intelligenz (KI) herangezogen.[2] Mit Stand vom 23. November 2026 ist die IETF-Arbeitsgruppe AI Preferences (`aipref`) im Bereich Web and Internet Transport (`wit`) auf Grundlage des genehmigten Mandats `charter-ietf-aipref-01` aktiv. Den Vorsitz haben Mark Nottingham und Suresh Krishnan. Zuständiger Area Director ist Mike Bishop.[2]

Das Mandat von `aipref` sieht drei Ergebnisse vor. Ein Vokabulardokument auf dem Standards Track (`draft-ietf-aipref-vocab`) soll KI-bezogene Präferenzen für Inhalte unabhängig vom Übermittlungsmechanismus beschreiben. Spezifikationen auf dem Standards Track (`draft-ietf-aipref-attach`) sollen festlegen, wie sich diese Präferenzen in IETF-Protokollen und -Formaten mit Inhalten verknüpfen lassen. Ein Standardverfahren soll mehrere Präferenzangaben miteinander abgleichen.[2] Für beide Entwürfe führt der IETF-Datatracker mit Stand vom 23. November 2026 Meilensteine für August 2026 auf.[2] Das Mandat nennt ausdrücklich Well-Known URIs (RFC 8615), etwa die URI des Robots Exclusion Protocol (RFC 9309), sowie HTTP-Antwortheaderfelder als Mechanismen zur Verknüpfung. Es sieht vor, dass sich die Gruppe mit dem International Press Telecommunications Council (IPTC), der PLUS Coalition, der WHATWG und dem W3C abstimmt.[2]

Entsprechend dem unverbindlichen Charakter von RFC 9309 nimmt das Mandat von `aipref` vier Bereiche aus. Dazu gehören die technische Durchsetzung von Präferenzen, Protokolle auf Anwendungsebene zur Authentifizierung oder Autorisierung von Clients oder Crawlern, Register für Präferenzen zur Nutzung von Inhalten sowie Prüf- und Transparenzmaßnahmen für das KI-Training.[2] Auch außerhalb der Normungsorganisationen haben Infrastrukturanbieter Funktionen eingeführt, mit denen sich die Auffindbarkeit in der Suche und die Nutzung für KI-Training getrennt steuern lassen. Am 15. September 2026 kündigte [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare) solche Funktionen und eine Kennzeichnung namens „Accountable“ als Teil eines gemeinsamen Modells mit Apple, Google und Microsoft an. Damit können Websitebetreiber in der Suche auffindbar bleiben und zugleich die Nutzung für KI-Training untersagen.[11]

## Häufig gestellte Fragen

### Was ist eine robots.txt-Datei?

Eine robots.txt-Datei ist eine UTF-8-kodierte Reintextdatei, die gemäß dem Robots Exclusion Protocol (RFC 9309) unter /robots.txt im Stammverzeichnis eines Web- oder FTP-Hosts liegt. Sie gibt automatisierten Crawlern an, auf welche URI-Pfade dieses Hosts sie zugreifen dürfen. Martijn Koster dokumentierte die Konvention erstmals im Juni 1994. Die IETF veröffentlichte RFC 9309 im September 2022. [1][4]

### Welche Direktiven unterstützt robots.txt nach RFC 9309?

RFC 9309 standardisiert die drei Kerndirektiven User-agent, Allow und Disallow sowie die Sonderzeichen # für Kommentare, * als Platzhalter für Zeichenfolgen und $ für den Abgleich mit dem Pfadende. Crawler dürfen zusätzliche Einträge wie Sitemap auswerten, sofern diese die Auswertung der Gruppen nicht unterbrechen. Mit Stand vom 23. November 2026 unterstützt Google User-agent, Allow, Disallow und Sitemap. crawl-delay wird nicht unterstützt. [1][6]

### Wie gehen Crawler mit HTTP-4xx- und -5xx-Fehlern beim Abruf von robots.txt um?

Nach RFC 9309 bedeuten HTTP-Antworten mit 400 bis 499, dass robots.txt nicht verfügbar ist. Crawler dürfen dann auf alle Ressourcen des Servers zugreifen. Bei Antworten mit 500 bis 599 gilt die Datei als nicht erreichbar, und Crawler müssen von einer vollständigen Sperre ausgehen. Mit Stand vom 23. November 2026 behandelt Google 4xx-Fehler außer 429 als fehlende Crawling-Beschränkung. Bei 5xx-Fehlern setzt Google das Crawling für 12 Stunden aus und greift anschließend bis zu 30 Tage auf die letzte zwischengespeicherte Kopie zurück. [1][6]

### Wie groß darf eine robots.txt-Datei bei Google sein?

Mit Stand vom 23. November 2026 liegt die maximale Dateigröße für robots.txt bei Google bei 500 Kibibyte (KiB). Der Google-Parser ignoriert alle Inhalte jenseits dieser Grenze. [6]

### Verhindert robots.txt, dass eine Webseite in Suchergebnissen erscheint, oder schützt sie private Dateien?

Nein. RFC 9309 stellt ausdrücklich klar, dass robots.txt-Regeln keine Zugriffsberechtigungen erteilen. Crawler können die Datei ignorieren. Wenn andere Seiten auf eine gesperrte URL verlinken, kann Google sie indexieren, ohne sie abzurufen. Um eine Seite aus den Suchergebnissen auszuschließen oder private Dateien zu schützen, sind Mechanismen wie das HTML-Metaelement für Robots-Anweisungen, der HTTP-Header X-Robots-Tag oder ein Passwortschutz erforderlich. [1][7][9]

### Was hat die IETF-Arbeitsgruppe AIPREF mit robots.txt zu tun?

Mit Stand vom 23. November 2026 hat die aktive IETF-Arbeitsgruppe AI Preferences (aipref) den Auftrag, ein Vokabular und Verfahren zur Einbindung in Protokolle zu standardisieren. Damit lassen sich Präferenzen zur Erfassung und Verarbeitung von Inhalten für KI-Systeme ausdrücken. Das genehmigte Mandat nennt ausdrücklich Well-Known URIs (RFC 8615), etwa die URI des Robots Exclusion Protocol (RFC 9309), sowie HTTP-Antwortheaderfelder als Möglichkeiten, diese Präferenzen mit Inhalten zu verknüpfen. [2]

## Zitierfähige Sätze

- Martijn Koster dokumentierte das Robots Exclusion Protocol erstmals im Anschluss an die Einigung auf einer Mailingliste am 30. Juni 1994. [1][4]
- Die IETF veröffentlichte das Robots Exclusion Protocol im September 2022 als RFC 9309 auf dem Standards Track. [1][3]
- RFC 9309 verlangt, dass die robots.txt-Datei in UTF-8 kodiert ist und mit dem Medientyp text/plain unter dem vollständig kleingeschriebenen Pfad /robots.txt bereitgestellt wird. [1]
- Nach RFC 9309 wenden Crawler beim Pfadabgleich die Regel mit den meisten Oktetten im Suchmuster an. Sind eine Allow- und eine Disallow-Regel gleich spezifisch, hat die Allow-Regel Vorrang. [1]
- Nach RFC 9309 dürfen Crawler bei HTTP-Antworten mit 400 bis 499 auf eine robots.txt-Anfrage auf alle Serverressourcen zugreifen. Bei Antworten mit 500 bis 599 müssen sie von einer vollständigen Sperre ausgehen. [1]
- Mit Stand vom 23. November 2026 begrenzt Google die Größe einer robots.txt-Datei auf 500 KiB und ignoriert alle darüber hinausgehenden Inhalte. [6]
- Laut Google kann die URL einer in robots.txt gesperrten Webseite weiterhin in den Google-Suchergebnissen erscheinen, wenn andere Seiten auf sie verlinken. [7]
- Mit Stand vom 23. November 2026 hat die aktive IETF-Arbeitsgruppe AI Preferences (aipref) den Auftrag, zu spezifizieren, wie sich Präferenzen zur Nutzung von Inhalten für KI über IETF-Protokolle mit Inhalten verknüpfen lassen. Dazu gehören RFC 9309 und HTTP-Antwortheaderfelder. [2]

## Zeitleiste

- 1994-06-30: Auf der Mailingliste kommt eine Einigung über den von Martijn Koster verfassten Text „A Standard for Robot Exclusion“ zustande. [4]
- 1997: Der Internet-Draft „A Method for Web Robots Control“ dokumentiert den Ausschlussmechanismus von robots.txt. [5]
- 2022-09: Die IETF veröffentlicht RFC 9309 („Robots Exclusion Protocol“) als Proposed Standard auf dem Standards Track. [1][3]
- 2026-09-15: Cloudflare kündigt gemeinsam mit Apple, Google und Microsoft Funktionen und eine Kennzeichnung namens „Accountable“ an, mit denen Websites in der Suche auffindbar bleiben und zugleich die Nutzung für KI-Training untersagen können. [11]

## Quellen

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. AI Preferences (aipref). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (geprüft 2026-11-23; tier 1: government or public registry)
3. RFC 9309 - Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://datatracker.ietf.org/doc/rfc9309/ (geprüft 2026-11-23; tier 1: government or public registry)
4. A Standard for Robot Exclusion - The Web Robots Pages. robotstxt.org. veröffentlicht 1994-06-30. https://www.robotstxt.org/orig.html (geprüft 2026-11-23; tier 3: official site)
5. About /robots.txt - The Web Robots Pages. robotstxt.org. https://www.robotstxt.org/robotstxt.html (geprüft 2026-11-23; tier 3: official site)
6. How Google Interprets the robots.txt Specification | Google Crawling Infrastructure | Crawling infrastructure | Google for Developers. Google Search Central. https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec (geprüft 2026-11-23; tier 3: official site)
7. Robots.txt Introduction and Guide | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/robots/intro (geprüft 2026-11-23; tier 3: official site)
8. GitHub - google/robotstxt: The repository contains Google's robots.txt parser and matcher as a C++ library (compliant to C++11).. Google (GitHub). https://github.com/google/robotstxt (geprüft 2026-11-23; tier 3: official site)
9. Robots.txt - Glossary | MDN. MDN Web Docs. veröffentlicht 2025-11-26. https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt (geprüft 2026-11-23; tier 3: official site)
10. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (geprüft 2026-11-23; tier 3: official site)
11. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "robots.txt." Version 50cdfa95, 2026-11-23. https://mimirwiki.com/de/wiki/robots-txt

---
title: "Content Delivery Network"
subtitle: "Geografisch verteiltes Netzwerk von Caching-Servern, das Webinhalte von Standorten nahe den Endnutzern ausliefert"
canonical_url: https://mimirwiki.com/de/wiki/content-delivery-network
language: de
page_class: concept
revision_sha256: c9703c9218912e2dfda407c06ba715f651794bfae94bdd4bb036d0e252ae7c37
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/content-delivery-network.md
  txt: https://mimirwiki.com/de/wiki/content-delivery-network.txt
  json: https://mimirwiki.com/de/wiki/content-delivery-network.json
  jsonld: https://mimirwiki.com/de/wiki/content-delivery-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/content-delivery-network
  ko: https://mimirwiki.com/ko/wiki/content-delivery-network
  ja: https://mimirwiki.com/ja/wiki/content-delivery-network
  zh: https://mimirwiki.com/zh/wiki/content-delivery-network
  es: https://mimirwiki.com/es/wiki/content-delivery-network
  fr: https://mimirwiki.com/fr/wiki/content-delivery-network
  pt: https://mimirwiki.com/pt/wiki/content-delivery-network
  ru: https://mimirwiki.com/ru/wiki/content-delivery-network
  it: https://mimirwiki.com/it/wiki/content-delivery-network
  hi: https://mimirwiki.com/hi/wiki/content-delivery-network
  ar: https://mimirwiki.com/ar/wiki/content-delivery-network
---

# Content Delivery Network

> Ein Content Delivery Network (CDN) ist eine verteilte Gruppe von Servern, die Kopien von Webinhalten an Standorten nahe den Endnutzern speichert. Als verwalteter, gemeinsam genutzter HTTP-Cache zwischen Clients und Origin-Servern senkt ein CDN die Latenz, verringert die Last auf den Origin-Servern und verbessert die Verfügbarkeit. Einschlägige IETF-Dokumente behandeln HTTP-Caching, gezielte Cache-Header, Anycast-Dienstverteilung und CDN-Interkonnektion.

Ein Content Delivery Network (CDN) ist ein geografisch verteiltes System von Servern, das Kopien von Web-Objekten speichert und Client-Anfragen von Standorten nahe den Endnutzern beantwortet. Als verwalteter, gemeinsam genutzter HTTP-Cache zwischen Clients und Origin-Servern verringert ein CDN die Antwortlatenz, senkt die Last auf die Origin-Server und verbessert die Zuverlässigkeit der Auslieferung bei hohem Datenverkehr. Einschlägige Dokumente der Internet Engineering Task Force (IETF) behandeln HTTP-Caching (RFC 9111), gezielte CDN-Cache-Steuerung (RFC 9213), Anycast-Dienstverteilung (RFC 4786) und CDN-Interkonnektion (RFC 6707 und RFC 7336). Kommerzielle CDN-Bereitstellungen verteilen sowohl statische Assets als auch dynamische Webinhalte über weltweite Points of Presence (PoPs). Dabei entstehen betriebliche Abwägungen bei der Aktualität der Caches, bei Sicherheitsrisiken und bei der Abhängigkeit von der Verfügbarkeit Dritter.

**Auch bekannt als:** CDN, Content Distribution Network, Content Delivery Network (CDN)

## Wichtige Fakten

- **Einordnung des Caches:** Verwalteter, gemeinsam genutzter HTTP-Cache [7]
- **HTTP-Caching-Standard:** RFC 9111 (STD 98, Juni 2022) [1]
- **Gezielter Cache-Header:** CDN-Cache-Control (RFC 9213, Juni 2022) [2]
- **Anycast-Routing-Praxis:** RFC 4786 (BCP 126, Dezember 2006), IPv4 und IPv6 über IGP oder BGP [5]
- **Interkonnektions-Rahmenwerk:** CDNI Problem Statement (RFC 6707) und Framework (RFC 7336) [4]

## Grunddaten

- **Kategorie:** Verteilte Netzwerkinfrastruktur und verwalteter, gemeinsam genutzter HTTP-Cache [7]
- **Edge-Knoten:** Geografisch verteilte Rechenzentren, sogenannte Edge-Standorte oder Points of Presence (PoPs) [8]
- **Ursprungsquellen:** Autoritative HTTP-Server, Webserver oder Objektspeicher-Buckets [8]
- **HTTP-Caching-Spezifikation:** IETF RFC 9111 (STD 98, Juni 2022), ersetzt RFC 7234 [1]
- **Gezielte Cache-Steuerung:** CDN-Cache-Control-Antwortheader (IETF RFC 9213, Juni 2022) [2]
- **Pflichtdirektiven für gezielte Felder:** max-age, must-revalidate, no-store, no-cache, private [2]
- **Dokument zur Anycast-Praxis:** IETF RFC 4786 (BCP 126, Dezember 2006) für IPv4 und IPv6 [5]
- **CDNI-Problembeschreibung:** IETF RFC 6707 (informational, September 2012) [3]
- **CDNI-Rahmenwerk:** IETF RFC 7336 (informational, August 2014), ersetzt RFC 3466 [4]
- **Hauptsächlich ausgelieferte Inhalte:** Statische Assets (HTML, CSS, JavaScript, Bilder, Medien) und dynamische Webinhalte [8]
- **Standardmäßige Cache-Dauer bei CloudFront:** 24 Stunden (Minimum 0 Sekunden, kein festes Maximum) (Stand 2026-11-23) [8]
- **Clientseitige Integritätsabsicherung:** Subresource Integrity (SRI) für statische Assets von Drittanbieter-CDNs [6]

## Architektur von Content Delivery Networks und Points of Presence

Ein Content Delivery Network (CDN) arbeitet als geografisch verteilter Verbund von Caching-Servern, die doppelte Kopien von Webdaten speichern und Client-Anfragen von Standorten nahe den Endnutzern beantworten.[6][8] Origin-Server halten die maßgebliche Version von Web-Objekten wie HTML-Seiten, Stylesheets (CSS), JavaScript-Dateien, Bilder und Mediendateien vor. Sie können Webserver, eigene HTTP-Server oder Objektspeicherdienste wie Amazon-S3-Buckets sein.[6][8] Edge-Standorte, auch Points of Presence (PoPs) genannt, sind Serververbünde in verteilten Rechenzentren, in denen ein CDN Kopien dieser Objekte nahe bei den Nutzern zwischenspeichert.[8]

Wenn ein Client ein über ein CDN ausgeliefertes Objekt anfordert, leitet das Netzwerk die Anfrage an einen Edge-Standort mit niedriger Latenz weiter.[8] Ist dort eine verwendbare Kopie gespeichert, sendet der Server sie direkt zurück, ohne die Anfrage an den Origin-Server weiterzuleiten.[7][8] Fehlt das Objekt, ruft der Edge-Server die maßgebliche Version vom Origin-Server ab und speichert eine Kopie für nachfolgende Anfragen.[8] Da die geografische Entfernung die Latenz proportional beeinflusst, verkürzt die Nähe der Server zu den Endnutzern die Round-Trip-Zeit der Auslieferung.[6] Kommerzielle Anbieter wie Amazon CloudFront leiten Anfragen außerdem über ein privates Backbone-Netz (das AWS-Backbone-Netz), um die Zahl der durchlaufenen Zwischennetze zu verringern. Das senkt die Time to First Byte und erhöht die Datenübertragungsraten. Zudem speichern sie Kopien über mehrere Edge-Standorte hinweg, um die Verfügbarkeit zu sichern.[8]

In der HTTP-Architektur fungiert ein CDN als verwalteter, gemeinsam genutzter Cache, den Betreiber gezielt einsetzen, um Origin-Servern das Parsen von Anfragen, die Wiederherstellung cookiebasierter Sitzungen, Datenbankabfragen und das Rendern von Templates abzunehmen.[7] RFC 6707 nennt drei Hauptvorteile eines CDN-Einsatzes für cachefähige Inhalte: geringere Auslieferungskosten, eine bessere Nutzererfahrung und höhere Robustheit der Auslieferung.[3] CDNs werden häufig für statische Bibliotheken (etwa Bootstrap und jQuery), vollständig statische Websites und dynamische Webinhalte eingesetzt.[6][8] Stand 2026-11-23 verteilt Amazon CloudFront Distributionskonfigurationen (Origin-Server, Protokollierung, zugewiesene oder eigene Domainnamen sowie Zugriffskontrollen wie signierte URLs und signierte Cookies für private Inhalte) an alle Edge-Standorte, während Objekte bei Bedarf abgerufen werden. Es bietet sowohl eigenständige Standard-Distributionen als auch Multi-Tenant-Distributionen über CloudFront SaaS Manager an.[8] Ebenfalls Stand 2026-11-23 behält CloudFront Objekte standardmäßig 24 Stunden lang an Edge-Standorten im Cache (mit einem Minimum von 0 Sekunden und ohne festes Maximum). Abgerechnet werden ausgehende Datenübertragungen von den Edge-Standorten sowie HTTP- und HTTPS-Anfragen. Für die Übertragung von AWS-Origins (Amazon S3, Elastic Load Balancing und Amazon API Gateway) zu CloudFront fällt keine Übertragungsgebühr an.[8]

## HTTP-Caching-Mechanismen in Content Delivery Networks (RFC 9111)

Das Caching in Content Delivery Networks beruht auf der HTTP-Caching-Spezifikation, die die Internet Engineering Task Force (IETF) im Juni 2022 als RFC 9111 (STD 98) veröffentlichte. Bearbeitet wurde sie von R. Fielding (Adobe), M. Nottingham (Fastly) und J. Reschke (greenbytes). Die Spezifikation ersetzt RFC 7234.[1] RFC 9111 definiert einen HTTP-Cache als lokalen Speicher für Antwortnachrichten zusammen mit dem Teilsystem, das Speichern, Abrufen und Löschen steuert. Damit verkürzt er die Antwortzeit und senkt den Bandbreitenverbrauch bei gleichartigen Folgeanfragen.[1]

Im HTTP-Caching unterscheidet man private Caches, die einen einzelnen Nutzer bedienen (typischerweise innerhalb eines Webbrowsers), und gemeinsam genutzte Caches, die als Vermittler zwischen Clients und Servern sitzen und mehrere Nutzer bedienen.[1][7] MDN Web Docs unterteilt gemeinsam genutzte Caches weiter in Proxy-Caches, die meist außerhalb der Kontrolle des Dienstentwicklers betrieben werden, und verwaltete Caches, die Betreiber gezielt einsetzen. Dazu zählen Reverse Proxies, CDNs und Service Worker, die die Cache API nutzen.[7] Bei weit verbreiteter HTTPS-Verschlüsselung tunneln Netzwerk-Proxy-Caches entlang des Pfads verschlüsselten Datenverkehr in der Regel, ohne ihn zu prüfen oder Antworten zu speichern. Ausnahmen bilden kontrollierte Unternehmensumgebungen, in denen ein TLS-Bridging-Proxy den Datenverkehr mit einem von der Organisation verwalteten Zertifikat entschlüsselt.[7]

Ein Cache identifiziert gespeicherte Antworten anhand eines Cache-Schlüssels, der mindestens aus der Request-Methode und dem Ziel-URI besteht. Viele eingesetzte Caches speichern jedoch nur `GET`-Antworten, die über den URI indiziert sind.[1] Bei inhaltsausgehandelten Ressourcen nehmen Caches die im `Vary`-Antwortheader angegebenen Request-Header in den Cache-Schlüssel auf.[1] Die meisten zwischengespeicherten Objekte sind `200 (OK)`-Antworten auf `GET`-Anfragen. Weiterleitungen, `404 (Not Found)`-Antworten und `206 (Partial Content)`-Antworten können jedoch ebenfalls gespeichert werden, sofern die Regeln dies erlauben.[1] Nach Abschnitt 3 der RFC 9111 darf ein gemeinsam genutzter Cache eine Antwort nicht speichern, wenn `no-store` gesetzt ist, wenn `private` gesetzt ist und keine geänderte gemeinsame Speicherung erlaubt ist oder wenn die Anfrage einen `Authorization`-Header enthält, ohne dass eine Antwortdirektive die gemeinsame Verwendung ausdrücklich erlaubt. Für die Speicherung sind außerdem eine verstandene Methode, ein endgültiger Statuscode und ein Cache-Indikator erforderlich, etwa `public`, `Expires`, `max-age`, `s-maxage`, eine Cache-Erweiterung oder ein heuristisch cachefähiger Statuscode.[1]

Gespeicherte Antworten befinden sich in einem von zwei Zuständen: frisch (ohne Kontakt zum Origin-Server wiederverwendbar) oder veraltet (eine Validierung am Origin-Server ist zur Auffrischung nötig, sofern nicht ein getrennt betriebener Cache veraltete Inhalte ausliefern darf).[1][7] Die Frische nutzt nicht negative `delta-seconds`-Werte, begrenzt auf `2147483648` (2^31, über 68 Jahre), um Integer-Überläufe zu verhindern.[1] Gemeinsam genutzte Caches melden die verstrichene Speicherzeit über den `Age`-Header. Eine Antwort mit `Cache-Control: max-age=604800` (eine Woche), die ein gemeinsam genutzter Cache einen Tag lang gespeichert hat, wird beispielsweise mit `Age: 86400` ausgeliefert. Für nachgelagerte Clients bleiben dann 518.400 Sekunden Restfrische.[7] Fehlt `Cache-Control`, kann heuristisches Caching Antworten mit einem `Last-Modified`-Header für etwa 10 % der seit der letzten Änderung vergangenen Zeit wiederverwenden.[7] Da das HTTP-Caching-Grundmodell keinen Mechanismus für gezieltes Löschen vorsieht, bieten verwaltete Caches wie CDNs ein Purging außerhalb des Protokolls über Dashboards, API-Aufrufe oder Neustarts. Außerdem können sie eigene Caching-Logik ausführen, etwa Regeln in der Varnish Configuration Language (VCL).[7]

| Header oder Direktive | Geltungsbereich | Funktion im HTTP- und CDN-Caching |
| --- | --- | --- |
| `Cache-Control: max-age` | Private und gemeinsam genutzte Caches | Legt die Frischelebensdauer in Sekunden ab Erzeugung der Antwort fest.[1][7] |
| `Cache-Control: s-maxage` | Gemeinsam genutzte Caches | Legt die Frischelebensdauer speziell für gemeinsam genutzte Caches fest.[1][2] |
| `Cache-Control: private` | Private Caches | Beschränkt die Speicherung personalisierter Antworten auf Caches für einen einzelnen Nutzer.[1][7] |
| `Cache-Control: no-store` | Alle Standard-Caches | Verhindert, dass Caches die Antwort speichern.[1] |
| `Cache-Control: no-cache` | Alle Standard-Caches | Verlangt eine Validierung am Origin-Server, bevor eine gespeicherte Antwort wiederverwendet wird.[1][2] |
| `Age` | Gemeinsam genutzte Caches | Meldet die Sekunden, die seit Erzeugung der Antwort vergangen sind.[1][7] |
| `Expires` | HTTP/1.0 und HTTP/1.1 (veraltet) | Legt das Ablaufdatum des Caches als expliziten Zeitstempel fest.[1][7] |
| `Vary` | Aufbau des Cache-Schlüssels | Listet Request-Header auf, die für die Inhaltsaushandlung in den Cache-Schlüssel einfließen.[1] |

## Gezielte HTTP-Cache-Steuerung und CDN-Cache-Control (RFC 9213)

Content-Delivery-Network-Bereitstellungen stehen oft in mehrstufigen Caching-Topologien neben Origin-Server-Caches, Origin-Netzwerk-Caches und Browser-Caches. Daher braucht man Mittel, um unterschiedliche Caching-Richtlinien gezielt auf jede Cache-Klasse zu richten.[2] `Cache-Control` enthält zwar `s-maxage` für gemeinsam genutzte Caches, doch fehlt ihm eine einheitliche Zielsteuerung für andere Direktiven wie `stale-while-revalidate`.[2] Frühere CDN-Implementierungen stützten sich auf herstellerspezifische Header wie `Surrogate-Control`, was die Interoperabilität zwischen Anbietern stark einschränkte.[2][7]

Im Juni 2022 veröffentlichte die IETF RFC 9213 (Standards Track) mit dem Titel Targeted HTTP Cache Control. Autoren sind S. Ludin (Akamai), M. Nottingham (Fastly) und Y. Wu ([Cloudflare](https://mimirwiki.com/de/wiki/cloudflare)).[2] RFC 9213 legt eine allgemeine Konvention für gezielte `Cache-Control`-Antwortheader fest und definiert `CDN-Cache-Control` speziell für CDN-Caches.[2] Publisher (Inhaltsanbieter), die mit ihrem CDN eine Invalidierungsbeziehung haben, können in `CDN-Cache-Control` längere Lebensdauern festlegen. Gleichzeitig behalten sie in `Cache-Control` kürzere Lebensdauern für Browser und andere Vermittler bei.[2]

Gezielte Cache-Control-Header sind als HTTP-Dictionary-Structured-Fields definiert. Jedes Dictionary-Element ist eine HTTP-Cache-Antwortdirektive (einschließlich Erweiterungsdirektiven), deren Werte auf die Structured-Fields-Typen Boolean, String, Token, Integer oder Decimal abgebildet werden.[2] Da die Fehlerbehandlung von `Cache-Control` abweicht, verwenden Implementierungen für gezielte Felder einen Structured-Fields-Parser. Felder, die leer sind oder einen Parsing-Fehler erzeugen, ignorieren sie und greifen auf andere Cache-Control-Mechanismen zurück.[2]

Jeder Cache, der RFC 9213 umsetzt, pflegt eine geordnete Zielliste mit Header-Namen von höchster bis niedrigster Priorität, etwa `[ExampleCDN-Cache-Control, CDN-Cache-Control]`.[2] Für jede empfangene Antwort wählt der Cache das erste gültige, nicht leere Feld seiner Zielliste aus, das das Caching-Verhalten bestimmt, und ignoriert in dieser Antwort `Cache-Control` und `Expires`.[2] Gezielte Felder, die nicht auf der Zielliste eines Caches stehen, müssen unverändert weitergereicht werden, ohne das Verhalten dieses Caches zu verändern.[2] Unterstützende Caches müssen fünf Direktiven in gezielten Feldern umsetzen: `max-age`, `must-revalidate`, `no-store`, `no-cache` und `private`.[2] Die Rangfolge entspricht der von `Cache-Control`. `no-store` und `no-cache` machen also `max-age` wirkungslos, und unbekannte Erweiterungsdirektiven werden ignoriert.[2]

## Anycast-Dienstverteilung (RFC 4786)

Anycast-Routing, dokumentiert in der IETF Best Current Practice RFC 4786 (BCP 126, Dezember 2006) von J. Abley (Afilias Canada) und K. Lindqvist (Netnod Internet Exchange), macht eine Service-Adresse über zwei oder mehr getrennte Knoten erreichbar. Das Routing-System leitet jede Client-Anfrage an einen dieser Knoten weiter.[5] RFC 4786 beschreibt die Praxis für Internetdienste allgemein und nutzt DNS-Server als Hauptbeispiel.[5] Um Anycast einzusetzen, verknüpft ein Betreiber eine stabile Service-Adresse (IPv4 oder IPv6) mit zwei oder mehr getrennten Anycast-Knoten und macht die Erreichbarkeit dieser Adresse innerhalb eines Routing-Systems bekannt.[5]

Senden Clients Pakete an eine Anycast-Service-Adresse, lenkt das Routing-System die Datagramme abhängig von der Netzwerktopologie und dem Ursprungspunkt der Anfrage zu einem der verfügbaren Knoten.[5] Die topologische Region eines Netzwerks, deren Pakete einen bestimmten Knoten erreichen, heißt Catchment.[5] RFC 4786 unterscheidet zwei Bereitstellungsumfänge: Anycast mit lokalem Geltungsbereich verbreitet Routen über ein Interior Gateway Protocol (IGP), sodass ein Knoten nur innerhalb eines Teils des Routing-Systems sichtbar ist. Anycast mit globalem Geltungsbereich macht die Erreichbarkeit über das Border Gateway Protocol (BGP, RFC 4271) im gesamten globalen Internet bekannt.[5] Anycast kommt ohne Server-Verweise oder Round-Robin-DNS aus. Anwendungen können es bei Bedarf jedoch mit namensbasierter Verteilung kombinieren.[5]

RFC 4786 dokumentiert mehrere betriebliche Einschränkungen, die der Anycast-Dienstverteilung inhärent sind.[5]

- Transaktionszustand und Lebensdauer: Anycast setzt Grenzen für langlebige Transaktionen, serverseitigen Transaktionszustand und die Synchronisation von Daten zwischen Knoten.[5]
- Ungleichmäßige Lastverteilung: Eine feinkörnige Lastverteilung über Anycast-Knoten ist schwer zu erreichen, weil die Routing-Topologie die Größe der Catchments bestimmt. Anfrage- und Datenverkehrslasten bleiben daher meist ungleich auf die Knoten verteilt, obwohl Anycast Ausfallsicherheit und grobkörnige Skalierung unterstützt.[5]
- Verfügbarkeitsüberwachung: Die Messung der Verfügbarkeit ist unter Anycast komplexer, weil die beobachtbare Erreichbarkeit je nach Client-Netzwerk variiert. Die Clientpopulation, die jeder Knoten bedient, ist weder statisch noch zuverlässig deterministisch.[5]

## Standards zur Content-Delivery-Network-Interkonnektion (RFC 6707 und RFC 7336)

Content Delivery Network Interconnection (CDNI) ermöglicht es eigenständigen Content Delivery Networks, zusammenzuarbeiten, sodass ein CDN Inhalte im Auftrag eines anderen CDN an Endnutzer ausliefern kann.[3] Das Wachstum von Video- und Multimedia-Datenverkehr veranlasste kommerzielle CDN-Betreiber, ihre Kapazitäten auszubauen. Viele Network Service Provider (NSPs) betreiben daher eigene CDNs.[3] Da ein einzelnes CDN möglicherweise nicht überall präsent ist oder nicht genügend Ressourcen nahe jedem Netzzugang der Endnutzer hat, bündelt die Verbindung getrennter CDNs Präsenz und Kapazität für die End-to-End-Auslieferung von Content Service Providern (CSPs) an Endnutzer.[3]

Die IETF definierte dieses Problemfeld in RFC 6707 (informational, September 2012, von B. Niven-Jenkins, F. Le Faucheur und N. Bitar) und legte die Gesamtarchitektur in RFC 7336 fest (informational, August 2014, von L. Peterson, B. Davie und R. van Brandenburg). RFC 7336 ersetzt RFC 3466.[3][4] Im CDNI-Modell schließt ein CSP einen Vertrag mit einem autoritativen oder vorgelagerten CDN (`uCDN`). Dieses kann Anfragen selbst bedienen oder die Auslieferung an ein oder mehrere nachgelagerte CDNs (`dCDN`) delegieren, etwa an ein von einem NSP betriebenes CDN. Das letzte nachgelagerte CDN, das den Endnutzer bedient, ist das ausliefernde CDN (Delivering CDN).[3][4]

Im Ablauf einer interkonnektierten Auslieferung kontaktiert ein User Agent zuerst das vorgelagerte CDN. Dieses kann die Anfrage per DNS-Umleitung oder HTTP-Umleitung an ein dem Nutzer näheres nachgelagertes CDN weiterleiten.[3][4] RFC 7336 unterscheidet die iterative CDNI-Request-Umleitung, bei der das vorgelagerte CDN den Client aufgrund lokaler Logik an das Request-Routing-System des nachgelagerten CDN weiterleitet, von der rekursiven CDNI-Request-Umleitung. Bei letzterer fragt das vorgelagerte CDN zuerst die Umleitungsschnittstelle des nachgelagerten CDN ab und übernimmt dessen Antwort. Es kann den Client dabei direkt an einen nachgelagerten Surrogate weiterleiten.[4] Fehlt dem nachgelagerten CDN das angeforderte Objekt, holt es dieses vom vorgelagerten CDN. Dieses holt es bei Bedarf wiederum vom CSP.[3] CDNI-Regeln und Metadaten gelten für eine `CDN-Domain` (ein FQDN, der ein Inhaltsset repräsentiert). Eine `Distinguished CDN-Domain` ist dagegen ausschließlich für den Objektabruf oder die Umleitung zwischen CDNs reserviert und erscheint nie in Client-Anfragen.[4]

| CDNI-Schnittstelle | Zeitpunkt der Operation | Rolle laut RFC 6707 und RFC 7336 |
| --- | --- | --- |
| CDNI Control Interface | Bootstrap- und Trigger-Operationen | Koordiniert administrative Aktionen und umfasst das Trigger Interface, um Metadaten und Inhalte bei Aktionen des CSP vorzupositionieren, neu zu validieren und zu leeren.[3][4] |
| CDNI Request Routing Interface | Synchron und asynchron | Übernimmt die DNS- oder HTTP-Request-Umleitung zwischen vorgelagerten und nachgelagerten CDNs und tauscht dynamische Footprint-Ankündigungen aus.[3][4] |
| CDNI Metadata Interface | Synchron oder asynchron | Tauscht Auslieferungsmetadaten und Auslieferungsrichtlinien aus, die auf CDN-Domains bezogen sind, zwischen verbundenen CDNs.[3][4] |
| CDNI Logging Interface | Echtzeit und offline | Tauscht Auslieferungsprotokolldaten zwischen Peer-CDNs für Abrechnung und betrieblichen Überblick aus.[3][4] |

## Grenzen, Veralterung und Sicherheitsrisiken von Content Delivery Networks

Content-Delivery-Network-Bereitstellungen bringen betriebliche und sicherheitsrelevante Abwägungen mit sich. Sie betreffen die Veralterung von Caches, die Privatsphäre bei gemeinsam genutzten Caches, Ausfälle Dritter und die Integrität von Assets.[1][2][6][7]

Da HTTP ein einheitliches End-to-End-Frischemodell verwendet, kann eine im CDN längere Frischelebensdauer als in nachgelagerten Caches die Effizienz der nachgelagerten Caches senken.[2] RFC 9213 veranschaulicht dieses Zusammenspiel an einer Antwort mit `Age: 1800`, `Cache-Control: max-age=600` und `CDN-Cache-Control: max-age=3600`. Nach 30 Minuten bleibt das Objekt im CDN-Cache frisch, erscheint aber nachgelagerten Caches, die dem Limit von 600 Sekunden unterliegen, bereits als veraltet.[2] Außerdem darf ein getrennt betriebener Cache, der den Origin-Server nicht erreichen kann, unter zulässigen Bedingungen veraltete Antworten ausliefern.[1]

Die Abhängigkeit von einem externen CDN schafft eine Abhängigkeit von der Verfügbarkeit Dritter.[6] MDN Web Docs weist darauf hin, dass Websites, die auf ein Drittanbieter-CDN setzen, fehlerhaft funktionieren, wenn dieses CDN ausfällt, in einer Region blockiert wird oder dauerhaft abgeschaltet wird.[6] Bibliotheken wie Bootstrap oder jQuery von einer externen CDN-Domain zu laden, kann die Leistung in manchen Fällen ebenfalls verschlechtern. Browser müssen zusätzliche DNS-Abfragen und Verbindungsaufbauten zum Drittanbieter-Host durchführen. Außerdem partitionieren moderne Browser HTTP-Caches nach Origin. Dazu nutzen sie Double Keying mit der Identität der verweisenden Website, um Datenschutz- und Timing-Angriffsrisiken zu mindern. Dieselbe Drittanbieter-Bibliothek muss deshalb für jede Website separat heruntergeladen werden.[1][6]

Gemeinsam genutzte CDN-Caches bergen zudem Sicherheits- und Datenisolationsrisiken.[1][6][7] Ein kompromittiertes Drittanbieter-CDN ermöglicht Angreifern, bösartige Inhalte an Besucher abhängiger Websites auszuliefern. Deshalb sind clientseitige Schutzmaßnahmen wie Subresource Integrity (SRI) für statische Assets von Drittanbietern nötig.[6] Speichert ein gemeinsam genutzter Cache personalisierte Antworten, ohne sie mit `Cache-Control: private` zu kennzeichnen, können Daten eines Nutzers anderen Nutzern offenliegen. Das Vorhandensein eines Cookies allein kennzeichnet eine HTTP-Antwort nicht als privat.[7] RFC 9111 nennt außerdem Cache Poisoning, Timing-Angriffe und das Caching sensibler Informationen als zentrale Sicherheitsaspekte von HTTP-Caching-Systemen.[1]

## Häufig gestellte Fragen

### Was ist ein Content Delivery Network (CDN)?

Ein Content Delivery Network (CDN) ist eine geografisch verteilte Gruppe von Servern, die Kopien von Webinhalten speichert und Anfragen von Edge-Standorten nahe den Endnutzern beantwortet. Als verwalteter, gemeinsam genutzter HTTP-Cache zwischen Clients und Origin-Servern senkt ein CDN die Latenz, verringert die Last auf den Origin-Servern und verbessert die Verfügbarkeit. [6][7][8]

### Worin unterscheidet sich CDN-Cache-Control von der Standard-Cache-Control?

Die in RFC 9111 definierten Standard-Direktiven für Cache-Control gelten breit für Browser und gemeinsam genutzte Caches und bieten nur eine eingeschränkte gezielte Steuerung je Ebene. CDN-Cache-Control, im Juni 2022 in RFC 9213 standardisiert, ist ein Dictionary Structured Field, das gezielt auf CDN-Caches gerichtet ist. Publisher können so eigene CDN-Caching-Richtlinien festlegen, während das CDN für diese Antwort Cache-Control und Expires ignoriert. [2][7]

### Was ist BGP-Anycast-Routing nach RFC 4786?

Anycast mit globalem Geltungsbereich über BGP, dokumentiert in RFC 4786 (BCP 126), macht dieselbe IP-Service-Adresse an mehreren getrennten Standorten bekannt. Das Routing-System wählt den Knoten für jede Anfrage anhand seiner Topologie und des Ursprungsorts der Anfrage. Dadurch sind Ausfallsicherheit und grobkörnige Skalierung möglich, ohne Round-Robin-DNS-Verweise zu benötigen. Die Verkehrslast auf die Knoten bleibt jedoch meist ungleich verteilt. [5]

### Was ist CDN-Interkonnektion (CDNI)?

CDN-Interkonnektion (CDNI), beschrieben in RFC 6707 und gerahmt durch RFC 7336, ist eine Beziehung zwischen getrennten CDNs. Ein autoritatives vorgelagertes CDN kann die Inhaltsauslieferung an ein nachgelagertes CDN delegieren, das näher bei den Endnutzern liegt. Sie koordiniert die Auslieferung über vier Schnittstellenbereiche: Control (einschließlich eines Trigger Interface), Request Routing, Metadata und Logging. [3][4]

### Kann ein CDN personalisierte Nutzerdaten offenlegen oder veraltete Inhalte ausliefern?

Ja. Da ein CDN als gemeinsam genutzter Cache arbeitet, kann die Speicherung personalisierter Antworten ohne die Direktive Cache-Control: private die Inhalte eines Nutzers anderen Nutzern zugänglich machen. Cookies allein kennzeichnen eine Antwort nicht als privat. Zudem kann eine im CDN längere Frischelebensdauer als in nachgelagerten Caches dazu führen, dass Antworten bei nachgelagerten Caches bereits veraltet ankommen. [2][7]

### Welche Risiken gehen mit dem Laden statischer Bibliotheken von einem Drittanbieter-CDN einher?

MDN Web Docs nennt drei Nachteile im Vergleich zum Selbsthosting statischer Assets: Ein Ausfall des Drittanbieters, eine regionale Sperre oder eine Abschaltung kann abhängige Websites lahmlegen. Ein kompromittiertes CDN kann bösartige Dateien ausliefern, sofern keine Kontrollen wie Subresource Integrity (SRI) greifen. Getrennte Origins verursachen zusätzlichen Aufwand für DNS-Abfragen und Verbindungsaufbau. Die Cache-Partitionierung im Browser verhindert zudem die Wiederverwendung von Assets über Websites hinweg. [6]

## Zitierfähige Sätze

- Die IETF veröffentlichte RFC 9111 (STD 98) im Juni 2022 als HTTP-Caching-Spezifikation auf dem Standards Track. Sie ersetzt RFC 7234. [1]
- RFC 9213, im Juni 2022 von Autoren von Akamai, Fastly und Cloudflare veröffentlicht, definiert den HTTP-Antwortheader CDN-Cache-Control für CDN-Caches. [2]
- Gemäß RFC 9213 müssen Caches, die ein gezieltes Cache-Control-Feld umsetzen, die Direktiven max-age, must-revalidate, no-store, no-cache und private unterstützen. [2]
- RFC 4786 (BCP 126), veröffentlicht im Dezember 2006, dokumentiert betriebliche Praktiken für die Verteilung von Diensten über mehrere Standorte mittels IPv4- und IPv6-Anycast über IGP oder BGP. [5]
- RFC 6707 (September 2012) und RFC 7336 (August 2014) definieren die Problembeschreibung und das Rahmenwerk für die Content Distribution Network Interconnection (CDNI). RFC 7336 ersetzt RFC 3466. [3][4]
- Moderne Browser partitionieren HTTP-Caches aus Datenschutzgründen nach Origin. Dadurch müssen Bibliotheken von Drittanbieter-CDNs auf jeder Website separat heruntergeladen werden. [6]
- Verwaltete Caches wie CDNs erlauben das gezielte Löschen gespeicherter Antworten über Dashboards, API-Aufrufe oder Neustarts. Diese Möglichkeit liegt außerhalb der HTTP-Caching-Grundspezifikation. [7]
- Stand 2026-11-23 cacht Amazon CloudFront Objekte standardmäßig 24 Stunden lang an Edge-Standorten, mit einer Mindestablaufzeit von 0 Sekunden und ohne festes Maximum. [8]

## Zeitleiste

- 2006-12: Die IETF veröffentlicht RFC 4786 (BCP 126), Operation of Anycast Services, das lokale IGP- und globale BGP-Anycast-Praktiken dokumentiert. [5]
- 2012-09: Die IETF veröffentlicht RFC 6707, Content Distribution Network Interconnection (CDNI) Problem Statement, das vier CDNI-Schnittstellen abgrenzt. [3]
- 2014-08: Die IETF veröffentlicht RFC 7336, Framework for Content Distribution Network Interconnection (CDNI), das RFC 3466 ersetzt. [4]
- 2022-06: Die IETF veröffentlicht RFC 9111 (STD 98), HTTP Caching, das RFC 7234 ersetzt, zusammen mit RFC 9213, Targeted HTTP Cache Control, das den HTTP-Antwortheader CDN-Cache-Control standardisiert. [1][2]

## Quellen

1. RFC 9111: HTTP Caching. Internet Engineering Task Force (IETF). veröffentlicht 2022-06. https://www.rfc-editor.org/rfc/rfc9111.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. RFC 9213: Targeted HTTP Cache Control. Internet Engineering Task Force (IETF). veröffentlicht 2022-06. https://www.rfc-editor.org/rfc/rfc9213.txt (geprüft 2026-11-23; tier 1: government or public registry)
3. RFC 6707: Content Distribution Network Interconnection (CDNI) Problem Statement. Internet Engineering Task Force (IETF). veröffentlicht 2012-09. https://www.rfc-editor.org/rfc/rfc6707.txt (geprüft 2026-11-23; tier 1: government or public registry)
4. RFC 7336: Framework for Content Distribution Network Interconnection (CDNI). Internet Engineering Task Force (IETF). veröffentlicht 2014-08. https://www.rfc-editor.org/rfc/rfc7336.txt (geprüft 2026-11-23; tier 1: government or public registry)
5. RFC 4786: Operation of Anycast Services. Internet Engineering Task Force (IETF). veröffentlicht 2006-12. https://www.rfc-editor.org/rfc/rfc4786.txt (geprüft 2026-11-23; tier 1: government or public registry)
6. CDN - Glossary | MDN. MDN Web Docs. veröffentlicht 2025-07-11. https://developer.mozilla.org/en-US/docs/Glossary/CDN (geprüft 2026-11-23; tier 3: official site)
7. HTTP caching - HTTP | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching (geprüft 2026-11-23; tier 3: official site)
8. What is Amazon CloudFront? - Amazon CloudFront. Amazon Web Services. https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Content Delivery Network." Version c9703c92, 2026-11-25. https://mimirwiki.com/de/wiki/content-delivery-network

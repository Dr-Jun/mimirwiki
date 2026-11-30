---
title: "Web Bot Auth"
subtitle: "Kryptografisches Authentifizierungsprotokoll für automatisierte HTTP-Clients und KI-Agenten auf Basis von HTTP-Nachrichtensignaturen nach RFC 9421"
canonical_url: https://mimirwiki.com/de/wiki/web-bot-auth
language: de
page_class: anchor
revision_sha256: 04ef46568997e75f52a3aa8a659a659ecafcb8e1f90b819bda91b6078449e775
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/web-bot-auth.md
  txt: https://mimirwiki.com/de/wiki/web-bot-auth.txt
  json: https://mimirwiki.com/de/wiki/web-bot-auth.json
  jsonld: https://mimirwiki.com/de/wiki/web-bot-auth.jsonld
translations:
  en: https://mimirwiki.com/wiki/web-bot-auth
  ko: https://mimirwiki.com/ko/wiki/web-bot-auth
  ja: https://mimirwiki.com/ja/wiki/web-bot-auth
  zh: https://mimirwiki.com/zh/wiki/web-bot-auth
  es: https://mimirwiki.com/es/wiki/web-bot-auth
  fr: https://mimirwiki.com/fr/wiki/web-bot-auth
  pt: https://mimirwiki.com/pt/wiki/web-bot-auth
  ru: https://mimirwiki.com/ru/wiki/web-bot-auth
  it: https://mimirwiki.com/it/wiki/web-bot-auth
  hi: https://mimirwiki.com/hi/wiki/web-bot-auth
  ar: https://mimirwiki.com/ar/wiki/web-bot-auth
---

# Web Bot Auth

> Web Bot Auth ist ein kryptografisches Authentifizierungsprotokoll für automatisierte HTTP-Clients wie Crawler und KI-Agenten auf Basis von HTTP-Nachrichtensignaturen nach RFC 9421. Clients signieren ausgehende Anfragen mit einem privaten Schlüssel und veröffentlichen ihre öffentlichen Schlüssel in einem JWKS-Verzeichnis, üblicherweise unter /.well-known/http-message-signatures-directory. Damit können Server die Identität der Clients überprüfen. Die IETF-Arbeitsgruppe webbotauth entwickelt die Spezifikation.

Web Bot Auth ist ein kryptografisches Authentifizierungsprotokoll, mit dem automatisierte HTTP-Clients wie Webcrawler und KI-Agenten ausgehende Anfragen mit HTTP-Nachrichtensignaturen nach RFC 9421 signieren können, damit Webserver ihre Identität überprüfen können. Automatisierte Clients fügen ihren Anfragen die Header `Signature`, `Signature-Input` und `Signature-Agent` hinzu und veröffentlichen ihre öffentlichen Signaturschlüssel in einem per HTTPS bereitgestellten Verzeichnis im Format JSON Web Key Set (JWKS), üblicherweise unter der Well-Known-URI /.well-known/http-message-signatures-directory. Die Arbeitsgruppe Web Bot Auth (webbotauth) der Internet Engineering Task Force (IETF) entwickelt die für den Standards Track vorgesehene Spezifikation im Entwurf draft-ietf-webbotauth-httpsig-protocol, den Thibault Meunier von Cloudflare und Sandor Major von Google verfasst haben. Cloudflare nahm Web Bot Auth mit Ed25519-Signaturschlüsseln im Juli 2025 in sein Verified Bots Program auf.

**Auch bekannt als:** webbotauth, HTTP-Nachrichtensignaturen für automatisierten Datenverkehr, Web Bot Auth nach RFC 9421

## Wichtige Fakten

- **Zugrunde liegender Standard:** RFC 9421 (HTTP Message Signatures, Februar 2024) [1]
- **Normungsgremium:** IETF-Arbeitsgruppe Web Bot Auth (webbotauth) [2]
- **Aktueller Spezifikationsentwurf:** draft-ietf-webbotauth-httpsig-protocol-01 (29. Oktober 2026) (Stand 2026-11-23) [4]
- **Well-Known-Pfad des Schlüsselverzeichnisses:** /.well-known/http-message-signatures-directory [9]
- **Wichtigste HTTP-Header:** Signature, Signature-Input, Signature-Agent [9]

## Grunddaten

- **Typ:** Kryptografisches HTTP-Authentifizierungsprotokoll für automatisierte Clients [5]
- **Zugrunde liegender Standard:** RFC 9421: HTTP Message Signatures (Februar 2024) [1]
- **Arbeitsgruppe:** IETF-Arbeitsgruppe Web Bot Auth (webbotauth), Bereich Web and Internet Transport (Stand 2026-11-23) [2]
- **Vorsitz der Arbeitsgruppe:** David Schinazi, Rifaat Shekh-Yusef (Stand 2026-11-23) [2]
- **Autoren der Spezifikation:** Thibault Meunier (Cloudflare), Sandor Major (Google) (Stand 2026-11-23) [4]
- **Aktueller Entwurf:** draft-ietf-webbotauth-httpsig-protocol-01 (veröffentlicht am 29. Oktober 2026) (Stand 2026-11-23) [4]
- **Pfad des Schlüsselverzeichnisses:** /.well-known/http-message-signatures-directory [9]
- **Medientyp des Verzeichnisses:** application/http-message-signatures-directory+json [4]
- **Von Cloudflare unterstützter Algorithmus:** Ed25519 (JSON Web Key vom Typ OKP) (Stand 2026-10-08) [9]
- **Status des Entwurfs:** Aktiver IETF-Internet-Draft (Standards Track vorgesehen) (Stand 2026-11-23) [4]
- **Referenz-Repository:** github.com/cloudflare/web-bot-auth (Apache-2.0-Lizenz) [12]

## Was ist Web Bot Auth?

Web Bot Auth ist ein Protokoll zur kryptografischen Authentifizierung automatisierter HTTP-Clients. Dazu zählen Suchmaschinen-Crawler, Webarchive, Programme zur Linkprüfung, Crawler zur Erfassung von KI-Trainingsdaten und KI-Agenten, die im Auftrag von Endnutzern handeln.[2][5] Das Protokoll baut auf RFC 9421 auf, der im Februar 2024 veröffentlichten IETF-Spezifikation auf dem Standards Track für HTTP-Nachrichtensignaturen. Sie ermöglicht separate digitale Signaturen über ausgewählte Bestandteile einer HTTP-Nachricht.[1][4] Web Bot Auth arbeitet ausschließlich auf der HTTP-Ebene. Die Transportschicht und der TLS-Stack bleiben unverändert, sodass Signaturen auch über Reverse-Proxys, Gateways und andere HTTP-Vermittler hinweg überprüfbar bleiben.[1][5]

Herkömmliche Verfahren zur Bot-Identifizierung haben betriebliche und sicherheitstechnische Nachteile.[2][5] Beliebige Clients können `User-Agent`-Kennungen fälschen. Die Kennung verliert zudem an Aussagekraft, wenn ein automatisierter Browser wie Chromium eine übliche Browserkennung sendet, damit die Seite korrekt dargestellt wird.[5] IP-Freigabelisten müssen über mehrere Cloud-Plattformen hinweg gepflegt werden, auf denen IP-Adressen über mehrere Ebenen hinweg zugeordnet sind. Eigene IP-Adressblöcke verursachen Anschaffungskosten, erfordern Fachwissen bei der Einrichtung und setzen eine bereits aufgebaute Reputation voraus.[5] Gemeinsam genutzte Geheimnisse wie OAuth-Bearer-Token erfordern eine separate Einrichtung für jede Website und erschweren den Schlüsselwechsel im Maßstab des Webs.[5]

`draft-ietf-webbotauth-httpsig-protocol` nennt für Web Bot Auth zwei Ziele und zwei Randbedingungen.[5] Die Ziele sind, das Vertrauen in die Identität eines Bots über mehrere Anfragen hinweg aufrechtzuerhalten und Signaturschlüssel optional an einen externen Bezugspunkt wie einen Domainnamen zu binden.[5] Der Betrieb soll sowohl für automatisierte Clients als auch für Websites einfach bleiben, und zwischen Client und Ursprungsserver darf keine vorab eingerichtete Beziehung erforderlich sein.[5] Cloudflare stellte diesen Ansatz am 15. Mai 2025 öffentlich vor und nahm HTTP-Nachrichtensignaturen am 1. Juli 2025 in sein Verified Bots Program auf.[10][11]

## Wie Web Bot Auth HTTP-Anfragen signiert und überprüft

Web Bot Auth verwendet die in RFC 9421 definierten separaten Signaturen, um ausgehende HTTP-Anfragen zu authentifizieren, ohne Nachrichtenheader in der Nutzlast eines separaten Tokens zu duplizieren.[1][5] Ein automatisierter Client wählt HTTP-Headerfelder und abgeleitete Komponenten aus, serialisiert sie nach den Regeln von RFC 9421 zu einer kanonischen Signaturbasis und berechnet mit einem privaten Schlüssel des Bot-Anbieters eine digitale Signatur.[1][5] RFC 9421 definiert unter anderem RSASSA-PSS mit SHA-512, RSASSA-PKCS1-v1_5 mit SHA-256, HMAC mit SHA-256, ECDSA mit den Kurven P-256 und P-384 sowie EdDSA mit der Kurve edwards25519 (Ed25519).[1] Die Testvektoren in `draft-ietf-webbotauth-httpsig-protocol-01` decken RSASSA-PSS mit SHA-512 und Ed25519 ab. Cloudflares Implementierung im Produktivbetrieb unterstützt Ed25519.[4][9]

Signierte Anfragen enthalten drei zentrale HTTP-Headerfelder.[1][9] `Signature-Input` listet die von der Signatur erfassten Nachrichtenkomponenten und die Signaturmetadaten auf. `Signature` enthält die Base64-kodierten Signaturbytes, und `Signature-Agent` gibt die HTTPS-URL an, unter der das Verzeichnis der öffentlichen Schlüssel des Clients abrufbar ist.[1][4][5][9] Da Signaturen nach RFC 9421 den HTTP-Nachrichtenkörper nicht direkt erfassen, verwenden Anwendungen, die dessen Integrität prüfen müssen, den Header `Content-Digest` mit einem kryptografischen Hashwert des Inhalts.[1][9] RFC 9421 definiert außerdem den optionalen Header `Accept-Signature`, mit dem ein Empfänger Signaturen für nachfolgende HTTP-Nachrichten anfordern kann.[1]

Standardisierte Metadatenparameter in `Signature-Input` begrenzen den Geltungsbereich und die Gültigkeitsdauer einer Signatur.[1][5][9]

| Parameter oder Header | Funktion in Web Bot Auth |
| --- | --- |
| `Signature-Agent` | Enthält die HTTPS-URL des Verzeichnisses der öffentlichen Schlüssel des Clients, sodass es direkt anhand der Anfrage ermittelt werden kann.[4][5] |
| `Signature-Input` | Listet die erfassten HTTP-Komponenten (etwa `@authority` und `signature-agent`) sowie die Signaturmetadaten auf.[1][9] |
| `Signature` | Enthält die separate kryptografische Signatur über die kanonische Signaturbasis.[1][9] |
| `tag` | Kennzeichnet den Anwendungskontext. Cloudflares Implementierung verwendet `web-bot-auth` für Bot-Anfragen und `http-message-signatures-directory` für signierte Verzeichnisantworten.[9] |
| `keyid` | Enthält den Base64url-kodierten Fingerabdruck des JSON Web Key (JWK), der den öffentlichen Schlüssel zur Signaturprüfung identifiziert.[5][9] |
| `created` und `expires` | Legen Unix-Zeitstempel fest, die das Gültigkeitsfenster der Signatur begrenzen und so das Risiko von Replay-Angriffen verringern.[5][9] |
| `nonce` | Gibt einen optionalen Wert pro Anfrage an, der Replay-Angriffe erschweren soll.[9] |

## Schlüsselverzeichnisse und Vertrauensmodell von Web Bot Auth

Bei Web Bot Auth werden öffentliche Signaturschlüssel in einem per HTTPS bereitgestellten Verzeichnis im Format JSON Web Key Set (JWKS) veröffentlicht. Prüfende Stellen können die Schlüssel anhand des Headers `Signature-Agent` direkt aus der Anfrage ermitteln.[4][5][6] Frühere Einzelentwürfe (`draft-meunier-http-message-signatures-directory`, zuletzt in Revision 05 vom 2. März 2026) spezifizierten das Verzeichnisformat separat, bevor die Arbeitsgruppe die Schlüsselermittlung in `draft-ietf-webbotauth-httpsig-protocol` integrierte.[3][4][6] Der Entwurf registriert den Medientyp `application/http-message-signatures-directory+json` und die Well-Known-URI `/.well-known/http-message-signatures-directory`.[4] Nach RFC 8615 ist das Pfadpräfix `/.well-known/` im Wurzelverzeichnis eines HTTP- oder HTTPS-Ursprungs reserviert. Die Bereitstellung des Schlüsselverzeichnisses unter diesem Pfad bindet den Schlüsselsatz daher an den Domainbetreiber.[5][7]

Im Vertrauensmodell von `draft-ietf-webbotauth-httpsig-protocol-01` dient die verifizierte HTTPS-URL aus `Signature-Agent` als dauerhafte Kennung des Agenten.[5] Solange die URL aus `Signature-Agent` nicht abgerufen wurde, bleibt die Identitätsangabe ungeprüft. Prüfende Stellen dürfen Zugriffsregeln erst anwenden, nachdem sie die URL über TLS abgerufen und die Anfragesignatur mit einem vom Verzeichnis gelieferten Schlüssel überprüft haben.[5] Die Identität ist an die URL gebunden, während `keyid` einen einzelnen Schlüssel auswählt. Ein Betreiber kann daher die Schlüssel wechseln, ohne die Kontinuität der Identität zu unterbrechen, indem er den neuen Schlüssel neben dem bestehenden veröffentlicht und den alten später entfernt.[5] Liegt der prüfenden Stelle ein Schlüssel direkt vor, ohne dass sie eine URL abgerufen hat, erfolgt die Zuordnung anhand des Fingerabdrucks in `keyid`. Dieser bleibt beim Schlüsselwechsel nicht erhalten.[5]

Der Abruf eines Schlüsselverzeichnisses über TLS belegt, dass der in der URL genannte Host den Schlüsselsatz zum Zeitpunkt des Abrufs bereitgestellt hat. Eine gültige Anfragesignatur weist nach, dass der Inhaber eines dieser Schlüssel die erfassten Komponenten signiert hat.[5] Damit Dritte das Verzeichnis eines anderen Betreibers nicht spiegeln und dessen Schlüssel als die eigenen ausgeben können, können Verzeichnisantworten HTTP-Nachrichtensignaturen enthalten, die den Besitz jedes zu den aufgeführten öffentlichen Schlüsseln gehörenden privaten Schlüssels nachweisen.[4][9] Erhält eine prüfende Stelle Verzeichniseinträge aus mehreren Quellen, hat der neuere Eintrag Vorrang. Maßgeblich ist der `created`-Zeitstempel der Verzeichnissignatur oder der Zeitpunkt, zu dem die prüfende Stelle den Eintrag selbst abgerufen hat.[5] Die Prüfung weist die kryptografische Kontinuität und den Schlüsselbesitz nach. Ob ein Betreiber vertrauenswürdig ist oder auf die Website zugreifen darf, entscheidet der Ursprungsserver anhand seiner eigenen Regeln.[5]

## Standardisierung von Web Bot Auth durch die IETF

Die Arbeitsgruppe Web Bot Auth (`webbotauth`) der Internet Engineering Task Force (IETF) standardisiert das Protokoll im Bereich Web and Internet Transport (`wit`).[2] Mit Stand vom 23. November 2026 ist die Arbeitsgruppe auf Grundlage des genehmigten Mandats `charter-ietf-webbotauth-01` aktiv. David Schinazi und Rifaat Shekh-Yusef führen den Vorsitz, Mike Bishop ist Area Director.[2] Das Mandat sieht drei Kategorien von Dokumenten vor. Spezifikationen auf dem Standards Track sollen automatisierte Clients gegenüber Websites authentifizieren, die sich an menschliche Nutzer richten. Weitere Spezifikationen auf dem Standards Track sollen zusätzliche Metadaten über anfragende Bots über verbreitete Kennungen wie Domainnamen oder URLs übermitteln. Dokumente der Kategorien Best Current Practice oder Informational sollen die verschiedenen Betriebsphasen, die Schlüsselverwaltung, Fragen der Einführung und die Auswirkungen auf die Offenheit des Webs behandeln.[2] Die Arbeitsgruppe stimmt sich mit den Arbeitsgruppen AIPREF, HTTPBIS, OAUTH, TLS und WIMSE ab.[2]

Mit Stand vom 23. November 2026 hat die Arbeitsgruppe einen Internet-Draft als Arbeitsgruppenentwurf angenommen. `draft-ietf-webbotauth-httpsig-protocol-01` ("HTTP Message Signatures for automated traffic") wurde von Thibault Meunier von [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare) und Sandor Major von Google verfasst.[3][4][5] Die 44-seitige Revision `-01`, veröffentlicht am 29. Oktober 2026 und gültig bis zum 2. Mai 2027, ersetzt die frühere Reihe von Einzelentwürfen `draft-meunier-webbotauth-httpsig-protocol`, die nach dem 2. März 2026 ihrerseits `draft-meunier-web-bot-auth-architecture-05` abgelöst hatte.[3][4][5] Laut Mandat sollten die Standards-Track-Spezifikationen zur Authentifizierung und zu Bot-Informationen im April 2026 beim IESG eingereicht werden. Für die Einreichung des Best-Current-Practice-Dokuments zum Betrieb war August 2026 vorgesehen.[2]

Neben dem angenommenen Protokollentwurf waren auf der Dokumentseite von `webbotauth` mit Stand vom 23. November 2026 14 verwandte Einzelentwürfe aufgeführt.[3] Die Vorschläge untersuchen ergänzende Verfahren, darunter Bot-Register und Signature Agent Cards (`draft-meunier-webbotauth-registry-04`), signierte Header mit Agenten-Metadaten (`draft-vilgalys-webbotauth-signed-agent-metadata-00`), bereitgestellte Schlüsselverzeichnisse (`draft-singh-webbotauth-hosted-directories-00`), anonyme Bot-Authentifizierung (`draft-rescorla-anonymous-webbotauth-01`), die Meldung von Prüfergebnissen (`draft-suresh-webbotauth-verification-outcome-00`), bewährte Vorgehensweisen für Crawler (`draft-illyes-webbotauth-cbcp-01`) und die Veröffentlichung von IP-Adressbereichen im JSON-Format (`draft-illyes-webbotauth-jafar-01`).[3] Diese Internet-Drafts sind weiterhin in Arbeit und haben keinen formalen RFC-Status bei der IETF.[5][6]

## Cloudflares Implementierung und Werkzeuge für Web Bot Auth

Web Bot Auth wird in Cloudflares Verified Bots Program produktiv eingesetzt. Das Programm unterstützt HTTP-Nachrichtensignaturen seit dem 1. Juli 2025.[9][10] Laut der am 8. Oktober 2026 aktualisierten Entwicklerdokumentation von Cloudflare umfasst die Einrichtung vier Schritte. Zuerst wird ein Ed25519-Schlüsselpaar erzeugt und der öffentliche Schlüssel in einen JWK umgewandelt (`kty: "OKP"`, `crv: "Ed25519"`, `x` als Base64url ohne Padding). Danach wird ein signiertes JWKS-Verzeichnis per HTTPS unter `/.well-known/http-message-signatures-directory` bereitgestellt. Anschließend werden der Bot und die Verzeichnis-URL im Cloudflare-Dashboard mit der Prüfmethode `Request Signature` registriert. Im letzten Schritt werden ausgehende Anfragen signiert.[9] Verzeichnisantworten müssen `Content-Type: application/http-message-signatures-directory+json` setzen und für jeden Ed25519-Schlüssel eine HTTP-Nachrichtensignatur enthalten. Die Signatur muss `@authority;req` erfassen und die Parameter `tag="http-message-signatures-directory"`, `keyid`, `created` und `expires` enthalten.[9]

Mit Stand vom 8. Oktober 2026 orientiert sich Cloudflares Anfrageprüfung an früheren Entwurfsfassungen (`draft-meunier-web-bot-auth-architecture-02` und `draft-meunier-http-message-signatures-directory-03`) und setzt bestimmte Einschränkungen durch.[9] Ausgehende Anfragen müssen `Signature-Agent` als strukturierte Zeichenfolge in doppelten Anführungszeichen mit einer `https://`-URI enthalten. In `Signature-Input` müssen sie `signature-agent` und mindestens `@authority` aufführen, für Komponentenwerte ausschließlich ASCII-Zeichen verwenden und `tag="web-bot-auth"` setzen.[9] Cloudflare lehnt die in späteren Entwürfen eingeführte Dictionary-Syntax für `Signature-Agent` ab, unterstützt `@query-params` und `@status` nicht und lässt die Prüfung fehlschlagen, wenn `Signature-Input` die Komponentenparameter `sf`, `bs`, `key`, `req` oder `name` aus RFC 9421 verwendet.[9] Cloudflare empfiehlt, eine `nonce` mitzusenden. Mit Stand vom 8. Oktober 2026 prüft das System Nonces jedoch nicht und speichert bereits empfangene Nonces auch nicht in einer Datenbank. Um das Zeitfenster für Replay-Angriffe zu begrenzen, empfiehlt Cloudflare kurze Gültigkeitsintervalle bis `expires`, etwa eine Minute.[9] Betreiber können die Formatierung und Prüfung von Anfragen unter `https://crawltest.com/cdn-cgi/web-bot-auth` testen. Der Endpunkt liefert HTTP 200 bei erfolgreicher Verifizierung mit einem bekannten Schlüssel, HTTP 401 bei unbekannten Schlüsseln oder fehlgeschlagener Verifizierung und HTTP 400 bei fehlerhaft formatierten Nachrichten.[9]

Cloudflare dokumentiert außerdem ein experimentelles Verfahren zur Weitergabe von Vertrauen, das den in RFC 7239 definierten Header `Forwarded` nutzt, um die Identität des Bot-Betreibers und dessen Zusagen zur Inhaltsnutzung über Vermittler hinweg zu übermitteln. Ein Syntaxbeispiel ist `Forwarded: for="openai";use="reference"`. Cloudflare weist darauf hin, dass sich die Funktion ändern kann.[9] Websitebetreiber, die Signaturen am Ursprungsserver prüfen wollen, können den Cloudflare-Support bitten, Cloudflares Signaturprüfung für ihre Zone zu deaktivieren. Dadurch setzt diese Prüfung `cf.bot_management.verified_bot` nicht mehr, und für die Verifizierung von Bots kommen wieder Verfahren wie die Reverse-DNS-Prüfung zum Einsatz.[9]

Cloudflare pflegt unter `github.com/cloudflare/web-bot-auth` ein Open-Source-Repository unter der Apache-2.0-Lizenz. Es enthält TypeScript-Pakete (`http-message-sig`, `jsonwebkey-thumbprint`, `web-bot-auth`) und Rust-Crates (`web-bot-auth`, `http-signature-directory`) und hatte mit Stand vom 23. November 2026 188 Sterne und 52 Forks.[12] Das Repository enthält Beispiele für die Signaturerstellung und -prüfung mit Browsererweiterungen, Rust, einem Caddy-Plugin und Cloudflare Workers. Daneben gibt es einen Testendpunkt von Cloudflare Research unter `http-message-signatures-example.research.cloudflare.com`.[12] Laut Dokumentation wurde die Software keinem Audit unterzogen.[12]

## Anwendungsbereich, Sicherheit und Grenzen von Web Bot Auth

Web Bot Auth dient der kryptografischen Authentifizierung automatisierter HTTP-Clients, die auf Webinhalte zugreifen, die vorwiegend für Menschen bestimmt sind. Das Mandat der IETF-Arbeitsgruppe `webbotauth` nimmt mehrere verwandte Aufgaben ausdrücklich vom Anwendungsbereich aus.[2] Dazu gehören die Authentifizierung beim Zugriff auf maschinenorientierte HTTP-APIs oder Schnittstellen zwischen Agenten, die Authentifizierung des Endnutzers hinter einem Agenten, Protokolle außerhalb von HTTP, nicht kryptografische Identifizierungsverfahren, die Definition eines Vokabulars für Bot-Absichten, die Erfassung oder Bewertung der Reputation von Bots und die Erkennung von Bots, die sich bewusst nicht authentifizieren.[2] Einen anderen Zweck erfüllt das im September 2022 als RFC 9309 standardisierte Robots Exclusion Protocol ([robots.txt](https://mimirwiki.com/de/wiki/robots-txt)). Es legt für jede `user-agent`-Kennung freiwillig zu befolgende Crawling-Regeln fest und stellt ausdrücklich klar, dass diese Regeln keine Zugriffsberechtigung darstellen.[8]

Die kryptografische Prüfung mit Web Bot Auth hat klar definierte Sicherheitsgrenzen.[5] Eine gültige Signatur bestätigt lediglich, dass die Anfrage mit einem Schlüssel signiert wurde, dessen öffentlicher Teil unter der abgerufenen `Signature-Agent`-URL veröffentlicht wurde. Sie bescheinigt weder unbedenkliches Verhalten des Betreibers noch die Berechtigung für eine bestimmte Anfrage.[5] Das Protokoll hindert einen Client nicht daran, eine URL aufzugeben und eine andere einzurichten. Es ist für Betreiber ausgelegt, die über mehrere Anfragen hinweg als dieselben Betreiber erkannt werden wollen.[5] Signierte Anfragen bleiben innerhalb ihres Gültigkeitsfensters anfällig für Replay-Angriffe. Betreiber begrenzen das Risiko durch die Auswahl der signierten Komponenten und ein kurzes Intervall zwischen `created` und `expires`.[5][9]

Die Schlüsselermittlung anhand der Anfrage bringt betriebliche Risiken mit sich, die in den Abschnitten zu Sicherheit und Datenschutz von `draft-ietf-webbotauth-httpsig-protocol-01` behandelt werden.[4] Da prüfende Server beliebige HTTPS-URLs abrufen, die in eingehenden Anfragen per `Signature-Agent` angegeben werden, müssen sie sich gegen Server-Side Request Forgery (SSRF) schützen und den Ressourcenverbrauch beim Verzeichnisabruf sowie die Zwischenspeicherung begrenzen.[4] Die Spezifikation behandelt außerdem TLS-Anforderungen, Maßnahmen bei kompromittierten Schlüsseln, die Vermeidung gemeinsam genutzter Geheimnisse und wiederverwendeter Schlüssel, den Umgang mit Testsignaturen oder statischen Signaturen, das Zusammenspiel mit Reverse-Proxys sowie die Auswirkungen von Client-Identifizierung, der Verknüpfung von Anfragen und Verzeichniszugriffsmustern auf den Datenschutz.[4] Das Mandat von `webbotauth` verlangt darüber hinaus, den betrieblichen Mehraufwand für Bot-Clients und Websites zu berücksichtigen und Architekturengpässe zu vermeiden.[2]

## Häufig gestellte Fragen

### Was ist Web Bot Auth?

Web Bot Auth ist ein Authentifizierungsprotokoll auf der HTTP-Ebene. Automatisierte Clients wie Webcrawler und KI-Agenten können damit ausgehende Anfragen mithilfe von HTTP-Nachrichtensignaturen nach RFC 9421 kryptografisch signieren. Server prüfen diese Signaturen mit öffentlichen Schlüsseln, die in einem Verzeichnis im Format JSON Web Key Set veröffentlicht sind. [1][4][5]

### Wie findet ein Server bei Web Bot Auth die öffentlichen Schlüssel eines Bots?

Eine signierte Anfrage enthält den Header Signature-Agent mit der HTTPS-URL des Schlüsselverzeichnisses des Bots. Server rufen das JSON Web Key Set über diese URL ab, meist unter /.well-known/http-message-signatures-directory, und wählen den passenden Schlüssel anhand des Fingerabdrucks im Parameter keyid aus. [4][5][9]

### Ist Web Bot Auth ein offizieller RFC-Standard der IETF?

Mit Stand vom 23. November 2026 arbeitet die IETF-Arbeitsgruppe Web Bot Auth (webbotauth) weiter an dem Protokoll. Die zentrale Spezifikation draft-ietf-webbotauth-httpsig-protocol-01 wurde am 29. Oktober 2026 als Internet-Draft auf dem Standards Track veröffentlicht. Eine Veröffentlichung als RFC steht noch aus. [2][4][5]

### Welche kryptografischen Schlüssel unterstützt Cloudflare für Web Bot Auth?

Mit Stand vom 8. Oktober 2026 unterstützt Cloudflares Web-Bot-Auth-Integration Ed25519-Signaturschlüssel, die unter /.well-known/http-message-signatures-directory als JSON Web Keys vom Typ OKP veröffentlicht werden. Verzeichnisantworten müssen für jeden Ed25519-Schlüssel eine HTTP-Nachrichtensignatur enthalten, die den Schlüsselbesitz nachweist. [9]

### Wie ermöglicht Web Bot Auth einen Schlüsselwechsel, ohne dass der Bot seine Identität verliert?

In draft-ietf-webbotauth-httpsig-protocol-01 dient die verifizierte HTTPS-URL aus Signature-Agent als Kennung des Agenten, während keyid den einzelnen Schlüssel auswählt. Beim Schlüsselwechsel veröffentlicht der Betreiber den neuen öffentlichen Schlüssel neben dem bestehenden im Verzeichnis und entfernt anschließend den alten. Die Identität bleibt unter derselben URL erhalten. [5]

### Ersetzt Web Bot Auth robots.txt oder authentifiziert es Endnutzer?

Nein. Das Robots Exclusion Protocol (RFC 9309) definiert freiwillig zu befolgende Zugriffsregeln für Crawler. Web Bot Auth überprüft auf kryptografischem Weg die Identität automatisierter Clients. Das Mandat der IETF-Arbeitsgruppe webbotauth schließt die Authentifizierung von Endnutzern ausdrücklich aus. [2][8]

## Zitierfähige Sätze

- Web Bot Auth verwendet die in RFC 9421 (HTTP Message Signatures, veröffentlicht im Februar 2024) definierten separaten digitalen Signaturen zur Authentifizierung automatisierter HTTP-Anfragen. [1][4]
- Mit Stand vom 23. November 2026 arbeitet die IETF-Arbeitsgruppe Web Bot Auth (webbotauth) im Bereich Web and Internet Transport auf Grundlage des genehmigten Mandats charter-ietf-webbotauth-01. [2]
- Der angenommene Arbeitsgruppenentwurf draft-ietf-webbotauth-httpsig-protocol-01 wurde am 29. Oktober 2026 von Thibault Meunier von Cloudflare und Sandor Major von Google veröffentlicht. [4][5]
- In draft-ietf-webbotauth-httpsig-protocol-01 dient die verifizierte HTTPS-URL aus Signature-Agent als Kennung des Agenten und ermöglicht einen Schlüsselwechsel bei gleichbleibender Identität. [5]
- draft-ietf-webbotauth-httpsig-protocol-01 definiert die Well-Known-URI /.well-known/http-message-signatures-directory und den Medientyp application/http-message-signatures-directory+json für die Veröffentlichung von Schlüsselverzeichnissen im JWKS-Format. [4][7]
- Cloudflare nahm HTTP-Nachrichtensignaturen (Web Bot Auth) am 1. Juli 2025 in sein Verified Bots Program auf. [10]
- Mit Stand vom 8. Oktober 2026 unterstützt Cloudflares Implementierung von Web Bot Auth Ed25519-Schlüssel und verlangt signierte Verzeichnisantworten über HTTPS unter /.well-known/http-message-signatures-directory. [9]
- Cloudflare pflegt unter github.com/cloudflare/web-bot-auth quelloffene Bibliotheken und Beispiele für Web Bot Auth in TypeScript und Rust unter der Apache-2.0-Lizenz. [12]

## Zeitleiste

- 2024-02: Die IETF veröffentlicht RFC 9421 (HTTP Message Signatures) als Spezifikation auf dem Standards Track. [1]
- 2025-05-15: Cloudflare veröffentlicht einen ersten Vorschlag von Thibault Meunier und Mari Galicer zur Verifizierung des Datenverkehrs von Bots und KI-Agenten mit kryptografischen HTTP-Signaturen. [11]
- 2025-07-01: Cloudflare nimmt HTTP-Nachrichtensignaturen in sein Verified Bots Program auf. [10]
- 2026-03-02: Thibault Meunier und Sandor Major veröffentlichen jeweils Revision 05 von draft-meunier-web-bot-auth-architecture und draft-meunier-http-message-signatures-directory. Diese Fassungen werden später durch die Protokoll- und Verzeichnisentwürfe für webbotauth abgelöst. [3][6]
- 2026-10-08: Cloudflare aktualisiert seine Entwicklerdokumentation zu Web Bot Auth. Sie behandelt Ed25519-Schlüsselverzeichnisse, das Signieren von Anfragen und die experimentelle Unterstützung für den Header Forwarded nach RFC 7239. [9]
- 2026-10-29: Die IETF-Arbeitsgruppe webbotauth veröffentlicht draft-ietf-webbotauth-httpsig-protocol-01 (HTTP Message Signatures for automated traffic). [3][4][5]

## Quellen

1. RFC 9421: HTTP Message Signatures. Internet Engineering Task Force (IETF). veröffentlicht 2024-02. https://www.rfc-editor.org/rfc/rfc9421.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (geprüft 2026-11-23; tier 1: government or public registry)
3. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/documents/ (geprüft 2026-11-23; tier 1: government or public registry)
4. draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic. Internet Engineering Task Force (IETF). veröffentlicht 2026-10-29. https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/ (geprüft 2026-11-23; tier 1: government or public registry)
5. draft-ietf-webbotauth-httpsig-protocol-01. Internet Engineering Task Force (IETF). veröffentlicht 2026-10-29. https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol (geprüft 2026-11-23; tier 1: government or public registry)
6. draft-meunier-http-message-signatures-directory-05 - HTTP Message Signatures Directory. Internet Engineering Task Force (IETF). veröffentlicht 2026-03-02. https://datatracker.ietf.org/doc/draft-meunier-http-message-signatures-directory/ (geprüft 2026-11-23; tier 1: government or public registry)
7. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). veröffentlicht 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (geprüft 2026-11-23; tier 1: government or public registry)
8. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (geprüft 2026-11-23; tier 1: government or public registry)
9. Web Bot Auth · Cloudflare bot solutions docs. Cloudflare. veröffentlicht 2026-10-08. https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/ (geprüft 2026-11-23; tier 3: official site)
10. Message Signatures are now part of our Verified Bots Program, simplifying bot authentication | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2025-07-01. https://blog.cloudflare.com/verified-bots-with-cryptography/ (geprüft 2026-11-23; tier 3: official site)
11. Forget IPs: using cryptography to verify bot and agent traffic | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2025-05-15. https://blog.cloudflare.com/web-bot-auth/ (geprüft 2026-11-23; tier 3: official site)
12. GitHub - cloudflare/web-bot-auth: Sign and verify orchestrated HTTP requests · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/web-bot-auth (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Web Bot Auth." Version 04ef4656, 2026-11-23. https://mimirwiki.com/de/wiki/web-bot-auth

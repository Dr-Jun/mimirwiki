---
title: "OAuth"
subtitle: "Offenes, von der IETF standardisiertes Autorisierungsframework für delegierten HTTP-Zugriff mit Zugriffstoken"
canonical_url: https://mimirwiki.com/de/wiki/oauth
language: de
page_class: anchor
revision_sha256: cafadbc4caa5aa6db7a151e5ad6e09792561c4670615269fd83e986bab6b4a6b
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/oauth.md
  txt: https://mimirwiki.com/de/wiki/oauth.txt
  json: https://mimirwiki.com/de/wiki/oauth.json
  jsonld: https://mimirwiki.com/de/wiki/oauth.jsonld
translations:
  en: https://mimirwiki.com/wiki/oauth
  ko: https://mimirwiki.com/ko/wiki/oauth
  ja: https://mimirwiki.com/ja/wiki/oauth
  zh: https://mimirwiki.com/zh/wiki/oauth
  es: https://mimirwiki.com/es/wiki/oauth
  fr: https://mimirwiki.com/fr/wiki/oauth
  pt: https://mimirwiki.com/pt/wiki/oauth
  ru: https://mimirwiki.com/ru/wiki/oauth
  it: https://mimirwiki.com/it/wiki/oauth
  hi: https://mimirwiki.com/hi/wiki/oauth
  ar: https://mimirwiki.com/ar/wiki/oauth
---

# OAuth

> OAuth ist ein Autorisierungsframework der IETF. Eine Anwendung kann damit über ein von einem Autorisierungsserver ausgestelltes Zugriffstoken auf HTTP-Ressourcen zugreifen, ohne die Anmeldedaten des Ressourceninhabers zu erhalten. OAuth 2.0 wurde im Oktober 2012 in RFC 6749 veröffentlicht und im Januar 2025 durch RFC 9700 aktualisiert. OpenID Connect und das Model Context Protocol nutzen OAuth zur Autorisierung.

OAuth ist ein offenes Autorisierungsframework für HTTP-Dienste. Es ermöglicht einer Drittanwendung, mit einem Zugriffstoken begrenzten Zugriff auf geschützte Ressourcen zu erhalten, entweder im Auftrag des Ressourceninhabers oder im eigenen Namen. Das Protokoll wurde im Oktober 2007 als Spezifikation der Entwicklergemeinschaft stabilisiert und im April 2010 als OAuth 1.0 in RFC 5849 dokumentiert. Im Oktober 2012 wurde es auf dem Standardisierungspfad der IETF durch OAuth 2.0 in RFC 6749 und RFC 6750 abgelöst. Weitere IETF-Spezifikationen ergänzten OAuth 2.0 um Proof Key for Code Exchange (RFC 7636), Metadaten für Autorisierungsserver (RFC 8414), die aktuellen bewährten Sicherheitsverfahren für OAuth 2.0 (RFC 9700, BCP 240) und Metadaten für geschützte Ressourcen (RFC 9728). Mit Stand vom 23. November 2026 arbeitet die OAuth-Arbeitsgruppe der IETF an OAuth 2.1 (draft-ietf-oauth-v2-1-17), um OAuth 2.0 und die später eingeführten Sicherheitsanforderungen in einer Spezifikation zusammenzuführen.

**Auch bekannt als:** OAuth 2.0, OAuth 2.1, OAuth 1.0, Das OAuth-2.0-Autorisierungsframework (The OAuth 2.0 Authorization Framework), RFC 6749

## Wichtige Fakten

- **Normungsgremium:** OAuth-Arbeitsgruppe der Internet Engineering Task Force (IETF) [8]
- **Kernspezifikation:** RFC 6749 (OAuth 2.0, Oktober 2012) [1]
- **Sicherheitsempfehlungen (BCP):** RFC 9700 / BCP 240 (Januar 2025) [6]
- **Rollen:** Ressourceninhaber, Ressourcenserver, Client, Autorisierungsserver [1]
- **Stand des OAuth-2.1-Entwurfs:** draft-ietf-oauth-v2-1-17 (aktiver Internet-Draft, aktualisiert am 30. Oktober 2026) (Stand 2026-11-23) [8]

## Grunddaten

- **Typ:** Autorisierungsframework für HTTP [1]
- **Normungsgremium:** OAuth-Arbeitsgruppe der Internet Engineering Task Force (IETF) [8]
- **OAuth 1.0:** Stabilisiert im Oktober 2007, Revision A im Juni 2009, RFC 5849 (Kategorie Informational, April 2010) [4]
- **OAuth-2.0-Framework:** RFC 6749 (Standards Track, Oktober 2012, Herausgeber D. Hardt) [1]
- **Verwendung von Bearer-Token:** RFC 6750 (Standards Track, Oktober 2012, TLS vorgeschrieben) [2]
- **PKCE:** RFC 7636 (Standards Track, September 2015) [3]
- **Servermetadaten:** RFC 8414 (Standards Track, Juni 2018) [5]
- **Sicherheitsempfehlungen (BCP):** RFC 9700 / BCP 240 (Januar 2025, aktualisiert RFC 6749, RFC 6750 und RFC 6819) [6]
- **Metadaten geschützter Ressourcen:** RFC 9728 (Standards Track, April 2025) [7]
- **Status von OAuth 2.1:** Aktiver Internet-Draft draft-ietf-oauth-v2-1-17 (aktualisiert am 30. Oktober 2026, läuft am 4. Mai 2027 ab) (Stand 2026-11-23) [8]
- **Rollen in OAuth 2.0:** Ressourceninhaber, Ressourcenserver, Client, Autorisierungsserver [1]
- **Auf OAuth 2.0 aufbauende Protokolle:** OpenID Connect, UMA 2.0, IndieAuth [9]

## Entstehung von OAuth und Übergang von OAuth 1.0 zu OAuth 2.0

OAuth trennt die Rolle des Drittanwendungsclients von der des Ressourceninhabers. Dadurch kann eine Anwendung mit einem von einem Autorisierungsserver ausgestellten Zugriffstoken auf HTTP-Ressourcen zugreifen, ohne über die Anmeldedaten des Ressourceninhabers zu verfügen.[1] Bei der herkömmlichen Weitergabe von Passwörtern im Client-Server-Modell mussten Drittanwendungen die Benutzerpasswörter im Klartext speichern. Sie erhielten weitreichenden Zugriff ohne Einschränkung von Umfang oder Gültigkeitsdauer. Der Zugriff ließ sich für einzelne Anwendungen nur durch eine Änderung des Passworts widerrufen. Bei einer Kompromittierung waren das Passwort und sämtliche geschützten Daten des Benutzers offengelegt.[1]

Eine kleine Gemeinschaft von Webentwicklern schuf OAuth 1.0, um den Zugriff auf geschützte Ressourcen delegieren zu können.[4] Die Spezifikation wurde im Oktober 2007 als Version 1.0 stabilisiert und im Juni 2009 als OAuth Core 1.0 Revision A (`oauth.net/core/1.0a`) überarbeitet.[4] Die ursprünglichen Autoren übertrugen der IETF die Zuständigkeit für Änderungen. Diese veröffentlichte im April 2010 RFC 5849 (herausgegeben von E. Hammer-Lahav) als Dokument der Kategorie Informational, das Revision A und die gemeldeten Fehlerkorrekturen erfasste.[4] OAuth 1.0 definierte drei Rollen: Client (ursprünglich Consumer), Server (ursprünglich Service Provider) und Ressourceninhaber (ursprünglich User).[4] Es verwendete drei Arten von Zugangsdaten aus jeweils einer Kennung und einem gemeinsamen Geheimnis: Client-Zugangsdaten, temporäre Zugangsdaten und Token-Zugangsdaten. HTTP-Anfragen wurden mit Nonces, Zeitstempeln und kryptografischen Signaturen (`HMAC-SHA1`, `RSA-SHA1` oder `PLAINTEXT`) authentifiziert.[4]

Im Oktober 2012 veröffentlichte die IETF OAuth 2.0 in RFC 6749 (herausgegeben von D. Hardt) und die Verwendung von Bearer-Token in RFC 6750 (von M. Jones und D. Hardt), beide auf dem Standardisierungspfad (Standards Track).[1][2] RFC 6749 ersetzt RFC 5849 und erklärt ihn für obsolet.[1] OAuth 2.0 ist für HTTP ausgelegt und zu OAuth 1.0 nicht abwärtskompatibel. Beide Versionen können jedoch im selben Netzwerk betrieben und von derselben Implementierung unterstützt werden.[1] Die Verwendung von OAuth 2.0 mit anderen Protokollen als HTTP liegt außerhalb des Geltungsbereichs von RFC 6749.[1]

## Rollen, Endpunkte, Token und Autorisierungsverfahren in OAuth 2.0

RFC 6749 definiert für den delegierten Zugriff auf HTTP-Ressourcen mit OAuth 2.0 vier Rollen.[1]

| Rolle | Definition in RFC 6749 |
| --- | --- |
| Ressourceninhaber | Eine Instanz, die Zugriff auf eine geschützte Ressource gewähren kann. Handelt es sich um eine Person, wird sie als Endnutzer bezeichnet. |
| Ressourcenserver | Der Server, der geschützte Ressourcen bereitstellt und Anfragen mit Zugriffstoken entgegennimmt und beantwortet. |
| Client | Eine Anwendung, die im Auftrag und mit der Autorisierung des Ressourceninhabers Anfragen an geschützte Ressourcen stellt. |
| Autorisierungsserver | Der Server, der dem Client Zugriffstoken ausstellt, nachdem er den Ressourceninhaber authentifiziert und dessen Autorisierung eingeholt hat. |

Autorisierungsserver und Ressourcenserver können auf demselben Server oder als getrennte Instanzen betrieben werden. Ein Autorisierungsserver kann Zugriffstoken ausstellen, die von mehreren Ressourcenservern akzeptiert werden.[1] RFC 6749 definiert zwei Endpunkte des Autorisierungsservers, den Autorisierungsendpunkt (Authorization Endpoint) und den Token-Endpunkt (Token Endpoint), sowie den Weiterleitungsendpunkt des Clients (Redirection Endpoint).[1] Im allgemeinen Ablauf erhält der Client vom Ressourceninhaber eine Autorisierung (Authorization Grant), tauscht diese beim Autorisierungsserver gegen ein Zugriffstoken mit festgelegtem Berechtigungsumfang, festgelegter Gültigkeitsdauer und weiteren Zugriffsmerkmalen ein und legt das Token dem Ressourcenserver vor.[1][2] Bei manchen Abläufen legt der Client dem Autorisierungsserver direkt seine eigenen Zugangsdaten vor, um ohne Autorisierung durch einen Ressourceninhaber ein Zugriffstoken zu erhalten.[1][2]

RFC 6750 legt fest, wie Clients Bearer-Zugriffstoken über HTTP/1.1 mit Transport Layer Security (TLS) übermitteln. TLS muss implementiert und verwendet werden.[2] Wer ein Bearer-Token besitzt, kann damit auf die zugehörigen Ressourcen zugreifen, ohne den Besitz kryptografischen Schlüsselmaterials nachweisen zu müssen. Daher müssen Bearer-Token bei der Speicherung und Übertragung vor Offenlegung geschützt werden.[2] RFC 6750 definiert drei Übertragungsmethoden: das Anfrage-Headerfeld `Authorization` mit dem Schema `Bearer` (`Authorization: Bearer <token>`), einen formularcodierten Parameter im Anfragekörper und einen Parameter in der URI-Abfragezeichenfolge. Clients dürfen pro Anfrage nur eine dieser Methoden verwenden.[2] Der RFC registriert bei der IANA außerdem den Zugriffstokentyp `Bearer` und die Fehlerwerte `invalid_request`, `invalid_token` und `insufficient_scope` für `WWW-Authenticate`.[2]

RFC 6749 definiert vier Autorisierungsverfahren (Grant Types): Authorization Code, Implicit, Resource Owner Password Credentials und Client Credentials. Hinzu kommen die Ausgabe von Aktualisierungstoken (Refresh Tokens) und ein Mechanismus für zusätzliche Autorisierungsverfahren (Extension Grants).[1] Spätere IETF-Spezifikationen ergänzten weitere Abläufe, darunter den Device Authorization Grant (RFC 8628) für Geräte ohne Browser oder Tastatur.[9] Die späteren Sicherheitsempfehlungen in RFC 9700 stufen weniger sichere Betriebsarten als veraltet ein. Die Website der OAuth-Gemeinschaft führt die Verfahren Implicit und Resource Owner Password Credentials als Altverfahren, und OAuth 2.1 lässt beide weg.[6][9][10]

## PKCE und aktuelle bewährte Sicherheitsverfahren für OAuth 2.0 (RFC 9700)

Öffentliche OAuth-2.0-Clients, die das Autorisierungscode-Verfahren (Authorization Code Grant) verwenden, sind anfällig für das Abfangen von Autorisierungscodes. Die IETF begegnete diesem Risiko im September 2015 mit Proof Key for Code Exchange (PKCE, ausgesprochen „pixy“) in RFC 7636 (von N. Sakimura, J. Bradley und N. Agarwal).[3] Bei einem solchen Angriff auf ein Endgerät wie ein Smartphone fängt eine bösartige Anwendung den Autorisierungscode einer legitimen nativen OAuth-2.0-Anwendung bei der Weiterleitung zwischen Anwendungen ab. Der abgefangene Code kann anschließend gegen ein Zugriffstoken eingetauscht werden.[3]

PKCE erschwert das Abfangen, indem der Client für jede Autorisierungsanfrage einen eindeutigen, kryptografisch zufälligen `code_verifier` erzeugt und einen daraus abgeleiteten Wert, die `code_challenge`, an den Autorisierungsendpunkt sendet.[3] Bei der Übermittlung des Autorisierungscodes an den Token-Endpunkt gibt der Client den ursprünglichen `code_verifier` mit. So kann der Autorisierungsserver den Zusammenhang prüfen, bevor er Token ausstellt.[3] RFC 7636 definiert zunächst zwei Werte für `code_challenge_method`: `plain` schützt, wenn nur Autorisierungsantworten beobachtet werden können, und `S256` schützt auch dann, wenn ein Angreifer Autorisierungsanfragen mitlesen kann, etwa über offengelegte HTTP-Protokolle des Betriebssystems.[3]

Im Januar 2025 veröffentlichte die IETF die aktuellen bewährten Sicherheitsverfahren für OAuth 2.0 (Best Current Practice for OAuth 2.0 Security) als RFC 9700 (BCP 240, von T. Lodderstedt, J. Bradley, A. Labunets und D. Fett). Der RFC aktualisiert RFC 6749, RFC 6750 und RFC 6819.[6] RFC 9700 behandelt in der Praxis festgestellte Implementierungsschwächen, Einsatzbereiche mit hohen Sicherheitsanforderungen (darunter Open Banking, E-Health, E-Government und elektronische Signaturen), dynamische Beziehungen zwischen Clients und Servern sowie Änderungen im Umgang von Browsern mit URL-Fragmenten bei Weiterleitungen.[6] Zu den zentralen Anforderungen gehören die folgenden Maßnahmen.[6]

- Exakter Zeichenfolgenvergleich der Weiterleitungs-URIs des Clients mit den vorab registrierten URIs, ausgenommen die Portnummern in Localhost-Weiterleitungs-URIs nativer Anwendungen
- Verbot offener Weiterleitungen auf Clients und Autorisierungsservern
- Verpflichtender Schutz vor Cross-Site Request Forgery (CSRF) durch PKCE (wenn die Unterstützung durch den Autorisierungsserver geprüft wurde), den OpenID-Connect-Parameter `nonce` oder einmalige, an den User-Agent gebundene CSRF-Token in `state`
- Verpflichtender Schutz vor Mix-up-Angriffen, wenn ein Client mit mehreren Autorisierungsservern interagiert, durch den Parameter `iss` (RFC 9207), einen `iss`-Claim in einem ID-Token oder in einer JARM-Antwort oder unterschiedliche Weiterleitungs-URIs
- Verpflichtender Einsatz von PKCE für öffentliche Clients beim Autorisierungscode-Verfahren, Empfehlung von PKCE für vertrauliche Clients und Verwendung von `nonce` unter bestimmten Bedingungen durch vertrauliche OpenID-Connect-Clients
- Einstufung weniger sicherer oder unsicherer Betriebsarten als veraltet sowie Empfehlungen zu sendergebundenen Zugriffstoken, auf einen bestimmten Empfängerkreis beschränkten Zugriffstoken und zum Schutz von Aktualisierungstoken

Weitere Spezifikationen der OAuth-Arbeitsgruppe der IETF decken höhere Sicherheitsanforderungen und Anforderungen an den Lebenszyklus von Token ab. Dazu zählen Pushed Authorization Requests (PAR, RFC 9126), Demonstration of Proof of Possession (DPoP, RFC 9449), gegenseitiges TLS (Mutual TLS, RFC 8705), das JWT-Profil für Zugriffstoken (RFC 9068), Token-Introspektion (RFC 7662), Token-Widerruf (RFC 7009), Token-Austausch (RFC 8693), Rich Authorization Requests (RAR, RFC 9396), Step-up Authentication Challenge (RFC 9470) und die Absicherung geräteübergreifender Abläufe (RFC 10027).[9]

## Spezifikationen für Metadaten und automatische Erkennung in OAuth 2.0

OAuth 2.0 ging ursprünglich von statischen Beziehungen aus, bei denen den Clients die Server-URLs bereits bei der Bereitstellung bekannt waren. Für dynamische Umgebungen ergänzten spätere IETF-Spezifikationen den automatischen Abruf von JSON-Metadaten über [Well-Known-URIs](https://mimirwiki.com/de/wiki/well-known-uri).[5][6][7]

Die Spezifikation OAuth 2.0 Authorization Server Metadata, im Juni 2018 als RFC 8414 auf dem Standardisierungspfad veröffentlicht (von M. Jones, N. Sakimura und J. Bradley), verallgemeinert OpenID Connect Discovery 1.0 in einem kompatiblen Format für ein breiteres Spektrum von OAuth-2.0-Installationen.[5] Clients rufen ein JSON-Dokument an einer `.well-known`-Adresse nach RFC 5785 ab, die aus der `issuer`-URL des Autorisierungsservers abgeleitet wird. Diese URL verwendet das Schema `https`, enthält weder eine Abfrage- noch eine Fragmentkomponente und trägt zur Verhinderung von Mix-up-Angriffen bei.[5] Die Metadaten können als vom Server selbst deklarierte JSON-Daten über HTTPS oder als signierte Claims in einem JSON Web Token (JWT) bereitgestellt werden.[5] Zu den registrierten Metadatenparametern gehören `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `registration_endpoint` (RFC 7591), `scopes_supported`, `response_types_supported`, `response_modes_supported` (mit `query` und `fragment` als Standardwerten sowie `form_post` als weiterem definierten Wert) und `grant_types_supported`.[5]

Die Spezifikation OAuth 2.0 Protected Resource Metadata, im April 2025 als RFC 9728 auf dem Standardisierungspfad veröffentlicht (von M. B. Jones, P. Hunt und A. Parecki), definiert ein entsprechendes JSON-Metadatenformat. Damit können Clients und Autorisierungsserver ermitteln, wie sie mit einer durch OAuth 2.0 geschützten Ressource interagieren können.[7] Jede geschützte Ressource veröffentlicht ihre Metadaten an einer `.well-known`-Adresse nach RFC 8615, die sich eindeutig aus ihrer `https`-Ressourcenkennung ableiten lässt. Die Angaben werden entweder von der Ressource selbst deklariert oder als JWT-Claims signiert.[7] Zu den registrierten Parametern gehören `resource` (obligatorisch), `authorization_servers` (eine Liste von Ausstellerkennungen gemäß RFC 8414), `jwks_uri`, `scopes_supported` und `bearer_methods_supported` (`header`, `body` und `query`).[7] RFC 9728 legt außerdem fest, wie geschützte Ressourcen Clients über den HTTP-Header `WWW-Authenticate` dynamisch die URL ihrer Metadaten mitteilen.[7]

Für die automatisierte Aufnahme von Clients spezifiziert RFC 7591 das OAuth 2.0 Dynamic Client Registration Protocol, während RFC 7592 ein experimentelles Verfahren zur Verwaltung der Registrierungen definiert.[5][9] Mit Stand vom 23. November 2026 arbeitet die OAuth-Arbeitsgruppe außerdem an Client ID Metadata Documents (`draft-ietf-oauth-client-id-metadata-document-00`) und an weiteren Entwürfen wie Cross-App Access (XAA).[9][12]

## Konsolidierung in OAuth 2.1 und Stand des IETF-Entwurfs

Die OAuth-Arbeitsgruppe der IETF entwickelt OAuth 2.1, um OAuth 2.0 (RFC 6749), die Verwendung von Bearer-Token (RFC 6750) und spätere Spezifikationen in einem Dokument zusammenzuführen.[8][10] Der Entwurf übernimmt Änderungen aus RFC 7636 (PKCE), RFC 8252 (OAuth 2.0 für native Anwendungen), RFC 10017 (OAuth für browserbasierte Anwendungen) und RFC 9700 (aktuelle bewährte Sicherheitsverfahren für OAuth 2.0).[6][10]

Mit Stand vom 23. November 2026 ist `draft-ietf-oauth-v2-1-17` ein aktiver Internet-Draft, der für den Standardisierungspfad vorgesehen ist und bei Annahme RFC 6749 und RFC 6750 ablösen würde. Er stammt von Dick Hardt, Aaron Parecki als Herausgeber und Torsten Lodderstedt und ersetzt `draft-parecki-oauth-v2-1`.[8] Der IETF Datatracker verzeichnet für Revision 17 als letzte Aktualisierung den 30. Oktober 2026 (bei einem Entwurfsdatum vom 31. Oktober 2026) und als Ablaufdatum den 4. Mai 2027. Die OAuth-Arbeitsgruppe hat sich als Meilenstein gesetzt, den Entwurf im Dezember 2026 bei der IESG einzureichen.[8] Die IETF stuft einen Internet-Draft als laufende Arbeit ein. Das Dokument wurde noch nicht als endgültiger RFC veröffentlicht.[8] Der Quelltext des Entwurfs und die zugehörige Vorgangsverwaltung werden unter `github.com/oauth-wg/oauth-v2-1` gepflegt.[8]

Die Dokumentation der OAuth-Gemeinschaft zu OAuth 2.1 nennt sieben wesentliche Unterschiede zu OAuth 2.0, die sich mit Stand vom 23. November 2026 im Aufbau von `draft-ietf-oauth-v2-1-17` widerspiegeln.[8][10]

| Bereich | Regel in OAuth 2.1 (draft-ietf-oauth-v2-1-17) |
| --- | --- |
| PKCE | Für alle OAuth-Clients vorgeschrieben, die das Autorisierungscode-Verfahren verwenden. |
| Weiterleitungs-URIs | Müssen anhand eines exakten Zeichenfolgenvergleichs geprüft werden. |
| Implicit Grant | Entfällt (`response_type=token` wurde entfernt). |
| Resource Owner Password Credentials Grant | Entfällt. |
| Bearer-Token in URI-Abfragezeichenfolgen | Entfallen. Ressourcenanfragen verwenden das Headerfeld `Authorization` oder einen formularcodierten Parameter im Anfragekörper. |
| Aktualisierungstoken öffentlicher Clients | Müssen sendergebunden sein oder regelmäßig durch neue Token ersetzt werden (Rotation). |
| Definition der Clienttypen | Die Unterscheidung zwischen öffentlichen und vertraulichen Clients richtet sich allein danach, ob der Client über eigene Zugangsdaten verfügt. |

Neben Bearer-Token behandelt `draft-ietf-oauth-v2-1-17` in einem eigenen Abschnitt sendergebundene Zugriffstoken. Als grundlegende Verfahren sieht der Entwurf nur Authorization Code, Client Credentials, Refresh Token und Extension Grants vor.[8]

## OAuth in OpenID Connect und bei der Autorisierung im Model Context Protocol

OAuth 2.0 bildet die Grundlage für die Autorisierung in Protokollen wie OpenID Connect (OpenID Foundation) und UMA 2.0 (Kantara), in IndieAuth (W3C) sowie auf der Transportebene des [Model Context Protocol](https://mimirwiki.com/de/wiki/model-context-protocol) (MCP).[9][11][12]

OpenID Connect ist ein interoperables Authentifizierungsprotokoll auf Basis von RFC 6749 und RFC 6750. Es ermöglicht Anwendungen, die Identität von Endnutzern anhand der Authentifizierung durch einen Autorisierungsserver zu überprüfen und Profilangaben als Claims von einem REST-ähnlichen UserInfo-Endpunkt abzurufen. Der Autorisierungsserver heißt dabei OpenID Provider (OP) oder Identity Provider (IDP).[11] Anwendungen, die die Benutzerauthentifizierung an einen OP delegieren, heißen Relying Parties (RPs).[11] Bei einem OpenID-Connect-Ablauf sendet die RP eine Authentifizierungsanfrage an den OP. Dieser authentifiziert den Endnutzer, holt dessen Autorisierung ein und antwortet mit einem Identitätstoken (ID-Token), das mindestens einen `sub`-Claim (Subject) und Authentifizierungsmetadaten enthält. Üblicherweise liefert der OP auch ein Zugriffstoken mit.[11] OpenID Connect nutzt HTTPS/TLS zur Transportverschlüsselung und Strukturen des JSON Web Token (JWT), wenn bei Web-, Mobil- oder JavaScript-Clients Signaturen erforderlich sind. Zu den optionalen Funktionen zählen die Verschlüsselung von Identitätsdaten, die automatische Erkennung von Anbietern und die Abmeldung von Sitzungen.[11] Die OpenID Foundation stellt diesen auf JSON und REST beruhenden Ansatz XML-basierten Identitätsprotokollen wie OpenID 2.0 und SAML gegenüber.[11]

Die Spezifikation des Model Context Protocol (Version vom 28. Juli 2026) definiert eine optionale Autorisierung auf Transportebene für HTTP-basierte Transporte. Implementierungen mit STDIO-Transport beziehen ihre Zugangsdaten aus der Umgebung.[12] Bei der MCP-Autorisierung fungiert ein geschützter MCP-Server als OAuth-2.1-Ressourcenserver. Ein MCP-Client fungiert als OAuth-2.1-Client und stellt Anfragen im Auftrag eines Ressourceninhabers. Ein Autorisierungsserver interagiert mit dem Benutzer und stellt Zugriffstoken aus.[12] Die Version vom 28. Juli 2026 legt mit Stand vom 23. November 2026 eine Teilmenge der OAuth- und OpenID-Connect-Standards fest.[12]

- Grundlegender Ablauf und Token: IETF-Entwurf zu OAuth 2.1 (`draft-ietf-oauth-v2-1-13`) und Verwendung von Bearer-Token (RFC 6750)
- Erkennung geschützter Ressourcen: OAuth-2.0-Metadaten für geschützte Ressourcen (RFC 9728) sind für MCP-Server und -Clients vorgeschrieben. MCP-Server antworten mit HTTP 401 und dem Header `WWW-Authenticate: Bearer`, der `resource_metadata` (etwa `/.well-known/oauth-protected-resource`) und optional Angaben in `scope` für möglichst geringe Berechtigungen und eine schrittweise Erweiterung der Autorisierung enthält.
- Erkennung von Autorisierungsservern: Autorisierungsserver müssen OAuth 2.0 Authorization Server Metadata (RFC 8414) oder OpenID Connect Discovery 1.0 bereitstellen. MCP-Clients müssen beide Verfahren unterstützen.
- Bindung an Ressource und Aussteller: Resource Indicators for OAuth 2.0 (RFC 8707) sind vorgeschrieben. Sowohl Autorisierungs- als auch Token-Anfragen müssen den Parameter `resource` mit der kanonischen URI des MCP-Servers enthalten. Bevor ein Autorisierungscode an einen Token-Endpunkt gesendet wird, muss der Parameter `iss` gemäß RFC 9207 gegen den gespeicherten Aussteller geprüft werden.
- Clientregistrierung: OAuth Client ID Metadata Documents (`draft-ietf-oauth-client-id-metadata-document-00`), Vorabregistrierung oder dynamische Clientregistrierung (RFC 7591 und OpenID Connect Dynamic Client Registration 1.0). RFC 7591 gilt in MCP als veraltet und wird aus Gründen der Abwärtskompatibilität weiterhin unterstützt.

## Häufig gestellte Fragen

### Was ist OAuth?

OAuth ist ein Autorisierungsframework der IETF für HTTP-Dienste. Es ermöglicht einer Drittanwendung, mit einem von einem Autorisierungsserver ausgestellten Zugriffstoken begrenzten Zugriff auf geschützte Ressourcen zu erhalten, ohne die Anmeldedaten des Ressourceninhabers zu erhalten. OAuth 2.0 wurde im Oktober 2012 in RFC 6749 und RFC 6750 auf dem Standardisierungspfad der IETF veröffentlicht. [1][2]

### Welche vier Rollen gibt es in OAuth 2.0?

RFC 6749 definiert vier Rollen. Der Ressourceninhaber kann Zugriff auf eine geschützte Ressource gewähren. Handelt es sich um eine Person, wird sie als Endnutzer bezeichnet. Der Ressourcenserver stellt geschützte Ressourcen bereit. Der Client stellt autorisierte Anfragen an diese Ressourcen. Der Autorisierungsserver authentifiziert den Ressourceninhaber und stellt Zugriffstoken aus. [1]

### Was ist PKCE und warum wird es in OAuth 2.0 eingesetzt?

Proof Key for Code Exchange (PKCE) wurde im September 2015 in RFC 7636 spezifiziert und schützt beim Autorisierungscode-Verfahren vor Angriffen, bei denen Autorisierungscodes abgefangen oder eingeschleust werden. Dazu bindet PKCE die Autorisierungsanfrage mithilfe eines für den jeweiligen Vorgang zufällig erzeugten Prüfwerts (`code_verifier`) und des daraus abgeleiteten Werts (`code_challenge`) an die Token-Anfrage. RFC 9700 schreibt PKCE für öffentliche Clients vor und empfiehlt es für vertrauliche Clients. [3][6]

### Was änderte RFC 9700 mit den aktuellen bewährten Sicherheitsverfahren für OAuth 2.0?

RFC 9700 wurde im Januar 2025 als BCP 240 veröffentlicht und aktualisiert RFC 6749, RFC 6750 und RFC 6819. Er schreibt einen exakten Zeichenfolgenvergleich für Weiterleitungs-URIs vor, ausgenommen Portnummern in Localhost-Weiterleitungs-URIs nativer Anwendungen. Er verbietet offene Weiterleitungen, verlangt Schutz vor CSRF und Mix-up-Angriffen, etwa mit dem Parameter `iss` aus RFC 9207, und schreibt PKCE für öffentliche Clients vor. Weniger sichere Betriebsarten stuft er als veraltet ein. [6]

### Ist OAuth 2.1 ein endgültiger Standard?

Mit Stand vom 23. November 2026 ist OAuth 2.1 ein aktiver Internet-Draft der OAuth-Arbeitsgruppe der IETF (draft-ietf-oauth-v2-1-17, zuletzt aktualisiert am 30. Oktober 2026, Ablauf am 4. Mai 2027). Die Arbeitsgruppe hat die Einreichung bei der IESG für Dezember 2026 als Meilenstein vorgesehen. Der Entwurf fasst OAuth 2.0 und nachfolgende RFCs zusammen. Die Verfahren Implicit und Resource Owner Password Credentials sowie Bearer-Token in URI-Abfragezeichenfolgen entfallen. Für alle Clients, die das Autorisierungscode-Verfahren verwenden, ist PKCE vorgeschrieben. [8][10]

### Wie nutzen OpenID Connect und das Model Context Protocol OAuth?

OpenID Connect ist ein Authentifizierungsprotokoll auf Basis von OAuth 2.0 (RFC 6749 und RFC 6750). Ein OpenID Provider gibt ein Identitätstoken zurück, und ein UserInfo-Endpunkt stellt Profilangaben als Claims bereit. Die Spezifikation des Model Context Protocol vom 28. Juli 2026 nutzt OAuth 2.1, RFC 6750, RFC 8414, RFC 9728, RFC 8707 und RFC 9207 für die optionale Autorisierung auf HTTP-Transportebene. Ein geschützter MCP-Server übernimmt dabei die Rolle eines OAuth-2.1-Ressourcenservers. [11][12]

## Zitierfähige Sätze

- OAuth 1.0 wurde im Oktober 2007 stabilisiert, im Juni 2009 als Revision A überarbeitet und im April 2010 als RFC 5849 der Kategorie Informational veröffentlicht. [4]
- RFC 6749 wurde im Oktober 2012 auf dem Standardisierungspfad der IETF veröffentlicht, definiert das Autorisierungsframework OAuth 2.0 und löst RFC 5849 ab. [1]
- RFC 6750 definiert, wie Bearer-Token über HTTP für den Zugriff auf durch OAuth 2.0 geschützte Ressourcen verwendet werden, und schreibt Transport Layer Security (TLS) vor. [2]
- Der im September 2015 veröffentlichte RFC 7636 spezifiziert Proof Key for Code Exchange (PKCE) zum Schutz öffentlicher OAuth-2.0-Clients vor dem Abfangen von Autorisierungscodes. [3]
- RFC 8414 (Juni 2018) und RFC 9728 (April 2025) definieren JSON-Metadatendokumente, die für OAuth-2.0-Autorisierungsserver beziehungsweise geschützte Ressourcen über .well-known-URIs bereitgestellt werden. [5][7]
- RFC 9700 (BCP 240) wurde im Januar 2025 veröffentlicht und aktualisiert RFC 6749, RFC 6750 und RFC 6819 um die aktuellen bewährten Sicherheitsverfahren für OAuth 2.0. [6]
- Mit Stand vom 23. November 2026 ist OAuth 2.1 ein aktiver Internet-Draft der IETF (draft-ietf-oauth-v2-1-17, aktualisiert am 30. Oktober 2026), der bei Annahme RFC 6749 und RFC 6750 ablösen soll. [8]
- Die Spezifikation des Model Context Protocol vom 28. Juli 2026 schreibt für geschützte MCP-Server mit HTTP-Autorisierung die Implementierung von RFC 9728 vor und verlangt von MCP-Clients die Übermittlung des Parameters `resource` nach RFC 8707. [12]

## Zeitleiste

- 2007-10: Webentwickler stabilisieren das Protokoll OAuth 1.0. [4]
- 2009-06: OAuth Core 1.0 Revision A wird unter oauth.net/core/1.0a veröffentlicht. [4]
- 2010-04: Die IETF veröffentlicht RFC 5849 (The OAuth 1.0 Protocol) in der Kategorie Informational. [4]
- 2012-10: Die IETF veröffentlicht RFC 6749 (The OAuth 2.0 Authorization Framework) und RFC 6750 (Bearer Token Usage) auf dem Standardisierungspfad. RFC 5849 wird damit abgelöst. [1][2]
- 2015-09: Die IETF veröffentlicht RFC 7636, der Proof Key for Code Exchange (PKCE) für öffentliche OAuth-Clients spezifiziert. [3]
- 2018-06: Die IETF veröffentlicht RFC 8414, der Metadaten für OAuth-2.0-Autorisierungsserver definiert. [5]
- 2025-01: Die IETF veröffentlicht RFC 9700 (BCP 240). Er legt die aktuellen bewährten Sicherheitsverfahren für OAuth 2.0 fest und aktualisiert RFC 6749, RFC 6750 und RFC 6819. [6]
- 2025-04: Die IETF veröffentlicht RFC 9728, der Metadaten für durch OAuth 2.0 geschützte Ressourcen definiert. [7]
- 2026-07-28: Die Spezifikation des Model Context Protocol vom 28. Juli 2026 sieht OAuth 2.1, RFC 9728, RFC 8414, RFC 8707 und RFC 9207 für die Autorisierung auf der HTTP-basierten Transportebene vor. [12]
- 2026-10-30: Der IETF Datatracker verzeichnet Revision 17 des OAuth-2.1-Internet-Drafts (draft-ietf-oauth-v2-1-17) mit dem Ablaufdatum 4. Mai 2027 und der für Dezember 2026 vorgesehenen Einreichung bei der IESG als Meilenstein der Arbeitsgruppe. [8]

## Quellen

1. RFC 6749: The OAuth 2.0 Authorization Framework. Internet Engineering Task Force (IETF). veröffentlicht 2012-10. https://www.rfc-editor.org/rfc/rfc6749.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage. Internet Engineering Task Force (IETF). veröffentlicht 2012-10. https://www.rfc-editor.org/rfc/rfc6750.txt (geprüft 2026-11-23; tier 1: government or public registry)
3. RFC 7636: Proof Key for Code Exchange by OAuth Public Clients. Internet Engineering Task Force (IETF). veröffentlicht 2015-09. https://www.rfc-editor.org/rfc/rfc7636.txt (geprüft 2026-11-23; tier 1: government or public registry)
4. RFC 5849: The OAuth 1.0 Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2010-04. https://www.rfc-editor.org/rfc/rfc5849.txt (geprüft 2026-11-23; tier 1: government or public registry)
5. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). veröffentlicht 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (geprüft 2026-11-23; tier 1: government or public registry)
6. RFC 9700: Best Current Practice for OAuth 2.0 Security. Internet Engineering Task Force (IETF). veröffentlicht 2025-01. https://www.rfc-editor.org/rfc/rfc9700.txt (geprüft 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). veröffentlicht 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (geprüft 2026-11-23; tier 1: government or public registry)
8. draft-ietf-oauth-v2-1-17 - The OAuth 2.1 Authorization Framework. Internet Engineering Task Force (IETF). veröffentlicht 2026-10-30. https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ (geprüft 2026-11-23; tier 1: government or public registry)
9. OAuth 2.0 - OAuth. OAuth Community Site. https://oauth.net/2/ (geprüft 2026-11-23; tier 3: official site)
10. OAuth 2.1. OAuth Community Site. https://oauth.net/2.1/ (geprüft 2026-11-23; tier 3: official site)
11. How OpenID Connect Works - OpenID Foundation. OpenID Foundation. veröffentlicht 2023-02-14. https://openid.net/developers/how-connect-works/ (geprüft 2026-11-23; tier 3: official site)
12. Authorization - Model Context Protocol. Model Context Protocol project. veröffentlicht 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "OAuth." Version cafadbc4, 2026-11-23. https://mimirwiki.com/de/wiki/oauth

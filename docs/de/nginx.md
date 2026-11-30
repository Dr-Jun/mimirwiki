---
title: "nginx"
subtitle: "Leistungsfähiger asynchroner Open-Source-Webserver, Reverse-Proxy, Load Balancer und Mail-Proxy"
canonical_url: https://mimirwiki.com/de/wiki/nginx
language: de
page_class: entity
revision_sha256: 6c211448d87c0f7a0015a9eb6ea04be4b63d222fe1a6dacae28cd9deee7c78f0
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/nginx.md
  txt: https://mimirwiki.com/de/wiki/nginx.txt
  json: https://mimirwiki.com/de/wiki/nginx.json
  jsonld: https://mimirwiki.com/de/wiki/nginx.jsonld
translations:
  en: https://mimirwiki.com/wiki/nginx
  ko: https://mimirwiki.com/ko/wiki/nginx
  ja: https://mimirwiki.com/ja/wiki/nginx
  zh: https://mimirwiki.com/zh/wiki/nginx
  es: https://mimirwiki.com/es/wiki/nginx
  fr: https://mimirwiki.com/fr/wiki/nginx
  pt: https://mimirwiki.com/pt/wiki/nginx
  ru: https://mimirwiki.com/ru/wiki/nginx
  it: https://mimirwiki.com/it/wiki/nginx
  hi: https://mimirwiki.com/hi/wiki/nginx
  ar: https://mimirwiki.com/ar/wiki/nginx
---

# nginx

> Stand 23. November 2026 sind nginx 1.31.10 (Mainline, veröffentlicht am 23. November) und 1.30.8 (Stable) die aktuellen Open-Source-Versionen. Sie beheben CVE-2026-132779, eine Schwachstelle mittleren Schweregrads, durch die ein Client bei Verwendung von `ssl_early_data` mit TLS 1.3 eine übermäßige CPU-Auslastung verursachen konnte. Die Vorgängerversionen 1.31.9 und 1.30.7 vom 18. November behoben zehn Schwachstellen, von denen neun den Stable-Zweig betrafen. Dazu gehörten CVE-2026-123007, ein seit nginx 1.9.5 bestehender Ganzzahlunterlauf mit Heap-Pufferüberlauf in der HTTP/2-Flusskontrolle, und CVE-2026-123633, ein Use-after-free im HTTP/2-Upstream-Proxy. Beide ermöglichten die Remote-Codeausführung ohne Authentifizierung und wurden mit CVSS v4.0 9,2 (kritisch) beziehungsweise CVSS v3.1 8,1 (hoch) bewertet.

nginx (Eigenschreibweise NGINX, ausgesprochen „engine-x“) ist ein quelloffener, ereignisgesteuerter HTTP-Webserver, Reverse-Proxy, Load Balancer für Anwendungen, Content-Cache und Mail-Proxy. Igor Sysoev entwickelte die Software und veröffentlichte sie im Oktober 2004. nginx steht unter der 2-Klausel-BSD-Lizenz und wird seit der Übernahme von NGINX, Inc. im Jahr 2019 von F5, Inc. gepflegt. Seine asynchrone Architektur mit Master- und Worker-Prozessen ist darauf ausgelegt, Zehntausende gleichzeitige Verbindungen bei geringem zusätzlichem Speicherbedarf zu verarbeiten.

**Auch bekannt als:** NGINX, Engine-X, NGINX Open Source, NGINX Plus

## Wichtige Fakten

- **Original Author & Owner:** Igor Sysoev (2004); F5, Inc. (since May 2019) [1]
- **License:** 2-clause BSD License [1]
- **Latest Releases:** 1.31.10 (mainline, released Nov 23, 2026) and 1.30.8 (stable) (Stand 2026-11-23) [2]
- **Nov 2026 Security Updates:** 1.31.10 / 1.30.8 fix CVE-2026-132779 (ssl_early_data CPU usage); 1.31.9 / 1.30.7 (Nov 18) fixed 10 CVEs including CVSS 9.2 HTTP/2 RCEs CVE-2026-123007 & CVE-2026-123633 (Stand 2026-11-23) [3]

## Grunddaten

- **Ursprünglicher Entwickler:** Igor Sysoev [1]
- **Projektpflege:** F5, Inc. (NGINX Product Group) [1]
- **Erste öffentliche Veröffentlichung:** 4. Oktober 2004 (Version 0.1.0) [1]
- **Mainline-Version (November 2026):** 1.31.10 (23. November 2026) (Stand 2026-11-23) [3]
- **Stable-Version (November 2026):** 1.30.8 (neben 1.31.10 als von CVE-2026-132779 nicht betroffen aufgeführt) (Stand 2026-11-23) [2]
- **Programmiersprache:** C [1]
- **Lizenz:** 2-Klausel-BSD-Lizenz [1]
- **Unterstützte Protokolle:** HTTP/1.x, HTTP/2, HTTP/3 (QUIC), TLS/SSL, FastCGI, uwsgi, SCGI, gRPC, IMAP/POP3/SMTP, TCP/UDP [1]

## Überblick und asynchrone, ereignisgesteuerte Architektur

Der russische Softwareentwickler Igor Sysoev entwarf nginx 2002, um das **C10k-Problem** zu lösen, also mehr als 10.000 gleichzeitige Clientverbindungen auf einem einzigen Server zu verarbeiten. Am 4. Oktober 2004 veröffentlichte er den Quellcode unter der 2-Klausel-BSD-Lizenz [1]. Herkömmliche Webserver verwenden oft einen Thread oder Prozess pro Verbindung. nginx setzt einen einzigen privilegierten **Master-Prozess** ein, der Konfigurationsdateien liest, privilegierte Ports bindet und die Worker-Prozesse verwaltet. Dazu kommen ein oder mehrere unprivilegierte **Worker-Prozesse** mit jeweils einem Thread sowie bei Bedarf Prozesse zum Laden und Verwalten des Caches [1].

Jeder Worker-Prozess führt eine nicht blockierende, asynchrone Ereignisschleife aus. Sie nutzt die Benachrichtigungsmechanismen des jeweiligen Betriebssystemkerns (`epoll` unter Linux, `kqueue` unter FreeBSD und macOS sowie Event Ports unter Solaris) [1]. Die Worker erzeugen für die einzelnen Verbindungen keine neuen Betriebssystem-Threads und blockieren bei Datenträger- oder Netzwerk-E/A nicht pro Verbindung. Dadurch kann nginx statische Dateien ausliefern, TLS-1.3-Verbindungen terminieren, HTTP/2- und HTTP/3-Datenströme (QUIC) multiplexen, gRPC- und WebSocket-Verkehr weiterleiten und die Last auf nachgelagerte Anwendungsserver verteilen (Kontexte `http`, `stream` und `mail). Der Speicherbedarf bleibt dabei vorhersagbar [^s1]. Im Mai 2019 übernahm **F5, Inc.**, ein Anbieter von Lösungen zur Anwendungsbereitstellung, NGINX, Inc. und führte die Entwicklung von NGINX Open Source (`nginx.org`) und der kommerziellen Distribution NGINX Plus fort [1][2].

## Versionszweige Mainline 1.31.x und Stable 1.30.x

Das nginx-Projekt pflegt auf `nginx.org` parallel zwei quelloffene Versionszweige [1][2]: - **Mainline-Zweig** (ungerade Minor-Versionsnummern, derzeit **1.31.x**, Stand 23. November 2026 bei **1.31.10**): Er erhält alle neuen Funktionen, Protokollerweiterungen, Fehlerbehebungen und Sicherheitsupdates [2][3]. - **Stable-Zweig** (gerade Minor-Versionsnummern, derzeit **1.30.x**, Stand November 2026 bei **1.30.8**): Er wird jährlich vom Mainline-Zweig abgezweigt. Er erhält Korrekturen für kritische Fehler und rückportierte Sicherheitsupdates. Die Modul-API bleibt abwärtskompatibel [1][2].

Am **18. November 2026** veröffentlichte das Projekt **nginx 1.31.9** und **nginx 1.30.7**. Mit diesen Versionen behob es in einem abgestimmten Update zehn Schwachstellen mit CVE-Kennung im Mainline-Zweig, von denen neun auch den Stable-Zweig 1.30.x betrafen. Betroffen waren HTTP/2, HTTP/3, die Verarbeitung von Upstream-Proxy-Verbindungen, der asynchrone DNS-Resolver, das Mail-Proxy-Modul, die URI-Verarbeitung bei `try_files` und `alias` sowie die TLS- und SNI-Verarbeitung in `stream` [2][3]. Fünf Tage später, am **23. November 2026**, veröffentlichte das Projekt **nginx 1.31.10**. Die Sicherheitshinweise auf `nginx.org` führen **1.31.10+** und **1.30.8+** als nicht betroffen auf. Das Update behebt **CVE-2026-132779**, eine Schwachstelle mittleren Schweregrads in den Versionen `1.21.4-1.31.9`, bei der ein Client bei Verwendung der TLS-1.3-Direktive `ssl_early_data` eine übermäßige CPU-Auslastung verursachen konnte. Es korrigiert außerdem einen Fehler, durch den nginx bei SSL-Verbindungen zu Backends übermäßig viel CPU-Zeit beanspruchen konnte [2][3].

## Sicherheitshinweise vom November 2026 und Schwachstellen zur Remote-Codeausführung über HTTP/2

Mit den Updates vom 18. und 23. November 2026 legte das nginx-Projekt elf Schwachstellen offen, die es in den Zweigen Mainline 1.31.x und Stable 1.30.x behob [2][3]. Im Zusammenhang mit dem Update vom 18. November (1.31.9 und 1.30.7) beschrieb das Cloud-Sicherheitsforschungsteam **Wiz Research** zwei kritische Schwachstellen, die eine Remote-Codeausführung über HTTP/2 ohne Authentifizierung ermöglichen. Die National Vulnerability Database (NVD) des NIST führt **CVE-2026-123007** und **CVE-2026-123633** jeweils mit einem **CVSS-v4.0-Basiswert von 9,2 (kritisch)** und einem **CVSS-v3.1-Basiswert von 8,1 (hoch)**. Sicherheitshinweise aus der Community bezeichnen sie als **nginx2root** beziehungsweise **nginx2shell** [4][5][6][8]:

| CVE-Kennung | Betroffenes Modul und betroffene Versionen | Art der Schwachstelle | Schweregrad und korrigierte Versionen |
| --- | --- | --- | --- |
| **CVE-2026-132779** | TLS 1.3 mit `ssl_early_data` (nginx 1.21.4 bis 1.31.9) | Bei Verwendung der Direktive `ssl_early_data` kann ein Client eine übermäßige CPU-Auslastung verursachen [2][3]. | Mittel (`nginx.org`), behoben ab 1.31.10 und 1.30.8 |
| **CVE-2026-123007** | `ngx_http_v2_module` (nginx 1.9.5 bis 1.31.8, seit rund zehn Jahren bestehender Fehler) | Ein Ganzzahlunterlauf bei der Verwaltung des HTTP/2-Sendefensters `send_window` führt zu einem Heap-Pufferüberlauf (`CWE-191`, `CWE-122`) [2][4][6]. | CVSS v4.0 9,2 (kritisch), v3.1 8,1 (hoch), behoben ab 1.31.9 und 1.30.7 |
| **CVE-2026-123633** | `ngx_http_v2_module` mit Upstream-Proxy (1.19.7 bis 1.31.8) | Zugriff auf bereits freigegebenen Speicher (Use-after-free, `CWE-416`) bei der Weiterleitung von HTTP/2-Verbindungen an ein Upstream-Backend [2][5][6]. | CVSS v4.0 9,2 (kritisch), v3.1 8,1 (hoch), behoben ab 1.31.9 und 1.30.7 |
| **CVE-2026-121810** | `ngx_http_v3_module` (1.25.0 bis 1.31.8) | Use-after-free bei der Verarbeitung von HTTP/3 über QUIC [2][3]. | Mittel (`nginx.org`), behoben ab 1.31.9 und 1.30.7 |
| **CVE-2026-123634** | Asynchroner DNS-Resolver des Kerns (`resolver`, 0.6.18 bis 1.31.8) | Use-after-free bei gleichzeitiger Namensauflösung in Subrequests, wenn `resolver` konfiguriert ist [2][3]. | Mittel (`nginx.org`), behoben ab 1.31.9 und 1.30.7 |
| **CVE-2026-113425** | `ngx_mail_module` (0.5.33 bis 1.31.8) | Use-after-free im Mail-Proxy-Modul [2][3]. | Erheblich („Major“ laut `nginx.org`), behoben ab 1.31.9 und 1.30.7 |

Die übrigen fünf Schwachstellen, die nginx am 18. November 2026 in Version 1.31.9 behob (vier davon auch in 1.30.7), sind **CVE-2026-125283** (Pufferüberlauf bei gemeinsamer Verwendung der Direktiven `try_files` und `alias`), **CVE-2026-120967** (Umgehung der Prüfung von SSL-Clientzertifikaten im Zusammenhang mit SNI bei synchronen SSL-Handshakes in `stream`), **CVE-2026-120993** (Dereferenzierung eines NULL-Zeigers und daraus folgender Segmentierungsfehler im Worker bei PROXY-Protokoll v2 mit dynamisch geladenen SSL-Zertifikaten, betroffen sind die Mainline-Versionen 1.31.4 bis 1.31.8), **CVE-2026-123640** (unzureichende Prüfung fehlerhafter ClientHello-Nachrichten in `ngx_stream_ssl_preread_module`) und **CVE-2026-118899** (Endlosschleife im Worker-Prozess beim Lesen von Client-Anfragekörpern über SSL/TLS 1.3) [2][3].

Im Änderungsprotokoll nennt nginx Xint.io für die Meldung von CVE-2026-123007 und Albert von Vexera AI für die Meldung von CVE-2026-123633 [3].

## Technische Einordnung von CVE-2026-123007 und CVE-2026-123633

Das Center for Internet Security (CIS, Sicherheitshinweis `2026-136`) und Wiz Research warnten im November 2026 besonders vor **CVE-2026-123007** und **CVE-2026-123633**. Beide Schwachstellen ermöglichen bei üblichen HTTP/2-Konfigurationen eine Remote-Codeausführung ohne Authentifizierung [6][7][8]: - **CVE-2026-123007 (seit rund zehn Jahren bestehender Heap-Pufferüberlauf in der HTTP/2-Flusskontrolle)**: Die Schwachstelle besteht seit der Einführung von `ngx_http_v2_module` in nginx 1.9.5 im September 2015 und betrifft Serverblöcke mit aktiviertem `http2` [4][6][8]. Ein Ganzzahlunterlauf bei der Verwaltung von `send_window` führt zu einem Heap-Pufferüberlauf im nginx-Worker-Prozess [4][6]. - **CVE-2026-123633 (Use-after-free im HTTP/2-Upstream-Proxy)**: Betroffen sind Server, auf denen HTTP/2 aktiviert ist und die Anfragen über `proxy_pass`, `fastcgi_pass`, `uwsgi_pass`, `scgi_pass` oder `grpc_pass` an ein Upstream-Backend weiterleiten. Diese Konfiguration ist bei Ingress-Controllern, API-Gateways und Reverse-Proxys üblich [5][6]. Der Fehler führt beim Aufbau von Upstream-Verbindungen zu einem Zugriff auf bereits freigegebenen Speicher im Heap des Worker-Prozesses [5][6].

Die Speicherfehler können zur Ausführung beliebigen Codes mit den Rechten des Kontos führen, unter dem der nginx-Worker läuft [6][8].

**Behebung.** Administratoren sollten auf **nginx 1.31.10+** (Mainline) oder **nginx 1.30.8+** (Stable) aktualisieren. Diese Versionen enthalten sowohl die Korrekturen vom 18. November (`1.31.9+` und `1.30.7+`) als auch die Korrektur für `CVE-2026-132779` vom 23. November [2][3][7]. Ist ein sofortiges Update nicht möglich, können Administratoren vorübergehend `http2`, `http3` und `ssl_early_data` an Listenern für nicht vertrauenswürdigen Verkehr deaktivieren, nicht benötigte dynamische `resolver`-Blöcke entfernen und sicherstellen, dass die nginx-Worker unter einem unprivilegierten Konto laufen [2][3][6][7].

## Häufig gestellte Fragen

### Welche nginx-Versionen sind am 23. November 2026 aktuell?

Stand 23. November 2026 sind 1.31.10 im Mainline-Zweig und 1.30.8 im Stable-Zweig die aktuellen Open-Source-Versionen. Laut `CHANGES` erschien 1.31.10 am 23. November 2026. Die Sicherheitshinweise führen 1.30.8 ebenso wie 1.31.10 und höher als von CVE-2026-132779 nicht betroffen auf. Beide Versionen beheben die übermäßige CPU-Auslastung, die bei TLS 1.3 mit `ssl_early_data` auftreten konnte. Die Vorgängerversionen 1.31.9 und 1.30.7 vom 18. November 2026 behoben zehn Schwachstellen mit CVE-Kennung. [2][3]

### Welche Schwachstelle beheben nginx 1.31.10 und 1.30.8 mit CVE-2026-132779?

CVE-2026-132779 ist eine am 23. November 2026 offengelegte Schwachstelle mittleren Schweregrads in nginx 1.21.4 bis 1.31.9. Bei aktivierter TLS-1.3-Direktive `ssl_early_data` konnte ein Client eine übermäßige CPU-Auslastung verursachen. Der Fehler ist ab nginx 1.31.10 und 1.30.8 behoben. [2][3]

### Was sind CVE-2026-123007 und CVE-2026-123633 in nginx?

CVE-2026-123007 und CVE-2026-123633 sind zwei kritische HTTP/2-Schwachstellen, die zu Speicherbeschädigung führen (CVSS v4.0 9,2 und CVSS v3.1 8,1). Wiz Research analysierte beide. nginx behob sie am 18. November 2026 in den Versionen 1.31.9 und 1.30.7. Bei CVE-2026-123007 führt ein seit nginx 1.9.5 bestehender Ganzzahlunterlauf in der Flusskontrolle des HTTP/2-Sendefensters `send_window` zu einem Heap-Pufferüberlauf. CVE-2026-123633 ist ein Use-after-free bei der Weiterleitung von HTTP/2-Verbindungen an ein Upstream-Backend. [2][4][5][6]

### Worin unterscheiden sich die nginx-Zweige Mainline und Stable?

Der Mainline-Zweig mit ungeraden Minor-Versionsnummern wie 1.31.x erhält alle neuen Funktionen, Fehlerbehebungen und Sicherheitsupdates. Das nginx-Team empfiehlt ihn für die meisten Installationen. Der Stable-Zweig mit geraden Minor-Versionsnummern wie 1.30.x erhält ausschließlich Korrekturen für kritische Fehler und rückportierte Sicherheitsupdates, um die Kompatibilität mit Drittanbietermodulen zu erhalten. [1][2]

### Wie können Administratoren die Auswirkungen der nginx-Schwachstellen vom November 2026 begrenzen, wenn ein sofortiges Update nicht möglich ist?

Nur ein Update auf nginx 1.31.10 oder höher beziehungsweise 1.30.8 oder höher behebt alle Schwachstellen vollständig. Vorübergehend können Administratoren an öffentlich erreichbaren Listenern HTTP/2, HTTP/3 und `ssl_early_data` deaktivieren und prüfen, ob nginx-Worker-Prozesse unter einem unprivilegierten Konto laufen. [2][3][6][7]

## Zitierfähige Sätze

- Am 23. November 2026 veröffentlichte nginx die Mainline-Version 1.31.10, um CVE-2026-132779 zu beheben. Diese Schwachstelle mittleren Schweregrads betraf die Versionen 1.21.4 bis 1.31.9 und konnte bei Verwendung von `ssl_early_data` mit TLS 1.3 zu übermäßiger CPU-Auslastung führen. `security_advisories.html` führt 1.31.10+ und 1.30.8+ als nicht betroffen auf. [2][3]
- Am 18. November 2026 veröffentlichte nginx die Mainline-Version 1.31.9 und die Stable-Version 1.30.7. Die Updates behoben zehn Schwachstellen in 1.31.9 und neun in 1.30.7. [2][3]
- CVE-2026-123007 und CVE-2026-123633 sind HTTP/2-Schwachstellen, die eine Remote-Codeausführung ohne Authentifizierung ermöglichen. Die NVD gibt für beide einen CVSS-v4.0-Basiswert von 9,2 (kritisch) und einen CVSS-v3.1-Wert von 8,1 (hoch) an. [4][5][6]
- CVE-2026-123007 ist ein Ganzzahlunterlauf mit Heap-Pufferüberlauf bei der Verarbeitung von `send_window` in `ngx_http_v2_module`. Betroffen waren die nginx-Versionen 1.9.5 bis 1.31.8, einschließlich der Stable-Version 1.30.6. [2][4][6]
- Igor Sysoev veröffentlichte nginx erstmals am 4. Oktober 2004 unter der 2-Klausel-BSD-Lizenz. Seit Mai 2019 pflegt F5, Inc. das Projekt. [1]

## Zeitleiste

- 2004-10-04: Igor Sysoev veröffentlicht nginx 0.1.0 unter der 2-Klausel-BSD-Lizenz. [1]
- 2015-09: nginx 1.9.5 führt `ngx_http_v2_module` zur Unterstützung von HTTP/2 ein. Das Modul enthält bereits den Fehler in der `send_window`-Logik, der später als CVE-2026-123007 erfasst wird. [2][6]
- 2019-05: F5, Inc. schließt die Übernahme von NGINX, Inc. ab. [1]
- 2026-11-18: nginx veröffentlicht 1.31.9 (Mainline) und 1.30.7 (Stable). Die Updates beheben zehn Schwachstellen mit CVE-Kennung, darunter CVE-2026-123007 und CVE-2026-123633 zur Remote-Codeausführung über HTTP/2 (CVSS 9,2) sowie CVE-2026-121810, CVE-2026-123634, CVE-2026-113425 und CVE-2026-125283. [2][3][6]
- 2026-11-23: nginx veröffentlicht die Mainline-Version 1.31.10 und führt 1.31.10+ sowie die Stable-Versionen ab 1.30.8 auf `security_advisories.html` als nicht betroffen auf. Das Update behebt CVE-2026-132779 (übermäßige CPU-Auslastung bei TLS 1.3 mit `ssl_early_data`) sowie einen Fehler bei der CPU-Auslastung im Zusammenhang mit SSL-Verbindungen zu Backends. [2][3]

## Quellen

1. nginx news and official project documentation. nginx.org / F5, Inc.. https://nginx.org/en/ (geprüft 2026-11-23; tier 3: official site)
2. nginx security advisories. nginx.org. veröffentlicht 2026-11-23. https://nginx.org/en/security_advisories.html (geprüft 2026-11-23; tier 3: official site)
3. Changes with nginx 1.31.10 (23 Nov 2026) and 1.31.9 (18 Nov 2026). nginx.org. veröffentlicht 2026-11-23. https://nginx.org/en/CHANGES (geprüft 2026-11-23; tier 3: official site)
4. NVD - CVE-2026-123007 Detail (nginx HTTP/2 send_window integer underflow and heap-based buffer overflow). National Vulnerability Database (NIST). veröffentlicht 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123007 (geprüft 2026-11-23; tier 1: government or public registry)
5. NVD - CVE-2026-123633 Detail (nginx HTTP/2 upstream proxy worker_connections use-after-free). National Vulnerability Database (NIST). veröffentlicht 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123633 (geprüft 2026-11-23; tier 1: government or public registry)
6. Unauthenticated Remote Code Execution in NGINX: CVE-2026-123633 and CVE-2026-123007 | Wiz Blog. Wiz Research. veröffentlicht 2026-11-18. https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities (geprüft 2026-11-23; tier 3: official site)
7. Multiple Vulnerabilities in NGINX Could Allow for Remote Code Execution (CIS Advisory 2026-136). Center for Internet Security (CIS). veröffentlicht 2026-11-19. https://www.cisecurity.org/advisory/multiple-vulnerabilities-in-nginx-could-allow-for-remote-code-execution_2026-136 (geprüft 2026-11-23; tier 2: academic or news)
8. 10-Year-Old NGINX HTTP/2 Flaw Lets Unauthenticated Attackers Execute Code on Servers. The Hacker News. veröffentlicht 2026-11-19. https://thehackernews.com/2026/11/10-year-old-nginx-http2-flaw-lets.html (geprüft 2026-11-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "nginx." Version 6c211448, 2026-11-23. https://mimirwiki.com/de/wiki/nginx

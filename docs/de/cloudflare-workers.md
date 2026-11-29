---
title: "Cloudflare Workers"
subtitle: "Serverless-Ausführungsplattform von Cloudflare, die JavaScript, TypeScript, Python, Rust und WebAssembly über V8-Isolates und die Laufzeitumgebung workerd ausführt"
canonical_url: https://mimirwiki.com/de/wiki/cloudflare-workers
language: de
page_class: entity
revision_sha256: 7f86c337495e514cd1543899d1e730b236dc064e9e49e6ab888473090f71abb3
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/cloudflare-workers.md
  txt: https://mimirwiki.com/de/wiki/cloudflare-workers.txt
  json: https://mimirwiki.com/de/wiki/cloudflare-workers.json
  jsonld: https://mimirwiki.com/de/wiki/cloudflare-workers.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-workers
  ko: https://mimirwiki.com/ko/wiki/cloudflare-workers
  ja: https://mimirwiki.com/ja/wiki/cloudflare-workers
  zh: https://mimirwiki.com/zh/wiki/cloudflare-workers
  es: https://mimirwiki.com/es/wiki/cloudflare-workers
  fr: https://mimirwiki.com/fr/wiki/cloudflare-workers
  pt: https://mimirwiki.com/pt/wiki/cloudflare-workers
  ru: https://mimirwiki.com/ru/wiki/cloudflare-workers
  it: https://mimirwiki.com/it/wiki/cloudflare-workers
  hi: https://mimirwiki.com/hi/wiki/cloudflare-workers
  ar: https://mimirwiki.com/ar/wiki/cloudflare-workers
---

# Cloudflare Workers

> Cloudflare Workers ist eine Serverless-Compute-Plattform von Cloudflare, die JavaScript, TypeScript, Python, Rust und WebAssembly im globalen Netzwerk mithilfe von V8-Isolates und der Laufzeitumgebung workerd ausführt. Die 2017 angekündigte Plattform bietet Web-Standard-APIs, Node.js-Kompatibilität und Storage-Bindings. Stand 2026-11-23 bietet Cloudflare die Tarife Workers Free und Workers Paid ab 5 USD pro Monat an.

Cloudflare Workers ist eine von Cloudflare, Inc. betriebene Serverless-Compute-Plattform, die Anwendungen von Entwicklern im globalen Netzwerk von Cloudflare ausführt. Dabei kommen V8-Isolates und die Open-Source-Laufzeitumgebung workerd zum Einsatz. Die Plattform wurde am 29. September 2017 angekündigt und unterstützt JavaScript, TypeScript, Python, Rust und WebAssembly (Wasm)-Workloads mit Web-Plattform-APIs sowie einer nativ implementierten Teilmenge der Node.js-APIs. Cloudflare veröffentlichte workerd, die JavaScript- und WebAssembly-Server-Laufzeitumgebung hinter Cloudflare Workers, am 27. September 2022 unter der Apache-2.0-Lizenz. Stand 2026-11-23 bietet Cloudflare einen Tarif Workers Free mit höchstens 100.000 Anfragen pro Tag sowie einen Tarif Workers Paid ab 5 USD pro Monat nach dem Standard-Nutzungsmodell an, ohne Gebühren für Egress oder Bandbreite.

**Auch bekannt als:** Workers, CF Workers, workerd

## Wichtige Fakten

- **Entwickler:** Cloudflare, Inc. [2]
- **Ausführungsmodell:** V8-Isolates im globalen Netzwerk von Cloudflare [6]
- **Open-Source-Laufzeitumgebung:** workerd (Apache-2.0-Lizenz) [10]
- **Limit Workers Free:** 100.000 Anfragen pro Tag, 10 ms CPU-Zeit pro Aufruf (Stand 2026-11-23) [4]
- **Preise Workers Paid:** Mindestbetrag 5 USD pro Monat (10 Mio. Anfragen und 30 Mio. CPU-ms inklusive) (Stand 2026-11-23) [4]

## Grunddaten

- **Entwickler:** Cloudflare, Inc. (SEC CIK 0001477333) [2]
- **Erstankündigung:** 29. September 2017 [12]
- **Ausführungsengine:** V8-JavaScript-Engine (Isolates) [6]
- **Open-Source-Laufzeitumgebung:** workerd (Apache-2.0-Lizenz, Beta angekündigt am 27. September 2022) [11]
- **Erstklassig unterstützte Sprachen:** JavaScript, TypeScript, Python, Rust (Stand 2026-11-23) [7]
- **WebAssembly-Sprachen:** WebAssembly (Wasm)-Ziele, darunter C, C++, Kotlin und Go (Stand 2026-11-23) [7]
- **Node.js-Kompatibilität:** Standardmäßig aktiviert für Kompatibilitätsdaten ab dem 2026-08-04 (Stand 2026-11-23) [9]
- **Tarif Workers Free:** 100.000 Anfragen pro Tag; 10 ms CPU-Zeit pro Aufruf (Stand 2026-11-23) [4]
- **Tarif Workers Paid:** Mindestbetrag 5 USD pro Monat; 10 Mio. Anfragen und 30 Mio. CPU-ms pro Monat inklusive; keine Egress-Gebühren (Stand 2026-11-23) [4]
- **Speicher pro Isolate:** 128 MB (JavaScript-Heap und WebAssembly-Allokationen) (Stand 2026-11-23) [5]
- **Größe und Start des Workers:** Unkomprimiertes Bundle mit 64 MiB; Startzeitlimit von 1 Sekunde (Stand 2026-11-23) [5]
- **Maximale CPU-Zeit (Paid):** 5 Minuten pro HTTP-Anfrage (Standard: 30 Sekunden); 15 Minuten für Cron Triggers mit einem Intervall von einer Stunde oder mehr (Stand 2026-11-23) [5]

## Architektur der V8-Isolates von Cloudflare Workers und die Laufzeitumgebung workerd

Cloudflare Workers führt Anwendungen von Nutzern mit der V8-JavaScript-Engine auf dem globalen Netzwerk verteilter Server von [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare) aus.[6] Jeder Server betreibt Instanzen der Workers-Laufzeitumgebung, und jede Instanz beherbergt Hunderte oder Tausende V8-Isolates. Dabei handelt es sich um leichtgewichtige Ausführungskontexte mit getrennten Speicher-Sandboxes.[6] Die Laufzeitumgebung initialisiert pro Container einen einzigen V8-Host-Prozess und führt Benutzerskripte innerhalb von Isolates in diesem Prozess aus. Containerbasierte Serverless-Architekturen starten dagegen für jede Funktion einen eigenen Sprachlaufzeit-Prozess oder eine eigene virtuelle Maschine.[6] Laut der Dokumentation von Cloudflare startet ein V8-Isolate etwa hundertmal schneller und benötigt beim Start eine Größenordnung weniger Speicher als ein Node.js-Prozess in einem Container oder einer virtuellen Maschine.[6]

Anfragen, die an eine Subdomain `*.workers.dev` oder eine von Cloudflare verwaltete Domain gerichtet sind, rufen den exportierten `fetch(request, env, ctx)`-Handler eines Workers auf. Dieser Handler ist im ES-Modules-Syntax geschrieben und gibt ein `Response`-Objekt zurück.[6] Jede Worker-Instanz verarbeitet Anfragen, auch gleichzeitige Anfragen, die auf asynchrone I/O warten, in einer einzigen Event-Loop.[6] Isolates können entfernt werden, wenn die Host-Ressourcen knapp werden, wenn ein Worker seine Ressourcenlimits erreicht oder wenn der Code verdächtiges Verhalten zeigt, mit dem er die Sandbox verlassen will.[6] Da nicht garantiert ist, dass zwei Anfragen dieselbe Instanz eines Workers erreichen, rät Cloudflare davon ab, veränderlichen Zustand im globalen Scope zu speichern.[6]

Die Open-Source-Server-Laufzeitumgebung hinter Cloudflare Workers ist `workerd` (ausgesprochen „worker-dee“). Sie wird auf GitHub unter der Apache-2.0-Lizenz veröffentlicht.[10][11] Entwickler verwenden `workerd`, um Workers-kompatible Anwendungen selbst zu hosten, lokale Entwicklungs- und Testumgebungen zu betreiben oder einen programmierbaren Forward- oder Reverse-HTTP-Proxy zu betreiben.[10] Cloudflare beschreibt sechs Designprinzipien für `workerd`:[10]

- Server-first-Design, das speziell auf Serverlasten ausgerichtet ist und CLI- und GUI-Umgebungen ausschließt.[10]
- Standardbasierte integrierte APIs, die an Web-Plattform-Spezifikationen wie `fetch()` angelehnt sind.[10]
- Nanoservices, die unabhängig deploybare Komponenten ermöglichen, sich innerhalb desselben Threads und Prozesses gegenseitig aufzurufen.[10]
- Homogene Bereitstellung auf allen Maschinen eines Clusters, um das Load Balancing zu vereinfachen.[10]
- Capability Bindings, die Dienste und externe Ressourcen über explizite Referenzen verknüpfen, um das Risiko von Server-Side Request Forgery (SSRF) zu verringern.[10]
- Datumsbasierte Abwärtskompatibilität: Jede `workerd`-Versionskennung entspricht dem höchsten Kompatibilitätsdatum, das sie unterstützt, und bewahrt das historische API-Verhalten für ältere Kompatibilitätsdaten.[10]

`workerd` wird mit Bazel gebaut und auf Linux und macOS (`x86-64` und `arm64`) sowie auf Windows (`x86-64`) getestet.[10] Die native Konfiguration verwendet das Textformat von Cap'n Proto. Mit `workerd serve wrangler.jsonc` lassen sich zusätzlich Wrangler-Konfigurationen laden, die mit `esbuild` gebündelt wurden.[10] Stand 2026-11-25 verzeichnete das GitHub-Repository `cloudflare/workerd` 9,3 Tsd. Sterne, 846 Forks und 14.147 Commits.[10] Cloudflare warnt, dass `workerd` allein keine ausreichend gehärtete Sandbox gegen Implementierungsfehler bietet. Für nicht vertrauenswürdigen Code ist daher eine äußere virtuelle Maschine oder Sandbox erforderlich. Der gehostete Dienst Cloudflare Workers setzt zusätzliche Schutzschichten (Defense in Depth) ein.[10]

## Laufzeit-APIs, Web-Standards und Node.js-Kompatibilität von Cloudflare Workers

Cloudflare Workers implementiert Web-Plattform-APIs, damit Anwendungscode den JavaScript-Web-Standards in Browsern und Server-Laufzeitumgebungen folgen kann.[8] Zu den integrierten Laufzeit-APIs gehören Fetch, Request, Response, Headers, Cache, Streams (`ReadableStream`, `WritableStream` und `TransformStream`), Web Crypto, WebSockets, TCP-Sockets, Encoding, EventSource, MessageChannel, Performance und Timer, Scheduler, HTMLRewriter, Remote Procedure Call (RPC), Context (`ctx`), Bindings (`env`) sowie Event-Handler für Fetch-, Scheduled-, Queue-, Email-, Alarm-, Tail- und Connect-Events.[8]

In der Laufzeit-API-Dokumentation von Cloudflare heißt es, dass Workers Web-Plattform-APIs wiederverwendet, um die Interoperabilität zwischen WinterCG-JavaScript-Laufzeitumgebungen zu gewährleisten.[8] Im weiteren Standardisierungsumfeld legt das Technical Committee 55 von Ecma International fest, das als WinterTC (Technical Committee on Web-interoperable Server Runtimes) bekannt ist. Es standardisiert eine minimale gemeinsame API, die mit dem Web geteilt wird, und zwar für serverseitige JavaScript-Laufzeitumgebungen. Das Gremium arbeitet mit WHATWG und W3C an Spezifikationen für Web-APIs zusammen und veröffentlicht Standards für interoperable serverseitige APIs.[1]

Um npm-Pakete auszuführen, die von Node.js-Bibliotheken abhängen, stellt Cloudflare Workers eine Teilmenge der Node.js-APIs über zwei Mechanismen bereit: zum einen native integrierte Implementierungen, die sich am aktuellen Release von Node.js orientieren, zum anderen Polyfill-Shims, die Wrangler über `unenv` einfügt. Nicht implementierte Methoden dieser Shims tun entweder nichts oder werfen einen Fehler.[9] Das Laufzeitverhalten wird durch das Kompatibilitätsdatum und die Kompatibilitätsflags eines Workers gesteuert.[8][9] Für Kompatibilitätsdaten ab dem 2026-08-04 aktiviert Cloudflare Workers standardmäßig sowohl `nodejs_compat` als auch `nodejs_compat_v2`. Projekte, die dies nicht wünschen, fügen `no_nodejs_compat` und `no_nodejs_compat_v2` hinzu.[9] Kompatibilitätsdaten vom 2024-09-23 bis zum 2026-08-03 werden über das Flag `nodejs_compat` aktiviert, das außerdem die automatische Injektion von `unenv`-Polyfills auslöst. Das separate Flag `nodejs_als` aktiviert nur `AsyncLocalStorage`.[9]

Stand 2026-11-23 dokumentiert Cloudflare folgende Abdeckung der Node.js-Laufzeitkompatibilität:[9]

- Nativ unterstützte Module: `assert`, `AsyncLocalStorage`, `Buffer`, `crypto`, Debugger (über die Integration in Chrome DevTools), Diagnostics Channel, Errors, `EventEmitter`, `fs`, Globals, `http`, `https`, `net`, `path`, `process`, Punycode (veraltet), Query Strings, `stream`, `StringDecoder`, `timers`, `url`, `util`, Web-Crypto-API, Web-Streams-API und `zlib`.[9]
- Teilweise unterstützte Module: Console, `dns`, Module, OS, Performance Hooks, Test Runner und `tls` (TLS/SSL).[9]
- Nicht funktionsfähige Import-only-Stub-Module, die mit `nodejs_compat` je nach Kompatibilitätsdatum aktiviert werden: `node:http2` (2025-09-01), `node:vm` (2025-10-01), `node:cluster`, `node:domain`, `node:trace_events` und `node:wasi` (2025-12-04), `node:_stream_wrap`, `node:dgram`, `node:inspector` und `node:sqlite` (2026-01-29) sowie `node:child_process`, `node:readline`, `node:repl`, `node:tty`, `node:v8` und `node:worker_threads` (2026-03-17).[9]

## Sprachen, Entwicklerwerkzeuge und Plattform-Bindings von Cloudflare Workers

Cloudflare Workers unterstützt mehrere Programmiersprachen, lokale Entwicklungswerkzeuge, Web-Frameworks und direkte Bindings zu den Diensten der Cloudflare-Plattform.[3][7] Stand 2026-11-23 führt die Plattform vier Sprachen mit erstklassiger Unterstützung auf: JavaScript, TypeScript, Python (über Python Workers) und Rust (in der Dokumentationsnavigation als Beta gekennzeichnet).[3][7] Über die Unterstützung von WebAssembly (Wasm)-Binärdateien können Entwickler außerdem Workers in Sprachen bereitstellen, die zu Wasm kompiliert werden, darunter C, C++, Kotlin und Go.[7]

Entwickler bauen, testen und deployen Workers mit der Wrangler CLI, dem Cloudflare Vite Plugin, Miniflare, der Vitest-Integration sowie der integrierten CI/CD über Workers Builds (mit den Integrationen für GitHub und GitLab) oder über externe Pipelines wie GitHub Actions und GitLab CI/CD.[3] Cloudflare veröffentlicht Leitfäden zu Framework-Integrationen für Web- und API-Frameworks, darunter React, Vue, SvelteKit, Next.js (mit dem OpenNext-Adapter), Astro, React Router, Remix 3, Nuxt, Angular, Hono, TanStack Start, Qwik, Solid, FastAPI und Flask.[3] Statische Frontend-Assets lassen sich direkt über das [Content-Delivery-Netzwerk](https://mimirwiki.com/de/wiki/content-delivery-network) von Cloudflare ausliefern und werden zusammen mit der Worker-Logik gecacht. Smart Placement optimiert das Routing von Backend-Anfragen zu externen Datenspeichern.[3] Stand 2026-11-23 veröffentlicht die Dokumentation von Cloudflare Workers außerdem einen [llms.txt](https://mimirwiki.com/de/wiki/llms-txt)-Index, `llms-full.txt`, Ansichten einzelner Seiten als [Markdown](https://mimirwiki.com/de/wiki/markdown) sowie Links zu den [Model Context Protocol](https://mimirwiki.com/de/wiki/model-context-protocol)-Servern von Cloudflare.[3]

In ihrem Geschäftsbericht für das Geschäftsjahr 2025 bei [SEC EDGAR](https://mimirwiki.com/de/wiki/sec-edgar) ordnet Cloudflare Cloudflare Workers, Cloudflare Workers for Platforms (eine mandantenfähige, verwaltete Ausführungsumgebung, in der Plattformkunden Code von Endnutzern ausführen) und Cloudflare Pages den Compute-Entwicklerlösungen zu.[2] Workers verbinden sich über explizite `env`-Bindings mit Speicher-, Compute-, KI- und Medienservices:[2][3]

- Speicher und Datenbanken: Durable Objects (zustandsbehaftete Echtzeitkoordination), D1 (serverlose SQL-Datenbank), Workers KV (global verteilter Key-Value-Speicher mit am Edge gecachten Lesezugriffen), Queues (asynchrone Nachrichtenwarteschlangen ohne Egress-Gebühren), Hyperdrive (Connection Pooling, Routing-Optimierung und Query-Caching für externe Datenbanken) sowie R2 (Objektspeicher ohne Egress-Gebühren).[2][3]
- Compute und KI: Workers AI (Machine-Learning-Inferenz auf serverlosen GPUs), Workflows (dauerhafte mehrstufige Ausführung mit automatischen Wiederholungsversuchen), Vectorize (Vektordatenbank für Embeddings und semantische Suche), Browser Run (programmatisch gesteuerte serverlose Browserinstanzen), Service Bindings (HTTP- und `WorkerEntrypoint`-RPC-Aufrufe zwischen Workers), Dynamic Worker Loaders sowie der Dispatcher von Workers for Platforms.[2][3]
- Medien- und Betriebs-Bindings: Cache, Images, Stream, Media Transformations, Assets, Analytics Engine, Rate Limiting, Secrets, Secrets Store (Beta), mTLS-Zertifikate und Umgebungsvariablen.[3]

## Tarife und Preise von Cloudflare Workers

Cloudflare Workers ist in einem Tarif Workers Free, einem Tarif Workers Paid mit einem monatlichen Mindestbetrag von 5 USD pro Konto sowie in vertraglich vereinbarten Workers-Enterprise-Konten erhältlich.[4] Konten verwenden standardmäßig Workers Free. Dieser Tarif bietet tägliche Kontingente für Workers, Pages Functions, Workers KV und Hyperdrive.[4] Workers Paid verwendet das Standard-Nutzungsmodell, gewährt monatliche Kontingente für Workers, Pages Functions, Workers KV, Hyperdrive und Durable Objects und erhebt keine zusätzlichen Gebühren für Datenübertragung (Egress) oder Bandbreite.[4] Für alle Pages Functions gelten dieselben Abrechnungsregeln wie für Workers.[4] Ältere Nutzungsmodelle (Workers Unbound und Workers Bundled) bestehen in einigen älteren Konfigurationen noch fort. Cloudflare hat Bundled Workers am 1. März 2024 auf das Standardpreismodell umgestellt und dabei automatisch ein CPU-Limit von 50 Millisekunden eingeführt.[4]

Stand 2026-11-23 veröffentlicht Cloudflare folgende Preise für Workers-Compute in den Tarifen Free und Paid (Standard):[4]

| Metrik | Workers Free | Workers Paid (Standard) |
| --- | --- | --- |
| Grundgebühr | 0 USD | mindestens 5 USD pro Monat |
| Eingehende Anfragen | 100.000 pro Tag | 10 Mio. pro Monat inklusive, danach 0,30 USD pro weitere Million |
| Dauer (Echtzeit) | Keine Gebühr | Keine Gebühr und kein Limit |
| CPU-Zeit | 10 ms pro Aufruf | 30 Mio. CPU-ms pro Monat inklusive, danach 0,02 USD pro weitere Million CPU-ms |
| Maximale CPU-Zeit pro Aufruf | 10 ms | 5 Minuten für HTTP (Standard 30 Sekunden); 15 Minuten für Cron Triggers mit einem Intervall von einer Stunde oder mehr |
| Anfragen an statische Assets | Kostenlos und unbegrenzt | Kostenlos und unbegrenzt |

Cloudflare berechnet keine Gebühren für ausgehende Subrequests, die ein Worker initiiert.[4] WebSocket-Verbindungen zählen mit dem initialen Upgrade-Handshake als eine einzige Anfrage. Weitergeleitete Nachrichten verursachen keine Gebühren pro Nachricht.[4] Ist Workers Caching aktiviert, werden Cache-Treffer mit dem Satz pro Anfrage abgerechnet (einschließlich statischer Assets und Worker-zu-Worker-Aufrufe). CPU-Zeit fällt nur an, wenn der Worker bei einem Cache-Miss oder Bypass ausgeführt wird.[4] Kontoinhaber können ein Ausgabenlimit für Workers festlegen. Dieses blockiert neue Aufrufe, sobald die Anfrage- und CPU-Kosten nach Abzug der Kontingente eine gewählte Schwelle überschreiten. Die 5-USD-Grundgebühr bleibt dabei unberücksichtigt. Alternativ lassen sich nicht blockierende E-Mail-Benachrichtigungen konfigurieren.[4]

Auf der Preisseite für Workers nennt Cloudflare außerdem Kontingente und Überschreitungstarife für angrenzende Entwicklerdienste, Stand 2026-11-23:[4]

| Dienst und Metrik | Workers Free | Workers Paid |
| --- | --- | --- |
| Geschriebene Workers-Logs-Ereignisse | 200.000 pro Tag (3 Tage Aufbewahrung) | 20 Mio. pro Monat inklusive, danach 0,60 USD pro Million (7 Tage Aufbewahrung) |
| Workers Trace Events Logpush | Nicht verfügbar | 10 Mio. Anfragen pro Monat inklusive, danach 0,05 USD pro Million |
| Gelesene Workers-KV-Schlüssel | 100.000 pro Tag | 10 Mio. pro Monat inklusive, danach 0,50 USD pro Million |
| Geschriebene, gelöschte oder aufgelistete Workers-KV-Schlüssel | je 1.000 pro Tag | je 1 Mio. pro Monat inklusive, danach je 5,00 USD pro Million |
| Workers-KV-Speicher und Namespaces | 1 GB; 1.000 Namespaces | 1 GB (+0,50 USD/GB-Monat); die ersten 1.000 Namespaces (+0,10 USD pro weiterem Namespace und Monat) |
| Hyperdrive-Datenbankabfragen | 100.000 pro Tag | unbegrenzt |
| Standardoperationen von Queues (pro 64-KB-Nachrichtenblock) | 10.000 pro Tag (24 Stunden Aufbewahrung; 10.000 Queues) | 1 Mio. pro Monat (+0,40 USD pro Million; Standardaufbewahrung 4 Tage, bis zu 14 Tage; die ersten 10.000 Queues inklusive, +0,10 USD pro weiterer Queue und Monat) |
| Workflows-Schritte und Speicher | 3.000 Schritte pro Tag; 1 GB-Monat (Anfragen werden mit Workers geteilt) | 500.000 Schritte pro Monat (+0,80 USD je 100.000); 1 GB-Monat (+0,20 USD/GB-Monat) |
| D1 gelesene Zeilen | 5 Mio. pro Tag | 25 Mrd. pro Monat inklusive, danach 0,001 USD pro Million |
| D1 geschriebene Zeilen | 100.000 pro Tag | 50 Mio. pro Monat inklusive, danach 1,00 USD pro Million |
| D1-Speicher und Datenbanken | 5 GB insgesamt; 10 Datenbanken | 5 GB (+0,75 USD/GB-Monat); 100.000 Datenbanken (+0,10 USD pro weiterer Datenbank und Monat) |

Cloudflare weist darauf hin, dass Workers Logs ab dem 1. Dezember 2026 auf die Preise von Cloudflare Observability umgestellt wird. Die Abrechnung der Workflows-Schritte und des Speichers beginnt an dem Datum, das im Changelog zur Abrechnung von Workflows angekündigt wird.[4] Queues erfasst Operationen für jede einzelne Nachricht pro 64-KB-Block. Dabei entspricht 1 KB 1.000 Bytes, und es fallen rund 100 Bytes interne Metadaten an. Eine typische Zustellung verursacht deshalb drei Operationen (Schreiben, Lesen und Löschen), ohne Egress-Gebühren.[4]

## Betriebs- und Ressourcenlimits von Cloudflare Workers

Cloudflare Workers erzwingt Limits für Konten, Ausführung, Netzwerk und Deployment, und zwar sowohl im Tarif Workers Free als auch im Tarif Workers Paid.[5] Stand 2026-11-23 nennt Cloudflare folgende zentrale Konto- und Plattformlimits:[5]

| Limit | Workers Free | Workers Paid |
| --- | --- | --- |
| Anfragen pro Tag | 100.000 pro Tag (Zurücksetzung um 00:00 UTC) | Kein Limit |
| CPU-Zeit pro HTTP-Anfrage | 10 ms | 5 Minuten (Standard 30 Sekunden) |
| CPU-Zeit pro Cron Trigger | 10 ms | 5 Minuten (bei Intervallen unter einer Stunde); 15 Minuten (bei einem Intervall von einer Stunde oder mehr) |
| Speicher pro Isolate | 128 MB | 128 MB |
| Subrequests pro Aufruf | 50 (1.000 zu internen Diensten) | 10.000 (konfigurierbar bis 10 Mio.) |
| Gleichzeitige ausgehende Verbindungen, die auf Header warten | 6 | 6 |
| Umgebungsvariablen pro Worker (Secrets und Text) | 64 (je 5 KB) | 128 (je 5 KB) |
| Größe des Worker-Bundles (unkomprimiert) | 64 MiB | 64 MiB |
| Startzeit des Workers (globaler Scope) | 1 Sekunde | 1 Sekunde |
| Workers pro Konto | 100 | 500 |
| Aufbewahrung von Versionen | 30 Tage (die 100 neuesten bleiben erhalten) | 30 Tage (die 100 neuesten bleiben erhalten) |
| Cron Triggers pro Konto | 5 | 1.000 |
| Statische Asset-Dateien pro Worker-Version | 20.000 (je 25 MiB) | 100.000 (je 25 MiB) |

Zur CPU-Zeit zählt nur die aktive Ausführung des Skripts. Wartezeiten auf Netzwerk-I/O wie `fetch()`, KV-Lesezugriffe oder Datenbankabfragen sind davon ausgenommen.[5] Cloudflare gibt an, dass ein durchschnittlicher Worker pro Anfrage etwa 2,2 ms CPU-Zeit verbraucht. Aufwendigere Workloads, etwa Authentifizierung, Server-Side Rendering oder das Parsen großer Payloads, benötigen typischerweise 10 bis 20 ms.[5] Das Überschreiten des täglichen Anfragelimits im Tarif Workers Free löst Fehler 1027 aus. Routen lassen sich dabei so konfigurieren, dass sie entweder fail open (der Worker wird umgangen) oder fail closed (die Fehlerseite wird zurückgegeben) reagieren.[5] Das Überschreiten des CPU- oder Speicherlimits liefert Fehler 1102 (`exceededCpu` oder `exceededMemory` in Analytics und Logpush). Das Überschreiten des globalen Startzeitlimits von 1 Sekunde führt dazu, dass das Deployment mit dem Fehlercode 10021 abgelehnt wird.[5]

Die Speichergrenze von 128 MB gilt für den gesamten Isolate, also für den JavaScript-Heap und die WebAssembly-Allokationen zusammen. Ein Isolate kann mehrere gleichzeitige Anfragen verarbeiten.[5] Überschreitet ein Isolate 128 MB, lässt die Laufzeitumgebung laufende Anfragen abschließen und leitet neue Anfragen an einen frischen Isolate weiter. Eingehende Anfragen werden nur unter extremer Last abgebrochen.[5] HTTP-ausgelöste Workers haben keine harte Obergrenze für die Echtzeitdauer, solange der Client verbunden bleibt. Mit `ctx.waitUntil()` kann die Ausführung bis zu 30 Sekunden nach Abschluss einer Antwort oder einem Verbindungsabbruch des Clients fortgesetzt werden. Cron Triggers, Durable-Object-Alarme und Queue-Consumer sind auf 15 Minuten Echtzeitdauer begrenzt.[5] Bei routinemäßigen Laufzeit-Updates haben Prozesse der vorherigen Laufzeitversion bis zu 20 Minuten Zeit, bestehende Streaming-HTTP-Antworten und WebSockets abzuschließen.[5]

Jede Anfrage der obersten Ebene (einschließlich Workers, die über Service Bindings aufgerufen werden) erlaubt bis zu sechs gleichzeitige ausgehende Verbindungen, die auf Response-Header warten. Dazu zählen `fetch()`, KV, Cache, R2, Queues, TCP-`connect()` und ausgehende WebSockets. Weitere Verbindungen werden in die Warteschlange gestellt, bis die Header eintreffen.[5] Bei Request- und Response-Limits sind URLs auf 16 KB und die gesamten Request- bzw. Response-Header auf je 128 KB begrenzt. Eine erzwungene Größenbegrenzung für den Response-Body gibt es nicht. Es gelten jedoch die Caching-Obergrenzen des CDN von 512 MB in den Tarifen Free, Pro und Business sowie 5 GB im Tarif Enterprise.[5] Die Größe eingehender Request-Bodys richtet sich nach dem Cloudflare-Tarif der Domain: 100 MB in den Tarifen Free und Pro, 200 MB im Tarif Business und bis zu 5 GB im Self-Serve-Tarif Enterprise. Überschreitet ein Body diese Größe, antwortet die Plattform mit HTTP 413. Ausgehende HTTP-Bodys, die aus Durable Objects oder Containern gesendet werden, sind standardmäßig auf 100 MiB begrenzt.[5] Die Routing-Limits erlauben 1.000 Routen pro Zone (50 während `wrangler dev --remote` oder Sitzungen im Quick Editor), 100 Custom Domains pro Zone und 1.000 geroutete Zonen pro Worker.[5] Mandantenfähige Plattformen, die mehr als 500 Workers benötigen, können Workers for Platforms nutzen. Dieser Dienst unterstützt eine unbegrenzte Anzahl an Nutzer-Workers.[5]

## Geschichte und Betriebsmeldungen zu Cloudflare Workers

Cloudflare Workers wurde am 29. September 2017 während der Birthday Week im Cloudflare-Blog vorgestellt. Die Plattform sollte JavaScript-Service-Workers am Netzwerkrand (Edge) von Cloudflare ausführen.[12] Ein Update vom 13. März 2018 wurde später an den Launch-Beitrag angehängt. Es hält die Verfügbarkeit der Plattform fest.[12] Fünf Jahre nach dem Start, am 27. September 2022, kündigte Cloudflare die erste Beta-Version von `workerd` an. Dabei wurde der JavaScript- und WebAssembly-Laufzeitcode hinter Cloudflare Workers als Open-Source-Software unter der Apache-2.0-Lizenz freigegeben.[11]

Am 1. März 2024 stellte Cloudflare Konten vom alten Bundled-Preismodell auf das Standard-Nutzungsmodell um.[4] Ab dem Kompatibilitätsdatum 2024-09-23 veranlasste die Aktivierung von `nodejs_compat` Wrangler dazu, `unenv`-Polyfills automatisch einzufügen.[9] Import-only-Stubs für Node.js-Module wie `node:http2`, `node:vm`, `node:sqlite`, `node:child_process` und `node:worker_threads` werden mit `nodejs_compat` bei Kompatibilitätsdaten vom 2025-09-01 bis zum 2026-03-17 aktiviert. Für Kompatibilitätsdaten ab dem 2026-08-04 aktivieren Workers `nodejs_compat` und `nodejs_compat_v2` standardmäßig.[9] Cloudflare hat außerdem geplant, dass Workers Logs ab dem 1. Dezember 2026 die Preise von Cloudflare Observability übernimmt.[4]

In ihrem Geschäftsbericht für das Geschäftsjahr 2025 bei [SEC EDGAR](https://mimirwiki.com/de/wiki/sec-edgar) erklärt [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare), dass die Nutzung ihrer Entwicklerlösungen, darunter Cloudflare Workers, ihr einen neuen Markt im Bereich Speicher und Compute eröffnet habe. Das Unternehmen gehe davon aus, dass es bei Speicher- und Compute-Workloads zunehmend mit Public-Cloud-Anbietern konkurriere.[2] In den Risikoangaben desselben Berichts meldete Cloudflare einen Betriebsvorfall im Juni 2025. Dabei fiel die zugrunde liegende Speicherinfrastruktur eines Drittanbieters aus, die der Dienst Workers KV nutzt. Das führte zu einem mehrstündigen Dienstausfall, der einen Teil der Dienste und Kunden von Cloudflare betraf.[2] Cloudflare erklärte, dass der Ausfall im Juni 2025 keine wesentlichen Auswirkungen auf das Geschäft, die Ergebnisse der Geschäftstätigkeit oder die Finanzlage hatte.[2]

## Häufig gestellte Fragen

### Wie führt Cloudflare Workers Code mit V8-Isolates aus?

Cloudflare Workers betreibt die V8-JavaScript-Engine innerhalb gemeinsam genutzter Betriebssystemprozesse. Für jede Anwendung eines Nutzers wird ein leichtgewichtiges V8-Isolate mit abgeschottetem Speicher angelegt. Eine einzelne Laufzeitinstanz betreibt Hunderte oder Tausende Isolates und wechselt zwischen ihnen. Die Startkosten des Laufzeitprozesses fallen pro Container nur einmal an. Laut der Dokumentation von Cloudflare starten Isolates etwa hundertmal schneller und benötigen beim Start eine Größenordnung weniger Speicher als ein Node.js-Prozess in einem Container oder einer virtuellen Maschine. [6]

### Was ist workerd, und unter welcher Lizenz wird es vertrieben?

workerd (ausgesprochen „worker-dee“) ist die Open-Source-Server-Laufzeitumgebung für JavaScript und WebAssembly. Sie basiert auf demselben Code, der Cloudflare Workers antreibt, und wird unter der Apache-2.0-Lizenz vertrieben. Cloudflare kündigte die erste Beta-Version am 27. September 2022 an. Sie dient der lokalen Entwicklung, dem Selbsthosting von Workers-Anwendungen und dem programmierbaren HTTP-Proxying. Cloudflare weist darauf hin, dass workerd allein für nicht vertrauenswürdigen Code eine externe Sandbox wie eine virtuelle Maschine benötigt. [10][11]

### Was kostet Cloudflare Workers?

Stand 2026-11-23 bietet Cloudflare einen kostenlosen Tarif Workers Free mit 100.000 Anfragen pro Tag und 10 Millisekunden CPU-Zeit pro Aufruf an. Außerdem gibt es den Tarif Workers Paid mit einem monatlichen Mindestbetrag von 5 USD pro Konto. Im Standard-Nutzungsmodell sind im Tarif Workers Paid 10 Mio. Anfragen und 30 Mio. CPU-Millisekunden pro Monat inklusive. Danach fallen 0,30 USD je weitere Million Anfragen und 0,02 USD je weitere Million CPU-Millisekunden an. Dauer- oder Egress-Gebühren für Bandbreite fallen nicht an. Anfragen an statische Assets und vom Worker initiierte Subrequests sind kostenlos. [4]

### Welche wichtigsten Ressourcenlimits gelten für die Tarife Workers Free und Workers Paid?

Stand 2026-11-23 gelten in beiden Tarifen 128 MB Speicher pro Isolate, eine Größe von 64 MiB für das unkomprimierte Worker-Bundle, ein Startzeitlimit von 1 Sekunde und 6 gleichzeitige ausgehende Verbindungen, die auf Response-Header warten. Der Tarif Workers Free begrenzt den täglichen Traffic auf 100.000 Anfragen, die HTTP-CPU-Zeit auf 10 ms, die Subrequests auf 50 pro Anfrage sowie die Anzahl der Konto-Ressourcen auf 100 Workers und 5 Cron Triggers. Der Tarif Workers Paid hebt das tägliche Anfragelimit auf. Er erhöht die HTTP-CPU-Zeit auf 5 Minuten (Standard 30 Sekunden), erlaubt 10.000 Subrequests pro Anfrage (konfigurierbar bis 10 Mio.) und unterstützt 500 Workers und 1.000 Cron Triggers. [5]

### Welche Programmiersprachen unterstützt Cloudflare Workers?

Stand 2026-11-23 bietet Cloudflare Workers erstklassige Unterstützung für JavaScript, TypeScript, Python (über Python Workers) und Rust. Da die Laufzeitumgebung außerdem WebAssembly (Wasm) ausführt, können Entwickler weitere Sprachen wie C, C++, Kotlin und Go kompilieren und auf Workers ausführen. [7]

### Unterstützt Cloudflare Workers Node.js-APIs?

Ja. Stand 2026-11-23 implementiert Cloudflare Workers eine Teilmenge der Node.js-APIs nativ in der Laufzeitumgebung. Dazu gehören Buffer, crypto, fs, http, https, net, path, process, stream, timers, url, util, zlib und AsyncLocalStorage. Ergänzt wird diese Auswahl durch die unenv-Polyfills von Wrangler und durch Stub-Module für den reinen Import. Für Kompatibilitätsdaten ab dem 2026-08-04 sind nodejs_compat und nodejs_compat_v2 standardmäßig aktiviert, ohne dass zusätzliche Flags nötig sind. [9]

## Zitierfähige Sätze

- Cloudflare kündigte Cloudflare Workers am 29. September 2017 im Cloudflare-Blog an. [12]
- Cloudflare Workers führt Benutzercode in V8-Isolates aus, die in gemeinsam genutzten Laufzeitprozessen im globalen Netzwerk von Cloudflare laufen. [6]
- Cloudflare veröffentlichte am 27. September 2022 die erste Beta-Version von workerd, der JavaScript- und WebAssembly-Laufzeitumgebung hinter Cloudflare Workers, unter der Apache-2.0-Lizenz. [10][11]
- Stand 2026-11-23 bietet Cloudflare Workers erstklassige Unterstützung für JavaScript, TypeScript, Python und Rust sowie WebAssembly (Wasm)-Compilation-Ziele wie C, C++, Kotlin und Go. [7]
- Für Kompatibilitätsdaten ab dem 2026-08-04 aktiviert Cloudflare Workers standardmäßig sowohl nodejs_compat als auch nodejs_compat_v2. [9]
- Stand 2026-11-23 erlaubt der Tarif Workers Free 100.000 Anfragen pro Tag und 10 Millisekunden CPU-Zeit pro Aufruf. Der Tarif Workers Paid hat einen monatlichen Mindestbetrag von 5 USD und enthält 10 Mio. Anfragen und 30 Mio. CPU-Millisekunden pro Monat ohne Egress-Gebühren. [4]
- Stand 2026-11-23 erzwingt Cloudflare Workers in den Tarifen Free und Paid ein Speicherlimit von 128 MB pro Isolate, eine Größe von 64 MiB für das unkomprimierte Worker-Bundle und ein Startzeitlimit von 1 Sekunde. [5]
- Der Geschäftsbericht von Cloudflare für das Geschäftsjahr 2025 bei der SEC nennt einen Ausfall im Juni 2025. Dabei fiel die Drittanbieter-Speicherinfrastruktur aus, die Workers KV nutzt. Es kam zu einem mehrstündigen Dienstausfall ohne wesentliche finanzielle Auswirkungen. [2]

## Zeitleiste

- 2017-09-29: Cloudflare kündigt Cloudflare Workers im Cloudflare-Blog an und stellt JavaScript-Service-Workers vor, die am Edge des Cloudflare-Netzwerks ausgeführt werden. [12]
- 2018-03-13: Cloudflare hängt an den Launch-Beitrag zu Cloudflare Workers vom September 2017 ein Update an, das die Verfügbarkeit des Dienstes festhält. [12]
- 2022-09-27: Cloudflare kündigt die erste Beta-Version von workerd an und stellt die JavaScript- und WebAssembly-Laufzeitumgebung von Cloudflare Workers unter der Apache-2.0-Lizenz als Open Source zur Verfügung. [11]
- 2024-03-01: Cloudflare stellt Bundled-Workers-Konten auf das Standard-Nutzungsmodell um und wendet auf die umgestellten Bundled Workers automatisch ein CPU-Limit von 50 Millisekunden an. [4]
- 2024-09-23: Ab diesem Kompatibilitätsdatum beginnt Cloudflare Workers, bei aktiviertem nodejs_compat die unenv-Polyfills von Wrangler automatisch einzufügen. [9]
- 2025-06: Ein Ausfall der Drittanbieter-Speicherinfrastruktur, die Workers KV nutzt, führt zu einem mehrstündigen Dienstausfall. Dieser wird im Geschäftsbericht von Cloudflare für das Geschäftsjahr 2025 bei der SEC offengelegt. [2]
- 2026-08-04: Cloudflare Workers aktiviert für Workers mit diesem Kompatibilitätsdatum oder später standardmäßig sowohl nodejs_compat als auch nodejs_compat_v2. [9]

## Quellen

1. WinterTC. Ecma International (WinterTC). https://wintertc.org/ (geprüft 2026-11-23; tier 1: government or public registry)
2. cloud-20251231. U.S. Securities and Exchange Commission (EDGAR). https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm (geprüft 2026-11-23; tier 1: government or public registry)
3. Overview · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/ (geprüft 2026-11-23; tier 3: official site)
4. Pricing · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/pricing/ (geprüft 2026-11-23; tier 3: official site)
5. Limits · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/limits/ (geprüft 2026-11-23; tier 3: official site)
6. How Workers works · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/reference/how-workers-works/ (geprüft 2026-11-23; tier 3: official site)
7. Languages · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/languages/ (geprüft 2026-11-23; tier 3: official site)
8. Runtime APIs · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/ (geprüft 2026-11-23; tier 3: official site)
9. Node.js compatibility · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/nodejs/ (geprüft 2026-11-23; tier 3: official site)
10. GitHub - cloudflare/workerd: The JavaScript / Wasm runtime that powers Cloudflare Workers · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/workerd (geprüft 2026-11-23; tier 3: official site)
11. Introducing workerd: the Open Source Workers runtime | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2022-09-27. https://blog.cloudflare.com/workerd-open-source-workers-runtime/ (geprüft 2026-11-23; tier 3: official site)
12. Introducing Cloudflare Workers: Run JavaScript Service Workers at the Edge | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2017-09-29. https://blog.cloudflare.com/introducing-cloudflare-workers/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Cloudflare Workers." Version 7f86c337, 2026-11-25. https://mimirwiki.com/de/wiki/cloudflare-workers

---
title: "Grok"
subtitle: "Familie generativer Modelle künstlicher Intelligenz, Entwickler-API und agentische Anwendungssuite von xAI (SpaceX Super Intelligence LLC)"
canonical_url: https://mimirwiki.com/de/wiki/grok
language: de
page_class: entity
revision_sha256: b4841c67d3f684ca7bddf850f7f1dede63df4ba4d6ca97d353b2647e25eb3f5d
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/grok.md
  txt: https://mimirwiki.com/de/wiki/grok.txt
  json: https://mimirwiki.com/de/wiki/grok.json
  jsonld: https://mimirwiki.com/de/wiki/grok.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok
  ko: https://mimirwiki.com/ko/wiki/grok
  ja: https://mimirwiki.com/ja/wiki/grok
  zh: https://mimirwiki.com/zh/wiki/grok
  es: https://mimirwiki.com/es/wiki/grok
  fr: https://mimirwiki.com/fr/wiki/grok
  pt: https://mimirwiki.com/pt/wiki/grok
  ru: https://mimirwiki.com/ru/wiki/grok
  it: https://mimirwiki.com/it/wiki/grok
  hi: https://mimirwiki.com/hi/wiki/grok
  ar: https://mimirwiki.com/ar/wiki/grok
---

# Grok

> Entwickelt von xAI (SpaceX Super Intelligence LLC), umfasst Grok das quelloffene Mixture-of-Experts-Modell Grok-1 mit 314 Milliarden Parametern (Apache 2.0) und Grok-2 (2024) bis hin zum Flaggschiff Grok 4.7 (`grok-4.7`) aus dem Jahr 2026. Dieses verfügt über ein Kontextfenster von 500.000 Token, einen Wissensstand vom Mai 2026, konfigurierbares verschlüsseltes Reasoning sowie API-Preise von $2.00 pro einer Million Eingabe-Token und $6.00 pro einer Million Ausgabe-Token. Am 12. Oktober 2026 hat xAI The X Subscription eingeführt ($0 Free, $8 Plus, $30 Premium, $100 Super und $200 Ultra pro Monat), das Grok, Grok Bot, Cursor-Coding-Agenten und X Premium in einem gemeinsamen wöchentlichen KI-Nutzungspool bündelt.

Grok ist eine Familie generativer Modelle künstlicher Intelligenz, Entwickler-APIs sowie Konversations- und Programmieranwendungen, die von xAI entwickelt werden (im Jahr 2026 unter SpaceX Super Intelligence LLC / SpaceXSI betrieben) und in `grok.com`, mobile Apps, die Social-Media-Plattform X und die Programmierumgebung Cursor integriert sind. Ende 2026 wird die Familie maßgeblich vom Flaggschiffmodell Grok 4.7 (`grok-4.7`) für Reasoning und Programmierung getragen, ergänzt durch spezialisierte Modelle für Voice sowie für die Bild- und Videoerzeugung (Imagine). Grok wird Entwicklern über die xAI Responses API bereitgestellt, Privatnutzern und Teams über das einheitliche Angebot The X Subscription.

**Auch bekannt als:** Grok, xAI, SpaceX Super Intelligence, Grok 4.7, The X Subscription, Grok-1

## Wichtige Fakten

- **Developer & Corporate Entity:** xAI / SpaceX Super Intelligence LLC (SpaceXSI); subscriptions sold by X Subscription Corp. [4]
- **Flagship 2026 Model:** Grok 4.7 (grok-4.7): 500K-token context, May 2026 knowledge cutoff, $2.00 / $6.00 per 1M input/output tokens [2]
- **Multimodal & Agent Suite:** Grok Chat, Grok Build, Grok Bot, Imagine (Image 2.0 & Video 1.5), Voice API (grok-voice-3.0), Grokipedia [3]
- **The X Subscription (Oct 12, 2026):** Unified plan bundling Grok, Grok Bot, Cursor, and X Premium ($0 Free, $8 Plus, $30 Premium, $100 Super, $200 Ultra) [4]
- **Open-Weight Release:** Grok-1 (xai-org/grok-1): 314B-parameter 8-expert MoE (2 active per token), 64 layers, Apache 2.0 license [7]

## Grunddaten

- **Entwickler:** xAI (SpaceX Super Intelligence LLC / SpaceXSI) [4]
- **Flaggschiffmodell:** Grok 4.7 (grok-4.7) [1]
- **Kontextfenster:** 500.000 Token (Grok 4.7); 8.192 Token (Grok-1 mit offenen Gewichten) [2]
- **Wissensstand (Knowledge Cutoff):** Mai 2026 (Grok 4.7) [2]
- **API-Preise Grok 4.7:** $2.00 / 1 Mio. Eingabe-Token; $6.00 / 1 Mio. Ausgabe-Token [1]
- **API-Preise Voice und Medien:** STS $0.08/Min.; TTS $15/1 Mio. Zeichen; STT $0.10-$0.20/Std.; Bilder ab $0.02/Bild; Video ab $0.02/Sek. [1]
- **Stufen der API-Ratenlimits:** Tier 0 ($0) bis Tier 4 ($5,000+ kumulierte Ausgaben seit 1. Januar 2026): bis zu 500 RPS und 100 Mio. TPM bei Grok 4.5 bis 4.7 [3]
- **Stufen von The X Subscription:** Free ($0), Plus ($8/Monat), Premium ($30/Monat, 4x), Super ($100/Monat, 15x), Ultra ($200/Monat, 50x) [6]
- **Cloud-Partnerplattformen:** xAI API (api.x.ai/v1), Google Cloud Vertex AI, Microsoft Foundry [1]
- **Lizenz für offene Gewichte:** Apache 2.0 (Grok-1-Checkpoint mit 314 Mrd. Parametern unter github.com/xai-org/grok-1) [7]

## Von Grok-1 und Grok-2 bis zu SpaceX Super Intelligence

Grok wurde von xAI entwickelt, um dialogorientiertes Reasoning, Unterstützung beim Programmieren und die Zusammenfassung von Echtzeitinformationen in Verbindung mit dem sozialen Netzwerk X bereitzustellen.[7][8] In der ersten Generation veröffentlichte xAI das Basismodell Grok-1 mit offenen Gewichten (`github.com/xai-org/grok-1` und `huggingface.co/xai-org/grok-1`) unter der Apache-2.0-Lizenz, zusammen mit einem JAX-Referenzcode für die Inferenz.[7] Grok-1 ist ein Sprachmodell mit 314 Milliarden Parametern und Mixture-of-Experts-Architektur (MoE). Es besteht aus 64 Transformer-Schichten mit jeweils 8 Experten pro Schicht, von denen pro Token 2 aktiviert werden. Die Einbettungsdimension beträgt 6.144, es gibt 48 Query-Attention-Köpfe und 8 Key/Value-Köpfe, Rotary Position Embeddings (RoPE), ein SentencePiece-Vokabular mit 131.072 Token, Activation Sharding und Unterstützung für 8-Bit-Quantisierung sowie eine maximale Sequenzlänge von 8.192 Token.[7]

Im August 2024 brachte xAI Grok-2 auf den Markt. Am 12. Dezember 2024 folgte eine verbesserte Version (`grok-2-1212` und `grok-2-vision-1212`), die dreimal so schnell arbeitete. Sie wurde zusammen mit Echtzeit-Websuche, Quellenangaben im Text, einem „Grok-Button“ in der Timeline und dem autoregressiven Bildgenerator Aurora für fotorealistische Bilder kostenlos für alle Nutzer der Plattform X bereitgestellt. Außerdem wurden die API-Preise auf $2 pro Million Eingabe-Token und $10 pro Million Ausgabe-Token gesenkt.[8]

Bis 2026 laufen die Entwicklerdokumentation, Ankündigungen und das Preisportal von xAI unter der Unternehmensgesellschaft SpaceX Super Intelligence LLC (Markenname SpaceXSI, Social-Media-Kennungen `@SpaceXSI` und `@grok`). Direkte Abonnements für Privat- und Teamnutzer werden dagegen ausschließlich über X Subscription Corp. verkauft.[1][4][5] Das Produktportfolio ist über den Chat hinausgewachsen zu einer umfassenden Suite aus Grok Chat, Grok Build (agentisches Programmieren), Grok Bot (autonome KI-Teammitglieder), Grok Imagine (Bild- und Videoerzeugung), Grok Voice und Grokipedia.[3][4]

## Grok 4.7 und der multimodale Modellkatalog

Stand November 2026 ist Grok 4.7 (`grok-4.7`) das Flaggschiff-Basismodell der gesamten Grok-Plattform und der xAI API und wird für alle Text-, Chat- und Softwareentwicklungsaufgaben empfohlen.[1][2] Grok 4.7 bietet ein Kontextfenster von 500.000 Token, konfigurierbaren Reasoning-Aufwand, einen Wissensstand vom Mai 2026 sowie Listenpreise von $2.00 pro Million Eingabe-Token und $6.00 pro Million Ausgabe-Token (eine Senkung der Ausgabekosten um 40 % gegenüber den Preisen von Grok-2 mit $2/$10).[1][2][8]

Zu den wichtigsten technischen Eigenschaften von Grok 4.7 und der Grok-4.x-API-Reihe gehören:[2][3]

- **Verschlüsselte Reasoning-Inhalte**: Über die Responses API von xAI (`POST https://api.x.ai/v1/responses`) liefert `grok-4.7` stets `reasoning.encrypted_content` in der Antwort, auch wenn der Parameter `include` dies nicht ausdrücklich anfordert.[2]
- **Flexible Rollenreihenfolge und Parameterregeln**: Chatmodelle unterstützen beliebige Reihenfolgen der Rollen `system`, `user` und `assistant` im Gesprächskontext.[2] Für `grok-4.20` und alle neueren Modelle werden `logprobs` und `top_logprobs` nicht unterstützt und bei Übergabe stillschweigend ignoriert.[2]
- **Einschränkungen bei Bildeingaben**: Bildfähige Grok-Modelle akzeptieren Dateien im Format `jpg`/`jpeg` und `png` bis 20 MiB pro Bild. Die Anzahl der Bilder pro Anfrage ist nicht begrenzt (innerhalb des Token-Kontextfensters), und Bild- und Textprompts dürfen in beliebiger Reihenfolge verschachtelt werden.[2]
- **Explizite Echtzeitanbindung**: Standardmäßig haben die Grok-API-Modelle keinen Zugriff auf aktuelle Ereignisse nach dem Trainings-Stichtag im Mai 2026, es sei denn, der Aufrufer aktiviert serverseitige Suchwerkzeuge (Web Search, X Search, Collections RAG, Code Execution oder Remote MCP Tools).[1][2]

Über den gesamten xAI-API-Katalog hinweg (ausführlich in den Spezifikationen zu Ratenlimits und Preisen vom November 2026 beschrieben) bietet xAI mehrere Modellfamilien an:[1][2][3]

| Modell- / Endpunktfamilie | Aktive Modellkennungen | Preise / Kerndaten |
| --- | --- | --- |
| Flaggschiff für Sprache und Reasoning | `grok-4.7` (neuestes), `grok-4.6`, `grok-4.5`, `grok-4.3` | 500.000 Kontext (`grok-4.7`); $2.00 / 1 Mio. Eingabe, $6.00 / 1 Mio. Ausgabe |
| Spezialisiert für Agenten und Programmierung | `grok-build-0.1`, `grok-4.20-multi-agent-0309`, `grok-4.20-0309-reasoning`, `grok-4.20-0309-non-reasoning` | Betreibt die agentische Programmierung, das Refactoring und Multi-Agent-Workflows von Grok Build |
| Bilderzeugung (Imagine) | `grok-imagine-image-2.0` (Image 2.0), `grok-imagine-image` | Erzeugung, Bearbeitung und Mehrbild-Bearbeitung in 1K / 2K, ab $0.02 / Bild |
| Videoerzeugung (Imagine) | `grok-imagine-video-1.5` (Video 1.5), `grok-imagine-video-1.5-lite`, `grok-imagine-video` | 480p / 720p / 1080p (bis 15 Sek. in 1080p bei Super und Ultra), Bild-zu-Video, Referenz-zu-Video, Bearbeitung, Verlängerung; ab $0.02 / Sek. |
| Voice- und Audio-API | `grok-voice-3.0`, Text-to-Speech (TTS), Speech-to-Text (STT) | Speech-to-Speech (STS): $0.08/Min.; TTS: $15.00/1 Mio. Zeichen; STT Batch: $0.10/Std.; STT Streaming: $0.20/Std. |

## Architektur der xAI API, Cloud-Integrationen und Stufen der Ratenlimits

Die Entwicklerplattform von xAI stellt die moderne Responses API (`https://api.x.ai/v1/responses`) bereit, eine OpenAI-kompatible REST-Schnittstelle, das native, auf gRPC basierende Python-Paket `xai_sdk` sowie offizielle Integrationen für das Vercel AI SDK (`@ai-sdk/xai`), Google Cloud Vertex AI und Microsoft Foundry.[1][3] Zu den erweiterten Funktionen für Unternehmen gehören Prompt Caching, Context Compaction, Priority Processing, benutzerdefinierte Moderationssteuerung, eine Batch API, Deferred Completions, asynchrone Anfragen, WebSocket-Modus, mTLS-Authentifizierung, regionale Endpunkte und Output Watermarking.[1][3]

Jedes Team der xAI API unterliegt pro Modell Ratenlimits in zwei Dimensionen: Anfragen pro Sekunde (RPS) und Token pro Minute (TPM) bei Sprachmodellen bzw. gleichzeitige Sitzungen (CST) und RPS bei Sprachendpunkten.[3] Das Limit für Anfragen pro Sekunde eines Teams ergibt sich aus seinem Budget pro Minute (`RPM / 48`, mindestens 2 RPS), um die Erschöpfung durch Lastspitzen innerhalb einer einzelnen Sekunde zu verhindern.[3] Alle Prompt-Token (Text, Bild, Audio), Completion-Token, Reasoning-Token und gecachten Prompt-Token zählen auf das TPM-Limit des Modells.[3] Die Stufen der Ratenlimits werden automatisch und dauerhaft freigeschaltet (nie herabgestuft) und richten sich nach den kumulierten API-Ausgaben seit dem 1. Januar 2026:[3]

| Stufe des Ratenlimits | Schwelle kumulierter Ausgaben (seit 1. Jan. 2026) | `grok-4.7` / `4.6` / `4.5` (RPS / TPM) | `grok-4.3` / `grok-build-0.1` / `4.20` (RPS / TPM) | `grok-4.20-multi-agent` (RPS / TPM) | `grok-imagine-image-2.0` (RPS) | `grok-imagine-video-1.5` (RPS) | `grok-voice-3.0` (CST) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tier 0 | $0 (Standard) | 150 RPS / 50M TPM | 37 RPS / 10M TPM | 9 RPS / 2.5M TPM | 6 RPS | 10 RPS | 10 CST |
| Tier 1 | $50 | 172 RPS / 53M TPM | 50 RPS / 15M TPM | 12 RPS / 3.7M TPM | 12 RPS | 20 RPS | 20 CST |
| Tier 2 | $250 | 208 RPS / 60M TPM | 75 RPS / 25M TPM | 18 RPS / 6.2M TPM | 25 RPS | 39 RPS | 50 CST |
| Tier 3 | $1,000 | 312 RPS / 74M TPM | 125 RPS / 45M TPM | 31 RPS / 11M TPM | 50 RPS | 79 RPS | 100 CST |
| Tier 4 | $5,000 | 500 RPS / 100M TPM | 208 RPS / 85M TPM | 56 RPS / 21M TPM | 100 RPS | 158 RPS | 200 CST |
| Enterprise | Individuell (über sales@x.ai) | Individuell | Individuell | Individuell | Individuell | Individuell | Individuell |

## The X Subscription: Zusammenführung von Grok, Grok Bot, Cursor und X Premium

Am 12. Oktober 2026 hat xAI The X Subscription eingeführt, einen konsolidierten globalen Abo-Tarif, der vier Produkte unter einem einzigen Abrechnungskonto und einem gemeinsamen wöchentlichen KI-Nutzungspool vereint: Grok (Chat, Voice, Imagine und Build), Grok Bot (autonome KI-Teammitglieder), die Cursor-IDE und Cloud-Coding-Agenten (einschließlich Code-Hosting über Origin und KI-gestützter Code-Reviews über Bugbot) sowie die Vorteile von X Premium im sozialen Netzwerk.[4][5][6]

Jede bezahlte Stufe stellt einen sich wöchentlich erneuernden Pool an Grok-Modellnutzung bereit, der von der Grok-Web- und mobilen App, dem Grok-Tab auf X, Grok Bot und Cursor gemeinsam genutzt wird. Damit steht mindestens doppelt so viel Programmiernutzung mit Grok-Modellen zur Verfügung wie im vergleichbaren bisherigen eigenständigen Cursor-Tarif (bei Team-Tarifen sogar dreimal so viel wie bei den früheren Cursor-Teams).[4][5] Bestehende eigenständige Abonnenten von SuperGrok, Cursor oder X Premium können ihren bisherigen Tarif optional beibehalten oder zu The X Subscription wechseln; dabei wird die nicht genutzte Restlaufzeit automatisch anteilig erstattet. Ausgenommen sind Cursor-Abonnements über den Apple App Store, die direkt bei Apple gekündigt werden müssen.[4][6]

| Tarifstufe | Monatspreis | Jahrespreis | Gemeinsamer wöchentlicher KI-Nutzungspool | Zentrale enthaltene Funktionen über Grok, Cursor und X |
| --- | --- | --- | --- | --- |
| Free | $0 / Monat | $0 / Jahr | Begrenzt | Täglicher Grok-Zugang, Einstiegskontingent für den Cursor-Coding-Agenten, Standard-X, 6.00 % X-Money-APY und 3 % Cashback (bei Direct Deposit) |
| Plus | $8 / Monat | $80 / Jahr ($7/Monat) | Basis (1x) | Gemeinsamer Pool für Grok und Cursor, Grok Chat, Voice, Imagine und Build, Zugang zur Grok API, X-Premium-Häkchen, weniger Werbung in der Timeline, Creator-Werkzeuge (ohne Grok Bot; nicht für Teams verfügbar) |
| Premium | $30 / Monat | $300 / Jahr ($25/Monat) | 4x Plus | Schaltet Grok Bot, die neuesten Grok-Modelle, Cursor Cloud Agents und Automatisierungen, Origin-Code-Hosting, Bugbot-KI-Code-Reviews, werbefreies Scrollen auf den meisten X-Oberflächen und 6.00 % X-Money-APY frei (zuvor $90/Monat kombiniert für SuperGrok, Cursor Pro und X Premium+) |
| Super | $100 / Monat | $1,000 / Jahr ($84/Monat) | 15x Plus | Alles aus Premium plus Videoerzeugung in 1080p mit 15 Sekunden, blitzschnelle Antworten und prioritärer Zugang in Spitzenzeiten |
| Ultra | $200 / Monat | $2,000 / Jahr ($167/Monat) | 50x Plus | Alles aus Super mit dem 50-fachen wöchentlichen Plus-KI-Nutzungskontingent für Power-User |
| Teams | $30 bis $200 / Platz / Monat | $300 bis $2,000 / Platz / Jahr | 4x bis 50x Plus pro Platz | Frei kombinierbare Premium-, Super- und Ultra-Plätze, zentrale Abrechnung, Nutzungsanalysen, SAML/OIDC-SSO, SOC-2-Konformität, Team-Marketplace für interne Regeln, Skills und Plugins |

Während bezahlte Tarife Zugang zur Grok-API-Konsole umfassen, wird der direkte API-Token-Verbrauch separat zu den üblichen API-Sätzen abgerechnet und nicht aus dem wöchentlichen Nutzungspool des Abonnements bezahlt.[5] Ebenso bleiben Nicht-Grok-Modelle von Drittanbietern in Cursor bei den Tarifen Premium, Super und Ultra auswählbar, werden aber zu den API-Listenpreisen über Guthaben-Aufladungen und zusätzliche Nutzungsguthaben separat abgerechnet und nicht aus dem enthaltenen Grok-Nutzungspool.[4][5][6]

## Häufig gestellte Fragen

### Welche Spezifikationen und API-Preise hat Grok 4.7?

Grok 4.7 (`grok-4.7`) ist Ende 2026 das Flaggschiff von xAI für Sprache, Programmierung und Reasoning. Es unterstützt ein Kontextfenster von 500.000 Token, konfigurierbaren Reasoning-Aufwand (wobei über die Responses API stets `reasoning.encrypted_content` zurückgegeben wird), einen Wissensstand vom Mai 2026 sowie unbegrenzte Bildeingaben bis 20 MiB pro JPEG- oder PNG-Datei. Die Standard-API-Preise betragen $2.00 pro Million Eingabe-Token und $6.00 pro Million Ausgabe-Token. [2]

### Was ist in The X Subscription enthalten, das im Oktober 2026 angekündigt wurde?

The X Subscription wurde am 12. Oktober 2026 eingeführt. Der Tarif bündelt Grok (Chat, Voice, Bild- und Videoerzeugung mit Imagine sowie Grok Build), die KI-Teammitglieder von Grok Bot, den Cursor-Programmier-Editor und Cloud-Agenten (einschließlich Origin-Code-Hosting und Bugbot-KI-Code-Reviews) sowie X Premium in einem gemeinsamen wöchentlichen KI-Nutzungspool. Die Stufen sind Free ($0), Plus ($8 pro Monat oder $80 pro Jahr), Premium ($30 pro Monat oder $300 pro Jahr, 4-fache Plus-Nutzung; ersetzt separate SuperGrok-, Cursor-Pro- und X-Premium+-Abos im Gesamtwert von $90 pro Monat), Super ($100 pro Monat oder $1,000 pro Jahr, 15-fache Plus-Nutzung) und Ultra ($200 pro Monat oder $2,000 pro Jahr, 50-fache Plus-Nutzung). [4]

### Deckt The X Subscription Drittanbieter-Modelle in Cursor oder direkte Grok-API-Token-Kosten ab?

Nein. Der gemeinsame wöchentliche Nutzungspool von The X Subscription deckt Grok-Modelle ab, die in den Grok-Apps, auf X, bei Grok Bot (ab Premium) und in Cursor genutzt werden. Nicht-Grok-Modelle von Drittanbietern bleiben in Cursor bei den Tarifen Premium, Super und Ultra verfügbar, werden aber ab dem ersten Token zu den API-Listenpreisen über Guthaben-Aufladungen separat abgerechnet. Direkte Grok-API-Aufrufe werden ebenfalls separat zu den üblichen Token-Sätzen der API abgerechnet. [6]

### Wie funktionieren die Stufen der Ratenlimits in der xAI API?

Die Ratenlimits der xAI API werden pro Modell durchgesetzt, und zwar bei Anfragen pro Sekunde (RPS, berechnet als RPM / 48 mit einem Minimum von 2) und Token pro Minute (TPM, einschließlich Prompt-, Completion-, Reasoning- und gecachter Token). Die Stufen werden automatisch und dauerhaft anhand der kumulierten Ausgaben seit dem 1. Januar 2026 freigeschaltet: Tier 0 ($0), Tier 1 ($50), Tier 2 ($250), Tier 3 ($1,000) und Tier 4 ($5,000). Für Grok 4.5, 4.6 und 4.7 steigen die Limits von 150 RPS und 50 Mio. TPM in Tier 0 auf 500 RPS und 100 Mio. TPM in Tier 4. [3]

## Zitierfähige Sätze

- Stand November 2026 ist Grok 4.7 (`grok-4.7`) das Flaggschiffmodell von xAI. Es bietet ein Kontextfenster von 500.000 Token, einen Wissensstand vom Mai 2026, verpflichtend verschlüsselte Reasoning-Inhalte über die Responses API sowie Preise von $2.00 pro Million Eingabe-Token und $6.00 pro Million Ausgabe-Token. [1][2]
- Das quelloffene Grok-1-Modell von xAI (xai-org/grok-1) ist ein Mixture-of-Experts-Modell mit 314 Milliarden Parametern unter der Apache-2.0-Lizenz. Es hat 64 Schichten, 8 Experten pro Schicht (2 davon pro Token aktiv), eine Einbettungsgröße von 6.144 und ein Kontextfenster von 8.192 Token. [7]
- Am 12. Oktober 2026 hat xAI (SpaceX Super Intelligence LLC) The X Subscription eingeführt. Der Tarif vereint Grok, Grok Bot, Cursor und X Premium in einem Abonnement mit gemeinsamem wöchentlichem KI-Nutzungspool und fünf Stufen: Free ($0), Plus ($8/Monat), Premium ($30/Monat, 4x Plus), Super ($100/Monat, 15x Plus) und Ultra ($200/Monat, 50x Plus). [4][5][6]
- Bei der xAI API steigen die Stufen der Ratenlimits dauerhaft mit den kumulierten Ausgaben seit dem 1. Januar 2026: von Tier 0 ($0 Standard, 150 RPS und 50 Mio. TPM bei Grok 4.5, 4.6 und 4.7) bis Tier 4 ($5,000+ Ausgaben, 500 RPS und 100 Mio. TPM bei Grok 4.5, 4.6 und 4.7). [3]
- Die multimodale API-Suite von xAI umfasst die Grok Voice API (Speech-to-Speech für $0.08/Min., TTS für $15.00 pro 1 Mio. Zeichen, STT für $0.10/Std. im Batch und $0.20/Std. im Streaming), Imagine Image 2.0 (ab $0.02 pro Bild) und Imagine Video 1.5 (ab $0.02 pro Sekunde in 480p, 720p und 1080p). [1][2][3]

## Zeitleiste

- 2024-03: xAI veröffentlicht das Mixture-of-Experts-Modell Grok-1 mit offenen Gewichten (314 Milliarden Parameter, Checkpoint) und den JAX-Code unter der Apache-2.0-Lizenz. [7]
- 2024-12-12: xAI stellt das schnellere Grok-2 (grok-2-1212 und grok-2-vision-1212) allen X-Nutzern kostenlos bereit, startet den Bildgenerator Aurora und senkt die API-Preise auf $2/$10 pro Million Token. [8]
- 2026-05: Stichtag des Wissensstands des Flaggschiffmodells Grok 4.7. [2]
- 2026-10-12: xAI (SpaceX Super Intelligence LLC) startet The X Subscription und vereint Grok, Grok Bot, Cursor und X Premium in einem Tarif mit gemeinsamem Nutzungspool. [4]
- 2026-11-13: xAI aktualisiert den Zeitplan für die API-Ratenlimits, der Grok 4.7, Grok Build 0.1, Imagine Image 2.0, Imagine Video 1.5 und Grok Voice 3.0 abdeckt. [3]

## Quellen

1. Grok API Documentation Overview | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). https://docs.x.ai/overview (geprüft 2026-11-23; tier 3: official site)
2. Grok Models & Pricing | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). veröffentlicht 2026-09-21. https://docs.x.ai/developers/models (geprüft 2026-11-23; tier 3: official site)
3. Rate Limits | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). veröffentlicht 2026-11-13. https://docs.x.ai/developers/rate-limits (geprüft 2026-11-23; tier 3: official site)
4. Introducing The X Subscription | SpaceXSI. xAI (SpaceX Super Intelligence LLC). veröffentlicht 2026-10-12. https://x.ai/news/x-subscription (geprüft 2026-11-23; tier 3: official site)
5. Pricing: Compare Plans | SpaceXSI. xAI (SpaceX Super Intelligence LLC). https://x.ai/pricing (geprüft 2026-11-23; tier 3: official site)
6. The X Subscription Pricing | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). veröffentlicht 2026-10-11. https://docs.x.ai/x-subscription/pricing (geprüft 2026-11-23; tier 3: official site)
7. Grok-1 Open Release Repository and Model Specifications (xai-org/grok-1). xAI. https://raw.githubusercontent.com/xai-org/grok-1/main/README.md (geprüft 2026-11-23; tier 3: official site)
8. Bringing Grok to Everyone | SpaceXSI. xAI (SpaceX Super Intelligence LLC). veröffentlicht 2024-12-12. https://x.ai/news/grok-1212 (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Grok." Version b4841c67, 2026-11-23. https://mimirwiki.com/de/wiki/grok

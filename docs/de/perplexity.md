---
title: "Perplexity"
subtitle: "KI-gestützte Antwortmaschine und Entwicklerplattform mit mehreren Anbietern, die die Agent-, Orchestrator-, Search-, Context-, Monitor-, Embeddings- und Decisions-APIs bereitstellt"
canonical_url: https://mimirwiki.com/de/wiki/perplexity
language: de
page_class: entity
revision_sha256: 52ec9c80a5150a1fdbd6d612a873eeebbd0ccf78c890976d880a2f29998abac8
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/perplexity.md
  txt: https://mimirwiki.com/de/wiki/perplexity.txt
  json: https://mimirwiki.com/de/wiki/perplexity.json
  jsonld: https://mimirwiki.com/de/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  fr: https://mimirwiki.com/fr/wiki/perplexity
  pt: https://mimirwiki.com/pt/wiki/perplexity
  ru: https://mimirwiki.com/ru/wiki/perplexity
  it: https://mimirwiki.com/it/wiki/perplexity
  hi: https://mimirwiki.com/hi/wiki/perplexity
  ar: https://mimirwiki.com/ar/wiki/perplexity
---

# Perplexity

> Perplexity betreibt eine webgestützte KI-Antwortmaschine und eine Entwicklerplattform mit sieben Diensten: die Agent API (`POST https://api.perplexity.ai/v1/agent`), die Orchestrator API, die Search API (5,00 $ pro 1.000 Standardanfragen bzw. 1,00 $ pro 1.000 Fast-Search-Anfragen, mit bis zu 5 Abfragen pro Anfrage), die Context API, die Monitor API (1,00 $ pro 1.000 Läufe bzw. abgerufene URLs), die Embeddings API und die Decisions API. Nach dem Ende der Unterstützung für die älteren Sonar-Chat-Completions am 27. September 2026 wurden Entwickler auf die mit Open Responses kompatible Agent API umgestellt. Diese bietet einheitlichen Zugriff auf Modelle von OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA und Sonar, mit integrierter Web-, Finanz- und Personensuche, Code-Sandboxes und MCP-Werkzeugen.

Perplexity ist eine Plattform für künstliche Intelligenz in Forschung und Antwortsuche, die Echtzeit-Webindexierung mit großen Sprachmodellen kombiniert, um quellenbelegte Antworten, autonome agentische Recherche und Entwickler-APIs bereitzustellen. Nach der Einstellung der Unterstützung für die älteren Sonar-Chat-Completions am 27. September 2026 ist die Entwicklerplattform von Perplexity (`docs.perplexity.ai`) um sieben modulare Dienste organisiert: die Agent API mit mehreren Anbietern, die Orchestrator API, die Search API, die Context API, die Monitor API, die Embeddings API und die Decisions API. Ergänzt werden sie durch die Kommandozeilenschnittstelle `pplx` und offizielle Model-Context-Protocol-(MCP-)Server.

**Auch bekannt als:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, Antwortmaschine (Answer Engine)

## Wichtige Fakten

- **Kernbestand der API-Plattform:** Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API, Decisions API [7]
- **Meilenstein der Sonar-Einstellung:** 27. September 2026 (Unterstützung für Sonar Chat Completions beendet; synchrone Aufrufe auf die Agent API umgestellt) [5]
- **Fähigkeiten der Agent API:** Open-Responses-Standard, 5 Aufwandsstufen (fast bis xhigh), Routing über mehrere Anbieter, Sandboxes, Finanz- und Personensuche [5]
- **Preise der Search- und Monitor-API:** Search API: 5,00 $ pro 1.000 Anfragen (1,00 $ pro 1.000 Fast-Search-Anfragen, bis zu 5 Abfragen pro Anfrage); Monitor API: 1,00 $ pro 1.000 Läufe oder URLs [4]
- **Webcrawler und IP-Listen:** PerplexityBot/1.0 (21 IPv4-Präfixe) und Perplexity-User/1.0 (10 IPv4-Präfixe); keiner der beiden trainiert Basismodelle [1]

## Grunddaten

- **Plattformname:** Perplexity (Perplexity API Platform und Antwortmaschine) [7]
- **Primärer Agent-Endpunkt:** POST https://api.perplexity.ai/v1/agent [6]
- **Kompatibilität des API-Standards:** Open-Responses-Standard (Agent API); OpenAI- und Anthropic-Anfrageformate (Orchestrator API) [5]
- **Unterstützte Modellfamilien:** Perplexity Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA [5]
- **Voreinstellungen für den Agent-Aufwand:** fast (Standard), low, medium, high, xhigh [5]
- **Preise der Search API:** 5,00 $ / 1.000 Anfragen (Standardwebsuche); 1,00 $ / 1.000 Anfragen (search_type: "fast") [4]
- **Preise der Monitor API:** 0,001 $ pro erfolgreichem Search-Lauf (1 $/1.000); 0,001 $ pro gezählter abgerufener Seiten-URL (1 $/1.000) [4]
- **Einstellungsdatum der älteren Sonar-API:** 27. September 2026 (Unterstützung für Sonar Chat Completions beendet) [5]
- **CLI- und MCP-Integrationen:** Perplexity CLI (pplx), Perplexity API MCP Server, Perplexity Computer MCP Server, Decider für Mac [7]
- **Offizielle Webcrawler:** PerplexityBot/1.0 (perplexitybot.json) und Perplexity-User/1.0 (perplexity-user.json) [1]

## Siebenteilige Architektur der Perplexity-API-Plattform

Bis Ende 2026 entwickelte sich Perplexity von einem einzigen suchgestützten Chat-Endpunkt zu einer modularen Entwicklerplattform mit sieben APIs (`docs.perplexity.ai`). Ergänzt wird sie durch offizielle SDKs für Python und TypeScript (`perplexity` und `@perplexity-ai/perplexity_ai`), die Kommandozeilenschnittstelle `pplx` (Perplexity CLI), den Perplexity API MCP Server und den Perplexity Computer MCP Server:[5][6][7]

1. **Agent API (`POST https://api.perplexity.ai/v1/agent`)**: Eine einheitliche, mit Open Responses kompatible Agent-Schnittstelle für mehrere Anbieter. Sie führt eine interne Schleife aus Schlussfolgerung und Werkzeugnutzung aus und liefert ein typisiertes `output`-Array mit strukturierten `search_results`-Einträgen und zitierten `message`-Einträgen zurück.[5][6] 2. **Orchestrator API**: Ein Routing-Gateway für mehrere Anbieter, mit dem Entwickler Anthropic-, OpenAI-, Google-, xAI- und Open-Weight-Modelle mit einem einzigen Perplexity-API-Schlüssel im OpenAI- oder Anthropic-Anfrageformat aufrufen können. Unterstützt werden automatisches Modell-Routing (`perplexity/auto`), Failover bei Deployments, die Beibehaltung von Schlussfolgerungen über mehrere Turns hinweg sowie Prompt-Caching.[7] 3. **Search API (`POST /search`)**: Eine reine Retrieval-API, die gerankte Webergebnisse als JSON zurückgibt. Der extrahierte Seitentext steht im Feld `snippet` jedes Ergebnisses. Dabei wird kein generatives Sprachmodell eingesetzt und keine Token-Gebühr erhoben.[4][7] 4. **Context API**: Extrahiert aus bekannten URLs sauberes Markdown und HTML, ausgehende Links, abfragerelevante Hervorhebungen sowie Bewertungen zu Aktualität und Kriterien.[7] 5. **Monitor API**: Führt zeitgesteuerte oder ereignisgesteuerte Such-Monitore und Seiten-URL-Monitore aus, um Webänderungen über die Zeit zu verfolgen.[4][7] 6. **Embeddings API**: Erzeugt Vektordarstellungen, darunter Standard-Embeddings, kontextualisierte Embeddings und kontextualisierte Embeddings v2.[4][7] 7. **Decisions API**: Liefert kalibrierte Wahrscheinlichkeitsschätzungen für Prognose- und Entscheidungsaufgaben (in Verbindung mit dem Client Decider für Mac).[4][7]

## Übergang von Sonar Chat Completions zur Agent API

Perplexity hat die Unterstützung für den älteren Sonar-Chat-Completions-Endpunkt (`POST https://api.perplexity.ai/v1/sonar`) am 27. September 2026 offiziell beendet.[5] Um die Abwärtskompatibilität bestehender Produktivsysteme zu wahren, funktionieren synchrone und gestreamte Sonar-Anfragen weiterhin. Sie werden im Backend modellweise automatisch in Agent-API-Anfragen umformuliert. Asynchrone Sonar-Anfragen werden dagegen nicht mehr umformuliert und nicht mehr unterstützt. Sie müssen in den Background-Modus der Agent API migriert werden.[5]

Anders als Sonar Chat Completions, die ein `messages`-Array akzeptierten, das auf die Sonar-Modelle von Perplexity beschränkt war, und ein untypisiertes `choices`-Array zurückgaben, akzeptiert die Agent API eine `input`-Nutzlast und entspricht der portablen Open-Responses-Spezifikation.[5] Mit einem einzigen Perplexity-API-Schlüssel können Entwickler Modelle aus acht Modellfamilien auswählen: die eigenen Sonar-Modelle von Perplexity, OpenAI (etwa `openai/gpt-5.6-luna`), Anthropic, Google, xAI, Z.AI, Moonshot AI und NVIDIA. Konfigurierbare Fallback-Ketten für Modelle sind ebenfalls möglich.[4][5]

Die Agent API bietet für Recherche abgestimmte Voreinstellungen für `effort` (`fast`, `low`, `medium`, `high` und `xhigh`) sowie wiederverwendbare, versionierte Profile. Diese legen Schleifengrenzen, Token-Budgets und integrierte Werkzeuge im Voraus fest:[5][7]

- **Suche als Code und Grounding über mehrere Quellen**: Integrierte Websuche, URL-Abruf, Finanzsuche und Personensuche.[5]
- **Sandbox für Codeausführung**: Eine isolierte Container-Sandbox, die generierten Code ausführt, um exakte mathematische Ergebnisse zu berechnen und Daten zu analysieren, und die erzeugte Dateien innerhalb einer einzigen API-Anfrage zurückgibt.[5][7]
- **MCP und benutzerdefinierte Funktionen**: Native Unterstützung für externe Model-Context-Protocol-(MCP-)Server zusammen mit vom Aufrufer definierten Funktionswerkzeugen.[5]

## Preismechanik für Search, Monitor und Agent API

Perplexity arbeitet bei allen APIs nach einem Pay-as-you-go-Modell ohne verpflichtendes Monatsabonnement.[6] Bei der Agent API und der Orchestrator API werden Token-Kosten transparent zu den veröffentlichten Tarifen je Modell abgerechnet. Hinzu kommen gesonderte Gebühren je Aufruf oder je Containerlaufzeit für Werkzeuge. Code-Sandboxes werden zum Beispiel für jeden begonnenen 20-Minuten-Block Containerlaufzeit berechnet, zuzüglich etwaiger SDK-Websuchen innerhalb der Sandbox. Bestimmte integrierte Werkzeugaufrufe kosten 1,00 $ pro 1.000 Aufrufe.[4][6]

Bei Retrieval- und Monitoring-Workloads rechnet Perplexity strikt nach Anfrage- bzw. Laufeinheit ab, ohne Token-Gebühren:[4]

| API-Dienst | Modus / Einheit | Preis pro 1.000 Einheiten | Kosten pro Einheit und Abrechnungsregeln |
| --- | --- | --- | --- |
| Search API | Standard-Websuche (`POST /search`) | 5,00 $ / 1.000 Anfragen | 0,005 $ pro erfolgreicher Anfrage; eine Anfrage kann bis zu 5 Abfragen (mit bis zu 20 Ergebnissen) als eine Abrechnungseinheit bündeln |
| Search API | Fast Search (`search_type: "fast"`) | 1,00 $ / 1.000 Anfragen | 0,001 $ pro erfolgreicher Anfrage (geringere Latenz beim Retrieval; bis zu 5 Abfragen pro Anfrage zählen als eine Abrechnungseinheit) |
| Monitor API | Search-Monitor-Lauf | 1,00 $ / 1.000 Läufe | 0,001 $ pro erfolgreichem Search-Lauf, unabhängig von der Zahl der Suchen oder Ergebnisse im Lauf |
| Monitor API | Seiten-Monitor-Abruf | 1,00 $ / 1.000 URLs | 0,001 $ pro gezählter abgerufener URL in einem erfolgreichen Seiten-Lauf |

Bei der Search API werden ungültige Anfragen, Anfragen mit Ratenbegrenzung (`429`) und Upstream-Fehler nie berechnet. Eine gültige HTTP-200-Antwort wird dagegen als eine Einheit abgerechnet, auch wenn eine Abfrage kein Ergebnis liefert.[4] Bei der Monitor API fallen für fehlgeschlagene und übersprungene Läufe keine Kosten an.[4]

## Perplexity-Crawler (PerplexityBot und Perplexity-User) und WAF-Regeln

Perplexity erfasst und verifiziert Webinformationen über zwei getrennte HTTP-User-Agents. Keiner von beiden wird genutzt, um Inhalte zum Training von KI-Basismodellen zu crawlen:[1]

1. **`PerplexityBot`**: Der automatisierte Indexierungs-Crawler, der Websites in den Suchergebnissen von Perplexity sichtbar macht und verlinkt.[1] Er beachtet die Anweisungen in `robots.txt` (Änderungen werden innerhalb von etwa 24 Stunden übernommen), sendet den User-Agent-String `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` und veröffentlicht seine offizielle IPv4-Allowlist unter `https://www.perplexity.ai/perplexitybot.json`.[1] Laut Feed-Aktualisierung vom `2026-11-18T16:30:18` enthält `perplexitybot.json` 21 IPv4-Präfixe der Form `/32`: `107.20.236.150/32`, `18.210.92.235/32`, `18.97.1.228/32`, `18.97.9.96/32` bis `18.97.9.103/32`, `3.222.232.239/32`, `3.224.62.45/32` und `3.41.218.160/32` bis `3.41.218.167/32`.[2] 2. **`Perplexity-User`**: Der Abrufdienst für Live-Nutzeraktionen. Er wird ausgelöst, wenn ein Nutzer Perplexity eine Frage stellt, für deren Beantwortung und Zitierung eine bestimmte Webseite besucht werden muss.[1] Da Abrufe direkt durch Nutzeranfragen ausgelöst werden, ignoriert `Perplexity-User` in der Regel die Regeln in `robots.txt`. Er identifiziert sich als `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)` und veröffentlicht seine IPv4-Allowlist unter `https://www.perplexity.ai/perplexity-user.json`. Diese enthielt laut Stand `2026-10-28T16:48:51` 10 IPv4-Präfixe der Form `/32`: `18.97.43.80/32` bis `18.97.43.87/32`, `34.193.163.52/32` und `44.208.221.197/32`.[1][3]

Für Website-Betreiber, die Web Application Firewalls (WAF) wie die Cloudflare WAF oder die AWS WAF einsetzen, empfiehlt Perplexity, den Abgleich von Teilzeichenketten im Feld `http.user_agent` mit einer Prüfung der Quell-IP anhand der aktuellen JSON-Endpunkte (`perplexitybot.json` und `perplexity-user.json`) zu kombinieren. Dies soll in einer Regel mit hoher Priorität vom Typ `Skip` oder `Allow` geschehen. Außerdem weist Perplexity darauf hin, dass sich Cloudflares kostenloser Bot Fight Mode nicht über benutzerdefinierte WAF-Regeln umgehen lässt und Perplexity-Bots bei aktivierter Option weiterhin mit einer Challenge belegen kann.[1]

## Häufig gestellte Fragen

### Was geschah mit der Sonar-Chat-Completions-API von Perplexity?

Die Unterstützung für Sonar Chat Completions endete am 27. September 2026. Ersetzt wurde sie durch die Perplexity Agent API (POST https://api.perplexity.ai/v1/agent). Bestehende synchrone und gestreamte Sonar-Anfragen funktionieren weiter, weil Perplexity sie im Backend automatisch in Agent-API-Aufrufe umformuliert. Asynchrone Sonar-Anfragen werden dagegen nicht mehr unterstützt und müssen in den Background-Modus der Agent API migriert werden. [5]

### Wie werden die Search API von Perplexity bepreist und abgerechnet?

Die Search API gibt gerankte Webergebnisse mit extrahierten Textausschnitten als JSON zurück, ohne ein LLM aufzurufen und ohne Token-Gebühren. Die Standardsuche kostet 5,00 $ pro 1.000 erfolgreiche Anfragen an `POST /search` (0,005 $ pro Anfrage). Die Fast Search (`search_type: "fast"`) kostet 1,00 $ pro 1.000 erfolgreiche Anfragen (0,001 $ pro Anfrage). Ein einzelner `POST /search`-Aufruf kann ein Array mit bis zu fünf Abfragen enthalten und wird trotzdem als eine Abrechnungseinheit berechnet. Ungültige, ratenbegrenzte oder fehlgeschlagene Anfragen werden nicht abgerechnet. [4]

### Worin unterscheiden sich die Agent API und die Orchestrator API von Perplexity?

Die Agent API folgt der Open-Responses-Spezifikation. Sie führt eine vollständige mehrstufige agentische Schleife mit integrierten Werkzeugen aus: Websuche, Finanzsuche, Personensuche, URL-Abruf, 20-Minuten-Sandboxes für Codeausführung und MCP-Server. Außerdem bietet sie vorab abgestimmte Aufwandsstufen (fast, low, medium, high, xhigh) und liefert eine belegte Antwort sowie typisierte Suchergebnisse. Die Orchestrator API ist ein Modell-Gateway für mehrere Anbieter. Entwickler können damit Anthropic-, OpenAI-, Google-, xAI- und Open-Weight-Modelle in den Standardformaten von OpenAI oder Anthropic aufrufen, mit Routing über perplexity/auto, Failover bei Deployments und Prompt-Caching. [7]

### Worin unterscheiden sich PerplexityBot und Perplexity-User in robots.txt?

PerplexityBot/1.0 ist der automatisierte Suchcrawler von Perplexity, der Websites indexiert, damit sie in den Suchergebnissen von Perplexity erscheinen. Er beachtet die Regeln in robots.txt (Aktualisierung innerhalb von 24 Stunden) und verwendet IP-Adressen, die unter perplexity.ai/perplexitybot.json veröffentlicht sind. Perplexity-User/1.0 ruft bestimmte Seiten auf Anforderung ab, wenn ein Nutzer Perplexity live eine Frage stellt. Da er auf die direkte Anfrage eines Nutzers hin handelt, ignoriert er in der Regel robots.txt und verwendet IP-Adressen unter perplexity.ai/perplexity-user.json. Keiner der beiden Crawler sammelt Daten zum Training von KI-Basismodellen. [1]

## Zitierfähige Sätze

- Perplexity hat die Unterstützung für die älteren Sonar Chat Completions am 27. September 2026 beendet. Synchrone und gestreamte Sonar-Aufrufe werden automatisch in Agent-API-Anfragen umformuliert, asynchrone Sonar-Anfragen werden nicht mehr unterstützt und müssen in den Background-Modus migriert werden. [5]
- Die Perplexity-API-Plattform umfasst sieben zentrale APIs: Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API und Decisions API. Hinzu kommen die Kommandozeilenschnittstelle pplx und MCP-Server. [4][7]
- Die Agent API (POST https://api.perplexity.ai/v1/agent) folgt dem Open-Responses-Standard, bietet fünf Aufwandsstufen (fast, low, medium, high, xhigh) und leitet Anfragen an Modelle von Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI und NVIDIA weiter. Außerdem stehen integrierte Web-, Finanz- und Personensuche, Code-Sandboxes und MCP-Integration zur Verfügung. [5][6]
- Die Search API berechnet 5,00 $ pro 1.000 erfolgreiche Standardanfragen bzw. 1,00 $ pro 1.000 Fast-Search-Anfragen, ohne Token-Gebühren. Eine Anfrage mit einem Array aus bis zu fünf Abfragen zählt als eine einzige Abrechnungseinheit. [4]
- Perplexity betreibt zwei Web-Agenten: PerplexityBot/1.0 (21 veröffentlichte IPv4-Präfixe der Form /32 mit Stand 18. November 2026) für die Suchindexierung und Perplexity-User/1.0 (10 veröffentlichte IPv4-Präfixe der Form /32 mit Stand 28. Oktober 2026) für nutzerausgelöste Abrufe. Perplexity erklärt, dass keiner der beiden Crawler Inhalte zum Training von KI-Basismodellen erfasst. [1][2][3]

## Zeitleiste

- 2026-09-27: Perplexity beendet die offizielle Unterstützung für die älteren Sonar Chat Completions und stellt Entwickler auf die auf Open Responses basierende Agent API um. [5]
- 2026-10-28: Perplexity aktualisiert den veröffentlichten IPv4-Allowlist-Feed für Perplexity-User (perplexity-user.json) mit 10 Präfixen der Form /32. [3]
- 2026-11-18: Perplexity aktualisiert den veröffentlichten IPv4-Allowlist-Feed für PerplexityBot (perplexitybot.json) mit 21 Präfixen der Form /32. [2]

## Quellen

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (geprüft 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. veröffentlicht 2026-11-18. https://www.perplexity.ai/perplexitybot.json (geprüft 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. veröffentlicht 2026-10-28. https://www.perplexity.ai/perplexity-user.json (geprüft 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (geprüft 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (geprüft 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (geprüft 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Perplexity." Version 52ec9c80, 2026-11-23. https://mimirwiki.com/de/wiki/perplexity

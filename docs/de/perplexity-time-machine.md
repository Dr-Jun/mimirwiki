---
title: "Perplexity Time Machine"
subtitle: "Funktion für die stichtagsbezogene Websuche und den Abruf archivierter Webseiten in der Search API und der Context API von Perplexity"
canonical_url: https://mimirwiki.com/de/wiki/perplexity-time-machine
language: de
page_class: concept
revision_sha256: 12a99f555d8d29dfc7822afa58f0168dc6f6bd9d4d50a764eecc0a0d61953ca2
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/de/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/de/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/de/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> Mit dem RFC-3339-Zeitstempel `snapshot_as_of` können Entwickler über `POST /search` und `POST /v1/context` historische Websuchen durchführen und die dazugehörigen gespeicherten Seiten abrufen, ohne dass später gespeicherte Informationen einfließen. Der Zeitstempel darf höchstens 365 Tage zurückliegen. Für die Nutzungsstufen 1 bis 5 gilt je API ein separates Kontingent von insgesamt 50 Time-Machine-Anfragen.

Perplexity Time Machine ist eine Funktion der Search API und der Context API von Perplexity, die für die Suche und den Abruf von Webseiten ausschließlich Kopien verwendet, die spätestens zum angegebenen vergangenen Zeitpunkt `snapshot_as_of` gespeichert wurden.

**Auch bekannt als:** Time Machine (Perplexity API), snapshot_as_of

## Wichtige Fakten

- **Zentraler Parameter:** `snapshot_as_of` (Zeitstempel nach RFC 3339 mit Zeitzone) (Stand 2026-11-30) [1]
- **Unterstützter Zeitraum:** Bis zu 365 Tage vor der Anfrage. Zeitstempel in der Zukunft werden mit HTTP 400 abgelehnt. (Stand 2026-11-30) [1]
- **Unterstützte Endpunkte und Filter:** Search API (`POST /search`), Context API (`POST /v1/context`) sowie die Filter für `web_search` und `fetch_url` der Agent API (Stand 2026-11-30) [1]
- **Nutzungslimit (Stufen 1 bis 5):** Insgesamt je 50 Time-Machine-Anfragen an die Search API und die Context API (HTTP 429 bei Überschreitung) (Stand 2026-11-30) [1]

## Grunddaten

- **Anbieter:** Perplexity AI [1]
- **Parametername:** `snapshot_as_of` [1]
- **Zeitstempelformat:** RFC 3339 mit Zeitzone (Python: `datetime`, TypeScript: `Date`) [1]
- **SDK-Mindestversionen:** `perplexityai` ab 0.50.0 (Python), `@perplexity-ai/perplexity_ai` ab 0.45.0 (TypeScript) [1]
- **Maximaler Rückblick:** 365 Tage vor dem Anfragedatum [1]
- **API-Grundpreise:** Search API: 5,00 US-Dollar je 1.000 Anfragen (Fast Search: 1,00 US-Dollar), Context API: Abrechnung je URL mit Status `ok` oder `not_modified` [3]

## Funktionsweise von `snapshot_as_of` in Perplexity Time Machine

**Perplexity Time Machine** ergänzt `POST /search` und `POST /v1/context` um den Parameter `snapshot_as_of`. Damit können Anwendungen, etwa zur Bewertung von KI-Agenten oder zum Testen von Prognoseverfahren anhand historischer Daten, ausschließlich Informationen abfragen, die zu einem früheren Zeitpunkt verfügbar gewesen sein konnten [1][6][7]. Bei jeder Indexierung einer Webseite speichert Perplexity eine Kopie mit einem Zeitstempel. Ist `snapshot_as_of` angegeben, prüft Perplexity den **Speicherzeitpunkt der Kopie** unabhängig von den Datumsangaben auf der Seite und gibt die jüngste Kopie zurück, die spätestens zum angegebenen Zeitpunkt gespeichert wurde [1].

`snapshot_as_of` akzeptiert einen Zeitstempel nach **RFC 3339** mit Zeitzone (etwa `2026-11-01T00:00:00Z`). Zeitstempel in der Zukunft oder solche, die mehr als **365 Tage** zurückliegen, werden mit HTTP 400 (`invalid_request`) abgelehnt. In den Suchantworten entfällt das Feld `last_updated` [1]. Die offiziellen SDKs unterstützen den Parameter ab `perplexityai` **0.50.0** für Python (`datetime` mit Zeitzone) und ab `@perplexity-ai/perplexity_ai` **0.45.0** für TypeScript (`Date`). Derselbe Parameter steht auch in den Filtern der Werkzeuge `web_search` und `fetch_url` der Agent API zur Verfügung [1].

## Suche und Abruf in zwei Schritten mit der Search API und der Context API

Perplexity verwendet zwei Endpunkte für die stichtagsbezogene Suche und den Abruf vollständiger Seiten [1][4][5]: - **Search API (`POST /search`)**: Gibt eine Rangliste von Treffern zurück, deren Felder `title`, `snippet` und `date` aus dem spätestens zu `snapshot_as_of` gespeicherten Snapshot stammen [1][6]. `snapshot_as_of` lässt sich mit `search_domain_filter` und `search_language_filter` kombinieren. Kombinationen mit `search_recency_filter`, den üblichen Datumsfiltern oder der Personensuche (People Search, `search_type: "people"`) sind ausgeschlossen [1]. Seiten ohne geeigneten Snapshot werden ausgelassen. Die Suche kann daher weniger als `max_results` Treffer oder auch gar keine Treffer liefern [1]. - **Context API (`POST /v1/context`)**: Akzeptiert 1 bis 50 URLs und denselben Stichtag `snapshot_as_of`. Sie liefert den vollständigen Seiteninhalt in den über `formats` angeforderten Formaten (`markdown` als Standard, optional `html`, `links` und zur Suchanfrage passende `highlights`) sowie ein Statusobjekt je URL [1][2][7]. Ist für eine von der Search API gelieferte URL zu diesem Stichtag keine Kopie abrufbar, gibt die Context API für diese URL `status.type: "no_content"` zurück und verarbeitet die übrigen URLs weiter. Aufrufende Anwendungen filtern die Antworten daher mit `status.type === "ok"` [1][7].

## Kontingente für Perplexity Time Machine und API-Abrechnung

Für Time-Machine-Aufrufe gelten eigene Kontingente, getrennt von den allgemeinen Ratenlimits der Search API und der Context API [1]. In den **Nutzungsstufen 1 bis 5** kann ein Konto insgesamt **50 Time-Machine-Anfragen** an die Search API und **50 Time-Machine-Anfragen** an die Context API stellen. Jede Anfrage verbraucht eine Einheit, auch wenn sie mehrere Suchabfragen oder URLs enthält. Bei Überschreitung des Limits gibt die API HTTP `429` zurück, sofern mit dem Vertrieb von Perplexity keine höheren Limits vereinbart wurden [1].

Nach der veröffentlichten API-Preisliste von Perplexity kosten Standardanfragen an die **Search API** **5,00 US-Dollar je 1.000 erfolgreiche Anfragen** (0,005 US-Dollar je Anfrage mit bis zu fünf Suchabfragen in einem Array. Fast Search kostet 1,00 US-Dollar je 1.000 Anfragen). Die **Context API** rechnet jede zurückgegebene URL mit Status `ok` oder `not_modified` ab. Bei der optionalen Bewertung mit `criteria` werden die dafür verwendeten Tokens zu den Eingabetarifen der Decisions API berechnet [3].

## Abdeckung und unbestätigte Angaben zu Perplexity Time Machine

Time Machine greift auf Kopien zurück, die Perplexity beim Crawlen einer Seite für seinen Webindex gespeichert hat. Die Verfügbarkeit hängt daher davon ab, ob Perplexity die betreffende URL spätestens zum angegebenen Zeitpunkt `snapshot_as_of` archiviert hatte [1]. Mit Stand vom **30. November 2026** enthält die Entwicklerdokumentation von Perplexity keine Angaben dazu, wie dicht historische Snapshots für einzelne Domains vorliegen. Sie veröffentlicht auch keine unabhängigen Replikationen von Benchmarks durch Dritte, die prüfen, ob Informationen aus der Zeit nach dem Stichtag ausgeschlossen bleiben [1][2].

## Häufig gestellte Fragen

### Wie weit kann Perplexity Time Machine in die Vergangenheit suchen?

Perplexity Time Machine akzeptiert Zeitstempel nach RFC 3339, die bis zu 365 Tage vor dem Anfragedatum liegen. Zeitstempel in der Zukunft oder solche, die mehr als 365 Tage zurückliegen, werden mit HTTP 400 abgelehnt. [1]

### Wie unterscheiden sich die Search API und die Context API bei der Nutzung von Time Machine?

Die Search API (`POST /search`) liefert eine Rangliste von Treffern samt Textauszügen zum Zeitpunkt `snapshot_as_of`. Die Context API (`POST /v1/context`) ruft für diese URLs zum selben Stichtag den gespeicherten Seiteninhalt ab und liefert Markdown, HTML, Links oder hervorgehobene Textstellen. [1][2][7]

### Welche Filter lassen sich nicht mit `snapshot_as_of` kombinieren?

In der Search API lässt sich `snapshot_as_of` mit `search_domain_filter` und `search_language_filter` kombinieren. Kombinationen mit `search_recency_filter`, Datumsfiltern oder der Personensuche (People Search, `search_type: "people"`) sind ausgeschlossen. [1]

### Was passiert, wenn für eine Seite zum angefragten Zeitpunkt kein Snapshot vorliegt?

Die Search API lässt Seiten aus, für die zum Stichtag keine Kopie vorliegt. Dadurch kann sie weniger als `max_results` Treffer zurückgeben. Die Context API gibt für eine einzelne URL ohne gespeicherte Kopie `status.type: "no_content"` zurück. [1][7]

## Zitierfähige Sätze

- Perplexity Time Machine verwendet bei `POST /search` und `POST /v1/context` den Stichtag `snapshot_as_of` im Format RFC 3339, um Webseiten ausschließlich aus Kopien abzurufen, die spätestens zu diesem Zeitpunkt gespeichert wurden. [1][6][7]
- Der Parameter `snapshot_as_of` akzeptiert Zeitstempel bis zu 365 Tage vor dem Anfragedatum und weist Zeitstempel in der Zukunft zurück. [1]
- In den Perplexity-Nutzungsstufen 1 bis 5 gilt für Time Machine ein Kontingent von insgesamt je 50 Anfragen an die Search API und die Context API. Bei Überschreitung gibt die jeweilige API HTTP 429 zurück. [1]
- Die offiziellen SDKs unterstützen `snapshot_as_of` ab Version 0.50.0 von `perplexityai` für Python und ab Version 0.45.0 von `@perplexity-ai/perplexity_ai` für TypeScript. [1]

## Zeitleiste

- 2026-11: Perplexity veröffentlicht die Dokumentation zu Time Machine und dem Parameter `snapshot_as_of` für die Search API, die Context API und die Werkzeuge der Agent API. [1]

## Quellen

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (geprüft 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (geprüft 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (geprüft 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (geprüft 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (geprüft 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (geprüft 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (geprüft 2026-11-30; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Perplexity Time Machine." Version 12a99f55, 2026-11-30. https://mimirwiki.com/de/wiki/perplexity-time-machine

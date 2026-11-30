---
title: "Perplexity Time Machine"
subtitle: "Point-in-time web search and historical snapshot retrieval feature in Perplexity's Search API and Context API"
canonical_url: https://mimirwiki.com/wiki/perplexity-time-machine
language: en
page_class: concept
revision_sha256: 42e4d9e3b85fc875f0c1674ee6979e6892c1c83eb082c56bcd35cf911a014d3d
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/wiki/perplexity-time-machine.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> By passing an RFC 3339 `snapshot_as_of` timestamp (up to 365 days in the past, never in the future) to `POST /search` and `POST /v1/context`, developers can run leakage-free historical web searches and read the corresponding saved page snapshots. On usage Tiers 1 to 5, Time Machine has a separate quota of 50 total requests per API.

Perplexity Time Machine is a point-in-time retrieval capability in Perplexity's Search API and Context API that uses a `snapshot_as_of` cutoff timestamp to search and fetch web pages only from copies saved at or before a specified past moment.

**Also known as:** Time Machine (Perplexity API), snapshot_as_of

## Key facts

- **Core Parameter:** `snapshot_as_of` (RFC 3339 timestamp with time zone) (as of 2026-11-30) [1]
- **Supported Time Range:** Past timestamps up to 365 days prior to the request; future timestamps rejected (HTTP 400) (as of 2026-11-30) [1]
- **Supported Endpoints:** Search API (`POST /search`), Context API (`POST /v1/context`), and Agent API `web_search` / `fetch_url` filters (as of 2026-11-30) [1]
- **Usage Limit (Tiers 1 to 5):** 50 total Time Machine requests to Search API and 50 to Context API (HTTP 429 above limit) (as of 2026-11-30) [1]

## Basic facts

- **Provider:** Perplexity AI [1]
- **Parameter Name:** `snapshot_as_of` [1]
- **Timestamp Format:** RFC 3339 with time zone (Python `datetime`, TypeScript `Date`) [1]
- **Minimum SDK Versions:** `perplexityai` >= 0.50.0 (Python); `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **Maximum Lookback:** 365 days prior to request date [1]
- **Base API Pricing:** Search API $5.00 / 1K requests ($1.00 Fast Search); Context API billed per `ok` or `not_modified` URL [3]

## How Perplexity Time Machine `snapshot_as_of` works

**Perplexity Time Machine** adds a `snapshot_as_of` cutoff parameter to `POST /search` and `POST /v1/context`, allowing applications such as agent evaluations and forecast backtesting to query only what was knowable at an earlier point in time [1][6][7]. Each time Perplexity indexes a web page, it stores a copy stamped with the save time; when `snapshot_as_of` is supplied, Perplexity compares the cutoff against the **copy save time** rather than dates printed on the page and returns the latest copy saved at or before that cutoff [1].

`snapshot_as_of` accepts an **RFC 3339** timestamp with a time zone (such as `2026-11-01T00:00:00Z`), rejects future timestamps and dates older than **365 days** with HTTP 400 (`invalid_request`), and omits the `last_updated` field from search responses [1]. In the official SDKs, support requires `perplexityai` **0.50.0 or later** for Python (`datetime` with time zone) or `@perplexity-ai/perplexity_ai` **0.45.0 or later** for TypeScript (`Date`), and the same parameter is exposed inside Agent API `web_search` and `fetch_url` tool filters [1].

## Perplexity Time Machine two-step Search API and Context API workflow

Perplexity separates point-in-time discovery from full-page retrieval across two endpoints [1][4][5]: - **Search API (`POST /search`)**: Returns ranked results whose `title`, `snippet`, and `date` come from the saved snapshot at or before `snapshot_as_of` [1][6]. It can be combined with `search_domain_filter` and `search_language_filter`, but cannot be combined with `search_recency_filter`, standard date filters, or People Search (`search_type: "people"`) [1]. Pages without a qualifying snapshot are omitted, so fewer than `max_results` (or zero) results may be returned [1]. - **Context API (`POST /v1/context`)**: Accepts 1 to 50 URLs and the same `snapshot_as_of` cutoff to return full page content in requested `formats` (`markdown` by default, plus optional `html`, `links`, and query `highlights`) along with per-URL status objects [1][2][7]. If a URL returned by Search API has no retrievable copy at that cutoff, Context API returns `status.type: "no_content"` rather than failing the entire batch, so callers filter for `status.type === "ok"` [1][7].

## Perplexity Time Machine quotas and API billing

Perplexity enforces dedicated quotas on Time Machine calls separate from general Search API and Context API rate limits [1]. Across usage **Tiers 1 through 5**, an account can execute **50 total Time Machine requests** to the Search API and **50 total Time Machine requests** to the Context API; each request consumes 1 unit even if it contains multiple queries or multiple URLs, and exceeding the cap returns HTTP `429` unless higher limits are arranged with Perplexity sales [1].

Under Perplexity's published API pricing, standard **Search API** requests are billed at **$5.00 per 1,000 successful requests** ($0.005 per request, covering up to five queries in a single array; Fast Search is $1.00 per 1,000), while **Context API** bills per URL returned with status `ok` or `not_modified` (with optional `criteria` scoring tokens billed at Decisions API input rates) [3].

## Perplexity Time Machine coverage scope and unconfirmed details

Because Time Machine relies on copies saved when Perplexity crawled a page for its web index, availability depends on whether Perplexity had archived that URL on or before the chosen `snapshot_as_of` timestamp [1]. As of **November 30, 2026**, domain-by-domain historical snapshot retention density and independent third-party benchmark reproductions of temporal leakage prevention are not published in Perplexity's developer documentation [1][2].

## Frequently asked questions

### How far back can Perplexity Time Machine search?

Perplexity Time Machine accepts RFC 3339 timestamps up to 365 days prior to the request date. Future timestamps and timestamps older than 365 days are rejected with HTTP 400. [1]

### What is the difference between using Time Machine on Search API vs. Context API?

Search API (`POST /search`) discovers ranked results and snippets as of `snapshot_as_of`, while Context API (`POST /v1/context`) fetches the full saved page content (Markdown, HTML, links, or highlights) for those URLs using the same cutoff. [1][2][7]

### Which filters cannot be combined with `snapshot_as_of`?

In the Search API, `snapshot_as_of` works with `search_domain_filter` and `search_language_filter`, but cannot be combined with `search_recency_filter`, date filters, or People Search (`search_type: "people"`). [1]

### What happens if a page has no saved snapshot at the requested time?

In the Search API, pages that cannot be shown as of the cutoff are omitted (which may return fewer than `max_results` items). In the Context API, an individual URL without a saved copy returns `status.type: "no_content"`. [1][7]

## Quotable sentences

- Perplexity Time Machine uses an RFC 3339 `snapshot_as_of` cutoff on `POST /search` and `POST /v1/context` to retrieve web pages strictly from copies saved at or before that timestamp. [1][6][7]
- The `snapshot_as_of` parameter rejects future timestamps and supports lookback up to 365 days prior to the request date. [1]
- On Perplexity usage Tiers 1 to 5, Time Machine requests are capped at 50 total requests per API (Search API and Context API separately), returning HTTP 429 once exceeded. [1]
- Official SDK support for `snapshot_as_of` requires `perplexityai` 0.50.0+ in Python or `@perplexity-ai/perplexity_ai` 0.45.0+ in TypeScript. [1]

## Timeline

- 2026-11: Perplexity publishes Time Machine documentation for `snapshot_as_of` across Search API, Context API, and Agent API tools. [1]

## Sources

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (checked 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (checked 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (checked 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (checked 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (checked 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (checked 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "Perplexity Time Machine." Version 42e4d9e3, 2026-11-30. https://mimirwiki.com/wiki/perplexity-time-machine

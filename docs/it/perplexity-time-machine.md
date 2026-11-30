---
title: "Perplexity Time Machine"
subtitle: "Funzionalità di ricerca sul web a una data specifica e di recupero di copie archiviate nella Search API e nella Context API di Perplexity"
canonical_url: https://mimirwiki.com/it/wiki/perplexity-time-machine
language: it
page_class: concept
revision_sha256: 16806918356e0849f9e3365a3879db874ebacb8e4a5a28f5f92a5a2bde43e50b
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/it/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/it/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/it/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> Con `POST /search` e `POST /v1/context`, gli sviluppatori possono usare un timestamp RFC 3339 in `snapshot_as_of`, riferito a un momento passato non più lontano di 365 giorni, per cercare sul web senza includere informazioni successive e consultare le copie archiviate. Nei livelli di utilizzo da 1 a 5, Time Machine ha una quota separata di 50 richieste totali per API.

Perplexity Time Machine è una funzionalità della Search API e della Context API di Perplexity che usa il parametro `snapshot_as_of` come limite temporale per cercare e recuperare pagine web esclusivamente da copie salvate entro un determinato momento nel passato.

**Noto anche come:** Time Machine (API di Perplexity), snapshot_as_of

## Fatti chiave

- **Parametro principale:** `snapshot_as_of` (timestamp RFC 3339 con fuso orario) (al 2026-11-30) [1]
- **Intervallo temporale supportato:** Timestamp fino a 365 giorni prima della richiesta. I timestamp futuri vengono rifiutati con HTTP 400. (al 2026-11-30) [1]
- **Endpoint e filtri supportati:** Search API (`POST /search`), Context API (`POST /v1/context`) e filtri `web_search` e `fetch_url` dell'Agent API (al 2026-11-30) [1]
- **Limite di utilizzo (livelli da 1 a 5):** 50 richieste totali di Time Machine alla Search API e 50 alla Context API (HTTP 429 al superamento del limite) (al 2026-11-30) [1]

## Dati essenziali

- **Fornitore:** Perplexity AI [1]
- **Nome del parametro:** `snapshot_as_of` [1]
- **Formato del timestamp:** RFC 3339 con fuso orario (`datetime` in Python, `Date` in TypeScript) [1]
- **Versioni minime degli SDK:** `perplexityai` >= 0.50.0 (Python) e `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **Limite temporale retroattivo:** 365 giorni prima della data della richiesta [1]
- **Tariffe base delle API:** Search API a 5,00 USD ogni 1.000 richieste (1,00 USD con Fast Search). La Context API è fatturata per ogni URL con stato `ok` o `not_modified`. [3]

## Come funziona il parametro `snapshot_as_of` di Perplexity Time Machine

**Perplexity Time Machine** aggiunge a `POST /search` e `POST /v1/context` il parametro `snapshot_as_of`, che fissa un limite temporale. Applicazioni come la valutazione degli agenti e la verifica retrospettiva delle previsioni possono così interrogare soltanto le informazioni che si potevano conoscere in un momento precedente [1][6][7]. Ogni volta che Perplexity indicizza una pagina web, ne conserva una copia con un timestamp. Quando viene specificato `snapshot_as_of`, Perplexity usa come riferimento il **momento di salvataggio della copia**, indipendentemente dalle date riportate sulla pagina, e restituisce la copia più recente salvata entro il limite indicato [1].

`snapshot_as_of` accetta un timestamp **RFC 3339** con fuso orario (per esempio `2026-11-01T00:00:00Z`). Rifiuta con HTTP 400 (`invalid_request`) i timestamp futuri e quelli anteriori di oltre **365 giorni** e omette il campo `last_updated` dalle risposte di ricerca [1]. Negli SDK ufficiali, la funzionalità richiede `perplexityai` **0.50.0 o successiva** per Python (`datetime` con fuso orario) oppure `@perplexity-ai/perplexity_ai` **0.45.0 o successiva** per TypeScript (`Date`). Lo stesso parametro è disponibile anche nei filtri degli strumenti `web_search` e `fetch_url` dell'Agent API [1].

## Ricerca e recupero in due passaggi con la Search API e la Context API

Perplexity usa due endpoint distinti per la ricerca a una data specifica e per il recupero integrale delle pagine [1][4][5]. - La **Search API (`POST /search`)** restituisce risultati ordinati per rilevanza, i cui campi `title`, `snippet` e `date` provengono dalla copia salvata entro il momento indicato in `snapshot_as_of` [1][6]. Il parametro è compatibile con `search_domain_filter` e `search_language_filter` ed è incompatibile con `search_recency_filter`, con i filtri standard per data e con People Search (`search_type: "people"`) [1]. Le pagine prive di una copia che soddisfi il limite temporale vengono omesse. La ricerca può quindi restituire meno risultati di `max_results` o anche nessun risultato [1]. - La **Context API (`POST /v1/context`)** accetta da 1 a 50 URL e lo stesso limite `snapshot_as_of`. Restituisce il contenuto integrale delle pagine nei formati indicati in `formats` (`markdown` per impostazione predefinita e, facoltativamente, `html`, `links` e passaggi pertinenti alla query in `highlights`), insieme a un oggetto di stato per ciascun URL [1][2][7]. Se per un URL restituito dalla Search API non è possibile recuperare una copia entro il limite richiesto, la Context API restituisce `status.type: "no_content"` per quell'URL e continua a elaborare il resto del gruppo. Il chiamante può quindi selezionare i risultati con `status.type === "ok"` [1][7].

## Quote di Perplexity Time Machine e fatturazione delle API

Perplexity applica alle chiamate di Time Machine quote dedicate, distinte dai limiti generali di frequenza della Search API e della Context API [1]. Nei **livelli di utilizzo da 1 a 5**, ogni account può effettuare **50 richieste totali di Time Machine** alla Search API e **50 richieste totali di Time Machine** alla Context API. Ogni richiesta consuma un'unità anche quando contiene più query o URL. Al superamento della quota, l'API restituisce HTTP `429`, salvo accordi con il reparto commerciale di Perplexity per limiti più elevati [1].

Secondo il listino API pubblicato da Perplexity, le richieste standard alla **Search API** costano **5,00 USD ogni 1.000 richieste andate a buon fine** (0,005 USD per richiesta, con un massimo di cinque query in un unico array). Fast Search costa 1,00 USD ogni 1.000 richieste. La **Context API** viene fatturata per ogni URL restituito con stato `ok` o `not_modified`. Gli eventuali token impiegati per assegnare punteggi con `criteria` sono fatturati alle tariffe di input della Decisions API [3].

## Copertura di Perplexity Time Machine e dettagli non confermati

Time Machine si basa sulle copie salvate da Perplexity durante la scansione delle pagine per il proprio indice web. La disponibilità dipende quindi dal fatto che Perplexity abbia archiviato l'URL entro il momento indicato in `snapshot_as_of` [1]. Al **30 novembre 2026**, la documentazione per sviluppatori di Perplexity non riporta la densità delle copie storiche conservate per ciascun dominio né repliche indipendenti, condotte da terzi, dei benchmark sulla capacità di escludere informazioni successive al limite temporale [1][2].

## Domande frequenti

### Quanto indietro nel tempo può cercare Perplexity Time Machine?

Perplexity Time Machine accetta timestamp RFC 3339 fino a 365 giorni prima della data della richiesta. I timestamp futuri e quelli anteriori di oltre 365 giorni vengono rifiutati con HTTP 400. [1]

### Che differenza c'è tra usare Time Machine con la Search API e con la Context API?

La Search API (`POST /search`) restituisce risultati ordinati per rilevanza ed estratti in base a `snapshot_as_of`. La Context API (`POST /v1/context`) usa lo stesso limite temporale per recuperare il contenuto integrale delle copie archiviate per quegli URL, in Markdown o HTML, oppure per restituire link o passaggi pertinenti. [1][2][7]

### Quali filtri sono incompatibili con `snapshot_as_of`?

Nella Search API, `snapshot_as_of` è incompatibile con `search_recency_filter`, con i filtri per data e con People Search (`search_type: "people"`). È compatibile con `search_domain_filter` e `search_language_filter`. [1]

### Cosa succede se non esiste una copia della pagina salvata entro il momento richiesto?

La Search API omette le pagine prive di una copia disponibile entro il limite temporale, quindi può restituire meno di `max_results` risultati. La Context API restituisce `status.type: "no_content"` per ciascun URL privo di una copia salvata. [1][7]

## Frasi citabili

- Perplexity Time Machine usa il timestamp RFC 3339 `snapshot_as_of` come limite temporale in `POST /search` e `POST /v1/context` per recuperare pagine web esclusivamente da copie salvate entro il momento indicato. [1][6][7]
- Il parametro `snapshot_as_of` rifiuta i timestamp futuri e accetta quelli risalenti fino a 365 giorni prima della data della richiesta. [1]
- Nei livelli di utilizzo di Perplexity da 1 a 5, Time Machine è soggetto a un limite di 50 richieste totali per API, con quote distinte per Search API e Context API. Al superamento del limite, l'API restituisce HTTP 429. [1]
- Il supporto ufficiale di `snapshot_as_of` negli SDK richiede `perplexityai` 0.50.0 o successiva per Python oppure `@perplexity-ai/perplexity_ai` 0.45.0 o successiva per TypeScript. [1]

## Cronologia

- 2026-11: Perplexity pubblica la documentazione di Time Machine sull'uso di `snapshot_as_of` nella Search API, nella Context API e negli strumenti dell'Agent API. [1]

## Fonti

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (verificato 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (verificato 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (verificato 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (verificato 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (verificato 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (verificato 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (verificato 2026-11-30; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Perplexity Time Machine." Versione 16806918, 2026-11-30. https://mimirwiki.com/it/wiki/perplexity-time-machine

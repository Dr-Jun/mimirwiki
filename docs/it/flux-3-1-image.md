---
title: "FLUX 3.1 Image"
subtitle: "Modello di generazione di immagini da testo e di modifica delle immagini sviluppato da Black Forest Labs"
canonical_url: https://mimirwiki.com/it/wiki/flux-3-1-image
language: it
page_class: entity
revision_sha256: c9b7c641e53348781b49b9931a902c7e0dc15911f1e1837acebf6852ded0abe2
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/it/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/it/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/it/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
  es: https://mimirwiki.com/es/wiki/flux-3-1-image
  de: https://mimirwiki.com/de/wiki/flux-3-1-image
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-image
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Image è un modello di generazione e modifica di immagini pubblicato da Black Forest Labs il 3 dicembre 2026. Supporta risoluzioni da 1K (1 MP) a 4K (16 MP), fino a 10 immagini di riferimento, maschere di modifica tracciate a pennello e fino a 32 riquadri di delimitazione. Le modalità Fast e Quality prevedono tariffe per immagine in base alla fascia di risoluzione.

FLUX 3.1 Image è un modello di generazione e modifica di immagini a partire da istruzioni testuali, sviluppato da Black Forest Labs (BFL) e annunciato il 3 dicembre 2026. Consente di generare e modificare immagini con risoluzioni fino a 4K (16 megapixel), accetta fino a 10 immagini di riferimento e offre controlli di modifica come istruzioni testuali, maschere in bianco e nero tracciate a pennello e riquadri di delimitazione strutturati. Il modello è disponibile in due modalità, Fast e Quality, tramite Image Studio di Black Forest Labs, l'API di BFL e gateway di terze parti come OpenRouter e Vercel AI Gateway.

**Noto anche come:** FLUX 3.1, flux-3.1-image

## Fatti chiave

- **Sviluppatore:** Black Forest Labs [1]
- **Data dell'annuncio:** 2026-12-03 [1]
- **Risoluzione massima:** 4K (16 megapixel) [1]
- **Numero massimo di immagini di riferimento:** 10 immagini in ingresso [3]
- **Tariffa base dell'API a 1K:** 0,015 USD (Fast) / 0,030 USD (Quality) (al 2026-12-04) [2]

## Dati essenziali

- **Sviluppatore:** Black Forest Labs [1]
- **Data di rilascio:** 2026-12-03 [1]
- **Tipo di modello:** Modello di generazione e modifica di immagini [1]
- **Endpoint dell'API:** POST /v1/flux-3.1-image [5]
- **Modalità:** Fast e Quality [2]
- **Fasce di risoluzione:** 6 fasce: 1K, 1,5K, 2K, 2,5K, 3,5K, 4K [2]
- **Controlli di modifica:** Istruzioni testuali, maschera tracciata a pennello, riquadri di delimitazione [4]
- **Immagini di riferimento:** Fino a 10 immagini [3]
- **Disponibilità:** Image Studio, API di BFL, OpenRouter, Vercel [1]

## Panoramica e funzionalità di FLUX 3.1 Image

Black Forest Labs ha presentato FLUX 3.1 Image il 3 dicembre 2026 per la generazione di immagini da testo e la modifica di immagini con più riferimenti.[1] Il modello genera e modifica immagini in sei fasce di risoluzione, da 1K (1 megapixel) a 4K (16 megapixel). Supporta inoltre formati preimpostati per i fotogrammi video (da `hd` a `uhd`) e dimensioni esatte in pixel, senza il vincolo dei multipli di 16.[2][3]

La documentazione di Black Forest Labs indica che il modello supporta fino a 10 immagini di riferimento per richiesta, codici colore esadecimali per cambiare i colori, la modifica e la traduzione di testo all'interno delle immagini e la consultazione facoltativa di fonti web (`grounding`) per soggetti, luoghi di interesse e specie indicati per nome.[1][3] Nell'annuncio di lancio, Black Forest Labs ha dichiarato che FLUX 3.1 Image genera immagini da 1 MP in 3 secondi e da 16 MP in meno di 15 secondi, e ha riferito un avanzamento di 14 posizioni rispetto a FLUX 3 Image nelle classifiche Elo di terze parti.[1]

## Controlli di modifica di FLUX 3.1 Image: maschere e riquadri di delimitazione

FLUX 3.1 Image offre tre strumenti principali per guidare le modifiche: istruzioni testuali senza maschera, maschere in bianco e nero tracciate a pennello e riquadri di delimitazione strutturati.[4] Impostando `resolution` e `aspect_ratio` su `match_first_image` si mantengono le dimensioni dell'immagine di ingresso principale.[4]

| Controllo | Parametro | Comportamento |
| --- | --- | --- |
| Modifica tramite istruzioni | `prompt` | Modifica, aggiunge o cambia lo stile degli elementi, preservando le aree non interessate senza tagliare le ombre proiettate o le parti sporgenti |
| Maschera tracciata a pennello | `mask` | Il nero (`0`) conserva esattamente i pixel di `images[0]`, il bianco (`255`) consente di modificarli e il grigio miscela linearmente i pixel originali e quelli modificati in base al valore alfa |
| Riquadri di delimitazione | `bounding_boxes` | Accetta da 1 a 32 riquadri con coordinate normalizzate `[y_min, x_min, y_max, x_max]`, richiamati nel prompt per posizionare, conservare, spostare, ridimensionare, sostituire o rimuovere oggetti |

Per modificare un'immagine esistente con `bounding_boxes`, le richieste specificano `from`, `src_bbox` e `tgt_bbox` per ancorare, spostare, sostituire o rimuovere gli oggetti. Impostando `tgt_bbox` su `null` si rimuove un oggetto e si riempie l'area con lo sfondo.[6]

## Modalità e tariffe dell'API di FLUX 3.1 Image

FLUX 3.1 Image dispone di due modalità con le stesse funzionalità. Fast è destinata ai flussi di lavoro ad alto volume, mentre Quality è pensata per la resa tipografica, i dettagli fini e la coerenza quando si usano più immagini di riferimento.[1][2] Al 4 dicembre 2026, Black Forest Labs indica una tariffa fissa per immagine in base alla modalità e alla fascia di risoluzione, con le immagini di riferimento incluse e uno sconto promozionale del 50% fino al 17 dicembre 2026.[2]

| Fascia di risoluzione | Fast, tariffa standard (promozione fino al 17 dic.) | Quality, tariffa standard (promozione fino al 17 dic.) |
| --- | --- | --- |
| 1K | 0,015 USD (0,0075 USD) | 0,030 USD (0,015 USD) |
| 1,5K | 0,024 USD (0,012 USD) | 0,042 USD (0,021 USD) |
| 2K | 0,040 USD (0,020 USD) | 0,060 USD (0,030 USD) |
| 2,5K | 0,066 USD (0,033 USD) | 0,130 USD (0,065 USD) |
| 3,5K | 0,089 USD (0,0445 USD) | 0,203 USD (0,1015 USD) |
| 4K | 0,110 USD (0,055 USD) | 0,280 USD (0,140 USD) |

Le richieste all'API di BFL (`POST https://api.bfl.ai/v1/flux-3.1-image`) vengono elaborate in modo asincrono. I client interrogano periodicamente l'URL restituito in `polling_url` finché lo stato non diventa `Ready`, quindi scaricano il risultato dall'URL firmato in `result.sample`, che scade dopo un'ora.[3][5]

## Disponibilità di FLUX 3.1 Image presso terze parti e questioni aperte

Oltre a Image Studio e all'API diretta di Black Forest Labs, FLUX 3.1 Image è distribuito tramite gateway API di terze parti. Le modalità disponibili e le tariffe variano a seconda del fornitore.[1][7][8] Al 4 dicembre 2026, OpenRouter offre `black-forest-labs/flux-3-1-image` nelle modalità `low` (Fast) e `high` (Quality, predefinita), a partire da 0,0075 USD per immagine, mentre Vercel AI Gateway offre `bfl/flux-3.1-image` in modalità Quality a 0,01 USD per immagine.[7][8]

Black Forest Labs afferma inoltre che i clienti aziendali possono ottenere una licenza per i pesi di FLUX per l'addestramento di adattamento (fine-tuning) e l'implementazione su infrastruttura propria.[1] Al 4 dicembre 2026, non risulta disponibile documentazione pubblica su misurazioni indipendenti della latenza in condizioni d'uso reali, con diversi fornitori e condizioni di coda, né su verifiche indipendenti della conservazione dei pixel al di fuori della maschera o sulle condizioni contrattuali specifiche delle licenze per l'uso dei pesi su infrastruttura propria.[1][4]

## Domande frequenti

### Che cos'è FLUX 3.1 Image?

FLUX 3.1 Image è un modello di generazione di immagini da testo e di modifica delle immagini pubblicato da Black Forest Labs il 3 dicembre 2026. Supporta risoluzioni fino a 4K, fino a 10 immagini di riferimento, maschere tracciate a pennello e riquadri di delimitazione. [1][3]

### Qual è la differenza tra le modalità Fast e Quality di FLUX 3.1 Image?

Entrambe le modalità offrono le stesse funzionalità di modifica e generazione. Fast prevede una tariffa più bassa per i carichi di lavoro ad alto volume (tariffa standard di 0,015 USD a 1K), mentre Quality è pensata per la resa tipografica, i dettagli fini e la coerenza tra più immagini di riferimento (tariffa standard di 0,030 USD a 1K). [1][2]

### Come funziona la modifica con maschera in FLUX 3.1 Image?

Gli sviluppatori forniscono una maschera in bianco e nero con lo stesso rapporto d'aspetto della prima immagine in ingresso. Dove la maschera è nera (0), i pixel originali vengono conservati esattamente. Dove è bianca (255), i pixel possono essere modificati. I valori di grigio determinano una miscelazione lineare tra i pixel originali e quelli modificati. [4]

### Quanti riquadri di delimitazione e quante immagini di riferimento accetta FLUX 3.1 Image?

Secondo la documentazione di Black Forest Labs, FLUX 3.1 Image accetta fino a 10 immagini di riferimento e da 1 a 32 riquadri di delimitazione strutturati per richiesta. [3][6]

## Frasi citabili

- Black Forest Labs ha annunciato FLUX 3.1 Image il 3 dicembre 2026 tramite Image Studio e l'API di BFL. [1]
- FLUX 3.1 Image supporta sei fasce di risoluzione in uscita, da 1K (1 MP) a 4K (16 MP), e accetta fino a 10 immagini di riferimento. [2][3][7]
- Nelle modifiche con maschera tracciata a pennello di FLUX 3.1 Image, il nero (0) conserva esattamente i pixel di images[0], il bianco (255) consente di modificarli e il grigio miscela linearmente i pixel in base al valore alfa. [4]
- FLUX 3.1 Image supporta da 1 a 32 elementi strutturati in bounding_boxes per posizionare gli elementi nella composizione e modificare gli oggetti. [6]
- Al 4 dicembre 2026, Black Forest Labs indica per l'API a 1K tariffe standard di 0,015 USD per immagine in modalità Fast e di 0,030 USD in modalità Quality, con uno sconto del 50% fino al 17 dicembre 2026. [1][2]

## Cronologia

- 2026-12-03: Black Forest Labs annuncia FLUX 3.1 Image in Image Studio e nell'API di BFL, e OpenRouter inserisce il modello nel proprio catalogo. [1][7]
- 2026-12-04: Black Forest Labs indica uno sconto promozionale del 50% sulle tariffe dell'API fino al 17 dicembre 2026, oltre alla disponibilità del modello su OpenRouter e Vercel AI Gateway. [2][7][8]

## Fonti

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. pubblicato 2026-12-03. https://bfl.ai/blog/flux-3-1 (verificato 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (verificato 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (verificato 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (verificato 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (verificato 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (verificato 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (verificato 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (verificato 2026-12-04; tier 3: official site)

## Cita questa pagina

Mimirwiki. "FLUX 3.1 Image." Versione c9b7c641, 2026-12-04. https://mimirwiki.com/it/wiki/flux-3-1-image

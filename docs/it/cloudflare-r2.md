---
title: "Cloudflare R2"
subtitle: "Servizio gestito di archiviazione a oggetti di Cloudflare, compatibile con S3 e senza costi di trasferimento in uscita"
canonical_url: https://mimirwiki.com/it/wiki/cloudflare-r2
language: it
page_class: entity
revision_sha256: 68b5466c9615df8c9b482951b5f53a6ea7ac1be4af458629390fae86df040808
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/it/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/it/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/it/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare R2 è un servizio gestito di archiviazione a oggetti annunciato il 28 settembre 2021 e reso disponibile al pubblico il 21 settembre 2022. Gli oggetti sono archiviati in bucket accessibili tramite un'API compatibile con Amazon S3 o tramite i binding nativi di Cloudflare Workers. Il traffico in uscita verso Internet è gratuito. I costi dipendono dal volume archiviato e dalle operazioni di classe A e B, con un costo di recupero dei dati per la classe Infrequent Access. Le operazioni dirette sugli oggetti garantiscono una consistenza forte a livello globale.

Cloudflare R2 è un servizio gestito di archiviazione distribuita a oggetti che memorizza dati non strutturati in bucket, offre un'API compatibile con Amazon S3 e binding per Cloudflare Workers e non addebita costi per il traffico in uscita verso Internet.

**Noto anche come:** R2, Cloudflare R2 Storage

## Fatti chiave

- **Fornitore:** Cloudflare [1]
- **Annuncio / disponibilità generale:** 28 settembre 2021 / 21 settembre 2022 [2]
- **Costo del traffico in uscita:** Gratuito (0 USD) [4]
- **Tariffa di archiviazione Standard:** 0,015 USD per GB al mese [4]
- **Tariffa Infrequent Access:** 0,01 USD per GB al mese + 0,01 USD per GB recuperato [4]
- **Modello di consistenza:** Consistenza forte a livello globale per le operazioni dirette [7]

## Dati essenziali

- **Categoria:** Archiviazione a oggetti nel cloud [3]
- **Sviluppatore:** Cloudflare, Inc. [1]
- **Interfacce:** API compatibile con S3, binding R2 per Workers [5]
- **Operazioni di classe A (Standard):** 4,50 USD per milione di richieste (operazioni di modifica) [4]
- **Operazioni di classe B (Standard):** 0,36 USD per milione di richieste (operazioni di lettura) [4]
- **Classi di archiviazione:** Standard e Infrequent Access [9]

## Panoramica e storia del prodotto

Cloudflare ha annunciato R2 Object Storage il 28 settembre 2021 come alternativa ai servizi di archiviazione a oggetti nel cloud che applicano costi significativi per il trasferimento di dati in uscita (egress). Il servizio è stato reso disponibile al pubblico il 21 settembre 2022.[1][2]

R2 organizza i dati non strutturati in bucket e oggetti e si integra direttamente con la rete globale di Cloudflare. Le applicazioni possono così distribuire risorse, copie di backup, set di dati e file applicativi senza costi per gigabyte di traffico in uscita verso Internet.[3][4]

## Struttura tariffaria e classi di archiviazione

Il traffico in uscita verso Internet è gratuito per tutte le classi di archiviazione. Cloudflare R2 addebita costi in base al volume di dati archiviato su base mensile e distingue due classi di richieste: le operazioni di classe A (operazioni di modifica dello stato, come il caricamento e l'elencazione degli oggetti) e le operazioni di classe B (operazioni di lettura).[4]

Secondo la documentazione tariffaria di Cloudflare, aggiornata il 30 ottobre 2026, l'**archiviazione Standard** costa 0,015 USD per GB al mese, 4,50 USD per milione di operazioni di classe A e 0,36 USD per milione di operazioni di classe B, senza costi di recupero dei dati. L'**archiviazione Infrequent Access** riduce il costo di archiviazione a 0,01 USD per GB al mese e prevede tariffe di 9,00 USD per milione di operazioni di classe A, 0,90 USD per milione di operazioni di classe B e 0,01 USD per GB per l'elaborazione del recupero dei dati.[4][9] I primi 100.000 bucket per account sono inclusi. Ogni bucket aggiuntivo costa 0,10 USD al mese.[4]

## Compatibilità con l'API S3 e binding per Workers

Gli sviluppatori possono accedere a R2 tramite un'API HTTP compatibile con Amazon S3, usando gli SDK e gli strumenti S3 esistenti, oppure direttamente da Cloudflare Workers tramite i binding nativi per i bucket R2.[3][5][6]

La tabella di compatibilità con S3 di Cloudflare indica che il supporto varia a seconda dell'operazione e dell'intestazione HTTP. Chi migra un'applicazione da AWS S3 dovrebbe quindi verificare le singole funzionalità prima di presumere una compatibilità del 100%.[5] Tramite i binding di Workers, il codice serverless può chiamare direttamente metodi a bassa latenza come get, put, delete, head e list.[6]

## Consistenza forte e caching dei bucket pubblici

Le operazioni dirette sui bucket e sugli oggetti di R2 garantiscono una consistenza forte a livello globale. Non appena una scrittura, un aggiornamento o un'eliminazione va a buon fine, le letture dirette successive vedono subito lo stato più recente ovunque nel mondo. In un sistema a consistenza eventuale potrebbero invece leggere dati non aggiornati.[7]

Quando un bucket è reso pubblico tramite un dominio personalizzato con il caching di Cloudflare attivo a monte di R2, le cache ai nodi periferici della rete possono continuare a fornire una risposta già memorizzata fino alla scadenza della cache o al suo svuotamento.[7][8] L'importo totale fatturato e i costi di migrazione dipendono dalla classe di archiviazione usata per il carico di lavoro, dalla combinazione di tipi di richiesta e dalle tariffe di trasferimento in uscita applicate dai fornitori esterni.[4][9]

## Domande frequenti

### Quali costi addebita Cloudflare R2 se il traffico in uscita è gratuito?

R2 addebita costi per il volume di dati archiviato (0,015 USD per GB al mese per Standard e 0,01 USD per GB al mese per Infrequent Access), per le richieste di modifica di classe A e per le richieste di lettura di classe B. Per Infrequent Access si aggiunge un costo di recupero dei dati di 0,01 USD per GB. [4][9]

### Cloudflare R2 è compatibile al 100% con tutte le funzionalità dell'API di Amazon S3?

No. R2 offre un'API compatibile con S3 per le operazioni più comuni su bucket e oggetti. La tabella di compatibilità di Cloudflare indica le differenze per ciascuna operazione e intestazione HTTP. [5]

### Come funziona la consistenza di R2 con i bucket pubblici?

Le letture e le scritture dirette su R2 garantiscono una consistenza forte a livello globale. Se un bucket pubblico è accessibile tramite un dominio personalizzato con il caching attivo, le risposte già memorizzate possono continuare a essere servite fino alla scadenza della cache o al suo svuotamento. [7][8]

### Come si connettono i Cloudflare Workers a R2?

I Workers possono accedere direttamente ai bucket tramite i binding nativi di R2, usando metodi come get, put, delete, head e list, senza passare per il meccanismo di firma delle richieste HTTP di S3. [6]

## Frasi citabili

- Cloudflare ha annunciato R2 il 28 settembre 2021 e lo ha reso disponibile al pubblico il 21 settembre 2022. [1][2]
- Cloudflare R2 offre gratuitamente il traffico in uscita verso Internet e addebita costi per l'archiviazione (0,015 USD per GB al mese per Standard e 0,01 USD per GB al mese per Infrequent Access), per le operazioni di classe A e B e per il recupero dei dati nella classe Infrequent Access (0,01 USD per GB). [4][9]
- R2 offre un'API compatibile con Amazon S3, con limiti di compatibilità che dipendono dalle operazioni e dalle intestazioni HTTP, e binding nativi per l'accesso ai bucket da Cloudflare Workers. [5][6]
- Le operazioni dirette sugli oggetti di R2 garantiscono una consistenza forte a livello globale. Se si attiva il caching della CDN a monte di un bucket pubblico, le risposte memorizzate possono essere servite fino alla scadenza della cache o al suo svuotamento. [7][8]

## Cronologia

- 2021-09-28: Cloudflare annuncia R2 Object Storage senza costi per il traffico in uscita. [1]
- 2022-09-21: Cloudflare R2 viene reso disponibile al pubblico. [2]
- 2026-04-21: Cloudflare aggiorna la documentazione sulle classi di archiviazione Standard e Infrequent Access. [9]
- 2026-10-30: Cloudflare aggiorna la documentazione tariffaria di R2 (Standard a 0,015 USD per GB al mese, Infrequent Access a 0,01 USD per GB al mese e traffico in uscita gratuito). [4]

## Fonti

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. pubblicato 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (verificato 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. pubblicato 2022-09-21. https://blog.cloudflare.com/r2-ga/ (verificato 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. pubblicato 2026-10-01. https://developers.cloudflare.com/r2/ (verificato 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. pubblicato 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (verificato 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. pubblicato 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (verificato 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. pubblicato 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (verificato 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. pubblicato 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (verificato 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. pubblicato 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (verificato 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. pubblicato 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (verificato 2026-12-04; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Cloudflare R2." Versione 68b5466c, 2026-12-04. https://mimirwiki.com/it/wiki/cloudflare-r2

---
title: "LTX-2.5"
subtitle: "Famiglia di modelli generativi audio-video di Lightricks che supporta la produzione di video con più inquadrature fino al 4K tramite API gestita, pesi aperti e ComfyUI"
canonical_url: https://mimirwiki.com/it/wiki/ltx-2-5
language: it
page_class: entity
revision_sha256: bb4030f1f1fcf2e5817268d4ccc07473a861585f745267d3ce5f12b80d4863df
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/it/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/it/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/it/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 introduce il Diffusion Video Decoder e la generazione nativa di scene con più inquadrature, mantenendo personaggi e voci coerenti da un'inquadratura all'altra. Genera video fino al 4K da testo, immagini o audio nei formati 16:9, 9:16, 1:1, 3:2 e 2:3. Lightricks distribuisce i pesi aperti con la LTX-2.x Community License e offre flussi di lavoro per ComfyUI e LTX-Desktop. In un articolo tecnico del 27 novembre 2026, Hugging Face ha mostrato come generare una clip audio-video di 10 secondi in 22-23 secondi usando metà delle risorse di un'istanza AWS Trainium3.

LTX-2.5 è una famiglia di modelli di intelligenza artificiale generativa per la produzione di video e audio sincronizzati, sviluppata da Lightricks e distribuita nelle varianti `ltx-2-5-fast` e `ltx-2-5-pro` tramite API gestita, oltre che sotto forma di checkpoint a pesi aperti su Hugging Face e di integrazioni per flussi di lavoro locali.

**Noto anche come:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## Fatti chiave

- **Sviluppatore e licenza:** Lightricks. I pesi aperti sono distribuiti su Hugging Face con la licenza `ltx-2.x-community-license-agreement`. (al 2026-11-29) [2]
- **Varianti dell'API gestita:** `ltx-2-5-fast` (più rapida e meno costosa) e `ltx-2-5-pro` (maggiore fedeltà visiva), fino al 4K (al 2026-11-29) [1]
- **Funzionalità principali:** Generazione sincronizzata di audio e video, Diffusion Video Decoder, generazione nativa di scene con più inquadrature e generazione di video da testo, immagini o audio (al 2026-11-29) [1]
- **Benchmark su AWS Trainium3 (27 novembre 2026):** Dopo aver caricato i modelli, il team di ingegneri di Hugging Face ha generato una clip audio-video di 10 secondi in 22-23 secondi usando metà delle risorse di un'istanza `trn3.48xlarge` (64 NeuronCore). (al 2026-11-29) [3]

## Dati essenziali

- **Famiglia di modelli:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, pesi aperti) [1]
- **Sviluppatore:** Lightricks [2]
- **Modalità:** Da testo, immagini, audio o video ad audio e video sincronizzati [2]
- **Rapporti d'aspetto supportati:** 16:9, 9:16, 1:1, 3:2, 2:3 (fino al 4K) [1]
- **Repository dei pesi aperti:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **Licenza dei pesi aperti:** ltx-2.x-community-license-agreement [2]

## Architettura del modello, varianti e generazione di più inquadrature

**LTX-2.5** è la famiglia di modelli di Lightricks per la generazione congiunta di video e audio. Si basa su un **Diffusion Video Decoder**, su un modello distillato migliorato e sulla **generazione nativa di più inquadrature**, che produce in un unico passaggio una sequenza di inquadrature collegate, mantenendo coerenti personaggi, illuminazione, stile visivo e voce da un'inquadratura all'altra [1][2].

La documentazione dell'API gestita di Lightricks descrive due varianti di LTX-2.5 [1][5]: - **`ltx-2-5-fast`** è ottimizzata per la velocità e il contenimento dei costi. Supporta 720p e 1080p a 24 o 25 fotogrammi al secondo (da 6 a 20 secondi) e a 48 o 50 fotogrammi al secondo (da 6 a 10 secondi), oltre a risoluzioni superiori fino al 4K [1]. - **`ltx-2-5-pro`** è pensata per una maggiore fedeltà visiva fino al 4K, con formati orizzontali, verticali e quadrati (`16:9`, `9:16`, `1:1`, `3:2` e `2:3`) [1].

Entrambe le varianti consentono di generare video a partire da testo, immagini o audio. Nel caso dell'audio, la durata del video segue quella dell'audio in ingresso [1].

## Distribuzione dei pesi aperti e flussi di lavoro per ComfyUI e LTX-Desktop

Oltre all'API LTX gestita e al relativo registro delle modifiche, Lightricks distribuisce checkpoint a pesi aperti di **LTX-2.5** su **Hugging Face** (`Lightricks/LTX-2.5`, con il tag `arxiv:2601.03233`) con la licenza `ltx-2.x-community-license-agreement`. I checkpoint supportano pipeline di generazione condizionate da testo, immagini, audio o video [2][4][5].

Per eseguire LTX-2.5 in locale o su un'infrastruttura propria, gli sviluppatori possono consultare la documentazione open source di LTX pubblicata da Lightricks, usare i flussi di lavoro di esempio dedicati a **ComfyUI-LTXVideo** per la versione 2.5 e consultare la documentazione di **LTX-Desktop** sui modelli e sugli adattatori LoRA [4][6][7].

## Caso di studio sull'esecuzione su AWS Trainium3 nel novembre 2026

Il **27 novembre 2026**, gli ingegneri di Hugging Face David Corvoysier, Jingya Huang e Sayak Paul hanno pubblicato un articolo tecnico (*Taking Trainium3 to the Track: Generating Videos with LTX-2.5*) in cui descrivono l'adattamento e l'ottimizzazione di LTX-2.5 per un'istanza AWS **Trainium3** (`trn3.48xlarge`, dotata di 64 NeuronCore) [3].

Secondo l'articolo, dopo aver adattato la pipeline e caricato i modelli in memoria, il gruppo ha generato **in 22-23 secondi una clip video di 10 secondi con audio sincronizzato**, usando metà delle risorse dell'istanza `trn3.48xlarge` [3]. La dimostrazione tecnica riguarda l'esecuzione di LTX-2.5 a pesi aperti su acceleratori specializzati ed è distinta dalle fasce tariffarie dell'API gestita di Lightricks [1][3].

## Confronto tra le modalità di utilizzo e benchmark ancora da confermare

Le tre modalità di accesso ed esecuzione offrono possibilità diverse. L'**API LTX gestita** (`ltx-2-5-fast` e `ltx-2-5-pro`) consente di usare endpoint gestiti senza amministrare l'infrastruttura. I **pesi aperti** (`Lightricks/LTX-2.5`, ComfyUI, LTX-Desktop) consentono di personalizzare il modello in locale o su un'infrastruttura propria e di usare adattatori LoRA secondo la licenza della comunità. Il caso di studio su **AWS Trainium3** documenta invece una dimostrazione tecnica su acceleratori cloud dedicati [1][2][3][6][7].

Al 29 novembre 2026 restano da confermare i risultati di benchmark indipendenti che confrontino, a parità di condizioni, Trainium3 e acceleratori concorrenti basati su GPU nell'esecuzione di LTX-2.5, le matrici complete di compatibilità tra versioni e i confronti dei costi dei servizi in ambienti di produzione reali [3][5].

## Domande frequenti

### Quali differenze ci sono tra l'API gestita, i pesi aperti e il caso di studio su AWS Trainium3 per LTX-2.5?

L'API mette a disposizione gli endpoint gestiti `ltx-2-5-fast` e `ltx-2-5-pro`, con risoluzioni fino al 4K. I pesi aperti su Hugging Face, distribuiti con la licenza `ltx-2.x-community-license-agreement`, consentono di eseguire su un'infrastruttura propria flussi di lavoro con Python, ComfyUI e LTX-Desktop. L'articolo di Hugging Face del 27 novembre 2026 su Trainium3 descrive un caso di esecuzione su acceleratori specializzati. [1][2][3][6][7]

### Che cos'è la generazione nativa di più inquadrature in LTX-2.5?

Secondo la documentazione di Lightricks, questa funzione consente a LTX-2.5 di produrre più inquadrature collegate in un unico passaggio di generazione, mantenendo coerenti i personaggi, l'illuminazione della scena, lo stile visivo e la voce da un'inquadratura all'altra. [1]

### Quali risultati ha riportato Hugging Face sull'esecuzione di LTX-2.5 su AWS Trainium3?

In un articolo del 27 novembre 2026, gli ingegneri di Hugging Face hanno riferito di aver generato, dopo il caricamento dei modelli, una clip LTX-2.5 di 10 secondi con audio sincronizzato in 22-23 secondi, usando metà delle risorse di un'istanza AWS `trn3.48xlarge` (64 NeuronCore). [3]

### Quale licenza si applica al repository dei pesi aperti di LTX-2.5 su Hugging Face?

Il repository `Lightricks/LTX-2.5` su Hugging Face è distribuito con la licenza `ltx-2.x-community-license-agreement`. [2][4]

## Frasi citabili

- LTX-2.5 di Lightricks è disponibile tramite API gestita nelle varianti `ltx-2-5-fast` e `ltx-2-5-pro`, che supportano la generazione di audio e video sincronizzati fino al 4K in cinque rapporti d'aspetto e la generazione nativa di scene con più inquadrature. [1][5]
- I checkpoint a pesi aperti di LTX-2.5 sono pubblicati su Hugging Face (`Lightricks/LTX-2.5`) con la licenza `ltx-2.x-community-license-agreement`, insieme alla documentazione open source, ai flussi di lavoro per ComfyUI relativi alla versione 2.5 e alla documentazione di LTX-Desktop sui modelli e sugli adattatori LoRA. [2][4][6][7]
- Il 27 novembre 2026 gli ingegneri di Hugging Face hanno riferito di aver generato con LTX-2.5 una clip audio-video di 10 secondi in 22-23 secondi, dopo aver caricato i modelli, usando metà delle risorse di un'istanza AWS Trainium3 `trn3.48xlarge` (64 NeuronCore). [3]
- Al 29 novembre 2026, per LTX-2.5 restano da confermare i risultati di benchmark indipendenti tra acceleratori, la compatibilità completa tra versioni e i confronti dei costi dei servizi in condizioni reali. [3][5]

## Cronologia

- 2026-11-27: Gli ingegneri di Hugging Face pubblicano un articolo tecnico che mostra come generare con LTX-2.5 una clip audio-video di 10 secondi in 22-23 secondi, usando metà delle risorse di un'istanza AWS Trainium3 `trn3.48xlarge`. [3]

## Fonti

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (verificato 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (verificato 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. pubblicato 2026-11-27. https://huggingface.co/blog/video-trainium3 (verificato 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (verificato 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (verificato 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (verificato 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (verificato 2026-11-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "LTX-2.5." Versione bb4030f1, 2026-11-29. https://mimirwiki.com/it/wiki/ltx-2-5

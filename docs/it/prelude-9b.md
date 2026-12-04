---
title: "Prelude 9B"
subtitle: "Modello linguistico di base multilingue open source da 9 miliardi di parametri del consorzio OpenEuroLLM"
canonical_url: https://mimirwiki.com/it/wiki/prelude-9b
language: it
page_class: entity
revision_sha256: 4fd6bdc06942e042840390dd27a456760d7d64b6277eb586addfe65cb866d712
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/prelude-9b.md
  txt: https://mimirwiki.com/it/wiki/prelude-9b.txt
  json: https://mimirwiki.com/it/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/it/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9B è un modello linguistico di base denso e open source da 9,095 miliardi di parametri, sviluppato dal consorzio OpenEuroLLM e distribuito con licenza Apache 2.0. È stato addestrato sul supercomputer Leonardo di CINECA con circa 10 mila miliardi di token in 35 lingue, con particolare attenzione a quelle europee. Checkpoint, dati di addestramento, configurazioni e risultati delle valutazioni sono pubblici per consentire ulteriori fine-tuning.

Prelude 9B è un modello linguistico di base denso, esclusivamente testuale, con 9,095 miliardi di parametri, pubblicato con licenza Apache 2.0 dal consorzio OpenEuroLLM, cofinanziato dall'Unione europea. Basato sull'architettura Transformer a solo decoder di Qwen3 e noto internamente con il nome in codice `baby`, è stato addestrato su circa 10 mila miliardi di token utilizzando 1.024 GPU del supercomputer Leonardo di CINECA. Il modello è stato progettato come base di ricerca per il successivo fine-tuning, anziché come assistente conversazionale. La pubblicazione include i checkpoint del modello, i dati di addestramento della fase di riscaldamento e stabilizzazione, il codice per il raggruppamento dei dati, i registri di addestramento e i risultati delle valutazioni.

**Noto anche come:** Prelude 9B (modello di base), openeurollm/prelude-base, OpenEuroLLM Prelude

## Fatti chiave

- **Sviluppatore:** Consorzio OpenEuroLLM [1]
- **Parametri:** 9,095 miliardi (modello denso) [4]
- **Token di addestramento:** Circa 10 mila miliardi [1]
- **Lunghezza del contesto:** 4K token in addestramento, poi estesa a 256K [1]
- **Licenza:** Apache 2.0 [2]

## Dati essenziali

- **Sviluppatore:** Consorzio OpenEuroLLM (sovvenzione UE 101195233) [1]
- **Tipo di modello:** Transformer autoregressivo denso a solo decoder [2]
- **Parametri:** 9,095 miliardi [4]
- **Architettura di riferimento:** Qwen3 (36 strati, dimensione nascosta di 4.096) [2]
- **Tokenizzatore:** SentencePiece BPE da 256K (vocabolario di 262.145 token) [2]
- **Risorse di calcolo per l'addestramento:** 256 nodi e 1.024 GPU sul supercomputer Leonardo (CINECA) [2]
- **Preparazione dei dati:** Supercomputer EuroHPC LUMI [3]
- **Lingue:** 35 nell'analisi dei dati (36 lingue obiettivo) [4]
- **Limite temporale delle conoscenze:** Fine del 2025 [1]
- **Licenza:** Apache 2.0 [2]

## Architettura e configurazione di addestramento di Prelude 9B

Prelude 9B è un Transformer autoregressivo denso, esclusivamente testuale, con 9,095 miliardi di parametri. Riprende da vicino l'architettura di Qwen3 e utilizza matrici di embedding distinte per ingresso e uscita.[2][4] Utilizza 36 strati, una dimensione nascosta di 4.096, una dimensione nascosta di 12.288 nella rete feed-forward SwiGLU, 32 teste di attenzione con 8 gruppi chiave-valore (dimensione di ciascuna testa pari a 128), embedding posizionali RoPE (base 100.000), RMSNorm con QK-norm e precisione BF16.[2]

OpenEuroLLM ha addestrato un tokenizzatore SentencePiece BPE specifico per le lingue europee, con un vocabolario da 256K (262.145 token, portati a 262.272 mediante padding; è disponibile anche una variante da 128K/131K).[1][2] L'addestramento si è svolto su 256 nodi (1.024 GPU) del supercomputer Leonardo di CINECA per 1.192.093 iterazioni (circa 10 mila miliardi di token complessivi). Ha seguito uno schema con riscaldamento, stabilizzazione e decadimento (warmup-stable-decay, WSD), con 8 mila miliardi di token nella fase di riscaldamento e stabilizzazione e 2 mila miliardi nella fase di annealing. Successivamente, la lunghezza del contesto è stata estesa da 4K a 256K token.[1][2][3]

## Dati di addestramento di Prelude 9B e distribuzione delle lingue europee

Il corpus di addestramento di Prelude 9B è stato preparato sul supercomputer EuroHPC LUMI, rimuovendo dai dati le sovrapposizioni con i benchmark e mascherando le informazioni personali identificabili (PII).[3] L'analisi interattiva dei dati di OpenEuroLLM documenta 9,79 mila miliardi di token pubblicati (9.786.924.145.585), distribuiti tra 11 famiglie di dataset e 35 gruppi linguistici. La panoramica del progetto indica 36 lingue europee obiettivo e la scheda del modello elenca 41 codici di lingua e di scrittura.[2][4][5]

| Famiglia di dataset | Token pubblicati | Quota |
| --- | --- | --- |
| `dclm-1.0` | 3,49 mila miliardi | 35,7% |
| `nemotron-cc-1.0` | 2,50 mila miliardi | 25,6% |
| `finepdfs-1.0.0` | 1,31 mila miliardi | 13,3% |
| `hplt-3.0` | 979,7 miliardi | 10,0% |
| `nemotron-cc-tower+-0.1` | 455,8 miliardi | 4,7% |
| `nemotron-cc-opus-1.1` | 354,7 miliardi | 3,6% |
| `finepdfs-edu-1.0.0` | 284,2 miliardi | 2,9% |
| `starcoder-0.0.0` | 276,9 miliardi | 2,8% |
| `olmo-mix-1124` / `megamath` / `finemath` | 133,8 miliardi complessivi | 1,4% |

Nel complesso, circa l'80% dei dati di addestramento è costituito da testi in inglese, contenuti matematici e codice. Il restante 20% è distribuito tra le altre lingue europee.[1][2]

## Risorse aperte di Prelude 9B e valutazioni del consorzio

OpenEuroLLM ha pubblicato Prelude 9B con licenza Apache 2.0 insieme ai rami del modello `pre-anneal` e `post-anneal`, ai checkpoint intermedi salvati ogni 2.400 iterazioni, alla raccolta di dati di addestramento `baby` per la fase di riscaldamento e stabilizzazione, al repository `training-data-packer` per il raggruppamento dei dati, ai registri di Weights & Biases e ai punteggi delle valutazioni.[1][2][6][8][9] Il consorzio segnala che la raccolta `flag`, utilizzata per l'annealing e l'estensione del contesto, è ancora in fase di preparazione e che la sua pubblicazione è prevista per dicembre 2026.[1][3]

Nel dashboard di valutazione di OpenEuroLLM, `Prelude-base 9B` ottiene una media di 0,67 su sette gruppi di benchmark multilingue decontaminati, su una scala da 0 a 1. I punteggi sono 0,48 per ARC Challenge MT, 0,87 per Belebele, 0,66 per Global MMLU, 0,62 per INCLUDE, 0,94 per MultiBLiMP, 0,44 per XCSQA e 0,65 per xHellaSwag. Le medie riportate dal consorzio per gli altri modelli sono 0,63 per Apertus 8B, 0,58 per EuroLLM 9B, 0,59 per Llama 3.1 8B e 0,67 per Qwen3.5 9B.[7] OpenEuroLLM pubblica inoltre batterie di test distinte per l'inglese, il tedesco, il norvegese (NorEval) e il finlandese (FIN-bench) e indica che Prelude è compatibile con `transformers`, `vLLM` e `SGLang`.[1][2][7]

## Limiti di Prelude 9B e pubblicazioni in attesa

OpenEuroLLM precisa che Prelude 9B è esclusivamente un modello di base preaddestrato per la previsione del token successivo. Non è stato sottoposto a fine-tuning su istruzioni, ad allineamento o a filtri di sicurezza.[1] Il modello non è addestrato a rifiutare richieste né ottimizzato per la conversazione e non può accedere a informazioni in tempo reale o usare strumenti. Il limite temporale delle sue conoscenze è la fine del 2025. Non dovrebbe essere utilizzato direttamente come chatbot o per decisioni ad alto impatto senza ulteriore fine-tuning e misure di sicurezza.[1]

Al 4 dicembre 2026, il modello sottoposto a fine-tuning su istruzioni (`prelude-instruct`) risulta in fase di sviluppo e la pagina del progetto indica come prossimo un modello denso da 32 miliardi di parametri.[1][4] Poiché la pagina dell'annuncio del consorzio non riporta una data di pubblicazione specifica, restano da confermare le date di rilascio pubblico di `prelude-instruct`, il completamento della pubblicazione dei dati rimanenti per l'annealing e l'estensione del contesto e le riproduzioni indipendenti dei risultati dei benchmark da parte di terzi.[1][3]

## Domande frequenti

### Che cos'è Prelude 9B?

Prelude 9B è il primo modello linguistico di base open source pubblicato ufficialmente dal consorzio OpenEuroLLM, cofinanziato dall'Unione europea. È un modello denso, esclusivamente testuale, con 9,095 miliardi di parametri, distribuito con licenza Apache 2.0. [1][2][4]

### Si può usare Prelude 9B direttamente come chatbot?

No. OpenEuroLLM precisa che Prelude 9B è un modello di base preaddestrato che non è stato sottoposto a fine-tuning su istruzioni, ad allineamento o a filtri di sicurezza. Il consorzio raccomanda un ulteriore fine-tuning e misure di sicurezza prima di metterlo a disposizione degli utenti. [1]

### Quante lingue e quanti token sono stati utilizzati per addestrare Prelude 9B?

Prelude 9B è stato addestrato su circa 10 mila miliardi di token: 8 mila miliardi per la fase di riscaldamento e stabilizzazione e 2 mila miliardi per l'annealing. Circa l'80% dei dati è costituito da testi in inglese, contenuti matematici e codice, e il 20% da altre lingue europee. La pagina di analisi dei dati censisce 35 gruppi linguistici, mentre la panoramica del progetto indica 36 lingue obiettivo. [1][3][4][5]

### Quali risorse sono già pubbliche e quali sono ancora attese?

Con licenza Apache 2.0 sono già pubblici il modello di base, i checkpoint precedenti e successivi all'annealing, i checkpoint intermedi, i dati della fase di riscaldamento e stabilizzazione, il codice per il raggruppamento dei dati e i punteggi delle valutazioni. La raccolta di dati per l'annealing e l'estensione del contesto (`flag`) e il modello `prelude-instruct` sono indicati come di prossima pubblicazione. [1][3][8][9]

## Frasi citabili

- Prelude 9B è un Transformer denso a solo decoder da 9,095 miliardi di parametri, basato sull'architettura Qwen3 e distribuito con licenza Apache 2.0. [2][4]
- OpenEuroLLM ha addestrato Prelude 9B su circa 10 mila miliardi di token utilizzando 256 nodi (1.024 GPU) del supercomputer Leonardo di CINECA. [1][2]
- Prelude 9B è stato addestrato con un contesto di 4K token, poi esteso a 256K token. [1][2]
- L'analisi dei dati di preaddestramento di OpenEuroLLM riporta 9,79 mila miliardi di token pubblicati, distribuiti tra 11 famiglie di dataset e 35 lingue. Circa l'80% è costituito da testi in inglese, contenuti matematici e codice. [1][5]
- Prelude-base 9B ottiene un punteggio medio di 0,67 sui sette gruppi di benchmark multilingue decontaminati di OpenEuroLLM. [7]

## Cronologia

- 2025-12: Limite temporale dei dati di preaddestramento di Prelude 9B (fine del 2025). [1]
- 2026-12: OpenEuroLLM pubblica i pesi del modello di base Prelude 9B, i checkpoint precedenti e successivi all'annealing, i dati della fase di riscaldamento e stabilizzazione e i risultati delle valutazioni. La pubblicazione dei dati `flag` è prevista per dicembre 2026. [1][3][8][9]

## Fonti

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (verificato 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (verificato 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (verificato 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (verificato 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (verificato 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (verificato 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (verificato 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (verificato 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (verificato 2026-12-04; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Prelude 9B." Versione 4fd6bdc0, 2026-12-04. https://mimirwiki.com/it/wiki/prelude-9b

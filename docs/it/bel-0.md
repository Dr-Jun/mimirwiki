---
title: "Bel-0"
subtitle: "Anteprima di ricerca di Belfort Labs che esegue Llama 3.1 8B Instruct di Meta su input cifrati mediante cifratura completamente omomorfica"
canonical_url: https://mimirwiki.com/it/wiki/bel-0
language: it
page_class: entity
revision_sha256: f21d62c8bfce1f539be399e50a85791a32f61e65b9a6d95521e3fbe6e3be336b
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/bel-0.md
  txt: https://mimirwiki.com/it/wiki/bel-0.txt
  json: https://mimirwiki.com/it/wiki/bel-0.json
  jsonld: https://mimirwiki.com/it/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 è un'anteprima di ricerca presentata da Belfort Labs il 30 novembre 2026 che esegue Llama 3.1 8B Instruct di Meta su input cifrati mediante cifratura completamente omomorfica (FHE) con sicurezza a 128 bit. Su 8 GPU NVIDIA B200, Belfort ha riportato 4,8 secondi al primo token e 1,7 token al secondo in decodifica. L'anteprima ammette 128 token nel prompt e 513 complessivi, usa una chiave segreta condivisa ed è riservata ai dati di prova. Non fornisce una prova della correttezza del calcolo.

Bel-0 è un'anteprima pubblica di ricerca presentata da Belfort Labs il 30 novembre 2026. Esegue il modello linguistico di grandi dimensioni Llama 3.1 8B Instruct di Meta direttamente su prompt cifrati mediante cifratura completamente omomorfica (FHE). Il client cifra il prompt prima di inviarlo. Il server esegue l'inferenza del transformer sui dati cifrati senza accedere al prompt, alle attivazioni o alla risposta in chiaro, quindi il client decifra i token restituiti. Poiché l'anteprima pubblica usa un'unica chiave segreta condivisa da tutti gli utenti e gestisce una sola richiesta alla volta, con un massimo di 128 token nel prompt e 513 token complessivi, Belfort specifica che è destinata esclusivamente a dati di prova.

**Noto anche come:** Belfort Bel-0, Bel-Zero

## Fatti chiave

- **Sviluppatore e pubblicazione:** Belfort Labs (anteprima pubblica di ricerca, 30 novembre 2026) [1]
- **Modello linguistico di base:** Meta Llama 3.1 8B Instruct (pubblicato il 23 luglio 2024) [2]
- **Schema di cifratura:** Cifratura completamente omomorfica (FHE) con sicurezza a 128 bit [4]
- **Velocità dichiarata (8 GPU B200):** 4,8 s al primo token e 1,7 token/s in decodifica (misurazioni di Belfort) (al 2026-11-30) [4]
- **Limiti dell'anteprima:** Una richiesta alla volta, al massimo 128 token nel prompt e 513 complessivi, con chiave condivisa (al 2026-11-30) [5]

## Dati essenziali

- **Sviluppatore:** Belfort Labs [1]
- **Data di pubblicazione:** 30 novembre 2026 (anteprima di ricerca) [1]
- **Modello di base:** Meta Llama 3.1 8B Instruct [7]
- **Crittografia:** Cifratura completamente omomorfica (FHE) con sicurezza a 128 bit [4]
- **Hardware di prova:** 8 GPU NVIDIA B200 [4]
- **Gestione delle chiavi nell'anteprima:** Un'unica chiave segreta condivisa, per soli dati di prova (circa 45 GB di chiavi di valutazione per chiave segreta) [5]

## Architettura di Bel-0 per l'inferenza su dati cifrati mediante FHE

Bel-0 applica al modello Llama 3.1 8B Instruct di Meta la cifratura completamente omomorfica (FHE), una famiglia di tecniche crittografiche studiata dal progetto Privacy-Enhancing Cryptography del NIST che permette di effettuare calcoli direttamente sui dati cifrati senza decifrarli.[2][6][7] Nell'architettura client-server di Bel-0 (figura 6 del rapporto tecnico di Belfort), il client cifra localmente il prompt. Il server esegue sui dati cifrati la fase iniziale di elaborazione del prompt (prefill) e la generazione dei token, senza accedere al prompt, alle attivazioni intermedie o all'output in chiaro. Il client decifra la risposta finale.[2][3]

Belfort osserva che la FHE tutela la riservatezza dei dati nei confronti del server cloud, al quale restano comunque visibili i normali metadati del servizio, come i tempi delle richieste, l'indirizzo di rete e le dimensioni dei dati trasmessi. Gli utenti devono inoltre fidarsi del software client, che detiene la chiave e ha accesso ai dati in chiaro prima della cifratura.[5]

## Prestazioni, accuratezza e ipotesi di costo dichiarate da Belfort Labs

Nelle misurazioni eseguite da Belfort Labs sul server con **8 GPU NVIDIA B200** e un **livello di sicurezza di 128 bit**, Bel-0 ha prodotto il primo token cifrato in **4,8 secondi** (prefill) e ha generato i token successivi a **1,7 token al secondo** (circa 590 ms per token, equivalenti a circa un minuto per una risposta di 100 token).[4] Questi valori si riferiscono alla configurazione con 8 GPU B200 e sono espressi in token, anziché in parole.[4]

Belfort ha riferito che i risultati dell'inferenza su dati cifrati di Bel-0 erano molto simili a quelli di Llama 3.1 8B su dati in chiaro. Il token successivo selezionato differiva nello 0,028% dei casi esaminati (con differenze nei logit non superiori a 0,015).[4] Per il confronto dei costi (figura 9), Belfort ha stimato fino a **2.800 token per dollaro** per una futura configurazione multiutente in cui più utenti condividono una GPU B200, prevista per il rilascio in produzione nel 2027. L'anteprima gestisce invece una sola richiesta alla volta.[4][5]

## Limiti dell'anteprima pubblica di Bel-0 e garanzie di sicurezza

La documentazione di Belfort Labs sui limiti di Bel-0 e l'articolo di WIRED del 30 novembre 2026 evidenziano quattro vincoli rigorosi dell'anteprima pubblica.[5][8] - **Una richiesta alla volta e limiti sui token.** L'anteprima elabora una sola richiesta per volta, limita i prompt a **128 token** e il contesto complessivo di input e output a **513 token**, per via del crescente uso di memoria GPU da parte della cache KV cifrata. Non conserva la cronologia delle conversazioni.[5] - **Chiave segreta condivisa.** Tutti gli utenti dell'anteprima pubblica condividono un'unica chiave segreta, il cui seme di generazione è pubblicato nell'appendice. Ciò evita di conservare circa 45 GB di chiavi di valutazione per utente. Chiunque ottenga dati cifrati dell'anteprima può decifrarli, perciò l'anteprima è adatta esclusivamente a dati di prova non sensibili.[5] - **Riservatezza senza prova della correttezza del calcolo.** Bel-0 garantisce la riservatezza dei dati. Il server non può leggere il prompt o l'output, ma l'anteprima non fornisce una prova crittografica che il server abbia eseguito correttamente il calcolo richiesto.[5]

## Ambito della voce e aspetti di Bel-0 ancora da confermare

Le misurazioni tecniche e i vincoli dell'anteprima descritti in questa voce si basano sul blog e sul rapporto di ricerca di Belfort Labs del 30 novembre 2026, sulla pagina del progetto FHE del NIST, sulla scheda del modello Llama 3.1 8B Instruct di Meta e sull'articolo di WIRED, verificato il 1º dicembre 2026.[1][2][3][4][5][6][7][8] Restano senza conferma indipendente la messa in servizio per più utenti con chiavi individuali, la riproducibilità delle prestazioni da parte di terzi indipendenti, i prezzi e le date di lancio commerciale, il supporto a conversazioni a più turni con contesti lunghi e l'affermazione di Belfort secondo cui Bel-0 sarebbe il primo modello linguistico di grandi dimensioni (LLM) con cifratura end-to-end.[4][5]

## Domande frequenti

### Che cos'è Bel-0 e quale modello di base esegue?

Bel-0 è un'anteprima pubblica di ricerca presentata da Belfort Labs il 30 novembre 2026. Esegue il modello Llama 3.1 8B Instruct di Meta direttamente su prompt cifrati mediante cifratura completamente omomorfica (FHE) con sicurezza a 128 bit. [1][2][4]

### Si possono inserire dati personali o aziendali sensibili nell'anteprima pubblica di Bel-0?

No. Belfort specifica che tutti gli utenti dell'anteprima pubblica condividono un'unica chiave segreta il cui seme di generazione è stato pubblicato. Chiunque ottenga i dati cifrati può quindi decifrarli. L'anteprima è destinata esclusivamente a dati di prova. [2][5]

### Qual è la velocità di Bel-0 secondo i benchmark pubblicati da Belfort?

Su 8 GPU NVIDIA B200 con sicurezza a 128 bit, Belfort ha misurato 4,8 secondi al primo token e 1,7 token al secondo in decodifica, pari a circa un minuto per 100 token. Rispetto a Llama 3.1 8B su dati in chiaro, il token successivo selezionato differiva nello 0,028% dei casi. [4]

### Bel-0 dimostra che il server ha eseguito fedelmente il modello?

No. Belfort distingue la riservatezza dalla verificabilità. Il server non può leggere il prompt o l'output, ma l'anteprima attuale non fornisce una prova crittografica che abbia eseguito esattamente il calcolo richiesto. [5]

## Frasi citabili

- Il 30 novembre 2026 Belfort Labs ha pubblicato Bel-0, un'anteprima di ricerca che esegue Llama 3.1 8B Instruct di Meta su input cifrati mediante cifratura completamente omomorfica (FHE) con sicurezza a 128 bit. [1][2][4]
- Su 8 GPU NVIDIA B200, Belfort ha misurato per Bel-0 un tempo di 4,8 secondi al primo token e una velocità di decodifica di 1,7 token al secondo. [4]
- L'anteprima pubblica di Bel-0 elabora una richiesta alla volta, accetta prompt di al massimo 128 token e un contesto complessivo di al massimo 513 token e non conserva la cronologia delle conversazioni. [5]
- Tutti gli utenti dell'anteprima pubblica di Bel-0 condividono un'unica chiave segreta, con un risparmio di circa 45 GB di chiavi di valutazione per utente. L'anteprima è quindi riservata ai dati di prova e non dimostra la correttezza del calcolo. [5]

## Cronologia

- 2024-07-23: Meta pubblica Llama 3.1 8B Instruct, successivamente utilizzato come modello di base per Bel-0. [7]
- 2026-11-30: Belfort Labs lancia l'anteprima pubblica di ricerca di Bel-0, che esegue un modello linguistico di grandi dimensioni su dati cifrati mediante FHE, e ne pubblica i risultati prestazionali e i limiti. [1][4][5][8]

## Fonti

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. pubblicato 2026-11-30. https://belfortlabs.com/blog/bel-0 (verificato 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. pubblicato 2026-11-30. https://bel.belfortlabs.com/about/introduction (verificato 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. pubblicato 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (verificato 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. pubblicato 2026-11-30. https://bel.belfortlabs.com/about/results (verificato 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. pubblicato 2026-11-30. https://bel.belfortlabs.com/about/limitations (verificato 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (verificato 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). pubblicato 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (verificato 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. pubblicato 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (verificato 2026-12-01; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Bel-0." Versione f21d62c8, 2026-12-01. https://mimirwiki.com/it/wiki/bel-0

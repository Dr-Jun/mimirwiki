---
title: "DeepSeek"
subtitle: "Laboratorio cinese di ricerca sull'intelligenza artificiale che sviluppa i modelli fondazionali DeepSeek-V4, DeepSeek-R1 e DeepSeek-V3"
canonical_url: https://mimirwiki.com/it/wiki/deepseek
language: it
page_class: entity
revision_sha256: c678c4c74d004b64f5a9287890899085f86a2e7a494c559e3575bc288707b03a
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/deepseek.md
  txt: https://mimirwiki.com/it/wiki/deepseek.txt
  json: https://mimirwiki.com/it/wiki/deepseek.json
  jsonld: https://mimirwiki.com/it/wiki/deepseek.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek
  ko: https://mimirwiki.com/ko/wiki/deepseek
  ja: https://mimirwiki.com/ja/wiki/deepseek
  zh: https://mimirwiki.com/zh/wiki/deepseek
  es: https://mimirwiki.com/es/wiki/deepseek
  de: https://mimirwiki.com/de/wiki/deepseek
  fr: https://mimirwiki.com/fr/wiki/deepseek
  pt: https://mimirwiki.com/pt/wiki/deepseek
  ru: https://mimirwiki.com/ru/wiki/deepseek
  hi: https://mimirwiki.com/hi/wiki/deepseek
  ar: https://mimirwiki.com/ar/wiki/deepseek
---

# DeepSeek

> A novembre 2026, l'API di DeepSeek elenca due modelli con una lunghezza di contesto di 1M e un output massimo di 384K: deepseek-flash (DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (DeepSeek-V4-Pro-0813). I prezzi fuori picco sono la metà di quelli di picco, mentre le API di Search, Fetch, OCR e riconoscimento vocale sono offerte separatamente. Dalle 12:00 di Pechino del 18 novembre 2026, le chiamate di strumenti lato server per la ricerca e il recupero di pagine web effettuate durante la chiamata a un modello non sono più fatturate. Tra i modelli precedenti figurano DeepSeek-V3 (671B parametri totali / 37B attivati) e il modello di ragionamento DeepSeek-R1.

DeepSeek è una società cinese di intelligenza artificiale i cui servizi sono forniti da Hangzhou DeepSeek Artificial Intelligence Co., Ltd., con sede legale in Cina. Sviluppa modelli linguistici di grandi dimensioni basati sulle architetture Multi-head Latent Attention (MLA) e DeepSeekMoE, tra cui DeepSeek-V2, DeepSeek-V3, il modello di ragionamento basato sull'apprendimento per rinforzo DeepSeek-R1 e la serie DeepSeek-V4, offerta tramite la sua API.

**Noto anche come:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd., 深度求索

## Fatti chiave

- **Entità giuridica:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Modelli di produzione attuali:** deepseek-flash (DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (DeepSeek-V4-Pro-0813) (al 2026-11-25) [1]
- **Contesto e output massimo:** Finestra di contesto di 1M token; fino a 384K token di output massimo (al 2026-11-25) [1]
- **Traguardo dei modelli di ragionamento a pesi aperti:** DeepSeek-R1 (licenza MIT, gennaio 2025) e DeepSeek-V3 (MoE 671B/37B, dicembre 2024) [4]

## Dati essenziali

- **Nome ufficiale:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Sede legale:** Cina [7]
- **Architetture principali:** Multi-head Latent Attention (MLA), DeepSeekMoE, Multi-Token Prediction (MTP) [5]
- **Modelli API di punta (nov. 2026):** DeepSeek-V4.1-Flash-1017 (deepseek-flash), DeepSeek-V4-Pro-0813 (deepseek-v4-pro) [1]
- **Contesto e output dell'API:** Lunghezza di contesto di 1M / output massimo di 384K [1]
- **Limiti di concorrenza dell'API:** 2.500 richieste concorrenti (deepseek-flash); 500 richieste concorrenti (deepseek-v4-pro) [2]
- **API multimodali e strumenti:** API di Search, API di Fetch, API di analisi di file e OCR, Speech to Text (ASR), Text to Speech (TTS) [1]
- **Licenza open source (R1):** Licenza MIT (pesi e codice di DeepSeek-R1 e dei modelli distillati) [4]

## Panoramica dell'azienda e fondamenti architetturali

I servizi di DeepSeek sono forniti da Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]. L'azienda ha pubblicato rapporti tecnici sulle architetture dei propri modelli e ha rilasciato modelli Mixture-of-Experts (MoE) e modelli di ragionamento [4][5][6].

I modelli di DeepSeek utilizzano due architetture introdotte in **DeepSeek-V2** (maggio 2024, 236B parametri totali con 21B attivati per token) e adottate in **DeepSeek-V3** (dicembre 2024, 671B parametri totali con 37B attivati per token) [5][6]: - **Multi-head Latent Attention (MLA)**: comprime la cache Key-Value (KV) in un vettore latente per rendere efficiente l'inferenza [5][6]. - **DeepSeekMoE**: utilizza un calcolo sparso con esperti instradati e condivisi. DeepSeek-V3 aggiunge una strategia senza perdita ausiliaria per il bilanciamento del carico e un obiettivo di addestramento Multi-Token Prediction (MTP) [5][6]. DeepSeek-V3 è stato pre-addestrato su 14,8 trilioni di token con addestramento a precisione mista FP8, e il suo rapporto tecnico indica che l'addestramento completo ha richiesto 2,788 milioni di ore GPU H800 [5].

## DeepSeek-R1 e l'apprendimento per rinforzo per il ragionamento

L'articolo su DeepSeek-R1, sottoposto ad arXiv il 22 gennaio 2025, descrive **DeepSeek-R1** e **DeepSeek-R1-Zero** e riferisce che le capacità di ragionamento dei grandi modelli linguistici possono essere incentivate tramite il solo apprendimento per rinforzo (RL), senza traiettorie di ragionamento etichettate da esseri umani, e che comportamenti come l'autoriflessione e la verifica sono emersi durante l'addestramento [4].

`DeepSeek-R1-Zero` è stato addestrato con Group Relative Policy Optimization (GRPO) senza una fase di fine-tuning supervisionato prima dell'RL. Poiché mostrava scarsa leggibilità e mescolanza di lingue, `DeepSeek-R1` ha utilizzato una pipeline a più fasi con dati di chain-of-thought di avvio a freddo (cold-start), campionamento per rifiuto, RL e fine-tuning supervisionato [4]. L'articolo riporta prestazioni paragonabili a OpenAI-o1-1217 nei compiti di matematica, e che OpenAI-o1-1217 supera DeepSeek-R1 nei compiti di programmazione orientati all'ingegneria [4]. DeepSeek ha inoltre reso pubblicamente disponibili sei modelli distillati, da 1,5B a 70B parametri, basati su modelli Qwen e Llama [4].

## La serie DeepSeek-V4, prezzi e piattaforma per sviluppatori (2026)

L'API di DeepSeek (`api.deepseek.com`) ha aggiunto DeepSeek-V4-Pro e DeepSeek-V4-Flash il 24 aprile 2026 [3]. A novembre 2026 la pagina dei prezzi elenca due modelli, ciascuno con una **lunghezza di contesto di 1M** e un **output massimo di 384K** [1]:

| Nome del modello | Versione del modello | Input, cache hit (picco / fuori picco) | Input, cache miss (picco / fuori picco) | Output (picco / fuori picco) | Limite di concorrenza |
| --- | --- | --- | --- | --- | --- |
| `deepseek-flash` | `DeepSeek-V4.1-Flash-1017` | $0,006 / $0,003 | $0,30 / $0,15 | $1,20 / $0,60 | 2.500 |
| `deepseek-v4-pro` | `DeepSeek-V4-Pro-0813` | $0,044 / $0,022 | $1,32 / $0,66 | $3,96 / $1,98 | 500 |

I prezzi sono espressi per 1M di token [1][2]. Le tariffe fuori picco sono la metà di quelle di picco. Le ore di picco sono 01:00-04:00 e 06:00-10:00 UTC, dal lunedì al venerdì, escluse le festività pubbliche cinesi [1]. Entrambi i modelli supportano le modalità con e senza ragionamento, l'output JSON, le chiamate di strumenti, la Responses API e un'API in formato Anthropic. La visione è supportata su `deepseek-flash` e non su `deepseek-v4-pro` [1]. I nomi di modello legacy `deepseek-v4-flash` e `deepseek-v4-flash-vision-exp` sono serviti da DeepSeek-V4.1-Flash-1017 [1].

Secondo il registro delle modifiche, il rilascio GA di DeepSeek-V4-Pro è avvenuto il 13 agosto 2026, DeepSeek-V4.1-Flash è stato rilasciato il 10 settembre 2026 ed è stato aggiornato a DeepSeek-V4.1-Flash-1017 il 17 ottobre 2026 [3].

## Ricerca web integrata, API di utilità e gestione dei limiti

Il 13 novembre 2026 DeepSeek ha aperto agli sviluppatori la ricerca web, l'input di file, la lettura di URL e le funzionalità di sicurezza del modello per `deepseek-flash` nelle sue API Messages, Responses e Chat Completions, e ha offerto le API Search e Fetch, OCR, ASR e TTS come API autonome [3]. La pagina dei prezzi elenca questi costi [1]: - **API di ricerca (testo)**: 0,75 $ ogni 1.000 richieste riuscite [1]. - **API Fetch**: 0,75 $ ogni 1.000 richieste riuscite [1]. - **API di analisi di file e OCR**: 0,225 $ ogni 1.000 pagine [1]. - **Speech to Text (ASR)**: prezzo di listino 0,116 $ per ora di audio, prezzo a tempo limitato 0,058 $ [1]. - **Text to Speech (TTS)**: prezzo di listino 0,45 $ ogni 10.000 caratteri, prezzo a tempo limitato 0,225 $ [1].

Dalle 12:00 del 18 novembre 2026 (ora di Pechino, UTC+8), le chiamate di strumenti lato server per la ricerca e il recupero di pagine web attivate durante la chiamata a un modello non sono più fatturate. I risultati restituiti vengono aggiunti al contesto del modello e fatturati come utilizzo di token del modello [1].

I limiti di concorrenza sono calcolati a livello di account: 2.500 per `deepseek-flash` e 500 per `deepseek-v4-pro`. Le richieste oltre il limite ricevono un codice di errore HTTP 429 [2]. Gli sviluppatori possono passare un parametro `user_id`, che DeepSeek utilizza per l'isolamento della sicurezza dei contenuti, l'isolamento della KVCache e l'isolamento della pianificazione. Per gli utenti API ordinari, tutti i valori di `user_id` sono sommati ai fini del limite di concorrenza. Per gli account con quote di concorrenza aumentate, ogni `user_id` è inoltre limitato a 2.500 per `deepseek-flash` e 500 per `deepseek-v4-pro` [2].

## Governance dei dati e informativa sulla privacy

Secondo l'Informativa sulla privacy di DeepSeek (ultimo aggiornamento 10 febbraio 2026), i servizi sono forniti e controllati da Hangzhou DeepSeek Artificial Intelligence Co., Ltd., con sede legale in Cina [7]. L'informativa afferma che DeepSeek raccoglie, elabora e conserva i dati personali nella **Repubblica Popolare Cinese** [7]. Riconosce il diritto di opporsi all'utilizzo dei dati personali per l'addestramento dei propri modelli o per l'ottimizzazione delle proprie tecnologie [7]. L'informativa non copre i dati personali raccolti dagli utenti finali delle applicazioni che gli sviluppatori realizzano sulla piattaforma aperta di DeepSeek; afferma che lo sviluppatore che gestisce l'applicazione è il titolare di tali dati [7]. DeepSeek ha inoltre reso pubblicamente disponibili i modelli DeepSeek-R1 distillati [4].

## Domande frequenti

### Quali sono i principali modelli API di DeepSeek a novembre 2026?

L'API di DeepSeek elenca due modelli: deepseek-flash (versione del modello DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (versione del modello DeepSeek-V4-Pro-0813). Entrambi hanno una lunghezza di contesto di 1M e un output massimo di 384K. [1][3]

### Come funzionano i prezzi API di DeepSeek di picco e fuori picco?

Le tariffe fuori picco sono la metà di quelle di picco. Le ore di picco sono 01:00-04:00 e 06:00-10:00 UTC, dal lunedì al venerdì, escluse le festività pubbliche cinesi; tutte le altre ore sono fuori picco. Ad esempio, per deepseek-flash l'input con cache miss costa 0,30 $ per 1M di token in picco e 0,15 $ fuori picco, mentre l'output costa 1,20 $ in picco e 0,60 $ fuori picco. [1]

### Come funzionano i limiti di frequenza dell'API di DeepSeek e i controlli di concorrenza per user_id?

I limiti di concorrenza sono calcolati a livello di account: 2.500 per deepseek-flash e 500 per deepseek-v4-pro. Le richieste oltre il limite ricevono un codice di errore HTTP 429. Per gli utenti API ordinari, tutti i valori di user_id sono sommati ai fini del limite. Per gli account con quote di concorrenza aumentate, ogni user_id è inoltre limitato a 2.500 per deepseek-flash e 500 per deepseek-v4-pro. [2]

### Quali innovazioni architetturali hanno reso notevoli DeepSeek-V3 e DeepSeek-R1?

DeepSeek-V3 (671B parametri totali, 37B attivi per token) ha combinato la Multi-head Latent Attention (MLA), per una cache KV a basso consumo di memoria, con un router DeepSeekMoE senza perdita ausiliaria e con addestramento FP8. DeepSeek-R1 ha poi applicato un apprendimento per rinforzo puro su larga scala (GRPO) e un addestramento multi-fase con avvio a freddo, raggiungendo prestazioni di ragionamento all'avanguardia con licenza MIT aperta. [4][5]

### Dove conserva DeepSeek i dati inviati alla sua app web e alla sua API ospitate?

L'Informativa sulla privacy di DeepSeek afferma che raccoglie, elabora e conserva i dati personali nella Repubblica Popolare Cinese, e che i servizi sono forniti e controllati da Hangzhou DeepSeek Artificial Intelligence Co., Ltd. L'informativa non copre gli utenti finali delle applicazioni che gli sviluppatori realizzano sulla piattaforma aperta di DeepSeek. [4][7]

## Frasi citabili

- Gli endpoint API di produzione di DeepSeek deepseek-flash (DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (DeepSeek-V4-Pro-0813) supportano entrambi una finestra di contesto di 1M token e fino a 384K token di output. [1][3]
- Le tariffe API fuori picco di DeepSeek sono la metà di quelle di picco; le ore di picco sono 01:00-04:00 e 06:00-10:00 UTC, dal lunedì al venerdì, escluse le festività pubbliche cinesi. [1]
- I limiti di concorrenza dell'API di DeepSeek a livello di account sono 2.500 per deepseek-flash e 500 per deepseek-v4-pro; per gli account con quote aumentate, gli stessi limiti si applicano anche a ogni user_id. [2]
- Dalle 12:00 del 18 novembre 2026 (ora di Pechino), le chiamate di strumenti lato server per la ricerca e il recupero di pagine web attivate durante la chiamata a un modello DeepSeek non sono più fatturate; i risultati restituiti sono fatturati come utilizzo di token del modello. [1]
- DeepSeek-V3 è un modello Mixture-of-Experts da 671B parametri con 37B parametri attivi per token, addestrato su 14,8T token, e DeepSeek-R1 è stato rilasciato con licenza MIT nel gennaio 2025. [4][5]

## Cronologia

- 2024-05: DeepSeek pubblica il rapporto tecnico su DeepSeek-V2, che introduce la Multi-head Latent Attention (MLA) e un'architettura MoE 236B/21B. [6]
- 2024-12: DeepSeek rilascia DeepSeek-V3, un modello Mixture-of-Experts da 671B parametri (37B attivi) pre-addestrato su 14,8 trilioni di token con precisione FP8. [5]
- 2025-01: DeepSeek rilascia DeepSeek-R1, DeepSeek-R1-Zero e sei modelli di ragionamento distillati con licenza open source MIT. [4]
- 2026-08-13: Il rilascio GA di DeepSeek-V4-Pro viene reso disponibile su app, web e API con il nome di modello deepseek-v4-pro. [1][3]
- 2026-10-17: DeepSeek V4.1 Flash viene aggiornato a DeepSeek-V4.1-Flash-1017, servito con il nome di modello deepseek-flash. [1][3]
- 2026-11-18: Dalle 12:00 di Pechino, le chiamate di strumenti lato server per la ricerca e il recupero di pagine web attivate durante la chiamata a un modello non sono più fatturate. [1]

## Fonti

1. DeepSeek API Models & Pricing (deepseek-flash, deepseek-v4-pro, Search, Fetch, OCR, Speech). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/pricing (verificato 2026-11-25; tier 3: official site)
2. DeepSeek API Rate Limits and Concurrency Controls (user_id Isolation). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/rate_limit (verificato 2026-11-25; tier 3: official site)
3. DeepSeek API Change Log and Release Notes (2025-2026). DeepSeek Platform Documentation. pubblicato 2026-11-13. https://api-docs.deepseek.com/updates (verificato 2026-11-25; tier 3: official site)
4. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948). DeepSeek-AI / arXiv. pubblicato 2025-01-22. https://arxiv.org/abs/2501.12948 (verificato 2026-11-23; tier 2: academic or news)
5. DeepSeek-V3 Technical Report (arXiv:2412.19437). DeepSeek-AI / arXiv. pubblicato 2024-12-27. https://arxiv.org/abs/2412.19437 (verificato 2026-11-23; tier 2: academic or news)
6. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv:2405.04434). DeepSeek-AI / arXiv. pubblicato 2024-05-07. https://arxiv.org/abs/2405.04434 (verificato 2026-11-23; tier 2: academic or news)
7. DeepSeek Privacy Policy. Hangzhou DeepSeek Artificial Intelligence Co., Ltd.. https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html (verificato 2026-11-25; tier 3: official site)

## Cita questa pagina

Mimirwiki. "DeepSeek." Versione c678c4c7, 2026-11-25. https://mimirwiki.com/it/wiki/deepseek

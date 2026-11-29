---
title: "Inkling 2 Mini"
subtitle: "Modello vision-language open-weight di Thinking Machines Lab basato su Mixture-of-Experts con loop, progettato per l'inferenza locale su laptop e workstation"
canonical_url: https://mimirwiki.com/it/wiki/inkling-2-mini
language: it
page_class: entity
revision_sha256: 4b683d23e4fcc3a3f97032171320bc56e9e9087f1ecc45cce897d535be63ed83
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/it/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/it/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/it/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  ja: https://mimirwiki.com/ja/wiki/inkling-2-mini
  zh: https://mimirwiki.com/zh/wiki/inkling-2-mini
  es: https://mimirwiki.com/es/wiki/inkling-2-mini
  de: https://mimirwiki.com/de/wiki/inkling-2-mini
  fr: https://mimirwiki.com/fr/wiki/inkling-2-mini
  pt: https://mimirwiki.com/pt/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Rilasciato il 20 novembre 2026 con licenza Apache 2.0, Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) è un modello vision-language MoE con loop da 26,4 miliardi di parametri e una finestra di contesto da 1 milione di token. Eseguendo tre volte per token ciascuno dei suoi 12 livelli centrali (48 visite logiche di livello, 3,4 miliardi di parametri unici attivi, 5,4 miliardi di attivazioni effettive) e addestrato nativamente in NVFP4 a 4 bit e MXFP8 a 8 bit (ingombro di circa 20 GB), può funzionare offline su laptop di consumo, ottenendo il 48,2% su DeepSWE v1.1, il 79,2% su SWE-bench Verified e 20,1 nell'Artificial Analysis Intelligence Index v5.0.

Inkling 2 Mini è un modello vision-language open-weight rilasciato il 20 novembre 2026 da Thinking Machines Lab, la società di ricerca sull'intelligenza artificiale guidata da Mira Murati, ex chief technology officer di OpenAI. Basato su un'architettura Transformer Mixture-of-Experts (MoE) con loop a 24 livelli e 26,4 miliardi di parametri totali, il modello esegue tre volte i suoi 12 livelli centrali per token, ottenendo 48 applicazioni effettive di livello e 5,4 miliardi di attivazioni effettive dei pesi per token a partire da 3,4 miliardi di parametri unici attivi. Può funzionare in locale con un ingombro di circa 20 GB in precisione mista (NVFP4/MXFP8), sotto licenza Apache 2.0.

**Noto anche come:** Inkling 2 Mini, Thinking Machines Lab, Transformer con loop, Mixture-of-Experts, IA open-weight, LLM locale

## Fatti chiave

- **Data di rilascio e licenza:** 20 novembre 2026; Apache 2.0 (con Acceptable Use Policy) [1]
- **Architettura:** MoE con loop a 24 livelli (48 visite di livello; 8 di 128 esperti SwiGLU instradati) [2]
- **Conteggio dei parametri:** 26,4 miliardi totali, 3,4 miliardi unici attivi, 5,4 miliardi di attivazioni effettive per token [1]
- **Precisione nativa e ingombro:** NVFP4 (primi 20 livelli) + MXFP8 (ultimi 4 livelli); checkpoint di ~20 GB (GGUF a 4 bit da 17,5 GB) [3]
- **Punti salienti dei benchmark:** 48,2% DeepSWE v1.1, 79,2% SWE-bench Verified, 77,9% SWE-bench Pro v2 Hard, 20,1 AAv5 [1]

## Dati essenziali

- **Sviluppatore:** Thinking Machines Lab [1]
- **Data di rilascio:** 20 novembre 2026 [1]
- **ID del modello:** thinkingmachines/Inkling-2-Mini [2]
- **Modello di ricerca associato:** thinkingmachines/TML-d24-varloop-research (da 1 a 5 passaggi di loop variabili) [2]
- **Architettura:** Transformer Mixture-of-Experts sparso con loop (24 livelli fisici / 48 logici) [2]
- **Parametri:** 26,4 miliardi totali / 3,4 miliardi unici attivi / 5,4 miliardi di attivazioni effettive dei pesi per token [1]
- **Finestra di contesto:** 1.000.000 di token [5]
- **Modalità:** Input di testo e immagini; output di testo [5]
- **Precisione numerica:** NVFP4 nativo (livelli 0-19) e MXFP8 (livelli 20-23) [1]
- **Requisiti di memoria:** Checkpoint nativo di ~20 GB (consigliati 32 GB di RAM/VRAM; 17-18 GB per GGUF a 4 bit) [5]
- **Prezzi API di prima parte:** $0,15 / 1M input; $0,50 / 1M output; $0,015 / 1M cache hit (su Tinker) [4]
- **Licenza:** Apache 2.0 (accompagnata dalla Model Acceptable Use Policy) [5]

## Panoramica e architettura Mixture-of-Experts con loop

Thinking Machines Lab, società di ricerca sull'intelligenza artificiale con sede a San Francisco, fondata e guidata da Mira Murati, ex chief technology officer di OpenAI, ha rilasciato Inkling 2 Mini il 20 novembre 2026 come modello vision-language open-weight pensato per laptop, workstation desktop e agenti autonomi di programmazione.[1][3] Derivato dalla scala predittiva principale di Thinking Machines e posizionato sotto il più grande Inkling 2 Small, Inkling 2 Mini è distribuito con licenza Apache 2.0 (accompagnata da una Model Acceptable Use Policy) e supporta input multimodali di testo e immagini con una finestra di contesto da 1 milione di token.[1][2][5]

Anziché affidarsi solo a lunghe catene di ragionamento esternalizzate in forma testuale (chain-of-thought, CoT) o a un numero maggiore di parametri, Inkling 2 Mini introduce un'architettura Transformer Mixture-of-Experts (MoE) con loop.[1][2][3] Il decoder di testo dispone di 24 livelli fisici con una dimensione nascosta di 2.304 (la metà dei 4.608 di Inkling 2 Small) e una larghezza intermedia degli esperti di 1.152, instradando ogni token a 8 dei 128 esperti SwiGLU per visita di livello (contro 8 di 384 esperti in Inkling 2 Small).[2] I 24 livelli fisici sono organizzati in quattro blocchi da sei livelli che eseguono 48 visite logiche di livello per token:[1][2]

- **Blocco di preludio (livelli 0-5)**: viene eseguito una sola volta per token per proiettare gli embedding in rappresentazioni interne.[1][2]
- **Blocchi centrali con loop (livelli 6-17)**: i due blocchi centrali da sei livelli eseguono tre passaggi consecutivi per token condividendo gli stessi pesi memorizzati (`6 + 3 * 12 + 6 = 48` applicazioni di livello).[1][2] Negli studi interni di scalabilità su 28 valutazioni, il loop dei 12 livelli centrali ha superato il loop dei 12 livelli finali su 27 compiti, con un guadagno di loss equivalente al calcolo tra 1,51x e 1,91x allo step di addestramento 2.000 (e richiedendo il 140% di calcolo di inferenza in più a un modello di base senza loop per eguagliarne la loss su tracce agentiche da 512K token).[1][3]
- **Blocco finale (livelli 18-23)**: viene eseguito una sola volta per token per decodificare la rappresentazione interna raffinata.[1][2]

Ogni blocco da sei livelli comprende cinque livelli di attenzione a finestra scorrevole (con una finestra locale di 1.024 token) e un livello di attenzione completa con convoluzioni corte dinamiche su chiave e valore, 24 query head, 8 key-value head, logit di posizione relativa appresi, un attention sink appreso e un gate di output.[2] Mentre i tre passaggi attraverso i livelli 6-17 riutilizzano gli stessi pesi, ciascuna delle 48 visite mantiene la propria cache KV e il proprio stato delle convoluzioni corte.[2] Per trasferire informazioni tra le iterazioni, Inkling 2 Mini implementa attention residuals (basate sulla formulazione di Kimi Team del 2026): ogni passaggio attraverso il nucleo con loop parte dall'output del blocco di preludio, mentre i passaggi 2 e 3 prestano anche attenzione a due blocchi residui del passaggio precedente ("messaggi tra passaggi") tramite query apprese e quattro controllori di gating di rango 64 che miscelano il messaggio precedente negli input di query, chiave, valore e MoE.[1][2]

In totale, Inkling 2 Mini contiene 26,4 miliardi di parametri fisici, attiva 3,4 miliardi di parametri unici in un singolo passaggio (3,1 miliardi di pesi unici per token di testo) e applica 5,4 miliardi di attivazioni effettive dei pesi per token tra i tre passaggi di loop.[1][4][5]

## Potatura degli esperti, guarigione tramite distillazione e addestramento nativo NVFP4

Per comprimere un'architettura di ragionamento di livello frontier in un ingombro di memoria di ~20 GB, adatto alla memoria dei laptop di consumo, Thinking Machines ha modificato la propria pipeline di addestramento principale tramite potatura degli esperti (pruning) in fase di mid-training e addestramento nativo a bassa precisione:[1][3]

1. **Potatura di due terzi degli esperti e guarigione tramite distillazione**: partendo da un checkpoint principale più ampio con 384 esperti per livello, Thinking Machines ha potato due terzi degli esperti fino a 128 per livello.[1][2][3] La rete potata è stata poi "guarita" distillando 1 trilione di token da un modello Inkling interno più grande, seguito da fine-tuning supervisionato (SFT) e 2,2 trilioni di token di reinforcement learning (RL).[3] 2. **Precisione nativa NVFP4 e MXFP8**: invece di affidarsi a una quantizzazione post-addestramento che può ridurre l'accuratezza nella programmazione agentica, Thinking Machines ha addestrato e distribuito nativamente i primi 20 livelli fisici in precisione NVFP4 a 4 bit e gli ultimi quattro in MXFP8 a 8 bit.[1][3] Poiché il formato numerico dei pesi distribuiti coincide con quello usato durante l'addestramento, il checkpoint a precisione mista upstream richiede circa 20 GB di memoria senza perdite di qualità dovute alla post-quantizzazione.[3][5] 3. **Sforzo di ragionamento numerico configurabile**: il chat template del modello accetta un parametro `reasoning_effort`, espresso come livello con nome o come float continuo tra `0.0` e `0.99`, inserito nel prompt come messaggio di sistema: `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, valore predefinito), `xhigh` (`0.99`) e `max` (`0.99`).[2] Anche all'impostazione minima il ragionamento interno non viene completamente disattivato.[5]

## Prestazioni nei benchmark ed efficienza energetica

In 48 benchmark standardizzati che confrontano modelli open-weight sotto i 100 miliardi di parametri (tra cui il denso Qwen3.8-27B di Alibaba, Gemma 4 31B di Google DeepMind, Muse Glimmer di Meta e il Nemotron 3.5 Super VL da 124,5 miliardi di NVIDIA), Inkling 2 Mini si è classificato primo in 32 valutazioni.[1][2] Sull'Artificial Analysis Intelligence Index v5.0 (AAv5), Inkling 2 Mini ha ottenuto 20,1, a pari merito con il denso Qwen3.8-27B pur usando circa 5 volte meno parametri attivi, 2,8 volte meno calcolo totale (parametri attivi moltiplicati per i token), 4 volte meno tempo di esecuzione per compito (9,0 minuti contro 38,2 minuti) e un costo per compito 6 volte inferiore ($0,59 contro $3,53), alle tariffe di prima parte dell'API Tinker di Thinking Machines: $0,15/1M di input, $0,50/1M di output e $0,015/1M per i cache hit.[1][3][4]

| Benchmark | Categoria | Inkling 2 Mini (5,4 mld eff. / 26,4 mld) | Qwen3.8-27B (27B denso) | Gemma 4 31B (30,7B denso) | Muse Glimmer (30B denso) | Nemotron 3.5 Super VL (12B / 124,5B) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Intelligenza aggregata | 20,1 (1° a pari merito) | 20,1 (1° a pari merito) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Aggregato enterprise / programmazione | 46,5% | - | - | - | 29,8% |
| DeepSWE v1.1 | Ingegneria del software agentica | 48,2% | 42,2% | 0,3% | 4,4% | 24,7% |
| SWE-bench Pro v2 (Hard) | Ingegneria del software difficile (51 compiti) | 77,9% | 73,8% | 14,2% | 44,3% | 44,1% |
| SWE-bench Verified | Ingegneria del software solo bash | 79,2% | 77,8% | 46,1% | 76,0% | 71,1% |
| FrontierCode v2.0 | Fusione di PR open-source | 15,1% | 14,9% | 0,0% | 1,5% | 6,1% |
| Terminal Bench v4.0 | Esecuzione agentica nel terminale | 5,6% (1° a pari merito) | 5,6% (1° a pari merito) | 0,0% | 0,5% | 0,0% |
| BrowseComp | Navigazione web agentica (con compattazione) | 79,0% | 61,6% | 37,0% | 63,9% | 78,9% |
| DeepSearchQA | Risposta a domande con ricerca approfondita | 85,3% | 79,7% | 61,7% | 74,6% | 77,7% |
| MCP Atlas Public | Uso di strumenti tramite Model Context Protocol | 82,7% | 77,3% | 54,2% | 75,5% | 67,7% |
| OmniDocBench v1.6 | Comprensione visiva di documenti | 92,8% | 91,5% | 82,5% | 90,4% | 77,9% |
| LongBench v2 | Ragionamento su contesto lungo | 66,9% | 52,3% | 52,9% | 33,1% | 62,1% |
| AA-Omniscience v1.1 | Fattualità parametrica / non allucinazione | -8,6 (63,4%) | -6,4 (71,4%) | -48,5 (14,5%) | -32,2 (16,4%) | -2,9 (69,5%) |

Nei test di efficienza energetica condotti dai ricercatori dello Hazy Research Lab e dello Scaling Intelligence Lab della Stanford University con la metodologia Intelligence per Watt su un NVIDIA DGX Spark (128 GB), Inkling 2 Mini (in esecuzione in MXFP8 con sforzo di ragionamento basso) ha raggiunto 0,703 unità di intelligenza per joule, superando Qwen3.6-35B-A3B (0,430 in NVFP4), Gemma-4-26B-A4B (0,159 in NVFP4) e Qwen3.5-27B (0,036 in INT4).[1][3]

Poiché il loop aumenta il calcolo di ragionamento sequenziale per token senza espandere il numero totale di parametri memorizzati, il richiamo fattuale parametrico resta limitato dalla capacità di 26,4 miliardi di pesi totali: su AA-Omniscience v1.1, Inkling 2 Mini ottiene -8,6 con un tasso di non allucinazione del 63,4%, risultando dietro a modelli più densi quando gli strumenti di ricerca sono disabilitati.[1][3] Resta inoltre indietro rispetto a Qwen3.8-27B nei vincoli conversazionali multi-turno (50,0% su MultiChallenge e 33,4% su ComplexConstraints v1.1) e può mostrare cicli di ragionamento ripetitivi durante lunghe sessioni di debugging.[1][5]

## Monitorabilità della catena di ragionamento e ricerca sul loop variabile

Una questione centrale per la sicurezza dell'IA riguardo ai transformer con loop è se eseguire più passaggi ricorrenti internamente, nello spazio latente, riduca la monitorabilità della catena di ragionamento (CoT), consentendo al modello di ragionare senza esternalizzare i propri pensieri in forma testuale.[1][3] Per favorire la ricerca sistematica sulla supervisione, Thinking Machines ha rilasciato un checkpoint di ricerca companion con loop variabile, `thinkingmachines/TML-d24-varloop-research`, addestrato a eseguire tra 1 e 5 passaggi attraverso i 12 livelli centrali (configurabile in fase di inferenza tramite `text_config={"loop_num_passes": N}`), e ha stretto una partnership con il National Deep Inference Fabric (NDIF) e Goodfire per studi di interpretabilità meccanicistica.[1][2][3]

Negli esperimenti di monitorabilità di Thinking Machines sul modello a loop variabile:[1][3]

- **Espansione dell'orizzonte latente senza CoT**: quando al modello era impedito di produrre token visibili della catena di ragionamento, il suo orizzonte temporale effettivo è più che raddoppiato, passando da 16 secondi con 1 passaggio di loop a 37 secondi con 3 passaggi, e la sua accuratezza nei compiti di ragionamento seriale continuava a migliorare fino a 10 passaggi di loop (il doppio della profondità massima vista durante l'addestramento).[1][3]
- **Compressione della CoT contro leggibilità**: all'aumentare della profondità del loop, le trascrizioni visibili della catena di ragionamento del modello si sono accorciate di oltre il 50%, eppure i monitor umani e automatici hanno riscontrato che le tracce di CoT rimanenti restavano leggibili e fedeli.[1][3]
- **Valutazioni di sabotaggio e comportamento scorretto**: aggiungere passaggi di loop ricorrenti non ha prodotto alcun aumento del sabotaggio agentico occulto sul benchmark di controllo LinuxArena.[1][3] Nelle valutazioni interne di sicurezza, Inkling 2 Mini ha registrato tassi più bassi di comportamento scorretto generale (9,8%), occulto (8,3%) e di azioni distruttive (10,2%) rispetto a Gemma 4 31B, Muse Glimmer, Qwen3.8-27B e Nemotron 3.5 Super VL, ottenendo inoltre l'89,5% su FORTRESS (avversariale) e il 97,8% su StrongREJECT.[1]

## Distribuzione locale, requisiti hardware ed ecosistema dei runtime

Inkling 2 Mini è stato lanciato con supporto di inferenza fin dal primo giorno su runtime cloud e locali, tra cui la piattaforma Tinker di Thinking Machines, `transformers` di Hugging Face (`AutoModelForMultimodalLM`), `llama.cpp` e Llama App, LM Studio, Unsloth Desktop, MLX su Apple Silicon, Ollama, EXO e SGLang per GPU da datacenter, oltre a un modello drafter per la speculative decoding, DSpark.[1][2][3][5][6] Thinking Machines ha dimostrato il modello in funzionamento completamente offline in modalità aereo su un MacBook Pro M5 Pro (memoria unificata da 48 GB), dove ha costruito in pochi minuti un simulatore di volo 3D giocabile e, contemporaneamente, ha alimentato 20 abitanti autonomi persistenti basati su IA nella simulazione di città "Thinkyville".[1][3]

| Quantizzazione / formato | Dimensione approssimativa del file | RAM / VRAM minima | Note e compatibilità con i runtime |
| --- | --- | --- | --- |
| Precisione mista upstream (NVFP4 + MXFP8) | ~20,0 GB | 32 GB consigliati | Precisione di addestramento nativa; ideale per Mac con Apple Silicon da 32 GB o più, o VRAM GPU da 32 GB o più |
| GGUF a 8 bit (`UD-Q8_K_XL` / `Q8_0`) | ~24,0 GB | 24 GB | Equivalente senza perdite alla piena precisione per llama.cpp e Unsloth |
| GGUF a 4 bit (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 - 17,6 GB | 17 - 18 GB | Quantizzazione GGUF locale consigliata; richiede circa 18 GB di memoria di sistema |
| GGUF dinamico a 3, 2 o 1 bit | 9,0 - 15,0 GB | 9 - 15 GB | GGUF Unsloth Dynamic 3.0 per laptop di consumo da 16 GB |
| Proiettore visivo (`mmproj-F16.gguf`) | +639 MB | +0,7 GB | Proiettore aggiuntivo richiesto per input multimodali di immagini e documenti in formato GGUF |

Per l'esecuzione GGUF locale in `llama.cpp` o Unsloth, i parametri di campionamento consigliati sono `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` e `min_p = 0.0`, usando una build con supporto per il layout a livelli con loop e per le scale NVFP4 per esperto (come `ggml-org/Inkling-2-Mini-GGUF` o `unsloth/Inkling-2-Mini-GGUF`).[2][6]

## Domande frequenti

### Come funziona l'architettura transformer con loop di Inkling 2 Mini?

Invece di far passare ogni token una sola volta attraverso i suoi 24 livelli fisici, Inkling 2 Mini divide il decoder in quattro blocchi da sei livelli. Il primo blocco (livelli 0-5) viene eseguito una volta, i due blocchi centrali (livelli 6-17) vengono eseguiti tre volte in un loop riutilizzando gli stessi pesi memorizzati, e il blocco finale (livelli 18-23) viene eseguito una volta. I messaggi gated di attention residual trasportano le informazioni intermedie da un'iterazione del loop alla successiva, con 48 applicazioni di livello e 5,4 miliardi di attivazioni effettive dei pesi per token, pur memorizzando solo 24 livelli (26,4 miliardi di parametri totali, 3,4 miliardi di parametri unici attivi). [2]

### Quale hardware serve per eseguire Inkling 2 Mini in locale?

Il checkpoint a precisione mista upstream (addestrato nativamente in NVFP4 a 4 bit e MXFP8 a 8 bit) occupa circa 20 GB, per cui Thinking Machines Lab raccomanda almeno 32 GB di memoria unificata su Mac con Apple Silicon o 32 GB di VRAM GPU. Usando quantizzazioni GGUF a 4 bit (come UD-Q4_K_XL o IQ4_NL, circa 17,5-17,6 GB) in LM Studio, llama.cpp o Unsloth Desktop, il modello può girare su sistemi con da 16 a 18 GB di RAM, mentre il GGUF a 8 bit senza perdite richiede 24 GB. [5]

### Come si confronta Inkling 2 Mini con Qwen3.8-27B?

Nell'Artificial Analysis Intelligence Index v5.0, Inkling 2 Mini pareggia il denso Qwen3.8-27B di Alibaba con un punteggio di 20,1, superandolo però nei benchmark di programmazione agentica e di ricerca, tra cui DeepSWE v1.1 (48,2% contro 42,2%), SWE-bench Verified (79,2% contro 77,8%) e BrowseComp (79,0% contro 61,6%). Poiché Inkling 2 Mini attiva solo 5,4 miliardi di parametri effettivi per token, contro i 27 miliardi del modello denso Qwen, usa circa 2,8 volte meno calcolo, completa i compiti dell'Intelligence Index 4 volte più velocemente (9,0 contro 38,2 minuti) e costa 6 volte meno per compito ($0,59 contro $3,53). Tuttavia, Qwen3.8-27B ottiene punteggi più alti nel richiamo fattuale parametrico senza strumenti (AA-Omniscience) e nelle istruzioni conversazionali con vincoli multipli. [4]

### Che cos'è il modello TML-d24-varloop-research pubblicato insieme a Inkling 2 Mini?

TML-d24-varloop-research è un checkpoint di ricerca open-weight che condivide l'architettura MoE a 24 livelli di Inkling 2 Mini, ma è stato addestrato ad accettare un numero variabile di passaggi (da 1 a 5, e testato fino a 10) attraverso i 12 livelli centrali tramite il parametro di configurazione loop_num_passes. Thinking Machines Lab lo ha rilasciato affinché i ricercatori di sicurezza e interpretabilità possano misurare come il loop latente ricorrente influisca sulla lunghezza della catena di ragionamento, sulla monitorabilità e sulla profondità del ragionamento. [2]

## Frasi citabili

- Thinking Machines Lab ha rilasciato Inkling 2 Mini il 20 novembre 2026 con licenza Apache 2.0, come modello vision-language Mixture-of-Experts con loop da 26,4 miliardi di parametri, con una finestra di contesto da 1 milione di token. [1][2][5]
- I 24 livelli decodificatori fisici di Inkling 2 Mini eseguono 48 visite logiche di livello per token: i livelli 0-5 vengono eseguiti una volta, i livelli 6-17 vengono ripetuti tre volte con pesi condivisi e messaggi di attention residual tra passaggi, e i livelli 18-23 vengono eseguiti una volta. Il risultato è di 3,4 miliardi di parametri unici attivi e 5,4 miliardi di attivazioni effettive dei pesi per token. [1][2][5]
- Il modello è stato compresso potando due terzi degli esperti (da 384 a 128 per livello), distillando 1 trilione di token di guarigione da un modello Inkling più grande, seguito da 2,2 trilioni di token di RL, e addestrando i primi 20 livelli nativamente in NVFP4 e gli ultimi 4 in MXFP8, per un ingombro di circa 20 GB. [1][2][3]
- Nelle valutazioni standardizzate, Inkling 2 Mini guida tutti i modelli open-weight sotto i 100 miliardi di parametri su DeepSWE v1.1 (48,2%), SWE-bench Pro v2 Hard (77,9%), SWE-bench Verified (79,2%), BrowseComp (79,0%), DeepSearchQA (85,3%) e OmniDocBench v1.6 (92,8%), pareggiando Qwen3.8-27B a 20,1 nell'Artificial Analysis Intelligence Index v5.0. [1][3][4]
- Nella valutazione Intelligence per Watt della Stanford University su un NVIDIA DGX Spark, Inkling 2 Mini ha ottenuto 0,703 unità di intelligenza per joule, superando Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) e Qwen3.5-27B (0,036). [1][3]
- Esperimenti sul checkpoint companion a loop variabile (TML-d24-varloop-research) hanno mostrato che passare da 1 a 3 passaggi di loop estende l'orizzonte di ragionamento senza CoT da 16 a 37 secondi, mantenendo la leggibilità della catena di ragionamento e senza alcun aumento del sabotaggio agentico. [1][2][3]

## Cronologia

- 2018: Dehghani et al. pubblicano gli Universal Transformer, stabilendo i concetti fondamentali dei transformer ricorrenti con pesi condivisi, citati da Thinking Machines Lab. [1]
- 2026-11-20: Thinking Machines Lab rilascia Inkling 2 Mini e il checkpoint companion TML-d24-varloop-research con licenza Apache 2.0 e supporto fin dal primo giorno in Transformers, llama.cpp, MLX, SGLang, LM Studio e Unsloth. [1]
- 2026-11-21: Analisi indipendenti sui benchmark confermano Inkling 2 Mini sulla frontiera di Pareto dell'Artificial Analysis Intelligence Index v5.0, con un punteggio di 20,1. [3]

## Fonti

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. pubblicato 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (verificato 2026-11-23; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. pubblicato 2026-11-20. https://huggingface.co/blog/inkling2mini (verificato 2026-11-23; tier 3: official site)
3. Thinking Machines wows with Inkling 2 Mini looped transformer model that runs locally on laptops. VentureBeat. pubblicato 2026-11-21. https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops (verificato 2026-11-23; tier 2: academic or news)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. pubblicato 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (verificato 2026-11-23; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (verificato 2026-11-23; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Inkling 2 Mini." Versione 4b683d23, 2026-11-23. https://mimirwiki.com/it/wiki/inkling-2-mini

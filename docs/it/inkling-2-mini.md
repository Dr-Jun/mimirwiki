---
title: "Inkling 2 Mini"
subtitle: "Modello visivo-linguistico a pesi aperti di Thinking Machines Lab, con architettura a miscela di esperti e strati ricorrenti, progettato per l'inferenza locale su portatili e workstation"
canonical_url: https://mimirwiki.com/it/wiki/inkling-2-mini
language: it
page_class: entity
revision_sha256: 0afb1b80dd70b9bb9970f9e7dcfb3ea058e25d8b5453593effeaae2e96a73a39
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> Pubblicato il 20 novembre 2026 con licenza Apache 2.0, Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) è un modello visivo-linguistico MoE con strati ricorrenti, 26,4 miliardi di parametri totali, 3,4 miliardi di parametri attivi distinti, 5,4 miliardi di attivazioni effettive di pesi per token e un contesto di un milione di token. Addestrato nativamente in NVFP4/MXFP8, occupa circa 20 GB. Ottiene il 48,2% su DeepSWE v1.1 e 20,1 su AAv5. Tra le implementazioni della comunità figurano la configurazione TensorFold v3 di Mia's AI Lab per DGX Spark e una versione quantizzata EXL3 da 10,10 GB a 2,5 bit per peso.

Inkling 2 Mini è un modello visivo-linguistico a pesi aperti pubblicato il 20 novembre 2026 da Thinking Machines Lab, società di ricerca sull'intelligenza artificiale guidata da Mira Murati, già direttrice tecnica di OpenAI. Basato su un Transformer a miscela di esperti (MoE) con 24 strati e 26,4 miliardi di parametri totali, il modello esegue tre volte i 12 strati centrali per ogni token. Si ottengono così 48 applicazioni effettive di strati e 5,4 miliardi di attivazioni effettive di pesi per token a partire da 3,4 miliardi di parametri attivi distinti. Distribuito con licenza Apache 2.0, può essere eseguito in locale con un ingombro di circa 20 GB in precisione mista (NVFP4/MXFP8).

**Noto anche come:** Inkling 2 Mini, Thinking Machines Lab, Transformer con strati ricorrenti, Miscela di esperti, IA a pesi aperti, LLM locale

## Fatti chiave

- **Data di pubblicazione e licenza:** 20 novembre 2026, Apache 2.0 con politica di utilizzo accettabile [1]
- **Architettura:** MoE con 24 strati ricorrenti (48 applicazioni di strati, con instradamento verso 8 esperti SwiGLU su 128) [2]
- **Numero di parametri:** 26,4 miliardi totali, 3,4 miliardi attivi distinti, 5,4 miliardi di attivazioni effettive di pesi per token [1]
- **Precisione nativa e ingombro:** NVFP4 nei primi 20 strati e MXFP8 negli ultimi 4. Checkpoint da circa 20 GB (17,5 GB in GGUF a 4 bit) [3]
- **Principali risultati nei benchmark:** 48,2% su DeepSWE v1.1, 79,2% su SWE-bench Verified, 77,9% su SWE-bench Pro v2 Hard e 20,1 su AAv5 [1]

## Dati essenziali

- **Sviluppatore:** Thinking Machines Lab [1]
- **Data di pubblicazione:** 20 novembre 2026 [1]
- **Identificativo del modello:** thinkingmachines/Inkling-2-Mini [2]
- **Modello di ricerca associato:** thinkingmachines/TML-d24-varloop-research (da 1 a 5 passaggi nel ciclo) [2]
- **Architettura:** Transformer sparso a miscela di esperti con strati ricorrenti (24 strati fisici, 48 logici) [2]
- **Parametri:** 26,4 miliardi totali, 3,4 miliardi attivi distinti, 5,4 miliardi di attivazioni effettive di pesi per token [1]
- **Finestra di contesto:** 1.000.000 di token [5]
- **Modalità:** Testo e immagini in ingresso, testo in uscita [5]
- **Precisione numerica:** NVFP4 nativa (strati 0-19) e MXFP8 nativa (strati 20-23) [1]
- **Requisiti di memoria:** Checkpoint nativo da circa 20 GB (consigliati 32 GB di RAM/VRAM, 17-18 GB per GGUF a 4 bit) [5]
- **Tariffe dell'API ufficiale:** Su Tinker, 0,15 USD per milione di token in ingresso, 0,50 USD per milione in uscita e 0,015 USD per milione servito dalla cache [4]
- **Licenza:** Apache 2.0, accompagnata dalla politica di utilizzo accettabile del modello [5]

## Panoramica e architettura a miscela di esperti con strati ricorrenti

Thinking Machines Lab, società di ricerca sull'intelligenza artificiale con sede a San Francisco, fondata e guidata da Mira Murati, già direttrice tecnica di OpenAI, ha pubblicato Inkling 2 Mini il 20 novembre 2026. È un modello visivo-linguistico a pesi aperti progettato per l'esecuzione locale su portatili e workstation desktop e per l'impiego in agenti autonomi di programmazione.[1][3] Derivato dalla serie principale di modelli di Thinking Machines usata per prevedere gli effetti dell'aumento di scala, Inkling 2 Mini si colloca al di sotto del più grande Inkling 2 Small. È distribuito con licenza Apache 2.0, accompagnata da una politica di utilizzo accettabile del modello, e accetta testo e immagini in una finestra di contesto di un milione di token.[1][2][5]

Inkling 2 Mini adotta un Transformer a miscela di esperti (Mixture-of-Experts, MoE) con strati ricorrenti, così da poter contare su un meccanismo ulteriore rispetto a lunghe catene di pensiero (chain of thought, CoT) esplicitate in forma testuale o all'aumento del numero di parametri.[1][2][3] Il decodificatore di testo memorizza 24 strati fisici con una dimensione nascosta di 2.304, pari alla metà dei 4.608 di Inkling 2 Small, e una dimensione intermedia degli esperti di 1.152. A ogni applicazione di uno strato, ciascun token viene instradato verso 8 dei 128 esperti SwiGLU, a fronte di 8 esperti su 384 in Inkling 2 Small.[2] I 24 strati fisici sono organizzati in quattro blocchi da sei, per un totale di 48 applicazioni logiche di strati per token.[1][2]

- **Blocco iniziale (strati 0-5)**. Viene eseguito una volta per token e proietta gli embedding in rappresentazioni interne.[1][2]
- **Blocchi centrali ricorrenti (strati 6-17)**. I due blocchi centrali da sei strati vengono eseguiti in tre passaggi consecutivi per token, riutilizzando gli stessi pesi memorizzati (`6 + 3 * 12 + 6 = 48` applicazioni di strati).[1][2] Negli studi interni sull'aumento di scala, ripetere i 12 strati centrali ha dato risultati migliori che ripetere gli ultimi 12 in 27 delle 28 valutazioni. Al passo di addestramento 2.000, il vantaggio in termini di perdita equivaleva a un fattore compreso tra 1,51 e 1,91 nel calcolo. Su tracce di attività degli agenti da 512.000 token, il modello di riferimento privo di ricorrenza richiedeva il 140% di calcolo in più in inferenza per ottenere la stessa perdita.[1][3]
- **Blocco finale (strati 18-23)**. Viene eseguito una volta per token per decodificare la rappresentazione interna affinata.[1][2]

Ogni blocco di sei strati comprende cinque strati di attenzione a finestra scorrevole, con una finestra locale di 1.024 token, e uno strato di attenzione completa. Quest'ultimo comprende convoluzioni corte dinamiche per chiavi e valori, 24 teste di query, 8 teste chiave-valore, logit appresi per le posizioni relative, un punto di accumulo dell'attenzione appreso (attention sink) e un meccanismo di controllo dell'uscita (output gate).[2] I tre passaggi attraverso gli strati 6-17 riutilizzano gli stessi pesi, mentre ciascuna delle 48 applicazioni mantiene una cache chiave-valore (KV) e uno stato delle convoluzioni corte distinti.[2] Per trasferire informazioni tra le iterazioni, Inkling 2 Mini usa residui di attenzione basati sulla formulazione proposta nel 2026 dal team di Kimi. Ogni passaggio attraverso i blocchi centrali parte dall'uscita del blocco iniziale. Il secondo e il terzo passaggio usano inoltre l'attenzione su due blocchi residui del passaggio precedente, detti «messaggi tra passaggi», mediante query apprese e quattro meccanismi di controllo di rango 64. Questi integrano il messaggio precedente negli ingressi di query, chiavi, valori e MoE.[1][2]

Complessivamente, Inkling 2 Mini contiene 26,4 miliardi di parametri fisici, attiva 3,4 miliardi di parametri distinti in un singolo passaggio (3,1 miliardi di pesi distinti per token testuale) ed effettua 5,4 miliardi di attivazioni effettive di pesi per token nell'arco dei tre passaggi del ciclo.[1][4][5]

## Potatura degli esperti, recupero mediante distillazione e addestramento nativo in NVFP4

Per ridurre a circa 20 GB l'ingombro in memoria di un'architettura di ragionamento di frontiera e renderla utilizzabile sui portatili di fascia consumer, Thinking Machines ha modificato la propria procedura principale di addestramento, introducendo la potatura degli esperti a metà addestramento e la precisione nativa a basso numero di bit.[1][3]

1. **Potatura di due terzi degli esperti e recupero mediante distillazione**. Partendo da un checkpoint più ampio della serie principale, con 384 esperti per strato, Thinking Machines ne ha rimossi due terzi, riducendoli a 128 per strato.[1][2][3] Le prestazioni della rete potata sono state poi recuperate mediante distillazione su 1.000 miliardi di token da un modello Inkling interno più grande, seguita da una fase di fine-tuning supervisionato (SFT) e da 2.200 miliardi di token di apprendimento per rinforzo (RL).[3] 2. **Precisione nativa NVFP4 e MXFP8**. Per evitare il calo di accuratezza che la quantizzazione successiva all'addestramento può causare nei compiti di programmazione svolti da agenti, Thinking Machines ha addestrato e distribuito nativamente i primi 20 strati fisici in NVFP4 a 4 bit e gli ultimi quattro in MXFP8 a 8 bit.[1][3] I pesi distribuiti mantengono il formato numerico usato in addestramento, per cui il checkpoint ufficiale in precisione mista richiede circa 20 GB di memoria senza le perdite dovute alla quantizzazione post-addestramento.[3][5] 3. **Intensità di ragionamento configurabile numericamente**. Il template della chat accetta il parametro `reasoning_effort` come livello predefinito o come valore continuo in virgola mobile tra `0.0` e `0.99`. Il parametro viene inserito nel prompt come messaggio di sistema. I livelli sono `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, valore predefinito), `xhigh` (`0.99`) e `max` (`0.99`).[2] Una parte del ragionamento interno rimane attiva anche al livello minimo.[5]

## Risultati nei benchmark ed efficienza energetica

Su 48 benchmark standardizzati che confrontavano modelli a pesi aperti con meno di 100 miliardi di parametri, con un insieme di confronto comprendente il modello denso Qwen3.8-27B di Alibaba, Gemma 4 31B di Google DeepMind, Muse Glimmer di Meta e Nemotron 3.5 Super VL di NVIDIA da 124,5 miliardi di parametri, Inkling 2 Mini si è classificato al primo posto in 32 valutazioni.[1][2] Nell'Artificial Analysis Intelligence Index v5.0 (AAv5), Inkling 2 Mini ha ottenuto 20,1, a pari merito con il modello denso Qwen3.8-27B. Ha impiegato circa un quinto dei parametri attivi, circa 1/2,8 del calcolo totale (parametri attivi moltiplicati per il numero di token) e circa un quarto del tempo effettivo per attività (9,0 contro 38,2 minuti). Il costo per attività è stato circa un sesto (0,59 contro 3,53 USD), alle tariffe dell'API ufficiale Tinker di Thinking Machines, pari a 0,15 USD per milione di token in ingresso, 0,50 USD per milione in uscita e 0,015 USD per milione servito dalla cache.[1][3][4]

| Benchmark | Categoria | Inkling 2 Mini (5,4 mld eff. / 26,4 mld) | Qwen3.8-27B (27 mld, denso) | Gemma 4 31B (30,7 mld, denso) | Muse Glimmer (30 mld, denso) | Nemotron 3.5 Super VL (12 mld / 124,5 mld) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Indice aggregato di intelligenza | 20,1 (1º a pari merito) | 20,1 (1º a pari merito) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Indice aggregato per attività aziendali e di programmazione | 46,5% | - | - | - | 29,8% |
| DeepSWE v1.1 | Ingegneria del software con agenti | 48,2% | 42,2% | 0,3% | 4,4% | 24,7% |
| SWE-bench Pro v2 (Hard) | Ingegneria del software avanzata (51 attività) | 77,9% | 73,8% | 14,2% | 44,3% | 44,1% |
| SWE-bench Verified | Ingegneria del software con il solo Bash | 79,2% | 77,8% | 46,1% | 76,0% | 71,1% |
| FrontierCode v2.0 | Integrazione di pull request open source | 15,1% | 14,9% | 0,0% | 1,5% | 6,1% |
| Terminal Bench v4.0 | Esecuzione di attività da terminale tramite agenti | 5,6% (1º a pari merito) | 5,6% (1º a pari merito) | 0,0% | 0,5% | 0,0% |
| BrowseComp | Navigazione web con agenti (con compattazione) | 79,0% | 61,6% | 37,0% | 63,9% | 78,9% |
| DeepSearchQA | Risposte a domande mediante ricerca approfondita | 85,3% | 79,7% | 61,7% | 74,6% | 77,7% |
| MCP Atlas Public | Uso di strumenti tramite Model Context Protocol | 82,7% | 77,3% | 54,2% | 75,5% | 67,7% |
| OmniDocBench v1.6 | Comprensione visiva dei documenti | 92,8% | 91,5% | 82,5% | 90,4% | 77,9% |
| LongBench v2 | Ragionamento su contesti lunghi | 66,9% | 52,3% | 52,9% | 33,1% | 62,1% |
| AA-Omniscience v1.1 | Accuratezza delle conoscenze nei parametri e assenza di allucinazioni | -8,6 (63,4%) | -6,4 (71,4%) | -48,5 (14,5%) | -32,2 (16,4%) | -2,9 (69,5%) |

Nelle prove di efficienza energetica condotte dai ricercatori dell'Hazy Research Lab e dello Scaling Intelligence Lab dell'Università di Stanford, con il metodo Intelligence per Watt su un NVIDIA DGX Spark (128 GB), Inkling 2 Mini ha ottenuto 0,703 unità di intelligenza per joule in precisione MXFP8 e con un livello di ragionamento basso. Ha superato Qwen3.6-35B-A3B (0,430 in NVFP4), Gemma-4-26B-A4B (0,159 in NVFP4) e Qwen3.5-27B (0,036 in INT4).[1][3]

La ricorrenza aumenta il calcolo sequenziale dedicato al ragionamento per token mantenendo invariato il numero complessivo di parametri memorizzati. Il richiamo di informazioni fattuali resta quindi limitato dalla capacità dei 26,4 miliardi di pesi. Su AA-Omniscience v1.1, Inkling 2 Mini ottiene -8,6, con il 63,4% di risposte prive di allucinazioni, e rimane dietro ai modelli più densi quando gli strumenti di ricerca sono disattivati.[1][3] Risulta inoltre inferiore a Qwen3.8-27B nel rispetto dei vincoli nelle conversazioni a più turni (50,0% su MultiChallenge e 33,4% su ComplexConstraints v1.1) e può ripetere gli stessi passaggi di ragionamento durante lunghe sessioni di debug.[1][5]

## Monitorabilità della catena di pensiero e ricerca sui cicli a lunghezza variabile

Una questione centrale per la sicurezza dell'IA nei Transformer con strati ricorrenti è se più passaggi interni nello spazio latente riducano la monitorabilità della catena di pensiero (CoT), consentendo al modello di ragionare senza esplicitare il ragionamento in forma testuale.[1][3] Per consentire studi sistematici sulla supervisione, Thinking Machines ha pubblicato un checkpoint di ricerca associato, `thinkingmachines/TML-d24-varloop-research`, addestrato a eseguire da 1 a 5 passaggi attraverso i 12 strati centrali. Il numero di passaggi è configurabile in inferenza tramite `text_config={"loop_num_passes": N}`. La società ha inoltre avviato una collaborazione con National Deep Inference Fabric (NDIF) e Goodfire per studi di interpretabilità meccanicistica.[1][2][3]

Gli esperimenti di Thinking Machines sulla monitorabilità del modello con numero di passaggi variabile hanno dato i seguenti risultati.[1][3]

- **Estensione dell'orizzonte temporale del ragionamento latente senza CoT visibile**. Quando al modello è stato impedito di produrre token visibili della catena di pensiero, l'orizzonte temporale effettivo delle attività è più che raddoppiato, passando da 16 secondi con un passaggio a 37 secondi con tre. L'accuratezza nelle attività di ragionamento sequenziale ha continuato a migliorare fino a 10 passaggi, il doppio della profondità massima vista durante l'addestramento.[1][3]
- **Compressione e leggibilità della CoT**. All'aumentare del numero di passaggi, le trascrizioni visibili della catena di pensiero si sono accorciate di oltre il 50%. I valutatori umani e automatici hanno riscontrato che le tracce rimanenti conservavano leggibilità e fedeltà.[1][3]
- **Valutazioni del sabotaggio e dei comportamenti scorretti**. L'aggiunta di passaggi ricorrenti non ha prodotto una tendenza all'aumento del sabotaggio occulto da parte degli agenti nel benchmark di controllo LinuxArena.[1][3] Nelle valutazioni interne di sicurezza, Inkling 2 Mini ha registrato tassi di comportamenti scorretti complessivi (9,8%), comportamenti scorretti occulti (8,3%) e azioni distruttive (10,2%) inferiori a quelli di Gemma 4 31B, Muse Glimmer, Qwen3.8-27B e Nemotron 3.5 Super VL. Ha inoltre ottenuto l'89,5% nel benchmark avversariale FORTRESS e il 97,8% su StrongREJECT.[1]

## Esecuzione locale, requisiti hardware e ambienti di inferenza

Fin dal giorno del lancio, Inkling 2 Mini ha supportato l'inferenza in ambienti cloud e locali, tra cui la piattaforma Tinker di Thinking Machines, `transformers` di Hugging Face (`AutoModelForMultimodalLM`), `llama.cpp` e Llama App, LM Studio, Unsloth Desktop, MLX su Apple Silicon, Ollama, EXO e SGLang per GPU da data center. Al lancio era disponibile anche un modello ausiliario DSpark per la decodifica speculativa.[1][2][3][5][6] Thinking Machines ha mostrato il modello in esecuzione interamente offline, in modalità aereo, su un MacBook Pro con chip Apple M5 Pro e 48 GB di memoria unificata. Il modello ha creato in pochi minuti un simulatore di volo 3D giocabile e ha gestito contemporaneamente 20 abitanti virtuali autonomi e persistenti nella simulazione cittadina «Thinkyville».[1][3]

| Quantizzazione o formato | Dimensione approssimativa del file | RAM o VRAM minima | Note e compatibilità |
| --- | --- | --- | --- |
| Checkpoint ufficiale in precisione mista (NVFP4 + MXFP8) | Circa 20,0 GB | 32 GB consigliati | Precisione nativa di addestramento, indicata per Mac con Apple Silicon e almeno 32 GB di memoria o per GPU con almeno 32 GB di VRAM |
| GGUF a 8 bit (`UD-Q8_K_XL` / `Q8_0`) | Circa 24,0 GB | 24 GB | Equivalente senza perdita alla precisione piena per llama.cpp e Unsloth |
| GGUF a 4 bit (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5-17,6 GB | 17-18 GB | Quantizzazione GGUF consigliata per l'esecuzione locale, con circa 18 GB di memoria di sistema |
| GGUF dinamico a 3, 2 o 1 bit | 9,0-15,0 GB | 9-15 GB | File GGUF Dynamic 3.0 di Unsloth per portatili consumer con 16 GB di memoria |
| Proiettore visivo (`mmproj-F16.gguf`) | +639 MB | +0,7 GB | Componente aggiuntivo necessario per ricevere immagini e documenti in ingresso in modalità multimodale con GGUF |

Per l'esecuzione locale in formato GGUF con `llama.cpp` o Unsloth, i parametri di campionamento consigliati sono `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` e `min_p = 0.0`. Occorre una versione che supporti la disposizione degli strati ricorrenti e i fattori di scala NVFP4 specifici per ciascun esperto, come `ggml-org/Inkling-2-Mini-GGUF` o `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Implementazioni di Inkling 2 Mini della comunità: TensorFold v3 per DGX Spark ed EXL3 da 10,10 GB

Dopo la pubblicazione ufficiale di **Inkling 2 Mini**, sviluppatori indipendenti hanno pubblicato configurazioni ottimizzate per l'inferenza locale e checkpoint derivati compressi. Questi esempi illustrano la distinzione tra i pesi ufficiali, le dimensioni dei file su disco, la memoria occupata durante l'esecuzione e la velocità di elaborazione sull'hardware specifico.[7][8][9][11]

- **NVIDIA DGX Spark con il motore Zig di TensorFold (Mia's AI Lab, configurazione v3, 29 novembre 2026)**. La configurazione è destinata a un singolo NVIDIA DGX Spark (GB10, 128 GB di memoria unificata) con il motore Zig/CUDA di TensorFold, 49 patch, cache KV in FP8, elaborazione visiva nativa in CUDA e il modello ausiliario `Inkling-2-Mini-DFlash2` di Inco AI per la decodifica speculativa. Supporta 8 flussi simultanei da 262.144 token.[7][8][10] Nei test di prosa `sparkDash` pubblicati dall'autore della configurazione (temperatura 0,7, ragionamento attivo, `top_k` a 20), la velocità è stata di **72,5 token/s** con un flusso e di **229,9 token/s** complessivi con 8 flussi (30,5 token/s per flusso). L'elaborazione iniziale (prefill) di un prompt da 32.000 token ha raggiunto **5.624,8 token/s** con il checkpoint derivato locale `Inkling-2-Mini-Derisked`. Con le stesse impostazioni, il checkpoint ufficiale standard raggiunge circa **69 token/s** con un flusso.[7][8]
- **Versione derivata con quantizzazione EXL3 da 10,10 GB (`grant-ai/Inkling-2-Mini-EXL3`, aggiornata il 29 novembre 2026)**. La versione comprime gli esperti del modello MoE da 26,4 miliardi di parametri in EXL3 a `2.49 bpw` e include i pesi densi e visivi in Block-FP8 e un modello ausiliario DFlash2 in NVFP4. Il pacchetto completo occupa **10,10 GB (9,41 GiB)**.[9][11] Nei benchmark dell'autore su Apple Silicon **M5 Ultra (64 core)**, con il ragionamento attivo, la decodifica su un singolo flusso ha raggiunto **259,8 token/s** per il codice, **156,5 token/s** per la prosa e **182,7 token/s** sull'insieme delle prove. Con 8 flussi, il dato complessivo è stato di **556,3 token/s**.[9]

La memoria di picco durante l'esecuzione comprende, oltre al checkpoint, le cache KV e le attivazioni, che variano con la lunghezza del contesto e il numero di flussi simultanei.[7][11] Al **30 novembre 2026**, restano da confermare, per queste versioni derivate, le repliche indipendenti e controllate con prompt e hardware identici, le misurazioni del picco di memoria durante l'esecuzione e i confronti della qualità su un'ampia gamma di attività applicative.[8][9]

## Domande frequenti

### Come funziona il Transformer con strati ricorrenti di Inkling 2 Mini?

Il decodificatore di Inkling 2 Mini è suddiviso in quattro blocchi da sei strati. Per ogni token, il primo blocco (strati 0-5) viene eseguito una volta, i due blocchi centrali (strati 6-17) vengono eseguiti tre volte riutilizzando gli stessi pesi e il blocco finale (strati 18-23) viene eseguito una volta. Messaggi residui di attenzione, modulati da meccanismi di controllo, trasferiscono informazioni intermedie da un'iterazione alla successiva. Il modello effettua così 48 applicazioni di strati e 5,4 miliardi di attivazioni effettive di pesi per token, memorizzando 24 strati con 26,4 miliardi di parametri totali e 3,4 miliardi di parametri attivi distinti. [2]

### Quale hardware serve per eseguire Inkling 2 Mini in locale?

Il checkpoint ufficiale in precisione mista, addestrato nativamente in NVFP4 a 4 bit e MXFP8 a 8 bit, occupa circa 20 GB. Thinking Machines Lab consiglia almeno 32 GB di memoria unificata sui Mac con Apple Silicon o 32 GB di VRAM sulla GPU. Con quantizzazioni GGUF a 4 bit come UD-Q4_K_XL o IQ4_NL, che occupano circa 17,5-17,6 GB, il modello può essere eseguito con LM Studio, llama.cpp o Unsloth Desktop su sistemi con 16-18 GB di RAM. Il formato GGUF a 8 bit senza perdita richiede 24 GB. [5]

### Come si confronta Inkling 2 Mini con Qwen3.8-27B?

Nell'Artificial Analysis Intelligence Index v5.0, Inkling 2 Mini ottiene 20,1 a pari merito con il modello denso Qwen3.8-27B di Alibaba. Lo supera nei benchmark di programmazione e ricerca con agenti, tra cui DeepSWE v1.1 (48,2% contro 42,2%), SWE-bench Verified (79,2% contro 77,8%) e BrowseComp (79,0% contro 61,6%). Con 5,4 miliardi di attivazioni effettive di parametri per token, a fronte dei 27 miliardi del modello denso Qwen, Inkling 2 Mini usa circa 1/2,8 del calcolo, completa le attività dell'Intelligence Index in circa un quarto del tempo (9,0 contro 38,2 minuti) e costa circa un sesto per attività (0,59 contro 3,53 USD). Qwen3.8-27B ottiene punteggi migliori nel richiamo di conoscenze fattuali dai parametri senza strumenti esterni (AA-Omniscience) e nel rispetto di istruzioni con più vincoli in chat. [4]

### Che cos'è il modello TML-d24-varloop-research pubblicato insieme a Inkling 2 Mini?

TML-d24-varloop-research è un checkpoint di ricerca a pesi aperti che condivide l'architettura MoE a 24 strati di Inkling 2 Mini. È stato addestrato per eseguire da 1 a 5 passaggi attraverso i 12 strati centrali ed è stato testato fino a 10 passaggi. Il numero di passaggi si imposta con il parametro `loop_num_passes`. Thinking Machines Lab lo ha pubblicato per consentire a chi si occupa di sicurezza e interpretabilità di misurare gli effetti della ricorrenza nello spazio latente sulla lunghezza e sulla monitorabilità della catena di pensiero, oltre che sulla profondità di ragionamento. [2]

### In cosa differiscono la configurazione TensorFold v3 per DGX Spark e la versione EXL3 da 10,10 GB dal checkpoint ufficiale di Inkling 2 Mini?

Il checkpoint ufficiale è distribuito in NVFP4/MXFP8 e occupa circa 20 GB. La configurazione v3 di Mia's AI Lab esegue Inkling 2 Mini su un singolo NVIDIA DGX Spark da 128 GB con il motore Zig di TensorFold e la decodifica speculativa DFlash2. Nei test di prosa ha raggiunto 72,5 token/s su un flusso e 229,9 token/s su 8 flussi. La versione EXL3 di grant-ai comprime il modello e il modello ausiliario di decodifica speculativa in 10,10 GB su disco. Questo dato misura lo spazio occupato dai file, mentre il picco di memoria riguarda l'esecuzione. [7][8][9][11]

## Frasi citabili

- Il 20 novembre 2026, Thinking Machines Lab ha pubblicato Inkling 2 Mini con licenza Apache 2.0. È un modello visivo-linguistico a miscela di esperti con strati ricorrenti, 26,4 miliardi di parametri e una finestra di contesto di un milione di token. [1][2][5]
- I 24 strati fisici del decodificatore di Inkling 2 Mini vengono applicati 48 volte per token. Gli strati 0-5 e 18-23 sono eseguiti una volta ciascuno, mentre gli strati 6-17 vengono eseguiti tre volte con pesi condivisi e messaggi residui di attenzione tra i passaggi. Il modello ha 3,4 miliardi di parametri attivi distinti e 5,4 miliardi di attivazioni effettive di pesi per token. [1][2][5]
- Per comprimere il modello sono stati rimossi due terzi degli esperti, passando da 384 a 128 per strato. Al recupero mediante distillazione su 1.000 miliardi di token da un modello Inkling più grande è seguito l'apprendimento per rinforzo su 2.200 miliardi di token. I primi 20 strati sono stati addestrati nativamente in NVFP4 e gli ultimi 4 in MXFP8, per un ingombro di circa 20 GB. [1][2][3]
- Nelle valutazioni standardizzate, Inkling 2 Mini si è classificato al primo posto tra tutti i modelli a pesi aperti con meno di 100 miliardi di parametri su DeepSWE v1.1 (48,2%), SWE-bench Pro v2 Hard (77,9%), SWE-bench Verified (79,2%), BrowseComp (79,0%), DeepSearchQA (85,3%) e OmniDocBench v1.6 (92,8%). Ha ottenuto 20,1 a pari merito con Qwen3.8-27B nell'Artificial Analysis Intelligence Index v5.0. [1][3][4]
- Nella valutazione Intelligence per Watt dell'Università di Stanford su NVIDIA DGX Spark, Inkling 2 Mini ha ottenuto 0,703 unità di intelligenza per joule, superando Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) e Qwen3.5-27B (0,036). [1][3]
- Negli esperimenti sul checkpoint associato a ciclo variabile TML-d24-varloop-research, aumentare da uno a tre i passaggi nel ciclo ha esteso da 16 a 37 secondi l'orizzonte di ragionamento senza CoT visibile. La catena di pensiero è rimasta leggibile e non è emerso alcun aumento del sabotaggio da parte degli agenti. [1][2][3]
- Le implementazioni della comunità segnalate il 29 novembre 2026 includono la configurazione TensorFold v3 di Mia's AI Lab per DGX Spark e la versione EXL3 di grant-ai da 10,10 GB a 2,5 bit per peso, testata su M5 Ultra. Nei test di prosa, la configurazione TensorFold ha raggiunto 72,5 token/s su un flusso e 229,9 token/s su 8 flussi con un checkpoint Derisked, mentre il checkpoint ufficiale ha raggiunto circa 69 token/s. [7][8][9]

## Cronologia

- 2018: Dehghani e colleghi pubblicano Universal Transformers, che introduce concetti fondamentali per gli strati ricorrenti dei Transformer a pesi condivisi citati da Thinking Machines Lab. [1]
- 2026-11-20: Thinking Machines Lab pubblica Inkling 2 Mini e il checkpoint associato TML-d24-varloop-research con licenza Apache 2.0 e supporto fin dal lancio in Transformers, llama.cpp, MLX, SGLang, LM Studio e Unsloth. [1]
- 2026-11-21: Analisi indipendenti dei benchmark confermano che Inkling 2 Mini si colloca sulla frontiera di Pareto dell'Artificial Analysis Intelligence Index v5.0 con un punteggio di 20,1. [3]
- 2026-11-29: Mia's AI Lab pubblica la configurazione TensorFold v3 per DGX Spark e grant-ai aggiorna la sua versione derivata di Inkling 2 Mini in formato EXL3 da 10,10 GB a 2,5 bit per peso. [8][9]

## Fonti

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. pubblicato 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (verificato 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. pubblicato 2026-11-20. https://huggingface.co/blog/inkling2mini (verificato 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). pubblicato 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (verificato 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. pubblicato 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (verificato 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (verificato 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (verificato 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (verificato 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). pubblicato 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (verificato 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). pubblicato 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (verificato 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (verificato 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (verificato 2026-11-30; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Inkling 2 Mini." Versione 0afb1b80, 2026-11-30. https://mimirwiki.com/it/wiki/inkling-2-mini

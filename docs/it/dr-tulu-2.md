---
title: "DR Tulu 2"
subtitle: "Agente aperto di ricerca approfondita da 4 miliardi di parametri dell'Allen Institute for AI addestrato in ambienti di ricerca simulati"
canonical_url: https://mimirwiki.com/it/wiki/dr-tulu-2
language: it
page_class: entity
revision_sha256: 91778257e41a4a2b141dca83f80c563b20b19ff0236bae5f923ab93628273e5a
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/it/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/it/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/it/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> Annunciato il 1° dicembre 2026, DR Tulu 2 abbina il modello da 4 miliardi di parametri DR-Tulu2-4B (post-addestrato direttamente da Qwen3.5-4B tramite apprendimento per rinforzo senza fine-tuning supervisionato né distillazione) a DR-Anything, un framework separato che costruisce ambienti locali di ricerca simulati. Ai2 ha pubblicato i pesi con licenza Apache 2.0, il codice di addestramento e valutazione su GitHub, un rapporto tecnico e tre dataset di dominio sotto licenza ODC-By (web generale, scienza e finanza). Ai2 ha riportato punteggi allo stato dell'arte tra gli agenti DR aperti confrontati su 9 benchmark su 10 e nessuno scarto osservato tra simulazione e realtà.

DR Tulu 2 (rilasciato come modello DR-Tulu2-4B) è un agente aperto di ricerca approfondita (deep research, DR) sviluppato dall'Allen Institute for AI (Ai2) e da collaboratori accademici per eseguire ricerche su più turni, lettura e sintesi su corpora web e settoriali.

**Noto anche come:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## Fatti chiave

- **Sviluppatore:** Allen Institute for AI (Ai2) e collaboratori universitari [4]
- **Data di rilascio:** 1° dicembre 2026 [1]
- **Modello base e dimensione:** Qwen3.5-4B (4B parametri densi, contesto 128K) [4]
- **Metodo di addestramento:** RL diretto in ambienti simulati tramite DR-Anything [1]
- **Licenza del modello:** Apache 2.0 (dataset rilasciati separatamente in ODC-By) [4]

## Dati essenziali

- **Nome del progetto:** DR Tulu 2 (modello: DR-Tulu2-4B) [1]
- **Framework:** DR-Anything (generatore di ambienti di ricerca simulati) [1]
- **Sviluppatore:** Ai2, UW, Università di Waterloo, CMU [4]
- **Data di rilascio:** 1° dicembre 2026 [1]
- **Modello base:** Qwen3.5-4B [4]
- **Parametri:** 4 miliardi (denso) [4]
- **Rollout di addestramento:** Contesto da 128K token; fino a 150 chiamate a strumenti per rollout [4]
- **Domini rilasciati:** Web generale, letteratura scientifica, documenti finanziari [1]
- **Licenza del modello:** Apache 2.0 [4]
- **Licenza dei dataset:** ODC-By (corpora web, scientifico e finanziario) [5]

## Panoramica di DR Tulu 2 e rilascio di dicembre 2026

DR Tulu 2 è stato rilasciato il 1° dicembre 2026 dall'Allen Institute for AI (Ai2) insieme a ricercatori dell'Università di Washington, dell'Università di Waterloo e della Carnegie Mellon University come secondo di quattro rilasci aperti nell'ambito dell'evento Beyond the Model di Ai2. Il rilascio comprende il modello agente da 4 miliardi di parametri DR-Tulu2-4B, il framework di generazione di ambienti DR-Anything, codice aperto di valutazione e addestramento, un rapporto tecnico e tre ambienti di ricerca di dominio.[1][4]

Ai2 distingue il modello agente dal framework dell'ambiente: DR-Tulu2-4B è il modello che formula iterativamente query di ricerca, apre pagine e sintetizza risposte su più turni, mentre DR-Anything è il framework separato utilizzato per sintetizzare domande di ricerca, verificatori e corpora locali di documenti per l'addestramento.[1][2]

## DR Tulu 2, DR-Anything e apprendimento per rinforzo simulato

L'addestramento di agenti di ricerca approfondita con apprendimento per rinforzo (RL) rispetto ad API commerciali di ricerca web dal vivo è limitato dai costi per query, dai limiti di frequenza e dalla latenza di rete. DR-Anything supera questo collo di bottiglia partendo da una raccolta di documenti e da un piccolo insieme di domande iniziali, sintetizzando domande di ricerca fondate e verificatori di valutazione, ed espandendo un corpus locale interrogabile (servito tramite indici BM25 locali) con pagine web che un agente probabilmente interrogherà.[1][2][3]

DR-Tulu2-4B è post-addestrato con apprendimento per rinforzo applicato direttamente a Qwen3.5-4B, senza fine-tuning supervisionato (SFT) né distillazione da un modello insegnante più grande. Secondo la scheda del modello su Hugging Face, il modello denso da 4B è addestrato con una finestra di contesto da 128K token e fino a 150 chiamate a strumenti per rollout, interagendo con strumenti locali di ricerca e terminale web.[4]

## Benchmark riportati ed efficienza di addestramento di DR Tulu 2

Nel proprio rapporto tecnico e nel post di lancio, Ai2 ha riportato che DR-Tulu2-4B ha raggiunto una precisione allo stato dell'arte tra gli agenti aperti di ricerca approfondita confrontati su 9 benchmark su 10 relativi a ricerca web generale, finanziaria e scientifica. Ai2 ha dichiarato che DR-Tulu2-4B ha superato la baseline aperta più forte valutata (Tongyi DeepResearch con sintetizzatore di pagine) di 9,7 punti in media sui dieci benchmark, e ha superato di oltre 8 punti in media un agente costruito sul ben più grande Nemotron 3 Super 120B-A12B.[1][2]

Nella Figura 4(a) del rapporto tecnico, Ai2 ha confrontato l'addestramento sul web dal vivo con l'addestramento simulato su tre compiti a 200 aggiornamenti di addestramento, riportando una precisione media di 38,2 per l'addestramento simulato contro 35,4 per quello sul web dal vivo, indicando che in tali esperimenti non è stato osservato alcuno scarto tra simulazione e realtà. Gli autori hanno inoltre riportato un tempo di attesa di ricerca per rollout 233 volte più rapido (0,8 secondi contro 186 secondi) e un costo sperimentale di ricerca 260 volte inferiore (17,52 dollari contro 4.548 dollari) spostando la ricerca offline.[2]

## Risorse aperte, licenze e limiti non verificati di DR Tulu 2

Ai2 ha pubblicato i pesi di DR-Tulu2-4B su Hugging Face e le ricette di addestramento Prime-RL, il client di valutazione Verifiers e il generatore locale di indici BM25 su GitHub con licenza Apache 2.0, soggetti alle Linee guida per l'uso responsabile di Ai2 per la ricerca e la didattica. I tre dataset di dominio correlati su Hugging Face (allenai/dr-tulu2-web, allenai/dr-tulu2-science e allenai/dr-tulu2-finance) sono distribuiti separatamente con licenza ODC-By.[3][4][5][6][7]

Al 2 dicembre 2026, tutte le cifre relative a precisione e costi provengono dal rapporto tecnico di Ai2 e dal relativo assetto sperimentale controllato. La replicazione indipendente da parte di terzi, la generalizzazione a lingue diverse dall'inglese o a distribuzioni di documenti non viste e i costi complessivi di erogazione in produzione (distinti dalle tariffe sperimentali delle API di ricerca) restano non verificati.[2]

## Domande frequenti

### Qual è la differenza tra DR Tulu 2 e DR-Anything?

DR Tulu 2 (rilasciato come DR-Tulu2-4B) è il modello di agente di ricerca approfondita da 4 miliardi di parametri che effettua ricerche e sintetizza risposte. DR-Anything è il framework separato creato da Ai2 per generare automaticamente domande di addestramento, verificatori e ambienti locali di ricerca simulati. [1][2]

### Quale modello base e quale metodo di addestramento utilizza DR-Tulu2-4B?

DR-Tulu2-4B è post-addestrato direttamente a partire da Qwen3.5-4B tramite apprendimento per rinforzo in ambienti di ricerca simulati, senza fine-tuning supervisionato (SFT) né distillazione da un modello insegnante. [4]

### Come si è confrontato l'addestramento simulato con quello su ricerca web dal vivo nei test di Ai2?

Nella Figura 4(a) del rapporto tecnico di Ai2 a 200 aggiornamenti su tre compiti, l'addestramento simulato ha raggiunto una precisione media di 38,2 contro 35,4 per l'addestramento sul web dal vivo, riducendo di 233 volte il tempo di attesa della ricerca e portando i costi sperimentali di ricerca da 4.548 dollari a 17,52 dollari. [2]

### Quali licenze si applicano ai pesi, al codice e ai dataset di DR Tulu 2?

I pesi del modello DR-Tulu2-4B e il repository GitHub sono concessi in licenza Apache 2.0, mentre i tre dataset pubblicati su Hugging Face (web, scienza e finanza) adottano la licenza ODC-By. [3][4][5][6][7]

## Frasi citabili

- Ai2 ha rilasciato DR Tulu 2 (DR-Tulu2-4B) e DR-Anything il 1° dicembre 2026, insieme a codice, rapporto tecnico e ambienti web, scienza e finanza. [1][2][3]
- DR-Tulu2-4B è post-addestrato direttamente da Qwen3.5-4B mediante apprendimento per rinforzo senza SFT né distillazione, utilizzando un contesto da 128K e fino a 150 chiamate a strumenti per rollout. [4][1]
- Ai2 ha riportato risultati allo stato dell'arte tra gli agenti aperti di ricerca approfondita confrontati su 9 benchmark su 10 e un guadagno medio di 9,7 punti rispetto a Tongyi DeepResearch. [1][2]
- Nel confronto della Figura 4(a) di Ai2 a 200 aggiornamenti su tre compiti, l'addestramento simulato ha ottenuto 38,2 contro 35,4 per l'addestramento sul web dal vivo, con una ricerca sperimentale 233 volte più rapida e 260 volte meno costosa. [2]
- I pesi di DR-Tulu2-4B e il codice su GitHub sono rilasciati con licenza Apache 2.0, mentre i dataset web, scientifici e finanziari su Hugging Face sono concessi in licenza ODC-By. [4][3][5][6][7]

## Cronologia

- 2026-12-01: L'Allen Institute for AI (Ai2) e collaboratori universitari rilasciano DR Tulu 2 (DR-Tulu2-4B), DR-Anything, rapporto tecnico, codice e pesi Apache 2.0 e tre dataset di ricerca simulata sotto ODC-By. [1][2][3][4]

## Fonti

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). pubblicato 2026-12-01. https://allenai.org/blog/dr-tulu2 (verificato 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). pubblicato 2026-12-01. https://allenai.org/papers/dr-tulu2 (verificato 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). pubblicato 2026-12-01. https://github.com/allenai/dr-tulu2 (verificato 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. pubblicato 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (verificato 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. pubblicato 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (verificato 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. pubblicato 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (verificato 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. pubblicato 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (verificato 2026-12-02; tier 3: official site)

## Cita questa pagina

Mimirwiki. "DR Tulu 2." Versione 91778257, 2026-12-02. https://mimirwiki.com/it/wiki/dr-tulu-2

---
title: "Generazione aumentata dal recupero di informazioni (RAG)"
subtitle: "Architettura di IA che recupera documenti esterni per fondare su di essi le risposte dei modelli linguistici"
canonical_url: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
language: it
page_class: concept
revision_sha256: 9168acf0b449477f9372ca88ca1a4f795a0f1830bb4c92f220605f555e073d8a
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/it/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/it/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/it/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# Generazione aumentata dal recupero di informazioni (RAG)

> La RAG combina il recupero di informazioni da fonti esterne con un modello linguistico generativo per produrre risposte fondate su fonti aggiornate o specialistiche. Introdotta nel maggio 2020 da Lewis et al., che abbinarono il recupero tramite vettori densi (DPR) a un modello sequenza-sequenza preaddestrato, la RAG si è evoluta con l’inserimento dei brani recuperati nel prompt senza ulteriore addestramento, l’autovalutazione di Self-RAG e GraphRAG. Piattaforme di produzione come Azure AI Search e AWS Bedrock valutano separatamente la pertinenza dei risultati del recupero e la fedeltà delle risposte alle fonti.

La generazione aumentata dal recupero di informazioni (Retrieval-Augmented Generation, RAG) è una tecnica che recupera documenti esterni o brani pertinenti a una richiesta e li fornisce come contesto a un modello linguistico durante la generazione del testo.

**Noto anche come:** RAG, Retrieval Augmented Generation

## Fatti chiave

- **Studio fondativo:** Lewis et al., arXiv:2005.11401 (22 maggio 2020) [1]
- **Tecnica di recupero alla base:** Dense Passage Retrieval (DPR, aprile 2020) [2]
- **Meccanismo di base:** Recuperare i brani pertinenti e fornirli al modello generativo [1]
- **Varianti principali:** In-Context RAG, Self-RAG, GraphRAG [4]
- **Piattaforme cloud:** Azure AI Search, Amazon Bedrock Knowledge Bases [7]
- **Principio di valutazione:** Misurare separatamente la qualità del recupero e la fedeltà della risposta alle fonti [5]

## Dati essenziali

- **Categoria:** Elaborazione del linguaggio naturale / architettura di IA [5]
- **Origine:** Lewis et al. (2020) [1]
- **Tipi di memoria:** Parametrica (pesi del modello) e non parametrica (indice) [1]
- **Approccio alla formulazione del prompt:** In-Context RALM (Ram et al., gennaio 2023) [3]
- **Autovalutazione:** Self-RAG (Asai et al., ottobre 2023) [4]
- **Estensione basata su grafi:** GraphRAG (Edge et al., aprile 2024) [6]

## Origini e meccanismo di base

La generazione aumentata dal recupero di informazioni (RAG) è stata formalizzata da Lewis et al. (22 maggio 2020) per affrontare i limiti dei modelli linguistici puramente parametrici, le cui conoscenze fattuali rimangono fissate al momento dell’addestramento e sono difficili da esaminare o aggiornare.[1] La loro formulazione abbinava un modello generativo preaddestrato a un indice non parametrico di vettori densi, costruito mediante Dense Passage Retrieval (DPR), e confrontava il condizionamento a livello di sequenza (RAG-Sequence) con quello a livello di token (RAG-Token).[1][2]

## Evoluzione: In-Context RAG, Self-RAG e GraphRAG

Le ricerche successive hanno esteso la RAG ben oltre il fine-tuning congiunto. Lo studio In-Context Retrieval-Augmented Language Models (Ram et al., gennaio 2023) ha mostrato che inserire i brani recuperati all’inizio del prompt di un modello linguistico con pesi congelati migliora le prestazioni senza riaddestrare il generatore.[3]

Architetture più avanzate hanno introdotto il controllo adattivo e l’uso di corpus strutturati. **Self-RAG** (Asai et al., ottobre 2023) addestra i modelli a decidere dinamicamente quando recuperare informazioni e a valutare criticamente i propri risultati mediante token di riflessione,[4] mentre **GraphRAG** (Edge et al., aprile 2024) ricava grafi di entità e sintesi delle comunità del grafo per rispondere a domande che riguardano l’intero corpus.[6] Una rassegna di Gao et al. (dicembre 2023) distingue tre fasi: RAG di base (Naive RAG), avanzata (Advanced RAG) e modulare (Modular RAG).[5]

## Indici di ricerca e basi di conoscenza in produzione

Nelle implementazioni aziendali documentate da Microsoft Learn (Azure AI Search) e Amazon Web Services (Amazon Bedrock Knowledge Bases), le pipeline RAG acquisiscono i documenti in un indice consultabile o in una base di conoscenza. Per ogni richiesta dell’utente recuperano i brani meglio classificati e li inseriscono nel prompt del modello linguistico, che li usa per elaborare una risposta fondata sulle fonti e corredata di citazioni.[7][8]

## Perché il recupero e la generazione si valutano separatamente

Un sistema RAG può fallire in due fasi distinte. Il componente di recupero può tralasciare documenti pertinenti o aggiornati, oppure il generatore può ignorare o travisare le informazioni recuperate (allucinazione).[5][7] Per questo, i metodi di valutazione distinguono le metriche di recupero (pertinenza, richiamo e aggiornamento delle fonti) da quelle di generazione (fedeltà al contesto recuperato e correttezza della risposta).[5]

I valori di accuratezza riportati in studi diversi sono direttamente confrontabili solo a parità di set di dati e configurazione di valutazione. Negli ambienti di produzione occorre inoltre verificare separatamente che i controlli di accesso ai documenti siano applicati e misurare la latenza di aggiornamento dell’indice.[5][7][8]

## Domande frequenti

### Che cosa recupera la RAG e come influisce sulla risposta del modello?

Il componente di recupero cerca in un indice esterno o in una base di conoscenza i brani pertinenti alla richiesta dell’utente e li inserisce nel contesto del modello linguistico, che genera una risposta fondata su quelle fonti. [1][7][8]

### Perché nella RAG si valutano separatamente la qualità del recupero e l’accuratezza della risposta?

L’errore può dipendere dal mancato recupero dei documenti pertinenti o aggiornati, oppure da un’allucinazione del modello linguistico anche in presenza del contesto corretto. [5][7]

### In che cosa differiscono In-Context RAG, Self-RAG e GraphRAG?

In-Context RAG inserisce il testo recuperato direttamente nei prompt senza riaddestramento, Self-RAG permette al modello di decidere quando recuperare informazioni e di valutare criticamente il proprio output, mentre GraphRAG costruisce grafi di entità per elaborare sintesi sull’intero corpus. [3][4][6]

### Si possono confrontare direttamente i punteggi dei benchmark RAG di studi diversi?

No. I valori di accuratezza dipendono dal corpus utilizzato, dal componente di recupero, dal generatore e dal protocollo di valutazione. Nei sistemi in produzione occorre verificare anche i permessi di accesso e il grado di aggiornamento dell’indice. [5][7]

## Frasi citabili

- Lewis et al. (22 maggio 2020) hanno introdotto la RAG abbinando un modello generativo preaddestrato a un indice di vettori densi (DPR) e confrontando il condizionamento sui documenti a livello di sequenza e di token. [1][2]
- Le ricerche successive sulla RAG hanno introdotto l’inserimento dei brani recuperati nel prompt senza ulteriore addestramento (2023), il recupero adattivo e l’autovalutazione in Self-RAG (2023) e la sintesi basata sui grafi del corpus in GraphRAG (2024). [3][4][6]
- Piattaforme cloud come Azure AI Search e Amazon Bedrock Knowledge Bases implementano la RAG indicizzando i dati aziendali e inserendo i brani recuperati nei prompt dei modelli linguistici di grandi dimensioni (LLM). [7][8]
- La valutazione della RAG distingue la qualità del recupero (pertinenza e aggiornamento delle fonti) dalla fedeltà della generazione (corrispondenza della risposta alle informazioni recuperate). [5][7]

## Cronologia

- 2020-04-10: Karpukhin et al. presentano Dense Passage Retrieval (DPR, arXiv:2004.04906). [2]
- 2020-05-22: Lewis et al. introducono la generazione aumentata dal recupero di informazioni (RAG, arXiv:2005.11401). [1]
- 2023-01-31: Ram et al. pubblicano In-Context Retrieval-Augmented Language Models (arXiv:2302.00083). [3]
- 2023-10-17: Asai et al. introducono Self-RAG, con recupero adattivo e autovalutazione (arXiv:2310.11511). [4]
- 2024-04-24: Edge et al. pubblicano GraphRAG per produrre, a partire da grafi ricavati dai documenti, sintesi mirate alla domanda (arXiv:2404.16130). [6]

## Fonti

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. pubblicato 2020-05-22. https://arxiv.org/abs/2005.11401 (verificato 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. pubblicato 2020-04-10. https://arxiv.org/abs/2004.04906 (verificato 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. pubblicato 2023-01-31. https://arxiv.org/abs/2302.00083 (verificato 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. pubblicato 2023-10-17. https://arxiv.org/abs/2310.11511 (verificato 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. pubblicato 2023-12-18. https://arxiv.org/abs/2312.10997 (verificato 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. pubblicato 2024-04-24. https://arxiv.org/abs/2404.16130 (verificato 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. pubblicato 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (verificato 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). pubblicato 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (verificato 2026-12-04; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Generazione aumentata dal recupero di informazioni (RAG)." Versione 9168acf0, 2026-12-04. https://mimirwiki.com/it/wiki/retrieval-augmented-generation

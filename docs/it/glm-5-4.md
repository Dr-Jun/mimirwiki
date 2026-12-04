---
title: "GLM-5.4"
subtitle: "Modello linguistico multimodale per la programmazione e il ragionamento, sviluppato da Z.ai con architettura Loop Transformer"
canonical_url: https://mimirwiki.com/it/wiki/glm-5-4
language: it
page_class: entity
revision_sha256: 10cc6a70cebfe7a6e0d71465fab8f53bc4538cb134be100f2a117d2f7fae137c
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/glm-5-4.md
  txt: https://mimirwiki.com/it/wiki/glm-5-4.txt
  json: https://mimirwiki.com/it/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/it/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> GLM-5.4 è il modello linguistico multimodale di punta di Z.ai per lo sviluppo software, il ragionamento e le attività svolte da agenti. L'architettura Loop Transformer riutilizza 28 strati di GLM-5 in due iterazioni. Il modello supporta una finestra di contesto di 1 milione di token, fino a 128.000 token in uscita e l'elaborazione nativa degli input visivi. Al 3 dicembre 2026 è disponibile tramite l'API di Z.ai, ZCode, AutoClaw, Vercel AI Gateway e Mistral Cloud.

GLM-5.4 è il modello linguistico multimodale di punta sviluppato da Z.ai per la programmazione, il ragionamento e i flussi di lavoro basati su agenti. È il primo modello della famiglia GLM con architettura Loop Transformer. Secondo la documentazione di Z.ai per gli sviluppatori, GLM-5.4 riutilizza 28 strati del modello di base GLM-5 in due iterazioni per ogni passaggio in avanti, supporta una finestra di contesto di 1 milione di token e genera fino a 128.000 token in uscita. Accetta in ingresso testo, immagini, video e file. All'inizio di dicembre 2026, GLM-5.4 è stato reso disponibile tramite l'API di Z.ai, ZCode e AutoClaw, oltre che su piattaforme di terze parti tra cui Vercel AI Gateway e Mistral Cloud.

**Noto anche come:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## Fatti chiave

- **Sviluppatore:** Z.ai [1]
- **Architettura:** Loop Transformer (28 strati riutilizzati in 2 iterazioni) [1]
- **Finestra di contesto:** 1 milione di token (fino a 128.000 in uscita) (al 2026-12-03) [1]
- **Tariffe su Vercel AI Gateway:** Da 1,40 USD per milione di token in ingresso e da 4,40 USD per milione di token in uscita (al 2026-12-03) [4]

## Dati essenziali

- **Sviluppatore:** Z.ai [1]
- **Codice del modello:** glm-5.4 [1]
- **Architettura:** Loop Transformer [1]
- **Modalità di ingresso:** Testo, immagini, video e file [1]
- **Modalità di uscita:** Testo [1]
- **Lunghezza del contesto:** 1 milione di token (al 2026-12-03) [1]
- **Numero massimo di token in uscita:** 128.000 token (al 2026-12-03) [1]
- **Disponibilità sulle piattaforme partner:** Vercel AI Gateway, Mistral Cloud (al 2026-12-03) [2]

## Architettura Loop Transformer e specifiche di GLM-5.4

GLM-5.4 è il primo modello di Z.ai basato su un'architettura Loop Transformer. L'architettura riutilizza 28 strati del modello di base GLM-5 in due iterazioni durante ogni passaggio in avanti, aumentando la profondità del ragionamento senza aggiungere parametri.[1][3] Secondo la documentazione di Z.ai, l'uso congiunto del riutilizzo iterativo degli strati, di una cache chiave-valore (KV) ottimizzata e dell'attenzione sparsa mantiene sotto controllo i costi di distribuzione del modello con un contesto di 1 milione di token e un massimo di 128.000 token in uscita.[1]

Nell'API di Z.ai, dove è identificato dal codice `glm-5.4`, il modello supporta la modalità di ragionamento, lo streaming dei messaggi, la chiamata di funzioni, la memorizzazione del contesto in cache e la generazione di output strutturato, per esempio in formato JSON.[1] Z.ai riferisce che parte del ragionamento passa dai token espliciti in uscita all'elaborazione implicita resa possibile dalle iterazioni. L'azienda indica una velocità di generazione in streaming fino a 200 token al secondo nelle fasce di minor traffico e compresa tra 70 e 80 token al secondo nei momenti di picco.[1][3]

## Input multimodali e programmazione generalizzata in GLM-5.4

In AutoClaw, il predecessore GLM-5.3 elaborava solo testo. GLM-5.4 integra il supporto nativo per gli input visivi e accetta testo, video e file. Lo stesso modello può quindi leggere schermate, grafici o prototipi grafici e usarli per successive attività di analisi o generazione di codice.[1][6] Tramite la Chat Completion API, gli sviluppatori possono fornire immagini in blocchi di contenuto `image_url`, specificando un URL o un URL di dati con codifica Base64.[1]

Z.ai presenta GLM-5.4 come l'inizio della programmazione generalizzata, in cui la generazione di codice si estende oltre l'ingegneria del software tradizionale e comprende la creazione e la modifica di video, lo sviluppo di giochi, la creazione di scene 3D e la progettazione meccanica di tipo CAD.[1][3] Per l'API, Z.ai raccomanda le seguenti impostazioni: `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` e `thinking.clear_thinking: false`.[1]

## Disponibilità tramite GLM Coding Plan, ZCode e AutoClaw

Z.ai ha reso disponibile GLM-5.4 tramite la propria Model API e gli abbonamenti GLM Coding Plan (piani Personal e Team). Per gli utenti dei piani con quota settimanale, la quota disponibile per GLM-5.4 è pari a 1,5 volte quella di GLM-5.3.[1] Il 1º dicembre 2026 Z.ai ha pubblicato ZCode v4.1.2, introducendo la possibilità di usare GLM-5.4 come agente principale e di selezionare automaticamente GLM-5.3-Flash per i sottoagenti integrati impostati su Default.[5]

Il 3 dicembre 2026 il team di AutoClaw ha annunciato la disponibilità di GLM-5.4 in AutoClaw. Ha evidenziato la capacità del modello di elaborare direttamente schermate di pagine web o di rapporti, caricare tutti i documenti di un progetto nella finestra di contesto da 1 milione di token senza doverli riassumere in gruppi e verificare in modo iterativo i propri risultati.[6]

## Disponibilità presso terze parti e aspetti ancora da confermare

Fornitori terzi di servizi cloud e gateway hanno annunciato l'accesso a GLM-5.4 all'inizio di dicembre 2026.[2][3] Il 1º dicembre 2026 Vercel ha aggiunto GLM-5.4 a Vercel AI Gateway con supporto per l'instradamento senza conservazione dei dati (Zero Data Retention, ZDR). Al 3 dicembre 2026, la pagina del modello su Vercel AI Gateway indica tariffe a partire da 1,40 USD per milione di token in ingresso e da 4,40 USD per milione di token in uscita.[3][4]

Il 2 dicembre 2026 Mistral ha annunciato che GLM-5.4 era disponibile fin dal lancio su Mistral Cloud, su infrastruttura europea, per i clienti che sviluppano agenti di programmazione e carichi di lavoro di IA sovrana. Mistral ha precisato che Mistral Cloud offre tramite un'unica API i propri modelli e una selezione di modelli di terze parti con pesi aperti.[2] Al 3 dicembre 2026, la documentazione primaria consultata non conferma le date ufficiali di rilascio pubblico né le condizioni di licenza dei pesi scaricabili di GLM-5.4, né la riproduzione indipendente dei risultati dei benchmark da parte di terzi.[1][2]

## Domande frequenti

### Che cos'è l'architettura Loop Transformer usata in GLM-5.4?

Secondo la documentazione di Z.ai, il Loop Transformer di GLM-5.4 riutilizza 28 strati del modello di base GLM-5 in due iterazioni per ogni passaggio in avanti, aumentando la profondità del ragionamento senza incrementare il numero di parametri. [1][3]

### Quali sono la finestra di contesto e le modalità di ingresso e uscita di GLM-5.4?

GLM-5.4 supporta una finestra di contesto di 1 milione di token e genera fino a 128.000 token in uscita. Accetta testo, immagini, video e file in ingresso e produce testo in uscita. [1]

### Dove possono accedere a GLM-5.4 gli sviluppatori al 3 dicembre 2026?

Gli sviluppatori possono accedere a GLM-5.4 tramite la Model API di Z.ai, GLM Coding Plan, ZCode e AutoClaw, nonché tramite piattaforme di terze parti tra cui Vercel AI Gateway (da 1,40 USD per milione di token in ingresso e da 4,40 USD per milione di token in uscita) e Mistral Cloud. [1][2][4][5][6]

### Al 3 dicembre 2026, i pesi di GLM-5.4 sono disponibili per il download pubblico?

Mistral Cloud dichiara che il suo catalogo comprende modelli Mistral e una selezione di modelli di terze parti con pesi aperti. Al 3 dicembre 2026, la documentazione di Z.ai consultata non specifica le date ufficiali di rilascio né le condizioni di distribuzione dei file scaricabili contenenti i pesi di GLM-5.4. [1][2]

## Frasi citabili

- GLM-5.4 è il primo modello di punta di Z.ai basato su un'architettura Loop Transformer, che riutilizza 28 strati del modello di base GLM-5 in due iterazioni. [1]
- GLM-5.4 supporta una finestra di contesto di 1 milione di token e fino a 128.000 token in uscita. Accetta testo, immagini, video e file in ingresso. [1]
- Il 1º dicembre 2026 Vercel ha aggiunto GLM-5.4 a Vercel AI Gateway con supporto per Zero Data Retention. Al 3 dicembre 2026, le tariffe indicate partono da 1,40 USD per milione di token in ingresso e da 4,40 USD per milione di token in uscita. [3][4]
- Il 2 dicembre 2026 Mistral ha annunciato la disponibilità di GLM-5.4 fin dal lancio su Mistral Cloud, su infrastruttura europea. [2]
- ZCode v4.1.2, pubblicato il 1º dicembre 2026, abbina GLM-5.4 come agente principale a GLM-5.3-Flash per i sottoagenti integrati impostati su Default. [5]
- Il 3 dicembre 2026 il team di AutoClaw ha annunciato la disponibilità di GLM-5.4 in AutoClaw come primo modello di punta della piattaforma con supporto nativo per gli input visivi. [6]

## Cronologia

- 2026-12-01: Vercel annuncia la disponibilità di GLM-5.4 su Vercel AI Gateway con Zero Data Retention. Z.ai pubblica ZCode v4.1.2, che integra GLM-5.4. [3][5]
- 2026-12-02: Mistral annuncia la disponibilità di GLM-5.4 fin dal lancio su Mistral Cloud, su infrastruttura europea. [2]
- 2026-12-03: Il team di AutoClaw annuncia il lancio di GLM-5.4 in AutoClaw, con supporto nativo per gli input visivi e una finestra di contesto di 1 milione di token. [6]

## Fonti

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (verificato 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. pubblicato 2026-12-02. https://mistral.ai/news/glm-5-4/ (verificato 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. pubblicato 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (verificato 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (verificato 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. pubblicato 2026-12-01. https://zcode.z.ai/en/changelog (verificato 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). pubblicato 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (verificato 2026-12-03; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GLM-5.4." Versione 10cc6a70, 2026-12-03. https://mimirwiki.com/it/wiki/glm-5-4

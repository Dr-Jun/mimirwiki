---
title: "Cerebras Systems"
subtitle: "Azienda statunitense di hardware per l'intelligenza artificiale che sviluppa processori su scala di wafer e sistemi di inferenza"
canonical_url: https://mimirwiki.com/it/wiki/cerebras-systems
language: it
page_class: entity
revision_sha256: e3dc0e7750302c69c419ee51df632635582e3f87352eb54f2956ac7ec8fde4dc
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/it/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/it/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/it/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems (NASDAQ: CBRS) è un'azienda di semiconduttori e sistemi per l'IA con sede a Sunnyvale, in California, nota per i processori Wafer-Scale Engine e i sistemi CS-3. Il 1° dicembre 2026 Cerebras e NVIDIA hanno annunciato una collaborazione pluriennale che, tramite NVIDIA Dynamo, abbina i rack NVIDIA GB300 NVL72 per l'elaborazione dei prompt ai sistemi Cerebras CS-3 per la generazione dei token.

Cerebras Systems (NASDAQ: CBRS) è un'azienda statunitense di hardware per l'intelligenza artificiale con sede a Sunnyvale, in California. Progetta chip per l'IA su scala di wafer, denominati Wafer-Scale Engine (WSE), e sistemi di calcolo su scala di rack. I suoi sistemi sono progettati per l'addestramento di reti neurali e l'inferenza a bassa latenza, anche in configurazioni di inferenza disaggregata che separano l'elaborazione del prompt dalla generazione dei token. Il 1° dicembre 2026 Cerebras Systems e NVIDIA hanno annunciato una collaborazione pluriennale che abbina il calcolo accelerato e il software Dynamo di NVIDIA ai sistemi Cerebras per l'inferenza di agenti di IA.

**Noto anche come:** Cerebras, CBRS

## Fatti chiave

- **Sede centrale:** Sunnyvale, California, Stati Uniti [5]
- **Simbolo di borsa:** NASDAQ: CBRS (al 2026-12-01) [1]
- **Processore principale:** Wafer-Scale Engine (WSE-3) (al 2026-12-03) [6]
- **Collaborazione con NVIDIA:** Annunciata il 1° dicembre 2026 (al 2026-12-01) [1]

## Dati essenziali

- **Nome dell'azienda:** Cerebras Systems [1]
- **Simbolo di borsa:** NASDAQ: CBRS (al 2026-12-01) [1]
- **Sede centrale:** 1237 E. Arques Ave, Sunnyvale, CA [5]
- **Cofondatore e direttore tecnico (CTO):** Sean Lie (al 2026-12-01) [1]
- **Sistema attuale:** CS-3 (WSE-3) (al 2026-12-03) [6]
- **Sistemi previsti per il 2027:** CS-4 e CS-5 (al 2026-12-01) [1]
- **Componenti del cluster:** CS-X, MemoryX, SwarmX [6]
- **Principale software della collaborazione:** NVIDIA Dynamo (inferenza disaggregata) (al 2026-12-01) [1]

## Architettura su scala di wafer e progettazione dei cluster di Cerebras Systems

Cerebras Systems realizza cluster di calcolo per l'IA basati sui propri processori Wafer-Scale Engine (WSE), alloggiati in nodi della serie CS montati su rack.[6] Nella documentazione per sviluppatori, Cerebras indica che il sistema CS-3 integra il processore WSE-3, introduce una nuova architettura del set di istruzioni, amplia la larghezza delle operazioni SIMD (Single Instruction, Multiple Data) e, rispetto al sistema CS-2, aumenta del 20% il numero di core e del 30% la larghezza di banda in ingresso e in uscita.[6]

Un cluster su scala di wafer di Cerebras combina nodi di calcolo della serie CS, tecnologia MemoryX per la memorizzazione e la trasmissione in streaming dei pesi del modello, tecnologia SwarmX per l'interconnessione di più nodi CS, server per la preelaborazione dei dati in ingresso e server di gestione.[6] L'architettura è progettata per estendere l'addestramento e l'inferenza delle reti neurali a un gran numero di core senza ricorrere al partizionamento della memoria tipico dei sistemi distribuiti basati su GPU.[6]

## L'approccio di Cerebras Systems all'inferenza disaggregata

In un articolo tecnico pubblicato sul proprio blog il 17 novembre 2026, Cerebras Systems ha presentato l'inferenza disaggregata, che distribuisce le due fasi dell'inferenza dei modelli di IA su tipi di hardware diversi.[4] Durante una richiesta di inferenza, l'elaborazione del prompt (prefill) acquisisce i dati in ingresso e produce uno stato intermedio del modello, mentre la generazione della risposta (decode) produce in sequenza i token in uscita.[4]

Secondo Cerebras Systems, abbinare le GPU per il prefill ai sistemi Cerebras per il decode consente agli operatori di aumentare il numero di token elaborati per unità di tempo e per megawatt nei centri dati con limiti di potenza, mantenendo le velocità di generazione dei sistemi Cerebras.[4] Cerebras ha dichiarato che la configurazione disaggregata in produzione su Cerebras Inference Cloud ha fornito un numero di token per megawatt cinque volte superiore a parità di velocità di generazione, precisando che gli incrementi di velocità osservati variano in base al carico di lavoro, alla configurazione, alla data e ai modelli sottoposti a test.[4][5]

## Collaborazione pluriennale tra Cerebras Systems e NVIDIA

Il 1° dicembre 2026 Cerebras Systems e NVIDIA hanno annunciato congiuntamente una collaborazione strategica pluriennale per accelerare l'inferenza degli agenti di IA mediante un'architettura disaggregata.[1][2] Anche il vicepresidente di NVIDIA Ian Buck ha illustrato la collaborazione durante la sua presentazione al GTC di Washington, D.C., il 1° dicembre 2026, spiegando che il software NVIDIA Dynamo ripartisce il lavoro di inferenza tra i sistemi NVIDIA e Cerebras.[3]

Nella configurazione iniziale annunciata dalle due aziende, i sistemi NVIDIA GB300 NVL72 su scala di rack elaborano i prompt (prefill) e i sistemi Cerebras CS-3 generano i token (decode). NVIDIA Dynamo coordina entrambe le fasi e trasferisce lo stato chiave-valore (KV) tra i nodi di un cluster interconnesso.[1][2] Sean Lie, cofondatore e direttore tecnico di Cerebras, ha affermato che i modelli di ragionamento generano più token e che gli agenti mantengono contesti più ampi da un passaggio all'altro. Secondo Lie, queste caratteristiche rendono le configurazioni disaggregate con hardware eterogeneo adatte ai servizi basati su agenti di IA.[1]

## Piani di Cerebras Systems per il 2027 e stato delle installazioni

Il 1° dicembre 2026 Cerebras Systems e NVIDIA hanno dichiarato che la soluzione congiunta di inferenza disaggregata sarà disponibile su Cerebras Cloud nel corso del 2026 e che le installazioni nei centri dati dei clienti sono iniziate.[1][2] I piani per il 2027 prevedono l'abbinamento dei sistemi NVIDIA Vera Rubin NVL72 ai futuri sistemi Cerebras CS-4 e CS-5. Le due aziende stanno inoltre valutando NVIDIA NVLink Fusion e l'architettura aperta su scala di rack NVIDIA MGX.[1][2]

Al 3 dicembre 2026, nei loro annunci pubblici Cerebras Systems e NVIDIA non avevano ancora comunicato le date precise delle installazioni presso i clienti, i prezzi, il grado di adozione da parte dei clienti o i risultati di benchmark indipendenti condotti da terzi sulla configurazione che abbina GB300 NVL72 e CS-3.[1][2][5]

## Domande frequenti

### Che cosa produce Cerebras Systems?

Cerebras Systems produce processori per l'IA su scala di wafer denominati Wafer-Scale Engine (WSE), sistemi di calcolo completi come il CS-3 e le tecnologie MemoryX e SwarmX per l'infrastruttura dei cluster impiegati nell'addestramento e nell'inferenza dei modelli di IA. [6]

### In che cosa consiste l'inferenza disaggregata nella collaborazione tra Cerebras e NVIDIA?

L'inferenza disaggregata suddivide una richiesta a un modello di IA in due fasi eseguite su hardware diverso. I sistemi NVIDIA GB300 NVL72 elaborano il prompt in ingresso (prefill) e i sistemi Cerebras CS-3 generano i token in uscita (decode). Il software NVIDIA Dynamo coordina le due fasi. [1][4]

### Che cosa prevedono i piani di Cerebras e NVIDIA per il 2027?

I piani per il 2027 prevedono l'abbinamento dei sistemi NVIDIA Vera Rubin NVL72 ai sistemi Cerebras CS-4 e CS-5, oltre alla valutazione di NVIDIA NVLink Fusion e dell'architettura aperta su scala di rack NVIDIA MGX. [1][2]

### La soluzione congiunta di Cerebras e NVIDIA è già stata installata?

Il 1° dicembre 2026 le due aziende hanno annunciato che le installazioni nei centri dati dei clienti sono iniziate e che la soluzione sarà disponibile su Cerebras Cloud nel corso del 2026. Le date precise delle installazioni e i prezzi non sono stati comunicati. [1][2]

## Frasi citabili

- Cerebras Systems (NASDAQ: CBRS) ha sede al 1237 E. Arques Ave di Sunnyvale, in California. [1][5]
- Il sistema Cerebras CS-3 utilizza il processore WSE-3 e, rispetto al CS-2, offre il 20% di core in più e il 30% di larghezza di banda in più in ingresso e in uscita. [6]
- Il 17 novembre 2026 Cerebras ha dichiarato che la propria configurazione di inferenza disaggregata in produzione ha fornito un numero di token per megawatt cinque volte superiore. [4]
- Il 1° dicembre 2026 Cerebras Systems e NVIDIA hanno annunciato una collaborazione pluriennale che, tramite NVIDIA Dynamo, abbina i sistemi NVIDIA GB300 NVL72 per il prefill ai sistemi Cerebras CS-3 per il decode. [1][2]
- I piani di Cerebras e NVIDIA per il 2027 includono i sistemi NVIDIA Vera Rubin NVL72 insieme ai sistemi Cerebras CS-4 e CS-5. [1][2]

## Cronologia

- 2026-11-17: Cerebras pubblica sul proprio blog un articolo sull'inferenza disaggregata che descrive come, in produzione, le GPU eseguono il prefill e i sistemi Cerebras eseguono il decode. [4]
- 2026-12-01: Cerebras Systems e NVIDIA annunciano una collaborazione pluriennale sull'inferenza disaggregata per agenti di IA che impiega GB300 NVL72, CS-3 e NVIDIA Dynamo. [1][2][3]

## Fonti

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. pubblicato 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (verificato 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. pubblicato 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (verificato 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. pubblicato 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (verificato 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. pubblicato 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (verificato 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (verificato 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (verificato 2026-12-03; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Cerebras Systems." Versione e3dc0e77, 2026-12-03. https://mimirwiki.com/it/wiki/cerebras-systems

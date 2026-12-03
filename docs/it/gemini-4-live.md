---
title: "Gemini 4 Live"
subtitle: "Modello di intelligenza artificiale vocale e multimodale in tempo reale di Google DeepMind"
canonical_url: https://mimirwiki.com/it/wiki/gemini-4-live
language: it
page_class: entity
revision_sha256: ce784856849f9151dd9c424ef5b9063162d4d9e35ba7d9d352b22a0111a02650
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/it/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/it/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/it/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> Gemini 4 Live è il modello di IA conversazionale vocale e multimodale in tempo reale di Google DeepMind, rilasciato il 2 dicembre 2026 insieme al modello distinto Gemini 4 Live Translate. Google indica un tempo di 0,39 secondi prima dell'inizio dell'audio, livelli di ragionamento configurabili, analisi video proattiva e oltre 2.000 voci preimpostate. La distribuzione interessa Google AI Studio, l'API Gemini Live, l'app Gemini, Search Live e Antigravity.

Gemini 4 Live è un modello di intelligenza artificiale conversazionale vocale e multimodale in tempo reale, annunciato da Google e Google DeepMind il 2 dicembre 2026 come parte della famiglia Gemini 4 Audio. Presentato insieme a Gemini 4 Live Translate, un modello distinto per la traduzione da parlato a parlato, Gemini 4 Live elabora flussi di audio, immagini, video e testo per fornire risposte vocali a bassa latenza. Secondo Google, Gemini 4 Live riduce a 0,39 secondi il tempo di attesa prima dell'inizio dell'audio, con una velocità oltre tre volte superiore a quella di Gemini 3.8 Live, e introduce livelli di ragionamento configurabili, video proattivo e più di 2.000 voci preimpostate per gli sviluppatori. Entrambi i modelli incorporano una filigrana impercettibile SynthID nell'audio generato e sono in fase di distribuzione nei prodotti per il pubblico e nelle API in anteprima per gli sviluppatori.

**Noto anche come:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## Fatti chiave

- **Data dell'annuncio:** 2026-12-02 [1]
- **Tempo prima dell'inizio dell'audio:** 0,39 secondi (benchmark di Google) (al 2026-12-03) [1]
- **Finestra di contesto:** Fino a 128.000 token in ingresso e 64.000 in uscita (al 2026-12-03) [2]
- **Punteggio Tau Voice v2:** 79,6% con il livello di ragionamento alto (rispetto al 65,1% precedente) (al 2026-12-03) [1]
- **Voci preimpostate per gli sviluppatori:** Oltre 2.000 voci (al 2026-12-03) [1]

## Dati essenziali

- **Sviluppatore:** Google DeepMind [2]
- **Famiglia di modelli:** Gemini 4 Audio (Live e Live Translate) [2]
- **Modelli di base:** Gemini 3 Pro con estensioni di Gemini 4 Hydrogen [2]
- **Modalità di ingresso in tempo reale:** Audio, immagini, video e testo [2]
- **Modalità di uscita:** Audio e testo (audio con filigrana SynthID) (al 2026-12-03) [1]
- **Trasporto dell'API:** WebSocket con stato (WSS), audio PCM a 16 kHz in ingresso e 24 kHz in uscita [3]
- **Data limite delle conoscenze:** Gennaio 2025 [2]
- **Modello associato:** Gemini 4 Live Translate (oltre 70 lingue, solo audio in ingresso) [2]
- **Distribuzione:** App Gemini, Search Live, Antigravity, AI Studio e API Gemini Live (al 2026-12-03) [2]

## Gemini 4 Live: panoramica e architettura del modello

Gemini 4 Live è il modello per conversazioni audio in tempo reale di Google DeepMind nella gamma [Google Gemini](https://mimirwiki.com/it/wiki/google-gemini). La scheda del modello **Gemini 4 Audio** comprende sia Gemini 4 Live sia il modello di traduzione associato, Gemini 4 Live Translate.[1][2] Annunciato il 2 dicembre 2026, Gemini 4 Live succede a Gemini 3.8 Live, mentre Gemini 4 Live Translate succede a Gemini 3.5 Live Translate.[1]

Secondo la scheda di Google DeepMind, i modelli Gemini 4 Audio si basano principalmente su Gemini 3 Pro, con funzionalità aggiuntive di Gemini 4 Hydrogen, e hanno una data limite delle conoscenze fissata a gennaio 2025.[2] Gemini 4 Live accetta audio, immagini, video e testo in una finestra di contesto fino a 128.000 token e genera audio e testo fino a 64.000 token in uscita.[2] Nell'API Gemini Live, le sessioni usano una connessione WebSocket con stato (`WSS`) che accetta audio PCM grezzo a 16 bit in formato little-endian a 16 kHz, fotogrammi JPEG fino a uno al secondo e testo. La connessione restituisce audio PCM grezzo a 16 bit in formato little-endian a 24 kHz.[3]

## Latenza, ragionamento, voci e video proattivo in Gemini 4 Live

Gemini 4 Live è progettato per ridurre il ritardo iniziale delle risposte nelle conversazioni vocali. Nell'annuncio del 2 dicembre 2026, Google ha dichiarato che Gemini 4 Live riduce a 0,39 secondi il tempo prima dell'inizio dell'audio, rispetto a oltre un secondo con Gemini 3.8 Live.[1] Il valore di 0,39 secondi misura il ritardo che precede l'inizio del parlato nella valutazione di Google. La misura esclude il tempo necessario per completare la risposta e non costituisce una garanzia di latenza da un estremo all'altro su qualsiasi rete o dispositivo.[1][5]

Gli sviluppatori possono configurare il livello di ragionamento di Gemini 4 Live per mantenere rapide le risposte negli scambi semplici e usare un ragionamento più approfondito per le richieste che richiedono più passaggi.[1][7] Quando occorre chiamare strumenti in background, il modello può dare subito un riscontro all'interlocutore e proseguire la conversazione mentre completa in parallelo l'esecuzione degli strumenti.[1] Con il livello di ragionamento alto, Google ha riportato un punteggio del 79,6% nel benchmark Tau Voice v2, rispetto al 65,1% di Gemini 3.8 Live.[1]

Per personalizzare la voce, Google ha aggiunto oltre 2.000 voci espressive preimpostate per Gemini 4 Live e Gemini 4 Live Translate in Google AI Studio e nell'API Gemini Live. Nell'app Gemini ha inoltre aggiunto voci con accenti locali per Stati Uniti, Regno Unito, India, Indonesia, Corea del Sud e Brasile.[1][7] La replica personalizzata della voce con Gemini 4 Live è disponibile per i progetti di livello 3 dell'API Gemini, con verifica del consenso verbale e misure di sicurezza.[1]

Gemini 4 Live introduce anche il **video proattivo**, attivabile tramite un'opzione in Google AI Studio e disponibile in anteprima nell'API Gemini Live.[1] Il video proattivo permette a un agente di monitorare in diretta il flusso di una videocamera o di uno schermo e di parlare quando rileva un cambiamento visivo rilevante, senza attendere una richiesta dell'utente.[1][7] Google ha citato Aira, un servizio di assistenza visiva che sta sperimentando un prototipo di video proattivo per descrivere l'ambiente circostante e gli oggetti che entrano nell'inquadratura a persone cieche o ipovedenti.[1][7] Nei benchmark sul video proattivo valutati da Google DeepMind (OmniInteract e i sottoinsiemi WEB ed EGO, che rappresentano l'82,7% dei turni di ProactiveVideoQA), Google ha riportato punteggi tra i migliori dei sistemi in grado di elaborare flussi in tempo reale.[1][5]

## Confronto tra Gemini 4 Live e Gemini 4 Live Translate

Gemini 4 Live e Gemini 4 Live Translate condividono l'infrastruttura dell'API Gemini Live e la scheda del modello Gemini 4 Audio e svolgono funzioni distinte.[2][4] La documentazione per gli sviluppatori definisce un Live Agent basato su `gemini-4-live` come un assistente multimodale che interagisce a turni, gestisce gli interventi dell'utente mentre l'assistente parla e supporta le chiamate a funzioni e la Ricerca Google. Il modello `gemini-4-live-translate` opera come interprete a flusso continuo, accetta esclusivamente audio e non supporta le chiamate a strumenti.[4]

| Caratteristica | Gemini 4 Live (`gemini-4-live`) | Gemini 4 Live Translate (`gemini-4-live-translate`) |
| --- | --- | --- |
| Funzione principale | Assistente conversazionale multimodale | Interprete da parlato a parlato in tempo reale |
| Modalità di interazione | A turni, con possibilità di intervenire mentre l'assistente parla e di interromperlo | Flusso continuo senza attendere il proprio turno |
| Modalità di ingresso | Audio, immagini, video e testo (fino a 128.000 token) | Solo audio (fino a 128.000 token) |
| Uso degli strumenti | Chiamate a funzioni, Ricerca Google e istruzioni di sistema | Solo traduzione (istruzioni di sistema, senza strumenti) |
| Lingue supportate | 70 lingue | Oltre 70 lingue |

Google ha dichiarato che Gemini 4 Live Translate riduce l'attesa iniziale per la traduzione (Start Offset) da oltre tre secondi a meno di due e aggiunge la riduzione automatica dell'eco per la riproduzione tramite altoparlanti e dispositivi indossabili.[1][7] Nel rapporto di valutazione di Google DeepMind, basato su 1.500 segmenti di parlato e 12 coppie di lingue tratti da FLORAS, ACL 60/60 e MCIF, Gemini 4 Live Translate è stato confrontato con Gemini 3.5 Live Translate, OpenAI GPT Realtime Translate, OpenAI GPT Live 1 e Qwen 3.8 LiveTranslate secondo AutoMQM, UTMOSv2, WavLM Similarity and Consistency, Start Offset e S2S ASR-StreamYAAL.[6]

## Distribuzione, sicurezza e disponibilità di Gemini 4 Live

La distribuzione di Gemini 4 Live è iniziata il 2 dicembre 2026 nei prodotti per il pubblico e nei canali di anteprima per gli sviluppatori. Il rilascio nei prodotti segue un percorso distinto da quello delle anteprime delle API.[1][2] Al 3 dicembre 2026, Gemini 4 Live è disponibile nell'app Gemini e in [Google Antigravity](https://mimirwiki.com/it/wiki/google-antigravity-cli) (app desktop e modalità vocale dell'interfaccia a riga di comando). È in fase di distribuzione in Search Live, con risposte visive sullo schermo in tempo reale, ed è disponibile in anteprima in Google AI Studio e nell'API Gemini Live.[1][2] Gemini 4 Live Translate è in fase di distribuzione nell'app Google Traduttore per Android e iOS, in Google Meet per gli abbonati idonei a Google AI, in Google AI Studio e nell'API Gemini Live.[1][2] Entrambi i modelli sono previsti sugli occhiali intelligenti di Google, il cui lancio è fissato al 10 dicembre 2026 (inizialmente negli Stati Uniti e in Corea del Sud per Live Translate). È prevista anche la loro integrazione via API in Gemini per le aziende.[1][7] Le integrazioni per la telefonia in tempo reale e lo streaming includono LiveKit, Agora e Stream.[1][3]

Tutto l'audio prodotto da Gemini 4 Live e Gemini 4 Live Translate contiene una filigrana impercettibile SynthID che consente di rilevare il parlato generato dall'IA.[1][7] La valutazione di Gemini 4 Audio condotta nell'ambito del Frontier Safety Framework di Google DeepMind si è basata sulle valutazioni di Gemini 3.7 Flash e Gemini 4 Hydrogen. Nessuno dei due ha raggiunto i livelli di capacità monitorati o critici (Tracked or Critical Capability Levels, T/CCL). Google ha concluso che è improbabile che Gemini 4 Audio raggiunga uno di questi livelli.[2] Al 3 dicembre 2026 restano da confermare le date di disponibilità generale dell'API e delle offerte aziendali, l'accuratezza di ciascuna lingua in condizioni d'uso reali e le misurazioni indipendenti della latenza effettuate da terzi.[1][2]

## Domande frequenti

### Qual è la differenza tra Gemini 4 Live e Gemini 4 Live Translate?

Gemini 4 Live è un assistente conversazionale multimodale che interagisce a turni, accetta audio, video, immagini e testo e supporta le chiamate a strumenti. Gemini 4 Live Translate è un interprete distinto che traduce da parlato a parlato in flusso continuo in oltre 70 lingue, riceve solo audio e non effettua chiamate a strumenti. [2][4]

### Che cosa misura il dato di latenza di 0,39 secondi indicato da Google per Gemini 4 Live?

Il valore di 0,39 secondi indicato da Google misura il tempo di attesa prima che il modello inizi a parlare nel benchmark di confronto con Gemini 3.8 Live. La misura esclude il tempo necessario per completare la risposta e non garantisce la stessa latenza su tutte le reti e tutti i dispositivi. [1][5]

### Che cos'è il video proattivo in Gemini 4 Live?

Il video proattivo è una funzione per gli sviluppatori, attivabile tramite un'opzione in Google AI Studio e disponibile in anteprima nell'API Gemini Live. Permette a Gemini 4 Live di monitorare il flusso in diretta di una videocamera o di uno schermo e di parlare quando rileva cambiamenti visivi rilevanti, senza attendere una richiesta. [1][7]

### Dove possono accedere a Gemini 4 Live gli sviluppatori e gli utenti a dicembre 2026?

Gemini 4 Live è disponibile nell'app Gemini e in Antigravity, è in fase di distribuzione in Search Live ed è accessibile in anteprima tramite Google AI Studio e l'API Gemini Live. Google ha annunciato il futuro accesso via API in Gemini per le aziende e il supporto sugli occhiali intelligenti, il cui lancio è previsto per il 10 dicembre 2026. [1][2]

### L'audio generato da Gemini 4 Live contiene una filigrana?

Sì. Secondo Google, ogni flusso audio generato da Gemini 4 Live e Gemini 4 Live Translate contiene una filigrana impercettibile SynthID che consente di rilevare il parlato generato dall'IA. [1][7]

## Frasi citabili

- Google e Google DeepMind hanno annunciato Gemini 4 Live e Gemini 4 Live Translate il 2 dicembre 2026, riunendoli nella scheda del modello Gemini 4 Audio. [1][2]
- Secondo Google, Gemini 4 Live riduce a 0,39 secondi il tempo prima dell'inizio dell'audio, con una velocità oltre tre volte superiore a quella di Gemini 3.8 Live. [1]
- Gemini 4 Live accetta audio, immagini, video e testo con una finestra di contesto fino a 128.000 token e genera fino a 64.000 token in uscita. La data limite delle sue conoscenze è gennaio 2025. [2]
- Con il livello di ragionamento alto, Google ha riportato per Gemini 4 Live un punteggio del 79,6% nel benchmark Tau Voice v2, rispetto al 65,1% di Gemini 3.8 Live. [1]
- Gemini 4 Live Translate elabora flussi continui di solo audio in oltre 70 lingue e, secondo Google, riduce l'attesa iniziale per la traduzione da oltre tre secondi a meno di due. [1][4]
- Ogni flusso audio generato da Gemini 4 Live e Gemini 4 Live Translate contiene una filigrana impercettibile SynthID. [1][7]

## Cronologia

- 2025-01: Data limite delle conoscenze indicata nella scheda del modello Gemini 4 Audio. [2]
- 2026-12-02: Google e Google DeepMind annunciano Gemini 4 Live e Gemini 4 Live Translate, pubblicano la scheda del modello Gemini 4 Audio e i rapporti di valutazione e avviano la distribuzione nei prodotti e nelle anteprime delle API. [1][2][5][6]
- 2026-12-10: Data prevista per il lancio degli occhiali intelligenti di Google con Gemini 4 Live e Gemini 4 Live Translate integrati. [1][7]

## Fonti

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. pubblicato 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (verificato 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. pubblicato 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (verificato 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (verificato 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (verificato 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. pubblicato 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (verificato 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. pubblicato 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (verificato 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. pubblicato 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (verificato 2026-12-03; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Gemini 4 Live." Versione ce784856, 2026-12-03. https://mimirwiki.com/it/wiki/gemini-4-live

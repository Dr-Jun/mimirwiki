---
title: "DeepL Aure v2"
subtitle: "Modello end-to-end di traduzione da parlato a parlato in tempo reale, alla base di DeepL Voice in sei lingue al lancio"
canonical_url: https://mimirwiki.com/it/wiki/deepl-aure-v2
language: it
page_class: entity
revision_sha256: ac61b08f01faece023dc76737852e4a6b95294013a4d3e14623464b8895d4c65
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/it/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/it/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/it/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> Aure v2 sostituisce le tre fasi tradizionali di trascrizione, traduzione testuale e sintesi vocale con un unico modello di traduzione diretta da parlato a parlato, addestrato mediante apprendimento per rinforzo a decidere quando il contesto è sufficiente per iniziare a parlare. Lanciato il 26 novembre 2026 per inglese, tedesco, francese, spagnolo, giapponese e coreano, si attiva automaticamente in DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations e nell'API di DeepL Voice.

DeepL Aure v2 è un modello end-to-end di traduzione da parlato a parlato in tempo reale, presentato da DeepL il 26 novembre 2026 al suo Unmute Summit di Tokyo per i prodotti DeepL Voice e la relativa API.

**Noto anche come:** Aure v2, DeepL Voice Aure v2

## Fatti chiave

- **Data di lancio:** 26 novembre 2026 (Unmute Summit, Tokyo) (al 2026-11-30) [1]
- **Lingue al lancio (Aure v2):** 6 lingue: inglese, tedesco, francese, spagnolo, giapponese e coreano (sia in ingresso sia in uscita) (al 2026-11-30) [1]
- **Architettura:** Modello end-to-end da parlato a parlato in un'unica fase, perfezionato mediante apprendimento per rinforzo (al 2026-11-30) [1]
- **Ritardo nel benchmark interno:** Ritardo mediano inferiore del 50% rispetto ad Aure (3,3 s di ritardo mediano per parola nel test DeepL di novembre 2026) (al 2026-11-30) [3]

## Dati essenziali

- **Sviluppatore:** DeepL SE (fondata nel 2017, con Jarek Kutylowski come CEO e Sebastian Enderlein come CTO) [1]
- **Data di lancio:** 26 novembre 2026 (dopo il lancio di Aure v1 l'11 novembre 2026) [1]
- **Tipo di modello:** Modello end-to-end di traduzione da parlato a parlato in tempo reale [1]
- **Lingue supportate da Aure v2:** Inglese, tedesco, francese, spagnolo, giapponese e coreano (è necessario selezionare esplicitamente la lingua di ingresso) [3]
- **Prodotti supportati:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations, API di DeepL Voice [1]
- **Sicurezza per le aziende:** ISO 27001, SOC 2 Type II e GDPR. I dati delle sessioni sono elaborati temporaneamente in memoria e non sono usati per addestrare i modelli. [1]

## Architettura end-to-end di DeepL Aure v2 e ottimizzazione dei tempi di risposta

DeepL ha presentato **DeepL Aure v2** il **26 novembre 2026** alla prima edizione del suo Unmute Summit di Tokyo, come evoluzione del modello vocale **Aure**, presentato l'**11 novembre 2026** [1][2]. La versione di Aure dell'11 novembre si concentrava sull'adattamento continuo del parlato tradotto al tono, alle emozioni, all'enfasi e al ritmo di chi parla, anziché basarsi su un campione vocale fisso. Aure v2 sostituisce invece la tradizionale cascata in tre fasi (trascrizione del parlato, traduzione del testo e sintesi vocale) con un'unica **architettura end-to-end da parlato a parlato** [1][2].

La traduzione simultanea richiede di stabilire quando si dispone di un contesto grammaticale sufficiente, soprattutto nelle lingue in cui il verbo può trovarsi alla fine della frase, come il tedesco e il giapponese. DeepL ha quindi addestrato Aure v2 mediante **apprendimento per rinforzo**, premiando le traduzioni che coniugano accuratezza e rapidità di avvio [1]. Secondo DeepL, questo approccio consente ad Aure v2 di preservare l'identità vocale e l'espressività, riducendo al contempo del **50%** il ritardo mediano di traduzione rispetto ad Aure [1][3].

## Lingue di DeepL Aure v2 al lancio e copertura complessiva di DeepL Voice

DeepL distingue tra le lingue supportate da **Aure v2**, da **Aure (v1)** e dalla piattaforma **DeepL Voice** nel suo complesso [3][4]: - **Aure v2 (6 lingue al lancio)**. Supporta **inglese, tedesco, francese, spagnolo, giapponese e coreano** [1][3]. Sia la lingua parlata in ingresso sia quella della traduzione ascoltata devono rientrare tra queste sei. La lingua di ingresso deve essere selezionata esplicitamente, poiché Aure v2 non supporta ancora il rilevamento automatico della lingua [3]. - **Aure (v1, 8 lingue in uscita)**. Traduce da qualsiasi lingua parlata supportata da DeepL Voice verso inglese, tedesco, spagnolo, francese, italiano, giapponese, portoghese e coreano [2][3]. - **Piattaforma DeepL Voice nel suo complesso**. Offre traduzione da voce a voce in 30 lingue e sottotitoli in tempo reale in oltre 40 lingue su Microsoft Teams, Zoom Meetings, Google Meet, nelle applicazioni per conversazioni in presenza su iOS, Android e web e tramite l'**API di DeepL Voice** basata su WebSocket, che supporta lo streaming in JSON o MessagePack, i termini pronunciati e i glossari in tempo reale. Per le coppie di lingue non supportate vengono usati automaticamente i modelli vocali DeepL precedenti [3][4][5][6].

Per le coppie di lingue supportate, Aure v2 si attiva automaticamente in DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations e nell'API di DeepL Voice, senza configurazione aggiuntiva [1][3].

## Benchmark interni, tutela della riservatezza e utilizzo di DeepL Aure v2

In uno **studio interno di DeepL** condotto nel novembre 2026 su **registrazioni di un minuto di parlato reale per 10 coppie di lingue**, con trascrizioni convalidate da persone e test eseguiti tramite **API pubbliche senza la latenza aggiuntiva delle applicazioni**, DeepL ha riferito che Aure v2 ha ridotto del **50%** il ritardo mediano di traduzione rispetto ad Aure. La metà delle parole tradotte era udibile entro **3,3 secondi**, con un aumento del ritardo di **0,1 secondi** nell'arco di un minuto di parlato continuo. Secondo lo studio, Aure v2 ha inoltre superato sei sistemi concorrenti valutati con la metrica interna TQE e ha commesso il **32% di errori in meno nella traduzione tra inglese e giapponese** rispetto a Google Gemini 3.5 Live Translate [1][3]. DeepL precisa che i risultati possono variare nelle conversazioni dal vivo [1][3].

DeepL ha riferito che nel terzo trimestre del 2026 l'utilizzo complessivo di DeepL Voice è cresciuto di **oltre 8 volte su base annua**. I minuti di riunione tradotti sono aumentati di circa 7 volte, con un aumento di oltre 7 volte in Giappone e di 5 volte in Corea del Sud [1]. Per quanto riguarda la riservatezza dei dati aziendali, DeepL dichiara che i dati vocali, le trascrizioni e le traduzioni sono elaborati temporaneamente in memoria, eliminati al termine delle sessioni in base alle impostazioni di conservazione, crittografati durante la trasmissione e non utilizzati per addestrare i modelli DeepL. DeepL è in possesso delle certificazioni **ISO 27001** e **SOC 2 Type II** [1][3][4].

## Ambito della valutazione di DeepL Aure v2 e dettagli non confermati

Tutti i confronti attualmente disponibili sulla latenza e sul tasso di errore di Aure v2 provengono dal benchmark interno di DeepL del novembre 2026, eseguito tramite API pubbliche su registrazioni di un minuto, senza includere la latenza aggiuntiva delle applicazioni utilizzate dagli utenti finali [1][3]. Al **30 novembre 2026** non risultano pubblicate misurazioni indipendenti di latenza e accuratezza per le conversazioni in coreano in tempo reale, dati completi sulla latenza aggiuntiva introdotta dalle applicazioni per riunioni lungo l'intero flusso, né date precise per l'introduzione di altre lingue in Aure v2 o del rilevamento automatico della lingua [1][3].

## Domande frequenti

### Quali lingue supporta DeepL Aure v2 al lancio?

Al lancio del 26 novembre 2026, DeepL Aure v2 supporta sei lingue: inglese, tedesco, francese, spagnolo, giapponese e coreano. Sia la lingua parlata in ingresso sia quella della traduzione in uscita devono rientrare tra queste sei. La lingua di ingresso deve essere selezionata esplicitamente. [1][3]

### Come si confrontano le lingue di DeepL Aure v2 con quelle supportate da DeepL Voice nel suo complesso?

Nel complesso, DeepL Voice offre traduzione da voce a voce in 30 lingue e sottotitoli in tempo reale in oltre 40 lingue. Aure v2 è disponibile per sei lingue. Per le altre coppie linguistiche vengono usati automaticamente Aure, che supporta otto lingue in uscita, o modelli vocali DeepL precedenti. [3][4]

### Quali prodotti includono DeepL Aure v2?

DeepL Aure v2 si attiva automaticamente, senza configurazione aggiuntiva, in DeepL Voice for Online Meetings (Microsoft Teams, Zoom e Google Meet), DeepL Voice for In-Person Conversations (iOS, Android e web) e nell'API di DeepL Voice basata su WebSocket. [1][4][5][6]

### DeepL conserva i profili vocali degli utenti o usa l'audio delle riunioni per l'addestramento?

No. DeepL dichiara che Aure e Aure v2 riproducono dinamicamente in memoria le caratteristiche vocali di chi parla durante la sessione, senza salvare un profilo vocale permanente, che i dati delle sessioni vengono eliminati al termine delle chiamate e che l'audio e le trascrizioni dei clienti aziendali non sono usati per addestrare i modelli. [1][3][4]

## Frasi citabili

- DeepL ha lanciato Aure v2 il 26 novembre 2026 al suo Unmute Summit di Tokyo come modello end-to-end di traduzione diretta da parlato a parlato, addestrato mediante apprendimento per rinforzo. [1]
- Al lancio DeepL Aure v2 supporta sei lingue (inglese, tedesco, francese, spagnolo, giapponese e coreano) sia in ingresso sia in uscita e richiede la selezione esplicita della lingua di ingresso. [1][3]
- Nel benchmark interno di DeepL del novembre 2026, condotto tramite API su registrazioni di un minuto per 10 coppie di lingue, Aure v2 ha ridotto del 50% il ritardo mediano di traduzione rispetto ad Aure, portandolo a 3,3 secondi, e ha commesso il 32% di errori in meno nella traduzione tra inglese e giapponese rispetto a Google Gemini 3.5 Live Translate. [1][3]
- Aure v2 si attiva automaticamente per le lingue supportate in DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations e nell'API di DeepL Voice basata su WebSocket. [1][6]

## Cronologia

- 2026-11-11: DeepL presenta Aure, un modello di intelligenza artificiale per la traduzione vocale che preserva l'espressività e supporta inizialmente otto lingue in uscita, tra cui il coreano. [2]
- 2026-11-26: DeepL lancia Aure v2 al suo Unmute Summit di Tokyo, con un'architettura end-to-end di traduzione da parlato a parlato in sei lingue. [1]

## Fonti

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. pubblicato 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (verificato 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. pubblicato 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (verificato 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (verificato 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (verificato 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (verificato 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (verificato 2026-11-30; tier 3: official site)

## Cita questa pagina

Mimirwiki. "DeepL Aure v2." Versione ac61b08f, 2026-11-30. https://mimirwiki.com/it/wiki/deepl-aure-v2

---
title: "Grok"
subtitle: "Famiglia di modelli di intelligenza artificiale generativa, API per sviluppatori e suite di applicazioni agentiche sviluppata da xAI (SpaceX Super Intelligence LLC)"
canonical_url: https://mimirwiki.com/it/wiki/grok
language: it
page_class: entity
revision_sha256: 083a0616583e8a36a931123b950478bfd54595af4d964d4a06fa78f9c991a98c
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/grok.md
  txt: https://mimirwiki.com/it/wiki/grok.txt
  json: https://mimirwiki.com/it/wiki/grok.json
  jsonld: https://mimirwiki.com/it/wiki/grok.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok
  ko: https://mimirwiki.com/ko/wiki/grok
  ja: https://mimirwiki.com/ja/wiki/grok
  zh: https://mimirwiki.com/zh/wiki/grok
  es: https://mimirwiki.com/es/wiki/grok
  de: https://mimirwiki.com/de/wiki/grok
  fr: https://mimirwiki.com/fr/wiki/grok
  pt: https://mimirwiki.com/pt/wiki/grok
  ru: https://mimirwiki.com/ru/wiki/grok
  hi: https://mimirwiki.com/hi/wiki/grok
  ar: https://mimirwiki.com/ar/wiki/grok
---

# Grok

> Sviluppata da xAI (SpaceX Super Intelligence LLC), la famiglia Grok comprende il rilascio open-weight Grok-1, un modello Mixture-of-Experts da 314 miliardi di parametri con licenza Apache 2.0, Grok-2 (2024) e, alla fine del 2026, il modello di punta Grok 4.7 (`grok-4.7`). Grok 4.7 dispone di una finestra di contesto da 500.000 token, di una data di cutoff delle conoscenze di maggio 2026, di ragionamento configurabile con contenuto cifrato e di un prezzo API di $2.00 per milione di token di input e $6.00 per milione di token di output. Il 12 ottobre 2026 xAI ha lanciato The X Subscription ($0 Free, $8 Plus, $30 Premium, $100 Super e $200 Ultra al mese), che riunisce Grok, Grok Bot, gli agenti di programmazione di Cursor e X Premium in un unico pool settimanale condiviso di utilizzo dell'IA.

Grok è una famiglia di modelli di intelligenza artificiale generativa, di API per sviluppatori e di applicazioni conversazionali e di programmazione sviluppata da xAI (che nel 2026 opera sotto SpaceX Super Intelligence LLC / SpaceXSI) e integrata in `grok.com`, nelle app mobili, nella piattaforma social X e nell'ambiente di programmazione Cursor. Alla fine del 2026 il modello di punta è Grok 4.7 (`grok-4.7`), modello di ragionamento e programmazione, affiancato da modelli dedicati alla voce, alla generazione di immagini (Imagine) e alla generazione di video (Imagine). Grok è offerto agli sviluppatori tramite la Responses API di xAI e a utenti e team tramite l'abbonamento unificato X Subscription.

**Noto anche come:** Grok, xAI, SpaceX Super Intelligence, Grok 4.7, The X Subscription, Grok-1

## Fatti chiave

- **Sviluppatore e entità societaria:** xAI / SpaceX Super Intelligence LLC (SpaceXSI); gli abbonamenti sono venduti da X Subscription Corp. [4]
- **Modello di punta 2026:** Grok 4.7 (grok-4.7): contesto da 500K token, cutoff delle conoscenze a maggio 2026, $2.00 / $6.00 per 1M di token di input/output [2]
- **Suite multimodale e agentica:** Grok Chat, Grok Build, Grok Bot, Imagine (Image 2.0 e Video 1.5), Voice API (grok-voice-3.0), Grokipedia [3]
- **The X Subscription (12 ott 2026):** Piano unificato che include Grok, Grok Bot, Cursor e X Premium ($0 Free, $8 Plus, $30 Premium, $100 Super, $200 Ultra) [4]
- **Rilascio open-weight:** Grok-1 (xai-org/grok-1): MoE da 314B parametri con 8 esperti (2 attivi per token), 64 livelli, licenza Apache 2.0 [7]

## Dati essenziali

- **Sviluppatore:** xAI (SpaceX Super Intelligence LLC / SpaceXSI) [4]
- **Modello di punta:** Grok 4.7 (grok-4.7) [1]
- **Finestra di contesto:** 500,000 token (Grok 4.7); 8,192 token (Grok-1 open-weight) [2]
- **Cutoff delle conoscenze:** Maggio 2026 (Grok 4.7) [2]
- **Prezzi API di Grok 4.7:** $2.00 / 1M token di input; $6.00 / 1M token di output [1]
- **Prezzi API voce e media:** STS $0.08/min; TTS $15/1M caratteri; STT $0.10-$0.20/ora; immagine da $0.02/img; video da $0.02/sec [1]
- **Livelli di rate limit API:** Tier 0 ($0) fino a Tier 4 ($5,000+ di spesa cumulativa dal 1° gennaio 2026): fino a 500 RPS e 100M TPM su Grok 4.5-4.7 [3]
- **Piani The X Subscription:** Free ($0), Plus ($8/mese), Premium ($30/mese, 4x), Super ($100/mese, 15x), Ultra ($200/mese, 50x) [6]
- **Piattaforme cloud partner:** API xAI (api.x.ai/v1), Google Cloud Vertex AI, Microsoft Foundry [1]
- **Licenza open-weight:** Apache 2.0 (checkpoint Grok-1 da 314B su github.com/xai-org/grok-1) [7]

## Dall'evoluzione da Grok-1 e Grok-2 a SpaceX Super Intelligence

Grok è stato creato da xAI per offrire ragionamento conversazionale, assistenza alla programmazione e sintesi di informazioni in tempo reale, integrata con il social network X.[7][8] Nella sua prima generazione, xAI ha rilasciato il checkpoint base open-weight Grok-1 (`github.com/xai-org/grok-1` e `huggingface.co/xai-org/grok-1`) con licenza Apache 2.0 e codice di inferenza di riferimento in JAX.[7] Grok-1 è un modello linguistico Mixture-of-Experts (MoE) da 314 miliardi di parametri, con 64 livelli transformer, 8 esperti per livello di cui 2 attivati per token, una dimensione di embedding di 6,144, 48 teste di attenzione per le query e 8 teste per chiave/valore, embedding posizionali rotazionali (RoPE), un vocabolario SentencePiece da 131,072 token, sharding delle attivazioni e supporto alla quantizzazione a 8 bit, e una lunghezza massima della sequenza di 8,192 token.[7]

Nell'agosto 2024 xAI ha lanciato Grok-2 e, il 12 dicembre 2024, una versione aggiornata (`grok-2-1212` e `grok-2-vision-1212`) che funzionava tre volte più velocemente. Tale versione ha offerto l'accesso gratuito sulla piattaforma X insieme alla ricerca web in tempo reale, alle citazioni inline delle fonti, a un pulsante «Grok» nella timeline e al generatore di immagini fotorealistiche autoregressivo Aurora, e ha ridotto il prezzo API a $2 per milione di token di input e $10 per milione di token di output.[8]

Nel 2026 la documentazione per sviluppatori, gli annunci e il portale dei prezzi di xAI operano sotto l'entità societaria SpaceX Super Intelligence LLC (con il marchio SpaceXSI e gli account social `@SpaceXSI` e `@grok`), mentre gli abbonamenti diretti self-service per utenti privati e team sono venduti esclusivamente da X Subscription Corp.[1][4][5] Il portafoglio di prodotti si è esteso oltre la chat fino a una suite completa che comprende Grok Chat, Grok Build (programmazione agentica), Grok Bot (compagni di squadra IA autonomi), Grok Imagine (generazione di immagini e video), Grok Voice e Grokipedia.[3][4]

## Grok 4.7 e il catalogo multimodale dei modelli

A novembre 2026 Grok 4.7 (`grok-4.7`) è il modello di base di punta dell'intera piattaforma Grok e dell'API xAI, raccomandato per tutti i carichi di lavoro di testo, chat e ingegneria del software.[1][2] Grok 4.7 dispone di una finestra di contesto da 500,000 token, di uno sforzo di ragionamento configurabile, di una data di cutoff delle conoscenze di maggio 2026 e di un prezzo di listino di $2.00 per milione di token di input e $6.00 per milione di token di output (una riduzione del 40% del costo in output rispetto ai prezzi di $2/$10 di Grok-2).[1][2][8]

I comportamenti tecnici chiave di Grok 4.7 e della linea API Grok 4.x includono:[2][3]

- **Contenuto di ragionamento cifrato**: sulla Responses API di xAI (`POST https://api.x.ai/v1/responses`), `grok-4.7` restituisce sempre `reasoning.encrypted_content` nel payload, anche quando il parametro `include` della richiesta non lo richiede esplicitamente.[2]
- **Ordinamento flessibile dei ruoli e regole sui parametri**: i modelli di chat supportano un ordinamento arbitrario dei ruoli `system`, `user` e `assistant` nel contesto della conversazione.[2] Per `grok-4.20` e tutti i modelli più recenti, `logprobs` e `top_logprobs` non sono supportati e vengono ignorati silenziosamente se passati.[2]
- **Vincoli sull'input visivo**: i modelli Grok con capacità di visione accettano file `jpg`/`jpeg` e `png` fino a 20 MiB per immagine, senza un limite sul numero massimo di immagini per richiesta (entro la finestra di contesto), e accettano prompt con immagini e testo intercalati in qualsiasi ordine.[2]
- **Grounding esplicito in tempo reale**: per impostazione predefinita, i modelli API Grok non hanno accesso agli eventi successivi al cutoff di addestramento di maggio 2026, a meno che il chiamante non abiliti strumenti di ricerca lato server (Web Search, X Search, Collections RAG, Code Execution o Remote MCP Tools).[1][2]

Nel catalogo API xAI più ampio (dettagliato nelle specifiche di rate limit e prezzi di novembre 2026), xAI serve diverse famiglie di modelli:[1][2][3]

| Famiglia di modelli / endpoint | Identificatori attivi | Prezzi / specifiche principali |
| --- | --- | --- |
| Linguaggio e ragionamento di punta | `grok-4.7` (ultimo), `grok-4.6`, `grok-4.5`, `grok-4.3` | Contesto 500K (`grok-4.7`); $2.00 / 1M input, $6.00 / 1M output |
| Agenti specializzati e programmazione | `grok-build-0.1`, `grok-4.20-multi-agent-0309`, `grok-4.20-0309-reasoning`, `grok-4.20-0309-non-reasoning` | Alimenta Grok Build per la programmazione agentica, il refactoring e i flussi di lavoro multi-agente |
| Generazione di immagini (Imagine) | `grok-imagine-image-2.0` (Image 2.0), `grok-imagine-image` | Generazione 1K / 2K, modifica e modifica multi-immagine a partire da $0.02 / immagine |
| Generazione di video (Imagine) | `grok-imagine-video-1.5` (Video 1.5), `grok-imagine-video-1.5-lite`, `grok-imagine-video` | 480p / 720p / 1080p (fino a 15 s in 1080p su Super/Ultra), da immagine a video, da riferimento a video, modifica ed estensione; da $0.02 / sec |
| Voce e audio API | `grok-voice-3.0`, Text to Speech (TTS), Speech to Text (STT) | Speech-to-Speech (STS): $0.08/min; TTS: $15.00/1M caratteri; STT batch: $0.10/ora; STT in streaming: $0.20/ora |

## Architettura dell'API xAI, integrazioni cloud e livelli di rate limit

La piattaforma per sviluppatori xAI espone la moderna Responses API (`https://api.x.ai/v1/responses`), un'interfaccia REST compatibile con OpenAI, il pacchetto Python nativo basato su gRPC `xai_sdk` e integrazioni ufficiali con il Vercel AI SDK (`@ai-sdk/xai`), Google Cloud Vertex AI e Microsoft Foundry.[1][3] Le funzionalità avanzate per le aziende includono Prompt Caching, Context Compaction, Priority Processing, controlli di moderazione personalizzati, una Batch API, Deferred Completions, richieste asincrone, WebSocket Mode, autenticazione mTLS, endpoint regionali e watermarking dell'output.[1][3]

Ogni team dell'API xAI è soggetto a rate limit per modello lungo due dimensioni: richieste al secondo (RPS) e token al minuto (TPM) per i modelli linguistici, oppure sessioni concorrenti (CST) e RPS per gli endpoint vocali.[3] Il limite di richieste al secondo di un team deriva dal suo budget al minuto (`RPM / 48`, con un minimo di 2 RPS) per prevenire l'esaurimento dovuto a picchi in un singolo secondo.[3] Tutti i token di prompt (testo, immagini, audio), i token di completamento, i token di ragionamento e i token di prompt in cache contano nel limite TPM del modello.[3] I livelli di rate limit si sbloccano automaticamente e in modo permanente (senza mai essere declassati) in base alla spesa API cumulativa dal 1° gennaio 2026:[3]

| Livello di rate limit | Soglia di spesa cumulativa (dal 1° gennaio 2026) | `grok-4.7` / `4.6` / `4.5` (RPS / TPM) | `grok-4.3` / `grok-build-0.1` / `4.20` (RPS / TPM) | `grok-4.20-multi-agent` (RPS / TPM) | `grok-imagine-image-2.0` (RPS) | `grok-imagine-video-1.5` (RPS) | `grok-voice-3.0` (CST) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tier 0 | $0 (predefinito) | 150 RPS / 50M TPM | 37 RPS / 10M TPM | 9 RPS / 2.5M TPM | 6 RPS | 10 RPS | 10 CST |
| Tier 1 | $50 | 172 RPS / 53M TPM | 50 RPS / 15M TPM | 12 RPS / 3.7M TPM | 12 RPS | 20 RPS | 20 CST |
| Tier 2 | $250 | 208 RPS / 60M TPM | 75 RPS / 25M TPM | 18 RPS / 6.2M TPM | 25 RPS | 39 RPS | 50 CST |
| Tier 3 | $1,000 | 312 RPS / 74M TPM | 125 RPS / 45M TPM | 31 RPS / 11M TPM | 50 RPS | 79 RPS | 100 CST |
| Tier 4 | $5,000 | 500 RPS / 100M TPM | 208 RPS / 85M TPM | 56 RPS / 21M TPM | 100 RPS | 158 RPS | 200 CST |
| Enterprise | Personalizzato (tramite sales@x.ai) | Personalizzato | Personalizzato | Personalizzato | Personalizzato | Personalizzato | Personalizzato |

## The X Subscription: unificazione di Grok, Grok Bot, Cursor e X Premium

Il 12 ottobre 2026 xAI ha introdotto The X Subscription, un piano di abbonamento globale consolidato che riunisce quattro prodotti sotto un unico account di fatturazione e un pool settimanale condiviso di utilizzo dell'IA: Grok (Chat, Voice, Imagine e Build), Grok Bot (compagni di squadra IA autonomi), l'IDE Cursor e gli agenti di programmazione cloud di Cursor (incluso l'hosting del codice tramite Origin e le revisioni del codice IA tramite Bugbot), e i vantaggi di X Premium per il social network.[4][5][6]

Ogni piano a pagamento fornisce un pool di utilizzo dei modelli Grok che si rinnova settimanalmente, condiviso tra le app web e mobile di Grok, la scheda Grok su X, Grok Bot e Cursor, con almeno il doppio dell'utilizzo di programmazione con i modelli Grok rispetto al piano Cursor standalone legacy equivalente (e 3 volte più utilizzo di programmazione sui piani Team rispetto ai vecchi Cursor Teams).[4][5] Gli abbonati standalone esistenti a SuperGrok, Cursor e X Premium possono scegliere di mantenere i piani legacy oppure passare a The X Subscription con un rimborso automatico pro-rata per il tempo non utilizzato (eccetto gli abbonamenti Cursor acquistati tramite Apple App Store, che devono essere disdetti direttamente tramite Apple).[4][6]

| Livello del piano | Prezzo mensile | Prezzo annuale | Pool settimanale condiviso di utilizzo IA | Funzionalità principali incluse in Grok, Cursor e X |
| --- | --- | --- | --- | --- |
| Free | $0 / mese | $0 / anno | Limitato | Accesso quotidiano a Grok, quota iniziale dell'agente di programmazione Cursor, X standard, APY del 6.00% su X Money e cashback del 3% (con Direct Deposit) |
| Plus | $8 / mese | $80 / anno ($7/mese) | Base (1x) | Pool condiviso Grok + Cursor, Grok Chat/Voice/Imagine/Build, accesso all'API Grok, badge di spunta di X Premium, meno annunci nella timeline, strumenti per i creator (nessun Grok Bot; non disponibile per i Team) |
| Premium | $30 / mese | $300 / anno ($25/mese) | 4x Plus | Sblocca Grok Bot, gli ultimi modelli Grok, gli agenti cloud e le automazioni di Cursor, l'hosting del codice Origin, le revisioni del codice IA di Bugbot, lo scorrimento senza pubblicità sulla maggior parte delle superfici di X, APY del 6.00% su X Money (in precedenza $90/mese combinati per SuperGrok + Cursor Pro + X Premium+) |
| Super | $100 / mese | $1,000 / anno ($84/mese) | 15x Plus | Tutto ciò che è incluso in Premium, più generazione video 1080p di 15 secondi, risposte rapidissime e accesso prioritario nelle ore di punta |
| Ultra | $200 / mese | $2,000 / anno ($167/mese) | 50x Plus | Tutto ciò che è incluso in Super, con una quota settimanale di utilizzo IA pari a 50x Plus per gli utenti avanzati |
| Teams | $30 - $200 / postazione / mese | $300 - $2,000 / postazione / anno | Da 4x a 50x Plus per postazione | Postazioni Premium/Super/Ultra combinabili liberamente, fatturazione centralizzata, analisi dell'utilizzo, SSO SAML/OIDC, conformità SOC 2, marketplace di team per regole, skill e plugin interni |

Sebbene i piani a pagamento includano l'accesso alla console API di Grok, il consumo diretto di token API viene fatturato separatamente alle tariffe API standard e non attinge al pool settimanale di utilizzo dell'abbonamento.[5] Analogamente, i modelli di terze parti non Grok restano selezionabili all'interno di Cursor sui piani Premium, Super e Ultra, ma vengono fatturati separatamente ai prezzi di listino API tramite ricariche prepagate e crediti di utilizzo aggiuntivo, anziché attingere al pool di utilizzo Grok incluso.[4][5][6]

## Domande frequenti

### Quali sono le specifiche e i prezzi API di Grok 4.7?

Grok 4.7 (grok-4.7) è il modello di punta di xAI per linguaggio, programmazione e ragionamento alla fine del 2026. Supporta una finestra di contesto da 500,000 token, un ragionamento configurabile (restituisce sempre reasoning.encrypted_content sulla Responses API), una data di cutoff delle conoscenze di maggio 2026 e un numero illimitato di input immagine fino a 20 MiB per file JPEG/PNG. Il prezzo API standard è di $2.00 per milione di token di input e $6.00 per milione di token di output. [2]

### Cosa include The X Subscription annunciato nell'ottobre 2026?

Introdotto il 12 ottobre 2026, The X Subscription riunisce in un unico piano Grok (Chat, Voice, generazione di immagini e video Imagine e Grok Build), gli AI teammate di Grok Bot, l'editor di programmazione Cursor e gli agenti cloud (incluso l'hosting del codice Origin e le revisioni del codice IA di Bugbot) e X Premium, con un pool settimanale condiviso di utilizzo dell'IA. I piani sono Free ($0), Plus ($8/mese o $80/anno), Premium ($30/mese o $300/anno, con utilizzo 4x Plus, in sostituzione di $90/mese di piani separati SuperGrok, Cursor Pro e X Premium+), Super ($100/mese o $1,000/anno, con utilizzo 15x Plus) e Ultra ($200/mese o $2,000/anno, con utilizzo 50x Plus). [4]

### The X Subscription copre i modelli di terze parti in Cursor o gli addebiti diretti dei token API di Grok?

No. Il pool settimanale condiviso di The X Subscription copre i modelli Grok utilizzati nelle app di Grok, su X, in Grok Bot (sui piani Premium e superiori) e in Cursor. I modelli di terze parti in Cursor restano disponibili sui piani Premium, Super e Ultra, ma vengono fatturati separatamente ai prezzi di listino API dal primo token tramite ricariche prepagate. Analogamente, le chiamate dirette all'API Grok sono fatturate separatamente alle tariffe standard per token. [6]

### Come funzionano i livelli di rate limit dell'API xAI?

I rate limit dell'API xAI sono applicati per modello su richieste al secondo (RPS, calcolate come RPM / 48 con un minimo di 2) e token al minuto (TPM, che conteggia i token di prompt, completamento, ragionamento e cache). I livelli si sbloccano automaticamente e in modo permanente in base alla spesa cumulativa dal 1° gennaio 2026: Tier 0 ($0), Tier 1 ($50), Tier 2 ($250), Tier 3 ($1,000) e Tier 4 ($5,000). Per Grok 4.5, 4.6 e 4.7 i limiti passano da 150 RPS e 50M TPM al Tier 0 a 500 RPS e 100M TPM al Tier 4. [3]

## Frasi citabili

- A novembre 2026 il modello linguistico di punta di xAI è Grok 4.7 (grok-4.7), con una finestra di contesto da 500,000 token, una data di cutoff delle conoscenze di maggio 2026, contenuto di ragionamento cifrato obbligatorio sulla Responses API e prezzi di $2.00 per milione di token di input e $6.00 per milione di token di output. [1][2]
- Il rilascio open-weight di Grok-1 di xAI (xai-org/grok-1) è un modello Mixture-of-Experts da 314 miliardi di parametri con licenza Apache 2.0, con 64 livelli, 8 esperti per livello (2 utilizzati per token), una dimensione di embedding di 6,144 e una finestra di contesto da 8,192 token. [7]
- Il 12 ottobre 2026 xAI (SpaceX Super Intelligence LLC) ha lanciato The X Subscription, che riunisce Grok, Grok Bot, Cursor e X Premium in un unico abbonamento con un pool settimanale condiviso di utilizzo dell'IA su cinque livelli: Free ($0), Plus ($8/mese), Premium ($30/mese, 4x Plus), Super ($100/mese, 15x Plus) e Ultra ($200/mese, 50x Plus). [4][5][6]
- Sull'API xAI i livelli di rate limit crescono in modo permanente in base alla spesa cumulativa dal 1° gennaio 2026, da Tier 0 ($0 predefinito: 150 RPS e 50M TPM su Grok 4.5/4.6/4.7) fino a Tier 4 (spesa di $5,000+: 500 RPS e 100M TPM su Grok 4.5/4.6/4.7). [3]
- La suite API multimodale di xAI include la Grok Voice API (Speech-to-Speech a $0.08 al minuto, TTS a $15.00 per milione di caratteri, STT a $0.10 all'ora in modalità batch e $0.20 all'ora in streaming), Imagine Image 2.0 (da $0.02 per immagine) e Imagine Video 1.5 (da $0.02 al secondo nelle risoluzioni 480p, 720p e 1080p). [1][2][3]

## Cronologia

- 2024-03: xAI rilascia il checkpoint open-weight Grok-1 Mixture-of-Experts da 314 miliardi di parametri e il codice JAX con licenza Apache 2.0. [7]
- 2024-12-12: xAI rende disponibile la più veloce Grok-2 (grok-2-1212 e grok-2-vision-1212) gratuitamente a tutti gli utenti di X, lancia il generatore di immagini Aurora e riduce i prezzi API a $2/$10 per milione di token. [8]
- 2026-05: Data di cutoff delle conoscenze del modello di punta Grok 4.7. [2]
- 2026-10-12: xAI (SpaceX Super Intelligence LLC) lancia The X Subscription, unificando Grok, Grok Bot, Cursor e X Premium in un unico piano e in un pool di utilizzo condiviso. [4]
- 2026-11-13: xAI aggiorna il calendario dei rate limit API che riguarda Grok 4.7, Grok Build 0.1, Imagine Image 2.0, Imagine Video 1.5 e Grok Voice 3.0. [3]

## Fonti

1. Grok API Documentation Overview | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). https://docs.x.ai/overview (verificato 2026-11-23; tier 3: official site)
2. Grok Models & Pricing | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). pubblicato 2026-09-21. https://docs.x.ai/developers/models (verificato 2026-11-23; tier 3: official site)
3. Rate Limits | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). pubblicato 2026-11-13. https://docs.x.ai/developers/rate-limits (verificato 2026-11-23; tier 3: official site)
4. Introducing The X Subscription | SpaceXSI. xAI (SpaceX Super Intelligence LLC). pubblicato 2026-10-12. https://x.ai/news/x-subscription (verificato 2026-11-23; tier 3: official site)
5. Pricing: Compare Plans | SpaceXSI. xAI (SpaceX Super Intelligence LLC). https://x.ai/pricing (verificato 2026-11-23; tier 3: official site)
6. The X Subscription Pricing | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). pubblicato 2026-10-11. https://docs.x.ai/x-subscription/pricing (verificato 2026-11-23; tier 3: official site)
7. Grok-1 Open Release Repository and Model Specifications (xai-org/grok-1). xAI. https://raw.githubusercontent.com/xai-org/grok-1/main/README.md (verificato 2026-11-23; tier 3: official site)
8. Bringing Grok to Everyone | SpaceXSI. xAI (SpaceX Super Intelligence LLC). pubblicato 2024-12-12. https://x.ai/news/grok-1212 (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Grok." Versione 083a0616, 2026-11-23. https://mimirwiki.com/it/wiki/grok

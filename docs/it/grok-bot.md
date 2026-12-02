---
title: "Grok Bot"
subtitle: "Agente IA per l'ambiente di lavoro che esegue routine e competenze su Slack, Microsoft Teams e app aziendali collegate"
canonical_url: https://mimirwiki.com/it/wiki/grok-bot
language: it
page_class: entity
revision_sha256: d467820b2f76367cab0a8516473575a2c6c963ddaa7f5701d0cad52316c1dc47
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/grok-bot.md
  txt: https://mimirwiki.com/it/wiki/grok-bot.txt
  json: https://mimirwiki.com/it/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/it/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> In Grok Bot 1.4.0 (rilasciato il 30 novembre 2026), Grok ha aggiunto trigger basati su eventi e filtri affinché le routine possano avviarsi subito all'arrivo di un'e-mail, un messaggio Slack, un aggiornamento GitHub o un webhook anziché eseguire controlli a orari fissi. La versione 1.6.0 è seguita il 1º dicembre 2026 con miglioramenti a routine e chiamate vocali, mentre la stampa ha riferito che i trigger basati su eventi sono stati distribuiti per fasi partendo dal 10% degli utenti. La documentazione ufficiale elenca i trigger supportati per le app e segnala che i messaggi diretti di Slack non attivano trigger istantanei ma usano verifiche periodiche. Il completamento del rollout e la disponibilità per piano restano non confermati.

Grok Bot (scritto anche GrokBot) è un agente IA per l'ambiente di lavoro che si collega a strumenti come Slack, Microsoft Teams, Gmail e GitHub per eseguire flussi di lavoro personali e di team in più passaggi tramite computer cloud, competenze riutilizzabili e routine automatizzate.

**Noto anche come:** GrokBot

## Fatti chiave

- **Tipo di prodotto:** Agente IA lavorativo per singoli utenti e team [1]
- **Aggiornamento chiave:** v1.4.0 (30 nov 2026) ha aggiunto trigger di eventi e filtri [2]
- **Ultima versione rilevata:** v1.6.0 (1º dicembre 2026) [2]
- **App con trigger supportati:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, webhook [3]
- **Limite rilevante:** I DM di Slack usano controlli a intervalli, non trigger istantanei [3]

## Dati essenziali

- **Nome del prodotto:** Grok Bot (GrokBot) [1]
- **Categoria:** Agente IA lavorativo / automazione dei flussi [1]
- **Interfacce:** Chat, chiamate vocali, note vocali, Slack, Microsoft Teams [5]
- **Modello di esecuzione:** Computer cloud per Bot; competenze e routine; MCP/API [5]
- **Uscita trigger di eventi:** v1.4.0 (30 novembre 2026) [2]
- **Versione successiva:** v1.6.0 (1º dicembre 2026) [2]
- **Servizi trigger:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, e-mail del Bot, webhook [3]
- **Stato del rollout:** Distribuzione graduale segnalata (10% iniziale, in espansione) [7]

## Panoramica di Grok Bot e progettazione dell'agente lavorativo

Grok Bot è un prodotto agente IA proattivo per l'ambiente di lavoro progettato per operare accanto a singoli utenti e team dentro applicazioni quotidiane di comunicazione e produttività come Slack, Microsoft Teams, Google Drive, Google Calendar, Gmail e Notion. Secondo la documentazione ufficiale, ogni Bot dispone di un proprio computer cloud per utilizzare siti web e applicazioni aziendali, supporta strumenti personalizzati tramite MCP o API e può collaborare con altri Bot in canali condivisi.[1][5]

Gli utenti interagiscono con Grok Bot principalmente tramite chat, chiamate vocali o note vocali e possono anche invitare un Bot a riunioni Google Meet, Zoom o Teams. In un caso di studio del 16 novembre 2026, il fornitore ha descritto l'impiego di cinque Team Bot dedicati presso SpaceXSI per gestire funzioni contabili end-to-end (Provisioning, Billing, Billing Support, Cash Applications e Collections), coinvolgendo operatori umani solo quando sono richiesti valutazione o approvazione.[1][6]

## Competenze, routine e flussi dimostrativi di Grok Bot

Grok Bot organizza il lavoro ripetibile attorno a due elementi fondamentali: competenze (skills) e routine (routines). Una competenza salva istruzioni riutilizzabili, input richiesti, passaggi di convalida, formati di output e limiti di approvazione, e può restare in una libreria privata condivisa tra i Bot di un utente oppure essere pubblicata per i colleghi una volta aggiunta una descrizione.[4]

Una routine trasforma una richiesta in chat o un flusso salvato in un'attività automatizzata eseguita secondo una pianificazione o in risposta a un evento. Gli utenti possono anche insegnare flussi nel browser tramite dimostrazione usando la funzione Teach a task invece di scrivere ogni passaggio in testo.[1][4]

## Trigger basati su eventi e limiti tecnici di Grok Bot 1.4.0

Secondo il changelog ufficiale di Grok Bot, la versione 1.4.0 (datata 30 novembre 2026) ha introdotto trigger di routine basati su eventi e filtri condizionali, oltre a permessi di acquisto per le routine con limiti di spesa. Anziché attivarsi a intervalli fissi di controllo (come verificare una casella ogni 15 minuti), una routine attivata da eventi viene eseguita solo quando arriva un evento corrispondente, riducendo la latenza ed evitando di consumare crediti d'uso in verifiche a vuoto.[2][7]

La documentazione ufficiale sui trigger delle routine elenca il supporto a eventi istantanei per Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, la casella e-mail del Bot e webhook, insieme a controlli pianificati e monitoraggio di app o pagine web. La documentazione precisa vincoli importanti: i trigger agiscono solo su nuove attività, un trigger Gmail o di monitoraggio app deve essere l'unico trigger di una routine e i trigger Slack non possono rilevare i messaggi diretti (DM), per cui i Bot continuano a verificare i DM di Slack a intervalli periodici. La versione 1.6.0 del 1º dicembre 2026 ha aggiunto una gestione di riserva quando il trigger Gmail di una routine non riesce a leggere la posta.[2][3]

## Distribuzione graduale di Grok Bot ed elementi non confermati

Il 1º dicembre 2026 TeslaNorth ha riferito che SpaceX Super Intelligence stava distribuendo progressivamente i trigger basati su eventi di Grok Bot 1.4.0, citando slide di lancio con un rollout iniziale del 10% e dichiarazioni di Eric Zakariasson secondo cui la distribuzione si stava ampliando rapidamente e gli utenti potevano chiedere al proprio Bot di aggiornare le routine esistenti.[7]

Al 2 dicembre 2026 non sono stati confermati ufficialmente né la tempistica esatta per il raggiungimento del 100% degli account né la suddivisione dell'accesso ai trigger per piano di abbonamento. Allo stesso modo, segnalazioni informali della community sulla migrazione manuale di attività o competenze tra Grok Bot e altre piattaforme di agenti come OpenBot non dimostrano una compatibilità ufficiale multipiattaforma né un supporto automatizzato alla migrazione.[7]

## Domande frequenti

### Cosa è cambiato in Grok Bot 1.4.0?

Rilasciato il 30 novembre 2026, Grok Bot 1.4.0 ha introdotto trigger basati su eventi e filtri affinché le routine possano avviarsi subito quando accade un evento nelle app collegate anziché seguire controlli pianificati fissi, insieme a permessi opzionali di pagamento nelle routine. [2]

### Quali servizi supportano i trigger istantanei basati su eventi in Grok Bot?

La documentazione ufficiale di Grok Bot indica Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, la casella e-mail propria del Bot e webhook come trigger di eventi, accanto a trigger pianificati e monitoraggi di app o pagine web. [3]

### I messaggi diretti di Slack attivano subito le routine di Grok Bot?

No. La documentazione ufficiale dichiara che i trigger di Slack non possono rilevare i messaggi diretti, quindi Grok Bot controlla i messaggi diretti di Slack a intervalli periodici. [3]

### I trigger di eventi di Grok Bot sono già disponibili per tutti gli utenti?

Secondo quanto riportato dalla stampa il 1º dicembre 2026, i trigger basati su eventi hanno iniziato la distribuzione al 10% degli utenti e si stavano espandendo, ma la data di completamento totale e la disponibilità per piano restano non confermate. [7]

## Frasi citabili

- Grok Bot si collega a strumenti lavorativi come Slack, Microsoft Teams, Google Drive, Gmail e Notion, dotando ogni Bot di un computer cloud e supporto MCP/API. [1][5]
- Grok Bot 1.4.0 (30 novembre 2026) ha introdotto trigger di eventi e filtri affinché le routine vengano eseguite all'arrivo degli eventi invece di consumare utilizzo in controlli programmati. [2][7]
- La documentazione ufficiale elenca Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, e-mail del Bot e webhook come trigger, e precisa che i trigger Slack non rilevano i messaggi diretti. [3]
- Grok Bot organizza le istruzioni riutilizzabili come competenze private o pubblicate per il team e le esecuzioni automatizzate come routine. [4]
- Un caso di studio del 16 novembre 2026 ha descritto cinque Team Bot presso SpaceXSI impegnati in Provisioning, Billing, Billing Support, Cash Applications e Collections con passaggi di approvazione umana. [6]
- Grok Bot 1.6.0 (1º dicembre 2026) ha aggiunto un comportamento di riserva quando un trigger Gmail non riesce a leggere la posta, mentre la stampa ha segnalato il rollout dei trigger della 1.4.0 a partire dal 10% degli utenti. [2][7]

## Cronologia

- 2026-11-16: Grok pubblica un caso di studio contabile che descrive cinque Team Bot impegnati in flussi contabili end-to-end con approvazioni umane presso SpaceXSI. [6]
- 2026-11-30: Viene lanciato Grok Bot 1.4.0 con trigger di routine basati su eventi, filtri condizionali e permessi di acquisto per le routine. [2]
- 2026-12-01: Esce Grok Bot 1.6.0 con gestione di riserva per il trigger Gmail e correzioni alle chiamate vocali, mentre i media segnalano l'ampliamento del rollout graduale dei trigger di eventi. [2][7]

## Fonti

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (verificato 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. pubblicato 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (verificato 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (verificato 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (verificato 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (verificato 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. pubblicato 2026-11-16. https://grok.com/news/grok-bot-accounting (verificato 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. pubblicato 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (verificato 2026-12-02; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Grok Bot." Versione d467820b, 2026-12-02. https://mimirwiki.com/it/wiki/grok-bot

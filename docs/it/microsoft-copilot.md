---
title: "Microsoft Copilot"
subtitle: "Assistente di intelligenza artificiale generativa di Microsoft per uso consumer e aziendale, integrato in Windows, Microsoft 365 e Azure"
canonical_url: https://mimirwiki.com/it/wiki/microsoft-copilot
language: it
page_class: entity
revision_sha256: 796fcbaef1efa216af4d9374e8b8fa6d8290d56279e08279f65458405f7489c1
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/microsoft-copilot.md
  txt: https://mimirwiki.com/it/wiki/microsoft-copilot.txt
  json: https://mimirwiki.com/it/wiki/microsoft-copilot.json
  jsonld: https://mimirwiki.com/it/wiki/microsoft-copilot.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-copilot
  ko: https://mimirwiki.com/ko/wiki/microsoft-copilot
  ja: https://mimirwiki.com/ja/wiki/microsoft-copilot
  zh: https://mimirwiki.com/zh/wiki/microsoft-copilot
  es: https://mimirwiki.com/es/wiki/microsoft-copilot
  de: https://mimirwiki.com/de/wiki/microsoft-copilot
  fr: https://mimirwiki.com/fr/wiki/microsoft-copilot
  pt: https://mimirwiki.com/pt/wiki/microsoft-copilot
  ru: https://mimirwiki.com/ru/wiki/microsoft-copilot
  hi: https://mimirwiki.com/hi/wiki/microsoft-copilot
  ar: https://mimirwiki.com/ar/wiki/microsoft-copilot
---

# Microsoft Copilot

> Al novembre 2026, Microsoft Copilot comprende Copilot Chat gratuito con ricerca web, disponibile su copilot.cloud.microsoft; le licenze a postazione a pagamento di Microsoft 365 Copilot (complemento aziendale da 30 dollari per utente al mese; da 18 a 32 dollari per utente al mese per i pacchetti Microsoft Copilot Business destinati alle PMI); il piano Microsoft 365 E7; e gli agenti Copilot Studio e Cowork con fatturazione in base all'utilizzo. Alla fine del 2026 Microsoft ha ampliato il catalogo dei modelli oltre OpenAI, integrando i modelli Claude di Anthropic come subfornitore approvato.

Microsoft Copilot è la famiglia di punta di assistenti di intelligenza artificiale generativa e di piattaforme di agenti di Microsoft Corporation. Comprende interfacce web e mobile per il consumo, Windows 11, le suite di produttività Microsoft 365 e Copilot Studio. Basato su modelli fondazionali all'avanguardia di OpenAI e Anthropic, insieme ai dati organizzativi di Microsoft Graph (Work IQ), offre ricerca conversazionale, sintesi di documenti e codice e flussi di lavoro aziendali autonomi in più passaggi.

**Noto anche come:** Microsoft 365 Copilot, Copilot Chat, Copilot Studio, Bing Chat

## Fatti chiave

- **Sviluppatore:** Microsoft Corporation (SEC CIK 0000789019) [1]
- **Prezzo del complemento aziendale:** 30 dollari per utente al mese (con impegno annuale) (al 2026-11-23) [2]
- **Prezzi per le PMI:** Complemento da 18 dollari per utente al mese; da 23,50 a 32 dollari per utente al mese inclusi in Microsoft 365 Business (al 2026-11-23) [2]
- **Limite di durata del turno dell'agente:** Durata massima del turno di 90 minuti; 200 chiamate di strumenti per turno in Copilot Studio (al 2026-11-23) [7]

## Dati essenziali

- **Sviluppatore:** Microsoft Corporation [1]
- **Endpoint web principale:** copilot.microsoft.com (consumer) / copilot.cloud.microsoft (lavoro e scuola) [4]
- **Architettura di ancoraggio:** Microsoft Graph / Work IQ e indice web di Bing [4]
- **Fornitori di modelli fondazionali:** OpenAI (Azure OpenAI Service) e Anthropic (subfornitore per Claude) [5]
- **Licenze aziendali:** Complemento Microsoft 365 Copilot, Microsoft 365 E7, Microsoft Copilot Business [3]
- **Piattaforma per agenti:** Microsoft Copilot Studio (fatturazione a consumo o con pacchetti di messaggi) [7]
- **Protezione dei dati aziendali:** I prompt e le risposte commerciali sono esclusi dall'addestramento dei modelli fondazionali [6]
- **Contesto dei ricavi della capogruppo, FY2026:** 331.839 milioni di dollari (331,84 miliardi di dollari) di ricavi totali di Microsoft nell'FY2026 secondo il Form 10-K (esercizio chiuso al 30 giugno 2026) [1]

## Panoramica e architettura del prodotto

Microsoft Copilot è il marchio unificato e la struttura di orchestrazione tecnica degli assistenti di intelligenza artificiale generativa di Microsoft Corporation per le superfici consumer, commerciali e per sviluppatori [1][4]. Introdotto nel 2023 come Bing Chat e Microsoft 365 Copilot, prima di essere unificato sotto il marchio Microsoft Copilot, la piattaforma combina modelli linguistici di grandi dimensioni (LLM) con indici di ricerca web, dati di telemetria del sistema operativo e grafi organizzativi aziendali [1][4].

Al centro dell'offerta commerciale c'è **Work IQ** (in precedenza indicato come ancoraggio a Microsoft Graph), che collega i modelli fondazionali alle e-mail, alle chat di Microsoft Teams, ai siti SharePoint, ai documenti OneDrive e ai metadati del calendario di un tenant. Applica inoltre i controlli di accesso basati sui ruoli (RBAC) esistenti e le etichette di sensibilità di Microsoft Purview [4][6]. Quando un utente aziendale autenticato invia un prompt su `copilot.cloud.microsoft` o all'interno di un'applicazione di Office, l'orchestratore di Copilot esegue la pre-elaborazione e il recupero semantico nell'ambito di Microsoft Graph consentito all'utente, arricchisce il prompt con le citazioni recuperate, instrada il payload verso l'LLM selezionato ed esegue i controlli di conformità, di ancoraggio e di IA responsabile in fase di post-elaborazione prima di trasmettere la risposta [4][6].

## Livelli di prodotto, Microsoft 365 E7 e prezzi

Microsoft organizza Copilot in accesso gratuito per i consumatori, chat commerciale di base, complementi di produttività a postazione e consumo di agenti in base all'utilizzo [2][3][4]:

| Livello / Piano | Destinatari | Funzionalità principali | Prezzo (aggiornato a novembre 2026) |
| --- | --- | --- | --- |
| **Microsoft Copilot (Consumer)** | Singoli consumatori | Chat con ricerca web, generazione di immagini, voce, app per Windows e dispositivi mobili | Gratuito (con il piano Copilot Pro a pagamento) [4] |
| **Microsoft Copilot Chat** | Utenti commerciali ed educativi con Entra ID | Chat con ricerca web e Protezione dei dati aziendali (Enterprise Data Protection, EDP), Copilot Pages, agenti a consumo | Incluso nelle licenze M365 idonee; agenti fatturati in base all'utilizzo [4] |
| **Microsoft Copilot Business** | PMI (fino a 300 utenti) | Copilot con ancoraggio ai dati di lavoro in Word, Excel, PowerPoint, Outlook e Teams | 18 dollari per utente al mese come complemento; da 23,50 a 32 dollari per utente al mese inclusi in M365 Business [2] |
| **Microsoft 365 Copilot (Enterprise)** | Tenant aziendali (prerequisiti E3/E5) | Ancoraggio completo con Work IQ, competenze integrate nelle app, consumo di agenti Copilot Studio incluso | 30 dollari per utente al mese (con impegno annuale) [2][3] |
| **Microsoft 365 E7** | Implementazioni aziendali avanzate | Suite aziendale completa che include Microsoft 365 E5, Microsoft 365 Copilot e funzionalità agentiche avanzate | Prezzi da contratto enterprise [3] |

Oltre alle licenze per postazione, Microsoft ha introdotto modelli di consumo a misura per flussi di lavoro autonomi specializzati, tra cui **Copilot Cowork**, **Copilot Code** e **Copilot Autopilot**. Questi possono essere fatturati a consumo tramite una sottoscrizione Azure collegata oppure tramite pacchetti di crediti Copilot acquistati in anticipo [3][5].

## Orchestrazione multi-modello e integrazione con Anthropic

Le prime versioni di Microsoft Copilot si basavano esclusivamente su modelli OpenAI ospitati su Azure OpenAI Service. Nel corso del 2025 e del 2026 Microsoft ha però trasformato Copilot in una piattaforma di orchestrazione multi-modello [4][5]. Come documentato nei servizi commerciali di Microsoft e nella documentazione di Microsoft Learn, Microsoft integra i propri modelli interni insieme a modelli all'avanguardia di OpenAI e Anthropic [4][5].

In particolare, Microsoft ha aggiunto **Anthropic** come subfornitore ufficiale dei Microsoft Online Services. In questo modo gli amministratori aziendali e i creatori di Copilot Studio possono abilitare i modelli Claude di Anthropic per il ragionamento avanzato, la programmazione e la ricerca in più passaggi all'interno di Microsoft 365 Copilot, Copilot Cowork e Copilot Studio [5]. Quando vengono invocati i modelli Anthropic, i dati dei clienti restano disciplinati dai termini commerciali di Microsoft e dagli impegni di Protezione dei dati aziendali. Le richieste possono però essere elaborate sull'infrastruttura gestita di Anthropic, nell'ambito degli accordi di protezione dei dati previsti per i subfornitori, a seconda della disponibilità regionale [5][6].

## Copilot Studio e quote di esecuzione degli agenti

Microsoft Copilot Studio è l'ambiente di sviluppo low-code e pro-code per creare agenti dichiarativi personalizzati, flussi di lavoro autonomi e agenti che utilizzano il computer. Questi agenti vengono pubblicati direttamente in Microsoft Copilot Chat e Microsoft Teams [4][7]. Per evitare esecuzioni incontrollate e gestire l'orchestrazione di più agenti, Microsoft applica quote di esecuzione e limiti operativi rigorosi agli agenti di Copilot Studio [7]:

- **Durata massima del turno**: un singolo turno di orchestrazione dell'agente può durare fino a **90 minuti** (5.400 secondi) prima del timeout [7].
- **Chiamate di strumenti per turno**: un singolo turno supporta fino a **200 chiamate di strumenti** tra connettori, azioni e plugin [7].
- **Timeout dei singoli strumenti e connettori**: le esecuzioni sincrone standard di strumenti o connettori scadono dopo **120 secondi** [7].
- **Timeout di flussi e workflow dell'agente**: i flussi di Power Automate e i workflow dell'agente incorporati hanno un limite di esecuzione sincrona di **660 secondi** (11 minuti) [7].
- **Agenti connessi ed esterni**: le chiamate delegate ad agenti interni connessi di Copilot Studio possono durare fino a **5.400 secondi** (90 minuti), mentre le invocazioni di agenti esterni A2A/MCP scadono dopo **300 secondi** (5 minuti) [7].
- **Contesto della conversazione e streaming**: l'orchestrazione mantiene una finestra di contesto scorrevole di **100 messaggi** per conversazione, mentre le risposte in streaming in Microsoft Teams sono limitate a **2 minuti** per segmento di flusso [7].

## Protezione dei dati aziendali e governance

Per le organizzazioni commerciali, governative ed educative che accedono con un account Microsoft Entra ID, Microsoft applica la **Protezione dei dati aziendali (Enterprise Data Protection, EDP)** ai sensi dei Microsoft Product Terms e del Data Protection Addendum (DPA) [6]. Nell'ambito della EDP, i prompt degli utenti, i file caricati, i dati di ancoraggio di Microsoft Graph e le risposte generate sono isolati logicamente per tenant, cifrati in transito e a riposo e **mai utilizzati per addestrare modelli linguistici di grandi dimensioni pubblici o fondazionali** [6].

Copilot eredita rigorosamente le policy di governance esistenti di Microsoft Purview. Se un documento è cifrato con Rights Management Services (RMS) o riporta un'etichetta di sensibilità che limita l'estrazione, Copilot blocca la sintesi oppure applica direttamente all'output generato l'etichetta restrittiva e la filigrana [6]. Gli amministratori possono verificare tutte le interazioni tramite prompt, gli utilizzi di strumenti da parte degli agenti e le citazioni tramite Microsoft Purview Audit, Communication Compliance ed eDiscovery [6].

## Domande frequenti

### Qual è la differenza tra Microsoft Copilot Chat e Microsoft 365 Copilot?

Microsoft Copilot Chat è l'assistente di base con ricerca web, incluso senza costi aggiuntivi per postazione per gli account di lavoro e scuola idonei di Microsoft Entra ID su copilot.cloud.microsoft. Offre la Protezione dei dati aziendali (EDP) e l'accesso agli agenti con fatturazione a consumo. Microsoft 365 Copilot (30 dollari per utente al mese per le aziende) aggiunge l'ancoraggio a Work IQ (Microsoft Graph) su e-mail, chat e file dell'utente, oltre all'integrazione diretta in Word, Excel, PowerPoint, Outlook e Teams. [2][4]

### Quanto costa Microsoft Copilot Business per le piccole e medie imprese?

Per le piccole e medie imprese (fino a 300 postazioni), Microsoft Copilot Business è disponibile come complemento autonomo a 18 dollari per utente al mese oppure incluso nei piani Microsoft 365 Business Basic, Standard o Premium, a tariffe promozionali comprese tra 23,50 e 32 dollari per utente al mese con impegno annuale. [2]

### Microsoft Copilot utilizza anche i modelli Claude di Anthropic oltre a quelli di OpenAI?

Sì. Microsoft gestisce Copilot con un'architettura multi-modello e ha designato Anthropic come subfornitore ufficiale dei Online Services. Questo consente ai tenant aziendali di usare i modelli Claude di Anthropic in Microsoft 365 Copilot, Copilot Studio e Copilot Cowork, insieme ai modelli di OpenAI e di Microsoft. [4][5]

### Quali sono i limiti di esecuzione e di chiamate di strumenti per gli agenti in Microsoft Copilot Studio?

Alla fine del 2026, un turno di un agente di Copilot Studio può durare fino a 90 minuti (5.400 secondi) ed eseguire fino a 200 chiamate di strumenti per turno. Le singole chiamate sincrone di strumenti scadono dopo 120 secondi, i flussi degli agenti dopo 660 secondi e le chiamate ad agenti esterni dopo 300 secondi. [7]

### Microsoft utilizza i prompt aziendali di Copilot per addestrare i propri modelli fondazionali di IA?

No. Ai sensi degli impegni di Protezione dei dati aziendali (EDP) di Microsoft per gli utenti commerciali di Entra ID, i prompt, il contesto recuperato da Microsoft Graph e le risposte generate restano isolati all'interno del perimetro del cliente e non vengono utilizzati per addestrare i modelli fondazionali. [6]

## Frasi citabili

- Microsoft 365 Copilot ha un prezzo di 30 dollari per utente al mese per i piani aziendali, mentre Microsoft Copilot Business prevede un complemento da 18 dollari per utente al mese e pacchetti per PMI da 23,50 a 32 dollari per utente al mese. [2][3]
- Microsoft ha aggiunto Anthropic come subfornitore dei Online Services per offrire i modelli Claude in Microsoft 365 Copilot, Copilot Studio e Copilot Cowork. [5]
- Microsoft Copilot Studio applica una durata massima del turno di 90 minuti (5.400 secondi) e fino a 200 chiamate di strumenti per turno. [7]
- In Copilot Studio, le singole chiamate di strumenti scadono dopo 120 secondi, i workflow degli agenti dopo 660 secondi e le invocazioni di agenti esterni dopo 300 secondi. [7]
- Nell'ambito della Protezione dei dati aziendali (EDP), i prompt e le risposte degli utenti commerciali di Entra ID non vengono utilizzati per addestrare i modelli fondazionali. [6]

## Cronologia

- 2023-02: Microsoft lancia il primo assistente di ricerca basato sull'IA generativa con il nome Bing Chat. [1]
- 2023-11: Microsoft 365 Copilot diventa disponibile per i clienti aziendali e Bing Chat viene rinominato Microsoft Copilot. [1]
- 2026-06-30: Microsoft chiude l'FY2026 con ricavi annui pari a 331,84 miliardi di dollari e nel Form 10-K riferisce l'espansione di Copilot su Microsoft 365, Windows, GitHub e l'infrastruttura Azure AI. [1]
- 2026-11: Microsoft illustra Microsoft 365 E7, i prezzi SMB di Microsoft Copilot Business (da 18 a 32 dollari per utente al mese), l'integrazione del subfornitore Claude di Anthropic e i limiti di esecuzione ampliati di Copilot Studio, pari a 90 minuti e 200 chiamate di strumenti per turno. [2][3][5][7]

## Fonti

1. Microsoft Corporation Form 10-K for the Fiscal Year Ended June 30, 2026. U.S. Securities and Exchange Commission (SEC). pubblicato 2026-07-29. https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm (verificato 2026-11-23; tier 1: government or public registry)
2. Microsoft Copilot Plans and Pricing - AI for Business | Microsoft 365. Microsoft Corporation. https://www.microsoft.com/en-us/copilot/pricing/business (verificato 2026-11-23; tier 3: official site)
3. License Options for Microsoft Copilot | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options (verificato 2026-11-23; tier 3: official site)
4. What is Microsoft Copilot? | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-overview (verificato 2026-11-23; tier 3: official site)
5. Claude models from Anthropic in Microsoft Online Services | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor (verificato 2026-11-23; tier 3: official site)
6. Enterprise data protection in Microsoft Copilot and Microsoft Copilot Chat | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection (verificato 2026-11-23; tier 3: official site)
7. Agent runtime limits - Microsoft Copilot Studio | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/runtime-limits (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Microsoft Copilot." Versione 796fcbae, 2026-11-23. https://mimirwiki.com/it/wiki/microsoft-copilot

---
title: "Microsoft 365"
subtitle: "Suite cloud di produttività di Microsoft che integra le app Office, Exchange Online e Teams"
canonical_url: https://mimirwiki.com/it/wiki/microsoft-365
language: it
page_class: entity
revision_sha256: e0d3229f8c0609a835a54cf7d7ec394a93efd74c7b7376d104d6f69b69bfbfca
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/microsoft-365.md
  txt: https://mimirwiki.com/it/wiki/microsoft-365.txt
  json: https://mimirwiki.com/it/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/it/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 raggruppa le app Office con servizi cloud come Exchange Online e Teams. Una copia pubblica del Post Incident Report di Microsoft del 20 novembre 2026 attribuisce il disservizio del 12 novembre 2026 (EX1550543/MO1550821) a un difetto latente nei server gateway di Exchange Online su Windows, combinato con la manutenzione programmata, lo spostamento del traffico di Teams e il carico di picco. Lo stato del servizio può essere verificato nel centro di amministrazione di Microsoft 365, nella pagina pubblica di stato del servizio di Microsoft o tramite @MSFT365status su X.

Microsoft 365 è la suite cloud di produttività di Microsoft destinata a organizzazioni e privati, che integra Office sul web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business e Microsoft 365 Copilot. Il 12 novembre 2026, un difetto latente nei server gateway di rete di Exchange Online basati su Windows ha causato un grave disservizio di Microsoft 365, seguito dalla notizia pubblicata il 24 novembre 2026 da Reuters secondo cui Microsoft avrebbe dichiarato un 'Code Red' interno per riorganizzare la prevenzione e il ripristino dagli incidenti.

**Noto anche come:** M365, Office 365

## Fatti chiave

- **Sviluppatore:** Microsoft Corporation [1]
- **Canali per lo stato del servizio:** Centro di amministrazione di Microsoft 365 (admin.microsoft.com), pagina pubblica di stato del servizio, @MSFT365status su X [2]
- **ID del disservizio di novembre 2026:** EX1550543 / MO1550821 (iniziato il 12 novembre 2026; impatto attivo terminato il 13 novembre 2026 alle ore 16:10) (al 2026-11-25) [4]
- **Risposta interna riportata:** Il 24 novembre 2026 Reuters ha riferito, citando memo interni, che Microsoft ha dichiarato un 'Code Red' (al 2026-11-25) [5]

## Dati essenziali

- **Nome del prodotto:** Microsoft 365 [1]
- **Sviluppatore:** Microsoft Corporation [1]
- **Servizi cloud principali:** Exchange Online, Microsoft Teams, Office sul web, SharePoint Online, OneDrive for Business, Copilot [2]
- **Backend di messaggistica:** Exchange Online (email, calendario, contatti, attività; integrato con Microsoft Entra ID) [3]
- **Portale di amministrazione e stato:** https://admin.microsoft.com (pagina Stato del servizio) [2]
- **Post Incident Report di novembre 2026:** EX1550543 / MO1550821 (datato 20 novembre 2026) [4]

## Panoramica della piattaforma Microsoft 365

Microsoft 365 è una soluzione cloud in abbonamento sviluppata da Microsoft per supportare la comunicazione, la collaborazione e la produttività documentale nelle organizzazioni.[1][2] I servizi principali monitorati nell'ambito di Microsoft 365 includono Office sul web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business e Microsoft 365 Copilot.[2][4]

Exchange Online funge da servizio di messaggistica ospitato di Microsoft 365, offrendo email, calendario, contatti e attività su PC, browser web e dispositivi mobili, e si integra con Microsoft Entra ID per la gestione dell'identità e delle policy.[3]

## Disservizio di Exchange Online di Microsoft 365 del 12 novembre 2026

Il 12 novembre 2026 Microsoft 365 ha subito un'interruzione del servizio diffusa, tracciata con gli ID di incidente EX1550543 e MO1550821.[4] Secondo una copia pubblica del Post Incident Report di Microsoft del 20 novembre 2026, un difetto latente specifico di una configurazione di Exchange Online (e non presente nelle installazioni standard di Windows) ha fatto sì che i server gateway di rete di Microsoft 365 utilizzati da Exchange Online smettessero di rispondere sotto carico.[4]

Il rapporto indica che tre condizioni operative combinate hanno fatto emergere il difetto: la riduzione della capacità di produzione dovuta a una manutenzione programmata, lo spostamento del traffico di Microsoft Teams verso i gateway di Exchange Online e il picco di traffico nel Nord America.[4] La successiva redistribuzione automatica del traffico ha poi propagato il carico ai server rimasti integri in tutto il mondo, interrompendo l'accesso alle caselle di posta di Exchange Online e le funzionalità dipendenti in Copilot, Teams, SharePoint Online, OneDrive for Business, Defender, Purview, Fabric, Intune, Planner, Power Apps, To Do, Power BI e Universal Print.[4]

Microsoft ha esteso a 48 ore la finestra di ripetizione della consegna delle email di Exchange Online, così che i messaggi in coda non vengano restituiti come non recapitabili. Ha inoltre confermato che l'impatto attivo sui clienti è terminato il 13 novembre alle ore 16:10 e ha pubblicato gli aggiornamenti finali per i clienti il 14 novembre alle ore 04:15.[4] Gli interventi di risoluzione pianificati nel rapporto mirano al CY26 Q4 e al CY27 Q1, e includono l'isolamento dei pool di gateway di rete per carico di lavoro, la limitazione del failover di Teams alle regioni interessate e l'ampliamento dei test di carico di picco.[4]

## Notizie sul 'Code Red' di Microsoft 365

Microsoft 365 ha ricevuto nuova attenzione il 24 e 25 novembre 2026, dopo che Reuters ha riferito, citando memo interni, che Microsoft ha dichiarato un 'Code Red' per riorganizzare il modo in cui previene e gestisce i grandi disservizi.[5][7] Secondo la copertura dell'esclusiva Reuters da parte di The Next Web e 9to5Mac, Jason Henderson, presidente di M365 Core, ha descritto il disservizio come l'incidente con il maggiore impatto sui clienti nella storia di Exchange Online e ha affermato che il 'Code Red' ha reso l'impegno la priorità assoluta del team.[5][6]

La stessa cronaca citava un memo di Amanda Silver, vicepresidente corporate, che descriveva una 'nebbia di guerra' durante la risposta all'incidente: i responsabili si sono scambiati più di 11.000 messaggi in 11 chat di Teams, mentre i dati diagnostici restavano in sistemi di tracciamento interni separati.[5] 9to5Mac ha inoltre riferito che oltre l'80 percento dei server gateway non rispondeva nel momento di picco e che Microsoft sta lavorando per risolvere i futuri incidenti in meno di un'ora.[6] Microsoft non ha reso pubblici i memo interni integrali né un numero complessivo di utenti interessati.[5]

## Monitoraggio dello stato del servizio di Microsoft 365

Gli amministratori di Microsoft 365 possono verificare se un problema è un incidente noto consultando la pagina Stato del servizio nel centro di amministrazione di Microsoft 365, all'indirizzo admin.microsoft.com.[2] La documentazione Microsoft precisa che gli account assegnati al ruolo di Amministratore del supporto del servizio o di Amministratore helpdesk possono visualizzare direttamente nel centro di amministrazione gli aggiornamenti sullo stato del servizio.[2]

Se utenti o amministratori non riescono ad accedere al centro di amministrazione di Microsoft 365 durante un disservizio, Microsoft invita a consultare la pagina pubblica di stato del servizio per i problemi noti di accesso e a seguire @MSFT365status su X per gli aggiornamenti su alcuni eventi selezionati.[2]

## Domande frequenti

### Perché Outlook, Teams e Copilot sono stati colpiti contemporaneamente durante il disservizio di Microsoft 365 del 12 novembre 2026?

Secondo una copia pubblica del Post Incident Report di Microsoft del 20 novembre 2026 (EX1550543/MO1550821), un difetto latente ha causato il guasto dei server gateway di rete di Exchange Online sotto la combinazione di manutenzione, spostamento del traffico di Teams e carico di picco nel Nord America. Ne sono derivate interruzioni di Exchange Online e delle funzionalità dipendenti in Teams, Copilot, SharePoint, OneDrive e altri servizi di Microsoft 365. [4]

### Dove possono verificare gli utenti e gli amministratori lo stato dei disservizi di Microsoft 365?

Gli amministratori possono consultare la pagina Stato del servizio nel centro di amministrazione di Microsoft 365 (admin.microsoft.com). Se l'accesso al centro di amministrazione non è disponibile, Microsoft consiglia di consultare la pagina pubblica di stato del servizio o @MSFT365status su X. [2]

### Che cos'è il 'Code Red' di Microsoft 365 riportato nel novembre 2026?

Il 24 novembre 2026 Reuters ha riferito, citando memo interni, che Microsoft ha dichiarato un 'Code Red', ovvero un impegno ingegneristico a priorità massima per migliorare la prevenzione dei disservizi, la diagnostica e la velocità di ripristino dopo il disservizio di Exchange Online del 12-13 novembre. I memo interni integrali non sono stati resi pubblici. [5][6][7]

### Quali soluzioni a lungo termine sono elencate nel Post Incident Report di Microsoft del 20 novembre 2026?

La copia pubblica del rapporto elenca interventi ingegneristici previsti per il CY26 Q4 e il CY27 Q1, tra cui l'isolamento dei pool di capacità dei gateway di rete per carico di lavoro, la limitazione del failover di Teams alle regioni interessate, la correzione della cascata di traffico tra regioni e l'ampliamento dei test di carico di picco. [4]

## Frasi citabili

- Una copia pubblica del Post Incident Report di Microsoft del 2026-11-20 (EX1550543/MO1550821) afferma che un difetto latente nei server gateway di Exchange Online ha causato il disservizio del 2026-11-12, che ha interessato Exchange Online e i servizi dipendenti di Microsoft 365. [4]
- Microsoft ha confermato che l'impatto attivo sui clienti è terminato il 2026-11-13 alle ore 16:10 e ha pubblicato gli aggiornamenti finali sull'incidente il 2026-11-14 alle ore 04:15. [4]
- Il 2026-11-24 Reuters ha riferito, citando memo interni, che Microsoft ha dichiarato un 'Code Red' dopo il disservizio; Microsoft non ha pubblicato i memo interni integrali né il numero complessivo di utenti interessati. [5][6][7]
- Gli amministratori di Microsoft 365 possono monitorare gli incidenti noti tramite la pagina Stato del servizio nel centro di amministrazione di Microsoft 365 (admin.microsoft.com), la pagina pubblica di stato del servizio o @MSFT365status su X. [2]

## Fonti

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (verificato 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (verificato 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (verificato 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). pubblicato 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (verificato 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. pubblicato 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (verificato 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. pubblicato 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (verificato 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). pubblicato 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (verificato 2026-11-25; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Microsoft 365." Versione e0d3229f, 2026-11-25. https://mimirwiki.com/it/wiki/microsoft-365

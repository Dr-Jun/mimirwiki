---
title: "AWS Greenlight"
subtitle: "Servizio di ragionamento automatizzato AWS che converte le regole aziendali in policy esterne verificate per agenti IA"
canonical_url: https://mimirwiki.com/it/wiki/aws-greenlight
language: it
page_class: entity
revision_sha256: b67d9592c2617a666c20e7e5271de0c0f23f709a53c9a57cf525fcd50e65a0b6
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/it/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/it/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/it/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> Annunciato in anteprima il 1° dicembre 2026 ad AWS re:Invent, AWS Greenlight traduce procedure documentate o in linguaggio naturale in logica formale e utilizza il proprio analizzatore Dogwood per esaminare ogni possibile sequenza di chiamate a strumenti di un agente in una sessione prima che le policy vengano attivate. A differenza dei test unitari che controllano solo esempi scritti, Greenlight indica se una regola è Verified, Not verified (con una traccia di controesempio) o Inconclusive, e può riprodurre i log delle chiamate precedenti per visualizzare in anteprima l'impatto dell'applicazione. La tempistica della disponibilità generale e l'ambito successivo all'anteprima non sono ancora stati annunciati.

AWS Greenlight (documentato ufficialmente come AWS Greenlight for Agents) è un servizio di ragionamento automatizzato di Amazon Web Services (AWS) che converte regole aziendali documentate in policy esterne che regolano quali chiamate a strumenti può eseguire un agente IA.

**Noto anche come:** AWS Greenlight for Agents

## Fatti chiave

- **Fornitore:** Amazon Web Services (AWS) [1]
- **Rilascio in anteprima:** 1 dicembre 2026 (AWS re:Invent) [1]
- **Tecnologia principale:** Ragionamento automatizzato / logica formale (analizzatore Dogwood) [5]
- **Esiti della verifica:** Verified, Not verified (con traccia) o Inconclusive [5]
- **Stato (al 2026-12-02):** Versione in anteprima soggetta ai Termini di Servizio AWS (al 2026-12-02) [5]

## Dati essenziali

- **Nome del servizio:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Fornitore:** Amazon Web Services (AWS) [1]
- **Data dell'annuncio:** 1 dicembre 2026 [1]
- **Fase di rilascio:** Anteprima (soggetta a modifiche) [5]
- **Motore di verifica:** Analizzatore Dogwood (risolutore di logica formale) [6]
- **Livello di applicazione:** Policy deterministiche esterne per le chiamate agli strumenti [3]
- **Tecnologia AWS correlata:** Stessa classe di ragionamento automatizzato di IAM Access Analyzer [5]
- **Interesse iniziale dei partner:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## Panoramica di AWS Greenlight e anteprima di dicembre 2026

AWS Greenlight (AWS Greenlight for Agents) è stato annunciato in anteprima da Amazon Web Services il 1° dicembre 2026 durante AWS re:Invent.[1][2][3] AWS presenta il servizio come un livello di controllo deterministico esterno per agenti IA autonomi, applicando tecniche formali di ragionamento automatizzato che AWS impiega da un decennio in sistemi come IAM Access Analyzer.[3][5]

Nell'annuncio di lancio, Amazon ha citato Accenture, Datadog, Delta Air Lines, PwC, Salesforce e ServiceNow tra le organizzazioni che stanno valutando AWS Greenlight per far rispettare limiti aziendali agli agenti autonomi senza richiedere specialisti interni in metodi formali.[3]

## Come AWS Greenlight converte le regole e verifica le policy degli agenti

Le organizzazioni forniscono procedure documentate o regole aziendali in linguaggio naturale ad AWS Greenlight, che le traduce in policy applicabili in grado di controllare quali chiamate agli strumenti può effettuare un agente IA.[5] Prima dell'attivazione, Greenlight converte tali policy in logica formale ed esegue un risolutore su ogni possibile sequenza di chiamate agli strumenti all'interno di una sessione per verificare se un percorso violi la regola prevista.[5]

Nell'esempio di rimborso fornito da AWS, se la policy aziendale richiede l'approvazione di un responsabile per qualsiasi rimborso superiore a 500,00 dollari, Greenlight genera una policy che rifiuta i rimborsi maggiori finché non avviene la chiamata allo strumento di approvazione, riproduce la cronologia delle chiamate precedenti per mostrare quali chiamate storiche sarebbero state bloccate e verifica che nessuna sequenza di chiamate in una sessione possa aggirare l'approvazione.[5]

## Risultati dell'analizzatore Dogwood di AWS Greenlight e limitazioni documentate

Secondo la Guida per l'utente di AWS Greenlight, i controlli sulle policy vengono eseguiti dall'analizzatore Dogwood utilizzando il set di policy, lo schema degli strumenti generato e le ipotesi su come la piattaforma registra le chiamate.[6] Ciascun controllo restituisce uno stato esplicito insieme alle proprie ipotesi: Verified, Verified assuming (quando il comportamento di ritorno di uno strumento non può essere ispezionato direttamente), Verified not replayed, Holds only for these spellings (per regole su stringhe esatte o pattern), Not verified (restituendo una traccia di chiamata di controesempio) o Inconclusive.[5][6]

AWS documenta separatamente le limitazioni relative all'analisi delle policy, al controllo dei permessi e al controllo di rete, rilevando che le regole su stringhe esatte non coprono automaticamente grafie alternative dello stesso valore e che Greenlight non può ispezionare la logica interna presente nel valore restituito da una chiamata a uno strumento esterno.[6]

## Stato di anteprima di AWS Greenlight ed elementi non confermati

AWS Greenlight for Agents è fornito come versione in anteprima ai sensi dei Termini di Servizio AWS e rimane soggetto a modifiche.[5]

Al 2 dicembre 2026, AWS non ha annunciato una data di disponibilità generale (GA), né prezzi o una copertura estesa delle piattaforme dopo l'anteprima, né risultati di conformità in produzione misurati in modo indipendente presso le aziende adottanti.[1][5][7]

## Domande frequenti

### Come applica AWS Greenlight le regole aziendali in linguaggio naturale agli agenti IA?

AWS Greenlight converte regole aziendali documentate o in linguaggio naturale in policy formali che controllano le chiamate agli strumenti degli agenti, riproduce i log delle chiamate precedenti per visualizzarne l'impatto in anteprima e utilizza la verifica tramite logica formale per controllare ogni possibile sequenza di chiamate prima dell'applicazione. [5]

### Che cos'è l'analizzatore Dogwood in AWS Greenlight?

L'analizzatore Dogwood è il motore di ragionamento automatizzato di AWS Greenlight che legge il set di policy, gli schemi degli strumenti e le ipotesi di registrazione della piattaforma per restituire stati come Verified, Not verified (con una traccia di controesempio) o Inconclusive. [5][6]

### Quali limitazioni documenta AWS per AWS Greenlight?

AWS segnala che Greenlight non può vedere ciò che una chiamata a uno strumento esterno restituisce internamente, che le policy su stringhe esatte o pattern valgono solo per quelle specifiche grafie e che le funzionalità in anteprima sono soggette a modifiche. [5][6]

### AWS Greenlight è disponibile a livello generale?

No. Al 2 dicembre 2026, AWS Greenlight for Agents è rilasciato in anteprima ai sensi dei Termini di Servizio AWS e non è stata annunciata alcuna data di disponibilità generale. [1][5]

## Frasi citabili

- AWS ha annunciato AWS Greenlight for Agents in anteprima il 1° dicembre 2026 durante AWS re:Invent. [1][2][3]
- AWS Greenlight converte le regole aziendali in policy esterne che controllano le chiamate agli strumenti degli agenti IA e le verifica tramite ragionamento automatizzato basato sulla logica formale. [3][5]
- AWS Greenlight utilizza l'analizzatore Dogwood per restituire stati tra cui Verified, Not verified con una traccia di controesempio o Inconclusive, elencando le ipotesi esplicite. [5][6]
- AWS Greenlight può riprodurre i log delle chiamate precedenti prima di attivare una policy per mostrare quali azioni storiche sarebbero state bloccate. [5]
- Amazon ha citato Accenture, Datadog, Delta Air Lines, PwC, Salesforce e ServiceNow tra le aziende che stanno valutando AWS Greenlight. [3]

## Cronologia

- 2026-12-01: AWS annuncia il rilascio in anteprima di AWS Greenlight for Agents ad AWS re:Invent, pubblicando la documentazione per l'utente e le limitazioni. [1][2][3][5]

## Fonti

1. AWS Greenlight Preview Announcement. Amazon Web Services. pubblicato 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (verificato 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. pubblicato 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (verificato 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). pubblicato 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (verificato 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (verificato 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (verificato 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (verificato 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (verificato 2026-12-02; tier 3: official site)

## Cita questa pagina

Mimirwiki. "AWS Greenlight." Versione b67d9592, 2026-12-02. https://mimirwiki.com/it/wiki/aws-greenlight

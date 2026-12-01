---
title: "AWS Transform"
subtitle: "Servizio agentico di migrazione al cloud e modernizzazione continua del software di Amazon Web Services"
canonical_url: https://mimirwiki.com/it/wiki/aws-transform
language: it
page_class: entity
revision_sha256: 1489faec0c280285ebdd9b6ac43d79e9ba55978df4291fd7639d771b960cb77e
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/aws-transform.md
  txt: https://mimirwiki.com/it/wiki/aws-transform.txt
  json: https://mimirwiki.com/it/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/it/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform è un servizio AWS per la migrazione al cloud di carichi legacy, la modernizzazione di mainframe e Windows e la risoluzione continua del debito tecnico nei repository GitHub, GitLab e Bitbucket. La modernizzazione continua ha raggiunto la disponibilità generale il 3 agosto 2026 e gli aggiornamenti di re:Invent di novembre 2026 hanno aggiunto la migrazione centrata sulle applicazioni, i collegamenti agli eventi del ciclo di vita di AWS Health, un agente di compilazione mainframe in anteprima e il supporto ad Amazon EBS Adaptive Volumes (gp3a e io2a) il 30 novembre 2026.

AWS Transform è un servizio agentico di migrazione al cloud e modernizzazione del software di Amazon Web Services (AWS) che aiuta le aziende a migrare carichi di lavoro legacy dai data center, modernizzare applicazioni mainframe e Windows, nonché analizzare e correggere continuamente il debito tecnico nei repository di codice. Il 15 giugno 2026, AWS ha introdotto un'anteprima della modernizzazione continua in AWS Transform, che ha raggiunto la disponibilità generale il 3 agosto 2026 nelle regioni AWS supportate con integrazione per repository GitHub, GitLab e Bitbucket. Prima e durante AWS re:Invent nel novembre 2026, AWS ha ampliato AWS Transform con la migrazione centrata sulle applicazioni lungo l'intero ciclo di vita, l'onboarding OAuth e l'integrazione con gli eventi del ciclo di vita di AWS Health, un agente di compilazione in anteprima per la modernizzazione mainframe compatibile con gli agenti di codifica Model Context Protocol (MCP) e il supporto ad Amazon EBS Adaptive Volumes per le istanze di test e cutover di migrazione.

**Noto anche come:** Amazon Web Services Transform, Modernizzazione continua di AWS Transform

## Fatti chiave

- **Fornitore:** Amazon Web Services (AWS) [5]
- **Modernizzazione continua:** Anteprima il 15 giugno 2026; disponibilità generale il 3 agosto 2026 [5]
- **Host di codice supportati:** GitHub, GitLab e Bitbucket (con onboarding OAuth) (al 2026-12-01) [1]
- **Aggiornamento del 29 nov. 2026:** Agente di compilazione per modernizzazione mainframe (anteprima, compatibile MCP) (al 2026-12-01) [2]
- **Aggiornamento del 30 nov. 2026:** Amazon EBS Adaptive Volumes (gp3a, io2a) per test e cutover (al 2026-12-01) [2]

## Dati essenziali

- **Sviluppatore:** Amazon Web Services (AWS) [5]
- **Categoria di servizio:** Migrazione al cloud e modernizzazione continua del codice [6]
- **Carichi di lavoro principali:** Migrazioni da data center, mainframe, Windows e codebase aziendali [6]
- **Connettori di repository:** Organizzazioni GitHub, gruppi GitLab, workspace Bitbucket [5]
- **Interfacce:** Applicazione web, CLI, Kiro Power e agenti di codifica compatibili con MCP [2]
- **Integrazione di sicurezza:** AWS Security Agent ed eventi pianificati del ciclo di vita (PLE) di AWS Health [1]

## Funzionalità di modernizzazione continua di AWS Transform

**AWS Transform** ha introdotto la modernizzazione continua in anteprima il 15 giugno 2026 e l'ha rilasciata in disponibilità generale il 3 agosto 2026 in tutte le regioni AWS in cui AWS Transform è supportato.[5][6] La funzionalità si collega a organizzazioni GitHub, gruppi GitLab e workspace Bitbucket per eseguire analisi su richiesta o pianificate sui repository aziendali alla ricerca di debito tecnico, problemi di sicurezza (integrati con AWS Security Agent), preparazione agentica, preparazione alla modernizzazione e criteri personalizzati.[5][6]

Quando è disponibile una correzione, **AWS Transform** esegue l'analisi e le modifiche al codice all'interno dell'account AWS del cliente e apre pull request o merge request contenenti aggiornamenti convalidati per la revisione umana.[5] Prima di AWS re:Invent, il 19 novembre 2026, AWS ha semplificato l'onboarding con connessioni OAuth e creazione automatica dei ruoli di esecuzione, consolidato le correzioni in un'unica pull request per repository, aggiunto definizioni di trasformazione personalizzate (competenze) e collegato direttamente al codice interessato gli eventi pianificati del ciclo di vita (PLE) di **AWS Health**, come gli avvisi di fine supporto dei runtime AWS Lambda.[1]

## Migrazione centrata sulle applicazioni e agente di compilazione mainframe di AWS Transform

Il 19 novembre 2026, AWS ha esteso **AWS Transform** con la migrazione centrata sulle applicazioni lungo l'intero ciclo di vita, consentendo ai team di individuare confini e dipendenze delle applicazioni, oltre a pianificare, migrare, convalidare e monitorare applicazioni aziendali anziché gestire singoli server in modo isolato.[4]

Il 29 novembre 2026, **AWS Transform for mainframe** ha introdotto un'anteprima dell'agente di compilazione per la modernizzazione senza costi aggiuntivi nelle regioni supportate.[2] Partendo da requisiti approvati e da un'architettura revisionata da un architetto, l'agente automatizza la costruzione di una singola funzione aziendale o di un'applicazione completamente modernizzata, consegna il codice generato e un report sulla copertura dei requisiti su Amazon S3 e può essere avviato dall'app web AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor o da qualsiasi agente di codifica che supporti il Model Context Protocol (MCP).[2]

## Supporto di AWS Transform per Amazon EBS Adaptive Volumes

Secondo il registro ufficiale delle modifiche di **AWS Transform** del 30 novembre 2026, AWS Transform for migrations ha aggiunto il supporto ad **Amazon EBS Adaptive Volumes** per le istanze di test e cutover della migrazione.[2][3] I team possono scegliere i tipi di volume General Purpose SSD Adaptive (`gp3a`) o Provisioned IOPS SSD Adaptive (`io2a`) direttamente nei modelli di avvio, in modo che la fatturazione segua lo spazio di archiviazione effettivamente utilizzato anziché la capacità allocata.[2]

La copertura di settore su AWS re:Invent 2026 pubblicata da IT Pro ha segnalato questo rilascio come parte della più ampia spinta di AWS verso la modernizzazione aziendale durante la conferenza.[7]

## Ambito e dettagli non confermati di AWS Transform

Le tempistiche delle funzionalità e i dettagli tecnici in questo articolo su **AWS Transform** provengono da annunci sull'AWS DevOps Blog, comunicati AWS What's New, registro delle modifiche e cronologia dei documenti della Guida per l'utente di AWS Transform e articoli di IT Pro verificati al 1 dicembre 2026.[1][2][3][4][5][6][7] I risultati di migrazione specifici dei clienti, i benchmark indipendenti sul risparmio sui costi e le date di disponibilità generale per l'anteprima dell'agente di compilazione per la modernizzazione mainframe restano non confermati al 1 dicembre 2026.[2]

## Domande frequenti

### Quanto della migrazione e della gestione del debito tecnico può automatizzare AWS Transform?

AWS Transform automatizza su richiesta o su pianificazione l'analisi di debito tecnico, sicurezza e preparazione sull'intero repository, genera pull request di correzione convalidate nell'account AWS del cliente per la revisione umana, raggruppa i server in flussi di migrazione centrati sulle applicazioni e, in anteprima, compila codice mainframe modernizzato con report sulla copertura dei requisiti. [1][2][4][5]

### Quando ha raggiunto la disponibilità generale la modernizzazione continua di AWS Transform?

AWS ha annunciato la modernizzazione continua in anteprima il 15 giugno 2026 e l'ha lanciata in disponibilità generale il 3 agosto 2026 in tutte le regioni AWS in cui AWS Transform è supportato. [5][6]

### Che cosa ha aggiunto AWS Transform il 29 e il 30 novembre 2026?

Il 29 novembre 2026, AWS Transform for mainframe ha aggiunto un'anteprima dell'agente di compilazione per la modernizzazione compatibile con l'app web, Kiro e gli agenti di codifica compatibili con MCP. Il 30 novembre 2026, AWS Transform for migrations ha aggiunto il supporto ad Amazon EBS Adaptive Volumes (gp3a e io2a) per le istanze di test e cutover. [2]

### Quali piattaforme di codice sorgente e strumenti per sviluppatori si integrano con AWS Transform?

La modernizzazione continua di AWS Transform si collega a GitHub, GitLab e Bitbucket tramite OAuth. Gli sviluppatori possono inoltre operare tramite l'applicazione web AWS Transform, la CLI, Kiro Power e agenti di codifica compatibili con MCP. [1][2][5]

## Frasi citabili

- AWS ha introdotto la modernizzazione continua in AWS Transform in anteprima il 15 giugno 2026 e l'ha resa disponibile a livello generale il 3 agosto 2026. [5][6]
- La modernizzazione continua di AWS Transform si collega a GitHub, GitLab e Bitbucket tramite OAuth e apre pull request o merge request con correzioni convalidate eseguite nell'account AWS del cliente. [1][5]
- Il 19 novembre 2026, AWS Transform ha aggiunto la migrazione centrata sulle applicazioni per individuazione, pianificazione, migrazione, convalida e monitoraggio, insieme all'integrazione degli eventi pianificati del ciclo di vita di AWS Health. [1][4]
- Il 29 novembre 2026, AWS Transform for mainframe ha lanciato senza costi aggiuntivi un'anteprima dell'agente di compilazione per la modernizzazione che invia codice e un report di copertura ad Amazon S3. [2]
- L'agente di compilazione mainframe di AWS Transform può essere richiamato dall'app web AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor o qualsiasi agente di codifica compatibile con MCP. [2]
- Il 30 novembre 2026, AWS Transform for migrations ha aggiunto il supporto per Amazon EBS Adaptive Volumes (gp3a e io2a) nei modelli di avvio per le istanze di test e cutover. [2]

## Cronologia

- 2026-06-15: AWS annuncia l'anteprima della modernizzazione continua in AWS Transform per il rilevamento e la correzione autonomi del debito tecnico. [6]
- 2026-08-03: La modernizzazione continua di AWS Transform raggiunge la disponibilità generale nelle regioni AWS supportate. [5]
- 2026-11-19: AWS presenta gli aggiornamenti di re:Invent 2026 tra cui migrazione centrata sulle applicazioni, onboarding dei repository tramite OAuth, competenze personalizzate e integrazione degli eventi del ciclo di vita di AWS Health. [1][4]
- 2026-11-29: AWS Transform for mainframe lancia un'anteprima dell'agente di compilazione per la modernizzazione compatibile con agenti di codifica MCP. [2]
- 2026-11-30: AWS Transform for migrations aggiunge il supporto ad Amazon EBS Adaptive Volumes (gp3a e io2a) per le istanze di test e cutover. [2]

## Fonti

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. pubblicato 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (verificato 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. pubblicato 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (verificato 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. pubblicato 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (verificato 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. pubblicato 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (verificato 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. pubblicato 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (verificato 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. pubblicato 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (verificato 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. pubblicato 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (verificato 2026-12-01; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "AWS Transform." Versione 1489faec, 2026-12-01. https://mimirwiki.com/it/wiki/aws-transform

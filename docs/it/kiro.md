---
title: "Kiro"
subtitle: "Suite di sviluppo software con IA agentica di Amazon Web Services che comprende IDE, VS Code, CLI, Web, mobile e Shared Kiro Crew"
canonical_url: https://mimirwiki.com/it/wiki/kiro
language: it
page_class: entity
revision_sha256: 2d1cc5721c30f16f4ddb36163dcb35708129c4c85413d569a21b504682838b9d
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/kiro.md
  txt: https://mimirwiki.com/it/wiki/kiro.txt
  json: https://mimirwiki.com/it/wiki/kiro.json
  jsonld: https://mimirwiki.com/it/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiro è la suite di sviluppo software con IA agentica di AWS su IDE, VS Code, CLI, Web, mobile e Kiro Crew. Il 30 novembre e il 1° dicembre 2026, AWS ha lanciato Shared Kiro Crew per spazi di lavoro di team con memoria condivisa e attribuzione per utente, sincronizzazione della memoria tra dispositivi e gestione aziendale in disponibilità generale con policy in Kiro Governance Language (KGL) e metriche OpenTelemetry.

Kiro è una suite di sviluppo software con IA agentica sviluppata da Amazon Web Services (AWS) che comprende un Kiro IDE autonomo, un'estensione nativa per Visual Studio Code, un'interfaccia a riga di comando (CLI), Kiro Web, app per iOS e Android e uno spazio di lavoro persistente per agenti chiamato Kiro Crew. La piattaforma combina sviluppo guidato da specifiche, file steering, integrazioni Model Context Protocol (MCP), flussi di lavoro e memoria cross-dispositivo affinché gli agenti IA possano pianificare, implementare e testare il codice tra una sessione e l'altra. Il 30 novembre e il 1° dicembre 2026 durante AWS re:Invent, AWS ha introdotto Shared Kiro Crew (versione 0.14.0) per la collaborazione in team, la sincronizzazione della memoria a livello di account tra client e la disponibilità generale della gestione aziendale di Kiro con Kiro Governance Language (KGL) e osservabilità OpenTelemetry.

**Noto anche come:** AWS Kiro, Kiro IDE, Kiro Crew

## Fatti chiave

- **Sviluppatore:** Amazon Web Services (AWS) [1]
- **Client supportati:** Kiro IDE, estensione VS Code, CLI, Web, iOS, Android, Kiro Crew (al 2026-12-01) [1]
- **Shared Kiro Crew:** Versione 0.14.0 rilasciata dal 30 nov. al 1° dic. 2026 con chiave API Crew (al 2026-12-01) [2]
- **Governance aziendale:** Disponibile dal 1° dic. 2026 con policy-as-code KGL e metriche OpenTelemetry (al 2026-12-01) [3]
- **Estensione VS Code:** Disponibilità generale il 20 nov. 2026 su macOS, Windows e Linux [6]

## Dati essenziali

- **Sviluppatore:** Amazon Web Services (AWS) [1]
- **Categoria:** Ambiente di sviluppo software con IA agentica [1]
- **Componenti principali:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, Mobile, Kiro Crew [1]
- **Formato spazio di lavoro:** Cartella .kiro condivisa (specifiche, file steering, skill, hook, MCP) [6]
- **Linguaggio di policy:** Kiro Governance Language (KGL) [3]
- **Osservabilità:** Metriche OpenTelemetry ed eventi in tempo reale con abilitazione VPC [3]

## Suite di prodotti Kiro ed estensione VS Code

**Kiro** è una piattaforma di sviluppo con IA di Amazon Web Services progettata per supportare sia modifiche interattive rapide (sessioni vibe) sia lo sviluppo strutturato guidato da specifiche che traduce le richieste di funzionalità in requisiti, documenti di progettazione e liste di attività tracciabili.[1][6] Nel corso del 2026, AWS ha ampliato Kiro includendo Kiro IDE, Kiro CLI, Kiro Web, Kiro per iOS e Android e Kiro Crew, insieme a bot Kiro persistenti che mantengono i propri thread, memoria e spazio di lavoro per attività continue come revisioni del codice e triage dei problemi.[1]

Il 20 novembre 2026, AWS ha reso **Kiro for VS Code** disponibile a livello generale su macOS, Windows e Linux tramite VS Code Marketplace e Open VSX su tutti i piani Kiro senza modificare la fatturazione.[6] Kiro for VS Code legge la stessa cartella di progetto `.kiro` di Kiro IDE, consentendo ai team di condividere specifiche, file steering, skill, hook, power e configurazioni dei server MCP tra diversi editor.[6]

## Kiro Crew per team e spazi di lavoro condivisi

Il 30 novembre e il 1° dicembre 2026, AWS ha presentato **Shared Kiro Crew** (Kiro Crew versione 0.14.0), estendendo Kiro Crew da ambiente persistente per singolo sviluppatore a spazio di lavoro condiviso per un intero team di ingegneria.[1][2][5] In un crew condiviso, i colleghi condividono memoria, skill, pianificazioni, webhook, strumenti collegati, permessi degli strumenti e un budget di inferenza, mentre i singoli sviluppatori mantengono sessioni private separate per il lavoro personale.[2]

Ogni crew condiviso viene eseguito sull'hardware scelto dal cliente con la propria identità utilizzando una chiave API Crew creata nella Console AWS, in modo che l'utilizzo venga fatturato sulla postazione del crew anziché a un singolo utente.[5] Ogni assegnazione di attività, correzione e approvazione all'interno di un crew condiviso è attribuita alla persona che l'ha eseguita e la Console AWS mostra lo stato di integrità del crew, l'ultimo heartbeat e il numero di utenti connessi.[2][5]

## Sincronizzazione della memoria Kiro su tutto l'account

Dopo l'introduzione nell'ottobre 2026 della memoria locale in Kiro IDE e CLI, AWS ha lanciato la sincronizzazione della memoria **Kiro** a livello di account il 30 novembre e il 1° dicembre 2026.[4][5] Mentre i file steering memorizzano regole esplicite scritte dagli sviluppatori, la memoria Kiro registra convenzioni, comandi del repository e correzioni apprese durante il lavoro.[4][6]

Con la sincronizzazione dell'account abilitata (incluse le sessioni locali V3 di CLI 3.8.0 e Kiro IDE), le memorie seguono lo sviluppatore tra macchine diverse, Kiro Web, Kiro per iOS e Android e Kiro Crew, e possono essere cercate, filtrate, importate, esportate o eliminate da Kiro Web.[4][5] Per i profili gestiti tramite AWS IAM Identity Center o un provider di identità esterno, un amministratore deve prima abilitare la sincronizzazione della memoria dell'account.[5]

## Gestione aziendale Kiro, KGL e osservabilità

Il 1° dicembre 2026, AWS ha lanciato la **gestione aziendale Kiro** in disponibilità generale, abilitata per impostazione predefinita per i nuovi clienti Kiro e disponibile su attivazione dalla console Kiro per i clienti esistenti.[3] Il rilascio si concentra su tre aree di governance: controlli granulari su profili, gruppi e utenti; policy as code tramite **Kiro Governance Language (KGL)** e API; e visibilità quasi in tempo reale attraverso metriche **OpenTelemetry** ed eventi in tempo reale con abilitazione VPC.[3]

Gli amministratori possono consentire, negare o richiedere la conferma dello sviluppatore per specifici modelli IA, registri e strumenti MCP approvati, ricerca e recupero web, comandi shell, letture e scritture di file, distribuzione di file steering, subagenti, memoria, sessioni cloud, regole sandbox, creazione di chiavi API, accesso tramite codice dispositivo, registrazione dei prompt e controlli dei costi.[3]

## Ambito di Kiro e dettagli non confermati

Le funzionalità, i numeri di versione e le date di rilascio in questo articolo su **Kiro** provengono dall'AWS News Blog e dai post ufficiali del blog e dai changelog di Kiro verificati il 1° dicembre 2026.[1][2][3][4][5][6] I tassi reali di adozione organizzativa, i benchmark indipendenti di produttività e i prezzi per livello di postazione aziendale per Shared Kiro Crew restano non confermati al 1° dicembre 2026.[2][5]

## Domande frequenti

### In che modo Shared Kiro Crew gestisce le conoscenze, i permessi e l'utilizzo del team?

In Shared Kiro Crew, i membri del team condividono memoria, skill, pianificazioni, webhook, strumenti collegati e un budget di inferenza in un unico spazio di lavoro, mantenendo separate le sessioni personali degli agenti. Ogni crew si connette con la propria chiave API Crew e fatturazione per postazione nella Console AWS, e ogni richiesta, correzione e approvazione viene registrata a nome del membro del team che l'ha effettuata. [2][5]

### Come applica le policy organizzative la gestione aziendale Kiro?

In disponibilità generale dal 1° dicembre 2026, la gestione aziendale Kiro consente agli amministratori di definire policy per organizzazione, gruppo e utente utilizzando Kiro Governance Language (KGL) e API. Le policy possono consentire, negare o richiedere conferma per modelli, server MCP, comandi shell, accesso ai file, memoria e controlli dei costi, insieme a metriche OpenTelemetry ed eventi in tempo reale. [3]

### Qual è la differenza tra i file steering di Kiro e la memoria Kiro?

I file steering memorizzano regole esplicite scritte e mantenute dagli sviluppatori, mentre la memoria acquisisce automaticamente preferenze, comandi del repository e correzioni scoperte durante le sessioni. Dal 30 novembre e 1° dicembre 2026, le memorie possono sincronizzarsi tra Kiro IDE, CLI, Web, app mobili e Kiro Crew. [4][5]

### I team possono combinare Kiro IDE e Visual Studio Code sullo stesso progetto?

Sì. Kiro for VS Code (in disponibilità generale dal 20 novembre 2026 su macOS, Windows e Linux) legge la stessa cartella .kiro di Kiro IDE, quindi specifiche, file steering, skill, hook, power e configurazioni dei server MCP funzionano in modo bidirezionale senza modifiche. [6]

## Frasi citabili

- AWS ha lanciato Kiro for VS Code in disponibilità generale il 20 novembre 2026 per macOS, Windows e Linux, condividendo la stessa cartella di progetto .kiro di Kiro IDE. [6]
- Shared Kiro Crew (versione 0.14.0) consente a un team di ingegneria di condividere uno spazio di lavoro persistente per agenti, memoria, skill, strumenti collegati e budget di inferenza attribuendo ogni azione al suo autore. [2][5]
- Un Shared Kiro Crew si connette tramite una chiave API Crew configurata nella Console AWS e dispone di una propria postazione fatturata separata dalle postazioni dei singoli sviluppatori. [5]
- La sincronizzazione della memoria Kiro a livello di account collega Kiro IDE, Kiro CLI (3.8.0), Kiro Web, Kiro per iOS e Android e Kiro Crew, richiedendo l'attivazione da parte dell'amministratore per IAM Identity Center o provider di identità esterni. [4][5]
- La gestione aziendale Kiro ha raggiunto la disponibilità generale il 1° dicembre 2026 con policy-as-code Kiro Governance Language (KGL), controlli granulari su profili, gruppi e utenti e osservabilità OpenTelemetry. [3]
- La gestione aziendale Kiro è abilitata per impostazione predefinita per i nuovi clienti Kiro e disponibile su attivazione in console per i clienti esistenti al 1° dicembre 2026. [3]

## Cronologia

- 2026-10-01: AWS introduce funzionalità di memoria locale in Kiro IDE e Kiro CLI. [4]
- 2026-11-20: AWS lancia Kiro for VS Code in disponibilità generale su macOS, Windows e Linux tramite VS Code Marketplace e Open VSX. [6]
- 2026-11-30: Ad AWS re:Invent, AWS presenta Shared Kiro Crew (0.14.0), la sincronizzazione della memoria in Kiro CLI 3.8.0 e la gestione della memoria in Kiro Web. [1][5]
- 2026-12-01: Kiro pubblica annunci dettagliati per Shared Kiro Crew, la sincronizzazione della memoria cross-dispositivo e la disponibilità generale della gestione aziendale Kiro con KGL e OpenTelemetry. [2][3][4]

## Fonti

1. AWS builds new paths from idea to app for developers. AWS News Blog. pubblicato 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (verificato 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). pubblicato 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (verificato 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). pubblicato 2026-12-01. https://kiro.dev/blog/enterprise-management/ (verificato 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). pubblicato 2026-12-01. https://kiro.dev/blog/memory/ (verificato 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). pubblicato 2026-11-30. https://kiro.dev/changelog/ (verificato 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). pubblicato 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (verificato 2026-12-01; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Kiro." Versione 2d1cc572, 2026-12-01. https://mimirwiki.com/it/wiki/kiro

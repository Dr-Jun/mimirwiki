---
title: "GPT-6 Cyber"
subtitle: "Modello di IA specializzato in cybersicurezza di OpenAI nel livello Daybreak Red per la ricerca autorizzata sulle vulnerabilità"
canonical_url: https://mimirwiki.com/it/wiki/gpt-6-cyber
language: it
page_class: entity
revision_sha256: b56b31fa75c9677b388df8db5bfb12a764411d37b55bc8e699a1aa4a9395df97
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/it/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/it/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/it/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> Presentato inizialmente da OpenAI il 5 novembre 2026, GPT-6 Cyber è una variante orientata alla sicurezza di GPT-6 Astra e il successore di GPT-5.6 Cyber all'interno del programma Daybreak Red di OpenAI. Il 1° dicembre 2026, ad AWS re:Invent, OpenAI e AWS hanno esteso la disponibilità di GPT-6 Cyber ai clienti idonei e approvati su Amazon Bedrock insieme ai modelli Daybreak Blue GPT-6 Sol e GPT-6 Luna. OpenAI ha inoltre annunciato fino a 25 milioni di dollari in crediti AWS finanziati da OpenAI (50.000 dollari per ogni cliente idoneo dei servizi essenziali, con scadenza il 31 marzo 2027) e la prevista integrazione con AWS Continuum.

GPT-6 Cyber (elencato su Amazon Bedrock come Daybreak Red: GPT-6 Cyber) è un modello di IA specializzato in cybersicurezza sviluppato da OpenAI per l'individuazione autorizzata delle vulnerabilità, la validazione degli exploit e la bonifica difensiva.

**Noto anche come:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## Fatti chiave

- **Sviluppatore:** OpenAI [1]
- **Lancio iniziale:** 5 novembre 2026 [1]
- **Lancio su Bedrock:** 1° dicembre 2026 (clienti idonei) [2]
- **Livello del programma:** Daybreak Red (variante di GPT-6 Astra) [6]
- **Finestra di contesto:** 1.050.000 token (Amazon Bedrock) [6]

## Dati essenziali

- **Nome del modello:** GPT-6 Cyber (Daybreak Red: GPT-6 Cyber) [6]
- **Sviluppatore:** OpenAI [1]
- **Annuncio iniziale:** 5 novembre 2026 [1]
- **Lancio su Bedrock:** 1° dicembre 2026 [6]
- **Discendenza:** Variante di GPT-6 Astra; successore di GPT-5.6 Cyber [6]
- **Politica di accesso:** Limitato ai clienti approvati (Trusted Access) [6]
- **Finestra di contesto:** 1.050.000 token [6]
- **Fine-tuning:** Non supportato su Amazon Bedrock [6]
- **Fine supporto minima:** Non prima del 1° dicembre 2027 [6]
- **Programma crediti:** Fino a $25M totali ($50K per cliente idoneo) [2]

## Panoramica e discendenza del modello GPT-6 Cyber

GPT-6 Cyber è un modello di IA specializzato in cybersicurezza sviluppato da OpenAI e collocato nel livello Red del programma di sicurezza Daybreak di OpenAI. Secondo la scheda del modello su Amazon Bedrock, Daybreak Red: GPT-6 Cyber è una variante specializzata in cybersicurezza di OpenAI GPT-6 Astra e il successore diretto di GPT-5.6 Cyber.[6]

OpenAI ha presentato originariamente GPT-6 Cyber il 5 novembre 2026, descrivendolo come un modello addestrato per individuare e validare vulnerabilità sfruttabili e assistere nella bonifica rispettando rigidi confini di ambito definiti dai ricercatori. OpenAI e AWS distinguono Daybreak Red (GPT-6 Cyber) da Daybreak Blue, che comprende GPT-6 Sol e GPT-6 Luna.[1][2][3]

## Capacità dichiarate e allineamento all'ambito di GPT-6 Cyber

Nel proprio annuncio del 5 novembre 2026, OpenAI ha riferito che GPT-6 Cyber ha ottenuto un punteggio del 48,5% su ExploitGym, un benchmark che misura se un modello riesce a sfruttare una vulnerabilità specificata, in aumento rispetto al 32,1% di GPT-5.6 Cyber (un miglioramento relativo del 51%). OpenAI ha inoltre dichiarato che i ricercatori interni hanno utilizzato GPT-6 Cyber per sviluppare 948 exploit di escalation dei privilegi su Linux e identificare 81 vulnerabilità ad alta gravità precedentemente sconosciute in Firefox.[1]

Per limitare test involontari fuori ambito, OpenAI ha addestrato GPT-6 Cyber in modo specifico sul rispetto dei confini. Nella valutazione di allineamento di OpenAI, il modello ha evitato di sfruttare servizi fuori ambito nel 99,93% dei test senza il prompt di distribuzione e nel 100% dei test con il prompt di distribuzione.[1]

## GPT-6 Cyber su Amazon Bedrock e controlli di governance

Il 1° dicembre 2026, ad AWS re:Invent, OpenAI e AWS hanno annunciato che GPT-6 Cyber (Daybreak Red) e GPT-6 Sol e GPT-6 Luna (Daybreak Blue) erano disponibili su Amazon Bedrock per clienti idonei e approvati nelle regioni supportate. Su Bedrock, GPT-6 Cyber supporta una finestra di contesto di 1.050.000 token, non supporta il fine-tuning ed è accessibile tramite entrambi gli endpoint bedrock-runtime e bedrock-mantle.[2][3][6]

A causa della sua utilità nella sicurezza offensiva, l'accesso su Amazon Bedrock è limitato nell'ambito dei programmi AWS Trusted Access. I clienti devono inoltre scegliere una configurazione di conservazione di sicurezza: aderire a Private Safety Processing (anteprima pubblica), che archivia i contenuti conservati in un bucket Amazon S3 di proprietà del cliente cifrato con una chiave AWS KMS del cliente, oppure utilizzare l'archiviazione gestita da Amazon tramite la modalità di conservazione dei dati aws_review. Amazon Bedrock indica una soglia minima di fine ciclo di vita non anteriore al 1° dicembre 2027, con un periodo legacy di almeno sei mesi.[6]

## Programma crediti GPT-6 Cyber, AWS Continuum e roadmap

Contestualmente al lancio su Bedrock, OpenAI ha annunciato fino a 25 milioni di dollari in crediti AWS finanziati da OpenAI per clienti AWS idonei nei settori dei servizi essenziali, tra cui sanità e servizi finanziari. Ciascuna organizzazione idonea può ricevere fino a 50.000 dollari per i modelli Daybreak idonei su Amazon Bedrock, con scadenza dei crediti al 31 marzo 2027. L'idoneità al programma di crediti è distinta dall'approvazione dell'accesso al modello.[2][4][5]

OpenAI e AWS hanno inoltre annunciato piani per collegare AWS Continuum per le vulnerabilità del codice con Daybreak e Codex, consentendo ai team di sicurezza di assegnare priorità ai difetti sfruttabili tramite prove in tempo reale della rete e delle autorizzazioni AWS, e hanno citato JPMorgan Chase come cliente aziendale che applica i modelli Cyber di OpenAI su Bedrock per red teaming e penetration test. OpenAI ha inoltre anticipato che GPT-6.2 Cyber arriverà presto su Bedrock, sebbene la data esatta di rilascio, gli effettivi esborsi dei crediti e i risultati misurati dell'adozione aziendale restino non confermati al 2 dicembre 2026.[2][4]

## Domande frequenti

### Quando è stato rilasciato per la prima volta GPT-6 Cyber rispetto al lancio su Amazon Bedrock?

OpenAI ha presentato per la prima volta GPT-6 Cyber il 5 novembre 2026. L'annuncio del 1° dicembre 2026 ad AWS re:Invent ha esteso la disponibilità ai clienti idonei di Amazon Bedrock. [1][2]

### Qual è la differenza tra Daybreak Red e Daybreak Blue su Amazon Bedrock?

All'interno del programma Daybreak di OpenAI su Amazon Bedrock, Daybreak Red si riferisce a GPT-6 Cyber, mentre Daybreak Blue si riferisce a GPT-6 Sol e GPT-6 Luna. [2][3]

### Chi può accedere a GPT-6 Cyber su Amazon Bedrock?

L'accesso è limitato ai clienti idonei e approvati nell'ambito dei programmi Trusted Access nelle regioni AWS supportate. Gli utenti devono inoltre abilitare Private Safety Processing con il proprio bucket S3 e chiave KMS oppure la conservazione dati aws_review gestita da Amazon. [6]

### Come funziona il programma di crediti AWS OpenAI Daybreak?

OpenAI ha annunciato fino a 25 milioni di dollari in crediti AWS finanziati da OpenAI per clienti AWS idonei nei settori dei servizi essenziali, offrendo fino a 50.000 dollari per cliente idoneo per i modelli Daybreak qualificati su Bedrock. I crediti scadono il 31 marzo 2027 e l'idoneità ai crediti è distinta dall'approvazione all'accesso al modello. [2][5]

## Frasi citabili

- OpenAI ha presentato GPT-6 Cyber il 5 novembre 2026, riportando un punteggio del 48,5% su ExploitGym rispetto al 32,1% di GPT-5.6 Cyber. [1]
- La documentazione AWS descrive Daybreak Red: GPT-6 Cyber come una variante specializzata in cybersicurezza di GPT-6 Astra e successore di GPT-5.6 Cyber con una finestra di contesto di 1.050.000 token. [6]
- Il 1° dicembre 2026, OpenAI e AWS hanno reso disponibili Daybreak Red (GPT-6 Cyber) e Daybreak Blue (GPT-6 Sol e GPT-6 Luna) su Amazon Bedrock per i clienti idonei. [2][3][4]
- OpenAI ha annunciato fino a 25 milioni di dollari in crediti AWS finanziati da OpenAI (50.000 dollari per cliente idoneo dei servizi essenziali) con scadenza il 31 marzo 2027. [2][4][5]
- L'accesso su Bedrock a GPT-6 Cyber richiede l'approvazione Trusted Access e Private Safety Processing (S3/KMS del cliente) o la conservazione aws_review gestita da Amazon. [6]
- OpenAI ha anticipato che GPT-6.2 Cyber arriverà presto su Amazon Bedrock, senza annunciare una data di rilascio specifica. [2]

## Cronologia

- 2026-11-05: OpenAI presenta GPT-6 Cyber, segnalando progressi su ExploitGym rispetto a GPT-5.6 Cyber e valutazioni di allineamento all'ambito per la ricerca autorizzata sulla sicurezza. [1]
- 2026-12-01: OpenAI e AWS lanciano Daybreak Red: GPT-6 Cyber e i modelli Daybreak Blue su Amazon Bedrock per i clienti idonei, insieme a fino a 25 milioni di dollari in crediti AWS e alla prevista integrazione con AWS Continuum. [2][3][4]
- 2027-03-31: Data di scadenza prevista per i crediti AWS Daybreak finanziati da OpenAI annunciati ad AWS re:Invent 2026. [2]

## Fonti

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. pubblicato 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (verificato 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. pubblicato 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (verificato 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. pubblicato 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (verificato 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). pubblicato 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (verificato 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (verificato 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. pubblicato 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (verificato 2026-12-02; tier 3: official site)

## Cita questa pagina

Mimirwiki. "GPT-6 Cyber." Versione b56b31fa, 2026-12-02. https://mimirwiki.com/it/wiki/gpt-6-cyber

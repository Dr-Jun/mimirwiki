---
title: "AWS AI Factories"
subtitle: "Infrastruttura dedicata per l’IA, gestita da AWS e installata nei data center dei clienti"
canonical_url: https://mimirwiki.com/it/wiki/aws-ai-factories
language: it
page_class: entity
revision_sha256: 02fabc35b0ddc10e875cdedfe6ac4c6b0fc14404f8547baff6f416e3103ba3fe
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/it/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/it/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/it/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories è un’offerta di Amazon Web Services che installa hardware dedicato per l’IA e servizi AWS interamente gestiti nel data center del cliente. Il cliente fornisce spazio, alimentazione e raffreddamento, mentre AWS gestisce i cluster con acceleratori Trainium e GPU NVIDIA, la rete e Amazon Bedrock. Il 2 dicembre 2026 AWS ha aggiunto l’accesso on-premises ai modelli Claude di Anthropic e OpenAI tramite Amazon Bedrock.

AWS AI Factories è un servizio di infrastruttura gestita di Amazon Web Services (AWS) che installa e gestisce risorse AWS dedicate di calcolo, rete e archiviazione, oltre a servizi software per l’IA, presso un data center di proprietà del cliente o in colocation. Presentato il 2 dicembre 2025, il servizio utilizza lo spazio fisico, l’alimentazione elettrica e il raffreddamento forniti dal cliente. AWS gestisce l’hardware e i servizi secondo gli standard operativi e di sicurezza delle regioni AWS. Il 2 dicembre 2026 AWS ha annunciato la disponibilità on-premises dei modelli Claude di Anthropic e dei modelli OpenAI tramite Amazon Bedrock in AWS AI Factories, mantenendo l’inferenza, i prompt e le risposte generate all’interno della struttura del cliente. Separatamente, AWS e Anthropic hanno presentato Claude Managed Agents for Amazon Bedrock in anteprima pubblica in 14 regioni AWS.

**Noto anche come:** Amazon Web Services AI Factories, AI Factories

## Fatti chiave

- **Lancio iniziale:** 2025-12-02 [1]
- **Aggiunta dei modelli Claude e OpenAI:** 2026-12-02 [2]
- **Tempi di installazione:** Da 3 a 6 mesi circa dopo la consegna del sito ad AWS (al 2026-12-03) [4]
- **Isolamento di sicurezza:** Zero Operator Access di AWS Nitro v7 (al 2026-12-03) [6]
- **Modello tariffario:** Prezzi personalizzati in base alla valutazione di ciascun cliente (al 2026-12-03) [4]

## Dati essenziali

- **Fornitore:** Amazon Web Services (AWS) [1]
- **Sede di installazione:** Data center di proprietà del cliente o in colocation [4]
- **Responsabilità del cliente:** Spazio nel data center, alimentazione elettrica e raffreddamento [5]
- **Acceleratori per l’IA:** AWS Trainium (Trn3 e Trn4 UltraServers) e GPU NVIDIA (P6/P7 UltraServers) (al 2026-12-03) [4]
- **Principali servizi di IA:** Amazon Bedrock, Amazon SageMaker AI [4]
- **Partner per i modelli on-premises:** Anthropic (Claude) e OpenAI (la disponibilità varia in base all’area geografica) (al 2026-12-03) [2]
- **Rete:** Elastic Fabric Adapter (EFA), NVLink, punto di presenza (PoP) privato di AWS Direct Connect [4]
- **Servizi di archiviazione:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx for Lustre [4]
- **Accesso alla console:** Console di gestione AWS standard e API della regione AWS di riferimento [4]

## Panoramica e architettura di AWS AI Factories

AWS AI Factories è un servizio di infrastruttura dedicata per l’IA on-premises, lanciato da Amazon Web Services il 2 dicembre 2025 per imprese, settori regolamentati e organizzazioni del settore pubblico con requisiti rigorosi in materia di residenza e sovranità dei dati.[1][3] I clienti forniscono spazio fisico, alimentazione elettrica e raffreddamento in data center di loro proprietà o presso un fornitore di colocation. AWS installa e gestisce l’intero stack hardware e software in base agli accordi sui livelli di servizio (SLA) specifici di ciascun servizio.[4][5][6]

Ogni AWS AI Factory utilizza la stessa architettura di calcolo, rete e archiviazione progettata da AWS e impiegata nelle sue regioni pubbliche. Negli account AWS autorizzati del cliente, l’installazione compare accanto alle zone di disponibilità ed è accessibile dalla console di gestione AWS standard e tramite le API della regione di riferimento.[4] Tra gli acceleratori per l’IA elencati nelle domande frequenti di AWS figurano [AWS Trainium](https://mimirwiki.com/it/wiki/aws-trainium) (`Trn3 UltraServers` e `Trn4 UltraServers`) e le GPU [NVIDIA](https://mimirwiki.com/it/wiki/nvidia) (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers` e `P7-VeraRubin UltraServers`). Sono supportate anche le famiglie Amazon EC2 per uso generico (`M`) e quelle ottimizzate per il calcolo (`C`), la memoria (`R`) e l’archiviazione (`I`).[4]

La rete si avvale di un’interconnessione non bloccante su scala petabit basata su Elastic Fabric Adapter (EFA), di NVLink, di un punto di presenza (PoP) privato di AWS Direct Connect all’interno della struttura per la connettività locale e di collegamenti tramite AWS Global Network con la regione AWS di riferimento.[3][4] I servizi di archiviazione inclusi comprendono i bucket di directory di Amazon S3 Express One Zone, Amazon FSx for Lustre e Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] I clienti possono eseguire Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise e NVIDIA Run:ai in installazioni con più account di un unico cliente o in ambienti multi-tenant condivisi da una comunità di soggetti fidati.[4]

## Ampliamento dei modelli on-premises di AWS AI Factories nel dicembre 2026

Il 2 dicembre 2026, durante AWS re:Invent, AWS ha annunciato che AWS AI Factories rende disponibili on-premises, tramite Amazon Bedrock, i modelli [Claude](https://mimirwiki.com/it/wiki/claude) di [Anthropic](https://mimirwiki.com/it/wiki/anthropic) e i modelli [OpenAI](https://mimirwiki.com/it/wiki/openai).[2][8] In questa configurazione, l’inferenza avviene interamente sugli acceleratori installati nel data center del cliente, tramite le stesse API di Amazon Bedrock disponibili nelle regioni AWS. I prompt e le risposte generate restano all’interno del perimetro di sicurezza del cliente.[2][5][6]

Secondo gli annunci di Amazon e Anthropic, le famiglie di modelli Claude supportate in AWS AI Factories includono [Claude Opus](https://mimirwiki.com/it/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku e [Claude Fable](https://mimirwiki.com/it/wiki/claude-fable-5-2). La disponibilità di Claude Fable e dei modelli in generale varia in base all’area geografica e ai territori autorizzati.[2][5][6] Le organizzazioni possono inoltre collegare gli strumenti client di Anthropic, tra cui Claude Code, Claude Cowork e l’interfaccia di chat di Claude, agli endpoint di Amazon Bedrock in esecuzione nella propria AWS AI Factory.[6]

AWS e Anthropic hanno dichiarato che né AWS né i fornitori di modelli di terze parti accedono ai contenuti dei clienti o utilizzano i loro dati per addestrare i modelli.[4][6] L’isolamento è rafforzato da AWS Nitro v7, che offre la funzionalità Zero Operator Access per AWS Trainium e le GPU NVIDIA, e da Amazon Bedrock, che offre la stessa funzionalità durante l’inferenza.[6][8] Anthropic ha indicato che i clienti e AWS concordano i requisiti di nazionalità e di abilitazione di sicurezza degli operatori e che per queste installazioni sono disponibili le protezioni Enterprise Frontier Safeguards di Anthropic, in beta pubblica.[5] Amazon e Anthropic hanno indicato Akbank (Turchia), Forlex (Brasile) e Petrobras (Brasile) tra le organizzazioni che stanno valutando o pianificando installazioni di AWS AI Factories. La pagina del prodotto AWS cita anche HUMAIN.[3][5][6]

## Confronto tra AWS AI Factories e Claude Managed Agents for Amazon Bedrock

In concomitanza con l’annuncio del 2 dicembre 2026 sui modelli on-premises di AWS AI Factories, AWS e Anthropic hanno presentato **Claude Managed Agents for Amazon Bedrock**, un servizio separato in anteprima pubblica, con un proprio ambiente di esecuzione e un diverso ambito di utilizzo.[6][7] AWS ha pubblicato l’annuncio dell’anteprima il 1º dicembre 2026, mentre Amazon e Anthropic hanno presentato insieme i due annunci il 2 dicembre 2026.[5][6][7]

| Aspetto | AWS AI Factories (Claude tramite Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| Offerta principale | Hardware e servizi dedicati per l’IA, gestiti da AWS nel data center del cliente | Sistema gestito per l’esecuzione di agenti, ottimizzato da Anthropic e gestito da AWS |
| Ambiente di esecuzione | Data center di proprietà del cliente o in colocation (on-premises) | Regioni AWS pubbliche (14 regioni al lancio dell’anteprima) |
| Stato del rilascio al 3 dicembre 2026 | Disponibile nelle aree geografiche autorizzate previa valutazione del cliente | Anteprima pubblica |
| Struttura tariffaria | Condizioni commerciali personalizzate per l’infrastruttura e i modelli | Nessun costo aggiuntivo per Managed Agents. Si paga l’uso dei modelli Claude e delle risorse AWS |
| Governance e isolamento | Zero Operator Access di AWS Nitro v7. I prompt e i risultati restano on-premises | Memoria e sessioni degli agenti in Bedrock, strumenti e codice nell’account AWS del cliente, IAM, CloudTrail e CloudWatch |

Con Claude Managed Agents for Amazon Bedrock, gli sviluppatori definiscono agenti autonomi che possono operare a lungo, pianificare attività, scrivere ed eseguire codice, richiamare strumenti e conservare la memoria della sessione tra un’attività e l’altra. I dati sono cifrati a riposo e non vengono condivisi con Anthropic.[6][7] AWS AI Factories installa hardware di calcolo nelle strutture dei clienti. Claude Managed Agents opera in 14 regioni AWS distribuite tra Nord America, Sud America, Europa e Asia-Pacifico.[7]

## Tempi di installazione, prezzi e disponibilità di AWS AI Factories

L’installazione di una AWS AI Factory inizia con il coinvolgimento del team AWS che segue il cliente per definire i requisiti, verificare che il sito sia idoneo, preparare il data center e configurare l’hardware.[4] AWS stima che l’installazione richieda da 3 a 6 mesi circa a partire da quando il data center del cliente è pronto e viene consegnato ad AWS. I tempi dipendono dalla complessità della configurazione e dalla disponibilità dei componenti.[4] I clienti possono aumentare la capacità nel tempo, adottare generazioni più recenti di acceleratori EC2 e riservare capacità di calcolo tramite Amazon EC2 Capacity Reservations.[4]

AWS non pubblica un listino standard per AWS AI Factories. Dopo una valutazione iniziale congiunta, il prezzo viene definito per ciascuna installazione in base alla sede, alle dimensioni, agli acceleratori e ai servizi scelti e all’infrastruttura già presente nel data center.[4] Anche i prezzi dei modelli Claude e OpenAI utilizzati in AWS AI Factories sono personalizzati in base ai modelli scelti e al loro utilizzo, tramite i team che seguono il cliente presso Anthropic, OpenAI o AWS.[4] Al 3 dicembre 2026, non sono pubblici l’elenco completo dei paesi e delle aree geografiche autorizzati, le esatte varianti dei modelli OpenAI supportate on-premises, le condizioni contrattuali dei singoli clienti e le combinazioni di componenti previste dalle distinte base dell’hardware.[2][4][5]

## Domande frequenti

### Dove viene eseguita l’inferenza quando si usa Claude in AWS AI Factories?

L’intera inferenza, dall’elaborazione dei prompt alla generazione delle risposte, avviene sugli acceleratori dedicati gestiti da AWS e installati nel data center di proprietà del cliente o in colocation. I dati rimangono all’interno del perimetro fisico e di sicurezza del cliente. [2][5][6]

### Qual è la differenza tra AWS AI Factories e Claude Managed Agents for Amazon Bedrock?

AWS AI Factories installa un’infrastruttura fisica dedicata all’IA e Amazon Bedrock nel data center del cliente. Claude Managed Agents for Amazon Bedrock è un servizio cloud separato, in anteprima pubblica in 14 regioni AWS, per eseguire agenti autonomi Claude che possono operare per periodi prolungati. [6][7]

### Gli operatori AWS o i fornitori di modelli possono accedere ai dati dei clienti in AWS AI Factories?

Secondo AWS e Anthropic, AWS Nitro v7 e Amazon Bedrock applicano la funzionalità Zero Operator Access ad AWS Trainium e alle GPU NVIDIA. Né gli operatori AWS né i fornitori di modelli accedono ai contenuti dei clienti o li utilizzano per addestrare i modelli. [2][4][6]

### Quanto tempo richiede l’installazione di una AWS AI Factory e come viene stabilito il prezzo?

AWS stima da 3 a 6 mesi circa dopo che il data center del cliente è stato predisposto e consegnato ad AWS. Dopo una valutazione congiunta viene formulato un preventivo personalizzato sia per l’infrastruttura sia per i modelli Claude o OpenAI eseguiti on-premises. [4]

### Quali acceleratori per l’IA supporta AWS AI Factories?

Secondo le domande frequenti di AWS AI Factories consultabili al dicembre 2026, tra le opzioni supportate figurano AWS Trainium (Trn3 e Trn4 UltraServers) e GPU NVIDIA (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300 e P7-VeraRubin UltraServers). È possibile combinare più tipi di acceleratori nella stessa installazione. [4]

## Frasi citabili

- Amazon Web Services ha presentato AWS AI Factories il 2 dicembre 2025 per installare infrastrutture dedicate all’IA nei data center dei clienti e gestirle direttamente. [1]
- Il 2 dicembre 2026 AWS ha annunciato la disponibilità on-premises dei modelli Claude di Anthropic e dei modelli OpenAI tramite Amazon Bedrock in AWS AI Factories. La disponibilità dei modelli varia in base all’area geografica. [2]
- In AWS AI Factories i clienti forniscono spazio nel data center, alimentazione elettrica e raffreddamento. AWS installa e gestisce l’infrastruttura secondo gli standard di sicurezza delle regioni AWS e gli accordi sui livelli di servizio specifici di ciascun servizio. [4][5][6]
- In AWS AI Factories, AWS Nitro v7 offre la funzionalità Zero Operator Access per AWS Trainium e le GPU NVIDIA. Né AWS né i fornitori di modelli utilizzano i dati dei clienti per addestrare i modelli. [4][6]
- AWS stima che l’installazione di AWS AI Factories richieda da 3 a 6 mesi circa dopo che il data center è pronto ed è stato consegnato ad AWS. Il prezzo è personalizzato e viene stabilito dopo una valutazione congiunta. [4]
- Claude Managed Agents for Amazon Bedrock è un servizio cloud separato, annunciato il 1º dicembre 2026 e disponibile in anteprima pubblica in 14 regioni AWS. Non prevede costi aggiuntivi oltre a quelli per l’uso dei modelli e delle risorse AWS. [7]

## Cronologia

- 2025-12-02: AWS lancia AWS AI Factories per fornire infrastrutture dedicate all’IA, gestite da AWS e installate nei data center dei clienti. [1]
- 2026-12-01: AWS annuncia Claude Managed Agents for Amazon Bedrock in anteprima pubblica in 14 regioni AWS. [7]
- 2026-12-02: AWS, Amazon e Anthropic annunciano la disponibilità on-premises dei modelli Claude di Anthropic e dei modelli OpenAI tramite Amazon Bedrock in AWS AI Factories. [2][5][6]

## Fonti

1. Introducing AWS AI Factories - AWS. Amazon Web Services. pubblicato 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (verificato 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. pubblicato 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (verificato 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (verificato 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (verificato 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. pubblicato 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (verificato 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. pubblicato 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (verificato 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. pubblicato 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (verificato 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. pubblicato 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (verificato 2026-12-03; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "AWS AI Factories." Versione 02fabc35, 2026-12-03. https://mimirwiki.com/it/wiki/aws-ai-factories

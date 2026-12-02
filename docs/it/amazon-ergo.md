---
title: "Amazon Ergo"
subtitle: "Modello linguistico mixture-of-experts a pesi aperti sviluppato da Amazon Frontier Model Research per programmazione e agenti aziendali"
canonical_url: https://mimirwiki.com/it/wiki/amazon-ergo
language: it
page_class: entity
revision_sha256: bf5271a32489a135e07cf1986552b7728f645c1c3ba8e58d4291c0a8e2f1dec4
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/it/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/it/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/it/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Annunciato il 1° dicembre 2026, Amazon Ergo è il primo modello a pesi aperti sviluppato internamente da Amazon, realizzato con 1,1 trilioni di parametri totali e 55 miliardi di parametri attivi per token. Supporta una finestra di contesto da 1 milione di token e fino a 131.072 token in uscita. I pesi sono scaricabili da Hugging Face con la licenza Amazon Ergo Open-Weights License, mentre AWS offre hosting gestito su Amazon Bedrock a 1,00 $ per milione di token in ingresso e 3,00 $ per milione di token in uscita (livello Global CRIS Standard). SGLang e Miles hanno rilasciato il supporto di runtime e post-addestramento fin dal primo giorno.

Amazon Ergo (Amazon Ergo-1.0) è un modello linguistico mixture-of-experts (MoE) a pesi aperti sviluppato da Amazon Frontier Model Research (FMR) per l'ingegneria del software e i flussi di lavoro di agenti aziendali multi-step.

**Noto anche come:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo

## Fatti chiave

- **Sviluppatore:** Amazon Frontier Model Research (FMR) [1]
- **Data di rilascio:** 1° dicembre 2026 [1]
- **Architettura:** Transformer MoE (1,1T totali, 55B attivi per token) [2]
- **Contesto e output:** 1M token di contesto; output max 128K (131.072) [3]
- **Prezzi Bedrock:** 1,00 $ ingresso / 3,00 $ uscita per 1M token (Global CRIS) [3]

## Dati essenziali

- **Nome del modello:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **Sviluppatore:** Amazon Frontier Model Research (FMR) [1]
- **Data di rilascio:** 1° dicembre 2026 [1]
- **Tipo di modello:** Transformer MoE testo-testo a pesi aperti [3]
- **Parametri totali:** 1,1 trilioni [2]
- **Parametri attivi:** 55 miliardi per token (256 instradati top-8 + 1 condiviso) [2]
- **Finestra di contesto:** 1.000.000 token [3]
- **Token di output max:** 131.072 token (128K) [3]
- **Licenza:** Amazon Ergo Open-Weights License (dal 1° dic 2026) [4]
- **Limite conoscenze:** Maggio 2026 (scheda AWS) / Giugno 2026 (scheda Hugging Face) [3]

## Panoramica di Amazon Ergo e rilascio di dicembre 2026

Amazon Ergo (elencato ufficialmente su Amazon Bedrock come Amazon Ergo-1.0) è stato annunciato il 1° dicembre 2026 da Amazon Frontier Model Research (FMR) durante AWS re:Invent. TechCrunch ha riportato che Ergo è il primo modello IA a pesi aperti sviluppato internamente da Amazon, progettato per l'ingegneria del software a lungo orizzonte e i flussi di lavoro degli agenti aziendali.[1][7]

A differenza dei rilasci esclusivamente proprietari, Amazon ha pubblicato i pesi del modello su Hugging Face nel repository Amazon-FMR/Ergo nelle precisioni MXFP4, MXFP8 e BF16, avviando contemporaneamente l'inferenza gestita su Amazon Bedrock. Lo stesso giorno, i team di SGLang e Miles, in collaborazione con Amazon FMR e NVIDIA, hanno annunciato il supporto di servizio dal giorno zero su hardware NVIDIA Vera Rubin, GB300, B300 e B200 e il supporto dal giorno zero per il post-addestramento mediante apprendimento per rinforzo.[2][3][6]

## Architettura e specifiche tecniche di Amazon Ergo

Amazon Ergo utilizza un'architettura transformer sparsa mixture-of-experts (MoE) con 1,1 trilioni di parametri totali, di cui 55 miliardi vengono attivati per ogni token. Secondo la scheda del modello su Hugging Face e il blog tecnico di SGLang, ciascun livello comprende 256 esperti instradati (con 8 attivi per token) più 1 esperto condiviso, combinati con attenzione ibrida a finestra scorrevole e attenzione globale.[2][6]

Amazon Ergo è un modello text-in, text-out che supporta una finestra di contesto in ingresso da 1 milione di token e fino a 128K (131.072) token in uscita. La documentazione AWS indica come casi d'uso principali l'ingegneria del software (implementazione di funzionalità, refactoring, migrazione e automazione DevOps) e flussi professionali quali elaborazione fatture e smistamento dell'assistenza, con compatibilità per harness di programmazione tra cui Claude Code (tramite proxy LiteLLM), Codex, Kiro e OpenCode.[3][5]

La documentazione tra i canali ufficiali di Amazon presenta una lieve discrepanza riguardo alla data limite delle conoscenze del modello: la scheda AWS Bedrock indica maggio 2026, mentre la scheda Amazon-FMR/Ergo su Hugging Face indica giugno 2026. Nessuna delle fonti risolve la differenza al 2 dicembre 2026.[2][3]

## Benchmark dichiarati, velocità e prezzi di Amazon Ergo

Nel suo annuncio di lancio, Amazon FMR ha riferito che Amazon Ergo si è classificato primo tra i modelli statunitensi a pesi aperti in sette benchmark di programmazione valutati e primo o secondo tra tutti i modelli a pesi aperti confrontati. Su DeepSWE (pass@1), Amazon ha riportato un punteggio di 74,2 per Ergo (secondo dietro a Kimi K3.1 Pro a 77,9), e nella classifica indipendente AutomationBench-AA Amazon ha riportato un punteggio di 70,0.[1]

Su Amazon Bedrock, AWS dichiara che Amazon Ergo-1.0 raggiunge oltre 400 token in uscita al secondo sull'infrastruttura AWS Trainium3, e il vicepresidente dei chip AWS Ron Diamant ha dichiarato a TechCrunch che una modalità turbo supera i 2.000 token in uscita al secondo (2.200 token in uscita al secondo). Separatamente, SGLang ha riportato fino a 76.115 token al secondo per GPU su NVIDIA Vera Rubin e 43.874 token al secondo per GPU su GB300 utilizzando pesi MXFP4 sulle tracce di agenti di programmazione SemiAnalysis AgentX.[3][6][7]

I prezzi on-demand su Bedrock sono fissati a 1,00 $ per milione di token in ingresso e 3,00 $ per milione di token in uscita per il livello Global CRIS Standard (1,10 $ in ingresso e 3,30 $ in uscita per US CRIS), con i livelli Standard, Flex e Batch offerti alla stessa tariffa. Tali valori riflettono le tariffe gestite di Bedrock e le condizioni di test dei benchmark piuttosto che un costo totale di proprietà verificato per distribuzioni self-hosted o una superiorità aziendale indipendente generalizzata.[3]

## Licenza, privacy e IA responsabile in Amazon Ergo

Amazon Ergo è distribuito con la licenza Amazon Ergo Open-Weights License, in vigore dal 1° dicembre 2026. La licenza concede gratuitamente l'autorizzazione a usare, eseguire, distribuire, modificare, perfezionare, concedere in sublicenza e vendere copie del modello, a condizione di mantenere l'avviso di licenza e rispettare la Politica di Uso Accettabile allegata nell'Allegato A.[4]

La licenza include una soglia commerciale per i fornitori di inferenza ospitata: se un licenziatario o le sue affiliate gestiscono un'attività Model as a Service (fornendo accesso tramite API di terze parti o endpoint ospitati) con ricavi lordi aggregati superiori a 20 milioni di dollari in un qualsiasi periodo consecutivo di 12 mesi, è richiesto un accordo scritto separato con Amazon. L'uso interno, la ricerca e l'impiego di Ergo per alimentare funzionalità all'interno dei prodotti del licenziatario stesso sono esclusi da tale clausola.[4]

Secondo la scheda del modello AWS Bedrock e l'AWS Responsible AI Service Card per Amazon Ergo 1.0, le distribuzioni gestite su Bedrock operano con Zero Data Retention (ZDR) e Zero Operator Access (ZOA), il che significa che i prompt e gli output dei clienti non vengono archiviati né utilizzati per l'addestramento. AWS precisa che non tutte le tutele della scheda di servizio si applicano quando le organizzazioni ospitano autonomamente i pesi scaricati da Hugging Face o distribuiscono varianti personalizzate tramite SageMaker AI, dove la responsabilità operativa passa all'organizzazione che effettua la distribuzione.[3][5]

## Domande frequenti

### Amazon Ergo è completamente open source?

Amazon Ergo è un modello a pesi aperti rilasciato con la licenza Amazon Ergo Open-Weights License anziché con una licenza open source approvata dall'OSI. Consente l'uso, la modifica, la distribuzione e l'impiego commerciale gratuiti, ma richiede il rispetto di una Politica di Uso Accettabile e un accordo scritto separato per i fornitori Model as a Service che superano i 20 milioni di dollari di ricavi lordi annui. [4]

### Quanto è grande Amazon Ergo e quale lunghezza di contesto supporta?

Amazon Ergo è un transformer mixture-of-experts con 1,1 trilioni di parametri totali e 55 miliardi di parametri attivi per token (8 su 256 esperti instradati più 1 esperto condiviso per livello). Supporta una finestra di contesto da 1 milione di token e fino a 131.072 token in uscita. [2][3]

### Quanto costa Amazon Ergo su Amazon Bedrock?

Su Amazon Bedrock, Amazon Ergo-1.0 costa 1,00 $ per milione di token in ingresso e 3,00 $ per milione di token in uscita nel livello Global CRIS Standard, oppure 1,10 $ in ingresso e 3,30 $ in uscita nel livello US CRIS Standard. I costi di self-hosting dipendono dall'hardware e dallo stack di servizio dell'utente. [3]

### Perché i documenti di Amazon riportano due date diverse per il limite delle conoscenze di Amazon Ergo?

La scheda del modello AWS Bedrock indica maggio 2026 come limite delle conoscenze, mentre la scheda Amazon-FMR/Ergo su Hugging Face indica giugno 2026. Al 2 dicembre 2026, Amazon non ha chiarito pubblicamente la differenza di un mese. [2][3]

## Frasi citabili

- Amazon Frontier Model Research ha annunciato Amazon Ergo il 1° dicembre 2026, pubblicando pesi aperti su Hugging Face e hosting gestito su Amazon Bedrock. [1][2][3]
- Amazon Ergo utilizza un'architettura MoE da 1,1 trilioni di parametri totali e 55 miliardi attivi, con contesto da 1 milione di token e un massimo di 131.072 token in uscita. [2][3][6]
- Amazon Bedrock offre Amazon Ergo-1.0 a 1,00 $ per milione di token in ingresso e 3,00 $ per milione di token in uscita (Global CRIS) con Zero Data Retention e Zero Operator Access. [3][5]
- La licenza Amazon Ergo Open-Weights License consente l'uso commerciale e la distribuzione, ma richiede un accordo scritto separato per i fornitori Model as a Service con oltre 20 milioni di dollari di ricavi lordi in 12 mesi. [4]
- SGLang e Miles hanno avviato il 1° dicembre 2026 il supporto dal giorno zero per il servizio e il post-addestramento RL di Amazon Ergo su GPU NVIDIA Vera Rubin e Blackwell. [6]
- La documentazione AWS Bedrock indica maggio 2026 come limite delle conoscenze per Amazon Ergo-1.0, mentre la scheda su Hugging Face indica giugno 2026. [3][2]

## Cronologia

- 2026-12-01: Amazon Frontier Model Research annuncia Amazon Ergo (Ergo-1.0), pubblica i pesi aperti su Hugging Face, avvia l'inferenza gestita su Amazon Bedrock ed emana la licenza Amazon Ergo Open-Weights License. [1][2][3][4]
- 2026-12-01: I team di SGLang e Miles annunciano il supporto dal giorno zero per il servizio e il post-addestramento mediante apprendimento per rinforzo di Amazon Ergo su GPU NVIDIA Vera Rubin, GB300, B300 e B200. [6]

## Fonti

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). pubblicato 2026-12-01. https://www.aboutamazon.com/amazon-ergo (verificato 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. pubblicato 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (verificato 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. pubblicato 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (verificato 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. pubblicato 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (verificato 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. pubblicato 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (verificato 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. pubblicato 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (verificato 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. pubblicato 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (verificato 2026-12-02; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Amazon Ergo." Versione bf5271a3, 2026-12-02. https://mimirwiki.com/it/wiki/amazon-ergo

---
title: "AWS Trainium"
subtitle: "Famiglia di acceleratori personalizzati per data center progettata da Amazon Web Services per l'addestramento e l'inferenza di IA"
canonical_url: https://mimirwiki.com/it/wiki/aws-trainium
language: it
page_class: entity
revision_sha256: e95d0323db78c4b1f08f172ccc5209fcc08d53e6d469a9feb2cb7f5ac2a6692c
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/aws-trainium.md
  txt: https://mimirwiki.com/it/wiki/aws-trainium.txt
  json: https://mimirwiki.com/it/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/it/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Comprendendo le generazioni Trn1, Trn2 e Trainium3 a 3 nm (fino a 144 chip per Trn3 UltraServer), AWS Trainium viene programmato tramite l'AWS Neuron SDK con supporto per PyTorch, JAX, HuggingFace e vLLM. Il 1° dicembre 2026, ad AWS re:Invent, Amazon ha presentato Trainium3SR in anteprima limitata, abbinando Trainium3 per il prefill dei prompt a un chip specializzato basato su SRAM per la decodifica dei token, dichiarando fino a 2.200 token in uscita al secondo su Amazon Ergo. Amazon ha inoltre affermato che Trainium4 punta a 10 volte la potenza di calcolo di Trainium3 in vista del lancio previsto per il 2027.

AWS Trainium è una famiglia di acceleratori personalizzati di intelligenza artificiale per data center progettata da Amazon Web Services (AWS) per i carichi di lavoro di addestramento e inferenza di deep learning su Amazon EC2 e Amazon Bedrock.

**Noto anche come:** Trainium, Trainium3, Trainium3SR, Trainium4

## Fatti chiave

- **Progettista:** Amazon Web Services (AWS) [1]
- **Scala Trn3 UltraServer:** Fino a 144 chip Trainium3 a 3 nm (362 PFLOPs FP8) [4]
- **Annuncio Trainium3SR:** 1° dicembre 2026 (chip SRAM complementare per decodifica) [1]
- **Obiettivo Trainium4:** 10x la potenza di calcolo di Trainium3; lancio previsto nel 2027 (al 2026-12-02) [1]
- **Stack software:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Dati essenziali

- **Famiglia di prodotti:** AWS Trainium [1]
- **Sviluppatore:** Amazon Web Services (AWS) [1]
- **Categoria:** Acceleratori di addestramento e inferenza IA per data center [4]
- **Generazioni:** Trn1, Trn2, Trainium3 (3 nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** Fino a 144 chip; NeuronSwitch-v1; 2 TB/s per chip [4]
- **Ruolo di Trainium3SR:** Prefill su Trainium3 + decodifica su chip basato su SRAM [1]
- **Previsione Trainium4:** 10x calcolo di Trainium3 (obiettivo fornitore, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## Panoramica di AWS Trainium e portafoglio di silicio personalizzato AWS

AWS Trainium è la famiglia di acceleratori IA progettata su misura da Amazon Web Services per l'addestramento e l'erogazione su larga scala di modelli di machine learning e IA generativa.[1][4] Insieme ai processori Graviton per il calcolo generico e ai chip Nitro per sicurezza e rete, Trainium fa parte del portafoglio di silicio personalizzato di Amazon, che secondo l'azienda ha superato un ritmo annuo di ricavi di 25 miliardi di dollari nel secondo trimestre del 2026.[1]

Nel corso delle generazioni, AWS ha distribuito istanze Trn1 (fino a 16 chip Trainium e rete a 100 Gbps), Trn2 UltraServer e Trn3 UltraServer basati sul primo chip IA a 3 nm di AWS, Trainium3.[4][6]

## AWS Trainium3 UltraServer e AWS Neuron SDK

Secondo la documentazione AWS EC2, gli Amazon EC2 Trn3 UltraServer scalano fino a 144 chip Trainium3 offrendo fino a 362 PFLOPs in FP8 e si connettono tramite NeuronSwitch-v1 e NeuronLink-v4 a 2 TB/s di larghezza di banda per chip, scalando attraverso EC2 UltraClusters 3.0.[4] AWS dichiara che i Trn3 UltraServer offrono prestazioni fino a 4,4 volte superiori, una larghezza di banda di memoria 3,9 volte maggiore e prestazioni per watt 4 volte migliori rispetto ai Trn2 UltraServer.[4]

I carichi di lavoro su Trainium vengono eseguiti tramite l'AWS Neuron SDK, che fornisce un compilatore basato su open source, un runtime, strumenti di profilazione (Neuron Explorer) e la Neuron Kernel Interface (NKI) con supporto nativo per PyTorch, JAX, HuggingFace Optimum Neuron e vLLM senza riscrittura del codice.[4][5]

## Architettura di inferenza di AWS Trainium3SR e roadmap di Trainium4

Il 1° dicembre 2026, ad AWS re:Invent, Amazon ha presentato Trainium3SR in anteprima limitata per superare il collo di bottiglia della larghezza di banda di memoria nella generazione dei token.[1][2][3] Nello stack di inferenza disaggregato di Trainium3SR, Trainium3 gestisce il prefill dei prompt ad alta intensità di calcolo mentre un chip complementare specializzato basato su SRAM on-chip gestisce la fase di decodifica, collegati da un'unica rete scale-out ad alta velocità e da un unico SDK.[1] Amazon ha riferito che il suo modello a pesi aperti Amazon Ergo genera oltre 400 token in uscita al secondo sul solo Trainium3 e fino a 2.200 token in uscita al secondo quando abbinato a Trainium3SR.[1][7]

Nello stesso annuncio del 1° dicembre, Amazon ha affermato che il suo acceleratore di prossima generazione Trainium4 punta a 10 volte la potenza di calcolo di Trainium3 per addestramento e inferenza in vista del lancio previsto nel 2027 (stimato per la seconda metà del 2027).[1]

## Dettagli non confermati su prestazioni e disponibilità di AWS Trainium

Tutti i confronti prestazionali relativi a Trainium3, Trainium3SR (incluso il valore di 2.200 token al secondo di Amazon Ergo) e l'obiettivo di calcolo 10x di Trainium4 rappresentano specifiche o obiettivi dichiarati dal fornitore al 2 dicembre 2026.[1][4]

Restano non confermati i benchmark indipendenti di terze parti per Trainium3SR, le date di disponibilità generale (GA), i volumi di fornitura e i prezzi pubblici on-demand per Trainium3SR e Trainium4.[1][2]

## Domande frequenti

### Come si dividono il lavoro di inferenza IA Trainium3 e Trainium3SR?

Trainium3 gestisce la fase di prefill ad alta intensità di calcolo (lettura del prompt), mentre il chip specializzato basato su SRAM di Trainium3SR gestisce la fase di decodifica limitata dalla larghezza di banda di memoria (generazione dei token in uscita) all'interno di un unico stack integrato. [1]

### Quali prestazioni ha riportato Amazon per Trainium3SR?

Amazon ha riferito che il suo modello Amazon Ergo raggiunge oltre 400 token in uscita al secondo sul solo Trainium3 e arriva fino a 2.200 token in uscita al secondo quando abbinato a Trainium3SR. [1][7]

### Qual è lo stato attuale di AWS Trainium4?

Amazon ha dichiarato il 1° dicembre 2026 che Trainium4 punta a 10 volte la potenza di calcolo di Trainium3 ed è previsto per il lancio nel 2027, con produzione e disponibilità generale ancora da avviare. [1]

### Quali framework software funzionano con AWS Trainium?

Gli sviluppatori utilizzano l'AWS Neuron SDK, che supporta PyTorch, JAX, HuggingFace Transformers e Optimum Neuron, vLLM e kernel personalizzati tramite la Neuron Kernel Interface (NKI). [4][5]

## Frasi citabili

- Il portafoglio di silicio personalizzato di Amazon (Trainium, Graviton e Nitro) ha superato un ritmo annuo di ricavi di 25 miliardi di dollari nel secondo trimestre 2026. [1]
- Gli Amazon EC2 Trn3 UltraServer scalano fino a 144 chip Trainium3 a 3 nm (362 PFLOPs FP8) con 2 TB/s di larghezza di banda NeuronLink-v4 per chip. [4]
- Il 1° dicembre 2026, Amazon ha presentato Trainium3SR, abbinando Trainium3 per il prefill a un chip specializzato basato su SRAM per la decodifica. [1][2][3]
- Amazon ha riferito che Amazon Ergo raggiunge fino a 2.200 token in uscita al secondo su Trainium3 e Trainium3SR combinati, rispetto a oltre 400 token al secondo sul solo Trainium3. [1][7]
- Amazon ha dichiarato che Trainium4 punta a 10 volte la potenza di calcolo di Trainium3 in vista del lancio previsto nel 2027. [1]

## Cronologia

- 2026-Q2: Il portafoglio di silicio personalizzato di AWS (Trainium, Graviton, Nitro) supera un ritmo annuo di ricavi di 25 miliardi di dollari. [1]
- 2026-12-01: Amazon svela Trainium3SR (chip complementare di decodifica basato su SRAM) ad AWS re:Invent e aggiorna l'obiettivo di calcolo 10x di Trainium4 per il 2027. [1][2][3]
- 2027: Finestra di lancio prevista per AWS Trainium4. [1]

## Fonti

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). pubblicato 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (verificato 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. pubblicato 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (verificato 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). pubblicato 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (verificato 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (verificato 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (verificato 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (verificato 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). pubblicato 2026-12-01. https://www.aboutamazon.com/amazon-ergo (verificato 2026-12-02; tier 3: official site)

## Cita questa pagina

Mimirwiki. "AWS Trainium." Versione e95d0323, 2026-12-02. https://mimirwiki.com/it/wiki/aws-trainium

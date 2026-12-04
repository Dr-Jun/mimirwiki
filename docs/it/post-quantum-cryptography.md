---
title: "Crittografia post-quantistica"
subtitle: "Algoritmi crittografici progettati per resistere agli attacchi dei computer convenzionali e dei futuri computer quantistici"
canonical_url: https://mimirwiki.com/it/wiki/post-quantum-cryptography
language: it
page_class: concept
revision_sha256: 52fd3c7cd5ff17e96645ee4945c7e0703c4005b6a663bdddb044c9235164bd5e
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/it/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/it/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/it/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# Crittografia post-quantistica

> La crittografia post-quantistica (PQC) comprende algoritmi di cifratura e firma digitale progettati per resistere agli attacchi dei computer convenzionali e dei futuri computer quantistici su larga scala. Il NIST ha reso definitivi i suoi principali standard (ML-KEM, ML-DSA e SLH-DSA) nell'agosto 2024 e prevede di dichiarare obsoleti entro il 2035 gli algoritmi vulnerabili agli attacchi quantistici ancora inclusi nei suoi standard. Nel dicembre 2026, le agenzie statunitensi e le maggiori aziende tecnologiche hanno sollecitato una migrazione più rapida.

La crittografia post-quantistica (PQC) è una classe di algoritmi crittografici progettati per proteggere le informazioni in formato elettronico dagli attacchi sia dei computer convenzionali sia dei futuri computer quantistici su larga scala. Comprende meccanismi di incapsulamento delle chiavi per stabilire chiavi segrete condivise e schemi di firma digitale per autenticare i dati e i firmatari. Il National Institute of Standards and Technology (NIST) degli Stati Uniti ha pubblicato i suoi primi tre standard definitivi di PQC, FIPS 203, FIPS 204 e FIPS 205, il 13 agosto 2024 e ha fornito indicazioni per la transizione nel rapporto NIST IR 8547 dell'ottobre 2026.

**Noto anche come:** PQC, Crittografia resistente agli attacchi quantistici

## Fatti chiave

- **Primi standard definitivi del NIST:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **Rapporto del NIST sulla transizione:** NIST IR 8547 (ottobre 2026) [2]
- **Termine previsto dal NIST per la dismissione:** Entro il 2035 (prima per i sistemi ad alto rischio) [1]
- **Funzioni principali:** Incapsulamento delle chiavi e firme digitali [1]

## Dati essenziali

- **Sigla:** PQC [1]
- **Categoria:** Crittografia a chiave pubblica [3]
- **Ente di normazione:** National Institute of Standards and Technology (NIST) [1]
- **Standard per l'incapsulamento delle chiavi:** FIPS 203 (ML-KEM) [3]
- **Standard per le firme basate su reticoli:** FIPS 204 (ML-DSA) [4]
- **Standard per le firme basate su funzioni hash:** FIPS 205 (SLH-DSA) [5]
- **Indicazioni per la transizione:** NIST IR 8547 (ottobre 2026) [2]
- **Riferimenti alle direttive statunitensi:** Ordine esecutivo 14412, memorandum OMB M-26-15 [2]
- **Modello di minaccia:** Computer classici e futuri computer quantistici, raccolta di dati cifrati per decifrarli in futuro (Harvest Now, Decrypt Later) [8]

## Crittografia post-quantistica e modello di minaccia

La crittografia post-quantistica (PQC) affronta il rischio che futuri computer quantistici su larga scala possano compromettere sistemi crittografici a chiave pubblica ampiamente utilizzati, tra cui RSA e la crittografia a curve ellittiche.[1][9] I computer convenzionali elaborano bit binari, mentre i computer quantistici utilizzano bit quantistici (qubit) che potrebbero accelerare gli attacchi contro gli schemi di cifratura tradizionali utilizzati nei settori bancario e pubblico, nelle comunicazioni e nelle infrastrutture tecnologiche.[8]

Le agenzie di sicurezza segnalano anche la minaccia nota come «Harvest Now, Decrypt Later», in cui gli attaccanti raccolgono oggi dati cifrati con l'intento di decifrarli quando disporranno di risorse di calcolo o di algoritmi adeguati.[8] In risposta, il NIST coordina un programma internazionale pluriennale di standardizzazione in collaborazione con l'industria, il mondo accademico e i governi per sostituire gli algoritmi vulnerabili agli attacchi quantistici in prodotti, servizi e protocolli.[1]

## Standard NIST per la crittografia post-quantistica

Il 13 agosto 2024 il NIST ha pubblicato tre standard federali definitivi per l'elaborazione delle informazioni (Federal Information Processing Standards, FIPS) che costituiscono la base della maggior parte delle implementazioni previste della crittografia post-quantistica.[1] Il NIST continua a valutare altri algoritmi candidati come soluzioni di riserva o alternative e invita le organizzazioni a iniziare ad adottare gli standard definitivi.[1]

| Standard | Algoritmo | Tipo | Fondamento o insiemi di parametri | Data di pubblicazione |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | Meccanismo di incapsulamento delle chiavi | Apprendimento con errori su moduli (Module Learning with Errors), ML-KEM-512, ML-KEM-768, ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | Firma digitale | Algoritmi di firma basati su reticoli modulari | 2024-08-13 |
| FIPS 205 | SLH-DSA | Firma digitale | Firma senza stato basata su funzioni hash, derivata da SPHINCS+ | 2024-08-13 |

FIPS 203 specifica ML-KEM, che consente a due parti di stabilire una chiave segreta condivisa attraverso un canale pubblico da usare per la cifratura a chiave simmetrica e l'autenticazione.[3] FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA) specificano algoritmi di firma digitale usati per rilevare modifiche non autorizzate ai dati, autenticare i firmatari e garantire il non ripudio.[4][5]

## Migrazione alla crittografia post-quantistica e rapporto NIST IR 8547

Nell'ottobre 2026 il NIST ha pubblicato il rapporto definitivo NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, che descrive nel dettaglio il passaggio previsto dagli algoritmi crittografici vulnerabili agli attacchi quantistici agli standard resistenti a tali attacchi.[2] Il rapporto dà attuazione all'ordine esecutivo 14412 e al memorandum M-26-15 dell'Office of Management and Budget (OMB), che chiedono alle agenzie federali statunitensi di dare priorità alla migrazione dei sistemi più sensibili alla PQC.[2]

Secondo il calendario di transizione del rapporto NIST IR 8547, il NIST prevede di dichiarare obsoleti gli algoritmi vulnerabili agli attacchi quantistici e di rimuoverli dai propri standard entro il 2035. La migrazione dei sistemi ad alto rischio è prevista con largo anticipo.[1] Il National Cybersecurity Center of Excellence (NCCoE) del NIST porta avanti il progetto *Migration to Post-Quantum* per dimostrare il funzionamento degli strumenti di rilevamento, favorire l'interoperabilità e pubblicare indicazioni per la migrazione.[1]

## Indicazioni del governo statunitense e risposta dell'industria nel dicembre 2026

All'inizio di dicembre 2026 la migrazione alla crittografia post-quantistica ha ricevuto maggiore attenzione dopo che la National Security Agency (NSA) statunitense ha esortato le organizzazioni ad adottare più rapidamente protezioni crittografiche più robuste e ha consigliato di isolare e monitorare i sistemi per i quali non è possibile intervenire subito.[8][9] Il 2 dicembre 2026 la Casa Bianca ha pubblicato una dichiarazione congiunta sui recenti progressi nella crittografia e nella sicurezza informatica. CBS News e TIME hanno riferito che, secondo una dichiarazione congiunta distinta della NSA, dell'Office of the National Cyber Director (ONCD) e della Cybersecurity and Infrastructure Security Agency (CISA), i recenti progressi dell'intelligenza artificiale (IA) non rappresentano una minaccia immediata e diffusa per i sistemi crittografici in uso.[7][8][9]

Il 2 dicembre 2026 otto importanti aziende tecnologiche (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI e Oracle) hanno diffuso una dichiarazione congiunta in cui esprimevano un forte sostegno alle indicazioni del governo statunitense, che invitavano le organizzazioni ad adottare gli standard PQC del NIST e ad accelerare la migrazione su tutta Internet.[6] Dopo gli avvertimenti, l'amministratore delegato di Cloudflare, Matthew Prince, ha scritto che RSA e la crittografia a curve ellittiche potrebbero essere a rischio e ha annunciato che Cloudflare avrebbe anticipato al 2027 la propria transizione alla crittografia post-quantistica. La CISA ha pubblicato una guida per coordinare la protezione delle infrastrutture critiche.[9]

Al 4 dicembre 2026 non erano stati resi pubblici né i dettagli di eventuali ricerche non pubbliche richiamate a sostegno degli avvertimenti né le date effettive di completamento della migrazione per le singole organizzazioni.[8][9]

## Domande frequenti

### Che cos'è la crittografia post-quantistica?

La crittografia post-quantistica (PQC) è un insieme di algoritmi crittografici a chiave pubblica progettati per proteggere i dati e le firme digitali dagli attacchi sia dei computer convenzionali sia dei futuri computer quantistici su larga scala. [1][8]

### Quali standard di crittografia post-quantistica ha reso definitivi il NIST?

Il 13 agosto 2024 il NIST ha reso definitivi FIPS 203 (ML-KEM per l'incapsulamento delle chiavi), FIPS 204 (ML-DSA per le firme digitali basate su reticoli modulari) e FIPS 205 (SLH-DSA per le firme digitali senza stato basate su funzioni hash). [1][3][4][5]

### Quando prevede il NIST di dismettere gli algoritmi vulnerabili agli attacchi quantistici?

Secondo il calendario di transizione del rapporto NIST IR 8547, il NIST prevede di dichiarare obsoleti gli algoritmi vulnerabili agli attacchi quantistici e di rimuoverli dai suoi standard entro il 2035. I sistemi ad alto rischio passeranno prima ai nuovi standard. [1][2]

### Nel dicembre 2026 le agenzie statunitensi hanno affermato che l'IA aveva già violato i sistemi di cifratura in uso?

No. La NSA ha sollecitato una migrazione più rapida verso le protezioni post-quantistiche. In una dichiarazione congiunta distinta, NSA, ONCD e CISA hanno affermato che i recenti progressi dell'IA non rappresentano una minaccia immediata e diffusa per i sistemi crittografici in uso. [7][8][9]

### Quali aziende tecnologiche hanno firmato la dichiarazione congiunta sulla PQC del 2 dicembre 2026?

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI e Oracle hanno diffuso la dichiarazione congiunta del 2 dicembre 2026 a sostegno delle indicazioni del governo statunitense per accelerare la migrazione agli standard PQC del NIST. [6]

## Frasi citabili

- Il 13 agosto 2024 il NIST ha pubblicato i suoi primi tre standard definitivi di crittografia post-quantistica, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA). [1][3][4][5]
- FIPS 203 definisce tre insiemi di parametri per ML-KEM denominati ML-KEM-512, ML-KEM-768 e ML-KEM-1024. [3]
- Secondo il rapporto NIST IR 8547, pubblicato nell'ottobre 2026, il NIST prevede di dichiarare obsoleti gli algoritmi vulnerabili agli attacchi quantistici e di rimuoverli dai suoi standard entro il 2035. [1][2]
- Il 2 dicembre 2026 Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI e Oracle hanno diffuso una dichiarazione congiunta a sostegno di una migrazione più rapida agli standard PQC del NIST. [6]
- Una dichiarazione congiunta di NSA, ONCD e CISA ha affermato che i recenti progressi dell'IA non rappresentano una minaccia immediata e diffusa per i sistemi crittografici. [7][8][9]

## Cronologia

- 2023-08-24: Il NIST pubblica le bozze di FIPS 203, FIPS 204 e FIPS 205 per la consultazione pubblica. [3][4][5]
- 2024-08-13: Il NIST rende definitivi i suoi principali standard di PQC, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA). [1][3][4][5]
- 2026-10: Il NIST pubblica il rapporto definitivo IR 8547, che delinea la transizione agli standard di crittografia post-quantistica. [2]
- 2026-12-02: La Casa Bianca pubblica una dichiarazione congiunta sui progressi della crittografia e otto aziende tecnologiche diffondono una dichiarazione congiunta a sostegno di una migrazione più rapida agli standard PQC del NIST. [6][7]
- 2026-12-03: CBS News e TIME riferiscono dell'avvertimento della NSA, della valutazione distinta di ONCD, NSA e CISA e dell'obiettivo di Cloudflare di passare alla PQC entro il 2027. [8][9]

## Fonti

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (verificato 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. pubblicato 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (verificato 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. pubblicato 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (verificato 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. pubblicato 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (verificato 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. pubblicato 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (verificato 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. pubblicato 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (verificato 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. pubblicato 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (verificato 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. pubblicato 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (verificato 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. pubblicato 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (verificato 2026-12-04; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Crittografia post-quantistica." Versione 52fd3c7c, 2026-12-04. https://mimirwiki.com/it/wiki/post-quantum-cryptography

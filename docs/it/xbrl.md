---
title: "XBRL (Extensible Business Reporting Language)"
subtitle: "Standard aperto di rendicontazione digitale per marcare dati finanziari e aziendali in un formato leggibile dai software"
canonical_url: https://mimirwiki.com/it/wiki/xbrl
language: it
page_class: concept
revision_sha256: dcd174ac6e601cdfb29e5451ec94632ed5da9f1b749be62b31d6f9c23dbf8fe5
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/xbrl.md
  txt: https://mimirwiki.com/it/wiki/xbrl.txt
  json: https://mimirwiki.com/it/wiki/xbrl.json
  jsonld: https://mimirwiki.com/it/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  zh: https://mimirwiki.com/zh/wiki/xbrl
  es: https://mimirwiki.com/es/wiki/xbrl
  de: https://mimirwiki.com/de/wiki/xbrl
  fr: https://mimirwiki.com/fr/wiki/xbrl
  pt: https://mimirwiki.com/pt/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# XBRL (Extensible Business Reporting Language)

> XBRL è uno standard aperto di rendicontazione digitale che usa tag per consentire ai software di estrarre, convalidare e confrontare automaticamente i dati finanziari e aziendali pubblicati. La tassonomia definisce i concetti e le loro relazioni, mentre il documento di istanza associa ai concetti valori, periodi e unità di misura. Inline XBRL (iXBRL) incorpora i tag nei documenti HTML o XHTML ed è richiesto, tra gli altri, dalla SEC statunitense e dalla normativa ESEF dell'UE.

Extensible Business Reporting Language (XBRL) è uno standard aperto di portata mondiale che struttura la rendicontazione aziendale e finanziaria associando ai valori dichiarati tag, definizioni e informazioni di contesto leggibili dai software.

**Noto anche come:** Extensible Business Reporting Language, iXBRL, Inline XBRL

## Fatti chiave

- **Ente responsabile dello standard:** XBRL International [1]
- **Componenti principali:** Tassonomia (concetti) e fatti d'istanza (valori) [2]
- **Inline XBRL 1.1:** Raccomandazione pubblicata il 18 novembre 2013 [1]
- **Norme della SEC statunitense:** Norma XBRL del 2009 e norma iXBRL del 2018 (17 CFR §232.405) [3]
- **Obbligo nell'UE:** Regolamento ESEF (UE) 2019/815 (XHTML e iXBRL) [5]
- **Tassonomia globale:** Tassonomia contabile IFRS (IFRS Foundation) [7]

## Dati essenziali

- **Categoria:** Standard di rendicontazione aziendale digitale [2]
- **Variante principale:** Inline XBRL (iXBRL) integrato in HTML o XHTML [1]
- **Normativa statunitense:** 17 CFR §232.405 (file di dati interattivi) [4]
- **Normativa dell'UE:** Regolamento delegato (UE) 2019/815 della Commissione [5]
- **Vigilanza nell'UE:** ESMA (rendicontazione elettronica) [6]
- **Tassonomia contabile:** Tassonomia contabile IFRS [7]

## Come si collegano le tassonomie e i fatti dichiarati

XBRL separa le definizioni comuni usate nella rendicontazione dai dati numerici delle singole aziende. Una **tassonomia** funge da dizionario strutturato e definisce i concetti da rendicontare (come i ricavi o il totale delle attività), le etichette, i riferimenti e le relazioni di calcolo o di presentazione.[2][7]

Il documento di rendicontazione di una singola azienda contiene i **fatti**. Ogni valore dichiarato è associato a un concetto della tassonomia e a metadati di contesto, tra cui l'entità che redige il documento, il periodo contabile, la valuta o l'unità di misura e la precisione del valore. Questa struttura consente ai software di estrarre automaticamente indicatori confrontabili senza doverli ricavare da testo non strutturato.[2]

## Inline XBRL (iXBRL) per la lettura da parte di persone e software

I documenti di istanza XBRL tradizionali erano file XML separati destinati all'elaborazione informatica. I soggetti tenuti al deposito dovevano quindi preparare sia un documento HTML leggibile dalle persone sia un allegato XBRL separato.[2] **Inline XBRL (iXBRL)**, standardizzato da XBRL International nella raccomandazione Inline XBRL 1.1 del 18 novembre 2013, incorpora i tag XBRL leggibili dai software direttamente in un documento HTML o XHTML.[1][2]

Poiché la presentazione e i dati strutturati risiedono nello stesso file, le autorità di vigilanza e gli investitori possono consultare il bilancio impaginato in un browser, mentre i software estraggono i fatti marcati con i tag.[1][2]

## Obblighi della SEC statunitense e dell'Unione europea (ESEF)

Negli Stati Uniti, la Securities and Exchange Commission (SEC) ha imposto per la prima volta l'uso di dati interattivi XBRL nella rendicontazione finanziaria con la norma definitiva del 10 febbraio 2009. Con la successiva norma definitiva del 16 agosto 2018 ha disposto il passaggio graduale a Inline XBRL per le società operative e i fondi soggetti alla norma.[3][8] I requisiti dettagliati per il deposito sono codificati in 17 CFR §232.405.[4]

Nell'Unione europea, il regolamento delegato (UE) 2019/815 della Commissione ha istituito il formato elettronico unico europeo (European Single Electronic Format, ESEF), sottoposto alla vigilanza dell'ESMA. Gli emittenti sui mercati regolamentati dell'UE devono redigere le relazioni finanziarie annuali in XHTML e marcare i bilanci consolidati IFRS con tag XBRL conformi alla tassonomia contabile IFRS della IFRS Foundation.[5][6][7]

## Ambito di applicazione e qualità dei dati

L'ambito preciso degli obblighi di deposito, le date di applicazione graduale e i tag di estensione aziendali ammessi variano in base alla giurisdizione, al tipo di deposito e al periodo contabile.[4][5][6] Anche quando un documento depositato rispetta la sintassi XBRL, l'accuratezza della marcatura e la comparabilità tra aziende dipendono dalla scelta corretta dei concetti e richiedono una convalida indipendente.[2][7]

## Domande frequenti

### Come si collegano una tassonomia XBRL e i fatti dichiarati?

La tassonomia definisce concetti standardizzati di rendicontazione, come le voci previste dagli IFRS o dagli US GAAP, e le relative relazioni. Il singolo documento associa a tali concetti valori numerici specifici, periodi di rendicontazione e unità di misura. [2][7]

### Che cosa aggiunge Inline XBRL (iXBRL) rispetto a XBRL tradizionale?

iXBRL incorpora i tag XBRL leggibili dai software direttamente in un file HTML o XHTML consultabile dalle persone, eliminando la necessità di mantenere separati il documento impaginato e il file XML dei dati. [1][2]

### Come usano XBRL la SEC statunitense e l'Unione europea?

La SEC richiede il deposito di dati interattivi in Inline XBRL ai sensi di 17 CFR §232.405. Nell'UE, il regolamento ESEF (2019/815) prescrive relazioni finanziarie annuali in XHTML, con i bilanci consolidati IFRS marcati mediante tag XBRL. [3][4][5][6]

### XBRL garantisce automaticamente che i valori marcati di due aziende siano confrontabili?

No. XBRL standardizza la struttura dei dati, ma l'accuratezza della marcatura e l'uso delle estensioni personalizzate variano tra i soggetti che depositano i documenti. La comparabilità richiede una verifica separata. [2][7]

## Frasi citabili

- XBRL collega i concetti di rendicontazione definiti in una tassonomia ai fatti delle singole aziende, che riportano valori, periodi e unità di misura. [2][7]
- Inline XBRL (iXBRL 1.1, pubblicato il 18 novembre 2013) incorpora i tag XBRL nei file HTML o XHTML affinché lo stesso documento possa essere consultato dalle persone ed elaborato automaticamente dai software. [1][2]
- La SEC statunitense ha adottato XBRL nel 2009 e ha disposto il passaggio a Inline XBRL per i soggetti tenuti al deposito con la norma del 16 agosto 2018, codificata in 17 CFR §232.405. [3][4][8]
- Ai sensi del regolamento delegato (UE) 2019/815 (ESEF), gli emittenti sui mercati regolamentati redigono le relazioni finanziarie annuali in XHTML e marcano i bilanci consolidati IFRS con tag XBRL. [5][6][7]

## Cronologia

- 2009-02-10: La SEC statunitense pubblica la norma definitiva che adotta i dati interattivi XBRL per la rendicontazione finanziaria (74 FR 6776). [8]
- 2013-11-18: XBRL International pubblica la raccomandazione Inline XBRL 1.1. [1]
- 2018-08-16: La SEC statunitense pubblica la norma definitiva che introduce gradualmente Inline XBRL per i soggetti tenuti al deposito (83 FR 40846). [3]
- 2019-05-29: L'UE pubblica il regolamento delegato (UE) 2019/815 della Commissione, che istituisce l'ESEF. [5]

## Fonti

1. Inline XBRL Part 1: Specification 1.1. XBRL International. pubblicato 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (verificato 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. pubblicato 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (verificato 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). pubblicato 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (verificato 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). pubblicato 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (verificato 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). pubblicato 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (verificato 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). pubblicato 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (verificato 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. pubblicato 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (verificato 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). pubblicato 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (verificato 2026-12-04; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "XBRL (Extensible Business Reporting Language)." Versione dcd174ac, 2026-12-04. https://mimirwiki.com/it/wiki/xbrl

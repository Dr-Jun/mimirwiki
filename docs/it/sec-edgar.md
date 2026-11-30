---
title: "SEC EDGAR"
subtitle: "Sistema di deposito elettronico e di pubblicazione dei documenti della Securities and Exchange Commission degli Stati Uniti"
canonical_url: https://mimirwiki.com/it/wiki/sec-edgar
language: it
page_class: anchor
revision_sha256: d47dbb4d64cf517c58e2b90637636cae25a081e38dbd7478d2f50e8806567296
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/sec-edgar.md
  txt: https://mimirwiki.com/it/wiki/sec-edgar.txt
  json: https://mimirwiki.com/it/wiki/sec-edgar.json
  jsonld: https://mimirwiki.com/it/wiki/sec-edgar.jsonld
translations:
  en: https://mimirwiki.com/wiki/sec-edgar
  ko: https://mimirwiki.com/ko/wiki/sec-edgar
  ja: https://mimirwiki.com/ja/wiki/sec-edgar
  zh: https://mimirwiki.com/zh/wiki/sec-edgar
  es: https://mimirwiki.com/es/wiki/sec-edgar
  de: https://mimirwiki.com/de/wiki/sec-edgar
  fr: https://mimirwiki.com/fr/wiki/sec-edgar
  pt: https://mimirwiki.com/pt/wiki/sec-edgar
  ru: https://mimirwiki.com/ru/wiki/sec-edgar
  hi: https://mimirwiki.com/hi/wiki/sec-edgar
  ar: https://mimirwiki.com/ar/wiki/sec-edgar
---

# SEC EDGAR

> EDGAR (Electronic Data Gathering, Analysis, and Retrieval) è il principale sistema della Securities and Exchange Commission statunitense per il deposito di documenti in materia di titoli, come i moduli 10-K, 10-Q e 8-K. La banca dati pubblica è consultabile gratuitamente e ogni depositante è identificato da un Central Index Key (CIK). Le API JSON di data.sec.gov non richiedono una chiave API e l’accesso automatizzato è limitato a 10 richieste al secondo.

EDGAR (Electronic Data Gathering, Analysis, and Retrieval) è il principale sistema della Securities and Exchange Commission (SEC) degli Stati Uniti attraverso il quale le società e altri soggetti depositano documenti ai sensi del Securities Act del 1933, del Securities Exchange Act del 1934, del Trust Indenture Act del 1939 e dell’Investment Company Act del 1940. L’accesso alla banca dati pubblica di EDGAR è gratuito. EDGAR assegna a ciascun soggetto depositante un identificativo denominato Central Index Key (CIK) e a ciascun deposito accettato un numero di acquisizione (accession number). La SEC pubblica inoltre lo storico dei depositi e i dati finanziari estratti dai documenti XBRL in formato JSON tramite le API REST di data.sec.gov, che non richiedono autenticazione né una chiave API.

**Noto anche come:** EDGAR, Electronic Data Gathering, Analysis, and Retrieval, Banca dati EDGAR della SEC, Sistema di deposito EDGAR, data.sec.gov

## Fatti chiave

- **Ente responsabile:** Securities and Exchange Commission degli Stati Uniti (EDGAR Business Office) [1]
- **Identificativo del depositante:** Central Index Key (CIK), completato con zeri iniziali fino a 10 cifre negli URL delle API [2]
- **Limite di richieste:** 10 richieste al secondo per utente (al 2026-11-21) [3]
- **Autenticazione delle API:** Nessuna, non è richiesta una chiave API (al 2026-11-21) [2]
- **Copertura della ricerca nel testo integrale:** Documenti depositati per via elettronica dal 2001 (al 2026-11-21) [6]

## Dati essenziali

- **Denominazione completa:** Electronic Data Gathering, Analysis, and Retrieval [1]
- **Ente responsabile:** Securities and Exchange Commission degli Stati Uniti [1]
- **Ufficio amministratore:** EDGAR Business Office [1]
- **Identificativo del depositante:** Central Index Key (CIK) [3]
- **Identificativo del deposito:** Numero di acquisizione (accession number), ad esempio 0001193125-15-118890 [3]
- **Accesso pubblico:** Gratuito [1]
- **API per l’accesso ai dati:** API REST di data.sec.gov con risposta in formato JSON: storico dei depositi (submissions), dati per voce contabile e società (company concept), dati XBRL di una società (company facts) e dati per periodo (frames) [2]
- **Autenticazione delle API:** Non richiesta (al 21 novembre 2026) [2]
- **Limite di richieste:** 10 richieste al secondo (al 21 novembre 2026) [3]
- **Orari di deposito:** Nei giorni lavorativi, dalle 6:00 alle 22:00, ora della costa orientale degli Stati Uniti (Eastern Time) [3]
- **Copertura della ricerca nel testo integrale:** Documenti depositati per via elettronica dal 2001 [6]
- **Accesso per i depositanti:** Credenziali di un account individuale Login.gov con autenticazione a più fattori [7]

## Che cos’è SEC EDGAR e chi lo usa per depositare documenti

La SEC descrive EDGAR (Electronic Data Gathering, Analysis, and Retrieval) come il principale sistema attraverso il quale le società e altri soggetti depositano documenti ai sensi del Securities Act del 1933, del Securities Exchange Act del 1934, del Trust Indenture Act del 1939 e dell’Investment Company Act del 1940.[1] Secondo una pagina della SEC verificata da ultimo il 28 novembre 2025, il sistema gestisce circa 4.700 depositi al giorno, mette a disposizione del pubblico 3.000 terabyte di dati all’anno e accoglie in media 40.000 nuovi depositanti ogni anno.[1] L’EDGAR Business Office è l’ufficio titolare del sistema e ne cura la governance, la pianificazione strategica e l’assistenza ai depositanti.[1]

La SEC precisa che sia le società statunitensi sia quelle estere devono depositare per via elettronica tramite EDGAR le dichiarazioni di registrazione, le relazioni periodiche e gli altri moduli, e che chiunque può consultare e scaricare gratuitamente le informazioni.[3] Oltre ai documenti depositati dalle società, la banca dati pubblica contiene informazioni fornite da fondi comuni di investimento, fondi negoziati in borsa (ETF), prodotti assicurativi a rendita variabile e persone fisiche.[1] EDGAR accetta nuovi depositi nei giorni lavorativi, dal lunedì al venerdì, dalle 6:00 alle 22:00, ora della costa orientale degli Stati Uniti (Eastern Time). Alcuni invii avviati dopo le 17:30, o dopo le 22:00 per i moduli 3, 4 e 5 relativi alle partecipazioni, sono pubblicati il giorno lavorativo successivo.[3]

La SEC iniziò a sviluppare un sistema di informativa elettronica nel 1983 e rese disponibile il sistema EDGAR operativo il 15 luglio 1992 ai depositanti che sceglievano di utilizzarlo. Le norme emanate il 23 febbraio 1993 resero obbligatorio il deposito elettronico, con un’introduzione graduale avviata il 26 aprile 1993. Le norme che imponevano agli emittenti esteri di depositare tramite EDGAR entrarono in vigore il 4 novembre 2002.[9] La pagina della SEC dedicata all’accesso ai dati indica che EDGAR è entrato in funzione nel 1994/1995 e che i suoi file di indice elencano tutti i documenti pubblici depositati a partire dal terzo trimestre del 1994.[3]

## Identificativi EDGAR: CIK e numeri di acquisizione

EDGAR assegna a ciascun depositante un identificativo numerico univoco, il Central Index Key (CIK), al momento dell’iscrizione per il deposito di documenti presso la SEC. Il CIK rimane associato in modo univoco al depositante e non viene riassegnato.[3] Tra i depositanti figurano società, fondi e persone fisiche. Uno stesso CIK può essere associato a più denominazioni se una società o un fondo ha cambiato nome.[3] Negli URL delle API di data.sec.gov il CIK è riportato con 10 cifre, aggiungendo zeri iniziali ove necessario.[2]

A ogni deposito accettato EDGAR assegna automaticamente un identificativo univoco, il numero di acquisizione (accession number). Nell’esempio fornito dalla SEC, 0001193125-15-118890, le prime dieci cifre rappresentano il CIK del soggetto che ha trasmesso il deposito, che può essere la società stessa o un intermediario incaricato. Le due cifre successive indicano l’anno e l’ultimo gruppo è il numero progressivo dei depositi trasmessi con quel CIK. La numerazione di norma riparte all’inizio di ogni anno solare, con alcune eccezioni.[3] La tabella riassume i formati dei due identificativi.[2][3]

| Identificativo | Formato nella documentazione della SEC | Entità identificata |
| --- | --- | --- |
| Central Index Key (CIK) | `CIK##########` negli URL delle API, con zeri iniziali fino a 10 cifre | Un depositante: società, fondo o persona fisica |
| Numero di acquisizione | `0001193125-15-118890`: CIK del soggetto che trasmette il deposito, anno a due cifre, numero progressivo | Un singolo deposito accettato |

I documenti depositati sono archiviati in percorsi costruiti a partire da entrambi gli identificativi. Nel percorso di esempio della SEC, `/Archives/edgar/data/1122304/000119312515118890/`, la prima sottodirectory corrisponde al CIK e la seconda al numero di acquisizione senza trattini, formato disponibile per i depositi effettuati dopo il 26 maggio 2000. È possibile esplorare le directory corrispondenti al CIK e al numero di acquisizione, mentre la directory superiore `/Archives/edgar/data/` non è esplorabile.[3] La SEC pubblica anche `company_tickers.json`, un file che associa i simboli di negoziazione ai CIK e alle denominazioni delle società. Lo aggiorna periodicamente senza garantirne l’accuratezza o la copertura.[3]

## Principali tipi di modulo EDGAR

EDGAR identifica ciascun deposito in base al tipo di modulo. Il suffisso «/A», come in 10-K/A, indica una modifica a un deposito precedente.[5] I tipi di modulo riportati di seguito figurano nelle guide della SEC alla consultazione dei documenti depositati e al modulo D.[5][11]

| Tipo di modulo | Descrizione |
| --- | --- |
| 10-K | Relazione annuale con bilancio d’esercizio sottoposto a revisione contabile |
| 10-Q | Relazione trimestrale con prospetti contabili trimestrali non sottoposti a revisione |
| 8-K | Comunicazione su eventi o informazioni rilevanti, pubblicata prima della relazione periodica successiva |
| S-1 | Dichiarazione di registrazione per l’offerta e la vendita di titoli al pubblico, spesso per un’offerta pubblica iniziale |
| 4 | Dichiarazione delle variazioni nella titolarità effettiva di titoli da parte di un insider della società, da depositare entro due giorni lavorativi dall’operazione |
| 20-F | Relazione annuale o dichiarazione di registrazione di un emittente privato estero |
| D | Comunicazione relativa a un’offerta di titoli esente da registrazione ai sensi della Regulation D |

Il modulo D su EDGAR è la comunicazione relativa a un’offerta esente da registrazione che la Regulation D impone di depositare presso la SEC. Il deposito deve avvenire entro 15 giorni dalla prima vendita di titoli. Secondo una pagina della SEC verificata da ultimo il 24 aprile 2026, la SEC non applica commissioni per aprire o mantenere un account EDGAR, né per depositare una comunicazione tramite il modulo D o una sua modifica.[11] Per poter depositare un modulo D, una società deve disporre di un account EDGAR e del CIK a esso associato.[11]

I prospetti contabili di diversi tipi di modulo EDGAR sono disponibili anche come dati strutturati. Le API XBRL di data.sec.gov coprono i moduli 10-Q, 10-K, 8-K, 20-F, 40-F e 6-K e le relative varianti. La SEC indica di aver introdotto il primo obbligo di utilizzo di XBRL nel 2009.[2] La SEC descrive XBRL come un formato basato su XML per la presentazione dei prospetti contabili, che possono essere depositati come file XML separati o incorporati nelle relazioni HTML in formato Inline XBRL.[2]

## API di data.sec.gov, dati XBRL per periodo e regole di accesso equo della SEC

La SEC mette a disposizione su data.sec.gov API REST che restituiscono i dati di EDGAR in formato JSON. Al 21 novembre 2026, queste API non richiedono autenticazione né una chiave API e coprono lo storico dei depositi di ciascun depositante e i dati XBRL tratti dai prospetti contabili.[2] La tabella elenca gli endpoint documentati.[2]

| Endpoint | Dati restituiti |
| --- | --- |
| `https://data.sec.gov/submissions/CIK##########.json` | Storico dei depositi di un soggetto, con metadati quali la denominazione attuale, le denominazioni precedenti, le borse di quotazione e i simboli di negoziazione |
| `https://data.sec.gov/api/xbrl/companyconcept/CIK##########/us-gaap/AccountsPayableCurrent.json` | Tutti i dati XBRL pubblicati da una società per una singola voce contabile |
| `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | I dati di tutte le voci contabili di una società in una sola richiesta |
| `https://data.sec.gov/api/xbrl/frames/us-gaap/AccountsPayableCurrent/USD/CY2019Q1I.json` | Un dato per ciascun soggetto dichiarante per il periodo di calendario richiesto |

L’endpoint `submissions` restituisce i depositi di almeno un anno o i 1.000 depositi più recenti, a seconda di quale insieme sia più ampio, e rinvia a file aggiuntivi per i depositi precedenti. L’endpoint `frames` accetta un periodo espresso come `CY####` per i dati annuali, `CY####Q#` per quelli trimestrali o `CY####Q#I` per i dati riferiti a una data puntuale. Per ciascun soggetto restituisce il dato che corrisponde meglio al periodo di calendario indicato. Gli endpoint XBRL aggregano soltanto i dati che utilizzano una tassonomia non personalizzata, come us-gaap, ifrs-full, dei o srt, e che si riferiscono all’intero soggetto depositante.[2] Le API sono aggiornate in tempo reale man mano che i depositi vengono pubblicati, con un ritardo di elaborazione in genere inferiore a un secondo per i depositi e a un minuto per i dati XBRL. Gli archivi completi dei due insiemi di dati (`submissions.zip` e `companyfacts.zip`) vengono ripubblicati ogni notte intorno alle 3:00, ora della costa orientale degli Stati Uniti.[2]

L’accesso automatizzato a EDGAR è soggetto alle regole di accesso equo della SEC. Al 21 novembre 2026, il limite è di 10 richieste al secondo e la SEC chiede ai client automatizzati di dichiarare uno user agent nelle intestazioni delle richieste. Il valore di esempio dell’intestazione `User-Agent` è composto dalla denominazione della società seguita dall’indirizzo email di un contatto amministrativo.[3] Il limite si applica a ciascun utente indipendentemente dal numero di computer utilizzati e la SEC si riserva il diritto di bloccare gli indirizzi IP da cui proviene un numero eccessivo di richieste.[4] data.sec.gov non supporta CORS e la SEC dichiara di non poter fornire assistenza tecnica per lo sviluppo o il debug di procedure di scaricamento automatizzate tramite script.[2]

## EDGAR Next: modifiche all’accesso dei depositanti e alla gestione degli account

EDGAR Next è il nome che la SEC attribuisce alle modifiche delle norme e dei moduli relativi all’accesso dei depositanti a EDGAR e alla gestione dei loro account, adottate dalla Commissione il 27 settembre 2024.[8] Le modifiche impongono ai depositanti di autorizzare persone identificate a gestire i propri account EDGAR e a chi agisce per loro conto di utilizzare credenziali di un account individuale ottenute tramite Login.gov. Le modifiche hanno inoltre aggiornato il modulo ID, utilizzato per richiedere l’accesso a EDGAR, e introdotto API facoltative che permettono ai depositanti di trasmettere documenti, consultare informazioni e gestire gli account.[8] L’uso del modulo ID aggiornato è diventato obbligatorio il 24 marzo 2025, data di entrata in vigore di tutte le modifiche, e il termine per adeguarsi a tutte le modifiche era il 15 settembre 2025.[8]

La pagina della SEC dedicata a EDGAR Next, verificata da ultimo il 22 dicembre 2025, indica che per depositare documenti su EDGAR è obbligatorio rispettare i requisiti di EDGAR Next e che il periodo di adesione si è chiuso. Il depositante deve aver aderito a EDGAR Next oppure aver ottenuto l’accoglimento di una domanda presentata tramite il modulo ID a partire dal 24 marzo 2025. Chi non dispone dell’accesso deve richiederlo presentando il modulo ID sul sito EDGAR Filer Management.[7] Per accedere a uno qualsiasi dei tre siti EDGAR (EDGAR Filer Management, EDGAR Online Forms ed EDGAR Filing) occorrono le credenziali di un account individuale Login.gov e l’autenticazione a più fattori. Le precedenti modalità di accesso sono state dismesse.[7] Le API riservate ai depositanti sono documentate separatamente dalle API pubbliche di data.sec.gov, in guide dedicate ai token API dei depositanti e degli utenti.[2]

## Che cosa non attesta un deposito su EDGAR

La presenza di un documento su SEC EDGAR non implica che la SEC ne abbia verificato il contenuto. La Division of Corporation Finance della SEC esamina i depositi in modo selettivo e precisa che il suo esame «non garantisce che le informazioni comunicate siano complete e accurate». La responsabilità della completezza e dell’accuratezza dell’informativa spetta alla società e agli altri soggetti che partecipano alla preparazione dei documenti depositati.[10] Ai sensi del Sarbanes-Oxley Act del 2002, ogni società soggetta a obblighi di informativa è sottoposta a un esame della Divisione, di portata variabile, almeno una volta ogni tre anni. La Divisione precisa inoltre che non valuta il merito di un’operazione né stabilisce se un investimento sia adatto a un determinato investitore.[10]

Un deposito su EDGAR non attesta neppure una registrazione o un’approvazione. Investor.gov, il sito della SEC per l’educazione degli investitori, precisa che depositare un documento presso la SEC non comporta la registrazione presso la stessa di una persona fisica o di un’impresa e che la SEC non rilascia certificati di registrazione.[12] La stessa pagina chiarisce che il deposito di un modulo D non dà alcuna indicazione sul fatto che una persona fisica o un’impresa sia registrata o disponga di una licenza presso la SEC.[12]

Anche gli strumenti pubblici di EDGAR hanno limiti di copertura. La ricerca nel testo integrale copre esclusivamente i documenti depositati per via elettronica dal 2001, compresi gli allegati.[6] Alcuni documenti sono ancora depositati in formato cartaceo e non sono accessibili tramite EDGAR. Dopo l’accettazione, il personale della SEC può rimuovere o correggere un deposito su richiesta del depositante, ad esempio se il documento è stato trasmesso per conto del depositante sbagliato o se duplica un documento precedente.[3]

## Domande frequenti

### Che cos’è un CIK?

Il Central Index Key (CIK) è l’identificativo numerico univoco che EDGAR assegna a un depositante quando si iscrive per depositare documenti presso la SEC. I CIK non vengono riassegnati e nelle API di data.sec.gov sono riportati con zeri iniziali fino a raggiungere 10 cifre. [3][2]

### Le API di SEC EDGAR richiedono una chiave API?

No. Al 21 novembre 2026, la SEC indica che le API di data.sec.gov non richiedono autenticazione né chiavi API. Le richieste automatizzate sono limitate a 10 al secondo e la SEC chiede ai client di dichiarare uno user agent nelle intestazioni delle richieste. [2][3]

### La SEC verifica l’accuratezza dei documenti depositati su EDGAR?

La Division of Corporation Finance della SEC esamina i depositi in modo selettivo e precisa che il suo esame non garantisce che le informazioni comunicate siano complete e accurate. La responsabilità della completezza e dell’accuratezza dell’informativa spetta alla società e agli altri soggetti che partecipano alla preparazione dei documenti depositati. [10]

### A quando risalgono i primi depositi disponibili su EDGAR?

La SEC indica che EDGAR è entrato in funzione nel 1994/1995 e che i file di indice elencano i documenti pubblici depositati a partire dal terzo trimestre del 1994. La ricerca nel testo integrale copre i documenti depositati per via elettronica dal 2001. [3][6]

### Che cos’è EDGAR Next?

EDGAR Next è l’insieme delle modifiche alle norme e ai moduli relativi all’accesso dei depositanti e alla gestione degli account, adottate dalla SEC il 27 settembre 2024. Le modifiche sono entrate in vigore il 24 marzo 2025, con obbligo di adeguamento entro il 15 settembre 2025. Per accedere a EDGAR occorrono ora le credenziali di un account individuale Login.gov e l’autenticazione a più fattori. [8][7]

### Qual è la differenza tra i moduli 10-K, 10-Q e 8-K?

Il modulo 10-K è la relazione annuale con il bilancio sottoposto a revisione contabile. Il modulo 10-Q è la relazione trimestrale con prospetti contabili non sottoposti a revisione. Il modulo 8-K comunica eventi o informazioni rilevanti prima della successiva relazione trimestrale o annuale prevista. [5]

## Frasi citabili

- EDGAR è l’acronimo di Electronic Data Gathering, Analysis, and Retrieval. [1]
- I CIK assegnati da EDGAR restano associati in modo univoco al depositante e non vengono riassegnati. [3]
- Al 21 novembre 2026, le API della SEC su data.sec.gov non richiedono autenticazione né chiavi API. [2]
- Al 21 novembre 2026, il limite massimo stabilito dalla SEC per l’accesso automatizzato a EDGAR è di 10 richieste al secondo. [3]
- La ricerca nel testo integrale di EDGAR copre i documenti depositati per via elettronica dal 2001. [6]
- La SEC ha adottato le modifiche alle norme e ai moduli di EDGAR Next il 27 settembre 2024. [8]
- La Division of Corporation Finance della SEC afferma che l’esame dei documenti depositati non garantisce la completezza e l’accuratezza delle informazioni comunicate. [10]
- Il modulo D deve essere depositato entro 15 giorni dalla prima vendita di titoli. [11]

## Cronologia

- 1992-07-15: Il sistema EDGAR operativo è messo a disposizione dei depositanti su base volontaria. [9]
- 1993-02-23: La SEC pubblica i provvedimenti con cui adotta norme provvisorie che impongono il deposito elettronico. [9]
- 1993-04-26: Inizia il passaggio graduale dei depositanti al sistema EDGAR. [9]
- 1994-12-19: Il provvedimento SEC n. 33-7122 rende definitive le norme provvisorie di EDGAR e le estende a tutti i soggetti statunitensi registrati presso la SEC. [9]
- 1999-06-28: EDGAR inizia ad accettare depositi effettivi in formato HTML. [9]
- 2002-11-04: Entrano in vigore le norme che impongono agli emittenti esteri di depositare i documenti presso la SEC tramite EDGAR. [9]
- 2024-09-27: La SEC adotta le modifiche alle norme e ai moduli di EDGAR Next relative all’accesso dei depositanti e alla gestione degli account. [8]
- 2025-03-24: Entrano in vigore le modifiche di EDGAR Next e diventa obbligatorio utilizzare il modulo ID aggiornato. [8]
- 2025-09-15: Diventa obbligatorio rispettare tutte le modifiche alle norme e ai moduli di EDGAR Next. [8]

## Fonti

1. SEC.gov | About EDGAR. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/about-edgar (verificato 2026-11-21; tier 1: government or public registry)
2. SEC.gov | EDGAR Application Programming Interfaces (APIs). U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-application-programming-interfaces (verificato 2026-11-21; tier 1: government or public registry)
3. SEC.gov | Accessing EDGAR Data. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data (verificato 2026-11-21; tier 1: government or public registry)
4. SEC.gov | Developer Resources. U.S. Securities and Exchange Commission. https://www.sec.gov/about/developer-resources (verificato 2026-11-21; tier 1: government or public registry)
5. SEC.gov | Using EDGAR to Research Investments. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/using-edgar-research-investments (verificato 2026-11-21; tier 1: government or public registry)
6. SEC.gov | EDGAR Full Text Search FAQ. U.S. Securities and Exchange Commission. https://www.sec.gov/edgar/search/efts-faq.html (verificato 2026-11-21; tier 1: government or public registry)
7. SEC.gov | EDGAR Next: Improving Filer Access and Account Management. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/improving-edgar/edgar-next-improving-filer-access-account-management (verificato 2026-11-21; tier 1: government or public registry)
8. SEC.gov | SEC Adopts Improvements to EDGAR System to Enhance Security, Filer Access, and Account Management. U.S. Securities and Exchange Commission. pubblicato 2024-09-27. https://www.sec.gov/newsroom/press-releases/2024-155 (verificato 2026-11-21; tier 1: government or public registry)
9. Electronic Filing and EDGAR (October 2006). U.S. Securities and Exchange Commission. pubblicato 2006-10-03. https://www.sec.gov/info/edgar/regoverview.htm (verificato 2026-11-21; tier 1: government or public registry)
10. SEC.gov | Filing Review Process. U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/corpfin/cffilingreview.htm (verificato 2026-11-21; tier 1: government or public registry)
11. SEC.gov | What is Form D?. U.S. Securities and Exchange Commission. https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/what-form-d (verificato 2026-11-21; tier 1: government or public registry)
12. False Claims of SEC Registration | Investor.gov. U.S. Securities and Exchange Commission, Investor.gov. https://www.investor.gov/protect-your-investments/fraud/types-fraud/false-claims-sec-registration (verificato 2026-11-21; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "SEC EDGAR." Versione d47dbb4d, 2026-11-21. https://mimirwiki.com/it/wiki/sec-edgar

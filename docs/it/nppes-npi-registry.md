---
title: "NPPES e il National Provider Identifier (NPI)"
subtitle: "Sistema federale statunitense che assegna identificativi a 10 cifre ai fornitori di assistenza sanitaria e li pubblica nel NPI Registry"
canonical_url: https://mimirwiki.com/it/wiki/nppes-npi-registry
language: it
page_class: anchor
revision_sha256: dee7d91795fff8ce16aa333cbf53fcd82612dff85d2d58245276face2a47e31b
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/nppes-npi-registry.md
  txt: https://mimirwiki.com/it/wiki/nppes-npi-registry.txt
  json: https://mimirwiki.com/it/wiki/nppes-npi-registry.json
  jsonld: https://mimirwiki.com/it/wiki/nppes-npi-registry.jsonld
translations:
  en: https://mimirwiki.com/wiki/nppes-npi-registry
  ko: https://mimirwiki.com/ko/wiki/nppes-npi-registry
  ja: https://mimirwiki.com/ja/wiki/nppes-npi-registry
  zh: https://mimirwiki.com/zh/wiki/nppes-npi-registry
  es: https://mimirwiki.com/es/wiki/nppes-npi-registry
  de: https://mimirwiki.com/de/wiki/nppes-npi-registry
  fr: https://mimirwiki.com/fr/wiki/nppes-npi-registry
  pt: https://mimirwiki.com/pt/wiki/nppes-npi-registry
  ru: https://mimirwiki.com/ru/wiki/nppes-npi-registry
  hi: https://mimirwiki.com/hi/wiki/nppes-npi-registry
  ar: https://mimirwiki.com/ar/wiki/nppes-npi-registry
---

# NPPES e il National Provider Identifier (NPI)

> NPPES è il sistema dei Centers for Medicare & Medicaid Services (CMS) statunitensi che assegna i National Provider Identifier (NPI), gli identificativi standard HIPAA a 10 cifre per i fornitori di assistenza sanitaria. I suoi dati pubblici sono consultabili nell'NPI Registry, interrogabili tramite un'API di sola lettura e scaricabili in file mensili e settimanali. Un NPI non conferma che un fornitore sia abilitato all'esercizio della professione o accreditato.

Il National Plan and Provider Enumeration System (NPPES) è il sistema attraverso cui i Centers for Medicare & Medicaid Services (CMS), l'ente federale statunitense, assegnano i National Provider Identifier (NPI) ai fornitori di assistenza sanitaria. L'NPI è l'identificativo sanitario unico standard per i fornitori, adottato ai sensi dell'Health Insurance Portability and Accountability Act del 1996 (HIPAA): un identificativo numerico di 10 posizioni con una cifra di controllo nella decima posizione e senza informazioni sul fornitore codificate nel numero. Il CMS pubblica la parte divulgabile pubblicamente di ciascun record NPPES tramite il sito di ricerca NPI Registry, un'API di sola lettura e file scaricabili. Il CMS precisa che il rilascio di un NPI non garantisce né convalida che un fornitore sia abilitato all'esercizio della professione o accreditato.

**Noto anche come:** NPPES, National Plan and Provider Enumeration System, NPI, National Provider Identifier, NPI Registry, NPPES NPI Registry

## Fatti chiave

- **Formato dell'identificativo:** 10 cifre numeriche, l'ultima è una cifra di controllo Luhn [4]
- **Gestore:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Versione dell'API pubblica:** 2.1 (versioni 1.0 e 2.0 ritirate) (al 2026-11-21) [5]
- **Limite di risultati dell'API:** 200 record per richiesta, 1.200 per ricerca usando skip (al 2026-11-21) [5]
- **Cadenza dei file bulk:** File completo di sostituzione mensile, file incrementale settimanale (al 2026-11-21) [8]

## Dati essenziali

- **Nome completo:** National Plan and Provider Enumeration System [6]
- **Gestito da:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Identificativo rilasciato:** National Provider Identifier (NPI) [1]
- **Formato dell'identificativo:** Numerico a 10 posizioni, cifra di controllo in posizione 10 [3]
- **Algoritmo della cifra di controllo:** Formula di Luhn (modulo 10 «double-add-double») [4]
- **Base giuridica:** HIPAA Administrative Simplification, 45 CFR Parte 162 Sottoparte D [2]
- **Regola finale:** 69 FR 3434, pubblicata il 2004-01-23 [2]
- **Tipi di entità:** Tipo 1 (individui), Tipo 2 (organizzazioni) [10]
- **Ricerca pubblica:** NPI Registry, npiregistry.cms.hhs.gov [6]
- **API:** API JSON di sola lettura, versione 2.1 (al 2026-11-21) [5]
- **Dati bulk:** File completo di sostituzione mensile, file incrementali settimanali, file mensile di disattivazione, tutti in Versione 2 (al 2026-11-21) [7]
- **Set di codici specialità:** Health Care Provider Taxonomy, mantenuta dal National Uniform Claim Committee [11]

## Formato del National Provider Identifier e cifra di controllo

Il National Provider Identifier (NPI) assegnato tramite NPPES è definito dalla normativa federale come un identificativo numerico di 10 posizioni, la decima delle quali è una cifra di controllo, che non contiene informazioni sul fornitore di assistenza sanitaria.[3] Il CMS descrive l'NPI come privo di informazioni intrinseche: le cifre non codificano dati come lo stato di residenza del fornitore o la sua specializzazione medica.[1]

Un documento dei requisiti del CMS datato 23 gennaio 2004 specifica che l'NPI è composto da nove cifre numeriche seguite da una cifra di controllo, e che gli NPI sono inizialmente rilasciati con una prima cifra pari a 1 o 2, in modo da non entrare in collisione con altri identificativi di emittenti di tessere.[4] La cifra di controllo è calcolata con la formula di Luhn per la cifra di controllo modulo 10 «double-add-double». Quando un NPI viene usato come identificativo dell'emittente su una tessera sanitaria standard, gli fa precedere il prefisso 80840, dove 80 indica le applicazioni sanitarie e 840 indica gli Stati Uniti, e la cifra di controllo viene sempre calcolata come se tale prefisso fosse presente. Per un NPI scritto senza prefisso, ciò si ottiene aggiungendo la costante 24 alla somma di Luhn.[4] Nell'esempio svolto dal CMS, l'identificativo a nove cifre 123456789 produce la cifra di controllo 3 e l'NPI 1234567893.[4]

Le regole di formato del documento CMS sono riassunte di seguito.[4]

| Proprietà | Valore |
| --- | --- |
| Lunghezza | 10 posizioni numeriche |
| Struttura | Identificativo di 9 cifre seguito da 1 cifra di controllo |
| Prima cifra al primo rilascio | 1 o 2 |
| Algoritmo della cifra di controllo | Formula di Luhn (modulo 10 «double-add-double») |
| Prefisso dell'emittente di tessera | 80840 |
| Costante aggiunta in assenza del prefisso | 24 |

## Chi deve ottenere e usare un National Provider Identifier

Il National Provider Identifier deve essere ottenuto da ogni fornitore di assistenza sanitaria coperto (covered health care provider), termine che la regola finale NPI applica ai fornitori che trasmettono in forma elettronica qualsiasi informazione sanitaria in relazione a una transazione per la quale il Segretario della Sanità e dei Servizi Umani ha adottato uno standard.[2] Ai sensi del 45 CFR 162.410, un fornitore coperto deve usare il proprio NPI per identificarsi nelle transazioni standard, comunicare l'NPI su richiesta a qualsiasi entità che ne abbia bisogno per una transazione standard e segnalare le modifiche ai dati richiesti entro 30 giorni dalla modifica.[3] I piani sanitari e i clearinghouse sanitari (health care clearinghouses) devono usare l'NPI di qualsiasi fornitore cui ne sia stato assegnato uno nelle transazioni standard, e un piano sanitario non può richiedere a un fornitore che ha già un NPI di ottenerne un altro.[3]

Un fornitore di assistenza sanitaria che non è un'entità coperta può ottenere comunque un NPI.[3] Il regolamento richiede inoltre che un'organizzazione che è un fornitore coperto si assicuri che i prescrittori che sono suoi membri, dipendenti o collaboratori, e che non sono essi stessi entità coperte, ottengano un NPI da NPPES.[3] Il preambolo della regola finale indica come esempi di persone che forniscono assistenza sanitaria senza necessariamente effettuare transazioni coperte, ma comunque idonee a ottenere un NPI, gli infermieri professionali, gli igienisti dentali e i tecnici.[2]

La regola finale NPI è stata pubblicata il 23 gennaio 2004 ed è entrata in vigore il 23 maggio 2005, primo giorno in cui i fornitori potevano presentare domanda. I fornitori coperti, i clearinghouse sanitari e i piani sanitari diversi dai piccoli piani sanitari dovevano conformarsi entro il 23 maggio 2007, e i piccoli piani sanitari entro il 23 maggio 2008.[2] Il preambolo della regola finale descrive l'NPI come un identificativo duraturo. Per un individuo è inteso come permanente e, per un'organizzazione, non è richiesto un nuovo NPI dopo un cambio di proprietà, nome, indirizzo o classificazione della tassonomia.[2] Un NPI disattivato non viene assegnato a nessun altro fornitore.[3]

## Tipi di entità NPPES: NPI di Tipo 1 e Tipo 2

NPPES assegna ogni National Provider Identifier secondo uno dei due tipi di entità, scelto nella domanda NPI. L'Entity Type 1 riguarda gli individui che erogano assistenza sanitaria, come medici, odontoiatri, infermieri, chiropratici, farmacisti e fisioterapisti. L'Entity Type 2 riguarda le organizzazioni che erogano assistenza sanitaria o forniscono forniture sanitarie, come ospedali, agenzie di assistenza domiciliare, aziende di ambulanze, studi associati, health maintenance organization (HMO), fornitori di attrezzature mediche durevoli e farmacie.[10]

Il modulo di domanda CMS-10114 precisa che una ditta individuale è un individuo di Entity Type 1 e può ottenere un solo NPI, mentre un individuo costituito in società può detenere personalmente un NPI di Tipo 1 e un NPI di Tipo 2 per la società.[10] Un'organizzazione può anche ottenere NPI separati per le sue articolazioni (subparts), che il modulo descrive come componenti di un fornitore organizzato che possono trovarsi in una sede diversa o fornire un diverso tipo di assistenza sanitaria.[3][10] Nell'API del NPI Registry i due tipi compaiono con i valori `NPI-1` e `NPI-2`.[5]

I fornitori di assistenza sanitaria possono richiedere un NPI in tre modi: online tramite NPPES, tramite un'organizzazione di Electronic File Interchange che trasmette in blocco i dati della domanda con il consenso del fornitore, oppure inviando per posta il modulo cartaceo CMS-10114 al NPI Enumerator.[12] È richiesto un codice primario Healthcare Provider Taxonomy e possono essere indicati fino a 15 codici di tassonomia.[9] L'insieme dei codici di tassonomia è mantenuto dal National Uniform Claim Committee (NUCC), e ciascun codice è un valore alfanumerico di dieci caratteri organizzato su tre livelli: raggruppamento del fornitore, classificazione e area di specializzazione.[11]

## Ricerca nel NPI Registry e API NPPES (versione 2.1)

L'NPI Registry all'indirizzo npiregistry.cms.hhs.gov è descritto dal CMS come un elenco gratuito di tutti i record NPI attivi. Mostra le parti di un record NPI che il CMS considera di rilevanza pubblica, tra cui il nome del fornitore, la specializzazione (tassonomia) e l'indirizzo professionale.[6] I record possono essere cercati per numero NPI, tipo di NPI, descrizione della tassonomia, nome del fornitore o dell'organizzazione, nome del responsabile autorizzato, città, stato, paese e codice postale. La ricerca restituisce solo i primi 2.100 risultati corrispondenti. Dal 25 giugno 2024 NPPES limita il numero di interrogazioni del Registry che possono essere completate per ora, sebbene la pagina di ricerca non indichi la cifra oraria, e la stessa pagina precisa che le interrogazioni in blocco devono usare il file di diffusione dei dati.[6]

L'API NPPES è un'interfaccia di sola lettura che restituisce i dati del Registry in formato JSON e recupera i propri dati da NPPES ogni giorno.[5] Al 2026-11-21 l'unica versione supportata è la 2.1: il CMS afferma che le versioni 1.0 e 2.0 sono ritirate e che le richieste senza il parametro di versione non funzionano più, e indica come data prevista per la dismissione della versione 2.1 «TBD» (da definire). L'endpoint è `https://npiregistry.cms.hhs.gov/api/?version=2.1`.[5] I limiti di richiesta documentati nella pagina di aiuto dell'API sono i seguenti.[5]

| Voce | Valore al 2026-11-21 |
| --- | --- |
| Versione supportata | 2.1 |
| Valore predefinito di `limit` | 10 |
| Valore massimo di `limit` | 200 risultati per richiesta |
| Valore massimo di `skip` | 1.000 record |
| Record massimi per un insieme di criteri | 1.200, in sei richieste |
| Formato della risposta | JSON |

I parametri di ricerca documentati per la versione 2.1 includono `number`, `enumeration_type`, `taxonomy_description`, `first_name`, `last_name`, `organization_name`, `city`, `state`, `postal_code`, `country_code`, `limit` e `skip`, e l'elenco documentato non contiene alcuna chiave API o parametro di autenticazione. I campi di nome e codice postale accettano un carattere jolly finale dopo almeno due caratteri.[5] La risposta JSON contiene un array di indirizzi (addresses) il cui primo elemento è la sede professionale principale e il cui secondo elemento è l'indirizzo postale, un array di tassonomie (taxonomies) di fino a 15 elementi, un array di altri identificativi (other identifiers) di fino a 50 elementi, e array per altri nomi, endpoint e sedi professionali aggiuntive.[5]

## File di diffusione dei dati NPPES scaricabili

I dati NPPES sono pubblicati anche come file scaricabili. Il CMS ha iniziato a rendere disponibili i dati dei fornitori NPPES divulgabili ai sensi del Freedom of Information Act (FOIA) nel settembre 2007, in due forme: l'NPI Registry, una banca dati solo interrogabile aggiornata ogni giorno, e il file scaricabile. Il CMS non addebita alcun costo per la consultazione o il download dei dati.[8] Vengono prodotti tre tipi di file: un file NPI mensile di sostituzione completa, un file NPI settimanale incrementale e un file di disattivazione NPI di sostituzione completa. Il file settimanale contiene solo i dati di una data settimana, inclusi gli NPI appena assegnati, gli aggiornamenti e gli NPI appena disattivati, ed è destinato a essere usato insieme all'ultimo file mensile.[8]

Il download mensile è un archivio ZIP che contiene un documento readme, un documento con i valori dei codici, un file di intestazione e un file di dati separato da virgole in cui ogni valore è racchiuso tra virgolette doppie. Il CMS segnala che il file di dati supera i 4 GB e che non è offerta alcuna assistenza tecnica o help desk per il download o l'uso dei dati.[8] Dal 18 giugno 2018 ogni archivio include anche tre file di riferimento: Other Name, Practice Location ed Endpoint.[8] Per un NPI disattivato, i file divulgano solo l'NPI e la sua data di disattivazione.[8]

Al 2026-11-21 la pagina NPI Files offre solo file in Versione 2. NPPES ha interrotto il supporto per la Versione 1 dei file mensili e settimanali a partire dal 3 marzo 2026, e la Versione 2 ha limiti di caratteri estesi per i campi First Name e Legal Business Name.[7] Il 2026-11-21 la pagina elencava un file mensile datato 9 novembre 2026 (un archivio ZIP da 1.079,11 MB), un aggiornamento mensile di disattivazione della stessa data e aggiornamenti settimanali relativi al periodo dal 2 all'8 novembre e dal 9 al 15 novembre 2026.[7]

## Ciò che NPPES e NPI Registry non verificano

NPPES e l'NPI Registry non verificano la licenza o le credenziali di un fornitore. La pagina di ricerca del Registry, la pagina di aiuto dell'API e la pagina NPI Files riportano tutte la stessa avvertenza del CMS: «Il rilascio di un NPI non garantisce né convalida che il fornitore di assistenza sanitaria sia abilitato all'esercizio della professione o accreditato.»[5][6][7] I dati del Registry e dei file scaricabili sono quelli comunicati a NPPES dal fornitore, da un soggetto che agisce per suo conto o dal responsabile autorizzato di un'organizzazione, e il CMS chiede ai fornitori di correggere le informazioni errate.[8]

Diversi campi di NPPES che assomigliano a credenziali sono forniti dai fornitori stessi. Gli elementi di dati divulgati per i fornitori individuali includono il numero di licenza e il codice dello stato della licenza.[9] I codici di tassonomia sono scelti autonomamente dal fornitore, e il NUCC precisa che l'ambito dell'abilitazione professionale non rientra nella competenza dell'insieme di codici di tassonomia.[11] L'NPI stesso non contiene informazioni su specializzazione o ubicazione.[1]

Alcuni dati NPPES non vengono mai pubblicati. I numeri di previdenza sociale (Social Security), gli Individual Taxpayer Identification Number dell'IRS e le date di nascita sono stati ritenuti non divulgabili ai sensi del FOIA e non vengono rilasciati.[9] In senso opposto, un fornitore con un NPI attivo non può rinunciare alla divulgazione né sopprimere il proprio record.[8] Il preambolo della regola finale del 2004 affermava inoltre che i collegamenti tra i vari tipi di NPI non sarebbero stati mantenuti nel sistema di assegnazione, e che le informazioni su proprietà e costituzione in società non vi sarebbero state contenute.[2]

## Domande frequenti

### Che cos'è un numero NPI?

Un National Provider Identifier (NPI) è l'identificativo unico standard HIPAA per i fornitori di assistenza sanitaria negli Stati Uniti. È un numero a 10 cifre con una cifra di controllo nell'ultima posizione e senza informazioni codificate sul fornitore, ed è assegnato tramite NPPES, il sistema di assegnazione dei Centers for Medicare & Medicaid Services. [1][3][6]

### Avere un NPI significa che un fornitore è abilitato all'esercizio della professione?

No. Il CMS precisa nell'NPI Registry che il rilascio di un NPI non garantisce né convalida che un fornitore di assistenza sanitaria sia abilitato all'esercizio della professione o accreditato. I dati NPPES sono comunicati dagli stessi fornitori e i codici di tassonomia sono scelti autonomamente. [6][8][11]

### Come si calcola la cifra di controllo dell'NPI?

La decima cifra è una cifra di controllo di Luhn (modulo 10 «double-add-double») calcolata come se il prefisso 80840 precedesse il numero. Quando il prefisso non è scritto, alla somma di Luhn si aggiunge la costante 24. Nell'esempio del CMS, 123456789 produce la cifra di controllo 3, dando l'NPI 1234567893. [4]

### Qual è la differenza tra un NPI di Tipo 1 e uno di Tipo 2?

Gli NPI di Entity Type 1 sono rilasciati agli individui che erogano assistenza sanitaria, comprese le ditte individuali, che possono ottenerne un solo NPI. Gli NPI di Entity Type 2 sono rilasciati alle organizzazioni come ospedali, studi associati e farmacie, e alle loro articolazioni (subparts). [10]

### Quali sono i limiti dell'API del NPI Registry?

Al 2026-11-21 l'API supporta solo la versione 2.1, restituisce al massimo 200 risultati per richiesta e consente al parametro skip di scorrere fino a 1.000 record, per un massimo di 1.200 record per insieme di criteri di ricerca. Il CMS indirizza gli utenti che necessitano di dati in blocco al file scaricabile di diffusione dei dati. [5][6]

### Con quale frequenza vengono aggiornati i dati pubblici NPPES?

Il CMS descrive l'NPI Registry come aggiornato ogni giorno, e l'API recupera i dati da NPPES quotidianamente. Il file scaricabile di sostituzione completa viene pubblicato mensilmente e i file incrementali sono pubblicati settimanalmente. [5][8]

## Frasi citabili

- Il National Provider Identifier è un identificativo numerico di 10 posizioni con una cifra di controllo nella decima posizione. [3]
- La cifra di controllo dell'NPI è calcolata con la formula di Luhn come se il prefisso 80840 precedesse il numero. [4]
- Il CMS afferma che il rilascio di un NPI non garantisce né convalida che un fornitore di assistenza sanitaria sia abilitato all'esercizio della professione o accreditato. [6]
- Al 2026-11-21, l'API NPPES NPI Registry supporta solo la versione 2.1. [5]
- Al 2026-11-21, una richiesta all'API NPPES NPI Registry restituisce al massimo 200 risultati per richiesta. [5]
- NPPES pubblica un file NPI completo di sostituzione mensile e un file NPI incrementale settimanale. [8]
- La regola finale NPI è stata pubblicata nel Federal Register il 23 gennaio 2004 al 69 FR 3434. [2]
- I numeri di previdenza sociale, gli Individual Taxpayer Identification Number dell'IRS e le date di nascita detenuti in NPPES non vengono rilasciati al pubblico. [9]

## Cronologia

- 2004-01-23: Il Dipartimento della Salute e dei Servizi Umani pubblica la regola finale NPI (69 FR 3434), adottando il National Provider Identifier come identificativo sanitario unico standard per i fornitori di assistenza sanitaria. [2]
- 2005-05-23: La regola finale NPI entra in vigore e i fornitori di assistenza sanitaria possono iniziare a richiedere un NPI. [2]
- 2006-05-01: Diventa disponibile il processo Electronic File Interchange per l'assegnazione in blocco. [9]
- 2007-05-23: Data di conformità per i fornitori di assistenza sanitaria coperti, i clearinghouse sanitari e i piani sanitari diversi dai piccoli piani sanitari. [2]
- 2007-05-30: Il CMS pubblica nel Federal Register l'avviso di diffusione dei dati NPPES (CMS-6060-N). [9]
- 2008-05-23: Data di conformità per i piccoli piani sanitari. [2]
- 2018-06-18: Il file NPPES scaricabile compresso inizia a includere i file di riferimento Other Name, Practice Location ed Endpoint. [8]
- 2024-06-25: NPPES inizia a limitare il numero di interrogazioni NPI Registry che possono essere completate per ora. [6]
- 2026-03-03: NPPES interrompe il supporto per la Versione 1 dei file scaricabili mensili e settimanali. [7]

## Fonti

1. National Provider Identifier Standard (NPI) | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand (verificato 2026-11-21; tier 1: government or public registry)
2. HIPAA Administrative Simplification: Standard Unique Health Identifier for Health Care Providers. Federal Register, Department of Health and Human Services. pubblicato 2004-01-23. https://www.federalregister.gov/documents/2004/01/23/04-1149/hipaa-administrative-simplification-standard-unique-health-identifier-for-health-care-providers (verificato 2026-11-21; tier 1: government or public registry)
3. 45 CFR Part 162 Subpart D: Standard Unique Health Identifier for Health Care Providers. Electronic Code of Federal Regulations (eCFR). https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-162/subpart-D (verificato 2026-11-21; tier 1: government or public registry)
4. Requirements for National Provider Identifier (NPI) and NPI Check Digit. Centers for Medicare & Medicaid Services. pubblicato 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (verificato 2026-11-21; tier 1: government or public registry)
5. NPPES NPI Registry: NPPES API Help. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/api-page (verificato 2026-11-21; tier 1: government or public registry)
6. NPPES NPI Registry: Search NPI Records. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/search (verificato 2026-11-21; tier 1: government or public registry)
7. NPI Files. Centers for Medicare & Medicaid Services. https://download.cms.gov/nppes/NPI_Files.html (verificato 2026-11-21; tier 1: government or public registry)
8. Data Dissemination | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/data-dissemination (verificato 2026-11-21; tier 1: government or public registry)
9. HIPAA Administrative Simplification: National Plan and Provider Enumeration System Data Dissemination. Federal Register, Centers for Medicare & Medicaid Services. pubblicato 2007-05-30. https://www.federalregister.gov/documents/2007/05/30/07-2651/hipaa-administrative-simplification-national-plan-and-provider-enumeration-system-data-dissemination (verificato 2026-11-21; tier 1: government or public registry)
10. CMS-10114 National Provider Identifier (NPI) Application/Update Form. Centers for Medicare & Medicaid Services. https://www.cms.gov/Medicare/CMS-Forms/CMS-Forms/downloads/CMS10114.pdf (verificato 2026-11-21; tier 1: government or public registry)
11. National Uniform Claim Committee - Provider Taxonomy. National Uniform Claim Committee. https://www.nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40 (verificato 2026-11-21; tier 3: official site)
12. How to Apply | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/how-apply (verificato 2026-11-21; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "NPPES e il National Provider Identifier (NPI)." Versione dee7d917, 2026-11-24. https://mimirwiki.com/it/wiki/nppes-npi-registry

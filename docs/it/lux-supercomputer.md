---
title: "Supercomputer Lux"
subtitle: "Supercomputer per intelligenza artificiale e calcolo ad alte prestazioni basato su AMD presso l'Oak Ridge National Laboratory"
canonical_url: https://mimirwiki.com/it/wiki/lux-supercomputer
language: it
page_class: entity
revision_sha256: e4884e562f5ca45837ccf315538ee2901d36a8fc4e6ee0daabcd7e6b9254e2ce
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/lux-supercomputer.md
  txt: https://mimirwiki.com/it/wiki/lux-supercomputer.txt
  json: https://mimirwiki.com/it/wiki/lux-supercomputer.json
  jsonld: https://mimirwiki.com/it/wiki/lux-supercomputer.jsonld
translations:
  en: https://mimirwiki.com/wiki/lux-supercomputer
  ko: https://mimirwiki.com/ko/wiki/lux-supercomputer
  ja: https://mimirwiki.com/ja/wiki/lux-supercomputer
  zh: https://mimirwiki.com/zh/wiki/lux-supercomputer
  es: https://mimirwiki.com/es/wiki/lux-supercomputer
  de: https://mimirwiki.com/de/wiki/lux-supercomputer
  fr: https://mimirwiki.com/fr/wiki/lux-supercomputer
  pt: https://mimirwiki.com/pt/wiki/lux-supercomputer
  ru: https://mimirwiki.com/ru/wiki/lux-supercomputer
  hi: https://mimirwiki.com/hi/wiki/lux-supercomputer
  ar: https://mimirwiki.com/ar/wiki/lux-supercomputer
---

# Supercomputer Lux

> Il Supercomputer Lux è un sistema di intelligenza artificiale e calcolo ad alte prestazioni basato su AMD, realizzato da Hewlett Packard Enterprise presso il Laboratorio Nazionale di Oak Ridge del Dipartimento dell'Energia degli Stati Uniti. Aperto agli utenti scientifici il 16 novembre 2026, Lux ha debuttato al 14° posto della classifica TOP500 di novembre 2026 con 220,79 petaflop in High Performance Linpack. Alla data del 2026-11-23 è composto da 504 nodi HPE ProLiant Compute XD685 con 4.032 GPU AMD Instinct MI355X e supporta la Genesis Mission del DOE.

Il Supercomputer Lux (designato anche Lux SI+HPC Supercomputer) è un cluster per intelligenza artificiale e calcolo ad alte prestazioni gestito dall'Oak Ridge Leadership Computing Facility (OLCF) presso il Laboratorio Nazionale di Oak Ridge (ORNL) del Dipartimento dell'Energia degli Stati Uniti (DOE), a Oak Ridge, nel Tennessee. Sviluppato tramite un partenariato di co-investimento pubblico-privato tra il Dipartimento dell'Energia, Advanced Micro Devices (AMD) e Hewlett Packard Enterprise (HPE), Lux è stato aperto agli utenti scientifici il 16 novembre 2026 come primo AI Factory dedicato alla Genesis Mission del DOE. Lo stesso giorno il sistema ha debuttato al 14° posto della 68ª edizione della classifica TOP500, con una prestazione di 220,79 petaflop in High Performance Linpack (HPL). Alla data del 2026-11-23, la documentazione OLCF specifica che Lux è composto da 504 nodi HPE ProLiant Compute XD685, ciascuno dotato di due processori AMD EPYC 9575F a 64 core e otto GPU AMD Instinct MI355X (4.032 GPU e circa 1,1 petabyte di memoria HBM3E in totale), con una prestazione di picco del sistema pari a 317 petaflop in FP64, 20 exaflop in FP8 e 40 exaflop in FP4.

**Noto anche come:** Lux, Lux SI+HPC Supercomputer, Cluster AMD Lux SI, ORNL Lux

## Fatti chiave

- **Operatore e ubicazione:** Oak Ridge Leadership Computing Facility (OLCF), Laboratorio Nazionale di Oak Ridge, Tennessee [1]
- **Debutto nella TOP500:** 14° posto nella classifica TOP500 di novembre 2026 (220,79 petaflop HPL) (al 2026-11-16) [1]
- **Architettura del sistema:** 504 nodi HPE ProLiant Compute XD685; 1.008 CPU AMD EPYC 9575F; 4.032 GPU AMD Instinct MI355X (al 2026-11-23) [4]
- **Prestazioni di picco:** 40 EFLOPS (inferenza FP4), 20 EFLOPS (addestramento FP8), 317 PFLOPS (simulazione FP64) (al 2026-11-23) [3]
- **Ripartizione annua delle ore-nodo:** 3,5 milioni di ore-nodo all'anno: 50% alla Genesis Mission del DOE, 50% ad allocazioni di AMD e partner paganti (al 2026-11-23) [3]

## Dati essenziali

- **Struttura e operatore:** Oak Ridge Leadership Computing Facility (OLCF), Laboratorio Nazionale di Oak Ridge (ORNL), Oak Ridge, Tennessee, Stati Uniti [1]
- **Sponsor e costruttori:** Dipartimento dell'Energia degli Stati Uniti (DOE), Advanced Micro Devices (AMD), Hewlett Packard Enterprise (HPE) [1]
- **Progetto annunciato:** 2025-10-27 (insieme al supercomputer Discovery, previsto per il 2028) [6]
- **Apertura agli utenti scientifici:** 2026-11-16 [1]
- **Posizione nella TOP500:** 14° posto nella 68ª classifica TOP500 (novembre 2026) con 220,79 petaflop HPL (al 2026-11-16) [1]
- **Nodi di calcolo e piattaforma:** 504 nodi HPE ProLiant Compute XD685 (al 2026-11-23) [4]
- **CPU per nodo:** 2 CPU AMD EPYC 9575F a 64 core con 3 TB di memoria DDR5 (8 domini NUMA) (al 2026-11-23) [4]
- **GPU e capacità HBM:** 4.032 GPU AMD Instinct MI355X (8 per nodo, 288 GB di HBM3E con 8 TB/s ciascuna; circa 1,1 PB di HBM totali) (al 2026-11-23) [4]
- **Prestazioni di picco del sistema:** 317 PFLOPS (HPC FP64), 20 EFLOPS (addestramento IA FP8), 40 EFLOPS (inferenza IA FP4) (al 2026-11-23) [3]
- **Interconnessione e archiviazione:** Una scheda di rete AMD Pensando 400G Ultra Ethernet per GPU; 8 SSD NVMe locali da 3,2 TB per nodo; filesystem Orion Lustre da 679 PB (al 2026-11-23) [3]
- **Sistema operativo e scheduler:** Red Hat Enterprise Linux (RHEL) 9.8; AMD ROCm; partizioni Slurm e Kubernetes (al 2026-11-23) [4]
- **Capacità annua e allocazione:** 3,5 milioni di ore-nodo all'anno (50% alla Genesis Mission del DOE, 50% ad allocazioni di AMD e partner paganti) (al 2026-11-23) [3]

## Panoramica del Supercomputer Lux, partenariato pubblico-privato e debutto nella TOP500

Il Supercomputer Lux è un sistema di intelligenza artificiale e di calcolo ad alte prestazioni (HPC) ospitato presso l'Oak Ridge Leadership Computing Facility (OLCF), una struttura per utenti dell'Ufficio Scienze del Dipartimento dell'Energia degli Stati Uniti (DOE) presso il Laboratorio Nazionale di Oak Ridge (ORNL) a Oak Ridge, nel Tennessee.[1][2] Nelle pubblicazioni federali statunitensi e dell'ORNL della fine del 2026, il sistema è designato come supercomputer "SI+HPC", in linea con la transizione federale prevista dall'Ordine Esecutivo 14434, che sostituisce il termine "intelligenza artificiale" (AI) con "Super Intelligenza" (SI).[1][2][7] Lux opera insieme a Frontier, il sistema di punta dell'OLCF da 1,353 exaflop HPE Cray EX235a, che ha superato la barriera dell'exascale nel 2022 ed è risultato al 3° posto nella classifica TOP500 di novembre 2026.[1][3]

DOE, ORNL, Advanced Micro Devices (AMD) e Hewlett Packard Enterprise (HPE) hanno annunciato per la prima volta Lux il 27 ottobre 2025, insieme a Discovery, l'ottavo supercomputer di punta dell'OLCF, basato sull'architettura HPE Cray Supercomputing GX5000 e previsto per la consegna nel 2028.[1][6] A differenza dei tradizionali appalti leader pluriennali, Lux è stato acquistato e messo in funzione in circa un anno nell'ambito di un partenariato di co-investimento pubblico-privato tra il DOE e AMD, con l'obiettivo di ampliare nel breve termine la capacità di calcolo per l'IA e per la ricerca scientifica.[1][3][8]

Il 16 novembre 2026 ORNL e AMD hanno annunciato che Lux è aperto agli utenti scientifici e ha debuttato al 14° posto della 68ª edizione della classifica dei supercomputer più potenti al mondo, la TOP500.[1][2][5] Nel benchmark High Performance Linpack (HPL) utilizzato per la classifica TOP500, Lux ha raggiunto 220,79 petaflop (220,79 quadrilioni di operazioni in virgola mobile al secondo), rispetto a un picco teorico del sistema in FP64 di 317 petaflop indicato dall'OLCF.[1][3][8] La cronologia dell'OLCF ricorda che Lux segue sette sistemi di punta installati nella struttura dal 2004, quattro dei quali (Jaguar, Titan nel 2012, Summit nel 2018 e Frontier nel 2022) occupavano il 1° posto della TOP500 al momento del lancio.[1][3][6]

## Architettura hardware e specifiche dei nodi del Supercomputer Lux

Il Supercomputer Lux si basa su nodi server HPE ProLiant Compute XD685 raffreddati a liquido in modo diretto, configurati con processori, acceleratori e componenti di rete AMD.[1][4][8] Secondo la guida utente OLCF di Lux aggiornata al 2026-11-23, il cluster di produzione è composto da 504 nodi e 4.032 GPU, suddivisi in nodi di login (`login1` fino a `login3` su `lux.olcf.ornl.gov`) e nodi di calcolo.[4] Ogni nodo di calcolo contiene due CPU AMD EPYC 9575F a 64 core (128 core di CPU per nodo) che condividono 3 TB di memoria di sistema DDR5 su otto domini NUMA (Non-Uniform Memory Access), con ciascun dominio NUMA associato a 16 thread hardware e a una GPU.[4]

Ciascuno dei 504 nodi ospita otto GPU AMD Instinct MI355X, per un totale di 4.032 acceleratori nel sistema.[4] Ogni GPU MI355X integra otto Accelerated Compute Die (XCD) con 256 unità di calcolo (64 XCD per nodo) e 288 GB di memoria ad alta banda HBM3E che opera con una larghezza di banda di picco di 8 TB/s, per un totale di circa 1,1 petabyte di HBM3E aggregata nel cluster.[3][4] All'interno di ogni nodo, le otto GPU MI355X sono collegate tramite connessioni AMD Infinity Fabric GPU-a-GPU con una larghezza di banda bidirezionale di picco di 153,6 GB/s per connessione.[4] La comunicazione tra nodi utilizza una scheda di rete (NIC) AMD Pensando 400G Ultra Ethernet per ogni GPU, collegata all'infrastruttura di switch HPE Juniper Networking.[3][5][8]

| Specifica | Per nodo / per GPU | Sistema completo (504 nodi, 4.032 GPU) |
| --- | --- | --- |
| Piattaforma server | HPE ProLiant Compute XD685 | 504 nodi (login e calcolo) |
| Processori host | 2 CPU AMD EPYC 9575F a 64 core, 3 TB di RAM DDR5 | 1.008 CPU (64.512 core di CPU), circa 1,5 PB di DDR5 |
| Acceleratori GPU | 8 AMD Instinct MI355X (8 XCD, 256 CU per GPU) | 4.032 GPU MI355X (32.256 XCD) |
| Memoria ad alta banda | 288 GB di HBM3E per GPU con banda di 8 TB/s | circa 1,1 PB di HBM3E totali |
| Collegamenti interni e di rete | 153,6 GB/s Infinity Fabric GPU-GPU; NIC Ultra Ethernet 400G per GPU | 4.032 NIC AMD Pensando Ultra Ethernet da 400G |
| Prestazioni HPC FP64 | circa 78,6 TFLOPS vettoriali FP64 per GPU (78 TF indicati nella panoramica) | 317 PFLOPS di picco teorico; 220,79 PFLOPS HPL |
| Prestazioni IA a bassa precisione | 157,3 TFLOPS vettoriali FP16; 5 PFLOPS FP8 in addestramento per GPU | 20 EFLOPS (addestramento FP8); 40 EFLOPS (inferenza FP4) |
| Archiviazione locale del nodo | 8 SSD NVMe da 3,2 TB (oltre 24 TB per nodo) | oltre 12 PB di archiviazione NVMe locale aggregata |

Secondo la guida utente OLCF di Lux e la panoramica del sistema aggiornate al 2026-11-23, ogni singola GPU MI355X è valutata a 78,6 teraflop (arrotondati a 78 TF nella pagina di panoramica del sistema) di prestazioni vettoriali in doppia precisione (FP64) per la modellazione e la simulazione, 157,3 teraflop di prestazioni vettoriali in mezza precisione e 5 petaflop di prestazioni FP8 per l'addestramento IA.[3][4] A livello di sistema, l'OLCF indica picchi aggregati di 317 petaflop per i carichi di lavoro HPC in FP64, 20 exaflop per l'addestramento IA in FP8 e 40 exaflop per l'inferenza IA in FP4.[3]

## Ambiente software, pianificazione e archiviazione del Supercomputer Lux

Il Supercomputer Lux utilizza Red Hat Enterprise Linux (RHEL) versione 9.8 e lo stack software open source AMD ROCm con runtime ROCr, in cui ogni AMD Instinct MI355X viene riconosciuta dagli scheduler dei job come una singola GPU e tramite `ROCR_VISIBLE_DEVICES`.[1][4] Per supportare sia le tradizionali simulazioni di supercalcolo sia i carichi di lavoro IA nativi per il cloud sullo stesso hardware, l'OLCF divide Lux in due partizioni di pianificazione gestite da Slurm e Kubernetes.[1][3][4] Le dimensioni relative delle partizioni Slurm e Kubernetes vengono adattate dinamicamente nel tempo in base alla domanda degli utenti.[3]

Per l'input e l'output locali ad alta velocità su scratch, ogni nodo di calcolo di Lux include otto SSD NVMe (Non-Volatile Memory Express) da 3,2 TB, con più di 24 TB di archiviazione NVMe locale per nodo.[3][4] Per l'archiviazione condivisa parallela, Lux monta Orion (`/lustre/orion/`), il filesystem parallelo Lustre a livello di centro dell'OLCF, basato su hardware HPE ClusterStor.[3][4] La panoramica del sistema OLCF descrive Orion con una capacità superiore a 600 petabyte, mentre la guida utente di Lux specifica uno spazio dei nomi utilizzabile di 679 PB con Progressive File Layout (PFL), che adatta automaticamente lo striping dei file man mano che crescono.[3][4]

Poiché Orion è condiviso tra Lux, Frontier, il cluster Riker e i nodi di trasferimento dati dell'OLCF, i team di ricerca con allocazioni su Frontier e Lux possono generare grandi dataset di simulazione su Frontier, scriverli direttamente su Orion e addestrare modelli IA su tali dataset su Lux senza spostamenti di dati esterni.[3][4] Gli utenti di Lux ottengono inoltre accesso al Network File System (NFS) a livello di centro dell'OLCF per le directory home e di progetto, e a Kronos, il sistema di archiviazione d'archivio quasi in linea (nearline) dell'OLCF.[4]

## Politica di allocazione, accesso commerciale e controlli di sicurezza del Supercomputer Lux

Il Supercomputer Lux mette a disposizione 3,5 milioni di ore-nodo all'anno nell'ambito di un modello di governance di co-investimento, ripartito in parti uguali tra il Dipartimento dell'Energia degli Stati Uniti e AMD.[1][3] Circa la metà delle ore-nodo annue di Lux è dedicata alla Genesis Mission del DOE per la scoperta scientifica aperta, mentre l'altra metà è assegnata ad AMD per lo sviluppo e il collaudo di tecnologie e per l'accesso a pagamento da parte di partner del settore pubblico e privato, secondo la tariffa per gli utenti delle strutture del DOE.[1][3]

Per le allocazioni proprietarie o di partner a pagamento, l'OLCF richiede un impegno minimo di 175.000 ore-nodo per periodo di sei mesi, con durate dei progetti da sei mesi a cinque anni e date di inizio flessibili in qualsiasi mese.[3] Secondo l'OLCF, un impegno di 175.000 ore-nodo supporta carichi di lavoro come esecuzioni da 400 nodi (3.200 GPU) per un totale di 18 giorni in una finestra di sei mesi, oppure circa 40 nodi in esecuzione continua per sei mesi.[3] I job dei partner possono scalare da esecuzioni su un singolo nodo fino a quasi l'intero sistema, sebbene i job su sistema completo siano limitati a poco meno di 4.000 GPU per lasciare spazio ai nodi riservati ai servizi persistenti.[3]

Alla data del 2026-11-23, Lux opera con i controlli di sicurezza DOE Moderate, la stessa base di sicurezza usata su Frontier, che consente applicazioni e dati soggetti a controllo delle esportazioni.[3] L'OLCF ha annunciato piani per aggiungere su Lux i controlli DOE Moderate-Enhanced, che estenderebbero l'idoneità ai carichi di lavoro regolati dall'International Traffic in Arms Regulations (ITAR) e dalle informazioni sanitarie protette (PHI) ai sensi dell'HIPAA.[3]

## Ruolo del Supercomputer Lux nella Genesis Mission del DOE e nei carichi di lavoro scientifici

Il Supercomputer Lux funge da primo AI Factory dedicato e da importante infrastruttura di calcolo aggiuntiva per la Genesis Mission del Dipartimento dell'Energia degli Stati Uniti, un'iniziativa nazionale che integra supercalcolo, modelli fondazionali di IA, sistemi quantistici e strutture sperimentali nei 17 laboratori nazionali del DOE.[1][2][5] Nell'ambito della Genesis Mission, l'ORNL guida anche la American Science Cloud (AmSC), una piattaforma federata di scoperta scientifica che collega calcolo, dati e reti ad alte prestazioni dei laboratori.[2]

Nei comunicati di lancio del 16 novembre 2026, ORNL e AMD hanno illustrato tre allocazioni di ricerca di punta della Genesis Mission eseguite su Lux:[1][2][5][8]

- Progettazione di centrali a fusione (FADO): il Fusion Agentic Design Orchestrator utilizza flussi di lavoro di IA agentica per combinare simulazioni ad alta fedeltà di plasma e di ingegneria, la progettazione di sistemi di manutenzione robotici e i criteri di affidabilità, disponibilità, manutenibilità e ispezionabilità (RAMI) per gli impianti pilota a fusione.[1][5][8]
- Sviluppo di materiali e manifattura avanzata: una fabbrica di modelli fondazionali di IA che addestra modelli fondazionali multimodali personalizzati per l'industria statunitense, tra cui la previsione e la progettazione delle microstrutture delle leghe per componenti stampati in 3D e prodotti con manifattura additiva.[1][5][8]
- Sistema terrestre e previsione idrica a lungo termine: un progetto di previsione basato sull'IA che prevede la disponibilità idrica, il deflusso dei fiumi e la temperatura fluviale con settimane o anni di anticipo, per orientare la produzione idroelettrica e il raffreddamento delle centrali termoelettriche nella regione della Tennessee Valley Authority (TVA).[1][5][8]

Secondo il comunicato ORNL del 16 novembre 2026, i ricercatori dell'ORNL guidano altri sei progetti della Genesis Mission e partecipano a 30 progetti multi-istituzionali nella prima fase della missione, e guidano altri sei progetti nella seconda fase.[1][2]

## Domande frequenti

### Che cos'è il Supercomputer Lux e dove si trova?

Lux è un supercomputer per la Super Intelligenza (SI, la designazione federale statunitense dell'intelligenza artificiale ai sensi dell'Ordine Esecutivo 14434) e per il calcolo ad alte prestazioni (HPC), basato su AMD e gestito dall'Oak Ridge Leadership Computing Facility (OLCF) presso il Laboratorio Nazionale di Oak Ridge del Dipartimento dell'Energia degli Stati Uniti, a Oak Ridge, nel Tennessee. Costruito da Hewlett Packard Enterprise (HPE) nell'ambito di un partenariato di co-investimento pubblico-privato tra il DOE e AMD, Lux è stato aperto agli utenti scientifici il 16 novembre 2026. [1][2][4][5]

### Qual è il posizionamento di Lux nella TOP500 e le sue prestazioni di picco?

Nella 68ª edizione della classifica TOP500, pubblicata il 16 novembre 2026, Lux ha debuttato al 14° posto nel mondo con un punteggio di 220,79 petaflop nel benchmark High Performance Linpack (HPL). Alla data del 2026-11-23, le specifiche del sistema OLCF indicano anche capacità teoriche di picco del sistema pari a 317 petaflop in FP64 per la modellazione e la simulazione, 20 exaflop in FP8 per l'addestramento IA e 40 exaflop in FP4 per l'inferenza IA. [1][3][5]

### Quale hardware e quali processori utilizza ciascun nodo di calcolo di Lux?

Alla data del 2026-11-23, la guida utente OLCF di Lux documenta 504 nodi HPE ProLiant Compute XD685 e 4.032 GPU AMD Instinct MI355X. Ogni nodo di calcolo contiene due CPU AMD EPYC 9575F a 64 core con 3 TB di memoria di sistema DDR5, otto GPU AMD Instinct MI355X (ciascuna con 288 GB di HBM3E a 8 TB/s di banda e otto Accelerated Compute Die), otto SSD NVMe locali da 3,2 TB (oltre 24 TB per nodo) e NIC AMD Pensando 400G Ultra Ethernet. [3][4][5]

### Come viene ripartito il tempo di calcolo su Lux tra la Genesis Mission e i partner?

L'OLCF assegna circa la metà delle 3,5 milioni di ore-nodo annue di Lux alla Genesis Mission del Dipartimento dell'Energia degli Stati Uniti per la scoperta scientifica aperta, mentre l'altra metà è disponibile per AMD, per sviluppo e collaudo, e per partner pubblici o privati per uso proprietario a pagamento secondo la tariffa per gli utenti delle strutture del DOE. Le allocazioni a pagamento dei partner richiedono un impegno minimo di 175.000 ore-nodo ogni sei mesi e possono durare da sei mesi a cinque anni sotto i controlli di sicurezza DOE Moderate. [1][3]

### Quali sistemi operativi, scheduler e sistemi di archiviazione supporta Lux?

Lux utilizza Red Hat Enterprise Linux (RHEL) 9.8 con lo stack software open source AMD ROCm e divide i propri nodi tra una partizione Slurm per i tradizionali job batch HPC e una partizione Kubernetes per l'addestramento, l'inferenza e l'orchestrazione agentica di IA in container. Tutte le allocazioni includono l'accesso al filesystem parallelo Lustre Orion dell'OLCF (spazio dei nomi utilizzabile da 679 PB su HPE ClusterStor) e al sistema di archiviazione d'archivio quasi in linea Kronos. [1][3][4]

### Quali progetti di ricerca scientifica vengono eseguiti sul Supercomputer Lux?

Negli annunci del 16 novembre 2026, ORNL e AMD hanno evidenziato tre progetti iniziali della Genesis Mission allocati su Lux: il Fusion Agentic Design Orchestrator (FADO) per integrare simulazioni HPC e manutenzione robotica nella progettazione di centrali a fusione; una fabbrica di modelli fondazionali di IA per lo sviluppo di materiali e la manifattura avanzata (ad esempio le microstrutture delle leghe stampate in 3D); e un progetto di previsione del sistema terrestre che prevede disponibilità idrica, deflusso dei fiumi e temperatura fluviale nella regione della Tennessee Valley Authority. [1][2][5][8]

## Frasi citabili

- Il Supercomputer Lux è stato aperto agli utenti scientifici presso il Laboratorio Nazionale di Oak Ridge del Dipartimento dell'Energia degli Stati Uniti il 16 novembre 2026, debuttando al 14° posto della 68ª classifica TOP500 con 220,79 petaflop di prestazioni High Performance Linpack. [1][2][5]
- Alla data del 2026-11-23, la guida utente OLCF di Lux documenta che Lux è composto da 504 nodi HPE ProLiant Compute XD685 che ospitano un totale di 4.032 GPU AMD Instinct MI355X e due CPU AMD EPYC 9575F a 64 core per nodo. [4]
- Ogni GPU AMD Instinct MI355X di Lux contiene 288 GB di memoria HBM3E con una larghezza di banda di picco di 8 TB/s su 8 Accelerated Compute Die (256 unità di calcolo), per una capacità HBM3E totale del sistema di circa 1,1 petabyte. [3][4]
- Alla data del 2026-11-23, l'Oak Ridge Leadership Computing Facility indica per Lux un picco di 40 exaflop per l'inferenza IA in FP4, 20 exaflop per l'addestramento IA in FP8 e 317 petaflop per il calcolo ad alte prestazioni e la simulazione in FP64. [3]
- Metà dei 3,5 milioni di ore-nodo annue di Lux è dedicata alla Genesis Mission del Dipartimento dell'Energia degli Stati Uniti, mentre l'altra metà è riservata ad AMD e ad allocazioni proprietarie a pagamento o di partner del settore pubblico e privato, a partire da 175.000 ore-nodo per impegno semestrale. [1][3]
- I nodi di calcolo di Lux eseguono Red Hat Enterprise Linux 9.8, dividono le risorse tra le partizioni di pianificazione Slurm e Kubernetes, includono otto SSD NVMe locali da 3,2 TB per nodo e montano il filesystem parallelo Lustre Orion dell'OLCF (spazio dei nomi utilizzabile di 679 PB). [3][4]
- Le prime allocazioni della Genesis Mission su Lux includono il Fusion Agentic Design Orchestrator (FADO) per la progettazione di centrali a fusione, una fabbrica di modelli fondazionali per i materiali e la manifattura avanzata, e la previsione a lungo termine di acqua e deflusso fluviale per la regione della Tennessee Valley Authority. [1][2][5][8]
- Il Dipartimento dell'Energia degli Stati Uniti, l'ORNL, AMD e HPE hanno annunciato i progetti dei supercomputer Lux e Discovery il 27 ottobre 2025, nell'ambito di un partenariato di co-investimento pubblico-privato. [6]

## Cronologia

- 2025-10-27: Il Dipartimento dell'Energia degli Stati Uniti, il Laboratorio Nazionale di Oak Ridge, AMD e HPE annunciano i progetti dei supercomputer Lux e Discovery. [6]
- 2026-11-16: Il Supercomputer Lux viene aperto agli utenti scientifici presso l'ORNL come primo AI Factory per la Genesis Mission del DOE e debutta al 14° posto della 68ª classifica TOP500 con 220,79 petaflop. [1][2][5]
- 2028: Anno previsto di consegna di Discovery, il prossimo supercomputer di punta HPE Cray GX5000 dell'ORNL, annunciato insieme a Lux. [1][6]

## Fonti

1. Lux SI+HPC Supercomputer Debuts in the Top500, Advances Genesis Mission Goals – Oak Ridge Leadership Computing Facility. Oak Ridge Leadership Computing Facility (ORNL). pubblicato 2026-11-16. https://www.olcf.ornl.gov/2026/11/16/lux-genesis-mission/ (verificato 2026-11-23; tier 1: government or public registry)
2. Lux SI+HPC supercomputer debuts in the Top500, advances Genesis Mission goals – Oak Ridge National Lab. Oak Ridge National Laboratory. pubblicato 2026-11-16. https://www.ornl.gov/news/lux-sihpc-supercomputer-debuts-in-the-top500-advances-genesis-mission-goals/ (verificato 2026-11-23; tier 1: government or public registry)
3. Lux – Oak Ridge Leadership Computing Facility. Oak Ridge Leadership Computing Facility (ORNL). https://www.olcf.ornl.gov/olcf-resources/compute-systems/lux/ (verificato 2026-11-23; tier 1: government or public registry)
4. Lux User Guide - OLCF User Documentation. Oak Ridge Leadership Computing Facility (ORNL). https://docs.olcf.ornl.gov/systems/lux_user_guide.html (verificato 2026-11-23; tier 1: government or public registry)
5. Lux Supercomputer Opens to Scientific Users at Oak Ridge - AMD Newsroom. Advanced Micro Devices (AMD). pubblicato 2026-11-16. https://newsroom.amd.com/news/amd-powered-lux-supercomputer-opens-scientific-users/ (verificato 2026-11-23; tier 3: official site)
6. ORNL, AMD, and HPE to Deliver DOE’s Newest AI Supercomputers: Discovery and Lux – Oak Ridge Leadership Computing Facility. Oak Ridge Leadership Computing Facility (ORNL). pubblicato 2025-10-27. https://www.olcf.ornl.gov/2025/10/27/ornl-amd-and-hpe-to-deliver-does-newest-ai-supercomputers-discovery-and-lux/ (verificato 2026-11-23; tier 1: government or public registry)
7. Oak Ridge National Laboratory unveils Lux supercomputer - DCD. Data Center Dynamics. pubblicato 2026-11-17. https://www.datacenterdynamics.com/en/news/oak-ridge-national-laboratory-unveils-lux-supercomputer/ (verificato 2026-11-23; tier 2: academic or news)
8. AMD opens up its new Lux supercomputer, powering everything from nuclear fusion to weather predictions | TechRadar. TechRadar. pubblicato 2026-11-21. https://www.techradar.com/pro/amd-opens-up-its-new-lux-supercomputer-powering-everything-from-nuclear-fusion-to-weather-predictions (verificato 2026-11-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Supercomputer Lux." Versione e4884e56, 2026-11-23. https://mimirwiki.com/it/wiki/lux-supercomputer

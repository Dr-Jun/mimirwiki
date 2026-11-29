---
title: "Espansione della memoria GPU con SSD"
subtitle: "Architettura che estende la memoria GPU effettiva oltre la HBM tramite SSD NVMe ad alta velocità e software di accesso granulare ai dati"
canonical_url: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
language: it
page_class: concept
revision_sha256: c2243a864079f3fe35ad45cd39e3db1f8808aea8a116721fa19ae1b42c8ebd47
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# Espansione della memoria GPU con SSD

> L'espansione della memoria GPU con SSD estende la memoria effettiva delle GPU oltre la HBM, permettendo di accedere a dati granulari memorizzati su SSD NVMe ad alta velocità. Alla fine di novembre 2026 Kioxia e NVIDIA hanno dimostrato un proof-of-concept con un rack NVIDIA GB200 NVL72, 144 SSD Kioxia XD8 da 7,68 TB (circa 1,1 PB di capacità grezza SSD) e il software NVIDIA SCADA, con l'obiettivo dichiarato di 2 trilioni di vettori.

L'espansione della memoria GPU con SSD è un'architettura di archiviazione e memoria per data center che colloca grandi dataset di intelligenza artificiale su unità a stato solido NVMe (SSD) ad alta velocità, accessibili direttamente dalle GPU, per estendere lo spazio di memoria effettivo oltre i limiti della memoria ad ampia larghezza di banda (HBM), senza sostituire la HBM. Negli annunci regionali dal 25 al 27 novembre 2026 (Nord America, Giappone ed Europa), Kioxia e NVIDIA hanno reso noto un proof-of-concept a livello di rack che utilizza un rack NVIDIA GB200 NVL72 (18 nodi server), 144 SSD NVMe Kioxia XD8 Series E1.S da 7,68 TB, per una capacità grezza complessiva di circa 1,1 PB, e il software NVIDIA SCADA (Scaled Accelerated Data Access), che supporta l'accesso granulare a 512 byte per puntare a un database da 2 trilioni di vettori.

**Noto anche come:** Memoria GPU basata su SSD, Espansione della memoria GPU con SSD

## Fatti chiave

- **Piattaforma rack del PoC:** NVIDIA GB200 NVL72 (18 nodi server) (al 2026-11-26) [1]
- **Capacità grezza di archiviazione SSD:** Circa 1,1 PB (144 x SSD NVMe Kioxia XD8 E1.S da 7,68 TB) (al 2026-11-26) [1]
- **Livello software e granularità:** NVIDIA SCADA (Scaled Accelerated Data Access); accesso granulare a 512 byte (al 2026-11-27) [5]
- **Scala target dichiarata dal fornitore:** Potenziale elaborazione di un database da 2 trilioni di vettori (al 2026-11-26) [1]

## Dati essenziali

- **Tipo di architettura:** Livello di memoria GPU effettiva esteso tramite SSD NVMe [1]
- **Aziende collaboratrici:** Kioxia Corporation e NVIDIA [1]
- **Sistema rack:** NVIDIA GB200 NVL72 (18 nodi server) [4]
- **Hardware SSD:** 144 SSD NVMe Kioxia XD8 Series da 7,68 TB, formato EDSFF E1.S (circa 1,1 PB di capacità grezza) [6]
- **Framework software:** NVIDIA SCADA (Scaled Accelerated Data Access) / iniziativa Storage-Next [1]
- **Ruolo rispetto alla HBM:** Integra i limiti di capacità della HBM; non sostituisce la HBM installata [5]

## Perché i sistemi di IA estendono la memoria GPU oltre la HBM

I moderni server per l'IA associano le GPU a memoria ad ampia larghezza di banda (HBM), la cui capacità fisica limita la quantità di dati che un rack può contenere direttamente in memoria.[1][5] Con la crescita dei dataset di IA e dei database vettoriali, elaborarli con la sola HBM costringe a suddividere i carichi di lavoro in blocchi più piccoli e a spostarli ripetutamente tra la memoria GPU e livelli di archiviazione più lenti.[1]

L'espansione della memoria GPU con SSD affronta questo collo di bottiglia accoppiando SSD flash aziendali NVMe ad alta densità con software di accesso granulare ai dati per GPU, così che gli SSD possano ospitare le porzioni del dataset di lavoro che richiedono più capacità, mentre la HBM continua a soddisfare le esigenze di memoria di calcolo ultra-veloce.[1][5]

## Il significato dei 1,1 PB nel proof-of-concept Kioxia-NVIDIA di novembre 2026

Tra il 25 e il 27 novembre 2026, Kioxia ha pubblicato comunicati stampa regionali in Nord America (25 nov.), Giappone (26 nov.) ed Europa (27 nov.), che descrivono un'unica collaborazione congiunta di proof-of-concept con NVIDIA nell'ambito dell'iniziativa Storage-Next di NVIDIA.[1][2][3]

| Componente PoC | Specifica | Distinzione importante |
| --- | --- | --- |
| Architettura rack | NVIDIA GB200 NVL72 (18 nodi server) | Piattaforma server IA a livello di rack |
| Array SSD | 144 x SSD NVMe Kioxia XD8 Series da 7,68 TB E1.S | Circa 1,1 PB è capacità grezza di archiviazione SSD, non HBM installata |
| Software di accesso | NVIDIA SCADA (Scaled Accelerated Data Access) | Supporta richieste granulari di 512 byte |
| Carico di lavoro target | Database da 2 trilioni di vettori | Scala di elaborazione potenziale dichiarata dal fornitore |

Il dato di circa 1,1 PB rappresenta la capacità grezza complessiva di 144 SSD NVMe in formato EDSFF E1.S (progettati secondo le specifiche OCP Datacenter NVMe SSD, fino a 7,68 TB per unità), e non la capacità di HBM installata.[1][5][6]

## NVIDIA SCADA e accesso granulare a 512 byte per le GPU

I percorsi di archiviazione tradizionali trasferiscono blocchi di grandi dimensioni, sprecando banda quando i carichi di lavoro di IA necessitano solo di record minuscoli.[5] Secondo i resoconti di Kioxia e TrendForce, la libreria Scaled Accelerated Data Access (SCADA) di NVIDIA consente alle GPU di richiedere dati direttamente dagli SSD NVMe in incrementi di 512 byte, recuperando solo le porzioni necessarie per database vettoriali di grandi dimensioni e altri carichi di lavoro di IA ad alta intensità di conoscenza.[1][5]

## Latenza non verificata e stato di commercializzazione al 28 novembre 2026

Al 28 novembre 2026, la collaborazione Kioxia-NVIDIA è una dimostrazione di proof-of-concept; dati di latenza in produzione, benchmark end-to-end di applicazioni e tempistiche di disponibilità commerciale non sono stati divulgati.[1][5]

## Domande frequenti

### Cos'è l'espansione della memoria GPU con SSD?

È un'architettura che abbina SSD NVMe aziendali a software di accesso granulare ai dati per GPU, per espandere lo spazio di dati effettivo che un rack GPU può indirizzare oltre i limiti di capacità della HBM. [1][5]

### Che tipo di capacità sono i 1,1 PB della dimostrazione Kioxia-NVIDIA?

Il valore di circa 1,1 PB è la capacità grezza di archiviazione flash di 144 SSD NVMe Kioxia XD8 Series da 7,68 TB E1.S installati in un rack NVIDIA GB200 NVL72. Non è capacità di HBM installata e non elimina la necessità della HBM. [1][5][6]

### Come accede NVIDIA SCADA ai dati sugli SSD?

La libreria software Scaled Accelerated Data Access (SCADA) di NVIDIA consente alle GPU di inviare richieste granulari di 512 byte agli SSD NVMe, così da recuperare solo le porzioni necessarie di grandi dataset, come i database vettoriali. [1][5]

### Sono disponibili benchmark di latenza in produzione o date di rilascio commerciale?

No. Al 28 novembre 2026 Kioxia e NVIDIA hanno presentato la tecnologia come una dimostrazione di proof-of-concept, senza pubblicare la latenza di servizio in produzione né un calendario di commercializzazione. [1][5]

## Frasi citabili

- Negli annunci regionali del 25-27 novembre 2026, Kioxia e NVIDIA hanno reso noto un proof-of-concept a livello di rack che combina un rack NVIDIA GB200 NVL72, 144 SSD NVMe Kioxia XD8 da 7,68 TB E1.S (circa 1,1 PB di capacità grezza SSD) e il software NVIDIA SCADA. [1][2][3][4]
- Il valore di circa 1,1 PB rappresenta la capacità grezza di archiviazione NVMe su SSD che integra la HBM, e non la capacità di HBM installata. [1][5]
- NVIDIA SCADA supporta l'accesso granulare ai dati a 512 byte sugli SSD NVMe, con l'obiettivo di carichi di lavoro come un database da 2 trilioni di vettori. [1][5]
- Gli SSD Kioxia XD8 Series seguono il formato EDSFF E1.S e la specifica OCP Datacenter NVMe SSD, con capacità fino a 7,68 TB. [6]

## Cronologia

- 2026-11-25: Kioxia America annuncia il proof-of-concept congiunto Kioxia-NVIDIA per l'espansione della memoria GPU a livello di rack basata su SSD. [2]
- 2026-11-26: Kioxia Corporation in Giappone pubblica l'annuncio corrispondente, con i dettagli dei 144 SSD XD8 e di NVIDIA SCADA. [1]
- 2026-11-27: Kioxia Europe pubblica il comunicato regionale e i rapporti di TrendForce sui test proof-of-concept da 1,1 PB. [3][5]

## Fonti

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). pubblicato 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (verificato 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. pubblicato 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (verificato 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. pubblicato 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (verificato 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (verificato 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. pubblicato 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (verificato 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (verificato 2026-11-28; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Espansione della memoria GPU con SSD." Versione c2243a86, 2026-11-28. https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory

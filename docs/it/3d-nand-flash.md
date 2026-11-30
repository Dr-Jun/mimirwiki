---
title: "Memoria flash NAND 3D"
subtitle: "Architettura di memoria flash non volatile che impila verticalmente le celle per aumentare la densità di memorizzazione"
canonical_url: https://mimirwiki.com/it/wiki/3d-nand-flash
language: it
page_class: concept
revision_sha256: 10c8d5536b36395d21da02c2b1d198e83e8098bf82ae92cda8dc1110bc33928c
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/it/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/it/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/it/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# Memoria flash NAND 3D

> La memoria flash NAND 3D è una tecnologia di memoria non volatile che impila verticalmente le celle per aumentare la densità di memorizzazione per unità di superficie. Tra i prodotti commerciali figurano gli SSD client QLC a 321 strati di SK hynix, da 1 e 2 TB. Il programma preliminare dell'ISSCC 2027 include lavori di ricerca su memorie a 375 strati di SK hynix, a 5XX strati di Samsung e PLC a 240 strati di Solidigm.

La memoria flash NAND 3D è un'architettura di memoria a semiconduttore non volatile che impila verticalmente le celle su decine o centinaia di strati, anziché affidarsi esclusivamente alla riduzione delle loro dimensioni sul piano. Tra i principali produttori, Samsung Electronics, SK hynix, KIOXIA e Solidigm combinano la sovrapposizione verticale degli strati con codifiche che memorizzano più bit per cella, come TLC (3 bit per cella), QLC (4 bit per cella) e PLC (5 bit per cella), per aumentare la densità di bit nelle unità a stato solido (SSD) destinate ai sistemi client e ai data center per l'intelligenza artificiale (IA). Al 30 novembre 2026, l'attività del settore comprende sia forniture commerciali, come quelle degli SSD client QLC a 321 strati di SK hynix, sia lavori di ricerca inseriti nel programma preliminare dell'ISSCC 2027.

**Noto anche come:** 3D NAND, V-NAND, BiCS FLASH

## Fatti chiave

- **Tipo di memoria:** Memoria flash NAND non volatile con celle impilate verticalmente [6]
- **Codifiche per numero di bit per cella:** SLC (1 bit), MLC (2 bit), TLC (3 bit), QLC (4 bit), PLC (5 bit) [3]
- **Fornitura di memoria QLC a 321 strati di SK hynix:** SSD client PQC21 (1 e 2 TB) fornito a Dell da aprile 2026 (al 2026-11-30) [3]
- **Lavori della sessione 30 dell'ISSCC 2027:** SK hynix a 375 strati, Samsung a 5XX strati, Solidigm PLC a 240 strati (al 2026-11-23) [1]
- **Quota prevista della QLC negli SSD client:** IDC prevede un aumento dal 22% nel 2025 al 61% nel 2027 (al 2026-04-08) [3]

## Dati essenziali

- **Classe tecnologica:** Memoria flash 3D non volatile [6]
- **Primo lancio 3D di KIOXIA:** BiCS FLASH introdotta nel 2007 [6]
- **Principali produttori:** Samsung Electronics, SK hynix, KIOXIA, Solidigm [1]
- **Numero di bit per cella:** 1 (SLC), 2 (MLC), 3 (TLC), 4 (QLC), 5 (PLC) [3]
- **Conferenza di riferimento:** IEEE ISSCC 2027 (sessione 30, 17 febbraio 2027) [1]
- **Esempio commerciale di QLC:** SK hynix PQC21 (QLC a 321 strati, da 1 e 2 TB) [3]

## Memoria flash NAND 3D: impilamento verticale, bit per cella e capacità degli SSD

La memoria flash NAND 3D aumenta la densità di memorizzazione impilando verticalmente le celle di memoria e riducendone le dimensioni laterali, secondo un principio introdotto da KIOXIA con BiCS FLASH nel 2007.[6] Nella progettazione delle memorie flash, tre specifiche hanno funzioni distinte: il numero di strati indica quanti livelli di celle sono sovrapposti in un singolo die; il numero di bit per cella indica quanti bit di dati memorizza ogni cella; la capacità dell'unità a stato solido (SSD) si riferisce al dispositivo completo, che integra più die NAND, un controller e il firmware.[1][3]

La documentazione tecnica di SK hynix suddivide le celle NAND in celle a livello singolo (single-level cell, SLC, 1 bit), multilivello (multi-level cell, MLC, 2 bit), a tre livelli (triple-level cell, TLC, 3 bit), a quattro livelli (quadruple-level cell, QLC, 4 bit) e a cinque livelli (penta-level cell, PLC, 5 bit).[3] Un maggior numero di bit per cella consente di memorizzare più dati nello stesso volume fisico. Tecniche come la cache SLC migliorano le prestazioni di scrittura registrando inizialmente i dati in ingresso in modalità a 1 bit per cella, per poi trasferirli in celle a densità maggiore.[3]

## Lavori sulla memoria flash NAND 3D nel programma preliminare dell'ISSCC 2027

Il programma preliminare dell'ISSCC 2027, datato 23 novembre 2026, elenca quattro lavori di ricerca sulla NAND 3D nella sessione 30 («3D NAND and RRAM Memories»), prevista per il 17 febbraio 2027.[1] Si tratta di lavori di ricerca inclusi nel programma di una conferenza scientifica, distinti dagli annunci di avvio confermato della produzione commerciale in serie.[1]

- **Lavoro 30.1 (SK hynix)**: memoria flash NAND 3D da 1 Tb a 375 strati, con 3 bit per cella (TLC), velocità di I/O di 4,8 Gbps ed efficienza energetica migliorata del 60%.[1]
- **Lavoro 30.2 (KIOXIA)**: memoria flash 3D SLC da 128 Gb (1 bit per cella), con dimensioni di pagina selezionabili di 8, 4 e 1 kB ed efficienza energetica di 4,4 milioni di IOPS/W.[1]
- **Lavoro 30.3 (Samsung Electronics)**: memoria flash NAND 3D da 1,5 Tb a 5XX strati, con 3 bit per cella e accoppiamento di wafer (WF-Bonding), densità di 42 Gb/mm², velocità di scrittura di 290 MB/s e velocità di I/O di 6,8 Gb/s per pin.[1]
- **Lavoro 30.4 (Solidigm)**: memoria flash NAND 3D a gate flottante da 2,5 Tb a 240 strati, con 5 bit per cella (PLC) e una densità di 31 Gb/mm², destinata agli SSD per infrastrutture hyperscale.[1]

## Forniture commerciali di memoria flash NAND 3D e piani per le infrastrutture di IA

Oltre ai lavori presentati alle conferenze, i produttori di memorie pubblicano aggiornamenti sui prodotti commerciali e piani di sviluppo a livello di sistema per i carichi di lavoro di IA.[2][3][4][5] L'8 aprile 2026 SK hynix ha annunciato l'avvio della fornitura su larga scala a Dell Technologies del proprio SSD client (cSSD) PQC21, basato su NAND QLC a 321 strati e disponibile con capacità di 1 e 2 TB. Nell'annuncio ha citato le previsioni di IDC, secondo cui la quota della QLC nel mercato mondiale degli SSD client salirà dal 22% nel 2025 al 61% nel 2027.[3]

Al FMS 2026 (Future of Memory and Storage, dal 4 al 6 agosto 2026 a Santa Clara, in California), Samsung Electronics ha illustrato la propria visione per l'architettura di memoria 3D (3D Memory Architecture), che comprende zHBM, zNAND-O e V10 BV-NAND. L'obiettivo è rispondere all'aumento della lunghezza del contesto nei modelli di IA, alla crescita della cache KV e ai colli di bottiglia energetici legati al trasferimento dei dati.[2] Nel comunicato sui risultati del terzo trimestre 2026, diffuso il 28 ottobre 2026, SK hynix ha inoltre riferito di aver interrotto la valutazione di una possibile offerta pubblica iniziale (IPO) di Solidigm e di stare ampliando la propria offerta di memorie ad alto valore aggiunto per server.[5]

## Ambito della voce e dettagli ancora da confermare

I parametri tecnici riportati in questa voce sulla memoria flash NAND 3D si basano sul programma preliminare dell'ISSCC 2027 del 23 novembre 2026 e sulle comunicazioni ufficiali di Samsung Electronics, SK hynix e KIOXIA, verificate il 30 novembre 2026.[1][2][3][4][5][6] Restano da confermare eventuali modifiche ai lavori dell'ISSCC 2027 prima della presentazione, così come le tempistiche di produzione in serie, le rese produttive e i prezzi commerciali dei dispositivi a 375 strati, a 5XX strati e PLC a 240 strati.[1]

## Domande frequenti

### Che differenza c'è tra il numero di strati, i bit per cella e la capacità di un SSD con memoria flash NAND 3D?

Il numero di strati indica quanti livelli di celle di memoria sono impilati verticalmente in un singolo chip. I bit per cella indicano quanti dati memorizza ciascuna cella, per esempio 3 bit nella TLC o 4 bit nella QLC. La capacità dell'SSD indica lo spazio di memorizzazione complessivo dell'unità, che integra più die NAND e un controller. [1][3]

### Quali lavori sulla NAND 3D figurano nel programma preliminare dell'ISSCC 2027?

La sessione 30 include i lavori di SK hynix sulla TLC da 1 Tb a 375 strati, di KIOXIA sulla SLC da 128 Gb, di Samsung Electronics sulla TLC da 1,5 Tb a 5XX strati con accoppiamento di wafer e di Solidigm sulla PLC da 2,5 Tb a 240 strati. [1]

### I lavori sulla NAND 3D dell'ISSCC 2027 equivalgono ad annunci di produzione in serie?

No. Il programma preliminare dell'ISSCC 2027 elenca lavori di ricerca la cui presentazione è prevista per febbraio 2027. Gli annunci di fornitura commerciale sono distinti, come quello di SK hynix dell'aprile 2026 relativo alla fornitura degli SSD client PQC21 con QLC a 321 strati. [1][3]

### Che cos'è la cache SLC negli SSD con NAND 3D QLC?

La cache SLC fa funzionare temporaneamente a 1 bit per cella (modalità SLC) una parte della memoria flash NAND a più bit per cella dell'SSD. In questo modo i dati in ingresso vengono scritti rapidamente e poi trasferiti nella memoria QLC a densità maggiore. [3]

## Frasi citabili

- Nel 2007 KIOXIA ha lanciato la memoria flash 3D BiCS FLASH, basata sull'impilamento verticale delle celle e sulla riduzione delle loro dimensioni laterali. [6]
- Le celle di memoria flash NAND si classificano in base al numero di bit memorizzati per cella: SLC (1 bit), MLC (2 bit), TLC (3 bit), QLC (4 bit) e PLC (5 bit). [3]
- Nell'aprile 2026 SK hynix ha iniziato a fornire a Dell Technologies il proprio SSD client PQC21, basato su NAND QLC a 321 strati, nelle capacità di 1 e 2 TB. [3]
- Al FMS 2026, nell'agosto 2026, Samsung Electronics ha presentato il proprio piano di sviluppo per l'architettura di memoria 3D (3D Memory Architecture), che comprende zHBM, zNAND-O e V10 BV-NAND. [2]
- Il programma preliminare dell'ISSCC 2027 elenca nella sessione 30 i lavori di SK hynix (TLC a 375 strati), Samsung Electronics (TLC a 5XX strati con accoppiamento di wafer), KIOXIA (SLC da 128 Gb) e Solidigm (PLC a 240 strati). [1]

## Cronologia

- 2007: KIOXIA introduce la memoria flash 3D BiCS FLASH, basata sull'impilamento verticale delle celle. [6]
- 2026-04-08: SK hynix annuncia la fornitura a Dell Technologies del proprio SSD client PQC21 con QLC a 321 strati, nelle capacità di 1 e 2 TB. [3]
- 2026-08-04: Al FMS 2026 Samsung Electronics presenta la propria visione per l'architettura di memoria 3D (3D Memory Architecture), che comprende zNAND-O e V10 BV-NAND. [2]
- 2026-11-23: L'ISSCC 2027 pubblica il programma preliminare, che include lavori sulla NAND 3D a 375 strati di SK hynix, a 5XX strati di Samsung e PLC a 240 strati di Solidigm. [1]

## Fonti

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. pubblicato 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (verificato 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. pubblicato 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (verificato 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (verificato 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (verificato 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (verificato 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (verificato 2026-11-30; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Memoria flash NAND 3D." Versione 10c8d553, 2026-11-30. https://mimirwiki.com/it/wiki/3d-nand-flash

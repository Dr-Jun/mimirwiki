---
title: "QPS-SAR"
subtitle: "Costellazione di piccoli satelliti per l'osservazione della Terra con radar ad apertura sintetica in banda X, sviluppata e gestita dalla società giapponese iQPS"
canonical_url: https://mimirwiki.com/it/wiki/qps-sar
language: it
page_class: entity
revision_sha256: 402748b314c8d6ff9ce7176d3f74c40891acddfc626d20babb87214b1d0caad0
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/qps-sar.md
  txt: https://mimirwiki.com/it/wiki/qps-sar.txt
  json: https://mimirwiki.com/it/wiki/qps-sar.json
  jsonld: https://mimirwiki.com/it/wiki/qps-sar.jsonld
translations:
  en: https://mimirwiki.com/wiki/qps-sar
  ko: https://mimirwiki.com/ko/wiki/qps-sar
  ja: https://mimirwiki.com/ja/wiki/qps-sar
  zh: https://mimirwiki.com/zh/wiki/qps-sar
  es: https://mimirwiki.com/es/wiki/qps-sar
  de: https://mimirwiki.com/de/wiki/qps-sar
  fr: https://mimirwiki.com/fr/wiki/qps-sar
  pt: https://mimirwiki.com/pt/wiki/qps-sar
  ru: https://mimirwiki.com/ru/wiki/qps-sar
  hi: https://mimirwiki.com/hi/wiki/qps-sar
  ar: https://mimirwiki.com/ar/wiki/qps-sar
---

# QPS-SAR

> Grazie a un'antenna parabolica dispiegabile leggera e brevettata da 3,6 m e a un radar in banda X a 9,6 GHz, i satelliti QPS-SAR osservano la Terra giorno e notte anche attraverso le nubi, con una risoluzione che raggiunge 0,46 m in modalità Spotlight. Dopo i lanci del 2026, tra cui quelli di QPS-SAR-20 e QPS-SAR-19, iQPS punta a schierare 24 satelliti entro maggio 2028 e ad ampliare la costellazione entro il 2030 per fornire osservazioni quasi in tempo reale, in media ogni 10 minuti.

QPS-SAR è una costellazione di piccoli satelliti della classe dei 100 kg per l'osservazione della Terra con radar ad apertura sintetica (SAR), sviluppata e gestita da Institute for Q-shu Pioneers of Space, Inc. (iQPS), società spaziale giapponese fondata nel 2005 con sede a Fukuoka.

**Noto anche come:** Q-shu Pioneers of Space SAR, Costellazione SAR di iQPS, WADATSUMI-II (QPS-SAR-20)

## Fatti chiave

- **Frequenza e potenza del radar:** 9,6 GHz (banda X), larghezza di banda fino a 600 MHz, potenza irradiata di picco di 2.000 W (al 2026-11-29) [6]
- **Antenna dispiegabile:** Diametro di 3,6 m quando dispiegata (circa 80 cm di diametro e 15 cm di altezza quando ripiegata) (al 2026-11-29) [5]
- **Risoluzione nominale:** Modalità Spotlight: 0,46 m × 0,46 m (7 km × 7 km); modalità Stripmap: 1,8 m × 0,46 m (14 km × 7 km) (al 2026-11-29) [6]
- **Obiettivo della costellazione:** 24 satelliti entro maggio 2028, con un ampliamento entro il 2030 per puntare a un intervallo medio di 10 minuti tra le osservazioni (al 2026-11-29) [4]

## Dati essenziali

- **Operatore:** Institute for Q-shu Pioneers of Space, Inc. (iQPS), Fukuoka, Giappone [4]
- **Classe del satellite:** Piccolo satellite SAR della classe dei 100 kg [5]
- **Banda radar:** 9,6 GHz (banda X), polarizzazione HH o VV [6]
- **Diametro dell'antenna:** Antenna dispiegabile a rete da 3,6 m [5]
- **Modalità di acquisizione:** Modalità Stripmap e Spotlight (angolo fuori nadir da 15° a 50°) [6]
- **Orbite operative:** Orbita eliosincrona (SSO) e orbita inclinata [6]
- **Registro internazionale:** Programma censito in OSCAR/Space dell'OMM (dal 2023 al 2031) [1]

## Tecnologia e specifiche del radar ad apertura sintetica di QPS-SAR

**QPS-SAR** utilizza un **radar ad apertura sintetica (SAR)** al posto di telecamere ottiche. Il radar trasmette onde radio a **9,6 GHz (banda X)** verso la Terra e ricostruisce le immagini a partire dalle differenze di fase dei segnali riflessi [5][6]. Poiché le onde radio attraversano le nubi e non dipendono dalla luce solare, QPS-SAR può osservare le caratteristiche della superficie di giorno e di notte, anche con cielo coperto o pioggia, e consente analisi interferometriche per rilevare piccoli spostamenti della superficie [5][6].

I satelliti SAR convenzionali pesano in genere tra 1.000 e 2.000 kg. Progettando un'antenna parabolica dispiegabile brevettata con un **diametro di 3,6 m**, ripiegabile fino a occupare un volume di circa **80 cm di diametro e 15 cm di altezza**, iQPS ha ridotto QPS-SAR alla **classe dei 100 kg** (secondo iQPS, circa un ventesimo del peso e un centesimo del costo dei satelliti SAR convenzionali) [4][5]. Tra le principali specifiche pubblicate da iQPS figurano una potenza irradiata di picco di **2.000 W**, una larghezza di banda fino a **600 MHz**, la polarizzazione **HH o VV**, angoli di osservazione fuori nadir **da 15° a 50°**, la **modalità Stripmap** (risoluzione di 1,8 m × 0,46 m su una scena di 14 km × 7 km), la **modalità Spotlight** (risoluzione di 0,46 m × 0,46 m su una scena di 7 km × 7 km) e prodotti di livello da 1.1 a 1.3, forniti nei formati GeoTIFF e SICD tramite una console per le richieste di acquisizione e la consultazione dell'archivio, con accesso via API [6].

## Architettura della costellazione QPS-SAR e registrazione in OSCAR dell'OMM

**iQPS** è stata fondata nel **2005** da due professori emeriti dell'Università di Kyushu e da uno sviluppatore di razzi. La società si è avvalsa di oltre vent'anni di esperienza nello sviluppo di piccoli satelliti nel Kyushu e ha collaborato con più di 25 aziende giapponesi, tra cui produttori della prefettura di Fukuoka per le centine dell'antenna, i componenti strutturali e la rete metallica [4][5].

La banca dati **OSCAR/Space** dell'Organizzazione meteorologica mondiale censisce il programma **Q-shu Pioneers of Space - Synthetic Aperture Radar (dal 2023 al 2031)** ed elenca i singoli satelliti da **QPS-SAR 5** a **QPS-SAR 20** [1]. Secondo iQPS, l'obiettivo è schierare **24 satelliti entro maggio 2028** e ampliare ulteriormente la costellazione entro il **2030**, distribuendola tra orbite eliosincrone e orbite inclinate proprie di iQPS. Il **servizio di fornitura di dati quasi in tempo reale** dovrebbe consentire di osservare località specifiche quasi ovunque sulla Terra a intervalli medi di **10 minuti** [4][5][6].

## Lanci QPS-SAR del 2026 e prime immagini di QPS-SAR-20

Nel **novembre 2026**, iQPS ha raggiunto diverse tappe operative con il lanciatore Electron di Rocket Lab [2][3][7]. **QPS-SAR-20**, soprannominato **WADATSUMI-II**, è stato lanciato con la missione **"The Sea God Surveys"** di Rocket Lab alle **01:41 JST del 3 novembre 2026**, con l'obiettivo di raggiungere un'**orbita a media inclinazione a 575 km di quota**. Il satellite è stato rilasciato circa 50 minuti dopo il decollo e ha stabilito il primo contatto circa 30 minuti più tardi [3][4]. Il **25 novembre 2026**, iQPS ha pubblicato sette **immagini di prima luce in modalità Spotlight** di QPS-SAR-20, acquisite tra il 19 e il 24 novembre su Yakushima e Matsuyama (Giappone), sul complesso di lancio 1 di Mahia e sulla spiaggia di Mahia (Nuova Zelanda), su Venezia (Italia), sul vulcano Mayon (Filippine) e su Sydney (Australia). La risoluzione al suolo è stata di **0,46 m in azimut** e **da 0,36 m a 0,69 m in distanza**, anche in presenza di nubi e pioggia [2].

Oltre al lancio di QPS-SAR-20 del 3 novembre e alla pubblicazione delle sue prime immagini il 25 novembre, iQPS ha anche programmato e confermato il lancio di **QPS-SAR-19 (YAMATSUMI-II)** e il dispiegamento della sua antenna a metà novembre 2026. Il **27 novembre 2026**, Space.com ha riferito che Rocket Lab aveva effettuato un ulteriore lancio di Electron il giorno del Ringraziamento (**"Night Owls Never Sleep"**, 26 novembre secondo l'ora orientale nordamericana, ET), portando in orbita un altro satellite giapponese [2][3][7].

## Operatività di QPS-SAR e dettagli ancora da confermare

iQPS indica sei organizzazioni giapponesi che gestiscono la distribuzione commerciale di dati SAR acquisiti su richiesta e di dati d'archivio: SKY Perfect JSAT, Tellus Global, DigiOn, Nippon Koei, PASCO e Remote Sensing Technology Center of Japan [6]. Al **29 novembre 2026**, le fonti primarie pubbliche non confermavano ancora il completamento della calibrazione in orbita dei satelliti appena lanciati, le date esatte di entrata in servizio commerciale di ciascun satellite e gli intervalli di rivisita verificati empiricamente per la costellazione completa [1][2][4].

## Domande frequenti

### Come acquisisce immagini QPS-SAR di notte o attraverso le nubi?

QPS-SAR utilizza un radar attivo ad apertura sintetica (SAR) a 9,6 GHz in banda X. Il radar emette onde radio verso la Terra e forma le immagini a partire dalla fase delle onde riflesse, consentendo di osservare la superficie anche in assenza di luce solare, con cielo coperto o sotto la pioggia. [5][6]

### Come ha ridotto iQPS un satellite SAR alla classe dei 100 kg?

iQPS ha sviluppato un'antenna parabolica dispiegabile, leggera e brevettata, con un diametro di 3,6 m. Per il lancio, l'antenna viene ripiegata fino a raggiungere circa 80 cm di diametro e 15 cm di altezza, poi si apre in orbita grazie alla forza delle molle. [5]

### Qual è la risoluzione delle immagini QPS-SAR?

Secondo le specifiche di iQPS, a 30° fuori nadir, a 525 km di quota e con una larghezza di banda di 600 MHz, la modalità Spotlight offre una risoluzione di 0,46 m × 0,46 m su una scena di 7 km × 7 km, mentre la modalità Stripmap offre una risoluzione di 1,8 m × 0,46 m su una scena di 14 km × 7 km. [6]

### Che cosa ha annunciato iQPS su QPS-SAR-20 nel novembre 2026?

QPS-SAR-20 (WADATSUMI-II) è stato lanciato su un Electron di Rocket Lab il 3 novembre 2026 (ora giapponese, JST), in un'orbita a media inclinazione. Il 25 novembre 2026 iQPS ha pubblicato sette immagini di prima luce in modalità Spotlight, acquisite in Giappone, Nuova Zelanda, Italia, Filippine e Australia. [2][3]

## Frasi citabili

- I satelliti QPS-SAR operano a 9,6 GHz (banda X) con una larghezza di banda fino a 600 MHz, una potenza irradiata di picco di 2.000 W e un'antenna dispiegabile da 3,6 m. [5][6]
- iQPS indica per QPS-SAR una risoluzione di 0,46 m × 0,46 m su un'area di 7 km × 7 km in modalità Spotlight e di 1,8 m × 0,46 m su un'area di 14 km × 7 km in modalità Stripmap. [6]
- iQPS punta a schierare una costellazione QPS-SAR di 24 satelliti entro maggio 2028 e ad ampliarla ulteriormente entro il 2030 per raggiungere un intervallo medio di osservazione di 10 minuti. [4]
- QPS-SAR-20 (WADATSUMI-II) è stato lanciato a bordo di un Electron di Rocket Lab il 3 novembre 2026 (JST). Le sue prime sette immagini in modalità Spotlight sono state pubblicate il 25 novembre 2026. [2][3]
- Il registro OSCAR/Space dell'Organizzazione meteorologica mondiale censisce il programma satellitare QPS-SAR di iQPS e comprende i satelliti da QPS-SAR 5 a QPS-SAR 20. [1]

## Cronologia

- 2005: Due professori emeriti dell'Università di Kyushu e uno sviluppatore di razzi fondano Institute for Q-shu Pioneers of Space, Inc. (iQPS) a Fukuoka, in Giappone. [4]
- 2023: Il registro OSCAR/Space dell'OMM documenta l'avvio della serie operativa di satelliti QPS-SAR con QPS-SAR 5 e QPS-SAR 6. [1]
- 2026-11-03: QPS-SAR-20 (WADATSUMI-II) viene lanciato a bordo di un Electron di Rocket Lab nella missione «The Sea God Surveys» e stabilisce il primo contatto. [3]
- 2026-11-25: iQPS pubblica sette immagini di prima luce in modalità Spotlight di QPS-SAR-20, acquisite in Giappone, Nuova Zelanda, Italia, Filippine e Australia. [2]
- 2026-11-26: Space.com riferisce di un successivo lancio di Electron da parte di Rocket Lab nel giorno del Ringraziamento, con la missione «Night Owls Never Sleep», che porta in orbita un satellite giapponese. [7]

## Fonti

1. WMO OSCAR | Space Agency: iQPS. World Meteorological Organization (WMO). https://space.oscar.wmo.int/spaceagencies/view/iqps (verificato 2026-11-29; tier 1: government or public registry)
2. QPS-SAR-20 WADATSUMI-II's First Light Images. iQPS, Inc.. pubblicato 2026-11-25. https://i-qps.net/en/news/4193/ (verificato 2026-11-29; tier 3: official site)
3. QPS-SAR-20 'WADATSUMI-II' was launched and made the first communication successfully. iQPS, Inc.. pubblicato 2026-11-03. https://i-qps.net/en/news/4146/ (verificato 2026-11-29; tier 3: official site)
4. [UPDATE] 'The Sea God Surveys' Mission: QPS-SAR-20 Scheduled for Launch Aboard Rocket Lab's Electron. iQPS, Inc.. pubblicato 2026-10-13. https://i-qps.net/en/news/4118/ (verificato 2026-11-29; tier 3: official site)
5. Project | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/project/ (verificato 2026-11-29; tier 3: official site)
6. Product | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/product/ (verificato 2026-11-29; tier 3: official site)
7. Rocket Lab launches Japanese satellite into orbit in record-setting Thanksgiving Day liftoff. Space.com. pubblicato 2026-11-27. https://www.space.com/space-exploration/launches-spacecraft/rocket-lab-sending-japanese-satellite-to-orbit-on-thanksgiving-day-launch-watch-it-live (verificato 2026-11-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "QPS-SAR." Versione 402748b3, 2026-11-29. https://mimirwiki.com/it/wiki/qps-sar

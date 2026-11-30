---
title: "QPS-SAR"
subtitle: "Constellation de petits satellites d’observation de la Terre équipés d’un radar à synthèse d’ouverture en bande X, développée et exploitée par la société japonaise iQPS"
canonical_url: https://mimirwiki.com/fr/wiki/qps-sar
language: fr
page_class: entity
revision_sha256: 650a3ac1af931dc994a312d3db07340b7d1caa945742d825a06d40f63f8aa0e5
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/qps-sar.md
  txt: https://mimirwiki.com/fr/wiki/qps-sar.txt
  json: https://mimirwiki.com/fr/wiki/qps-sar.json
  jsonld: https://mimirwiki.com/fr/wiki/qps-sar.jsonld
translations:
  en: https://mimirwiki.com/wiki/qps-sar
  ko: https://mimirwiki.com/ko/wiki/qps-sar
  ja: https://mimirwiki.com/ja/wiki/qps-sar
  zh: https://mimirwiki.com/zh/wiki/qps-sar
  es: https://mimirwiki.com/es/wiki/qps-sar
  de: https://mimirwiki.com/de/wiki/qps-sar
  pt: https://mimirwiki.com/pt/wiki/qps-sar
  ru: https://mimirwiki.com/ru/wiki/qps-sar
  it: https://mimirwiki.com/it/wiki/qps-sar
  hi: https://mimirwiki.com/hi/wiki/qps-sar
  ar: https://mimirwiki.com/ar/wiki/qps-sar
---

# QPS-SAR

> Équipés d’un radar en bande X à 9,6 GHz et d’une antenne parabolique légère et déployable de 3,6 m, de conception brevetée, les satellites QPS-SAR observent la Terre de jour comme de nuit à travers les nuages, avec une résolution pouvant atteindre 0,46 m en mode Spotlight. Après les lancements de 2026, dont ceux de QPS-SAR-20 et de QPS-SAR-19, iQPS vise 24 satellites d’ici mai 2028, puis une extension d’ici 2030 pour fournir des observations en temps quasi réel, à raison d’une observation toutes les 10 minutes en moyenne.

QPS-SAR est une constellation de petits satellites d’observation de la Terre de la classe des 100 kg, équipés d’un radar à synthèse d’ouverture (SAR). Elle est développée et exploitée par Institute for Q-shu Pioneers of Space, Inc. (iQPS), une société spatiale japonaise fondée en 2005 et basée à Fukuoka.

**Aussi connu sous le nom de:** Q-shu Pioneers of Space SAR, Constellation SAR d’iQPS, WADATSUMI-II (QPS-SAR-20)

## Faits clés

- **Fréquence et puissance du radar:** 9,6 GHz (bande X), jusqu’à 600 MHz de largeur de bande, puissance rayonnée de crête de 2 000 W (au 2026-11-29) [6]
- **Antenne déployable:** 3,6 m de diamètre une fois déployée, environ 80 cm de diamètre et 15 cm de hauteur une fois repliée (au 2026-11-29) [5]
- **Résolution nominale:** Mode Spotlight : 0,46 m × 0,46 m (7 km × 7 km). Mode Stripmap : 1,8 m × 0,46 m (14 km × 7 km). (au 2026-11-29) [6]
- **Objectif de déploiement:** 24 satellites d’ici mai 2028, puis une extension d’ici 2030 visant un intervalle moyen de 10 minutes entre les observations (au 2026-11-29) [4]

## Informations de base

- **Exploitant:** Institute for Q-shu Pioneers of Space, Inc. (iQPS), Fukuoka, Japon [4]
- **Classe de satellite:** Petit satellite SAR de la classe des 100 kg [5]
- **Bande radar:** 9,6 GHz (bande X), polarisation HH ou VV [6]
- **Diamètre de l’antenne:** Antenne déployable à maillage de 3,6 m de diamètre [5]
- **Modes d’imagerie:** Modes Stripmap et Spotlight (angle de visée de 15 à 50 degrés par rapport au nadir) [6]
- **Orbites opérationnelles:** Orbite héliosynchrone (SSO) et orbite inclinée [6]
- **Registre international:** Programme répertorié dans OSCAR/Space de l’OMM (2023 à 2031) [1]

## Technologie et caractéristiques du radar à synthèse d’ouverture de QPS-SAR

**QPS-SAR** utilise un **radar à synthèse d’ouverture (SAR)** à la place de caméras optiques. Le radar émet des ondes radio à **9,6 GHz (bande X)** vers la Terre et reconstitue des images à partir des différences de phase des signaux réfléchis [5][6]. Les ondes radio traversent la couverture nuageuse et ne dépendent pas de la lumière du Soleil. QPS-SAR peut ainsi observer la surface de jour comme de nuit, par temps nuageux ou pluvieux, et ses données permettent de détecter de faibles déplacements de la surface par interférométrie [5][6].

Les satellites SAR classiques pèsent généralement de 1 000 à 2 000 kg. Pour ramener QPS-SAR à la **classe des 100 kg**, iQPS a conçu une antenne parabolique déployable brevetée de **3,6 m de diamètre**, qui se replie dans un volume d’environ **80 cm de diamètre et 15 cm de hauteur**. Selon iQPS, ces satellites représentent environ un vingtième de la masse et un centième du coût des satellites SAR classiques [4][5]. Les principales caractéristiques publiées par iQPS comprennent une puissance rayonnée de crête de **2 000 W**, une largeur de bande allant jusqu’à **600 MHz**, une polarisation **HH ou VV**, des angles de visée de **15 à 50 degrés** par rapport au nadir, le **mode Stripmap** (résolution de 1,8 m × 0,46 m sur une scène de 14 km × 7 km) et le **mode Spotlight** (résolution de 0,46 m × 0,46 m sur une scène de 7 km × 7 km). Les produits de données de niveaux 1.1 à 1.3 sont livrés aux formats GeoTIFF et SICD via une console de programmation des acquisitions et de consultation des archives, accessible par API [6].

## Architecture de la constellation QPS-SAR et inscription dans le registre OSCAR de l’OMM

**iQPS** a été fondée en **2005** par deux professeurs émérites de l’université de Kyūshū et un concepteur de fusées. L’entreprise s’appuie sur plus de 20 ans de développement de petits satellites à Kyūshū et collabore avec plus de 25 entreprises japonaises, dont des fabricants de la préfecture de Fukuoka pour les nervures de l’antenne, les pièces de structure et le maillage métallique [4][5].

La base de données **OSCAR/Space** de l’Organisation météorologique mondiale (OMM) suit le programme **Q-shu Pioneers of Space - Synthetic Aperture Radar (2023 à 2031)** et répertorie individuellement les satellites de **QPS-SAR 5** à **QPS-SAR 20** [1]. iQPS prévoit de déployer **24 satellites d’ici mai 2028**, puis d’étendre la constellation d’ici **2030**, en combinant des orbites héliosynchrones et des orbites inclinées propres à l’entreprise. L’objectif est de fournir un **service de mise à disposition de données en temps quasi réel** capable d’observer des sites désignés presque partout sur Terre à un intervalle moyen de **10 minutes** [4][5][6].

## Lancements de QPS-SAR en 2026 et premières images de QPS-SAR-20

En **novembre 2026**, iQPS a franchi plusieurs étapes opérationnelles avec le lanceur Electron de Rocket Lab [2][3][7]. **QPS-SAR-20**, surnommé **WADATSUMI-II**, a décollé à **01 h 41, heure normale du Japon (JST), le 3 novembre 2026**, lors de la mission **« The Sea God Surveys »** de Rocket Lab, qui visait une **orbite à inclinaison moyenne à 575 km d’altitude**. Le satellite a été déployé environ 50 minutes après le décollage et a établi un premier contact environ 30 minutes plus tard [3][4]. Le **25 novembre 2026**, iQPS a publié sept **premières images en mode Spotlight** de QPS-SAR-20, acquises entre le 19 et le 24 novembre au-dessus de Yakushima et de Matsuyama (Japon), du complexe de lancement 1 de Mahia et de la plage de Mahia (Nouvelle-Zélande), de Venise (Italie), du volcan Mayon (Philippines) et de Sydney (Australie). La résolution au sol a atteint **0,46 m en azimut** et **0,36 à 0,69 m en distance**, même par temps nuageux et pluvieux [2].

Outre le lancement de QPS-SAR-20 le 3 novembre et la publication de ses premières images le 25 novembre, iQPS a programmé puis confirmé le lancement de **QPS-SAR-19 (YAMATSUMI-II)** et le déploiement de son antenne à la mi-novembre 2026. Le **27 novembre 2026**, Space.com a rapporté que Rocket Lab avait effectué un autre lancement d’Electron le jour de Thanksgiving (**« Night Owls Never Sleep »**, le 26 novembre, heure de l’Est), mettant en orbite un autre satellite japonais [2][3][7].

## Périmètre opérationnel de QPS-SAR et informations restant à confirmer

iQPS répertorie six organismes japonais chargés de la distribution commerciale des données SAR acquises sur demande et des données d’archives : SKY Perfect JSAT, Tellus Global, DigiOn, Nippon Koei, PASCO et le Remote Sensing Technology Center of Japan [6]. Au **29 novembre 2026**, aucune communication publique de source primaire ne confirme l’achèvement de l’étalonnage en orbite des satellites récemment lancés, les dates exactes de mise en service commerciale de chaque satellite ni les intervalles de revisite mesurés pour la constellation complète [1][2][4].

## Questions fréquentes

### Comment QPS-SAR produit-il des images de nuit ou à travers les nuages ?

QPS-SAR utilise un radar actif à synthèse d’ouverture (SAR) fonctionnant à 9,6 GHz en bande X. Il émet des ondes radio vers la Terre et forme des images à partir de la phase des ondes réfléchies, ce qui permet d’observer la surface indépendamment de l’ensoleillement, de la couverture nuageuse et de la pluie. [5][6]

### Comment iQPS a-t-elle ramené un satellite SAR à la classe des 100 kg ?

iQPS a conçu une antenne parabolique légère et déployable de 3,6 m de diamètre, protégée par un brevet. Pour le lancement, l’antenne se replie jusqu’à environ 80 cm de diamètre et 15 cm de hauteur. En orbite, elle se déploie sous l’action de ressorts. [5]

### Quelle est la résolution des images de QPS-SAR ?

D’après les caractéristiques publiées par iQPS, pour une visée à 30 degrés du nadir, une altitude de 525 km et une largeur de bande de 600 MHz, le mode Spotlight offre une résolution de 0,46 m × 0,46 m sur une scène de 7 km × 7 km, et le mode Stripmap une résolution de 1,8 m × 0,46 m sur une scène de 14 km × 7 km. [6]

### Qu’a annoncé iQPS au sujet de QPS-SAR-20 en novembre 2026 ?

QPS-SAR-20 (WADATSUMI-II) a été lancé le 3 novembre 2026, heure normale du Japon (JST), par une fusée Electron de Rocket Lab sur une orbite à inclinaison moyenne. Le 25 novembre 2026, iQPS a publié sept premières images en mode Spotlight acquises au Japon, en Nouvelle-Zélande, en Italie, aux Philippines et en Australie. [2][3]

## Phrases citables

- Les satellites QPS-SAR fonctionnent à 9,6 GHz (bande X), avec une largeur de bande maximale de 600 MHz, une puissance rayonnée de crête de 2 000 W et une antenne déployable de 3,6 m. [5][6]
- Pour QPS-SAR, iQPS indique une résolution de 0,46 m × 0,46 m sur une zone de 7 km × 7 km en mode Spotlight et de 1,8 m × 0,46 m sur une zone de 14 km × 7 km en mode Stripmap. [6]
- iQPS vise une constellation QPS-SAR de 24 satellites d’ici mai 2028, puis une extension d’ici 2030 pour atteindre un intervalle moyen de 10 minutes entre les observations. [4]
- QPS-SAR-20 (WADATSUMI-II) a été lancé à bord d’une fusée Electron de Rocket Lab le 3 novembre 2026, heure normale du Japon (JST). Ses sept premières images en mode Spotlight ont été publiées le 25 novembre 2026. [2][3]
- Le registre OSCAR/Space de l’Organisation météorologique mondiale répertorie le programme QPS-SAR d’iQPS, du satellite QPS-SAR 5 au satellite QPS-SAR 20. [1]

## Chronologie

- 2005: Deux professeurs émérites de l’université de Kyūshū et un concepteur de fusées fondent Institute for Q-shu Pioneers of Space, Inc. (iQPS) à Fukuoka, au Japon. [4]
- 2023: Le registre OSCAR/Space de l’OMM consigne le début de la série de satellites opérationnels QPS-SAR avec QPS-SAR 5 et QPS-SAR 6. [1]
- 2026-11-03: QPS-SAR-20 (WADATSUMI-II) décolle à bord d’une fusée Electron de Rocket Lab lors de la mission « The Sea God Surveys » et établit un premier contact. [3]
- 2026-11-25: iQPS publie sept premières images en mode Spotlight de QPS-SAR-20, acquises au Japon, en Nouvelle-Zélande, en Italie, aux Philippines et en Australie. [2]
- 2026-11-26: Space.com rapporte qu’un autre lancement d’Electron par Rocket Lab, lors de la mission « Night Owls Never Sleep » le jour de Thanksgiving, a emporté un satellite japonais. [7]

## Sources

1. WMO OSCAR | Space Agency: iQPS. World Meteorological Organization (WMO). https://space.oscar.wmo.int/spaceagencies/view/iqps (consulté 2026-11-29; tier 1: government or public registry)
2. QPS-SAR-20 WADATSUMI-II's First Light Images. iQPS, Inc.. publié 2026-11-25. https://i-qps.net/en/news/4193/ (consulté 2026-11-29; tier 3: official site)
3. QPS-SAR-20 'WADATSUMI-II' was launched and made the first communication successfully. iQPS, Inc.. publié 2026-11-03. https://i-qps.net/en/news/4146/ (consulté 2026-11-29; tier 3: official site)
4. [UPDATE] 'The Sea God Surveys' Mission: QPS-SAR-20 Scheduled for Launch Aboard Rocket Lab's Electron. iQPS, Inc.. publié 2026-10-13. https://i-qps.net/en/news/4118/ (consulté 2026-11-29; tier 3: official site)
5. Project | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/project/ (consulté 2026-11-29; tier 3: official site)
6. Product | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/product/ (consulté 2026-11-29; tier 3: official site)
7. Rocket Lab launches Japanese satellite into orbit in record-setting Thanksgiving Day liftoff. Space.com. publié 2026-11-27. https://www.space.com/space-exploration/launches-spacecraft/rocket-lab-sending-japanese-satellite-to-orbit-on-thanksgiving-day-launch-watch-it-live (consulté 2026-11-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "QPS-SAR." Version 650a3ac1, 2026-11-29. https://mimirwiki.com/fr/wiki/qps-sar

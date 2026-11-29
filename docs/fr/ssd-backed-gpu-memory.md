---
title: "Extension de mémoire GPU adossée à des SSD"
subtitle: "Architecture étendant l'espace mémoire GPU effectif au-delà de la HBM grâce à des SSD NVMe haute vitesse et à un logiciel d'accès aux données à granularité fine"
canonical_url: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
language: fr
page_class: concept
revision_sha256: d9bce3af4a1e0b420343c609646c9746c66b60951b087baf08d6dad3f8f955b1
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# Extension de mémoire GPU adossée à des SSD

> L'extension de mémoire GPU adossée à des SSD élargit la mémoire GPU effective au-delà de la HBM en permettant aux GPU d'accéder à des données à granularité fine stockées sur des SSD NVMe haute vitesse. Fin novembre 2026, Kioxia et NVIDIA ont présenté une preuve de concept utilisant un rack NVIDIA GB200 NVL72, 144 SSD Kioxia XD8 de 7,68 To (environ 1,1 Po de capacité SSD brute) et le logiciel NVIDIA SCADA, visant 2 000 milliards de vecteurs.

L'extension de mémoire GPU adossée à des SSD est une architecture de stockage et de mémoire pour centres de données qui place de grands jeux de données d'IA sur des disques SSD NVMe (Non-Volatile Memory Express) haute vitesse, directement accessibles par les GPU, afin d'étendre l'espace mémoire effectif au-delà des limites de la mémoire à large bande passante (HBM, High-Bandwidth Memory), sans remplacer la HBM. Dans des annonces régionales datées du 25 au 27 novembre 2026 (Amérique du Nord, Japon et Europe), Kioxia et NVIDIA ont dévoilé une preuve de concept à l'échelle d'un rack utilisant un rack NVIDIA GB200 NVL72 (18 nœuds serveurs), 144 SSD NVMe Kioxia XD8 Series de 7,68 To au format E1.S, totalisant environ 1,1 Po de capacité de stockage SSD brute, ainsi que le logiciel NVIDIA SCADA (Scaled Accelerated Data Access) prenant en charge un accès à granularité fine de 512 octets, visant une base de données de 2 000 milliards de vecteurs.

**Aussi connu sous le nom de:** Mémoire GPU adossée à des SSD, SSD 기반 GPU 메모리 확장

## Faits clés

- **Plateforme de rack de la preuve de concept:** NVIDIA GB200 NVL72 (18 nœuds serveurs) (au 2026-11-26) [1]
- **Capacité de stockage SSD brute:** Environ 1,1 Po (144 SSD NVMe Kioxia XD8 de 7,68 To au format E1.S) (au 2026-11-26) [1]
- **Couche logicielle et granularité:** NVIDIA SCADA (Scaled Accelerated Data Access) ; accès de 512 octets à granularité fine (au 2026-11-27) [5]
- **Échelle cible annoncée par le fournisseur:** Traitement potentiel d'une base de données de 2 000 milliards de vecteurs (au 2026-11-26) [1]

## Informations de base

- **Type d'architecture:** Niveau de mémoire GPU effective étendu par SSD NVMe [1]
- **Entreprises partenaires:** Kioxia Corporation et NVIDIA [1]
- **Système en rack:** NVIDIA GB200 NVL72 (18 nœuds serveurs) [4]
- **Matériel SSD:** 144 SSD NVMe Kioxia XD8 Series de 7,68 To au format EDSFF E1.S (environ 1,1 Po de capacité brute) [6]
- **Cadre logiciel:** NVIDIA SCADA (Scaled Accelerated Data Access) / initiative Storage-Next [1]
- **Rôle par rapport à la HBM:** Complète les limites de capacité de la HBM ; ne remplace pas la HBM installée [5]

## Pourquoi les systèmes d'IA étendent la mémoire GPU au-delà de la HBM

Les serveurs d'IA modernes associent des GPU à de la mémoire à large bande passante (HBM), dont la capacité physique limite la quantité de données qu'un rack peut conserver directement en mémoire.[1][5] À mesure que les jeux de données d'IA et les bases de données vectorielles grossissent, leur traitement avec la seule HBM oblige à découper les charges de travail en fragments plus petits et à les déplacer à répétition entre la mémoire GPU et des couches de stockage plus lentes.[1]

L'extension de mémoire GPU adossée à des SSD répond à ce goulot d'étranglement en couplant des disques flash NVMe d'entreprise à forte densité à un logiciel d'accès aux données GPU à granularité fine, de sorte que les SSD peuvent absorber les parties du jeu de données de travail les plus gourmandes en capacité, tandis que la HBM continue de servir les besoins de mémoire de calcul ultra-rapide.[1][5]

## Ce que représente le chiffre de 1,1 Po dans la preuve de concept Kioxia-NVIDIA de novembre 2026

Entre le 25 et le 27 novembre 2026, Kioxia a publié des communiqués de presse régionaux en Amérique du Nord (25 novembre), au Japon (26 novembre) et en Europe (27 novembre), décrivant en détail une seule et même collaboration de preuve de concept (PoC) conjointe avec NVIDIA, dans le cadre de l'initiative Storage-Next de NVIDIA.[1][2][3]

| Composant de la PoC | Spécification | Distinction importante |
| --- | --- | --- |
| Architecture du rack | NVIDIA GB200 NVL72 (18 nœuds serveurs) | Plateforme serveur d'IA à l'échelle du rack |
| Matrice de SSD | 144 SSD NVMe Kioxia XD8 Series de 7,68 To au format E1.S | ~1,1 Po correspond à la capacité de stockage SSD brute, et non à la HBM installée |
| Logiciel d'accès | NVIDIA SCADA (Scaled Accelerated Data Access) | Prend en charge des requêtes de données à granularité fine de 512 octets |
| Charge de travail visée | Base de données de 2 000 milliards de vecteurs | Échelle de traitement potentielle annoncée par le fournisseur |

Le chiffre de capacité d'environ 1,1 Po représente la capacité de stockage brute cumulée de 144 SSD NVMe au format EDSFF E1.S (conçus selon les spécifications OCP Datacenter NVMe SSD, jusqu'à 7,68 To par disque), et non la capacité de HBM installée.[1][5][6]

## NVIDIA SCADA et accès GPU à granularité fine de 512 octets

Les chemins de stockage traditionnels récupèrent de gros blocs de données, ce qui gaspille de la bande passante lorsque les charges de travail d'IA n'ont besoin que de minuscules enregistrements.[5] Selon Kioxia et les rapports de TrendForce, la bibliothèque Scaled Accelerated Data Access (SCADA) de NVIDIA permet aux GPU de demander directement des données aux SSD NVMe par incréments de 512 octets, en ne récupérant que les portions nécessaires pour les bases de données vectorielles massives et autres charges de travail d'IA à forte intensité de connaissances.[1][5]

## Latence non vérifiée et commercialisation au 28 novembre 2026

À la date du 28 novembre 2026, la collaboration Kioxia-NVIDIA est une démonstration de preuve de concept ; les chiffres de latence en production, les benchmarks applicatifs de bout en bout et les calendriers de disponibilité commerciale n'ont pas été divulgués.[1][5]

## Questions fréquentes

### Qu'est-ce que l'extension de mémoire GPU adossée à des SSD ?

C'est une architecture qui associe des SSD NVMe d'entreprise à un logiciel d'accès aux données GPU à granularité fine pour étendre l'espace de données effectif qu'un rack GPU peut adresser au-delà des limites de capacité de la HBM. [1][5]

### Quel type de capacité représente le 1,1 Po de la démonstration Kioxia-NVIDIA ?

Le chiffre d'environ 1,1 Po correspond à la capacité de stockage flash brute de 144 SSD NVMe Kioxia XD8 Series de 7,68 To installés dans un rack NVIDIA GB200 NVL72. Il ne s'agit pas de capacité de HBM installée, et cela ne supprime pas le besoin de HBM. [1][5][6]

### Comment NVIDIA SCADA accède-t-il aux données sur les SSD ?

La bibliothèque logicielle Scaled Accelerated Data Access (SCADA) de NVIDIA permet aux GPU d'émettre des requêtes de données à granularité fine de 512 octets vers les SSD NVMe, de sorte que seules les portions nécessaires de grands jeux de données (comme les bases de données vectorielles) sont récupérées. [1][5]

### Des benchmarks de latence en production ou des dates de sortie commerciale sont-ils disponibles ?

Non. Au 28 novembre 2026, Kioxia et NVIDIA présentent ce projet comme une démonstration de preuve de concept, sans avoir publié de latence de service en production ni de calendrier de commercialisation. [1][5]

## Phrases citables

- Dans des annonces régionales du 25 au 27 novembre 2026, Kioxia et NVIDIA ont dévoilé une preuve de concept à l'échelle du rack combinant un rack NVIDIA GB200 NVL72, 144 SSD NVMe Kioxia XD8 de 7,68 To (environ 1,1 Po de capacité SSD brute) et le logiciel NVIDIA SCADA. [1][2][3][4]
- Le chiffre d'environ 1,1 Po représente la capacité de stockage NVMe SSD brute venant compléter la HBM, et non la capacité de HBM installée. [1][5]
- NVIDIA SCADA prend en charge un accès aux données de 512 octets à granularité fine vers les SSD NVMe, visant des charges de travail telles qu'une base de données de 2 000 milliards de vecteurs. [1][5]
- Les SSD Kioxia XD8 Series suivent le format EDSFF E1.S et la spécification OCP Datacenter NVMe SSD, avec des capacités allant jusqu'à 7,68 To. [6]

## Chronologie

- 2026-11-25: Kioxia America annonce la preuve de concept conjointe Kioxia-NVIDIA d'extension de mémoire GPU adossée à des SSD à l'échelle du rack. [2]
- 2026-11-26: Kioxia Corporation au Japon publie l'annonce correspondante détaillant les 144 SSD XD8 et NVIDIA SCADA. [1]
- 2026-11-27: Kioxia Europe publie son communiqué régional et les rapports de TrendForce sur les essais de preuve de concept de 1,1 Po. [3][5]

## Sources

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). publié 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (consulté 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. publié 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (consulté 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. publié 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (consulté 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (consulté 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. publié 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (consulté 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (consulté 2026-11-28; tier 3: official site)

## Citer cette page

Mimirwiki. "Extension de mémoire GPU adossée à des SSD." Version d9bce3af, 2026-11-28. https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory

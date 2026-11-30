---
title: "Mémoire flash NAND 3D"
subtitle: "Architecture de mémoire flash non volatile qui empile les cellules verticalement pour accroître la densité de stockage"
canonical_url: https://mimirwiki.com/fr/wiki/3d-nand-flash
language: fr
page_class: concept
revision_sha256: 319e499c6a45e08433af802029fb5f00fe71083f0d24871290f092986deffa6f
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/fr/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/fr/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# Mémoire flash NAND 3D

> La mémoire flash NAND 3D est une technologie non volatile qui empile les cellules verticalement pour accroître la densité de stockage par unité de surface. Les SSD clients QLC à 321 couches de SK hynix (1 To et 2 To) sont des produits commerciaux. Le programme préliminaire de l’ISSCC 2027 répertorie des travaux de recherche de SK hynix (375 couches), de Samsung (5XX couches) et de Solidigm (PLC à 240 couches).

La mémoire flash NAND 3D est une architecture de mémoire à semi-conducteurs non volatile qui empile les cellules sur des dizaines à des centaines de couches, au lieu de se limiter à réduire leurs dimensions dans le plan. De grands fabricants comme Samsung Electronics, SK hynix, KIOXIA et Solidigm associent cet empilement vertical à des modes de codage multibit, comme TLC (3 bits par cellule), QLC (4 bits par cellule) et PLC (5 bits par cellule), pour accroître la densité de stockage des SSD destinés aux appareils clients et aux centres de données pour l’IA. Au 30 novembre 2026, le secteur compte à la fois des livraisons commerciales, comme celles des SSD clients QLC à 321 couches de SK hynix, et des travaux de recherche inscrits au programme préliminaire de l’ISSCC 2027.

**Aussi connu sous le nom de:** 3D NAND, V-NAND, BiCS FLASH

## Faits clés

- **Type de mémoire:** Mémoire flash NAND non volatile à cellules empilées verticalement [6]
- **Codage des bits par cellule:** SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits), PLC (5 bits) [3]
- **Livraisons de QLC à 321 couches par SK hynix:** SSD client PQC21 (1 To et 2 To) livré à Dell à partir d’avril 2026 (au 2026-11-30) [3]
- **Communications de la session 30 de l’ISSCC 2027:** SK hynix à 375 couches, Samsung à 5XX couches, Solidigm PLC à 240 couches (au 2026-11-23) [1]
- **Part prévue du QLC dans les SSD clients:** IDC prévoit une hausse de 22 % en 2025 à 61 % en 2027 (au 2026-04-08) [3]

## Informations de base

- **Type de technologie:** Mémoire flash 3D non volatile [6]
- **Première introduction de la mémoire 3D chez KIOXIA:** BiCS FLASH introduite en 2007 [6]
- **Principaux fabricants:** Samsung Electronics, SK hynix, KIOXIA, Solidigm [1]
- **Nombre de bits par cellule:** 1 (SLC), 2 (MLC), 3 (TLC), 4 (QLC), 5 (PLC) [3]
- **Conférence de référence:** IEEE ISSCC 2027 (session 30, 17 février 2027) [1]
- **Exemple de produit QLC commercialisé:** SK hynix PQC21 (QLC à 321 couches, 1 To et 2 To) [3]

## Mémoire flash NAND 3D : empilement vertical, bits par cellule et capacité des SSD

La mémoire flash NAND 3D accroît la densité de stockage en empilant les cellules verticalement et en réduisant leurs dimensions latérales. KIOXIA a introduit ce concept avec BiCS FLASH en 2007.[6] Trois caractéristiques jouent des rôles distincts dans la conception des mémoires flash. Le nombre de couches indique combien de niveaux de cellules sont empilés dans une puce. Le nombre de bits par cellule indique la quantité de données que chaque cellule stocke. La capacité du SSD correspond au stockage total du produit fini, qui réunit plusieurs puces NAND, un contrôleur et un micrologiciel.[1][3]

La documentation technique de SK hynix distingue les cellules à un bit (single-level cell, SLC), à deux bits (multi-level cell, MLC), à trois bits (triple-level cell, TLC), à quatre bits (quadruple-level cell, QLC) et à cinq bits (penta-level cell, PLC).[3] Plus le nombre de bits par cellule est élevé, plus le volume de données stockées dans un même espace physique est important. Des techniques comme la mise en cache SLC améliorent les performances d’écriture en enregistrant temporairement les données entrantes en mode 1 bit par cellule, avant de les transférer vers des cellules à plus haute densité.[3]

## Communications sur la mémoire flash NAND 3D au programme préliminaire de l’ISSCC 2027

Le programme préliminaire de l’ISSCC 2027, daté du 23 novembre 2026, répertorie quatre communications sur la NAND 3D dans la session 30 (« 3D NAND and RRAM Memories »), prévue le 17 février 2027.[1] Le programme annonce des présentations de résultats de recherche en conférence. Une mise en production de masse à des fins commerciales reste à confirmer.[1]

- **Communication 30.1 (SK hynix)** : mémoire flash NAND 3D TLC (3 bits par cellule) de 1 Tbit à 375 couches, avec un débit d’entrée-sortie de 4,8 Gbit/s et une efficacité énergétique améliorée de 60 %.[1]
- **Communication 30.2 (KIOXIA)** : mémoire flash 3D SLC de 128 Gbit (1 bit par cellule), avec des tailles de page sélectionnables de 8, 4 ou 1 ko et une efficacité énergétique de 4,4 millions d’opérations d’entrée-sortie par seconde et par watt (IOPS/W).[1]
- **Communication 30.3 (Samsung Electronics)** : mémoire flash NAND 3D de 1,5 Tbit à 5XX couches, à 3 bits par cellule et à assemblage par collage de plaquettes (WF-Bonding), avec une densité de 42 Gbit/mm², un débit d’écriture de 290 Mo/s et un débit d’entrée-sortie de 6,8 Gbit/s par broche.[1]
- **Communication 30.4 (Solidigm)** : mémoire flash NAND 3D à grille flottante de 2,5 Tbit, à 240 couches et à 5 bits par cellule (PLC), atteignant une densité de 31 Gbit/mm² pour le déploiement de SSD dans des infrastructures à très grande échelle.[1]

## Livraisons commerciales de mémoire flash NAND 3D et feuilles de route pour les infrastructures d’IA

En parallèle des communications en conférence, les fabricants de mémoire publient des annonces sur leurs produits commerciaux et des feuilles de route sur les systèmes destinés aux charges de travail d’IA.[2][3][4][5] Le 8 avril 2026, SK hynix a annoncé la livraison à grande échelle à Dell Technologies de son SSD client (cSSD) PQC21, équipé de mémoire NAND QLC à 321 couches et proposé en 1 To et 2 To. L’entreprise a cité les prévisions d’IDC selon lesquelles la part du QLC dans les SSD clients à l’échelle mondiale passera de 22 % en 2025 à 61 % en 2027.[3]

Au FMS 2026 (Future of Memory and Storage), qui s’est tenu du 4 au 6 août 2026 à Santa Clara, en Californie, Samsung Electronics a présenté sa vision de l’architecture mémoire 3D (3D Memory Architecture), qui comprend zHBM, zNAND-O et V10 BV-NAND. Elle vise à répondre à l’allongement des fenêtres de contexte des modèles d’IA, à la croissance du cache clé-valeur (cache KV) et aux contraintes énergétiques liées aux transferts de données.[2] Dans son communiqué de résultats du troisième trimestre 2026, publié le 28 octobre 2026, SK hynix a également indiqué avoir cessé d’étudier une introduction en Bourse de Solidigm, tout en développant son offre de mémoires à forte valeur ajoutée pour les serveurs.[5]

## Périmètre de l’article sur la mémoire flash NAND 3D et éléments non confirmés

Les caractéristiques techniques présentées dans cet article proviennent du programme préliminaire de l’ISSCC 2027 daté du 23 novembre 2026 et des annonces officielles de Samsung Electronics, de SK hynix et de KIOXIA, vérifiées le 30 novembre 2026.[1][2][3][4][5][6] Les éventuelles modifications des communications de l’ISSCC 2027 avant leur présentation restent à confirmer, tout comme les calendriers de production de masse, les rendements de fabrication et les prix de vente des mémoires à 375 couches, à 5XX couches et de la mémoire PLC à 240 couches.[1]

## Questions fréquentes

### Que désignent le nombre de couches, le nombre de bits par cellule et la capacité du SSD dans le cas de la mémoire flash NAND 3D ?

Le nombre de couches indique combien de niveaux de cellules sont empilés verticalement dans une même puce. Le nombre de bits par cellule indique la quantité de données que chaque cellule stocke, par exemple 3 bits en TLC ou 4 bits en QLC. La capacité du SSD correspond au stockage total du produit fini, qui réunit plusieurs puces NAND et un contrôleur. [1][3]

### Quelles communications sur la NAND 3D figurent au programme préliminaire de l’ISSCC 2027 ?

La session 30 du programme préliminaire de l’ISSCC 2027 répertorie quatre communications : SK hynix sur une mémoire TLC de 1 Tbit à 375 couches, KIOXIA sur une mémoire SLC de 128 Gbit, Samsung Electronics sur une mémoire TLC de 1,5 Tbit à 5XX couches assemblée par collage de plaquettes, et Solidigm sur une mémoire PLC de 2,5 Tbit à 240 couches. [1]

### Les communications sur la NAND 3D à l’ISSCC 2027 annoncent-elles une production de masse ?

Non. Le programme préliminaire de l’ISSCC 2027 répertorie des présentations de travaux de recherche prévues en février 2027. Les livraisons commerciales font l’objet d’annonces distinctes, comme celle de SK hynix en avril 2026 sur la livraison de SSD clients PQC21 à mémoire QLC à 321 couches. [1][3]

### Qu’est-ce que la mise en cache SLC dans les SSD à mémoire NAND 3D QLC ?

La mise en cache SLC fait temporairement fonctionner une partie de la mémoire NAND multibit du SSD à 1 bit par cellule (mode SLC). Les données entrantes peuvent ainsi être écrites rapidement avant d’être transférées vers les cellules QLC à plus haute densité. [3]

## Phrases citables

- KIOXIA a lancé en 2007 la mémoire flash 3D BiCS FLASH, qui associe l’empilement vertical des cellules à la réduction de leurs dimensions latérales. [6]
- Les cellules de mémoire flash NAND sont classées selon le nombre de bits qu’elles stockent : SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits) et PLC (5 bits). [3]
- En avril 2026, SK hynix a commencé à livrer à Dell Technologies son SSD client PQC21 à mémoire NAND QLC à 321 couches, en versions de 1 To et 2 To. [3]
- En août 2026, au FMS 2026, Samsung Electronics a présenté sa feuille de route pour l’architecture mémoire 3D, qui comprend zHBM, zNAND-O et V10 BV-NAND. [2]
- La session 30 du programme préliminaire de l’ISSCC 2027 répertorie des communications de SK hynix (TLC à 375 couches), de Samsung Electronics (TLC à 5XX couches avec collage de plaquettes), de KIOXIA (SLC de 128 Gbit) et de Solidigm (PLC à 240 couches). [1]

## Chronologie

- 2007: KIOXIA introduit la mémoire flash 3D BiCS FLASH, qui repose sur l’empilement vertical des cellules. [6]
- 2026-04-08: SK hynix annonce la livraison à Dell Technologies de son SSD client PQC21 à mémoire QLC à 321 couches, en versions de 1 To et 2 To. [3]
- 2026-08-04: Au FMS 2026, Samsung Electronics présente sa vision de l’architecture mémoire 3D, qui comprend zNAND-O et V10 BV-NAND. [2]
- 2026-11-23: L’ISSCC 2027 publie son programme préliminaire, qui répertorie des communications sur la NAND 3D de SK hynix (375 couches), de Samsung (5XX couches) et de Solidigm (PLC à 240 couches). [1]

## Sources

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. publié 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (consulté 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. publié 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (consulté 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (consulté 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (consulté 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (consulté 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (consulté 2026-11-30; tier 3: official site)

## Citer cette page

Mimirwiki. "Mémoire flash NAND 3D." Version 319e499c, 2026-11-30. https://mimirwiki.com/fr/wiki/3d-nand-flash

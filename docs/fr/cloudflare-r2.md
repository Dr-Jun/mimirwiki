---
title: "Cloudflare R2"
subtitle: "Service de stockage d’objets géré par Cloudflare, compatible avec S3 et sans frais de transfert sortant"
canonical_url: https://mimirwiki.com/fr/wiki/cloudflare-r2
language: fr
page_class: entity
revision_sha256: 904473002fdbfa28df56bc7bcab0ab827fa58c1c8454a60ce9eef65391191b2c
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/fr/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/fr/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/fr/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare R2 est un service de stockage d’objets géré, annoncé le 28 septembre 2021 et disponible à tous depuis le 21 septembre 2022. Les objets sont stockés dans des compartiments accessibles via une API compatible avec Amazon S3 ou des liaisons natives à Cloudflare Workers. Les transferts sortants vers Internet sont gratuits. La facturation dépend du volume stocké et des opérations de classe A et B, auxquels s’ajoutent des frais de récupération pour le stockage à accès peu fréquent. Les opérations directes sur les objets bénéficient d’une cohérence forte à l’échelle mondiale.

Cloudflare R2 est un service géré de stockage d’objets distribué qui stocke des données non structurées dans des compartiments (buckets). Il propose une API compatible avec Amazon S3 et des liaisons natives à Cloudflare Workers, sans facturer les transferts sortants vers Internet.

**Aussi connu sous le nom de:** R2, Cloudflare R2 Storage

## Faits clés

- **Fournisseur:** Cloudflare [1]
- **Annonce et disponibilité générale:** 28 septembre 2021 / 21 septembre 2022 [2]
- **Frais de transfert sortant:** Gratuit (0 $ US) [4]
- **Tarif du stockage Standard:** 0,015 $ US par Go-mois [4]
- **Tarif du stockage à accès peu fréquent:** 0,01 $ US par Go-mois + 0,01 $ US par Go récupéré [4]
- **Modèle de cohérence:** Cohérence forte à l’échelle mondiale pour les opérations directes [7]

## Informations de base

- **Catégorie:** Stockage d’objets dans le cloud [3]
- **Développeur:** Cloudflare, Inc. [1]
- **Interfaces:** API compatible avec S3, liaison R2 pour Cloudflare Workers [5]
- **Opérations de classe A (Standard):** 4,50 $ US par million de requêtes (modification) [4]
- **Opérations de classe B (Standard):** 0,36 $ US par million de requêtes (lecture) [4]
- **Classes de stockage:** Standard et accès peu fréquent (Infrequent Access) [9]

## Présentation et historique du service

Cloudflare a annoncé son service de stockage d’objets R2 le 28 septembre 2021 comme solution de remplacement aux services de stockage d’objets dans le cloud qui facturent des frais élevés pour les transferts de données sortants (egress). Le service est devenu accessible à tous le 21 septembre 2022.[1][2]

R2 organise les données non structurées en compartiments et en objets. Il s’intègre directement au réseau mondial de Cloudflare, ce qui permet aux applications de diffuser des ressources, des sauvegardes, des jeux de données et des fichiers d’application sans frais par gigaoctet transféré vers Internet.[3][4]

## Tarification et classes de stockage

Les transferts sortants vers Internet sont gratuits pour toutes les classes de stockage. Cloudflare R2 facture le volume de données stocké chaque mois et distingue deux catégories de requêtes, les opérations de classe A (opérations de modification de l’état, comme le téléversement et le listage) et les opérations de classe B (opérations de lecture).[4]

D’après la documentation tarifaire de Cloudflare, mise à jour le 30 octobre 2026, le **stockage Standard** coûte 0,015 $ US par Go-mois, 4,50 $ US par million d’opérations de classe A et 0,36 $ US par million d’opérations de classe B, sans frais de récupération. Le **stockage à accès peu fréquent (Infrequent Access)** coûte 0,01 $ US par Go-mois, 9,00 $ US par million d’opérations de classe A et 0,90 $ US par million d’opérations de classe B, avec des frais de traitement de 0,01 $ US par Go de données récupérées.[4][9] Les 100 000 premiers compartiments par compte sont inclus. Chaque compartiment supplémentaire est facturé 0,10 $ US par mois.[4]

## Compatibilité avec l’API S3 et liaisons à Cloudflare Workers

Les développeurs peuvent accéder à R2 via une API HTTP compatible avec Amazon S3, à l’aide des SDK et outils S3 existants, ou directement depuis Cloudflare Workers, au moyen de liaisons natives aux compartiments R2.[3][5][6]

Le tableau de compatibilité S3 de Cloudflare indique que la prise en charge varie selon l’opération et l’en-tête S3. Lors d’une migration depuis AWS S3, il convient donc de vérifier la compatibilité de chaque fonctionnalité utilisée.[5] Les liaisons à Cloudflare Workers donnent accès à des méthodes à faible latence telles que get, put, delete, head et list, directement depuis le code exécuté sans serveur.[6]

## Cohérence forte et mise en cache des compartiments publics

Les opérations directes sur les compartiments et objets R2 bénéficient d’une cohérence forte à l’échelle mondiale. Dès qu’une écriture, une mise à jour ou une suppression réussit, les lectures directes ultérieures renvoient immédiatement l’état le plus récent partout dans le monde, sans exposer les données périmées qu’un modèle de cohérence à terme pourrait renvoyer.[7]

Lorsqu’un compartiment est accessible publiquement via un domaine personnalisé et que la mise en cache Cloudflare est activée en amont de R2, les caches en périphérie du réseau peuvent continuer à servir une réponse précédemment mise en cache jusqu’à son expiration ou sa purge.[7][8] Le montant total des factures et le coût des migrations dépendent de la classe de stockage utilisée, de la répartition des types de requêtes et des frais de transfert sortant des fournisseurs externes.[4][9]

## Questions fréquentes

### Quels usages Cloudflare R2 facture-t-il si les transferts sortants sont gratuits ?

R2 facture le volume de données stocké (0,015 $ US par Go-mois en Standard et 0,01 $ US par Go-mois en accès peu fréquent), les requêtes de modification de classe A et les requêtes de lecture de classe B. La récupération de données en accès peu fréquent coûte également 0,01 $ US par Go. [4][9]

### Cloudflare R2 prend-il en charge toutes les fonctionnalités de l’API Amazon S3 ?

Non. R2 fournit une API compatible avec S3 pour les opérations courantes sur les compartiments et les objets. Le tableau de compatibilité de Cloudflare détaille les différences pour chaque opération et chaque en-tête. [5]

### Comment fonctionne la cohérence de R2 avec les compartiments publics ?

Les lectures et écritures directes dans R2 bénéficient d’une cohérence forte à l’échelle mondiale. Si un compartiment public est accessible via un domaine personnalisé avec mise en cache, les réponses mises en cache peuvent rester accessibles jusqu’à leur expiration ou leur purge. [7][8]

### Comment Cloudflare Workers se connecte-t-il à R2 ?

Les Workers peuvent accéder directement aux compartiments R2 via des liaisons natives et utiliser des méthodes comme get, put, delete, head et list, sans passer par le mécanisme de signature des requêtes HTTP de S3. [6]

## Phrases citables

- Cloudflare a annoncé R2 le 28 septembre 2021 et l’a rendu accessible à tous le 21 septembre 2022. [1][2]
- Cloudflare R2 ne facture pas les transferts sortants vers Internet. Le service facture le stockage (0,015 $ US par Go-mois en Standard et 0,01 $ US par Go-mois en accès peu fréquent), les opérations de classe A et B, ainsi que la récupération des données en accès peu fréquent à 0,01 $ US par Go. [4][9]
- R2 propose une API compatible avec Amazon S3, dont la prise en charge varie selon les opérations et les en-têtes, ainsi que des liaisons natives entre Cloudflare Workers et les compartiments R2. [5][6]
- Les opérations directes sur les objets R2 bénéficient d’une cohérence forte à l’échelle mondiale. Si la mise en cache du CDN est activée en amont d’un compartiment public, les réponses mises en cache peuvent être servies jusqu’à leur expiration ou leur purge. [7][8]

## Chronologie

- 2021-09-28: Cloudflare annonce son service de stockage d’objets R2, sans frais de transfert sortant. [1]
- 2022-09-21: Cloudflare R2 devient accessible à tous. [2]
- 2026-04-21: Cloudflare met à jour sa documentation sur les classes de stockage Standard et à accès peu fréquent. [9]
- 2026-10-30: Cloudflare met à jour la documentation tarifaire de R2 (0,015 $ US par Go-mois en Standard, 0,01 $ US par Go-mois en accès peu fréquent et transferts sortants gratuits). [4]

## Sources

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. publié 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (consulté 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. publié 2022-09-21. https://blog.cloudflare.com/r2-ga/ (consulté 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. publié 2026-10-01. https://developers.cloudflare.com/r2/ (consulté 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. publié 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (consulté 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. publié 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (consulté 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. publié 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (consulté 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. publié 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (consulté 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. publié 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (consulté 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. publié 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (consulté 2026-12-04; tier 3: official site)

## Citer cette page

Mimirwiki. "Cloudflare R2." Version 90447300, 2026-12-04. https://mimirwiki.com/fr/wiki/cloudflare-r2

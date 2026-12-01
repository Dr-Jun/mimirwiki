---
title: "AWS Transform"
subtitle: "Service agentique de migration cloud et de modernisation continue de logiciels par Amazon Web Services"
canonical_url: https://mimirwiki.com/fr/wiki/aws-transform
language: fr
page_class: entity
revision_sha256: b7f9492185e7df8bb1c3f52011acebce4d379fa5edf98aacb2babd3863431779
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/aws-transform.md
  txt: https://mimirwiki.com/fr/wiki/aws-transform.txt
  json: https://mimirwiki.com/fr/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/fr/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform est un service AWS dédié à la migration cloud de charges héritées, à la modernisation mainframe et Windows, et à la résolution continue de la dette technique dans les dépôts GitHub, GitLab et Bitbucket. La modernisation continue a atteint la disponibilité générale le 3 août 2026, et les mises à jour de re:Invent en novembre 2026 ont ajouté la migration centrée sur les applications, les liens avec les événements de cycle de vie AWS Health, un agent de génération mainframe en préversion et la prise en charge d'Amazon EBS Adaptive Volumes (gp3a et io2a) le 30 novembre 2026.

AWS Transform est un service agentique de migration cloud et de modernisation logicielle proposé par Amazon Web Services (AWS) qui aide les entreprises à migrer leurs charges de travail héritées hors des centres de données, à moderniser les applications mainframe et Windows, ainsi qu'à analyser et corriger en continu la dette technique dans les dépôts de code. Le 15 juin 2026, AWS a lancé une préversion de la modernisation continue dans AWS Transform, qui a atteint la disponibilité générale le 3 août 2026 dans les régions AWS prises en charge avec l'intégration des dépôts GitHub, GitLab et Bitbucket. Avant et pendant AWS re:Invent en novembre 2026, AWS a enrichi AWS Transform avec une migration centrée sur les applications couvrant tout le cycle de vie, l'intégration OAuth et la prise en charge des événements de cycle de vie AWS Health, un agent de génération pour la modernisation mainframe en préversion compatible avec les agents de codage Model Context Protocol (MCP), ainsi que la prise en charge d'Amazon EBS Adaptive Volumes pour les instances de test et de bascule de migration.

**Aussi connu sous le nom de:** Amazon Web Services Transform, Modernisation continue AWS Transform

## Faits clés

- **Fournisseur:** Amazon Web Services (AWS) [5]
- **Modernisation continue:** Préversion le 15 juin 2026 ; disponibilité générale le 3 août 2026 [5]
- **Hébergeurs de code pris en charge:** GitHub, GitLab et Bitbucket (avec intégration OAuth) (au 2026-12-01) [1]
- **Mise à jour du 29 nov. 2026:** Agent de génération de modernisation mainframe (préversion, compatible MCP) (au 2026-12-01) [2]
- **Mise à jour du 30 nov. 2026:** Amazon EBS Adaptive Volumes (gp3a, io2a) pour les tests et la bascule (au 2026-12-01) [2]

## Informations de base

- **Développeur:** Amazon Web Services (AWS) [5]
- **Catégorie de service:** Migration cloud et modernisation continue du code [6]
- **Charges de travail principales:** Migrations de centres de données, mainframe, Windows et bases de code d'entreprise [6]
- **Connecteurs de dépôts:** Organisations GitHub, groupes GitLab, espaces de travail Bitbucket [5]
- **Interfaces:** Application web, CLI, Kiro Power et agents de codage compatibles MCP [2]
- **Intégration de sécurité:** AWS Security Agent et événements planifiés de cycle de vie (PLE) AWS Health [1]

## Capacités de modernisation continue d'AWS Transform

**AWS Transform** a introduit la modernisation continue en préversion le 15 juin 2026 et l'a lancée en disponibilité générale le 3 août 2026 dans toutes les régions AWS où AWS Transform est pris en charge.[5][6] Cette capacité se connecte aux organisations GitHub, aux groupes GitLab et aux espaces de travail Bitbucket pour exécuter à la demande ou selon un calendrier des analyses sur les dépôts d'entreprise concernant la dette technique, les problèmes de sécurité (intégrés à AWS Security Agent), la préparation agentique, la préparation à la modernisation et des critères personnalisés.[5][6]

Lorsqu'une remédiation est disponible, **AWS Transform** exécute l'analyse et les modifications de code dans le compte AWS du client et ouvre des pull requests ou des merge requests contenant des mises à jour validées pour examen humain.[5] En amont d'AWS re:Invent, le 19 novembre 2026, AWS a simplifié l'intégration grâce aux connexions OAuth et à la création automatique de rôles d'exécution, regroupé les remédiations en une seule pull request par dépôt, ajouté des définitions de transformation personnalisées (compétences) et relié directement au code concerné les événements planifiés de cycle de vie (PLE) **AWS Health**, tels que les avis de fin de prise en charge des environnements d'exécution AWS Lambda.[1]

## Migration centrée sur les applications et agent de génération mainframe d'AWS Transform

Le 19 novembre 2026, AWS a étendu **AWS Transform** avec une migration centrée sur les applications sur l'ensemble du cycle de vie, permettant aux équipes de découvrir les limites et dépendances des applications, puis de planifier, migrer, valider et suivre des applications métier plutôt que de gérer des serveurs individuels de façon isolée.[4]

Le 29 novembre 2026, **AWS Transform for mainframe** a lancé sans frais supplémentaires dans les régions prises en charge une préversion d'un agent de génération pour la modernisation.[2] À partir d'exigences approuvées et d'une architecture validée par un architecte, l'agent automatise la construction d'une fonction métier unique ou d'une application entièrement modernisée, dépose le code généré et un rapport de couverture des exigences dans Amazon S3, et peut être déclenché depuis l'application web AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor ou tout agent de codage prenant en charge le Model Context Protocol (MCP).[2]

## Prise en charge d'Amazon EBS Adaptive Volumes dans AWS Transform

Selon le journal des modifications officiel d'**AWS Transform** du 30 novembre 2026, AWS Transform for migrations a ajouté la prise en charge d'**Amazon EBS Adaptive Volumes** pour les instances de test et de bascule de migration.[2][3] Les équipes peuvent sélectionner les types de volumes General Purpose SSD Adaptive (`gp3a`) ou Provisioned IOPS SSD Adaptive (`io2a`) directement dans les modèles de lancement afin que la facturation corresponde au stockage réellement utilisé plutôt qu'à la capacité provisionnée.[2]

La couverture sectorielle d'AWS re:Invent 2026 par IT Pro a relevé cette nouveauté dans le cadre de l'effort plus large d'AWS en faveur de la modernisation des entreprises durant la conférence.[7]

## Portée et éléments non confirmés concernant AWS Transform

Les calendriers fonctionnels et les détails techniques de cet article sur **AWS Transform** s'appuient sur les annonces du blog AWS DevOps, les publications AWS What's New, le journal des modifications et l'historique documentaire du guide utilisateur AWS Transform, ainsi que sur les articles d'IT Pro vérifiés le 1er décembre 2026.[1][2][3][4][5][6][7] Les résultats de migration propres aux clients, les études comparatives indépendantes d'économies et les dates de disponibilité générale de la préversion de l'agent de génération de modernisation mainframe restent non confirmés au 1er décembre 2026.[2]

## Questions fréquentes

### Quelle part de la migration et de la gestion de la dette technique AWS Transform peut-il automatiser ?

AWS Transform automatise à la demande ou selon un calendrier l'analyse de la dette technique, de la sécurité et de la préparation à l'échelle des dépôts, génère des pull requests de remédiation validées dans le compte AWS du client pour examen humain, regroupe les serveurs dans des flux de migration centrés sur les applications et, en préversion, génère du code mainframe modernisé accompagné de rapports de couverture des exigences. [1][2][4][5]

### Quand la modernisation continue d'AWS Transform a-t-elle atteint la disponibilité générale ?

AWS a annoncé la modernisation continue en préversion le 15 juin 2026 et l'a lancée en disponibilité générale le 3 août 2026 dans toutes les régions AWS où AWS Transform est pris en charge. [5][6]

### Qu'a ajouté AWS Transform les 29 et 30 novembre 2026 ?

Le 29 novembre 2026, AWS Transform for mainframe a ajouté une préversion d'un agent de génération de modernisation fonctionnant avec l'application web, Kiro et des agents de codage compatibles MCP. Le 30 novembre 2026, AWS Transform for migrations a ajouté la prise en charge d'Amazon EBS Adaptive Volumes (gp3a et io2a) pour les instances de test et de bascule. [2]

### Quelles plateformes de code source et quels outils de développement s'intègrent à AWS Transform ?

La modernisation continue d'AWS Transform se connecte à GitHub, GitLab et Bitbucket via OAuth. Les développeurs peuvent également travailler via l'application web AWS Transform, la CLI, Kiro Power et des agents de codage compatibles MCP. [1][2][5]

## Phrases citables

- AWS a introduit la modernisation continue dans AWS Transform en préversion le 15 juin 2026 et l'a rendue généralement disponible le 3 août 2026. [5][6]
- La modernisation continue d'AWS Transform se connecte à GitHub, GitLab et Bitbucket via OAuth et ouvre des pull requests ou merge requests contenant des remédiations validées exécutées dans le compte AWS du client. [1][5]
- Le 19 novembre 2026, AWS Transform a ajouté la migration centrée sur les applications couvrant la découverte, la planification, la migration, la validation et le suivi, ainsi que l'intégration des événements planifiés de cycle de vie AWS Health. [1][4]
- Le 29 novembre 2026, AWS Transform for mainframe a lancé sans frais supplémentaires une préversion d'un agent de génération de modernisation qui exporte le code et un rapport de couverture vers Amazon S3. [2]
- L'agent de génération mainframe d'AWS Transform peut être appelé depuis l'application web AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor ou tout agent de codage compatible MCP. [2]
- Le 30 novembre 2026, AWS Transform for migrations a ajouté la prise en charge d'Amazon EBS Adaptive Volumes (gp3a et io2a) dans les modèles de lancement pour les instances de test et de bascule. [2]

## Chronologie

- 2026-06-15: AWS annonce la préversion de la modernisation continue dans AWS Transform pour la détection et la remédiation autonomes de la dette technique. [6]
- 2026-08-03: La modernisation continue d'AWS Transform atteint la disponibilité générale dans les régions AWS prises en charge. [5]
- 2026-11-19: AWS dévoile les nouveautés de re:Invent 2026, dont la migration centrée sur les applications, l'intégration de dépôts via OAuth, les compétences personnalisées et l'intégration des événements de cycle de vie AWS Health. [1][4]
- 2026-11-29: AWS Transform for mainframe lance en préversion un agent de génération de modernisation compatible avec les agents de codage MCP. [2]
- 2026-11-30: AWS Transform for migrations ajoute la prise en charge d'Amazon EBS Adaptive Volumes (gp3a et io2a) pour les instances de test et de bascule. [2]

## Sources

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. publié 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (consulté 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. publié 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (consulté 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. publié 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (consulté 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. publié 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (consulté 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. publié 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (consulté 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. publié 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (consulté 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. publié 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (consulté 2026-12-01; tier 2: academic or news)

## Citer cette page

Mimirwiki. "AWS Transform." Version b7f94921, 2026-12-01. https://mimirwiki.com/fr/wiki/aws-transform

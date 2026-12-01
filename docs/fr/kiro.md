---
title: "Kiro"
subtitle: "Suite de développement logiciel par IA agentique d'Amazon Web Services couvrant IDE, VS Code, CLI, Web, mobile et Shared Kiro Crew"
canonical_url: https://mimirwiki.com/fr/wiki/kiro
language: fr
page_class: entity
revision_sha256: e2222b4ced304a5067ddb8565b6b9dc085f93cc095e4774467bc4de173a10c61
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/kiro.md
  txt: https://mimirwiki.com/fr/wiki/kiro.txt
  json: https://mimirwiki.com/fr/wiki/kiro.json
  jsonld: https://mimirwiki.com/fr/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiro est la suite de développement logiciel par IA agentique d'AWS sur IDE, VS Code, CLI, Web, mobile et Kiro Crew. Les 30 novembre et 1er décembre 2026, AWS a lancé Shared Kiro Crew pour les espaces de travail d'équipe avec mémoire partagée et attribution par utilisateur, la synchronisation de la mémoire entre appareils et la gestion d'entreprise en disponibilité générale intégrant les politiques Kiro Governance Language (KGL) et les métriques OpenTelemetry.

Kiro est une suite de développement logiciel par IA agentique développée par Amazon Web Services (AWS) qui réunit un IDE Kiro autonome, une extension native pour Visual Studio Code, une interface en ligne de commande (CLI), Kiro Web, des applications iOS et Android ainsi qu'un espace de travail persistant pour agents appelé Kiro Crew. La plateforme associe le développement piloté par spécifications, les fichiers steering, les intégrations Model Context Protocol (MCP), les workflows et la mémoire multi-appareils afin que les agents d'IA puissent planifier, implémenter et tester du code d'une session à l'autre. Les 30 novembre et 1er décembre 2026 lors d'AWS re:Invent, AWS a présenté Shared Kiro Crew (version 0.14.0) pour la collaboration en équipe, la synchronisation de la mémoire à l'échelle du compte entre les clients et la disponibilité générale de la gestion d'entreprise de Kiro avec Kiro Governance Language (KGL) et l'observabilité OpenTelemetry.

**Aussi connu sous le nom de:** AWS Kiro, Kiro IDE, Kiro Crew

## Faits clés

- **Développeur:** Amazon Web Services (AWS) [1]
- **Clients pris en charge:** Kiro IDE, extension VS Code, CLI, Web, iOS, Android, Kiro Crew (au 2026-12-01) [1]
- **Shared Kiro Crew:** Version 0.14.0 publiée du 30 nov. au 1er déc. 2026 avec clé API Crew (au 2026-12-01) [2]
- **Gouvernance d'entreprise:** Disponible le 1er déc. 2026 avec politique en code KGL et métriques OpenTelemetry (au 2026-12-01) [3]
- **Extension VS Code:** Disponibilité générale le 20 nov. 2026 sur macOS, Windows et Linux [6]

## Informations de base

- **Développeur:** Amazon Web Services (AWS) [1]
- **Catégorie:** Environnement de développement logiciel par IA agentique [1]
- **Composants principaux:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, Mobile, Kiro Crew [1]
- **Format d'espace de travail:** Dossier .kiro partagé (spécifications, fichiers steering, compétences, hooks, MCP) [6]
- **Langage de politiques:** Kiro Governance Language (KGL) [3]
- **Observabilité:** Métriques OpenTelemetry et événements en temps réel avec prise en charge VPC [3]

## Suite de produits Kiro et extension VS Code

**Kiro** est une plateforme de développement par IA d'Amazon Web Services conçue pour prendre en charge aussi bien les modifications interactives rapides (sessions vibe) que le développement structuré piloté par spécifications qui traduit les demandes de fonctionnalités en exigences, documents de conception et listes de tâches traçables.[1][6] Tout au long de 2026, AWS a étendu Kiro pour inclure Kiro IDE, Kiro CLI, Kiro Web, Kiro pour iOS et Android ainsi que Kiro Crew, aux côtés de bots Kiro persistants qui conservent leurs propres fils, mémoire et espace de travail pour des tâches continues telles que les revues de code et le tri des tickets.[1]

Le 20 novembre 2026, AWS a rendu **Kiro for VS Code** généralement disponible sur macOS, Windows et Linux via le VS Code Marketplace et Open VSX pour tous les plans Kiro sans modifier la facturation.[6] Kiro for VS Code lit le même dossier de projet `.kiro` que Kiro IDE, ce qui permet aux équipes de partager spécifications, fichiers steering, compétences, hooks, powers et configurations de serveurs MCP entre éditeurs.[6]

## Kiro Crew pour les équipes et espaces de travail partagés

Les 30 novembre et 1er décembre 2026, AWS a présenté **Shared Kiro Crew** (Kiro Crew version 0.14.0), faisant évoluer Kiro Crew d'un environnement persistant pour un développeur unique vers un espace de travail partagé pour toute une équipe d'ingénierie.[1][2][5] Dans un crew partagé, les coéquipiers mettent en commun mémoire, compétences, planifications, webhooks, outils connectés, autorisations d'outils et budget d'inférence, tandis que chaque développeur conserve des sessions privées distinctes pour son travail personnel.[2]

Chaque crew partagé s'exécute sur le matériel choisi par le client sous sa propre identité à l'aide d'une clé API Crew créée dans la console AWS, de sorte que l'utilisation est facturée au poste du crew plutôt qu'à un utilisateur individuel.[5] Chaque attribution de tâche, correction et approbation au sein d'un crew partagé est attribuée à la personne qui l'a effectuée, et la console AWS affiche l'état de santé du crew, le dernier battement de cœur et le nombre d'utilisateurs connectés.[2][5]

## Synchronisation de la mémoire Kiro à l'échelle du compte

À la suite de l'introduction en octobre 2026 de la mémoire locale dans Kiro IDE et CLI, AWS a lancé la synchronisation de la mémoire **Kiro** à l'échelle du compte les 30 novembre et 1er décembre 2026.[4][5] Tandis que les fichiers steering stockent des règles explicites rédigées par les développeurs, la mémoire Kiro enregistre les conventions, les commandes de dépôt et les corrections apprises en cours de travail.[4][6]

Lorsque la synchronisation du compte est activée (y compris pour les sessions locales V3 de CLI 3.8.0 et Kiro IDE), les mémoires suivent le développeur sur ses différentes machines, Kiro Web, Kiro pour iOS et Android et Kiro Crew, et peuvent être recherchées, filtrées, importées, exportées ou supprimées depuis Kiro Web.[4][5] Pour les profils gérés via AWS IAM Identity Center ou un fournisseur d'identité externe, un administrateur doit d'abord activer la synchronisation de la mémoire du compte.[5]

## Gestion d'entreprise Kiro, KGL et observabilité

Le 1er décembre 2026, AWS a lancé la **gestion d'entreprise Kiro** en disponibilité générale, activée par défaut pour les nouveaux clients Kiro et accessible sur option depuis la console Kiro pour les clients existants.[3] Cette version porte sur trois axes de gouvernance : des contrôles granulaires par profil, groupe et utilisateur ; les politiques en tant que code via **Kiro Governance Language (KGL)** et des API ; et une visibilité en temps quasi réel grâce aux métriques **OpenTelemetry** et aux événements en temps réel avec activation VPC.[3]

Les administrateurs peuvent autoriser, refuser ou exiger la confirmation du développeur pour certains modèles d'IA, registres et outils MCP approuvés, recherches et récupérations web, commandes shell, lectures et écritures de fichiers, distribution de fichiers steering, sous-agents, mémoire, sessions cloud, règles de bac à sable, création de clés API, connexion par code d'appareil, journalisation des prompts et contrôles des coûts.[3]

## Périmètre de Kiro et détails non confirmés

Les fonctionnalités, numéros de version et dates de sortie de cet article sur **Kiro** proviennent du blog AWS News et des articles et journaux de modifications officiels de Kiro vérifiés le 1er décembre 2026.[1][2][3][4][5][6] Les taux d'adoption réels en entreprise, les mesures indépendantes de productivité et la tarification par niveau des postes d'entreprise pour Shared Kiro Crew demeurent non confirmés au 1er décembre 2026.[2][5]

## Questions fréquentes

### Comment Shared Kiro Crew gère-t-il les connaissances, les autorisations et l'utilisation de l'équipe ?

Dans Shared Kiro Crew, les coéquipiers partagent la mémoire, les compétences, les planifications, les webhooks, les outils connectés et un budget d'inférence dans un même espace de travail tout en gardant les sessions personnelles d'agents séparées. Chaque crew se connecte avec sa propre clé API Crew et sa propre facturation par poste dans la console AWS, et chaque requête, correction et approbation est enregistrée au nom du membre de l'équipe qui l'a effectuée. [2][5]

### Comment la gestion d'entreprise Kiro applique-t-elle les politiques de l'organisation ?

En disponibilité générale depuis le 1er décembre 2026, la gestion d'entreprise Kiro permet aux administrateurs de définir des politiques d'organisation, de groupe et d'utilisateur à l'aide de Kiro Governance Language (KGL) et d'API. Les politiques peuvent autoriser, refuser ou demander confirmation pour les modèles, serveurs MCP, commandes shell, accès aux fichiers, mémoire et contrôles des coûts, en parallèle des métriques OpenTelemetry et des événements en temps réel. [3]

### Quelle est la différence entre les fichiers steering de Kiro et la mémoire Kiro ?

Les fichiers steering stockent des règles explicites rédigées et maintenues par les développeurs, tandis que la mémoire capture automatiquement les préférences, commandes de dépôt et corrections découvertes pendant les sessions. Depuis les 30 novembre et 1er décembre 2026, les mémoires peuvent être synchronisées entre Kiro IDE, CLI, Web, les applications mobiles et Kiro Crew. [4][5]

### Les équipes peuvent-elles combiner Kiro IDE et Visual Studio Code sur un même projet ?

Oui. Kiro for VS Code (en disponibilité générale depuis le 20 novembre 2026 sur macOS, Windows et Linux) lit le même dossier .kiro que Kiro IDE, si bien que les spécifications, fichiers steering, compétences, hooks, powers et configurations de serveurs MCP fonctionnent dans les deux sens sans modification. [6]

## Phrases citables

- AWS a lancé Kiro for VS Code en disponibilité générale le 20 novembre 2026 pour macOS, Windows et Linux, en partageant le même dossier de projet .kiro que Kiro IDE. [6]
- Shared Kiro Crew (version 0.14.0) permet à une équipe d'ingénierie de partager un espace de travail persistant pour agents, une mémoire, des compétences, des outils connectés et un budget d'inférence tout en attribuant chaque action à son auteur. [2][5]
- Un Shared Kiro Crew se connecte via une clé API Crew configurée dans la console AWS et dispose de son propre poste facturé, distinct des postes individuels des développeurs. [5]
- La synchronisation de la mémoire Kiro à l'échelle du compte relie Kiro IDE, Kiro CLI (3.8.0), Kiro Web, Kiro pour iOS et Android ainsi que Kiro Crew, avec activation requise par l'administrateur pour IAM Identity Center ou les fournisseurs d'identité externes. [4][5]
- La gestion d'entreprise Kiro a atteint la disponibilité générale le 1er décembre 2026 avec les politiques en tant que code Kiro Governance Language (KGL), des contrôles granulaires par profil/groupe/utilisateur et l'observabilité OpenTelemetry. [3]
- La gestion d'entreprise Kiro est activée par défaut pour les nouveaux clients Kiro et disponible sur option dans la console pour les clients existants à compter du 1er décembre 2026. [3]

## Chronologie

- 2026-10-01: AWS introduit des capacités de mémoire locale dans Kiro IDE et Kiro CLI. [4]
- 2026-11-20: AWS lance Kiro for VS Code en disponibilité générale sur macOS, Windows et Linux via VS Code Marketplace et Open VSX. [6]
- 2026-11-30: Lors d'AWS re:Invent, AWS dévoile Shared Kiro Crew (0.14.0), la synchronisation de la mémoire dans Kiro CLI 3.8.0 et la gestion de la mémoire dans Kiro Web. [1][5]
- 2026-12-01: Kiro publie des annonces détaillées pour Shared Kiro Crew, la synchronisation de la mémoire entre appareils et la disponibilité générale de la gestion d'entreprise Kiro avec KGL et OpenTelemetry. [2][3][4]

## Sources

1. AWS builds new paths from idea to app for developers. AWS News Blog. publié 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (consulté 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). publié 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (consulté 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). publié 2026-12-01. https://kiro.dev/blog/enterprise-management/ (consulté 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). publié 2026-12-01. https://kiro.dev/blog/memory/ (consulté 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). publié 2026-11-30. https://kiro.dev/changelog/ (consulté 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). publié 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (consulté 2026-12-01; tier 3: official site)

## Citer cette page

Mimirwiki. "Kiro." Version e2222b4c, 2026-12-01. https://mimirwiki.com/fr/wiki/kiro

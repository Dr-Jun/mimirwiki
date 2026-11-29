---
title: "Lablup AI:GO"
subtitle: "Application de bureau locale développée par Lablup, qui exécute directement sur les ordinateurs personnels des modèles à poids ouverts (open-weight) et des agents de fichiers Cowork en environnement isolé (bac à sable), mise à jour en…"
canonical_url: https://mimirwiki.com/fr/wiki/lablup-ai-go
language: fr
page_class: entity
revision_sha256: dac9a06002e192fe7a271b1331fbce986f0a8cfc7017412b3b0d4b1b8bfc265c
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/fr/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/fr/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/fr/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GO est une application de bureau locale de la société sud-coréenne d'infrastructure d'IA Lablup, qui exécute des modèles d'IA à poids ouverts et des agents autonomes directement sur les ordinateurs personnels, sans serveurs cloud. Publiée en version AI:GO 2.0 le 27 novembre 2026, elle introduit Cowork, qui effectue des opérations sur fichiers limitées à un dossier et protégées par un bac à sable Microsoft Execution Containers (MXC) au niveau du système d'exploitation, ainsi que Squad, un environnement multi-agents.

Lablup AI:GO (issu de Backend.AI:GO, présenté pour la première fois au CES 2026) est une application de bureau locale développée par Lablup, entreprise sud-coréenne de logiciels d'infrastructure d'IA, qui exécute directement sur les ordinateurs personnels des modèles de langage, de vision, d'image et de parole à poids ouverts, sans recourir à des serveurs cloud externes. Lancée sous le nom d'AI:GO 2.0 le 27 novembre 2026, sous forme de téléchargement gratuit sans connexion pour les particuliers et les équipes, aux côtés d'AI:GO Enterprise destiné aux organisations, cette version introduit Cowork, un agent orienté action qui lit et modifie les fichiers contenus dans les dossiers désignés par l'utilisateur, ainsi que Squad, un environnement multi-agents pour les flux de travail d'équipe. Pour limiter les risques liés à l'exécution locale, AI:GO 2.0 intègre un bac à sable au niveau du système d'exploitation, basé sur Microsoft Execution Containers (MXC), qui bloque par défaut les accès non autorisés au système de fichiers et au réseau.

**Aussi connu sous le nom de:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## Faits clés

- **Date de sortie d'AI:GO 2.0:** 27 novembre 2026 (successeur de Backend.AI:GO, présenté au CES 2026) (au 2026-11-27) [1]
- **Prise en charge des modèles locaux:** Modèles de langage, de vision, d'image et de parole à poids ouverts (par ex. Gemma, Qwen, GPT-OSS), avec quantification (au 2026-11-27) [1]
- **Fonctionnalités d'agent et d'espace de travail:** Cowork (lecture et modification de fichiers dans un dossier désigné) et Squad (collaboration multi-agents fondée sur des rôles) (au 2026-11-27) [2]
- **Isolation de sécurité:** Bac à sable Microsoft Execution Containers (MXC) au niveau du système d'exploitation, bloquant l'accès aux dossiers extérieurs et les connexions réseau non autorisées (au 2026-11-27) [4]

## Informations de base

- **Développeur:** Lablup Inc. (Corée du Sud) [1]
- **Catégorie:** Application de bureau d'IA locale (on-device) et environnement d'agents [1]
- **Version majeure:** AI:GO 2.0 (27 novembre 2026 ; anciennement Backend.AI:GO, présenté au CES 2026) [1]
- **Fonctionnalités d'agent principales:** Cowork (espace de travail dans un dossier désigné) et Squad (flux de travail multi-agents) [2]
- **Architecture du bac à sable:** Bac à sable au niveau du système d'exploitation Microsoft Execution Containers (MXC) [4]
- **Éditions et tarification:** Gratuit (sans connexion) pour les particuliers et les équipes ; AI:GO Enterprise pour les organisations [6]

## Fonctionnement de l'exécution locale et des opérations Cowork dans les dossiers désignés

AI:GO 2.0 exécute des modèles à poids ouverts directement sur l'ordinateur personnel de l'utilisateur, sans envoyer de fichiers à des API cloud externes. Il prend en charge les modèles quantifiés et les tests de vitesse matérielle, afin que les utilisateurs puissent adapter la taille des modèles à la mémoire de leur PC.[1][3][5] Selon la documentation Cowork de Lablup et les supports de lancement, le travail des agents limité à un dossier est isolé dans un bac à sable au niveau du système d'exploitation.[2][4]

| Capacité | Environnement d'exécution | Frontière de sécurité et d'autorisation |
| --- | --- | --- |
| Modèles locaux à poids ouverts | Exécute hors ligne Gemma, Qwen, GPT-OSS ainsi que des modèles de vision, d'image et de parole sur le matériel du PC local | Aucun compte cloud ni connexion requis ; les données restent sur l'appareil pour les flux de travail locaux[1][5] |
| Cowork (agent de dossier désigné) | Lit et modifie les fichiers d'un dossier de travail attaché par l'utilisateur, pour l'organisation par lots, la refactorisation de code et l'analyse | Protégé par le bac à sable Microsoft Execution Containers (MXC), qui bloque l'accès en dehors de l'espace de travail et les appels réseau non autorisés[2][4] |
| Squad (mode multi-agents) | Coordonne des agents locaux spécialisés par rôle pour des tâches complexes en plusieurs étapes | Les actions sensibles, comme la suppression ou les transactions externes, exigent l'approbation explicite de l'utilisateur[3][4] |

## Évolution de Backend.AI:GO (CES 2026) vers AI:GO 2.0

Lablup a d'abord présenté son produit de bureau embarqué sous le nom Backend.AI:GO au CES 2026, en janvier 2026, avant d'officialiser le nom AI:GO avec la version 2.0, publiée le 27 novembre 2026.[1][7] La version 2.0 fait évoluer l'application, d'un simple chat local à tour unique vers un environnement d'agent de bureau axé sur l'exécution, qui combine conversation textuelle, génération d'images, transcription vocale, traduction de documents en temps réel, automatisation de l'espace de travail Cowork et collaboration Squad.[3][5]

## Édition gratuite et AI:GO Enterprise

Lablup distribue AI:GO 2.0 gratuitement, sans connexion obligatoire, via son site officiel, aux particuliers et aux équipes.[1][6] Pour les entreprises et les établissements de recherche, Lablup propose une édition commerciale, AI:GO Enterprise, qui prend en charge la distribution centralisée des politiques organisationnelles ainsi que le fonctionnement en réseau fermé (air-gapped).[1][6]

## Benchmarks non vérifiés et gestion des connecteurs externes en novembre 2026

Au 28 novembre 2026, les benchmarks de performance indépendants multi-systèmes portant sur des configurations matérielles et des modèles spécifiques, ainsi que les flux détaillés de traitement des données lorsque les connexions externes facultatives sont activées, n'ont pas été vérifiés de manière indépendante.[1][2]

## Questions fréquentes

### Dans quel environnement Lablup AI:GO peut-il exécuter des modèles locaux et des tâches Cowork limitées à un dossier ?

AI:GO 2.0 exécute des modèles à poids ouverts localement, sur des PC personnels, sans serveurs cloud. Lorsqu'un utilisateur attache un dossier de travail précis à Cowork, l'agent ne lit et ne modifie des fichiers qu'à l'intérieur de ce dossier, sous un bac à sable Microsoft Execution Containers (MXC) au niveau du système d'exploitation. [1][2][4]

### Comment AI:GO 2.0 empêche-t-il les agents d'IA locaux d'endommager les fichiers système ?

AI:GO 2.0 intègre un bac à sable au niveau du système d'exploitation, basé sur Microsoft Execution Containers (MXC), qui bloque par défaut l'accès en dehors des dossiers désignés et restreint les connexions réseau non autorisées, tout en exigeant l'approbation de l'utilisateur pour les actions sensibles. [4]

### Lablup AI:GO 2.0 est-il gratuit ?

Oui. Les particuliers et les équipes peuvent télécharger et utiliser AI:GO 2.0 gratuitement, sans se connecter, tandis que les organisations ayant besoin de la gestion des politiques et d'un déploiement en réseau fermé peuvent utiliser l'édition commerciale AI:GO Enterprise. [1][6]

### Quel est le lien entre AI:GO 2.0 et Backend.AI:GO ?

AI:GO 2.0 (publié le 27 novembre 2026) est le successeur officiel de Backend.AI:GO, que Lablup avait présenté pour la première fois comme solution d'IA embarquée au CES 2026. [1][7]

## Phrases citables

- Le 27 novembre 2026, Lablup a officiellement publié AI:GO 2.0, successeur de Backend.AI:GO présenté au CES 2026. [1][7]
- AI:GO 2.0 exécute localement sur les ordinateurs personnels des modèles de langage, de vision, d'image et de parole à poids ouverts, sans serveurs cloud ni connexion obligatoire. [1][5]
- AI:GO 2.0 introduit Cowork pour les opérations sur fichiers limitées à un dossier désigné et Squad pour les flux de travail multi-agents, isolés par un bac à sable Microsoft Execution Containers (MXC) au niveau du système d'exploitation. [2][3][4]
- En parallèle de l'édition gratuite, Lablup propose AI:GO Enterprise pour la distribution des politiques organisationnelles et le déploiement en réseau fermé. [1][6]

## Chronologie

- 2026-01: Lablup présente sa solution d'IA de bureau embarquée, Backend.AI:GO, au CES 2026. [7]
- 2026-11-27: Lablup lance AI:GO 2.0 avec les agents d'espace de travail Cowork, le mode multi-agents Squad et le bac à sable MXC. [1][3][4]

## Sources

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. publié 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (consulté 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (consulté 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. publié 2026-11-27. https://www.etnews.com/20261127000331 (consulté 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. publié 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (consulté 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. publié 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (consulté 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. publié 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (consulté 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). publié 2026-01. https://www.mk.co.kr/news/business/11923297 (consulté 2026-11-28; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Lablup AI:GO." Version dac9a060, 2026-11-28. https://mimirwiki.com/fr/wiki/lablup-ai-go

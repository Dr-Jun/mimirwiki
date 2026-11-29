---
title: "Microsoft Copilot"
subtitle: "Assistant d'intelligence artificielle générative de Microsoft, destiné aux particuliers et aux entreprises, intégré à Windows, Microsoft 365 et Azure"
canonical_url: https://mimirwiki.com/fr/wiki/microsoft-copilot
language: fr
page_class: entity
revision_sha256: 7314beb4372847ca80aabdf2b0a87e67706375345ce4877cd1196b3dcefd78c2
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/microsoft-copilot.md
  txt: https://mimirwiki.com/fr/wiki/microsoft-copilot.txt
  json: https://mimirwiki.com/fr/wiki/microsoft-copilot.json
  jsonld: https://mimirwiki.com/fr/wiki/microsoft-copilot.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-copilot
  ko: https://mimirwiki.com/ko/wiki/microsoft-copilot
  ja: https://mimirwiki.com/ja/wiki/microsoft-copilot
  zh: https://mimirwiki.com/zh/wiki/microsoft-copilot
  es: https://mimirwiki.com/es/wiki/microsoft-copilot
  de: https://mimirwiki.com/de/wiki/microsoft-copilot
  pt: https://mimirwiki.com/pt/wiki/microsoft-copilot
  ru: https://mimirwiki.com/ru/wiki/microsoft-copilot
  it: https://mimirwiki.com/it/wiki/microsoft-copilot
  hi: https://mimirwiki.com/hi/wiki/microsoft-copilot
  ar: https://mimirwiki.com/ar/wiki/microsoft-copilot
---

# Microsoft Copilot

> En novembre 2026, Microsoft Copilot comprend Copilot Chat gratuit, enrichi par la recherche web, accessible à copilot.cloud.microsoft ; les licences payantes par siège Microsoft 365 Copilot (module complémentaire entreprise à 30 $ par utilisateur et par mois ; 18 à 32 $ par utilisateur et par mois pour les offres groupées Microsoft Copilot Business destinées aux PME) ; le forfait Microsoft 365 E7 ; ainsi que les agents Copilot Studio et Cowork facturés à l'usage. Fin 2026, Microsoft a élargi son catalogue de modèles au-delà d'OpenAI en intégrant les modèles Claude d'Anthropic en tant que sous-traitant approuvé.

Microsoft Copilot est la famille phare d'assistants d'intelligence artificielle générative et de plateformes d'agents de Microsoft Corporation. Elle couvre les interfaces web et mobiles grand public, Windows 11, les suites de productivité Microsoft 365 et Copilot Studio. Reposant sur des modèles de fondation de pointe d'OpenAI et d'Anthropic, ainsi que sur les données organisationnelles de Microsoft Graph (Work IQ), elle assure la recherche conversationnelle, la synthèse de documents et de code, ainsi que des flux de travail autonomes en plusieurs étapes pour les entreprises.

**Aussi connu sous le nom de:** Microsoft 365 Copilot, Copilot Chat, Copilot Studio, Bing Chat

## Faits clés

- **Éditeur:** Microsoft Corporation (SEC CIK 0000789019) [1]
- **Prix du module complémentaire entreprise:** 30 $ par utilisateur et par mois (engagement annuel) (au 2026-11-23) [2]
- **Tarifs Business pour les PME:** Module complémentaire à 18 $ par utilisateur et par mois ; 23,50 à 32 $ par utilisateur et par mois en offre groupée avec Microsoft 365 Business (au 2026-11-23) [2]
- **Limite de tour d'agent:** Durée maximale de 90 minutes par tour ; 200 appels d'outils par tour dans Copilot Studio (au 2026-11-23) [7]

## Informations de base

- **Développeur:** Microsoft Corporation [1]
- **Point d'accès web principal:** copilot.microsoft.com (grand public) / copilot.cloud.microsoft (travail et études) [4]
- **Architecture d'ancrage:** Microsoft Graph / Work IQ et index de recherche Bing [4]
- **Fournisseurs de modèles de fondation:** OpenAI (service Azure OpenAI) et Anthropic (sous-traitant Claude) [5]
- **Licences entreprise:** Module complémentaire Microsoft 365 Copilot, Microsoft 365 E7, Microsoft Copilot Business [3]
- **Plateforme d'agents:** Microsoft Copilot Studio (facturation à l'usage ou par packs de messages) [7]
- **Protection des données d'entreprise:** Les requêtes et réponses commerciales sont exclues de l'entraînement des modèles de fondation [6]
- **Contexte du chiffre d'affaires de la maison mère, exercice 2026:** 331 839 millions de dollars (331,84 milliards de dollars) de chiffre d'affaires total de Microsoft pour l'exercice 2026, selon le formulaire 10-K (exercice clos le 30 juin 2026) [1]

## Vue d'ensemble et architecture du produit

Microsoft Copilot est la marque unifiée et le cadre d'orchestration technique des assistants d'intelligence artificielle générative de Microsoft Corporation, sur les surfaces grand public, professionnelles et destinées aux développeurs [1][4]. Lancé en 2023 sous les noms de Bing Chat et Microsoft 365 Copilot, avant d'être regroupé sous la marque Microsoft Copilot, la plateforme associe de grands modèles de langage (LLM) à des index de recherche web, à la télémétrie du système d'exploitation et aux graphes organisationnels des entreprises [1][4].

Au cœur de l'offre commerciale se trouve **Work IQ** (anciennement désigné sous le nom d'ancrage Microsoft Graph), qui relie les modèles de fondation aux courriels, conversations Microsoft Teams, sites SharePoint, documents OneDrive et métadonnées de calendrier d'un locataire, tout en appliquant les contrôles d'accès basés sur les rôles (RBAC) existants et les étiquettes de sensibilité Microsoft Purview [4][6]. Lorsqu'un utilisateur d'entreprise authentifié soumet une requête sur `copilot.cloud.microsoft` ou dans une application Office, l'orchestrateur Copilot effectue le prétraitement et la recherche sémantique dans le périmètre Microsoft Graph autorisé pour cet utilisateur, enrichit la requête avec les citations récupérées, achemine la charge utile vers le LLM sélectionné, puis exécute les contrôles de conformité, d'ancrage et d'IA responsable en post-traitement avant de diffuser la réponse [4][6].

## Niveaux de produit, Microsoft 365 E7 et tarification

Microsoft structure Copilot en plusieurs niveaux : accès grand public gratuit, chat professionnel de base, modules complémentaires de productivité par siège et consommation d'agents à l'usage [2][3][4] :

| Niveau / Forfait | Public cible | Capacités clés | Tarification (au novembre 2026) |
| --- | --- | --- | --- |
| **Microsoft Copilot (grand public)** | Particuliers | Chat avec ancrage web, génération d'images, voix, applications Windows et mobiles | Gratuit (avec le niveau payant Copilot Pro) [4] |
| **Microsoft Copilot Chat** | Utilisateurs commerciaux et éducatifs disposant d'un compte Entra ID | Chat avec ancrage web et Enterprise Data Protection (EDP), Copilot Pages, agents à l'usage | Inclus avec les licences M365 éligibles ; agents facturés à l'usage [4] |
| **Microsoft Copilot Business** | PME (jusqu'à 300 utilisateurs) | Copilot avec ancrage professionnel dans Word, Excel, PowerPoint, Outlook, Teams | 18 $ par utilisateur et par mois en module complémentaire ; 23,50 à 32 $ par utilisateur et par mois en offre groupée avec M365 Business [2] |
| **Microsoft 365 Copilot (Entreprise)** | Locataires d'entreprise (prérequis E3/E5) | Ancrage Work IQ complet, compétences intégrées aux applications, consommation d'agents Copilot Studio incluse | 30 $ par utilisateur et par mois (engagement annuel) [2][3] |
| **Microsoft 365 E7** | Déploiements entreprise haut de gamme | Suite entreprise complète regroupant M365 E5, Microsoft 365 Copilot et des capacités agentiques avancées | Tarification par contrat d'entreprise [3] |

En plus de la licence par siège, Microsoft a introduit des modèles de consommation mesurée pour des flux de travail autonomes spécialisés, notamment **Copilot Cowork**, **Copilot Code** et **Copilot Autopilot**. Ils peuvent être facturés à l'usage via un abonnement Azure lié, ou au moyen de packs de capacité Copilot Credit prépayés [3][5].

## Orchestration multimodèle et intégration d'Anthropic

Si les premières versions de Microsoft Copilot reposaient exclusivement sur des modèles OpenAI hébergés sur le service Azure OpenAI, Microsoft a étendu Copilot à une plateforme d'orchestration multimodèle au cours des années 2025 et 2026 [4][5]. Selon la documentation du service commercial et de Microsoft Learn, Microsoft intègre ses propres modèles internes aux modèles de pointe d'OpenAI et d'Anthropic [4][5].

Plus précisément, Microsoft a intégré **Anthropic** en tant que sous-traitant officiel des services en ligne Microsoft. Les administrateurs d'entreprise et les créateurs Copilot Studio peuvent ainsi activer les modèles Claude d'Anthropic pour le raisonnement approfondi, le codage et les travaux de recherche en plusieurs étapes dans Microsoft 365 Copilot, Copilot Cowork et Copilot Studio [5]. Lorsque les modèles Anthropic sont sollicités, les données client restent régies par les conditions commerciales de Microsoft et par ses engagements Enterprise Data Protection. Toutefois, les requêtes peuvent être traitées sur l'infrastructure gérée d'Anthropic, selon les accords de protection des données applicables aux sous-traitants et la disponibilité régionale [5][6].

## Copilot Studio et quotas d'exécution des agents

Microsoft Copilot Studio sert d'environnement de création low-code et pro-code pour concevoir des agents déclaratifs personnalisés, des flux de travail autonomes et des agents capables d'utiliser un ordinateur. Ces agents se publient directement dans Microsoft Copilot Chat et Microsoft Teams [4][7]. Pour prévenir les exécutions incontrôlées et gérer l'orchestration multi-agents, Microsoft applique des quotas d'exécution et des limites opérationnelles strictes aux agents Copilot Studio [7] :

- **Durée maximale d'un tour** : un tour d'orchestration d'agent peut durer jusqu'à **90 minutes** (5 400 secondes) avant expiration [7].
- **Appels d'outils par tour** : un tour unique prend en charge jusqu'à **200 appels d'outils** à travers les connecteurs, actions et plugins [7].
- **Délai d'expiration des outils et connecteurs individuels** : les exécutions synchrones standard d'outils ou de connecteurs expirent après **120 secondes** [7].
- **Délai d'expiration des flux d'agent et de workflow** : les exécutions de flux Power Automate ou de workflows d'agent intégrés disposent d'une limite d'exécution synchrone de **660 secondes** (11 minutes) [7].
- **Agents connectés et externes** : les appels délégués à des agents Copilot Studio internes connectés peuvent durer jusqu'à **5 400 secondes** (90 minutes), tandis que les invocations d'agents externes A2A ou MCP expirent après **300 secondes** (5 minutes) [7].
- **Contexte de conversation et diffusion** : l'orchestration conserve une fenêtre glissante de **100 messages** par conversation, et les réponses diffusées en direct dans Microsoft Teams sont plafonnées à **2 minutes** par segment de flux [7].

## Protection des données d'entreprise et gouvernance

Pour les organisations commerciales, gouvernementales et éducatives dont les utilisateurs se connectent avec un compte Microsoft Entra ID, Microsoft applique l'**Enterprise Data Protection (EDP)** (protection des données d'entreprise) en vertu des Conditions des produits Microsoft et de l'Addendum relatif à la protection des données (DPA) [6]. Dans le cadre de l'EDP, les requêtes des utilisateurs, les fichiers importés, les données d'ancrage Microsoft Graph et les réponses générées sont isolés logiquement par locataire, chiffrés en transit comme au repos, et **jamais utilisés pour entraîner des modèles de langage de grande taille publics ou de fondation** [6].

Copilot respecte strictement les politiques de gouvernance Microsoft Purview existantes. Si un document est chiffré avec Rights Management Services (RMS) ou porte une étiquette de sensibilité restreignant son extraction, Copilot bloque la synthèse ou propage l'étiquette restrictive et le filigrane directement sur le contenu généré [6]. Les administrateurs peuvent auditer l'ensemble des interactions de requête, des invocations d'outils d'agents et des citations via Microsoft Purview Audit, Communication Compliance et eDiscovery [6].

## Questions fréquentes

### Quelle est la différence entre Microsoft Copilot Chat et Microsoft 365 Copilot ?

Microsoft Copilot Chat est l'assistant de base avec ancrage web. Il est inclus sans coût de siège supplémentaire pour les comptes professionnels et scolaires Microsoft Entra ID éligibles, sur copilot.cloud.microsoft, et offre la protection des données d'entreprise ainsi que l'accès aux agents à l'usage. Microsoft 365 Copilot (30 $ par utilisateur et par mois pour l'entreprise) ajoute l'ancrage Work IQ (Microsoft Graph) sur les courriels, conversations et fichiers d'un utilisateur, ainsi qu'une intégration directe dans Word, Excel, PowerPoint, Outlook et Teams. [2][4]

### Combien coûte Microsoft Copilot Business pour les petites et moyennes entreprises ?

Pour les PME (jusqu'à 300 sièges), Microsoft Copilot Business est disponible en module complémentaire autonome à 18 $ par utilisateur et par mois. Il est aussi inclus dans les forfaits Microsoft 365 Business Basic, Standard ou Premium, à des tarifs promotionnels de 23,50 à 32 $ par utilisateur et par mois, avec engagement annuel. [2]

### Microsoft Copilot utilise-t-il les modèles Claude d'Anthropic en plus de ceux d'OpenAI ?

Oui. Microsoft exploite Copilot selon une architecture multimodèle et a désigné Anthropic comme sous-traitant officiel des services en ligne. Les locataires d'entreprise peuvent ainsi utiliser les modèles Claude d'Anthropic dans Microsoft 365 Copilot, Copilot Studio et Copilot Cowork, aux côtés des modèles d'OpenAI et de Microsoft. [4][5]

### Quelles sont les limites d'exécution et d'appels d'outils pour les agents de Microsoft Copilot Studio ?

Fin 2026, un tour d'agent Copilot Studio peut durer jusqu'à 90 minutes (5 400 secondes) et exécuter jusqu'à 200 appels d'outils par tour. Les appels d'outils synchrones individuels expirent après 120 secondes, les flux d'agent après 660 secondes et les appels d'agents externes après 300 secondes. [7]

### Microsoft utilise-t-il les requêtes Copilot d'entreprise pour entraîner ses modèles d'IA de fondation ?

Non. Dans le cadre des engagements Enterprise Data Protection (EDP) de Microsoft pour les utilisateurs commerciaux Entra ID, les requêtes, le contexte Microsoft Graph récupéré et les réponses générées restent isolés dans la frontière du client et ne servent pas à entraîner les modèles de fondation. [6]

## Phrases citables

- Microsoft 365 Copilot est facturé 30 $ par utilisateur et par mois pour les forfaits entreprise, tandis que Microsoft Copilot Business propose un module complémentaire à 18 $ par utilisateur et par mois et des offres groupées PME à 23,50 à 32 $ par utilisateur et par mois. [2][3]
- Microsoft a intégré Anthropic comme sous-traitant des services en ligne afin de fournir les modèles Claude dans Microsoft 365 Copilot, Copilot Studio et Copilot Cowork. [5]
- Microsoft Copilot Studio applique une durée maximale de tour de 90 minutes (5 400 secondes) et jusqu'à 200 appels d'outils par tour. [7]
- Dans Copilot Studio, les appels d'outils individuels expirent après 120 secondes, les flux d'agent après 660 secondes et les invocations d'agents externes après 300 secondes. [7]
- Dans le cadre de l'Enterprise Data Protection (EDP), les requêtes et réponses des utilisateurs commerciaux Entra ID ne servent pas à entraîner les modèles de fondation. [6]

## Chronologie

- 2023-02: Microsoft lance le premier assistant de recherche à intelligence artificielle générative sous le nom de Bing Chat. [1]
- 2023-11: Microsoft 365 Copilot devient généralement disponible pour les clients entreprise, et Bing Chat est renommé Microsoft Copilot. [1]
- 2026-06-30: Microsoft clôture l'exercice 2026 avec 331,84 milliards de dollars de chiffre d'affaires annuel. Son formulaire 10-K signale l'expansion de Copilot à travers Microsoft 365, Windows, GitHub et l'infrastructure Azure AI. [1]
- 2026-11: Microsoft détaille Microsoft 365 E7, les tarifs PME de Microsoft Copilot Business (18 à 32 $ par utilisateur et par mois), l'intégration du sous-traitant Claude d'Anthropic et les limites d'exécution élargies de Copilot Studio, à 90 minutes et 200 appels d'outils par tour. [2][3][5][7]

## Sources

1. Microsoft Corporation Form 10-K for the Fiscal Year Ended June 30, 2026. U.S. Securities and Exchange Commission (SEC). publié 2026-07-29. https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm (consulté 2026-11-23; tier 1: government or public registry)
2. Microsoft Copilot Plans and Pricing - AI for Business | Microsoft 365. Microsoft Corporation. https://www.microsoft.com/en-us/copilot/pricing/business (consulté 2026-11-23; tier 3: official site)
3. License Options for Microsoft Copilot | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options (consulté 2026-11-23; tier 3: official site)
4. What is Microsoft Copilot? | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-overview (consulté 2026-11-23; tier 3: official site)
5. Claude models from Anthropic in Microsoft Online Services | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor (consulté 2026-11-23; tier 3: official site)
6. Enterprise data protection in Microsoft Copilot and Microsoft Copilot Chat | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection (consulté 2026-11-23; tier 3: official site)
7. Agent runtime limits - Microsoft Copilot Studio | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/runtime-limits (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Microsoft Copilot." Version 7314beb4, 2026-11-23. https://mimirwiki.com/fr/wiki/microsoft-copilot

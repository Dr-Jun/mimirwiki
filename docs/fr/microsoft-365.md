---
title: "Microsoft 365"
subtitle: "Suite de productivité en nuage de Microsoft regroupant les applications Office, Exchange Online et Teams"
canonical_url: https://mimirwiki.com/fr/wiki/microsoft-365
language: fr
page_class: entity
revision_sha256: 2db9f7ce89ceed3e678b900bd3606492b978b39a9616e0fb1f04afdbf99aa394
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/microsoft-365.md
  txt: https://mimirwiki.com/fr/wiki/microsoft-365.txt
  json: https://mimirwiki.com/fr/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/fr/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 regroupe les applications Office et des services en nuage, dont Exchange Online et Teams. Selon une copie publique du rapport post-incident de Microsoft daté du 20 novembre 2026, la panne du 12 novembre 2026 (EX1550543/MO1550821) résulte d'un défaut latent de Windows dans les serveurs de passerelle d'Exchange Online, combiné à une maintenance, à un transfert du trafic Teams et à une charge de pointe. L'état du service se consulte dans le centre d'administration Microsoft 365, sur la page publique d'état du service de Microsoft, ou via @MSFT365status sur X.

Microsoft 365 est la suite de productivité en nuage de Microsoft destinée aux organisations et aux particuliers. Elle regroupe Office sur le web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive Entreprise et Microsoft 365 Copilot. Le 12 novembre 2026, un défaut latent de Windows dans les serveurs de passerelle réseau d'Exchange Online a provoqué une panne majeure de Microsoft 365. Selon Reuters, publié le 24 novembre 2026, Microsoft a ensuite déclaré en interne un « Code Red » destiné à refondre la prévention des incidents et la reprise après incident.

**Aussi connu sous le nom de:** M365, Office 365

## Faits clés

- **Développeur:** Microsoft Corporation [1]
- **Canaux de suivi de l'état du service:** Centre d'administration Microsoft 365 (admin.microsoft.com), page publique d'état du service, @MSFT365status sur X [2]
- **Identifiants de la panne de novembre 2026:** EX1550543 / MO1550821 (débutée le 12 novembre 2026 ; impact actif terminé le 13 novembre à 16 h 10) (au 2026-11-25) [4]
- **Réaction interne signalée:** Reuters a rapporté le 24 novembre 2026 que Microsoft avait déclaré un « Code Red » en s'appuyant sur des notes internes (au 2026-11-25) [5]

## Informations de base

- **Nom du produit:** Microsoft 365 [1]
- **Développeur:** Microsoft Corporation [1]
- **Services en nuage principaux:** Exchange Online, Microsoft Teams, Office sur le web, SharePoint Online, OneDrive Entreprise, Copilot [2]
- **Infrastructure de messagerie:** Exchange Online (courriel, agenda, contacts, tâches ; intégré à Microsoft Entra ID) [3]
- **Portail d'état pour les administrateurs:** https://admin.microsoft.com (page État du service) [2]
- **Rapport post-incident de novembre 2026:** EX1550543 / MO1550821 (daté du 20 novembre 2026) [4]

## Vue d'ensemble de la plateforme Microsoft 365

Microsoft 365 est une solution en nuage par abonnement conçue par Microsoft pour favoriser la communication, la collaboration et la productivité documentaire au sein des organisations.[1][2] Les services principaux suivis sous Microsoft 365 comprennent Office sur le web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive Entreprise et Microsoft 365 Copilot.[2][4]

Exchange Online est le service de messagerie hébergé de Microsoft 365. Il assure la gestion du courriel, de l'agenda, des contacts et des tâches sur les ordinateurs, les navigateurs web et les appareils mobiles, et s'intègre à Microsoft Entra ID pour l'administration de l'identité et des politiques.[3]

## Panne d'Exchange Online du 12 novembre 2026 touchant Microsoft 365

Microsoft 365 a connu une perturbation de service généralisée à partir du 12 novembre 2026, suivie sous les identifiants d'incident EX1550543 et MO1550821.[4] Selon une copie publiquement hébergée du rapport post-incident de Microsoft daté du 20 novembre 2026, un défaut latent propre à une configuration d'Exchange Online (et absent des déploiements Windows standard) a rendu les serveurs de passerelle réseau de Microsoft 365 utilisés par Exchange Online non réactifs sous charge.[4]

Le rapport indique que trois conditions opérationnelles combinées ont révélé ce défaut : une capacité de production réduite par une maintenance planifiée, un transfert du trafic de Microsoft Teams vers les passerelles d'Exchange Online, et un trafic de pointe en Amérique du Nord.[4] La redistribution automatique du trafic a ensuite réparti la charge sur les serveurs sains restants dans le monde entier, perturbant l'accès aux boîtes aux lettres Exchange Online ainsi que les fonctionnalités dépendantes de Copilot, Teams, SharePoint Online, OneDrive Entreprise, Defender, Purview, Fabric, Intune, Planner, Power Apps, To Do, Power BI et Universal Print.[4]

Microsoft a prolongé à 48 heures la fenêtre de nouvelle tentative de remise des courriels d'Exchange Online afin que les messages en attente ne soient pas renvoyés comme non distribuables. Elle a confirmé que l'impact actif pour les clients avait pris fin le 13 novembre à 16 h 10, et a publié les dernières mises à jour à l'intention des clients le 14 novembre à 4 h 15.[4] Les mesures correctives prévues dans le rapport visent le CY26 Q4 et le CY27 Q1 (quatrième trimestre 2026 et premier trimestre 2027). Elles comprennent l'isolement des groupes de passerelles réseau par charge de travail, la limitation du basculement de Teams aux régions touchées et l'extension des tests de charge de pointe.[4]

## Reportages des médias sur le « Code Red » de Microsoft 365

Microsoft 365 a fait l'objet d'une attention renouvelée les 24 et 25 novembre 2026, après que Reuters a rapporté, en citant des notes internes, que Microsoft avait déclaré un « Code Red » afin de refondre la manière dont elle prévient et gère les pannes majeures.[5][7] Selon la couverture de l'exclusivité de Reuters par The Next Web et 9to5Mac, Jason Henderson, président de M365 Core, a qualifié la panne de l'incident ayant le plus touché les clients de l'histoire d'Exchange Online, et a déclaré que le « Code Red » faisait de cet effort la priorité absolue de l'équipe.[5][6]

Le même reportage cite une note de la vice-présidente d'entreprise Amanda Silver décrivant un « brouillard de guerre » pendant la réponse à l'incident : les intervenants ont échangé plus de 11 000 messages dans 11 conversations Teams, tandis que les données de diagnostic restaient dans des systèmes de suivi internes distincts.[5] 9to5Mac a également rapporté que plus de 80 % des serveurs de passerelle étaient non réactifs à la pointe de la panne et que Microsoft travaille à résoudre les futurs incidents en moins d'une heure.[6] Microsoft n'a pas publiquement diffusé l'intégralité des notes internes ni le nombre total d'utilisateurs touchés.[5]

## Suivi de l'état du service Microsoft 365

Les administrateurs Microsoft 365 peuvent vérifier si un problème correspond à un incident de service connu sur la page État du service du centre d'administration Microsoft 365, accessible à l'adresse admin.microsoft.com.[2] La documentation Microsoft indique que les comptes disposant du rôle d'administrateur du support de service (Service Support admin) ou d'administrateur du service d'assistance (Helpdesk admin) peuvent consulter directement les mises à jour de l'état du service dans le centre d'administration.[2]

Si les utilisateurs ou les administrateurs ne peuvent pas se connecter au centre d'administration Microsoft 365 pendant une panne, Microsoft leur recommande de consulter la page publique d'état du service de Microsoft pour les problèmes de connexion connus, et de suivre @MSFT365status sur X pour les mises à jour sur certains événements.[2]

## Questions fréquentes

### Pourquoi Outlook, Teams et Copilot ont-ils été touchés en même temps lors de la panne de Microsoft 365 du 12 novembre 2026 ?

Selon une copie publique du rapport post-incident de Microsoft daté du 20 novembre 2026 (EX1550543/MO1550821), un défaut latent de Windows a fait tomber les serveurs de passerelle réseau d'Exchange Online sous l'effet combiné d'une maintenance, d'un transfert du trafic Teams et d'une charge de pointe en Amérique du Nord. Cela a perturbé Exchange Online ainsi que les fonctionnalités dépendantes de Teams, Copilot, SharePoint, OneDrive et d'autres services Microsoft 365. [4]

### Où les utilisateurs et les administrateurs peuvent-ils consulter l'état des pannes de Microsoft 365 ?

Les administrateurs peuvent consulter la page État du service du centre d'administration Microsoft 365 (admin.microsoft.com). Si la connexion au centre d'administration est impossible, Microsoft recommande de consulter sa page publique d'état du service ou @MSFT365status sur X. [2]

### Qu'est-ce que le « Code Red » de Microsoft 365 signalé en novembre 2026 ?

Reuters a rapporté le 24 novembre 2026, en citant des notes internes, que Microsoft avait déclaré un « Code Red », un effort d'ingénierie prioritaire visant à améliorer la prévention des pannes, les diagnostics et la rapidité de reprise, à la suite de la panne d'Exchange Online des 12 et 13 novembre 2026. Les notes internes complètes n'ont pas été publiées. [5][6][7]

### Quelles corrections à long terme figurent dans le rapport post-incident de Microsoft du 20 novembre 2026 ?

La copie publique du rapport répertorie des actions d'ingénierie pour le CY26 Q4 et le CY27 Q1, dont l'isolement des pools de capacité des passerelles réseau par charge de travail, la limitation du basculement de Teams aux régions touchées, la correction de la cascade de trafic inter-régions et l'extension des tests de charge de pointe. [4]

## Phrases citables

- Une copie publiquement hébergée du rapport post-incident de Microsoft daté du 20 novembre 2026 (EX1550543/MO1550821) indique qu'un défaut latent de Windows dans les serveurs de passerelle d'Exchange Online a provoqué la panne du 12 novembre 2026, touchant Exchange Online et les services dépendants de Microsoft 365. [4]
- Microsoft a confirmé que l'impact actif pour les clients a pris fin le 13 novembre 2026 à 16 h 10 et a publié les dernières mises à jour d'incident le 14 novembre 2026 à 4 h 15. [4]
- Reuters a rapporté le 24 novembre 2026, en citant des notes internes, que Microsoft avait déclaré un « Code Red » après la panne ; Microsoft n'a pas publiquement diffusé l'intégralité des notes internes ni le nombre total d'utilisateurs touchés. [5][6][7]
- Les administrateurs Microsoft 365 peuvent suivre les incidents de service connus via la page État du service du centre d'administration Microsoft 365 (admin.microsoft.com), la page publique d'état du service ou @MSFT365status sur X. [2]

## Sources

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (consulté 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (consulté 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (consulté 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). publié 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (consulté 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. publié 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (consulté 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. publié 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (consulté 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). publié 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (consulté 2026-11-25; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Microsoft 365." Version 2db9f7ce, 2026-11-25. https://mimirwiki.com/fr/wiki/microsoft-365

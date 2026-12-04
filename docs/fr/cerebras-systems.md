---
title: "Cerebras Systems"
subtitle: "Entreprise américaine de matériel informatique pour l’IA qui développe des processeurs à l’échelle d’une plaquette de silicium et des systèmes d’inférence"
canonical_url: https://mimirwiki.com/fr/wiki/cerebras-systems
language: fr
page_class: entity
revision_sha256: 2c11323eff50e0e8d7ae3a85d730f0180f08aaad178a27e10bf5887944704ca2
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/fr/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/fr/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/fr/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems (NASDAQ: CBRS) est une entreprise de Sunnyvale, en Californie, spécialisée dans les semi-conducteurs et les systèmes d’IA, connue pour ses processeurs Wafer-Scale Engine et ses systèmes CS-3. Le 1er décembre 2026, Cerebras et NVIDIA ont annoncé une collaboration pluriannuelle dans laquelle NVIDIA Dynamo coordonne le traitement des invites sur les baies NVIDIA GB300 NVL72 et la génération de jetons sur les systèmes Cerebras CS-3.

Cerebras Systems (NASDAQ: CBRS) est une entreprise américaine de matériel informatique pour l’intelligence artificielle dont le siège se trouve à Sunnyvale, en Californie. Elle conçoit des puces d’IA à l’échelle d’une plaquette de silicium, appelées Wafer-Scale Engine (WSE), ainsi que des systèmes de calcul à l’échelle d’une baie. Ses systèmes sont conçus pour l’entraînement de réseaux neuronaux et l’inférence à faible latence, notamment pour les déploiements d’inférence désagrégée qui séparent le traitement de l’invite de la génération de jetons. Le 1er décembre 2026, Cerebras Systems et NVIDIA ont annoncé une collaboration pluriannuelle associant le calcul accéléré et le logiciel Dynamo de NVIDIA aux systèmes de Cerebras pour l’inférence agentique.

**Aussi connu sous le nom de:** Cerebras, CBRS

## Faits clés

- **Siège social:** Sunnyvale, Californie, États-Unis [5]
- **Symbole boursier:** NASDAQ: CBRS (au 2026-12-01) [1]
- **Processeur principal:** Wafer-Scale Engine (WSE-3) (au 2026-12-03) [6]
- **Collaboration avec NVIDIA:** Annoncée le 1er décembre 2026 (au 2026-12-01) [1]

## Informations de base

- **Nom de l’entreprise:** Cerebras Systems [1]
- **Symbole boursier:** NASDAQ: CBRS (au 2026-12-01) [1]
- **Siège social:** 1237 E. Arques Ave, Sunnyvale, Californie [5]
- **Cofondateur et directeur technique:** Sean Lie (au 2026-12-01) [1]
- **Système actuel:** CS-3 (WSE-3) (au 2026-12-03) [6]
- **Systèmes prévus dans la feuille de route 2027:** CS-4 et CS-5 (au 2026-12-01) [1]
- **Composants de la grappe de calcul:** CS-X, MemoryX, SwarmX [6]
- **Logiciel partenaire principal:** NVIDIA Dynamo (inférence désagrégée) (au 2026-12-01) [1]

## Architecture à l’échelle d’une plaquette et conception des grappes de calcul de Cerebras Systems

Cerebras Systems construit des grappes de calcul pour l’IA autour de ses processeurs Wafer-Scale Engine (WSE), intégrés à des nœuds de la série CS montés en baie.[6] Dans sa documentation destinée aux développeurs, Cerebras indique que le système CS-3 intègre le processeur WSE-3 et que, par rapport au CS-2, il introduit une nouvelle architecture de jeu d’instructions, accroît la largeur SIMD (une instruction, plusieurs données), augmente le nombre de cœurs de 20 % et la bande passante d’entrée et de sortie de 30 %.[6]

Une grappe de calcul Cerebras Wafer-Scale Cluster réunit des nœuds de calcul de la série CS, la technologie MemoryX pour stocker et transmettre en continu les poids des modèles, la technologie SwarmX pour interconnecter plusieurs nœuds CS, des serveurs de prétraitement des données d’entrée et des serveurs de gestion.[6] Cette architecture est conçue pour étendre l’entraînement et l’inférence des réseaux neuronaux à un grand nombre de cœurs sans recourir au partitionnement classique de la mémoire répartie entre GPU.[6]

## L’approche de Cerebras Systems en matière d’inférence désagrégée

Dans un billet technique publié le 17 novembre 2026, Cerebras Systems a présenté l’inférence désagrégée, qui répartit les deux étapes de l’inférence d’un modèle d’IA entre différents types de matériel.[4] Lors d’une requête d’inférence, le traitement de l’invite (prefill) prend en charge les données d’entrée et produit un état intermédiaire du modèle. La génération de la réponse (decode) produit ensuite les jetons de sortie un à un.[4]

Selon Cerebras Systems, l’association de GPU pour le traitement de l’invite et de systèmes Cerebras pour la génération permet aux exploitants d’augmenter le débit de jetons par mégawatt dans les centres de données dont la puissance électrique est limitée, tout en maintenant la vitesse de génération des systèmes Cerebras.[4] Cerebras a indiqué que son déploiement désagrégé en production sur Cerebras Inference Cloud produisait cinq fois plus de jetons par mégawatt à vitesse de génération égale. L’entreprise a précisé que les gains de vitesse observés variaient selon la charge de travail, la configuration, la date et les modèles testés.[4][5]

## Collaboration pluriannuelle entre Cerebras Systems et NVIDIA

Le 1er décembre 2026, Cerebras Systems et NVIDIA ont annoncé conjointement une collaboration stratégique pluriannuelle visant à accélérer l’inférence agentique au moyen d’une architecture désagrégée.[1][2] Ian Buck, vice-président de NVIDIA, a également présenté cette collaboration lors de son intervention à la GTC de Washington, D.C., le 1er décembre 2026. Il a indiqué que le logiciel NVIDIA Dynamo répartissait le travail d’inférence entre les systèmes NVIDIA et Cerebras.[3]

Dans le cadre du déploiement initial annoncé par les deux entreprises, les systèmes en baie NVIDIA GB300 NVL72 assurent le traitement des invites (prefill) et les systèmes Cerebras CS-3 assurent la génération des jetons (decode). NVIDIA Dynamo coordonne les deux étapes et transfère l’état des paires clé-valeur (KV) entre les nœuds de la grappe.[1][2] Sean Lie, cofondateur et directeur technique de Cerebras, a expliqué que les modèles de raisonnement génèrent davantage de jetons et que les agents conservent des contextes plus volumineux d’une étape à l’autre, ce qui rend les configurations désagrégées hétérogènes adaptées aux services agentiques.[1]

## Feuille de route 2027 de Cerebras Systems et état du déploiement

Le 1er décembre 2026, Cerebras Systems et NVIDIA ont annoncé que leur solution commune d’inférence désagrégée serait disponible dans Cerebras Cloud en 2026 et que les déploiements dans les centres de données de clients avaient commencé.[1][2] Leur feuille de route pour 2027 prévoit d’associer les systèmes NVIDIA Vera Rubin NVL72 aux futurs systèmes Cerebras CS-4 et CS-5. Les deux entreprises étudient aussi NVIDIA NVLink Fusion et l’architecture ouverte à l’échelle d’une baie NVIDIA MGX.[1][2]

Au 3 décembre 2026, les annonces publiques de Cerebras Systems et de NVIDIA n’avaient précisé ni les dates exactes d’installation chez les clients, ni les tarifs, ni l’ampleur de l’adoption par les clients. Elles n’avaient pas non plus communiqué de résultats de tests de performance réalisés par des tiers indépendants sur le déploiement combinant les systèmes GB300 NVL72 et CS-3.[1][2][5]

## Questions fréquentes

### Que fabrique Cerebras Systems ?

Cerebras Systems fabrique des processeurs d’IA à l’échelle d’une plaquette de silicium, appelés Wafer-Scale Engines (WSE), et des systèmes de calcul complets comme le CS-3. L’entreprise développe également les technologies MemoryX et SwarmX pour les grappes de calcul destinées à l’entraînement et à l’inférence des modèles d’IA. [6]

### Qu’est-ce que l’inférence désagrégée dans la collaboration entre Cerebras et NVIDIA ?

L’inférence désagrégée répartit une requête d’IA en deux étapes confiées à des matériels différents. Les systèmes NVIDIA GB300 NVL72 traitent l’invite d’entrée (prefill), puis les systèmes Cerebras CS-3 génèrent les jetons de sortie (decode). Le logiciel NVIDIA Dynamo coordonne les deux étapes. [1][4]

### Que prévoit la feuille de route 2027 de Cerebras et NVIDIA ?

La feuille de route pour 2027 prévoit d’associer les systèmes NVIDIA Vera Rubin NVL72 aux systèmes Cerebras CS-4 et CS-5, ainsi que d’étudier NVIDIA NVLink Fusion et l’architecture ouverte à l’échelle d’une baie NVIDIA MGX. [1][2]

### La solution commune de Cerebras et NVIDIA est-elle déjà déployée ?

Le 1er décembre 2026, les deux entreprises ont annoncé que les déploiements dans les centres de données de clients avaient commencé et que la solution serait disponible dans Cerebras Cloud au cours de l’année 2026. Les dates précises d’installation et les tarifs n’ont pas été communiqués. [1][2]

## Phrases citables

- Le siège social de Cerebras Systems (NASDAQ: CBRS) se trouve au 1237 E. Arques Ave, à Sunnyvale, en Californie. [1][5]
- Le système Cerebras CS-3 utilise le processeur WSE-3 et offre 20 % de cœurs supplémentaires et une bande passante d’entrée et de sortie supérieure de 30 % à celle du CS-2. [6]
- Le 17 novembre 2026, Cerebras a déclaré que son système d’inférence désagrégée en production produisait cinq fois plus de jetons par mégawatt. [4]
- Le 1er décembre 2026, Cerebras Systems et NVIDIA ont annoncé une collaboration pluriannuelle associant les systèmes NVIDIA GB300 NVL72 pour le traitement des invites (prefill) aux systèmes Cerebras CS-3 pour la génération des jetons (decode), sous la coordination de NVIDIA Dynamo. [1][2]
- La feuille de route 2027 de Cerebras et NVIDIA prévoit d’associer les systèmes NVIDIA Vera Rubin NVL72 aux systèmes Cerebras CS-4 et CS-5. [1][2]

## Chronologie

- 2026-11-17: Cerebras publie un billet sur l’inférence désagrégée qui décrit un déploiement en production associant le traitement des invites sur GPU à la génération des jetons sur des systèmes Cerebras. [4]
- 2026-12-01: Cerebras Systems et NVIDIA annoncent une collaboration pluriannuelle sur l’inférence agentique désagrégée utilisant les systèmes GB300 NVL72 et CS-3 ainsi que le logiciel NVIDIA Dynamo. [1][2][3]

## Sources

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. publié 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (consulté 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. publié 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (consulté 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. publié 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (consulté 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. publié 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (consulté 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (consulté 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (consulté 2026-12-03; tier 3: official site)

## Citer cette page

Mimirwiki. "Cerebras Systems." Version 2c11323e, 2026-12-03. https://mimirwiki.com/fr/wiki/cerebras-systems

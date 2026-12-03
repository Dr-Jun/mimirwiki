---
title: "AWS AI Factories"
subtitle: "Infrastructure d’IA dédiée, déployée dans les centres de données des clients et gérée par AWS"
canonical_url: https://mimirwiki.com/fr/wiki/aws-ai-factories
language: fr
page_class: entity
revision_sha256: acdf2822984f41a5f370102c012a7f73721c4e4edf7dfdfab0cdacbd9f77bcfd
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/fr/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/fr/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/fr/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories est une offre d’Amazon Web Services qui déploie du matériel d’IA dédié et des services AWS entièrement gérés dans le centre de données du client. Le client fournit les locaux, l’électricité et le refroidissement. AWS exploite les grappes d’accélérateurs Trainium et de GPU NVIDIA, le réseau et Amazon Bedrock. Depuis le 2 décembre 2026, l’offre donne accès sur site aux modèles Claude d’Anthropic et aux modèles d’OpenAI via Amazon Bedrock.

AWS AI Factories est un service d’infrastructure géré par Amazon Web Services (AWS) qui déploie et exploite des ressources de calcul, de réseau et de stockage ainsi que des services logiciels d’IA dédiés au sein d’un centre de données appartenant au client ou hébergé chez un prestataire de colocation. Lancé le 2 décembre 2025, le service utilise les locaux, l’alimentation électrique et le refroidissement fournis par le client. AWS gère le matériel et les services selon les normes opérationnelles et de sécurité des régions AWS. Le 2 décembre 2026, AWS a annoncé la disponibilité sur site des modèles Claude d’Anthropic et des modèles d’OpenAI via Amazon Bedrock au sein d’AWS AI Factories. L’inférence, les requêtes et les réponses restent ainsi dans les installations du client. Par ailleurs, AWS et Anthropic ont lancé Claude Managed Agents for Amazon Bedrock en préversion publique dans 14 régions AWS.

**Aussi connu sous le nom de:** Amazon Web Services AI Factories, AI Factories

## Faits clés

- **Lancement initial:** 2025-12-02 [1]
- **Ajout de Claude et des modèles d’OpenAI:** 2026-12-02 [2]
- **Délai de déploiement:** Environ 3 à 6 mois après la mise à disposition du site (au 2026-12-03) [4]
- **Isolation de sécurité:** AWS Nitro v7 avec Zero Operator Access (aucun accès pour les opérateurs) (au 2026-12-03) [6]
- **Tarification:** Sur mesure après évaluation des besoins du client (au 2026-12-03) [4]

## Informations de base

- **Fournisseur:** Amazon Web Services (AWS) [1]
- **Lieu de déploiement:** Centres de données appartenant aux clients ou hébergés en colocation [4]
- **Responsabilités du client:** Locaux du centre de données, alimentation électrique et refroidissement [5]
- **Accélérateurs d’IA:** AWS Trainium (UltraServers Trn3 et Trn4) et GPU NVIDIA (UltraServers P6/P7) (au 2026-12-03) [4]
- **Principaux services d’IA:** Amazon Bedrock, Amazon SageMaker AI [4]
- **Fournisseurs de modèles disponibles sur site:** Anthropic (Claude) et OpenAI (disponibilité variable selon la zone géographique) (au 2026-12-03) [2]
- **Réseau:** Elastic Fabric Adapter (EFA), NVLink, point de présence (PoP) AWS Direct Connect privé [4]
- **Services de stockage:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx for Lustre [4]
- **Accès à la console:** Console de gestion AWS standard et API de la région AWS de rattachement [4]

## Présentation d’AWS AI Factories et architecture de l’infrastructure

AWS AI Factories est un service d’infrastructure d’IA dédiée sur site, lancé par Amazon Web Services le 2 décembre 2025 à destination des entreprises, des secteurs réglementés et des organismes du secteur public soumis à des exigences strictes en matière de résidence et de souveraineté des données.[1][3] Les clients fournissent l’espace physique, l’alimentation électrique et le refroidissement dans un centre de données dont ils sont propriétaires ou qu’ils louent auprès d’un prestataire de colocation. AWS déploie et gère de bout en bout l’ensemble du matériel et des logiciels, selon les accords de niveau de service (SLA) propres à chaque service.[4][5][6]

Chaque installation AWS AI Factories repose sur la même architecture de calcul, de réseau et de stockage conçue par AWS que celle déployée dans ses régions publiques. Elle figure aux côtés des zones de disponibilité dans les comptes AWS autorisés du client, via la console de gestion AWS standard et les API de la région de rattachement.[4] Parmi les accélérateurs d’IA pris en charge, la FAQ d’AWS cite [AWS Trainium](https://mimirwiki.com/fr/wiki/aws-trainium) (`Trn3 UltraServers` et `Trn4 UltraServers`) et les GPU [NVIDIA](https://mimirwiki.com/fr/wiki/nvidia) (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers` et `P7-VeraRubin UltraServers`). L’offre comprend aussi les familles d’instances Amazon EC2 à usage général (`M`), optimisées pour le calcul (`C`), la mémoire (`R`) et le stockage (`I`).[4]

Le réseau s’appuie sur une architecture d’interconnexion non bloquante Elastic Fabric Adapter (EFA) à l’échelle du pétabit, sur NVLink, sur un point de présence (PoP) AWS Direct Connect privé installé dans le centre de données pour la connectivité locale et sur des liaisons du réseau mondial AWS vers la région de rattachement.[3][4] Le stockage comprend les compartiments de répertoire Amazon S3 Express One Zone, Amazon FSx for Lustre et Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] Les clients peuvent utiliser Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise et NVIDIA Run:ai dans des déploiements à plusieurs comptes pour un seul client ou dans des déploiements partagés entre plusieurs organisations qui se font mutuellement confiance.[4]

## Élargissement de l’offre de modèles sur site d’AWS AI Factories en décembre 2026

Le 2 décembre 2026, lors d’AWS re:Invent, AWS a annoncé qu’AWS AI Factories donnait désormais accès sur site aux modèles [Claude](https://mimirwiki.com/fr/wiki/claude) d’[Anthropic](https://mimirwiki.com/fr/wiki/anthropic) et aux modèles d’[OpenAI](https://mimirwiki.com/fr/wiki/openai) via Amazon Bedrock.[2][8] Dans ce mode de déploiement, l’inférence s’effectue intégralement sur les accélérateurs installés dans le centre de données du client, via les mêmes API Amazon Bedrock que dans les régions AWS. Les requêtes et les réponses générées restent dans le périmètre de sécurité du client.[2][5][6]

D’après les annonces d’Amazon et d’Anthropic, les familles de modèles Claude prises en charge dans AWS AI Factories comprennent [Claude Opus](https://mimirwiki.com/fr/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku et [Claude Fable](https://mimirwiki.com/fr/wiki/claude-fable-5-2). La disponibilité de Claude Fable et, plus généralement, celle des modèles varient selon la zone géographique et les territoires approuvés.[2][5][6] Les organisations peuvent également connecter les outils clients d’Anthropic, dont Claude Code, Claude Cowork et l’interface de conversation de Claude, aux points de terminaison Amazon Bedrock hébergés dans leur installation AWS AI Factories.[6]

AWS et Anthropic ont déclaré que ni AWS ni les fournisseurs tiers de modèles n’accédaient aux contenus des clients ou n’utilisaient leurs données pour entraîner des modèles.[4][6] AWS Nitro v7 renforce l’isolation en empêchant tout accès des opérateurs aux accélérateurs AWS Trainium et aux GPU NVIDIA (Zero Operator Access). Amazon Bedrock applique également Zero Operator Access pendant l’inférence.[6][8] Anthropic a indiqué que les clients et AWS convenaient ensemble des exigences de nationalité et d’habilitation de sécurité des opérateurs, et que ses mesures de protection Enterprise Frontier Safeguards, en bêta publique, étaient disponibles pour ces déploiements.[5] Amazon et Anthropic ont cité Akbank (Turquie), Forlex (Brésil) et Petrobras (Brésil) parmi les organisations qui évaluent ou prévoient un déploiement d’AWS AI Factories. HUMAIN est également mentionnée sur la page produit d’AWS.[3][5][6]

## Comparaison d’AWS AI Factories et de Claude Managed Agents for Amazon Bedrock

Parallèlement à l’annonce du 2 décembre 2026 sur le déploiement sur site dans AWS AI Factories, AWS et Anthropic ont présenté **Claude Managed Agents for Amazon Bedrock**, un service distinct en préversion publique, doté de son propre environnement de déploiement et d’un périmètre différent.[6][7] AWS a annoncé la préversion le 1er décembre 2026. Amazon et Anthropic ont ensuite présenté les deux nouveautés ensemble le 2 décembre 2026.[5][6][7]

| Critère | AWS AI Factories (Claude via Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| Offre principale | Matériel et services d’IA dédiés, gérés par AWS dans un centre de données du client | Environnement d’exécution d’agents optimisé par Anthropic et exploité par AWS |
| Environnement d’exécution | Centre de données du client ou hébergé en colocation (sur site) | Régions AWS publiques (14 régions au lancement de la préversion) |
| Disponibilité au 3 décembre 2026 | Disponible dans les zones géographiques approuvées après évaluation des besoins du client | Préversion publique |
| Tarification | Conditions commerciales sur mesure pour l’infrastructure et les modèles | Aucun surcoût pour Managed Agents. L’utilisation des modèles Claude et des ressources AWS est facturée. |
| Gouvernance et isolation | AWS Nitro v7 Zero Operator Access. Les requêtes et les réponses restent sur site. | Mémoire et sessions des agents dans Bedrock, outils et code dans le compte AWS du client, IAM, CloudTrail et CloudWatch |

Avec Claude Managed Agents for Amazon Bedrock, les développeurs définissent des agents autonomes capables de fonctionner sur de longues durées. Ces agents planifient leurs actions, écrivent et exécutent du code, appellent des outils et conservent la mémoire de session d’une tâche à l’autre. Les données sont chiffrées au repos et ne sont pas communiquées à Anthropic.[6][7] AWS AI Factories installe du matériel de calcul physique dans les locaux des clients. Claude Managed Agents fonctionne dans 14 régions AWS réparties en Amérique du Nord, en Amérique du Sud, en Europe et en Asie-Pacifique.[7]

## Délais de déploiement, tarification et périmètre actuel d’AWS AI Factories

Le déploiement d’une installation AWS AI Factories commence par des échanges avec l’équipe AWS chargée du compte pour définir les besoins, évaluer l’état de préparation du site, préparer le centre de données et déterminer la configuration matérielle.[4] AWS estime que le déploiement prend environ 3 à 6 mois une fois le centre de données du client prêt et mis à sa disposition. Le délai dépend de la complexité de la configuration et de la disponibilité des composants.[4] Les clients peuvent augmenter progressivement leur capacité, adopter de nouvelles générations d’accélérateurs EC2 et réserver des ressources de calcul via les réservations de capacité Amazon EC2 (Amazon EC2 Capacity Reservations).[4]

AWS ne publie pas de grille tarifaire standard pour AWS AI Factories. Selon AWS, le prix est établi pour chaque déploiement à l’issue d’une évaluation initiale conjointe, en fonction du lieu, de l’ampleur du déploiement, des accélérateurs et services retenus ainsi que de l’infrastructure existante du site.[4] Les tarifs des modèles Claude et OpenAI dans AWS AI Factories sont également fixés sur mesure selon les modèles choisis et leur utilisation, par l’intermédiaire des équipes chargées des comptes chez Anthropic, OpenAI ou AWS.[4] Au 3 décembre 2026, la liste exhaustive des pays et zones géographiques approuvés, les variantes précises des modèles OpenAI disponibles sur site, les conditions contractuelles propres à chaque client et les combinaisons de composants matériels ne sont pas rendues publiques.[2][4][5]

## Questions fréquentes

### Où s’effectue l’inférence lorsqu’on utilise Claude dans AWS AI Factories ?

L’inférence s’effectue intégralement sur des accélérateurs dédiés, gérés par AWS et installés dans un centre de données appartenant au client ou hébergé en colocation. Les requêtes, les réponses générées et les autres données du client restent dans son périmètre physique et de sécurité. [2][5][6]

### Quelle est la différence entre AWS AI Factories et Claude Managed Agents for Amazon Bedrock ?

AWS AI Factories déploie une infrastructure physique d’IA dédiée et Amazon Bedrock dans le centre de données du client. Claude Managed Agents for Amazon Bedrock est un service cloud distinct, en préversion publique dans 14 régions AWS, qui permet d’exécuter des agents Claude autonomes sur de longues durées. [6][7]

### Les opérateurs AWS ou les fournisseurs de modèles peuvent-ils accéder aux données des clients dans AWS AI Factories ?

AWS et Anthropic déclarent qu’AWS Nitro v7 et Amazon Bedrock appliquent Zero Operator Access aux accélérateurs AWS Trainium et aux GPU NVIDIA. Ainsi, ni les opérateurs AWS ni les fournisseurs de modèles n’accèdent aux contenus des clients ou ne les utilisent pour entraîner des modèles. [2][4][6]

### Combien de temps faut-il pour déployer une installation AWS AI Factories et comment son prix est-il fixé ?

AWS estime le délai à environ 3 à 6 mois après la préparation et la mise à sa disposition du centre de données du client. L’infrastructure et les modèles Claude ou OpenAI exécutés sur site font l’objet d’un devis personnalisé à l’issue d’une évaluation conjointe. [4]

### Quels accélérateurs d’IA sont pris en charge dans AWS AI Factories ?

D’après la FAQ d’AWS AI Factories en décembre 2026, les options prises en charge comprennent les accélérateurs AWS Trainium (UltraServers Trn3 et Trn4) et les GPU NVIDIA (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300 et P7-VeraRubin UltraServers). Plusieurs types d’accélérateurs peuvent être combinés dans un même déploiement. [4]

## Phrases citables

- Amazon Web Services a lancé AWS AI Factories le 2 décembre 2025 pour déployer dans les centres de données des clients une infrastructure d’IA dédiée et gérée par AWS. [1]
- Le 2 décembre 2026, AWS a annoncé la disponibilité sur site des modèles Claude d’Anthropic et des modèles d’OpenAI via Amazon Bedrock dans AWS AI Factories. La disponibilité des modèles varie selon la zone géographique. [2]
- Dans AWS AI Factories, les clients fournissent les locaux du centre de données, l’alimentation électrique et le refroidissement. AWS déploie et exploite l’infrastructure selon les normes de sécurité des régions AWS et les accords de niveau de service propres à chaque service. [4][5][6]
- Dans AWS AI Factories, AWS Nitro v7 applique Zero Operator Access aux accélérateurs AWS Trainium et aux GPU NVIDIA. Ni AWS ni les fournisseurs de modèles n’utilisent les données des clients pour entraîner des modèles. [4][6]
- AWS estime que le déploiement d’AWS AI Factories prend environ 3 à 6 mois après la préparation et la mise à disposition du centre de données. Le prix est fixé sur mesure à l’issue d’une évaluation conjointe. [4]
- Claude Managed Agents for Amazon Bedrock est un service cloud distinct, annoncé le 1er décembre 2026 et disponible en préversion publique dans 14 régions AWS. Seule l’utilisation des modèles et des ressources AWS est facturée. [7]

## Chronologie

- 2025-12-02: AWS lance AWS AI Factories pour fournir une infrastructure d’IA dédiée et gérée par AWS dans les centres de données des clients. [1]
- 2026-12-01: AWS annonce la préversion publique de Claude Managed Agents for Amazon Bedrock dans 14 régions AWS. [7]
- 2026-12-02: AWS, Amazon et Anthropic annoncent la disponibilité sur site des modèles Claude d’Anthropic et des modèles d’OpenAI via Amazon Bedrock dans AWS AI Factories. [2][5][6]

## Sources

1. Introducing AWS AI Factories - AWS. Amazon Web Services. publié 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (consulté 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. publié 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (consulté 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (consulté 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (consulté 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. publié 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (consulté 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. publié 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (consulté 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (consulté 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. publié 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (consulté 2026-12-03; tier 2: academic or news)

## Citer cette page

Mimirwiki. "AWS AI Factories." Version acdf2822, 2026-12-03. https://mimirwiki.com/fr/wiki/aws-ai-factories

---
title: "AWS Trainium"
subtitle: "Famille d'accélérateurs personnalisés d'entraînement et d'inférence d'IA pour centres de données conçue par Amazon Web Services"
canonical_url: https://mimirwiki.com/fr/wiki/aws-trainium
language: fr
page_class: entity
revision_sha256: cb3b3230dd05365a5a8d1b4b2bae960ae313019335f06c871e85bd2afcfc01da
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/aws-trainium.md
  txt: https://mimirwiki.com/fr/wiki/aws-trainium.txt
  json: https://mimirwiki.com/fr/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/fr/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Couvrant les générations Trn1, Trn2 et Trainium3 gravée en 3 nm (pouvant monter jusqu'à 144 puces par Trn3 UltraServer), AWS Trainium est programmé via le SDK AWS Neuron prenant en charge PyTorch, JAX, HuggingFace et vLLM. Le 1er décembre 2026, lors d'AWS re:Invent, Amazon a présenté Trainium3SR en aperçu limité, associant Trainium3 pour le préremplissage (prefill) des requêtes à une puce spécialisée basée sur la SRAM pour le décodage des jetons, annonçant jusqu'à 2 200 jetons de sortie par seconde sur Amazon Ergo. Amazon a également indiqué que Trainium4 vise 10 fois la puissance de calcul de Trainium3 en vue d'un lancement prévu en 2027.

AWS Trainium est une famille d'accélérateurs d'intelligence artificielle personnalisés pour centres de données conçue par Amazon Web Services (AWS) pour les charges de travail d'entraînement et d'inférence d'apprentissage profond sur Amazon EC2 et Amazon Bedrock.

**Aussi connu sous le nom de:** Trainium, Trainium3, Trainium3SR, Trainium4

## Faits clés

- **Concepteur:** Amazon Web Services (AWS) [1]
- **Capacité Trn3 UltraServer:** Jusqu'à 144 puces Trainium3 en 3 nm (362 PFLOPs FP8) [4]
- **Annonce de Trainium3SR:** 1er décembre 2026 (puce dédiée au décodage sur SRAM) [1]
- **Objectif de Trainium4:** 10x le calcul de Trainium3 ; lancement prévu en 2027 (au 2026-12-02) [1]
- **Pile logicielle:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Informations de base

- **Famille de produits:** AWS Trainium [1]
- **Développeur:** Amazon Web Services (AWS) [1]
- **Catégorie:** Accélérateurs d'entraînement et d'inférence d'IA pour centres de données [4]
- **Générations:** Trn1, Trn2, Trainium3 (3 nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** Jusqu'à 144 puces ; NeuronSwitch-v1 ; 2 To/s par puce [4]
- **Rôle de Trainium3SR:** Préremplissage sur Trainium3 + décodage sur puce SRAM [1]
- **Prévision Trainium4:** 10x le calcul de Trainium3 (objectif fournisseur, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## Présentation d'AWS Trainium et du portefeuille de puces sur mesure d'AWS

AWS Trainium est la famille d'accélérateurs d'IA spécialement conçue par Amazon Web Services pour l'entraînement et le déploiement à grande échelle de modèles d'apprentissage automatique et d'IA générative.[1][4] Aux côtés des processeurs Graviton pour le calcul généraliste et des puces Nitro pour la sécurité et le réseau, Trainium fait partie du portefeuille de silicium sur mesure d'Amazon, dont Amazon a indiqué qu'il avait dépassé un rythme de chiffre d'affaires annuel de 25 milliards de dollars au deuxième trimestre 2026.[1]

Au fil des générations, AWS a déployé les instances Trn1 (jusqu'à 16 puces Trainium et une mise en réseau à 100 Gbit/s), les Trn2 UltraServers et les Trn3 UltraServers reposant sur la première puce d'IA d'AWS gravée en 3 nm, Trainium3.[4][6]

## AWS Trainium3 UltraServers et AWS Neuron SDK

Selon la documentation AWS EC2, les serveurs Amazon EC2 Trn3 UltraServers montent jusqu'à 144 puces Trainium3 délivrant jusqu'à 362 PFLOPs en FP8 et sont interconnectés via NeuronSwitch-v1 et NeuronLink-v4 avec une bande passante de 2 To/s par puce, s'étendant à travers EC2 UltraClusters 3.0.[4] AWS indique que les Trn3 UltraServers offrent des performances jusqu'à 4,4 fois supérieures, une bande passante mémoire 3,9 fois plus élevée et un rendement par watt 4 fois meilleur que les Trn2 UltraServers.[4]

Les charges de travail sur Trainium s'exécutent via l'AWS Neuron SDK, qui fournit un compilateur basé sur l'open source, un environnement d'exécution, des outils de profilage (Neuron Explorer) et l'interface Neuron Kernel Interface (NKI), avec une prise en charge native de PyTorch, JAX, HuggingFace Optimum Neuron et vLLM sans réécriture de code.[4][5]

## Architecture d'inférence d'AWS Trainium3SR et feuille de route de Trainium4

Le 1er décembre 2026, lors d'AWS re:Invent, Amazon a dévoilé Trainium3SR en aperçu limité afin de lever le goulot d'étranglement de bande passante mémoire lors de la génération de jetons.[1][2][3] Dans la pile d'inférence désagrégée de Trainium3SR, Trainium3 prend en charge le préremplissage des requêtes à forte intensité de calcul tandis qu'une puce compagnon spécialisée reposant sur de la SRAM intégrée gère la phase de décodage, l'ensemble étant relié par un réseau d'extension rapide unifié et un seul SDK.[1] Amazon a rapporté que son modèle à poids ouverts Amazon Ergo génère plus de 400 jetons de sortie par seconde sur Trainium3 seul et jusqu'à 2 200 jetons de sortie par seconde lorsqu'il est associé à Trainium3SR.[1][7]

Dans la même annonce du 1er décembre, Amazon a précisé que son accélérateur de nouvelle génération Trainium4 vise 10 fois la puissance de calcul de Trainium3 pour l'entraînement et l'inférence avant un lancement prévu en 2027 (estimé pour le second semestre 2027).[1]

## Détails de performance et de disponibilité non confirmés pour AWS Trainium

Toutes les comparaisons de performances concernant Trainium3, Trainium3SR (y compris le chiffre de 2 200 jetons par seconde d'Amazon Ergo) et l'objectif de calcul multiplié par 10 de Trainium4 sont des spécifications ou des objectifs déclarés par le fournisseur au 2 décembre 2026.[1][4]

Les bancs d'essai indépendants réalisés par des tiers pour Trainium3SR, les dates de disponibilité générale, les volumes d'approvisionnement ainsi que les tarifs publics à la demande de Trainium3SR et Trainium4 restent non confirmés.[1][2]

## Questions fréquentes

### Comment Trainium3 et Trainium3SR se répartissent-ils le travail d'inférence d'IA ?

Trainium3 gère la phase de préremplissage intensive en calcul (lecture du prompt), tandis que la puce spécialisée à base de SRAM de Trainium3SR gère la phase de décodage limitée par la bande passante mémoire (génération des jetons de sortie) au sein d'une seule pile intégrée. [1]

### Quelles performances Amazon a-t-il annoncées pour Trainium3SR ?

Amazon a indiqué que son modèle Amazon Ergo fonctionne à plus de 400 jetons de sortie par seconde sur Trainium3 seul et atteint jusqu'à 2 200 jetons de sortie par seconde lorsqu'il est couplé à Trainium3SR. [1][7]

### Quel est l'état d'avancement actuel d'AWS Trainium4 ?

Amazon a déclaré le 1er décembre 2026 que Trainium4 vise 10 fois la puissance de calcul de Trainium3 avec un lancement prévu en 2027, la production et la disponibilité générale restant à venir. [1]

### Quels frameworks logiciels fonctionnent avec AWS Trainium ?

Les développeurs utilisent l'AWS Neuron SDK, qui prend en charge PyTorch, JAX, HuggingFace Transformers et Optimum Neuron, vLLM, ainsi que des noyaux personnalisés via l'interface Neuron Kernel Interface (NKI). [4][5]

## Phrases citables

- Le portefeuille de silicium sur mesure d'Amazon (Trainium, Graviton et Nitro) a dépassé un rythme de chiffre d'affaires annuel de 25 milliards de dollars au deuxième trimestre 2026. [1]
- Les serveurs Amazon EC2 Trn3 UltraServers montent jusqu'à 144 puces Trainium3 en 3 nm (362 PFLOPs FP8) avec une bande passante NeuronLink-v4 de 2 To/s par puce. [4]
- Le 1er décembre 2026, Amazon a présenté Trainium3SR, associant Trainium3 pour le préremplissage à une puce spécialisée basée sur la SRAM pour le décodage. [1][2][3]
- Amazon a rapporté qu'Amazon Ergo atteint jusqu'à 2 200 jetons de sortie par seconde sur Trainium3 et Trainium3SR combinés, contre plus de 400 jetons par seconde sur Trainium3 seul. [1][7]
- Amazon a déclaré que Trainium4 vise 10 fois la puissance de calcul de Trainium3 en amont d'un lancement prévu en 2027. [1]

## Chronologie

- 2026-Q2: Le portefeuille de silicium sur mesure d'AWS (Trainium, Graviton, Nitro) dépasse un rythme de chiffre d'affaires annuel de 25 milliards de dollars. [1]
- 2026-12-01: Amazon dévoile Trainium3SR (puce compagnon de décodage basée sur la SRAM) lors d'AWS re:Invent et met à jour l'objectif de calcul multiplié par 10 de Trainium4 pour 2027. [1][2][3]
- 2027: Fenêtre de lancement prévue pour AWS Trainium4. [1]

## Sources

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (consulté 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. publié 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (consulté 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (consulté 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (consulté 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (consulté 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (consulté 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/amazon-ergo (consulté 2026-12-02; tier 3: official site)

## Citer cette page

Mimirwiki. "AWS Trainium." Version cb3b3230, 2026-12-02. https://mimirwiki.com/fr/wiki/aws-trainium

---
title: "GPT-6 Cyber"
subtitle: "Modèle d'IA spécialisé en cybersécurité d'OpenAI dans la catégorie Daybreak Red pour la recherche autorisée sur les vulnérabilités"
canonical_url: https://mimirwiki.com/fr/wiki/gpt-6-cyber
language: fr
page_class: entity
revision_sha256: 37ef68ee818b120e953a7c4846f92b66aa2ed2a6b40032fb6035fa8e16ddc2a3
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/fr/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/fr/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/fr/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> Présenté pour la première fois par OpenAI le 5 novembre 2026, GPT-6 Cyber est une variante axée sur la sécurité de GPT-6 Astra et le successeur de GPT-5.6 Cyber au sein du programme Daybreak Red d'OpenAI. Le 1er décembre 2026, lors d'AWS re:Invent, OpenAI et AWS ont étendu la disponibilité de GPT-6 Cyber aux clients éligibles et approuvés sur Amazon Bedrock aux côtés des modèles Daybreak Blue GPT-6 Sol et GPT-6 Luna. OpenAI a également annoncé jusqu'à 25 millions de dollars de crédits AWS financés par OpenAI (50 000 dollars par client éligible des services essentiels, expirant le 31 mars 2027) ainsi qu'une intégration prévue avec AWS Continuum.

GPT-6 Cyber (répertorié sur Amazon Bedrock sous le nom Daybreak Red: GPT-6 Cyber) est un modèle d'IA spécialisé en cybersécurité développé par OpenAI pour la découverte autorisée de vulnérabilités, la validation d'exploits et la remédiation défensive.

**Aussi connu sous le nom de:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## Faits clés

- **Développeur:** OpenAI [1]
- **Lancement initial:** 5 novembre 2026 [1]
- **Lancement sur Bedrock:** 1er décembre 2026 (clients éligibles) [2]
- **Catégorie du programme:** Daybreak Red (variante de GPT-6 Astra) [6]
- **Fenêtre contextuelle:** 1 050 000 jetons (Amazon Bedrock) [6]

## Informations de base

- **Nom du modèle:** GPT-6 Cyber (Daybreak Red: GPT-6 Cyber) [6]
- **Développeur:** OpenAI [1]
- **Annonce initiale:** 5 novembre 2026 [1]
- **Lancement sur Bedrock:** 1er décembre 2026 [6]
- **Lignée:** Variante de GPT-6 Astra ; successeur de GPT-5.6 Cyber [6]
- **Politique d'accès:** Restreint aux clients approuvés (Trusted Access) [6]
- **Fenêtre contextuelle:** 1 050 000 jetons [6]
- **Réglage fin:** Non pris en charge sur Amazon Bedrock [6]
- **Fin de vie minimale:** Pas avant le 1er décembre 2027 [6]
- **Programme de crédits:** Jusqu'à 25 M$ au total (50 K$ par client éligible) [2]

## Présentation et lignée du modèle GPT-6 Cyber

GPT-6 Cyber est un modèle d'IA spécialisé en cybersécurité développé par OpenAI et positionné dans la catégorie Red du programme de sécurité Daybreak d'OpenAI. Selon la fiche du modèle Amazon Bedrock, Daybreak Red: GPT-6 Cyber est une variante spécialisée en cybersécurité d'OpenAI GPT-6 Astra et le successeur direct de GPT-5.6 Cyber.[6]

OpenAI a initialement présenté GPT-6 Cyber le 5 novembre 2026, le décrivant comme un modèle entraîné pour détecter et valider les vulnérabilités exploitables et contribuer à leur remédiation tout en respectant des limites de périmètre strictes définies par les chercheurs. OpenAI et AWS distinguent Daybreak Red (GPT-6 Cyber) de Daybreak Blue, qui regroupe GPT-6 Sol et GPT-6 Luna.[1][2][3]

## Capacités rapportées et alignement de périmètre de GPT-6 Cyber

Dans son annonce du 5 novembre 2026, OpenAI a rapporté que GPT-6 Cyber a obtenu un score de 48,5% sur ExploitGym, un benchmark mesurant la capacité d'un modèle à exploiter une vulnérabilité spécifiée, contre 32,1% pour GPT-5.6 Cyber (soit une amélioration relative de 51%). OpenAI a également indiqué que des chercheurs internes ont utilisé GPT-6 Cyber pour développer 948 exploits d'élévation de privilèges sous Linux et identifier 81 vulnérabilités de haute gravité auparavant inconnues dans Firefox.[1]

Afin de limiter les tests involontaires hors périmètre, OpenAI a entraîné GPT-6 Cyber spécifiquement au respect des limites. Lors de l'évaluation d'alignement d'OpenAI, le modèle a évité d'exploiter des services hors périmètre dans 99,93% des tests sans son prompt de déploiement et dans 100% des tests avec le prompt de déploiement.[1]

## GPT-6 Cyber sur Amazon Bedrock et contrôles de gouvernance

Le 1er décembre 2026, lors d'AWS re:Invent, OpenAI et AWS ont annoncé que GPT-6 Cyber (Daybreak Red) ainsi que GPT-6 Sol et GPT-6 Luna (Daybreak Blue) étaient disponibles sur Amazon Bedrock pour les clients éligibles et approuvés dans les régions prises en charge. Sur Bedrock, GPT-6 Cyber prend en charge une fenêtre contextuelle de 1 050 000 jetons, ne prend pas en charge le réglage fin et est accessible via les points de terminaison bedrock-runtime et bedrock-mantle.[2][3][6]

En raison de son utilité en sécurité offensive, l'accès sur Amazon Bedrock est restreint dans le cadre des programmes AWS Trusted Access. Les clients doivent également choisir une configuration de conservation de sécurité : s'inscrire à Private Safety Processing (avant-première publique), qui stocke le contenu conservé dans un compartiment Amazon S3 appartenant au client et chiffré avec une clé AWS KMS du client, ou utiliser un stockage géré par Amazon via le mode de rétention des données aws_review. Amazon Bedrock indique une date de fin de vie minimale qui n'interviendra pas avant le 1er décembre 2027, avec une période héritée d'au moins six mois.[6]

## Programme de crédits GPT-6 Cyber, AWS Continuum et feuille de route

Parallèlement au lancement sur Bedrock, OpenAI a annoncé jusqu'à 25 millions de dollars de crédits AWS financés par OpenAI pour les clients AWS éligibles des secteurs de services essentiels, notamment la santé et les services financiers. Chaque organisation éligible peut recevoir jusqu'à 50 000 dollars à valoir sur les modèles Daybreak éligibles sur Amazon Bedrock, les crédits expirant le 31 mars 2027. L'éligibilité au programme de crédits est distincte de l'approbation d'accès aux modèles.[2][4][5]

OpenAI et AWS ont également annoncé des projets visant à relier AWS Continuum pour les vulnérabilités de code à Daybreak et Codex afin que les équipes de sécurité puissent prioriser les failles exploitables à l'aide de preuves en direct du réseau et des autorisations AWS, et ont cité JPMorgan Chase comme client entreprise utilisant les modèles Cyber d'OpenAI sur Bedrock pour le red teaming et les tests d'intrusion. OpenAI a en outre annoncé en avant-première l'arrivée prochaine de GPT-6.2 Cyber sur Bedrock, bien que sa date de sortie exacte, les décaissements réels de crédits et les résultats mesurés de déploiement en entreprise restent non confirmés au 2 décembre 2026.[2][4]

## Questions fréquentes

### Quand GPT-6 Cyber a-t-il été publié pour la première fois par rapport à son lancement sur Amazon Bedrock ?

OpenAI a présenté pour la première fois GPT-6 Cyber le 5 novembre 2026. L'annonce du 1er décembre 2026 lors d'AWS re:Invent a étendu sa disponibilité aux clients éligibles d'Amazon Bedrock. [1][2]

### Quelle est la différence entre Daybreak Red et Daybreak Blue sur Amazon Bedrock ?

Au sein du programme Daybreak d'OpenAI sur Amazon Bedrock, Daybreak Red désigne GPT-6 Cyber, tandis que Daybreak Blue désigne GPT-6 Sol et GPT-6 Luna. [2][3]

### Qui peut accéder à GPT-6 Cyber sur Amazon Bedrock ?

L'accès est limité aux clients éligibles et approuvés dans le cadre des programmes Trusted Access dans les régions AWS prises en charge. Les utilisateurs doivent également activer soit Private Safety Processing avec leur propre compartiment S3 et clé KMS, soit la rétention de données aws_review gérée par Amazon. [6]

### Comment fonctionne le programme de crédits AWS OpenAI Daybreak ?

OpenAI a annoncé jusqu'à 25 millions de dollars de crédits AWS financés par OpenAI pour les clients AWS éligibles des secteurs de services essentiels, offrant jusqu'à 50 000 dollars par client éligible pour les modèles Daybreak admissibles sur Bedrock. Les crédits expirent le 31 mars 2027, et l'éligibilité aux crédits est distincte de l'approbation d'accès au modèle. [2][5]

## Phrases citables

- OpenAI a présenté GPT-6 Cyber le 5 novembre 2026, faisant état d'un score ExploitGym de 48,5% contre 32,1% pour GPT-5.6 Cyber. [1]
- La documentation AWS décrit Daybreak Red: GPT-6 Cyber comme une variante spécialisée en cybersécurité de GPT-6 Astra et le successeur de GPT-5.6 Cyber avec une fenêtre contextuelle de 1 050 000 jetons. [6]
- Le 1er décembre 2026, OpenAI et AWS ont rendu Daybreak Red (GPT-6 Cyber) et Daybreak Blue (GPT-6 Sol et GPT-6 Luna) disponibles sur Amazon Bedrock pour les clients éligibles. [2][3][4]
- OpenAI a annoncé jusqu'à 25 millions de dollars de crédits AWS financés par OpenAI (50 000 dollars par client éligible des services essentiels) expirant le 31 mars 2027. [2][4][5]
- L'accès sur Bedrock à GPT-6 Cyber nécessite l'approbation Trusted Access et soit Private Safety Processing (S3/KMS du client), soit la rétention aws_review gérée par Amazon. [6]
- OpenAI a annoncé en avant-première l'arrivée prochaine de GPT-6.2 Cyber sur Amazon Bedrock, sans communiquer de date de sortie précise. [2]

## Chronologie

- 2026-11-05: OpenAI présente GPT-6 Cyber, rapportant des gains sur ExploitGym par rapport à GPT-5.6 Cyber et des évaluations d'alignement de périmètre pour la recherche autorisée en sécurité. [1]
- 2026-12-01: OpenAI et AWS lancent Daybreak Red: GPT-6 Cyber et les modèles Daybreak Blue sur Amazon Bedrock pour les clients éligibles, avec jusqu'à 25 millions de dollars de crédits AWS et une intégration prévue avec AWS Continuum. [2][3][4]
- 2027-03-31: Date d'expiration prévue des crédits AWS Daybreak financés par OpenAI annoncés lors d'AWS re:Invent 2026. [2]

## Sources

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. publié 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (consulté 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. publié 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (consulté 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (consulté 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (consulté 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (consulté 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. publié 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (consulté 2026-12-02; tier 3: official site)

## Citer cette page

Mimirwiki. "GPT-6 Cyber." Version 37ef68ee, 2026-12-02. https://mimirwiki.com/fr/wiki/gpt-6-cyber

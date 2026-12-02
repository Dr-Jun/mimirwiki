---
title: "Amazon Ergo"
subtitle: "Modèle de langage à mélange d'experts à poids ouverts d'Amazon Frontier Model Research pour le codage et les agents d'entreprise"
canonical_url: https://mimirwiki.com/fr/wiki/amazon-ergo
language: fr
page_class: entity
revision_sha256: 82390f9ac2feafee4825f0aa55b741e359f72b79c2b472969061cd2212178434
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/fr/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/fr/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/fr/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Annoncé le 1er décembre 2026, Amazon Ergo est le premier modèle à poids ouverts développé en interne par Amazon, avec 1 100 milliards de paramètres au total et 55 milliards de paramètres actifs par jeton. Il prend en charge une fenêtre contextuelle d'un million de jetons et jusqu'à 131 072 jetons en sortie. Les poids sont téléchargeables sur Hugging Face sous la licence Amazon Ergo Open-Weights License, et AWS propose un hébergement géré sur Amazon Bedrock à 1,00 $ par million de jetons en entrée et 3,00 $ par million de jetons en sortie (niveau Global CRIS Standard). SGLang et Miles ont publié dès le lancement une prise en charge de l'inférence et du post-entraînement dès le premier jour.

Amazon Ergo (Amazon Ergo-1.0) est un modèle de langage à mélange d'experts (MoE) à poids ouverts développé par Amazon Frontier Model Research (FMR) pour le génie logiciel et les flux de travail d'agents d'entreprise en plusieurs étapes.

**Aussi connu sous le nom de:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo

## Faits clés

- **Développeur:** Amazon Frontier Model Research (FMR) [1]
- **Date de sortie:** 1er décembre 2026 [1]
- **Architecture:** Transformeur MoE (1 100 Md total, 55 Md actifs par jeton) [2]
- **Contexte et sortie:** Contexte 1M jetons ; sortie max 128K (131 072) [3]
- **Tarifs Bedrock:** 1,00 $ entrée / 3,00 $ sortie par 1M jetons (Global CRIS) [3]

## Informations de base

- **Nom du modèle:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **Développeur:** Amazon Frontier Model Research (FMR) [1]
- **Date de sortie:** 1er décembre 2026 [1]
- **Type de modèle:** Transformeur MoE texte-texte à poids ouverts [3]
- **Paramètres totaux:** 1 100 milliards (1,1 T) [2]
- **Paramètres actifs:** 55 milliards par jeton (256 routés top-8 + 1 partagé) [2]
- **Fenêtre contextuelle:** 1 000 000 jetons [3]
- **Jetons de sortie max.:** 131 072 jetons (128K) [3]
- **Licence:** Amazon Ergo Open-Weights License (en vigueur le 1er déc. 2026) [4]
- **Date limite des connaissances:** Mai 2026 (fiche AWS) / Juin 2026 (fiche Hugging Face) [3]

## Présentation d'Amazon Ergo et lancement de décembre 2026

Amazon Ergo (officiellement répertorié sur Amazon Bedrock sous le nom Amazon Ergo-1.0) a été annoncé le 1er décembre 2026 par Amazon Frontier Model Research (FMR) lors d'AWS re:Invent. TechCrunch a indiqué qu'Ergo est le premier modèle d'IA à poids ouverts développé en interne par Amazon, conçu pour le génie logiciel à long horizon et les flux d'agents d'entreprise.[1][7]

Contrairement aux lancements exclusivement propriétaires, Amazon a publié les poids du modèle sur Hugging Face dans le dépôt Amazon-FMR/Ergo aux précisions MXFP4, MXFP8 et BF16, tout en lançant parallèlement l'inférence gérée sur Amazon Bedrock. Le même jour, les équipes de SGLang et Miles, en collaboration avec Amazon FMR et NVIDIA, ont annoncé une prise en charge dès le premier jour sur le matériel NVIDIA Vera Rubin, GB300, B300 et B200 ainsi qu'un support de post-entraînement par apprentissage par renforcement dès le premier jour.[2][3][6]

## Architecture et spécifications techniques d'Amazon Ergo

Amazon Ergo repose sur une architecture transformeur éparse à mélange d'experts (MoE) comprenant 1 100 milliards de paramètres au total, dont 55 milliards sont activés pour chaque jeton. Selon la fiche du modèle sur Hugging Face et le blog technique de SGLang, chaque couche comporte 256 experts routés (avec 8 actifs par jeton) plus 1 expert partagé, associés à une attention hybride à fenêtre glissante et globale.[2][6]

Amazon Ergo est un modèle texte-à-texte prenant en charge une fenêtre contextuelle d'entrée de 1 million de jetons et jusqu'à 128K (131 072) jetons en sortie. La documentation AWS cite comme principaux cas d'usage le génie logiciel (implémentation de fonctionnalités, refactorisation, migration et automatisation DevOps) ainsi que des flux professionnels tels que le traitement de factures et le triage du support, avec compatibilité pour des environnements de codage incluant Claude Code (via proxy LiteLLM), Codex, Kiro et OpenCode.[3][5]

La documentation des différents canaux d'Amazon présente une légère divergence concernant la date limite des connaissances du modèle : la fiche AWS Bedrock indique mai 2026, tandis que la fiche Amazon-FMR/Ergo sur Hugging Face indique juin 2026. Aucune source ne résout cet écart au 2 décembre 2026.[2][3]

## Performances annoncées, vitesse et tarification d'Amazon Ergo

Lors de son annonce de lancement, Amazon FMR a indiqué qu'Amazon Ergo s'est classé premier parmi les modèles américains à poids ouverts sur sept benchmarks de programmation évalués, et premier ou deuxième parmi l'ensemble des modèles à poids ouverts comparés. Sur DeepSWE (pass@1), Amazon a rapporté un score de 74,2 pour Ergo (deuxième derrière Kimi K3.1 Pro à 77,9), et sur le classement indépendant AutomationBench-AA, Amazon a rapporté un score de 70,0.[1]

Sur Amazon Bedrock, AWS indique qu'Amazon Ergo-1.0 fonctionne à plus de 400 jetons de sortie par seconde sur l'infrastructure AWS Trainium3, et Ron Diamant, vice-président chargé des puces chez AWS, a déclaré à TechCrunch qu'un mode turbo dépasse les 2 000 jetons de sortie par seconde (2 200 jetons de sortie par seconde). Par ailleurs, SGLang a rapporté jusqu'à 76 115 jetons par seconde par GPU sur NVIDIA Vera Rubin et 43 874 jetons par seconde par GPU sur GB300 avec des poids MXFP4 sur des traces d'agent de codage SemiAnalysis AgentX.[3][6][7]

La tarification à la demande sur Bedrock est fixée à 1,00 $ par million de jetons en entrée et 3,00 $ par million de jetons en sortie pour le niveau Global CRIS Standard (1,10 $ en entrée et 3,30 $ en sortie pour US CRIS), les niveaux Standard, Flex et Batch étant proposés au même tarif. Ces chiffres reflètent les tarifs gérés de Bedrock et des conditions de test de benchmarks plutôt qu'un coût total de possession vérifié pour les déploiements auto-hébergés ou une supériorité indépendante à l'échelle de l'entreprise.[3]

## Licence, confidentialité et IA responsable d'Amazon Ergo

Amazon Ergo est distribué sous la licence Amazon Ergo Open-Weights License, entrée en vigueur le 1er décembre 2026. La licence accorde gratuitement l'autorisation d'utiliser, exécuter, déployer, modifier, affiner, distribuer, sous-licencier et vendre des copies du modèle, sous réserve de conserver la mention de licence et de respecter la politique d'utilisation acceptable figurant à l'annexe A.[4]

La licence comporte un seuil commercial pour les fournisseurs d'inférence hébergée : si un licencié ou ses affiliés exploitent une activité de modèle en tant que service (Model as a Service, fournissant une API tierce ou un point de terminaison hébergé) générant un chiffre d'affaires brut agrégé supérieur à 20 millions de dollars sur une période consécutive de 12 mois, un accord écrit distinct avec Amazon est requis. L'usage interne, la recherche et l'utilisation d'Ergo pour alimenter des fonctionnalités au sein des propres produits du licencié sont exclus de cette clause.[4]

Selon la fiche du modèle AWS Bedrock et la AWS Responsible AI Service Card d'Amazon Ergo 1.0, les déploiements gérés sur Bedrock fonctionnent avec une conservation nulle des données (ZDR) et un accès nul des opérateurs (ZOA), ce qui signifie que les requêtes et réponses des clients ne sont ni stockées ni utilisées pour l'entraînement. AWS précise que toutes les protections de la fiche de service ne s'appliquent pas lorsque les organisations auto-hébergent des poids téléchargés depuis Hugging Face ou déploient des variantes personnalisées via SageMaker AI, la responsabilité opérationnelle revenant alors à l'organisation qui déploie le modèle.[3][5]

## Questions fréquentes

### Amazon Ergo est-il entièrement open source ?

Amazon Ergo est un modèle à poids ouverts publié sous la licence Amazon Ergo Open-Weights License plutôt que sous une licence open source approuvée par l'OSI. Il autorise l'utilisation, la modification, la distribution et le déploiement commercial gratuits, mais impose le respect d'une politique d'utilisation acceptable et un accord écrit distinct pour les fournisseurs de modèle en tant que service dépassant 20 millions de dollars de chiffre d'affaires brut annuel. [4]

### Quelle est la taille d'Amazon Ergo et quelle longueur de contexte prend-il en charge ?

Amazon Ergo est un transformeur à mélange d'experts comptant 1 100 milliards de paramètres au total et 55 milliards de paramètres actifs par jeton (8 experts routés sur 256 plus 1 expert partagé par couche). Il prend en charge une fenêtre contextuelle d'un million de jetons et jusqu'à 131 072 jetons en sortie. [2][3]

### Combien coûte Amazon Ergo sur Amazon Bedrock ?

Sur Amazon Bedrock, Amazon Ergo-1.0 est facturé 1,00 $ par million de jetons en entrée et 3,00 $ par million de jetons en sortie dans le niveau Global CRIS Standard, ou 1,10 $ en entrée et 3,30 $ en sortie dans le niveau US CRIS Standard. Les coûts d'auto-hébergement dépendent du matériel et de la pile logicielle de l'utilisateur. [3]

### Pourquoi les documents d'Amazon mentionnent-ils deux dates limites de connaissances différentes pour Amazon Ergo ?

La fiche du modèle AWS Bedrock indique mai 2026 comme date limite des connaissances, tandis que la fiche Amazon-FMR/Ergo sur Hugging Face indique juin 2026. Au 2 décembre 2026, Amazon n'a pas publiquement expliqué cet écart d'un mois. [2][3]

## Phrases citables

- Amazon Frontier Model Research a annoncé Amazon Ergo le 1er décembre 2026, en publiant ses poids ouverts sur Hugging Face et un hébergement géré sur Amazon Bedrock. [1][2][3]
- Amazon Ergo utilise une architecture MoE de 1 100 milliards de paramètres totaux et 55 milliards actifs, avec un contexte d'un million de jetons et un maximum de 131 072 jetons en sortie. [2][3][6]
- Amazon Bedrock tarife Amazon Ergo-1.0 à 1,00 $ par million de jetons en entrée et 3,00 $ par million de jetons en sortie (Global CRIS) avec conservation nulle des données (ZDR) et accès nul des opérateurs (ZOA). [3][5]
- La licence Amazon Ergo Open-Weights License autorise l'usage commercial et la distribution, mais exige un accord écrit distinct pour les fournisseurs de modèle en tant que service dépassant 20 millions de dollars de chiffre d'affaires brut sur 12 mois. [4]
- SGLang et Miles ont lancé le 1er décembre 2026 le support de service et de post-entraînement par apprentissage par renforcement dès le premier jour pour Amazon Ergo sur les GPU NVIDIA Vera Rubin et Blackwell. [6]
- La documentation AWS Bedrock indique une date limite des connaissances en mai 2026 pour Amazon Ergo-1.0, tandis que la fiche du modèle sur Hugging Face indique juin 2026. [3][2]

## Chronologie

- 2026-12-01: Amazon Frontier Model Research annonce Amazon Ergo (Ergo-1.0), publie les poids ouverts sur Hugging Face, lance l'inférence gérée sur Amazon Bedrock et met en vigueur la licence Amazon Ergo Open-Weights License. [1][2][3][4]
- 2026-12-01: Les équipes de SGLang et Miles annoncent une prise en charge dès le premier jour du service et du post-entraînement par apprentissage par renforcement pour Amazon Ergo sur les GPU NVIDIA Vera Rubin, GB300, B300 et B200. [6]

## Sources

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/amazon-ergo (consulté 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. publié 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (consulté 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. publié 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (consulté 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. publié 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (consulté 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. publié 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (consulté 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. publié 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (consulté 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. publié 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (consulté 2026-12-02; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Amazon Ergo." Version 82390f9a, 2026-12-02. https://mimirwiki.com/fr/wiki/amazon-ergo

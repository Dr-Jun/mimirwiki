---
title: "DeepSeek-V4.1-Flash"
subtitle: "Modèle multimodal de DeepSeek à mélange d’experts et à poids ouverts, doté de 552 milliards de paramètres de base et de 196 milliards de paramètres Engram"
canonical_url: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
language: fr
page_class: entity
revision_sha256: 1f8c3de378ef1c288aab9b7f5ca8918c8b27a8fd841094cb6f552c1a79ea3240
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> DeepSeek a publié les poids de son modèle multimodal à mélange d’experts (MoE) DeepSeek-V4.1-Flash sous licence MIT le 10 septembre 2026, puis son rapport technique le 17 septembre (arXiv:2609.19969) et la mise à jour 1017 le 17 octobre 2026 (nom dans l’API : deepseek-flash). Son architecture causale asymétrique à encodeur-décodeur totalise 748 milliards de paramètres : 552 milliards de base, dont 8 milliards actifs en entrée et 16 milliards en sortie, et 196 milliards de paramètres Engram. Sa fenêtre de contexte atteint un million de jetons. Le 3 décembre 2026, Axel Labs a exécuté la version 1017 sur une seule RTX 4090 de 24 Go avec 468,1 Gio de mémoire vive serveur.

DeepSeek-V4.1-Flash est un modèle multimodal à mélange d’experts (MoE) dont DeepSeek a publié les poids sous licence MIT le 10 septembre 2026.

**Aussi connu sous le nom de:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Faits clés

- **Développeur:** DeepSeek [1]
- **Première publication:** 10 septembre 2026 (mise à jour 1017 : 17 octobre 2026) [1]
- **Architecture:** MoE causal asymétrique à encodeur-décodeur avec Engram [1]
- **Nombre de paramètres:** 552 milliards de base et 196 milliards pour Engram (748 milliards au total) [2]
- **Paramètres actifs:** 8 milliards en entrée, 16 milliards en sortie [1]
- **Licence et contexte:** Licence MIT, jusqu’à un million de jetons [3]

## Informations de base

- **Catégorie:** Modèle de langage multimodal à mélange d’experts (MoE) [1]
- **Licence:** MIT (poids ouverts) [3]
- **Rapport technique:** arXiv:2609.19969 (17 septembre 2026) [2]
- **Nom du modèle dans l’API:** deepseek-flash [5]
- **Version mise à jour des poids:** DeepSeek-V4.1-Flash-1017 (17 octobre 2026) [4]
- **Démonstration de décembre 2026:** Axel Labs : une RTX 4090 et 468,1 Gio de mémoire vive de l’hôte [7]

## Architecture MoE asymétrique et répartition des paramètres

Le 10 septembre 2026, DeepSeek a présenté DeepSeek-V4.1-Flash comme le plus petit modèle de sa nouvelle famille d’architectures multimodales à compréhension visuelle intégrée. Le rapport technique correspondant a été publié le 17 septembre 2026 (arXiv:2609.19969).[1][2]

Le modèle repose sur une architecture causale asymétrique à encodeur-décodeur et à mélange d’experts (MoE). Il active 8 milliards de paramètres pour le traitement des entrées et 16 milliards pour la génération des sorties, tout en réduisant les besoins en mémoire du cache de clés et de valeurs (cache KV).[1] Le rapport technique distingue **552 milliards de paramètres du réseau de base** et **196 milliards de paramètres Engram**, soit 748 milliards au total. La fenêtre de contexte atteint un million de jetons.[2]

## Poids ouverts, mise à jour 1017 et accès par API

DeepSeek a publié les poids de la version initiale de DeepSeek-V4.1-Flash sur Hugging Face sous licence MIT.[3] Le 17 octobre 2026, l’entreprise a publié une version mise à jour des poids, `DeepSeek-V4.1-Flash-1017`, ainsi qu’une documentation désignant `deepseek-flash` comme le nom du modèle dans son API hébergée.[4][5][6] L’auto-hébergement à partir des poids ouverts et l’accès par l’API hébergée par DeepSeek constituent deux modes de déploiement distincts.[4][5]

## Démonstration du 3 décembre 2026 sur un serveur équipé d’une seule RTX 4090

Début décembre 2026, DeepSeek-V4.1-Flash a de nouveau fait la une de la presse spécialisée à la suite d’une démonstration publiée le 3 décembre par Axel Labs. L’équipe y a exécuté `deepseek-ai/DeepSeek-V4.1-Flash-1017` (748 milliards de paramètres au total, dans les formats de précision d’origine FP8 et MXFP4, sans requantification) sur un seul processeur graphique NVIDIA GeForce RTX 4090 de 24 Go, associé à un processeur serveur AMD EPYC 9534.[7]

Axel Labs a indiqué que son moteur Axel Engine utilisait 468,1 Gio de mémoire vive résidente sur l’hôte. Lors d’une exécution mesurée sur une seule requête conversationnelle en mode sans raisonnement, le modèle a généré 6 862 jetons en 91,61 secondes. Le débit était de 78,76 jetons par seconde pendant le décodage et de 74,91 jetons par seconde de bout en bout, en comptant les 4,50 secondes nécessaires à l’obtention du premier jeton.[7]

## Portée de la démonstration et affirmations non vérifiées

Le débit annoncé par Axel Labs correspond au processeur serveur utilisé, à une occupation de 468,1 Gio de mémoire vive sur l’hôte et à une configuration traitant une seule requête, avec le texte précis utilisé pour cette requête.[7] Au 5 décembre 2026, aucune reproduction indépendante par un tiers ni aucun débit équivalent sur un ordinateur de bureau grand public standard n’avait été vérifié.

## Questions fréquentes

### Pourquoi DeepSeek-V4.1-Flash est-il présenté comme un modèle de 552 milliards et de 748 milliards de paramètres ?

Le rapport technique de DeepSeek distingue les 552 milliards de paramètres de base du MoE, dont 8 milliards sont actifs en entrée et 16 milliards en sortie, des 196 milliards de paramètres Engram. Les deux composants totalisent 748 milliards de paramètres. [1][2][7]

### DeepSeek-V4.1-Flash est-il open source et comment y accéder par API ?

DeepSeek a publié les poids de la version initiale et de la version 1017 sur Hugging Face sous licence MIT. Dans l’API hébergée, le modèle est accessible sous le nom deepseek-flash. [3][4][5]

### La démonstration d’Axel Labs en décembre 2026 signifie-t-elle que DeepSeek-V4.1-Flash fonctionne sur un PC de jeu standard ?

Non. La démonstration a utilisé une seule RTX 4090 de 24 Go, avec un processeur serveur AMD EPYC 9534 et 468,1 Gio de mémoire vive résidente sur l’hôte. Cette quantité de mémoire dépasse largement celle d’un PC grand public typique. [7]

### Qu’est-ce qui a changé dans DeepSeek-V4.1-Flash-1017 ?

DeepSeek-V4.1-Flash-1017 est une version mise à jour des poids, publiée sur Hugging Face le 17 octobre 2026 en même temps qu’une mise à jour des notes de version de l’API DeepSeek. [4][5][6]

## Phrases citables

- Le 10 septembre 2026, DeepSeek a publié sous licence MIT DeepSeek-V4.1-Flash, un modèle à compréhension visuelle intégrée doté d’une architecture causale asymétrique à encodeur-décodeur et à mélange d’experts (MoE). [1][3]
- Le rapport technique arXiv:2609.19969 distingue 552 milliards de paramètres de base, dont 8 milliards actifs en entrée et 16 milliards en sortie, et 196 milliards de paramètres Engram, soit 748 milliards au total. La fenêtre de contexte atteint un million de jetons. [1][2]
- DeepSeek a publié les poids mis à jour de DeepSeek-V4.1-Flash-1017 le 17 octobre 2026. Dans son API hébergée, le modèle porte le nom deepseek-flash. [4][5][6]
- Le 3 décembre 2026, Axel Labs a démontré l’exécution du modèle de 748 milliards de paramètres aux formats FP8 et MXFP4 sur une seule RTX 4090 de 24 Go et un processeur AMD EPYC 9534, avec 468,1 Gio de mémoire vive résidente sur l’hôte. [7]

## Chronologie

- 2026-09-10: DeepSeek annonce DeepSeek-V4.1-Flash, un modèle multimodal à mélange d’experts (MoE) dont les poids sont sous licence MIT. [1][3]
- 2026-09-17: DeepSeek dépose le rapport technique arXiv:2609.19969, qui décrit les 552 milliards de paramètres de base, les 196 milliards de paramètres Engram et la fenêtre de contexte d’un million de jetons. [2]
- 2026-10-17: DeepSeek publie les poids de DeepSeek-V4.1-Flash-1017 et met à jour la documentation de l’API pour deepseek-flash. [4][5][6]
- 2026-12-03: Axel Labs démontre l’exécution de DeepSeek-V4.1-Flash-1017 (748 milliards de paramètres) sur une seule RTX 4090 de 24 Go et un processeur AMD EPYC 9534, avec 468,1 Gio de mémoire vive sur l’hôte. [7]

## Sources

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. publié 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (consulté 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publié 2026-09-17. https://arxiv.org/html/2609.19969 (consulté 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. publié 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (consulté 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. publié 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (consulté 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. publié 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (consulté 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. publié 2026-10-17. https://api-docs.deepseek.com/updates/ (consulté 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. publié 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (consulté 2026-12-05; tier 3: official site)

## Citer cette page

Mimirwiki. "DeepSeek-V4.1-Flash." Version 1f8c3de3, 2026-12-05. https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash

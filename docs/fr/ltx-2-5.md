---
title: "LTX-2.5"
subtitle: "Famille de modèles de génération audio et vidéo de Lightricks, capable de produire des séquences à plusieurs plans jusqu’en 4K, accessible via une API hébergée, des poids ouverts et ComfyUI"
canonical_url: https://mimirwiki.com/fr/wiki/ltx-2-5
language: fr
page_class: entity
revision_sha256: 0ce797adece6a2262bdd6aebbf56a287e6b41c2286e02a4cd1645bb08e652feb
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/fr/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/fr/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/fr/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 introduit un décodeur vidéo à diffusion, la génération native de scènes à plusieurs plans avec des personnages et des voix cohérents d’un plan à l’autre, et une sortie vidéo jusqu’en 4K dans cinq formats d’image (16:9, 9:16, 1:1, 3:2 et 2:3), à partir de texte, d’images ou d’audio. Lightricks publie les poids sous la licence communautaire LTX-2.x et propose des flux de travail pour ComfyUI et LTX-Desktop. Le 27 novembre 2026, Hugging Face a montré dans un billet technique qu’une demi-instance AWS Trainium3 permettait de générer un clip audio-vidéo de 10 secondes en 22 à 23 secondes.

LTX-2.5 est une famille de modèles d’IA générative développée par Lightricks pour produire de la vidéo et de l’audio synchronisés. Elle est distribuée sous forme de variantes accessibles via une API hébergée (ltx-2-5-fast et ltx-2-5-pro) et de points de contrôle à poids ouverts sur Hugging Face, avec des intégrations pour une utilisation locale.

**Aussi connu sous le nom de:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## Faits clés

- **Développeur et licence:** Lightricks, dont les poids ouverts sont distribués sur Hugging Face sous la licence ltx-2.x-community-license-agreement (au 2026-11-29) [2]
- **Variantes de l’API hébergée:** `ltx-2-5-fast` (plus rapide et moins coûteuse) et `ltx-2-5-pro` (fidélité supérieure), jusqu’en 4K (au 2026-11-29) [1]
- **Fonctionnalités principales:** Génération audio-vidéo synchronisée, décodeur vidéo à diffusion, génération native de scènes à plusieurs plans et génération vidéo à partir de texte, d’images ou d’audio (au 2026-11-29) [1]
- **Mesure de performance sur AWS Trainium3 (27 novembre 2026):** Une fois les modèles chargés, l’équipe d’ingénierie de Hugging Face a généré un clip audio-vidéo de 10 secondes en 22 à 23 secondes en utilisant la moitié d’une instance `trn3.48xlarge` dotée de 64 NeuronCores (au 2026-11-29) [3]

## Informations de base

- **Famille de modèles:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, poids ouverts) [1]
- **Développeur:** Lightricks [2]
- **Modalités:** Génération audio-vidéo synchronisée à partir de texte, d’images, d’audio ou de vidéo [2]
- **Formats d’image pris en charge:** 16:9, 9:16, 1:1, 3:2, 2:3 (jusqu’en 4K) [1]
- **Dépôt des poids ouverts:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **Licence des poids ouverts:** ltx-2.x-community-license-agreement [2]

## Architecture, variantes et génération de séquences à plusieurs plans

**LTX-2.5** est une famille de modèles de Lightricks qui génèrent conjointement la vidéo et l’audio. Elle repose sur un **décodeur vidéo à diffusion** (Diffusion Video Decoder), un modèle distillé amélioré et une fonction de **génération native de séquences à plusieurs plans**. Cette fonction produit plusieurs plans qui s’enchaînent en une seule passe, tout en préservant la cohérence des personnages, de l’éclairage, du style visuel et des voix d’un plan à l’autre [1][2].

La documentation de l’API hébergée de Lightricks présente deux variantes de LTX-2.5 [1][5] : - **`ltx-2-5-fast`** : optimisée pour la rapidité et la réduction des coûts, cette variante prend en charge le 720p et le 1080p à 24 ou 25 images par seconde (de 6 à 20 secondes) et à 48 ou 50 images par seconde (de 6 à 10 secondes), ainsi que des résolutions supérieures, jusqu’en 4K [1]. - **`ltx-2-5-pro`** : conçue pour offrir une fidélité visuelle supérieure, cette variante prend en charge des résolutions allant jusqu’à la 4K dans les formats paysage, portrait et carré (`16:9`, `9:16`, `1:1`, `3:2` et `2:3`) [1].

Les deux variantes génèrent des vidéos à partir de texte, d’images ou d’audio. Dans ce dernier cas, la durée de la vidéo suit celle de l’audio fourni en entrée [1].

## Distribution des poids ouverts et flux de travail ComfyUI et LTX-Desktop

En parallèle de l’API LTX hébergée et de son journal des modifications, Lightricks publie sur **Hugging Face** des points de contrôle de **LTX-2.5** à poids ouverts (`Lightricks/LTX-2.5`, avec le tag `arxiv:2601.03233`) sous la licence `ltx-2.x-community-license-agreement`. Ces points de contrôle couvrent les chaînes de génération conditionnées par du texte, des images, de l’audio ou de la vidéo [2][4][5].

Pour exécuter LTX-2.5 en local ou sur leur propre infrastructure, les développeurs disposent de la documentation open source de LTX publiée par Lightricks, d’exemples de flux de travail propres à la version 2.5 dans **ComfyUI-LTXVideo** et de la documentation de **LTX-Desktop** sur les modèles et les LoRA [4][6][7].

## Étude de cas sur l’exécution avec AWS Trainium3 en novembre 2026

Le **27 novembre 2026**, les ingénieurs de Hugging Face David Corvoysier, Jingya Huang et Sayak Paul ont publié un billet technique (*Taking Trainium3 to the Track: Generating Videos with LTX-2.5*) décrivant le portage et l’optimisation de LTX-2.5 sur une instance AWS **Trainium3** (`trn3.48xlarge`, dotée de 64 NeuronCores) [3].

D’après le billet, après avoir adapté la chaîne de traitement et chargé les modèles en mémoire, l’équipe a généré un **clip vidéo de 10 secondes avec son synchronisé en 22 à 23 secondes** en utilisant la moitié de l’instance `trn3.48xlarge` [3]. Cette démonstration technique porte sur l’exécution de LTX-2.5 à poids ouverts sur un accélérateur spécialisé, indépendamment des offres tarifaires de l’API hébergée de Lightricks [1][3].

## Modes d’utilisation et comparaisons encore à confirmer

Pour les utilisateurs, les trois modes d’accès répondent à des besoins différents. L’**API LTX hébergée** (`ltx-2-5-fast`/`pro`) donne accès à des points de terminaison gérés qui masquent l’infrastructure sous-jacente. Les **poids ouverts** (`Lightricks/LTX-2.5`, ComfyUI, LTX-Desktop) permettent de personnaliser le modèle et d’utiliser des LoRA en local ou sur sa propre infrastructure sous licence communautaire. L’étude **AWS Trainium3** présente une démonstration technique sur des accélérateurs dédiés dans le cloud [1][2][3][6][7].

Au 29 novembre 2026, les comparaisons indépendantes entre Trainium3 et les GPU concurrents dans des conditions équivalentes sur LTX-2.5, les tableaux complets de compatibilité entre versions et les comparaisons des coûts réels des services en production restent à confirmer [3][5].

## Questions fréquentes

### Quelles sont les différences entre l’API hébergée de LTX-2.5, les poids ouverts et le cas AWS Trainium3 ?

L’API hébergée fournit des points de terminaison gérés pour ltx-2-5-fast et ltx-2-5-pro, jusqu’en 4K. Les poids ouverts sur Hugging Face, publiés sous la licence ltx-2.x-community-license-agreement, permettent d’exécuter des flux de travail Python, ComfyUI et LTX-Desktop sur sa propre infrastructure. Le billet de Hugging Face du 27 novembre 2026 présente une étude de cas sur l’exécution du modèle sur l’accélérateur spécialisé Trainium3. [1][2][3][6][7]

### Qu’est-ce que la génération native de séquences à plusieurs plans dans LTX-2.5 ?

Selon la documentation de Lightricks, cette fonction permet à LTX-2.5 de produire en une seule passe plusieurs plans qui s’enchaînent, tout en maintenant la cohérence des personnages, de l’éclairage de la scène, du style visuel et des voix d’un plan à l’autre. [1]

### Quels résultats Hugging Face a-t-il rapportés en exécutant LTX-2.5 sur AWS Trainium3 ?

Dans un billet du 27 novembre 2026, les ingénieurs de Hugging Face ont indiqué qu’une fois les modèles chargés, ils avaient généré avec LTX-2.5 un clip de 10 secondes avec son synchronisé en 22 à 23 secondes, en utilisant la moitié d’une instance AWS trn3.48xlarge dotée de 64 NeuronCores. [3]

### Quelle licence s’applique au dépôt des poids ouverts de LTX-2.5 sur Hugging Face ?

Le dépôt Lightricks/LTX-2.5 sur Hugging Face est distribué sous la licence ltx-2.x-community-license-agreement. [2][4]

## Phrases citables

- Lightricks propose LTX-2.5 via les variantes d’API hébergées ltx-2-5-fast et ltx-2-5-pro, qui prennent en charge la génération audio-vidéo synchronisée jusqu’en 4K dans cinq formats d’image et la génération native de scènes à plusieurs plans. [1][5]
- Les points de contrôle à poids ouverts de LTX-2.5 sont publiés sur Hugging Face (Lightricks/LTX-2.5) sous la licence ltx-2.x-community-license-agreement. Ils sont accompagnés d’une documentation open source, de flux de travail ComfyUI pour la version 2.5 et de la documentation de LTX-Desktop sur les modèles et les LoRA. [2][4][6][7]
- Le 27 novembre 2026, les ingénieurs de Hugging Face ont indiqué avoir généré avec LTX-2.5 un clip audio-vidéo de 10 secondes en 22 à 23 secondes après le chargement des modèles, en utilisant la moitié d’une instance AWS Trainium3 trn3.48xlarge dotée de 64 NeuronCores. [3]
- Au 29 novembre 2026, les comparaisons indépendantes entre accélérateurs, la compatibilité complète entre versions et les comparaisons des coûts réels des services pour LTX-2.5 restent à confirmer. [3][5]

## Chronologie

- 2026-11-27: Les ingénieurs de Hugging Face publient un billet technique montrant qu’il est possible de générer avec LTX-2.5 un clip audio-vidéo de 10 secondes en 22 à 23 secondes en utilisant la moitié d’une instance AWS Trainium3 trn3.48xlarge. [3]

## Sources

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (consulté 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (consulté 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. publié 2026-11-27. https://huggingface.co/blog/video-trainium3 (consulté 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (consulté 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (consulté 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (consulté 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (consulté 2026-11-29; tier 3: official site)

## Citer cette page

Mimirwiki. "LTX-2.5." Version 0ce797ad, 2026-11-29. https://mimirwiki.com/fr/wiki/ltx-2-5

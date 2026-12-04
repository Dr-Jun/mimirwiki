---
title: "Molmo 3"
subtitle: "Famille de modèles vision-langage open source de l’Allen Institute for AI qui réunit l’ancrage visuel en 2D et en 3D et le raisonnement spatial"
canonical_url: https://mimirwiki.com/fr/wiki/molmo-3
language: fr
page_class: entity
revision_sha256: a6a23204643b168fc8a4a4bc663b3cd8785565a1ca75687048443182b90b11df
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/molmo-3.md
  txt: https://mimirwiki.com/fr/wiki/molmo-3.txt
  json: https://mimirwiki.com/fr/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/fr/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
  es: https://mimirwiki.com/es/wiki/molmo-3
  de: https://mimirwiki.com/de/wiki/molmo-3
  pt: https://mimirwiki.com/pt/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  it: https://mimirwiki.com/it/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3 est une famille de modèles vision-langage ouverts de 4 et 8 milliards de paramètres, publiée le 3 décembre 2026 par l’Allen Institute for AI (Ai2) sous licence Apache 2.0. Ses têtes de pointage et de segmentation permettent l’ancrage visuel en 2D et en 3D, l’estimation de la profondeur métrique et des normales aux surfaces, ainsi que le suivi vidéo. Molmo 3 assure aussi le raisonnement spatial et la compréhension générale des images et des vidéos.

Molmo 3 est une famille de modèles vision-langage ouverts (VLM) publiée le 3 décembre 2026 par l’Allen Institute for AI (Ai2) sous licence Apache 2.0. Elle associe la compréhension de la géométrie des scènes en 3D, l’ancrage visuel en 2D et en 3D et le raisonnement spatial et incarné à des capacités générales de compréhension des images et des vidéos. Décliné en versions de 4 et 8 milliards de paramètres (`Molmo3-4B` et `Molmo3-8B`), Molmo 3 combine un modèle de langage préentraîné et un encodeur visuel avec des têtes dédiées au pointage et à la segmentation pour produire des coordonnées structurées au format JSON, des profondeurs métriques, des normales aux surfaces, des masques de segmentation et des boîtes englobantes 3D. Sa publication constitue le quatrième et dernier volet du programme de recherche ouverte Beyond the Model d’Ai2.

**Aussi connu sous le nom de:** Molmo3, Molmo3-4B, Molmo3-8B

## Faits clés

- **Développeur:** Allen Institute for AI (Ai2) [1]
- **Date de publication:** 2026-12-03 [1]
- **Versions du modèle:** Molmo3-4B et Molmo3-8B [4]
- **Licence:** Apache 2.0 [5]
- **Langue principale:** Anglais [5]

## Informations de base

- **Développeurs:** Allen Institute for AI (Ai2) et partenaires universitaires [5]
- **Date de publication:** 2026-12-03 [1]
- **Famille de modèles:** Modèle vision-langage (VLM) [1]
- **Versions préentraînées publiées:** Molmo3-4B, Molmo3-8B [4]
- **Entrées:** Texte, image unique, ensembles d’images, vidéos, points et carte de profondeur facultative [5]
- **Sorties d’ancrage visuel:** Points 2D et 3D, masques, profondeurs, normales, trajectoires et boîtes englobantes 3D [5]
- **Langue:** Anglais [5]
- **Licence:** Apache 2.0 [5]
- **Distribution:** Hugging Face, GitHub, vLLM, Ollama [5]

## Présentation et publication de Molmo 3

L’Allen Institute for AI (Ai2) a annoncé Molmo 3 le 3 décembre 2026 comme le dernier volet de Beyond the Model, sa série de recherche ouverte en quatre parties.[1] Développé par des chercheurs d’Ai2 en collaboration avec l’Université nationale de Séoul, Georgia Tech, l’Université de Washington, l’Université de l’Illinois à Urbana-Champaign (UIUC), Thinking Machines Lab, l’Université Johns-Hopkins et l’Université de Caroline du Nord à Chapel Hill (UNC Chapel Hill), Molmo 3 associe la perception de la géométrie 3D aux capacités générales de Molmo 2 pour comprendre des images isolées, des ensembles d’images et des vidéos.[3][5]

Ai2 a publié deux versions sous licence Apache 2.0, `allenai/Molmo3-4B` et `allenai/Molmo3-8B`, ainsi qu’un rapport technique et des configurations de modèle accessibles au public. Les modèles sont compatibles avec vLLM et distribués dans la bibliothèque Ollama sous le nom `molmo3`.[2][3][4][5][6][7][8]

## Sorties de pointage, de segmentation et d’ancrage 3D de Molmo 3

Molmo 3 complète un modèle de langage préentraîné et un encodeur visuel par des têtes dédiées au pointage et à la segmentation. Ces têtes sont entraînées en deux étapes, d’abord sur des images prises individuellement, puis sur des images individuelles, des ensembles d’images et des vidéos.[5] Pour fournir les coordonnées dans un format exploitable au-delà du texte libre, `processor.decode` combine les balises XML générées (comme `<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>` et `<box3d>`) avec les sorties des têtes afin de produire un JSON structuré contenant des scores de confiance et des coordonnées.[5]

| `type` d’ancrage | Champs de sortie structurés |
| --- | --- |
| `points` | Indice de l’image (`mm_ix`), coordonnées `x` et `y` en pixels et coordonnées normalisées `x_norm` et `y_norm` |
| `points_3d` | `mm_ix`, `x`, `y` et profondeur métrique `depth` en mètres |
| `points_normal` | `mm_ix`, `x`, `y` et normale à la surface dans le repère de la caméra (`nx`, `ny`, `nz`) |
| `segmentation` | Masques `masks` au format COCO RLE et indices des images (`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation` et centre 3D `center` dans le repère de la caméra |
| `video_points` / `video_tracks` | Horodatage `time` (en secondes), `object_id`, `x`, `y` |
| `camera_intrinsics` | Angles de champ horizontal et vertical (`hfov`, `vfov`) en degrés |

Molmo 3 accepte aussi des points d’ancrage en entrée via `processor.encode_document` pour traiter des requêtes spatiales ciblées, comme estimer la profondeur en un point, indiquer où effectuer une action ou donner des instructions de mouvement étape par étape (`DoPoints`).[5]

## Évaluations de Molmo 3 publiées par le développeur

Dans son annonce du 3 décembre 2026, Ai2 a indiqué que Molmo 3 avait surpassé des modèles fermés, dont Gemini 4 Argon et GPT-6 Astra, dans les tâches évaluées de prédiction de la profondeur et de la normale à la surface en des points donnés.[1] Ai2 a également cité la robotique, la réalité augmentée et la reconstruction 3D comme domaines d’application où il faut localiser des objets dans l’espace 3D et suivre des points d’un point de vue de caméra à l’autre, y compris lorsqu’ils sont masqués.[1]

Ces comparaisons reposent sur les suites de tests et les paramètres d’évaluation propres à Ai2, décrits dans le billet de lancement et le rapport technique.[1][3]

## Limites et aspects non confirmés de Molmo 3

Les fiches de `Molmo3-4B` et `Molmo3-8B` indiquent que la langue prise en charge est l’anglais et que Molmo 3 a été entraîné sur des jeux de données tiers accessibles au public, ainsi que sur de nouveaux jeux de données d’Ai2 dont la publication est prévue.[4][5]

Au 4 décembre 2026, la reproduction des résultats par des tiers indépendants, les performances de généralisation en conditions réelles au-delà des tâches évaluées par Ai2 et les calendriers précis de publication de l’ensemble des jeux de données d’entraînement et des éléments de code associés restent à confirmer.[1][5]

## Questions fréquentes

### Qu’est-ce que Molmo 3 ?

Molmo 3 est une famille de modèles vision-langage ouverts de 4 et 8 milliards de paramètres, publiée le 3 décembre 2026 par l’Allen Institute for AI (Ai2) sous licence Apache 2.0. Elle est conçue pour l’ancrage visuel en 2D et en 3D, l’estimation de la géométrie des scènes et le raisonnement spatial. [1][4][5]

### Quelles sorties produisent les têtes de pointage et d’estimation 3D de Molmo 3 ?

Grâce à ses têtes dédiées au pointage et à la segmentation, Molmo 3 produit un JSON structuré contenant des points 2D en pixels et en coordonnées normalisées, des profondeurs en mètres, des vecteurs normaux aux surfaces, des masques de segmentation au format COCO RLE, des trajectoires vidéo, le champ de vision de la caméra et des boîtes englobantes 3D. [5]

### Quelles versions de Molmo 3 sont disponibles et sous quelle licence ?

Ai2 a publié Molmo3-4B et Molmo3-8B sous licence Apache 2.0 sur Hugging Face. Les deux versions sont compatibles avec vLLM et distribuées sur Ollama. [4][5][8]

### Molmo 3 peut-il recevoir des coordonnées en entrée aussi bien qu’en produire ?

Oui. Il est possible de transmettre des points en pixels ou en coordonnées normalisées via `processor.encode_document` pour interroger le modèle sur des emplacements précis, par exemple pour connaître la profondeur métrique en des points donnés. [5]

## Phrases citables

- L’Allen Institute for AI (Ai2) a publié Molmo 3 en versions de 4 et 8 milliards de paramètres sous licence Apache 2.0 le 3 décembre 2026. [1][4][5]
- Molmo 3 utilise des têtes dédiées au pointage et à la segmentation pour produire un JSON structuré contenant des points 2D et 3D, des profondeurs métriques, des normales aux surfaces, des masques COCO RLE, des trajectoires vidéo et des boîtes englobantes 3D. [5]
- Molmo 3 a été entraîné en deux étapes, d’abord sur des images prises individuellement, puis sur des images individuelles, des ensembles d’images et des vidéos. Il prend en charge l’anglais. [5]
- Dans les évaluations publiées par Ai2, Molmo 3 a surpassé Gemini 4 Argon et GPT-6 Astra pour la prédiction de la profondeur et de la normale à la surface en des points donnés. [1]
- Molmo 3 est distribué sur Hugging Face, via son intégration à vLLM et dans la bibliothèque de modèles Ollama. [2][5][8]

## Chronologie

- 2026-12-03: Ai2 publie Molmo 3 (Molmo3-4B et Molmo3-8B) sous licence Apache 2.0, dans le dernier volet de sa série de recherche ouverte Beyond the Model. [1][4][5]

## Sources

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). publié 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (consulté 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (consulté 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. publié 2026-12. https://allenai.org/papers/molmo3 (consulté 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (consulté 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (consulté 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (consulté 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (consulté 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (consulté 2026-12-04; tier 3: official site)

## Citer cette page

Mimirwiki. "Molmo 3." Version a6a23204, 2026-12-04. https://mimirwiki.com/fr/wiki/molmo-3

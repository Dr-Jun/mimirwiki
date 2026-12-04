---
title: "FLUX 3.1 Image"
subtitle: "Modèle de génération d’images à partir de texte et de retouche d’images développé par Black Forest Labs"
canonical_url: https://mimirwiki.com/fr/wiki/flux-3-1-image
language: fr
page_class: entity
revision_sha256: b4c8db5c241c6aa5a9bf4303ed60eb017c50928aa9ffe52fd417b262b8cc518a
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/fr/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/fr/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/fr/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
  es: https://mimirwiki.com/es/wiki/flux-3-1-image
  de: https://mimirwiki.com/de/wiki/flux-3-1-image
  pt: https://mimirwiki.com/pt/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  it: https://mimirwiki.com/it/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Image est un modèle de génération et de retouche d’images lancé par Black Forest Labs le 3 décembre 2026. Il prend en charge des résolutions de 1K (1 Mpx) à 4K (16 Mpx), jusqu’à 10 images de référence, des masques de retouche peints et jusqu’à 32 cadres de délimitation. Les modes Fast et Quality sont facturés à l’image selon le palier de résolution.

FLUX 3.1 Image est un modèle de génération et de retouche d’images à partir d’instructions textuelles, développé par Black Forest Labs (BFL) et annoncé le 3 décembre 2026. Il permet de générer et de retoucher des images jusqu’en 4K (16 mégapixels), accepte jusqu’à 10 images de référence et propose plusieurs moyens de contrôler les retouches, dont des instructions écrites, des masques peints en noir et blanc et des cadres de délimitation structurés. Le modèle est proposé en deux modes, Fast et Quality, dans Image Studio de Black Forest Labs, via l’API de BFL et via des passerelles tierces telles qu’OpenRouter et Vercel AI Gateway.

**Aussi connu sous le nom de:** FLUX 3.1, flux-3.1-image

## Faits clés

- **Développeur:** Black Forest Labs [1]
- **Date d’annonce:** 2026-12-03 [1]
- **Résolution maximale:** 4K (16 mégapixels) [1]
- **Nombre maximal d’images de référence:** 10 images en entrée [3]
- **Tarif de base de l’API en 1K:** 0,015 $ US (Fast) / 0,030 $ US (Quality) (au 2026-12-04) [2]

## Informations de base

- **Développeur:** Black Forest Labs [1]
- **Date de lancement:** 2026-12-03 [1]
- **Type de modèle:** Modèle de génération et de retouche d’images [1]
- **Point de terminaison de l’API:** POST /v1/flux-3.1-image [5]
- **Modes:** Fast et Quality [2]
- **Paliers de résolution:** 6 paliers : 1K, 1,5K, 2K, 2,5K, 3,5K et 4K [2]
- **Commandes de retouche:** Instructions textuelles, masque peint et cadres de délimitation [4]
- **Images de référence:** Jusqu’à 10 images [3]
- **Disponibilité:** Image Studio, API de BFL, OpenRouter, Vercel [1]

## Présentation et fonctionnalités de FLUX 3.1 Image

Black Forest Labs a présenté FLUX 3.1 Image le 3 décembre 2026 pour la génération d’images à partir de texte et la retouche d’images à l’aide de plusieurs références.[1] Le modèle génère et retouche des images selon six paliers de résolution allant de 1K (1 mégapixel) à 4K (16 mégapixels). Il prend aussi en charge des formats d’image prédéfinis pour la vidéo (de `hd` à `uhd`) et des dimensions exactes en pixels, sans imposer que celles-ci soient des multiples de 16.[2][3]

La documentation de Black Forest Labs indique que le modèle accepte jusqu’à 10 images de référence par requête, permet de modifier des couleurs à l’aide de codes hexadécimaux et peut retoucher et traduire le texte figurant dans les images. Elle mentionne aussi la possibilité de s’appuyer sur des sources web (`grounding`) pour les sujets désignés par leur nom, les lieux emblématiques et les espèces.[1][3] Dans son annonce de lancement, Black Forest Labs a indiqué que FLUX 3.1 Image générait des images de 1 Mpx en 3 secondes et des images de 16 Mpx en moins de 15 secondes. L’entreprise a également fait état d’un gain de 14 places par rapport à FLUX 3 Image dans des classements Elo établis par des tiers.[1]

## Commandes de retouche de FLUX 3.1 Image : masques et cadres de délimitation

FLUX 3.1 Image propose trois moyens principaux de contrôler les retouches : des instructions textuelles sans masque, des masques peints en noir et blanc et des cadres de délimitation structurés.[4] Renseigner `match_first_image` dans les paramètres `resolution` et `aspect_ratio` permet de conserver les dimensions de l’image d’entrée principale.[4]

| Commande | Paramètre | Comportement |
| --- | --- | --- |
| Retouche par instruction | `prompt` | Modifie, ajoute ou change le style d’éléments tout en préservant les zones non retouchées, sans tronquer les ombres portées ni les parties qui dépassent |
| Masque peint | `mask` | Le noir (`0`) conserve à l’identique les pixels de `images[0]`. Le blanc (`255`) autorise leur modification. Le gris applique un mélange alpha linéaire aux pixels d’origine et aux pixels retouchés |
| Cadres de délimitation | `bounding_boxes` | Accepte de 1 à 32 cadres à coordonnées normalisées `[y_min, x_min, y_max, x_max]`, auxquels les instructions textuelles font référence pour placer, conserver, déplacer, redimensionner, remplacer ou supprimer des objets |

Pour retoucher une image existante avec `bounding_boxes`, les requêtes précisent `from`, `src_bbox` et `tgt_bbox` pour fixer la position d’objets, les déplacer, les remplacer ou les effacer. Donner la valeur `null` à `tgt_bbox` supprime un objet et comble la zone avec l’arrière-plan.[6]

## Modes de FLUX 3.1 Image et tarifs de l’API

FLUX 3.1 Image fonctionne selon deux modes qui proposent les mêmes fonctionnalités. Le mode Fast est destiné aux traitements à grand volume. Le mode Quality privilégie la typographie, la finesse des détails et la cohérence entre plusieurs références.[1][2] Au 4 décembre 2026, Black Forest Labs affiche un tarif fixe par image pour chaque combinaison de mode et de palier de résolution. Le tarif inclut les images de référence fournies en entrée et bénéficie d’une remise promotionnelle de 50 % jusqu’au 17 décembre 2026.[2]

| Palier de résolution | Tarif standard Fast (promotion jusqu’au 17 déc.) | Tarif standard Quality (promotion jusqu’au 17 déc.) |
| --- | --- | --- |
| 1K | 0,015 $ US (0,0075 $ US) | 0,030 $ US (0,015 $ US) |
| 1,5K | 0,024 $ US (0,012 $ US) | 0,042 $ US (0,021 $ US) |
| 2K | 0,040 $ US (0,020 $ US) | 0,060 $ US (0,030 $ US) |
| 2,5K | 0,066 $ US (0,033 $ US) | 0,130 $ US (0,065 $ US) |
| 3,5K | 0,089 $ US (0,0445 $ US) | 0,203 $ US (0,1015 $ US) |
| 4K | 0,110 $ US (0,055 $ US) | 0,280 $ US (0,140 $ US) |

Les requêtes à l’API de BFL (`POST https://api.bfl.ai/v1/flux-3.1-image`) sont traitées de manière asynchrone. Les clients interrogent régulièrement l’adresse `polling_url` renvoyée jusqu’à ce que le statut passe à `Ready`, puis téléchargent l’image depuis l’URL signée `result.sample`, qui expire au bout d’une heure.[3][5]

## Disponibilité de FLUX 3.1 Image via des tiers et questions en suspens

En plus d’Image Studio et de l’API directe de Black Forest Labs, FLUX 3.1 Image est accessible via des passerelles d’API tierces, dont les modes proposés et les tarifs varient selon le fournisseur.[1][7][8] Au 4 décembre 2026, OpenRouter propose `black-forest-labs/flux-3-1-image` dans les modes `low` (Fast) et `high` (Quality, par défaut), à partir de 0,0075 $ US par image. Vercel AI Gateway propose `bfl/flux-3.1-image` en mode Quality à 0,01 $ US par image.[7][8]

Black Forest Labs indique également que ses clients professionnels peuvent obtenir une licence sur les poids de FLUX aux fins d’ajustement fin et de déploiement sur leur propre infrastructure.[1] Au 4 décembre 2026, aucune documentation publique ne présente de mesures indépendantes de la latence en conditions réelles selon les fournisseurs et l’état des files d’attente, de vérification indépendante de la préservation des pixels hors masque, ni de conditions contractuelles précises pour les licences permettant d’héberger soi-même les poids du modèle.[1][4]

## Questions fréquentes

### Qu’est-ce que FLUX 3.1 Image ?

FLUX 3.1 Image est un modèle de génération d’images à partir de texte et de retouche d’images lancé par Black Forest Labs le 3 décembre 2026. Il prend en charge une résolution allant jusqu’à 4K, jusqu’à 10 images de référence, des masques peints et des cadres de délimitation. [1][3]

### Quelle est la différence entre les modes Fast et Quality de FLUX 3.1 Image ?

Les deux modes proposent les mêmes fonctionnalités de génération et de retouche. Le mode Fast est moins cher et vise les traitements à grand volume (tarif standard de 0,015 $ US par image en 1K). Le mode Quality privilégie la typographie, la finesse des détails et la cohérence entre plusieurs références (tarif standard de 0,030 $ US par image en 1K). [1][2]

### Comment fonctionne la retouche par masque dans FLUX 3.1 Image ?

Les développeurs transmettent un masque en noir et blanc dont le rapport largeur-hauteur correspond à celui de la première image d’entrée. Les pixels noirs du masque (0) conservent les pixels de l’image d’origine à l’identique, les pixels blancs (255) autorisent leur retouche et les niveaux de gris produisent un mélange linéaire entre pixels d’origine et pixels retouchés. [4]

### Combien de cadres de délimitation et d’images de référence FLUX 3.1 Image accepte-t-il ?

Selon la documentation de Black Forest Labs, FLUX 3.1 Image accepte jusqu’à 10 images de référence et de 1 à 32 cadres de délimitation structurés par requête. [3][6]

## Phrases citables

- Black Forest Labs a annoncé FLUX 3.1 Image le 3 décembre 2026 via Image Studio et l’API de BFL. [1]
- FLUX 3.1 Image prend en charge six paliers de résolution en sortie, de 1K (1 Mpx) à 4K (16 Mpx), et accepte jusqu’à 10 images de référence. [2][3][7]
- Dans la retouche par masque peint de FLUX 3.1 Image, le noir (0) conserve à l’identique les pixels de images[0], le blanc (255) autorise leur modification et le gris applique un mélange alpha linéaire. [4]
- FLUX 3.1 Image accepte de 1 à 32 entrées structurées dans bounding_boxes pour positionner des éléments dans l’image et retoucher des objets. [6]
- Au 4 décembre 2026, Black Forest Labs affiche pour son API des tarifs standard en 1K de 0,015 $ US par image en mode Fast et de 0,030 $ US en mode Quality, avec une remise de 50 % jusqu’au 17 décembre 2026. [1][2]

## Chronologie

- 2026-12-03: Black Forest Labs annonce FLUX 3.1 Image dans Image Studio et via l’API de BFL. OpenRouter ajoute le modèle à son catalogue. [1][7]
- 2026-12-04: Black Forest Labs affiche une remise de 50 % sur les tarifs de l’API jusqu’au 17 décembre 2026. Le modèle est également disponible sur OpenRouter et Vercel AI Gateway. [2][7][8]

## Sources

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. publié 2026-12-03. https://bfl.ai/blog/flux-3-1 (consulté 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (consulté 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (consulté 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (consulté 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (consulté 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (consulté 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (consulté 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (consulté 2026-12-04; tier 3: official site)

## Citer cette page

Mimirwiki. "FLUX 3.1 Image." Version b4c8db5c, 2026-12-04. https://mimirwiki.com/fr/wiki/flux-3-1-image

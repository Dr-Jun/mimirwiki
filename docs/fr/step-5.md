---
title: "Step 5"
subtitle: "Modèle de langage multimodal de raisonnement et d’exécution de tâches agentiques, développé par StepFun, avec une fenêtre de contexte d’un million de jetons"
canonical_url: https://mimirwiki.com/fr/wiki/step-5
language: fr
page_class: entity
revision_sha256: 2e9cffaf34149f418c24db5a0b2743c0fdc6be455bd7d32cec981b5c9acaa023
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/step-5.md
  txt: https://mimirwiki.com/fr/wiki/step-5.txt
  json: https://mimirwiki.com/fr/wiki/step-5.json
  jsonld: https://mimirwiki.com/fr/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5 est le modèle de raisonnement multimodal phare de StepFun pour la programmation, les flux de travail agentiques et l’analyse de contextes longs. Accessible via l’API sous l’identifiant `step-5`, il accepte du texte, des images et des vidéos, avec un contexte d’un million de jetons et une sortie maximale de 64 000 jetons. Le tarif par million de jetons est de 1,00 $ en entrée (0,10 $ avec cache) et de 2,70 $ en sortie. Artificial Analysis lui attribue un score de 40 à son indice d’intelligence et une vitesse de 112 jetons/s, contre 29 et 78 jetons/s pour Step 5 Preview.

Step 5 est le modèle de langage multimodal phare de l’entreprise chinoise d’intelligence artificielle StepFun. Conçu pour le raisonnement et les tâches agentiques, il est destiné au génie logiciel, au travail intellectuel, à la conception web, au raisonnement scientifique et aux flux de travail qui font appel à des outils. Accessible via l’API de StepFun sous l’identifiant `step-5`, il offre une fenêtre de contexte d’un million de jetons, génère jusqu’à 64 000 jetons en sortie et accepte en entrée du texte, des images et des vidéos. Les tarifs officiels sont de 1,00 $ par million de jetons d’entrée absents du cache, de 0,10 $ par million de jetons d’entrée présents dans le cache et de 2,70 $ par million de jetons de sortie. Après la publication de Step 5 Preview en septembre 2026, la version générale de Step 5 a obtenu de meilleurs scores et une vitesse de génération supérieure dans les évaluations indépendantes d’Artificial Analysis, d’après les résultats disponibles au 3 décembre 2026.

**Aussi connu sous le nom de:** step-5, StepFun Step 5, Step 5 Preview

## Faits clés

- **Développeur:** StepFun [2]
- **Contexte et sortie:** 1 million de jetons de contexte / 64 000 jetons de sortie au maximum (au 2026-12-03) [2]
- **Tarifs de l’API (par million de jetons):** 1,00 $ en entrée (0,10 $ avec cache) / 2,70 $ en sortie (au 2026-12-03) [3]
- **Artificial Analysis:** Score de 40 (contre 29 pour Step 5 Preview) (au 2026-12-03) [5]

## Informations de base

- **Développeur:** StepFun [2]
- **Identifiant du modèle:** step-5 [2]
- **Modalités d’entrée:** Texte, image, vidéo [2]
- **Modalité de sortie:** Texte [2]
- **Fenêtre de contexte:** 1 million de jetons (au 2026-12-03) [2]
- **Nombre maximal de jetons de sortie:** 64 000 jetons (au 2026-12-03) [2]
- **Tarifs de l’API en entrée et en sortie:** 1,00 $ / 2,70 $ par million de jetons (au 2026-12-03) [3]
- **Architecture de Step 5 Preview:** 92 blocs, Gated SWA et Sparse GQA [7]

## Caractéristiques techniques de Step 5 et limites des entrées multimodales

Step 5 (`step-5`) est le modèle phare de StepFun pour les tâches agentiques, le génie logiciel, la conception web, la création de scènes 3D et de prototypes interactifs, le raisonnement scientifique, la cybersécurité et la recherche en intelligence artificielle.[1][2] Selon la documentation de StepFun destinée aux développeurs, il offre une fenêtre de contexte d’un million de jetons et génère jusqu’à 64 000 jetons en sortie. Il accepte du texte, des images et des vidéos en entrée et produit du texte en sortie.[2]

Step 5 accepte jusqu’à 60 images par requête, transmises par URL ou encodées en Base64, aux formats JPG/JPEG, PNG, WebP ou GIF statique, avec deux niveaux de détail configurables, `low` et `high`.[2] Pour les vidéos, l’API accepte les fichiers MP4, QuickTime ou Matroska transmis par URL, encodés en Base64 ou référencés via l’API Files avec `stepfile://`. L’envoi par URL est limité à un seul fichier MP4 de moins de 128 Mo, et la durée recommandée est de cinq minutes au maximum.[2] Le guide pratique de la plateforme StepFun contient également des recommandations propres à Step 5 pour les tâches de raisonnement.[4]

## Architecture décrite pour Step 5 Preview

Dans un billet technique consacré à Step 5 Preview, l’équipe de StepFun a détaillé les choix d’architecture destinés à prendre en charge de longues séquences d’actions agentiques qui sollicitent fréquemment des outils.[7] Step 5 Preview reposait sur une architecture étroite et profonde de 92 blocs Transformer. Elle intercalait des couches d’attention à fenêtre glissante avec mécanisme de contrôle (Gated Sliding Window Attention, SWA) et des couches d’attention globale clairsemée utilisant l’attention clairsemée à requêtes groupées (Sparse Grouped-Query Attention, Sparse GQA), afin d’améliorer l’efficacité de l’entraînement et de l’inférence sur des contextes longs.[7]

StepFun a également décrit un système de production de données conçu pour les agents et guidé par des principes définis par des experts. L’entreprise a présenté des améliorations de l’apprentissage par renforcement visant à résoudre les difficultés liées aux longues séquences d’exécution, notamment l’écart entre entraînement et inférence, l’efficacité de l’exécution, la gestion du contexte et l’attribution du crédit aux actions.[7]

## Tarifs de l’API et mise en cache des requêtes

D’après la documentation tarifaire officielle de StepFun au 3 décembre 2026, `step-5` et `step-5-preview` sont tous deux facturés 1,00 $ par million de jetons d’entrée absents du cache, 0,10 $ par million de jetons d’entrée présents dans le cache (soit une réduction de 90 %) et 2,70 $ par million de jetons de sortie.[3][5]

StepFun précise que, pour `step-5` et `step-5-preview`, le tarif des jetons d’entrée absents du cache couvre l’écriture du nouveau contenu dans le cache des requêtes. Les jetons de sortie facturés comprennent ceux du raisonnement du modèle et ceux de la réponse finale. Les images en entrée sont facturées en jetons, à raison de 169 jetons par image par défaut, ou selon les dimensions de l’image lorsque l’option `detail` est activée.[3]

## Comparaison de Step 5 et de Step 5 Preview par Artificial Analysis

La plateforme d’évaluation indépendante Artificial Analysis présente sur des pages distinctes ses résultats pour la version générale de Step 5 et pour Step 5 Preview, la version de septembre 2026 désormais obsolète.[5][6] Au 3 décembre 2026, Step 5 obtenait un score de 40 à l’indice d’intelligence d’Artificial Analysis (contre 29 pour Step 5 Preview) et une vitesse de génération de 112 jetons par seconde (contre 78). Le délai avant le premier jeton de réponse était de 27,67 secondes (contre 51,31), la durée moyenne d’une tâche de 7,9 minutes (contre 24,1) et le coût moyen d’évaluation de 1,48 $ par tâche (contre 3,94 $). Sur l’ensemble des tests, Step 5 a généré 79,8 millions de jetons, contre 129 millions pour Step 5 Preview.[5][6]

L’accès au service via l’API de StepFun et la diffusion de poids téléchargeables relèvent de deux modalités distinctes. Artificial Analysis répertorie Step 5 Preview comme un modèle à poids ouverts publié en septembre 2026. Au 3 décembre 2026, le calendrier précis de finalisation et les conditions de licence des fichiers de poids téléchargeables de la version générale de Step 5, ainsi que les évaluations externes à long terme, restent à confirmer.[2][5][6]

## Questions fréquentes

### Quelles sont la fenêtre de contexte, la limite de sortie et les modalités prises en charge par Step 5 ?

Step 5 (`step-5`) dispose d’une fenêtre de contexte d’un million de jetons et peut générer jusqu’à 64 000 jetons en sortie. Il accepte du texte, des images (jusqu’à 60 par requête) et des vidéos en entrée, et produit du texte en sortie. [2]

### Combien coûte l’utilisation de Step 5 via l’API ?

Au 3 décembre 2026, StepFun affiche pour Step 5 un tarif de 1,00 $ par million de jetons d’entrée absents du cache, de 0,10 $ par million de jetons d’entrée présents dans le cache et de 2,70 $ par million de jetons de sortie. Les jetons de raisonnement sont compris dans les jetons de sortie facturés. [3]

### Comment la version générale de Step 5 se compare-t-elle à Step 5 Preview selon Artificial Analysis ?

Au 3 décembre 2026, Artificial Analysis attribue à Step 5 un score de 40 à son indice d’intelligence, avec une vitesse de 112 jetons/s et un coût de 1,48 $ par tâche. Step 5 Preview, la version obsolète de septembre 2026, obtenait un score de 29, avec 78 jetons/s et un coût de 3,94 $ par tâche. [5][6]

### L’accès via l’API signifie-t-il que les poids téléchargeables de Step 5 ont été finalisés ?

L’accès via l’API et la diffusion publique des poids relèvent de deux modalités distinctes. Au 3 décembre 2026, Step 5 est accessible via l’API de StepFun. Le calendrier définitif de mise à disposition du public et les conditions de diffusion des poids téléchargeables de la version générale restent à confirmer dans la documentation examinée. [2][6]

## Phrases citables

- Step 5 (`step-5`) est le modèle de raisonnement multimodal phare de StepFun. Il offre une fenêtre de contexte d’un million de jetons, génère jusqu’à 64 000 jetons en sortie et accepte du texte, des images et des vidéos en entrée. [2]
- Step 5 accepte jusqu’à 60 images par requête, ainsi que des vidéos aux formats MP4, QuickTime ou Matroska, transmises par URL, encodées en Base64 ou référencées via l’API Files. [2]
- Au 3 décembre 2026, StepFun facture `step-5` à raison de 1,00 $ par million de jetons d’entrée absents du cache, de 0,10 $ par million de jetons d’entrée présents dans le cache et de 2,70 $ par million de jetons de sortie. [3]
- Le rapport technique de StepFun sur Step 5 Preview décrit une architecture de 92 blocs Transformer qui intercale des couches Gated Sliding Window Attention et des couches d’attention globale clairsemée utilisant Sparse GQA. [7]
- Au 3 décembre 2026, Artificial Analysis attribue à Step 5 un score de 40 à son indice d’intelligence, avec une vitesse de génération de 112 jetons/s et un coût moyen de 1,48 $ par tâche. [5]
- Par rapport à Step 5 Preview, la version obsolète de septembre 2026 (score de 29 à l’indice d’intelligence, 78 jetons/s, 24,1 minutes par tâche), Step 5 a ramené la durée moyenne d’une tâche à 7,9 minutes et le volume total de texte généré de 129 millions à 79,8 millions de jetons. [5][6]

## Chronologie

- 2026-09: StepFun publie Step 5 Preview, doté d’une architecture de 92 blocs qui combine Gated Sliding Window Attention et Sparse GQA. [6][7]
- 2026-12: StepFun lance sur sa plateforme la version générale de Step 5 (`step-5`), dotée d’un contexte multimodal d’un million de jetons, avec de nouveaux résultats d’évaluation d’Artificial Analysis. [1][2][5]

## Sources

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (consulté 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (consulté 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (consulté 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (consulté 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (consulté 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (consulté 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (consulté 2026-12-03; tier 3: official site)

## Citer cette page

Mimirwiki. "Step 5." Version 2e9cffaf, 2026-12-03. https://mimirwiki.com/fr/wiki/step-5

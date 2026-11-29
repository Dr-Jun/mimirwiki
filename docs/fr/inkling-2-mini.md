---
title: "Inkling 2 Mini"
subtitle: "Modèle open-weight de vision et langage à mélange d'experts en boucle (Mixture-of-Experts) de Thinking Machines Lab, conçu pour l'inférence locale sur ordinateur portable et station de travail"
canonical_url: https://mimirwiki.com/fr/wiki/inkling-2-mini
language: fr
page_class: entity
revision_sha256: c5295143dc3be7b1bad8c553df7228835f47d9dafd9187da09da90102558c0d8
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/fr/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/fr/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/fr/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  ja: https://mimirwiki.com/ja/wiki/inkling-2-mini
  zh: https://mimirwiki.com/zh/wiki/inkling-2-mini
  es: https://mimirwiki.com/es/wiki/inkling-2-mini
  de: https://mimirwiki.com/de/wiki/inkling-2-mini
  pt: https://mimirwiki.com/pt/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  it: https://mimirwiki.com/it/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Publié le 20 novembre 2026 sous licence Apache 2.0, Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) est un modèle de vision et langage à mélange d'experts en boucle de 26,4 milliards de paramètres, doté d'une fenêtre de contexte de 1 million de jetons. En parcourant ses 12 couches centrales trois fois par jeton (48 passages logiques de couches, 3,4 milliards de paramètres actifs uniques, 5,4 milliards d'activations effectives) et en s'entraînant nativement en NVFP4 sur 4 bits et en MXFP8 sur 8 bits (encombrement d'environ 20 Go), il fonctionne hors ligne sur des ordinateurs portables grand public. Il obtient 48,2 % sur DeepSWE v1.1, 79,2 % sur SWE-bench Verified et 20,1 sur l'Artificial Analysis Intelligence Index v5.0.

Inkling 2 Mini est un modèle open-weight de vision et langage publié le 20 novembre 2026 par Thinking Machines Lab, entreprise de recherche en intelligence artificielle dirigée par Mira Murati, ancienne directrice technique d'OpenAI (OpenAI). Reposant sur une architecture Transformer à mélange d'experts (MoE) en boucle de 24 couches, dotée de 26,4 milliards de paramètres au total, le modèle exécute ses 12 couches centrales trois fois par jeton. Il atteint ainsi 48 applications effectives de couches et 5,4 milliards d'activations de poids effectives par jeton, à partir de 3,4 milliards de paramètres actifs uniques. Il fonctionne localement avec un encombrement d'environ 20 Go en précision mixte (NVFP4/MXFP8), sous licence Apache 2.0.

**Aussi connu sous le nom de:** Inkling 2 Mini, Thinking Machines Lab, Transformeur en boucle (Looped Transformer), Mélange d'experts (Mixture-of-Experts), IA à poids ouverts (Open-Weight AI), LLM local (Local LLM)

## Faits clés

- **Release Date & License:** November 20, 2026; Apache 2.0 (with Acceptable Use Policy) [1]
- **Architecture:** 24-layer Looped MoE (48 layer visits; 8 of 128 SwiGLU experts routed) [2]
- **Parameter Counts:** 26.4B total, 3.4B unique active, 5.4B effective activations per token [1]
- **Native Precision & Footprint:** NVFP4 (first 20 layers) + MXFP8 (last 4 layers); ~20 GB checkpoint (17.5 GB 4-bit GGUF) [3]
- **Benchmark Highlights:** 48.2% DeepSWE v1.1, 79.2% SWE-bench Verified, 77.9% SWE-bench Pro v2 Hard, 20.1 AAv5 [1]

## Informations de base

- **Développeur:** Thinking Machines Lab [1]
- **Date de publication:** 20 novembre 2026 [1]
- **Identifiant du modèle:** thinkingmachines/Inkling-2-Mini [2]
- **Modèle de recherche associé:** thinkingmachines/TML-d24-varloop-research (boucles variables de 1 à 5 passages) [2]
- **Architecture:** Transformer à mélange d'experts (MoE) parcimonieux en boucle (24 couches physiques / 48 couches logiques) [2]
- **Paramètres:** 26,4 Md au total / 3,4 Md uniques actifs / 5,4 Md d'activations de poids effectives par jeton [1]
- **Fenêtre de contexte:** 1 000 000 de jetons [5]
- **Modalités:** Entrée texte et image ; sortie texte [5]
- **Précision numérique:** NVFP4 native (couches 0 à 19) et MXFP8 (couches 20 à 23) [1]
- **Besoins en mémoire:** Point de contrôle natif d'environ 20 Go (32 Go de RAM/VRAM recommandés ; 17 à 18 Go pour le GGUF 4 bits) [5]
- **Tarification de l'API de référence:** 0,15 $ / 1 M de jetons en entrée ; 0,50 $ / 1 M en sortie ; 0,015 $ / 1 M en cache hit (sur Tinker) [4]
- **Licence:** Apache 2.0 (accompagnée de la politique d'utilisation acceptable du modèle) [5]

## Présentation et architecture Transformer à mélange d'experts en boucle

Thinking Machines Lab, entreprise de recherche en intelligence artificielle basée à San Francisco, fondée et dirigée par Mira Murati, ancienne directrice technique d'OpenAI (OpenAI), a publié Inkling 2 Mini le 20 novembre 2026. Il s'agit d'un modèle open-weight de vision et langage conçu pour les ordinateurs portables, les stations de travail de bureau et les agents de programmation autonomes.[1][3] Dérivé de la trajectoire de mise à l'échelle prédictive principale de Thinking Machines et positionné sous le modèle plus grand Inkling 2 Small, Inkling 2 Mini est distribué sous licence Apache 2.0, accompagnée d'une politique d'utilisation acceptable du modèle. Il accepte en entrée du texte et des images sur une fenêtre de contexte de 1 million de jetons.[1][2][5]

Plutôt que de s'appuyer uniquement sur de longues chaînes de pensée externalisées sous forme de texte (chain-of-thought, CoT) ou sur des nombres de paramètres plus élevés, Inkling 2 Mini introduit une conception de Transformer à mélange d'experts (MoE) en boucle.[1][2][3] Le décodeur de texte comprend 24 couches physiques avec une dimension cachée de 2 304 (la moitié de la largeur de 4 608 d'Inkling 2 Small) et une largeur intermédiaire d'experts de 1 152. Chaque jeton est routé vers 8 experts SwiGLU sur 128 à chaque passage de couche (contre 8 sur 384 pour Inkling 2 Small).[2] Les 24 couches physiques sont organisées en quatre blocs de six couches, qui exécutent 48 passages logiques de couches par jeton :[1][2]

- **Bloc de prélude (couches 0 à 5)** : exécuté une fois par jeton pour projeter les plongements dans des représentations internes.[1][2]
- **Blocs centraux en boucle (couches 6 à 17)** : les deux blocs médians de six couches exécutent trois passages consécutifs par jeton en partageant les mêmes poids stockés (`6 + 3 * 12 + 6 = 48` applications de couches).[1][2] Dans des études internes de mise à l'échelle portant sur 28 évaluations, la mise en boucle des 12 couches centrales a surpassé la mise en boucle des 12 couches finales sur 27 tâches. Elle a procuré un gain de perte à calcul équivalent de 1,51x à 1,91x à l'étape d'entraînement 2 000, et un modèle de référence sans boucle aurait eu besoin de 140 % de calcul d'inférence supplémentaire pour égaler sa perte sur des traces agentiques de 512 000 jetons.[1][3]
- **Bloc final (couches 18 à 23)** : exécuté une fois par jeton pour décoder la représentation interne affinée.[1][2]

Chaque bloc de six couches comprend cinq couches d'attention à fenêtre glissante (fenêtre locale de 1 024 jetons) et une couche d'attention complète dotée de convolutions courtes dynamiques sur les clés et les valeurs, de 24 têtes de requête, de 8 têtes clé-valeur, de logits de position relative appris, d'un « puits d'attention » (attention sink) appris et d'une porte de sortie.[2] Bien que les trois passages sur les couches 6 à 17 réutilisent les mêmes poids, chacun des 48 passages conserve son propre cache KV et son propre état de convolution courte.[2] Pour transmettre l'information d'une itération à la suivante, Inkling 2 Mini met en œuvre des résidus d'attention, reprenant la formulation de Kimi Team de 2026. Chaque passage du cœur en boucle commence par la sortie du bloc de prélude, tandis que les passages 2 et 3 accèdent aussi à deux blocs résiduels du passage précédent (« messages inter-passes ») via des requêtes apprises et quatre contrôleurs de portes de rang 64, qui intègrent ce message précédent dans les entrées de requête, de clé, de valeur et des MoE.[1][2]

Au total, Inkling 2 Mini contient 26,4 milliards de paramètres physiques, active 3,4 milliards de paramètres uniques en un seul passage (3,1 milliards de poids uniques par jeton de texte) et applique 5,4 milliards d'activations de poids effectives par jeton sur les trois passages de boucle.[1][4][5]

## Élagage d'experts, guérison par distillation et entraînement natif en NVFP4

Pour compresser une architecture de raisonnement de niveau frontière dans un encombrement d'environ 20 Go, compatible avec la mémoire d'un ordinateur portable grand public, Thinking Machines a modifié son pipeline d'entraînement principal par un élagage d'experts en cours d'entraînement intermédiaire et un entraînement natif en basse précision :[1][3]

1. **Élagage des deux tiers des experts et guérison par distillation** : à partir d'un point de contrôle principal plus large, de 384 experts par couche, Thinking Machines a élagué les deux tiers des experts pour n'en conserver que 128 par couche.[1][2][3] Le réseau élagué a ensuite été « guéri » par distillation de 1 billion de jetons issus d'un modèle Inkling interne plus grand, suivie d'un réglage fin supervisé (SFT) et de 2,2 billions de jetons d'apprentissage par renforcement (RL).[3] 2. **Précision native NVFP4 et MXFP8** : plutôt que de recourir à une quantification post-entraînement susceptible de dégrader la précision du codage agentique, Thinking Machines a entraîné et déployé nativement les 20 premières couches physiques en NVFP4 sur 4 bits, et les quatre dernières couches en MXFP8 sur 8 bits.[1][3] Comme les poids distribués correspondent au format numérique utilisé pendant l'entraînement, le point de contrôle en précision mixte requiert environ 20 Go de mémoire sans perte liée à une quantification post-entraînement.[3][5] 3. **Effort de raisonnement numérique configurable** : le template de chat du modèle accepte un paramètre `reasoning_effort`, exprimé soit par un palier nommé, soit par un flottant continu compris entre `0.0` et `0.99`, injecté dans le prompt sous forme de message système : `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, valeur par défaut), `xhigh` (`0.99`) et `max` (`0.99`).[2] Même au réglage minimal, le raisonnement interne n'est pas totalement désactivé.[5]

## Performances sur les benchmarks et efficacité énergétique

Sur 48 benchmarks standardisés comparant des modèles open-weight de moins de 100 milliards de paramètres (dont le modèle dense Qwen3.8-27B d'Alibaba, Gemma 4 31B de Google DeepMind, Muse Glimmer de Meta et Nemotron 3.5 Super VL de NVIDIA, qui compte 124,5 milliards de paramètres), Inkling 2 Mini s'est classé premier dans 32 évaluations.[1][2] Sur l'Artificial Analysis Intelligence Index v5.0 (AAv5), Inkling 2 Mini a obtenu 20,1, à égalité avec le modèle dense Qwen3.8-27B. Il utilise pourtant environ 5 fois moins de paramètres actifs, 2,8 fois moins de calcul total (paramètres actifs multipliés par le nombre de jetons), met 4 fois moins de temps réel par tâche (9,0 minutes contre 38,2 minutes) et coûte 6 fois moins par tâche (0,59 $ contre 3,53 $), aux tarifs de l'API Tinker de Thinking Machines : 0,15 $ par million de jetons en entrée, 0,50 $ par million en sortie et 0,015 $ par million de jetons en cache hit.[1][3][4]

| Benchmark | Catégorie | Inkling 2 Mini (5,4 Md eff. / 26,4 Md) | Qwen3.8-27B (27 Md, dense) | Gemma 4 31B (30,7 Md, dense) | Muse Glimmer (30 Md, dense) | Nemotron 3.5 Super VL (12 Md / 124,5 Md) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Intelligence globale | 20,1 (1er, ex aequo) | 20,1 (1er, ex aequo) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Entreprise globale / codage | 46,5 % | - | - | - | 29,8 % |
| DeepSWE v1.1 | Génie logiciel agentique | 48,2 % | 42,2 % | 0,3 % | 4,4 % | 24,7 % |
| SWE-bench Pro v2 (Hard) | Génie logiciel difficile (51 tâches) | 77,9 % | 73,8 % | 14,2 % | 44,3 % | 44,1 % |
| SWE-bench Verified | Génie logiciel en bash uniquement | 79,2 % | 77,8 % | 46,1 % | 76,0 % | 71,1 % |
| FrontierCode v2.0 | Fusion de pull requests open source | 15,1 % | 14,9 % | 0,0 % | 1,5 % | 6,1 % |
| Terminal Bench v4.0 | Exécution d'agent en terminal | 5,6 % (1er, ex aequo) | 5,6 % (1er, ex aequo) | 0,0 % | 0,5 % | 0,0 % |
| BrowseComp | Navigation web agentique (avec compaction) | 79,0 % | 61,6 % | 37,0 % | 63,9 % | 78,9 % |
| DeepSearchQA | Questions-réponses par recherche approfondie | 85,3 % | 79,7 % | 61,7 % | 74,6 % | 77,7 % |
| MCP Atlas Public | Utilisation d'outils via le Model Context Protocol | 82,7 % | 77,3 % | 54,2 % | 75,5 % | 67,7 % |
| OmniDocBench v1.6 | Compréhension visuelle de documents | 92,8 % | 91,5 % | 82,5 % | 90,4 % | 77,9 % |
| LongBench v2 | Raisonnement sur contexte long | 66,9 % | 52,3 % | 52,9 % | 33,1 % | 62,1 % |
| AA-Omniscience v1.1 | Factualité paramétrique / non-hallucination | -8,6 (63,4 %) | -6,4 (71,4 %) | -48,5 (14,5 %) | -32,2 (16,4 %) | -2,9 (69,5 %) |

Lors de tests d'efficacité énergétique menés par des chercheurs du laboratoire Hazy Research de l'université Stanford (Stanford University) et du Scaling Intelligence Lab, selon la méthodologie Intelligence per Watt sur un NVIDIA DGX Spark (128 Go), Inkling 2 Mini (en précision MXFP8 avec un effort de raisonnement faible) a atteint 0,703 intelligence par joule. Il devance Qwen3.6-35B-A3B (0,430 en NVFP4), Gemma-4-26B-A4B (0,159 en NVFP4) et Qwen3.5-27B (0,036 en INT4).[1][3]

Comme la mise en boucle augmente le calcul de raisonnement séquentiel par jeton sans accroître le nombre total de paramètres stockés, le rappel factuel paramétrique reste limité par sa capacité de 26,4 milliards de poids. Sur AA-Omniscience v1.1, Inkling 2 Mini obtient -8,6 avec un taux de non-hallucination de 63,4 %, et se situe en retrait par rapport aux modèles plus denses lorsque les outils de recherche sont désactivés.[1][3] Il est également en retrait face à Qwen3.8-27B sur les contraintes conversationnelles multi-tours (50,0 % sur MultiChallenge et 33,4 % sur ComplexConstraints v1.1). Il peut en outre présenter des boucles de raisonnement répétitives lors de sessions de débogage prolongées.[1][5]

## Surveillabilité de la chaîne de pensée et recherche sur les boucles variables

Une question centrale de sécurité de l'IA concernant les transformeurs en boucle est de savoir si l'exécution de plusieurs passages récurrents en interne, dans l'espace latent, réduit la surveillabilité (monitorability) de la chaîne de pensée (CoT). Le modèle pourrait en effet raisonner sans exprimer ses pensées sous forme de texte.[1][3] Pour permettre des recherches systématiques sur la supervision, Thinking Machines a publié un point de contrôle de recherche à boucle variable, `thinkingmachines/TML-d24-varloop-research`. Il est entraîné pour exécuter entre 1 et 5 passages sur les 12 couches centrales, configurables à l'inférence via `text_config={"loop_num_passes": N}`. L'entreprise s'est associée au National Deep Inference Fabric (NDIF) et à Goodfire pour des études d'interprétabilité mécaniste.[1][2][3]

Dans les expériences de surveillabilité menées par Thinking Machines sur ce modèle à boucle variable :[1][3]

- **Extension de l'horizon de raisonnement sans CoT latent** : lorsque la production de jetons de chaîne de pensée visibles est interdite, l'horizon temporel effectif de la tâche du modèle a plus que doublé, passant de 16 secondes avec 1 passage de boucle à 37 secondes avec 3 passages. Sa précision sur les tâches de raisonnement sériel a continué de progresser jusqu'à 10 passages de boucle, soit le double de la profondeur maximale observée pendant l'entraînement.[1][3]
- **Compression du CoT et lisibilité** : à mesure que la profondeur de boucle augmentait, les transcriptions visibles de la chaîne de pensée sont devenues plus de 50 % plus courtes. Pourtant, les moniteurs humains comme automatisés ont constaté que les traces de CoT restantes demeuraient lisibles et fidèles.[1][3]
- **Évaluations de sabotage et de mauvais comportements** : l'ajout de passages de boucle récurrents n'a produit aucune hausse du sabotage agentique dissimulé sur le benchmark de contrôle LinuxArena.[1][3] Lors d'évaluations internes de sécurité, Inkling 2 Mini a enregistré des taux plus faibles de mauvais comportements généraux (9,8 %), de mauvais comportements dissimulés (8,3 %) et d'actions destructrices (10,2 %) que Gemma 4 31B, Muse Glimmer, Qwen3.8-27B et Nemotron 3.5 Super VL. Il a obtenu 89,5 % sur FORTRESS (adversarial) et 97,8 % sur StrongREJECT.[1]

## Déploiement local, configuration matérielle et écosystème d'exécution

Inkling 2 Mini a été lancé avec une prise en charge de l'inférence dès le premier jour, sur les environnements cloud comme locaux. Cela inclut la plateforme Tinker de Thinking Machines, `transformers` de Hugging Face (`AutoModelForMultimodalLM`), `llama.cpp` et Llama App, LM Studio, Unsloth Desktop, MLX sur Apple Silicon, Ollama, EXO, et SGLang pour les GPU de centres de données, ainsi qu'un modèle de brouillon DSpark pour le décodage spéculatif.[1][2][3][5][6] Thinking Machines a démontré le modèle fonctionnant entièrement hors ligne, en mode avion, sur un MacBook Pro Apple M5 Pro (48 Go de mémoire unifiée). Il y a créé en quelques minutes un simulateur de vol 3D jouable, tout en alimentant simultanément 20 villageois IA autonomes et persistants dans la simulation de ville « Thinkyville ».[1][3]

| Quantification / format | Taille de fichier approximative | RAM / VRAM minimale | Remarques et compatibilité d'exécution |
| --- | --- | --- | --- |
| Mixte en amont (NVFP4 + MXFP8) | ~20,0 Go | 32 Go recommandés | Précision d'entraînement native ; idéal pour les Mac Apple Silicon de 32 Go et plus, ou les GPU disposant de 32 Go de VRAM et plus |
| GGUF 8 bits (`UD-Q8_K_XL` / `Q8_0`) | ~24,0 Go | 24 Go | Équivalent sans perte à la pleine précision pour llama.cpp et Unsloth |
| GGUF 4 bits (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 à 17,6 Go | 17 à 18 Go | Quantification GGUF locale recommandée ; nécessite environ 18 Go de mémoire système |
| GGUF dynamique 3 bits / 2 bits / 1 bit | 9,0 à 15,0 Go | 9 à 15 Go | GGUF dynamiques Unsloth 3.0 pour les ordinateurs portables grand public de 16 Go |
| Projecteur de vision (`mmproj-F16.gguf`) | +639 Mo | +0,7 Go | Projecteur complémentaire requis pour les entrées multimodales d'images et de documents en GGUF |

Pour une exécution locale en GGUF avec `llama.cpp` ou Unsloth, les paramètres d'échantillonnage recommandés sont `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` et `min_p = 0.0`. Il faut utiliser un build prenant en charge la disposition des couches en boucle et les échelles NVFP4 par expert, comme `ggml-org/Inkling-2-Mini-GGUF` ou `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Questions fréquentes

### Comment fonctionne l'architecture Transformer en boucle d'Inkling 2 Mini ?

Au lieu de faire passer chaque jeton une seule fois à travers ses 24 couches physiques, Inkling 2 Mini divise son décodeur en quatre blocs de six couches. Le premier bloc (couches 0 à 5) s'exécute une fois, les deux blocs médians (couches 6 à 17) s'exécutent trois fois en boucle en réutilisant les mêmes poids stockés, et le bloc final (couches 18 à 23) s'exécute une fois. Des messages de résidus d'attention contrôlés par des portes transmettent l'information intermédiaire d'une itération de boucle à la suivante. Le résultat est 48 applications de couches et 5,4 milliards d'activations de poids effectives par jeton, pour seulement 24 couches stockées (26,4 milliards de paramètres au total, 3,4 milliards de paramètres actifs uniques). [2]

### Quel matériel faut-il pour exécuter Inkling 2 Mini en local ?

Le point de contrôle en précision mixte (entraîné nativement en NVFP4 sur 4 bits et en MXFP8 sur 8 bits) pèse environ 20 Go. Thinking Machines Lab recommande au minimum 32 Go de mémoire unifiée sur les Mac Apple Silicon, ou 32 Go de VRAM sur GPU. Avec les quantifications GGUF sur 4 bits (comme UD-Q4_K_XL ou IQ4_NL, d'environ 17,5 à 17,6 Go) dans LM Studio, llama.cpp ou Unsloth Desktop, le modèle peut fonctionner sur des systèmes disposant de 16 à 18 Go de RAM. Le GGUF sans perte sur 8 bits exige, lui, 24 Go. [5]

### Comment Inkling 2 Mini se compare-t-il à Qwen3.8-27B ?

Sur l'Artificial Analysis Intelligence Index v5.0, Inkling 2 Mini fait jeu égal avec le modèle dense Qwen3.8-27B d'Alibaba, avec un score de 20,1. Il le surpasse sur des benchmarks de codage et de recherche agentiques, notamment DeepSWE v1.1 (48,2 % contre 42,2 %), SWE-bench Verified (79,2 % contre 77,8 %) et BrowseComp (79,0 % contre 61,6 %). Comme Inkling 2 Mini n'active que 5,4 milliards de paramètres effectifs par jeton, contre 27 milliards pour le modèle dense Qwen, il utilise environ 2,8 fois moins de calcul. Il termine les tâches de l'Intelligence Index 4 fois plus vite (9,0 contre 38,2 minutes) et coûte 6 fois moins par tâche (0,59 $ contre 3,53 $). En revanche, Qwen3.8-27B obtient de meilleurs résultats sur le rappel factuel paramétrique sans outils (AA-Omniscience) et sur les instructions de conversation à contraintes multiples. [4]

### Qu'est-ce que le modèle TML-d24-varloop-research publié avec Inkling 2 Mini ?

TML-d24-varloop-research est un point de contrôle de recherche open-weight qui partage l'architecture MoE de 24 couches d'Inkling 2 Mini. Il a été entraîné à accepter un nombre variable de passages (de 1 à 5, et testé jusqu'à 10) sur ses 12 couches centrales, via le paramètre de configuration loop_num_passes. Thinking Machines Lab l'a publié afin que les chercheurs en sécurité et en interprétabilité puissent mesurer l'effet de la boucle latente récurrente sur la longueur de la chaîne de pensée, sa surveillabilité et la profondeur du raisonnement. [2]

## Phrases citables

- Thinking Machines Lab a publié Inkling 2 Mini le 20 novembre 2026, sous licence Apache 2.0, comme modèle de vision et langage à mélange d'experts en boucle de 26,4 milliards de paramètres, prenant en charge une fenêtre de contexte de 1 million de jetons. [1][2][5]
- Les 24 couches physiques du décodeur d'Inkling 2 Mini exécutent 48 passages logiques de couches par jeton : les couches 0 à 5 s'exécutent une fois, les couches 6 à 17 tournent trois fois en boucle avec des poids partagés et des messages de résidus d'attention inter-passes, et les couches 18 à 23 s'exécutent une fois. Cela donne 3,4 milliards de paramètres actifs uniques et 5,4 milliards d'activations de poids effectives par jeton. [1][2][5]
- Le modèle a été compressé en élaguant les deux tiers de ses experts (de 384 à 128 par couche), en distillant 1 billion de jetons de guérison depuis un modèle Inkling plus grand, suivis de 2,2 billions de jetons de RL, et en entraînant nativement les 20 premières couches en NVFP4 et les 4 dernières en MXFP8, pour un encombrement d'environ 20 Go. [1][2][3]
- Sur les évaluations standardisées, Inkling 2 Mini devance tous les modèles open-weight de moins de 100 milliards de paramètres sur DeepSWE v1.1 (48,2 %), SWE-bench Pro v2 Hard (77,9 %), SWE-bench Verified (79,2 %), BrowseComp (79,0 %), DeepSearchQA (85,3 %) et OmniDocBench v1.6 (92,8 %), tout en faisant jeu égal avec Qwen3.8-27B à 20,1 sur l'Artificial Analysis Intelligence Index v5.0. [1][3][4]
- Lors de l'évaluation Intelligence per Watt de l'université Stanford sur un NVIDIA DGX Spark, Inkling 2 Mini a obtenu 0,703 intelligence par joule, devant Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) et Qwen3.5-27B (0,036). [1][3]
- Les expériences sur le point de contrôle à boucle variable compagnon (TML-d24-varloop-research) ont montré qu'augmenter les passages de boucle de 1 à 3 portait l'horizon de raisonnement sans CoT du modèle de 16 à 37 secondes, tout en préservant la lisibilité de la chaîne de pensée, sans hausse du sabotage agentique. [1][2][3]

## Chronologie

- 2018: Dehghani et al. publient Universal Transformers, qui pose les concepts fondateurs des transformeurs récurrents à poids partagés, cités par Thinking Machines Lab. [1]
- 2026-11-20: Thinking Machines Lab publie Inkling 2 Mini et le point de contrôle compagnon TML-d24-varloop-research sous licence Apache 2.0, avec une prise en charge dès le premier jour dans Transformers, llama.cpp, MLX, SGLang, LM Studio et Unsloth. [1]
- 2026-11-21: Des analyses indépendantes de benchmarks confirment qu'Inkling 2 Mini se situe sur la frontière de Pareto de l'Artificial Analysis Intelligence Index v5.0, avec un score de 20,1. [3]

## Sources

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. publié 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (consulté 2026-11-23; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. publié 2026-11-20. https://huggingface.co/blog/inkling2mini (consulté 2026-11-23; tier 3: official site)
3. Thinking Machines wows with Inkling 2 Mini looped transformer model that runs locally on laptops. VentureBeat. publié 2026-11-21. https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops (consulté 2026-11-23; tier 2: academic or news)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. publié 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (consulté 2026-11-23; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (consulté 2026-11-23; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Inkling 2 Mini." Version c5295143, 2026-11-23. https://mimirwiki.com/fr/wiki/inkling-2-mini

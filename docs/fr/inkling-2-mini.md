---
title: "Inkling 2 Mini"
subtitle: "Modèle vision-langage à poids ouverts de Thinking Machines Lab, doté d'un mélange d'experts à exécution en boucle et conçu pour l'inférence locale sur ordinateur portable ou station de travail"
canonical_url: https://mimirwiki.com/fr/wiki/inkling-2-mini
language: fr
page_class: entity
revision_sha256: 1dc8f684f8c14655a5e942518b149bd16229a704aa189297e73350a1b9d4aa3f
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> Publié le 20 novembre 2026 sous licence Apache 2.0, Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) est un modèle vision-langage MoE à exécution en boucle doté de 26,4 milliards de paramètres, dont 3,4 milliards de paramètres actifs distincts, pour 5,4 milliards d'activations effectives par jeton et un contexte d'un million de jetons. Entraîné nativement en NVFP4/MXFP8 (environ 20 Go), il obtient 48,2 % à DeepSWE v1.1 et 20,1 à AAv5. Les déploiements communautaires comprennent la configuration DGX Spark TensorFold v3 de Mia's AI Lab et une quantification EXL3 de 10,10 Go à 2,5 bits par poids.

Inkling 2 Mini est un modèle vision-langage à poids ouverts publié le 20 novembre 2026 par Thinking Machines Lab, une société de recherche en intelligence artificielle dirigée par Mira Murati, ancienne directrice technique d'OpenAI. Fondé sur une architecture Transformer à mélange d'experts (MoE) de 24 couches et doté de 26,4 milliards de paramètres au total, le modèle exécute trois fois ses 12 couches centrales pour chaque jeton. Il applique ainsi 48 couches et active effectivement 5,4 milliards de poids par jeton à partir de 3,4 milliards de paramètres actifs distincts. Distribué sous licence Apache 2.0, il s'exécute localement avec une empreinte mémoire d'environ 20 Go en précision mixte (NVFP4/MXFP8).

**Aussi connu sous le nom de:** Inkling 2 Mini, Thinking Machines Lab, Transformer à exécution en boucle, Mélange d'experts, IA à poids ouverts, Grand modèle de langage local

## Faits clés

- **Date de publication et licence:** 20 novembre 2026, licence Apache 2.0 assortie d'une politique d'utilisation acceptable [1]
- **Architecture:** MoE à exécution en boucle de 24 couches (48 applications de couches, 8 experts SwiGLU sélectionnés sur 128) [2]
- **Nombre de paramètres:** 26,4 milliards au total, 3,4 milliards de paramètres actifs distincts et 5,4 milliards d'activations effectives de poids par jeton [1]
- **Précision native et empreinte mémoire:** NVFP4 pour les 20 premières couches et MXFP8 pour les 4 dernières. Point de contrôle d'environ 20 Go (17,5 Go en GGUF 4 bits) [3]
- **Principaux résultats d'évaluation:** 48,2 % à DeepSWE v1.1, 79,2 % à SWE-bench Verified, 77,9 % à SWE-bench Pro v2 (Hard) et 20,1 à AAv5 [1]

## Informations de base

- **Développeur:** Thinking Machines Lab [1]
- **Date de publication:** 20 novembre 2026 [1]
- **Identifiant du modèle:** thinkingmachines/Inkling-2-Mini [2]
- **Modèle de recherche associé:** thinkingmachines/TML-d24-varloop-research (de 1 à 5 passages dans la boucle) [2]
- **Architecture:** Transformer à mélange d'experts parcimonieux et à exécution en boucle (24 couches physiques et 48 couches logiques) [2]
- **Paramètres:** 26,4 milliards au total, 3,4 milliards de paramètres actifs distincts et 5,4 milliards d'activations effectives de poids par jeton [1]
- **Fenêtre de contexte:** 1 000 000 de jetons [5]
- **Modalités:** Entrée sous forme de texte et d'images, sortie sous forme de texte [5]
- **Précision numérique:** NVFP4 natif pour les couches 0 à 19 et MXFP8 natif pour les couches 20 à 23 [1]
- **Mémoire requise:** Point de contrôle natif d'environ 20 Go (32 Go de RAM ou de VRAM recommandés, 17 à 18 Go pour le GGUF 4 bits) [5]
- **Tarifs de l'API officielle:** Sur Tinker, 0,15 $ par million de jetons en entrée, 0,50 $ par million de jetons en sortie et 0,015 $ par million de jetons servis depuis le cache [4]
- **Licence:** Apache 2.0, assortie d'une politique d'utilisation acceptable du modèle [5]

## Présentation et architecture à mélange d'experts avec exécution en boucle

Thinking Machines Lab, société de recherche en intelligence artificielle établie à San Francisco, fondée et dirigée par Mira Murati, ancienne directrice technique d'OpenAI, a publié Inkling 2 Mini le 20 novembre 2026. Ce modèle vision-langage à poids ouverts est conçu pour les ordinateurs portables, les stations de travail locales et les agents autonomes de programmation.[1][3] Issu de la gamme principale de modèles de Thinking Machines, dont la mise à l'échelle suit des prévisions, Inkling 2 Mini se situe en deçà du modèle plus volumineux Inkling 2 Small. Il est distribué sous licence Apache 2.0, assortie d'une politique d'utilisation acceptable du modèle, et accepte du texte et des images dans une fenêtre de contexte d'un million de jetons.[1][2][5]

Inkling 2 Mini introduit une architecture Transformer à mélange d'experts (MoE) avec exécution en boucle, en complément de deux approches courantes : la production de longues chaînes de raisonnement (CoT) sous forme de texte et l'augmentation du nombre de paramètres.[1][2][3] Le décodeur de texte compte 24 couches physiques, une dimension cachée de 2 304 (la moitié des 4 608 d'Inkling 2 Small) et une dimension intermédiaire de 1 152 par expert. À chaque application d'une couche, il achemine chaque jeton vers 8 des 128 experts SwiGLU, contre 8 experts sur 384 dans Inkling 2 Small.[2] Les 24 couches physiques sont réparties en quatre blocs de six couches, pour un total de 48 applications logiques de couches par jeton.[1][2]

- **Bloc initial (couches 0 à 5)**. Il s'exécute une fois par jeton pour projeter les plongements dans l'espace des représentations internes.[1][2]
- **Blocs centraux exécutés en boucle (couches 6 à 17)**. Les deux blocs centraux de six couches effectuent trois passages consécutifs par jeton en réutilisant les mêmes poids stockés (`6 + 3 * 12 + 6 = 48` applications de couches).[1][2] Lors d'études internes de mise à l'échelle couvrant 28 évaluations, la répétition des 12 couches centrales a donné de meilleurs résultats que celle des 12 dernières couches sur 27 tâches. À l'étape d'entraînement 2 000, elle a procuré, en termes de perte, un gain équivalent à un facteur de calcul de 1,51 à 1,91. Sur des traces d'agents de 512 000 jetons, le modèle de référence sans boucle a nécessité 140 % de calcul supplémentaire à l'inférence pour atteindre la même perte.[1][3]
- **Bloc final (couches 18 à 23)**. Il s'exécute une fois par jeton pour décoder la représentation interne affinée.[1][2]

Chaque bloc de six couches comprend cinq couches d'attention à fenêtre glissante (fenêtre locale de 1 024 jetons) et une couche d'attention globale. Cette dernière comporte de courtes convolutions dynamiques sur les clés et les valeurs, 24 têtes de requête, 8 têtes clé-valeur, des logits de position relative appris, un point d'ancrage de l'attention appris et une porte de sortie.[2] Les trois passages par les couches 6 à 17 réutilisent les mêmes poids, et chacune des 48 applications de couches conserve son propre cache de clés et de valeurs (cache KV) et son propre état de convolution courte.[2] Pour transmettre l'information entre les itérations, Inkling 2 Mini emploie des connexions résiduelles d'attention qui s'appuient sur la formulation proposée en 2026 par l'équipe de Kimi. Chaque passage dans les blocs centraux part de la sortie du bloc initial. Les deuxième et troisième passages appliquent aussi l'attention à deux blocs résiduels du passage précédent (« messages entre passages »). Des requêtes apprises et quatre contrôleurs de portes de rang 64 permettent d'intégrer le message précédent aux requêtes, aux clés, aux valeurs et aux entrées du MoE.[1][2]

Au total, Inkling 2 Mini contient 26,4 milliards de paramètres physiques. Il active 3,4 milliards de paramètres distincts lors d'un passage (3,1 milliards de poids distincts par jeton de texte) et cumule 5,4 milliards d'activations effectives de poids par jeton sur les trois passages de la boucle.[1][4][5]

## Élagage des experts, restauration par distillation et entraînement natif en NVFP4

Pour ramener l'empreinte mémoire d'une architecture de raisonnement de pointe à environ 20 Go et permettre son exécution sur des ordinateurs portables grand public, Thinking Machines a modifié son processus d'entraînement principal en élaguant des experts en cours d'entraînement et en utilisant nativement une précision à faible nombre de bits.[1][3]

1. **Élagage des deux tiers des experts et restauration par distillation**. À partir d'un point de contrôle plus large de sa gamme principale, qui comptait 384 experts par couche, Thinking Machines a supprimé deux tiers des experts pour en conserver 128 par couche.[1][2][3] Le réseau élagué a ensuite été restauré par distillation à partir d'un modèle interne Inkling plus volumineux, sur 1 000 milliards de jetons. Cette étape a été suivie d'un affinage supervisé (SFT), puis d'un apprentissage par renforcement (RL) sur 2 200 milliards de jetons.[3] 2. **Précision native NVFP4 et MXFP8**. Thinking Machines a entraîné et déployé les 20 premières couches physiques nativement en NVFP4 sur 4 bits et les quatre dernières en MXFP8 sur 8 bits. Cette approche évite la quantification après entraînement, qui peut dégrader la précision des agents de programmation.[1][3] Les poids distribués étant dans le format numérique utilisé pendant l'entraînement, le point de contrôle officiel en précision mixte nécessite environ 20 Go de mémoire, sans perte due à une quantification après entraînement.[3][5] 3. **Effort de raisonnement réglable numériquement**. Le gabarit de conversation du modèle accepte un paramètre `reasoning_effort` sous la forme d'un niveau prédéfini ou d'un nombre à virgule flottante compris entre `0.0` et `0.99`. La valeur est injectée dans l'invite sous forme de message système. Les niveaux sont `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, valeur par défaut), `xhigh` (`0.99`) et `max` (`0.99`).[2] Une part de raisonnement interne subsiste même au réglage minimal.[5]

## Résultats aux évaluations et efficacité énergétique

Sur 48 évaluations standardisées comparant des modèles à poids ouverts de moins de 100 milliards de paramètres, Inkling 2 Mini s'est classé premier dans 32 cas. Le comparatif incluait notamment le modèle dense Qwen3.8-27B d'Alibaba, Gemma 4 31B de Google DeepMind, Muse Glimmer de Meta et Nemotron 3.5 Super VL de NVIDIA, qui compte 124,5 milliards de paramètres.[1][2] Dans l'Artificial Analysis Intelligence Index v5.0 (AAv5), Inkling 2 Mini a obtenu 20,1, à égalité avec le modèle dense Qwen3.8-27B. Il a mobilisé environ un cinquième du nombre de paramètres actifs et divisé le volume total de calcul par 2,8 (paramètres actifs multipliés par le nombre de jetons). Le temps réel par tâche a été divisé par environ 4 (9,0 minutes contre 38,2) et le coût par environ 6 (0,59 $ contre 3,53 $, aux tarifs de l'API Tinker de Thinking Machines : 0,15 $ par million de jetons en entrée, 0,50 $ par million de jetons en sortie et 0,015 $ par million de jetons servis depuis le cache).[1][3][4]

| Évaluation | Catégorie | Inkling 2 Mini (5,4 Md eff. / 26,4 Md) | Qwen3.8-27B (27 Md, dense) | Gemma 4 31B (30,7 Md, dense) | Muse Glimmer (30 Md, dense) | Nemotron 3.5 Super VL (12 Md / 124,5 Md) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Intelligence globale | 20,1 (1er ex æquo) | 20,1 (1er ex æquo) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Score global sur les tâches d'entreprise et de programmation | 46,5 % | - | - | - | 29,8 % |
| DeepSWE v1.1 | Génie logiciel par des agents | 48,2 % | 42,2 % | 0,3 % | 4,4 % | 24,7 % |
| SWE-bench Pro v2 (Hard) | Génie logiciel, niveau difficile (51 tâches) | 77,9 % | 73,8 % | 14,2 % | 44,3 % | 44,1 % |
| SWE-bench Verified | Génie logiciel avec Bash uniquement | 79,2 % | 77,8 % | 46,1 % | 76,0 % | 71,1 % |
| FrontierCode v2.0 | Fusion de demandes d'intégration (PR) dans des projets open source | 15,1 % | 14,9 % | 0,0 % | 1,5 % | 6,1 % |
| Terminal Bench v4.0 | Exécution de tâches dans un terminal par des agents | 5,6 % (1er ex æquo) | 5,6 % (1er ex æquo) | 0,0 % | 0,5 % | 0,0 % |
| BrowseComp | Navigation web par des agents (avec compactage du contexte) | 79,0 % | 61,6 % | 37,0 % | 63,9 % | 78,9 % |
| DeepSearchQA | Réponses à des questions nécessitant des recherches approfondies | 85,3 % | 79,7 % | 61,7 % | 74,6 % | 77,7 % |
| MCP Atlas Public | Utilisation d'outils via le Model Context Protocol | 82,7 % | 77,3 % | 54,2 % | 75,5 % | 67,7 % |
| OmniDocBench v1.6 | Compréhension visuelle de documents | 92,8 % | 91,5 % | 82,5 % | 90,4 % | 77,9 % |
| LongBench v2 | Raisonnement en contexte long | 66,9 % | 52,3 % | 52,9 % | 33,1 % | 62,1 % |
| AA-Omniscience v1.1 | Exactitude des connaissances paramétriques et absence d'hallucinations | -8,6 (63,4 %) | -6,4 (71,4 %) | -48,5 (14,5 %) | -32,2 (16,4 %) | -2,9 (69,5 %) |

Lors de tests d'efficacité énergétique réalisés par des chercheurs du Hazy Research Lab et du Scaling Intelligence Lab de l'université Stanford selon la méthode Intelligence per Watt, Inkling 2 Mini, exécuté en MXFP8 avec un faible effort de raisonnement sur un NVIDIA DGX Spark (128 Go), a obtenu un score d'intelligence de 0,703 par joule. Il a devancé Qwen3.6-35B-A3B (0,430 en NVFP4), Gemma-4-26B-A4B (0,159 en NVFP4) et Qwen3.5-27B (0,036 en INT4).[1][3]

L'exécution en boucle augmente le calcul séquentiel consacré au raisonnement pour chaque jeton en conservant le même nombre total de paramètres stockés. La capacité du modèle à restituer des faits à partir de ses seuls paramètres reste donc limitée par ses 26,4 milliards de poids. À AA-Omniscience v1.1, Inkling 2 Mini obtient -8,6, avec un taux de réponses sans hallucination de 63,4 %, et reste derrière des modèles plus denses lorsque les outils de recherche sont désactivés.[1][3] Il est aussi devancé par Qwen3.8-27B dans le respect de contraintes au fil de plusieurs tours de conversation (50,0 % à MultiChallenge et 33,4 % à ComplexConstraints v1.1), et peut tomber dans des boucles de raisonnement répétitives lors de longues séances de débogage.[1][5]

## Surveillance des chaînes de raisonnement et recherche sur les boucles à profondeur variable

Une question centrale pour la sûreté des Transformers à exécution en boucle est de savoir si les passages récurrents effectués dans l'espace latent rendent les chaînes de raisonnement (CoT) plus difficiles à surveiller en permettant au modèle de raisonner sans transcrire ses étapes en texte.[1][3] Pour permettre des recherches systématiques sur la surveillance, Thinking Machines a publié un point de contrôle de recherche associé à profondeur de boucle variable, `thinkingmachines/TML-d24-varloop-research`. Le modèle a été entraîné à effectuer entre 1 et 5 passages dans les 12 couches centrales, un nombre réglable à l'inférence via `text_config={"loop_num_passes": N}`. La société a également établi des partenariats avec le National Deep Inference Fabric (NDIF) et Goodfire pour des études d'interprétabilité mécaniste.[1][2][3]

Les expériences de Thinking Machines sur la surveillance du modèle à profondeur de boucle variable ont donné les résultats suivants.[1][3]

- **Allongement de l'horizon de raisonnement latent sans CoT visible**. Lorsque le modèle ne pouvait pas produire de jetons visibles de chaîne de raisonnement, son horizon temporel effectif pour accomplir une tâche a plus que doublé, passant de 16 secondes avec un seul passage à 37 secondes avec trois passages. Sa précision sur les tâches de raisonnement séquentiel a continué de s'améliorer jusqu'à 10 passages, soit deux fois la profondeur maximale utilisée pendant l'entraînement.[1][3]
- **Compression et lisibilité des chaînes de raisonnement**. À mesure que la profondeur de la boucle augmentait, les transcriptions visibles des chaînes de raisonnement du modèle ont raccourci de plus de 50 %. Les évaluateurs humains et automatisés ont jugé que les traces restantes demeuraient lisibles et fidèles.[1][3]
- **Évaluation du sabotage et des comportements indésirables**. L'ajout de passages récurrents n'a fait apparaître aucune tendance à la hausse du sabotage dissimulé par les agents dans l'évaluation de contrôle LinuxArena.[1][3] Dans les évaluations internes de sûreté, Inkling 2 Mini a enregistré des taux de comportements indésirables en général (9,8 %), de comportements indésirables dissimulés (8,3 %) et d'actions destructrices (10,2 %) inférieurs à ceux de Gemma 4 31B, Muse Glimmer, Qwen3.8-27B et Nemotron 3.5 Super VL. Il a obtenu 89,5 % à FORTRESS (évaluation contradictoire) et 97,8 % à StrongREJECT.[1]

## Déploiement local, configuration matérielle et environnements d'exécution

Dès sa publication, Inkling 2 Mini était pris en charge pour l'inférence dans des environnements hébergés et locaux, notamment la plateforme Tinker de Thinking Machines, `transformers` de Hugging Face (`AutoModelForMultimodalLM`), `llama.cpp` et Llama App, LM Studio, Unsloth Desktop, MLX sur Apple Silicon, Ollama, EXO et SGLang pour les GPU de centres de données. Un modèle auxiliaire DSpark pour le décodage spéculatif était également disponible.[1][2][3][5][6] Thinking Machines a présenté une démonstration entièrement hors ligne, en mode avion, sur un MacBook Pro équipé d'une puce Apple M5 Pro et de 48 Go de mémoire unifiée. Le modèle y a créé en quelques minutes un simulateur de vol 3D jouable et piloté simultanément 20 villageois virtuels autonomes et persistants dans la simulation de ville « Thinkyville ».[1][3]

| Quantification ou format | Taille approximative du fichier | RAM ou VRAM minimale | Remarques et compatibilité |
| --- | --- | --- | --- |
| Version officielle en précision mixte (NVFP4 + MXFP8) | Environ 20,0 Go | 32 Go recommandés | Précision native d'entraînement, adaptée aux Mac Apple Silicon avec au moins 32 Go de mémoire ou aux GPU avec au moins 32 Go de VRAM |
| GGUF 8 bits (`UD-Q8_K_XL` / `Q8_0`) | Environ 24,0 Go | 24 Go | Équivalent sans perte à la pleine précision pour llama.cpp et Unsloth |
| GGUF 4 bits (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 à 17,6 Go | 17 à 18 Go | Quantification GGUF recommandée pour l'exécution locale, avec environ 18 Go de mémoire système |
| GGUF dynamique 3 bits, 2 bits ou 1 bit | 9,0 à 15,0 Go | 9 à 15 Go | Versions GGUF Unsloth Dynamic 3.0 pour les ordinateurs portables grand public équipés de 16 Go de mémoire |
| Projecteur visuel (`mmproj-F16.gguf`) | +639 Mo | +0,7 Go | Module de projection requis pour traiter des images et des documents en entrée au format GGUF |

Pour l'exécution locale au format GGUF dans `llama.cpp` ou Unsloth, les paramètres d'échantillonnage recommandés sont `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` et `min_p = 0.0`. Ils s'utilisent avec une version qui prend en charge l'organisation des couches en boucle et les facteurs d'échelle NVFP4 propres à chaque expert, comme `ggml-org/Inkling-2-Mini-GGUF` ou `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Déploiements communautaires d'Inkling 2 Mini sur DGX Spark avec TensorFold v3 et en EXL3 de 10,10 Go

Après la publication officielle d'**Inkling 2 Mini**, des éditeurs indépendants ont publié des configurations optimisées pour l'inférence locale et des points de contrôle dérivés et compressés. Ces versions illustrent la distinction entre les poids officiels, la taille des fichiers sur disque, la mémoire utilisée à l'exécution et le débit propre au matériel.[7][8][9][11]

- **NVIDIA DGX Spark avec le moteur TensorFold en Zig (Mia's AI Lab, configuration v3, 29 novembre 2026)**. La configuration cible un seul NVIDIA DGX Spark (GB10, 128 Go de mémoire unifiée) et utilise le moteur Zig/CUDA de TensorFold avec 49 correctifs, un cache KV en FP8, un traitement visuel natif en CUDA et le modèle auxiliaire de décodage spéculatif `Inkling-2-Mini-DFlash2` d'Inco AI, sur 8 flux simultanés de 262 144 jetons.[7][8][10] Dans les tests de génération de prose `sparkDash` de l'éditeur (température de 0,7, raisonnement activé, top_k à 20), la configuration a atteint **72,5 jetons/s** sur un flux, **229,9 jetons/s** au total sur 8 flux (30,5 jetons/s par flux) et **5 624,8 jetons/s** en préremplissage sur une invite de 32 000 jetons avec un point de contrôle dérivé local `Inkling-2-Mini-Derisked`. L'éditeur indique que le point de contrôle officiel par défaut atteint environ **69 jetons/s** sur un flux avec les mêmes réglages.[7][8]
- **Quantification dérivée EXL3 de 10,10 Go (`grant-ai/Inkling-2-Mini-EXL3`, mise à jour le 29 novembre 2026)**. Cette version compresse les experts du MoE de 26,4 milliards de paramètres en EXL3 à `2.49 bpw` (2,49 bits par poids) et intègre les poids des composants denses et visuels en Block-FP8 ainsi qu'un modèle auxiliaire DFlash2 en NVFP4. L'ensemble occupe **10,10 Go (9,41 Gio)**.[9][11] Dans les tests de l'éditeur sur un **M5 Ultra d'Apple Silicon (64 cœurs)**, avec le raisonnement activé, les débits de décodage annoncés sur un seul flux étaient de **259,8 jetons/s** pour le code, **156,5 jetons/s** pour la prose et **182,7 jetons/s** pour les résultats regroupés. Le débit total sur 8 flux était de **556,3 jetons/s** pour les résultats regroupés.[9]

La taille du point de contrôle compressé sur disque se distingue du pic de mémoire à l'exécution, qui comprend aussi les caches KV et les activations, dont la taille varie avec la longueur du contexte et le nombre de flux simultanés.[7][11] Au **30 novembre 2026**, la reproduction indépendante des résultats à matériel et invites identiques, les mesures des pics de mémoire à l'exécution et les comparaisons de qualité sur un large éventail de tâches restaient à confirmer pour ces versions dérivées.[8][9]

## Questions fréquentes

### Comment fonctionne l'architecture Transformer à exécution en boucle d'Inkling 2 Mini ?

Inkling 2 Mini répartit les 24 couches physiques de son décodeur en quatre blocs de six couches. Le premier bloc (couches 0 à 5) s'exécute une fois par jeton, les deux blocs centraux (couches 6 à 17) s'exécutent trois fois en boucle en réutilisant les mêmes poids stockés, puis le dernier bloc (couches 18 à 23) s'exécute une fois. Des messages transmis par des connexions résiduelles d'attention et modulés par des portes communiquent l'information intermédiaire d'une itération à l'autre. Le modèle atteint ainsi 48 applications de couches et 5,4 milliards d'activations effectives de poids par jeton en stockant 24 couches, soit 26,4 milliards de paramètres au total, dont 3,4 milliards de paramètres actifs distincts. [2]

### Quel matériel faut-il pour exécuter Inkling 2 Mini en local ?

Le point de contrôle officiel en précision mixte, entraîné nativement en NVFP4 sur 4 bits et en MXFP8 sur 8 bits, occupe environ 20 Go. Thinking Machines Lab recommande au moins 32 Go de mémoire unifiée sur un Mac Apple Silicon ou 32 Go de mémoire vidéo (VRAM) sur un GPU. Avec une quantification GGUF sur 4 bits, comme UD-Q4_K_XL ou IQ4_NL (environ 17,5 à 17,6 Go), le modèle peut s'exécuter dans LM Studio, llama.cpp ou Unsloth Desktop sur des systèmes dotés de 16 à 18 Go de RAM. La version GGUF 8 bits sans perte nécessite 24 Go. [5]

### Comment Inkling 2 Mini se compare-t-il à Qwen3.8-27B ?

Dans l'Artificial Analysis Intelligence Index v5.0, Inkling 2 Mini et le modèle dense Qwen3.8-27B d'Alibaba obtiennent tous deux 20,1. Inkling 2 Mini le devance dans des évaluations de programmation et de recherche par agents, dont DeepSWE v1.1 (48,2 % contre 42,2 %), SWE-bench Verified (79,2 % contre 77,8 %) et BrowseComp (79,0 % contre 61,6 %). Avec 5,4 milliards de paramètres effectivement activés par jeton, contre 27 milliards pour le modèle dense Qwen, Inkling 2 Mini utilise environ 2,8 fois moins de calcul, réalise les tâches de l'Intelligence Index environ 4 fois plus vite (9,0 minutes contre 38,2) et coûte environ 6 fois moins par tâche (0,59 $ contre 3,53 $). Qwen3.8-27B obtient de meilleurs résultats en restitution de connaissances factuelles à partir de ses paramètres, sans outils (AA-Omniscience), et dans le suivi d'instructions conversationnelles à contraintes multiples. [4]

### Qu'est-ce que le modèle TML-d24-varloop-research publié en même temps qu'Inkling 2 Mini ?

TML-d24-varloop-research est un point de contrôle de recherche à poids ouverts qui reprend l'architecture MoE à 24 couches d'Inkling 2 Mini. Il a été entraîné pour accepter un nombre variable de passages dans ses 12 couches centrales, de 1 à 5, et a été testé jusqu'à 10 passages. Ce nombre se règle avec le paramètre de configuration loop_num_passes. Thinking Machines Lab l'a publié pour permettre aux chercheurs en sûreté et en interprétabilité de mesurer les effets des passages récurrents dans l'espace latent sur la longueur des chaînes de raisonnement, leur facilité de surveillance et la profondeur du raisonnement. [2]

### En quoi la configuration DGX Spark TensorFold v3 et la version EXL3 de 10,10 Go diffèrent-elles du point de contrôle officiel d'Inkling 2 Mini ?

Le point de contrôle officiel en NVFP4/MXFP8 occupe environ 20 Go. La configuration v3 de Mia's AI Lab exécute Inkling 2 Mini sur un seul NVIDIA DGX Spark de 128 Go avec le moteur TensorFold en Zig et le modèle auxiliaire DFlash2. Ses tests de génération de prose indiquent 72,5 jetons/s sur un flux et 229,9 jetons/s sur 8 flux. La version EXL3 de grant-ai compresse le modèle et son modèle auxiliaire dans un ensemble de 10,10 Go sur disque. Cette taille de fichier se distingue du pic de mémoire à l'exécution. [7][8][9][11]

## Phrases citables

- Thinking Machines Lab a publié Inkling 2 Mini le 20 novembre 2026 sous licence Apache 2.0. Ce modèle vision-langage à mélange d'experts avec exécution en boucle compte 26,4 milliards de paramètres et prend en charge une fenêtre de contexte d'un million de jetons. [1][2][5]
- Les 24 couches physiques du décodeur d'Inkling 2 Mini totalisent 48 applications logiques de couches par jeton. Les couches 0 à 5 s'exécutent une fois, les couches 6 à 17 s'exécutent trois fois en boucle avec des poids partagés et des messages résiduels d'attention entre les passages, puis les couches 18 à 23 s'exécutent une fois. Le modèle mobilise 3,4 milliards de paramètres actifs distincts et cumule 5,4 milliards d'activations effectives de poids par jeton. [1][2][5]
- Pour ramener l'empreinte du modèle à environ 20 Go, Thinking Machines a élagué deux tiers des experts, passant de 384 à 128 experts par couche, puis a restauré le réseau par distillation à partir d'un modèle Inkling plus volumineux sur 1 000 milliards de jetons, suivie d'un apprentissage par renforcement sur 2 200 milliards de jetons. Les 20 premières couches ont été entraînées nativement en NVFP4 et les 4 dernières en MXFP8. [1][2][3]
- Dans les évaluations standardisées, Inkling 2 Mini devance tous les modèles à poids ouverts de moins de 100 milliards de paramètres à DeepSWE v1.1 (48,2 %), SWE-bench Pro v2 (Hard) (77,9 %), SWE-bench Verified (79,2 %), BrowseComp (79,0 %), DeepSearchQA (85,3 %) et OmniDocBench v1.6 (92,8 %). Il obtient 20,1 à l'Artificial Analysis Intelligence Index v5.0, à égalité avec Qwen3.8-27B. [1][3][4]
- Dans l'évaluation Intelligence per Watt de l'université Stanford sur un NVIDIA DGX Spark, Inkling 2 Mini a obtenu un score d'intelligence de 0,703 par joule, devant Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) et Qwen3.5-27B (0,036). [1][3]
- Les expériences sur le point de contrôle associé à profondeur de boucle variable (TML-d24-varloop-research) ont montré qu'en passant d'un à trois passages, l'horizon de raisonnement du modèle sans chaîne visible est passé de 16 à 37 secondes, avec des chaînes de raisonnement qui restaient lisibles et sans augmentation observée du sabotage par des agents. [1][2][3]
- Les déploiements communautaires signalés le 29 novembre 2026 comprennent la configuration DGX Spark TensorFold v3 de Mia's AI Lab (72,5 jetons/s sur un flux et 229,9 jetons/s sur 8 flux en génération de prose avec un point de contrôle Derisked, environ 69 jetons/s avec le point de contrôle officiel) et la version EXL3 de grant-ai de 10,10 Go à 2,5 bits par poids, testée sur un M5 Ultra. [7][8][9]

## Chronologie

- 2018: Dehghani et ses coauteurs publient Universal Transformers, qui pose les bases des couches Transformer récurrentes à poids partagés citées par Thinking Machines Lab. [1]
- 2026-11-20: Thinking Machines Lab publie Inkling 2 Mini et le point de contrôle associé TML-d24-varloop-research sous licence Apache 2.0, avec une prise en charge dès la publication dans Transformers, llama.cpp, MLX, SGLang, LM Studio et Unsloth. [1]
- 2026-11-21: Des analyses indépendantes des résultats d'évaluation confirment qu'Inkling 2 Mini se situe sur le front de Pareto de l'Artificial Analysis Intelligence Index v5.0, avec un score de 20,1. [3]
- 2026-11-29: Mia's AI Lab publie la configuration DGX Spark TensorFold v3 et grant-ai met à jour sa version dérivée d'Inkling 2 Mini en EXL3, de 10,10 Go à 2,5 bits par poids. [8][9]

## Sources

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. publié 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (consulté 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. publié 2026-11-20. https://huggingface.co/blog/inkling2mini (consulté 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). publié 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (consulté 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. publié 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (consulté 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (consulté 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (consulté 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (consulté 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). publié 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (consulté 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). publié 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (consulté 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (consulté 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (consulté 2026-11-30; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Inkling 2 Mini." Version 1dc8f684, 2026-11-30. https://mimirwiki.com/fr/wiki/inkling-2-mini

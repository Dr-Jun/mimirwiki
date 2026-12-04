---
title: "GLM-5.4"
subtitle: "Modèle de langage multimodal conçu par Z.ai pour la programmation et le raisonnement, fondé sur une architecture Transformer en boucle"
canonical_url: https://mimirwiki.com/fr/wiki/glm-5-4
language: fr
page_class: entity
revision_sha256: e7b251ae42a1206aac9e65df3325e09406ac2c0a1c1bd224fc42bb6b946f65e5
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/glm-5-4.md
  txt: https://mimirwiki.com/fr/wiki/glm-5-4.txt
  json: https://mimirwiki.com/fr/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/fr/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> GLM-5.4 est le modèle de langage multimodal phare de Z.ai pour le développement logiciel, le raisonnement et les tâches exécutées par des agents. Son architecture Transformer en boucle réutilise 28 couches de GLM-5 sur deux itérations. Il traite nativement les images, avec une fenêtre de contexte d’un million de jetons et une sortie maximale de 128 000 jetons. Au 3 décembre 2026, il est accessible via l’API de Z.ai, ZCode, AutoClaw, Vercel AI Gateway et Mistral Cloud.

GLM-5.4 est le modèle de langage multimodal phare de Z.ai pour la programmation, le raisonnement et les tâches exécutées par des agents. C’est le premier modèle GLM à adopter une architecture Transformer en boucle (Loop Transformer). Selon la documentation de Z.ai destinée aux développeurs, GLM-5.4 réutilise 28 couches du modèle de base GLM-5 sur deux itérations à chaque passe avant, dispose d’une fenêtre de contexte d’un million de jetons, peut produire jusqu’à 128 000 jetons et accepte en entrée du texte, des images, des vidéos et des fichiers. Début décembre 2026, GLM-5.4 a été mis à disposition via l’API de Z.ai, ZCode et AutoClaw, ainsi que sur des plateformes tierces dont Vercel AI Gateway et Mistral Cloud.

**Aussi connu sous le nom de:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## Faits clés

- **Développeur:** Z.ai [1]
- **Architecture:** Transformer en boucle (28 couches réutilisées sur 2 itérations) [1]
- **Fenêtre de contexte:** 1 million de jetons (128 000 au maximum en sortie) (au 2026-12-03) [1]
- **Tarif Vercel AI Gateway:** À partir de 1,40 $ par million de jetons en entrée et de 4,40 $ par million en sortie (au 2026-12-03) [4]

## Informations de base

- **Développeur:** Z.ai [1]
- **Identifiant du modèle:** glm-5.4 [1]
- **Architecture:** Transformer en boucle (Loop Transformer) [1]
- **Modalités d’entrée:** Texte, images, vidéos, fichiers [1]
- **Modalité de sortie:** Texte [1]
- **Longueur du contexte:** 1 million de jetons (au 2026-12-03) [1]
- **Nombre maximal de jetons en sortie:** 128 000 jetons (au 2026-12-03) [1]
- **Plateformes partenaires:** Vercel AI Gateway, Mistral Cloud (au 2026-12-03) [2]

## Architecture Transformer en boucle et caractéristiques de GLM-5.4

GLM-5.4 est le premier modèle de Z.ai à adopter une architecture Transformer en boucle. Celle-ci réutilise 28 couches du modèle de base GLM-5 sur deux itérations au cours d’une passe avant, ce qui accroît la profondeur du raisonnement sans ajouter de paramètres.[1][3] Selon la documentation de Z.ai, cette réutilisation des couches, associée à une mise en cache optimisée des clés et des valeurs (cache KV) et à un mécanisme d’attention clairsemée, permet de maîtriser les coûts de déploiement avec un contexte d’un million de jetons et une sortie maximale de 128 000 jetons.[1]

Dans l’API de Z.ai, où il porte l’identifiant `glm-5.4`, le modèle prend en charge le mode de raisonnement, la diffusion des messages en continu, les appels de fonctions, la mise en cache du contexte et les sorties structurées, notamment au format JSON.[1] Z.ai indique qu’une partie du raisonnement, auparavant exprimée par des jetons de sortie, s’effectue implicitement dans les itérations de la boucle. L’entreprise annonce un débit de génération en continu allant jusqu’à 200 jetons par seconde en heures creuses et de 70 à 80 jetons par seconde en période de forte charge.[1][3]

## Entrées multimodales et programmation généralisée dans GLM-5.4

Dans AutoClaw, GLM-5.3 acceptait uniquement du texte. GLM-5.4 traite nativement les images et accepte aussi du texte, des vidéos et des fichiers. Un même modèle peut ainsi lire des captures d’écran, des graphiques ou des maquettes, puis les analyser ou générer du code à partir de ces éléments.[1][6] Avec l’API Chat Completion, les développeurs transmettent les images dans des blocs de contenu `image_url`, sous forme d’URL ou d’URL de données encodées en Base64.[1]

Z.ai présente GLM-5.4 comme le point de départ de la programmation généralisée, qui étend la génération de code au-delà du génie logiciel classique à la création et au montage de vidéos, au développement de jeux, à la création de scènes 3D et à la conception mécanique de type CAO.[1][3] Z.ai recommande les paramètres d’API `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` et `thinking.clear_thinking: false`.[1]

## Déploiement dans GLM Coding Plan, ZCode et AutoClaw

Z.ai a rendu GLM-5.4 accessible via son API de modèles et les abonnements GLM Coding Plan (formules Personal et Team). Pour les utilisateurs dont l’abonnement prévoit un quota hebdomadaire, celui de GLM-5.4 est égal à 1,5 fois celui de GLM-5.3.[1] Le 1er décembre 2026, Z.ai a publié ZCode v4.1.2. Cette version permet d’utiliser GLM-5.4 comme agent principal et sélectionne automatiquement GLM-5.3-Flash pour les sous-agents intégrés réglés sur « Default ».[5]

Le 3 décembre 2026, l’équipe d’AutoClaw a annoncé la mise en service de GLM-5.4 dans AutoClaw. Elle a souligné que le modèle pouvait traiter directement des captures d’écran de pages web ou de rapports, charger tous les documents d’un projet dans sa fenêtre de contexte d’un million de jetons sans les résumer par lots et vérifier ses propres résultats de manière itérative.[6]

## Disponibilité sur les plateformes tierces et points non confirmés

Des fournisseurs tiers de services cloud et de passerelles d’API ont annoncé l’accès à GLM-5.4 début décembre 2026.[2][3] Le 1er décembre 2026, Vercel a ajouté GLM-5.4 à Vercel AI Gateway avec la prise en charge du routage sans conservation des données (Zero Data Retention, ZDR). Au 3 décembre 2026, la fiche du modèle sur Vercel AI Gateway affichait des tarifs à partir de 1,40 $ par million de jetons en entrée et de 4,40 $ par million de jetons en sortie.[3][4]

Le 2 décembre 2026, Mistral a annoncé que GLM-5.4 était disponible dès son lancement sur Mistral Cloud, sur une infrastructure européenne, pour les clients qui développent des agents de programmation et déploient des applications d’IA souveraine. Mistral a précisé que Mistral Cloud donnait accès, via une seule API, à ses propres modèles et à une sélection de modèles tiers à poids ouverts.[2] Au 3 décembre 2026, les sources primaires consultées ne confirmaient ni les dates officielles de mise à disposition publique et les conditions de licence des poids téléchargeables de GLM-5.4, ni la reproduction indépendante des résultats des tests de référence.[1][2]

## Questions fréquentes

### En quoi consiste l’architecture Transformer en boucle de GLM-5.4 ?

Selon la documentation de Z.ai, l’architecture Transformer en boucle de GLM-5.4 réutilise 28 couches du modèle de base GLM-5 sur deux itérations à chaque passe avant. Elle accroît ainsi la profondeur du raisonnement sans augmenter le nombre de paramètres. [1][3]

### Quelle est la taille de la fenêtre de contexte de GLM-5.4 et quelles modalités prend-il en charge ?

GLM-5.4 dispose d’une fenêtre de contexte d’un million de jetons et peut produire jusqu’à 128 000 jetons. Il accepte du texte, des images, des vidéos et des fichiers en entrée et produit du texte en sortie. [1]

### Où les développeurs peuvent-ils accéder à GLM-5.4 au 3 décembre 2026 ?

Les développeurs peuvent accéder à GLM-5.4 via l’API de modèles de Z.ai, GLM Coding Plan, ZCode et AutoClaw, ainsi que sur des plateformes tierces, notamment Vercel AI Gateway (à partir de 1,40 $ par million de jetons en entrée et de 4,40 $ par million en sortie) et Mistral Cloud. [1][2][4][5][6]

### Les poids de GLM-5.4 sont-ils disponibles en téléchargement public au 3 décembre 2026 ?

Mistral Cloud indique que son catalogue comprend des modèles Mistral et une sélection de modèles tiers à poids ouverts. Au 3 décembre 2026, la documentation de Z.ai consultée ne précisait ni les dates officielles de publication ni les conditions de distribution des fichiers de poids téléchargeables de GLM-5.4. [1][2]

## Phrases citables

- GLM-5.4 est le premier modèle phare de Z.ai à reposer sur une architecture Transformer en boucle qui réutilise 28 couches du modèle de base GLM-5 sur deux itérations. [1]
- GLM-5.4 dispose d’une fenêtre de contexte d’un million de jetons, peut produire jusqu’à 128 000 jetons et accepte du texte, des images, des vidéos et des fichiers en entrée. [1]
- Le 1er décembre 2026, Vercel a ajouté GLM-5.4 à Vercel AI Gateway avec la prise en charge de la non-conservation des données (Zero Data Retention). Au 3 décembre 2026, les tarifs affichés commençaient à 1,40 $ par million de jetons en entrée et à 4,40 $ par million en sortie. [3][4]
- Le 2 décembre 2026, Mistral a annoncé la disponibilité de GLM-5.4 dès son lancement sur Mistral Cloud, sur une infrastructure européenne. [2]
- ZCode v4.1.2, publié le 1er décembre 2026, associe GLM-5.4 comme agent principal à GLM-5.3-Flash pour les sous-agents intégrés réglés sur « Default ». [5]
- Le 3 décembre 2026, l’équipe d’AutoClaw a annoncé la mise en service de GLM-5.4 dans AutoClaw, où il est devenu le premier modèle phare à traiter nativement les images. [6]

## Chronologie

- 2026-12-01: Vercel annonce la disponibilité de GLM-5.4 sur Vercel AI Gateway avec la prise en charge de la non-conservation des données (Zero Data Retention). Z.ai publie ZCode v4.1.2, qui intègre GLM-5.4. [3][5]
- 2026-12-02: Mistral annonce la disponibilité de GLM-5.4 dès son lancement sur Mistral Cloud, sur une infrastructure européenne. [2]
- 2026-12-03: L’équipe d’AutoClaw annonce le lancement de GLM-5.4 dans AutoClaw, avec le traitement natif des images et une fenêtre de contexte d’un million de jetons. [6]

## Sources

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (consulté 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. publié 2026-12-02. https://mistral.ai/news/glm-5-4/ (consulté 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. publié 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (consulté 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (consulté 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. publié 2026-12-01. https://zcode.z.ai/en/changelog (consulté 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publié 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (consulté 2026-12-03; tier 3: official site)

## Citer cette page

Mimirwiki. "GLM-5.4." Version e7b251ae, 2026-12-03. https://mimirwiki.com/fr/wiki/glm-5-4

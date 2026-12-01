---
title: "SenseNova RoboRSI"
subtitle: "Cadre logiciel de robotique pour l’IA incarnée et modèle ouvert de 27 milliards de paramètres de SenseTime, combinant des politiques VLA et des politiques de contrôle exprimées en code"
canonical_url: https://mimirwiki.com/fr/wiki/sensenova-roborsi
language: fr
page_class: entity
revision_sha256: 356fe6c964ebebe3db6ceb21d774ebdc974a43f308b7b52d29b9c2a50bd3cab0
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/fr/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/fr/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/fr/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI est un cadre ouvert d’IA incarnée de SenseTime, publié en novembre 2026 avec le modèle SenseNova-RoboRSI-27B de 27 milliards de paramètres. Il associe des politiques de vision-langage-action (VLA) à la commande directe par code. SenseTime rapporte un score de 34,7 en simulation sur RoboDojo, contre 10,0 pour la version préliminaire, et, sur des bras physiques, 9 réussites sur 10 en empilement de blocs avec Piper X et 6 sur 10 en saisie et dépose avec Piper.

SenseNova RoboRSI est un cadre logiciel d’IA incarnée accompagné d’un modèle ouvert de 27 milliards de paramètres (`SenseNova-RoboRSI-27B`), publié fin novembre 2026 par l’équipe SenseNova de SenseTime pour créer, évaluer et améliorer de manière récursive des agents de manipulation robotique. La version préliminaire s’appuyait principalement sur des compétences prédéfinies de vision-langage-action (VLA). La version complète associe l’exécution de politiques VLA à la commande directe par code (code-as-policy) au moyen d’un ensemble d’outils unifié. Le modèle peut ainsi examiner les mouvements proposés, exécuter une partie d’une trajectoire ou écrire du code pour positionner des pinces robotiques en fonction des retours d’exécution. SenseTime a annoncé un score moyen de 34,7 au banc d’essai en simulation RoboDojo et a présenté des essais sur des bras robotiques Piper et Piper X.

**Aussi connu sous le nom de:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Faits clés

- **Développeur:** SenseTime (équipe OpenSenseNova / SenseNova) [2]
- **Taille du modèle et publication:** Version complète de SenseNova-RoboRSI-27B (du 25 au 27 novembre 2026) (au 2026-11-30) [1]
- **Architecture de commande:** Politiques VLA et commande directe par code réunies grâce à la coévolution du modèle et de son environnement d’exécution [1]
- **Banc d’essai en simulation RoboDojo:** Score moyen de 34,7 (3,47 fois le score de 10,0 de la version préliminaire, selon le développeur) (au 2026-11-26) [2]
- **Essais sur robots physiques:** 9 réussites sur 10 en empilement de blocs (Piper X), 6 sur 10 en saisie et dépose (Piper) (au 2026-11-26) [2]

## Informations de base

- **Développeur:** SenseTime (SenseNova) [2]
- **Modèle publié:** SenseNova-RoboRSI-27B [5]
- **Dates de publication:** 25 novembre 2026 (billet de blog), 26 novembre 2026 (communiqué), 27 novembre 2026 (Hugging Face) [1]
- **Approche de commande:** Politiques VLA et commande directe par code avec un ensemble d’outils unifié [1]
- **Banc d’essai en simulation:** RoboDojo (banc d’essai de manipulation robotique à deux bras) [6]
- **Dépôts publics:** GitHub (OpenSenseNova) et Hugging Face (sensenova) [3]

## Architecture de SenseNova RoboRSI : politiques VLA et commande directe par code

L’équipe SenseNova de SenseTime présente SenseNova RoboRSI comme un cadre unifié pour créer, évaluer et améliorer de manière récursive des agents incarnés grâce à la coévolution du modèle et de son environnement d’exécution.[1][3][4] Dans la version préliminaire `SenseNova-RoboRSI-27B-Preview`, les développeurs fournissaient des compétences propres à chaque tâche et le modèle faisait principalement appel à des politiques prédéfinies de vision-langage-action (VLA) pour déplacer le robot.[1][2]

Dans la version complète `SenseNova-RoboRSI-27B`, annoncée les 25 et 26 novembre 2026, SenseTime a mis le même ensemble d’outils à disposition pour toutes les tâches. Le modèle de 27 milliards de paramètres peut ainsi décider de manière autonome quand faire appel à une politique VLA, examiner un mouvement proposé par celle-ci, n’exécuter qu’une partie d’une trajectoire ou écrire directement du code pour positionner une pince robotique et coordonner les actions suivantes en fonction des retours d’exécution.[1][2][4]

## Évaluation en simulation sur RoboDojo et essais sur robots physiques

La documentation et les annonces de SenseNova RoboRSI distinguent **l’évaluation en simulation** des **essais sur robots physiques**. Les tâches, le matériel et les critères de réussite diffèrent entre les deux.[2][5][6]

- **Banc d’essai en simulation (RoboDojo)** : RoboDojo évalue la manipulation robotique à deux bras sur des tâches faisant appel à l’interaction avec des objets, au raisonnement spatial, à la mémoire et à l’exécution de séquences longues.[6] Selon SenseTime, `SenseNova-RoboRSI-27B` a obtenu un score moyen de **34,7 points** sur RoboDojo, soit 3,47 fois le score de 10,0 de la version préliminaire. Ce résultat dépasse le score relevé pour GPT-6-Astra par l’équipe de RoboDojo.[2]
- **Essais sur robots physiques (transfert de la simulation au réel)** : avec des poids appris en simulation, la version complète a, selon SenseTime, réussi à empiler des blocs dans **9 essais sur 10** avec un bras robotique **Piper X**, et à saisir puis déposer divers objets dans **6 essais sur 10** avec un bras robotique **Piper**.[2]

## Dépôts open source et fiche du modèle SenseNova RoboRSI

SenseTime a mis à disposition le cadre logiciel SenseNova RoboRSI, l’intégration du banc d’essai et les poids du modèle dans des dépôts publics sur GitHub et Hugging Face.[3][4][5][6] Le dépôt GitHub (`OpenSenseNova/SenseNova-RoboRSI`) héberge la présentation technique (`docs/sensenova-roborsi-27b.md`) et l’intégration de l’évaluation RoboDojo (`benchmarks/robodojo/README.md`). Hugging Face héberge la fiche du modèle `sensenova/SenseNova-RoboRSI-27B`, mise à jour le 27 novembre 2026, ainsi que le billet technique publié sur le blog communautaire le 25 novembre 2026.[1][3][4][5][6]

## Portée des résultats et éléments non confirmés sur SenseNova RoboRSI

Les scores de performance, le nombre de tâches et les détails d’architecture présentés dans cet article sur SenseNova RoboRSI proviennent exclusivement du communiqué officiel de SenseTime, de la fiche du modèle et du billet de blog sur Hugging Face, ainsi que de la documentation sur GitHub. Ces sources ont été vérifiées le 30 novembre 2026.[1][2][3][4][5][6] La reproduction indépendante des résultats sur d’autres robots ou dans d’autres environnements, ainsi que la fiabilité en fonctionnement prolongé, restent à confirmer.[2]

## Questions fréquentes

### Qu’est-ce que SenseNova RoboRSI ?

SenseNova RoboRSI est un cadre logiciel open source d’IA incarnée de SenseTime, accompagné d’un modèle de 27 milliards de paramètres (SenseNova-RoboRSI-27B). Il associe des politiques de vision-langage-action (VLA) à la commande directe par code pour la manipulation robotique. [1][2][3]

### En quoi le banc d’essai en simulation et les essais sur robots physiques diffèrent-ils pour SenseNova RoboRSI ?

En simulation, SenseTime rapporte un score moyen de 34,7 au banc d’essai de manipulation à deux bras RoboDojo, contre 10,0 pour la version préliminaire. Lors des essais sur robots physiques réalisés avec des poids appris en simulation, SenseTime rapporte 9 réussites sur 10 en empilement de blocs avec un bras Piper X et 6 sur 10 en saisie et dépose avec un bras Piper. [2][6]

### Qu’est-ce qui a changé entre SenseNova-RoboRSI-27B-Preview et la version complète ?

La version préliminaire reposait principalement sur des compétences VLA prédéfinies et propres à chaque tâche. La version complète fournit un ensemble d’outils commun à toutes les tâches. Le modèle peut ainsi choisir de manière autonome de faire appel à une politique VLA, d’exécuter une partie d’un mouvement ou d’écrire directement du code de commande. [1][2]

### Où sont hébergés les poids du modèle SenseNova RoboRSI et le code du banc d’essai ?

Le cadre logiciel, la documentation technique et l’intégration de RoboDojo sont hébergés sur GitHub dans le dépôt OpenSenseNova/SenseNova-RoboRSI. Les poids du modèle de 27 milliards de paramètres sont hébergés sur Hugging Face dans le dépôt sensenova/SenseNova-RoboRSI-27B. [3][5][6]

## Phrases citables

- SenseNova-RoboRSI-27B est un modèle d’IA incarnée de SenseTime doté de 27 milliards de paramètres, qui associe des politiques de vision-langage-action (VLA) à la commande directe par code. [1][2]
- Selon SenseTime, SenseNova-RoboRSI-27B a obtenu un score moyen de 34,7 points au banc d’essai en simulation RoboDojo, soit 3,47 fois le score de 10,0 de la version préliminaire. [2]
- Lors des essais de transfert sur robots physiques avec des poids appris en simulation, SenseTime rapporte 9 réussites sur 10 en empilement de blocs avec un bras Piper X et 6 sur 10 en saisie et dépose avec un bras Piper. [2]
- RoboDojo évalue la manipulation robotique à deux bras sur des tâches faisant appel à l’interaction avec des objets, au raisonnement spatial, à la mémoire et à l’exécution de séquences longues. [6]

## Chronologie

- 2026-11-25: SenseNova publie sur Hugging Face un billet technique qui décrit la coévolution du modèle et de son environnement d’exécution pour intégrer les politiques VLA et la commande directe par code. [1]
- 2026-11-26: SenseTime annonce la version complète de SenseNova-RoboRSI-27B avec un score de 34,7 sur RoboDojo et des essais sur des bras robotiques Piper et Piper X. [2]
- 2026-11-27: Le dépôt du modèle sensenova/SenseNova-RoboRSI-27B est mis à jour sur Hugging Face, parallèlement à la documentation du banc d’essai sur GitHub. [3][5]

## Sources

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). publié 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (consulté 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. publié 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (consulté 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (consulté 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (consulté 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). publié 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (consulté 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (consulté 2026-11-30; tier 3: official site)

## Citer cette page

Mimirwiki. "SenseNova RoboRSI." Version 356fe6c9, 2026-11-30. https://mimirwiki.com/fr/wiki/sensenova-roborsi

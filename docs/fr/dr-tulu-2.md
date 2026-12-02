---
title: "DR Tulu 2"
subtitle: "Agent ouvert de recherche approfondie à 4 milliards de paramètres de l'Allen Institute for AI entraîné en environnements de recherche simulés"
canonical_url: https://mimirwiki.com/fr/wiki/dr-tulu-2
language: fr
page_class: entity
revision_sha256: fdbd65a4e59292cc7e7ff9c42a2ef557010c8466284f40246c647eb51b7e6b15
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/fr/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/fr/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/fr/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> Annoncé le 1er décembre 2026, DR Tulu 2 associe le modèle à 4 milliards de paramètres DR-Tulu2-4B (post-entraîné directement à partir de Qwen3.5-4B par apprentissage par renforcement sans réglage fin supervisé ni distillation) à DR-Anything, un cadre distinct qui génère des environnements locaux de recherche simulés. Ai2 a publié les poids sous licence Apache 2.0, le code d'entraînement et d'évaluation sur GitHub, un rapport technique et trois jeux de données spécialisés sous licence ODC-By (web général, science et finance). Ai2 a rapporté des scores de référence parmi les agents DR ouverts comparés sur 9 benchmarks sur 10 et aucun écart observé entre simulation et réel.

DR Tulu 2 (publié sous le nom de modèle DR-Tulu2-4B) est un agent ouvert de recherche approfondie (deep research, DR) développé par l'Allen Institute for AI (Ai2) et des collaborateurs universitaires pour effectuer des recherches en plusieurs tours, de la lecture et de la synthèse sur le web et des corpus spécialisés.

**Aussi connu sous le nom de:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## Faits clés

- **Développeur:** Allen Institute for AI (Ai2) et collaborateurs universitaires [4]
- **Date de sortie:** 1er décembre 2026 [1]
- **Modèle de base et taille:** Qwen3.5-4B (4 Md de paramètres denses, contexte 128K) [4]
- **Méthode d'entraînement:** RL direct en environnements simulés via DR-Anything [1]
- **Licence du modèle:** Apache 2.0 (jeux de données sous licence ODC-By distincte) [4]

## Informations de base

- **Nom du projet:** DR Tulu 2 (modèle : DR-Tulu2-4B) [1]
- **Cadre applicatif:** DR-Anything (générateur d'environnements de recherche simulés) [1]
- **Développeur:** Ai2, UW, Université de Waterloo, CMU [4]
- **Date de sortie:** 1er décembre 2026 [1]
- **Modèle de base:** Qwen3.5-4B [4]
- **Paramètres:** 4 milliards (dense) [4]
- **Déroulement d'entraînement:** Contexte de 128K jetons ; jusqu'à 150 appels d'outils par rollout [4]
- **Domaines publiés:** Web général, littérature scientifique, documents financiers [1]
- **Licence du modèle:** Apache 2.0 [4]
- **Licence des données:** ODC-By (corpus web, science et finance) [5]

## Présentation de DR Tulu 2 et sortie de décembre 2026

DR Tulu 2 a été publié le 1er décembre 2026 par l'Allen Institute for AI (Ai2) avec des chercheurs de l'Université de Washington, de l'Université de Waterloo et de l'Université Carnegie Mellon, constituant la deuxième des quatre publications ouvertes de l'événement Beyond the Model d'Ai2. Cette publication comprend le modèle d'agent à 4 milliards de paramètres DR-Tulu2-4B, le cadre de génération d'environnements DR-Anything, du code ouvert d'évaluation et d'entraînement, un rapport technique et trois environnements de recherche spécialisés.[1][4]

Ai2 distingue le modèle d'agent du cadre d'environnement : DR-Tulu2-4B est le modèle qui formule de manière itérative des requêtes de recherche, ouvre des pages et synthétise des réponses sur plusieurs tours, tandis que DR-Anything est le cadre distinct utilisé pour synthétiser des questions de recherche, des vérificateurs et des corpus locaux de documents pour l'entraînement.[1][2]

## DR Tulu 2, DR-Anything et apprentissage par renforcement simulé

L'entraînement d'agents de recherche approfondie par apprentissage par renforcement (RL) face à des API commerciales de recherche web en direct est limité par les coûts par requête, les limites de débit et la latence réseau. DR-Anything contourne ce goulot d'étranglement en partant d'une collection de documents et d'un petit ensemble de questions initiales, en synthétisant des questions de recherche fondées et des vérificateurs d'évaluation, et en enrichissant un corpus local interrogeable (servi via des index BM25 locaux) avec les pages web qu'un agent est susceptible de consulter.[1][2][3]

DR-Tulu2-4B est post-entraîné par apprentissage par renforcement appliqué directement à Qwen3.5-4B, sans réglage fin supervisé (SFT) ni distillation depuis un modèle enseignant plus grand. Selon la fiche du modèle sur Hugging Face, ce modèle dense de 4 milliards de paramètres est entraîné avec une fenêtre contextuelle de 128K jetons et jusqu'à 150 appels d'outils par rollout, en interagissant avec des outils locaux de recherche et de terminal web.[4]

## Performances rapportées et efficacité d'entraînement de DR Tulu 2

Dans son rapport technique et son billet de lancement, Ai2 a indiqué que DR-Tulu2-4B avait obtenu une précision de pointe parmi les agents ouverts de recherche approfondie comparés sur 9 des 10 benchmarks couvrant la recherche web générale, financière et scientifique. Ai2 a déclaré que DR-Tulu2-4B surpassait la meilleure référence ouverte évaluée (Tongyi DeepResearch avec module de résumé de page) de 9,7 points en moyenne sur les dix benchmarks, et devançait de plus de 8 points en moyenne un agent fondé sur le modèle bien plus grand Nemotron 3 Super 120B-A12B.[1][2]

Dans la Figure 4(a) du rapport technique, Ai2 a comparé l'entraînement sur le web en direct à l'entraînement simulé sur trois tâches à 200 mises à jour d'entraînement, rapportant une précision moyenne de 38,2 pour l'entraînement simulé contre 35,4 pour l'entraînement sur le web en direct, sans écart observé entre simulation et réel dans ces expériences. Les auteurs ont également rapporté un temps d'attente de recherche par rollout 233 fois plus rapide (0,8 seconde contre 186 secondes) et un coût expérimental de recherche 260 fois inférieur (17,52 dollars contre 4 548 dollars) lors du passage à la recherche hors ligne.[2]

## Ressources ouvertes, licences et limites non vérifiées de DR Tulu 2

Ai2 a publié les poids de DR-Tulu2-4B sur Hugging Face ainsi que ses recettes d'entraînement Prime-RL, le client d'évaluation Verifiers et le générateur local d'index BM25 sur GitHub sous licence Apache 2.0, sous réserve des directives d'utilisation responsable d'Ai2 pour la recherche et l'enseignement. Les trois jeux de données spécialisés associés sur Hugging Face (allenai/dr-tulu2-web, allenai/dr-tulu2-science et allenai/dr-tulu2-finance) sont distribués séparément sous licence ODC-By.[3][4][5][6][7]

Au 2 décembre 2026, tous les chiffres de précision et de coût proviennent du propre rapport technique d'Ai2 et d'un dispositif expérimental contrôlé. Une reproduction indépendante par des tiers, la généralisation à des langues autres que l'anglais ou à des distributions documentaires inédites, ainsi que les coûts complets de déploiement en production (par opposition aux frais expérimentaux d'API de recherche) restent non vérifiés.[2]

## Questions fréquentes

### Quelle est la différence entre DR Tulu 2 et DR-Anything ?

DR Tulu 2 (publié sous le nom DR-Tulu2-4B) est le modèle d'agent de recherche approfondie à 4 milliards de paramètres qui effectue les recherches et synthétise les réponses. DR-Anything est le cadre distinct conçu par Ai2 pour générer automatiquement des questions d'entraînement, des vérificateurs et des environnements locaux de recherche simulés. [1][2]

### Quel modèle de base et quelle méthode d'entraînement DR-Tulu2-4B utilise-t-il ?

DR-Tulu2-4B est post-entraîné directement à partir de Qwen3.5-4B par apprentissage par renforcement dans des environnements de recherche simulés, sans réglage fin supervisé (SFT) ni distillation depuis un modèle enseignant. [4]

### Comment l'entraînement simulé s'est-il comparé à l'entraînement par recherche web en direct lors des tests d'Ai2 ?

Dans la Figure 4(a) du rapport technique d'Ai2 à 200 mises à jour sur trois tâches, l'entraînement simulé a atteint une précision moyenne de 38,2 contre 35,4 pour l'entraînement sur le web en direct, tout en réduisant le temps d'attente de recherche d'un facteur 233 et les coûts expérimentaux de recherche de 4 548 dollars à 17,52 dollars. [2]

### Quelles licences s'appliquent aux poids, au code et aux jeux de données de DR Tulu 2 ?

Les poids du modèle DR-Tulu2-4B et le dépôt GitHub sont sous licence Apache 2.0, tandis que les trois jeux de données publiés sur Hugging Face (web, science et finance) relèvent de la licence ODC-By. [3][4][5][6][7]

## Phrases citables

- Ai2 a publié DR Tulu 2 (DR-Tulu2-4B) et DR-Anything le 1er décembre 2026, accompagnés du code, d'un rapport technique et d'environnements web, science et finance. [1][2][3]
- DR-Tulu2-4B est post-entraîné directement à partir de Qwen3.5-4B par apprentissage par renforcement sans SFT ni distillation, avec un contexte de 128K et jusqu'à 150 appels d'outils par rollout. [4][1]
- Ai2 a rapporté des résultats de pointe parmi les agents ouverts de recherche approfondie comparés sur 9 benchmarks sur 10 et un gain moyen de 9,7 points par rapport à Tongyi DeepResearch. [1][2]
- Dans la comparaison de la Figure 4(a) d'Ai2 à 200 mises à jour sur trois tâches, l'entraînement simulé a obtenu 38,2 contre 35,4 pour l'entraînement sur le web en direct, avec une recherche expérimentale 233 fois plus rapide et 260 fois moins coûteuse. [2]
- Les poids de DR-Tulu2-4B et le code GitHub sont publiés sous licence Apache 2.0, tandis que les jeux de données web, science et finance sur Hugging Face sont sous licence ODC-By. [4][3][5][6][7]

## Chronologie

- 2026-12-01: L'Allen Institute for AI (Ai2) et ses collaborateurs universitaires publient DR Tulu 2 (DR-Tulu2-4B), DR-Anything, le rapport technique, le code et les poids sous licence Apache 2.0 ainsi que trois jeux de données de recherche simulée sous ODC-By. [1][2][3][4]

## Sources

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). publié 2026-12-01. https://allenai.org/blog/dr-tulu2 (consulté 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). publié 2026-12-01. https://allenai.org/papers/dr-tulu2 (consulté 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). publié 2026-12-01. https://github.com/allenai/dr-tulu2 (consulté 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. publié 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (consulté 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. publié 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (consulté 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. publié 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (consulté 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. publié 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (consulté 2026-12-02; tier 3: official site)

## Citer cette page

Mimirwiki. "DR Tulu 2." Version fdbd65a4, 2026-12-02. https://mimirwiki.com/fr/wiki/dr-tulu-2

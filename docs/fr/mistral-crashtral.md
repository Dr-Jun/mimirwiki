---
title: "Mistral Crash Dynamics (Crashtral)"
subtitle: "Modèle de fondation de Mistral AI pour la simulation physique de chocs frontaux à l’échelle du véhicule entier"
canonical_url: https://mimirwiki.com/fr/wiki/mistral-crashtral
language: fr
page_class: entity
revision_sha256: 26275ede02161a5dcd34077e527c946868be8544d33acc74f901b115b0a4b919
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/fr/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/fr/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/fr/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics (Crashtral)

> Mistral Crash Dynamics, aussi appelé Crashtral, est le premier modèle de fondation de Mistral AI pour la simulation physique. Il fait partie de la gamme spécialisée Forged aux côtés de Timestral et Clipstral. Annoncé en version préliminaire le 3 décembre 2026 et présenté dans un article sur arXiv (2612.04257v1), il prédit en quelques secondes l’évolution de la déformation structurelle d’un véhicule entier lors d’un choc frontal et généralise la physique des chocs à d’autres véhicules. La publication de ses poids ouverts sur Hugging Face est prévue en janvier 2027.

Mistral Crash Dynamics (Crashtral) est le premier modèle de fondation de Mistral AI pour la simulation physique. Il prédit la déformation de la structure d’un véhicule entier lors de simulations de chocs frontaux.

**Aussi connu sous le nom de:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## Faits clés

- **Développeur:** Mistral AI [2]
- **Famille de modèles:** Modèles Forged de Mistral [2]
- **Date d’annonce:** 3 décembre 2026 (version préliminaire) [2]
- **Article scientifique:** arXiv:2612.04257v1 (2 décembre 2026) [5]
- **Architecture:** Transformeur multiéchelle Armadillo [5]
- **Publication des poids ouverts:** Prévue en janvier 2027 sur Hugging Face [2]

## Informations de base

- **Catégorie:** Modèle de fondation pour la simulation physique [2]
- **Taille annoncée:** 1,5 milliard de paramètres (d’après les fiches de la version préliminaire) [3]
- **Tâche principale:** Prédiction de la déformation d’un véhicule entier lors d’un choc frontal [2]
- **Données d’entraînement:** Simulations de chocs par analyse par éléments finis (FEA) [5]
- **Efficacité de l’adaptation:** Nombre de simulations divisé par 6,8 à 27 pour de nouveaux véhicules [5]
- **Statut de certification:** Version préliminaire pour la recherche et l’ingénierie, sans valeur d’essai réglementaire [6]

## Présentation et place dans la gamme Forged

Mistral Crash Dynamics (Crashtral) est le premier modèle de fondation de Mistral AI pour la simulation physique. Il a été présenté le 3 décembre 2026 dans le cadre de la gamme spécialisée Forged de l’entreprise, aux côtés de Timestral et Clipstral.[1][2] Mistral AI destine ce modèle aux équipes d’ingénierie automobile et industrielle qui recherchent des systèmes d’IA souveraine capables de modéliser le comportement physique de leurs produits tout en protégeant leur propriété intellectuelle.[2]

Annoncé en version préliminaire, avec 1,5 milliard de paramètres selon les catalogues de suivi des modèles, Crashtral prédit en quelques secondes l’évolution de la déformation de la structure d’un véhicule entier lors d’un choc frontal, contre plusieurs heures de calcul avec des solveurs classiques.[2][3][4] Mistral AI a indiqué que les poids ouverts seraient publiés sur Hugging Face en janvier 2027.[2]

## Architecture Armadillo et généralisation à partir de simulations par éléments finis

Dans l’article technique « Crashtral: A Foundation Model for Full-Vehicle Crash Simulation » (arXiv:2612.04257v1, mis en ligne le 2 décembre 2026), les chercheurs de Mistral décrivent l’architecture Armadillo. Ce transformeur multiéchelle traite des régions géodésiques représentées sous forme de jetons à partir des éléments du maillage du véhicule, de ses pièces et de ses liaisons.[5]

Entraîné sur un corpus de simulations de chocs à l’échelle du véhicule entier par analyse par éléments finis (FEA), le modèle présente des lois de mise à l’échelle pour différentes géométries et généralise la physique des chocs à des véhicules absents des données d’entraînement.[2][5] Selon l’article, l’affinage de Crashtral pour de nouvelles conceptions de véhicules divise le nombre de simulations nécessaires par un facteur compris entre 6,8 et 27. Le modèle prend en charge des mesures utiles à l’étude de la résistance aux chocs, comme le profil de décélération lors du choc et l’intrusion dans l’habitacle.[5]

## Essais physiques de collision et questions en suspens

Crashtral vise la simulation aux premières étapes de la conception. Les évaluations de la sécurité des véhicules en conditions réelles et la conformité réglementaire restent fondées sur des essais physiques normalisés, comme les essais de choc frontal et de choc à recouvrement modéré menés par des organismes tels que l’Insurance Institute for Highway Safety (IIHS).[6][7] Les protocoles de l’IIHS servent de références pour les essais de choc frontal et ne constituent ni une validation officielle ni une certification de Crashtral.[6][7]

Au 4 décembre 2026, les poids ouverts de Crashtral, sa licence logicielle exacte, ses conditions d’utilisation commerciale et les résultats d’évaluations techniques indépendantes n’ont pas encore été publiés.[2][3]

## Adoption en entreprise et publication des poids ouverts en janvier 2027

Mistral AI a inscrit Crashtral dans le cadre de son initiative Mistral Forge destinée aux entreprises. Elle a indiqué qu’en 2026, dix groupes de premier plan dans l’automobile, l’aéronautique et le spatial, les semi-conducteurs et l’industrie manufacturière, dont cinq des dix principaux groupes industriels européens, avaient noué un partenariat avec Mistral autour de l’IA souveraine pour l’ingénierie.[1][2]

En prévoyant de publier les poids ouverts sur Hugging Face en janvier 2027, Mistral entend permettre aux équipes d’ingénierie de tester et d’affiner des modèles de simulation de chocs à l’échelle du véhicule entier sur des géométries propriétaires, sans transmettre leurs données internes de conception assistée par ordinateur (CAO) ou d’analyse par éléments finis (FEA) à des services cloud externes.[2]

## Questions fréquentes

### Que fait Mistral Crash Dynamics (Crashtral) ?

Crashtral est un modèle de fondation pour la simulation physique qui prédit en quelques secondes l’évolution de la déformation de la structure d’un véhicule entier lors d’un choc frontal. Il a été entraîné sur des données de simulations de chocs par analyse par éléments finis (FEA). [2][5]

### Quand les poids de Crashtral seront-ils accessibles au public ?

Le 3 décembre 2026, Mistral AI a annoncé que Crashtral était en version préliminaire et que ses poids ouverts seraient publiés sur Hugging Face en janvier 2027. [2]

### Crashtral peut-il remplacer les essais physiques de collision utilisés pour les évaluations de l’IIHS ?

Non. Crashtral est un outil de simulation d’ingénierie en version préliminaire, conçu pour accélérer la conception des véhicules. Les essais physiques normalisés, comme les essais de choc frontal de l’IIHS, restent la référence pour évaluer la sécurité des véhicules en conditions réelles. [6][7]

### Quelle architecture de réseau neuronal Crashtral utilise-t-il ?

Selon l’article arXiv:2612.04257v1, Crashtral utilise l’architecture Armadillo, un transformeur multiéchelle qui traite des régions géodésiques représentées sous forme de jetons à partir des éléments du maillage du véhicule, de ses pièces et de ses liaisons. [5]

## Phrases citables

- Le 3 décembre 2026, Mistral AI a annoncé Mistral Crash Dynamics (Crashtral), son premier modèle de fondation pour la simulation physique, dans la gamme Forged. La publication de ses poids ouverts sur Hugging Face est prévue en janvier 2027. [1][2][4]
- Crashtral utilise l’architecture Armadillo, un transformeur multiéchelle qui traite des régions géodésiques. Entraîné sur des simulations de chocs par analyse par éléments finis (FEA), le modèle, une fois affiné, divise par un facteur de 6,8 à 27 le nombre de simulations nécessaires pour de nouveaux véhicules. [5]
- Au 4 décembre 2026, Crashtral est en version préliminaire. Ses poids ouverts et les conditions définitives de sa licence n’ont pas encore été publiés, et le modèle n’est pas certifié pour remplacer les essais physiques de sécurité, comme les essais de choc frontal de l’IIHS. [2][3][6][7]
- Mistral AI a indiqué que dix groupes industriels de premier plan dans l’automobile, l’aéronautique et le spatial, les semi-conducteurs et l’industrie manufacturière avaient noué en 2026 un partenariat avec Mistral autour de l’IA souveraine pour l’ingénierie. [2]

## Chronologie

- 2026-12-02: Les chercheurs de Mistral mettent en ligne l’article « Crashtral: A Foundation Model for Full-Vehicle Crash Simulation » sur arXiv (2612.04257v1). [5]
- 2026-12-03: Mistral AI annonce Mistral Crash Dynamics (Crashtral) en version préliminaire dans sa gamme de modèles Forged. [1][2]
- 2027-01: Publication prévue des poids ouverts de Crashtral sur Hugging Face. [2]

## Sources

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. publié 2026-12-03. https://mistral.ai/products/forge/ (consulté 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. publié 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (consulté 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. publié 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (consulté 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). publié 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (consulté 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. publié 2026-12-02. https://arxiv.org/html/2612.04257v1 (consulté 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). publié 2026-01-01. https://www.iihs.org/ratings/about-our-tests (consulté 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). publié 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (consulté 2026-12-04; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Mistral Crash Dynamics (Crashtral)." Version 26275ede, 2026-12-04. https://mimirwiki.com/fr/wiki/mistral-crashtral

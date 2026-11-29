---
title: "Lean (prouveur de théorèmes)"
subtitle: "Langage de programmation fonctionnel et assistant de preuve interactif open source (Lean 4)"
canonical_url: https://mimirwiki.com/fr/wiki/lean-theorem-prover
language: fr
page_class: entity
revision_sha256: c8c25ea7b6e2d46b989b216e52449b222a8fee838b111d4a309e9b231e13dabe
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/lean-theorem-prover.md
  txt: https://mimirwiki.com/fr/wiki/lean-theorem-prover.txt
  json: https://mimirwiki.com/fr/wiki/lean-theorem-prover.json
  jsonld: https://mimirwiki.com/fr/wiki/lean-theorem-prover.jsonld
translations:
  en: https://mimirwiki.com/wiki/lean-theorem-prover
  ko: https://mimirwiki.com/ko/wiki/lean-theorem-prover
  ja: https://mimirwiki.com/ja/wiki/lean-theorem-prover
  zh: https://mimirwiki.com/zh/wiki/lean-theorem-prover
  es: https://mimirwiki.com/es/wiki/lean-theorem-prover
  de: https://mimirwiki.com/de/wiki/lean-theorem-prover
  pt: https://mimirwiki.com/pt/wiki/lean-theorem-prover
  ru: https://mimirwiki.com/ru/wiki/lean-theorem-prover
  it: https://mimirwiki.com/it/wiki/lean-theorem-prover
  hi: https://mimirwiki.com/hi/wiki/lean-theorem-prover
  ar: https://mimirwiki.com/ar/wiki/lean-theorem-prover
---

# Lean (prouveur de théorèmes)

> Lean (Lean 4) est un langage de programmation et un assistant de preuve open source publié sous licence Apache-2.0 et soutenu par la Lean Focused Research Organization. Au 2026-11-24, sa dernière version stable est la v4.36.0 (2026-11-16) et la v4.37.0-rc1 (2026-11-18) est une candidate à la sortie ; le 2026-11-23, Google DeepMind a publié en open source une bibliothèque de vérification de programmes quantiques en Lean 4, ainsi que leurs spécifications et preuves.

Lean est un langage de programmation et un assistant de preuve interactif open source, conçu pour rédiger des preuves mathématiques et des logiciels formellement vérifiés. Son dépôt est publié sous licence Apache-2.0 et son développement est soutenu par la Lean Focused Research Organization. Lean 4 a fait sa première version officielle (v4.0.0) le 2023-09-08. Au 2026-11-24, la dernière version stable est Lean 4.36.0 (publiée le 2026-11-16), tandis que Lean 4.37.0-rc1 a été publiée le 2026-11-18 en tant que candidate à la sortie, suivie d'une préversion correspondante de Mathlib le 2026-11-19 et de la publication, le 2026-11-23, par Google DeepMind, de matériels publics de vérification de programmes quantiques en Lean 4.

**Aussi connu sous le nom de:** Lean 4, Prouveur de théorèmes Lean, Langage de programmation Lean

## Faits clés

- **Dernière version stable:** v4.36.0 (2026-11-16) (au 2026-11-24) [5]
- **Candidate à la sortie actuelle:** v4.37.0-rc1 (2026-11-18, préversion) (au 2026-11-24) [6]
- **Première version officielle de Lean 4:** v4.0.0 (2023-09-08) [4]
- **Licence:** Apache-2.0 [3]

## Informations de base

- **Type:** Langage de programmation et assistant de preuve interactif [1]
- **Organisation de soutien:** Lean Focused Research Organization (Lean FRO) [2]
- **Licence:** Apache-2.0 [3]
- **Première version officielle de Lean 4:** v4.0.0 (2023-09-08) [4]
- **Dernière version stable:** v4.36.0 (2026-11-16) (au 2026-11-24) [5]
- **Dernière préversion:** v4.37.0-rc1 (2026-11-18) (au 2026-11-24) [6]
- **Principale bibliothèque mathématique:** Mathlib (mathlib4) [4]
- **Dépôt source:** github.com/leanprover/lean4 [3]
- **Site officiel:** lean-lang.org [1]

## Présentation de Lean et organisation

Lean est un langage de programmation et un assistant de preuve open source qui permet de rédiger des preuves mathématiques formelles et des logiciels vérifiés.[1][3] Le dépôt de Lean 4 est publié sous licence Apache-2.0, et la Lean Focused Research Organization (Lean FRO) déclare soutenir la croissance de Lean.[2][3]

La Lean FRO indique que sa mission est de faire progresser les systèmes et capacités critiques de Lean, et énumère ses axes de travail : la scalabilité, la facilité d'utilisation, l'automatisation des preuves, la documentation, une communauté diversifiée, ainsi que le soutien à la recherche en IA et à la synthèse de code vérifié.[2] Parmi les mécanismes d'automatisation intégrés mis en avant sur le site officiel de Lean figurent la tactique `grind`, pour le raisonnement par récurrence, algébrique et de type SMT, ainsi que `bv_decide`, qui permet de décider des équations sur vecteurs de bits.[1] Les notes de publication de Lean 4.0.0 décrivent Mathlib comme la principale bibliothèque mathématique de Lean (`mathlib4`), et les projets sont gérés avec l'outil de construction `lake` et le gestionnaire de chaînes d'outils `elan`.[4][9]

## Historique des versions de Lean 4 et versions de novembre 2026

Lean 4 a publié sa première version officielle, `v4.0.0`, le 2023-09-08, date à laquelle les développeurs ont annoncé le projet de sorties mineures d'environ une par mois.[4]

| Version | Type | Date de sortie | Notes |
| --- | --- | --- | --- |
| v4.0.0 | Stable | 2023-09-08 | Première version officielle de Lean 4 |
| v4.36.0 | Stable (dernière version au 2026-11-24) | 2026-11-16 | Dernière étiquette de version stable sur GitHub |
| v4.37.0-rc1 | Candidate à la sortie (préversion) | 2026-11-18 | 370 modifications intégrées ; susceptible d'évoluer avant la version finale |

Au 2026-11-24, `v4.36.0` (publiée le 2026-11-16) est la dernière version stable de Lean 4.[5] Le 2026-11-18, le projet a publié `v4.37.0-rc1`, explicitement qualifiée de candidate à la sortie et non de version finale.[6] Ses notes de publication recensent 370 modifications intégrées, dont 71 ajouts de fonctionnalités, 159 corrections, 108 améliorations de performance, 7 refactorisations, 4 améliorations de la suite de tests, 1 amélioration de la documentation et 20 autres modifications, dont l'une ajoute l'option `shiftLeft.threshold` (valeur par défaut 65536).[6] Le 2026-11-19, `leanprover-community/mathlib4` a étiqueté la préversion `v4.37.0-rc1` afin de mettre à jour sa chaîne d'outils vers cette candidate à la sortie.[7]

## Lean dans la vérification formelle et la publication de DeepMind de novembre 2026

La Lean FRO cite les mathématiques formelles ainsi que la vérification des logiciels et du matériel parmi les domaines d'application de Lean.[1][2] Le 2026-11-23, Google DeepMind a annoncé la publication publique, sur GitHub, de matériels de vérification de programmes quantiques synthétisés par des équipes d'agents [Google Gemini](https://mimirwiki.com/fr/wiki/google-gemini) (Gemini 4) et vérifiés en Lean 4.[8][9]

Le dépôt en open source (`google-deepmind/formal-quantum-computation`, licence Apache-2.0) repose sur la logique de Hoare quantique avec variables classiques et dépend de `Mathlib4` ainsi que de `QuantumInfo` (partie de `Physlib`).[9] Il distingue trois parties : la bibliothèque centrale `QuantumComputation` (circuits, portes, registres, logique de Hoare quantique et comptage des ressources), `QuantumComputationSpecs` (spécifications formelles des problèmes et défis de référence) et une branche `discoveries` qui regroupe les programmes publiés et leurs preuves en Lean.[9][12]

La prépublication de recherche sous-jacente (`arXiv:2611.09822v3`) a été soumise pour la première fois le 2026-11-06 puis révisée le 2026-11-16 ; l'événement du 2026-11-23 est la publication publique de la bibliothèque Lean, des spécifications et des preuves, couvert le jour même par The Next Web et QubitWire.[8][10][11][12] DeepMind comme QubitWire notent que les réductions de ressources rapportées (comme une réduction de 11,8 fois d'une métrique combinée de qubits et d'opérations, et 4 338 contre 5 650 qubits corrigés d'erreurs pour un calcul de fusion par confinement inertiel) sont vérifiées mathématiquement par rapport à des spécifications formelles et à des modèles de coût, et non mesurées sur du matériel quantique physique ; le dépôt indique que le chiffrage explicite du calcul classique et du flux de contrôle figure parmi les travaux futurs prévus.[8][9][12]

## Portée et limites de la vérification avec Lean

Comme le relèvent des articles indépendants sur la publication du dépôt de DeepMind, une preuve vérifiée par machine en Lean confirme qu'un programme satisfait sa spécification formelle sous les hypothèses de coût modélisées, mais n'établit pas à elle seule que ces spécifications ou ces modèles de coût correspondent à tous les goulets d'étranglement matériels physiques, ni que des tiers ont reproduit les résultats de manière indépendante.[12]

## Questions fréquentes

### Quelle est la dernière version stable de Lean 4 au 2026-11-24 ?

Au 2026-11-24, la dernière version stable de Lean 4 est la v4.36.0, publiée le 2026-11-16. Lean 4.37.0-rc1, publiée le 2026-11-18, est une candidate à la sortie (préversion) et non une version finale. [5][6]

### Qu'est-ce que Mathlib dans l'écosystème Lean ?

Mathlib (mathlib4) est la principale bibliothèque mathématique de Lean. Le 2026-11-19, le dépôt Mathlib a publié la préversion v4.37.0-rc1, mettant à jour sa chaîne d'outils pour correspondre à Lean 4.37.0-rc1. [4][7]

### Qu'a publié Google DeepMind pour Lean le 2026-11-23 ?

Le 2026-11-23, Google DeepMind a annoncé la publication publique de son dépôt GitHub formal-quantum-computation, sous licence Apache-2.0, contenant une bibliothèque Lean 4 de programmes quantiques, des spécifications formelles de problèmes et des preuves en Lean issues de sa prépublication de novembre 2026. [8][9][10]

### La publication de DeepMind sur Lean a-t-elle démontré une exécution sur un ordinateur quantique physique ?

Non. L'annonce du 2026-11-23 portait sur la publication de matériels de vérification en Lean, et les améliorations de ressources rapportées proviennent de spécifications formelles et de modèles de coût mathématiques, et non de mesures sur du matériel quantique physique. [8][12]

## Phrases citables

- Lean est un langage de programmation et un assistant de preuve open source sous licence Apache-2.0 et soutenu par la Lean Focused Research Organization. [1][2][3]
- Lean 4.0.0, première version officielle de Lean 4, a été publiée le 2023-09-08. [4]
- Au 2026-11-24, Lean v4.36.0 (publiée le 2026-11-16) est la dernière version stable sur GitHub. [5]
- Lean 4.37.0-rc1 a été publiée le 2026-11-18 en tant que candidate à la sortie avec 370 modifications intégrées, et Mathlib a publié une préversion v4.37.0-rc1 correspondante le 2026-11-19. [6][7]
- Le 2026-11-23, Google DeepMind a publié en open source sa bibliothèque Lean 4 de vérification de programmes quantiques, ses spécifications de problèmes et ses solutions vérifiées dans google-deepmind/formal-quantum-computation. [8][9]
- La prépublication associée arXiv:2611.09822v3 a été soumise le 2026-11-06 et révisée le 2026-11-16, et ses chiffres de coût de circuits sont dérivés de modèles formels et non d'exécutions sur du matériel quantique physique. [10][12]

## Chronologie

- 2023-09-08: Lean 4.0.0 est publiée comme première version officielle de Lean 4. [4]
- 2026-11-06: Les auteurs soumettent la prépublication arXiv:2611.09822 sur la découverte de programmes quantiques vérifiés formellement en Lean avec des agents Gemini 4 (révisée en v3 le 2026-11-16). [10]
- 2026-11-16: Lean v4.36.0 est publiée en tant que version stable sur GitHub. [5]
- 2026-11-18: Lean 4.37.0-rc1 est publiée en tant que candidate à la sortie avec 370 modifications intégrées. [6]
- 2026-11-19: Mathlib (mathlib4) publie la préversion v4.37.0-rc1 mettant à jour sa chaîne d'outils vers Lean 4.37.0-rc1. [7]
- 2026-11-23: Google DeepMind annonce la publication publique, sur GitHub, de sa bibliothèque Lean 4 de vérification de programmes quantiques, de ses spécifications de problèmes et de ses solutions vérifiées. [8][9]

## Sources

1. Lean Programming Language. Lean Focused Research Organization. https://lean-lang.org/ (consulté 2026-11-24; tier 3: official site)
2. Lean Focused Research Organization. Lean Focused Research Organization. https://lean-fro.org/ (consulté 2026-11-24; tier 3: official site)
3. leanprover/lean4: Lean 4 programming language and theorem prover. Lean Focused Research Organization. https://github.com/leanprover/lean4 (consulté 2026-11-24; tier 3: official site)
4. Release v4.0.0 - leanprover/lean4. Lean Focused Research Organization. publié 2023-09-08. https://github.com/leanprover/lean4/releases/tag/v4.0.0 (consulté 2026-11-24; tier 3: official site)
5. Release v4.36.0 - leanprover/lean4. Lean Focused Research Organization. publié 2026-11-16. https://github.com/leanprover/lean4/releases/tag/v4.36.0 (consulté 2026-11-24; tier 3: official site)
6. Lean 4.37.0-rc1 (2026-11-18). Lean Focused Research Organization. publié 2026-11-18. https://lean-lang.org/doc/reference/latest/releases/v4.37.0/ (consulté 2026-11-24; tier 3: official site)
7. Release v4.37.0-rc1 - leanprover-community/mathlib4. Lean Community. publié 2026-11-19. https://github.com/leanprover-community/mathlib4/releases/tag/v4.37.0-rc1 (consulté 2026-11-24; tier 3: official site)
8. Finding faster quantum algorithms with agents and formal verification. Google DeepMind. publié 2026-11-23. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ (consulté 2026-11-24; tier 3: official site)
9. google-deepmind/formal-quantum-computation. Google DeepMind. https://github.com/google-deepmind/formal-quantum-computation (consulté 2026-11-24; tier 3: official site)
10. Discovering formally verified quantum programs with AI. arXiv. publié 2026-11-16. https://arxiv.org/abs/2611.09822v3 (consulté 2026-11-24; tier 2: academic or news)
11. DeepMind's AI agents found cheaper quantum algorithms, and proved them. The Next Web. publié 2026-11-23. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean (consulté 2026-11-24; tier 2: academic or news)
12. Google opens the proofs behind its AI-designed quantum programs. QubitWire. publié 2026-11-23. https://qubitwire.com/articles/google-deepmind-quantum-program-proofs-public-release (consulté 2026-11-24; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Lean (prouveur de théorèmes)." Version c8c25ea7, 2026-11-24. https://mimirwiki.com/fr/wiki/lean-theorem-prover

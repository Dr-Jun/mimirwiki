---
title: "Prelude 9B"
subtitle: "Modèle de langage de base multilingue open source à 9 milliards de paramètres du consortium OpenEuroLLM"
canonical_url: https://mimirwiki.com/fr/wiki/prelude-9b
language: fr
page_class: entity
revision_sha256: 0e6aa9ecc15874d33c9077c22aacac60dfc6abcf6b74fdd46ee3b746f267d860
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/prelude-9b.md
  txt: https://mimirwiki.com/fr/wiki/prelude-9b.txt
  json: https://mimirwiki.com/fr/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/fr/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9B est un modèle de langage de base dense et open source à 9,095 milliards de paramètres, publié sous licence Apache 2.0 par OpenEuroLLM. Entraîné sur le supercalculateur Leonardo de CINECA avec environ 10 000 milliards de jetons couvrant 35 langues, principalement européennes, il est accompagné de points de contrôle, de données d’entraînement, de configurations et de résultats d’évaluation pour faciliter les ajustements ultérieurs.

Prelude 9B est un modèle de langage de base dense, exclusivement textuel, doté de 9,095 milliards de paramètres. Il est publié sous licence Apache 2.0 par le consortium OpenEuroLLM, cofinancé par l’Union européenne. Étroitement dérivé de l’architecture Transformer à décodeur seul de Qwen3 et désigné en interne par le nom de code « baby », il a été entraîné sur environ 10 000 milliards de jetons à l’aide de 1 024 GPU du supercalculateur Leonardo de CINECA. Destiné à servir de base de recherche pour des ajustements ultérieurs (fine-tuning), son usage diffère de celui d’un assistant conversationnel. La publication comprend les points de contrôle du modèle, les données des phases de montée en régime et de stabilisation, le code de regroupement des données, les journaux d’entraînement et les résultats des évaluations.

**Aussi connu sous le nom de:** Prelude 9B base, openeurollm/prelude-base, OpenEuroLLM Prelude

## Faits clés

- **Développeur:** Consortium OpenEuroLLM [1]
- **Paramètres:** 9,095 milliards (modèle dense) [4]
- **Jetons d’entraînement:** Environ 10 000 milliards [1]
- **Longueur du contexte:** 4 000 jetons à l’entraînement, puis extension à 256 000 [1]
- **Licence:** Apache 2.0 [2]

## Informations de base

- **Développeur:** Consortium OpenEuroLLM (subvention de l’UE nº 101195233) [1]
- **Type de modèle:** Transformer autorégressif dense à décodeur seul [2]
- **Paramètres:** 9,095 milliards [4]
- **Architecture de référence:** Qwen3 (36 couches, dimension cachée de 4 096) [2]
- **Segmenteur en jetons:** SentencePiece BPE, vocabulaire de 256 k (262 145 entrées) [2]
- **Ressources de calcul pour l’entraînement:** 256 nœuds, soit 1 024 GPU, sur Leonardo (CINECA) [2]
- **Préparation des données:** Supercalculateur EuroHPC LUMI [3]
- **Langues:** 35 dans l’analyse des données (36 langues cibles) [4]
- **Date limite des connaissances:** Fin 2025 [1]
- **Licence:** Apache 2.0 [2]

## Architecture et configuration d’entraînement de Prelude 9B

Prelude 9B est un Transformer autorégressif dense, exclusivement textuel, qui compte 9,095 milliards de paramètres. Il suit de près l’architecture de Qwen3, avec des représentations vectorielles d’entrée et de sortie dont les poids sont distincts.[2][4] Il comporte 36 couches, une dimension cachée de 4 096, des réseaux à propagation avant SwiGLU de dimension cachée 12 288 et 32 têtes d’attention réparties en 8 groupes de clés et de valeurs (dimension de 128 par tête). Il utilise des encodages positionnels RoPE (base 100 000), la normalisation RMSNorm avec QK-norm et la précision BF16.[2]

OpenEuroLLM a entraîné un segmenteur SentencePiece BPE conçu pour les langues européennes, doté d’un vocabulaire de 256 k (262 145 jetons, complétés à 262 272). Une variante de 128 k/131 k est également disponible.[1][2] L’entraînement a mobilisé 256 nœuds (1 024 GPU) du supercalculateur Leonardo de CINECA pendant 1 192 093 itérations, pour un total d’environ 10 000 milliards de jetons. Le taux d’apprentissage a suivi un calendrier de montée en régime, de stabilisation et de décroissance (warmup-stable-decay, WSD), avec 8 000 milliards de jetons pour la montée en régime et la stabilisation, puis 2 000 milliards pour la phase de décroissance (annealing). La longueur du contexte a ensuite été portée de 4 000 à 256 000 jetons.[1][2][3]

## Données d’entraînement et répartition des langues européennes

Le corpus d’entraînement de Prelude 9B a été préparé sur le supercalculateur EuroHPC LUMI. La préparation a inclus le retrait des données qui recoupaient les jeux d’évaluation et le masquage des informations permettant d’identifier des personnes (PII).[3] L’analyse interactive des données d’OpenEuroLLM recense 9 790 milliards de jetons dans le corpus publié (9 786 924 145 585), répartis entre 11 familles de jeux de données et 35 groupes linguistiques. La présentation du projet indique 36 langues européennes cibles et la fiche du modèle répertorie 41 codes de langue et d’écriture.[2][4][5]

| Famille de jeux de données | Jetons publiés (en milliards) | Part |
| --- | --- | --- |
| `dclm-1.0` | 3 490 | 35,7 % |
| `nemotron-cc-1.0` | 2 500 | 25,6 % |
| `finepdfs-1.0.0` | 1 310 | 13,3 % |
| `hplt-3.0` | 979,7 | 10,0 % |
| `nemotron-cc-tower+-0.1` | 455,8 | 4,7 % |
| `nemotron-cc-opus-1.1` | 354,7 | 3,6 % |
| `finepdfs-edu-1.0.0` | 284,2 | 2,9 % |
| `starcoder-0.0.0` | 276,9 | 2,8 % |
| `olmo-mix-1124` / `megamath` / `finemath` | 133,8 au total | 1,4 % |

Dans l’ensemble, le texte en anglais, les contenus mathématiques et le code représentent environ 80 % du corpus d’entraînement. Les 20 % restants se répartissent entre les autres langues européennes.[1][2]

## Ressources ouvertes de Prelude 9B et évaluations du consortium

OpenEuroLLM a publié Prelude 9B sous licence Apache 2.0, avec les branches du modèle `pre-anneal` et `post-anneal`, les points de contrôle intermédiaires enregistrés toutes les 2 400 itérations, le corpus d’entraînement `baby` utilisé pendant la montée en régime et la stabilisation, le dépôt `training-data-packer` consacré au regroupement des données, les journaux Weights & Biases et les résultats d’évaluation.[1][2][6][8][9] Le consortium indique que le regroupement des données du corpus `flag`, utilisé pour la phase de décroissance et l’extension du contexte, est encore en cours et que sa publication est prévue pour décembre 2026.[1][3]

Dans le tableau de bord d’OpenEuroLLM, `Prelude-base 9B` obtient une moyenne de 0,67 sur 7 groupes de tests multilingues décontaminés, sur une échelle de 0 à 1 (ARC Challenge MT : 0,48, Belebele : 0,87, Global MMLU : 0,66, INCLUDE : 0,62, MultiBLiMP : 0,94, XCSQA : 0,44 et xHellaSwag : 0,65). Le consortium rapporte des moyennes de 0,63 pour Apertus 8B, de 0,58 pour EuroLLM 9B, de 0,59 pour Llama 3.1 8B et de 0,67 pour Qwen3.5 9B.[7] OpenEuroLLM publie aussi des suites de tests distinctes pour l’anglais, l’allemand, le norvégien (NorEval) et le finnois (FIN-bench), et indique que Prelude est compatible avec `transformers`, `vLLM` et `SGLang`.[1][2][7]

## Limites de Prelude 9B et publications à venir

Selon OpenEuroLLM, Prelude 9B est uniquement un modèle de base préentraîné à prédire le jeton suivant. Il n’a fait l’objet ni d’un ajustement pour suivre des instructions, ni d’un alignement, ni d’un filtrage de sécurité.[1] Il ne dispose d’aucun mécanisme de refus, d’aucun ajustement conversationnel, d’aucun accès à des informations en temps réel et d’aucune capacité à utiliser des outils. Ses connaissances s’arrêtent à la fin de 2025. Son déploiement comme agent conversationnel ou pour des décisions à forts enjeux exige un ajustement supplémentaire et des mesures de sécurité.[1]

Au 4 décembre 2026, le modèle ajusté pour suivre des instructions (`prelude-instruct`) est indiqué comme étant en cours de développement, et la page du projet annonce un modèle dense de 32 milliards de paramètres.[1][4] La page d’annonce du consortium ne comporte pas de date de publication propre. Les dates de publication de `prelude-instruct` et des dernières données de décroissance et d’extension du contexte, ainsi que celles d’éventuelles reproductions indépendantes des évaluations par des tiers, restent à confirmer.[1][3]

## Questions fréquentes

### Qu’est-ce que Prelude 9B ?

Prelude 9B est le premier modèle de langage de base open source publié officiellement par le consortium OpenEuroLLM, cofinancé par l’Union européenne. Ce modèle dense, exclusivement textuel, compte 9,095 milliards de paramètres et est diffusé sous licence Apache 2.0. [1][2][4]

### Peut-on utiliser directement Prelude 9B comme agent conversationnel ?

Non. OpenEuroLLM précise que Prelude 9B est un modèle de base préentraîné qui n’a fait l’objet ni d’un ajustement pour suivre des instructions, ni d’un alignement, ni d’un filtrage de sécurité. Le consortium recommande un ajustement et des mesures de sécurité avant tout déploiement auprès des utilisateurs. [1]

### Combien de langues et de jetons ont servi à entraîner Prelude 9B ?

Prelude 9B a été entraîné sur environ 10 000 milliards de jetons, dont 8 000 milliards pour la montée en régime et la stabilisation, et 2 000 milliards pour la décroissance. Le texte en anglais, les contenus mathématiques et le code représentent environ 80 % du corpus, et les autres langues européennes, 20 %. L’analyse des données recense 35 groupes linguistiques, tandis que la présentation du projet indique 36 langues cibles. [1][3][4][5]

### Quelles ressources sont déjà publiques et lesquelles restent à paraître ?

Le modèle de base, les points de contrôle avant et après la décroissance, les points de contrôle intermédiaires, les données de montée en régime et de stabilisation, le code de regroupement des données et les résultats d’évaluation sont publics sous licence Apache 2.0. Le corpus utilisé pour la décroissance et l’extension du contexte (`flag`) et le modèle `prelude-instruct` sont annoncés pour une publication ultérieure. [1][3][8][9]

## Phrases citables

- Prelude 9B est un Transformer dense à décodeur seul de 9,095 milliards de paramètres, fondé sur l’architecture de Qwen3 et publié sous licence Apache 2.0. [2][4]
- OpenEuroLLM a entraîné Prelude 9B sur environ 10 000 milliards de jetons à l’aide de 256 nœuds (1 024 GPU) du supercalculateur Leonardo de CINECA. [1][2]
- Prelude 9B a été entraîné avec un contexte de 4 000 jetons, puis adapté pour prendre en charge un contexte de 256 000 jetons. [1][2]
- L’analyse des données de préentraînement d’OpenEuroLLM recense 9 790 milliards de jetons publiés, répartis entre 11 familles de jeux de données et 35 langues. Le texte en anglais, les contenus mathématiques et le code en représentent environ 80 %. [1][5]
- Prelude-base 9B obtient un score moyen de 0,67 sur les 7 groupes de tests multilingues décontaminés d’OpenEuroLLM. [7]

## Chronologie

- 2025-12: Date limite des données de préentraînement de Prelude 9B (fin 2025). [1]
- 2026-12: OpenEuroLLM publie les poids du modèle de base Prelude 9B, les points de contrôle avant et après la décroissance, les données de montée en régime et de stabilisation ainsi que les résultats d’évaluation. La publication des données `flag` est prévue pour décembre 2026. [1][3][8][9]

## Sources

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (consulté 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (consulté 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (consulté 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (consulté 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (consulté 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (consulté 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (consulté 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (consulté 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (consulté 2026-12-04; tier 3: official site)

## Citer cette page

Mimirwiki. "Prelude 9B." Version 0e6aa9ec, 2026-12-04. https://mimirwiki.com/fr/wiki/prelude-9b

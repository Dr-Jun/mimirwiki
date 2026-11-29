---
title: "llama.cpp"
subtitle: "Moteur d'inférence open source en C/C++ maintenu par ggml-org pour exécuter localement de grands modèles de langage sur CPU et GPU"
canonical_url: https://mimirwiki.com/fr/wiki/llama-cpp
language: fr
page_class: entity
revision_sha256: 6f699505d505004253844510dcbd591499552d5feb5d36a49f2f66a289ae7c2a
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/llama-cpp.md
  txt: https://mimirwiki.com/fr/wiki/llama-cpp.txt
  json: https://mimirwiki.com/fr/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/fr/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp est un moteur d'inférence open source en C/C++ maintenu par ggml-org pour exécuter localement de grands modèles de langage sur du matériel grand public et des stations de travail. Le 26 novembre 2026, ggml-org a publié sur Hugging Face un tableau de bord de benchmarks AMD Ryzen et Radeon mesurant séparément le traitement du prompt PP512 et la génération de tokens TG128, à partir d'une profondeur de contexte nulle, selon les modèles, les builds et les quantifications.

llama.cpp est un moteur d'inférence open source en C et C++ développé au sein de ggml-org pour exécuter localement de grands modèles de langage sur des ordinateurs personnels, des stations de travail et des GPU. Il comprend l'utilitaire `llama-bench` pour la mesure standardisée du débit et alimente les installations locales précompilées distribuées via `llama-install.sh`, ainsi que l'application de bureau Llama distincte. Le 26 novembre 2026, ggml-org a lancé sur Hugging Face un tableau de bord public de benchmarks AMD Ryzen et Radeon qui suit séparément le débit du traitement du prompt (PP512) et de la génération de tokens (TG128) selon les modèles, les builds et les quantifications.

**Aussi connu sous le nom de:** llama.cpp, 라마닷시피피

## Faits clés

- **Mainteneur / dépôt:** ggml-org (github.com/ggml-org/llama.cpp) (au 2026-11-28) [3]
- **Langage d'implémentation:** C / C++ (au 2026-11-28) [3]
- **Lancement du tableau de bord de benchmarks AMD:** 26 novembre 2026 (Radeon 8060S gfx1151 et Radeon AI Pro R9700S gfx1201) (au 2026-11-26) [1]
- **Métriques de benchmark principales:** PP512 (512 tokens en entrée, sans génération) et TG128 (128 tokens en sortie, profondeur 0) (au 2026-11-26) [1]

## Informations de base

- **Type de logiciel:** Moteur d'inférence open source pour LLM en local [3]
- **Organisation:** ggml-org [3]
- **Langages de programmation:** C et C++ [3]
- **Outil de benchmark:** llama-bench [4]
- **Matériel du tableau de bord AMD (nov. 2026):** Radeon 8060S (gfx1151) et Radeon AI Pro R9700S (gfx1201) [1]
- **Application de bureau associée:** Application Llama (distribuée via llama-install.sh) [6]

## Architecture de llama.cpp et écosystème d'inférence locale

llama.cpp est un projet open source en C/C++ hébergé sous `ggml-org` qui permet l'inférence de grands modèles de langage sur du matériel local, sans recourir à des API cloud.[3] Outre le moteur d'inférence principal, le dépôt maintient `llama-bench` pour des benchmarks reproductibles en ligne de commande selon les formats de quantification et les backends matériels.[4] Les binaires précompilés sont packagés via `llama-install.sh`, qui sous-tend également l'application de bureau locale distincte `llama.app`.[1][6]

## Mesure séparée du traitement du prompt PP512 et de la génération de tokens TG128

Le 26 novembre 2026, ggml-org a publié le tableau de bord llama.cpp x AMD Benchmark sur Hugging Face Spaces, afin de suivre dans le temps les performances d'inférence locale sur le matériel AMD Ryzen et Radeon, avec initialement les Radeon 8060S (`gfx1151`) et Radeon AI Pro R9700S (`gfx1201`).[1][2] Plutôt que de réduire les performances à un score unique, le tableau de bord présente deux charges de travail distinctes en tokens par seconde (débit moyen, `avg_ts`), toutes deux commençant à une profondeur de contexte nulle (`n_depth=0`) :[1]

| Métrique de benchmark | Charge de travail mesurée | Profondeur de contexte initiale | Ce qu'elle indique |
| --- | --- | --- | --- |
| PP512 | Traitement de 512 tokens en entrée, sans génération de texte | 0 (`n_depth=0`) | Vitesse d'ingestion du prompt ou de préremplissage (prefill) |
| TG128 | Génération de 128 tokens en sortie, sans contexte préexistant | 0 (`n_depth=0`) | Vitesse de décodage autorégressif |
| Onglet de mise à l'échelle du contexte | Débit de génération de tokens à mesure que la longueur du contexte augmente | Contexte croissant | Impact de la bande passante mémoire sur les contextes longs |

Les utilisateurs peuvent filtrer les résultats par matériel, modèle, build de llama.cpp et format de quantification.[1][2]

## Flux de travail publics de benchmarks hebdomadaires

ggml-org publie à la fois les résultats de benchmark sous-jacents et les workflows GitHub Actions automatisés (comme `bench-gfx1151.yml` dans `llama-install.sh`) qui s'exécutent chaque semaine sur des binaires précompilés à l'aide de `llama-bench`.[1][5] Rendre ces workflows publics permet aux développeurs de vérifier comment les mises à jour des noyaux de calcul, des builds et des modèles affectent le débit d'inférence locale AMD au fil du temps.[1]

## Limites des chiffres de benchmark en novembre 2026

Au 28 novembre 2026, les débits affichés sur le tableau de bord AMD reflètent des configurations de test contrôlées, à profondeur nulle et à mise à l'échelle du contexte, sur du matériel de référence précis, et non une vitesse garantie sur l'appareil de chaque utilisateur ou dans ses configurations réelles d'application.[1] De plus, le débit en tokens par seconde ne mesure que la vitesse d'exécution et ne permet pas d'évaluer l'exactitude ou la qualité des réponses d'un modèle.[1][4]

## Questions fréquentes

### Qu'est-ce que llama.cpp ?

llama.cpp est un moteur d'inférence open source en C/C++ maintenu par ggml-org pour exécuter localement de grands modèles de langage sur les processeurs et les cartes graphiques grand public ou de station de travail. [3]

### Comment mesure-t-on séparément les vitesses de traitement du prompt et de génération de réponse ?

Dans le tableau de bord de benchmarks AMD de ggml-org publié le 26 novembre 2026, PP512 mesure le traitement de 512 tokens en entrée sans génération, tandis que TG128 mesure la génération de 128 tokens en sortie sans contexte préalable. Les deux commencent à une profondeur de contexte nulle et rapportent le débit moyen en tokens par seconde. Un onglet séparé de mise à l'échelle du contexte suit la vitesse de génération à mesure que le contexte s'allonge. [1][2]

### Quels GPU AMD étaient inclus au lancement du tableau de bord de benchmarks ?

Les sélections matérielles initiales du tableau de bord Hugging Face sont les AMD Radeon 8060S (gfx1151) et Radeon AI Pro R9700S (gfx1201), testées chaque semaine via des workflows GitHub publics. [1][5]

### Un score plus élevé en tokens par seconde signifie-t-il une meilleure qualité de réponse ?

Non. PP512 et TG128 mesurent le débit d'exécution selon des réglages précis de matériel, de build et de quantification. Ils ne mesurent ni la précision du raisonnement du modèle ni la qualité de ses réponses. [1][4]

## Phrases citables

- Le 26 novembre 2026, ggml-org a lancé le tableau de bord llama.cpp x AMD Benchmark sur Hugging Face, couvrant les Radeon 8060S (gfx1151) et Radeon AI Pro R9700S (gfx1201). [1][2]
- Le tableau de bord AMD sépare PP512 (traitement de 512 tokens en entrée sans génération) et TG128 (génération de 128 tokens sans contexte préalable), les deux commençant à une profondeur de contexte nulle. [1]
- ggml-org exécute chaque semaine des workflows publics de benchmark sur des binaires précompilés distribués via llama-install.sh, le projet d'installation à l'origine de llama.app. [1][5][6]
- llama.cpp est maintenu en C et C++ au sein de ggml-org et comprend l'utilitaire de benchmark llama-bench. [3][4]

## Chronologie

- 2026-11-26: ggml-org lance le tableau de bord public llama.cpp x AMD Benchmark sur Hugging Face pour le matériel AMD Ryzen et Radeon. [1][2]

## Sources

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). publié 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (consulté 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (consulté 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (consulté 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (consulté 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (consulté 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (consulté 2026-11-28; tier 3: official site)

## Citer cette page

Mimirwiki. "llama.cpp." Version 6f699505, 2026-11-28. https://mimirwiki.com/fr/wiki/llama-cpp

---
title: "MAI-Transcribe-2.5"
subtitle: "Modèle multilingue de transcription de la parole développé en interne par Microsoft AI"
canonical_url: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
language: fr
page_class: entity
revision_sha256: f84ff49b18bebf89d12298f2f02e2c699d4a1f17c87de46706aa6e61e64246f5
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 est un modèle multilingue de reconnaissance automatique de la parole (ASR) développé en interne par Microsoft AI pour succéder à MAI-Transcribe-2. Selon sa fiche du 1er décembre 2026, il prend en charge 65 langues avec identification automatique de la langue, diarisation des locuteurs, horodatage au niveau du mot et prise en compte prioritaire de jusqu’à 10 000 mots-clés. Son taux moyen d’erreur sur les mots (WER) est de 7,45 % dans le test de Microsoft couvrant 21 langues. OpenRouter a référencé l’API le 3 décembre 2026 à 0,10 $ US par heure, en indiquant une prise en charge de 60 langues.

MAI-Transcribe-2.5 est un modèle multilingue de reconnaissance automatique de la parole (ASR) développé en interne par Microsoft AI pour succéder à MAI-Transcribe-2.

**Aussi connu sous le nom de:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## Faits clés

- **Développeur:** Microsoft AI [1]
- **Date de la fiche du modèle:** 1er décembre 2026 [1]
- **Disponibilité sur OpenRouter:** 3 décembre 2026 (0,10 $ US par heure) [2]
- **Langues:** 65 (fiche du modèle) / 60 (fiche OpenRouter) [1]
- **WER moyen sur 21 langues:** 7,45 % (contre 9,50 % pour MAI-Transcribe-2) [1]
- **Nombre maximal de mots-clés prioritaires:** Jusqu’à 10 000 mots [1]

## Informations de base

- **Catégorie:** Modèle d’IA de reconnaissance automatique de la parole (ASR) [1]
- **Prédécesseur:** MAI-Transcribe-2 [1]
- **Fonctionnalités principales:** Diarisation des locuteurs, horodatage des mots, modes de transcription Verbatim et Clean [2]
- **Classement moyen sur 21 langues:** 1,05 (test interne de Microsoft) [1]
- **Vitesse sur les enregistrements longs:** Inférence jusqu’à 10 fois plus rapide (fiche du modèle) [1]
- **Disponibilité des poids:** Poids non publiés (modèle accessible par API) [2]

## Présentation et principales fonctionnalités

MAI-Transcribe-2.5 est un modèle propriétaire de transcription de la parole en texte (STT), développé en interne par Microsoft AI pour le sous-titrage, la transcription de réunions, les outils d’accessibilité, l’analyse des appels, les processus de traitement de contenus et les agents vocaux.[1] Sa fiche du 1er décembre 2026 indique des taux d’erreur inférieurs à ceux de MAI-Transcribe-2 dans toutes les langues évaluées, ainsi qu’une inférence jusqu’à 10 fois plus rapide sur les enregistrements longs.[1]

Ses principales fonctionnalités comprennent l’identification automatique de la langue dans les enregistrements multilingues, une diarisation améliorée (distinction et étiquetage des différents locuteurs), l’horodatage au niveau du mot, le choix entre une transcription mot à mot (Verbatim) et une transcription épurée (Clean), ainsi que la prise en compte prioritaire de jusqu’à 10 000 termes propres à un domaine, par exemple des noms issus de catalogues de produits ou de listes de clients, ou du vocabulaire clinique.[1][2]

## Tests de précision et contexte de l’évaluation

Dans le test de précision sur 21 langues présenté par Microsoft AI dans la fiche du modèle, MAI-Transcribe-2.5 a obtenu un rang moyen de 1,05 et un taux moyen d’erreur sur les mots (WER, pourcentage de mots substitués, supprimés ou insérés) de 7,45 %, soit environ 22 % d’erreurs en moins par rapport au WER moyen de 9,50 % de MAI-Transcribe-2.[1]

Les guides indépendants d’évaluation de l’ASR publiés par Hugging Face et Artificial Analysis soulignent que le WER et les résultats de la diarisation dépendent fortement des jeux de données de test, des conditions audio, de la normalisation du texte et du vocabulaire du domaine.[4][5] Au 4 décembre 2026, les chiffres du test interne sont des résultats communiqués par Microsoft, tandis que les classements de tiers indépendants reposent sur des évaluations distinctes de la batterie de tests de Microsoft sur 21 langues.[1][6]

## Accès par API et écart dans le nombre de langues

Le 3 décembre 2026, MAI-Transcribe 2.5 est devenu accessible sur OpenRouter sous l’identifiant de modèle microsoft/mai-transcribe-2.5, au tarif affiché de 0,10 $ US par heure d’audio.[2][3] Sur OpenRouter, les développeurs peuvent demander l’horodatage des segments et des mots via verbose_json et timestamp_granularities, activer la diarisation des locuteurs via provider.options.azure.diarization.enabled, transmettre des listes de termes ou d’expressions via provider.options.azure.phraseList.phrases et sélectionner le mode de transcription Verbatim ou Clean via transcribeStyle.[2]

Les deux plateformes indiquent des nombres de langues différents. La fiche officielle de Microsoft, mise à jour le 1er décembre 2026, annonce la prise en charge de 65 langues, tandis que la fiche du modèle sur OpenRouter en indique 60.[1][2] Les détails de l’architecture du modèle, son nombre de paramètres et la composition de ses données d’entraînement n’ont pas été rendus publics.[1]

## Cas d’usage et détails techniques non divulgués

Microsoft AI destine MAI-Transcribe-2.5 à des usages en production, notamment le sous-titrage de vidéos, la prise de notes en réunion, les outils d’accessibilité, l’analyse des appels au service client et les chaînes de traitement des agents vocaux, en temps réel ou par lots.[1][2] La gestion de l’alternance entre langues au sein d’un même enregistrement et la prise en charge de listes de termes ou d’expressions pouvant atteindre 10 000 mots visent à améliorer la transcription de la terminologie propre aux entreprises.[1][2]

Au 4 décembre 2026, Microsoft n’a publié ni les poids du modèle, ni son nombre de paramètres, ni les détails de son corpus d’entraînement. Le tarif affiché sur OpenRouter est de 0,10 $ US par heure, et Microsoft n’a communiqué aucune grille tarifaire pour un accès direct via Azure Foundry.[1][2]

## Questions fréquentes

### Combien de langues MAI-Transcribe-2.5 prend-il en charge ?

La fiche publiée par Microsoft AI le 1er décembre 2026 indique une prise en charge de 65 langues avec identification automatique de la langue, tandis que la fiche OpenRouter en indique 60. [1][2]

### Comment MAI-Transcribe-2.5 se compare-t-il à MAI-Transcribe-2 en matière de précision ?

Dans le test de Microsoft AI sur 21 langues, MAI-Transcribe-2.5 a obtenu un WER moyen de 7,45 %, contre 9,50 % pour MAI-Transcribe-2, soit environ 22 % d’erreurs en moins. [1]

### Quel est le tarif de l’API et comment activer la diarisation ou la prise en compte prioritaire des mots-clés ?

OpenRouter affiche un tarif de 0,10 $ US par heure. Les paramètres provider.options.azure permettent d’activer la diarisation, de fournir des listes contenant jusqu’à 10 000 termes et de choisir le mode de transcription Verbatim ou Clean. [2]

### Les poids de MAI-Transcribe-2.5 ou les spécifications de son architecture sont-ils publics ?

Non. Au 4 décembre 2026, MAI-Transcribe-2.5 est un modèle propriétaire accessible par API. Microsoft AI n’a divulgué ni ses poids, ni son nombre de paramètres, ni la composition de ses données d’entraînement. [1][2]

## Phrases citables

- La fiche publiée par Microsoft AI le 1er décembre 2026 indique que MAI-Transcribe-2.5 prend en charge 65 langues, la diarisation des locuteurs, l’horodatage au niveau du mot et la prise en compte prioritaire de jusqu’à 10 000 mots-clés. [1]
- Dans le test de Microsoft sur 21 langues, MAI-Transcribe-2.5 a obtenu un WER moyen de 7,45 % et un rang moyen de 1,05, soit environ 22 % d’erreurs en moins par rapport au WER moyen de 9,50 % de MAI-Transcribe-2. [1]
- Le 3 décembre 2026, OpenRouter a référencé microsoft/mai-transcribe-2.5 à 0,10 $ US par heure et indiqué une prise en charge de 60 langues, contre 65 dans la fiche de Microsoft. [1][2]
- Les guides indépendants sur l’ASR de Hugging Face et d’Artificial Analysis indiquent que le WER et la précision de la diarisation varient sensiblement selon les jeux de données et les méthodes d’évaluation. [4][5]

## Chronologie

- 2026-12-01: Microsoft AI met à jour la fiche de MAI-Transcribe-2.5, qui indique la prise en charge de 65 langues et un WER moyen de 7,45 %. [1]
- 2026-12-03: OpenRouter référence microsoft/mai-transcribe-2.5 à 0,10 $ US par heure avec les options du fournisseur Azure. [2][3]

## Sources

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. publié 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (consulté 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. publié 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (consulté 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. publié 2026-12-03. https://openrouter.ai/microsoft/ (consulté 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. publié 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (consulté 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. publié 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (consulté 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. publié 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (consulté 2026-12-04; tier 2: academic or news)

## Citer cette page

Mimirwiki. "MAI-Transcribe-2.5." Version f84ff49b, 2026-12-04. https://mimirwiki.com/fr/wiki/mai-transcribe-2-5

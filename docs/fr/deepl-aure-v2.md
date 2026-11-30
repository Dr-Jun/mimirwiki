---
title: "DeepL Aure v2"
subtitle: "Modèle de traduction vocale de bout en bout en temps réel utilisé par DeepL Voice dans six langues dès son lancement"
canonical_url: https://mimirwiki.com/fr/wiki/deepl-aure-v2
language: fr
page_class: entity
revision_sha256: d1e3d146037450ad1154e7e8199010aafcff50e30e77c792ffd068212eef7d6e
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/fr/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/fr/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/fr/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> Aure v2 remplace la chaîne classique de transcription, de traduction du texte et de synthèse vocale par un modèle unique de traduction vocale directe. Entraîné par apprentissage par renforcement, il détermine à quel moment le contexte suffit pour commencer à produire la traduction orale. Lancé le 26 novembre 2026 pour l’anglais, l’allemand, le français, l’espagnol, le japonais et le coréen, il est activé automatiquement dans DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations et l’API DeepL Voice.

DeepL Aure v2 est un modèle de traduction vocale de bout en bout en temps réel lancé par DeepL le 26 novembre 2026 lors de son Unmute Summit à Tokyo pour équiper les produits DeepL Voice et l’API DeepL pour la traduction vocale.

**Aussi connu sous le nom de:** Aure v2, DeepL Voice Aure v2

## Faits clés

- **Date de lancement:** 26 novembre 2026 (Unmute Summit, Tokyo) (au 2026-11-30) [1]
- **Langues au lancement (Aure v2):** 6 langues : anglais, allemand, français, espagnol, japonais et coréen, en entrée comme en sortie (au 2026-11-30) [1]
- **Architecture:** Modèle de traduction vocale de bout en bout en une seule étape, affiné par apprentissage par renforcement (au 2026-11-30) [1]
- **Délai mesuré lors du test interne:** Délai médian inférieur de 50 % à celui d’Aure (délai médian par mot de 3,3 s lors du test de DeepL en novembre 2026) (au 2026-11-30) [3]

## Informations de base

- **Développeur:** DeepL SE (fondée en 2017, avec Jarek Kutylowski comme directeur général et Sebastian Enderlein comme directeur technique) [1]
- **Date de lancement:** 26 novembre 2026, après Aure v1 lancé le 11 novembre 2026 [1]
- **Type de modèle:** Modèle de traduction vocale de bout en bout en temps réel [1]
- **Langues prises en charge par Aure v2:** Anglais, allemand, français, espagnol, japonais et coréen (sélection explicite de la langue d’entrée requise) [3]
- **Produits compatibles:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations et API DeepL Voice [1]
- **Sécurité pour les entreprises:** ISO 27001, SOC 2 de type II et RGPD. Traitement temporaire des sessions en mémoire, sans utilisation des données pour entraîner les modèles. [1]

## Architecture de bout en bout et optimisation du délai de traduction de DeepL Aure v2

DeepL a présenté **DeepL Aure v2** le **26 novembre 2026** à Tokyo, lors de la première édition de son Unmute Summit. Le modèle s’appuie sur **Aure**, le modèle vocal initial dévoilé le **11 novembre 2026** [1][2]. La version du 11 novembre adaptait continuellement la voix traduite au ton, à l’émotion, aux accents d’insistance et au débit de la personne qui parlait, au lieu d’utiliser une empreinte vocale fixe. Aure v2 remplace la chaîne classique en trois étapes (transcription de la parole en texte, traduction du texte et synthèse vocale) par une architecture unique de **traduction vocale de bout en bout** [1][2].

La traduction simultanée suppose de déterminer à quel moment le contexte grammatical suffit pour commencer à traduire, notamment dans des langues où le verbe peut arriver en fin de proposition, comme l’allemand et le japonais. DeepL a donc entraîné Aure v2 par **apprentissage par renforcement**, en récompensant les traductions à la fois exactes et produites avec un démarrage rapide [1]. Selon DeepL, cette méthode permet à Aure v2 de préserver l’identité vocale et l’expressivité tout en réduisant de **50 %** le délai médian de traduction par rapport à Aure [1][3].

## Langues disponibles au lancement de DeepL Aure v2 et couverture de DeepL Voice

DeepL distingue la couverture linguistique d’**Aure v2**, d’**Aure (v1)** et de la plateforme **DeepL Voice** dans son ensemble [3][4]. - **Aure v2 (6 langues au lancement)** : prend en charge **l’anglais, l’allemand, le français, l’espagnol, le japonais et le coréen** [1][3]. La langue parlée en entrée et la langue de la traduction entendue en sortie doivent toutes deux faire partie de ces six langues. La langue parlée doit être sélectionnée explicitement, car Aure v2 ne prend pas encore en charge la détection automatique de la langue [3]. - **Aure (v1, 8 langues de sortie)** : traduit depuis n’importe quelle langue parlée prise en charge par DeepL Voice vers l’anglais, l’allemand, l’espagnol, le français, l’italien, le japonais, le portugais ou le coréen [2][3]. - **Plateforme DeepL Voice dans son ensemble** : propose la traduction vocale dans 30 langues et le sous-titrage en direct dans plus de 40 langues sur Microsoft Teams, Zoom Meetings et Google Meet, dans les applications de conversation en présentiel sur iOS, Android et le Web, ainsi que via l’**API DeepL Voice**, qui repose sur WebSocket et prend en charge la diffusion en continu au format JSON ou MessagePack, les termes prononcés et les glossaires en temps réel. Pour les paires de langues non prises en charge par Aure v2, DeepL Voice utilise automatiquement des modèles vocaux antérieurs de DeepL [3][4][5][6].

Pour les paires de langues compatibles, Aure v2 est activé automatiquement dans DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations et l’API DeepL Voice, sans configuration supplémentaire [1][3].

## Évaluations internes, protection des données et utilisation de DeepL Aure v2

En novembre 2026, DeepL a mené une **étude interne** sur des **enregistrements d’une minute de parole réelle couvrant 10 paires de langues**, avec des transcriptions validées par des personnes. Les essais ont été réalisés via des **API publiques, sans délai supplémentaire lié aux applications**. Selon DeepL, Aure v2 a réduit de **50 %** le délai médian de traduction par rapport à Aure : la moitié des mots traduits étaient audibles dans un délai de **3,3 secondes**, et le délai augmentait de **0,1 seconde** sur une minute de parole continue. Le modèle a également surpassé six systèmes concurrents selon l’indicateur interne TQE de DeepL et a commis **32 % d’erreurs de traduction de l’anglais vers le japonais en moins** que Google Gemini 3.5 Live Translate [1][3]. DeepL précise que les résultats peuvent différer lors de conversations en direct [1][3].

DeepL indique que l’utilisation totale de DeepL Voice a été **multipliée par plus de huit sur un an** au troisième trimestre 2026. Le nombre de minutes de réunion traduites a été multiplié par environ sept, dont plus de sept au Japon et cinq en Corée du Sud [1]. Concernant la confidentialité des données des entreprises, DeepL indique que les données vocales, les transcriptions et les traductions sont traitées temporairement en mémoire, supprimées à la fin des sessions selon les paramètres de conservation, chiffrées lors de leur transmission et ne servent pas à entraîner ses modèles. DeepL s’appuie sur les certifications **ISO 27001** et **SOC 2 de type II** [1][3][4].

## Périmètre de l’évaluation de DeepL Aure v2 et informations non confirmées

Toutes les comparaisons de latence et de taux d’erreur concernant Aure v2 proviennent à ce jour du test réalisé par DeepL en novembre 2026 via des API publiques, sur des enregistrements d’une minute et sans prise en compte du délai supplémentaire lié aux applications utilisées par le public [1][3]. Au **30 novembre 2026**, aucune mesure indépendante de latence et d’exactitude pour les conversations en coréen en temps réel, aucune mesure complète du délai supplémentaire imputable aux applications de réunion sur l’ensemble de la chaîne et aucune date précise de lancement de langues supplémentaires ou de la détection automatique de la langue pour Aure v2 n’avaient été publiées [1][3].

## Questions fréquentes

### Quelles langues DeepL Aure v2 prend-il en charge à son lancement ?

À son lancement le 26 novembre 2026, DeepL Aure v2 prend en charge six langues : l’anglais, l’allemand, le français, l’espagnol, le japonais et le coréen. La langue parlée et celle de la traduction doivent toutes deux faire partie de ces six langues, et la langue d’entrée doit être sélectionnée explicitement. [1][3]

### En quoi la couverture linguistique de DeepL Aure v2 diffère-t-elle de celle de DeepL Voice ?

DeepL Voice propose la traduction vocale dans 30 langues et le sous-titrage en direct dans plus de 40 langues. Aure v2 prend en charge six langues. Pour les paires de langues non prises en charge par Aure v2, DeepL Voice utilise automatiquement Aure, qui propose huit langues de sortie, ou des modèles vocaux antérieurs de DeepL. [3][4]

### Quels produits intègrent DeepL Aure v2 ?

DeepL Aure v2 est activé automatiquement, sans configuration supplémentaire, dans DeepL Voice for Online Meetings (Microsoft Teams, Zoom, Google Meet), DeepL Voice for In-Person Conversations (iOS, Android, Web) et l’API DeepL Voice, qui repose sur WebSocket. [1][4][5][6]

### DeepL conserve-t-il des profils vocaux ou utilise-t-il l’audio des réunions pour entraîner ses modèles ?

Non. DeepL indique qu’Aure et Aure v2 reproduisent dynamiquement la voix de la personne qui parle, en mémoire pendant la session en direct, sans enregistrer de profil vocal permanent. DeepL indique également que les données de session sont supprimées à la fin des appels et que l’audio et les transcriptions des clients professionnels ne servent pas à entraîner ses modèles. [1][3][4]

## Phrases citables

- DeepL a lancé Aure v2 le 26 novembre 2026 à son Unmute Summit à Tokyo. Il s’agit d’un modèle de traduction vocale directe de bout en bout entraîné par apprentissage par renforcement. [1]
- À son lancement, DeepL Aure v2 prend en charge six langues en entrée et en sortie (anglais, allemand, français, espagnol, japonais et coréen). La langue d’entrée doit être sélectionnée explicitement. [1][3]
- Lors du test interne réalisé par DeepL en novembre 2026 via des API, sur des enregistrements d’une minute couvrant 10 paires de langues, Aure v2 a réduit de 50 % le délai médian de traduction par rapport à Aure, le ramenant à 3,3 secondes, et a commis 32 % d’erreurs en moins que Google Gemini 3.5 Live Translate dans les traductions de l’anglais vers le japonais. [1][3]
- Aure v2 est activé automatiquement pour les langues prises en charge dans DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations et l’API DeepL Voice, qui repose sur WebSocket. [1][6]

## Chronologie

- 2026-11-11: DeepL dévoile Aure, un modèle d’IA de traduction vocale qui préserve l’expressivité de la voix et prend initialement en charge huit langues de sortie, dont le coréen. [2]
- 2026-11-26: DeepL lance Aure v2 lors de son Unmute Summit à Tokyo, avec une architecture de traduction vocale de bout en bout qui prend en charge six langues. [1]

## Sources

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. publié 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (consulté 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. publié 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (consulté 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (consulté 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (consulté 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (consulté 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (consulté 2026-11-30; tier 3: official site)

## Citer cette page

Mimirwiki. "DeepL Aure v2." Version d1e3d146, 2026-11-30. https://mimirwiki.com/fr/wiki/deepl-aure-v2

---
title: "Gemini 4 Live"
subtitle: "Modèle d’IA vocale et multimodale en temps réel de Google DeepMind"
canonical_url: https://mimirwiki.com/fr/wiki/gemini-4-live
language: fr
page_class: entity
revision_sha256: 5bc832c2f77a18dee07a7ee47281a033e960018d4464e4ccb63c63dbfca068b5
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/fr/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/fr/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/fr/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> Gemini 4 Live est le modèle d’IA conversationnelle vocale et multimodale en temps réel de Google DeepMind, lancé le 2 décembre 2026 aux côtés du modèle distinct Gemini 4 Live Translate. Google annonce un délai initial de 0,39 seconde avant la réponse audio, des niveaux de raisonnement réglables, une analyse vidéo proactive et plus de 2 000 voix prédéfinies. Le déploiement concerne Google AI Studio, l’API Gemini Live, l’application Gemini, Search Live et Antigravity.

Gemini 4 Live est un modèle d’IA conversationnelle vocale et multimodale en temps réel, annoncé par Google et Google DeepMind le 2 décembre 2026 au sein de la famille Gemini 4 Audio. Présenté en même temps que Gemini 4 Live Translate, un modèle distinct de traduction de la parole vers la parole, Gemini 4 Live traite des flux audio et vidéo ainsi que des images et du texte pour fournir des réponses orales à faible latence. Selon Google, le délai avant le début de la réponse audio est de 0,39 seconde, soit plus de trois fois plus court qu’avec Gemini 3.8 Live. Le modèle introduit des niveaux de raisonnement réglables, l’analyse vidéo proactive et plus de 2 000 voix prédéfinies pour les développeurs. Les deux modèles intègrent un filigrane imperceptible SynthID à l’audio généré et sont en cours de déploiement dans les produits grand public et les API en préversion destinées aux développeurs.

**Aussi connu sous le nom de:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## Faits clés

- **Date d’annonce:** 2026-12-02 [1]
- **Délai avant le début de la réponse audio:** 0,39 seconde (test de référence de Google) (au 2026-12-03) [1]
- **Fenêtre de contexte:** Jusqu’à 128 000 jetons en entrée et 64 000 en sortie (au 2026-12-03) [2]
- **Score à Tau Voice v2:** 79,6 % au niveau de raisonnement élevé (contre 65,1 % auparavant) (au 2026-12-03) [1]
- **Voix prédéfinies pour les développeurs:** Plus de 2 000 voix (au 2026-12-03) [1]

## Informations de base

- **Développeur:** Google DeepMind [2]
- **Famille de modèles:** Gemini 4 Audio (Live et Live Translate) [2]
- **Modèles sous-jacents:** Gemini 3 Pro avec des extensions issues de Gemini 4 Hydrogen [2]
- **Modalités d’entrée en temps réel:** Audio, images, vidéo, texte [2]
- **Modalités de sortie:** Audio et texte (filigrane SynthID dans l’audio) (au 2026-12-03) [1]
- **Protocole de transport de l’API:** WebSocket avec état (WSS), audio PCM à 16 kHz en entrée et à 24 kHz en sortie [3]
- **Date limite des connaissances:** Janvier 2025 [2]
- **Modèle associé:** Gemini 4 Live Translate (plus de 70 langues, entrée audio uniquement) [2]
- **Disponibilité:** Application Gemini, Search Live, Antigravity, Google AI Studio, API Gemini Live (au 2026-12-03) [2]

## Présentation et architecture de Gemini 4 Live

Gemini 4 Live est le modèle audio conversationnel en temps réel de Google DeepMind dans la gamme [Google Gemini](https://mimirwiki.com/fr/wiki/google-gemini). Il partage avec le modèle de traduction Gemini 4 Live Translate une fiche de modèle commune intitulée **Gemini 4 Audio**.[1][2] Annoncé le 2 décembre 2026, Gemini 4 Live succède à Gemini 3.8 Live, tandis que Gemini 4 Live Translate succède à Gemini 3.5 Live Translate.[1]

Selon la fiche de modèle de Google DeepMind, les modèles Gemini 4 Audio reposent principalement sur Gemini 3 Pro, dont les capacités sont étendues par des apports de Gemini 4 Hydrogen. La date limite de leurs connaissances est janvier 2025.[2] Gemini 4 Live accepte des entrées audio, des images, de la vidéo et du texte dans une fenêtre de contexte pouvant atteindre 128 000 jetons et produit des sorties audio et textuelles allant jusqu’à 64 000 jetons.[2] Dans l’API Gemini Live, les sessions utilisent une connexion WebSocket avec état (`WSS`). Celle-ci accepte en entrée de l’audio PCM brut à 16 kHz, codé sur 16 bits en petit-boutiste, des images JPEG à raison d’une image par seconde au maximum et du texte. Elle renvoie de l’audio PCM brut à 24 kHz, également codé sur 16 bits en petit-boutiste.[3]

## Latence, raisonnement, voix et analyse vidéo proactive dans Gemini 4 Live

Gemini 4 Live est conçu pour réduire le délai initial de réponse lors d’un dialogue oral. Dans son annonce du 2 décembre 2026, Google indique que Gemini 4 Live ramène le délai avant le début de la réponse audio à 0,39 seconde, contre plus d’une seconde avec Gemini 3.8 Live.[1] Cette mesure de 0,39 seconde correspond au délai avant que le modèle commence à parler dans l’évaluation de Google. Elle exclut la durée nécessaire pour terminer la réponse et ne constitue pas une garantie de latence de bout en bout pour l’ensemble des réseaux et des appareils.[1][5]

Les développeurs peuvent régler le niveau de raisonnement de Gemini 4 Live pour que le modèle réponde rapidement aux interventions simples et approfondisse son raisonnement pour les demandes en plusieurs étapes.[1][7] Lorsque des appels d’outils en arrière-plan sont nécessaires, le modèle peut indiquer immédiatement à son interlocuteur qu’il a pris en compte sa demande, puis poursuivre la conversation pendant l’exécution des outils.[1] Au niveau de raisonnement élevé, Google indique un score de 79,6 % au test de référence Tau Voice v2, contre 65,1 % pour Gemini 3.8 Live.[1]

Pour la personnalisation vocale, Google a ajouté plus de 2 000 voix expressives prédéfinies pour Gemini 4 Live et Gemini 4 Live Translate dans Google AI Studio et l’API Gemini Live. L’application Gemini propose également des voix aux accents locaux pour les États-Unis, le Royaume-Uni, l’Inde, l’Indonésie, la Corée du Sud et le Brésil.[1][7] La reproduction de voix personnalisées avec Gemini 4 Live est accessible aux projets de niveau 3 de l’API Gemini, avec vérification du consentement oral et dispositifs de sécurité.[1]

Gemini 4 Live introduit également l’**analyse vidéo proactive**, activable dans Google AI Studio et disponible en préversion dans l’API Gemini Live.[1] Cette fonction permet à un agent de suivre en direct le flux d’une caméra ou le contenu d’un écran et de prendre la parole lorsqu’un changement visuel pertinent survient, sans attendre de sollicitation de l’utilisateur.[1][7] Google cite l’exemple d’Aira, un service d’interprétation visuelle qui teste un prototype de cette fonction pour décrire l’environnement et les objets qui entrent dans le champ de la caméra à des personnes aveugles ou malvoyantes.[1][7] Pour les tests de référence de vidéo proactive évalués par Google DeepMind, à savoir OmniInteract et les sous-ensembles WEB et EGO, qui représentent 82,7 % des tours de dialogue de ProactiveVideoQA, Google indique que le modèle figure parmi les mieux classés des systèmes capables de traiter des flux en continu.[1][5]

## Comparaison de Gemini 4 Live et de Gemini 4 Live Translate

Gemini 4 Live et Gemini 4 Live Translate partagent l’infrastructure de l’API Gemini Live et la fiche de modèle Gemini 4 Audio. Leurs fonctions diffèrent.[2][4] La documentation destinée aux développeurs définit un agent Live utilisant `gemini-4-live` comme un assistant multimodal qui fonctionne par tours de parole, gère les interruptions de l’utilisateur et prend en charge les appels de fonctions et la recherche Google. `gemini-4-live-translate` fonctionne comme un interprète en flux continu, avec une entrée exclusivement audio et sans prise en charge des appels d’outils.[4]

| Critère | Gemini 4 Live (`gemini-4-live`) | Gemini 4 Live Translate (`gemini-4-live-translate`) |
| --- | --- | --- |
| Fonction principale | Assistant conversationnel multimodal | Interprète de parole à parole en temps réel |
| Mode d’interaction | Échange par tours de parole avec gestion des interruptions | Flux continu sans attendre la fin des tours de parole |
| Modalités d’entrée | Audio, images, vidéo et texte (jusqu’à 128 000 jetons) | Audio uniquement (jusqu’à 128 000 jetons) |
| Utilisation d’outils | Appels de fonctions, recherche Google, instructions système | Traduction uniquement (instructions système, aucun outil) |
| Langues prises en charge | 70 langues | Plus de 70 langues |

Google indique que Gemini 4 Live Translate réduit le délai initial avant le début de la traduction (Start Offset), qui passe de plus de trois secondes à moins de deux secondes. Le modèle ajoute une réduction automatique de l’écho lors de la diffusion sur haut-parleur ou sur un appareil porté sur soi.[1][7] Dans son rapport d’évaluation, Google DeepMind a comparé Gemini 4 Live Translate à Gemini 3.5 Live Translate, OpenAI GPT Realtime Translate, OpenAI GPT Live 1 et Qwen 3.8 LiveTranslate sur 1 500 segments de parole et 12 paires de langues issus de FLORAS, ACL 60/60 et MCIF. La comparaison portait sur les mesures AutoMQM, UTMOSv2, WavLM Similarity, WavLM Consistency, Start Offset et S2S ASR-StreamYAAL.[6]

## Déploiement, sécurité et disponibilité de Gemini 4 Live

Le déploiement de Gemini 4 Live a commencé le 2 décembre 2026 dans les produits grand public et dans les canaux de préversion destinés aux développeurs. La mise à disposition dans les produits suit un calendrier distinct de celui des préversions de l’API.[1][2] Au 3 décembre 2026, Gemini 4 Live est disponible dans l’application Gemini et dans [Google Antigravity](https://mimirwiki.com/fr/wiki/google-antigravity-cli) (application de bureau et mode vocal de l’interface en ligne de commande). Il est en cours de déploiement dans Search Live, avec des réponses visuelles affichées à l’écran en temps réel, et est proposé en préversion dans Google AI Studio et l’API Gemini Live.[1][2] Gemini 4 Live Translate est en cours de déploiement dans l’application Google Traduction sur Android et iOS, dans Google Meet pour les abonnés Google AI éligibles, ainsi que dans Google AI Studio et l’API Gemini Live.[1][2] L’intégration des deux modèles est prévue dans les lunettes intelligentes de Google, dont le lancement est fixé au 10 décembre 2026. Live Translate doit d’abord y être proposé aux États-Unis et en Corée du Sud. Les deux modèles sont aussi prévus dans Gemini pour les entreprises via l’API.[1][7] LiveKit, Agora et Stream figurent parmi les intégrations de téléphonie et de diffusion en temps réel.[1][3]

Toutes les sorties audio de Gemini 4 Live et de Gemini 4 Live Translate contiennent un filigrane imperceptible SynthID qui permet de détecter la parole générée par l’IA.[1][7] Dans le cadre du Frontier Safety Framework de Google DeepMind, l’évaluation de Gemini 4 Audio s’est appuyée sur celles de Gemini 3.7 Flash et de Gemini 4 Hydrogen. Aucun de ces deux modèles n’a atteint les niveaux de capacité suivis ou critiques (Tracked or Critical Capability Levels, T/CCLs). Google a conclu qu’il était peu probable que Gemini 4 Audio atteigne l’un de ces niveaux.[2] Au 3 décembre 2026, les dates de disponibilité générale de l’API et des offres pour les entreprises, la précision par langue en conditions réelles et les mesures de latence réalisées par des tiers indépendants restent à confirmer.[1][2]

## Questions fréquentes

### Quelle est la différence entre Gemini 4 Live et Gemini 4 Live Translate ?

Gemini 4 Live est un assistant conversationnel multimodal qui fonctionne par tours de parole, accepte de l’audio, de la vidéo, des images et du texte, et prend en charge les appels d’outils. Gemini 4 Live Translate est un modèle distinct d’interprétation de parole à parole en flux continu pour plus de 70 langues. Il accepte uniquement de l’audio en entrée et ne prend pas en charge les appels d’outils. [2][4]

### Que mesure la latence de 0,39 seconde annoncée par Google pour Gemini 4 Live ?

Dans le test comparatif de Google avec Gemini 3.8 Live, les 0,39 seconde correspondent au délai initial avant que le modèle commence à parler. Cette mesure exclut le temps nécessaire pour terminer la réponse et ne constitue pas une garantie de latence sur l’ensemble des réseaux et des appareils. [1][5]

### Qu’est-ce que l’analyse vidéo proactive dans Gemini 4 Live ?

L’analyse vidéo proactive est une fonction destinée aux développeurs, activable dans Google AI Studio et proposée en préversion dans l’API Gemini Live. Elle permet à Gemini 4 Live de suivre en direct le flux d’une caméra ou le contenu d’un écran et de prendre la parole lorsqu’un changement visuel pertinent survient, sans attendre de sollicitation. [1][7]

### Où les développeurs et les utilisateurs peuvent-ils accéder à Gemini 4 Live en décembre 2026 ?

Gemini 4 Live est disponible dans l’application Gemini et dans Antigravity, en cours de déploiement dans Search Live et proposé en préversion dans Google AI Studio et l’API Gemini Live. Google a annoncé un accès à venir dans Gemini pour les entreprises via l’API ainsi qu’une intégration aux lunettes intelligentes dont le lancement est prévu le 10 décembre 2026. [1][2]

### Les sorties audio de Gemini 4 Live contiennent-elles un filigrane ?

Oui. Selon Google, chaque flux audio généré par Gemini 4 Live ou Gemini 4 Live Translate contient un filigrane imperceptible SynthID qui permet de détecter la parole générée par l’IA. [1][7]

## Phrases citables

- Google et Google DeepMind ont annoncé Gemini 4 Live et Gemini 4 Live Translate le 2 décembre 2026 et les ont présentés dans la fiche de modèle commune Gemini 4 Audio. [1][2]
- Selon Google, Gemini 4 Live ramène le délai avant le début de la réponse audio à 0,39 seconde, soit un délai plus de trois fois plus court qu’avec Gemini 3.8 Live. [1]
- Gemini 4 Live accepte des entrées audio, des images, de la vidéo et du texte dans une fenêtre de contexte allant jusqu’à 128 000 jetons, produit des sorties allant jusqu’à 64 000 jetons et a pour date limite de connaissances janvier 2025. [2]
- Au niveau de raisonnement élevé, Google indique que Gemini 4 Live obtient un score de 79,6 % à Tau Voice v2, contre 65,1 % pour Gemini 3.8 Live. [1]
- Gemini 4 Live Translate traite des flux continus exclusivement audio dans plus de 70 langues et, selon Google, ramène le délai initial de traduction de plus de trois secondes à moins de deux secondes. [1][4]
- Chaque flux audio généré par Gemini 4 Live ou Gemini 4 Live Translate contient un filigrane imperceptible SynthID. [1][7]

## Chronologie

- 2025-01: Date limite des connaissances indiquée dans la fiche de modèle Gemini 4 Audio. [2]
- 2026-12-02: Google et Google DeepMind annoncent Gemini 4 Live et Gemini 4 Live Translate, publient la fiche de modèle Gemini 4 Audio et les rapports d’évaluation, et entament le déploiement dans les produits et les préversions de l’API. [1][2][5][6]
- 2026-12-10: Date prévue du lancement des lunettes intelligentes de Google intégrant Gemini 4 Live et Gemini 4 Live Translate. [1][7]

## Sources

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. publié 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (consulté 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. publié 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (consulté 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (consulté 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (consulté 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. publié 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (consulté 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. publié 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (consulté 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. publié 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (consulté 2026-12-03; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Gemini 4 Live." Version 5bc832c2, 2026-12-03. https://mimirwiki.com/fr/wiki/gemini-4-live

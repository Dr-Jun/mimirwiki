---
title: "Amazon Transcribe Turbo"
subtitle: "Modèle de reconnaissance vocale de nouvelle génération d'AWS en préversion publique pour les charges de travail par lots, en streaming et d'agents vocaux"
canonical_url: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
language: fr
page_class: entity
revision_sha256: 1346b29b6903ac7ab536c4ee696d973e584292b195ea90d4c26d335391634366
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> Lancé en préversion publique dans la région US East (Ohio) le 25 novembre 2026, Amazon Transcribe Turbo vise une meilleure précision de transcription et une réactivité accrue des agents vocaux, en mode par lots comme en streaming. Selon AWS, le modèle réduit d'environ 16 % les erreurs de mots dans six langues, dont l'arabe, et d'environ 6 % les erreurs de caractères en chinois, en japonais et en coréen pour les traitements par lots. La préversion en streaming ajoute les fonctions Semantic Turn-Taking et Runtime ASR Hints pour l'anglais et cinq langues européennes.

Amazon Transcribe Turbo est le modèle de reconnaissance automatique de la parole (ASR) de nouvelle génération d'Amazon Web Services (AWS), intégré à Amazon Transcribe. Lancé en préversion publique le 25 novembre 2026, il est destiné aux centres de contact, aux systèmes de réponse vocale interactive (IVR) et aux agents vocaux conversationnels.

**Aussi connu sous le nom de:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## Faits clés

- **Fournisseur et service:** Amazon Web Services (AWS), au sein d'Amazon Transcribe (au 2026-11-29) [1]
- **Date et région de la préversion publique:** 25 novembre 2026 ; région US East (Ohio) (la version par lots en anglais est déjà disponible en GA dans la plupart des régions AWS) (au 2026-11-29) [2]
- **Langues de la préversion : traitement par lots et streaming:** Le traitement par lots ajoute le portugais, le français, l'italien, l'allemand, l'espagnol, l'arabe, le chinois, le japonais et le coréen ; le streaming couvre l'anglais, le portugais, le français, l'italien, l'allemand et l'espagnol (au 2026-11-29) [2]
- **Fonctions de streaming pour agents vocaux:** Semantic Turn-Taking (détection sémantique de la fin d'un tour de parole) et Runtime ASR Hints (vocabulaire personnalisé intégré en ligne) (au 2026-11-29) [2]

## Informations de base

- **Nom du produit:** Amazon Transcribe Turbo [1]
- **Développeur:** Amazon Web Services (AWS) [1]
- **Service parent:** Amazon Transcribe [3]
- **Statut de publication:** Préversion publique (25 nov. 2026, US East Ohio) ; version par lots en anglais en GA dans la plupart des régions [2]
- **Cas d'usage principaux:** Centres de contact, systèmes IVR et agents vocaux en temps réel [2]

## Vue d'ensemble au sein d'Amazon Transcribe

**Amazon Transcribe Turbo** est le modèle de reconnaissance vocale de nouvelle génération d'**Amazon Transcribe**, le service géré de reconnaissance automatique de la parole (ASR) d'AWS, qui convertit en texte des fichiers audio et des flux audio en direct [1][3][7]. Annoncé en préversion publique le **25 novembre 2026** dans la région AWS **US East (Ohio)**, Turbo est conçu pour les centres de contact, les systèmes de réponse vocale interactive (IVR) et les agents vocaux basés sur l'IA [1][2].

Dans l'architecture plus large d'Amazon Transcribe, les développeurs choisissent entre la **transcription par lots** asynchrone (traitement de fichiers audio stockés) et la **transcription en streaming** en temps réel (envoi d'audio en direct via des connexions HTTP/2 ou WebSocket). La facturation suit le modèle de paiement à l'usage d'Amazon Transcribe [3][4][6][7].

## Couverture linguistique par lots et en streaming, et précision annoncée

Lors du lancement de la préversion publique le 25 novembre 2026, AWS a distingué la couverture linguistique et les gains de précision annoncés entre les modes par lots et en streaming [2][5] :

| Mode | Langues couvertes en préversion | Gain de précision annoncé par AWS par rapport au modèle de production précédent |
| --- | --- | --- |
| **Transcription par lots** | Anglais (déjà en GA sur Turbo dans la plupart des régions AWS) ; la préversion ajoute le portugais, le français, l'italien, l'allemand, l'espagnol, l'arabe, le chinois, le japonais et le coréen | Environ **16 % d'erreurs de mots en moins** en portugais, français, italien, allemand, espagnol et arabe ; environ **6 % d'erreurs de caractères en moins** en chinois, japonais et coréen [2] |
| **Transcription en streaming** | Anglais, portugais, français, italien, allemand et espagnol | Environ **14 % d'erreurs de mots en moins** en anglais ; environ **11 % d'erreurs de mots en moins** en portugais, français, italien, allemand et espagnol [2] |

Dans les modes par lots comme en streaming, AWS indique que Turbo met en forme les éléments dictés, comme les numéros de téléphone, les dates et les nombres, sous leur forme écrite standard [2]. Lors du lancement de la préversion, le **coréen** fait partie de la préversion par lots et non de l'ensemble initial de langues de la préversion en streaming [2][5].

## Fonctions pour agents vocaux : Semantic Turn-Taking et Runtime ASR Hints

Pour les agents vocaux en streaming en temps réel, Amazon Transcribe Turbo introduit deux fonctions spécialisées en complément de la transcription en streaming standard [1][2][4] : - **Semantic Turn-Taking** : permet aux agents vocaux de détecter la fin de la prise de parole de l'interlocuteur en fonction de ce qui est dit et de la manière dont cela est exprimé, plutôt que de se fier uniquement à des délais de silence fixes [1][2]. - **Runtime ASR Hints** : permet aux applications clientes de transmettre, à chaque tour de dialogue, du vocabulaire personnalisé en ligne et du contexte conversationnel, afin que le moteur de reconnaissance s'adapte dynamiquement aux noms, codes ou termes métiers attendus [2].

## Disponibilité régionale, contexte tarifaire et points non confirmés

Si la version par lots en anglais de Turbo est déjà généralement disponible dans la plupart des régions AWS, la préversion publique du 25 novembre 2026 pour les fonctions multilingues de Turbo, par lots et en streaming, a été lancée dans la région **US East (Ohio)**. Les tarifs généraux d'Amazon Transcribe et la disponibilité des fonctions sont documentés dans la page tarifaire du service et dans les tableaux de langues d'AWS [2][5][6].

Au 29 novembre 2026, l'annonce de la préversion publique d'AWS ne confirme ni date de disponibilité générale (GA) pour les fonctions en préversion, ni calendrier d'extension de Turbo en streaming au coréen ou à d'autres langues, ni mesures de précision indépendantes de tiers au-delà des comparaisons internes d'AWS [1][2].

## Questions fréquentes

### Comment la couverture linguistique diffère-t-elle entre les modes par lots et en streaming dans la préversion d'Amazon Transcribe Turbo ?

Lors du lancement de la préversion publique le 25 novembre 2026, Turbo par lots couvre l'anglais (déjà en GA dans la plupart des régions AWS), ainsi que le portugais, le français, l'italien, l'allemand, l'espagnol, l'arabe, le chinois, le japonais et le coréen. La préversion de Turbo en streaming couvre l'anglais, le portugais, le français, l'italien, l'allemand et l'espagnol. Le coréen est donc initialement couvert uniquement en mode par lots. [2][5]

### Quels gains de précision AWS a-t-il annoncés pour Amazon Transcribe Turbo ?

Par rapport à son modèle de production précédent, AWS annonce environ 16 % d'erreurs de mots en moins pour la transcription par lots en portugais, français, italien, allemand, espagnol et arabe, et environ 6 % d'erreurs de caractères en moins en chinois, japonais et coréen. Pour le streaming, il annonce environ 14 % d'erreurs de mots en moins en anglais et 11 % en moins dans les cinq langues européennes. [2]

### Quelles nouvelles fonctions pour agents vocaux Amazon Transcribe Turbo ajoute-t-il au streaming ?

Turbo ajoute Semantic Turn-Taking, qui détecte la fin de la prise de parole d'un interlocuteur en fonction du sens et de la manière dont il s'exprime, et non du seul silence. Il ajoute aussi Runtime ASR Hints, qui permettent aux applications d'injecter du vocabulaire personnalisé en ligne et du contexte au niveau de chaque tour de dialogue. [1][2]

### Où la préversion publique d'Amazon Transcribe Turbo est-elle disponible ?

La préversion publique a été lancée le 25 novembre 2026 dans la région AWS US East (Ohio), tandis que la version par lots en anglais de Turbo est déjà généralement disponible dans la plupart des régions AWS. [2]

## Phrases citables

- Le 25 novembre 2026, AWS a lancé Amazon Transcribe Turbo en préversion publique dans la région US East (Ohio) pour la transcription par lots et en streaming. [1][2]
- Selon AWS, la version par lots d'Amazon Transcribe Turbo réduit les erreurs de mots d'environ 16 % en portugais, français, italien, allemand, espagnol et arabe, et les erreurs de caractères d'environ 6 % en chinois, japonais et coréen. En streaming, elle réduit les erreurs de mots d'environ 14 % en anglais et de 11 % dans cinq langues européennes. [2]
- Le streaming d'Amazon Transcribe Turbo introduit Semantic Turn-Taking et Runtime ASR Hints, avec vocabulaire personnalisé intégré en ligne, pour les agents vocaux. [1][2][4]
- Amazon Transcribe fournit des services gérés de transcription vocale par lots et de streaming en temps réel, avec des fonctions documentées propres à chaque langue et une facturation à l'usage. [3][5][6][7]

## Chronologie

- 2026-11-25: AWS lance Amazon Transcribe Turbo en préversion publique dans la région US East (Ohio), avec des améliorations multilingues par lots et en streaming, Semantic Turn-Taking et Runtime ASR Hints. [1][2]

## Sources

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). publié 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (consulté 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. publié 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (consulté 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (consulté 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (consulté 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (consulté 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (consulté 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (consulté 2026-11-29; tier 3: official site)

## Citer cette page

Mimirwiki. "Amazon Transcribe Turbo." Version 1346b29b, 2026-11-29. https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo

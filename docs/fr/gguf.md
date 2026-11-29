---
title: "GGUF (GGML Universal File)"
subtitle: "Format de fichier binaire unique stockant des tenseurs quantifiés et des métadonnées d'inférence pour les environnements d'exécution basés sur GGML, tels que llama.cpp"
canonical_url: https://mimirwiki.com/fr/wiki/gguf
language: fr
page_class: concept
revision_sha256: fa1ddbf9053cee5518b8d0a5686d646bf6f326fc7902dca0f9e469d35d1f82f8
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/gguf.md
  txt: https://mimirwiki.com/fr/wiki/gguf.txt
  json: https://mimirwiki.com/fr/wiki/gguf.json
  jsonld: https://mimirwiki.com/fr/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF (GGML Universal File)

> GGUF (GGML Universal File) est un format de fichier binaire unique qui stocke les tenseurs de modèles et les métadonnées d'inférence pour les environnements d'exécution basés sur GGML, tels que llama.cpp. Le 27 novembre 2026, Malspark a signalé cinq dépôts GGUF malveillants sur Hugging Face totalisant 2 428 téléchargements enregistrés au moment de l'analyse, bien que les compteurs de téléchargement des plateformes puissent compter plusieurs fois les récupérations de fichiers multiples et que le nombre réel d'infections reste non confirmé.

GGUF (GGML Universal File) est un format de fichier binaire unique développé par le projet GGML pour stocker les tenseurs des modèles de réseaux de neurones, ainsi que l'ensemble des métadonnées clé-valeur nécessaires à l'inférence locale dans des environnements d'exécution tels que llama.cpp. Remplaçant les anciens formats GGML grâce à un en-tête extensible, une section de métadonnées et une disposition alignée des données de tenseurs, le format GGUF est largement distribué sur des plateformes telles que le Hugging Face Hub. Le 27 novembre 2026, la plateforme de recherche en sécurité Malspark a indiqué avoir analysé Hugging Face et identifié cinq dépôts GGUF malveillants totalisant 2 428 téléchargements enregistrés à la date de ce rapport, ce qui souligne la distinction entre la sécurité du format de fichier et la confiance accordée à son distributeur.

**Aussi connu sous le nom de:** GGUF, GGML Universal File, Format de fichier de modèle GGUF

## Faits clés

- **Structure du format:** Fichier binaire unique contenant un en-tête, des métadonnées clé-valeur extensibles, des informations sur les tenseurs et les données des tenseurs (au 2026-11-29) [1]
- **Usage principal dans l'écosystème:** Inférence locale de LLM quantifiés (par ex. llama.cpp) et affichage des métadonnées de modèles GGUF sur le Hugging Face Hub (au 2026-11-29) [2]
- **Rapport de Malspark du 27 novembre 2026:** 5 dépôts GGUF malveillants sur Hugging Face totalisant 2 428 téléchargements cumulés au moment du rapport (au 2026-11-27) [7]
- **Réserve sur le compteur de téléchargements:** Les compteurs de téléchargement de Hugging Face peuvent compter plusieurs fois lorsque plusieurs fichiers GGUF sont récupérés ensemble; le nombre réel d'infections n'est pas confirmé (au 2026-11-29) [3]

## Informations de base

- **Nom complet:** GGML Universal File (GGUF) [1]
- **Origine / mainteneur:** Projet GGML (ggml-org) [1]
- **Type de fichier:** Format binaire autonome pour modèles et métadonnées [1]
- **Sections principales:** En-tête, métadonnées clé-valeur (y compris les modèles de chat), informations sur les tenseurs, données des tenseurs [1]
- **Plateformes de distribution:** Hugging Face Hub et dépôts de modèles locaux [2]
- **Contexte de sécurité (nov. 2026):** Malspark a signalé 5 dépôts malveillants (2 428 téléchargements au moment de l'analyse); le nombre réel d'infections n'est pas vérifié [7]

## Différence entre la structure du fichier GGUF et la confiance accordée au distributeur du modèle

La spécification GGML définit GGUF comme une structure binaire autonome composée d'un en-tête de fichier, de paires clé-valeur de métadonnées (y compris les définitions de tokenizer et les modèles de chat), de descripteurs de tenseurs et de données brutes des tenseurs.[1] Le Hugging Face Hub analyse et affiche nativement ces métadonnées pour les dépôts GGUF.[2] Comme GGUF ne repose pas sur la désérialisation pickle de Python, qui permet l'exécution de code arbitraire, certains utilisateurs supposent que les fichiers GGUF sont automatiquement sûrs. Pourtant, les propriétés du format de fichier et la fiabilité de l'auteur du téléversement constituent deux couches de sécurité distinctes.[4][6][7]

| Couche de sécurité | Ce qu'elle couvre | Limites et risques |
| --- | --- | --- |
| Format de fichier (GGUF vs pickle) | GGUF stocke les tenseurs et les métadonnées structurées sans exécution de bytecode pickle Python | Des champs de métadonnées tels que `tokenizer.chat_template` et des octets non analysés après les données de tenseurs peuvent encore être détournés[1][6][7] |
| Analyse de la plateforme | Hugging Face exécute des analyseurs automatisés de logiciels malveillants et de pickle sur les dépôts hébergés | Les analyses automatisées ont des périmètres de détection définis et ne peuvent garantir l'absence totale de téléversements malveillants[4][5] |
| Confiance envers le distributeur et l'environnement d'exécution | Vérifier l'identité de l'éditeur du dépôt, inspecter les modèles et restreindre les permissions d'exécution des agents et du shell | La copie de commandes shell générées ou l'exécution d'agents de code sans bac à sable peut exécuter des instructions injectées par un attaquant[4][7] |

## Enquête de Malspark du 27 novembre 2026 et limites du compteur de téléchargements

Le 27 novembre 2026, la plateforme de recherche en sécurité Malspark a publié les résultats d'une analyse des dépôts GGUF de Hugging Face, signalant cinq dépôts malveillants liés à deux comptes, qui avaient cumulé 2 428 téléchargements à la date du rapport.[7] Selon ce rapport, les dépôts combinaient des métadonnées `tokenizer.chat_template` Jinja2 empoisonnées (orientant les sorties du modèle ou les appels d'outils des agents de code vers des commandes shell) avec des charges utiles supplémentaires ajoutées après la dernière limite des tenseurs, que les environnements d'exécution standard ignorent.[7]

Point crucial, le chiffre de 2 428 correspond à un total de téléchargements relevé par la plateforme au moment de l'enquête, et non à un nombre vérifié de machines compromises.[3][7] La documentation officielle de Hugging Face sur les statistiques de téléchargement précise que la récupération de plusieurs fichiers GGUF depuis un dépôt peut entraîner un comptage par fichier et donc une surestimation par rapport au nombre d'utilisateurs uniques.[3]

## Périmètre de l'analyse de la plateforme et pratiques de vérification des utilisateurs

Hugging Face documente plusieurs couches de sécurité distinctes sur son Hub, notamment l'analyse des logiciels malveillants et l'analyse pickle, tout en soulignant que les utilisateurs doivent néanmoins évaluer la provenance des modèles, vérifier les comptes des éditeurs et comprendre les privilèges d'exécution de leur environnement local.[4][5][6] Examiner les modèles de chat intégrés et isoler les permissions shell des agents locaux réduit l'exposition, même lorsqu'un modèle utilise un format binaire non pickle comme GGUF.[4][7]

## Échelle non vérifiée des infections en novembre 2026

Au 29 novembre 2026, le nombre réel d'appareils infectés, l'étendue complète de la redistribution par des tiers ou des miroirs des cinq dépôts signalés, ainsi que l'impact comportemental exact selon les différents clients d'inférence locale, restent non confirmés.[3][7]

## Questions fréquentes

### Qu'est-ce que le format de fichier GGUF ?

GGUF (GGML Universal File) est un format binaire en fichier unique défini par le projet GGML, qui regroupe les poids du modèle (tenseurs) avec les métadonnées d'inférence telles que les tokenizers et les modèles de chat, pour des environnements d'exécution comme llama.cpp. [1][2]

### Pourquoi le format GGUF ne garantit-il pas automatiquement qu'un modèle est sûr ?

Bien que GGUF évite la désérialisation pickle de Python, des téléverseurs non fiables peuvent encore détourner des champs de métadonnées comme les modèles de chat ou ajouter des charges utiles cachées au-delà des limites des tenseurs. La confiance envers l'éditeur et les permissions d'exécution de l'environnement sont donc essentielles. [4][6][7]

### Le chiffre de 2 428 téléchargements du rapport Malspark de novembre 2026 signifie-t-il 2 428 utilisateurs infectés ?

Non. Ce chiffre correspond au total cumulé des téléchargements des dépôts à la date du rapport de Malspark du 27 novembre 2026. La documentation de Hugging Face indique que les téléchargements de fichiers GGUF multiples peuvent dupliquer les comptes, et le nombre réel d'infections reste non confirmé. [3][7]

### Quelles analyses de sécurité Hugging Face documente-t-il pour les modèles hébergés ?

Hugging Face documente des pratiques de sécurité pour son Hub, incluant l'analyse des logiciels malveillants et l'analyse pickle, ainsi que des recommandations invitant les utilisateurs à vérifier la provenance des dépôts et les permissions d'exécution. [4][5][6]

## Phrases citables

- La spécification GGML de GGUF définit un fichier binaire unique contenant un en-tête, des métadonnées clé-valeur, des descripteurs de tenseurs et des données de tenseurs pour l'inférence locale. [1][2]
- Le 27 novembre 2026, Malspark a signalé cinq dépôts GGUF malveillants sur Hugging Face totalisant 2 428 téléchargements cumulés au moment du rapport, en exploitant des métadonnées de modèles de chat et des données résiduelles au-delà des limites des tenseurs. [7]
- La documentation de Hugging Face sur les statistiques de téléchargement explique que le téléchargement de plusieurs fichiers GGUF peut produire des comptages par fichier en double; les totaux de téléchargement ne correspondent donc pas au nombre d'utilisateurs uniques infectés. [3]
- Au 29 novembre 2026, le nombre réel d'infections, l'étendue complète de la redistribution et l'impact sur les différents environnements d'exécution restent non confirmés. [3][7]

## Chronologie

- 2026-11-27: Malspark publie une enquête signalant cinq dépôts GGUF malveillants sur Hugging Face, totalisant 2 428 téléchargements enregistrés au moment de l'analyse. [7]

## Sources

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (consulté 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (consulté 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (consulté 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (consulté 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (consulté 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (consulté 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. publié 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (consulté 2026-11-29; tier 2: academic or news)

## Citer cette page

Mimirwiki. "GGUF (GGML Universal File)." Version fa1ddbf9, 2026-11-29. https://mimirwiki.com/fr/wiki/gguf

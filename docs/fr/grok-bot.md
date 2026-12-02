---
title: "Grok Bot"
subtitle: "Agent d'IA professionnel qui exécute des routines et des compétences dans Slack, Microsoft Teams et des applications métier connectées"
canonical_url: https://mimirwiki.com/fr/wiki/grok-bot
language: fr
page_class: entity
revision_sha256: ea0885a02eefd6da46afeadf7a287f5fb5099376ae34fbfedcf2f4b8bc1213b5
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/grok-bot.md
  txt: https://mimirwiki.com/fr/wiki/grok-bot.txt
  json: https://mimirwiki.com/fr/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/fr/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> Dans Grok Bot 1.4.0 (publié le 30 novembre 2026), Grok a ajouté des déclencheurs événementiels et des filtres afin que les routines démarrent immédiatement à l'arrivée d'un e-mail, d'un message Slack, d'une mise à jour GitHub ou d'un webhook au lieu d'interroger à intervalle fixe. La version 1.6.0 a suivi le 1er décembre 2026 avec des améliorations des routines et des appels vocaux, tandis que la presse a indiqué que les déclencheurs événementiels étaient déployés par étapes à partir de 10 % des utilisateurs. La documentation officielle détaille les déclencheurs d'applications pris en charge et précise que les messages directs Slack ne peuvent pas déclencher d'exécution instantanée et reposent sur des vérifications périodiques. La date d'achèvement du déploiement complet et la disponibilité par forfait restent non confirmées.

Grok Bot (également orthographié GrokBot) est un agent d'IA professionnel qui se connecte à des outils tels que Slack, Microsoft Teams, Gmail et GitHub pour exécuter des flux de travail personnels et d'équipe en plusieurs étapes à l'aide d'ordinateurs cloud, de compétences réutilisables et de routines automatisées.

**Aussi connu sous le nom de:** GrokBot

## Faits clés

- **Type de produit:** Agent d'IA professionnel pour particuliers et équipes [1]
- **Mise à jour clé:** v1.4.0 (30 nov. 2026) : déclencheurs événementiels et filtres [2]
- **Dernière version relevée:** v1.6.0 (1er décembre 2026) [2]
- **Applications prises en charge:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, webhooks [3]
- **Limite notable:** Les MP Slack utilisent des vérifications périodiques [3]

## Informations de base

- **Nom du produit:** Grok Bot (GrokBot) [1]
- **Catégorie:** Agent d'IA professionnel / automatisation de flux [1]
- **Interfaces:** Chat, appels vocaux, notes vocales, Slack, Microsoft Teams [5]
- **Modèle d'exécution:** Ordinateur cloud par Bot ; compétences et routines ; MCP/API [5]
- **Version des déclencheurs:** v1.4.0 (30 novembre 2026) [2]
- **Version suivante:** v1.6.0 (1er décembre 2026) [2]
- **Services déclencheurs:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, messagerie du Bot, webhooks [3]
- **État du déploiement:** Déploiement progressif signalé (10 % au départ, en extension) [7]

## Présentation de Grok Bot et conception d'agent professionnel

Grok Bot est un agent d'IA professionnel proactif conçu pour opérer aux côtés des individus et des équipes au sein d'applications courantes de communication et de productivité telles que Slack, Microsoft Teams, Google Drive, Google Agenda, Gmail et Notion. Selon la documentation officielle, chaque Bot dispose de son propre ordinateur cloud pour utiliser des sites web et des applications d'entreprise, prend en charge des outils personnalisés via MCP ou API et peut collaborer avec d'autres Bots dans des canaux partagés.[1][5]

Les utilisateurs interagissent avec Grok Bot principalement par chat, appels vocaux ou notes vocales, et peuvent aussi inviter un Bot à des réunions Google Meet, Zoom ou Teams. Dans une étude de cas du 16 novembre 2026, l'éditeur a décrit le déploiement de cinq Team Bots dédiés chez SpaceXSI pour assurer de bout en bout des fonctions comptables (Provisioning, Billing, Billing Support, Cash Applications et Collections), en n'escaladant vers des humains que lorsqu'un arbitrage ou une approbation est nécessaire.[1][6]

## Compétences, routines et flux par démonstration dans Grok Bot

Grok Bot organise le travail répétable autour de deux primitives centrales : les compétences (skills) et les routines (routines). Une compétence enregistre des instructions réutilisables, les entrées requises, les étapes de validation, les formats de sortie et les limites d'approbation ; elle peut être conservée dans une bibliothèque privée partagée entre les Bots d'un utilisateur ou publiée pour des coéquipiers dès qu'une description est ajoutée.[4]

Une routine transforme une demande par chat ou un flux enregistré en tâche automatisée qui s'exécute selon un calendrier ou en réponse à un événement. Les utilisateurs peuvent également enseigner des flux de travail dans le navigateur par démonstration grâce à la fonction Teach a task plutôt que de rédiger chaque étape par écrit.[1][4]

## Déclencheurs événementiels et limites techniques de Grok Bot 1.4.0

Selon le journal des modifications officiel de Grok Bot, la version 1.4.0 (datée du 30 novembre 2026) a introduit des déclencheurs de routines basés sur des événements et des filtres conditionnels, ainsi que des autorisations d'achat pour les routines avec plafonds de dépenses. Au lieu de se réveiller selon un intervalle fixe d'interrogation (comme vérifier une boîte de réception toutes les 15 minutes), une routine déclenchée par événement ne s'exécute que lorsqu'un événement correspondant arrive, ce qui réduit la latence et évite de consommer des crédits d'utilisation lors de vérifications à vide.[2][7]

La documentation officielle des déclencheurs de routines répertorie la prise en charge d'événements instantanés pour Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, la boîte mail propre d'un Bot et les webhooks, en plus des vérifications planifiées et de la surveillance d'applications ou de pages web. Elle précise plusieurs contraintes clés : les déclencheurs n'agissent que sur la nouvelle activité, un déclencheur Gmail ou de surveillance d'application doit être l'unique déclencheur d'une routine, et les déclencheurs Slack ne peuvent pas écouter les messages directs (DM), si bien que les Bots continuent de vérifier les DM Slack à intervalle périodique. La version 1.6.0 du 1er décembre 2026 a ajouté un traitement de repli lorsqu'un déclencheur Gmail ne parvient pas à lire le courrier.[2][3]

## Déploiement progressif de Grok Bot et éléments non confirmés

Le 1er décembre 2026, TeslaNorth a rapporté que SpaceX Super Intelligence déployait progressivement les déclencheurs événementiels de Grok Bot 1.4.0, en citant des diapositives de lancement mentionnant un déploiement initial auprès de 10 % des utilisateurs ainsi que des déclarations d'Eric Zakariasson indiquant que le déploiement s'élargissait rapidement et que les utilisateurs pouvaient demander à leur Bot de mettre à jour leurs routines existantes.[7]

Au 2 décembre 2026, ni le calendrier exact d'achèvement pour une disponibilité sur 100 % des comptes ni la répartition de l'accès aux déclencheurs événementiels selon les offres d'abonnement n'ont été officiellement confirmés. De même, les retours informels de la communauté décrivant une migration manuelle de tâches ou de compétences entre Grok Bot et d'autres plateformes d'agents telles qu'OpenBot n'établissent ni compatibilité officielle entre plateformes ni prise en charge automatisée de la migration.[7]

## Questions fréquentes

### Qu'est-ce qui a changé dans Grok Bot 1.4.0 ?

Publié le 30 novembre 2026, Grok Bot 1.4.0 a introduit des déclencheurs événementiels et des filtres permettant aux routines de démarrer immédiatement lorsqu'un événement survient dans les applications connectées au lieu de suivre des interrogations planifiées fixes, ainsi que des autorisations facultatives d'achat dans les routines. [2]

### Quels services prennent en charge les déclencheurs événementiels instantanés dans Grok Bot ?

La documentation officielle de Grok Bot cite Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, la boîte e-mail propre du Bot et les webhooks comme déclencheurs événementiels, aux côtés des déclencheurs planifiés et de la surveillance d'applications ou de pages web. [3]

### Les messages directs Slack déclenchent-ils instantanément les routines de Grok Bot ?

Non. La documentation officielle indique que les déclencheurs Slack ne peuvent pas écouter les messages directs ; Grok Bot vérifie donc les messages directs Slack à intervalle périodique. [3]

### Les déclencheurs événementiels de Grok Bot sont-ils déjà accessibles à tous les utilisateurs ?

Selon la presse du 1er décembre 2026, les déclencheurs événementiels ont commencé à être déployés auprès de 10 % des utilisateurs et étaient en cours d'extension, mais la date d'achèvement complet et la disponibilité par forfait restent non confirmées. [7]

## Phrases citables

- Grok Bot se connecte à des outils de travail tels que Slack, Microsoft Teams, Google Drive, Gmail et Notion, en dotant chaque Bot d'un ordinateur cloud et d'une prise en charge MCP/API. [1][5]
- Grok Bot 1.4.0 (30 novembre 2026) a introduit des déclencheurs événementiels et des filtres afin que les routines s'exécutent à l'arrivée d'événements plutôt que de consommer du crédit sur des vérifications planifiées. [2][7]
- La documentation officielle mentionne Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, la messagerie du Bot et les webhooks comme déclencheurs, et précise que les déclencheurs Slack n'écoutent pas les messages directs. [3]
- Grok Bot organise les instructions réutilisables sous forme de compétences privées ou publiées pour l'équipe et les exécutions automatisées sous forme de routines. [4]
- Une étude de cas du 16 novembre 2026 a décrit cinq Team Bots chez SpaceXSI gérant Provisioning, Billing, Billing Support, Cash Applications et Collections avec des points d'approbation humaine. [6]
- Grok Bot 1.6.0 (1er décembre 2026) a ajouté un comportement de repli lorsqu'un déclencheur Gmail ne peut pas lire le courrier, tandis que les médias ont signalé le déploiement des déclencheurs de la version 1.4.0 à partir de 10 % des utilisateurs. [2][7]

## Chronologie

- 2026-11-16: Grok publie une étude de cas comptable détaillant cinq Team Bots exécutant des flux comptables de bout en bout avec étapes d'approbation humaine chez SpaceXSI. [6]
- 2026-11-30: Lancement de Grok Bot 1.4.0 avec des déclencheurs de routines basés sur des événements, des filtres conditionnels et des autorisations d'achat pour les routines. [2]
- 2026-12-01: Sortie de Grok Bot 1.6.0 avec gestion de repli du déclencheur Gmail et correctifs d'appels vocaux, tandis que les médias rapportent l'extension du déploiement progressif des déclencheurs événementiels. [2][7]

## Sources

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (consulté 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. publié 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (consulté 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (consulté 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (consulté 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (consulté 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. publié 2026-11-16. https://grok.com/news/grok-bot-accounting (consulté 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. publié 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (consulté 2026-12-02; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Grok Bot." Version ea0885a0, 2026-12-02. https://mimirwiki.com/fr/wiki/grok-bot

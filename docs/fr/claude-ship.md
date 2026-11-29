---
title: "Claude Ship"
subtitle: "Suite d'agents Anthropic pour l'examen, la correction et l'approbation des pull requests GitHub"
canonical_url: https://mimirwiki.com/fr/wiki/claude-ship
language: fr
page_class: entity
revision_sha256: 5f74e1b8cc732c89de3b2f2b698c2ee20e26da092eabcf3b1f7e2978dfc34201
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/claude-ship.md
  txt: https://mimirwiki.com/fr/wiki/claude-ship.txt
  json: https://mimirwiki.com/fr/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/fr/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  de: https://mimirwiki.com/de/wiki/claude-ship
  pt: https://mimirwiki.com/pt/wiki/claude-ship
  ru: https://mimirwiki.com/ru/wiki/claude-ship
  it: https://mimirwiki.com/it/wiki/claude-ship
  hi: https://mimirwiki.com/hi/wiki/claude-ship
  ar: https://mimirwiki.com/ar/wiki/claude-ship
---

# Claude Ship

> Claude Ship est la suite d'agents d'Anthropic pour les pull requests GitHub, accessible aux forfaits Claude Team et Enterprise : Code Review (disponible générale), PR Steward (bêta publique) et Claude Approvals (bêta publique). Annoncée le 23/11/2026, elle automatise les constats de revue de code, les commits de correction et les vérifications d'approbation fondées sur des politiques, tout en laissant l'application des fusions aux paramètres du dépôt et aux règles GitHub.

Claude Ship est un ensemble d'agents d'intelligence artificielle développés par Anthropic pour examiner les pull requests GitHub, y pousser des corrections et évaluer les politiques d'approbation qui s'y appliquent. Annoncé le 23/11/2026, Claude Ship regroupe trois agents : Code Review (disponible générale depuis le 15/10/2026), PR Steward (bêta publique) et Claude Approvals (bêta publique). Claude Ship est accessible aux forfaits Claude Team et Enterprise et fonctionne en complément des paramètres des dépôts ainsi que des contrôles de protection de branche ou des rulesets de GitHub.

**Aussi connu sous le nom de:** Agents Claude Ship, /ship

## Faits clés

- **Éditeur:** Anthropic [1]
- **Date d'annonce:** 2026-11-23 [1]
- **Statut des composants:** Code Review : disponible générale ; PR Steward et Claude Approvals : bêta publique (au 2026-11-24) [1]
- **Forfaits éligibles:** Forfaits Claude Team et Enterprise sur GitHub (au 2026-11-24) [4]

## Informations de base

- **Éditeur:** Anthropic [1]
- **Annoncé le:** 2026-11-23 [1]
- **Composants:** Code Review, PR Steward, Claude Approvals [4]
- **Statut de Code Review:** Disponible générale (depuis le 2026-10-15 ; aperçu de recherche le 2026-03-09) (au 2026-11-24) [3]
- **Statut de PR Steward:** Bêta publique (au 2026-11-24) [5]
- **Statut de Claude Approvals:** Bêta publique (au 2026-11-24) [6]
- **Plateforme:** GitHub (github.com ; GitHub Enterprise Server pris en charge pour Code Review et PR Steward) (au 2026-11-24) [5]
- **Forfaits:** Claude Team et Enterprise (au 2026-11-24) [4]
- **Modèle de facturation:** Facturation à l'usage en jetons ; Claude Approvals n'a pas de frais de base, mais les classificateurs de politiques et les Code Reviews déclenchés sont facturés à l'usage en jetons (au 2026-11-24) [1]
- **Point d'entrée CLI:** Commande /ship dans Claude Code [4]

## Présentation de Claude Ship et historique des versions

Claude Ship est un ensemble d'agents développés par [Anthropic](https://mimirwiki.com/fr/wiki/anthropic) pour faire progresser les pull requests GitHub à travers l'examen, les corrections et les vérifications d'approbation fondées sur des politiques.[1][4] Anthropic a annoncé Claude Ship le 23/11/2026 en combinant son produit existant Code Review avec deux nouveaux agents en bêta publique, PR Steward et Claude Approvals.[1] Les médias technologiques indépendants TechCrunch et The Verge ont couvert ce lancement le même jour.[11][12]

Code Review précède le lancement plus large de Claude Ship : Anthropic a présenté Code Review en aperçu de recherche pour les organisations Team et Enterprise le 09/03/2026, puis en a annoncé la disponibilité générale le 15/10/2026.[2][3] Au 24/11/2026, Code Review est disponible généralement, tandis que PR Steward et Claude Approvals restent en bêta publique, sans date annoncée de disponibilité générale.[1][5][6] Les développeurs peuvent aussi invoquer `/ship` dans Claude Code sur des pull requests individuelles pour pousser des modifications, ouvrir une pull request, lancer une revue et traiter les commentaires ainsi que les vérifications en échec.[1][4]

## Agents de Claude Ship et flux de travail des pull requests

Claude Ship répartit le traitement des pull requests entre trois agents pouvant s'exécuter automatiquement sur les dépôts configurés.[1][4]

- **Code Review** examine une pull request au regard de la base de code environnante grâce à plusieurs agents exécutés en parallèle, vérifie les constats pour écarter les faux positifs, classe les problèmes par gravité, puis publie un commentaire de synthèse et des commentaires en ligne sur les lignes concernées.[2][4] Les administrateurs peuvent choisir, par dépôt, les niveaux de revue `Quick`, `Standard` (par défaut) ou `Deep`.[3] Anthropic a indiqué lors de la disponibilité générale que la plupart des revues se terminaient en 6 à 10 minutes, contre environ 20 minutes pendant l'aperçu de recherche.[2][3] Au sein de l'équipe Claude Code, Anthropic a déclaré que le nombre de pull requests fusionnées a plus que doublé de juin à septembre 2026, tandis que la part des annulations a baissé de plus de 40 %.[1]
- **PR Steward** surveille les pull requests ouvertes dans une session cloud et pousse des commits pour corriger les vérifications CI en échec liées au code modifié, les conflits de fusion, les commentaires de revue émanant de personnes ou d'outils de revue comme Code Review, ainsi que la vérification Claude Approvals.[1][5] Après chaque envoi, PR Steward publie un commentaire décrivant ses modifications et la manière de les annuler.[1] Les développeurs peuvent guider PR Steward en commentant `@claude` avec des instructions, ou l'arrêter en commentant `@claude stop` ou en retirant le label `claude-pr-steward-watching`.[1][5] Par défaut, PR Steward ignore les pull requests en brouillon, celles provenant de forks, celles ouvertes par des bots et celles dont l'auteur n'a pas accès en écriture.[5] La documentation produit indique que PR Steward est conçu pour ne pas approuver ni fusionner les pull requests.[4][5]
- **Claude Approvals** évalue les pull requests au regard d'un fichier de politique du dépôt stocké à `.claude/approvals.yml` et ajoute une vérification de statut `Claude Approvals` indiquant qui doit encore approuver.[6] Les règles de politique peuvent préciser des motifs de chemins de fichiers, le nombre de sièges d'approbation humaine requis, si Claude se contente de commenter ou peut publier une revue d'approbation, ainsi que des conditions fondées sur les faits de la pull request ou sur des classificateurs en langage naturel.[1][6] Les conditions ne peuvent pas lire les résultats de CI : les vérifications CI doivent donc rester des vérifications obligatoires distinctes dans GitHub.[6] Anthropic recommande de commencer les politiques en mode `observe`, dans lequel la vérification indique ce que la politique déciderait sans bloquer les fusions.[1][6]

## Claude Ship et contrôles de fusion de GitHub

Claude Ship s'appuie sur les paramètres des dépôts et sur les contrôles de gouvernance de GitHub pour déterminer ce qui peut réellement être fusionné.[4] Anthropic indique dans sa documentation que Claude Ship recourt à l'IA et peut manquer des bogues, des vulnérabilités de sécurité ou d'autres problèmes, et conseille aux organisations d'utiliser la protection de branche pour exiger les approbations voulues avant toute fusion.[4]

Dans Claude Approvals, la vérification ne bloque une fusion que lorsqu'elle est configurée comme vérification obligatoire dans GitHub, et normalement pas en mode observation.[4][6] La documentation met aussi en garde contre le fait qu'une pull request peut être fusionnée sans revue d'un autre humain si la vérification n'est pas obligatoire, si une règle permet à l'auteur de remplir l'unique siège (`seats: 1`) ou définit `seats: 0`, si GitHub compte l'approbation de Claude comme la seule approbation requise, ou si une règle autorise Claude à approuver sans exiger que Code Review soit réussi au préalable.[6] Par ailleurs, l'ajout d'un fichier de politique `.claude/approvals.yml` empêche les Code Reviews automatiques sur les fichiers couverts, sauf si une règle mentionne explicitement `claude/code_review`.[6]

Côté GitHub, l'application des fusions repose sur des fonctionnalités de la plateforme, comme les files de fusion des pull requests (disponibles généralement depuis le 12/07/2023), les règles de reviewers obligatoires des rulesets de dépôt (disponibles généralement depuis le 17/02/2026, avec approbation par équipe et motifs de chemins à négation `!`), ainsi que la migration automatique des règles de protection de branche classiques vers les rulesets de dépôt (publiée le 11/08/2026).[8][9][10]

## Disponibilité, configuration et facturation de Claude Ship

Claude Ship est accessible aux forfaits Claude Team et Enterprise pour les dépôts GitHub depuis le 24/11/2026.[1][4] Un Owner de l'organisation Claude active Code Review et PR Steward dans Paramètres de l'organisation > Claude Ship sur claude.ai, connecte un compte GitHub et relie l'application GitHub Claude installée par un propriétaire de l'organisation GitHub ; les revues s'exécutent sur l'infrastructure d'Anthropic sans ajouter de fichiers de workflow aux dépôts.[5][7] Claude Approvals s'active une fois les prérequis remplis et lorsqu'une personne disposant du droit de fusion ajoute `.claude/approvals.yml` à la branche par défaut, bien qu'un Owner de l'organisation Claude puisse désactiver Approvals pour l'ensemble de l'organisation.[1][6]

| Agent | Statut (au 24/11/2026) | Environnement GitHub | Exclusions de conformité |
| --- | --- | --- | --- |
| Code Review | Disponible généralement | github.com et GitHub Enterprise Server | Zero Data Retention, configuration HIPAA, CMEK |
| PR Steward | Bêta publique | github.com et GitHub Enterprise Server (port 443) | Zero Data Retention, configuration HIPAA, CMEK |
| Claude Approvals | Bêta publique | github.com (y compris GitHub Enterprise Cloud) | Zero Data Retention, configuration HIPAA, CMEK ; ne peut pas démarrer avec FERPA ou Access Transparency |

L'usage de Code Review et de PR Steward est facturé en jetons, et les administrateurs peuvent configurer des plafonds de dépenses mensuels.[1][5] Claude Approvals n'a pas de frais de base, mais des frais en jetons s'appliquent aux évaluations par classificateur et aux Code Reviews déclenchés par une politique, y compris en mode observation.[1][6] Exécuter `/ship` localement dans Claude Code compte comme un usage habituel de Claude Code.[1] Lors de l'annonce du 23/11/2026, Anthropic a indiqué que les organisations Claude Enterprise éligibles pouvaient réclamer au moins 10 000 $ de crédits Claude Ship avant le 15/01/2027, valables 30 jours après leur réclamation.[1]

## Questions fréquentes

### Quels sont les trois agents de Claude Ship ?

Claude Ship comprend Code Review (disponible généralement), PR Steward (bêta publique) et Claude Approvals (bêta publique). Code Review publie des constats classés par gravité, PR Steward pousse des commits de correction pour les vérifications en échec, les conflits et les commentaires de revue, et Claude Approvals évalue les pull requests au regard d'un fichier de politique du dépôt. [1][4]

### PR Steward peut-il approuver ou fusionner une pull request GitHub ?

Non. La documentation d'Anthropic indique que PR Steward est conçu pour ne pas approuver ni fusionner les pull requests, et les équipes doivent s'appuyer sur la protection de branche ou les rulesets de GitHub pour imposer les approbations requises avant fusion. [4][5]

### Comment fonctionne le mode observation de Claude Approvals ?

En mode observation, la vérification Claude Approvals s'exécute sur les pull requests et affiche ce que la politique définie dans .claude/approvals.yml déciderait, sans imposer de blocage de fusion. La facturation en jetons continue de s'appliquer aux exécutions de classificateurs et aux Code Reviews déclenchés par la politique pendant ce mode. [1][6]

### Quelles organisations ne peuvent pas utiliser Claude Ship ?

Au 24/11/2026, Claude Ship n'est pas accessible aux organisations ayant activé Zero Data Retention, appliqué la configuration HIPAA ou utilisant des clés de chiffrement gérées par le client (CMEK). En outre, Claude Approvals ne peut pas démarrer dans les organisations disposant de paramètres FERPA ou Access Transparency. [1][6]

## Phrases citables

- Anthropic a annoncé Claude Ship le 23/11/2026 pour les forfaits Claude Team et Enterprise sur GitHub. [1]
- Code Review est entré en aperçu de recherche le 09/03/2026 et a atteint la disponibilité générale le 15/10/2026. [2][3]
- Au 24/11/2026, PR Steward et Claude Approvals sont en bêta publique. [5][6]
- PR Steward est conçu pour ne pas approuver ni fusionner les pull requests. [4][5]
- Claude Approvals lit ses règles dans un fichier de politique .claude/approvals.yml du dépôt et ne peut pas lire les résultats de CI dans les conditions des règles. [6]
- L'usage de Claude Ship est facturé en jetons, y compris les évaluations par classificateur et les Code Reviews déclenchés par une politique en mode observation. [1][6]

## Chronologie

- 2026-03-09: Anthropic présente Code Review pour Claude Code en aperçu de recherche pour les organisations Team et Enterprise. [2]
- 2026-10-15: Anthropic annonce la disponibilité générale de Code Review, avec les niveaux de revue par dépôt Quick, Standard et Deep. [3]
- 2026-11-23: Anthropic annonce Claude Ship, regroupant Code Review, disponible généralement, avec PR Steward et Claude Approvals en bêta publique. [1]

## Sources

1. Introducing Claude Ship. Anthropic. publié 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (consulté 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. publié 2026-03-09. https://claude.com/resources/articles/code-review (consulté 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. publié 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (consulté 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (consulté 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (consulté 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (consulté 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (consulté 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. publié 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (consulté 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. publié 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (consulté 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. publié 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (consulté 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. publié 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (consulté 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. publié 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (consulté 2026-11-24; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Claude Ship." Version 5f74e1b8, 2026-11-24. https://mimirwiki.com/fr/wiki/claude-ship

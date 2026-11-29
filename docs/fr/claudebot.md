---
title: "ClaudeBot"
subtitle: "Robot d'exploration web exploité par Anthropic pour collecter du contenu web public destiné à l'entraînement des modèles d'IA"
canonical_url: https://mimirwiki.com/fr/wiki/claudebot
language: fr
page_class: entity
revision_sha256: 2c17239a404a571529aa54e2de57bdb894af5f6278819a3e2f458d11827b0362
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/claudebot.md
  txt: https://mimirwiki.com/fr/wiki/claudebot.txt
  json: https://mimirwiki.com/fr/wiki/claudebot.json
  jsonld: https://mimirwiki.com/fr/wiki/claudebot.jsonld
translations:
  en: https://mimirwiki.com/wiki/claudebot
  ko: https://mimirwiki.com/ko/wiki/claudebot
  ja: https://mimirwiki.com/ja/wiki/claudebot
  zh: https://mimirwiki.com/zh/wiki/claudebot
  es: https://mimirwiki.com/es/wiki/claudebot
  de: https://mimirwiki.com/de/wiki/claudebot
  pt: https://mimirwiki.com/pt/wiki/claudebot
  ru: https://mimirwiki.com/ru/wiki/claudebot
  it: https://mimirwiki.com/it/wiki/claudebot
  hi: https://mimirwiki.com/hi/wiki/claudebot
  ar: https://mimirwiki.com/ar/wiki/claudebot
---

# ClaudeBot

> ClaudeBot est le robot d'exploration utilisé par Anthropic pour collecter du contenu web public destiné à l'entraînement de ses modèles d'IA générative. Anthropic le distingue de Claude-SearchBot, dédié à l'indexation pour la recherche, et de Claude-User, qui intervient sur requête de l'utilisateur. Les responsables de sites peuvent bloquer ou limiter ClaudeBot via robots.txt. Depuis le 30 octobre 2026, Anthropic reconnaît également un signal d'opposition à l'entraînement, issu d'un projet de l'IETF (aipref).

ClaudeBot est un robot d'exploration web automatisé exploité par Anthropic pour collecter du contenu web publiquement accessible, susceptible de contribuer à l'entraînement de ses modèles d'IA générative, dont Claude. Anthropic documente ClaudeBot aux côtés de deux autres robots web distincts : Claude-SearchBot, dédié à l'indexation pour la recherche, et Claude-User, qui récupère des pages en réponse aux requêtes initiées par les utilisateurs. Les responsables de sites peuvent restreindre ou limiter le débit de ClaudeBot au moyen des directives robots.txt définies par la RFC 9309, y compris l'extension non standard Crawl-delay. Depuis le 30 octobre 2026, Anthropic reconnaît par ailleurs un signal lisible par machine exprimant l'opposition à l'entraînement de l'IA, fondé sur les travaux en cours du groupe aipref de l'IETF. En 2024, des exploitants de sites ont signalé un volume de requêtes élevé provenant de ClaudeBot, et le formulaire S-1/A-3 déposé par Anthropic le 17 novembre 2026 auprès de la SEC mentionne un litige en cours portant sur ses pratiques d'exploration web.

**Aussi connu sous le nom de:** Robot d'exploration web d'Anthropic, Robot d'exploration ClaudeBot

## Faits clés

- **Exploitant:** Anthropic (au 2026-11-23) [4]
- **Jeton de produit:** ClaudeBot (au 2026-11-23) [4]
- **Finalité déclarée:** Collecte de contenu web public pour l'entraînement de modèles d'IA générative (au 2026-11-23) [4]
- **Robots associés:** Claude-SearchBot (indexation pour la recherche) et Claude-User (récupération de pages à la demande de l'utilisateur) (au 2026-11-23) [4]
- **Contrôles d'exclusion:** Directives robots.txt, extension Crawl-delay et signal de préférence aipref de l'IETF (projet, depuis le 30/10/2026) (au 2026-11-23) [4]

## Informations de base

- **Nom:** ClaudeBot [4]
- **Type:** Robot d'exploration web automatisé (robot d'exploration pour l'entraînement) [4]
- **Exploitant:** Anthropic (au 2026-11-23) [4]
- **Entité juridique exploitante:** Anthropic, PBC (société à mission de droit du Delaware, San Francisco, Californie) (au 2026-11-17) [2]
- **Jeton de produit:** ClaudeBot (au 2026-11-23) [4]
- **Finalité déclarée:** Collecte de contenu web publiquement accessible pour l'entraînement de modèles d'IA (au 2026-11-23) [4]
- **Robots Anthropic associés:** Claude-SearchBot (indexation pour la recherche), Claude-User (récupération à la demande de l'utilisateur) (au 2026-11-23) [4]
- **Protocole d'exclusion:** Protocole d'exclusion des robots (robots.txt, RFC 9309 de l'IETF) [1]
- **Directive de limitation de débit:** Crawl-delay (extension non standard de robots.txt) (au 2026-11-23) [4]
- **Signal de préférence d'entraînement:** Signal aipref de l'IETF (projet) d'opposition à l'entraînement de l'IA (reconnu depuis le 30/10/2026) (au 2026-11-23) [4]
- **Politique anti-contournement:** Ne tente pas de contourner les CAPTCHA des sites explorés (au 2026-11-23) [4]
- **Documentation sur la vie privée:** Politique de confidentialité d'Anthropic (en vigueur le 10/09/2026) et politique de confidentialité distincte pour les non-utilisateurs (au 2026-09-10) [5]
- **URL de la liste publiée des adresses IP:** https://claude.com/crawling/bots.json (14 préfixes IPv4, creationTime 2026-10-20T00:00:00Z) (au 2026-11-23) [10]

## ClaudeBot et la suite de robots web d'Anthropic

ClaudeBot est le robot d'exploration web utilisé par [Anthropic](https://mimirwiki.com/fr/wiki/anthropic) pour l'entraînement de ses modèles. Il fait partie d'un ensemble de trois robots qui collectent du contenu web, indexent les résultats de recherche et récupèrent des pages pour les utilisateurs de [Claude](https://mimirwiki.com/fr/wiki/claude).[4] Au 23 novembre 2026, la documentation d'Anthropic sur ses robots d'exploration distingue trois robots nommés, afin que les responsables de sites puissent appliquer des politiques d'accès différentes à l'entraînement des modèles, à l'indexation pour la recherche et à la récupération initiée par l'utilisateur.[4]

| Robot | Fonction déclarée | Effet de la désactivation via robots.txt |
| --- | --- | --- |
| ClaudeBot | Collecte du contenu web susceptible de contribuer à l'entraînement de modèles d'IA générative | Signale que les futurs contenus du site doivent être exclus des jeux de données d'entraînement des modèles d'IA d'Anthropic |
| Claude-SearchBot | Parcourt et analyse le contenu web pour améliorer la pertinence et l'exactitude des résultats de recherche | Empêche l'indexation du contenu du site à des fins d'optimisation de la recherche, ce qui peut réduire sa visibilité et son exactitude dans les résultats de recherche des utilisateurs |
| Claude-User | Accède aux sites web en réponse aux questions posées par les utilisateurs de Claude | Empêche la récupération du contenu du site en réponse aux requêtes des utilisateurs, ce qui peut réduire sa visibilité dans la recherche web initiée par l'utilisateur |

Anthropic distingue ces trois robots d'exploration et de récupération des navigateurs hébergés par Anthropic que Claude utilise pour accomplir des tâches pour le compte d'un utilisateur, notamment Claude-Agent dans Claude Duet, qui sont documentés séparément.[4]

Au 23 novembre 2026, Anthropic énonce quatre principes de fonctionnement pour ses robots web.[4]

- Identification transparente grâce aux trois noms de robots documentés
- Cadence d'exploration non intrusive par domaine, y compris le respect de `Crawl-delay` lorsque c'est approprié
- Respect des directives de non-exploration publiées dans `robots.txt`
- Respect des technologies anti-contournement, notamment l'absence de contournement des CAPTCHA des sites explorés

## Contrôles de ClaudeBot via robots.txt et aipref de l'IETF

ClaudeBot respecte les directives d'accès au niveau du site publiées dans [robots.txt](https://mimirwiki.com/fr/wiki/robots-txt), le fichier texte normalisé par le groupe de travail d'ingénierie Internet (IETF) dans la RFC 9309.[1][4] Publiée en septembre 2022, la RFC 9309 précise et étend le protocole d'exclusion des robots défini à l'origine par Martijn Koster en 1994.[1] Selon la RFC 9309, un fichier `robots.txt` regroupe les règles `allow` et `disallow` sous des en-têtes `user-agent` désignant des jetons de produit composés uniquement de lettres ASCII, de tirets bas et de tirets. Les robots les comparent sans tenir compte de la casse, puis se rabattent sur le groupe générique `user-agent: *` si aucun groupe spécifique ne correspond.[1] La correspondance des chemins commence au premier octet du chemin de l'URI, doit être sensible à la casse et applique la règle correspondante la plus longue. La RFC 9309 précise en outre explicitement que les règles `robots.txt` ne constituent pas une autorisation d'accès.[1]

Pour exclure ClaudeBot de l'ensemble d'un site web, la documentation d'Anthropic, au 23 novembre 2026, demande aux responsables d'ajouter `User-agent: ClaudeBot` et `Disallow: /` au fichier `robots.txt` situé à la racine du site, et de répéter cette configuration sur chaque sous-domaine dont ils souhaitent se retirer.[4] Pour limiter la fréquence des requêtes, Anthropic prend en charge l'extension non standard `Crawl-delay` du fichier `robots.txt` (par exemple, `User-agent: ClaudeBot` suivi de `Crawl-delay: 1`).[1][4]

Au 23 novembre 2026, Anthropic indique que le retrait de l'exploration nécessite la mise à jour du fichier `robots.txt`.[4] Bloquer les adresses IP à partir desquelles les robots d'Anthropic opèrent peut empêcher ces robots de lire le fichier `robots.txt` d'un site. Anthropic précise donc que le blocage par adresse IP peut ne pas fonctionner de manière fiable et ne garantit pas durablement le retrait.[4] Anthropic publie les préfixes IP de ses robots d'exploration au format JSON, à l'adresse `https://claude.com/crawling/bots.json`. Au 23 novembre 2026, ce fichier porte la date `creationTime` `2026-10-20T00:00:00Z` et répertorie 14 préfixes IPv4, dont `216.73.216.0/22` et 13 adresses `/32` correspondant à un seul hôte.[4][10]

Le 30 octobre 2026, Anthropic a commencé à reconnaître un signal lisible par machine permettant aux responsables de sites d'exprimer le paramètre « pas d'entraînement de l'IA ».[4] Ce signal repose sur des travaux préliminaires du groupe de travail aipref de l'IETF. Anthropic indique qu'il déploie progressivement la prise en charge de ce signal dans l'ensemble de ses services, tout en précisant que son interprétation pourra évoluer avec la norme en projet.[4] Pour un chemin donné, les règles `robots.txt` qui nomment explicitement `ClaudeBot` prévalent sur le signal de préférence général, même si celui-ci indique un paramètre différent. Lorsque `robots.txt` ne mentionne pas `ClaudeBot`, Anthropic applique le paramètre de préférence général.[4]

## ClaudeBot dans les politiques d'Anthropic relatives aux données d'entraînement et à la vie privée

ClaudeBot collecte du contenu web publiquement accessible, qui constitue une catégorie de données d'entraînement décrite dans la politique de confidentialité d'Anthropic et dans ses documents déposés auprès de la SEC.[2][4][5] La politique de confidentialité d'Anthropic, en vigueur depuis le 10 septembre 2026, énumère six sources de données collectées ou reçues pour entraîner les modèles d'Anthropic.[5]

- Informations accessibles publiquement sur Internet
- Jeux de données obtenus dans le cadre d'accords commerciaux avec des entreprises tierces
- Données fournies par les utilisateurs ou les travailleurs de crowdsourcing, y compris les entrées et sorties des services d'Anthropic, sauf si les utilisateurs refusent cette utilisation dans les paramètres de leur compte
- Retours explicitement fournis par les utilisateurs sur les services d'Anthropic
- Contenus signalés pour examen en matière de sûreté, de sécurité ou de respect des politiques
- Données générées en interne par Anthropic

La politique de confidentialité d'Anthropic indique qu'elle ne s'applique pas aux contenus traités pour le compte de clients professionnels, tels que les comptes Enterprise, qui sont régis par les contrats clients. Elle renvoie à une politique de confidentialité distincte pour les non-utilisateurs, qui explique comment les grands modèles de langage sont entraînés à partir de données personnelles de tiers et quels choix s'appliquent aux non-utilisateurs.[5] Même lorsqu'un utilisateur grand public refuse l'entraînement de modèles dans les paramètres de son compte, Anthropic indique que ses entrées et sorties peuvent encore servir à l'amélioration des modèles si les conversations sont signalées pour examen de sûreté ou explicitement signalées via les mécanismes de retour d'information.[5]

Dans l'amendement n° 3 au formulaire S-1, déposé auprès de la [SEC EDGAR](https://mimirwiki.com/fr/wiki/sec-edgar) le 17 novembre 2026 (numéro d'enregistrement 333-299633), Anthropic, PBC indique utiliser des informations publiquement accessibles sur Internet, des jeux de données tiers sous licence ou commandés, ainsi que des données synthétiques générées par ses propres modèles, dans les étapes de pré-entraînement comme de post-entraînement.[2] Ce dépôt cite le scraping web ou l'exploration du web, la numérisation de livres et d'autres méthodes comme moyens de collecte d'informations publiquement accessibles.[2] Dans le même dépôt, Anthropic indique que, malgré les mesures prises pour respecter le droit applicable, les avis `robots.txt` et les dispositifs techniques tels que les paywalls ou les connexions obligatoires, ces efforts peuvent ne pas toujours aboutir. Anthropic peut aussi être dans l'incapacité de vérifier si les contenus collectés sont protégés par le droit à la vie privée, le droit d'auteur ou d'autres droits de propriété intellectuelle.[2]

## ClaudeBot et les contrôles Cloudflare pour les robots d'IA

ClaudeBot s'inscrit dans un environnement d'infrastructure web plus large, dans lequel des fournisseurs réseau tels que [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare) classent le trafic automatisé et offrent aux responsables de sites des contrôles détaillés sur les robots d'IA.[6][7] Dans une analyse du trafic publiée le 1er juillet 2025 et couvrant la période de mai 2024 à mai 2025, Cloudflare indique que le trafic des robots d'IA et de recherche a augmenté de 18 %, celui de GPTBot d'[OpenAI](https://mimirwiki.com/fr/wiki/openai) de 305 % et celui de Googlebot de 96 %.[9]

Le 1er juillet 2026, Cloudflare a introduit des options de trafic IA pour tous les plans clients, afin que les responsables de sites puissent distinguer et gérer séparément le trafic de recherche, d'agents et d'entraînement.[7] À la même date, Cloudflare a mis à jour sa taxonomie BotBase : chaque robot suivi est désormais classé selon son comportement et son mode d'accès à l'opérateur. Cette classification remplace la distinction précédente entre robots vérifiés et agents signés par un champ d'accès `Direct` ou `Intermediary`.[6]

| Dimension de classification BotBase | Catégorie | Définition de Cloudflare (documentation mise à jour le 12/11/2026) |
| --- | --- | --- |
| Comportement (préréglage IA géré) | Training (entraînement) | Exploration visant à entraîner ou affiner des modèles |
| Comportement (préréglage IA géré) | Search (recherche) | Exploration visant à construire des index de recherche ou des bases RAG |
| Comportement (préréglage IA géré) | Agent | Agents pilotés par l'utilisateur qui visitent une page pour le compte d'une personne |
| Étiquette d'accès à l'opérateur | Direct | Exploité par un opérateur unique et restreint, généralement sur sa propre infrastructure |
| Étiquette d'accès à l'opérateur | Intermediary | Service agentique piloté par de nombreux utilisateurs finaux, introduisant une confiance transitive |

Selon la documentation de Cloudflare sur les robots vérifiés (dernière mise à jour le 12 novembre 2026), le statut « vérifié » exige une auto-identification déterministe, au moyen de signatures cryptographiques [Web Bot Auth](https://mimirwiki.com/fr/wiki/web-bot-auth), d'une liste IP publiée avec un user-agent stable, ou d'une résolution DNS inverse. Ce statut suppose également un comportement non abusif, qui respecte `robots.txt` et les directives d'exploration à des débits raisonnables.[6] Les anciennes catégories WAF telles que `AI Crawler`, `AI Search` et `AI Assistant` restent disponibles pour assurer la compatibilité ascendante, aux côtés de la nouvelle taxonomie.[6] Cloudflare range le non-respect de la directive `crawl-delay` de `robots.txt` parmi les manquements à la politique pouvant entraîner la radiation d'un robot d'IA de sa liste blanche mondiale. Cloudflare indique également que les violations répétées, ou un respect incohérent par les robots d'une même organisation, peuvent conduire à la révocation du statut vérifié de tous les robots exploités par cette organisation.[6]

Le 15 septembre 2026, Cloudflare a également annoncé un paramètre « Disallow AI Training » et une désignation « Accountable ». Ces options permettent aux responsables de sites de rester indexés pour la recherche tout en interdisant l'entraînement de l'IA. Cloudflare indique qu'Apple, Google et Microsoft respectent ce paramètre ou se sont engagés à le respecter.[8]

## Signalements d'éditeurs et litiges liés au scraping impliquant ClaudeBot

ClaudeBot a fait l'objet de signalements opérationnels publics de la part d'administrateurs de sites, qui ont fait état d'un volume de requêtes élevé. Parallèlement, les pratiques générales d'exploration web d'Anthropic font l'objet de procédures judiciaires.[2][3] Le 25 juillet 2024, *The Verge* a rapporté que Kyle Wiens, directeur général d'iFixit, avait déclaré que ClaudeBot avait envoyé près d'un million de requêtes aux serveurs d'iFixit en 24 heures, déclenchant des alertes opérationnelles et imposant une intervention de l'équipe DevOps d'iFixit.[3]

Les conditions d'utilisation d'iFixit interdisaient de reproduire, copier ou distribuer le contenu du site sans autorisation écrite préalable et expresse, en précisant notamment l'entraînement de modèles d'apprentissage automatique ou d'IA.[3] Interrogée par 404 Media, Anthropic a renvoyé vers sa page de questions fréquentes, qui indique que son robot d'exploration est bloqué par `robots.txt`.[3] Après qu'iFixit a ajouté une règle `crawl-delay` à son fichier `robots.txt`, Kyle Wiens a déclaré à *The Verge* que les journaux du serveur montraient que ClaudeBot avait cessé ses requêtes. La porte-parole d'Anthropic, Jennifer Martinez, a affirmé qu'Anthropic respecte `robots.txt` et que son robot d'exploration avait tenu compte de ce signal dès qu'iFixit l'avait mis en place.[3]

Dans la même discussion de juillet 2024, lancée par Kyle Wiens sur X, Eric Holscher, cofondateur de Read the Docs, et Matt Barrie, directeur général de Freelancer.com, ont déclaré que leurs sites avaient eux aussi subi un scraping intensif de la part du robot d'exploration d'Anthropic.[3] *The Verge* a par ailleurs relevé qu'en avril 2024, le forum web de Linux Mint avait attribué une panne de site à la surcharge des serveurs causée par le scraping de ClaudeBot.[3]

Dans l'amendement n° 3 au formulaire S-1 déposé le 17 novembre 2026, Anthropic, PBC a indiqué que ses activités de scraping, d'exploration web et de collecte de données ont donné lieu à des litiges alléguant des violations de la loi, et que ces litiges sont toujours en cours.[2] Le dépôt cite en particulier l'affaire `Reddit, Inc. v. Anthropic PBC`, dans laquelle Reddit allègue qu'Anthropic a accédé de manière irrégulière à des publications stockées sur sa plateforme, en violation de ses droits juridiques.[2] Anthropic a déposé une notification de transfert devant une juridiction fédérale le 3 juillet 2025. L'affaire a été renvoyée devant la juridiction d'État le 30 mars 2026, et la procédure était toujours pendante au 17 novembre 2026.[2] Anthropic a également signalé, parmi ses risques commerciaux, qu'une transaction ou une décision de justice défavorable dans un litige lié à l'exploration pourrait l'obliger à abandonner certaines techniques de scraping ou d'exploration, à développer d'autres méthodes de collecte de données ou à verser des sommes importantes.[2]

## Questions fréquentes

### À quoi sert ClaudeBot ?

Au 23 novembre 2026, Anthropic utilise ClaudeBot pour collecter du contenu web publiquement accessible, susceptible de contribuer à l'entraînement de ses modèles d'IA générative. Anthropic exploite séparément Claude-SearchBot pour l'indexation destinée à la recherche, et Claude-User pour récupérer des pages web en réponse aux requêtes des utilisateurs. [4]

### Comment les responsables de sites peuvent-ils bloquer ClaudeBot ou en limiter le débit ?

Ils peuvent bloquer ClaudeBot en ajoutant `User-agent: ClaudeBot` et `Disallow: /` au fichier `robots.txt` situé à la racine de chaque domaine et sous-domaine à exclure. Ils peuvent aussi limiter la fréquence d'exploration grâce à l'extension non standard `Crawl-delay`. Depuis le 30 octobre 2026, Anthropic reconnaît en outre le signal aipref de l'IETF (projet) exprimant l'opposition à l'entraînement de l'IA. [1][4]

### Le blocage de ClaudeBot empêche-t-il Claude de récupérer des pages pendant une conversation avec un utilisateur ?

Non. Restreindre ClaudeBot signale que le contenu futur du site doit être exclu des jeux de données d'entraînement des modèles d'IA d'Anthropic. La récupération de pages à la demande de l'utilisateur est assurée par Claude-User, et l'indexation pour la recherche par Claude-SearchBot. Les responsables de sites peuvent ainsi configurer des règles robots.txt distinctes pour chaque robot. [4]

### Pourquoi Anthropic déconseille-t-elle de bloquer ClaudeBot uniquement par adresse IP ?

Au 23 novembre 2026, la documentation d'Anthropic sur ses robots d'exploration indique que le blocage des adresses IP utilisées par ses robots empêche ces derniers de lire le fichier `robots.txt` d'un site. Le blocage par IP peut donc ne pas fonctionner de manière fiable ni garantir durablement le retrait. Anthropic publie une liste de ses adresses IP sources afin que les administrateurs puissent vérifier si un robot provient bien d'Anthropic. [4]

### Comment Cloudflare classe-t-il les robots d'exploration d'entraînement tels que ClaudeBot ?

Selon la taxonomie BotBase introduite le 1er juillet 2026, Cloudflare classe les robots selon des comportements : Training pour l'entraînement ou l'affinage de modèles, Search pour les index de recherche ou les bases RAG, et Agent pour la navigation pilotée par l'utilisateur, avec des préréglages gérés sur tous les plans. Cloudflare exige également que les robots vérifiés s'identifient de manière déterministe et respectent les directives robots.txt, y compris crawl-delay. [6][7]

### Quels litiges liés à l'exploration web Anthropic a-t-elle signalés dans ses dépôts auprès de la SEC ?

Dans l'amendement n° 3 au formulaire S-1 déposé auprès de la SEC le 17 novembre 2026, Anthropic, PBC a signalé la procédure pendante `Reddit, Inc. v. Anthropic PBC`, dans laquelle Reddit allègue un accès irrégulier aux publications stockées sur sa plateforme. Anthropic a déposé une notification de transfert devant une juridiction fédérale le 3 juillet 2025, et l'affaire a été renvoyée devant la juridiction d'État le 30 mars 2026. [2]

## Phrases citables

- Au 23 novembre 2026, Anthropic documente trois robots web : ClaudeBot pour la collecte de données d'entraînement de l'IA, Claude-SearchBot pour l'indexation de recherche, et Claude-User pour la récupération de pages à la demande de l'utilisateur. [4]
- Au 23 novembre 2026, Anthropic indique que ses robots web respectent les directives robots.txt, prennent en charge l'extension non standard Crawl-delay et ne tentent pas de contourner les CAPTCHA. [4]
- Depuis le 30 octobre 2026, Anthropic reconnaît un signal lisible par machine exprimant l'opposition à l'entraînement de l'IA, fondé sur les travaux préliminaires du groupe de travail aipref de l'IETF. Les règles robots.txt explicites visant ClaudeBot prévalent sur ce signal. [4]
- La RFC 9309, publiée par l'IETF en septembre 2022, précise le protocole d'exclusion des robots (Robots Exclusion Protocol) et indique que les règles robots.txt ne constituent pas une autorisation d'accès. [1]
- En juillet 2024, Kyle Wiens, directeur général d'iFixit, a signalé que ClaudeBot avait envoyé près d'un million de requêtes aux serveurs d'iFixit en 24 heures, et que ces requêtes ont cessé après qu'iFixit a ajouté une directive crawl-delay à robots.txt. [3]
- La politique de confidentialité d'Anthropic, en vigueur le 10 septembre 2026, cite les informations publiquement accessibles sur Internet parmi six sources de données utilisées pour entraîner les modèles d'Anthropic. [5]
- Dans l'amendement n° 3 au formulaire S-1 déposé auprès de la SEC le 17 novembre 2026, Anthropic, PBC a indiqué que la procédure Reddit, Inc. v. Anthropic PBC restait pendante après son renvoi devant la juridiction d'État le 30 mars 2026. [2]
- Selon l'analyse de Cloudflare publiée le 1er juillet 2025, le trafic des robots d'IA et de recherche a augmenté de 18 % entre mai 2024 et mai 2025, celui de GPTBot de 305 % et celui de Googlebot de 96 %. [9]

## Chronologie

- 2022-09: L'IETF publie la RFC 9309, qui normalise le protocole d'exclusion des robots (robots.txt). [1]
- 2024-04: Le forum web de Linux Mint attribue une panne de site à la surcharge serveur causée par le scraping de ClaudeBot. [3]
- 2024-07-25: The Verge rapporte que ClaudeBot a envoyé près d'un million de requêtes à iFixit en 24 heures, et que ces requêtes ont cessé après qu'iFixit a ajouté une directive crawl-delay à robots.txt. [3]
- 2025-07-01: Cloudflare publie une analyse du trafic des robots d'exploration faisant état d'une hausse de 18 % du trafic des robots d'IA et de recherche entre mai 2024 et mai 2025, avec une hausse de 305 % pour GPTBot et de 96 % pour Googlebot. [9]
- 2025-07-03: Anthropic dépose une notification de transfert devant une juridiction fédérale dans l'affaire Reddit, Inc. v. Anthropic PBC, procédure qui allègue un accès irrégulier aux publications Reddit. [2]
- 2026-03-30: L'affaire Reddit, Inc. v. Anthropic PBC est renvoyée de la juridiction fédérale vers la juridiction d'État. [2]
- 2026-07-01: Cloudflare introduit des options distinctes de trafic de recherche, d'agents et d'entraînement pour tous les clients, et ajoute les étiquettes d'accès Direct et Intermediary à BotBase. [6][7]
- 2026-09-10: La politique de confidentialité mise à jour d'Anthropic entre en vigueur ; elle cite les informations publiquement accessibles sur Internet parmi six sources de données d'entraînement des modèles. [5]
- 2026-09-15: Cloudflare annonce un paramètre « Disallow AI Training » et une désignation « Accountable », qui permettent de rester indexé pour la recherche tout en interdisant l'entraînement de l'IA, et indique qu'Apple, Google et Microsoft respectent ce paramètre ou s'y sont engagés. [8]
- 2026-10-30: Anthropic commence à reconnaître un signal lisible par machine exprimant l'opposition à l'entraînement de l'IA, fondé sur les travaux préliminaires du groupe de travail aipref de l'IETF. [4]
- 2026-11-17: Anthropic, PBC dépose auprès de la SEC l'amendement n° 3 au formulaire S-1, qui détaille ses méthodes d'exploration web, les limites de son respect de robots.txt et le litige en cours sur l'exploration. [2]

## Sources

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (consulté 2026-11-23; tier 1: government or public registry)
2. Anthropic, PBC - S-1/A-3. U.S. Securities and Exchange Commission (EDGAR). publié 2026-11-17. https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm (consulté 2026-11-23; tier 1: government or public registry)
3. Anthropic’s crawler is ignoring websites’ anti-AI scraping policies | The Verge. The Verge. publié 2024-07-25. https://www.theverge.com/2024/7/25/24205943/anthropic-ai-web-crawler-claudebot-ifixit-scraping-training-data (consulté 2026-11-23; tier 2: academic or news)
4. Does Anthropic crawl data from the web, and how can site owners block the crawler? | Claude Help Center. Anthropic. https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler (consulté 2026-11-23; tier 3: official site)
5. Privacy Policy \ Anthropic. Anthropic. publié 2026-09-10. https://www.anthropic.com/legal/privacy (consulté 2026-11-23; tier 3: official site)
6. Verified bots · Cloudflare bot solutions docs. Cloudflare. publié 2026-11-12. https://developers.cloudflare.com/bots/concepts/bot/verified-bots/ (consulté 2026-11-23; tier 3: official site)
7. Your site, your rules: new AI traffic options for all customers | Cloudflare Blog. The Cloudflare Blog. publié 2026-07-01. https://blog.cloudflare.com/content-independence-day-ai-options/ (consulté 2026-11-23; tier 3: official site)
8. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. publié 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (consulté 2026-11-23; tier 3: official site)
9. From Googlebot to GPTBot: Who’s crawling your site in 2025 | Cloudflare Blog. The Cloudflare Blog. publié 2025-07-01. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (consulté 2026-11-23; tier 3: official site)
10. Anthropic Crawler IP Prefixes (bots.json). Anthropic. publié 2026-10-20. https://claude.com/crawling/bots.json (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "ClaudeBot." Version 2c17239a, 2026-11-25. https://mimirwiki.com/fr/wiki/claudebot

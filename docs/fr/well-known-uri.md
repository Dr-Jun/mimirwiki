---
title: "Well-Known URI"
subtitle: "Standard de l'IETF réservant le préfixe de chemin /.well-known/ pour les métadonnées à l'échelle de l'origine et la découverte de services"
canonical_url: https://mimirwiki.com/fr/wiki/well-known-uri
language: fr
page_class: anchor
revision_sha256: 78187b8228eb541a369211736b214f33566495e6ce8bcc1db5ac367b9d4d9d53
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/well-known-uri.md
  txt: https://mimirwiki.com/fr/wiki/well-known-uri.txt
  json: https://mimirwiki.com/fr/wiki/well-known-uri.json
  jsonld: https://mimirwiki.com/fr/wiki/well-known-uri.jsonld
translations:
  en: https://mimirwiki.com/wiki/well-known-uri
  ko: https://mimirwiki.com/ko/wiki/well-known-uri
  ja: https://mimirwiki.com/ja/wiki/well-known-uri
  zh: https://mimirwiki.com/zh/wiki/well-known-uri
  es: https://mimirwiki.com/es/wiki/well-known-uri
  de: https://mimirwiki.com/de/wiki/well-known-uri
  pt: https://mimirwiki.com/pt/wiki/well-known-uri
  ru: https://mimirwiki.com/ru/wiki/well-known-uri
  it: https://mimirwiki.com/it/wiki/well-known-uri
  hi: https://mimirwiki.com/hi/wiki/well-known-uri
  ar: https://mimirwiki.com/ar/wiki/well-known-uri
---

# Well-Known URI

> Les URI well-known sont des identifiants uniformes de ressources dont le chemin commence par /.well-known/ pour les métadonnées à l'échelle de l'origine et la découverte de services. Spécifiés dans la RFC 8615 de l'IETF (mai 2019), qui rend obsolète la RFC 5785, ils s'appliquent à HTTP, HTTPS, WS et WSS. L'IANA tient le registre selon une politique de spécification requise, pour des suffixes tels que security.txt, acme-challenge et openid-configuration.

Les URI well-known sont des identifiants uniformes de ressources (URI) dont le composant de chemin commence par le préfixe réservé /.well-known/, sur les schémas d'URI expressément définis pour les prendre en charge, notamment HTTP, HTTPS, WS et WSS. Publiée par l'Internet Engineering Task Force (IETF) en mai 2019 sous le numéro RFC 8615, cette spécification rend obsolète la RFC 5785 (avril 2010) et normalise un emplacement prévisible pour les métadonnées à l'échelle de l'origine et la découverte de protocoles, tout en évitant les collisions de chemins. L'Internet Assigned Numbers Authority (IANA) tient à jour le registre des URI well-known selon une politique de spécification requise (Specification Required) avec revue par un expert désigné (Designated Expert). Ce registre répertorie des suffixes permanents et provisoires, tels que security.txt, acme-challenge, oauth-authorization-server, oauth-protected-resource et openid-configuration. Les URI well-known ne s'appliquent qu'au sommet de la hiérarchie de chemins d'une origine, et chaque application définit son propre format de métadonnées, ses types de médias et sa portée.

**Aussi connu sous le nom de:** /.well-known/, Identifiants uniformes de ressources Well-Known, RFC 8615, RFC 5785, .well-known

## Faits clés

- **Spécification actuelle:** RFC 8615 (mai 2019, piste de normalisation) (au 2026-11-23) [1]
- **Préfixe de chemin réservé:** /.well-known/ à la racine de l'origine [1]
- **Spécification précédente:** RFC 5785 (avril 2010, rendue obsolète par la RFC 8615) [2]
- **Registre:** IANA Well-Known URIs (créé le 2010-01-20, mis à jour le 2026-10-26) (au 2026-11-23) [3]
- **Politique d'enregistrement:** Spécification requise avec revue par un expert désigné (RFC 8126) [1]

## Informations de base

- **Type:** Norme Internet pour un préfixe de chemin d'URI réservé [1]
- **Préfixe de chemin:** /.well-known/ [1]
- **Spécification actuelle:** RFC 8615 (mai 2019, piste de normalisation) (au 2026-11-23) [1]
- **Auteur (RFC 8615):** Mark Nottingham [1]
- **Rend obsolète:** RFC 5785 (avril 2010, Mark Nottingham et E. Hammer-Lahav) [2]
- **Met à jour:** RFC 7230 et RFC 7595 [1]
- **Schémas d'URI pris en charge:** http, https, ws, wss et autres schémas expressément définis pour les prendre en charge [1]
- **Registre:** IANA Well-Known URIs (iana.org/assignments/well-known-uris) [3]
- **État du registre:** Créé le 2010-01-20 ; dernière mise à jour le 2026-10-26 (au 2026-11-23) [3]
- **Politique d'enregistrement:** Spécification requise [3]
- **Expert désigné:** Mark Nottingham (au 2026-11-23) [3]
- **Syntaxe du suffixe:** segment-nz de la RFC 3986 (sans caractère /) [1]

## Qu'est-ce que les URI well-known

Les URI well-known sont des identifiants uniformes de ressources dont le composant de chemin commence par `/.well-known/` sur les schémas d'URI expressément définis pour prendre en charge les emplacements well-known.[1] L'Internet Engineering Task Force (IETF) a publié la spécification actuelle, la RFC 8615, en mai 2019, rédigée par Mark Nottingham.[1] La RFC 8615 rend obsolète la RFC 5785, publiée en avril 2010 par Mark Nottingham et E. Hammer-Lahav pour établir le préfixe de chemin `/.well-known/` et le registre de l'Internet Assigned Numbers Authority (IANA).[1][2] La RFC 8615 met également à jour la RFC 7230 pour réserver ce préfixe dans les URI `http` et `https`, et met à jour la RFC 7595 afin que le registre IANA des schémas d'URI indique quels schémas prennent en charge les URI well-known.[1]

Les applications web ont souvent besoin de découvrir des métadonnées à l'échelle du site pour une origine avant d'effectuer une requête, comme c'est le cas avec le [Protocole d'exclusion des robots](https://mimirwiki.com/fr/wiki/robots-txt) et la Platform for Privacy Preferences (P3P).[1][2] Dans ces scénarios, les mécanismes de métadonnées par ressource, tels que les champs d'en-tête HTTP ou les requêtes WebDAV PROPFIND, peuvent introduire une latence perceptible par le client ou des difficultés de déploiement.[1][2] HTTP sert aussi de support à des protocoles non web qui doivent localiser des ressources sur un hôte.[1] Désigner des chemins fixes arbitraires à la racine du site risque d'entrer en collision avec d'autres emplacements de protocoles et avec les ressources créées par l'origine, tout en empiétant sur le contrôle qu'une origine exerce sur son propre espace d'URI.[1]

Réserver le seul préfixe `/.well-known/` isole les emplacements de découverte définis par les protocoles et oblige les spécifications à enregistrer leurs suffixes auprès de l'IANA afin d'éviter les collisions de noms.[1][2] Outre `http` et `https`, la RFC 8615 réserve `/.well-known/` aux URI WebSocket (`ws`) et WebSocket sécurisé (`wss`), mis à jour par la RFC 8307, et permet à d'autres schémas d'URI d'adopter les URI well-known lorsque leur définition le permet explicitement.[1] La RFC 5785 indiquait que les URI well-known avaient été créés pour exposer des informations de politique et des métadonnées à l'échelle du site, directement ou en renvoyant vers d'autres URI, lorsque plusieurs allers-retours ou vérifications par ressource sont irréalisables. La récupération générale d'informations et les vastes espaces de noms d'URI ne relèvent pas de leur champ d'application.[2]

## Syntaxe des URI well-known et règles de portée

Les URI well-known suivent une syntaxe stricte et des contraintes structurelles définies par la RFC 8615.[1] Pour une application qui enregistre le suffixe `example` sur `http://www.example.com/`, l'URI well-known correspondant est `http://www.example.com/.well-known/example`.[1] Tout suffixe enregistré doit respecter la production `segment-nz` de la RFC 3986, qui interdit le caractère `/` dans le nom enregistré.[1] La RFC 8615 recommande aux applications de choisir des noms précis et déconseille d'enregistrer des termes génériques. Elle cite `example-metadata` ou `example.com-metadata` comme exemples préférables à `metadata`.[1]

Un enregistrement doit renvoyer à une spécification qui définit le format, les types de médias associés et les schémas d'URI applicables à la ressource obtenue en déréférençant l'URI.[1] Lorsqu'un enregistrement ne précise pas de schémas, `http` et `https` sont présumés.[1] Les applications utilisent le port par défaut du schéma, sauf si la spécification désigne explicitement un autre port.[1] Les enregistrements peuvent également définir une syntaxe pour des composants de chemin supplémentaires, des chaînes de requête, des identifiants de fragment ou un comportement propre au protocole, comme la gestion de la méthode HTTP.[1]

La RFC 8615 ne définit ni le format ni le type de média du chemin de base `/.well-known/`, et les clients ne doivent pas s'attendre à ce qu'une ressource existe à cet emplacement.[1] Les URI well-known sont strictement ancrés au sommet de la hiérarchie de chemins d'un URI. Par exemple, un chemin commençant à la racine, comme `/.well-known/example`, est un URI well-known, alors qu'un chemin imbriqué tel que `/foo/.well-known/example` ne l'est pas.[1] La RFC 8615 laisse à chaque spécification d'application le soin de déterminer le nom d'hôte et la portée des métadonnées récupérées depuis un URI well-known.[1]

## Registre IANA des URI well-known et politique d'enregistrement

Les URI well-known doivent être enregistrés dans le registre IANA des URI well-known avant que des applications ne créent de nouveaux suffixes sous `/.well-known/`.[1] Établi par la RFC 5785 et créé le 2010-01-20, ce registre est tenu par l'IANA, qui coordonne les espaces de noms de paramètres des protocoles de l'IETF sous contrat avec l'ICANN afin d'éviter les attributions contradictoires et de garantir l'interopérabilité.[2][3][8] Au 2026-11-23, la page du registre indique sa dernière mise à jour au 2026-10-26, désigne Mark Nottingham comme expert désigné et propose des téléchargements aux formats XML, HTML, TXT et CSV.[3]

Selon la RFC 8615, les enregistrements suivent la politique de spécification requise (Specification Required) définie dans la RFC 8126 (BCP 26, juin 2017, qui a rendu obsolète la RFC 5226). Ils nécessitent une approbation sur avis d'un ou de plusieurs experts désignés.[1][3][8] Les demandes sont soumises via l'interface du registre IANA ou par courriel à la liste de diffusion `wellknown-uri-review@ietf.org`.[1][3] Lorsque la RFC 5785 a initialement établi la procédure de revue, elle fixait un délai cible de 14 jours pour les experts désignés. Elle permettait de transmettre les demandes non résolues au Conseil d'orientation de l'IETF (Internet Engineering Steering Group, IESG) à l'adresse `iesg@iesg.org` après 21 jours.[2]

La RFC 8615 exige que chaque demande d'enregistrement fournisse quatre champs obligatoires, ainsi que des informations connexes facultatives :[1]

- **Suffixe d'URI** : le nom relatif à `/.well-known/`
- **Contrôleur de modifications** : `IETF` pour les RFC de la piste de normalisation, ou la partie responsable pour les autres spécifications
- **Document(s) de spécification** : une référence, de préférence une URI consultable, vers la spécification qui la définit
- **Statut** : `permanent` ou `provisional`
- **Informations connexes** (facultatif) : références à des documents supplémentaires

La RFC 8615 ajoute la distinction de statut au modèle à quatre champs défini à l'origine dans la RFC 5785.[1][2] Les valeurs définies par les RFC de la piste de normalisation et par d'autres normes ouvertes (au sens de la section 7.1.1 de la RFC 2026) reçoivent le statut `permanent`. Les experts peuvent aussi accorder ce statut à d'autres valeurs jugées utilisées, après consultation de la communauté responsable du schéma d'URI, généralement sur la liste de diffusion du groupe de travail concerné ou à `art@ietf.org`.[1] Les autres entrées reçoivent le statut `provisional`. Les experts peuvent ensuite le promouvoir en `permanent` en fonction de son adoption, ou le supprimer après consultation de la communauté s'il n'est pas utilisé.[1] Les experts ou d'autres tiers peuvent aussi enregistrer des suffixes non enregistrés largement déployés, à condition qu'une spécification de référence existe.[1] Au 2026-10-26, le tableau du registre IANA marque aussi les entrées retirées comme `deprecated` (comme `privacy-sandbox-attestations.json`, `related-website-set.json` et `tpcd`) ou `obsoleted` (comme `http-opportunistic` et `mud`).[3]

## Suffixes d'URI well-known notables enregistrés

Les URI well-known servent à la divulgation de failles de sécurité, à l'émission automatisée de certificats, à la découverte des métadonnées d'identité et d'autorisation, ainsi qu'à la découverte de protocoles, pour des organismes de normalisation comme l'IETF, le W3C, l'OpenID Foundation, l'OASIS et l'ETSI.[3] Cinq suffixes permanents du registre IANA couvrent la divulgation de failles, l'automatisation des certificats et la découverte d'identité ou d'autorisation :[3]

| Suffixe d'URI | Spécification de référence | Statut | Contrôleur de modifications | Date d'enregistrement |
| --- | --- | --- | --- | --- |
| `openid-configuration` | OpenID Connect Discovery 1.0 | permanent | OpenID Foundation Artifact Binding Working Group | 2013-08-27 |
| `acme-challenge` | RFC 8555, section 8.3 | permanent | IETF | 2016-08-18 |
| `oauth-authorization-server` | RFC 8414, section 3 | permanent | IESG | 2018-03-27 |
| `security.txt` | RFC 9116 | permanent | IETF | 2021-07-13 |
| `oauth-protected-resource` | RFC 9728, section 3 | permanent | IETF | 2024-10-22 |

`security.txt`, spécifié dans la RFC 9116 (informationnelle, avril 2022) par E. Foudil et Y. Shafranovich, définit un fichier texte en clair lisible par machine dans lequel les organisations publient leurs pratiques de divulgation de vulnérabilités et leurs canaux de signalement à l'intention des chercheurs en sécurité.[4] Le format utilise des champs clé-valeur par ligne (notamment `Contact`, `Expires`, `Encryption`, `Canonical`, `Policy`, `Acknowledgments`, `Preferred-Languages` et `Hiring`), accepte les commentaires introduits par `#`, et recommande des signatures OpenPGP en texte clair (RFC 4880) associées au champ `Canonical` pour authentifier l'emplacement du fichier.[4]

`acme-challenge`, enregistré au titre de la RFC 8555 (piste de normalisation, mars 2019), prend en charge le défi HTTP défini par le protocole ACME (Automatic Certificate Management Environment).[3][5] ACME automatise la vérification du contrôle du domaine pour les certificats X.509 à validation de domaine (Domain Validation, DV), ainsi que l'émission et la révocation de certificats entre autorités de certification et demandeurs, en remplaçant les vérifications manuelles ad hoc.[5]

Trois suffixes liés servent à la découverte pour [OAuth](https://mimirwiki.com/fr/wiki/oauth) 2.0 et OpenID Connect. `openid-configuration`, défini par OpenID Connect Discovery 1.0 (finalisé en février 2014, avec un ensemble d'errata 2 publié le 2023-12-15), expose un document JSON contenant la configuration d'un fournisseur OpenID et les emplacements des points d'accès OAuth 2.0, avec la possibilité de suivre la découverte de l'émetteur via WebFinger (RFC 7033).[3][9] `oauth-authorization-server`, spécifié dans la RFC 8414 (piste de normalisation, juin 2018), généralise ce format de métadonnées JSON aux serveurs d'autorisation OAuth 2.0. Il annonce des champs tels que `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `scopes_supported` et `response_types_supported`, soit par HTTPS, soit dans un jeton web JSON (JWT) signé.[3][6] `oauth-protected-resource`, spécifié dans la RFC 9728 (piste de normalisation, avril 2025), fournit un document de métadonnées JSON parallèle pour les ressources protégées OAuth 2.0. Il annonce `resource`, `authorization_servers`, `jwks_uri`, `scopes_supported` et `bearer_methods_supported`, dérivés de façon déterministe de chaque identifiant de ressource. Il permet aussi aux serveurs de ressources d'annoncer les URL de métadonnées via l'en-tête `WWW-Authenticate`.[3][7]

Au 2026-10-26, le registre IANA comprend aussi des entrées permanentes telles que `webfinger` (RFC 7033), `caldav` et `carddav` (RFC 6764), `host-meta` et `host-meta.json` (RFC 6415), `assetlinks.json` (Google Inc.), `pki-validation` (CA/Browser Forum), `mta-sts.txt` (RFC 8461), `jmap` (RFC 8620), `sbom` (RFC 9472), `api-catalog` (RFC 9727), `agent-card.json` (Linux Foundation) et `webauthn` (W3C). Il recense aussi des entrées provisoires comme `gpc.json`, `change-password`, `did.json` et `tdmrep.json`.[3]

## Considérations de sécurité des URI well-known

Les URI well-known posent des enjeux de sécurité pour les concepteurs de protocoles comme pour les exploitants de serveurs, car les ressources sous `/.well-known/` représentent en pratique l'ensemble d'une origine.[1] La RFC 8615 relève des menaces générales, notamment l'exposition de données sensibles, les attaques par déni de service, les échecs d'authentification du serveur et du client, les attaques par DNS rebinding, ainsi que les scénarios dans lesquels un accès limité au serveur permet à un attaquant de modifier la manière dont les URI well-known sont servis.[1] Les exploitants doivent restreindre les droits d'écriture sur les emplacements well-known, à la fois par la configuration du serveur et par les permissions du système de fichiers local, en particulier sur les origines partagées où plusieurs entités sont hébergées.[1] La RFC 8615 note également que les systèmes d'exploitation qui masquent les répertoires préfixés par un point peuvent dissimuler aux administrateurs des modifications non autorisées dans un répertoire `.well-known`.[1]

Pour les URI `http` et `https`, les ressources well-known sont accessibles aux navigateurs et partagent avec les cookies (RFC 6265), le stockage Web et les scripts chargés depuis d'autres chemins de la même origine la frontière de sécurité de cette origine.[1] Un attaquant qui exploite une vulnérabilité de cross-site scripting (XSS) ailleurs sur l'origine peut envoyer des requêtes arbitraires vers les ressources well-known.[1] La RFC 8615 énumère des mesures d'atténuation et des bonnes pratiques pour les points d'accès well-known accessibles depuis le navigateur :[1]

- Chiffrer les informations sensibles et éviter la compression des valeurs sensibles, telles que les jetons d'authentification ou les mots de passe, afin d'empêcher les attaques de sondage par compression côté navigateur
- Utiliser des identifiants flexibles, tels que les noms de cookies, pour éviter les collisions avec d'autres applications de la même origine, et définir les attributs de cookie `HttpOnly` et `Path`
- Envoyer `X-Content-Type-Options: nosniff`, imposer un `Content-Type` propre à l'application, et appliquer les en-têtes `Content-Security-Policy` et `Referrer-Policy`

Les spécifications d'application doivent définir explicitement à la fois les règles de découverte et la portée des métadonnées, afin d'éviter toute confusion de frontières entre origines.[1] La RFC 8615 avertit qu'appliquer les métadonnées de `https://example.com/.well-known/example` à un autre hôte ou port, comme `https://department.example.com`, `https://www.example.com` ou `https://www.example.com:8000`, suppose une relation administrative qui pourrait ne pas exister et peut accorder le contrôle à un attaquant.[1] De même, utiliser un URI HTTPS well-known sur un nom d'hôte pour amorcer un service distinct, comme le courrier électronique, peut générer un volume important de requêtes HTTP indésirables vers des serveurs web qui n'implémentent pas cet URI. Cela s'apparente à une attaque par déni de service.[1]

## Limite de la racine d'origine des URI well-known et llms.txt

Les URI well-known sont strictement liés à la racine de la hiérarchie de chemins d'une origine selon la RFC 8615 : des chemins imbriqués comme `/foo/.well-known/example` ne sont pas des URI well-known.[1] Cette contrainte au niveau de l'origine rejoint celle des fichiers de découverte à l'échelle du site, comme `/robots.txt` et `/sitemap.xml` (voir [Sitemaps](https://mimirwiki.com/fr/wiki/sitemaps)), mais elle crée des contraintes pratiques pour les conventions qui nécessitent des métadonnées par répertoire ou une publication sur un hôte partagé.[1][10]

La proposition [llms.txt](https://mimirwiki.com/fr/wiki/llms-txt), publiée par Jeremy Howard le 2024-09-03 et révisée en v2 le 2026-08-10, illustre ce compromis architectural.[10] La spécification llms.txt prévoit de placer un fichier Markdown d'aperçu nommé `llms.txt` à la racine du site (`/llms.txt`) ou à n'importe quel sous-chemin (comme `/docs/llms.txt`). Chaque fichier couvre les URL de son propre répertoire, et les agents appliquent le fichier le plus spécifique lorsque plusieurs fichiers existent.[10] Pour la découverte programmatique, llms.txt v2 recommande les relations de lien standard (`rel="alternate"` avec `type="text/markdown"` pour les versions Markdown des pages, et `rel="describedby"` pour le fichier `llms.txt` qui les régit), transmises par des éléments HTML `link` ou des en-têtes HTTP `Link`.[10]

La spécification llms.txt oppose explicitement son modèle par sous-chemin aux URI well-known de la RFC 8615.[10] Comme les URI well-known n'existent qu'à la racine de l'origine, les auteurs qui ne contrôlent qu'un sous-répertoire d'un hôte partagé (comme un site de projet GitHub Pages) peuvent publier des fichiers dans leur propre répertoire, mais ne peuvent pas ajouter d'entrées à l'espace `/.well-known/` de l'hôte.[10] En fonctionnant comme `index.html` à n'importe quel chemin, `llms.txt` permet à tout éditeur ayant un droit d'écriture sur un chemin de décrire cette section précise du site. C'est une portée par chemin qu'un emplacement unique à la racine de l'origine ne peut pas exprimer.[10]

## Questions fréquentes

### Qu'est-ce que les URI well-known ?

Ce sont des identifiants uniformes de ressources dont le chemin commence par /.well-known/ sur les schémas d'URI expressément définis pour les prendre en charge, tels que HTTP, HTTPS, WS et WSS. Spécifiés dans la RFC 8615 de l'IETF, ils fournissent un emplacement normalisé pour les métadonnées à l'échelle de l'origine et la découverte de services, tout en évitant les collisions avec l'espace d'URI propre à une origine. [1]

### En quoi la RFC 8615 diffère-t-elle de la RFC 5785 ?

La RFC 8615 (mai 2019) rend obsolète la RFC 5785 (avril 2010), met à jour la RFC 7230 pour les schémas http et https, et met à jour la RFC 7595 afin que le registre IANA des schémas d'URI recense les schémas prenant en charge les URI well-known. Elle ajoute aussi les statuts d'enregistrement permanent et provisoire, énonce explicitement la restriction de chemin à la racine de l'origine, et étoffe les recommandations de sécurité concernant l'interaction avec le navigateur, la portée et les répertoires cachés. [1][2]

### Comment enregistre-t-on de nouveaux suffixes d'URI well-known ?

Les applications doivent enregistrer les nouveaux suffixes dans le registre IANA des URI well-known, selon la politique de spécification requise de la RFC 8126, sous réserve de la revue par un expert désigné. Les demandes sont soumises via l'interface du registre IANA ou la liste wellknown-uri-review@ietf.org, et doivent comporter le suffixe d'URI, le contrôleur de modifications, le document de spécification de référence et le statut permanent ou provisoire. [1][3][8]

### Quels sont quelques suffixes d'URI well-known notables enregistrés ?

Les suffixes permanents du registre IANA comprennent security.txt (RFC 9116) pour la divulgation de failles, acme-challenge (RFC 8555) pour la validation automatisée de domaine dans l'émission de certificats, oauth-authorization-server (RFC 8414) et oauth-protected-resource (RFC 9728) pour les métadonnées OAuth 2.0, ainsi que openid-configuration pour OpenID Connect Discovery 1.0. [3][4][5][6][7][9]

### Un URI well-known peut-il être placé dans un sous-répertoire comme /app/.well-known/ ?

Non. Selon la RFC 8615, les URI well-known sont strictement ancrés au sommet de la hiérarchie de chemins : /.well-known/example est un URI well-known, alors qu'un chemin imbriqué tel que /foo/.well-known/example ne l'est pas. [1]

### Pourquoi la proposition llms.txt place-t-elle ses fichiers en dehors de /.well-known/ ?

La spécification llms.txt indique que la RFC 8615 restreint les URI well-known à la racine de l'origine. Cela empêche les auteurs qui ne contrôlent qu'un sous-répertoire d'un hôte partagé, comme GitHub Pages, de publier sous /.well-known/. Placer llms.txt à la racine ou à n'importe quel sous-chemin permet à chaque fichier de décrire son propre répertoire, à la manière de index.html. [1][10]

## Phrases citables

- La RFC 8615 de l'IETF, publiée en mai 2019 par Mark Nottingham, définit le préfixe de chemin /.well-known/ et rend obsolète la RFC 5785. [1][2]
- La RFC 8615 réserve /.well-known/ dans les URI HTTP, HTTPS, WS et WSS, et met à jour les RFC 7230 et 7595. [1]
- Les URI well-known sont restreints au sommet de la hiérarchie de chemins d'une origine, et les suffixes enregistrés doivent respecter la syntaxe segment-nz de la RFC 3986, sans caractère barre oblique. [1]
- Le registre IANA des URI well-known a été créé le 2010-01-20 et fonctionne selon la politique de spécification requise de la RFC 8126, avec revue par un expert désigné. [1][3][8]
- Au 2026-11-23, le registre IANA des URI well-known indique sa dernière mise à jour au 2026-10-26 et désigne Mark Nottingham comme expert désigné. [3]
- Le suffixe security.txt (RFC 9116) a été enregistré comme permanent le 2021-07-13, et le suffixe acme-challenge (RFC 8555, section 8.3) comme permanent le 2016-08-18. [3][4][5]
- Le registre IANA recense des suffixes permanents pour openid-configuration (2013-08-27), oauth-authorization-server (2018-03-27, RFC 8414) et oauth-protected-resource (2024-10-22, RFC 9728). [3][6][7][9]
- La proposition llms.txt omet le préfixe /.well-known/ parce que les URI well-known n'existent qu'à la racine de l'origine et ne peuvent pas être publiés par des auteurs qui ne contrôlent qu'un sous-chemin sur un hôte partagé. [1][10]

## Chronologie

- 2010-01-20: L'IANA crée le registre des URI well-known. [3]
- 2010-04: L'IETF publie la RFC 5785, rédigée par Mark Nottingham et E. Hammer-Lahav, qui définit le préfixe /.well-known/ et la procédure d'enregistrement. [2]
- 2013-08-27: Le suffixe openid-configuration est enregistré comme permanent dans le registre IANA des URI well-known. [3][9]
- 2016-08-18: Le suffixe acme-challenge pour la validation de domaine HTTP d'ACME est enregistré comme permanent dans le registre IANA. [3][5]
- 2017-06: L'IETF publie la RFC 8126 (BCP 26), qui met à jour le cadre de politique du registre IANA, notamment la spécification requise. [8]
- 2018-06: L'IETF publie la RFC 8414 pour les métadonnées de serveur d'autorisation OAuth 2.0, après l'enregistrement de oauth-authorization-server le 2018-03-27. [3][6]
- 2019-03: L'IETF publie la RFC 8555, qui spécifie le protocole ACME (Automatic Certificate Management Environment). [5]
- 2019-05: L'IETF publie la RFC 8615 de Mark Nottingham, qui rend obsolète la RFC 5785 et met à jour les RFC 7230 et 7595. [1]
- 2022-04: L'IETF publie la RFC 9116, qui définit le format de divulgation de vulnérabilités security.txt, après l'enregistrement de security.txt le 2021-07-13. [3][4]
- 2025-04: L'IETF publie la RFC 9728 pour les métadonnées de ressource protégée OAuth 2.0, après l'enregistrement de oauth-protected-resource le 2024-10-22. [3][7]
- 2026-10-26: L'IANA enregistre la dernière mise à jour du registre des URI well-known au 2026-11-23. [3]

## Sources

1. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publié 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (consulté 2026-11-23; tier 1: government or public registry)
2. RFC 5785: Defining Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publié 2010-04. https://www.rfc-editor.org/rfc/rfc5785.txt (consulté 2026-11-23; tier 1: government or public registry)
3. Well-Known URIs. Internet Assigned Numbers Authority (IANA). publié 2026-10-26. https://www.iana.org/assignments/well-known-uris (consulté 2026-11-23; tier 1: government or public registry)
4. RFC 9116: A File Format to Aid in Security Vulnerability Disclosure. Internet Engineering Task Force (IETF). publié 2022-04. https://www.rfc-editor.org/rfc/rfc9116.txt (consulté 2026-11-23; tier 1: government or public registry)
5. RFC 8555: Automatic Certificate Management Environment (ACME). Internet Engineering Task Force (IETF). publié 2019-03. https://www.rfc-editor.org/rfc/rfc8555.txt (consulté 2026-11-23; tier 1: government or public registry)
6. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). publié 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (consulté 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). publié 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (consulté 2026-11-23; tier 1: government or public registry)
8. RFC 8126: Guidelines for Writing an IANA Considerations Section in RFCs. Internet Engineering Task Force (IETF). publié 2017-06. https://www.rfc-editor.org/rfc/rfc8126.txt (consulté 2026-11-23; tier 1: government or public registry)
9. Final: OpenID Connect Discovery 1.0 incorporating errata set 2. OpenID Foundation. publié 2023-12-15. https://openid.net/specs/openid-connect-discovery-1_0.html (consulté 2026-11-23; tier 3: official site)
10. The /llms.txt file, v2 – llms-txt. llmstxt.org. publié 2024-09-03. https://llmstxt.org/ (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Well-Known URI." Version 78187b82, 2026-11-23. https://mimirwiki.com/fr/wiki/well-known-uri

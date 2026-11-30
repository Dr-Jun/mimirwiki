---
title: "JSON-RPC"
subtitle: "Protocole sans état d’appel de procédure à distance, indépendant du transport et fondé sur JSON"
canonical_url: https://mimirwiki.com/fr/wiki/json-rpc
language: fr
page_class: anchor
revision_sha256: 18bfab6513b970241c2a09486dc1101427a5e317ea6a85112016de71fe9c5075
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/json-rpc.md
  txt: https://mimirwiki.com/fr/wiki/json-rpc.txt
  json: https://mimirwiki.com/fr/wiki/json-rpc.json
  jsonld: https://mimirwiki.com/fr/wiki/json-rpc.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-rpc
  ko: https://mimirwiki.com/ko/wiki/json-rpc
  ja: https://mimirwiki.com/ja/wiki/json-rpc
  zh: https://mimirwiki.com/zh/wiki/json-rpc
  es: https://mimirwiki.com/es/wiki/json-rpc
  de: https://mimirwiki.com/de/wiki/json-rpc
  pt: https://mimirwiki.com/pt/wiki/json-rpc
  ru: https://mimirwiki.com/ru/wiki/json-rpc
  it: https://mimirwiki.com/it/wiki/json-rpc
  hi: https://mimirwiki.com/hi/wiki/json-rpc
  ar: https://mimirwiki.com/ar/wiki/json-rpc
---

# JSON-RPC

> JSON-RPC est un protocole léger et sans état d’appel de procédure à distance (RPC). Il encode en JSON les requêtes, les réponses, les notifications, les erreurs et les appels par lots. Publiée en 2010 par le groupe de travail JSON-RPC et mise à jour en 2013, la version 2.0 est indépendante du transport et fonctionne sur HTTP, sur des sockets ou au sein d’un même processus. Le MCP, le LSP et les clients Ethereum l’utilisent pour échanger des messages.

JSON-RPC est un protocole léger et sans état d’appel de procédure à distance (RPC) qui encode les messages au format JSON (JavaScript Object Notation). Le groupe de travail JSON-RPC a publié la version 2.0 le 26 mars 2010 à partir d’un projet daté du 24 mai 2009, puis a mis à jour le texte de la spécification pour la dernière fois le 4 janvier 2013. Au 23 novembre 2026, JSON-RPC 2.0 reste la version en vigueur. La spécification définit les structures des requêtes, des réponses, des notifications, des erreurs et des lots, ainsi que leurs règles de traitement. Elle laisse aux implémentations le choix de la couche de transport. JSON-RPC sert de format de message de base au Model Context Protocol (MCP), au Language Server Protocol (LSP), aux API des clients d’exécution Ethereum et à l’Open vSwitch Database Management Protocol (OVSDB).

**Aussi connu sous le nom de:** JSON-RPC 2.0, JSON-RPC 1.0, Appel de procédure à distance en JSON (JSON Remote Procedure Call)

## Faits clés

- **Version en vigueur:** 2.0 (publiée le 26 mars 2010, mise à jour le 4 janvier 2013) (au 2026-11-23) [1]
- **Première version:** 1.0 (2005) [2]
- **Auteur:** Groupe de travail JSON-RPC [1]
- **Format de données:** JSON (RFC 4627) [1]
- **Transport:** Indépendant du transport (au sein d’un même processus, par sockets, sur HTTP ou par d’autres canaux de messagerie) [1]

## Informations de base

- **Type:** Protocole léger et sans état d’appel de procédure à distance (RPC) [1]
- **Auteur:** Groupe de travail JSON-RPC [1]
- **Première version:** JSON-RPC 1.0 (2005) [2]
- **Version en vigueur:** JSON-RPC 2.0 (publiée le 26 mars 2010, mise à jour le 4 janvier 2013) (au 2026-11-23) [1]
- **Format de données:** JSON (quatre types primitifs et deux types structurés) [1]
- **Norme JSON:** RFC 8259 (décembre 2017, remplace les RFC 7159 et 4627) (au 2026-11-23) [4]
- **Transport:** Indépendant du transport (au sein d’un même processus, par sockets, sur HTTP ou par d’autres mécanismes d’échange de messages) [1]
- **Types de messages:** Requête, réponse, notification, erreur et lot [1]
- **Codes d’erreur réservés:** De -32768 à -32000 (codes prédéfinis : -32700 et -32600 à -32603, erreurs du serveur : -32000 à -32099) [1]
- **Préfixe d’extension:** rpc. (réservé aux extensions système facultatives) [1]
- **Description d’interface:** Spécification OpenRPC (version 1.4.x, méthode de découverte rpc.discover) (au 2026-11-23) [10]

## Présentation de JSON-RPC

JSON-RPC est un protocole léger et sans état d’appel de procédure à distance (RPC) qui encode les appels de méthode et leurs réponses au format JSON (JavaScript Object Notation).[1] La spécification JSON-RPC 2.0 définit un petit ensemble de structures de données et leurs règles de traitement, ce qui permet au protocole de rester indépendant du transport réseau utilisé.[1] Au 23 novembre 2026, JSON-RPC 2.0 reste la spécification en vigueur maintenue par le groupe de travail JSON-RPC. Publiée le 26 mars 2010 à partir d’un projet du 24 mai 2009, elle a fait l’objet d’une dernière mise à jour de son texte le 4 janvier 2013.[1]

JSON-RPC utilise le système de types de JSON, qui comprend quatre types primitifs (chaîne de caractères, nombre, booléen et valeur nulle) et deux types structurés (objet et tableau).[1][4] Le texte de JSON-RPC 2.0 cite la RFC 4627 comme référence pour JSON.[1] En décembre 2017, l’Internet Engineering Task Force (IETF) a publié la RFC 8259 en remplacement de la RFC 7159, qui avait elle-même rendu obsolètes la RFC 4627 et son enregistrement initial du type de média `application/json`.[4] La RFC 8259 aligne la grammaire de JSON sur la norme ECMA-404 et indique que les implémentations qui produisent uniquement des objets ou des tableaux JSON au niveau racine restent interopérables avec tous les analyseurs conformes. Cela correspond à l’usage que fait JSON-RPC des objets individuels et des tableaux de lots.[1][4]

Dans JSON-RPC 2.0, le client crée les objets de requête et traite les objets de réponse, tandis que le serveur traite les objets de requête et crée les objets de réponse.[1] Une même implémentation peut jouer simultanément les deux rôles avec des pairs différents ou avec un même pair. La spécification confie aux couches supérieures la coordination des sessions bidirectionnelles.[1] La mise en correspondance des noms de membres entre le client et le serveur respecte la casse. La spécification emploie indifféremment les termes fonction, méthode et procédure.[1]

## Structure des messages JSON-RPC 2.0

JSON-RPC 2.0 définit trois formes principales de messages : l’objet de requête, la notification et l’objet de réponse.[1] Tout objet de requête ou de réponse conforme contient un membre `jsonrpc` dont la valeur doit être exactement la chaîne `"2.0"`.[1]

Un objet de requête JSON-RPC 2.0 appelle une méthode distante et contient jusqu’à quatre membres.[1]

- `jsonrpc` : chaîne obligatoire qui indique la version du protocole, toujours `"2.0"`.
- `method` : chaîne obligatoire qui nomme la procédure à appeler. Les noms de méthode commençant par `rpc.` (les lettres `rpc` suivies d’un point, U+002E) sont réservés aux méthodes internes du protocole RPC et aux extensions système facultatives.
- `params` : valeur structurée facultative qui contient les arguments de l’appel. Lorsqu’ils sont fournis, les paramètres sont transmis soit par position, sous forme de tableau JSON dans l’ordre attendu par le serveur, soit par nom, sous forme d’objet JSON dont les noms de membres correspondent exactement, casse comprise, aux noms de paramètres attendus par le serveur.
- `id` : identifiant facultatif choisi par le client. S’il est présent, sa valeur doit être une chaîne, un nombre ou `null`. Il est déconseillé d’utiliser `null` comme identifiant de requête, car les réponses dont l’identifiant est inconnu utilisent `null` et JSON-RPC 1.0 utilisait cette valeur pour les notifications. Les identifiants numériques devraient également être dépourvus de partie fractionnaire, car les formats binaires à virgule flottante ne peuvent pas représenter exactement de nombreuses fractions décimales.

Une notification JSON-RPC 2.0 est un objet de requête dépourvu de membre `id`.[1] L’absence de `id` indique que le client n’attend pas de réponse. Le serveur ne doit renvoyer aucun objet de réponse à une notification, même si elle figure dans un lot.[1] En l’absence de réponse, les notifications ne peuvent pas être confirmées et le client ne reçoit aucun signalement si leur traitement rencontre une erreur, par exemple des paramètres invalides ou une erreur interne.[1]

Pour chaque objet de requête autre qu’une notification, un serveur JSON-RPC 2.0 doit renvoyer un seul objet de réponse JSON.[1] Un objet de réponse contient toujours `"jsonrpc": "2.0"` et un membre `id` qui reprend celui de la requête, ou dont la valeur est `null` si le serveur n’a pas pu déterminer l’identifiant en raison d’une erreur d’analyse ou d’une requête invalide.[1] Chaque objet de réponse doit contenir un membre `result` en cas de succès ou un membre `error` en cas d’échec. Ces deux membres ne peuvent pas figurer ensemble dans le même objet de réponse.[1]

## Objet d’erreur et codes réservés de JSON-RPC 2.0

JSON-RPC 2.0 signale les échecs d’appels de méthode au moyen d’un objet d’erreur structuré placé dans le membre `error` de l’objet de réponse.[1] L’objet d’erreur contient deux membres obligatoires et un membre facultatif : `code`, un entier qui identifie le type d’erreur, `message`, une brève description sous forme de chaîne, de préférence limitée à une phrase concise, et `data`, un membre facultatif qui contient une valeur primitive ou structurée définie par le serveur et fournissant des informations supplémentaires sur l’erreur.[1]

JSON-RPC 2.0 réserve la plage d’entiers de -32768 à -32000 inclus pour les erreurs prédéfinies du protocole. Les codes sont très proches des codes d’erreur de XML-RPC.[1] Les codes non attribués de cette plage restent réservés pour un usage futur. Les entiers hors de cette plage sont disponibles pour les erreurs définies par les applications.[1]

| Code | Message | Signification |
| --- | --- | --- |
| -32700 | Erreur d’analyse | Le serveur a reçu du JSON invalide ou une erreur s’est produite lors de l’analyse du texte JSON. |
| -32600 | Requête invalide | Le JSON envoyé ne constitue pas un objet de requête valide. |
| -32601 | Méthode introuvable | La méthode demandée n’existe pas ou est indisponible. |
| -32602 | Paramètres invalides | Les paramètres de la méthode sont invalides. |
| -32603 | Erreur interne | Une erreur interne à JSON-RPC s’est produite. |
| -32000 à -32099 | Erreur du serveur | Codes réservés aux erreurs du serveur définies par l’implémentation. |

Les protocoles fondés sur JSON-RPC reprennent ce système d’erreurs et conservent la plage réservée.[7] La spécification 3.17 du Language Server Protocol (LSP) conserve les cinq principaux codes d’erreur JSON-RPC (-32700 et -32600 à -32603) et indique que la plage de -32099 à -32000 est réservée à JSON-RPC. Seuls les anciens codes -32002 (`ServerNotInitialized`) et -32001 (`UnknownErrorCode`) y sont conservés pour assurer la rétrocompatibilité. Les erreurs propres au protocole, telles que -32803 (`RequestFailed`) et -32802 (`ServerCancelled`), sont définies dans une plage distincte commençant à -32899.[7]

## Traitement par lots et indépendance du transport

JSON-RPC 2.0 permet à un client de transmettre plusieurs objets de requête dans un seul message en les regroupant dans un tableau JSON appelé lot.[1] Après avoir traité toutes les requêtes du lot, le serveur renvoie un tableau JSON contenant un objet de réponse pour chaque objet de requête qui n’est pas une notification.[1] Le serveur peut traiter les requêtes d’un lot en parallèle, dans n’importe quel ordre, et renvoyer les objets de réponse dans n’importe quel ordre. Le client associe donc les réponses aux requêtes à l’aide du membre `id` de chaque objet.[1]

JSON-RPC 2.0 définit des règles particulières pour les erreurs et les notifications dans les lots.[1] Si le contenu du lot est du JSON invalide ou un tableau vide (`[]`), le serveur renvoie un seul objet de réponse avec le code -32700 (erreur d’analyse) ou -32600 (requête invalide) et `"id": null`.[1] Si un tableau non vide contient des éléments invalides, le serveur renvoie un tableau de réponses comprenant un objet d’erreur de code -32600 (requête invalide) pour chaque élément invalide, en plus des réponses aux éléments valides.[1] Si un lot ne contient que des notifications, le serveur ne doit pas renvoyer de tableau vide et devrait s’abstenir de répondre.[1]

La spécification de base de JSON-RPC 2.0 ne définit ni la délimitation des messages ni leur adaptation aux protocoles de transport. Les mêmes structures JSON peuvent ainsi être utilisées au sein d’un même processus, sur des sockets, sur HTTP ou dans d’autres environnements d’échange de messages.[1] À une étape antérieure du développement du protocole, le 15 janvier 2008, Jeffrey Damick et le groupe de travail JSON-RPC ont publié un projet d’extension intitulé « JSON-RPC over HTTP », destiné à JSON-RPC 1.2.[3] Ce projet privilégiait la méthode HTTP POST et décrivait aussi l’usage de HTTP GET avec des paramètres encodés en Base64 puis selon l’encodage des URL. Il signalait que certains anciens clients et serveurs mandataires pouvaient échouer avec des URI de plus de 255 octets. Il prescrivait la valeur `application/json-rpc` pour les en-têtes `Content-Type` et `Accept` (en autorisant aussi `application/json` ou `application/jsonrequest`), imposait `Content-Length` et associait les résultats aux codes d’état HTTP suivants : 200 pour les requêtes réussies, 204 pour les notifications, 400 pour -32600, 404 pour -32601 et 500 pour -32700, -32602, -32603 et les erreurs du serveur (-32099 à -32000).[3] Les protocoles qui adoptent JSON-RPC définissent leurs propres conventions de transport. Le LSP délimite les messages JSON-RPC 2.0 encodés en UTF-8 à l’aide d’en-têtes ASCII de type HTTP, avec `Content-Length` et un `Content-Type` facultatif (par défaut `application/vscode-jsonrpc; charset=utf-8`). La séquence `\r\n\r\n` sépare les en-têtes du contenu. Les nœuds d’exécution Ethereum acceptent couramment les requêtes HTTP POST avec `Content-Type: application/json`.[7][8]

## Historique des versions de JSON-RPC, de 1.0 à 2.0

JSON-RPC 1.0 a été publié en 2005 comme protocole d’appel de procédure à distance de pair à pair. Deux pairs connectés pouvaient appeler mutuellement leurs méthodes sur un flux d’octets, de préférence à l’aide de sockets TCP/IP, ou au moyen de plusieurs requêtes HTTP POST.[2] Un objet de requête JSON-RPC 1.0 contenait trois propriétés : `method`, `params` (obligatoirement un tableau de paramètres positionnels) et `id` (de n’importe quel type JSON).[2] Les notifications utilisaient `null` comme valeur de `id`. Les objets de réponse contenaient toujours les deux propriétés `result` et `error`, la propriété inutilisée prenant la valeur `null`.[2] La version 1.0 comprenait aussi une propriété `__jsonclass__` qui indiquait la classe de l’objet, afin que les pairs puissent instancier des objets de types allant au-delà des types JSON standard.[2]

JSON-RPC 2.0, publié le 26 mars 2010 à partir d’un projet du 24 mai 2009 et mis à jour le 4 janvier 2013, a simplifié le protocole en définissant des messages client-serveur sans état. Il a introduit des changements qui rendent les messages incompatibles avec ceux de la version 1.0.[1] Les implémentations peuvent distinguer les deux versions : tous les objets de requête et de réponse de JSON-RPC 2.0 contiennent `"jsonrpc": "2.0"`, tandis que les objets de la version 1.0 omettent ce membre.[1]

| Caractéristique | JSON-RPC 1.0 (2005) | JSON-RPC 2.0 (2010, mise à jour en 2013) |
| --- | --- | --- |
| Identifiant de version | Absent | Membre `"jsonrpc": "2.0"` obligatoire |
| Paramètres (`params`) | Tableau uniquement (paramètres positionnels) | Facultatifs, sous forme de tableau (positionnels) ou d’objet (nommés) |
| Format des notifications | `"id": null` | Membre `id` omis |
| Membres `result` et `error` de la réponse | Tous deux présents, le membre inutilisé vaut `null` | Mutuellement exclusifs, un seul peut être présent |
| Requêtes par lots | Non définies | Tableau JSON d’objets de requête |
| Indication de classe (`__jsonclass__`) | Définie dans la spécification | Absente de la spécification |
| Modèle de communication | Pair à pair sur un flux ou sur HTTP | Rôles de client et de serveur sans état, indépendants du transport |

JSON-RPC 2.0 recommande d’envisager la prise en charge des objets de la version 1.0 lorsque c’est possible, même sans les fonctions de communication de pair à pair et d’indication de classe de cette version.[1] JSON-RPC 1.0 a continué d’apparaître dans des spécifications réseau après la publication de la version 2.0. En décembre 2013, l’IETF a publié la RFC informative 7047, qui définit l’Open vSwitch Database Management Protocol (OVSDB). Ce dernier utilise JSON-RPC 1.0 pour ses échanges au format JSON et permet de configurer les ponts de commutateurs virtuels, les ports, les interfaces de tunnel, les files d’attente et les politiques de qualité de service.[5]

## Adoption de JSON-RPC et outils OpenRPC

JSON-RPC 2.0 sert de couche de messagerie à plusieurs protocoles importants dans les domaines des outils de développement, de l’IA et des chaînes de blocs.[6][7][8] Le [Model Context Protocol](https://mimirwiki.com/fr/wiki/model-context-protocol) (MCP), dont la spécification du 28 juillet 2026 est la plus récente au 23 novembre 2026, utilise des messages JSON-RPC 2.0 pour relier les applications hôtes de grands modèles de langage (LLM), les clients internes et les serveurs qui donnent accès à des ressources, à des invites, à des outils et à des mécanismes de demande d’informations au client.[6] Le MCP s’inspire du Language Server Protocol (LSP), maintenu par Microsoft. Au 23 novembre 2026, la version 3.17 de la spécification du LSP est archivée, la version 3.18 est indiquée comme la version en vigueur et la version 3.19 comme la prochaine. Le LSP transmet des messages JSON-RPC 2.0 entre les éditeurs de code et les serveurs de langage pour des opérations telles que la complétion, les diagnostics, le formatage et la navigation parmi les symboles.[6][7]

JSON-RPC 2.0 est aussi l’interface client standard des nœuds d’exécution Ethereum.[8][9] Chaque client d’exécution Ethereum expose une API JSON-RPC uniforme permettant aux applications d’interroger l’état de la chaîne de blocs, de récupérer des blocs anciens et des reçus de transaction, et de soumettre des transactions à des implémentations de nœuds interchangeables.[8][9] La documentation d’Ethereum classe les principales méthodes en trois catégories : diffusion d’informations entre pairs (« gossip » : `eth_blockNumber`, `eth_sendRawTransaction`), état (`eth_getBalance`, `eth_getStorageAt`, `eth_getTransactionCount`, `eth_getCode`, `eth_call`, `eth_estimateGas`) et historique (`eth_getBlockByNumber`, `eth_getTransactionReceipt`). Les quantités entières sont encodées sous forme de chaînes hexadécimales compactes préfixées par `"0x"` (`"0x0"` pour zéro), et les tableaux d’octets bruts sous forme de chaînes hexadécimales de longueur paire préfixées par `"0x"`.[8] La spécification de référence de l’API d’exécution Ethereum est maintenue sous licence CC0-1.0 dans le dépôt GitHub `ethereum/execution-apis`. Sa compatibilité avec les clients est vérifiée à l’aide de `speccheck` et de la suite de tests `rpc-compat` du simulateur `hive`.[9] Les clients de consensus Ethereum exposent une API distincte, la Beacon API. Les clients de consensus et d’exécution échangent les messages internes au nœud via l’Engine API.[8]

La spécification OpenRPC (version 1.4.x au 23 novembre 2026, licence Apache-2.0) définit un format JSON de description d’interface lisible par machine et indépendant du langage de programmation. Ce format sert exclusivement à décrire et à valider les interfaces des API JSON-RPC 2.0.[10] Un document OpenRPC, nommé par convention `openrpc.json`, doit contenir les champs `openrpc`, `info` et `methods`. Il utilise JSON Schema Draft 07 pour définir les paramètres et les résultats, et prend en charge le dialecte GitHub Flavored [Markdown](https://mimirwiki.com/fr/wiki/markdown) dans les champs de description.[10] OpenRPC définit aussi une méthode de découverte de services appelée `rpc.discover`, qui utilise le préfixe d’extension réservé `rpc.` de JSON-RPC 2.0 pour renvoyer le schéma OpenRPC d’une API au moment de l’exécution.[1][10] Des projets comme `ethereum/execution-apis` définissent leurs méthodes JSON-RPC dans des fichiers YAML au format OpenRPC, puis les compilent en un document `openrpc.json` validé.[9]

## Questions fréquentes

### Qu’est-ce que JSON-RPC ?

JSON-RPC est un protocole léger et sans état d’appel de procédure à distance (RPC) qui encode en JSON les requêtes, les réponses, les notifications et les objets d’erreur. Le groupe de travail JSON-RPC a publié la version 2.0 le 26 mars 2010 et l’a mise à jour pour la dernière fois le 4 janvier 2013. [1]

### En quoi une notification JSON-RPC 2.0 diffère-t-elle d’une requête ordinaire ?

Une requête JSON-RPC 2.0 contient un membre id qui permet au serveur d’associer son objet de réponse à l’appel. Une notification omet le membre id et le serveur ne doit y apporter aucune réponse, même lorsqu’elle figure dans un lot. [1]

### Quels sont les codes d’erreur réservés dans JSON-RPC 2.0 ?

JSON-RPC 2.0 réserve les codes d’erreur entiers de -32768 à -32000 pour les erreurs prédéfinies du protocole. Le code -32700 signale une erreur d’analyse, -32600 une requête invalide, -32601 une méthode introuvable, -32602 des paramètres invalides et -32603 une erreur interne. Les codes de -32000 à -32099 sont réservés aux erreurs du serveur définies par l’implémentation. [1]

### JSON-RPC 2.0 impose-t-il HTTP comme protocole de transport ?

Non. JSON-RPC 2.0 est indépendant du transport et définit uniquement des structures de données JSON et leurs règles de traitement. Les implémentations peuvent fonctionner sur HTTP, sur des sockets, au sein d’un même processus ou par d’autres canaux d’échange de messages. [1]

### Qu’est-ce qui a changé entre JSON-RPC 1.0 et JSON-RPC 2.0 ?

JSON-RPC 2.0 a introduit le champ de version obligatoire "jsonrpc": "2.0", les paramètres nommés sous forme d’objets JSON, le regroupement de requêtes dans des tableaux et l’exclusion mutuelle des champs de réponse result et error. Les notifications omettent désormais id, alors qu’elles utilisaient auparavant "id": null. Le mécanisme d’indication de classe __jsonclass__ de la version 1.0 a été supprimé. [1][2]

### Quels principaux protocoles et spécifications utilisent JSON-RPC ?

Le Model Context Protocol (MCP), le Language Server Protocol (LSP) et les API des clients d’exécution Ethereum utilisent JSON-RPC 2.0. L’Open vSwitch Database Management Protocol (RFC 7047) utilise JSON-RPC 1.0. OpenRPC définit un format standard de description d’interface lisible par machine, conçu spécialement pour les API JSON-RPC 2.0. [5][6][7][8][10]

## Phrases citables

- JSON-RPC 2.0 a été publié le 26 mars 2010 à partir d’un projet du 24 mai 2009. Sa dernière mise à jour documentée date du 4 janvier 2013. [1]
- Tout objet de requête ou de réponse JSON-RPC 2.0 doit contenir un membre "jsonrpc" dont la valeur est exactement la chaîne "2.0". [1]
- Un objet de réponse JSON-RPC 2.0 doit contenir soit un membre "result", soit un membre "error". La présence simultanée des deux membres est interdite. [1]
- JSON-RPC 2.0 réserve les codes d’erreur entiers de -32768 à -32000 aux erreurs prédéfinies du protocole. Les codes de -32000 à -32099 sont destinés aux erreurs du serveur définies par l’implémentation. [1]
- Les noms de méthode commençant par "rpc." sont réservés dans JSON-RPC 2.0 aux extensions système facultatives, telles que la méthode de découverte de services "rpc.discover" d’OpenRPC. [1][10]
- L’IETF a publié la RFC 8259 en décembre 2017 pour normaliser le format d’échange de données JSON. Elle remplace les RFC 7159 et 4627. [4]
- Le Model Context Protocol (version du 28 juillet 2026) et le Language Server Protocol (version 3.17) utilisent tous deux JSON-RPC 2.0 comme format de message de base. [6][7]
- Les clients d’exécution Ethereum implémentent une API JSON-RPC 2.0 standard, décrite au format OpenRPC dans le dépôt ethereum/execution-apis sous licence CC0-1.0. [8][9]

## Chronologie

- 2005: JSON-RPC.ORG publie la spécification JSON-RPC 1.0 pour les appels de procédure à distance de pair à pair sur des connexions en flux et sur HTTP. [2]
- 2008-01-15: Jeffrey Damick et le groupe de travail JSON-RPC rédigent le projet historique d’extension de JSON-RPC sur HTTP pour la version 1.2. [3]
- 2009-05-24: Le groupe de travail JSON-RPC rédige le projet qui servira de base à JSON-RPC 2.0. [1]
- 2010-03-26: Le groupe de travail JSON-RPC publie la spécification JSON-RPC 2.0. [1]
- 2013-01-04: Le groupe de travail JSON-RPC publie la dernière mise à jour documentée du texte de la spécification JSON-RPC 2.0. [1]
- 2013-12: L’IETF publie la RFC informative 7047, qui définit l’Open vSwitch Database Management Protocol (OVSDB) sur la base de JSON-RPC 1.0. [5]
- 2017-12: L’IETF publie la RFC 8259, qui remplace les RFC 7159 et 4627 comme spécification JSON sur la voie de la normalisation (Standards Track). [4]
- 2026-07-28: Le projet Model Context Protocol publie la version du 28 juillet 2026 de sa spécification, qui utilise des messages JSON-RPC 2.0. [6]

## Sources

1. JSON-RPC 2.0 Specification. JSON-RPC Working Group. publié 2010-03-26. https://www.jsonrpc.org/specification (consulté 2026-11-23; tier 3: official site)
2. JSON-RPC 1.0 Specification (2005). JSON-RPC Working Group. publié 2005. https://www.jsonrpc.org/specification_v1 (consulté 2026-11-23; tier 3: official site)
3. JSON-RPC over HTTP. JSON-RPC Working Group. publié 2008-01-15. https://www.jsonrpc.org/historical/json-rpc-over-http.html (consulté 2026-11-23; tier 3: official site)
4. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). publié 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (consulté 2026-11-23; tier 1: government or public registry)
5. RFC 7047: The Open vSwitch Database Management Protocol. Internet Engineering Task Force (IETF). publié 2013-12. https://www.rfc-editor.org/rfc/rfc7047.txt (consulté 2026-11-23; tier 1: government or public registry)
6. Specification - Model Context Protocol. Model Context Protocol project. publié 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (consulté 2026-11-23; tier 3: official site)
7. Language Server Protocol Specification - 3.17. Microsoft (LSP). https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (consulté 2026-11-23; tier 3: official site)
8. JSON-RPC API | ethereum.org. ethereum.org. https://ethereum.org/developers/docs/apis/json-rpc/ (consulté 2026-11-23; tier 3: official site)
9. GitHub - ethereum/execution-apis: Collection of APIs provided by Ethereum execution layer clients · GitHub. Ethereum (GitHub). https://github.com/ethereum/execution-apis (consulté 2026-11-23; tier 3: official site)
10. OpenRPC Specification | spec. OpenRPC. https://spec.open-rpc.org/ (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "JSON-RPC." Version 18bfab65, 2026-11-23. https://mimirwiki.com/fr/wiki/json-rpc

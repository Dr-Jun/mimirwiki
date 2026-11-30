---
title: "hreflang"
subtitle: "Attribut HTML et paramètre de lien indiquant la langue et la région cible des ressources web liées"
canonical_url: https://mimirwiki.com/fr/wiki/hreflang
language: fr
page_class: anchor
revision_sha256: 8c9cd6f50821d10781796739ffedd92c43953a4fd75dc20e1dbe7f1fb1f76288
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/hreflang.md
  txt: https://mimirwiki.com/fr/wiki/hreflang.txt
  json: https://mimirwiki.com/fr/wiki/hreflang.json
  jsonld: https://mimirwiki.com/fr/wiki/hreflang.jsonld
translations:
  en: https://mimirwiki.com/wiki/hreflang
  ko: https://mimirwiki.com/ko/wiki/hreflang
  ja: https://mimirwiki.com/ja/wiki/hreflang
  zh: https://mimirwiki.com/zh/wiki/hreflang
  es: https://mimirwiki.com/es/wiki/hreflang
  de: https://mimirwiki.com/de/wiki/hreflang
  pt: https://mimirwiki.com/pt/wiki/hreflang
  ru: https://mimirwiki.com/ru/wiki/hreflang
  it: https://mimirwiki.com/it/wiki/hreflang
  hi: https://mimirwiki.com/hi/wiki/hreflang
  ar: https://mimirwiki.com/ar/wiki/hreflang
---

# hreflang

> hreflang est un attribut HTML et un paramètre de lien qui indique la langue et, éventuellement, la région d’une ressource liée au moyen des étiquettes BCP 47 définies par la RFC 5646. Les sites déclarent ces annotations dans des éléments HTML link, des en-têtes HTTP Link ou des sitemaps XML pour que la recherche Google puisse orienter les internautes vers la version localisée qui leur correspond.

hreflang est un attribut HTML et un paramètre d’annotation de lien qui indique la langue naturelle et, éventuellement, la région cible d’une ressource web liée. Défini comme un attribut réfléchi dans le standard HTML vivant du WHATWG, hreflang utilise les étiquettes de langue BCP 47 spécifiées par la RFC 5646 de l’IETF. Sur les éléments d’ancrage, il ne déclenche aucun comportement prédéfini dans le navigateur et sert de métadonnée aux outils externes qui traitent les liens. Pour la recherche Google, les sites associent les annotations hreflang à la relation de lien alternate dans des éléments HTML link, des en-têtes HTTP Link définis par la RFC 8288 ou des sitemaps XML pour relier les versions localisées d’une page. Google exige des liens réciproques entre les variantes déclarées et prend en charge la valeur x-default pour désigner une page de repli lorsqu’aucune langue ni région déclarée ne correspond.

**Aussi connu sous le nom de:** attribut hreflang, balise hreflang, annotation hreflang, rel=alternate hreflang

## Faits clés

- **Spécification HTML:** Standard HTML vivant du WHATWG (mis à jour le 22 novembre 2026) (au 2026-11-23) [1]
- **Norme des étiquettes de langue:** BCP 47 de l’IETF / RFC 5646 (septembre 2009) [2]
- **Registre des sous-étiquettes:** Registre des sous-étiquettes de langue de l’IANA (fichier daté du 18 novembre 2026) (au 2026-11-23) [4]
- **Spécification de l’en-tête HTTP:** RFC 8288 de l’IETF (Web Linking, octobre 2017) [3]
- **Méthodes de déclaration prises en charge par Google:** Éléments HTML link, en-têtes HTTP Link et sitemaps XML (au 2026-11-23) [6]

## Informations de base

- **Type:** Attribut HTML donnant une indication sur la langue naturelle de la ressource désignée par l’URL du lien [9]
- **Spécification HTML:** Standard HTML vivant du WHATWG, section 4.6 (mis à jour le 22 novembre 2026) (au 2026-11-23) [1]
- **API DOM:** HyperlinkElementUtils.hreflang (attribut réfléchi de type DOMString) [1]
- **Syntaxe des étiquettes de langue:** BCP 47 de l’IETF (RFC 5646, septembre 2009, qui remplace la RFC 4646) [2]
- **Registre des sous-étiquettes:** Registre des sous-étiquettes de langue de l’IANA (fichier daté du 18 novembre 2026) (au 2026-11-23) [4]
- **Spécification de l’en-tête HTTP:** RFC 8288 de l’IETF (Web Linking, octobre 2017, qui remplace la RFC 5988) [3]
- **Disponibilité de l’élément HTML link:** Élément HTML link largement pris en charge par les navigateurs depuis juillet 2015 [8]
- **Méthodes de déclaration prises en charge par Google:** Éléments HTML link, en-têtes HTTP Link et sitemaps XML (au 2026-11-23) [6]
- **Valeur de repli:** x-default (annoncée en avril 2013 sur le blog Google Search Central) [10]
- **Règle de confirmation:** La recherche Google exige des liens autoréférents et bidirectionnels (au 2026-11-23) [6]

## Définition de hreflang

hreflang est un attribut HTML et un paramètre d’annotation de lien qui indique la langue naturelle et, éventuellement, la région cible d’une ressource web liée.[6][9] En HTML, les liens sont des relations entre deux ressources, établies par les éléments `a`, `area`, `form` et `link`. Ils se répartissent en trois catégories : les liens vers des ressources externes, les hyperliens et les liens vers des ressources internes.[1]

Dans le standard HTML vivant du WHATWG, mis à jour le 22 novembre 2026, la section 4.6.3 définit `hreflang` comme un attribut réfléchi de type `DOMString` du mixin d’interface `HyperlinkElementUtils`.[1] MDN Web Docs documente à la fois l’élément HTML `link`, qui décrit les relations entre le document courant et une ressource externe, et l’élément d’ancrage HTML `a`, qui crée des hyperliens. MDN indique que ces deux éléments sont largement pris en charge par les navigateurs depuis juillet 2015.[8][9] Pour l’élément `a`, MDN précise que `hreflang` donne une indication sur la langue naturelle de la ressource désignée par l’URL du lien, ne déclenche aucun comportement prédéfini dans le navigateur et accepte les mêmes étiquettes de langue que l’attribut global `lang`.[9]

Pour la recherche Google, les sites associent `hreflang` à la relation de lien `alternate` pour déclarer les versions d’une page selon la langue ou la région. Les résultats de recherche peuvent ainsi orienter les internautes vers la version correspondant à leur langue ou à leur région.[6]

## Étiquettes de langue BCP 47 et RFC 5646 utilisées par hreflang

Les valeurs de hreflang utilisent les étiquettes de langue BCP 47 spécifiées par la RFC 5646 de l’IETF (« Tags for Identifying Languages »), publiée en septembre 2009.[2][5][9] Éditée par A. Phillips et M. Davis, la RFC 5646 a remplacé la RFC 4646, qui avait elle-même remplacé les RFC 3066 et 1766. La RFC 5646 et la RFC 4647 constituent ensemble la BCP 47.[2][5]

Une étiquette de langue BCP 47 se compose d’une ou de plusieurs sous-étiquettes alphanumériques séparées par des traits d’union (`-`, U+002D), dans l’ordre `language-extlang-script-region-variant-extension-privateuse`.[2][5] La longueur, la position et les caractères de chaque sous-étiquette permettent aux outils de traitement d’en reconnaître le type sans copie locale du registre, sauf pour un ensemble fixe d’étiquettes historiques conservées, enregistrées à l’époque de la RFC 3066.[2]

| Type de sous-étiquette | Format | Norme de référence | Exemples |
| --- | --- | --- | --- |
| Langue principale | 2 à 3 lettres (ou 5 à 8 lettres pour les codes enregistrés) | ISO 639 | `en`, `es`, `ast`, `mas` |
| Langue étendue | 3 lettres après une sous-étiquette de macrolangue | ISO 639 | `zh-yue`, `ar-afb` |
| Système d’écriture | 4 lettres (format introduit dans la RFC 4646) | ISO 15924 | `zh-Hans`, `az-Latn` |
| Région | 2 lettres ou 3 chiffres | ISO 3166-1 / ONU M.49 | `fr-CA`, `en-GB`, `de-CH`, `es-419` |
| Variante | 5 à 8 caractères alphanumériques, ou 1 chiffre suivi de 3 caractères alphanumériques | Registre de l’IANA | Sous-étiquettes enregistrées pour des dialectes ou des orthographes |
| Extension et usage privé | Un seul caractère alphanumérique (`x` est réservé à l’usage privé) | RFC 5646 | Extensions identifiées par un caractère, étiquettes à usage privé préfixées par `x-` |

Toutes les sous-étiquettes valides sont répertoriées dans un seul fichier texte brut, le registre des sous-étiquettes de langue de l’IANA (IANA Language Subtag Registry). Au 23 novembre 2026, ce fichier était daté du 18 novembre 2026.[4][5] Le registre retient un seul code ISO 639 par langue, en privilégiant un code à deux lettres lorsqu’il existe et en utilisant sinon un code à trois lettres. Plus de 7 000 codes à trois lettres d’ISO 639-3 y ont été ajoutés lors de la publication de la RFC 5646.[5] Les entrées du registre contiennent des champs tels que `Type`, `Subtag`, `Description`, `Added`, `Suppress-Script`, `Scope`, `Deprecated` et `Preferred-Value`.[4][5] Par exemple, l’entrée `bh` (langues biharies) indique le 14 juin 2026 comme date d’obsolescence et contient le champ `Preferred-Value: bih`.[4]

Le W3C précise que les étiquettes de langue sont insensibles à la casse en HTML et en XML. Écrire les sous-étiquettes de langue en minuscules, celles de système d’écriture avec une majuscule initiale et les codes alphabétiques de région en majuscules relève d’une simple convention.[5] Le W3C préconise d’utiliser les étiquettes les plus courtes possible, d’omettre les sous-étiquettes de région ou de système d’écriture lorsqu’elles n’apportent aucune distinction utile et de suivre les indications du champ `Suppress-Script`, comme `Latn` pour `en`, `es` et `fr`.[4][5] Pour les anciennes combinaisons de langue principale et de langue étendue, telles que `zh-yue` et `ar-afb`, le W3C signale l’existence d’une sous-étiquette de langue principale équivalente qui peut s’employer seule (`yue` ou `afb`) et recommande de l’utiliser lorsque c’est possible.[5]

## Méthodes de déclaration des annotations hreflang

Au 23 novembre 2026, la documentation de Google Search Central indiquait trois méthodes équivalentes pour déclarer des annotations hreflang : les éléments HTML `link`, les en-têtes HTTP `Link` et les [sitemaps XML](https://mimirwiki.com/fr/wiki/sitemaps).[6] Google traite les trois méthodes de la même façon. En utiliser plusieurs sur les mêmes pages alourdit la maintenance sans apporter de bénéfice supplémentaire dans la recherche Google.[6]

| Méthode | Emplacement et syntaxe | Cas d’utilisation courant |
| --- | --- | --- |
| Éléments HTML `link` | Éléments `link` dans `head`, avec `rel="alternate"`, `hreflang` et `href` | Pages HTML dont le sitemap ou les en-têtes HTTP ne peuvent pas être modifiés |
| En-têtes HTTP `Link` | Entrées de l’en-tête `Link` séparées par des virgules dans les réponses aux requêtes GET, avec chaque URL entre chevrons, `rel="alternate"` et `hreflang` | Fichiers autres que HTML, tels que les PDF |
| Sitemap XML | Éléments enfants `xhtml:link` sous chaque élément `loc`, avec déclaration de l’espace de noms XML `xhtml` | Gestion centralisée de groupes d’URL correspondant à plusieurs versions |

Dans les documents HTML, les éléments `link` doivent figurer dans un élément `head` bien formé. Il faut un élément `link` pour chaque variante, y compris pour la page elle-même.[6][8] En XHTML 1.0, les éléments vides comme `link` nécessitent une barre oblique de fermeture.[8] Google précise que les annotations `hreflang` doivent figurer dans des éléments `link` qui leur sont réservés. Un même élément `link` ne doit pas combiner `hreflang` avec d’autres attributs décrivant une autre représentation, comme `media`.[6]

Pour les en-têtes HTTP, la RFC 8288 de l’IETF (« Web Linking », publiée en octobre 2017 par M. Nottingham en remplacement de la RFC 5988) définit un modèle général de liens web qui comprend le contexte du lien, le type de relation, la cible et des attributs facultatifs de la cible. Elle spécifie la sérialisation des liens dans le champ d’en-tête HTTP `Link` et reprend la syntaxe `Language-Tag` de la RFC 5646.[3] Les types de relations de lien enregistrés, dont `alternate`, figurent dans le registre des relations de lien de l’IANA (IANA Link Relations).[3] Pour la recherche Google, l’en-tête `Link` renvoyé en réponse à une requête GET sur une ressource énumère toutes les versions localisées, séparées par des virgules. Chaque URL complète est placée entre chevrons, puis suivie de `rel="alternate"` et de `hreflang`. Toutes les versions de la ressource renvoient le même en-tête.[6]

Dans un [sitemap XML](https://mimirwiki.com/fr/wiki/sitemaps), chaque version localisée possède son propre élément `loc`, auquel sont associés des éléments enfants `xhtml:link` qui énumèrent toutes les variantes linguistiques et régionales de la page, y compris la version elle-même. L’espace de noms `xhtml` doit être déclaré.[6] Si une page compte trois versions, le sitemap contient trois entrées `loc` et chacune comporte les trois mêmes éléments enfants `xhtml:link`.[6]

## Règles de réciprocité et de format des URL pour hreflang

La recherche Google applique les mêmes règles de structure aux éléments HTML `link`, aux en-têtes HTTP `Link` et aux sitemaps XML, afin que chaque URL d’un groupe de versions localisées confirme les autres.[6]

- **Lien vers soi-même et ensemble complet** : chaque version linguistique ou régionale d’une page doit se déclarer elle-même et déclarer toutes les autres variantes. Toutes les versions du groupe présentent ainsi le même ensemble d’annotations.[6]
- **Confirmation bidirectionnelle** : si deux pages ne pointent pas chacune vers l’autre, Google ignore les annotations. Cette règle empêche un site externe de se déclarer arbitrairement comme une version alternative d’une page appartenant à un autre site.[6]
- **Liens bidirectionnels partiels** : lorsque maintenir des liens bidirectionnels entre toutes les versions linguistiques devient difficile, certaines langues peuvent être omises sur certaines pages. Google continue à traiter les paires qui se référencent mutuellement et recommande de relier dans les deux sens les nouvelles versions linguistiques aux versions dans les langues d’origine ou dominantes du site.[6]
- **URL complètes** : chaque URL alternative doit inclure son schéma (`http` ou `https`), comme dans `https://example.com/foo`. Les URL sans schéma (`//example.com/foo`) et les chemins relatifs (`/foo`) sont exclus.[6]
- **Prise en charge de plusieurs domaines** : les URL alternatives peuvent appartenir à des domaines différents.[6]
- **Version générique d’une langue** : lorsque plusieurs URL régionales ciblent les locuteurs d’une même langue (par exemple `en-IE`, `en-CA` et `en-AU`), Google recommande de prévoir une entrée générique (`en`) pour les internautes des régions non spécifiées. Cette entrée peut réutiliser l’une des URL régionales.[6]

Google ne déduit pas le public cible d’une page à partir des sous-domaines linguistiques de ses URL, comme `en`, `en-gb`, `en-us` ou `de`. Chaque langue ou région cible doit donc être associée explicitement à une URL au moyen d’annotations `hreflang`.[6]

## La valeur hreflang x-default pour les pages de repli

La valeur hreflang `x-default` désigne une URL de repli pour les visiteurs dont la langue ou la région ne correspond à aucune des variantes explicitement déclarées sur une page.[6] En avril 2013, le blog Google Search Central a annoncé l’introduction de la valeur `x-default` pour les pages de destination internationales. Il a ensuite répertorié un billet de mai 2023 intitulé « How x-default can help you ».[10]

La documentation de Google Search Central signale notamment l’intérêt de `x-default` pour les pages de sélection de langue ou de pays et pour les pages d’accueil qui redirigent automatiquement les visiteurs.[6] Dans l’exemple de Google, un site proposant des pages en anglais britannique (`en-GB`), en anglais américain (`en-US`), en anglais générique (`en`) et en allemand (`de`) attribue `hreflang="x-default"` à `https://www.example.com/`, une page de destination neutre qui permet de choisir une langue et une région.[6]

La valeur `x-default` est prise en charge dans les éléments HTML `link`, les en-têtes HTTP `Link` et les sitemaps XML au même titre que les étiquettes de langue standard de la BCP 47.[6]

## Traitement de hreflang et des sites multilingues par la recherche Google

La recherche Google utilise les annotations hreflang pour reconnaître les versions localisées de contenus équivalents et présenter celle qui correspond à la langue ou aux paramètres régionaux de l’internaute.[6] Google distingue les sites multilingues, qui proposent du contenu dans plusieurs langues, comme un site d’entreprise canadienne en anglais et en français, et les sites multirégionaux, qui ciblent explicitement les internautes de plusieurs pays, comme le Canada et les États-Unis. Un même site peut relever des deux catégories.[7]

La recherche Google n’utilise ni `hreflang`, ni l’attribut HTML `lang`, ni les URL pour détecter la langue d’une page.[6][7] Google détermine cette langue par un algorithme qui analyse le contenu visible de la page. Il recommande d’utiliser une seule langue par page, à la fois pour le contenu et pour la navigation, et d’éviter de présenter les traductions côte à côte.[6][7]

Google décrit trois cas courants d’utilisation de `hreflang` : les pages dont seuls les éléments du modèle de page, comme la navigation et le pied de page, sont traduits, tandis que le contenu principal produit par les utilisateurs reste dans une seule langue ; les pages qui présentent de légères variations régionales dans une même langue, par exemple l’anglais destiné aux États-Unis, au Royaume-Uni et à l’Irlande ; et les pages intégralement traduites en plusieurs langues.[6] Les versions localisées d’une page ne sont considérées comme des doublons que si le contenu principal reste non traduit.[6]

Google recommande d’attribuer une URL distincte à chaque version linguistique et de relier les versions au moyen d’annotations `hreflang`.[7] Adapter dynamiquement le contenu en fonction des cookies ou des paramètres du navigateur peut empêcher Googlebot de découvrir toutes les variantes, car il explore généralement les sites depuis les États-Unis et envoie des requêtes HTTP sans en-tête `Accept-Language`.[7] Google déconseille également les redirections automatiques fondées sur la langue présumée de l’internaute et préconise des hyperliens qui lui permettent de choisir sa version. Google prend aussi en charge les mots localisés dans les URL ainsi que les noms de domaine internationalisés (IDN), avec un encodage UTF-8 et un échappement correct des caractères dans les URL.[7]

## Questions fréquentes

### Qu’est-ce que hreflang ?

hreflang est un attribut HTML et un paramètre d’annotation de lien qui indique la langue naturelle et, éventuellement, la région cible d’une ressource web liée au moyen des étiquettes de langue BCP 47. Pour la recherche Google, les sites associent hreflang à la relation de lien alternate afin de relier les versions localisées d’une page. [2][6][9]

### Quelles méthodes permettent de déclarer hreflang pour la recherche Google ?

Au 23 novembre 2026, la recherche Google prenait en charge trois méthodes équivalentes : les éléments HTML link à l’intérieur de l’élément head, les en-têtes de réponse HTTP Link, utiles pour les fichiers autres que HTML comme les PDF, et les éléments enfants xhtml:link dans les sitemaps XML. Employer plusieurs méthodes à la fois n’apporte aucun avantage supplémentaire dans les résultats de recherche. [6]

### Pourquoi les liens hreflang doivent-ils être bidirectionnels ?

La recherche Google exige que chaque page d’un groupe de versions localisées se référence elle-même et référence toutes les autres variantes. Google ignore les paires de pages qui ne se référencent pas mutuellement. Cette règle de confirmation empêche un autre site de se déclarer arbitrairement comme une version alternative d’une page qu’il ne contrôle pas. [6]

### Que signifie hreflang="x-default" ?

La valeur x-default désigne une page de repli pour les internautes dont la langue ou la région ne correspond à aucune étiquette hreflang explicitement déclarée. Google a annoncé x-default en avril 2013 et en documente l’utilisation pour les pages de sélection de langue ou de pays et pour les pages d’accueil qui redirigent automatiquement les visiteurs. [6][10]

### La recherche Google utilise-t-elle hreflang pour détecter la langue d’une page ?

Non. La recherche Google n’utilise ni hreflang, ni l’attribut HTML lang, ni les URL pour détecter la langue d’une page. Google détermine cette langue par un algorithme qui analyse le contenu visible de la page et utilise hreflang pour reconnaître les versions localisées du même contenu. [6][7]

### Quel est le format des codes de langue et de région dans hreflang ?

Les étiquettes de langue suivent la BCP 47 de l’IETF (RFC 5646) et combinent des sous-étiquettes du registre de l’IANA, séparées par des traits d’union. Elles commencent par une sous-étiquette de langue principale ISO 639 de deux ou trois lettres, éventuellement suivie d’une sous-étiquette de système d’écriture ISO 15924 de quatre lettres ou d’une sous-étiquette de région de deux lettres selon ISO 3166-1 ou de trois chiffres selon la norme M.49 de l’ONU. Les étiquettes de langue sont insensibles à la casse en HTML et en XML. [2][4][5]

## Phrases citables

- Le standard HTML vivant du WHATWG, mis à jour le 22 novembre 2026, définit hreflang comme un attribut réfléchi de type DOMString du mixin d’interface HyperlinkElementUtils. [1]
- Selon MDN Web Docs, l’attribut hreflang de l’élément HTML a donne une indication sur la langue naturelle de la ressource désignée par l’URL du lien, ne déclenche aucun comportement prédéfini et accepte les mêmes valeurs que l’attribut global lang. [9]
- La RFC 5646 de l’IETF, publiée en septembre 2009 dans le cadre de la BCP 47, définit la syntaxe des étiquettes de langue à sous-étiquettes séparées par des traits d’union et remplace la RFC 4646. [2]
- Les sous-étiquettes valides de langue, de système d’écriture et de région figurent dans le registre des sous-étiquettes de langue de l’IANA. Au 23 novembre 2026, le fichier de ce registre était daté du 18 novembre 2026. [4][5]
- La RFC 8288 de l’IETF, publiée en octobre 2017, définit le champ d’en-tête HTTP Link et renvoie à la syntaxe Language-Tag de la RFC 5646. [3]
- Au 23 novembre 2026, la documentation de Google Search Central indiquait trois méthodes équivalentes pour déclarer des annotations hreflang : les éléments HTML link, les en-têtes HTTP Link et les sitemaps XML. [6]
- La recherche Google ignore les annotations hreflang entre deux pages, sauf si celles-ci se référencent mutuellement et si chacune se déclare elle-même ainsi que toutes les autres versions. [6]
- Le blog Google Search Central a annoncé en avril 2013 la valeur hreflang x-default pour les pages de destination internationales. [10]

## Chronologie

- 2009-09: L’IETF publie la RFC 5646 (« Tags for Identifying Languages ») dans le cadre de la BCP 47. Cette RFC remplace la RFC 4646 et entraîne l’ajout de plus de 7 000 codes de langue à trois lettres d’ISO 639-3 au registre des sous-étiquettes de langue de l’IANA. [2][5]
- 2013-04: Le blog Google Search Central annonce l’introduction de la valeur hreflang x-default pour les pages de destination internationales. [10]
- 2015-07: Les éléments HTML link et a atteignent le niveau de prise en charge de référence (Baseline) dans les navigateurs, selon le suivi de MDN Web Docs. [8][9]
- 2017-10: L’IETF publie la RFC 8288 (« Web Linking »), qui remplace la RFC 5988 et définit la sérialisation de l’en-tête HTTP Link en s’appuyant sur la syntaxe des étiquettes de langue de la RFC 5646. [3]

## Sources

1. HTML Standard. WHATWG. publié 2026-11-22. https://html.spec.whatwg.org/multipage/links.html (consulté 2026-11-23; tier 1: government or public registry)
2. RFC 5646: Tags for Identifying Languages. Internet Engineering Task Force (IETF). publié 2009-09. https://www.rfc-editor.org/rfc/rfc5646.txt (consulté 2026-11-23; tier 1: government or public registry)
3. RFC 8288: Web Linking. Internet Engineering Task Force (IETF). publié 2017-10. https://www.rfc-editor.org/rfc/rfc8288.txt (consulté 2026-11-23; tier 1: government or public registry)
4. IANA Language Subtag Registry. Internet Assigned Numbers Authority (IANA). publié 2026-11-18. https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry (consulté 2026-11-23; tier 1: government or public registry)
5. Language tags in HTML and XML. World Wide Web Consortium (W3C). https://www.w3.org/International/articles/language-tags/ (consulté 2026-11-23; tier 1: government or public registry)
6. Localized Versions of your Pages | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/localized-versions (consulté 2026-11-23; tier 3: official site)
7. Managing Multi-Regional and Multilingual Sites | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites (consulté 2026-11-23; tier 3: official site)
8. <link> HTML external resource link element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link (consulté 2026-11-23; tier 3: official site)
9. <a> HTML anchor element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a (consulté 2026-11-23; tier 3: official site)
10. Introducing "x-default hreflang" for international landing pages | Google Search Central Blog | Google for Developers. Google Search Central Blog. publié 2013-04. https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "hreflang." Version 8c9cd6f5, 2026-11-23. https://mimirwiki.com/fr/wiki/hreflang

---
title: "Markdown"
subtitle: "Langage de balisage léger en texte brut, type de média text/markdown et spécifications normalisées, dont CommonMark et GFM"
canonical_url: https://mimirwiki.com/fr/wiki/markdown
language: fr
page_class: anchor
revision_sha256: 669880a1d2f0602687d96c5c3395ea1e3d2e065ffa27c98fb3a68558aa1e2dfb
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/markdown.md
  txt: https://mimirwiki.com/fr/wiki/markdown.txt
  json: https://mimirwiki.com/fr/wiki/markdown.json
  jsonld: https://mimirwiki.com/fr/wiki/markdown.jsonld
translations:
  en: https://mimirwiki.com/wiki/markdown
  ko: https://mimirwiki.com/ko/wiki/markdown
  ja: https://mimirwiki.com/ja/wiki/markdown
  zh: https://mimirwiki.com/zh/wiki/markdown
  es: https://mimirwiki.com/es/wiki/markdown
  de: https://mimirwiki.com/de/wiki/markdown
  pt: https://mimirwiki.com/pt/wiki/markdown
  ru: https://mimirwiki.com/ru/wiki/markdown
  it: https://mimirwiki.com/it/wiki/markdown
  hi: https://mimirwiki.com/hi/wiki/markdown
  ar: https://mimirwiki.com/ar/wiki/markdown
---

# Markdown

> Markdown est un langage de balisage léger créé en 2004 par John Gruber avec la contribution d’Aaron Swartz. Il permet d’écrire du texte brut lisible et convertible en HTML. Ses variantes comprennent CommonMark et GitHub Flavored Markdown. L’IETF a enregistré le type de média text/markdown dans la RFC 7763 en mars 2016. La proposition llms.txt utilise Markdown pour les agents d’IA.

Markdown est un langage de balisage léger qui regroupe une famille de syntaxes de mise en forme en texte brut. Il permet de convertir du texte lisible en un langage de balisage formel comme HTML. John Gruber a développé Markdown en 2004 avec d’importantes contributions d’Aaron Swartz. Il a publié une description de la syntaxe et un convertisseur Perl nommé Markdown.pl sous une licence libre de type BSD. Comme la description initiale laissait subsister des ambiguïtés syntaxiques et que les implémentations divergeaient, le projet CommonMark a été lancé en 2014 pour définir des règles d’analyse syntaxique sans ambiguïté. En mars 2016, l’Internet Engineering Task Force (IETF) a enregistré le type de média text/markdown dans la RFC 7763 et publié des recommandations complémentaires dans la RFC 7764. Des dialectes comme GitHub Flavored Markdown (GFM) étendent CommonMark avec des fonctionnalités telles que les tableaux et les listes de tâches. Des conventions du Web comme llms.txt utilisent Markdown pour fournir une documentation structurée aux grands modèles de langage et aux agents d’IA.

**Aussi connu sous le nom de:** text/markdown, CommonMark, GFM, GitHub Flavored Markdown

## Faits clés

- **Créateur:** John Gruber (avec la contribution d’Aaron Swartz) [2]
- **Première publication:** 2004 (Markdown 1.0.1 publié le 17 décembre 2004) [3]
- **Type de média MIME:** text/markdown (RFC 7763, mars 2016) [1]
- **Spécification formelle de base:** CommonMark (projet lancé en 2014) [5]
- **Principal dialecte étendu:** GitHub Flavored Markdown (GFM), version 0.29-gfm (6 avril 2019) (au 2026-11-23) [6]

## Informations de base

- **Type:** Langage de balisage léger et syntaxe de mise en forme en texte brut [1]
- **Créateur:** John Gruber (avec d’importantes contributions d’Aaron Swartz) [2]
- **Première publication:** 2004 [2]
- **Convertisseur d’origine:** Markdown.pl 1.0.1 (Perl, 18 Ko, 17 décembre 2004, licence libre de type BSD) [3]
- **Type de média MIME:** text/markdown (paramètre obligatoire : charset, paramètre facultatif : variant) [1]
- **Documents de l’IETF:** RFC 7763 et RFC 7764 (à titre informatif, mars 2016, auteur : S. Leonard) [2]
- **Spécification de base:** CommonMark (projet lancé en 2014, spécification rédigée par John MacFarlane) [7]
- **Implémentations de référence:** cmark (C) et commonmark.js (JavaScript), sous licence BSD [7]
- **Responsables de la maintenance de CommonMark:** John MacFarlane, Martin Woodward, Jeff Atwood (au 2026-11-23) [5]
- **Spécification GFM:** Version 0.29-gfm (6 avril 2019), sur-ensemble strict de CommonMark (au 2026-11-23) [6]
- **Convention Web pour l’IA:** Utilisé par la proposition llms.txt (fichier /llms.txt et versions .md des pages) [8]

## Origines et principes de conception de Markdown

John Gruber a développé Markdown en 2004 avec d’importantes contributions d’Aaron Swartz.[2][5] Gruber définissait Markdown comme une syntaxe de mise en forme en texte brut et comme un outil écrit en Perl (`Markdown.pl`) qui convertit cette mise en forme en HTML structurellement valide.[3] Markdown 1.0.1 (18 Ko) a été publié le 17 décembre 2004 comme logiciel libre sous une licence de type BSD. Cette version constitue la dernière mise à jour de `Markdown.pl`.[3][5]

`Markdown.pl` nécessitait Perl 5.6.0 ou une version ultérieure, ainsi que le module standard `Digest::MD5`.[3] Par défaut, il produisait des balises de style XHTML pour les éléments vides. Les auteurs pouvaient obtenir une sortie HTML 4 avec l’option de ligne de commande `--html4tags` ou la balise conteneur `MTMarkdownOptions` dans Movable Type.[3] Parmi les premiers environnements pris en charge que Gruber a documentés figuraient Movable Type 2.6 ou ultérieur (avec intégration facultative de SmartyPants 1.5 ou ultérieur pour les guillemets typographiques, les tirets et les points de suspension), Blosxom 2.0 ou ultérieur, BBEdit 6.1 ou ultérieur sous Mac OS X (ainsi que BBEdit 5.1 ou ultérieur avec MacPerl 5.6.1 sous Mac OS 8.6 ou ultérieur), ainsi que l’exécution en ligne de commande sous Unix.[3] Gruber a également crédité Aaron Swartz pour ses retours sur la syntaxe, ses essais et l’utilitaire `html2text`, remercié Nathaniel Irons, Dan Benjamin, Daniel Bogan et Jason Perkins pour leurs retours, et signalé le portage de Markdown en PHP par Michel Fortin.[3]

La lisibilité est le principal objectif de conception de Markdown. Un document mis en forme doit pouvoir être publié directement en texte brut sans donner l’impression d’être parsemé d’instructions de mise en forme.[3][4] Gruber a cité parmi ses influences plusieurs filtres antérieurs de conversion du texte en HTML, notamment Setext, atx, Textile, reStructuredText, Grutatext et EtText. Sa principale source d’inspiration était le courrier électronique en texte brut.[4] Gruber présentait HTML comme un format de publication et Markdown comme un format de rédaction dont la syntaxe couvre un petit sous-ensemble des balises HTML.[1][4] Comme le rapporte la RFC 7764, Gruber a conçu Markdown comme un format informel à la suite de difficultés liées au traitement strict du XML et du XHTML dans les flux de syndication. Il faisait référence à une expérience de pensée de Mark Pilgrim dans laquelle du XHTML invalide dans un billet de blog perturbait d’autres sites par le biais de rétroliens (trackbacks).[2] En rapprochant la loi de Postel de l’exigence d’erreur fatale de XML 1.0, le Markdown d’origine écarte la notion de syntaxe invalide et fonctionne sans organisme de normalisation chargé de le régir.[1][2]

## Syntaxe Markdown et HTML en ligne

Markdown utilise des signes de ponctuation imprimables choisis pour évoquer visuellement leur rôle dans la structure du document. La syntaxe d’origine se limite aux caractères imprimables de l’US-ASCII.[1][4] La syntaxe distingue les éléments de bloc (paragraphes, titres, blocs de citation, listes, blocs de code et séparateurs horizontaux ou ruptures thématiques) des éléments en ligne (liens, emphase, emphase forte, fragments de code, images, liens automatiques et échappements par barre oblique inverse).[4][6]

| Élément | Syntaxe Markdown d’origine | Ajouts ou précisions de CommonMark |
| --- | --- | --- |
| Paragraphes | Une ou plusieurs lignes consécutives séparées des autres paragraphes par des lignes vides. Les retours à la ligne insérés dans le texte sont pris en charge. | Même règle. Les lignes vides ne contiennent que des espaces ou des tabulations. |
| Sauts de ligne forcés | Deux espaces ou plus en fin de ligne, suivis d’un retour à la ligne. | Autorise aussi une barre oblique inverse en fin de ligne. |
| Titres | Style Setext (soulignement avec `=` pour H1 ou `-` pour H2) et style ATX (1 à 6 caractères `#` en début de ligne). | Normalise les règles relatives aux espaces blancs et à la priorité des blocs. |
| Blocs de citation | Préfixe `>` comme dans les courriels. Prend en charge les lignes de continuation sans préfixe, l’imbrication et les blocs intégrés. | Les blocs `>` séparés par une ligne vide restent des blocs de citation distincts. |
| Listes non ordonnées | `*`, `+` ou `-` suivi d’un espace blanc. | Un changement de caractère de puce ouvre une nouvelle liste. |
| Listes ordonnées | Nombres suivis de `.` (les nombres du texte source sont ignorés dans la sortie HTML). | Autorise les délimiteurs `.` et `)`, conserve le numéro de départ et ouvre une nouvelle liste lorsque le délimiteur change. |
| Blocs de code | Lignes indentées de quatre espaces ou d’une tabulation. | Ajoute les blocs de code délimités par des accents graves ou des tildes. |

Pour insérer du balisage que la syntaxe Markdown ne couvre pas, les auteurs peuvent écrire directement du HTML brut dans le document sans changer de délimiteurs.[4] Dans le Markdown d’origine, les éléments HTML de bloc (tels que `div`, `table`, `pre` et `p`) doivent être séparés du texte environnant par des lignes vides et ne doivent pas être indentés. La syntaxe Markdown qu’ils contiennent n’est pas interprétée.[4] Les éléments HTML en ligne (tels que `span`, `cite` et `del`) peuvent figurer dans des paragraphes, des éléments de liste ou des titres. La syntaxe Markdown qu’ils contiennent est interprétée.[4]

Markdown échappe également de façon automatique les signes inférieur à et les esperluettes.[4] Il conserve les esperluettes qui font partie d’une entité HTML existante, comme `&copy;`, et les chevrons qui délimitent une balise HTML. Dans les autres cas, les signes inférieur à et les esperluettes employés littéralement sont convertis en entités HTML.[4] Dans les fragments de code en ligne et les blocs de code Markdown, les chevrons et les esperluettes sont toujours échappés automatiquement.[4]

## Enregistrement du type de média de Markdown (RFC 7763 et RFC 7764)

Le contenu Markdown a reçu un type de média MIME officiel, `text/markdown`, lorsque l’Internet Engineering Task Force (IETF) a publié la RFC 7763 en mars 2016.[1] Rédigée par S. Leonard, de Penango, Inc., à titre informatif, la RFC 7763 définit `text/markdown` pour identifier les documents Markdown en cours de rédaction dans les systèmes compatibles avec MIME, en s’inspirant de `text/troff` (RFC 4263).[1] La RFC 7763 présente les éditeurs à écran partagé avec aperçu en temps réel comme un cas d’utilisation central. Elle évoque aussi l’interopérabilité entre les éditeurs de bureau (MarkdownPad, MultiMarkdown Composer), les outils dans le navigateur (Dillinger, Markable), les composants Web intégrés (Discourse, GitHub) et les éditeurs de texte généralistes (emacs, vi, Notepad).[1]

Selon la RFC 7763, le type de média `text/markdown` comporte un paramètre obligatoire et un paramètre facultatif.[1] Le paramètre `charset` est obligatoire en vertu de la section 4.2.1 de la RFC 6838 et n’a pas de valeur par défaut, car les règles d’origine de Markdown s’appliquent à des caractères et n’imposent aucun encodage précis.[1] Le paramètre facultatif `variant` contient un identifiant en US-ASCII insensible à la casse qui indique le dialecte Markdown prévu. Les destinataires peuvent utiliser ce dialecte ou ignorer l’indication. Les noms des variantes peuvent être inscrits dans le registre des variantes Markdown de l’IANA, établi par la section 6.1 de la RFC 7763.[1]

Publiée à titre informatif en même temps que la RFC 7763, en mars 2016, la RFC 7764 de S. Leonard décrit les principes de conception de Markdown, les stratégies de stockage local et les modèles d’enregistrement de variantes.[2] La RFC 7764 présente six stratégies pour conserver localement les métadonnées relatives au type de média et à ses paramètres : établir une correspondance avec les noms et les attributs de fichiers, stocker les en-têtes dans des fichiers voisins, ajouter des en-têtes MIME au contenu, créer des scripts de traitement par lots locaux, prétraiter le Markdown et s’appuyer sur le contexte. Elle décrit aussi des pratiques propres à Subversion et à Git.[2] Elle fournit également des modèles d’enregistrement pour huit syntaxes Markdown courantes : MultiMarkdown, GitHub-Flavored Markdown, Pandoc, Fountain (Fountain.io), CommonMark, `kramdown-rfc2629` (Markdown pour les RFC), `rfc7328` (Pandoc2rfc) et PHP Markdown Extra.[2]

La RFC 7763 indique que Markdown présente un risque de sécurité limité lorsqu’il est affiché uniquement en texte brut et que les éditeurs gèrent correctement les caractères de contrôle, notamment les caractères Unicode qui modifient le sens de lecture du texte.[1] La conversion de Markdown dans un format comme HTML entraîne les risques de sécurité propres au format cible, notamment l’exécution de scripts, les redirections, le téléchargement de contenus distants et la transmission de données permettant d’identifier des personnes. Le document peut aussi intégrer des fragments de balisage formel brut qui doivent être analysés et assainis.[1]

## CommonMark, spécification de Markdown

CommonMark est une spécification formelle et sans ambiguïté de la syntaxe Markdown, lancée en 2014 pour résoudre les divergences d’analyse syntaxique entre les implémentations.[5] La description d’origine de Gruber laissait plusieurs cas limites indéterminés, notamment l’indentation des sous-listes, les lignes vides avant les blocs de citation, les titres ou les blocs de code indentés, les règles des listes compactes et aérées, le mélange de marqueurs de liste et la priorité entre éléments de bloc et éléments en ligne.[5][6] Les développeurs des premières implémentations se référaient à `Markdown.pl`, qui contenait des bogues et n’avait plus été mis à jour depuis le 17 décembre 2004.[5] Au cours de la décennie suivante, des dizaines d’implémentations écrites dans différents langages de programmation ont divergé. Des documents identiques pouvaient donc s’afficher différemment sur des systèmes tels que les wikis GitHub et Pandoc sans produire d’erreurs de syntaxe.[5][6] Les tests effectués auparavant avec MDTest sont devenus obsolètes, tandis que BabelMark 2 et Babelmark 3 comparaient les résultats de plus de 20 implémentations.[5][7]

Le projet CommonMark a été lancé en 2014 par John MacFarlane (Pandoc), David Greenspan (Meteor), Vicent Marti (GitHub), Neil Williams (Reddit), Benjamin Dumke-von der Ehe (Stack Overflow / Stack Exchange) et Jeff Atwood (Discourse).[5][7] John MacFarlane a rédigé la spécification en s’appuyant sur son expérience de la maintenance de `pandoc`, `peg-markdown` et `lunamark`. Kārlis Gaņģis a contribué aux règles relatives à l’emphase, aux liens et aux images.[7] Au 23 novembre 2026, `commonmark.org` indique que la maintenance est assurée par John MacFarlane, Martin Woodward (GitHub) et Jeff Atwood.[5]

Le fichier `spec.txt` formule la spécification CommonMark sous la forme d’une description déclarative des éléments structurels, du point de vue de la personne qui rédige le document.[7] Toute suite de points de code Unicode constitue un document CommonMark valide. Pour des raisons de sécurité, `U+0000` est remplacé par le caractère de remplacement Unicode `U+FFFD`.[6] Lorsque les espaces blancs déterminent la structure des blocs, les tabulations avancent jusqu’au prochain taquet placé tous les quatre caractères, tandis que les tabulations internes sont conservées telles quelles.[6] CommonMark définit une analyse syntaxique en deux phases. La première détermine la structure des blocs, qu’il s’agisse de blocs terminaux comme les titres, les paragraphes, les ruptures thématiques, les blocs de code, les blocs HTML et les définitions de références de liens, ou de blocs conteneurs comme les blocs de citation et les listes. La seconde détermine la structure des éléments en ligne. Les marqueurs de structure des blocs priment toujours sur les marqueurs des éléments en ligne.[6]

Parmi les écarts documentés par rapport au Markdown d’origine, CommonMark autorise l’échappement de tous les signes de ponctuation ASCII par une barre oblique inverse, ajoute la barre oblique inverse en fin de ligne pour les sauts de ligne forcés et accepte les titres de liens entre apostrophes dans les liens en ligne et les liens par référence. Il révise également les règles des blocs HTML pour éviter de coûteux retours en arrière lors de l’analyse, conserve comme blocs de citation distincts les blocs `>` séparés par une ligne vide, ouvre une nouvelle liste lorsque le marqueur de puce ou le délimiteur d’une liste ordonnée change, conserve le numéro de départ des listes ordonnées et prend en charge les blocs de code délimités par des accents graves ou des tildes.[7] Le dépôt de la spécification (`github.com/commonmark/commonmark-spec`) intègre plus de 500 tests de conformité qui présentent côte à côte le Markdown et le HTML. Ces tests peuvent être exécutés avec `test/spec_tests.py` et sont exportés au format JSON par le paquet npm `commonmark-spec`. Le dépôt contient aussi des implémentations de référence sous licence BSD en C (`cmark`) et en JavaScript (`commonmark.js`).[7] Au 23 novembre 2026, `commonmark.org` cite Discourse, GitHub, GitLab, Reddit, Qt, Stack Overflow / Stack Exchange et Swift parmi les sites et projets qui ont adopté CommonMark.[5]

## GitHub Flavored Markdown (GFM)

GitHub Flavored Markdown (GFM) est le dialecte de Markdown pris en charge pour le contenu publié par les utilisateurs de GitHub.com et de GitHub Enterprise.[6] Au 23 novembre 2026, la version officielle de la spécification GFM est la version 0.29-gfm, datée du 6 avril 2019 et fondée sur la spécification CommonMark de John MacFarlane.[6] GFM est défini comme un sur-ensemble strict de CommonMark. Il conserve son modèle d’analyse en deux phases, par blocs puis par éléments en ligne, et définit des extensions pour les contenus publiés par les utilisateurs de GitHub.[6]

La spécification GFM définit cinq extensions de CommonMark.[6]

- Tableaux (section 4.10) : ajout d’une syntaxe de tableau structuré sous forme de bloc terminal
- Éléments de listes de tâches (section 5.3) : extension des éléments de liste conteneurs pour permettre l’ajout de cases à cocher
- Texte barré (section 6.5) : ajout d’une mise en forme en ligne pour le texte supprimé
- Extension des liens automatiques (section 6.9) : reconnaissance de liens automatiques supplémentaires par rapport à CommonMark
- HTML brut interdit (section 6.11) : filtrage de certaines balises HTML brutes lors du rendu

Après la conversion du contenu GFM en HTML, GitHub.com et GitHub Enterprise appliquent un traitement et un assainissement supplémentaires pour assurer la sécurité et la cohérence de l’affichage sur la plateforme.[6] GitHub-Flavored Markdown figure également parmi les huit modèles d’enregistrement de variantes documentés dans la RFC 7764.[2]

## Utilisation de Markdown dans l’édition et dans llms.txt

Markdown est utilisé sur des plateformes Web majeures, notamment Reddit, Stack Overflow, GitHub, GitLab et Discourse. Hors du Web, il sert aussi à rédiger des livres, des articles, des diaporamas, des lettres, des notes de cours, des textes universitaires, des scénarios (via Fountain), des formules mathématiques ainsi que des Internet-Drafts ou des RFC de l’IETF (`kramdown-rfc2629` et `rfc7328`).[1][2][5][6]

Dans les processus de documentation pour le Web et l’IA, Markdown est le format retenu par la proposition [llms.txt](https://mimirwiki.com/fr/wiki/llms-txt), publiée par Jeremy Howard le 3 septembre 2024 et mise à jour en version 2 le 10 août 2026.[8] Les pages HTML ordinaires entourent les informations essentielles d’éléments de navigation, de publicité et de code JavaScript. La proposition `llms.txt` prévoit donc de placer un guide au format Markdown à l’adresse `/llms.txt` ou dans un sous-chemin comme `/docs/llms.txt` pour fournir aux grands modèles de langage (LLM) et aux agents d’IA un contexte concis et une sélection de liens.[8] Un fichier `llms.txt` suit un ordre fixe : une marque d’ordre des octets facultative, un titre H1 obligatoire indiquant le nom du site ou du projet, un résumé facultatif en bloc de citation, des sections de contenu facultatives et des sections H2 contenant des listes de liens Markdown. Cette structure permet de traiter le fichier avec des modèles de langage, des analyseurs syntaxiques classiques ou des expressions régulières.[8]

La proposition `llms.txt` recommande aussi de servir des versions Markdown épurées des pages à la même URL en ajoutant `.md` (`page.html.md`) ou en remplaçant l’extension (`page.md`). Pour les URL de répertoires, elle préconise `index.html.md` ou `index.md`.[8] Pour faciliter la découverte automatique, la version 2 de `llms.txt` recommande d’utiliser des éléments HTML `link` ou des en-têtes de réponse HTTP `Link` avec `rel="alternate"` et `type="text/markdown"` (le type de média de la RFC 7763) pour les versions Markdown des pages et `rel="describedby"` pour le fichier `llms.txt` qui les décrit.[1][8] D’après le texte de la version 2 de `llms.txt` en août 2026, des milliers de sites publient des fichiers `llms.txt`, et des plateformes de documentation comme Mintlify et GitBook les génèrent automatiquement. Les projets de documentation logicielle utilisant `nbdev` produisent par défaut des versions `.md` de leurs pages, notamment les documentations d’Answer.AI, de fast.ai et de FastHTML. Lighthouse, l’outil d’audit de Chrome, inclut `llms.txt` dans ses audits de navigation par des agents. Des fournisseurs d’IA, dont [OpenAI](https://mimirwiki.com/fr/wiki/openai), [Anthropic](https://mimirwiki.com/fr/wiki/anthropic) et [Google Gemini](https://mimirwiki.com/fr/wiki/google-gemini), publient des fichiers `llms.txt` pour leur documentation destinée aux développeurs, aux côtés de conventions Web existantes comme [robots.txt](https://mimirwiki.com/fr/wiki/robots-txt) et les [plans de site](https://mimirwiki.com/fr/wiki/sitemaps).[8]

## Questions fréquentes

### Qu’est-ce que Markdown ?

Markdown est un langage de balisage léger et une syntaxe de mise en forme conçue pour rester lisible en texte brut tout en permettant la conversion vers des langages de balisage formels comme HTML. Sa syntaxe utilise des signes de ponctuation principalement inspirés des conventions du courrier électronique en texte brut et permet d’insérer du HTML brut en ligne. [1][3][4]

### Qui a créé Markdown et quand a-t-il été publié ?

John Gruber a développé Markdown en 2004 avec d’importantes contributions d’Aaron Swartz. Le 17 décembre 2004, Gruber a publié Markdown 1.0.1, la dernière mise à jour du convertisseur Perl d’origine Markdown.pl, sous une licence libre de type BSD. [2][3][5]

### Quel est le type de média MIME officiel de Markdown ?

Le type de média MIME officiel de Markdown est text/markdown. L’IETF l’a enregistré en mars 2016 dans la RFC 7763, publiée à titre informatif. Le paramètre charset est obligatoire et sans valeur par défaut. Un paramètre variant facultatif, en US-ASCII et insensible à la casse, est également accepté. La RFC 7764 fournit des recommandations complémentaires. [1][2]

### Quel est le lien entre CommonMark et le Markdown d’origine ?

CommonMark est une spécification sans ambiguïté de la syntaxe Markdown, lancée en 2014 pour résoudre les ambiguïtés d’analyse et les divergences entre implémentations apparues après la description d’origine de John Gruber et la publication de Markdown.pl. Elle conserve les éléments essentiels de Markdown et ajoute notamment les blocs de code délimités, la possibilité de forcer un saut de ligne par une barre oblique inverse en fin de ligne et plus de 500 exemples de tests de conformité. [5][7]

### Quelles extensions GitHub Flavored Markdown ajoute-t-il à CommonMark ?

GitHub Flavored Markdown (GFM), défini dans la version 0.29-gfm du 6 avril 2019 comme un sur-ensemble strict de CommonMark, ajoute cinq extensions : les tableaux, les éléments de listes de tâches, le texte barré, les liens automatiques étendus et le filtrage des balises HTML brutes interdites. GitHub.com et GitHub Enterprise effectuent aussi un traitement et un assainissement après la conversion de GFM en HTML. [6]

### Comment la proposition llms.txt utilise-t-elle Markdown pour les agents d’IA ?

La proposition llms.txt prévoit de placer un fichier Markdown à l’adresse /llms.txt ou dans un sous-chemin comme /docs/llms.txt. Ses sections suivent un ordre fixe pour permettre aux modèles de langage et aux agents d’IA de lire une présentation du site et de suivre les liens vers une documentation détaillée. La proposition prévoit également des versions Markdown épurées des pages, accessibles à des URL en .md et signalées par des liens comportant rel="alternate" et type="text/markdown". [8]

## Phrases citables

- John Gruber a développé Markdown en 2004 avec d’importantes contributions d’Aaron Swartz. [2][5]
- John Gruber a publié Markdown 1.0.1, un script Perl de 18 Ko, le 17 décembre 2004 sous une licence libre de type BSD. [3]
- Le Markdown d’origine prend en charge le HTML brut en ligne, échappe automatiquement les signes inférieur à et les esperluettes employés littéralement tout en préservant les entités HTML, et puise principalement son inspiration syntaxique dans le courrier électronique en texte brut. [4]
- La RFC 7763, publiée par l’Internet Engineering Task Force en mars 2016, enregistre le type de média text/markdown avec un paramètre charset obligatoire et un paramètre variant facultatif. [1]
- La RFC 7764, publiée en mars 2016 à titre informatif en complément de la RFC 7763, fournit des modèles d’enregistrement pour huit variantes de Markdown, dont MultiMarkdown, GitHub-Flavored Markdown, Pandoc et CommonMark. [2]
- Le projet de spécification CommonMark a été lancé en 2014. La spécification intègre plus de 500 exemples de tests de conformité et s’accompagne d’implémentations de référence sous licence BSD en C (cmark) et en JavaScript (commonmark.js). [5][7]
- La version 0.29-gfm de GitHub Flavored Markdown (GFM), datée du 6 avril 2019, est un sur-ensemble strict de CommonMark qui définit cinq extensions : les tableaux, les éléments de listes de tâches, le texte barré, les liens automatiques étendus et le filtrage des balises HTML brutes interdites. [6]
- La proposition llms.txt, publiée par Jeremy Howard le 3 septembre 2024 et mise à jour en version 2 le 10 août 2026, prévoit pour les modèles de langage et les agents d’IA des fichiers Markdown à l’adresse /llms.txt ainsi que des versions .md des pages, dont la découverte s’appuie sur des relations de lien indiquant type="text/markdown". [8]

## Chronologie

- 2004: John Gruber développe Markdown avec d’importantes contributions d’Aaron Swartz et publie une syntaxe de mise en forme en texte brut ainsi que le convertisseur Perl Markdown.pl. [2][3][5]
- 2004-12-17: John Gruber publie Markdown 1.0.1, la dernière mise à jour du script d’origine Markdown.pl. [3][5]
- 2014: John MacFarlane, David Greenspan, Vicent Marti, Neil Williams, Benjamin Dumke-von der Ehe et Jeff Atwood lancent le projet de spécification CommonMark. [5][7]
- 2016-03: L’IETF publie à titre informatif la RFC 7763, qui enregistre le type de média text/markdown, ainsi que les recommandations complémentaires de la RFC 7764. [1][2]
- 2019-04-06: GitHub publie la version 0.29-gfm de la spécification GitHub Flavored Markdown, fondée sur CommonMark. [6]
- 2024-09-03: Jeremy Howard publie la proposition llms.txt, qui utilise des fichiers Markdown pour guider les modèles de langage et les agents d’IA dans les sites Web. [8]
- 2026-08-10: La version 2 de la proposition llms.txt est mise à jour sur llmstxt.org. Elle décrit les fichiers de présentation en Markdown, les versions .md des pages et leur découverte au moyen de relations de lien indiquant type="text/markdown". [8]

## Sources

1. RFC 7763: The text/markdown Media Type. Internet Engineering Task Force (IETF). publié 2016-03. https://www.rfc-editor.org/rfc/rfc7763.txt (consulté 2026-11-23; tier 1: government or public registry)
2. RFC 7764: Guidance on Markdown: Design Philosophies, Stability Strategies, and Select Registrations. Internet Engineering Task Force (IETF). publié 2016-03. https://www.rfc-editor.org/rfc/rfc7764.txt (consulté 2026-11-23; tier 1: government or public registry)
3. Daring Fireball: Markdown. Daring Fireball. https://daringfireball.net/projects/markdown/ (consulté 2026-11-23; tier 3: official site)
4. Daring Fireball: Markdown Syntax Documentation. Daring Fireball. https://daringfireball.net/projects/markdown/syntax (consulté 2026-11-23; tier 3: official site)
5. CommonMark. CommonMark. https://commonmark.org/ (consulté 2026-11-23; tier 3: official site)
6. GitHub Flavored Markdown Spec. GitHub. publié 2019-04-06. https://github.github.com/gfm/ (consulté 2026-11-23; tier 3: official site)
7. GitHub - commonmark/commonmark-spec: CommonMark spec, with reference implementations in C and JavaScript · GitHub. CommonMark (GitHub). https://github.com/commonmark/commonmark-spec (consulté 2026-11-23; tier 3: official site)
8. The /llms.txt file, v2 – llms-txt. llmstxt.org. publié 2024-09-03. https://llmstxt.org/ (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Markdown." Version 669880a1, 2026-11-23. https://mimirwiki.com/fr/wiki/markdown

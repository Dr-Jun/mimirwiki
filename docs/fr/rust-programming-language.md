---
title: "Rust (langage de programmation)"
subtitle: "Langage de programmation système multi-paradigme qui garantit, à la compilation, la sécurité mémoire et la sécurité des threads, sans ramasse-miettes"
canonical_url: https://mimirwiki.com/fr/wiki/rust-programming-language
language: fr
page_class: entity
revision_sha256: f104811f015a27f7ce9f1574931975f369da447c3af83f432f7b7803ca58c324
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/rust-programming-language.md
  txt: https://mimirwiki.com/fr/wiki/rust-programming-language.txt
  json: https://mimirwiki.com/fr/wiki/rust-programming-language.json
  jsonld: https://mimirwiki.com/fr/wiki/rust-programming-language.jsonld
translations:
  en: https://mimirwiki.com/wiki/rust-programming-language
  ko: https://mimirwiki.com/ko/wiki/rust-programming-language
  ja: https://mimirwiki.com/ja/wiki/rust-programming-language
  zh: https://mimirwiki.com/zh/wiki/rust-programming-language
  es: https://mimirwiki.com/es/wiki/rust-programming-language
  de: https://mimirwiki.com/de/wiki/rust-programming-language
  pt: https://mimirwiki.com/pt/wiki/rust-programming-language
  ru: https://mimirwiki.com/ru/wiki/rust-programming-language
  it: https://mimirwiki.com/it/wiki/rust-programming-language
  hi: https://mimirwiki.com/hi/wiki/rust-programming-language
  ar: https://mimirwiki.com/ar/wiki/rust-programming-language
---

# Rust (langage de programmation)

> Le 12 novembre 2026, l'équipe de publication de Rust a livré la version stable jalon Rust 1.100.0, dans le cadre de son cycle de publication de six semaines. Après 10 ans et cinq tentatives de stabilisation antérieures, Rust 1.100.0 a stabilisé le type never (!) dans toutes les positions de type. Core::convert::Infallible devient un alias de type pour !, et le repli du type never vers ! s'applique à toutes les éditions. Cette version stabilise aussi le trait Allocator du noyau (std::alloc::Allocator pour Box et Vec), core::mem::DropGuard, core::mem::conjure_zst, la vérification unused_dependencies de [lints.cargo] dans Cargo, une nouvelle disposition intermédiaire du répertoire de build, et les délais de refroidissement des dépendances Cargo (global-min-publish-age).

Rust est un langage de programmation système compilé, généraliste et multi-paradigme, conçu à l'origine par Graydon Hoare chez Mozilla Research en 2006. Sa version 1.0 est sortie en mai 2015, et il est géré depuis février 2021 par la Rust Foundation, une fondation à but non lucratif. Grâce à un système de types fondé sur la propriété, l'emprunt et les durées de vie, vérifié à la compilation, sans ramasse-miettes ni environnement d'exécution obligatoire, Rust empêche les bogues de sécurité mémoire (comme les déréférencements de pointeurs nuls ou pendants et les dépassements de tampon) ainsi que les courses de données dans le code concurrent.

**Aussi connu sous le nom de:** Rust, rust-lang, rustc, Cargo, Rust 1.100.0

## Faits clés

- **Organisation gestionnaire:** La Rust Foundation (organisation 501(c)(6) à but non lucratif ; présidente du conseil Nell Shamrell-Harrington) (au 2026-11-23) [2]
- **Dernière version stable:** Rust 1.100.0 (publiée le 12 novembre 2026) (au 2026-11-12) [4]
- **Éditions du langage:** Rust 2015, Rust 2018, Rust 2021 et Rust 2024 [3]
- **Fonctionnalités phares de la 1.100.0:** Stabilisation du type never (!), de l'API std::alloc::Allocator, de DropGuard et de min-publish-age pour Cargo (au 2026-11-12) [4]

## Informations de base

- **Concepteur original:** Graydon Hoare (initialement parrainé par Mozilla Research) [1]
- **Gestionnaire:** La Rust Foundation et les équipes du projet Rust [2]
- **Première version stable (1.0.0):** 15 mai 2015 [3]
- **Version stable actuelle:** 1.100.0 (12 novembre 2026) [4]
- **Cadence de publication:** Modèle de train de six semaines (Nightly -> Beta -> Stable) [4]
- **Gestionnaire de paquets et registre:** Cargo / crates.io (installateur de la chaîne d'outils : rustup) [1]
- **Système de types:** Statique, fort, propriété affine et emprunt, types algébriques, traits [1]
- **Licences:** Double licence Apache License 2.0 et licence MIT [1]

## Vue d'ensemble, modèle de propriété et écosystème d'outils

Rust est un langage à typage statique conçu autour du principe de **« stabilité sans stagnation »**, qui permet aux développeurs d'écrire des logiciels bas niveau, bare-metal et à forte concurrence, avec des garanties de sécurité mémoire à la compilation [1][3]. Contrairement aux langages managés qui reposent sur un ramasse-miettes à traçage (comme Java ou Go), ou aux langages système traditionnels qui délèguent entièrement la gestion de la mémoire au programmeur (comme C et C++), Rust impose une gestion déterministe des ressources (RAII) grâce à son **système de propriété et son vérificateur d'emprunts** [1][4] : - Chaque valeur en Rust a une seule variable propriétaire, et la valeur est automatiquement libérée via son implémentation `Drop` lorsque son propriétaire sort de sa portée [4]. - Les références suivent une règle stricte d'alias ou de mutabilité exclusive : à tout instant de l'exécution, le code peut détenir soit un nombre quelconque de références immuables (`&T`), soit exactement une référence mutable (`&mut T`). Les durées de vie garantissent statiquement qu'une référence ne survit jamais à la donnée référencée [1]. - Les opérations bas niveau que le compilateur ne peut pas vérifier statiquement, comme le déréférencement de pointeurs bruts, les appels FFI ou la création de jetons marqueurs de taille nulle via `std::mem::conjure_zst`, doivent être explicitement encapsulées dans des blocs `unsafe` [4].

Rust est livré avec une chaîne d'outils officielle intégrée, gérée par **`rustup`**. Elle comprend le compilateur basé sur LLVM (**`rustc`**), le système de build et gestionnaire de paquets (**`Cargo`**), le registre public de paquets (**`crates.io`**), le générateur de documentation (**`rustdoc`**), le linter (**`Clippy`**) et le formateur de code (**`rustfmt`**) [1][4].

## Cycle de publication de six semaines et système d'éditions

Depuis la sortie de **Rust 1.0.0** en mai 2015, le projet Rust fonctionne selon un modèle de publication rapide en **train de six semaines**, sur trois canaux : **Nightly** (compilé chaque jour à partir de la branche `main`, avec des options expérimentales `-Z`), **Beta** (branché toutes les six semaines pour les tests de non-régression, précédé d'une « semaine sans casse d'outils ») et **Stable** [3][4][5].

Pour faire évoluer la syntaxe et les idiomes, par exemple en introduisant de nouveaux mots-clés réservés comme `async` et `await` ou en modifiant les règles de repli de l'inférence de types, sans casser les bases de code existantes, Rust utilise des **éditions** optionnelles (`edition = "2015"`, `"2018"`, `"2021"` et `"2024"` dans `Cargo.toml`) [3][4]. Les éditions ne fragmentent pas l'écosystème : toutes se compilent vers les mêmes représentations intermédiaires internes du compilateur (HIR/MIR). Un crate compilé avec Rust 2015 peut donc se lier et interagir sans heurt avec des dépendances compilées avec Rust 2024 [3]. La migration automatisée d'une édition à l'autre est assurée par `cargo fix --edition` [3].

## Version jalon Rust 1.100.0 (12 novembre 2026)

Le **12 novembre 2026**, l'équipe de publication de Rust a publié **Rust 1.100.0** (branchée depuis master le 25 septembre 2026). Cette version apporte plusieurs fonctionnalités très attendues concernant le langage, la bibliothèque standard et la sécurité de la chaîne d'approvisionnement de Cargo [4][5][6] :

| Fonctionnalité / Composant | Résumé de la stabilisation dans Rust 1.100.0 |
| --- | --- |
| **Le type never (`!`)** | Stabilisé après 10 ans et 5 tentatives antérieures. `!` est le type canonique inhabité pour les calculs divergents (`return`, `break`, `panic!`, `std::process::exit`), avec une coercition automatique de never vers tout type. `!` peut désormais être nommé dans des positions de type arbitraires (par ex. `Result<T, !>`). `core::convert::Infallible` devient un alias de type pour `!`, et le repli du type never vers `!` est unifié dans toutes les éditions (2015, 2018, 2021 et 2024) [4][5][7]. |
| **API d'allocateur personnalisé (`std::alloc::Allocator`)** | Stabilise le trait `Allocator` du noyau, ainsi que `Global`, `System` et les constructeurs et accesseurs d'allocateur personnalisé pour `Box` (`Box::new_in`, `Box::from_raw_in`, `Box::allocator`) et `Vec` (`Vec::new_in`, `Vec::with_capacity_in`, `Vec::from_raw_parts_in`). Elle pose ainsi les bases de l'objectif Allocators 1.0 [4][5]. |
| **`core::mem::DropGuard`** | Nouvel assistant RAII qui encapsule une valeur et une fermeture (`DropGuard::new(val, | v | ...)`). Il implémente `Deref`/`DerefMut` et exécute la fermeture de nettoyage à chaque sortie de portée, sauf désarmement explicite via `DropGuard::dismiss(guard)` pour les schémas de retour arrière transactionnels [4][5]. |
| **`core::mem::conjure_zst`** | `unsafe fn conjure_zst<T>() -> T` dédiée, qui permet de matérialiser en toute sécurité des types de taille nulle (ZST) inhabités, sans recourir à `transmute(())` ou à des schémas `MaybeUninit` ad hoc [4][5]. |
| **Délais de refroidissement des dépendances Cargo (`min-publish-age`)** | Stabilise la protection de la chaîne d'approvisionnement définie par la RFC 3923. Définir `global-min-publish-age = "3 days"` sous `[registry]` dans `.cargo/config.toml` demande à `cargo update` d'ignorer les versions nouvellement publiées sur `crates.io` jusqu'à la fin de la fenêtre de refroidissement (contournable via `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`) [4][5][6]. |
| **Lints Cargo et disposition de `build-dir`** | Introduit la table `[lints.cargo]` dans `Cargo.toml`, avec `cargo::unused_dependencies` en avertissement par défaut. Réorganise aussi le répertoire intermédiaire `build-dir` autour des hachages des étapes de build, afin d'éviter les collisions de cache entre `--features` et les worktrees Git [4][5][6]. |
| **Mises à jour de plateforme et de bibliothèque standard** | Promeut `wasm32-wasip3` au rang Tier 2 (avec WASI SDK 34) et met à jour la bibliothèque standard vers **Unicode 18.0.0**. Stabilise `-Cprofile-sample-use` et `extern "custom"`, et ajoute `str::trim_prefix`, `str::trim_suffix`, `bool::toggle`, `Vec::from_fn`, ainsi que `Box::map`, `Rc::map` et `Arc::map` [4][5]. |

## Gouvernance et Rust Foundation

L'évolution technique du langage, du compilateur et de la bibliothèque standard est régie par les **équipes du projet Rust**, via le processus public des **Request for Comments (RFC)**. La gestion juridique, financière, des marques et de l'infrastructure relève de **la Rust Foundation**, une organisation indépendante à but non lucratif créée en 2021 [2].

Le conseil d'administration de la Rust Foundation partage une représentation de vote égale entre les **directeurs de projet**, élus au sein du projet Rust, et les **directeurs membres**, qui représentent les sponsors d'entreprise de niveau Platinum et Silver [2]. À la fin de 2026, les sièges d'entreprise sont occupés par **Nell Shamrell-Harrington** (présidente du conseil, représentant Microsoft), **Jeffrey Vander Stoep** (Google / Android Security), **Andrew Wafaa** (Arm), **Predrag Gruevski** (OpenAI), **Jared Roesch** (NVIDIA), **Jess Wass** (Meta), **Jacob Creech** (Solana Foundation) et **Alexandru Radovici** (représentant des membres Silver) [2]. Dans le cadre de son **plan stratégique 2026-2028**, la Fondation exploite le Rust Innovation Lab, l'initiative de sécurité (renforcement de la chaîne d'approvisionnement de `crates.io` et analyse automatisée des logiciels malveillants), l'initiative d'interopérabilité C++/Python et des programmes de formation de confiance [2][4].

## Questions fréquentes

### Quelle est la dernière version du langage de programmation Rust en novembre 2026 ?

La dernière version stable est Rust 1.100.0, publiée le 12 novembre 2026. Elle stabilise le type never (!), le trait std::alloc::Allocator du noyau pour Box et Vec, core::mem::DropGuard, core::mem::conjure_zst, la vérification des dépendances inutilisées dans Cargo et les délais de refroidissement des dépendances Cargo (min-publish-age). [1][4][5]

### Qu'est-ce que le type never (!) stabilisé dans Rust 1.100.0 ?

Le type never, écrit « ! », est le type canonique inhabité de Rust. Il représente les calculs qui ne retournent jamais de valeur, comme return, break, panic! ou std::process::exit. Après 10 ans de développement, Rust 1.100.0 permet de nommer « ! » dans n'importe quel argument de type (par exemple Result<T, !>), fait de core::convert::Infallible un alias de type pour « ! » et unifie le repli du type never vers « ! » dans toutes les éditions de Rust. [4][5][7]

### Comment les délais de refroidissement des dépendances Cargo (min-publish-age) améliorent-ils la sécurité de la chaîne d'approvisionnement dans Rust 1.100.0 ?

Stabilisés dans Rust 1.100.0 (RFC 3923), ces délais permettent de configurer 'global-min-publish-age' (par exemple « 3 days ») dans .cargo/config.toml. Le résolveur de dépendances de Cargo ignore alors les versions nouvellement publiées sur crates.io tant qu'elles n'ont pas été publiques pendant cette durée, ce qui laisse aux outils de sécurité et à la communauté le temps de détecter et de retirer les versions malveillantes. [4][5][6]

### Comment Rust assure-t-il la sécurité mémoire sans ramasse-miettes ?

Rust applique un modèle de propriété et d'emprunt à la compilation : chaque valeur a un seul propriétaire et est automatiquement libérée lorsque celui-ci sort de sa portée. Les références doivent respecter la règle suivante : soit plusieurs emprunts immuables (&T), soit un seul emprunt mutable (&mut T), avec des durées de vie vérifiées statiquement. [1][4]

### Que sont les éditions de Rust, et brisent-elles la compatibilité entre crates ?

Les éditions de Rust (2015, 2018, 2021 et 2024) sont des configurations optionnelles par crate, définies dans Cargo.toml. Elles permettent d'introduire de nouveaux mots-clés ou des changements de syntaxe sans casser le code existant. Elles ne fragmentent pas l'écosystème, car toutes les éditions se compilent vers la même représentation interne du compilateur et interagissent sans heurt au sein d'un même build. [3]

## Phrases citables

- Rust 1.100.0 a été publiée le 12 novembre 2026. Elle stabilise le type never (!) dans toutes les positions de type, après 10 ans et cinq tentatives de stabilisation antérieures. [4][5][7]
- Dans Rust 1.100.0, core::convert::Infallible devient un alias de type pour le type never (!). Le repli du type never passe de () à ! dans les éditions 2015, 2018 et 2021, pour correspondre à l'édition 2024. [4][5]
- Rust 1.100.0 stabilise std::alloc::Allocator pour Box et Vec, core::mem::DropGuard, core::mem::conjure_zst, la prise en charge d'Unicode 18.0.0 et la promotion de wasm32-wasip3 au rang Tier 2. [4][5]
- Cargo 1.100 introduit la vérification unused_dependencies de [lints.cargo], une nouvelle disposition du répertoire build-dir organisée par hachage, et les délais de refroidissement des dépendances min-publish-age (RFC 3923). [4][5][6]
- Le conseil d'administration de la Rust Foundation est présidé par Nell Shamrell-Harrington (Microsoft). Il comprend des directeurs membres de Google, Arm, OpenAI, NVIDIA, Meta et de la Solana Foundation, aux côtés des directeurs du projet Rust. [2]

## Chronologie

- 2015-05-15: Sortie de Rust 1.0.0, qui établit la garantie de compatibilité ascendante « stabilité sans stagnation » et le train de publication de six semaines. [3]
- 2018-12: Lancement de l'édition Rust 2018, qui introduit dans Cargo le mécanisme optionnel de migration entre éditions. [3]
- 2021-02: Création de la Rust Foundation, gestionnaire indépendant à but non lucratif du langage Rust et de son écosystème. [2]
- 2026-09-25: Rust 1.100.0 est branchée depuis master vers le canal de test Beta. [5]
- 2026-11-12: Sortie de Rust 1.100.0 sur le canal Stable, avec la stabilisation du type never (!), de std::alloc::Allocator, de core::mem::DropGuard et des délais de refroidissement min-publish-age de Cargo. [4][5][6]

## Sources

1. Rust Programming Language Official Website (Version 1.100.0). The Rust Project. https://rust-lang.org/ (consulté 2026-11-23; tier 3: official site)
2. About The Rust Foundation: Mission, 2026-2028 Strategy, and Board of Directors. The Rust Foundation. https://rustfoundation.org/about/ (consulté 2026-11-23; tier 3: official site)
3. What are Editions? - The Rust Edition Guide. The Rust Project. https://doc.rust-lang.org/edition-guide/editions/index.html (consulté 2026-11-23; tier 3: official site)
4. Announcing Rust 1.100.0. The Rust Release Team / Rust Blog. publié 2026-11-12. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ (consulté 2026-11-23; tier 3: official site)
5. Rust 1.100.0 Release Notes (rust-lang/rust). GitHub / The Rust Project. publié 2026-11-12. https://github.com/rust-lang/rust/releases/tag/1.100.0 (consulté 2026-11-23; tier 3: official site)
6. Cargo 1.100 Changelog (2026-11-12) - The Cargo Book. The Rust Project. publié 2026-11-12. https://doc.rust-lang.org/cargo/CHANGELOG.html (consulté 2026-11-23; tier 3: official site)
7. Rust 1.100 Released With The 'Never' Type Finally Stable. Phoronix. publié 2026-11-12. https://www.phoronix.com/news/Rust-1.100-Released (consulté 2026-11-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Rust (langage de programmation)." Version f104811f, 2026-11-24. https://mimirwiki.com/fr/wiki/rust-programming-language

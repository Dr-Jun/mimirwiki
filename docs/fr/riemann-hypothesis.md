---
title: "Hypothèse de Riemann"
subtitle: "Conjecture de 1859 sur les zéros non triviaux de la fonction zêta de Riemann, formellement démontrée et vérifiée dans Lean 4 en novembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/riemann-hypothesis
language: fr
page_class: concept
revision_sha256: d3095068d082d2b3bbc1e2cf5c0f0f1622152035d852596cc4de0fc8f134f63b
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/fr/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/fr/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/fr/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/fr/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

# Hypothèse de Riemann

> Le 20 novembre 2026, Levent Alpoge, mathématicien chez Anthropic, a publié une preuve formelle complète de l’hypothèse de Riemann et de sa généralisation (GRH) aux fonctions L de Dirichlet. Cette bibliothèque de 17 millions de lignes (175 187 modules sous Lean et Mathlib v4.33.1) a été élaborée en six semaines avec l’IA Claude à l’aide de relèvements thêta itérés entre groupes unitaires définis, sur une longueur proportionnelle à √X. Les 21 et 22 novembre, Lean FRO, la Mathlib Initiative et Andrew Sutherland (MIT) ont certifié que la bibliothèque compile sans erreur, n’utilise que les trois axiomes standard de Lean, démontre l’énoncé exact `RiemannHypothesis` de Mathlib et passe les vérifications indépendantes de nanoda, con-leche, con-ron et lean4lean. Des lacunes ont été relevées en huit heures dans une prépublication distincte d’Alessandro Masullo, rédigée sans IA.

L’hypothèse de Riemann (RH), formulée par le mathématicien allemand Bernhard Riemann dans son article de novembre 1859 « Sur le nombre de nombres premiers inférieurs à une grandeur donnée », est une conjecture fondamentale de la théorie analytique des nombres. Elle affirme que tout zéro non trivial de la fonction zêta de Riemann ζ(s) se trouve sur la droite critique de partie réelle Re(s) = 1/2. Inscrite en 1900 dans le huitième problème de Hilbert et retenue en mai 2000 parmi les sept problèmes du prix du millénaire du Clay Mathematics Institute, dotés chacun d’un million de dollars, elle régit le terme d’erreur du théorème des nombres premiers et la répartition des nombres premiers.

**Aussi connu sous le nom de:** RH, Hypothèse de Riemann généralisée, GRH, Huitième problème de Hilbert, Conjecture sur la fonction zêta de Riemann

## Faits clés

- **Auteur de la conjecture:** Bernhard Riemann (1859) [1]
- **Énoncé mathématique:** Tout zéro non trivial de ζ(s), et de L(χ, s) pour les fonctions L de Dirichlet dans le cas de la GRH, a pour partie réelle Re(s) = 1/2 [1]
- **Preuve formelle du 20 novembre 2026:** Levent Alpoge (Anthropic) avec l’IA Claude, 17 millions de lignes de code Lean 4 réparties en 175 187 modules (au 2026-11-20) [3]
- **Vérification par des noyaux indépendants:** Certifiée les 21 et 22 novembre 2026 par Lean FRO, la Mathlib Initiative et Andrew Sutherland (MIT) (au 2026-11-22) [4]

## Informations de base

- **Domaine:** Théorie analytique des nombres / formes automorphes [1]
- **Auteur de la conjecture:** Georg Friedrich Bernhard Riemann (1826-1866), en 1859 [1]
- **Problèmes et prix:** Huitième problème de Hilbert (1900) et problème du prix du millénaire du Clay Mathematics Institute (1 000 000 de dollars, annoncé le 24 mai 2000) [2]
- **Auteur de la preuve formelle:** Levent Alpoge (en collaboration avec l’IA Claude d’Anthropic, annonce le 20 novembre 2026) [3]
- **Environnement de vérification formelle:** Lean v4.33.1 / Mathlib v4.33.1 (plus de 17 000 000 de lignes, 175 187 modules, export brut de la preuve de 61,57 Go) [5]
- **Théorèmes vérifiés dans Main.lean:** riemannHypothesis, riemannZeta_eq_zero_re et trois théorèmes sur la GRH pour les fonctions L de Dirichlet, ainsi que les inégalités de Robin et de Lagarias [5]
- **Vérificateurs de preuve indépendants:** Noyau de Lean (leanchecker), nanoda (Rust), con-leche, con-ron (Rust), lean4lean [4]

## Formulation mathématique et répartition des nombres premiers

Pour les nombres complexes $s = \sigma + it$ de partie réelle $\text{Re}(s) = \sigma > 1$, la **fonction zêta de Riemann** $\zeta(s)$ est définie par la série de Dirichlet convergente et par le produit eulérien sur tous les nombres premiers $p$ [1] : $$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p \text{ premier}} \frac{1}{1 - p^{-s}}$$ Dans son article de 1859 présenté à l’Académie des sciences de Berlin, **Georg Friedrich Bernhard Riemann** (1826-1866) a étendu $\zeta(s)$ par prolongement analytique en une fonction méromorphe sur tout le plan complexe $\mathbb{C}$, admettant un unique pôle simple en $s = 1$ et satisfaisant une équation fonctionnelle symétrique qui relie $\zeta(s)$ et $\zeta(1-s)$ [1].

En raison des facteurs gamma de l’équation fonctionnelle, $\zeta(s)$ s’annule aux entiers pairs négatifs $s = -2, -4, -6, \dots$, appelés **zéros triviaux** [1][5]. Tous les autres zéros, appelés **zéros non triviaux**, se trouvent dans la bande critique $0 < \text{Re}(s) < 1$ [1][5]. L’**hypothèse de Riemann (RH)** affirme que tout zéro non trivial de $\zeta(s)$ se trouve sur la **droite critique** verticale $\text{Re}(s) = 1/2$ [1]. De façon équivalente, en notant $\pi(x)$ la fonction de comptage des nombres premiers et $\text{Li}(x)$ le logarithme intégral, l’hypothèse de Riemann donne la borne d’erreur optimale à l’échelle de la racine carrée $\pi(x) = \text{Li}(x) + O(\sqrt{x} \log x)$ [1][3].

David Hilbert a inscrit l’hypothèse de Riemann au huitième rang de ses 23 problèmes lors du Congrès international des mathématiciens à Paris, le 9 août 1900. Le **24 mai 2000**, le **Clay Mathematics Institute (CMI)** en a fait l’un des sept **problèmes du prix du millénaire**, en réservant un million de dollars à une démonstration vérifiée [1][2]. Avant novembre 2026, des calculs numériques avaient vérifié que les $10^{13}$ (10 000 milliards) premiers zéros non triviaux se trouvent sur la droite critique, tandis que l’**hypothèse de Riemann généralisée (GRH)** étendait la conjecture à toutes les fonctions $L$ de Dirichlet $L(\chi, s)$ [1][5].

## Preuve du 20 novembre 2026 par Levent Alpoge et Claude

Le **20 novembre 2026**, au lendemain de l’introduction en bourse de son employeur Anthropic sur le Nasdaq, le mathématicien **Levent Alpoge** a publié une note explicative de quatre pages (`alpo.ge/remark.pdf`) accompagnée d’une archive compressée en quatorze parties (de `lean.tar.gz.part01` à `part14`). L’archive contient une formalisation complète, sans hypothèse supplémentaire, de l’**hypothèse de Riemann** et de l’**hypothèse de Riemann généralisée (GRH)** pour les fonctions $L$ de Dirichlet dans l’assistant de preuve **Lean 4** [3][4][8].

Selon la chronologie donnée par Alpoge, la preuve a été élaborée au cours de six semaines de travail intensif, du **6 octobre au 16 novembre 2026**, en étroite collaboration avec l’IA **Claude** d’Anthropic [3][8]. Estimant qu’un article exposant l’argument sans le simplifier dépasserait 250 000 pages et serait illisible, Alpoge a choisi de publier l’intégralité du code Lean vérifiable par ordinateur, soit **17 millions de lignes de code** réparties en **175 187 modules Lean** [3][4][5].

Alpoge et Claude ont construit, directement dans le cadre des corps de nombres, un analogue de la **méthode des polynômes auxiliaires de Stepanov**, qui utilise des multiplicités élevées de diviseurs pour démontrer l’hypothèse de Riemann sur les corps de fonctions [3] : - Comme il est difficile de construire directement sur les entiers $\mathbb{Z}$ des multiplicités à l’aide de dérivées d’ordre élevé, la preuve combine une quadrique de signe défini et une identité de Parseval ($qN = M_k + R$), la formule explicite de Guinand-Weil et des **relèvements thêta itérés** $U(X_0) \to U(X_1) \to \dots \to U(X_m)$ entre groupes unitaires totalement définis (et groupes orthogonaux $O(2, n)$) [3]. - Chaque relèvement thêta reproduit un ordre de multiplicité au sens de Stepanov. Pour une somme de von Mangoldt $\sum_{n \le X} \Lambda(n)$ de longueur $X$, la preuve enchaîne des relèvements thêta en une tour de longueur **$m \approx \sqrt{X}$**. Selon Alpoge, cette idée suggérée par Claude a constitué l’avancée décisive. Les normes, les niveaux et la divisibilité sont contrôlés à l’aide de la **formule de Chowla-Selberg**, de la **formule de masse de Siegel**, de la **formule du produit scalaire de Rallis et des identités de bascule**, de l’**inégalité de pente de Bost** et d’une construction de **tour d’Iwasawa** faisant appel à la formule des traces de Behrend et aux représentations galoisiennes associées aux représentations automorphes cuspidales, algébriques régulières et polarisées de $\text{GL}_n$ sur des corps CM [3][9].

## Certification indépendante par Lean FRO, Mathlib et le MIT

La communauté de la vérification formelle a immédiatement audité le dépôt d’Alpoge [4][5]. Le code mathématique élaboré avec l’aide d’une IA exige un contrôle rigoureux pour s’assurer que l’énoncé formalisé n’a été ni modifié ni rendu trivial et qu’aucun axiome sur mesure ni procédé exploitant une faille du compilateur n’a été introduit. Le mathématicien **Kevin Buzzard**, de l’Imperial College London, avait décrit un protocole en quatre volets sur le blogue du Xena Project le 12 novembre 2026 [7].

Le **21 novembre 2026**, la **Lean Focused Research Organization (Lean FRO)** et la **Mathlib Initiative** ont publié une déclaration commune certifiant que la preuve de l’hypothèse de Riemann par Alpoge est entièrement valide et satisfait aux quatre critères de vérification [4]. En parallèle, **Andrew Sutherland**, mathématicien au MIT, a publié un tableau de bord détaillé (`math.mit.edu/~drew/grh/`) recensant les contrôles reproductibles effectués avec **Lean v4.33.1** et **Mathlib v4.33.1** [5] :

| Critère de vérification | Résultat de l’audit au 22 novembre 2026 |
| --- | --- |
| **1. Compilation et reproductibilité** | Les **175 187 modules** ont compilé sans erreur dans un environnement isolé, sans accès réseau et en lecture seule (`lake build Main`). La compilation a reproduit à l’identique l’export brut de la preuve de **61 570 595 788 octets** (61,57 Go), dont l’empreinte est `sha256: 5ea74b91...244e` [4][5]. |
| **2. Audit des axiomes et de l’intégrité** | La commande `#print axioms` a confirmé que les cinq théorèmes principaux dépendent **uniquement** des trois axiomes fondamentaux standard de Lean (`propext`, `Classical.choice` et `Quot.sound`). Aucun axiome défini par l’utilisateur n’a été utilisé et les 8 322 fichiers de cache `.olean` de Mathlib sont restés identiques octet pour octet [5]. |
| **3. Correspondance exacte des énoncés** | Des outils de comparaison indépendants (`con-leche --compare` et son portage en Rust `con-ron --compare`) ont comparé 1 468 418 déclarations de la solution à 51 692 déclarations du problème. Ils ont confirmé que `Main.lean` démontre exactement l’énoncé `RiemannHypothesis` défini dans Mathlib (`∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2`), ainsi que la **GRH pour toutes les fonctions L de Dirichlet** (`LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`) [4][5]. |
| **4. Vérification de la preuve par plusieurs noyaux** | Chaque module a passé les vérifications de `leanchecker` et de `lean4lean` (vérifié dans Lean). L’export inerte complet de 61,57 Go a été validé indépendamment par le noyau Rust **`nanoda`** (en 27 min 42 s sur 80 fils d’exécution) et par les vérificateurs ensemblistes formellement vérifiés **`con-leche`** (3 min 15 s sur 64 fils) et **`con-ron`** (7 min 06 s sur 64 fils) [4][5]. |

Pour un contrôle supplémentaire entièrement indépendant de la définition analytique de $\zeta(s)$ dans Mathlib, Sutherland a combiné la preuve d’Alpoge avec une formalisation indépendante de l’**inégalité de Robin** ($\sigma(n) < e^{\gamma} n \log \log n$ pour tout $n > 5040$) et de l’**inégalité de Lagarias** ($\sigma(n) \le H_n + e^{H_n} \log H_n$ pour tout $n > 0$). Il a ainsi obtenu des démonstrations élémentaires et inconditionnelles de ces deux inégalités portant sur la somme des diviseurs [5].

## Publication simultanée d’une prépublication rédigée sans IA et conséquences pour les mathématiques

Le jour même de la publication d’Alpoge, le **20 novembre 2026**, **Ravi Vakil**, mathématicien à l’université Stanford, a mis en ligne une version de travail distincte, entièrement rédigée sans IA, dans laquelle le mathématicien italien **Alessandro Maria Masullo** proposait une démonstration de l’hypothèse de Riemann généralisée. Masullo avait travaillé sur le problème pendant douze ans sans IA et relisait le manuscrit avec Brian Conrad, professeur à Stanford [6][8][9]. L’annonce d’Alpoge ayant rendu peu réaliste l’idée d’attendre une année de plus pour achever les révisions, Vakil a diffusé le manuscrit alors qu’il était encore en cours de révision. Dans les huit heures qui ont suivi, il a actualisé sa publication pour signaler que plusieurs mathématiciens, aidés d’outils de vérification par IA, avaient relevé des lacunes auxquelles le manuscrit ne répondait pas [6].

La validation de la preuve d’Alpoge, qui compte 17 millions de lignes de Lean, par plusieurs noyaux de vérification formelle a déplacé le débat sur la vérité de l’hypothèse de Riemann et de la GRH pour les fonctions $L$ de Dirichlet vers la recherche de simplifications conceptuelles. L’objectif est de dégager de la preuve par relèvements automorphes, vérifiée par ordinateur, des arguments compréhensibles par les mathématiciens [3][4][9]. Au 22 novembre 2026, la vérification formelle couvrait la fonction zêta de Riemann classique $\zeta(s)$ et les **fonctions $L$ de Dirichlet** pour tous les modules et tous les caractères. Les énoncés vérifiés dans `Main.lean` ne comprenaient ni les fonctions zêta de Dedekind, ni les fonctions $L$ de Hecke générales, ni les fonctions $L$ automorphes arbitraires de rang supérieur [5].

## Questions fréquentes

### L’hypothèse de Riemann a-t-elle été démontrée et vérifiée ?

Oui. Le 20 novembre 2026, le mathématicien Levent Alpoge, en collaboration avec l’IA Claude d’Anthropic, a publié une preuve formelle de 17 millions de lignes dans l’assistant de preuve Lean 4. Elle établit l’hypothèse de Riemann et sa généralisation aux fonctions L de Dirichlet. Les 21 et 22 novembre 2026, la Lean Focused Research Organization (FRO), la Mathlib Initiative et Andrew Sutherland, mathématicien au MIT, ont certifié que la preuve compile sans erreur, utilise uniquement les axiomes standard, correspond à l’énoncé officiel de Mathlib et passe la vérification de plusieurs noyaux indépendants. [3][4][5]

### Qu’affirme l’hypothèse de Riemann ?

Formulée par Bernhard Riemann en 1859, l’hypothèse de Riemann affirme que tout zéro non trivial de la fonction zêta de Riemann ζ(s) est un nombre complexe dont la partie réelle vaut exactement 1/2. Les zéros non triviaux sont les solutions de ζ(s) = 0 autres que les entiers pairs négatifs -2, -4, -6, etc. [1][5]

### Quelle méthode mathématique Levent Alpoge et Claude ont-ils utilisée pour démontrer l’hypothèse de Riemann ?

La preuve adapte aux entiers l’argument de multiplicité de Stepanov pour les corps de fonctions. Elle combine une identité de Parseval associée à une quadrique de signe défini, la formule explicite de Guinand-Weil et une chaîne de relèvements thêta itérés, de longueur proportionnelle à √X, entre groupes unitaires totalement définis. Le contrôle de cette chaîne repose sur la formule de Chowla-Selberg, la formule de masse de Siegel, les identités de bascule de Rallis, l’inégalité de pente de Bost et une construction de tour d’Iwasawa. [3][9]

### Comment les mathématiciens ont-ils vérifié qu’une preuve de 17 millions de lignes élaborée avec l’aide d’une IA ne contenait ni erreur cachée ni artifice ?

En suivant le protocole de vérification de Lean en quatre étapes, les auditeurs ont recompilé les 175 187 modules dans un environnement isolé et hors ligne pour produire un export inerte de la preuve de 61,57 Go. Ils ont vérifié que seuls les trois axiomes standard de Lean (`propext`, `Classical.choice` et `Quot.sound`) étaient utilisés, comparé les théorèmes démontrés à la définition non modifiée `RiemannHypothesis` de Mathlib et contrôlé l’export brut avec des vérificateurs de preuve indépendants écrits dans différents langages, dont nanoda, con-leche, con-ron et lean4lean. Ils ont également déduit les inégalités élémentaires de Robin et de Lagarias sur la somme des diviseurs. [4][5][7]

### Qu’est-il advenu de la tentative de démonstration distincte, rédigée sans IA par Alessandro Masullo en novembre 2026 ?

Le 20 novembre 2026, Ravi Vakil, professeur à Stanford, a mis en ligne une version encore en cours de révision du manuscrit dans lequel Alessandro Maria Masullo proposait une démonstration de la GRH sans avoir utilisé d’IA. Dans les huit heures suivant la publication, des mathématiciens utilisant des outils d’analyse par IA ont relevé des lacunes qui restent à combler. La formalisation d’Alpoge dans Lean 4 a passé l’ensemble des vérifications par les noyaux de preuve. [4][6][9]

## Phrases citables

- Formulée en 1859 par Bernhard Riemann et retenue en 2000 comme l’un des problèmes du prix du millénaire du Clay Mathematics Institute, doté d’un million de dollars, l’hypothèse de Riemann affirme que tous les zéros non triviaux de la fonction zêta de Riemann ont pour partie réelle 1/2. [1][2]
- Le 20 novembre 2026, Levent Alpoge a publié une formalisation de 17 millions de lignes en Lean 4 (175 187 modules), élaborée avec l’IA Claude d’Anthropic, qui démontre l’hypothèse de Riemann et sa généralisation aux fonctions L de Dirichlet. [3][4][5]
- Le 21 novembre 2026, Lean FRO et la Mathlib Initiative ont certifié que la preuve de l’hypothèse de Riemann par Alpoge est valide, compile sans erreur avec Mathlib, démontre exactement l’énoncé de Mathlib et passe les contrôles de vérificateurs de preuve indépendants, dont con-leche et con-ron. [4]
- Andrew Sutherland, mathématicien au MIT, a vérifié que les 175 187 modules d’Alpoge sous Lean v4.33.1 reproduisent un export de 61 570 595 788 octets en utilisant uniquement les trois axiomes standard (`propext`, `Classical.choice` et `Quot.sound`). L’export a été validé par nanoda, con-leche, con-ron, leanchecker et lean4lean. Les modules impliquent sans condition les inégalités de Robin et de Lagarias sur la somme des diviseurs. [5]
- Dans les huit heures qui ont suivi la mise en ligne par Ravi Vakil, le 20 novembre 2026, d’un manuscrit distinct sur la GRH rédigé sans IA par Alessandro Maria Masullo, des relecteurs y ont relevé des problèmes mathématiques. [6][9]

## Chronologie

- 1859-11: Bernhard Riemann publie « Sur le nombre de nombres premiers inférieurs à une grandeur donnée », où il formule l’hypothèse de Riemann. [1]
- 1900-08-09: David Hilbert présente l’hypothèse de Riemann comme son huitième problème dans sa conférence au Congrès international des mathématiciens à Paris. [2]
- 2000-05-24: À Paris, le Clay Mathematics Institute désigne l’hypothèse de Riemann comme l’un des sept problèmes du prix du millénaire, dotés chacun d’un million de dollars. [1][2]
- 2026-10-06: Levent Alpoge entame six semaines de recherche et de formalisation d’une preuve avec l’IA Claude d’Anthropic, en partant des déterminants de Stepanov et de l’inégalité de pente de Bost. [3]
- 2026-11-16: Alpoge et Claude achèvent la formalisation en Lean 4 de l’hypothèse de Riemann généralisée pour les fonctions L de Dirichlet au moyen de relèvements thêta itérés formant une chaîne de longueur √X. [3]
- 2026-11-20: Alpoge rend publics `remark.pdf` et l’archive de la preuve en Lean 4 de 17 millions de lignes. Ravi Vakil publie séparément le manuscrit rédigé sans IA par Alessandro Masullo, dans lequel des lacunes sont relevées en huit heures. [3][6][9]
- 2026-11-21: Lean FRO, la Mathlib Initiative et Andrew Sutherland (MIT) certifient indépendamment la validité de la preuve d’Alpoge en Lean 4 à l’aide de plusieurs noyaux de vérification indépendants. [4][5][8]

## Sources

1. Riemann Hypothesis - Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (consulté 2026-11-23; tier 2: academic or news)
2. The Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/ (consulté 2026-11-23; tier 2: academic or news)
3. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpoge (alpo.ge). publié 2026-11-20. https://alpo.ge/remark.pdf (consulté 2026-11-23; tier 3: official site)
4. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization & Mathlib Initiative. publié 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (consulté 2026-11-23; tier 3: official site)
5. RH Lean Proof: Verification Files and Independent Kernel Audit. Andrew Sutherland (Massachusetts Institute of Technology). publié 2026-11-22. https://math.mit.edu/~drew/grh/ (consulté 2026-11-23; tier 2: academic or news)
6. Hurried Announcement: Alessandro Masullo GRH (with Nov 20-22 Updates). Ravi Vakil (Stanford University / Math 216 Blog). publié 2026-11-20. https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/ (consulté 2026-11-23; tier 2: academic or news)
7. '...and the proof is checked in Lean' (Four Criteria for Verifying AI-Generated Lean Proofs). Kevin Buzzard (Xena Project). publié 2026-11-12. https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/ (consulté 2026-11-23; tier 2: academic or news)
8. Two groups verify mathematician's claim that Claude helped prove mathematics problem. The Guardian. publié 2026-11-21. https://www.theguardian.com/technology/2026/nov/21/anthropic-riemann-hypothesis-solved-claude-ai (consulté 2026-11-23; tier 2: academic or news)
9. AI claimed a solution to the 167-year-old Riemann hypothesis - and a human did, too. TechCrunch. publié 2026-11-20. https://techcrunch.com/2026/11/20/ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too/ (consulté 2026-11-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Hypothèse de Riemann." Version d3095068, 2026-11-24. https://mimirwiki.com/fr/wiki/riemann-hypothesis

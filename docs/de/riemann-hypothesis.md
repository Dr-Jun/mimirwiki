---
title: "Riemannsche Vermutung"
subtitle: "Vermutung von 1859 über die nichttrivialen Nullstellen der Riemannschen Zetafunktion, im November 2026 in Lean 4 formal bewiesen und verifiziert"
canonical_url: https://mimirwiki.com/de/wiki/riemann-hypothesis
language: de
page_class: concept
revision_sha256: c359aefc2405f66fb1821ed1cdc5f2144350788f0085ba9f313c0c7ae0c3534f
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/de/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/de/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/de/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

# Riemannsche Vermutung

> Am 20. November 2026 veröffentlichte der Anthropic-Mathematiker Levent Alpoge einen vollständigen formalen Beweis der Riemannschen Vermutung und ihrer Verallgemeinerung (GRH) für Dirichletsche L-Funktionen. Die in sechs Wochen mit Claude entwickelte Bibliothek umfasst 17 Millionen Zeilen in 175.187 Modulen (Lean und Mathlib v4.33.1). Der Beweis verwendet iterierte Theta-Lifts zwischen definiten unitären Gruppen, deren Anzahl proportional zu √X ist. Am 21. und 22. November bestätigten die Lean FRO, die Mathlib Initiative und der MIT-Mathematiker Andrew Sutherland die fehlerfreie Kompilierung, die Beschränkung auf die drei Standardaxiome, die Übereinstimmung mit Mathlibs exakter Aussage `RiemannHypothesis` und die Prüfung durch nanoda, con-leche, con-ron und lean4lean. In einem separaten, ohne KI verfassten Preprint von Alessandro Masullo wurden innerhalb von acht Stunden Lücken gefunden.

Die Riemannsche Vermutung (RH) ist eine grundlegende Vermutung der analytischen Zahlentheorie. Der deutsche Mathematiker Bernhard Riemann formulierte sie im November 1859 in seiner Arbeit „Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse“. Sie besagt, dass jede nichttriviale Nullstelle der Riemannschen Zetafunktion ζ(s) auf der kritischen Geraden mit Realteil Re(s) = 1/2 liegt. Die Vermutung wurde 1900 in das achte Hilbertsche Problem aufgenommen und im Mai 2000 vom Clay Mathematics Institute zu einem der sieben Millennium-Probleme erklärt, für deren Lösung je eine Million US-Dollar ausgelobt sind. Sie ist für den Fehlerterm im Primzahlsatz und die Verteilung der Primzahlen maßgeblich.

**Auch bekannt als:** RH, Verallgemeinerte Riemannsche Vermutung, GRH, Achtes Hilbertsches Problem, Riemannsche Zetavermutung

## Wichtige Fakten

- **Formuliert von:** Bernhard Riemann (1859) [1]
- **Mathematische Aussage:** Jede nichttriviale Nullstelle von ζ(s) und, gemäß der GRH, von Dirichletschen L-Funktionen L(χ, s) hat den Realteil Re(s) = 1/2 [1]
- **Formaler Beweis vom 20. November 2026:** Levent Alpoge (Anthropic) und Claude: 17 Millionen Zeilen Lean-4-Code in 175.187 Modulen (Stand 2026-11-20) [3]
- **Prüfung durch unabhängige Beweiskerne:** Am 21. und 22. November 2026 von der Lean FRO, der Mathlib Initiative und Andrew Sutherland (MIT) bestätigt (Stand 2026-11-22) [4]

## Grunddaten

- **Fachgebiet:** Analytische Zahlentheorie / Automorphe Formen [1]
- **Aufgestellt von:** Georg Friedrich Bernhard Riemann (1826–1866) im Jahr 1859 [1]
- **Einordnung und Preisgeld:** Achtes Hilbertsches Problem (1900); Millennium-Problem des Clay Mathematics Institute (1.000.000 US-Dollar, bekannt gegeben am 24. Mai 2000) [2]
- **Urheber des formalen Beweises:** Levent Alpoge (in Zusammenarbeit mit Anthropics KI Claude, bekannt gegeben am 20. November 2026) [3]
- **Umgebung für die formale Verifikation:** Lean v4.33.1 / Mathlib v4.33.1 (mehr als 17.000.000 Zeilen; 175.187 Module; 61,57 GB unaufbereiteter Beweisexport) [5]
- **Verifizierte Sätze in Main.lean:** riemannHypothesis, riemannZeta_eq_zero_re und drei Sätze zur GRH für Dirichletsche L-Funktionen sowie die Ungleichungen von Robin und Lagarias [5]
- **Unabhängige Beweisprüfer:** Lean-Kernel (leanchecker), nanoda (Rust), con-leche, con-ron (Rust), lean4lean [4]

## Mathematische Formulierung und Verteilung der Primzahlen

Die **Riemannsche Zetafunktion** $\zeta(s)$ ist für komplexe Zahlen $s = \sigma + it$ mit Realteil $\text{Re}(s) = \sigma > 1$ durch die konvergente Dirichlet-Reihe und das Euler-Produkt über alle Primzahlen $p$ definiert [1]: $$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p \text{ prim}} \frac{1}{1 - p^{-s}}$$ In seiner 1859 der Berliner Akademie der Wissenschaften vorgelegten Arbeit setzte **Georg Friedrich Bernhard Riemann** (1826–1866) die Funktion $\zeta(s)$ analytisch zu einer meromorphen Funktion auf der gesamten komplexen Ebene $\mathbb{C}$ fort. Sie hat bei $s = 1$ ihren einzigen Pol, einen einfachen Pol, und erfüllt eine symmetrische Funktionalgleichung, die $\zeta(s)$ und $\zeta(1-s)$ miteinander verknüpft [1].

Aufgrund der Gammafaktoren in der Funktionalgleichung verschwindet $\zeta(s)$ an den negativen geraden ganzen Zahlen $s = -2, -4, -6, \dots$, den sogenannten **trivialen Nullstellen** [1][5]. Alle übrigen, **nichttrivialen Nullstellen** liegen im kritischen Streifen $0 < \text{Re}(s) < 1$ [1][5]. Die **Riemannsche Vermutung (RH)** besagt, dass jede nichttriviale Nullstelle von $\zeta(s)$ auf der senkrechten **kritischen Geraden** $\text{Re}(s) = 1/2$ liegt [1]. Eine äquivalente Formulierung verwendet die Primzahlzählfunktion $\pi(x)$ und den Integrallogarithmus $\text{Li}(x)$. Die Vermutung liefert dabei die optimale Fehlerabschätzung mit Quadratwurzelterm $\pi(x) = \text{Li}(x) + O(\sqrt{x} \log x)$ [1][3].

David Hilbert nahm die Riemannsche Vermutung am 9. August 1900 auf dem Internationalen Mathematikerkongress in Paris in das achte seiner 23 Probleme auf. Am **24. Mai 2000** erklärte das **Clay Mathematics Institute (CMI)** sie zu einem der sieben **Millennium-Probleme** und lobte für einen bestätigten Beweis eine Million US-Dollar aus [1][2]. Vor November 2026 hatten numerische Berechnungen bestätigt, dass die ersten $10^{13}$ (zehn Billionen) nichttrivialen Nullstellen auf der kritischen Geraden liegen. Die **verallgemeinerte Riemannsche Vermutung (GRH)** dehnte die Aussage auf alle Dirichletschen $L$-Funktionen $L(\chi, s)$ aus [1][5].

## Beweis von Levent Alpoge und Claude vom 20. November 2026

Am **20. November 2026**, einen Tag nach dem Börsengang seines Arbeitgebers Anthropic an der Nasdaq, veröffentlichte der Mathematiker **Levent Alpoge** eine vierseitige Erläuterung (`alpo.ge/remark.pdf`) und ein komprimiertes Archiv in 14 Teilen (`lean.tar.gz.part01` bis `part14`). Das Archiv enthält im Beweisassistenten **Lean 4** eine vollständige Formalisierung sowohl der **Riemannschen Vermutung** als auch der **verallgemeinerten Riemannschen Vermutung (GRH)** für Dirichletsche $L$-Funktionen, jeweils ohne zusätzliche Annahmen [3][4][8].

Alpoges Zeitplan zufolge entstand der Beweis in einer sechswöchigen intensiven Arbeitsphase vom **6. Oktober bis zum 16. November 2026** in enger Zusammenarbeit mit Anthropics KI **Claude** [3][8]. Eine schriftliche Ausarbeitung des unvereinfachten Arguments hätte über 250.000 Seiten unlesbaren Text ergeben. Alpoge veröffentlichte deshalb den vollständigen maschinell prüfbaren Lean-Code mit **17 Millionen Codezeilen** in **175.187 Lean-Modulen** [3][4][5].

Alpoge und Claude entwickelten ein direkt über Zahlkörpern definiertes Analogon zu **Stepanovs Methode der Hilfspolynome**. Diese Methode nutzt hohe Divisormultiplizitäten, um die Riemannsche Vermutung über Funktionenkörpern zu beweisen [3]: - Da sich Multiplizitäten, die über höhere Ableitungen erfasst werden, über den ganzen Zahlen $\mathbb{Z}$ nur schwer direkt konstruieren lassen, kombiniert der Beweis eine Parseval-Identität für eine vorzeichendefinite Quadrik ($qN = M_k + R$) und die explizite Formel von Guinand und Weil mit **iterierten Theta-Lifts** $U(X_0) \to U(X_1) \to \dots \to U(X_m)$ zwischen total definiten unitären Gruppen (und orthogonalen Gruppen $O(2, n)$) [3]. - Jeder Theta-Lift bildet eine Multiplizitätsstufe in Stepanovs Methode nach. Auf Claudes Vorschlag hin verwendet der Beweis für eine von-Mangoldt-Summe $\sum_{n \le X} \Lambda(n)$ der Länge $X$ einen Turm aus Theta-Lifts der Länge **$m \approx \sqrt{X}$**. Alpoge bezeichnete dies als den entscheidenden Durchbruch. Normen, Niveaus und Teilbarkeit werden mithilfe der **Chowla-Selberg-Formel**, der **Siegelschen Massenformel**, der **Skalarproduktformel von Rallis und der Seesaw-Identitäten**, der **Bostschen Steigungsungleichung** und einer **Iwasawa-Turm-Konstruktion** kontrolliert. Letztere verwendet Behrends Spurformel und Galoisdarstellungen, die regulären algebraischen polarisierten kuspidalen automorphen Darstellungen von $\text{GL}_n$ über CM-Körpern zugeordnet sind [3][9].

## Unabhängige Bestätigung durch Lean FRO, Mathlib und MIT

Bei KI-gestütztem mathematischem Code muss sorgfältig geprüft werden, ob die formalisierte Satzaussage unverändert und in ihrer vollen Tragweite erhalten geblieben ist und ob eigene Axiome eingeführt oder Schwachstellen des Compilers ausgenutzt wurden. Der Mathematiker **Kevin Buzzard** vom Imperial College London beschrieb am 12. November 2026 im Blog des Xena Project ein vierstufiges Prüfverfahren [7]. Fachleute für formale Verifikation prüften Alpoges Repository unmittelbar nach der Veröffentlichung [4][5].

Am **21. November 2026** bestätigten die **Lean Focused Research Organization (Lean FRO)** und die **Mathlib Initiative** in einer gemeinsamen Erklärung, dass Alpoges Beweis der Riemannschen Vermutung vollständig gültig ist und alle vier Prüfkriterien erfüllt [4]. Gleichzeitig veröffentlichte der MIT-Mathematiker **Andrew Sutherland** eine ausführliche Online-Übersicht (`math.mit.edu/~drew/grh/`) über die reproduzierbaren Prüfungen mit **Lean v4.33.1** und **Mathlib v4.33.1** [5]:

| Prüfkriterium | Ergebnis der Prüfung (Stand: 22. November 2026) |
| --- | --- |
| **1. Kompilierung und Reproduzierbarkeit** | Alle **175.187 Module** wurden in einer isolierten Sandbox ohne Netzwerkzugang und mit reinem Lesezugriff fehlerfrei kompiliert (`lake build Main`). Dabei wurde der unaufbereitete Beweisexport von exakt **61.570.595.788 Byte** (61,57 GB) identisch reproduziert (`sha256: 5ea74b91...244e`) [4][5]. |
| **2. Prüfung der Axiome und der Bibliotheksintegrität** | `#print axioms` bestätigte, dass alle fünf zentralen Sätze **ausschließlich** von den drei Standardaxiomen von Lean abhängen (`propext`, `Classical.choice` und `Quot.sound`). Die Prüfung ergab keine benutzerdefinierten Axiome. Die 8.322 `.olean`-Cachedateien von Mathlib waren Byte für Byte unverändert [5]. |
| **3. Exakte Übereinstimmung der Satzaussagen** | Unabhängige Vergleichswerkzeuge (`con-leche --compare` und dessen Rust-Portierung `con-ron --compare`) prüften 1.468.418 Deklarationen der Lösung anhand von 51.692 Deklarationen der Aufgabenstellung. Sie bestätigten, dass `Main.lean` exakt die in Mathlib definierte Aussage `RiemannHypothesis` (`∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2`) sowie die **GRH für alle Dirichletschen L-Funktionen** beweist (`LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`) [4][5]. |
| **4. Beweisprüfung durch mehrere Kernel** | Jedes Modul bestand die Prüfung mit `leanchecker` und dem in Lean verifizierten `lean4lean`. Den vollständigen, nicht ausführbaren Export von 61,57 GB akzeptierten unabhängig voneinander der in Rust geschriebene Kernel **`nanoda`** (27 min 42 s mit 80 Threads) und die formal verifizierten mengentheoretischen Prüfprogramme **`con-leche`** (3 min 15 s mit 64 Threads) und **`con-ron`** (7 min 6 s mit 64 Threads) [4][5]. |

Für eine zusätzliche Prüfung, die vollständig von der analytischen Definition von $\zeta(s)$ in Mathlib unabhängig war, kombinierte Sutherland Alpoges Beweis mit einer unabhängigen Formalisierung der **Robinschen Ungleichung** ($\sigma(n) < e^{\gamma} n \log \log n$ für alle $n > 5040$) und der **Lagariasschen Ungleichung** ($\sigma(n) \le H_n + e^{H_n} \log H_n$ für alle $n > 0$). Daraus leitete er unbedingte elementare Beweise für beide Teilersummenungleichungen ab [5].

## Zeitgleich erschienener Preprint ohne KI und Folgen für die Mathematik

Am Tag von Alpoges Veröffentlichung, dem **20. November 2026**, stellte der Stanford-Mathematiker **Ravi Vakil** den Entwurf eines weiteren Manuskripts online. Darin schlug der italienische Mathematiker **Alessandro Maria Masullo** einen Beweis der verallgemeinerten Riemannschen Vermutung vor. Masullo hatte zwölf Jahre ohne KI an dem Problem gearbeitet und den Entwurf gemeinsam mit dem Stanford-Professor Brian Conrad durchgesehen [6][8][9]. Angesichts von Alpoges Ankündigung erschien es Vakil unpraktikabel, ein weiteres Jahr auf die Überarbeitung zu warten. Er veröffentlichte daher Masullos Manuskript während der laufenden Überarbeitung. Innerhalb von acht Stunden ergänzte Vakil seinen Beitrag um den Hinweis, dass mehrere Mathematiker mithilfe von KI-Prüfwerkzeugen Lücken im Manuskript festgestellt hatten, die bislang offen waren [6].

Seit Alpoges 17 Millionen Zeilen umfassender Lean-Beweis die formale Prüfung durch mehrere Beweiskerne bestanden hat, hat sich der Schwerpunkt von der Frage nach der Gültigkeit der Riemannschen Vermutung und der GRH für Dirichletsche $L$-Funktionen hin zu der Frage verlagert, wie sich der maschinell verifizierte Beweis mit automorphen Lifts konzeptionell vereinfachen und für Menschen nachvollziehbar machen lässt [3][4][9]. Mit Stand vom 22. November 2026 umfasst die formale Verifikation die klassische Riemannsche Zetafunktion $\zeta(s)$ und **Dirichletsche $L$-Funktionen** für alle Moduln und Charaktere. Dedekindsche Zetafunktionen, allgemeine Heckesche $L$-Funktionen und beliebige automorphe $L$-Funktionen höheren Ranges gehörten nicht zu den in `Main.lean` geprüften Satzaussagen [5].

## Häufig gestellte Fragen

### Wurde die Riemannsche Vermutung bewiesen und der Beweis verifiziert?

Ja. Am 20. November 2026 veröffentlichte der Mathematiker Levent Alpoge in Zusammenarbeit mit Anthropics KI Claude einen 17 Millionen Zeilen umfassenden formalen Beweis der Riemannschen Vermutung und der verallgemeinerten Riemannschen Vermutung für Dirichletsche L-Funktionen im Beweisassistenten Lean 4. Am 21. und 22. November 2026 bestätigten die Lean Focused Research Organization (FRO), die Mathlib Initiative und der MIT-Mathematiker Andrew Sutherland, dass der Beweis fehlerfrei kompiliert, ausschließlich Standardaxiome verwendet, mit Mathlibs offizieller Satzaussage übereinstimmt und die Prüfung durch mehrere unabhängige Beweiskerne besteht. [3][4][5]

### Was besagt die Riemannsche Vermutung?

Die 1859 von Bernhard Riemann formulierte Vermutung besagt, dass jede nichttriviale Nullstelle der Riemannschen Zetafunktion ζ(s) den Realteil genau 1/2 hat. Nichttrivial sind alle Lösungen von ζ(s) = 0 mit Ausnahme der negativen geraden ganzen Zahlen -2, -4, -6 und so weiter. [1][5]

### Welche mathematische Methode verwendeten Levent Alpoge und Claude für den Beweis der Riemannschen Vermutung?

Der Beweis überträgt Stepanovs Multiplizitätsargument für Funktionenkörper auf die ganzen Zahlen. Dazu kombiniert er eine Parseval-Identität für eine vorzeichendefinite Quadrik und die explizite Formel von Guinand und Weil mit einer Kette iterierter Theta-Lifts zwischen total definiten unitären Gruppen. Die Länge dieser Kette ist proportional zu √X. Zur Kontrolle dienen die Chowla-Selberg-Formel, die Siegelsche Massenformel, die Rallisschen Seesaw-Identitäten, die Bostsche Steigungsungleichung und eine Iwasawa-Turm-Konstruktion. [3][9]

### Wie prüften Mathematiker den 17 Millionen Zeilen langen, KI-gestützten Beweis auf verborgene Fehler oder Tricks?

Nach dem vierstufigen Lean-Prüfverfahren kompilierten die Prüfer alle 175.187 Module in einer Sandbox ohne Netzwerkzugang neu und erzeugten einen nicht ausführbaren Beweisexport von 61,57 GB. Sie bestätigten, dass nur die drei Standardaxiome von Lean (propext, Classical.choice, Quot.sound) verwendet wurden, und glichen die bewiesenen Sätze mit der unveränderten Mathlib-Definition `RiemannHypothesis` ab. Den unaufbereiteten Export prüften sie mit unabhängigen, in unterschiedlichen Sprachen geschriebenen Beweisprüfern, darunter nanoda, con-leche, con-ron und lean4lean. Außerdem leiteten sie die elementaren Teilersummenungleichungen von Robin und Lagarias ab. [4][5][7]

### Was wurde aus Alessandro Masullos eigenständigem Beweisversuch vom November 2026?

Am 20. November 2026 veröffentlichte der Stanford-Professor Ravi Vakil einen noch in Überarbeitung befindlichen Entwurf von Alessandro Maria Masullos Beweisversuch zur GRH, der ohne KI entstanden war. Innerhalb von acht Stunden stellten Mathematiker mithilfe von KI-Analysewerkzeugen Lücken im Entwurf fest, die weiterhin offen sind. Alpoges Formalisierung in Lean 4 bestand die vollständige Prüfung durch die Beweiskerne. [4][6][9]

## Zitierfähige Sätze

- Die 1859 von Bernhard Riemann formulierte und 2000 vom Clay Mathematics Institute als mit einer Million US-Dollar dotiertes Millennium-Problem eingestufte Riemannsche Vermutung besagt, dass alle nichttrivialen Nullstellen der Riemannschen Zetafunktion den Realteil 1/2 haben. [1][2]
- Am 20. November 2026 veröffentlichte Levent Alpoge eine in Zusammenarbeit mit Anthropics KI Claude entwickelte Lean-4-Formalisierung mit 17 Millionen Zeilen in 175.187 Modulen. Sie beweist die Riemannsche Vermutung und die verallgemeinerte Riemannsche Vermutung für Dirichletsche L-Funktionen. [3][4][5]
- Am 21. November 2026 bestätigten die Lean FRO und die Mathlib Initiative, dass Alpoges Beweis der Riemannschen Vermutung gültig ist, mit Mathlib fehlerfrei kompiliert, exakt die in Mathlib formulierte Aussage beweist und die Prüfung durch unabhängige Beweisprüfer wie con-leche und con-ron besteht. [4]
- Der MIT-Mathematiker Andrew Sutherland bestätigte, dass Alpoges 175.187 Module in Lean v4.33.1 einen Export von 61.570.595.788 Byte reproduzieren und nur die drei Standardaxiome (propext, Classical.choice, Quot.sound) verwenden. Nanoda, con-leche, con-ron, leanchecker und lean4lean akzeptierten den Export. Aus den Modulen folgen ohne zusätzliche Voraussetzungen die Teilersummenungleichungen von Robin und Lagarias. [5]
- Ravi Vakil veröffentlichte am 20. November 2026 ein separates, ohne KI verfasstes Manuskript zur GRH von Alessandro Maria Masullo. Innerhalb von acht Stunden stellten Prüfer darin mathematische Probleme fest. [6][9]

## Zeitleiste

- 1859-11: Bernhard Riemann veröffentlicht „Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse“ und formuliert darin die Riemannsche Vermutung. [1]
- 1900-08-09: David Hilbert nimmt die Riemannsche Vermutung in seinem Vortrag auf dem Internationalen Mathematikerkongress in Paris als achtes Problem auf. [2]
- 2000-05-24: Das Clay Mathematics Institute erklärt die Riemannsche Vermutung in Paris zu einem der sieben mit je einer Million US-Dollar dotierten Millennium-Probleme. [1][2]
- 2026-10-06: Levent Alpoge beginnt gemeinsam mit Anthropics KI Claude eine sechswöchige Arbeitsphase zur Beweisfindung und Formalisierung. Ausgangspunkte sind Stepanov-Determinanten und die Bostsche Steigungsungleichung. [3]
- 2026-11-16: Alpoge und Claude schließen die Lean-4-Formalisierung der verallgemeinerten Riemannschen Vermutung für Dirichletsche L-Funktionen mithilfe einer Folge iterierter Theta-Lifts der Länge √X ab. [3]
- 2026-11-20: Alpoge veröffentlicht `remark.pdf` und das 17 Millionen Zeilen umfassende Lean-4-Beweisarchiv. Ravi Vakil veröffentlicht separat Alessandro Masullos ohne KI verfassten Entwurf, in dem innerhalb von acht Stunden Lücken festgestellt werden. [3][6][9]
- 2026-11-21: Die Lean FRO, die Mathlib Initiative und Andrew Sutherland (MIT) bestätigen unabhängig voneinander die Korrektheit von Alpoges Lean-4-Beweis anhand mehrerer unabhängiger Beweiskerne. [4][5][8]

## Quellen

1. Riemann Hypothesis - Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (geprüft 2026-11-23; tier 2: academic or news)
2. The Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/ (geprüft 2026-11-23; tier 2: academic or news)
3. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpoge (alpo.ge). veröffentlicht 2026-11-20. https://alpo.ge/remark.pdf (geprüft 2026-11-23; tier 3: official site)
4. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization & Mathlib Initiative. veröffentlicht 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (geprüft 2026-11-23; tier 3: official site)
5. RH Lean Proof: Verification Files and Independent Kernel Audit. Andrew Sutherland (Massachusetts Institute of Technology). veröffentlicht 2026-11-22. https://math.mit.edu/~drew/grh/ (geprüft 2026-11-23; tier 2: academic or news)
6. Hurried Announcement: Alessandro Masullo GRH (with Nov 20-22 Updates). Ravi Vakil (Stanford University / Math 216 Blog). veröffentlicht 2026-11-20. https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/ (geprüft 2026-11-23; tier 2: academic or news)
7. '...and the proof is checked in Lean' (Four Criteria for Verifying AI-Generated Lean Proofs). Kevin Buzzard (Xena Project). veröffentlicht 2026-11-12. https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/ (geprüft 2026-11-23; tier 2: academic or news)
8. Two groups verify mathematician's claim that Claude helped prove mathematics problem. The Guardian. veröffentlicht 2026-11-21. https://www.theguardian.com/technology/2026/nov/21/anthropic-riemann-hypothesis-solved-claude-ai (geprüft 2026-11-23; tier 2: academic or news)
9. AI claimed a solution to the 167-year-old Riemann hypothesis - and a human did, too. TechCrunch. veröffentlicht 2026-11-20. https://techcrunch.com/2026/11/20/ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too/ (geprüft 2026-11-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Riemannsche Vermutung." Version c359aefc, 2026-11-24. https://mimirwiki.com/de/wiki/riemann-hypothesis

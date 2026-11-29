---
title: "Rust (Programmiersprache)"
subtitle: "Multiparadigmatische Systemprogrammiersprache, die Speichersicherheit und Thread-Sicherheit zur Kompilierzeit ohne Garbage Collector durchsetzt"
canonical_url: https://mimirwiki.com/de/wiki/rust-programming-language
language: de
page_class: entity
revision_sha256: ef9e537f0f25bcdcf7dbfd186accae1737dfee2d85e5c0dae7fff39709ff6c35
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/rust-programming-language.md
  txt: https://mimirwiki.com/de/wiki/rust-programming-language.txt
  json: https://mimirwiki.com/de/wiki/rust-programming-language.json
  jsonld: https://mimirwiki.com/de/wiki/rust-programming-language.jsonld
translations:
  en: https://mimirwiki.com/wiki/rust-programming-language
  ko: https://mimirwiki.com/ko/wiki/rust-programming-language
  ja: https://mimirwiki.com/ja/wiki/rust-programming-language
  zh: https://mimirwiki.com/zh/wiki/rust-programming-language
  es: https://mimirwiki.com/es/wiki/rust-programming-language
  fr: https://mimirwiki.com/fr/wiki/rust-programming-language
  pt: https://mimirwiki.com/pt/wiki/rust-programming-language
  ru: https://mimirwiki.com/ru/wiki/rust-programming-language
  it: https://mimirwiki.com/it/wiki/rust-programming-language
  hi: https://mimirwiki.com/hi/wiki/rust-programming-language
  ar: https://mimirwiki.com/ar/wiki/rust-programming-language
---

# Rust (Programmiersprache)

> Am 12. November 2026 veröffentlichte das Rust Release Team die Meilensteinversion Rust 1.100.0 im Sechs-Wochen-Rhythmus des Release-Zugs. Nach zehn Jahren und fünf früheren Stabilisierungsversuchen stabilisierte Rust 1.100.0 den Never-Typ (!) in allen Typpositionen (wodurch core::convert::Infallible zu einem Typalias für ! wird und der Never-Type-Fallback in allen Editionen auf ! gesetzt wird), zusammen mit dem Core-Trait Allocator (std::alloc::Allocator für Box und Vec), core::mem::DropGuard, core::mem::conjure_zst, der Prüfung unused_dependencies in Cargos [lints.cargo], einem neuen Zwischenlayout für das Build-Verzeichnis sowie Cargo-Abhängigkeits-Cooldowns (global-min-publish-age).

Rust ist eine universelle, multiparadigmatische, kompilierte Systemprogrammiersprache, die ursprünglich von Graydon Hoare bei Mozilla Research im Jahr 2006 entworfen wurde, im Mai 2015 Version 1.0 erreichte und seit Februar 2021 von der gemeinnützigen Rust Foundation betreut wird. Durch ein Typsystem mit Ownership, Borrowing und Lebensdauern, das zur Kompilierzeit ohne Garbage Collector oder verpflichtende Laufzeitumgebung durchgesetzt wird, verhindert Rust Speicherfehler (etwa Dereferenzierung von Null- oder hängenden Zeigern sowie Pufferüberläufe) und Datenrennen in nebenläufigem Code.

**Auch bekannt als:** Rust, rust-lang, rustc, Cargo, Rust 1.100.0

## Wichtige Fakten

- **Träger-Organisation:** Die Rust Foundation (gemeinnützige Organisation nach 501(c)(6); Vorstandsvorsitzende Nell Shamrell-Harrington) (Stand 2026-11-23) [2]
- **Aktuelle stabile Version:** Rust 1.100.0 (veröffentlicht am 12. November 2026) (Stand 2026-11-12) [4]
- **Spracheditionen:** Rust 2015, Rust 2018, Rust 2021 und Rust 2024 [3]
- **Highlights von 1.100.0:** Stabilisierter Never-Typ (!), std::alloc::Allocator-API, DropGuard, Cargo min-publish-age (Stand 2026-11-12) [4]

## Grunddaten

- **Ursprünglicher Entwickler:** Graydon Hoare (ursprünglich gefördert von Mozilla Research) [1]
- **Träger:** Die Rust Foundation und die Rust-Projektteams [2]
- **Erste stabile Version (1.0.0):** 15. Mai 2015 [3]
- **Aktuelle stabile Version:** 1.100.0 (12. November 2026) [4]
- **Veröffentlichungsrhythmus:** Sechs-Wochen-Zugmodell (Nightly -> Beta -> Stable) [4]
- **Paketmanager und Registry:** Cargo / crates.io (Toolchain-Installer: rustup) [1]
- **Typsystem:** Statisch, stark typisiert, affine Ownership und Borrowing, algebraische Datentypen, Traits [1]
- **Lizenzen:** Duale Lizenzierung unter Apache License 2.0 und MIT License [1]

## Überblick, Ownership-Modell und Werkzeug-Ökosystem

Rust ist eine statisch typisierte Systemprogrammiersprache, die nach dem Prinzip **„Stabilität ohne Stagnation“** entwickelt wurde und Entwicklern ermöglicht, Low-Level-, Bare-Metal- und hochgradig nebenläufige Software mit zur Kompilierzeit garantierter Speichersicherheit zu schreiben [1][3]. Anders als verwaltete Sprachen, die auf eine nachverfolgende Garbage Collection setzen (wie Java oder Go), oder klassische Systemsprachen, die die manuelle Speicherverwaltung vollständig dem Programmierer überlassen (wie C und C++), erzwingt Rust über seinen **Ownership- und Borrow-Checker** eine deterministische Ressourcenverwaltung (RAII) [1][4]: - Jeder Wert in Rust hat genau eine Eigentümervariable, und der Wert wird automatisch über seine `Drop`-Implementierung freigegeben, sobald der Eigentümer seinen Gültigkeitsbereich verlässt [4]. - Für Referenzen gilt eine strikte Regel aus Aliasing-oder-Veränderbarkeit: Zu jedem Zeitpunkt der Ausführung darf Code entweder beliebig viele unveränderliche Referenzen (`&T`) oder genau eine veränderliche Referenz (`&mut T`) halten, und über Lebensdauern ist statisch garantiert, dass Referenzen niemals länger leben als ihr Referenzziel [1]. - Low-Level-Operationen, die der Compiler nicht statisch verifizieren kann, etwa die Dereferenzierung roher Zeiger, FFI-Aufrufe oder das Erzeugen von Marker-Tokens ohne Größe über `std::mem::conjure_zst`, müssen ausdrücklich in `unsafe`-Blöcke gekapselt werden [4].

Rust wird mit einer integrierten, offiziellen Toolchain ausgeliefert, die über **`rustup`** verwaltet wird und den LLVM-basierten Compiler (**`rustc`**), das Build-System und den Paketmanager (**`Cargo`**), die öffentliche Paketregistry (**`crates.io`**), den Dokumentationsgenerator (**`rustdoc`**), den Linter (**`Clippy`**) und den Code-Formatierer (**`rustfmt`**) umfasst [1][4].

## Sechs-Wochen-Zugmodell und das Editionssystem

Seit der Veröffentlichung von **Rust 1.0.0** im Mai 2015 folgt das Rust-Projekt einem schnellen **Sechs-Wochen-Zugmodell** mit drei Kanälen: **Nightly** (täglich aus dem Branch `main` mit experimentellen `-Z`-Flags gebaut), **Beta** (alle sechs Wochen abgezweigt für Regressionstests, dem eine „No Tools Breakage Week“ vorausgeht) und **Stable** [3][4][5].

Um Syntax und Konventionen weiterzuentwickeln, etwa durch neue reservierte Schlüsselwörter wie `async` und `await` oder durch geänderte Fallback-Regeln für die Typinferenz, ohne bestehende Codebasen zu brechen, verwendet Rust optionale **Editionen** (`edition = "2015"`, `"2018"`, `"2021"` und `"2024"` in `Cargo.toml`) [3][4]. Editionen spalten das Ökosystem nicht: Alle Editionen werden in dieselben internen Zwischendarstellungen des Compilers (HIR/MIR) übersetzt, sodass ein unter Rust 2015 kompiliertes Crate nahtlos mit Abhängigkeiten zusammengebunden werden kann, die unter Rust 2024 kompiliert wurden [3]. Die automatische Migration zwischen Editionen erfolgt über `cargo fix --edition` [3].

## Meilenstein-Version Rust 1.100.0 (12. November 2026)

Am **12. November 2026** veröffentlichte das Rust Release Team **Rust 1.100.0** (vom Master-Branch am 25. September 2026 abgezweigt), das mehrere lang erwartete Sprach-, Standardbibliotheks- und Cargo-Funktionen zur Sicherheit der Lieferkette bereitstellt [4][5][6]:

| Funktion / Komponente | Zusammenfassung der Stabilisierung in Rust 1.100.0 |
| --- | --- |
| **Der Never-Typ (`!`)** | Nach 10 Jahren und 5 früheren Versuchen stabilisiert. `!` ist der kanonische unbewohnte Typ für divergierende Berechnungen (`return`, `break`, `panic!`, `std::process::exit`) mit automatischer Umwandlung von Never zu beliebigem Typ. `!` kann nun in beliebigen Typpositionen benannt werden (z. B. `Result<T, !>`), `core::convert::Infallible` ist jetzt ein Typalias für `!`, und der Never-Type-Fallback ist in allen Editionen (2015, 2018, 2021 und 2024) auf `!` vereinheitlicht [4][5][7]. |
| **Benutzerdefinierte Allocator-API (`std::alloc::Allocator`)** | Stabilisiert den Core-Trait `Allocator` zusammen mit `Global`, `System` sowie Konstruktoren und Zugriffsfunktionen für eigene Allocatoren bei `Box` (`Box::new_in`, `Box::from_raw_in`, `Box::allocator`) und `Vec` (`Vec::new_in`, `Vec::with_capacity_in`, `Vec::from_raw_parts_in`) und legt damit das Fundament für das Allocators-1.0-Ziel [4][5]. |
| **`core::mem::DropGuard`** | Neuer RAII-Helfer, der einen Wert und eine Closure umschließt (`DropGuard::new(val, | v | ...)`), `Deref`/`DerefMut` implementiert und die Aufräum-Closure bei jedem Verlassen des Gültigkeitsbereichs ausführt, sofern sie nicht ausdrücklich über `DropGuard::dismiss(guard)` deaktiviert wird, etwa für transaktionale Rollback-Muster [4][5]. |
| **`core::mem::conjure_zst`** | Eigene `unsafe fn conjure_zst<T>() -> T` zum sicheren Erzeugen bewohnbarer Typen ohne Größe (ZSTs), ohne ad-hoc-Muster wie `transmute(())` oder `MaybeUninit` [4][5]. |
| **Cargo-Abhängigkeits-Cooldowns (`min-publish-age`)** | Stabilisiert den Schutz der Lieferkette aus RFC 3923: Die Einstellung `global-min-publish-age = "3 days"` unter `[registry]` in `.cargo/config.toml` weist `cargo update` an, neu veröffentlichte Versionen auf `crates.io` zu überspringen, bis das Cooldown-Fenster abgelaufen ist (überschreibbar mit `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`) [4][5][6]. |
| **Cargo-Lints und Build-Verzeichnis-Layout** | Führt die Tabelle `[lints.cargo]` in `Cargo.toml` mit standardmäßig als Warnung ausgegebenem `cargo::unused_dependencies` ein und ordnet das Zwischenverzeichnis `build-dir` anhand der Hashes der Build-Schritte neu, um Cache-Kollisionen über `--features` und Git-Worktrees hinweg zu verhindern [4][5][6]. |
| **Plattform- und Standardbibliotheks-Updates** | Stuft `wasm32-wasip3` auf Tier 2 hoch (mit WASI SDK 34), aktualisiert die Standardbibliothek auf **Unicode 18.0.0**, stabilisiert `-Cprofile-sample-use` und `extern "custom"` und ergänzt `str::trim_prefix`, `str::trim_suffix`, `bool::toggle`, `Vec::from_fn` sowie `Box::map`/`Rc::map`/`Arc::map` [4][5]. |

## Governance und die Rust Foundation

Die technische Weiterentwicklung von Sprache, Compiler und Standardbibliothek wird von den **Rust-Projektteams** im öffentlichen **RFC-Verfahren** (Request for Comments) gesteuert, während die rechtliche, finanzielle, markenrechtliche und infrastrukturelle Betreuung durch **The Rust Foundation** erfolgt, eine 2021 gegründete unabhängige gemeinnützige Organisation [2].

Der Vorstand der Rust Foundation teilt sich die Stimmrechte gleichmäßig zwischen **Project Directors**, die aus dem Rust-Projekt gewählt werden, und **Member Directors**, die Unternehmen mit Platin- und Silber-Sponsoring vertreten [2]. Stand Ende 2026 halten folgende Personen die Vorstandssitze der Unternehmen: **Nell Shamrell-Harrington** (Vorstandsvorsitzende, Vertretung von Microsoft), **Jeffrey Vander Stoep** (Google / Android Security), **Andrew Wafaa** (Arm), **Predrag Gruevski** (OpenAI), **Jared Roesch** (NVIDIA), **Jess Wass** (Meta), **Jacob Creech** (Solana Foundation) und **Alexandru Radovici** (Vertreter der Silver-Mitglieder) [2]. Im Rahmen ihres **Strategieplans 2026–2028** betreibt die Foundation das Rust Innovation Lab, die Security Initiative (die die Härtung der Lieferkette von `crates.io` und automatisierte Malware-Prüfung unterstützt), die C++/Python-Interop-Initiative sowie Programme für Trusted Training [2][4].

## Häufig gestellte Fragen

### Was ist die aktuelle Version der Programmiersprache Rust im November 2026?

Die aktuelle stabile Version ist Rust 1.100.0, veröffentlicht am 12. November 2026. Stabilisiert wurden der Never-Typ (!), der Core-Trait std::alloc::Allocator für Box und Vec, core::mem::DropGuard, core::mem::conjure_zst, das Cargo-Lint für ungenutzte Abhängigkeiten sowie Cargo-Abhängigkeits-Cooldowns (min-publish-age). [1][4][5]

### Was ist der in Rust 1.100.0 stabilisierte Never-Typ (!)?

Der Never-Typ, geschrieben als '!', ist Rusts kanonischer unbewohnter Typ für Berechnungen, die nie einen Wert zurückgeben (etwa return, break, panic! oder std::process::exit). Nach zehn Jahren Entwicklung erlaubt Rust 1.100.0, '!' als beliebiges Typargument zu verwenden (etwa Result<T, !>), macht core::convert::Infallible zu einem Typalias für '!' und vereinheitlicht den Never-Type-Fallback in allen Rust-Editionen auf '!'. [4][5][7]

### Wie verbessern Cargo-Abhängigkeits-Cooldowns (min-publish-age) in Rust 1.100.0 die Sicherheit der Lieferkette?

Die in Rust 1.100.0 stabilisierte Funktion (RFC 3923) bewirkt: Wenn 'global-min-publish-age' (z. B. '3 days') in .cargo/config.toml gesetzt wird, ignoriert Cargos Dependency-Resolver neu veröffentlichte Paketversionen auf crates.io, bis diese so lange öffentlich verfügbar waren. So erhalten Sicherheitsscanner und die Community Zeit, schädliche Veröffentlichungen zu erkennen und zurückzuziehen. [4][5][6]

### Wie erreicht Rust Speichersicherheit ohne Garbage Collector?

Rust erzwingt zur Kompilierzeit ein Ownership- und Borrowing-Modell: Jeder Wert hat genau einen Eigentümer und wird automatisch freigegeben, sobald der Eigentümer seinen Gültigkeitsbereich verlässt. Referenzen müssen der Regel folgen, entweder beliebig viele unveränderliche Borrows (&T) oder genau einen veränderlichen Borrow (&mut T) zu haben, wobei die Lebensdauern statisch geprüft werden. [1][4]

### Was sind Rust-Editionen, und brechen sie die Kompatibilität zwischen Crates?

Rust-Editionen (2015, 2018, 2021 und 2024) sind optionale Konfigurationen pro Crate in Cargo.toml, die es erlauben, neue Schlüsselwörter oder Syntaxänderungen einzuführen, ohne bestehenden Code zu brechen. Editionen spalten das Ökosystem nicht, da alle in dieselbe interne Compiler-Repräsentation übersetzt werden und innerhalb eines Builds nahtlos zusammenarbeiten. [3]

## Zitierfähige Sätze

- Rust 1.100.0 wurde am 12. November 2026 veröffentlicht und stabilisierte den Never-Typ (!) in allen Typpositionen nach zehn Jahren und fünf früheren Stabilisierungsversuchen. [4][5][7]
- In Rust 1.100.0 wurde core::convert::Infallible zu einem Typalias für den Never-Typ (!), und der Never-Type-Fallback wurde in den Editionen 2015, 2018 und 2021 von () auf ! geändert, um der Edition 2024 zu entsprechen. [4][5]
- Rust 1.100.0 stabilisierte std::alloc::Allocator für Box und Vec, core::mem::DropGuard, core::mem::conjure_zst, die Unterstützung für Unicode 18.0.0 sowie die Hochstufung von wasm32-wasip3 auf Tier 2. [4][5]
- Cargo 1.100 führte das Lint [lints.cargo] unused_dependencies, ein neues nach Hashes organisiertes Layout für build-dir sowie min-publish-age-Abhängigkeits-Cooldowns (RFC 3923) ein. [4][5][6]
- Der Vorstand der Rust Foundation wird von Nell Shamrell-Harrington (Microsoft) geleitet und umfasst neben Project Directors aus dem Rust-Projekt Member Directors von Google, Arm, OpenAI, NVIDIA, Meta und der Solana Foundation. [2]

## Zeitleiste

- 2015-05-15: Rust 1.0.0 wird veröffentlicht und begründet die Abwärtskompatibilitätsgarantie „Stabilität ohne Stagnation“ sowie den Sechs-Wochen-Release-Zug. [3]
- 2018-12: Die Rust-2018-Edition erscheint und führt den optionalen Editionswechsel über Cargo ein. [3]
- 2021-02: Die Rust Foundation wird als unabhängige gemeinnützige Trägerorganisation für Sprache und Ökosystem gegründet. [2]
- 2026-09-25: Rust 1.100.0 wird vom Master-Branch in den Beta-Testkanal abgezweigt. [5]
- 2026-11-12: Rust 1.100.0 wird im Stable-Kanal veröffentlicht und stabilisiert den Never-Typ (!), std::alloc::Allocator, core::mem::DropGuard und Cargo-Abhängigkeits-Cooldowns (min-publish-age). [4][5][6]

## Quellen

1. Rust Programming Language Official Website (Version 1.100.0). The Rust Project. https://rust-lang.org/ (geprüft 2026-11-23; tier 3: official site)
2. About The Rust Foundation: Mission, 2026-2028 Strategy, and Board of Directors. The Rust Foundation. https://rustfoundation.org/about/ (geprüft 2026-11-23; tier 3: official site)
3. What are Editions? - The Rust Edition Guide. The Rust Project. https://doc.rust-lang.org/edition-guide/editions/index.html (geprüft 2026-11-23; tier 3: official site)
4. Announcing Rust 1.100.0. The Rust Release Team / Rust Blog. veröffentlicht 2026-11-12. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ (geprüft 2026-11-23; tier 3: official site)
5. Rust 1.100.0 Release Notes (rust-lang/rust). GitHub / The Rust Project. veröffentlicht 2026-11-12. https://github.com/rust-lang/rust/releases/tag/1.100.0 (geprüft 2026-11-23; tier 3: official site)
6. Cargo 1.100 Changelog (2026-11-12) - The Cargo Book. The Rust Project. veröffentlicht 2026-11-12. https://doc.rust-lang.org/cargo/CHANGELOG.html (geprüft 2026-11-23; tier 3: official site)
7. Rust 1.100 Released With The 'Never' Type Finally Stable. Phoronix. veröffentlicht 2026-11-12. https://www.phoronix.com/news/Rust-1.100-Released (geprüft 2026-11-23; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Rust (Programmiersprache)." Version ef9e537f, 2026-11-24. https://mimirwiki.com/de/wiki/rust-programming-language

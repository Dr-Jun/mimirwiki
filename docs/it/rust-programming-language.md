---
title: "Rust (linguaggio di programmazione)"
subtitle: "Linguaggio di programmazione di sistema multiparadigma che garantisce in fase di compilazione la sicurezza della memoria e dei thread, senza garbage collector"
canonical_url: https://mimirwiki.com/it/wiki/rust-programming-language
language: it
page_class: entity
revision_sha256: 1c51b77c9304db93114da04b848e808d6dde2b7708698ec6a65cc3dcf70b7422
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/rust-programming-language.md
  txt: https://mimirwiki.com/it/wiki/rust-programming-language.txt
  json: https://mimirwiki.com/it/wiki/rust-programming-language.json
  jsonld: https://mimirwiki.com/it/wiki/rust-programming-language.jsonld
translations:
  en: https://mimirwiki.com/wiki/rust-programming-language
  ko: https://mimirwiki.com/ko/wiki/rust-programming-language
  ja: https://mimirwiki.com/ja/wiki/rust-programming-language
  zh: https://mimirwiki.com/zh/wiki/rust-programming-language
  es: https://mimirwiki.com/es/wiki/rust-programming-language
  de: https://mimirwiki.com/de/wiki/rust-programming-language
  fr: https://mimirwiki.com/fr/wiki/rust-programming-language
  pt: https://mimirwiki.com/pt/wiki/rust-programming-language
  ru: https://mimirwiki.com/ru/wiki/rust-programming-language
  hi: https://mimirwiki.com/hi/wiki/rust-programming-language
  ar: https://mimirwiki.com/ar/wiki/rust-programming-language
---

# Rust (linguaggio di programmazione)

> Il 12 novembre 2026 il Rust Release Team ha pubblicato la versione stabile Rust 1.100.0, una release di rilievo nel ciclo di rilasci ogni sei settimane. Dopo 10 anni e cinque precedenti tentativi di stabilizzazione, Rust 1.100.0 stabilizza il tipo never (!) in tutte le posizioni di tipo. Core::convert::Infallible diventa un alias di tipo per ! e il fallback del tipo never è impostato a ! in tutte le edizioni. Sono stabilizzati inoltre il trait core Allocator (std::alloc::Allocator per Box e Vec), core::mem::DropGuard, core::mem::conjure_zst, il controllo unused_dependencies della sezione [lints.cargo] di Cargo, un nuovo layout intermedio della build-dir e i cooldown delle dipendenze di Cargo (global-min-publish-age).

Rust è un linguaggio di programmazione di sistema compilato, multiparadigma e di uso generale, ideato originariamente da Graydon Hoare presso Mozilla Research nel 2006. La versione 1.0 è stata rilasciata nel maggio 2015 e, dal febbraio 2021, il progetto è gestito dalla Rust Foundation, un'organizzazione senza scopo di lucro. Grazie a un sistema di tipi basato su ownership, borrowing e lifetime, applicato in fase di compilazione senza garbage collector né runtime obbligatorio, Rust impedisce errori di sicurezza della memoria (come la dereferenziazione di puntatori nulli o pendenti e i buffer overflow) e le data race nel codice concorrente.

**Noto anche come:** Rust, rust-lang, rustc, Cargo, Rust 1.100.0

## Fatti chiave

- **Organizzazione di riferimento:** Rust Foundation (organizzazione senza scopo di lucro 501(c)(6); presidente del consiglio Nell Shamrell-Harrington) (al 2026-11-23) [2]
- **Ultima versione stabile:** Rust 1.100.0 (rilasciata il 12 novembre 2026) (al 2026-11-12) [4]
- **Edizioni del linguaggio:** Rust 2015, Rust 2018, Rust 2021 e Rust 2024 [3]
- **Principali novità della 1.100.0:** Stabilizzazione del tipo never (!), dell'API std::alloc::Allocator, di DropGuard e di min-publish-age in Cargo (al 2026-11-12) [4]

## Dati essenziali

- **Progettista originale:** Graydon Hoare (originariamente sostenuto da Mozilla Research) [1]
- **Gestore:** La Rust Foundation e i Rust Project Teams [2]
- **Prima versione stabile (1.0.0):** 15 maggio 2015 [3]
- **Versione stabile attuale:** 1.100.0 (12 novembre 2026) [4]
- **Cadenza di rilascio:** Modello a treno di sei settimane (Nightly → Beta → Stable) [4]
- **Gestore di pacchetti e registro:** Cargo / crates.io (installer della toolchain: rustup) [1]
- **Sistema dei tipi:** Statico, forte, con ownership e borrowing affini, tipi algebrici e trait [1]
- **Licenze:** Doppia licenza Apache License 2.0 e MIT License [1]

## Panoramica, modello di ownership ed ecosistema degli strumenti

Rust è un linguaggio di programmazione di sistema a tipizzazione statica, progettato attorno al principio di **'stabilità senza stagnazione'**, che consente agli sviluppatori di scrivere software a basso livello, bare-metal e altamente concorrente con garanzie di sicurezza della memoria in fase di compilazione [1][3]. A differenza dei linguaggi gestiti che si affidano alla garbage collection tracciante (come Java o Go) o dei tradizionali linguaggi di sistema che delegano interamente la gestione manuale della memoria al programmatore (come C e C++), Rust impone una gestione deterministica delle risorse (RAII) tramite il suo **sistema di ownership e il borrow checker** [1][4]: - Ogni valore in Rust ha un'unica variabile proprietaria e il valore viene rilasciato automaticamente tramite la sua implementazione `Drop` quando il proprietario esce dal proprio ambito [4]. - I riferimenti seguono una rigida regola di alias-xor-mutabilità: in ogni punto dell'esecuzione, il codice può detenere un numero qualsiasi di riferimenti immutabili (`&T`) oppure esattamente un riferimento mutabile (`&mut T`). I riferimenti sono garantiti staticamente, tramite le lifetime, a non sopravvivere mai al valore a cui puntano [1]. - Le operazioni a basso livello che il compilatore non può verificare staticamente, come la dereferenziazione di puntatori grezzi, le chiamate FFI o la creazione di token a dimensione zero tramite `std::mem::conjure_zst`, devono essere incapsulate esplicitamente in blocchi `unsafe` [4].

Rust include una toolchain integrata di prima parte gestita tramite **`rustup`**, che comprende il compilatore basato su LLVM (**`rustc`**), il sistema di build e il gestore di pacchetti (**`Cargo`**), il registro pubblico dei pacchetti (**`crates.io`**), il generatore di documentazione (**`rustdoc`**), il linter (**`Clippy`**) e il formattatore del codice (**`rustfmt`**) [1][4].

## Ciclo di rilascio a sei settimane ed edizioni del linguaggio

Dal rilascio di **Rust 1.0.0** nel maggio 2015, il progetto Rust opera con un rapido modello di rilascio a **cicli di sei settimane** su tre canali: **Nightly** (compilato ogni giorno dal ramo `main` con flag sperimentali `-Z`), **Beta** (ramificato ogni sei settimane per i test di regressione, preceduto da una 'No Tools Breakage Week') e **Stable** [3][4][5].

Per far evolvere sintassi e convenzioni, come l'introduzione di nuove parole chiave riservate quali `async` e `await` o la modifica delle regole di fallback dell'inferenza dei tipi, senza interrompere le codebase esistenti, Rust utilizza **Edizioni** opt-in (`edition = "2015"`, `"2018"`, `"2021"` e `"2024"` in `Cargo.toml`) [3][4]. Le edizioni non frammentano l'ecosistema: tutte vengono compilate nelle stesse rappresentazioni intermedie interne del compilatore (HIR/MIR), il che permette a un crate compilato con Rust 2015 di collegarsi e interoperare senza problemi con dipendenze compilate con Rust 2024 [3]. La migrazione automatica tra edizioni è fornita tramite `cargo fix --edition` [3].

## Versione di riferimento Rust 1.100.0 (12 novembre 2026)

Il **12 novembre 2026** il Rust Release Team ha pubblicato **Rust 1.100.0** (ramificata dal master il 25 settembre 2026), introducendo diverse funzionalità attese da tempo relative al linguaggio, alla libreria standard e alla sicurezza della supply chain di Cargo [4][5][6]:

| Funzionalità / Componente | Sintesi della stabilizzazione in Rust 1.100.0 |
| --- | --- |
| **Il tipo never (`!`)** | Stabilizzato dopo 10 anni e 5 tentativi precedenti. `!` è il tipo canonico non abitato per i calcoli divergenti (`return`, `break`, `panic!`, `std::process::exit`), con coercizione automatica da never a qualsiasi tipo. `!` ora può essere usato in posizioni di tipo arbitrarie (ad esempio `Result<T, !>`), `core::convert::Infallible` è un alias di tipo per `!` e il fallback del tipo never è unificato a `!` in tutte le edizioni (2015, 2018, 2021 e 2024) [4][5][7]. |
| **API Allocator personalizzata (`std::alloc::Allocator`)** | Stabilizza il trait core `Allocator` insieme a `Global`, `System` e ai costruttori e accessori per allocatori personalizzati di `Box` (`Box::new_in`, `Box::from_raw_in`, `Box::allocator`) e `Vec` (`Vec::new_in`, `Vec::with_capacity_in`, `Vec::from_raw_parts_in`), gettando le basi dell'obiettivo Allocators 1.0 [4][5]. |
| **`core::mem::DropGuard`** | Nuovo helper RAII che racchiude un valore e una closure (`DropGuard::new(val, | v | ...)`), implementa `Deref`/`DerefMut` ed esegue la closure di pulizia a ogni uscita dall'ambito, a meno che non venga disattivato esplicitamente tramite `DropGuard::dismiss(guard)` per i pattern di rollback transazionale [4][5]. |
| **`core::mem::conjure_zst`** | `unsafe fn conjure_zst<T>() -> T` dedicata alla materializzazione sicura di tipi a dimensione zero (ZST) abitati, senza ricorrere a `transmute(())` o a pattern `MaybeUninit` ad hoc [4][5]. |
| **Cooldown delle dipendenze di Cargo (`min-publish-age`)** | Stabilizza la protezione della supply chain prevista dalla RFC 3923: impostando `global-min-publish-age = "3 days"` sotto `[registry]` in `.cargo/config.toml`, `cargo update` salta le versioni appena pubblicate su `crates.io` fino al termine della finestra di cooldown (sovrascrivibile tramite `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`) [4][5][6]. |
| **Lint di Cargo e layout della build-dir** | Introduce la tabella `[lints.cargo]` in `Cargo.toml` con `cargo::unused_dependencies` attivo di default come avviso, e riorganizza il layout della directory intermedia `build-dir` attorno agli hash dei passaggi di build, per evitare collisioni di cache tra `--features` e worktree Git [4][5][6]. |
| **Aggiornamenti di piattaforma e libreria standard** | Promuove `wasm32-wasip3` a Tier 2 (con WASI SDK 34), aggiorna la libreria standard a **Unicode 18.0.0**, stabilizza `-Cprofile-sample-use` ed `extern "custom"`, e aggiunge `str::trim_prefix`, `str::trim_suffix`, `bool::toggle`, `Vec::from_fn` e `Box::map`/`Rc::map`/`Arc::map` [4][5]. |

## Governance e Rust Foundation

L'evoluzione tecnica del linguaggio, del compilatore e della libreria standard è governata dai **Rust Project Teams** attraverso il processo pubblico delle **Request for Comments (RFC)**, mentre gli aspetti legali, finanziari, di marchio e di infrastruttura sono gestiti dalla **Rust Foundation**, un'organizzazione indipendente senza scopo di lucro istituita nel 2021 [2].

Il consiglio di amministrazione della Rust Foundation prevede una rappresentanza di voto paritetica tra i **Project Directors** (direttori di progetto), eletti dal Rust Project, e i **Member Directors** (amministratori in rappresentanza dei membri), che rappresentano gli sponsor aziendali Platinum e Silver [2]. Alla fine del 2026, i seggi aziendali sono occupati da **Nell Shamrell-Harrington** (presidente del consiglio, in rappresentanza di Microsoft), **Jeffrey Vander Stoep** (Google / Android Security), **Andrew Wafaa** (Arm), **Predrag Gruevski** (OpenAI), **Jared Roesch** (NVIDIA), **Jess Wass** (Meta), **Jacob Creech** (Solana Foundation) e **Alexandru Radovici** (rappresentante dei membri Silver) [2]. Nell'ambito del **Piano strategico 2026-2028**, la Foundation gestisce il Rust Innovation Lab, la Security Initiative (a sostegno del rafforzamento della supply chain di `crates.io` e della scansione automatica dei malware), la C++/Python Interop Initiative e i programmi Trusted Training [2][4].

## Domande frequenti

### Qual è l'ultima versione del linguaggio di programmazione Rust a novembre 2026?

L'ultima versione stabile è Rust 1.100.0, rilasciata il 12 novembre 2026. Ha stabilizzato il tipo never (!), il trait core std::alloc::Allocator per Box e Vec, core::mem::DropGuard, core::mem::conjure_zst, il lint per le dipendenze inutilizzate di Cargo e i cooldown delle dipendenze di Cargo (min-publish-age). [1][4][5]

### Che cos'è il tipo never (!) stabilizzato in Rust 1.100.0?

Il tipo never, scritto '!', è il tipo canonico non abitato di Rust che rappresenta i calcoli che non restituiscono mai un valore (come return, break, panic! o std::process::exit). Dopo 10 anni di sviluppo, Rust 1.100.0 consente di usare '!' come argomento di qualsiasi tipo (ad esempio Result<T, !>), rende core::convert::Infallible un alias di tipo per '!' e unifica il fallback del tipo never a '!' in tutte le edizioni di Rust. [4][5][7]

### In che modo i cooldown delle dipendenze di Cargo (min-publish-age) migliorano la sicurezza della supply chain in Rust 1.100.0?

Stabilizzati in Rust 1.100.0 (RFC 3923), se si configura 'global-min-publish-age' (ad esempio '3 days') in .cargo/config.toml, il resolver delle dipendenze di Cargo ignora le versioni dei pacchetti appena pubblicate su crates.io finché non sono rimaste pubbliche per quella durata. Così gli strumenti di sicurezza e la comunità hanno il tempo di individuare e ritirare eventuali release malevole. [4][5][6]

### Come fa Rust a garantire la sicurezza della memoria senza garbage collector?

Rust applica in fase di compilazione un modello di ownership e borrowing: ogni valore ha un unico proprietario ed è rilasciato automaticamente quando il proprietario esce dall'ambito, mentre i riferimenti devono rispettare la regola per cui sono ammessi più prestiti immutabili (&T) oppure un unico prestito mutabile (&mut T), con lifetime verificate staticamente. [1][4]

### Che cosa sono le Edizioni di Rust e interrompono la compatibilità tra crate?

Le Edizioni di Rust (2015, 2018, 2021 e 2024) sono configurazioni opt-in per singolo crate, definite in Cargo.toml, che permettono a Rust di introdurre nuove parole chiave o modifiche di sintassi senza rompere il codice esistente. Le edizioni non frammentano l'ecosistema, perché tutte vengono compilate nella stessa rappresentazione interna del compilatore e interoperano senza problemi nella stessa build. [3]

## Frasi citabili

- Rust 1.100.0 è stato rilasciato il 12 novembre 2026, stabilizzando il tipo never (!) in tutte le posizioni di tipo dopo 10 anni e cinque precedenti tentativi di stabilizzazione. [4][5][7]
- In Rust 1.100.0, core::convert::Infallible è diventato un alias di tipo per il tipo never (!), e il fallback del tipo never è passato da () a ! nelle edizioni 2015, 2018 e 2021, per allinearsi all'edizione 2024. [4][5]
- Rust 1.100.0 ha stabilizzato std::alloc::Allocator per Box e Vec, core::mem::DropGuard, core::mem::conjure_zst, il supporto a Unicode 18.0.0 e la promozione a Tier 2 di wasm32-wasip3. [4][5]
- Cargo 1.100 ha introdotto il lint unused_dependencies della sezione [lints.cargo], un nuovo layout della build-dir organizzato per hash e i cooldown delle dipendenze min-publish-age (RFC 3923). [4][5][6]
- Il consiglio di amministrazione della Rust Foundation è presieduto da Nell Shamrell-Harrington (Microsoft) e include amministratori in rappresentanza dei membri di Google, Arm, OpenAI, NVIDIA, Meta e della Solana Foundation, oltre ai direttori eletti dal Rust Project. [2]

## Cronologia

- 2015-05-15: Viene rilasciato Rust 1.0.0, che introduce la garanzia di compatibilità retroattiva 'stabilità senza stagnazione' e il ciclo di rilascio a sei settimane. [3]
- 2018-12: Viene lanciata l'edizione Rust 2018, che introduce in Cargo il meccanismo opt-in di migrazione tra edizioni. [3]
- 2021-02: Viene istituita la Rust Foundation come ente gestore indipendente senza scopo di lucro per il linguaggio Rust e il suo ecosistema. [2]
- 2026-09-25: Rust 1.100.0 viene ramificato dal master nel canale di test beta. [5]
- 2026-11-12: Rust 1.100.0 viene rilasciato sul canale stabile, stabilizzando il tipo never (!), std::alloc::Allocator, core::mem::DropGuard e i cooldown delle dipendenze min-publish-age di Cargo. [4][5][6]

## Fonti

1. Rust Programming Language Official Website (Version 1.100.0). The Rust Project. https://rust-lang.org/ (verificato 2026-11-23; tier 3: official site)
2. About The Rust Foundation: Mission, 2026-2028 Strategy, and Board of Directors. The Rust Foundation. https://rustfoundation.org/about/ (verificato 2026-11-23; tier 3: official site)
3. What are Editions? - The Rust Edition Guide. The Rust Project. https://doc.rust-lang.org/edition-guide/editions/index.html (verificato 2026-11-23; tier 3: official site)
4. Announcing Rust 1.100.0. The Rust Release Team / Rust Blog. pubblicato 2026-11-12. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ (verificato 2026-11-23; tier 3: official site)
5. Rust 1.100.0 Release Notes (rust-lang/rust). GitHub / The Rust Project. pubblicato 2026-11-12. https://github.com/rust-lang/rust/releases/tag/1.100.0 (verificato 2026-11-23; tier 3: official site)
6. Cargo 1.100 Changelog (2026-11-12) - The Cargo Book. The Rust Project. pubblicato 2026-11-12. https://doc.rust-lang.org/cargo/CHANGELOG.html (verificato 2026-11-23; tier 3: official site)
7. Rust 1.100 Released With The 'Never' Type Finally Stable. Phoronix. pubblicato 2026-11-12. https://www.phoronix.com/news/Rust-1.100-Released (verificato 2026-11-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Rust (linguaggio di programmazione)." Versione 1c51b77c, 2026-11-24. https://mimirwiki.com/it/wiki/rust-programming-language

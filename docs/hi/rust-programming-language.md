---
title: "Rust (प्रोग्रामिंग भाषा)"
subtitle: "बहु-प्रतिमान (multi-paradigm) सिस्टम प्रोग्रामिंग भाषा, जो कचरा संग्रहक (garbage collector) के बिना संकलन-समय (compile-time) पर मेमोरी सुरक्षा और थ्रेड सुरक्षा लागू करती है"
canonical_url: https://mimirwiki.com/hi/wiki/rust-programming-language
language: hi
page_class: entity
revision_sha256: 275a29b64c5b06e37bb0c7e9de91df04491689d81fd481955fd212a7db915f9a
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/rust-programming-language.md
  txt: https://mimirwiki.com/hi/wiki/rust-programming-language.txt
  json: https://mimirwiki.com/hi/wiki/rust-programming-language.json
  jsonld: https://mimirwiki.com/hi/wiki/rust-programming-language.jsonld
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
  it: https://mimirwiki.com/it/wiki/rust-programming-language
  ar: https://mimirwiki.com/ar/wiki/rust-programming-language
---

# Rust (प्रोग्रामिंग भाषा)

> 12 नवंबर 2026 को, Rust Release Team ने अपनी छह-सप्ताह की release train के अंतर्गत मील का पत्थर Rust 1.100.0 स्थिर रिलीज़ जारी की। 10 वर्षों और पाँच पूर्व स्थिरीकरण प्रयासों के बाद, Rust 1.100.0 ने never type (!) को सभी type स्थितियों में स्थिर किया (core::convert::Infallible को ! का type alias बनाते हुए और सभी editions में never-type fallback को ! पर सेट करते हुए)। साथ ही इसने core Allocator trait (Box और Vec के लिए std::alloc::Allocator), core::mem::DropGuard, core::mem::conjure_zst, Cargo की [lints.cargo] unused_dependencies जाँच, एक नया मध्यवर्ती build-dir लेआउट, और Cargo dependency cooldowns (global-min-publish-age) को स्थिर किया।

Rust एक सामान्य-उद्देश्य, बहु-प्रतिमान, संकलित सिस्टम प्रोग्रामिंग भाषा है, जिसे मूल रूप से ग्रेडन होयर (Graydon Hoare) ने 2006 में Mozilla Research में डिज़ाइन किया था। इसका संस्करण 1.0 मई 2015 में जारी हुआ, और फ़रवरी 2021 से इसका संरक्षण गैर-लाभकारी संस्था Rust Foundation कर रही है। स्वामित्व (ownership), उधार (borrowing) और जीवनकाल (lifetime) प्रकार-प्रणाली के माध्यम से, जो बिना कचरा संग्रहक या अनिवार्य रनटाइम के संकलन-समय पर लागू होती है, Rust concurrent कोड में मेमोरी-सुरक्षा दोषों (जैसे null/dangling pointer dereference और buffer overflow) तथा data race को रोकती है।

**अन्य नाम:** रस्ट, rust-lang, rustc, कार्गो, रस्ट 1.100.0

## मुख्य तथ्य

- **संरक्षक संगठन:** The Rust Foundation (501(c)(6) गैर-लाभकारी संस्था; बोर्ड अध्यक्ष Nell Shamrell-Harrington) (स्थिति 2026-11-23) [2]
- **नवीनतम स्थिर रिलीज़:** Rust 1.100.0 (12 नवंबर 2026 को जारी) (स्थिति 2026-11-12) [4]
- **भाषा संस्करण (Editions):** Rust 2015, Rust 2018, Rust 2021, और Rust 2024 [3]
- **1.100.0 की प्रमुख विशेषताएँ:** स्थिर की गई never type (!), std::alloc::Allocator API, DropGuard, Cargo min-publish-age (स्थिति 2026-11-12) [4]

## बुनियादी जानकारी

- **मूल डिज़ाइनर:** ग्रेडन होयर (Graydon Hoare), जिन्हें मूल रूप से Mozilla Research ने प्रायोजित किया था [1]
- **संरक्षक:** The Rust Foundation और The Rust Project Teams [2]
- **पहली स्थिर रिलीज़ (1.0.0):** 15 मई 2015 [3]
- **वर्तमान स्थिर रिलीज़:** 1.100.0 (12 नवंबर 2026) [4]
- **रिलीज़ अंतराल:** छह-सप्ताह की train मॉडल (Nightly -> Beta -> Stable) [4]
- **पैकेज प्रबंधक और रजिस्ट्री:** Cargo / crates.io (टूलचेन इंस्टॉलर: rustup) [1]
- **प्रकार प्रणाली:** स्थिर (static), मज़बूत (strong), affine स्वामित्व और उधार, बीजगणितीय डेटा प्रकार (algebraic data types), traits [1]
- **लाइसेंस:** Apache License 2.0 और MIT License के अंतर्गत दोहरे-लाइसेंस प्राप्त [1]

## अवलोकन, स्वामित्व मॉडल और टूलिंग इकोसिस्टम

Rust एक स्थिर-प्रकार वाली सिस्टम प्रोग्रामिंग भाषा है, जो **'stability without stagnation'** (ठहराव के बिना स्थिरता) के सिद्धांत पर बनाई गई है। यह डेवलपर्स को संकलन-समय मेमोरी सुरक्षा की गारंटी के साथ निम्न-स्तरीय, bare-metal और उच्च-concurrency सॉफ़्टवेयर लिखने में सक्षम बनाती है [1][3]। Java या Go जैसी tracing garbage collection पर निर्भर managed भाषाओं से, या C और C++ जैसी पारंपरिक सिस्टम भाषाओं से भिन्न, जो मेमोरी प्रबंधन पूरी तरह प्रोग्रामर पर छोड़ देती हैं, Rust अपने **स्वामित्व और borrow checker** के माध्यम से नियतात्मक संसाधन प्रबंधन (RAII) लागू करती है [1][4]: - Rust में हर value का एक ही owner variable होता है, और owner के scope से बाहर जाने पर value अपने `Drop` implementation के माध्यम से स्वतः drop हो जाती है [4]। - References एक सख़्त aliasing-xor-mutability नियम का पालन करते हैं: execution के किसी भी बिंदु पर, कोड या तो कितने भी immutable references (`&T`) रख सकता है या ठीक एक mutable reference (`&mut T`), और lifetimes के माध्यम से सांख्यिकीय रूप से गारंटी दी जाती है कि references अपने referent से अधिक जीवित नहीं रहेंगे [1]। - ऐसे निम्न-स्तरीय संचालन, जिन्हें compiler सांख्यिकीय रूप से सत्यापित नहीं कर सकता, जैसे raw pointer dereference, FFI calls, या `std::mem::conjure_zst` के माध्यम से zero-sized marker tokens बनाना, स्पष्ट रूप से `unsafe` blocks के भीतर संलग्न होने चाहिए [4]।

Rust **`rustup`** द्वारा प्रबंधित एक एकीकृत प्रथम-पक्ष टूलचेन के साथ आती है, जिसमें LLVM-आधारित compiler (**`rustc`**), build system और package manager (**`Cargo`**), सार्वजनिक package registry (**`crates.io`**), documentation generator (**`rustdoc`**), linter (**`Clippy`**), और code formatter (**`rustfmt`**) शामिल हैं [1][4]।

## छह-सप्ताह की Release Train और Edition प्रणाली

**Rust 1.0.0** के मई 2015 में जारी होने के बाद से, Rust परियोजना तीन चैनलों में एक तेज़ **छह-सप्ताह की train release मॉडल** चला रही है: **Nightly** (`main` branch से प्रतिदिन experimental `-Z` flags के साथ बनाया जाता है), **Beta** (regression testing के लिए हर छह सप्ताह में branch किया जाता है, जिससे पहले 'No Tools Breakage Week' आता है), और **Stable** [3][4][5]।

सिंटैक्स और idioms को विकसित करने के लिए, जैसे नए reserved keywords `async` और `await` का परिचय देना या type-inference fallback नियमों को बदलना, मौजूदा codebases को तोड़े बिना, Rust opt-in **Editions** का उपयोग करती है (`Cargo.toml` में `edition = "2015"`, `"2018"`, `"2021"`, और `"2024"`) [3][4]। Editions ecosystem को विभाजित नहीं करतीं: सभी editions एक ही आंतरिक compiler intermediate representations (HIR/MIR) में संकलित होती हैं, जिससे Rust 2015 पर संकलित crate, Rust 2024 पर संकलित dependencies के साथ सहजता से link और interoperate कर सकता है [3]। Editions के बीच स्वचालित migration `cargo fix --edition` के माध्यम से उपलब्ध है [3]।

## Rust 1.100.0 मील का पत्थर रिलीज़ (12 नवंबर 2026)

**12 नवंबर 2026** को, Rust Release Team ने **Rust 1.100.0** प्रकाशित किया (25 सितंबर 2026 को master से branch किया गया), जो कई लंबे समय से प्रतीक्षित भाषा, standard library और Cargo supply-chain सुरक्षा सुविधाएँ लाता है [4][5][6]:

| सुविधा / घटक | Rust 1.100.0 में स्थिरीकरण का सारांश |
| --- | --- |
| **Never Type (`!`)** | 10 वर्षों और 5 पूर्व प्रयासों के बाद स्थिर। `!` diverging computations (`return`, `break`, `panic!`, `std::process::exit`) के लिए canonical uninhabited type है, जिसमें स्वतः never-से-किसी-भी-type में coercion होता है। `!` अब मनमाने type स्थानों में नामित किया जा सकता है (जैसे `Result<T, !>`), `core::convert::Infallible` अब `!` का type alias है, और never-type fallback सभी editions (2015, 2018, 2021, और 2024) में `!` पर एकीकृत है [4][5][7]। |
| **Custom Allocator API (`std::alloc::Allocator`)** | core `Allocator` trait को `Global`, `System`, और `Box` (`Box::new_in`, `Box::from_raw_in`, `Box::allocator`) तथा `Vec` (`Vec::new_in`, `Vec::with_capacity_in`, `Vec::from_raw_parts_in`) के लिए custom-allocator constructors/accessors के साथ स्थिर करता है, जो Allocators 1.0 लक्ष्य की नींव रखता है [4][5]। |
| **`core::mem::DropGuard`** | नया RAII helper, जो एक value और एक closure को लपेटता है (`DropGuard::new(val, | v | ...)`), `Deref`/`DerefMut` implement करता है और हर scope exit पर cleanup closure चलाता है, जब तक `DropGuard::dismiss(guard)` के माध्यम से स्पष्ट रूप से निष्क्रिय न किया जाए, transactional rollback patterns के लिए [4][5]। |
| **`core::mem::conjure_zst`** | समर्पित `unsafe fn conjure_zst<T>() -> T`, जो ad-hoc `transmute(())` या `MaybeUninit` patterns के बिना inhabited zero-sized types (ZSTs) को सुरक्षित रूप से उत्पन्न करता है [4][5]। |
| **Cargo Dependency Cooldowns (`min-publish-age`)** | RFC 3923 supply-chain सुरक्षा को स्थिर करता है: `.cargo/config.toml` में `[registry]` के अंतर्गत `global-min-publish-age = "3 days"` सेट करने से `cargo update` को cooldown अवधि पूरी होने तक नए प्रकाशित `crates.io` versions छोड़ने का निर्देश मिलता है (`CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow` से ओवरराइड योग्य) [4][5][6]। |
| **Cargo Lints और Build-Dir Layout** | `Cargo.toml` में `[lints.cargo]` table प्रस्तुत करता है, जिसमें डिफ़ॉल्ट रूप से warn करने वाला `cargo::unused_dependencies` है, और `--features` तथा Git worktrees में cache collisions रोकने के लिए build-step hashes के आधार पर मध्यवर्ती `build-dir` directory layout को पुनर्गठित करता है [4][5][6]। |
| **Platform और Standard Library अपडेट** | `wasm32-wasip3` को WASI SDK 34 के साथ Tier 2 में बढ़ाता है, standard library को **Unicode 18.0.0** में अपडेट करता है, `-Cprofile-sample-use` और `extern "custom"` को स्थिर करता है, और `str::trim_prefix`, `str::trim_suffix`, `bool::toggle`, `Vec::from_fn`, तथा `Box::map`/`Rc::map`/`Arc::map` जोड़ता है [4][5]। |

## शासन और The Rust Foundation

भाषा, compiler और standard library का तकनीकी विकास **Rust Project Teams** द्वारा सार्वजनिक Request for Comments (**RFC**) प्रक्रिया के माध्यम से शासित होता है, जबकि कानूनी, वित्तीय, trademark और infrastructure संरक्षण **The Rust Foundation** द्वारा प्रबंधित होता है, जो 2021 में स्थापित एक स्वतंत्र गैर-लाभकारी संगठन है [2]।

The Rust Foundation के Board of Directors में Rust Project से चुने गए **Project Directors** और कॉर्पोरेट Platinum और Silver प्रायोजकों का प्रतिनिधित्व करने वाले **Member Directors** के बीच समान मताधिकार है [2]। 2026 के अंत तक, कॉर्पोरेट board सीटें **Nell Shamrell-Harrington** (Board Chair, Microsoft का प्रतिनिधित्व), **Jeffrey Vander Stoep** (Google / Android Security), **Andrew Wafaa** (Arm), **Predrag Gruevski** (OpenAI), **Jared Roesch** (NVIDIA), **Jess Wass** (Meta), **Jacob Creech** (Solana Foundation), और **Alexandru Radovici** (Silver Member Representative) के पास हैं [2]। अपनी **2026-2028 Strategic Plan** के तहत, Foundation Rust Innovation Lab, Security Initiative (जो `crates.io` supply-chain को मज़बूत करने और स्वचालित malware scanning का समर्थन करती है), C++/Python Interop Initiative, और Trusted Training कार्यक्रम संचालित करती है [2][4]।

## अक्सर पूछे जाने वाले प्रश्न

### नवंबर 2026 तक Rust programming language का नवीनतम संस्करण कौन सा है?

नवीनतम स्थिर संस्करण Rust 1.100.0 है, जो 12 नवंबर 2026 को जारी हुआ। इसने never type (!), Box और Vec के लिए core std::alloc::Allocator trait, core::mem::DropGuard, core::mem::conjure_zst, Cargo unused-dependency linting, और Cargo dependency cooldowns (min-publish-age) को स्थिर किया। [1][4][5]

### Rust 1.100.0 में स्थिर की गई never type (!) क्या है?

Never type, जिसे '!' लिखा जाता है, Rust का canonical uninhabited type है, जो ऐसी computations को दर्शाता है जो कभी value वापस नहीं करतीं (जैसे return, break, panic!, या std::process::exit)। 10 वर्षों के विकास के बाद, Rust 1.100.0 '!' को किसी भी type argument में नामित करने की अनुमति देता है (जैसे Result<T, !>), core::convert::Infallible को '!' का type alias बनाता है, और सभी Rust editions में never-type fallback को '!' पर एकीकृत करता है। [4][5][7]

### Rust 1.100.0 में Cargo dependency cooldowns (min-publish-age) supply-chain सुरक्षा को कैसे बेहतर बनाते हैं?

Rust 1.100.0 में स्थिर (RFC 3923), `.cargo/config.toml` में 'global-min-publish-age' (जैसे '3 days') सेट करने से Cargo का dependency resolver crates.io पर नए प्रकाशित package versions को तब तक अनदेखा करता है जब तक वे उतनी अवधि तक सार्वजनिक न रहे हों। इससे security scanners और समुदाय को दुर्भावनापूर्ण releases का पता लगाने और उन्हें वापस लेने (yank) का समय मिलता है। [4][5][6]

### Rust garbage collector के बिना मेमोरी सुरक्षा कैसे प्राप्त करता है?

Rust संकलन-समय पर स्वामित्व और borrowing मॉडल लागू करता है: हर value का एक ही owner होता है और owner के scope छोड़ते ही वह स्वतः drop हो जाती है, और references को या तो कई immutable borrows (&T) या एक mutable borrow (&mut T) के नियम का पालन करना होता है, जिसके lifetimes सांख्यिकीय रूप से सत्यापित होते हैं। [1][4]

### Rust Editions क्या हैं और क्या वे crates के बीच compatibility तोड़ते हैं?

Rust Editions (2015, 2018, 2021, और 2024) Cargo.toml में प्रति-crate opt-in कॉन्फ़िगरेशन हैं, जो मौजूदा कोड को तोड़े बिना Rust को नए keywords या सिंटैक्स परिवर्तन लाने देते हैं। Editions ecosystem को विभाजित नहीं करतीं, क्योंकि सभी editions एक ही आंतरिक compiler representation में संकलित होती हैं और एक ही build के भीतर सहजता से interoperate करती हैं। [3]

## उद्धृत करने योग्य वाक्य

- Rust 1.100.0 12 नवंबर 2026 को जारी हुआ, जिसने 10 वर्षों और पाँच पूर्व स्थिरीकरण प्रयासों के बाद सभी type स्थितियों में never type (!) को स्थिर किया। [4][5][7]
- Rust 1.100.0 में core::convert::Infallible '!' का type alias बन गया, और never-type fallback को editions 2015, 2018 और 2021 में () से ! में बदला गया ताकि edition 2024 से मेल हो। [4][5]
- Rust 1.100.0 ने Box और Vec के लिए std::alloc::Allocator, core::mem::DropGuard, core::mem::conjure_zst, Unicode 18.0.0 समर्थन, और wasm32-wasip3 के लिए Tier 2 पदोन्नति को स्थिर किया। [4][5]
- Cargo 1.100 ने [lints.cargo] unused_dependencies lint, एक नया hash-आधारित build-dir directory layout, और min-publish-age dependency cooldowns (RFC 3923) पेश किए। [4][5][6]
- The Rust Foundation के Board of Directors का नेतृत्व Nell Shamrell-Harrington (Microsoft) के पास है, और इसमें Google, Arm, OpenAI, NVIDIA, Meta और Solana Foundation के member directors के साथ-साथ Rust Project directors शामिल हैं। [2]

## समयरेखा

- 2015-05-15: Rust 1.0.0 जारी हुआ, जिसने 'stability without stagnation' backward-compatibility गारंटी और छह-सप्ताह की release train स्थापित की। [3]
- 2018-12: Rust 2018 Edition लॉन्च हुआ, जिसने Cargo में opt-in edition migration तंत्र पेश किया। [3]
- 2021-02: The Rust Foundation भाषा और इकोसिस्टम के स्वतंत्र गैर-लाभकारी संरक्षक के रूप में स्थापित हुआ। [2]
- 2026-09-25: Rust 1.100.0 master से beta testing channel में branch हुआ। [5]
- 2026-11-12: Rust 1.100.0 stable channel पर जारी हुआ, जिसने never type (!), std::alloc::Allocator, core::mem::DropGuard, और Cargo min-publish-age dependency cooldowns को स्थिर किया। [4][5][6]

## स्रोत

1. Rust Programming Language Official Website (Version 1.100.0). The Rust Project. https://rust-lang.org/ (जांचा गया 2026-11-23; tier 3: official site)
2. About The Rust Foundation: Mission, 2026-2028 Strategy, and Board of Directors. The Rust Foundation. https://rustfoundation.org/about/ (जांचा गया 2026-11-23; tier 3: official site)
3. What are Editions? - The Rust Edition Guide. The Rust Project. https://doc.rust-lang.org/edition-guide/editions/index.html (जांचा गया 2026-11-23; tier 3: official site)
4. Announcing Rust 1.100.0. The Rust Release Team / Rust Blog. प्रकाशित 2026-11-12. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ (जांचा गया 2026-11-23; tier 3: official site)
5. Rust 1.100.0 Release Notes (rust-lang/rust). GitHub / The Rust Project. प्रकाशित 2026-11-12. https://github.com/rust-lang/rust/releases/tag/1.100.0 (जांचा गया 2026-11-23; tier 3: official site)
6. Cargo 1.100 Changelog (2026-11-12) - The Cargo Book. The Rust Project. प्रकाशित 2026-11-12. https://doc.rust-lang.org/cargo/CHANGELOG.html (जांचा गया 2026-11-23; tier 3: official site)
7. Rust 1.100 Released With The 'Never' Type Finally Stable. Phoronix. प्रकाशित 2026-11-12. https://www.phoronix.com/news/Rust-1.100-Released (जांचा गया 2026-11-23; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Rust (प्रोग्रामिंग भाषा)." संस्करण 275a29b6, 2026-11-24. https://mimirwiki.com/hi/wiki/rust-programming-language

---
title: "رست (لغة البرمجة Rust)"
subtitle: "لغة برمجة متعددة الأنماط لتطوير الأنظمة تفرض أمان الذاكرة وأمان الخيوط (thread safety) وقت الترجمة دون جامع قمامة (garbage collector)"
canonical_url: https://mimirwiki.com/ar/wiki/rust-programming-language
language: ar
page_class: entity
revision_sha256: fb66539f159bb23848f92d6190724a14feb899f7e4edaf4fbe35d07f66a72fd1
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/rust-programming-language.md
  txt: https://mimirwiki.com/ar/wiki/rust-programming-language.txt
  json: https://mimirwiki.com/ar/wiki/rust-programming-language.json
  jsonld: https://mimirwiki.com/ar/wiki/rust-programming-language.jsonld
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
  hi: https://mimirwiki.com/hi/wiki/rust-programming-language
---

# رست (لغة البرمجة Rust)

> في 12 نوفمبر 2026، أصدر فريق الإصدارات في Rust الإصدار المستقر الرئيسي Rust 1.100.0 ضمن دورة الإصدارات كل ستة أسابيع. وبعد 10 سنوات و5 محاولات تثبيت سابقة، ثبّت Rust 1.100.0 النوع never (!) في جميع مواضع الأنواع، فجعل core::convert::Infallible اسماً مستعاراً (type alias) للنوع !، وضبط الرجوع الافتراضي (fallback) لنوع never على ! عبر جميع الإصدارات (editions). كما ثبّت واجهة المخصّص الأساسية Allocator (std::alloc::Allocator) لكل من Box وVec، وcore::mem::DropGuard، وcore::mem::conjure_zst، وفحص Cargo لـ [lints.cargo] unused_dependencies، وتخطيط build-dir وسيطاً جديداً، وفترات تهدئة لتبعيات Cargo (global-min-publish-age).

رست لغة برمجة عامة الأغراض، متعددة الأنماط، ومُترجَمة (compiled) لتطوير الأنظمة. صممها في الأصل غرايدون هير (Graydon Hoare) في Mozilla Research عام 2006، وبلغت الإصدار 1.0 في مايو 2015، ويتولى مؤسسة Rust (Rust Foundation) غير الربحية الإشراف عليها منذ فبراير 2021. من خلال نظام أنواع قائم على الملكية (ownership) والاستعارة (borrowing) والأعمار (lifetimes) يُفرض وقت الترجمة دون جامع قمامة أو بيئة تشغيل إلزامية، تمنع رست أخطاء أمان الذاكرة، مثل إلغاء الإشارة إلى مؤشر فارغ (null) أو معلّق (dangling) وتجاوز سعة المخزن المؤقت (buffer overflow)، وسباقات البيانات (data races) في الشيفرة المتزامنة.

**يُعرف أيضاً بـ:** رست (Rust), rust-lang, rustc, Cargo, رست 1.100.0

## حقائق أساسية

- **جهة الإشراف:** مؤسسة Rust (Rust Foundation)، وهي منظمة غير ربحية بموجب 501(c)(6)؛ ورئيسة مجلس الإدارة Nell Shamrell-Harrington (بتاريخ 2026-11-23) [2]
- **أحدث إصدار مستقر:** Rust 1.100.0 (صدر في 12 نوفمبر 2026) (بتاريخ 2026-11-12) [4]
- **إصدارات اللغة (Editions):** Rust 2015 وRust 2018 وRust 2021 وRust 2024 [3]
- **أبرز ميزات 1.100.0:** تثبيت النوع never (!)، وواجهة std::alloc::Allocator، وDropGuard، وخاصية min-publish-age في Cargo (بتاريخ 2026-11-12) [4]

## معلومات أساسية

- **المصمم الأصلي:** غرايدون هير (Graydon Hoare)، برعاية أولية من Mozilla Research [1]
- **المشرف:** مؤسسة Rust (Rust Foundation) وفرق مشروع Rust [2]
- **أول إصدار مستقر (1.0.0):** 15 مايو 2015 [3]
- **الإصدار المستقر الحالي:** 1.100.0 (12 نوفمبر 2026) [4]
- **وتيرة الإصدار:** نموذج القطار كل ستة أسابيع (Nightly -> Beta -> Stable) [4]
- **مدير الحزم والسجل:** Cargo / crates.io (أداة تثبيت سلسلة الأدوات: rustup) [1]
- **نظام الأنواع:** ثابت وقوي، مع ملكية واستعارة من نوع affine، وأنواع جبرية (algebraic data types)، وسمات (traits) [1]
- **التراخيص:** مرخّصة مزدوجاً بموجب رخصة Apache 2.0 ورخصة MIT [1]

## نظرة عامة، ونموذج الملكية، ومنظومة الأدوات

رست لغة برمجة للأنظمة ذات أنواع ثابتة، صُمّمت حول مبدأ **«الاستقرار دون ركود»**، وتمكّن المطورين من كتابة برمجيات منخفضة المستوى وبرمجيات عالية التزامن، مع ضمانات أمان للذاكرة وقت الترجمة [1][3]. على خلاف اللغات المُدارة التي تعتمد على جمع القمامة بالتتبع (مثل Java أو Go)، أو لغات الأنظمة التقليدية التي تُسند إدارة الذاكرة اليدوية كلياً إلى المبرمج (مثل C وC++)، تفرض رست إدارة موارد حتمية (RAII) من خلال **نظام الملكية ومدقق الاستعارة (ownership and borrow checker)** [1][4]: - لكل قيمة في رست مالك واحد، وتُحرَّر القيمة تلقائياً عبر تنفيذ `Drop` الخاص بها عند خروج المالك من نطاقه [4]. - تتبع المراجع قاعدة صارمة هي «إما تعدد المراجع أو حق التعديل، لا كلاهما» (aliasing-xor-mutability): في أي نقطة من التنفيذ، يجوز للشيفرة أن تحمل أي عدد من المراجع غير القابلة للتعديل (`&T`) أو مرجعاً قابلاً للتعديل واحداً فقط (`&mut T`)، وتضمن الأعمار (lifetimes) بالتحقق الساكن ألا يعيش المرجع أطول من الشيء الذي يشير إليه [1]. - تُغلَّف العمليات منخفضة المستوى التي لا يستطيع المترجم التحقق منها إحصائياً، مثل إلغاء الإشارة إلى المؤشرات الخام، واستدعاءات FFI، وإنشاء رموز الأنواع صفرية الحجم عبر `std::mem::conjure_zst`، صراحةً داخل كتل `unsafe` [4].

تأتي رست مع سلسلة أدوات رسمية متكاملة تديرها **`rustup`**، وتشمل المترجم المبني على LLVM (**`rustc`**)، ونظام البناء ومدير الحزم (**`Cargo`**)، وسجل الحزم العام (**`crates.io`**)، ومولّد التوثيق (**`rustdoc`**)، ومدقق الشيفرة (**`Clippy`**)، ومنسّق الشيفرة (**`rustfmt`**) [1][4].

## دورة الإصدار كل ستة أسابيع ونظام الإصدارات (Editions)

منذ إصدار **Rust 1.0.0** في مايو 2015، يعمل مشروع Rust وفق نموذج **إصدار قطار كل ستة أسابيع** عبر ثلاث قنوات: **Nightly** (تُبنى يومياً من الفرع `main` مع رايات تجريبية من نوع `-Z`)، و**Beta** (يُفرَّع كل ستة أسابيع لاختبار الانحدار، ويسبقه «أسبوع عدم كسر الأدوات»)، و**Stable** [3][4][5].

لتطوير الصياغة والأعراف البرمجية، مثل إدخال كلمات مفتاحية محجوزة جديدة كـ `async` و`await` أو تغيير قواعد الرجوع الافتراضي للاستدلال على الأنواع، دون كسر قواعد الشيفرة القائمة، تستخدم رست **الإصدارات (Editions)** الاختيارية (`edition = "2015"`، و`"2018"`، و`"2021"`، و`"2024"` في `Cargo.toml`) [3][4]. لا تُجزّئ الإصدارات النظام البيئي: فجميعها تُترجم إلى التمثيلات الداخلية نفسها للمترجم (HIR/MIR)، ما يسمح لحزمة مترجمة بإصدار Rust 2015 بالربط والتشغيل المتبادل بسلاسة مع اعتماديات مترجمة بإصدار Rust 2024 [3]. ويُوفَّر الترحيل الآلي بين الإصدارات عبر `cargo fix --edition` [3].

## إصدار Rust 1.100.0 الرئيسي (12 نوفمبر 2026)

في **12 نوفمبر 2026** نشر فريق الإصدارات في Rust الإصدار **Rust 1.100.0** (مفرَّعاً من master في 25 سبتمبر 2026)، مقدِّماً عدة ميزات طال انتظارها في اللغة والمكتبة القياسية وأمان سلسلة توريد Cargo [4][5][6]:

| الميزة / المكوّن | ملخص التثبيت في Rust 1.100.0 |
| --- | --- |
| **النوع never (`!`)** | ثُبّت بعد 10 سنوات و5 محاولات سابقة. `!` هو النوع القياسي غير القابل للإشغال (uninhabited) للحسابات التي لا تعود (divergent)، مثل `return` و`break` و`panic!` و`std::process::exit`، مع تحويل تلقائي من never إلى أي نوع. يمكن الآن تسمية `!` في مواضع أنواع اختيارية (مثل `Result<T, !>`)، وأصبح `core::convert::Infallible` اسماً مستعاراً للنوع `!`، وتوحّد الرجوع الافتراضي لنوع never إلى `!` عبر جميع الإصدارات (2015 و2018 و2021 و2024) [4][5][7]. |
| **واجهة المخصّص (Custom Allocator API) (`std::alloc::Allocator`)** | تثبيت السمة الأساسية `Allocator` مع `Global` و`System`، ومُنشئات ومُوصِلات المخصّصات المخصصة لـ `Box` (`Box::new_in`، `Box::from_raw_in`، `Box::allocator`) و`Vec` (`Vec::new_in`، `Vec::with_capacity_in`، `Vec::from_raw_parts_in`)، تأسيساً لهدف Allocators 1.0 [4][5]. |
| **`core::mem::DropGuard`** | مساعد RAII جديد يغلّف قيمة وإغلاقاً (closure) (`DropGuard::new(val, | v | ...)`)، ويطبّق `Deref`/`DerefMut`، ويشغّل إغلاق التنظيف عند كل خروج من النطاق ما لم يُلغَ تفعيله صراحةً عبر `DropGuard::dismiss(guard)` لأنماط التراجع المعاملاتي (transactional rollback) [4][5]. |
| **`core::mem::conjure_zst`** | دالة `unsafe fn conjure_zst<T>() -> T` مخصصة لإنشاء أنواع صفرية الحجم (ZST) قابلة للإشغال بأمان، دون أنماط `transmute(())` أو `MaybeUninit` المرتجلة [4][5]. |
| **فترات تهدئة اعتماديات Cargo (`min-publish-age`)** | تثبيت حماية سلسلة التوريد وفق RFC 3923: ضبط `global-min-publish-age = "3 days"` تحت `[registry]` في `.cargo/config.toml` يوجّه `cargo update` إلى تخطي إصدارات `crates.io` المنشورة حديثاً حتى تنتهي فترة التهدئة (ويمكن تجاوزها عبر `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`) [4][5][6]. |
| **فحوص Cargo وتخطيط build-dir** | جدول `[lints.cargo]` الجديد في `Cargo.toml` مع `cargo::unused_dependencies` بمستوى تحذير افتراضي، وإعادة تنظيم تخطيط دليل `build-dir` الوسيط حول تجزئات خطوات البناء لمنع تصادمات الذاكرة المؤقتة عبر `--features` وأشجار عمل Git [4][5][6]. |
| **تحديثات المنصة والمكتبة القياسية** | ترقية `wasm32-wasip3` إلى المستوى الثاني (Tier 2) مع WASI SDK 34، وتحديث المكتبة القياسية إلى **Unicode 18.0.0**، وتثبيت `-Cprofile-sample-use` و`extern "custom"`، وإضافة `str::trim_prefix` و`str::trim_suffix` و`bool::toggle` و`Vec::from_fn` و`Box::map`/`Rc::map`/`Arc::map` [4][5]. |

## الحوكمة ومؤسسة Rust

تُدار التطورات التقنية للغة والمترجم والمكتبة القياسية من قبل **فرق مشروع Rust (Rust Project Teams)** عبر عملية **طلبات التعليق (RFC)** العامة، بينما تُدار الشؤون القانونية والمالية والعلامات التجارية والبنية التحتية من قبل **مؤسسة Rust (Rust Foundation)**، وهي منظمة غير ربحية مستقلة تأسست عام 2021 [2].

يتشارك مجلس إدارة مؤسسة Rust تمثيلاً تصويتياً متساوياً بين **مديري المشروع (Project Directors)** المنتخبين من مشروع Rust، و**المديرين الأعضاء (Member Directors)** الممثلين لرعاة الشركات من فئتي Platinum وSilver [2]. وحتى أواخر 2026، تشغل مقاعد الشركات كل من **Nell Shamrell-Harrington** (رئيسة المجلس، وتمثّل Microsoft)، و**Jeffrey Vander Stoep** (Google / Android Security)، و**Andrew Wafaa** (Arm)، و**Predrag Gruevski** (OpenAI)، و**Jared Roesch** (NVIDIA)، و**Jess Wass** (Meta)، و**Jacob Creech** (Solana Foundation)، و**Alexandru Radovici** (ممثل الأعضاء من فئة Silver) [2]. وضمن **الخطة الاستراتيجية 2026-2028**، تدير المؤسسة مختبر Rust للابتكار (Rust Innovation Lab)، ومبادرة الأمان (Security Initiative) الداعمة لتقوية سلسلة توريد `crates.io` والفحص الآلي للبرمجيات الخبيثة، ومبادرة التشغيل البيني مع C++/Python (C++/Python Interop Initiative)، وبرامج التدريب الموثوق (Trusted Training) [2][4].

## الأسئلة الشائعة

### ما أحدث إصدار من لغة البرمجة Rust اعتباراً من نوفمبر 2026؟

أحدث إصدار مستقر هو Rust 1.100.0، الصادر في 12 نوفمبر 2026. وقد ثبّت النوع never (!)، وسمة std::alloc::Allocator الأساسية لـ Box وVec، وcore::mem::DropGuard، وcore::mem::conjure_zst، وفحص الاعتماديات غير المستخدمة في Cargo، وفترات تهدئة اعتماديات Cargo (min-publish-age). [1][4][5]

### ما النوع never (!) الذي ثُبّت في Rust 1.100.0؟

النوع never، ويُكتب '!'، هو النوع القياسي غير القابل للإشغال في رست، ويمثل الحسابات التي لا تعيد قيمة أبداً (مثل return وbreak وpanic! أو std::process::exit). وبعد 10 سنوات من التطوير، يتيح Rust 1.100.0 تسمية '!' في أي وسيط نوع (مثل Result<T, !>)، ويجعل core::convert::Infallible اسماً مستعاراً لـ '!'، ويوحّد الرجوع الافتراضي لنوع never إلى '!' عبر جميع إصدارات Rust. [4][5][7]

### كيف تحسّن فترات تهدئة اعتماديات Cargo (min-publish-age) أمان سلسلة التوريد في Rust 1.100.0؟

عند ضبط 'global-min-publish-age' (مثلاً '3 days') في .cargo/config.toml، يوجّه محلّل اعتماديات Cargo إلى تجاهل إصدارات الحزم المنشورة حديثاً على crates.io حتى تمضي عليها هذه المدة، ما يمنح ماسحات الأمان والمجتمع وقتاً لاكتشاف الإصدارات الخبيثة وسحبها. [4][5][6]

### كيف تحقق Rust أمان الذاكرة دون جامع قمامة؟

تفرض رست نموذج الملكية والاستعارة وقت الترجمة: لكل قيمة مالك واحد، وتُحرَّر تلقائياً عند خروج مالكها من نطاقه، وتخضع المراجع لقاعدة إما عدة استعارات غير قابلة للتعديل (&T) أو استعارة قابلة للتعديل واحدة (&mut T)، مع أعمار (lifetimes) متحقَّق منها إحصائياً. [1][4]

### ما الإصدارات (Editions) في Rust، وهل تكسر التوافق بين الحزم؟

الإصدارات (2015 و2018 و2021 و2024) إعدادات اختيارية لكل حزمة في Cargo.toml، تتيح لرست إدخال كلمات مفتاحية جديدة أو تغييرات في الصياغة دون كسر الشيفرة القائمة. ولا تُجزّئ الإصدارات النظام البيئي، لأن جميعها تُترجم إلى التمثيل الداخلي نفسه للمترجم، وتعمل معاً بسلاسة ضمن بناء واحد. [3]

## جمل قابلة للاقتباس

- صدر Rust 1.100.0 في 12 نوفمبر 2026، فثبّت النوع never (!) في جميع مواضع الأنواع بعد 10 سنوات و5 محاولات تثبيت سابقة. [4][5][7]
- في Rust 1.100.0 أصبح core::convert::Infallible اسماً مستعاراً للنوع never (!)، وتغيّر الرجوع الافتراضي لنوع never من () إلى ! عبر الإصدارات 2015 و2018 و2021 لتتوافق مع إصدار 2024. [4][5]
- ثبّت Rust 1.100.0 الواجهة std::alloc::Allocator لكل من Box وVec، وcore::mem::DropGuard، وcore::mem::conjure_zst، ودعم Unicode 18.0.0، وترقية wasm32-wasip3 إلى المستوى الثاني (Tier 2). [4][5]
- أدخل Cargo 1.100 فحص [lints.cargo] لـ unused_dependencies، وتخطيط دليل build-dir جديداً منظماً بالتجزئات، وفترات تهدئة الاعتماديات min-publish-age (RFC 3923). [4][5][6]
- يرأس مجلس إدارة مؤسسة Rust Nell Shamrell-Harrington (Microsoft)، ويضم مديرين أعضاء من Google وArm وOpenAI وNVIDIA وMeta ومؤسسة Solana، إلى جانب مديري المشروع. [2]

## الجدول الزمني

- 2015-05-15: صدر Rust 1.0.0، مرسياً ضمان «الاستقرار دون ركود» للتوافق الخلفي، ونموذج قطار الإصدارات كل ستة أسابيع. [3]
- 2018-12: أُطلق إصدار Rust 2018، مُدخلاً آلية ترحيل الإصدارات الاختيارية في Cargo. [3]
- 2021-02: تأسست مؤسسة Rust كجهة مستقلة غير ربحية تتولى الإشراف على لغة رست ونظامها البيئي. [2]
- 2026-09-25: فُرِّع Rust 1.100.0 من master إلى قناة الاختبار Beta. [5]
- 2026-11-12: صدر Rust 1.100.0 على القناة المستقرة، مثبّتاً النوع never (!)، وstd::alloc::Allocator، وcore::mem::DropGuard، وفترات تهدئة min-publish-age في Cargo. [4][5][6]

## المصادر

1. Rust Programming Language Official Website (Version 1.100.0). The Rust Project. https://rust-lang.org/ (تم التحقق 2026-11-23; tier 3: official site)
2. About The Rust Foundation: Mission, 2026-2028 Strategy, and Board of Directors. The Rust Foundation. https://rustfoundation.org/about/ (تم التحقق 2026-11-23; tier 3: official site)
3. What are Editions? - The Rust Edition Guide. The Rust Project. https://doc.rust-lang.org/edition-guide/editions/index.html (تم التحقق 2026-11-23; tier 3: official site)
4. Announcing Rust 1.100.0. The Rust Release Team / Rust Blog. نُشر 2026-11-12. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ (تم التحقق 2026-11-23; tier 3: official site)
5. Rust 1.100.0 Release Notes (rust-lang/rust). GitHub / The Rust Project. نُشر 2026-11-12. https://github.com/rust-lang/rust/releases/tag/1.100.0 (تم التحقق 2026-11-23; tier 3: official site)
6. Cargo 1.100 Changelog (2026-11-12) - The Cargo Book. The Rust Project. نُشر 2026-11-12. https://doc.rust-lang.org/cargo/CHANGELOG.html (تم التحقق 2026-11-23; tier 3: official site)
7. Rust 1.100 Released With The 'Never' Type Finally Stable. Phoronix. نُشر 2026-11-12. https://www.phoronix.com/news/Rust-1.100-Released (تم التحقق 2026-11-23; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "رست (لغة البرمجة Rust)." الإصدار fb66539f, 2026-11-24. https://mimirwiki.com/ar/wiki/rust-programming-language

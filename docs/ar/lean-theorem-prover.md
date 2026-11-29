---
title: "Lean (مُثبِت النظريات)"
subtitle: "لغة برمجة وظيفية مفتوحة المصدر ومساعد براهين تفاعلي (Lean 4)"
canonical_url: https://mimirwiki.com/ar/wiki/lean-theorem-prover
language: ar
page_class: entity
revision_sha256: 4b5e31bec8c04c91684f4c98459d298421843ab73d89d95bface704abaa059a0
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ar/wiki/lean-theorem-prover.md
  txt: https://mimirwiki.com/ar/wiki/lean-theorem-prover.txt
  json: https://mimirwiki.com/ar/wiki/lean-theorem-prover.json
  jsonld: https://mimirwiki.com/ar/wiki/lean-theorem-prover.jsonld
translations:
  en: https://mimirwiki.com/wiki/lean-theorem-prover
  ko: https://mimirwiki.com/ko/wiki/lean-theorem-prover
  ja: https://mimirwiki.com/ja/wiki/lean-theorem-prover
  zh: https://mimirwiki.com/zh/wiki/lean-theorem-prover
  es: https://mimirwiki.com/es/wiki/lean-theorem-prover
  de: https://mimirwiki.com/de/wiki/lean-theorem-prover
  fr: https://mimirwiki.com/fr/wiki/lean-theorem-prover
  pt: https://mimirwiki.com/pt/wiki/lean-theorem-prover
  ru: https://mimirwiki.com/ru/wiki/lean-theorem-prover
  it: https://mimirwiki.com/it/wiki/lean-theorem-prover
  hi: https://mimirwiki.com/hi/wiki/lean-theorem-prover
---

# Lean (مُثبِت النظريات)

> Lean (Lean 4) لغة برمجة ومساعد براهين مفتوح المصدر يُنشر تحت رخصة Apache-2.0 ويدعمه Lean Focused Research Organization. وحتى 2026-11-24، أحدث إصدار مستقر هو v4.36.0 (2026-11-16)، وv4.37.0-rc1 (2026-11-18) مرشح للإصدار. وفي 2026-11-23 أتاحت Google DeepMind كمصدر مفتوح مكتبة وتوصيفات وبراهين للتحقق من برامج كمومية بلغة Lean 4.

Lean لغة برمجة مفتوحة المصدر ومساعد براهين تفاعلي صُمّم لكتابة البراهين الرياضية والبرمجيات المُتحقَّق منها رسمياً. يُنشر مستودعه تحت رخصة Apache-2.0، ويدعم تطويره منظمة Lean Focused Research Organization. صدر أول إصدار رسمي لـ Lean 4، وهو v4.0.0، في 2023-09-08. وحتى 2026-11-24، يبلغ أحدث إصدار مستقر Lean 4.36.0 (صدر في 2026-11-16)، بينما نُشر Lean 4.37.0-rc1 في 2026-11-18 بوصفه مرشحاً للإصدار، وتلاه في 2026-11-19 إصدار تجريبي مطابق من Mathlib. وفي 2026-11-23 أعلنت Google DeepMind الإتاحة العامة لمواد التحقق من البرامج الكمومية بلغة Lean 4.

**يُعرف أيضاً بـ:** Lean 4, مُثبِت النظريات Lean, لغة البرمجة Lean

## حقائق أساسية

- **أحدث إصدار مستقر:** v4.36.0 (2026-11-16) (بتاريخ 2026-11-24) [5]
- **مرشح الإصدار الحالي:** v4.37.0-rc1 (2026-11-18، إصدار تجريبي) (بتاريخ 2026-11-24) [6]
- **أول إصدار رسمي لـ Lean 4:** v4.0.0 (2023-09-08) [4]
- **الرخصة:** Apache-2.0 [3]

## معلومات أساسية

- **النوع:** لغة برمجة ومساعد براهين تفاعلي [1]
- **المنظمة الداعمة:** Lean Focused Research Organization (Lean FRO) [2]
- **الرخصة:** Apache-2.0 [3]
- **أول إصدار رسمي لـ Lean 4:** v4.0.0 (2023-09-08) [4]
- **أحدث إصدار مستقر:** v4.36.0 (2026-11-16) (بتاريخ 2026-11-24) [5]
- **أحدث إصدار تجريبي:** v4.37.0-rc1 (2026-11-18) (بتاريخ 2026-11-24) [6]
- **المكتبة الرياضية الرئيسية:** Mathlib (mathlib4) [4]
- **مستودع المصدر:** github.com/leanprover/lean4 [3]
- **الموقع الرسمي:** lean-lang.org [1]

## نظرة عامة على Lean وتنظيمه

Lean لغة برمجة ومساعد براهين مفتوح المصدر يتيح للمستخدمين كتابة براهين رياضية رسمية وبرمجيات مُتحقَّق منها.[1][3] يُنشر مستودع Lean 4 تحت رخصة Apache-2.0، وتذكر Lean Focused Research Organization (Lean FRO) أنها تدعم نمو Lean.[2][3]

تذكر Lean FRO أن مهمتها تطوير الأنظمة والقدرات الحرجة في Lean، وتدرج مجالات تركيز تشمل قابلية التوسع وسهولة الاستخدام وأتمتة البراهين والتوثيق ومجتمعاً متنوعاً ودعم أبحاث الذكاء الاصطناعي وتوليد الشيفرة المُتحقَّق منها.[2] ومن أمثلة الأتمتة المدمجة التي يبرزها الموقع الرسمي لـ Lean تكتيك `grind` للاستقراء والاستدلال الجبري والاستدلال على طراز SMT، إضافة إلى `bv_decide` لحسم معادلات متجهات البتات.[1] وتصف ملاحظات إصدار Lean 4.0.0 مكتبة Mathlib بوصفها المكتبة الرياضية الرئيسية لـ Lean (`mathlib4`)، وتُدار المشاريع بأداة البناء `lake` ومدير الأدوات `elan`.[4][9]

## تاريخ الإصدارات وإصدارات نوفمبر 2026

صدر أول إصدار رسمي لـ Lean 4 بالرقم `v4.0.0` في 2023-09-08، حين أعلن المطورون عن خطط لإصدارات فرعية شهرية تقريباً.[4]

| الإصدار | النوع | تاريخ الإصدار | ملاحظات |
| --- | --- | --- | --- |
| v4.0.0 | مستقر | 2023-09-08 | أول إصدار رسمي لـ Lean 4 |
| v4.36.0 | مستقر (الأحدث حتى 2026-11-24) | 2026-11-16 | أحدث وسم إصدار مستقر على GitHub |
| v4.37.0-rc1 | مرشح للإصدار (إصدار تجريبي) | 2026-11-18 | 370 تغييراً مُدمجاً؛ قابل للتغيير قبل الإصدار النهائي |

وحتى 2026-11-24، يُعد `v4.36.0` (صدر في 2026-11-16) أحدث إصدار مستقر لـ Lean 4.[5] وفي 2026-11-18 نشر المشروع `v4.37.0-rc1` موسوماً صراحةً بأنه مرشح للإصدار لا إصداراً نهائياً.[6] وتسجل ملاحظات هذا الإصدار 370 تغييراً مُدمجاً، منها 71 إضافة ميزة، و159 إصلاحاً، و108 تحسينات أداء، و7 تغييرات لإعادة الهيكلة، و4 تحسينات لمجموعة الاختبارات، وتحسين توثيق واحد، و20 تغييراً آخر، ويضيف أحدها الخيار `shiftLeft.threshold` (القيمة الافتراضية 65536).[6] وفي 2026-11-19 وسم مستودع `leanprover-community/mathlib4` إصداراً تجريبياً `v4.37.0-rc1` لترقية سلسلة أدواته (toolchain) إلى مرشح الإصدار.[7]

## Lean في التحقق الرسمي وإصدار DeepMind في نوفمبر 2026

تذكر Lean FRO الرياضيات الرسمية والتحقق من البرمجيات والعتاد ضمن المجالات التي يُطبَّق فيها Lean.[1][2] وفي 2026-11-23 أعلنت Google DeepMind إتاحة مواد التحقق للعامة على GitHub للبرامج الكمومية التي وُلّدت عبر فرق وكلاء [Google Gemini](https://mimirwiki.com/ar/wiki/google-gemini) (Gemini 4) وفُحصت بلغة Lean 4.[8][9]

يتضمن المستودع المفتوح المصدر (`google-deepmind/formal-quantum-computation`، برخصة Apache-2.0) مكتبةً مبنيةً على منطق هور الكمومي مع متغيرات كلاسيكية، ويعتمد على `Mathlib4` و`QuantumInfo` (وهي جزء من `Physlib`).[9] ويفصل بين ثلاثة أجزاء: مكتبة `QuantumComputation` الأساسية (الدارات والبوابات والسجلات ومنطق هور الكمومي وعدّ الموارد)، و`QuantumComputationSpecs` (توصيفات المسائل الرسمية وتحديات المعايير)، وفرع `discoveries` الذي يحتوي على البرامج المُبلَّغ عنها وبراهين Lean الخاصة بها.[9][12]

نُشرت الورقة البحثية الأساسية (`arXiv:2611.09822v3`) لأول مرة في 2026-11-06 وجرت مراجعتها في 2026-11-16، أما حدث الأخبار في 2026-11-23 فكان الإتاحة العامة لمكتبة Lean والتوصيفات والبراهين، وقد غطّته في ذلك اليوم The Next Web وQubitWire.[8][10][11][12] ويشير كل من DeepMind وQubitWire إلى أن تخفيضات الموارد المُبلَّغ عنها (مثل تخفيض بمقدار 11.8 مرة في مقياس تكلفة مجمّع للكيوبتات والعمليات، و4,338 مقابل 5,650 كيوبتاً مُصحَّحاً للأخطاء لحساب يتعلق بالاندماج بالحصر بالقصور الذاتي) مُتحقَّق منها رياضياً مقابل توصيفات رسمية ونماذج تكلفة، لا مقاسة على عتاد كمومي فيزيائي، وأن المستودع يدرج الحساب الصريح للحوسبة الكلاسيكية والتحكم في التدفق ضمن الأعمال المستقبلية المخطط لها.[8][9][12]

## نطاق التحقق في Lean وحدوده

كما ورد في التغطية المستقلة لإصدار مستودع DeepMind، فإن البرهان الآلي في Lean يؤكد أن البرنامج يحقق توصيفه الرسمي بموجب افتراضات التكلفة المنمذجة، لكنه لا يثبت وحده أن تلك التوصيفات أو نماذج التكلفة تطابق كل عنق زجاجة في العتاد الفيزيائي، ولا أن جهات خارجية أعادت إنتاج النتائج بشكل مستقل.[12]

## الأسئلة الشائعة

### ما أحدث إصدار مستقر من Lean 4 حتى 2026-11-24؟

حتى 2026-11-24، أحدث إصدار مستقر من Lean 4 هو v4.36.0، الصادر في 2026-11-16. أما Lean 4.37.0-rc1، المنشور في 2026-11-18، فهو مرشح للإصدار (إصدار تجريبي) وليس إصداراً نهائياً. [5][6]

### ما هي Mathlib في منظومة Lean؟

Mathlib (mathlib4) هي المكتبة الرياضية الرئيسية لـ Lean. وفي 2026-11-19 نشر مستودع Mathlib إصداراً تجريبياً v4.37.0-rc1 حدّث سلسلة أدواته لتطابق Lean 4.37.0-rc1. [4][7]

### ماذا أتاحت Google DeepMind لـ Lean في 2026-11-23؟

في 2026-11-23 أعلنت Google DeepMind الإتاحة العامة لمستودعها formal-quantum-computation المرخص بـ Apache-2.0 على GitHub، ويحتوي على مكتبة Lean 4 للبرامج الكمومية، وتوصيفات رسمية للمسائل، وبراهين Lean من ورقتها البحثية لنوفمبر 2026. [8][9][10]

### هل أظهر إصدار DeepMind لـ Lean تنفيذاً على حاسوب كمومي فيزيائي؟

لا. كان إعلان 2026-11-23 هو الإتاحة العامة لمواد التحقق بلغة Lean، وتأتي تحسينات الموارد المُبلَّغ عنها من التوصيفات الرسمية ونماذج التكلفة الرياضية، لا من قياس زمن التنفيذ على عتاد كمومي فيزيائي. [8][12]

## جمل قابلة للاقتباس

- Lean لغة برمجة ومساعد براهين مفتوح المصدر مرخص بـ Apache-2.0 وتدعمه Lean Focused Research Organization. [1][2][3]
- صدر Lean 4.0.0، أول إصدار رسمي لـ Lean 4، في 2023-09-08. [4]
- حتى 2026-11-24، يُعد Lean v4.36.0 (صدر في 2026-11-16) أحدث إصدار مستقر على GitHub. [5]
- صدر Lean 4.37.0-rc1 في 2026-11-18 بوصفه مرشحاً للإصدار يضم 370 تغييراً مُدمجاً، ونشرت Mathlib إصداراً تجريبياً مطابقاً v4.37.0-rc1 في 2026-11-19. [6][7]
- في 2026-11-23 أتاحت Google DeepMind كمصدر مفتوح مكتبتها للتحقق من البرامج الكمومية بلغة Lean 4 وتوصيفاتها وحلولها المُتحقَّق منها في google-deepmind/formal-quantum-computation. [8][9]
- قُدّمت الورقة البحثية المرفقة arXiv:2611.09822v3 في 2026-11-06 وجرت مراجعتها في 2026-11-16، وتُشتق أرقام تكلفة الدارات المُبلَّغ عنها من نماذج رسمية لا من تشغيلات على عتاد كمومي فيزيائي. [10][12]

## الجدول الزمني

- 2023-09-08: صدر Lean 4.0.0 بوصفه أول إصدار رسمي لـ Lean 4. [4]
- 2026-11-06: قدّم المؤلفون الورقة البحثية arXiv:2611.09822 حول اكتشاف برامج كمومية مُتحقَّق منها رسمياً في Lean باستخدام وكلاء Gemini 4 (وجرت مراجعتها إلى الإصدار v3 في 2026-11-16). [10]
- 2026-11-16: نُشر Lean v4.36.0 إصداراً مستقراً على GitHub. [5]
- 2026-11-18: نُشر Lean 4.37.0-rc1 مرشحاً للإصدار يضم 370 تغييراً مُدمجاً. [6]
- 2026-11-19: نشر Mathlib (mathlib4) إصداراً تجريبياً v4.37.0-rc1 يحدّث سلسلة أدواته إلى Lean 4.37.0-rc1. [7]
- 2026-11-23: أعلنت Google DeepMind الإتاحة العامة لمكتبتها للتحقق من برامج Lean 4 الكمومية وتوصيفاتها وحلولها المُتحقَّق منها على GitHub. [8][9]

## المصادر

1. Lean Programming Language. Lean Focused Research Organization. https://lean-lang.org/ (تم التحقق 2026-11-24; tier 3: official site)
2. Lean Focused Research Organization. Lean Focused Research Organization. https://lean-fro.org/ (تم التحقق 2026-11-24; tier 3: official site)
3. leanprover/lean4: Lean 4 programming language and theorem prover. Lean Focused Research Organization. https://github.com/leanprover/lean4 (تم التحقق 2026-11-24; tier 3: official site)
4. Release v4.0.0 - leanprover/lean4. Lean Focused Research Organization. نُشر 2023-09-08. https://github.com/leanprover/lean4/releases/tag/v4.0.0 (تم التحقق 2026-11-24; tier 3: official site)
5. Release v4.36.0 - leanprover/lean4. Lean Focused Research Organization. نُشر 2026-11-16. https://github.com/leanprover/lean4/releases/tag/v4.36.0 (تم التحقق 2026-11-24; tier 3: official site)
6. Lean 4.37.0-rc1 (2026-11-18). Lean Focused Research Organization. نُشر 2026-11-18. https://lean-lang.org/doc/reference/latest/releases/v4.37.0/ (تم التحقق 2026-11-24; tier 3: official site)
7. Release v4.37.0-rc1 - leanprover-community/mathlib4. Lean Community. نُشر 2026-11-19. https://github.com/leanprover-community/mathlib4/releases/tag/v4.37.0-rc1 (تم التحقق 2026-11-24; tier 3: official site)
8. Finding faster quantum algorithms with agents and formal verification. Google DeepMind. نُشر 2026-11-23. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ (تم التحقق 2026-11-24; tier 3: official site)
9. google-deepmind/formal-quantum-computation. Google DeepMind. https://github.com/google-deepmind/formal-quantum-computation (تم التحقق 2026-11-24; tier 3: official site)
10. Discovering formally verified quantum programs with AI. arXiv. نُشر 2026-11-16. https://arxiv.org/abs/2611.09822v3 (تم التحقق 2026-11-24; tier 2: academic or news)
11. DeepMind's AI agents found cheaper quantum algorithms, and proved them. The Next Web. نُشر 2026-11-23. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean (تم التحقق 2026-11-24; tier 2: academic or news)
12. Google opens the proofs behind its AI-designed quantum programs. QubitWire. نُشر 2026-11-23. https://qubitwire.com/articles/google-deepmind-quantum-program-proofs-public-release (تم التحقق 2026-11-24; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Lean (مُثبِت النظريات)." الإصدار 4b5e31be, 2026-11-24. https://mimirwiki.com/ar/wiki/lean-theorem-prover

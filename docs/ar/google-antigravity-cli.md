---
title: "واجهة سطر الأوامر لـ Google Antigravity"
subtitle: "واجهة سطر أوامر من Google (`agy`) لتفويض مهام تطوير البرمجيات إلى وكلاء البرمجة من الطرفية باستخدام المهارات (Skills) وبروتوكول سياق النموذج (MCP)"
canonical_url: https://mimirwiki.com/ar/wiki/google-antigravity-cli
language: ar
page_class: entity
revision_sha256: f2a8a1ab2aad37eeb0de8d5ea6cbadd1b1cc56d2bc6920403d424d722b2bc61d
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/ar/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/ar/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/ar/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
---

# واجهة سطر الأوامر لـ Google Antigravity

> تندرج واجهة Antigravity CLI ضمن منظومة Google Antigravity للمطورين إلى جانب عمليات التكامل مع Google Cloud، وتدعم مهام البرمجة من الطرفية والمهارات المخصصة وسير عمل الوكلاء القائم على المواصفات. في 26 نوفمبر 2026، فتح مستخدم البلاغ رقم 1890 على GitHub وأفاد بأن استدعاء الوكلاء المخصصين عبر `agy acp --agent` في الإصدار 1.5.17 استهلك نحو أربعة أمثال ما استهلكه من حصة استخدام Gemini في الإصدار 1.5.16. وأوضح أحد القائمين على صيانة المشروع أن استخدام الوكلاء المخصصين يُخصم من الحصة بمعدل أعلى. ولم يُنشر معامل ثابت يسري على جميع الحسابات والنماذج.

واجهة سطر الأوامر لـ Google Antigravity (`agy`) هي واجهة منصة Google لوكلاء البرمجة Antigravity، وتتيح للمطورين تنفيذ سير عمل منظّم لتطوير البرمجيات، واستخدام مهارات (Skills) قابلة لإعادة الاستخدام، والاستفادة من عمليات التكامل مع بروتوكول سياق النموذج (MCP) مباشرةً من الطرفية.

**يُعرف أيضاً بـ:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## حقائق أساسية

- **المطوّر والمنظومة:** Google (منصة Google Antigravity ودروس Google Cloud Codelabs) (بتاريخ 2026-11-29) [7]
- **الملف التنفيذي والمستودع:** `agy` (`github.com/google-antigravity/antigravity-cli`) (بتاريخ 2026-11-29) [1]
- **أبرز ميزات سير العمل:** وكلاء البرمجة في الطرفية، والمهارات القابلة لإعادة الاستخدام، والتطوير القائم على المواصفات، وأدوات بروتوكول سياق النموذج (MCP) (بتاريخ 2026-11-29) [5]
- **نقاش حصة الاستخدام في نوفمبر 2026:** البلاغ رقم 1890 على GitHub (فُتح في 26 نوفمبر 2026)، ويقارن استهلاك حصة الاستخدام عند تشغيل الوكلاء المخصصين في الإصدارين 1.5.17 و1.5.16 (بتاريخ 2026-11-29) [1]

## معلومات أساسية

- **اسم المنتج:** Google Antigravity CLI (`agy`) [1]
- **المطوّر:** Google [7]
- **الفئة:** واجهة سطر أوامر لاستخدام وكلاء البرمجة بالذكاء الاصطناعي من الطرفية [2]
- **إمكانات التوسعة:** مهارات Antigravity، وبروتوكول سياق النموذج (MCP)، والوكلاء المخصصون [4]
- **البوابة الرسمية:** antigravity.google [7]

## نظرة عامة ودور الواجهة في منصة Google Antigravity

**Google Antigravity CLI** (`agy`) هي واجهة الطرفية لمنصة التطوير المعتمدة على الوكلاء **Google Antigravity** (`antigravity.google`). وتتيح للمهندسين تفويض مهام البرمجة وتصحيح الأخطاء وسير عمل المشاريع إلى وكلاء الذكاء الاصطناعي من سطر الأوامر مباشرةً [2][3][7].

تنشر Google سلسلة من الدروس التطبيقية الرسمية ضمن **Google Codelabs**، منها درسان تمهيديان لاستخدام الواجهة (*Accelerating Development with Antigravity CLI* و*Hands-on with Antigravity CLI*) ودرس للبدء باستخدامها على Google Cloud (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## المهارات والتكامل مع MCP والتطوير القائم على المواصفات

تسلّط دروس Google Codelabs الضوء على ثلاثة أنماط أساسية لتنظيم العمل باستخدام Antigravity CLI [4][5]: - **مهارات Antigravity (Antigravity Skills)**: حزم تعليمات قابلة لإعادة الاستخدام تعدّها الفرق لكي يتبع الوكلاء إجراءات وأعرافًا وخطوات تحقق موحّدة عبر المستودعات [4]. - **بروتوكول سياق النموذج (MCP)**: يتيح ربط الأدوات بطريقة منظّمة كي يتمكن الوكلاء العاملون في الطرفية من التفاعل مع أدوات تطوير خارجية ومصادر للسياق [5]. - **التطوير القائم على المواصفات**: سير عمل متعدد الخطوات يُنفّذ من الطرفية ويجمع بين المواصفات والمهارات وأدوات MCP لتوجيه تنفيذ الوكلاء على نحو يمكن التنبؤ به [5].

## نقاش استهلاك حصة الاستخدام لدى الوكلاء المخصصين في نوفمبر 2026 (البلاغ رقم 1890)

في **26 نوفمبر 2026**، فتح مطوّر **البلاغ رقم 1890 على GitHub** في مستودع `google-antigravity/antigravity-cli` بعنوان «[خلل]: يستهلك `agy acp --agent <custom-agent>` في الإصدار 1.5.17 نحو أربعة أمثال ما يستهلكه في الإصدار 1.5.16 من حصة Gemini لكل وحدة نصية (token)» [1].

في نقاش البلاغ في المستودع الرسمي، أوضح أحد القائمين على صيانة المشروع أن الوكلاء المخصصين الذين يُستدعون عبر `--agent` يُضبطون على معدل خصم من الحصة أعلى من معدل تشغيل الوكلاء الافتراضيين [1]. ويعبّر رقم **أربعة أمثال تقريبًا** عن نتيجة رصدها مستخدم بعينه عند مقارنة الإصدارين `1.5.17` و`1.5.16` في ظروف اختباره. ولم يُنشر رسميًا معامل عام يسري على جميع الحسابات والنماذج [1].

## حدود المعلومات المتاحة وتفاصيل السياسة غير المؤكدة

حتى 29 نوفمبر 2026، أكّد ردّ أحد القائمين على صيانة المشروع في البلاغ رقم 1890 على GitHub أن استخدام الوكلاء المخصصين يخضع لمعدل خصم أعلى من الحصة. ولم تُنشر وثيقة رسمية تحدد معاملًا ثابتًا يسري على جميع الحسابات والنماذج، أو توضّح بدقة حدود تطبيق السياسة لكل فئة اشتراك، أو تحدد موعدًا مخططًا له لمراجعة طريقة احتساب استهلاك الوكلاء المخصصين من الحصة [1].

## الأسئلة الشائعة

### ما واجهة سطر الأوامر لـ Google Antigravity؟

هي واجهة سطر أوامر من Google تتيح، عبر الأمر `agy`، تفويض مهام تطوير البرمجيات إلى وكلاء البرمجة في Antigravity من الطرفية، وتدعم المهارات القابلة لإعادة الاستخدام وأدوات MCP وسير العمل على Google Cloud. [2][4][5][6][7]

### كيف يختلف الخصم من حصة الاستخدام بين الوكلاء الافتراضيين والوكلاء المخصصين في Antigravity CLI؟

في البلاغ رقم 1890 على GitHub، الذي فُتح في 26 نوفمبر 2026، أوضح أحد القائمين على صيانة المستودع أن تشغيل الوكلاء المخصصين يُخصم من الحصة بمعدل أعلى من تشغيل الوكلاء الافتراضيين. وجاء الرد بعدما لاحظ مستخدم أن استهلاك حصة Gemini في الإصدار 1.5.17 بلغ نحو أربعة أمثال الاستهلاك في الإصدار 1.5.16. [1]

### هل معامل «أربعة أمثال الحصة» ثابت ورسمي لجميع مستخدمي Antigravity CLI؟

لا. ورد هذا الرقم في بلاغ عن خلل قدّمه مستخدم قارن الإصدارين 1.5.17 و1.5.16 في ظروف اختباره. ولم يُنشر رسميًا معامل ثابت يسري على جميع الحسابات والنماذج. [1]

### ما الدروس الرسمية المتاحة لتعلّم استخدام Antigravity CLI؟

تنشر Google Codelabs دروسًا تطبيقية رسمية تغطي أساسيات Antigravity CLI، والتدريب العملي في الطرفية، وإعداد مهارات Antigravity، وسير العمل القائم على المواصفات باستخدام المهارات وMCP، والبدء باستخدام Antigravity على Google Cloud. [2][3][4][5][6]

## جمل قابلة للاقتباس

- واجهة Google Antigravity CLI (`agy`) هي أداة من Google لاستخدام وكلاء البرمجة في الطرفية، وترد وثائقها في دروس Google Codelabs الرسمية وعلى antigravity.google. [2][3][6][7]
- تدعم Antigravity CLI إعداد مهارات قابلة لإعادة الاستخدام وتشغيل سير عمل للوكلاء قائم على المواصفات ومتكامل مع أدوات بروتوكول سياق النموذج (MCP). [4][5]
- في 26 نوفمبر 2026، أفاد البلاغ رقم 1890 على GitHub في مستودع google-antigravity/antigravity-cli بأن تشغيل `agy acp --agent <custom-agent>` في الإصدار 1.5.17 استهلك من حصة Gemini لكل وحدة نصية (token) نحو أربعة أمثال ما استهلكه في الإصدار 1.5.16. [1]
- أوضح أحد القائمين على صيانة المشروع في رده على البلاغ رقم 1890 أن الوكلاء المخصصين يخضعون لمعدل خصم أعلى من الحصة، فيما يظل وجود معامل ثابت يسري على جميع الحسابات والنماذج غير مؤكّد. [1]

## الجدول الزمني

- 2026-11-26: فُتح البلاغ رقم 1890 على GitHub في مستودع google-antigravity/antigravity-cli للإبلاغ عن ارتفاع استهلاك حصة Gemini عند تشغيل الوكلاء المخصصين (`agy acp --agent`) في الإصدار 1.5.17 مقارنةً بالإصدار 1.5.16. [1]

## المصادر

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). نُشر 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (تم التحقق 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (تم التحقق 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (تم التحقق 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (تم التحقق 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (تم التحقق 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (تم التحقق 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (تم التحقق 2026-11-29; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "واجهة سطر الأوامر لـ Google Antigravity." الإصدار f2a8a1ab, 2026-11-29. https://mimirwiki.com/ar/wiki/google-antigravity-cli

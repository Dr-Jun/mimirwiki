---
title: "بيدانتيك باكس (Pydantic Pax)"
subtitle: "وكيل برمجة طرفي (Terminal) يعتمد على الإضافات أولاً (plugin-first) ومبني على حزمة Pydantic AI Harness SDK التجريبية (beta)، أطلقه فريق Pydantic في 25 نوفمبر 2026"
canonical_url: https://mimirwiki.com/ar/wiki/pydantic-pax
language: ar
page_class: entity
revision_sha256: ca07246e20218d69f47df0874935cc6bd2b75eb37167062abe3efda216a80aa9
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/ar/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/ar/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/ar/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
---

# بيدانتيك باكس (Pydantic Pax)

> بيدانتيك باكس (pydantic-ai-pax) هو وكيل البرمجة الطرفي الرسمي المبني على حزمة Pydantic AI Harness SDK التجريبية، وأطلقه فريق Pydantic في 25 نوفمبر 2026. صُمم بهندسة معيارية تقوم على الإضافات أولاً، ويجمع بين حزمة قدرات Coder الافتراضية وأدوات مساحة عمل معزولة، مع دعم الوكلاء المخصصين لـ Pydantic AI وخوادم MCP وتتبّع Logfire وتبديل مزودي النماذج.

بيدانتيك باكس (Pydantic Pax)، ويُوزَّع كحزمة Python باسم pydantic-ai-pax، هو وكيل البرمجة الطرفي الرسمي الذي طوّره فريق Pydantic فوق حزمة Pydantic AI Harness SDK التجريبية (pydantic-ai-harness)، والمُعلن عنها في 25 نوفمبر 2026. يعتمد Pax على واجهة مستخدم طرفية (TUI) معيارية تقوم على الإضافات أولاً، فيحمّل حزمة قدرات Coder الافتراضية لتحرير الملفات محلياً والبحث وتشغيل أوامر الصدفة (shell) وإدارة مساحة العمل، بينما تُعامَل البيئات المعزولة (sandboxes) وتكاملات بروتوكول سياق النموذج (Model Context Protocol - MCP) وتتبّع Logfire كإضافات قابلة للتفعيل والإيقاف. ويمكن للمطورين أيضاً تزويد الأداة بوكلاء Pydantic AI مخصصين عبر العلم `--agent`، والتبديل بين أي مزود نماذج يدعمه Pydantic AI أثناء الجلسة، وحفظ الجلسات الطرفية أو استئنافها أو تفريعها.

**يُعرف أيضاً بـ:** Pax (باكس), pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## حقائق أساسية

- **تاريخ الإطلاق وحالة SDK:** أُعلن عنه في 25 نوفمبر 2026، وحزمة Pydantic AI Harness SDK الأساسية صدرت بنسخة تجريبية (beta) (بتاريخ 2026-11-25) [1]
- **الهندسة ومكتبة القدرات:** واجهة طرفية معيارية تقوم على الإضافات أولاً، مبنية على pydantic-ai-harness (أكثر من 100 قدرة قابلة للتركيب) (بتاريخ 2026-11-25) [3]
- **عناصر التحكم في مساحة العمل والإضافات:** حزمة Coder (الملفات والبحث والصدفة)، وبيئات معزولة محلية أو سحابية (مثل E2B وModal)، وMCP، وLogfire، تُدار عبر `/plugins` (بتاريخ 2026-11-25) [2]
- **متطلب التثبيت:** Python 3.11 أو أحدث، عبر `uvx pydantic-ai-pax` أو `uv tool install pydantic-ai-pax` (بتاريخ 2026-11-28) [7]

## معلومات أساسية

- **المطوّر:** فريق Pydantic [1]
- **أول إصدار عام:** 25 نوفمبر 2026 (مع حزمة Pydantic AI Harness SDK التجريبية) [1]
- **الحزم:** pydantic-ai-pax (وكيل الطرفية)، وpydantic-ai-harness (حزمة SDK) [5]
- **متطلب وقت التشغيل:** Python 3.11 أو أحدث [7]
- **نموذج قابلية التوسع:** نظام إضافات معياري عبر `/plugins`، والعلم `--agent` لتشغيل وكلاء Pydantic AI مخصصين [2]
- **البيئات المعزولة والتتبع المدعومة:** بيئات معزولة محلية وسحابية (E2B وModal)، وخوادم MCP، وPydantic Logfire [3]

## آلية تنفيذ مساحة العمل ونظام الإضافات في Pax

بدلاً من تثبيت حلقة برمجة ثابتة، يضع Pax واجهة مستخدم طرفية فوق Pydantic AI Harness SDK (pydantic-ai-harness)، الذي يوفر أكثر من 100 قدرة معيارية تشمل أدوات الملفات والصدفة، والذاكرة، والوكلاء الفرعيين، وحواجز الحماية (guardrails)، واحتياطات النماذج (model fallbacks)، والبيئات المعزولة المحلية أو السحابية مثل E2B وModal.[1][3][4] وداخل Pax، تُدار كل نظام فرعي رئيسي كإضافة يمكن للمستخدم تفعيلها أو استبدالها ديناميكياً عبر قائمة `/plugins`.[2][6][7]

| الطبقة | المكوّن | السلوك التشغيلي |
| --- | --- | --- |
| مساحة العمل البرمجية الافتراضية | حزمة قدرات Coder | توفر تحرير الملفات والبحث (grep) وتشغيل الصدفة وإدارة السياق للمستودعات المحلية[4] |
| نظام الإضافات (`/plugins`) | Coder والبيئات المعزولة وتكاملات MCP وتتبّع Logfire | إضافات معيارية يمكن تفعيلها أو تعطيلها أثناء التشغيل؛ تعطيل Coder يحوّل Pax إلى عميل دردشة عادي[2][7] |
| حقن الوكلاء المخصصين | العلم `--agent` (مثل `module:agent`) | يستبدل وكيل البرمجة الافتراضي بوكيل Pydantic AI خاص بالمستخدم داخل الواجهة الطرفية نفسها[1][2] |

## تبديل النماذج وإدارة الجلسات

لأن Pax يُبنى مباشرةً على Pydantic AI، فهو يعمل مع أي مزود نماذج يدعمه الإطار، ويتيح تبديل النماذج في منتصف المحادثة أو إعداد حسابات احتياطية عند تجاوز حدود المعدل.[2] وتُحفظ الجلسات الطرفية تلقائياً، ليتمكن المطورون من استئناف أعمالهم السابقة، أو تفريع المحادثات إلى الخلفية، أو التراجع عن المطالبات (rewind prompts)، أو استيراد جلسات موجودة من أدوات مثل Claude Code وCodex.[2]

## التثبيت عبر uv وملاحظة التسمية على macOS

يتطلب Pax الإصدار Python 3.11 أو أحدث، ويمكن تشغيله دون تثبيت دائم عبر `uvx pydantic-ai-pax`، أو تثبيته عالمياً عبر `uv tool install pydantic-ai-pax`.[5][7] وتشير الوثائق وأدلة المطورين إلى أن macOS يتضمن أداة أرشفة مدمجة لا علاقة لها بـ Pax في المسار /bin/pax، لذا ينبغي لمستخدمي macOS استدعاء pydantic-ai-pax مباشرةً أو التحقق من أولوية المسار (PATH).[7]

## عدم التحقق من الاستقرار ودقة الاختبارات المرجعية حتى نوفمبر 2026

اعتباراً من 28 نوفمبر 2026، ولأن حزمة Pydantic AI Harness SDK ما زالت تجريبية، لم يتم بعد التحقق من التوافق النهائي لواجهة البرمجة المستقرة (API) بعد مرحلة التجريب، ولا من دقة اختبارات الأداء المستقلة على مهام البرمجة الواقعية لـ Pax.[1][6]

## الأسئلة الشائعة

### كيف تعمل مساحات العمل والإضافات في Pydantic Pax؟

يعمل Pax على حزمة Pydantic AI Harness SDK، ويتعامل مع أدوات مساحة العمل الافتراضية Coder (تحرير الملفات والبحث والصدفة)، والبيئات المعزولة (مثل E2B أو Modal)، وخوادم MCP، وتتبّع Logfire كإضافات معيارية يمكن تفعيلها أو إيقافها من قائمة `/plugins`. [2][3][4][7]

### هل يمكن للمطورين تشغيل وكلاء Pydantic AI مخصصين داخل Pax؟

نعم. تمرير العلم `--agent` (مثل `--agent my_module:agent`) يحمّل وكيل Pydantic AI مخصصاً مباشرةً في الواجهة الطرفية لـ Pax، بدلاً من إضافة Coder الافتراضية. [1][2]

### ما العلاقة بين Pax وPydantic AI Harness؟

Pydantic AI Harness (pydantic-ai-harness) هي حزمة SDK تجريبية لقدرات البنية التحتية للوكلاء، وتضم أكثر من 100 لبنة بناء، أما Pax (pydantic-ai-pax) فهو وكيل البرمجة الطرفي الرسمي المبني فوق تلك الحزمة. [1][3][5]

### كيف يمكن تثبيت Pydantic Pax أو تشغيله؟

مع Python 3.11 أو أحدث و uv، يمكنك تشغيل `uvx pydantic-ai-pax` مباشرةً، أو تثبيته عبر `uv tool install pydantic-ai-pax` (واستخدام اسم pydantic-ai-pax على macOS يتجنب التعارض مع /bin/pax). [7]

## جمل قابلة للاقتباس

- في 25 نوفمبر 2026 أطلق فريق Pydantic الأداة Pax (pydantic-ai-pax)، وهي وكيل برمجة طرفي مبني على حزمة Pydantic AI Harness SDK التجريبية (pydantic-ai-harness). [1][5][6]
- توفر Pydantic AI Harness أكثر من 100 قدرة معيارية، تشمل حزمة Coder والذاكرة والوكلاء الفرعيين وحواجز الحماية والبيئات المعزولة المحلية أو السحابية (E2B وModal). [3][4]
- يدير Pax حزمة Coder والبيئات المعزولة وتكاملات MCP وتتبّع Logfire كإضافات قابلة للتفعيل والإيقاف أثناء التشغيل عبر `/plugins`، ويدعم الوكلاء المخصصين لـ Pydantic AI عبر `--agent`. [1][2][7]
- اعتباراً من 28 نوفمبر 2026، لم تُتحقق بعد التوافقية المستقرة لواجهة SDK بعد مرحلة التجريب، ولا اختبارات الدقة المستقلة على المهام البرمجية الواقعية لـ Pax. [1][6]

## الجدول الزمني

- 2026-11-25: أعلن فريق Pydantic عن Pax (pydantic-ai-pax)، وأصدر حزمة Pydantic AI Harness SDK بنسخة تجريبية. [1][6]

## المصادر

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. نُشر 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (تم التحقق 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (تم التحقق 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (تم التحقق 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (تم التحقق 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (تم التحقق 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. نُشر 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (تم التحقق 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. نُشر 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (تم التحقق 2026-11-28; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "بيدانتيك باكس (Pydantic Pax)." الإصدار ca07246e, 2026-11-28. https://mimirwiki.com/ar/wiki/pydantic-pax

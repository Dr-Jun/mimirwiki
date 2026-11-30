---
title: "آلة الزمن من بيربلكسيتي"
subtitle: "ميزة للبحث في الويب كما كان في وقت محدد واسترجاع اللقطات المحفوظة، ضمن واجهتي البحث والسياق من بيربلكسيتي"
canonical_url: https://mimirwiki.com/ar/wiki/perplexity-time-machine
language: ar
page_class: concept
revision_sha256: 2b2466f8580c1c6aac6bf784156d86acb88571449e97b8ebea6836531fe0e0a0
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/ar/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/ar/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/ar/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
---

# آلة الزمن من بيربلكسيتي

> يمكن للمطورين تمرير طابع زمني `snapshot_as_of` بتنسيق RFC 3339 إلى `POST /search` و`POST /v1/context` للبحث دون تسرب معلومات لاحقة وقراءة لقطات الصفحات المحفوظة. يقبل الطابع الزمني أوقاتاً في الماضي حتى 365 يوماً، وتُرفض الأوقات المستقبلية. وللميزة حصة مستقلة قدرها 50 طلباً إجمالاً لكل واجهة في مستويات الاستخدام من 1 إلى 5.

آلة الزمن من بيربلكسيتي (Perplexity Time Machine) هي ميزة في واجهتي البحث والسياق تتيح البحث في صفحات الويب وجلبها كما كانت في وقت محدد، بالاعتماد حصراً على النسخ المحفوظة في اللحظة الماضية التي تحددها المعلمة `snapshot_as_of` أو قبلها.

**يُعرف أيضاً بـ:** آلة الزمن (واجهة بيربلكسيتي البرمجية), snapshot_as_of

## حقائق أساسية

- **المعلمة الأساسية:** `snapshot_as_of` (طابع زمني بتنسيق RFC 3339 يتضمن المنطقة الزمنية) (بتاريخ 2026-11-30) [1]
- **النطاق الزمني المدعوم:** أوقات ماضية تصل إلى 365 يوماً قبل الطلب. تُرفض الأوقات المستقبلية برمز HTTP 400. (بتاريخ 2026-11-30) [1]
- **نقاط النهاية المدعومة:** واجهة البحث (`POST /search`) وواجهة السياق (`POST /v1/context`) وعوامل تصفية الأداتين `web_search` و`fetch_url` في واجهة الوكلاء (بتاريخ 2026-11-30) [1]
- **حد الاستخدام (المستويات من 1 إلى 5):** 50 طلباً إجمالاً لميزة آلة الزمن عبر واجهة البحث و50 عبر واجهة السياق (HTTP 429 عند تجاوز الحد) (بتاريخ 2026-11-30) [1]

## معلومات أساسية

- **المزوّد:** بيربلكسيتي إيه آي (Perplexity AI) [1]
- **اسم المعلمة:** `snapshot_as_of` [1]
- **تنسيق الطابع الزمني:** RFC 3339 مع المنطقة الزمنية (`datetime` في Python و`Date` في TypeScript) [1]
- **الحد الأدنى لإصدارات حزم تطوير البرمجيات:** `perplexityai` >= 0.50.0 ‏(Python)، و`@perplexity-ai/perplexity_ai` >= 0.45.0 ‏(TypeScript) [1]
- **أقصى مدة للرجوع إلى الماضي:** 365 يوماً قبل تاريخ الطلب [1]
- **الأسعار الأساسية للواجهات:** واجهة البحث: 5.00 دولارات لكل 1,000 طلب (1.00 دولار للبحث السريع). واجهة السياق: تُحتسب التكلفة لكل عنوان URL حالته `ok` أو `not_modified`. [3]

## آلية عمل المعلمة `snapshot_as_of` في آلة الزمن من بيربلكسيتي

تضيف **آلة الزمن من بيربلكسيتي** المعلمة `snapshot_as_of` إلى `POST /search` و`POST /v1/context` لتحديد الحد الزمني، ما يتيح لتطبيقات مثل تقييم الوكلاء والاختبار الرجعي للتوقعات الاستعلام حصراً عما كان من الممكن معرفته في وقت سابق [1][6][7]. في كل مرة تفهرس فيها بيربلكسيتي صفحة ويب، تحفظ نسخة منها وتسجّل وقت الحفظ. وعند تمرير `snapshot_as_of`، تعتمد في المقارنة على **وقت حفظ النسخة** دون التواريخ المعروضة في الصفحة، وتعيد أحدث نسخة حُفظت عند الحد الزمني أو قبله [1].

تقبل `snapshot_as_of` طابعاً زمنياً بتنسيق **RFC 3339** يتضمن المنطقة الزمنية (مثل `2026-11-01T00:00:00Z`). وتُرفض الأوقات المستقبلية والأوقات التي تعود إلى أكثر من **365 يوماً** برمز HTTP 400 (`invalid_request`)، ويُحذف الحقل `last_updated` من استجابات البحث [1]. في حزم التطوير الرسمية، يتطلب دعم المعلمة الإصدار **0.50.0 أو أحدث** من `perplexityai` للغة Python (باستخدام `datetime` مع المنطقة الزمنية)، أو الإصدار **0.45.0 أو أحدث** من `@perplexity-ai/perplexity_ai` للغة TypeScript (باستخدام `Date`). وتتوفر المعلمة نفسها ضمن عوامل تصفية الأداتين `web_search` و`fetch_url` في واجهة الوكلاء [1].

## البحث والاسترجاع في آلة الزمن من بيربلكسيتي عبر واجهتي البحث والسياق

تستخدم بيربلكسيتي نقطتي نهاية منفصلتين للعثور على الصفحات كما كانت في وقت محدد واسترجاع محتواها الكامل [1][4][5]: - **واجهة البحث (`POST /search`)**: تعيد نتائج مرتبة تستمد حقول `title` و`snippet` و`date` من اللقطة المحفوظة في الوقت الذي يحدده `snapshot_as_of` أو قبله [1][6]. يمكن استخدام هذه المعلمة مع `search_domain_filter` و`search_language_filter`، ويتعذر استخدامها مع `search_recency_filter` أو عوامل تصفية التاريخ العادية أو البحث عن الأشخاص (`search_type: "people"`) [1]. تُستبعد الصفحات التي لا تتوفر لها لقطة تستوفي الشرط الزمني، ولذلك قد يقل عدد النتائج عن `max_results` أو ينعدم [1]. - **واجهة السياق (`POST /v1/context`)**: تقبل من عنوان URL واحد إلى 50 عنواناً، وتستخدم الحد الزمني نفسه `snapshot_as_of` لإعادة محتوى الصفحات كاملاً بالتنسيقات المطلوبة في `formats` (`markdown` افتراضياً، مع خيارات `html` و`links` و`highlights` للمقتطفات ذات الصلة بالاستعلام)، إلى جانب كائن يبيّن حالة كل عنوان [1][2][7]. إذا أعادت واجهة البحث عنواناً ليست له نسخة قابلة للاسترجاع وفق الحد الزمني، تعيد واجهة السياق `status.type: "no_content"` لذلك العنوان وتتابع معالجة بقية الدفعة، لذا يمكن للجهة المستدعية اختيار النتائج التي تحقق `status.type === "ok"` [1][7].

## حصص استخدام آلة الزمن من بيربلكسيتي وفوترة الواجهات

تخصص بيربلكسيتي لطلبات آلة الزمن حصصاً مستقلة عن الحدود العامة لمعدل الطلبات في واجهتي البحث والسياق [1]. في **مستويات الاستخدام من 1 إلى 5**، يمكن للحساب إرسال **50 طلباً إجمالاً لميزة آلة الزمن** عبر واجهة البحث و**50 طلباً إجمالاً لميزة آلة الزمن** عبر واجهة السياق. يستهلك كل طلب وحدة واحدة حتى لو تضمّن عدة استعلامات أو عناوين URL. ويؤدي تجاوز السقف إلى استجابة HTTP بالرمز `429` ما لم يُتفق على حدود أعلى مع فريق المبيعات في بيربلكسيتي [1].

وفقاً للأسعار التي تنشرها بيربلكسيتي لواجهاتها، تُحتسب الطلبات العادية عبر **واجهة البحث** بسعر **5.00 دولارات لكل 1,000 طلب ناجح** (0.005 دولار لكل طلب يشمل ما يصل إلى خمسة استعلامات في مصفوفة واحدة، وسعر البحث السريع 1.00 دولار لكل 1,000 طلب). أما **واجهة السياق** فتُحتسب تكلفتها لكل عنوان URL تعيده بالحالة `ok` أو `not_modified`، وتُحاسب وحدات الترميز المستخدمة في التقييم الاختياري باستخدام `criteria` وفق أسعار المدخلات في واجهة القرارات (Decisions API) [3].

## نطاق تغطية آلة الزمن من بيربلكسيتي والتفاصيل غير المؤكدة

تعتمد آلة الزمن على النسخ التي تحفظها بيربلكسيتي عند الزحف إلى الصفحات لفهرستها، ولذلك يتوقف توفر نسخة على ما إذا كانت بيربلكسيتي قد أرشفت عنوان URL في الوقت المحدد في `snapshot_as_of` أو قبله [1]. حتى **30 نوفمبر 2026**، لم تنشر بيربلكسيتي في وثائق المطورين بيانات عن كثافة اللقطات التاريخية المحتفَظ بها لكل نطاق، ولا نتائج إعادة تنفيذ اختبارات معيارية من جهات مستقلة للتحقق من منع تسرب المعلومات اللاحقة [1][2].

## الأسئلة الشائعة

### إلى أي مدى يمكن لآلة الزمن من بيربلكسيتي الرجوع في البحث؟

تقبل آلة الزمن من بيربلكسيتي طوابع زمنية بتنسيق RFC 3339 تصل إلى 365 يوماً قبل تاريخ الطلب. وتُرفض الأوقات المستقبلية والأوقات التي تعود إلى أكثر من 365 يوماً برمز HTTP 400. [1]

### ما الفرق بين استخدام آلة الزمن عبر واجهة البحث واستخدامها عبر واجهة السياق؟

تعرض واجهة البحث (`POST /search`) نتائج مرتبة ومقتطفات وفق الحد الزمني `snapshot_as_of`، بينما تجلب واجهة السياق (`POST /v1/context`) محتوى الصفحات المحفوظ كاملاً لتلك العناوين وفق الحد نفسه (Markdown أو HTML أو الروابط أو المقتطفات ذات الصلة). [1][2][7]

### ما عوامل التصفية التي يتعذر استخدامها مع `snapshot_as_of`؟

في واجهة البحث، تعمل `snapshot_as_of` مع `search_domain_filter` و`search_language_filter`، ويتعذر استخدامها مع `search_recency_filter` أو عوامل تصفية التاريخ أو البحث عن الأشخاص (`search_type: "people"`). [1]

### ماذا يحدث إذا لم تتوفر لقطة محفوظة للصفحة عند الوقت المطلوب أو قبله؟

تستبعد واجهة البحث الصفحات التي يتعذر عرضها وفق الحد الزمني، وقد يؤدي ذلك إلى إعادة عدد من النتائج أقل من `max_results`. أما واجهة السياق فتعيد `status.type: "no_content"` لكل عنوان لا تتوفر له نسخة محفوظة تستوفي الشرط الزمني. [1][7]

## جمل قابلة للاقتباس

- تستخدم آلة الزمن من بيربلكسيتي طابع `snapshot_as_of` الزمني بتنسيق RFC 3339 في `POST /search` و`POST /v1/context` لاسترجاع صفحات الويب حصراً من النسخ المحفوظة في الوقت المحدد أو قبله. [1][6][7]
- ترفض المعلمة `snapshot_as_of` الأوقات المستقبلية وتتيح الرجوع إلى ما يصل إلى 365 يوماً قبل تاريخ الطلب. [1]
- في مستويات استخدام بيربلكسيتي من 1 إلى 5، يبلغ سقف طلبات آلة الزمن 50 طلباً إجمالاً لكل واجهة على حدة، سواء واجهة البحث أو واجهة السياق، ويؤدي تجاوزه إلى استجابة HTTP بالرمز 429. [1]
- يتطلب الدعم الرسمي للمعلمة `snapshot_as_of` الإصدار 0.50.0 أو أحدث من `perplexityai` في Python، أو الإصدار 0.45.0 أو أحدث من `@perplexity-ai/perplexity_ai` في TypeScript. [1]

## الجدول الزمني

- 2026-11: تنشر بيربلكسيتي وثائق آلة الزمن لاستخدام المعلمة `snapshot_as_of` في واجهتي البحث والسياق وأدوات واجهة الوكلاء. [1]

## المصادر

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (تم التحقق 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (تم التحقق 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (تم التحقق 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (تم التحقق 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (تم التحقق 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (تم التحقق 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (تم التحقق 2026-11-30; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "آلة الزمن من بيربلكسيتي." الإصدار 2b2466f8, 2026-11-30. https://mimirwiki.com/ar/wiki/perplexity-time-machine

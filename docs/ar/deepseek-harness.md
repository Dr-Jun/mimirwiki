---
title: "DeepSeek Harness"
subtitle: "بيئة تشغيل مفتوحة المصدر لوكلاء الذكاء الاصطناعي، تعتمد على الإضافات وتطوّرها DeepSeek AI، وتضم موصّلات تجريبية للمراسلة"
canonical_url: https://mimirwiki.com/ar/wiki/deepseek-harness
language: ar
page_class: entity
revision_sha256: 2adcc5e247fe5a3f363c3c6db5fb31b9337bf9413fb3e2dcfe448deed904e741
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/ar/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/ar/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/ar/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness ‏(dsh) هو إطار تشغيل مفتوح المصدر لوكلاء الذكاء الاصطناعي من DeepSeek AI، يعتمد على إضافات Cordis ويتوفر في إصدار معاينة للمطوّرين. قدّم الإصدار التمهيدي dsh-v0.2.3-alpha.3 في 28 نوفمبر 2026 حزمتي المراسلة الفورية التجريبيتين @deepseek-ai/dsh-im و@deepseek-ai/dsh-im-bundle لمنصتَي Feishu/Lark وQQ، إلى جانب إدارة موصّلات MCP وإضافات صوتية.

DeepSeek Harness (`dsh`) هو بيئة تشغيل وإطار لتنفيذ مهام وكلاء الذكاء الاصطناعي، تطوّره DeepSeek AI وتتيح شفرته المصدرية. ويعتمد على بنية تقوم على مبدأ «كل شيء إضافة» باستخدام Cordis. يتوفر في إصدار معاينة للمطوّرين عبر npm (`npx @deepseek-ai/dsh web`) وGitHub، ويفصل نموذج اللغة الأساسي عن استضافة جلسات الوكلاء وموصّلات الأدوات وواجهات المستخدم. وأضاف الإصدار التمهيدي `dsh-v0.2.3-alpha.3`، المنشور في 28 نوفمبر 2026 بالتوقيت العالمي المنسّق، إضافات تجريبية للمراسلة الفورية (IM)، والإدخال الصوتي وتوليد الكلام، ومعاينة أصلية لملفات Office، وعلامة تبويب «الموصّلات» لخوادم بروتوكول سياق النموذج (MCP).

**يُعرف أيضاً بـ:** dsh, @deepseek-ai/dsh

## حقائق أساسية

- **المطوّر:** DeepSeek AI [1]
- **البنية:** بيئة تشغيل تستخدم Cordis وتقوم على مبدأ «كل شيء إضافة» [1]
- **أحدث إصدار تمهيدي:** dsh-v0.2.3-alpha.3 (صدر في 28 نوفمبر 2026 بالتوقيت العالمي المنسّق) (بتاريخ 2026-11-30) [2]
- **مرحلة التطوير:** معاينة للمطوّرين (يُتوقّع إدخال تغييرات تؤثر في التوافق مع الإصدارات السابقة) (بتاريخ 2026-11-30) [1]
- **واجهة الويب المحلية الافتراضية:** http://127.0.0.1:3080 باستخدام الأمر npx @deepseek-ai/dsh web (بتاريخ 2026-11-30) [1]

## معلومات أساسية

- **اسم المشروع:** DeepSeek Harness (dsh) [1]
- **المطوّر:** DeepSeek AI [1]
- **إطار عمل الإضافات:** Cordis [1]
- **متطلبات التشغيل:** Node.js ‏(npm أو pnpm) [1]
- **وسم الإصدار التمهيدي:** dsh-v0.2.3-alpha.3 (2026-11-28 بالتوقيت العالمي المنسّق) [2]
- **حزم المراسلة الفورية التجريبية:** @deepseek-ai/dsh-im، @deepseek-ai/dsh-im-bundle [3]
- **مهايئات المراسلة الفورية الموثّقة:** Feishu/Lark (يتطلب إعدادًا لتفعيله)، وQQ (مضمّن ومعطّل افتراضيًا) [4]

## بنية DeepSeek Harness وفصله عن النماذج

DeepSeek Harness (`dsh`) هو بيئة تشغيل مفتوحة المصدر لتنفيذ مهام الوكلاء، طوّرتها DeepSeek AI باستخدام Cordis وفق مبدأ «كل شيء إضافة».[1][6] وفي منظومة الذكاء الاصطناعي، يتولى النموذج التأسيسي مهام النمذجة، بينما يتولى DeepSeek Harness التنفيذ. فهو يستضيف جلسات الوكلاء، ويدير أشجار ملفات مساحات العمل وأشجار عمل Git، ويربط الأدوات الخارجية وخوادم بروتوكول سياق النموذج (MCP)، ويعرض واجهات الجلسات مثل واجهة الويب المحلية أو واجهات سطح المكتب.[1][2]

يصف المستودع DeepSeek Harness صراحةً بأنه إصدار معاينة للمطوّرين يتطور بسرعة ويشهد تغييرات تؤثر في التوافق مع الإصدارات السابقة.[1] يمكن لمن لديهم Node.js تشغيل واجهة الويب المحلية على `http://127.0.0.1:3080` باستخدام `npx @deepseek-ai/dsh web`، مع خيار `--no-open` لمنع فتح المتصفح تلقائيًا، أو البناء من الشفرة المصدرية بتشغيل `pnpm install` ثم `pnpm run build` ثم `pnpm dsh web`.[1]

## ميزات الإصدار v0.2.3-alpha.3 من DeepSeek Harness

قدّم الإصدار التمهيدي `dsh-v0.2.3-alpha.3` ‏(معرّف تسجيل التغيير `841f76d`)، المنشور في 28 نوفمبر 2026 بالتوقيت العالمي المنسّق، عدة إضافات جديدة وتحديثات لسير العمل.[2][5] ومن أبرز ما توثّقه ملاحظات الإصدار إدخال الصوت عبر خدمة DeepSeek السحابية لتحويل الكلام إلى نص، وإضافة تجريبية لتحويل ردود المساعد المكتملة إلى كلام باستخدام خدمة DeepSeek لتوليد الكلام، وإضافة تجريبية لمعاينة ملفات Office مباشرةً على سطح المكتب، وإضافة تجريبية للمراسلة الفورية (IM) تتيح بدء مهام الوكيل وتلقّي ردوده في المحادثات الجماعية والمباشرة.[2]

أضاف الإصدار نفسه علامة تبويب «الموصّلات» في صفحة إدارة الإضافات لتثبيت الموصّلات الرسمية وإعداد خوادم MCP المخصصة أو اختبارها. كما وسّع خيارات الإدخال للوكلاء الفرعيين لتشمل تبديل النموذج وإرفاق الصور، وأتاح تجهيز التغييرات وتسجيلها في أشجار عمل Git المرتبطة، وأضاف دعمًا موحدًا لمراجعة طلبات السحب في GitHub وطلبات الدمج في GitLab.[2]

## حزم المراسلة الفورية التجريبية ومهايئاتها في DeepSeek Harness

يوزّع DeepSeek Harness منظومة المراسلة التجريبية على حزمتين موثّقتين عند الوسم `dsh-v0.2.3-alpha.3`: ‏`@deepseek-ai/dsh-im` و`@deepseek-ai/dsh-im-bundle`.[3][4] تعمل `@deepseek-ai/dsh-im` مضيفًا للمراسلة الفورية مستقلًا عن منصة المراسلة. وهي تسمح بالمحادثات وفق قواعد محددة، وتخزن الرسائل الواردة من المحادثات المسموح بها بأرقام تسلسلية مستقلة لكل محادثة، وتوجّه الرسائل إلى جلسات الوكلاء المستضافة عبر سلسلة المعالجة `im/message`، وتدير سجلات دائمة لتسليم الرسائل إلى صندوق الوارد ولإيصالات نشر الرسائل الصادرة، وتتيح أدوات `im_*`.[3]

تجمع `@deepseek-ai/dsh-im-bundle` هذا المضيف مع نواة Satori للمراسلة الفورية ومهايئَي Feishu/Lark وQQ وأوامر المحادثة التي تبدأ بشرطة مائلة، لربط المحادثات المسموح بها بجلسة وكيل مشتركة ومستمرة.[4] وتوضح وثائق الحزمة أنها تتطلب تثبيتًا صريحًا لأنها غير مضمّنة افتراضيًا، وأنها تحتاج إلى تطبيق Feishu وتخزين محلي دائم. وتُضبط قوائم المرسلين المسموح لهم وأذونات الكتابة بتعديل ملف الإعدادات، ويأتي مهايئ QQ مضمّنًا ومعطّلًا افتراضيًا.[4]

## نطاق DeepSeek Harness والتفاصيل غير المؤكدة

تستند الميزات الواردة في هذه المقالة عن DeepSeek Harness إلى مستودع GitHub العام، وملاحظات الإصدار `dsh-v0.2.3-alpha.3`، وملفات README للحزم التجريبية، وصفحة DeepSeek الرسمية للإطار التي جرى التحقق منها في 30 نوفمبر 2026.[1][2][3][4][5][6] ولا تزال مواعيد بلوغ الاستقرار اللازم للإتاحة العامة، وصيانة مهايئات قنوات المراسلة على المدى الطويل خارج النطاق التجريبي الموثّق، ونتائج التقييم المستقل لموثوقية التشغيل المطوّل في بيئات الإنتاج أمورًا غير مؤكدة.[1][4]

## الأسئلة الشائعة

### ما الفرق بين نموذج الذكاء الاصطناعي وDeepSeek Harness وإضافات المراسلة الفورية التجريبية؟

يولّد نموذج الذكاء الاصطناعي الاستدلالات والنصوص، ويتولى DeepSeek Harness، وهو بيئة تشغيل مبنية على Cordis، إدارة جلسات الوكلاء ومساحات العمل وأدوات MCP. وتربط حزمتا المراسلة الفورية التجريبيتان (@deepseek-ai/dsh-im و@deepseek-ai/dsh-im-bundle) قنوات المحادثة المسموح بها بتلك الجلسات المستضافة. [1][2][3][4]

### كيف يُشغّل DeepSeek Harness محليًا؟

بعد تثبيت Node.js، يمكن تشغيل الأمر npx @deepseek-ai/dsh web لبدء تشغيل واجهة الويب المحلية على http://127.0.0.1:3080، أو استنساخ مستودع GitHub وتشغيل pnpm install ثم pnpm run build ثم pnpm dsh web. [1]

### ما منصات المراسلة الموثّقة في حزمة @deepseek-ai/dsh-im-bundle؟

تضم الحزمة @deepseek-ai/dsh-im-bundle عند الوسم dsh-v0.2.3-alpha.3 نواة Satori للمراسلة الفورية ومهايئَي Feishu/Lark وQQ. ويتطلب Feishu تطبيقًا على منصته وتخزينًا محليًا دائمًا، ويأتي مهايئ QQ مضمّنًا ومعطّلًا افتراضيًا. [4]

### هل يُعد DeepSeek Harness مستقرًا للاستخدام في بيئات الإنتاج؟

لا. يذكر المستودع أن DeepSeek Harness في مرحلة المعاينة للمطوّرين، وأنه يتطور بسرعة مع تغييرات تؤثر في التوافق مع الإصدارات السابقة. وحزمة المراسلة الفورية تجريبية وتتطلب تثبيتًا صريحًا. [1][4]

## جمل قابلة للاقتباس

- DeepSeek Harness ‏(dsh) هو إطار مفتوح المصدر لتشغيل وكلاء الذكاء الاصطناعي، طوّرته DeepSeek AI ببنية إضافات تعتمد على Cordis. [1]
- يُشغّل الأمر npx @deepseek-ai/dsh web واجهة الويب الخاصة بـ DeepSeek Harness على http://127.0.0.1:3080 افتراضيًا. [1]
- أضاف الإصدار التمهيدي dsh-v0.2.3-alpha.3، المنشور في 28 نوفمبر 2026 بالتوقيت العالمي المنسّق، ميزات المراسلة الفورية التجريبية، والإدخال الصوتي، وتوليد الكلام، ومعاينة ملفات Office على سطح المكتب، وعلامة تبويب «الموصّلات» لخوادم MCP. [2]
- تعمل @deepseek-ai/dsh-im مضيفًا للمراسلة الفورية مستقلًا عن منصة المراسلة، وتدير قبول المحادثات وفق قواعد، وتخزين تسلسل الرسائل لكل محادثة، والاحتفاظ بالإيصالات بصورة دائمة، وجلسات الوكلاء المستضافة. [3]
- @deepseek-ai/dsh-im-bundle حزمة تجريبية اختيارية تجمع نواة Satori للمراسلة الفورية ومهايئ Feishu/Lark ومهايئ QQ المعطّل افتراضيًا. [4]

## الجدول الزمني

- 2026-11-28: تنشر DeepSeek AI الإصدار التمهيدي dsh-v0.2.3-alpha.3، الذي يضيف إضافات تجريبية للمراسلة الفورية، وعلامة تبويب «الموصّلات» لخوادم MCP، وميزات صوتية، ومعاينة ملفات Office. [2][5]

## المصادر

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (تم التحقق 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). نُشر 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (تم التحقق 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (تم التحقق 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (تم التحقق 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (تم التحقق 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (تم التحقق 2026-11-30; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "DeepSeek Harness." الإصدار 2adcc5e2, 2026-11-30. https://mimirwiki.com/ar/wiki/deepseek-harness

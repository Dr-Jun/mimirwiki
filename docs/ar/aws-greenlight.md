---
title: "AWS Greenlight"
subtitle: "خدمة الاستدلال الآلي من AWS التي تحول قواعد الأعمال إلى سياسات خارجية موثقة لوكلاء الذكاء الاصطناعي"
canonical_url: https://mimirwiki.com/ar/wiki/aws-greenlight
language: ar
page_class: entity
revision_sha256: e0139001af14f3a8e4bc91d5ccb31db323c6c3ec9cf8ba96aa7318494649357b
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/ar/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/ar/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/ar/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
---

# AWS Greenlight

> أُعلن عن AWS Greenlight في إصدار المعاينة بتاريخ 1 ديسمبر 2026 خلال مؤتمر AWS re:Invent، وهي تترجم الإجراءات المكتوبة باللغة الطبيعية أو الموثقة إلى منطق صوري وتستخدم محللها Dogwood analyzer للبحث في كل تسلسل ممكن لاستدعاءات أدوات الوكيل داخل الجلسة قبل تفعيل السياسات. وعلى عكس اختبارات الوحدة التي تفحص الأمثلة المكتوبة فقط، تحدد Greenlight ما إذا كانت القاعدة Verified أو Not verified (مع تتبع مثال مضاد) أو Inconclusive، ويمكنها إعادة تشغيل سجلات الاستدعاء السابقة لمعاينة أثر التطبيق. ولا يزال موعد الإتاحة العامة ونطاق ما بعد المعاينة غير معلنين.

AWS Greenlight (الموثقة رسميا باسم AWS Greenlight for Agents) هي خدمة استدلال آلي من Amazon Web Services (AWS) تحول قواعد الأعمال الموثقة إلى سياسات خارجية تحكم استدعاءات الأدوات التي يمكن لوكيل الذكاء الاصطناعي تنفيذها.

**يُعرف أيضاً بـ:** AWS Greenlight for Agents

## حقائق أساسية

- **المزود:** Amazon Web Services (AWS) [1]
- **إصدار المعاينة:** 1 ديسمبر 2026 (AWS re:Invent) [1]
- **التقنية الأساسية:** الاستدلال الآلي / المنطق الصوري (Dogwood analyzer) [5]
- **نتائج التحقق:** Verified أو Not verified (مع التتبع) أو Inconclusive [5]
- **الحالة (بتاريخ 2026-12-02):** إصدار معاينة بموجب شروط خدمة AWS (بتاريخ 2026-12-02) [5]

## معلومات أساسية

- **اسم الخدمة:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **المزود:** Amazon Web Services (AWS) [1]
- **تاريخ الإعلان:** 1 ديسمبر 2026 [1]
- **مرحلة الإصدار:** معاينة (قابلة للتغيير) [5]
- **محرك التحقق:** Dogwood analyzer (محلل منطق صوري) [6]
- **طبقة التنفيذ:** سياسات خارجية حتمية لاستدعاء الأدوات [3]
- **تقنية AWS ذات الصلة:** نفس فئة الاستدلال الآلي المستخدمة في IAM Access Analyzer [5]
- **اهتمام الشركاء المبكر:** Accenture وDatadog وDelta وPwC وSalesforce وServiceNow [3]

## نظرة عامة على AWS Greenlight ومعاينة ديسمبر 2026

أُعلن عن AWS Greenlight (AWS Greenlight for Agents) في إصدار المعاينة من قِبل Amazon Web Services في 1 ديسمبر 2026 خلال مؤتمر AWS re:Invent.[1][2][3] وتقدم AWS الخدمة بوصفها طبقة تحكم حتمية خارجية لوكلاء الذكاء الاصطناعي المستقلين، مع تطبيق تقنيات الاستدلال الآلي الصوري التي استخدمتها AWS لعقد من الزمن في أنظمة مثل IAM Access Analyzer.[3][5]

وفي إعلان الإطلاق، ذكرت Amazon شركات Accenture وDatadog وDelta Air Lines وPwC وSalesforce وServiceNow ضمن المؤسسات التي تستكشف AWS Greenlight لفرض حدود الأعمال على الوكلاء المستقلين دون الحاجة إلى متخصصين داخليين في الأساليب الصورية.[3]

## كيف تحول AWS Greenlight القواعد وتتحقق من سياسات الوكلاء

تزود المؤسسات خدمة AWS Greenlight بإجراءات موثقة أو قواعد أعمال باللغة الطبيعية، فتقوم بترجمتها إلى سياسات قابلة للتنفيذ تتحكم في استدعاءات الأدوات التي يمكن لوكيل الذكاء الاصطناعي إجراؤها.[5] وقبل التفعيل، تحول Greenlight تلك السياسات إلى منطق صوري وتشغل محلال على كل تسلسل ممكن لاستدعاءات الأدوات داخل الجلسة للتحقق مما إذا كان أي مسار ينتهك القاعدة المقصودة.[5]

وفي مثال استرداد الأموال الخاص بـ AWS، إذا كانت سياسة الشركة تشترط موافقة المدير لأي استرداد يتجاوز 500.00 دولار، تنشئ Greenlight سياسة ترفض المبالغ الأكبر حتى يتم استدعاء أداة الموافقة، وتعيد تشغيل سجل الاستدعاءات السابق لإظهار الاستدعاءات التاريخية التي كانت ستُحظر، وتتحقق من عدم وجود أي تسلسل استدعاءات في الجلسة يمكنه تجاوز الموافقة.[5]

## نتائج محلل Dogwood في AWS Greenlight والقيود الموثقة

وفقًا لدليل مستخدم AWS Greenlight، يتم إجراء فحوصات السياسات بواسطة Dogwood analyzer باستخدام مجموعة السياسات ومخطط الأدوات المولد والافتراضات المتعلقة بكيفية تسجيل المنصة للاستدعاءات.[6] ويعيد كل فحص حالة صريحة إلى جانب افتراضاته: Verified أو Verified assuming (عندما يتعذر فحص سلوك الإرجاع للأداة مباشرة) أو Verified not replayed أو Holds only for these spellings (لقواعد السلاسل النصية الدقيقة أو الأنماط) أو Not verified (مع إرجاع تتبع استدعاء لمثال مضاد) أو Inconclusive.[5][6]

وتوثق AWS بشكل منفصل قيود تحليل السياسات وفحص الأذونات وفحص الشبكة، مشيرة إلى أن قواعد السلاسل النصية الدقيقة لا تغطي تلقائيًا التهجئات البديلة للقيمة نفسها وأن Greenlight لا يمكنها فحص المنطق الداخلي داخل القيمة المرجعة من استدعاء أداة خارجية.[6]

## حالة معاينة AWS Greenlight والعناصر غير المؤكدة

تُقدَّم خدمة AWS Greenlight for Agents كإصدار معاينة بموجب شروط خدمة AWS وتظل قابلة للتغيير.[5]

وحتى 2 ديسمبر 2026، لم تعلن AWS عن موعد الإتاحة العامة (GA)، ولا عن التسعير أو توسيع تغطية المنصات بعد المعاينة، ولا عن نتائج الامتثال في بيئات الإنتاج المقاسة بشكل مستقل لدى الشركات المتبنية للخدمة.[1][5][7]

## الأسئلة الشائعة

### كيف تطبق AWS Greenlight قواعد الأعمال المكتوبة باللغة الطبيعية على وكلاء الذكاء الاصطناعي؟

تحول AWS Greenlight قواعد الأعمال الموثقة أو المكتوبة باللغة الطبيعية إلى سياسات صورية تتحكم في استدعاءات أدوات الوكيل، وتعيد تشغيل سجلات الاستدعاءات السابقة لمعاينة الأثر، وتستخدم التحقق بالمنطق الصوري لفحص كل تسلسل استدعاءات ممكن قبل التنفيذ. [5]

### ما هو محلل Dogwood analyzer في AWS Greenlight؟

محلل Dogwood analyzer هو محرك الاستدلال الآلي في AWS Greenlight الذي يقرأ مجموعة السياسات ومخططات الأدوات وافتراضات التسجيل في المنصة لإرجاع حالات مثل Verified أو Not verified (مع تتبع مثال مضاد) أو Inconclusive. [5][6]

### ما القيود التي توثقها AWS لخدمة AWS Greenlight؟

توضح AWS أن Greenlight لا يمكنها الاطلاع على ما يرجعه استدعاء الأداة الخارجية داخليًا بالفعل، وأن سياسات السلاسل النصية الدقيقة أو الأنماط تسري فقط على تلك التهجئات المحددة، وأن ميزات المعاينة قابلة للتغيير. [5][6]

### هل خدمة AWS Greenlight متاحة بشكل عام؟

لا. حتى 2 ديسمبر 2026، لا تزال AWS Greenlight for Agents في إصدار المعاينة بموجب شروط خدمة AWS، ولم يُعلن عن أي موعد للإتاحة العامة. [1][5]

## جمل قابلة للاقتباس

- أعلنت AWS عن AWS Greenlight for Agents في إصدار المعاينة بتاريخ 1 ديسمبر 2026 خلال مؤتمر AWS re:Invent. [1][2][3]
- تحول AWS Greenlight قواعد الأعمال إلى سياسات خارجية تتحكم في استدعاءات أدوات وكلاء الذكاء الاصطناعي وتتحقق منها باستخدام الاستدلال الآلي بالمنطق الصوري. [3][5]
- تستخدم AWS Greenlight محلل Dogwood analyzer لإرجاع حالات تشمل Verified أو Not verified مع تتبع مثال مضاد أو Inconclusive، مع سرد الافتراضات الصريحة. [5][6]
- يمكن لـ AWS Greenlight إعادة تشغيل سجلات الاستدعاءات السابقة قبل تفعيل السياسة لإظهار الإجراءات التاريخية التي كانت ستُحظر. [5]
- أدرجت Amazon شركات Accenture وDatadog وDelta Air Lines وPwC وSalesforce وServiceNow ضمن الشركات التي تستكشف AWS Greenlight. [3]

## الجدول الزمني

- 2026-12-01: تعلن AWS عن إصدار المعاينة لخدمة AWS Greenlight for Agents في مؤتمر AWS re:Invent، مع نشر وثائق المستخدم والقيود. [1][2][3][5]

## المصادر

1. AWS Greenlight Preview Announcement. Amazon Web Services. نُشر 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (تم التحقق 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. نُشر 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (تم التحقق 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). نُشر 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (تم التحقق 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (تم التحقق 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (تم التحقق 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (تم التحقق 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (تم التحقق 2026-12-02; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "AWS Greenlight." الإصدار e0139001, 2026-12-02. https://mimirwiki.com/ar/wiki/aws-greenlight

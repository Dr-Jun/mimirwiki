---
title: "Amazon Ergo"
subtitle: "نموذج لغوي مفتوح الأوزان ببنية مزيج الخبراء من Amazon Frontier Model Research للبرمجة والوكلاء المؤسسيين"
canonical_url: https://mimirwiki.com/ar/wiki/amazon-ergo
language: ar
page_class: entity
revision_sha256: 5dda0591241bb82b6e3fccecbdb6bcb214584623574558b1ed9ef8310d2a3674
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/ar/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/ar/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/ar/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
---

# Amazon Ergo

> أُعلن عن Amazon Ergo في 1 ديسمبر 2026 بوصفه أول نموذج مفتوح الأوزان تطوره أمازون داخلياً، ويضم 1.1 تريليون معلمة إجمالية و55 مليار معلمة نشطة لكل رمز. يدعم النموذج نافذة سياق تصل إلى مليون رمز وما يصل إلى 131,072 رمزاً في المخرجات. تتوفر الأوزان للتنزيل عبر Hugging Face بموجب ترخيص Amazon Ergo Open-Weights License، كما توفر AWS استضافة مُدارة على Amazon Bedrock بسعر 1.00 دولار لكل مليون رمز إدخال و3.00 دولارات لكل مليون رمز إخراج (فئة Global CRIS Standard). وقد أطلق فريقا SGLang وMiles دعماً للتشغيل وما بعد التدريب منذ اليوم الأول للإطلاق.

Amazon Ergo (المعروف رسمياً باسم Amazon Ergo-1.0) هو نموذج لغوي مفتوح الأوزان يعتمد على بنية مزيج الخبراء (MoE)، طوّرته Amazon Frontier Model Research (FMR) لهندسة البرمجيات وسير عمل الوكلاء المؤسسيين متعدد الخطوات.

**يُعرف أيضاً بـ:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo, أمازون إيرغو

## حقائق أساسية

- **المطور:** Amazon Frontier Model Research (FMR) [1]
- **تاريخ الإصدار:** 1 ديسمبر 2026 [1]
- **البنية:** محول MoE (1.1 تريليون إجمالي، 55 مليار نشطة لكل رمز) [2]
- **السياق والمخرجات:** سياق مليون رمز؛ حد أقصى للمخرجات 128K (131,072) [3]
- **تسعير Bedrock:** 1.00 $ إدخال / 3.00 $ إخراج لكل مليون رمز (Global CRIS) [3]

## معلومات أساسية

- **اسم النموذج:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **المطور:** Amazon Frontier Model Research (FMR) [1]
- **تاريخ الإصدار:** 1 ديسمبر 2026 [1]
- **نوع النموذج:** محول MoE نصي مفتوح الأوزان [3]
- **إجمالي المعلمات:** 1.1 تريليون [2]
- **المعلمات النشطة:** 55 مليار لكل رمز (أعلى 8 من أصل 256 موجهاً + 1 مشترك) [2]
- **نافذة السياق:** 1,000,000 رمز [3]
- **أقصى رموز إخراج:** 131,072 رمزاً (128K) [3]
- **الترخيص:** Amazon Ergo Open-Weights License (يسري في 1 ديسمبر 2026) [4]
- **حد المعرفة:** مايو 2026 (بطاقة AWS) / يونيو 2026 (بطاقة Hugging Face) [3]

## نظرة عامة على Amazon Ergo وإصدار ديسمبر 2026

أعلنت Amazon Frontier Model Research (FMR) عن نموذج Amazon Ergo (المدرج رسمياً على Amazon Bedrock باسم Amazon Ergo-1.0) في 1 ديسمبر 2026 خلال مؤتمر AWS re:Invent. وأفاد موقع TechCrunch بأن Ergo هو أول نموذج ذكاء اصطناعي مفتوح الأوزان تطوره أمازون داخلياً، وهو مصمم لهندسة البرمجيات طويلة الأمد وسير عمل الوكلاء المؤسسيين.[1][7]

وعلى عكس الإصدارات المغلقة حصرياً، نشرت أمازون أوزان النموذج على منصة Hugging Face ضمن المستودع Amazon-FMR/Ergo بدقات MXFP4 وMXFP8 وBF16، بالتزامن مع إطلاق الاستدلال المُدار على Amazon Bedrock. وفي اليوم نفسه، أعلن فريقا SGLang وMiles بالتعاون مع Amazon FMR وNVIDIA عن دعم التشغيل منذ اليوم الأول على عتاد NVIDIA Vera Rubin وGB300 وB300 وB200، إلى جانب دعم ما بعد التدريب بالتعلم المعزز منذ اليوم الأول.[2][3][6]

## بنية Amazon Ergo ومواصفاته التقنية

يعتمد Amazon Ergo على بنية محول متفرق لمزيج الخبراء (MoE) تضم 1.1 تريليون معلمة إجمالية، يتم تنشيط 55 ملياراً منها لكل رمز. ووفقاً لبطاقة النموذج على Hugging Face والمدونة التقنية لـ SGLang، تتألف كل طبقة من 256 خبيراً موجهاً (مع تنشيط 8 لكل رمز) بالإضافة إلى خبير واحد مشترك، مع دمج انتباه هجين بالنافذة المنزلقة والانتباه الشامل.[2][6]

يعمل Amazon Ergo بنظام إدخال نصي وإخراج نصي، ويدعم نافذة سياق إدخال تبلغ مليون رمز وما يصل إلى 128K (131,072) رمز إخراج. وتذكر وثائق AWS أن حالات الاستخدام الأساسية تشمل هندسة البرمجيات (تنفيذ الميزات، وإعادة الهيكلة، والترحيل، وأتمتة DevOps) وسير العمل المهني مثل معالجة الفواتير وفرز طلبات الدعم، مع التوافق مع بيئات البرمجة بما في ذلك Claude Code (عبر وكيل LiteLLM) وCodex وKiro وOpenCode.[3][5]

وتتضمن الوثائق عبر قنوات أمازون الخاصة تبايناً طفيفاً بشأن تاريخ حد المعرفة للنموذج: إذ تذكر بطاقة نموذج AWS Bedrock شهر مايو 2026، بينما تدرج بطاقة النموذج Amazon-FMR/Ergo على Hugging Face شهر يونيو 2026. ولم يحسم أي من المصدرين هذا الاختلاف حتى 2 ديسمبر 2026.[2][3]

## نتائج الاختبارات المعلنة وسرعة Amazon Ergo وتسعيره

في إعلان الإطلاق، أفادت Amazon FMR بأن نموذج Amazon Ergo احتل المرتبة الأولى بين النماذج الأمريكية مفتوحة الأوزان عبر سبعة اختبارات برمجية قيّمتها، والمرتبة الأولى أو الثانية بين جميع النماذج مفتوحة الأوزان التي قورنت به. وفي اختبار DeepSWE (pass@1)، أبلغت أمازون عن تسجيل Ergo نتيجة 74.2 (ثانياً بعد Kimi K3.1 Pro بنتيجة 77.9)، وفي لوحة الصدارة المستقلة AutomationBench-AA أبلغت أمازون عن نتيجة 70.0.[1]

وعلى Amazon Bedrock، تذكر AWS أن Amazon Ergo-1.0 يعمل بسرعة تتجاوز 400 رمز إخراج في الثانية على بنية AWS Trainium3، كما صرّح نائب رئيس الرقائق في AWS رون ديامانت لموقع TechCrunch بأن وضع التيربو يتجاوز 2,000 رمز إخراج في الثانية (2,200 رمز إخراج في الثانية). وبشكل منفصل، أفادت SGLang بالوصول إلى 76,115 رمزاً في الثانية لكل وحدة معالجة رسومية على NVIDIA Vera Rubin و43,874 رمزاً في الثانية لكل وحدة معالجة رسومية على GB300 باستخدام أوزان MXFP4 على مسارات وكلاء البرمجة SemiAnalysis AgentX.[3][6][7]

وتُدرج أسعار الاستخدام عند الطلب على Bedrock عند 1.00 دولار لكل مليون رمز إدخال و3.00 دولارات لكل مليون رمز إخراج لفئة Global CRIS Standard (و1.10 دولار للإدخال و3.30 دولارات للإخراج لفئة US CRIS)، مع توفر فئات Standard وFlex وBatch بالسعر نفسه. وتعكس هذه الأرقام أسعار Bedrock المُدارة وظروف اختبارات الأداء بدلاً من إجمالي تكلفة الملكية المُتحقق منه للنشر الذاتي أو التفوق المؤسسي الشامل المستقل.[3]

## الترخيص والخصوصية والذكاء الاصطناعي المسؤول في Amazon Ergo

يُوزع Amazon Ergo بموجب ترخيص Amazon Ergo Open-Weights License الساري اعتباراً من 1 ديسمبر 2026. يمنح الترخيص إذناً مجانياً لاستخدام النموذج وتشغيله ونشره وتعديله وضبطه الدقيق وتوزيعه والترخيص الفرعي له وبيع نسخ منه، شريطة الإبقاء على إشعار الترخيص والالتزام بسياسة الاستخدام المقبول المرفقة في الملحق أ (Exhibit A).[4]

يتضمن الترخيص عتبة تجارية لمزودي الاستدلال المُستضاف: إذا كان المرخص له أو الشركات التابعة له يديرون عملاً بنظام النموذج كخدمة (Model as a Service، عبر توفير واجهات برمجة تطبيقات لأطراف ثالثة أو نقاط نهاية مستضافة) بإيرادات إجمالية مجمعة تتجاوز 20 مليون دولار في أي فترة 12 شهراً متتالية، يلزم إبرام اتفاقية مكتوبة منفصلة مع أمازون. ويُستثنى من هذا البند الاستخدام الداخلي والأبحاث واستخدام Ergo لتشغيل ميزات داخل منتجات المرخص له الخاصة.[4]

ووفقاً لبطاقة نموذج AWS Bedrock وبطاقة خدمة الذكاء الاصطناعي المسؤول من AWS لنموذج Amazon Ergo 1.0، تعمل عمليات النشر المُدارة على Bedrock بسياسة عدم الاحتفاظ بالبيانات (ZDR) وعدم وصول المشغلين (ZOA)، مما يعني عدم تخزين مطالبات العملاء ومخرجاتهم وعدم استخدامها في التدريب. وتوضح AWS أن جميع حمايات بطاقة الخدمة لا تنطبق عند قيام المؤسسات باستضافة الأوزان المنزلة من Hugging Face ذاتياً أو نشر نسخ مخصصة عبر SageMaker AI، حيث تنتقل المسؤولية التشغيلية إلى المؤسسة القائمة بالنشر.[3][5]

## الأسئلة الشائعة

### هل نموذج Amazon Ergo مفتوح المصدر بالكامل؟

نموذج Amazon Ergo هو نموذج مفتوح الأوزان صدر بموجب ترخيص Amazon Ergo Open-Weights License وليس بموجب ترخيص مفتوح المصدر معتمد من مبادرة المصدر المفتوح (OSI). وهو يتيح الاستخدام والتعديل والتوزيع والنشر التجاري مجاناً، لكنه يشترط الالتزام بسياسة الاستخدام المقبول وإبرام اتفاقية مكتوبة منفصلة لمزودي النموذج كخدمة الذين تتجاوز إيراداتهم الإجمالية السنوية 20 مليون دولار. [4]

### ما حجم Amazon Ergo وما طول السياق الذي يدعمه؟

يُعد Amazon Ergo محول مزيج خبراء يضم 1.1 تريليون معلمة إجمالية و55 مليار معلمة نشطة لكل رمز (8 من أصل 256 خبيراً موجهاً بالإضافة إلى خبير واحد مشترك في كل طبقة). ويدعم نافذة سياق تبلغ مليون رمز وما يصل إلى 131,072 رمز إخراج. [2][3]

### كم تبلغ تكلفة Amazon Ergo على Amazon Bedrock؟

على Amazon Bedrock، يُسعّر Amazon Ergo-1.0 بمبلغ 1.00 دولار لكل مليون رمز إدخال و3.00 دولارات لكل مليون رمز إخراج ضمن فئة Global CRIS Standard، أو 1.10 دولار للإدخال و3.30 دولارات للإخراج ضمن فئة US CRIS Standard. وتعتمد تكاليف الاستضافة الذاتية على عتاد المستخدم ومنظومة التشغيل الخاصة به. [3]

### لماذا تذكر وثائق أمازون تاريخين مختلفين لحد المعرفة لنموذج Amazon Ergo؟

تذكر بطاقة نموذج AWS Bedrock تاريخ مايو 2026 كحد للمعرفة، بينما تذكر بطاقة Amazon-FMR/Ergo على Hugging Face تاريخ يونيو 2026. وحتى 2 ديسمبر 2026، لم توفق أمازون علناً بين هذا الفارق البالغ شهراً واحداً. [2][3]

## جمل قابلة للاقتباس

- أعلنت Amazon Frontier Model Research عن Amazon Ergo في 1 ديسمبر 2026، مع إتاحة الأوزان المفتوحة على Hugging Face والاستضافة المُدارة على Amazon Bedrock. [1][2][3]
- يستخدم Amazon Ergo بنية MoE بـ 1.1 تريليون معلمة إجمالية و55 مليار معلمة نشطة، مع سياق مليون رمز وحد أقصى يبلغ 131,072 رمز إخراج. [2][3][6]
- تُدرج Amazon Bedrock نموذج Amazon Ergo-1.0 بسعر 1.00 دولار لكل مليون رمز إدخال و3.00 دولارات لكل مليون رمز إخراج (Global CRIS) مع عدم الاحتفاظ بالبيانات وعدم وصول المشغلين. [3][5]
- يسمح ترخيص Amazon Ergo Open-Weights License بالاستخدام التجاري والتوزيع، لكنه يتطلب اتفاقية مكتوبة منفصلة لمزودي النموذج كخدمة الذين تتجاوز إيراداتهم الإجمالية 20 مليون دولار خلال 12 شهراً. [4]
- أطلق فريقا SGLang وMiles في 1 ديسمبر 2026 دعماً للتشغيل وما بعد التدريب بالتعلم المعزز منذ اليوم الأول لنموذج Amazon Ergo على معالجات NVIDIA Vera Rubin وBlackwell. [6]
- تذكر وثائق AWS Bedrock أن حد المعرفة لنموذج Amazon Ergo-1.0 هو مايو 2026، بينما تذكر بطاقة النموذج على Hugging Face شهر يونيو 2026. [3][2]

## الجدول الزمني

- 2026-12-01: تعلن Amazon Frontier Model Research عن Amazon Ergo (Ergo-1.0)، وتنشر الأوزان المفتوحة على Hugging Face، وتطلق الاستدلال المُدار على Amazon Bedrock، وتفعّل ترخيص Amazon Ergo Open-Weights License. [1][2][3][4]
- 2026-12-01: يعلن فريقا SGLang وMiles عن دعم التشغيل وما بعد التدريب بالتعلم المعزز منذ اليوم الأول لنموذج Amazon Ergo على معالجات الرسوميات NVIDIA Vera Rubin وGB300 وB300 وB200. [6]

## المصادر

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). نُشر 2026-12-01. https://www.aboutamazon.com/amazon-ergo (تم التحقق 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. نُشر 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (تم التحقق 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. نُشر 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (تم التحقق 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. نُشر 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (تم التحقق 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. نُشر 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (تم التحقق 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. نُشر 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (تم التحقق 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. نُشر 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (تم التحقق 2026-12-02; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Amazon Ergo." الإصدار 5dda0591, 2026-12-02. https://mimirwiki.com/ar/wiki/amazon-ergo

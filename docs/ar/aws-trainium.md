---
title: "AWS Trainium"
subtitle: "عائلة مسرعات مخصصة لمراكز البيانات لتدريب واستدلال الذكاء الاصطناعي من تصميم Amazon Web Services"
canonical_url: https://mimirwiki.com/ar/wiki/aws-trainium
language: ar
page_class: entity
revision_sha256: a7fa7748ff74641d592720e51dcbfd563eed9914c3e3e13f31dc2edf993e345c
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/aws-trainium.md
  txt: https://mimirwiki.com/ar/wiki/aws-trainium.txt
  json: https://mimirwiki.com/ar/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/ar/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
---

# AWS Trainium

> تمتد عائلة AWS Trainium عبر أجيال Trn1 وTrn2 والجيل الثالث Trainium3 بدقة تصنيع 3 نانومتر (مع قابلية التوسع حتى 144 شريحة لكل خادم Trn3 UltraServer)، وتتم برمجتها عبر حزمة AWS Neuron SDK التي تدعم PyTorch وJAX وHuggingFace وvLLM. في 1 ديسمبر 2026، خلال مؤتمر AWS re:Invent، كشفت أمازون عن Trainium3SR في معاينة محدودة، حيث تجمع بين Trainium3 لمرحلة التعبئة المسبقة (prefill) للمطالبة وشريحة متخصصة قائمة على ذاكرة SRAM لفك ترميز الرموز (decode)، مسجلةً ما يصل إلى 2,200 رمز مخرج في الثانية على نموذج Amazon Ergo. كما صرحت أمازون بأن Trainium4 يستهدف 10 أضعاف القدرة الحوسبية لـ Trainium3 قبل الإطلاق المخطط له في عام 2027.

AWS Trainium هي عائلة من مسرعات الذكاء الاصطناعي المخصصة لمراكز البيانات صممتها شركة Amazon Web Services (AWS) لأحمال عمل تدريب التعلم العميق والاستدلال على Amazon EC2 وAmazon Bedrock.

**يُعرف أيضاً بـ:** Trainium, Trainium3, Trainium3SR, Trainium4

## حقائق أساسية

- **المصمم:** Amazon Web Services (AWS) [1]
- **نطاق Trn3 UltraServer:** حتى 144 شريحة Trainium3 بدقة 3 نانومتر (362 PFLOPs بتنسيق FP8) [4]
- **إعلان Trainium3SR:** 1 ديسمبر 2026 (شريحة SRAM مرافقة لفك الترميز) [1]
- **هدف Trainium4:** 10 أضعاف حوسبة Trainium3؛ إطلاق مخطط في 2027 (بتاريخ 2026-12-02) [1]
- **حزمة البرمجيات:** AWS Neuron SDK (PyTorch، JAX، vLLM، NKI) [5]

## معلومات أساسية

- **عائلة المنتجات:** AWS Trainium [1]
- **المطور:** Amazon Web Services (AWS) [1]
- **الفئة:** مسرعات تدريب واستدلال الذكاء الاصطناعي لمراكز البيانات [4]
- **الأجيال:** Trn1، Trn2، Trainium3 (3 نانومتر)، Trainium3SR، Trainium4 [1]
- **Trn3 UltraServer:** حتى 144 شريحة؛ NeuronSwitch-v1؛ 2 تيرابايت/ثانية لكل شريحة [4]
- **دور Trainium3SR:** تعبئة مسبقة عبر Trainium3 + فك ترميز عبر شريحة SRAM [1]
- **توقعات Trainium4:** 10 أضعاف حوسبة Trainium3 (هدف المورد، 2027) [1]
- **حزمة التطوير:** AWS Neuron SDK [5]

## نظرة عامة على AWS Trainium ومحفظة الرقائق المخصصة في AWS

AWS Trainium هي عائلة مسرعات الذكاء الاصطناعي المصممة خصيصًا من قِبل Amazon Web Services لتدريب وتشغيل نماذج التعلم الآلي والذكاء الاصطناعي التوليدي واسعة النطاق.[1][4] وإلى جانب معالجات Graviton للحوسبة العامة ورقائق Nitro للأمن والشبكات، تعد Trainium جزءًا من محفظة الرقائق المخصصة لأمازون، والتي أفادت الشركة بأن معدل إيراداتها السنوي تجاوز 25 مليار دولار في الربع الثاني من عام 2026.[1]

وعبر الأجيال المتعاقبة، نشرت AWS مثيلات Trn1 (التي تضم حتى 16 شريحة Trainium وشبكات بسرعة 100 جيجابت في الثانية)، وخوادم Trn2 UltraServers، وخوادم Trn3 UltraServers المبنية على أول شريحة ذكاء اصطناعي من AWS بدقة تصنيع 3 نانومتر، وهي Trainium3.[4][6]

## خوادم AWS Trainium3 UltraServers وحزمة AWS Neuron SDK

وفقًا لوثائق AWS EC2، تتوسع خوادم Amazon EC2 Trn3 UltraServers لتشمل ما يصل إلى 144 شريحة Trainium3 توفر حتى 362 PFLOPs بتنسيق FP8، وتتصل عبر NeuronSwitch-v1 وNeuronLink-v4 بعرض نطاق يبلغ 2 تيرابايت في الثانية لكل شريحة، مع قابلية التوسع عبر EC2 UltraClusters 3.0.[4] وتذكر AWS أن خوادم Trn3 UltraServers تقدم أداءً أعلى بما يصل إلى 4.4 مرة، وعرض نطاق ذاكرة أعلى بمقدار 3.9 مرة، وأداءً لكل واط أفضل بمقدار 4 مرات مقارنةً بخوادم Trn2 UltraServers.[4]

تعمل أحمال العمل على Trainium عبر حزمة AWS Neuron SDK، التي توفر مترجمًا (compiler) قائمًا على المصادر المفتوحة، وبيئة تشغيل، وأدوات تحليل الأداء (Neuron Explorer)، وواجهة Neuron Kernel Interface (NKI) مع دعم أصيل لأطر PyTorch وJAX وHuggingFace Optimum Neuron وvLLM دون الحاجة لإعادة كتابة الشيفرة البرمجية.[4][5]

## معمارية استدلال AWS Trainium3SR وخارطة طريق Trainium4

في 1 ديسمبر 2026، وخلال مؤتمر AWS re:Invent، كشفت أمازون عن Trainium3SR في معاينة محدودة لمعالجة عنق الزجاجة في عرض نطاق الذاكرة أثناء توليد الرموز.[1][2][3] في حزمة الاستدلال المفصولة الخاصة بـ Trainium3SR، تتولى شريحة Trainium3 مرحلة التعبئة المسبقة (prefill) للمطالبة ذات الكثافة الحوسبية العالية، بينما تتولى شريحة مرافقة متخصصة قائمة على ذاكرة SRAM المدمجة على الرقاقة مرحلة فك الترميز (decode)، مع ربطهما عبر شبكة توسع عالية السرعة وحزمة تطوير واحدة.[1] وأفادت أمازون بأن نموذجها مفتوح الأوزان Amazon Ergo يولّد أكثر من 400 رمز مخرج في الثانية على Trainium3 وحده، وما يصل إلى 2,200 رمز مخرج في الثانية عند اقترانه بـ Trainium3SR.[1][7]

وفي الإعلان نفسه بتاريخ 1 ديسمبر، صرحت أمازون بأن مسرعها من الجيل التالي Trainium4 يستهدف تحقيق 10 أضعاف القدرة الحوسبية لـ Trainium3 في التدريب والاستدلال قبل الإطلاق المخطط له في عام 2027 (المتوقع في النصف الثاني من عام 2027).[1]

## تفاصيل الأداء والتوافر غير المؤكدة لـ AWS Trainium

تعد جميع مقارنات الأداء الخاصة بـ Trainium3 وTrainium3SR (بما في ذلك رقم 2,200 رمز في الثانية لنموذج Amazon Ergo) وهدف الحوسبة البالغ 10 أضعاف لـ Trainium4 مواصفات أو أهدافًا أبلغ عنها المورد حتى تاريخ 2 ديسمبر 2026.[1][4]

ولا تزال اختبارات الأداء المستقلة من جهات خارجية لـ Trainium3SR، وتواريخ التوافر العام (GA)، وأحجام الإمدادات، والأسعار العامة عند الطلب لـ Trainium3SR وTrainium4 غير مؤكدة.[1][2]

## الأسئلة الشائعة

### كيف يتقاسم Trainium3 وTrainium3SR مهام استدلال الذكاء الاصطناعي؟

يتولى Trainium3 مرحلة التعبئة المسبقة (prefill) كثيفة الحوسبة (قراءة المطالبة)، بينما تتولى شريحة Trainium3SR المتخصصة القائمة على SRAM مرحلة فك الترميز (decode) المقيدة بعرض نطاق الذاكرة (توليد الرموز المخرجة) ضمن حزمة متكاملة واحدة. [1]

### ما الأداء الذي أعلنته أمازون لـ Trainium3SR؟

أفادت أمازون بأن نموذج Amazon Ergo يعمل بسرعة تتجاوز 400 رمز مخرج في الثانية على Trainium3 وحده، ويصل إلى 2,200 رمز مخرج في الثانية عند اقترانه بـ Trainium3SR. [1][7]

### ما هي الحالة الحالية لـ AWS Trainium4؟

أعلنت أمازون في 1 ديسمبر 2026 أن Trainium4 يستهدف 10 أضعاف حوسبة Trainium3 ومن المخطط إطلاقه في عام 2027، مع بقاء الإنتاج والتوافر العام في مرحلة قادمة. [1]

### ما أطر العمل البرمجية التي تعمل مع AWS Trainium؟

يستخدم المطورون حزمة AWS Neuron SDK، التي تدعم PyTorch وJAX وHuggingFace Transformers وOptimum Neuron وvLLM، بالإضافة إلى النوى المخصصة عبر Neuron Kernel Interface (NKI). [4][5]

## جمل قابلة للاقتباس

- تجاوزت محفظة الرقائق المخصصة لأمازون (Trainium وGraviton وNitro) معدل إيرادات سنوي قدره 25 مليار دولار في الربع الثاني من عام 2026. [1]
- تتوسع خوادم Amazon EC2 Trn3 UltraServers حتى 144 شريحة Trainium3 بدقة 3 نانومتر (362 PFLOPs بتنسيق FP8) مع عرض نطاق NeuronLink-v4 يبلغ 2 تيرابايت/ثانية لكل شريحة. [4]
- في 1 ديسمبر 2026، قدمت أمازون Trainium3SR، جامعةً بين Trainium3 للتعبئة المسبقة وشريحة متخصصة قائمة على SRAM لفك الترميز. [1][2][3]
- أفادت أمازون بأن نموذج Amazon Ergo يحقق ما يصل إلى 2,200 رمز مخرج في الثانية على Trainium3 وTrainium3SR معًا، مقابل أكثر من 400 رمز في الثانية على Trainium3 وحده. [1][7]
- صرحت أمازون بأن Trainium4 يستهدف 10 أضعاف القدرة الحوسبية لـ Trainium3 قبل الإطلاق المخطط له في عام 2027. [1]

## الجدول الزمني

- 2026-Q2: تتجاوز محفظة الرقائق المخصصة في AWS (Trainium وGraviton وNitro) معدل إيرادات سنوي قدره 25 مليار دولار. [1]
- 2026-12-01: تكشف أمازون عن Trainium3SR (شريحة مرافقة لفك الترميز قائمة على SRAM) في مؤتمر AWS re:Invent وتحدّث هدف الحوسبة البالغ 10 أضعاف لـ Trainium4 لعام 2027. [1][2][3]
- 2027: النافذة الزمنية المخططة لإطلاق AWS Trainium4. [1]

## المصادر

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). نُشر 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (تم التحقق 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. نُشر 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (تم التحقق 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). نُشر 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (تم التحقق 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (تم التحقق 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (تم التحقق 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (تم التحقق 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). نُشر 2026-12-01. https://www.aboutamazon.com/amazon-ergo (تم التحقق 2026-12-02; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "AWS Trainium." الإصدار a7fa7748, 2026-12-02. https://mimirwiki.com/ar/wiki/aws-trainium

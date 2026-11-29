---
title: "LTX-2.5"
subtitle: "عائلة نماذج توليد الصوت والفيديو من Lightricks، تدعم إنتاج فيديو متعدد اللقطات بدقة تصل إلى 4K عبر واجهة برمجة تطبيقات مستضافة وأوزان مفتوحة وComfyUI"
canonical_url: https://mimirwiki.com/ar/wiki/ltx-2-5
language: ar
page_class: entity
revision_sha256: 263a286a30dd3e3bbf3ff6f4093d3133ddaa26e97c2fd7765c649e0e7d7495c5
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/ar/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/ar/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/ar/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
---

# LTX-2.5

> تقدّم LTX-2.5 وحدة لفك ترميز الفيديو بالانتشار، وتولّد مشاهد متعددة اللقطات مباشرةً مع الحفاظ على اتساق الشخصيات والأصوات بين اللقطات. وتنتج فيديو بدقة تصل إلى 4K من النصوص أو الصور أو الصوت، بنسب أبعاد 16:9 و9:16 و1:1 و3:2 و2:3. تتيح Lightricks الأوزان المفتوحة بموجب ترخيص مجتمع LTX-2.x، إلى جانب مسارات عمل في ComfyUI وLTX-Desktop. وفي 27 نوفمبر 2026، عرض فريق Hugging Face الهندسي توليد مقطع مدته 10 ثوانٍ بصوت متزامن خلال 22 إلى 23 ثانية باستخدام نصف موارد مثيل AWS Trainium3.

LTX-2.5 عائلة نماذج ذكاء اصطناعي توليدي طورتها Lightricks لإنتاج فيديو وصوت متزامنين. تتوفر بإصدارين عبر واجهة برمجة تطبيقات مستضافة (ltx-2-5-fast وltx-2-5-pro)، وبأوزان مفتوحة لنسخ محفوظة من النموذج على Hugging Face، مع تكاملات لسير العمل المحلي.

**يُعرف أيضاً بـ:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## حقائق أساسية

- **المطوّر والترخيص:** Lightricks؛ تُوزَّع الأوزان المفتوحة على Hugging Face بموجب ltx-2.x-community-license-agreement (بتاريخ 2026-11-29) [2]
- **إصدارات الواجهة المستضافة:** `ltx-2-5-fast` (سرعة أعلى وتكلفة أقل) و`ltx-2-5-pro` (جودة بصرية أعلى)، بدقة تصل إلى 4K (بتاريخ 2026-11-29) [1]
- **القدرات الأساسية:** توليد فيديو وصوت متزامنين، وفك ترميز الفيديو بالانتشار، وتوليد مشاهد متعددة اللقطات مباشرةً، وتحويل النص أو الصور أو الصوت إلى فيديو (بتاريخ 2026-11-29) [1]
- **اختبار الأداء على AWS Trainium3 (27 نوفمبر 2026):** بعد تحميل النماذج، ولّد فريق Hugging Face الهندسي مقطع فيديو مدته 10 ثوانٍ بصوت متزامن خلال 22 إلى 23 ثانية، باستخدام نصف موارد مثيل `trn3.48xlarge` المجهّز بـ64 نواة NeuronCore (بتاريخ 2026-11-29) [3]

## معلومات أساسية

- **عائلة النماذج:** LTX-2.5 (`ltx-2-5-fast` و`ltx-2-5-pro` وأوزان مفتوحة) [1]
- **المطوّر:** Lightricks [2]
- **أنواع المدخلات والمخرجات:** نص أو صورة أو صوت أو فيديو كمدخلات، وفيديو بصوت متزامن كمخرج [2]
- **نسب الأبعاد المدعومة:** 16:9 و9:16 و1:1 و3:2 و2:3 (بدقة تصل إلى 4K) [1]
- **مستودع الأوزان المفتوحة:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **ترخيص الأوزان المفتوحة:** ltx-2.x-community-license-agreement [2]

## بنية النماذج وإصداراتها وقدرات توليد اللقطات المتعددة

**LTX-2.5** عائلة نماذج من Lightricks لتوليد الفيديو والصوت معًا. وتستند إلى **وحدة فك ترميز الفيديو بالانتشار (Diffusion Video Decoder)**، ونموذج محسّن ناتج عن التقطير، وقدرة مدمجة على **توليد لقطات متعددة** ومترابطة في عملية توليد واحدة، مع الحفاظ على اتساق الشخصيات والإضاءة والأسلوب البصري والصوت عند الانتقال بين اللقطات [1][2].

تتيح Lightricks إصدارين من LTX-2.5 بحسب وثائق واجهة برمجة التطبيقات المستضافة [1][5]: - **`ltx-2-5-fast`**: مُحسَّن للسرعة وخفض التكلفة. يدعم دقتي 720p و1080p بمعدل 24 أو 25 إطارًا في الثانية لمقاطع مدتها من 6 إلى 20 ثانية، وبمعدل 48 أو 50 إطارًا في الثانية لمقاطع مدتها من 6 إلى 10 ثوانٍ. كما يدعم دقات أعلى تصل إلى 4K [1]. - **`ltx-2-5-pro`**: يستهدف جودة بصرية أعلى بدقة تصل إلى 4K، ويدعم نسب أبعاد أفقية وعمودية ومربعة (`16:9` و`9:16` و`1:1` و`3:2` و`2:3`) [1].

يدعم الإصداران توليد الفيديو من النص أو الصورة أو الصوت. وعند التوليد من الصوت، تتحدد مدة الفيديو الناتج بمدة الصوت المدخل [1].

## الأوزان المفتوحة والتوزيع عبر ComfyUI وLTX-Desktop

إلى جانب واجهة LTX المستضافة وسجل تغييراتها، توزّع Lightricks نسخًا محفوظة من نموذج **LTX-2.5** بأوزان مفتوحة على **Hugging Face** (في مستودع `Lightricks/LTX-2.5` الموسوم بـ`arxiv:2601.03233`) بموجب `ltx-2.x-community-license-agreement`. وتدعم هذه النسخ مسارات توليد تسترشد بمدخلات نصية أو صورية أو صوتية أو بمقاطع فيديو [2][4][5].

يمكن للمطوّرين الذين يشغّلون LTX-2.5 محليًا أو على بنية تحتية يديرونها بأنفسهم الاستعانة بوثائق LTX مفتوحة المصدر، وأمثلة سير العمل المخصصة للإصدار 2.5 من **ComfyUI-LTXVideo**، ووثائق النماذج والتكييف منخفض الرتبة (LoRA) في **LTX-Desktop** [4][6][7].

## دراسة حالة لتشغيل النموذج على AWS Trainium3 في نوفمبر 2026

في **27 نوفمبر 2026**، نشر مهندسو Hugging Face ديفيد كورفوازييه (David Corvoysier) وجينغيا هوانغ (Jingya Huang) وساياك بول (Sayak Paul) تدوينة تقنية بعنوان *Taking Trainium3 to the Track: Generating Videos with LTX-2.5*. وثّقوا فيها كيفية نقل LTX-2.5 إلى مثيل **Trainium3** من AWS وتحسين أدائه عليه (`trn3.48xlarge`، المجهّز بـ64 نواة NeuronCore) [3].

وفقًا للتدوينة، بعد تكييف مسار المعالجة وتحميل النماذج في الذاكرة، ولّد الفريق **مقطع فيديو مدته 10 ثوانٍ بصوت متزامن خلال 22 إلى 23 ثانية**، مستخدمًا نصف موارد مثيل `trn3.48xlarge` [3]. ويوثّق هذا العرض الهندسي تشغيل LTX-2.5 بأوزانه المفتوحة على مسرّع مخصص، بصورة مستقلة عن فئات تسعير واجهة Lightricks المستضافة [1][3].

## مقارنة طرق الاستخدام ونتائج الأداء غير المؤكدة

تختلف الخيارات الثلاثة من حيث متطلبات التشغيل وإمكانات التخصيص. تتيح **واجهة LTX المستضافة** (`ltx-2-5-fast`/`pro`) استخدام النموذج عبر نقاط وصول مُدارة من دون الحاجة إلى إدارة البنية التحتية. وتتيح **الأوزان المفتوحة** (`Lightricks/LTX-2.5` وComfyUI وLTX-Desktop) تخصيص النموذج واستخدام وحدات LoRA محليًا أو على بنية تحتية يديرها المستخدم، بموجب ترخيص المجتمع. وتعرض دراسة **AWS Trainium3** تجربة هندسية لتشغيل النموذج على مسرّعات سحابية مخصصة [1][2][3][6][7].

حتى 29 نوفمبر 2026، ظلّت اختبارات الأداء المستقلة التي تقارن Trainium3 بمسرّعات وحدات معالجة الرسومات (GPU) المنافسة عند تشغيل LTX-2.5 في ظروف متكافئة، وجداول التوافق الكاملة بين الإصدارات، ومقارنات تكاليف تشغيل الخدمة في بيئات الإنتاج الفعلية غير مؤكدة [3][5].

## الأسئلة الشائعة

### ما الفرق بين واجهة LTX-2.5 المستضافة وأوزانه المفتوحة ودراسة تشغيله على AWS Trainium3؟

توفّر الواجهة المستضافة نقاط وصول مُدارة للإصدارين ltx-2-5-fast وltx-2-5-pro بدقة تصل إلى 4K. وتدعم الأوزان المفتوحة على Hugging Face، بموجب ltx-2.x-community-license-agreement، مسارات عمل يدير المستخدم استضافتها باستخدام Python أو ComfyUI أو LTX-Desktop. أما تدوينة Hugging Face عن Trainium3، المنشورة في 27 نوفمبر 2026، فتعرض دراسة حالة لتشغيل النموذج على مسرّع مخصص. [1][2][3][6][7]

### ما المقصود بقدرة LTX-2.5 المدمجة على توليد لقطات متعددة؟

وفقًا لوثائق Lightricks، يستطيع LTX-2.5 إنتاج عدة لقطات كاميرا مترابطة في عملية توليد واحدة، مع الحفاظ على اتساق الشخصيات وإضاءة المشهد والأسلوب البصري والصوت عند الانتقال بين اللقطات. [1]

### ما النتيجة التي أبلغت عنها Hugging Face عند تشغيل LTX-2.5 على AWS Trainium3؟

أفاد مهندسو Hugging Face في تدوينة بتاريخ 27 نوفمبر 2026 بأنهم ولّدوا باستخدام LTX-2.5 مقطع فيديو مدته 10 ثوانٍ بصوت متزامن خلال 22 إلى 23 ثانية بعد تحميل النماذج، باستخدام نصف موارد مثيل AWS من نوع trn3.48xlarge المجهّز بـ64 نواة NeuronCore. [3]

### ما الترخيص الذي يخضع له مستودع الأوزان المفتوحة لـLTX-2.5 على Hugging Face؟

يُوزَّع محتوى مستودع Lightricks/LTX-2.5 على Hugging Face بموجب ltx-2.x-community-license-agreement. [2][4]

## جمل قابلة للاقتباس

- تتيح Lightricks نموذج LTX-2.5 عبر واجهة برمجة تطبيقات مستضافة بإصدارَي ltx-2-5-fast وltx-2-5-pro، مع دعم توليد فيديو بصوت متزامن بدقة تصل إلى 4K بخمس نسب أبعاد وتوليد مشاهد متعددة اللقطات مباشرةً. [1][5]
- تُنشر نسخ محفوظة من نموذج LTX-2.5 بأوزان مفتوحة على Hugging Face في مستودع Lightricks/LTX-2.5 بموجب ltx-2.x-community-license-agreement، وتتوفر إلى جانبها وثائق مفتوحة المصدر، ومسارات عمل ComfyUI 2.5، ووثائق النماذج ووحدات LoRA في LTX-Desktop. [2][4][6][7]
- في 27 نوفمبر 2026، أفاد مهندسو Hugging Face بتوليد مقطع فيديو مدته 10 ثوانٍ بصوت متزامن باستخدام LTX-2.5 خلال 22 إلى 23 ثانية بعد تحميل النماذج، وذلك باستخدام نصف موارد مثيل AWS Trainium3 من نوع trn3.48xlarge المجهّز بـ64 نواة NeuronCore. [3]
- حتى 29 نوفمبر 2026، ظلّت اختبارات الأداء المستقلة لنموذج LTX-2.5 عبر مسرّعات مختلفة، وبيانات التوافق الكاملة بين إصداراته، ومقارنات تكاليف تشغيله في بيئات الإنتاج الفعلية غير مؤكدة. [3][5]

## الجدول الزمني

- 2026-11-27: ينشر مهندسو Hugging Face تدوينة تقنية تعرض توليد مقطع فيديو مدته 10 ثوانٍ بصوت متزامن باستخدام LTX-2.5 خلال 22 إلى 23 ثانية، على نصف موارد مثيل AWS Trainium3 من نوع trn3.48xlarge. [3]

## المصادر

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (تم التحقق 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (تم التحقق 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. نُشر 2026-11-27. https://huggingface.co/blog/video-trainium3 (تم التحقق 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (تم التحقق 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (تم التحقق 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (تم التحقق 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (تم التحقق 2026-11-29; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "LTX-2.5." الإصدار 263a286a, 2026-11-29. https://mimirwiki.com/ar/wiki/ltx-2-5

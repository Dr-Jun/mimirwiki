---
title: "llama.cpp"
subtitle: "محرك استدلال مفتوح المصدر بلغتي C وC++ تشرف عليه ggml-org لتشغيل نماذج اللغة الكبيرة محليًا عبر وحدات المعالجة المركزية ومعالجات الرسوميات"
canonical_url: https://mimirwiki.com/ar/wiki/llama-cpp
language: ar
page_class: entity
revision_sha256: 8b2550c959ac3c21bd6410c100cd4a6b2d47a7cbbd169640d6157ec1f5a16ac7
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/llama-cpp.md
  txt: https://mimirwiki.com/ar/wiki/llama-cpp.txt
  json: https://mimirwiki.com/ar/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/ar/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
---

# llama.cpp

> llama.cpp محرك استدلال مفتوح المصدر بلغتي C وC++ تشرف عليه ggml-org لتشغيل نماذج اللغة الكبيرة محليًا على أجهزة المستهلكين ومحطات العمل. وفي 26 نوفمبر 2026، أصدرت ggml-org لوحة قياس AMD على Hugging Face تقيس PP512 لمعالجة الموجّه وTG128 لتوليد الرموز بشكل منفصل، بدءًا من عمق سياق صفري، عبر النماذج والإصدارات البنائية والتكميمات.

llama.cpp محرك استدلال مفتوح المصدر بلغتي C وC++ تطوّره منظمة ggml-org لتشغيل نماذج اللغة الكبيرة محليًا على الحواسيب الشخصية ومحطات العمل ومعالجات الرسوميات (GPU). يتضمن الأداة `llama-bench` لقياس الإنتاجية بشكل موحد، ويدعم التثبيتات المحلية الجاهزة التي توزَّع عبر `llama-install.sh` وتطبيق Llama المكتبي المستقل. وفي 26 نوفمبر 2026، أطلقت ggml-org لوحة عامة لقياس أداء معالجات AMD Ryzen وبطاقات Radeon على Hugging Face، تتتبع إنتاجية معالجة الموجّه (PP512) وإنتاجية توليد الرموز (TG128) بشكل منفصل عبر النماذج والإصدارات البنائية والتكميمات.

**يُعرف أيضاً بـ:** llama.cpp, 라마닷시피피

## حقائق أساسية

- **المشرف / المستودع:** ggml-org (github.com/ggml-org/llama.cpp) (بتاريخ 2026-11-28) [3]
- **لغة التنفيذ:** C / C++ (بتاريخ 2026-11-28) [3]
- **إطلاق لوحة قياس AMD:** 26 نوفمبر 2026 (Radeon 8060S بمعرّف gfx1151 وRadeon AI Pro R9700S بمعرّف gfx1201) (بتاريخ 2026-11-26) [1]
- **مقاييس القياس الأساسية:** PP512 (512 رمز إدخال دون توليد) وTG128 (128 رمز إخراج، عمق 0) (بتاريخ 2026-11-26) [1]

## معلومات أساسية

- **نوع البرنامج:** محرك استدلال مفتوح المصدر للنماذج اللغوية المحلية [3]
- **المنظمة:** ggml-org [3]
- **لغات البرمجة:** C وC++ [3]
- **أداة القياس:** llama-bench [4]
- **عتاد لوحة AMD (نوفمبر 2026):** Radeon 8060S (gfx1151) وRadeon AI Pro R9700S (gfx1201) [1]
- **تطبيق سطح المكتب المرتبط:** تطبيق Llama (يوزَّع عبر llama-install.sh) [6]

## بنية llama.cpp ومنظومة الاستدلال المحلي

llama.cpp مشروع مفتوح المصدر بلغتي C وC++ يستضيفه `ggml-org`، ويتيح تشغيل استدلال نماذج اللغة الكبيرة على الأجهزة المحلية دون الاعتماد على واجهات البرمجة السحابية.[3] إلى جانب محرك الاستدلال الأساسي، يحتفظ المستودع بالأداة `llama-bench` للقياس المتكرر عبر سطر الأوامر، عبر صيغ التكميم والخلفيات المختلفة للعتاد.[4] تُجمَّع الملفات التنفيذية الجاهزة عبر `llama-install.sh`، الذي يدعم أيضًا تطبيق `llama.app` المكتبي المحلي المستقل.[1][6]

## كيف يُقاس PP512 لمعالجة الموجّه وTG128 لتوليد الرموز بشكل منفصل

في 26 نوفمبر 2026، أطلقت ggml-org لوحة llama.cpp x AMD Benchmark على Hugging Face Spaces لتتبع أداء الاستدلال المحلي على مر الوقت على معالجات AMD Ryzen وبطاقات Radeon، وتضم في بدايتها Radeon 8060S (`gfx1151`) وRadeon AI Pro R9700S (`gfx1201`).[1][2] وبدلًا من اختزال الأداء في درجة واحدة، تعرض اللوحة نوعين مختلفين من أحمال العمل بوحدة الرموز في الثانية (متوسط الإنتاجية، `avg_ts`)، وكلاهما يبدأ من عمق سياق صفري (`n_depth=0`):[1]

| مقياس القياس | حمل العمل المقاس | عمق السياق الابتدائي | ما يشير إليه |
| --- | --- | --- | --- |
| PP512 | معالجة 512 رمز إدخال دون توليد نص | 0 (`n_depth=0`) | سرعة استيعاب الموجّه (prefill) |
| TG128 | توليد 128 رمز إخراج دون سياق سابق | 0 (`n_depth=0`) | سرعة فك الترميز التلقائي (autoregressive decoding) |
| تبويب Context scaling | إنتاجية توليد الرموز مع زيادة طول السياق | سياق متزايد | أثر عرض النطاق الترددي للذاكرة في السياقات الأطول |

يمكن للمستخدمين تصفية النتائج حسب العتاد والنموذج وإصدار llama.cpp البنائي وصيغة التكميم.[1][2]

## سير عمل القياس الأسبوعي العام

تنشر ggml-org نتائج القياس الأساسية وكذلك سير عمل GitHub Actions الآلية (مثل `bench-gfx1151.yml` في `llama-install.sh`) التي تعمل أسبوعيًا على الملفات التنفيذية الجاهزة باستخدام `llama-bench`.[1][5] ويتيح جعل سير العمل عامًا للمطورين التحقق من أثر تحديثات النواة والإصدارات البنائية والنماذج على إنتاجية الاستدلال المحلي على معالجات AMD عبر الزمن.[1]

## حدود أرقام القياس حتى نوفمبر 2026

حتى 28 نوفمبر 2026، تعكس أرقام الإنتاجية في لوحة AMD إعدادات اختبار مضبوطة بعمق صفري وبقياس تدرّج السياق على عتاد مرجعي محدد، وليست ضمانًا لسرعة محددة على أي جهاز للمستخدم أو لإعداد تطبيقه الفعلي.[1] علاوة على ذلك، تقيس إنتاجية الرموز في الثانية سرعة التنفيذ فقط، ولا يمكنها تقييم دقة إجابات النموذج أو جودتها.[1][4]

## الأسئلة الشائعة

### ما هو llama.cpp؟

llama.cpp محرك استدلال مفتوح المصدر بلغتي C وC++ تشرف عليه ggml-org لتشغيل نماذج اللغة الكبيرة محليًا على وحدات المعالجة المركزية ومعالجات الرسوميات في أجهزة المستهلكين ومحطات العمل. [3]

### كيف تُقاس سرعة معالجة الموجّه وسرعة توليد الاستجابة بشكل منفصل؟

في لوحة قياس AMD التي أطلقتها ggml-org في 26 نوفمبر 2026، يقيس PP512 معالجة 512 رمز إدخال دون توليد، بينما يقيس TG128 توليد 128 رمز إخراج دون سياق سابق. ويبدأ كلاهما من عمق سياق صفري ويُبلغان عن متوسط الرموز في الثانية، بينما يتتبع تبويب Context scaling منفصل سرعة التوليد مع نمو السياق. [1][2]

### أي بطاقات AMD شملها إطلاق لوحة القياس؟

الخيارات العتادية الأولية في لوحة Hugging Face هي AMD Radeon 8060S (gfx1151) وRadeon AI Pro R9700S (gfx1201)، وتُختبر أسبوعيًا عبر سير عمل GitHub العام. [1][5]

### هل تعني درجات الرموز في الثانية الأعلى جودة إجابات أفضل؟

لا. يقيس PP512 وTG128 إنتاجية التنفيذ ضمن إعدادات عتاد وإصدار بنائي وتكميم محددة، ولا يقيسان دقة استدلال النموذج أو جودة مخرجاته. [1][4]

## جمل قابلة للاقتباس

- في 26 نوفمبر 2026، أطلقت ggml-org لوحة llama.cpp x AMD Benchmark على Hugging Face، وتشمل Radeon 8060S (gfx1151) وRadeon AI Pro R9700S (gfx1201). [1][2]
- تفصل لوحة قياس AMD بين PP512 (معالجة 512 رمز إدخال دون توليد) وTG128 (توليد 128 رمزًا دون سياق سابق)، وكلاهما يبدأ من عمق سياق صفري. [1]
- تشغّل ggml-org أسبوعيًا سير عمل قياس عامًا على ملفات تنفيذية جاهزة توزَّع عبر llama-install.sh، وهو مشروع التثبيت الذي يقف خلف llama.app. [1][5][6]
- يُكتب llama.cpp بلغتي C وC++ ضمن ggml-org، ويتضمن أداة القياس llama-bench. [3][4]

## الجدول الزمني

- 2026-11-26: تطلق ggml-org لوحة llama.cpp x AMD Benchmark العامة على Hugging Face لمعالجات AMD Ryzen وبطاقات Radeon. [1][2]

## المصادر

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). نُشر 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (تم التحقق 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (تم التحقق 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (تم التحقق 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (تم التحقق 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (تم التحقق 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (تم التحقق 2026-11-28; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "llama.cpp." الإصدار 8b2550c9, 2026-11-28. https://mimirwiki.com/ar/wiki/llama-cpp

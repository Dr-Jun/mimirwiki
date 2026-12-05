---
title: "MAI-Transcribe-2.5"
subtitle: "نموذج متعدد اللغات لتحويل الكلام إلى نص طوّره فريق Microsoft AI داخليًا"
canonical_url: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
language: ar
page_class: entity
revision_sha256: 96f219c84b3ef1cc0e5725bb33ace4702132002e397819a6252db7a4f4141c99
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 هو نموذج متعدد اللغات للتعرّف الآلي على الكلام (ASR)، طوّره فريق Microsoft AI داخليًا خلفًا لنموذج MAI-Transcribe-2. وفقًا لبطاقة النموذج المؤرخة في 1 ديسمبر 2026، يدعم 65 لغة مع تحديد اللغة تلقائيًا، وتمييز المتحدثين، وطوابع زمنية لكل كلمة، وترجيح ما يصل إلى 10,000 كلمة مفتاحية. وبلغ متوسط معدل أخطاء الكلمات (WER) 7.45% في اختبار مايكروسوفت المعياري الذي شمل 21 لغة. وفي 3 ديسمبر 2026، أدرجت OpenRouter واجهة برمجة التطبيقات بسعر 0.10 دولار للساعة وذكرت أنها تدعم 60 لغة.

MAI-Transcribe-2.5 هو نموذج متعدد اللغات للتعرّف الآلي على الكلام (ASR)، طوّره فريق Microsoft AI داخليًا خلفًا لنموذج MAI-Transcribe-2.

**يُعرف أيضاً بـ:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## حقائق أساسية

- **المطوّر:** Microsoft AI [1]
- **تاريخ بطاقة النموذج:** 1 ديسمبر 2026 [1]
- **الإتاحة عبر OpenRouter:** 3 ديسمبر 2026 (0.10 دولار للساعة) [2]
- **اللغات:** 65 (بطاقة النموذج) / 60 (صفحة OpenRouter) [1]
- **متوسط معدل أخطاء الكلمات في اختبار 21 لغة:** 7.45% (مقابل 9.50% لنموذج MAI-Transcribe-2) [1]
- **الحد الأقصى للكلمات المفتاحية المرجّحة:** حتى 10,000 كلمة [1]

## معلومات أساسية

- **الفئة:** نموذج ذكاء اصطناعي لتحويل الكلام إلى نص بالتعرّف الآلي على الكلام (ASR) [1]
- **النموذج السابق:** MAI-Transcribe-2 [1]
- **الميزات الأساسية:** تمييز المتحدثين، وطوابع زمنية لكل كلمة، ونمطان للتفريغ: حرفي ومنقّح [2]
- **متوسط الترتيب في اختبار 21 لغة:** 1.05 (اختبار مايكروسوفت المعياري الداخلي) [1]
- **سرعة معالجة التسجيلات الطويلة:** سرعة استدلال تصل إلى 10 أضعاف (وفقًا لبطاقة النموذج) [1]
- **إتاحة الأوزان:** لم تُنشر الأوزان (النموذج متاح عبر واجهة برمجة التطبيقات) [2]

## نظرة عامة والقدرات الأساسية

MAI-Transcribe-2.5 هو نموذج مملوك لتحويل الكلام إلى نص (STT)، طوّره فريق Microsoft AI داخليًا لإنتاج النصوص المصاحبة، وتفريغ الاجتماعات، وأدوات إتاحة الوصول، وتحليل المكالمات، وسير عمل المحتوى، والوكلاء الصوتيين.[1] وتشير بطاقة النموذج المؤرخة في 1 ديسمبر 2026 إلى انخفاض معدلات الأخطاء في جميع اللغات التي شملها الاختبار المعياري مقارنةً بنموذج MAI-Transcribe-2، وإلى أن سرعة الاستدلال عند معالجة التسجيلات الطويلة تصل إلى 10 أضعاف.[1]

تشمل الميزات الأساسية تحديد اللغة تلقائيًا في التسجيلات متعددة اللغات، وتحسين تمييز المتحدثين (فصل كلام كل متحدث وإسناده إليه)، وطوابع زمنية لكل كلمة، وإمكانية الاختيار بين التفريغ الحرفي (Verbatim) والمنقّح (Clean)، وترجيح ما يصل إلى 10,000 مصطلح خاص بالمجال، مثل المصطلحات الواردة في كتالوجات المنتجات أو قوائم العملاء أو المفردات السريرية.[1][2]

## اختبارات الدقة المعيارية وسياق التقييم

في اختبار الدقة المعياري الذي أجراه فريق Microsoft AI على 21 لغة وأورد نتائجه في بطاقة النموذج، حقق MAI-Transcribe-2.5 متوسط ترتيب قدره 1.05 ومتوسط معدل أخطاء كلمات قدره 7.45%. ويعبّر معدل أخطاء الكلمات (WER) عن نسبة الكلمات المستبدلة أو المحذوفة أو المضافة إلى عدد كلمات النص المرجعي. وتمثل هذه النتيجة انخفاضًا في الأخطاء بنحو 22% مقارنةً بمتوسط معدل الأخطاء البالغ 9.50% لنموذج MAI-Transcribe-2.[1]

تؤكد الأدلة المستقلة لتقييم التعرّف الآلي على الكلام، الصادرة عن Hugging Face وArtificial Analysis، أن نتائج معدل أخطاء الكلمات وتمييز المتحدثين تعتمد بدرجة كبيرة على مجموعات بيانات الاختبار، وظروف التسجيل الصوتي، وتوحيد صياغة النص، ومفردات المجال.[4][5] وحتى 4 ديسمبر 2026، تظل أرقام الاختبار الداخلي نتائج أعلنتها مايكروسوفت بصفتها الجهة المطوّرة، فيما تعرض جهات مستقلة نتائجها في لوحات ترتيب منفصلة عن مجموعة اختبارات مايكروسوفت التي تشمل 21 لغة.[1][6]

## الوصول عبر واجهة برمجة التطبيقات واختلاف عدد اللغات

في 3 ديسمبر 2026، أُتيح MAI-Transcribe 2.5 عبر OpenRouter بالمعرّف microsoft/mai-transcribe-2.5، بسعر معلن قدره 0.10 دولار لكل ساعة صوتية.[2][3] ويمكن للمطوّرين عبر OpenRouter طلب طوابع زمنية للمقاطع والكلمات باستخدام verbose_json وtimestamp_granularities، وتفعيل تمييز المتحدثين باستخدام provider.options.azure.diarization.enabled، وتمرير قوائم العبارات باستخدام provider.options.azure.phraseList.phrases، واختيار التفريغ الحرفي (Verbatim) أو المنقّح (Clean) باستخدام transcribeStyle.[2]

تختلف المواصفات المنشورة بين المنصتين في عدد اللغات المدعومة. فبطاقة مايكروسوفت الرسمية، التي حُدّثت في 1 ديسمبر 2026، تذكر دعم 65 لغة، فيما تذكر صفحة النموذج على OpenRouter دعم 60 لغة.[1][2] ولم يُكشف علنًا عن تفاصيل بنية النموذج، أو عدد معاملاته، أو مكوّنات مجموعة بيانات تدريبه.[1]

## حالات الاستخدام والتفاصيل التقنية غير المعلنة

يقدّم فريق Microsoft AI نموذج MAI-Transcribe-2.5 للاستخدام في بيئات الإنتاج، بما يشمل إنتاج النصوص المصاحبة للفيديو، وتدوين ملاحظات الاجتماعات، وأدوات إتاحة الوصول، وتحليل مكالمات دعم العملاء، وتشغيل مسارات عمل الوكلاء الصوتيين في الوقت الفعلي أو على دفعات.[1][2] ويهدف دعم التناوب اللغوي في الكلام الذي يمزج بين لغات متعددة، وقوائم العبارات التي تصل إلى 10,000 كلمة، إلى تحسين دقة التعرّف على مصطلحات المؤسسات.[1][2]

حتى 4 ديسمبر 2026، لم تنشر مايكروسوفت أوزان النموذج أو عدد معاملاته أو تفاصيل مدوّنة التدريب أو شرائح التسعير المباشر عبر Azure Foundry. والسعر المعلن عبر OpenRouter هو 0.10 دولار للساعة.[1][2]

## الأسئلة الشائعة

### كم لغة يدعم نموذج MAI-Transcribe-2.5؟

تذكر بطاقة النموذج التي نشرها فريق Microsoft AI في 1 ديسمبر 2026 أنه يدعم 65 لغة مع تحديد اللغة تلقائيًا، فيما تذكر صفحة OpenRouter أنه يدعم 60 لغة. [1][2]

### كيف تقارن دقة MAI-Transcribe-2.5 بدقة MAI-Transcribe-2؟

في اختبار Microsoft AI المعياري الذي شمل 21 لغة، بلغ متوسط معدل أخطاء الكلمات 7.45% لنموذج MAI-Transcribe-2.5، مقابل 9.50% لنموذج MAI-Transcribe-2، أي انخفاضًا بنحو 22% في الأخطاء. [1]

### ما سعر استخدام واجهة برمجة التطبيقات، وكيف يُفعّل تمييز المتحدثين أو ترجيح الكلمات المفتاحية؟

تعرض OpenRouter النموذج بسعر 0.10 دولار للساعة، وتتيح عبر إعدادات provider.options.azure تمييز المتحدثين، وتمرير قوائم عبارات تضم ما يصل إلى 10,000 مصطلح، واختيار التفريغ الحرفي (Verbatim) أو المنقّح (Clean). [2]

### هل أوزان MAI-Transcribe-2.5 أو مواصفات بنيته متاحة للعموم؟

لا. حتى 4 ديسمبر 2026، كان MAI-Transcribe-2.5 نموذجًا مملوكًا متاحًا عبر واجهة برمجة التطبيقات، ولم يفصح فريق Microsoft AI عن أوزانه أو عدد معاملاته أو مكوّنات مجموعة بيانات تدريبه. [1][2]

## جمل قابلة للاقتباس

- تذكر بطاقة النموذج التي نشرها فريق Microsoft AI في 1 ديسمبر 2026 أن MAI-Transcribe-2.5 يدعم 65 لغة، وتمييز المتحدثين، والطوابع الزمنية لكل كلمة، وترجيح ما يصل إلى 10,000 كلمة. [1]
- في اختبار مايكروسوفت المعياري الذي شمل 21 لغة، سجّل MAI-Transcribe-2.5 متوسط معدل أخطاء كلمات قدره 7.45% ومتوسط ترتيب قدره 1.05، بانخفاض في الأخطاء بنحو 22% قياسًا بمعدل MAI-Transcribe-2 البالغ 9.50%. [1]
- أدرجت OpenRouter النموذج microsoft/mai-transcribe-2.5 في 3 ديسمبر 2026 بسعر 0.10 دولار للساعة وذكرت أنه يدعم 60 لغة، فيما تذكر بطاقة مايكروسوفت أنه يدعم 65 لغة. [1][2]
- تشير أدلة Hugging Face وArtificial Analysis المستقلة للتعرّف الآلي على الكلام إلى أن معدل أخطاء الكلمات ودقة تمييز المتحدثين يتفاوتان بدرجة كبيرة باختلاف مجموعات البيانات وطرق التقييم. [4][5]

## الجدول الزمني

- 2026-12-01: حدّث فريق Microsoft AI بطاقة نموذج MAI-Transcribe-2.5، موضّحًا أنه يدعم 65 لغة وأن متوسط معدل أخطاء الكلمات بلغ 7.45%. [1]
- 2026-12-03: أدرجت OpenRouter النموذج microsoft/mai-transcribe-2.5 بسعر 0.10 دولار للساعة، مع إتاحة خيارات مزوّد الخدمة Azure. [2][3]

## المصادر

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. نُشر 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (تم التحقق 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. نُشر 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (تم التحقق 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. نُشر 2026-12-03. https://openrouter.ai/microsoft/ (تم التحقق 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. نُشر 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (تم التحقق 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. نُشر 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (تم التحقق 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. نُشر 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (تم التحقق 2026-12-04; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "MAI-Transcribe-2.5." الإصدار 96f219c8, 2026-12-04. https://mimirwiki.com/ar/wiki/mai-transcribe-2-5

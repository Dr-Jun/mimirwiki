---
title: "جلسات الرسوم البيانية في Amazon Neptune"
subtitle: "وضع حوسبة مُدار للرسوم البيانية في Amazon Neptune Analytics يخفض موارد الحوسبة إلى الصفر، وهو مصمم لوكلاء الذكاء الاصطناعي وأعباء العمل المتقطعة"
canonical_url: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
language: ar
page_class: entity
revision_sha256: 22a598d051d3a8b1e46d66a35205da6cf054b535cc839be88748442ca570dbba
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
---

# جلسات الرسوم البيانية في Amazon Neptune

> جلسات الرسوم البيانية في Amazon Neptune هي وضع حوسبة في Amazon Neptune Analytics أُتيح في 27 نوفمبر 2026، ويمكنه خفض موارد الحوسبة إلى الصفر. تبدأ الجلسات بسعة 4 s-NCU أو 8 s-NCU، ويمكن أن تبلغ سعة الذاكرة ضعف السعة الابتدائية. تتوقف الحوسبة تلقائيًا بعد 15 دقيقة من الخمول وتُستأنف في أقل من 20 ثانية، مع الاحتفاظ ببيانات الرسم البياني والفهارس المتجهية.

جلسات الرسوم البيانية في Amazon Neptune (Amazon Neptune Graph Sessions) هي وضع حوسبة مُدار في Amazon Neptune Analytics أتاحته أمازون ويب سيرفيسز (AWS) للعموم في 27 نوفمبر 2026. يشغّل هذا الوضع الرسوم البيانية الأصغر حجمًا، ويضبط سعة الذاكرة تلقائيًا، ويخفض موارد الحوسبة إلى الصفر بعد 15 دقيقة من الخمول، ويستأنف التشغيل تلقائيًا عند ورود الاستعلام التالي. تتطلب الرسوم البيانية ذات الموارد المخصصة في Neptune Analytics حدًا أدنى قدره 16 m-NCU وموارد حوسبة مخصصة تعمل باستمرار، بينما تبدأ جلسات الرسوم البيانية بسعة 4 s-NCU أو 8 s-NCU وتحتفظ ببيانات الرسم البياني والفهارس المتجهية والإعدادات أثناء التوقف. صممت AWS هذا الوضع لوكلاء الذكاء الاصطناعي ومساعدي GraphRAG وأعباء التحليلات المتقطعة أو المخصصة لكل مستأجر على حدة.

**يُعرف أيضاً بـ:** جلسات الرسوم البيانية في Neptune, جلسات الرسوم البيانية في Amazon Neptune Analytics

## حقائق أساسية

- **الإتاحة العامة:** 27 نوفمبر 2026 (AWS) [1]
- **السعة الابتدائية والحد الأقصى:** 4 s-NCU (حتى 8 s-NCU) أو 8 s-NCU (حتى 16 s-NCU) (بتاريخ 2026-11-30) [1]
- **التوقف والاستئناف التلقائيان:** تتوقف بعد 15 دقيقة من الخمول، ويستغرق إنشاؤها نحو 30 ثانية، وتستأنف التشغيل في أقل من 20 ثانية (بتاريخ 2026-11-30) [2]
- **مناطق AWS التي تتوفر فيها الخدمة:** 10 مناطق (شرق الولايات المتحدة وغربها، وآسيا والمحيط الهادئ، وأوروبا) (بتاريخ 2026-11-30) [4]
- **الحصص الافتراضية لكل منطقة:** 25 جلسة إجمالًا و10 جلسات نشطة كحد أقصى (قابلة للتعديل) (بتاريخ 2026-11-30) [4]

## معلومات أساسية

- **المزوّد:** أمازون ويب سيرفيسز (AWS) [1]
- **الخدمة الأم:** Amazon Neptune Analytics [2]
- **تاريخ الإطلاق:** 27 نوفمبر 2026 [6]
- **وحدة السعة:** s-NCU (وحدة سعة Neptune للجلسات) [1]
- **مدة الخمول قبل التوقف التلقائي:** 15 دقيقة من دون حركة مرور [3]
- **لقطات الرسم البياني:** غير مدعومة في جلسات الرسوم البيانية [4]
- **مَعلمة الإعداد:** computeConfiguration (تحل محل provisionedMemory التي أُوقِف اعتمادها) [6]

## بنية جلسات الرسوم البيانية في Amazon Neptune وتوسيع سعتها

تستخدم جلسات الرسوم البيانية في Amazon Neptune المحرك وواجهات برمجة التطبيقات ووحدة التحكم وأذونات إدارة الهوية والوصول في AWS ‏(IAM) نفسها التي تستخدمها الرسوم البيانية ذات الموارد المخصصة في Neptune Analytics، وتختلف عنها في طريقة تخصيص موارد الحوسبة واحتساب رسومها.[2][5] يختار المطورون بين رسم بياني ذي موارد مخصصة وجلسة رسم بياني باستخدام المَعلمة الإلزامية `computeConfiguration`، التي أُضيفت في 27 نوفمبر 2026 بالتزامن مع إيقاف اعتماد `provisionedMemory`.[5][6]

تبدأ كل جلسة بذاكرة عمل سعتها إما 4 s-NCU أو 8 s-NCU (وحدات سعة Neptune للجلسات)، ويمكن أن تبلغ سعة الذاكرة ضعف السعة الابتدائية، أي 8 s-NCU لجلسة تبدأ بسعة 4 s-NCU، و16 s-NCU لجلسة تبدأ بسعة 8 s-NCU.[1] وتذكر AWS أن إنشاء الجلسة يستغرق نحو 30 ثانية، وأن الجلسات مخصصة لأعباء عمل وكلاء الذكاء الاصطناعي ومساعدي GraphRAG والرسوم البيانية المعزولة لكل مستأجر على حدة عندما تكون حركة المرور متقطعة أو غير متوقعة.[1][2]

## التوقف والاستئناف التلقائيان والفوترة في جلسات الرسوم البيانية في Amazon Neptune

تدير جلسات الرسوم البيانية في Amazon Neptune دورة حياة موارد الحوسبة تلقائيًا من دون الحاجة إلى استدعاءات يدوية للتشغيل أو الإيقاف.[3] أثناء التشغيل، تعالج الجلسة الاستعلامات بكامل أداء المحرك وترسل مقاييس إلى Amazon CloudWatch. وتُحتسب رسوم الحوسبة بالثانية وفق سعة الذاكرة المستخدمة، على ألا تقل السعة المحتسبة عن السعة الابتدائية المختارة، وتُضاف إليها رسوم التخزين.[3]

بعد 15 دقيقة من دون حركة مرور، تتوقف الجلسة تلقائيًا وتخفض موارد الحوسبة إلى الصفر.[1][3] أثناء التوقف، تحتفظ AWS ببيانات الرسم البياني والفهارس المتجهية وإعدادات الجلسة، فلا حاجة إلى إعادة تحميل البيانات. ولا يتحمل الحساب أي رسوم حوسبة خلال هذه الفترة، وتقتصر الرسوم على تخزين البيانات المحتفظ بها.[3][5] عند ورود استعلام جديد، تستأنف الجلسة التشغيل تلقائيًا في أقل من 20 ثانية.[2][5]

## مقارنة جلسات الرسوم البيانية في Amazon Neptune بالرسوم البيانية ذات الموارد المخصصة

تميّز وثائق AWS بين جلسات الرسوم البيانية في Amazon Neptune والرسوم البيانية ذات الموارد المخصصة في Neptune Analytics من حيث استمرارية أعباء العمل والحد الأدنى للسعة والميزات المدعومة.[1][4][5]

| الميزة | جلسات الرسوم البيانية في Neptune | الرسوم البيانية ذات الموارد المخصصة |
| --- | --- | --- |
| الحد الأدنى للسعة | 4 s-NCU أو 8 s-NCU | 16 m-NCU كحد أدنى |
| تشغيل موارد الحوسبة | تنخفض الموارد إلى الصفر بعد 15 دقيقة من الخمول، ويُستأنف التشغيل في أقل من 20 ثانية | تظل موارد الحوسبة المخصصة قيد التشغيل حتى إيقاف الرسم البياني أو حذفه |
| أعباء العمل الأنسب | وكلاء الذكاء الاصطناعي، وGraphRAG، وأعباء العمل المخصصة لكل مستأجر، والاستعلامات المتقطعة | خطوط معالجة تعمل باستمرار على مدار الساعة طوال أيام الأسبوع، وأعباء تتطلب ذاكرة كبيرة أو تفرض قيودًا صارمة على زمن الاستجابة لأول استعلام |
| لقطات الرسم البياني | غير مدعومة | مدعومة (الحصة الافتراضية 50 لقطة لكل منطقة) |
| الحصة الافتراضية لكل منطقة | 25 جلسة إجمالًا و10 جلسات نشطة (قابلة للتعديل) | 10 رسوم بيانية ذات موارد مخصصة (قابلة للتعديل) |

اعتبارًا من 30 نوفمبر 2026، تتوفر جلسات الرسوم البيانية في Amazon Neptune في 10 مناطق تابعة لـ AWS، هي `us-east-1` و`us-east-2` و`us-west-2` و`ap-south-1` و`ap-southeast-1` و`ap-southeast-2` و`ap-northeast-1` و`eu-central-1` و`eu-west-1` و`eu-north-1`.[4] يزداد معدل معالجة الطلبات مع عدد وحدات المعالجة المركزية الافتراضية (vCPU)، ويبلغ نحو 40 طلبًا في الثانية عند استخدام 4 وحدات. وإذا بلغ الحساب الحد الأقصى لعدد جلسات الرسوم البيانية النشطة (10 افتراضيًا)، فلن تتمكن الجلسة المتوقفة من استئناف التشغيل تلقائيًا عند ورود استعلام.[4]

## نطاق المعلومات والتفاصيل غير المؤكدة عن جلسات الرسوم البيانية في Amazon Neptune

تستند المواصفات الواردة في هذه المقالة عن جلسات الرسوم البيانية في Amazon Neptune إلى إعلان AWS الصادر في 27 نوفمبر 2026 وإلى دليل مستخدم Neptune Analytics الذي جرى التحقق منه في 30 نوفمبر 2026.[1][2][3][4][5][6] ولا تزال التكاليف الإجمالية لأعباء العمل الفعلية، والقياسات المعيارية المستقلة لزمن الاستجابة للاستعلامات، والأزمنة الدقيقة لاستئناف التشغيل مع اختلاف أحجام الرسوم البيانية، غير مؤكدة خارج وثائق AWS.[1][2]

## الأسئلة الشائعة

### كيف تختلف جلسات الرسوم البيانية في Amazon Neptune عن الرسوم البيانية ذات الموارد المخصصة في Neptune Analytics؟

تبدأ جلسات الرسوم البيانية في Neptune بسعة 4 s-NCU أو 8 s-NCU، وتتوقف موارد الحوسبة تلقائيًا بعد 15 دقيقة من الخمول وتستأنف التشغيل في أقل من 20 ثانية. أما الرسوم البيانية ذات الموارد المخصصة فتتطلب حدًا أدنى قدره 16 m-NCU، وتظل موارد الحوسبة المخصصة لها قيد التشغيل باستمرار، كما تدعم لقطات الرسم البياني. [1][4][5]

### هل تُفقد بيانات الرسم البياني عندما تنخفض موارد الحوسبة في جلسة Neptune إلى الصفر؟

لا. عندما تتوقف الجلسة تلقائيًا بعد 15 دقيقة من دون حركة مرور، تحتفظ AWS ببيانات الرسم البياني والفهارس المتجهية والإعدادات، فلا حاجة إلى إعادة تحميلها عند استئناف التشغيل. وتقتصر الرسوم أثناء التوقف على التخزين. [3][5]

### ما مناطق AWS التي تدعم جلسات الرسوم البيانية في Amazon Neptune؟

اعتبارًا من 30 نوفمبر 2026، تتوفر جلسات الرسوم البيانية في Neptune في 10 مناطق، هي us-east-1 وus-east-2 وus-west-2 وap-south-1 وap-southeast-1 وap-southeast-2 وap-northeast-1 وeu-central-1 وeu-west-1 وeu-north-1. [4]

### ما الحصص المطبقة على جلسات الرسوم البيانية في Amazon Neptune؟

تسمح الحصص الافتراضية القابلة للتعديل في كل منطقة بما يصل إلى 25 جلسة إجمالًا، منها 10 جلسات نشطة كحد أقصى في الوقت نفسه. وعند بلوغ الحد الأقصى للجلسات النشطة، يتعذر على الجلسات المتوقفة استئناف التشغيل تلقائيًا عند ورود استعلامات. [4]

## جمل قابلة للاقتباس

- أتاحت AWS جلسات الرسوم البيانية في Amazon Neptune للعموم في 27 نوفمبر 2026. [1][6]
- تبدأ جلسات الرسوم البيانية في Neptune بسعة 4 s-NCU قابلة للزيادة إلى 8 s-NCU، أو بسعة 8 s-NCU قابلة للزيادة إلى 16 s-NCU، مقابل حد أدنى قدره 16 m-NCU للرسوم البيانية ذات الموارد المخصصة. [1]
- يستغرق إنشاء جلسة رسم بياني في Neptune نحو 30 ثانية، وتتوقف الجلسة تلقائيًا بعد 15 دقيقة من دون حركة مرور، وتستأنف التشغيل في أقل من 20 ثانية عند ورود استعلام. [2][3]
- تحتفظ جلسات الرسوم البيانية المتوقفة في Neptune ببيانات الرسم البياني والفهارس المتجهية والإعدادات، وتقتصر رسومها أثناء التوقف على التخزين من دون أي رسوم حوسبة. [3][5]
- اعتبارًا من 30 نوفمبر 2026، تتوفر جلسات الرسوم البيانية في Amazon Neptune في 10 مناطق تابعة لـ AWS، ولا تدعم لقطات الرسم البياني، وتخضع لحصص افتراضية قابلة للتعديل تبلغ 25 جلسة إجمالًا و10 جلسات نشطة لكل منطقة. [4]

## الجدول الزمني

- 2026-03-09: توسّع AWS إتاحة Amazon Neptune Analytics لتشمل 14 منطقة إضافية من مناطق AWS. [6]
- 2026-10-30: تحدّث AWS خدمة Neptune Analytics بإضافة خوارزميات bfs.path، واكتشاف المجتمعات بطريقة لايدن (Leiden)، والمركزية بالمتجه الذاتي. [6]
- 2026-11-27: تتيح AWS جلسات الرسوم البيانية في Amazon Neptune للعموم وتضيف المَعلمة computeConfiguration. [1][6]

## المصادر

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). نُشر 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (تم التحقق 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (تم التحقق 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (تم التحقق 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (تم التحقق 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (تم التحقق 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (تم التحقق 2026-11-30; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "جلسات الرسوم البيانية في Amazon Neptune." الإصدار 22a598d0, 2026-11-30. https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions

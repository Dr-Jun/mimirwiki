---
title: "توسيع ذاكرة GPU المدعوم بأقراص SSD"
subtitle: "بنية توسّع مساحة ذاكرة GPU الفعالة إلى ما بعد ذاكرة النطاق الترددي العالي (HBM) باستخدام أقراص NVMe SSD عالية السرعة وبرمجيات وصول دقيق إلى البيانات"
canonical_url: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
language: ar
page_class: concept
revision_sha256: 15952c3adc528f74ecd63293038585e64e91bb4e184ad3e174b16fe0af8b5403
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
---

# توسيع ذاكرة GPU المدعوم بأقراص SSD

> يوسّع توسيع ذاكرة GPU المدعوم بأقراص SSD الذاكرة الفعالة لوحدات GPU إلى ما بعد ذاكرة النطاق الترددي العالي (HBM)، عبر السماح لوحدات GPU بالوصول إلى بيانات دقيقة مخزنة على أقراص NVMe SSD عالية السرعة. وفي أواخر نوفمبر 2026، أجرت Kioxia وNVIDIA عرضاً لإثبات المفهوم باستخدام رف NVIDIA GB200 NVL72، و144 قرص Kioxia XD8 سعة 7.68 TB (بسعة خام تقارب 1.1 PB)، وبرنامج NVIDIA SCADA يستهدف قاعدة بيانات بحجم 2 تريليون متجه.

توسيع ذاكرة GPU المدعوم بأقراص SSD هو بنية تخزين وذاكرة في مراكز البيانات، تضع مجموعات بيانات الذكاء الاصطناعي الكبيرة على أقراص الحالة الصلبة NVMe عالية السرعة (SSD) التي تستطيع وحدات GPU الوصول إليها مباشرة، وذلك لتوسيع مساحة الذاكرة الفعالة إلى ما بعد حدود HBM دون استبدالها. وفي إعلانات إقليمية صدرت بين 25 و27 نوفمبر 2026 (أمريكا الشمالية واليابان وأوروبا)، كشفت Kioxia وNVIDIA عن إثبات مفهوم على مستوى الرف باستخدام رف NVIDIA GB200 NVL72 (18 عقدة خادم)، و144 قرص NVMe من طراز Kioxia XD8 Series سعة 7.68 TB بتنسيق E1.S، بسعة تخزين خام إجمالية تقارب 1.1 PB، وبرنامج NVIDIA SCADA (Scaled Accelerated Data Access) الذي يدعم الوصول الدقيق بحجم 512 بايت، بهدف استهداف قاعدة بيانات بحجم 2 تريليون متجه.

**يُعرف أيضاً بـ:** SSD-backed GPU memory, SSD 기반 GPU 메모리 확장

## حقائق أساسية

- **منصة الرف في إثبات المفهوم:** NVIDIA GB200 NVL72 (18 عقدة خادم) (بتاريخ 2026-11-26) [1]
- **سعة التخزين الخام لأقراص SSD:** نحو 1.1 PB (144 قرص Kioxia XD8 سعة 7.68 TB بتنسيق E1.S NVMe) (بتاريخ 2026-11-26) [1]
- **طبقة البرمجيات والدقة الحبيبية:** NVIDIA SCADA (Scaled Accelerated Data Access)، بوصول دقيق بحجم 512 بايت (بتاريخ 2026-11-27) [5]
- **حجم الهدف المعلن من المورد:** معالجة محتملة لقاعدة بيانات بحجم 2 تريليون متجه (بتاريخ 2026-11-26) [1]

## معلومات أساسية

- **نوع البنية:** طبقة ذاكرة GPU فعالة موسّعة بأقراص NVMe SSD [1]
- **الشركات المتعاونة:** Kioxia Corporation وNVIDIA [1]
- **نظام الرف:** NVIDIA GB200 NVL72 (18 عقدة خادم) [4]
- **عتاد SSD:** 144 قرص NVMe من طراز Kioxia XD8 Series سعة 7.68 TB بتنسيق EDSFF E1.S (سعة خام نحو 1.1 PB) [6]
- **إطار البرمجيات:** NVIDIA SCADA (Scaled Accelerated Data Access) / مبادرة Storage-Next [1]
- **دوره مقارنة بـ HBM:** يكمل حدود سعة HBM ولا يحل محل HBM المثبتة [5]

## لماذا توسّع أنظمة الذكاء الاصطناعي ذاكرة GPU إلى ما بعد HBM

تقترن خوادم الذكاء الاصطناعي الحديثة بوحدات GPU مع ذاكرة النطاق الترددي العالي (HBM)، التي تحدد سعتها المادية مقدار البيانات التي يستطيع الرف الاحتفاظ بها مباشرة في الذاكرة.[1][5] ومع نمو مجموعات بيانات الذكاء الاصطناعي وقواعد بيانات المتجهات، فإن معالجتها بالاعتماد على HBM وحدها تفرض تقسيم أعباء العمل إلى أجزاء أصغر ونقلها مراراً بين ذاكرة GPU وطبقات تخزين أبطأ.[1]

يعالج توسيع ذاكرة GPU المدعوم بأقراص SSD هذا الاختناق، عبر الجمع بين أقراص NVMe عالية الكثافة من فئة المؤسسات وبرمجيات وصول دقيق إلى بيانات GPU، بحيث تستوعب أقراص SSD الأجزاء كثيفة السعة من مجموعة البيانات العاملة، بينما تواصل HBM تلبية احتياجات الذاكرة الحسابية فائقة السرعة.[1][5]

## ماذا تعني سعة 1.1 PB في إثبات المفهوم المشترك بين Kioxia وNVIDIA في نوفمبر 2026

بين 25 و27 نوفمبر 2026، نشرت Kioxia بيانات صحفية إقليمية في أمريكا الشمالية (25 نوفمبر) واليابان (26 نوفمبر) وأوروبا (27 نوفمبر)، تفصّل تعاوناً مشتركاً واحداً لإثبات المفهوم مع NVIDIA ضمن مبادرة Storage-Next التابعة لشركة NVIDIA.[1][2][3]

| مكوّن إثبات المفهوم | المواصفة | تمييز مهم |
| --- | --- | --- |
| بنية الرف | NVIDIA GB200 NVL72 (18 عقدة خادم) | منصة خوادم ذكاء اصطناعي على مستوى الرف |
| مصفوفة SSD | 144 قرص Kioxia XD8 Series سعة 7.68 TB بتنسيق E1.S NVMe | نحو 1.1 PB هي سعة تخزين SSD خام، وليست HBM مثبتة |
| برمجيات الوصول | NVIDIA SCADA (Scaled Accelerated Data Access) | تدعم طلبات بيانات دقيقة بحجم 512 بايت |
| عبء العمل المستهدف | قاعدة بيانات بحجم 2 تريليون متجه | قدرة معالجة محتملة معلنة من المورد |

تمثل القيمة التقريبية 1.1 PB السعة الخام الإجمالية لـ144 قرص NVMe من نوع EDSFF E1.S (مصممة وفق مواصفات OCP Datacenter NVMe SSD، بسعة تصل إلى 7.68 TB لكل قرص)، وليست سعة HBM المثبتة.[1][5][6]

## NVIDIA SCADA والوصول الدقيق لوحدات GPU بحجم 512 بايت

تجلب مسارات التخزين التقليدية كتلاً كبيرة، وهذا يهدر عرض النطاق الترددي عندما تحتاج أعباء عمل الذكاء الاصطناعي إلى سجلات صغيرة جداً.[5] وبحسب تقارير Kioxia وTrendForce، تتيح مكتبة Scaled Accelerated Data Access (SCADA) من NVIDIA لوحدات GPU طلب البيانات مباشرة من أقراص NVMe SSD بزيادات قدرها 512 بايت، فتسترجع فقط الأجزاء المطلوبة لقواعد بيانات المتجهات الضخمة وأعباء الذكاء الاصطناعي الأخرى كثيفة المعرفة.[1][5]

## حالة غير مؤكدة: زمن الاستجابة والتسويق حتى نوفمبر 2026

حتى 28 نوفمبر 2026، يُعد التعاون بين Kioxia وNVIDIA عرضاً لإثبات المفهوم؛ ولم تُنشر بعد أرقام زمن الاستجابة في بيئات الإنتاج، ولا معايير أداء شاملة على مستوى التطبيقات، ولا مواعيد لتوفر تجاري.[1][5]

## الأسئلة الشائعة

### ما هو توسيع ذاكرة GPU المدعوم بأقراص SSD؟

هو بنية تجمع بين أقراص NVMe SSD من فئة المؤسسات وبرمجيات وصول دقيق إلى بيانات GPU، لتوسيع مساحة البيانات الفعالة التي يستطيع رف GPU الوصول إليها إلى ما بعد حدود سعة HBM. [1][5]

### ما نوع السعة الذي تمثله 1.1 PB في عرض Kioxia وNVIDIA؟

تمثل القيمة التقريبية 1.1 PB السعة الخام لتخزين الفلاش في 144 قرص Kioxia XD8 Series سعة 7.68 TB بتنسيق E1.S NVMe، المثبتة في رف NVIDIA GB200 NVL72. وهي ليست سعة HBM مثبتة، ولا تلغي الحاجة إلى HBM. [1][5][6]

### كيف تصل NVIDIA SCADA إلى البيانات على أقراص SSD؟

تتيح مكتبة برمجيات Scaled Accelerated Data Access (SCADA) من NVIDIA لوحدات GPU إرسال طلبات بيانات دقيقة بحجم 512 بايت إلى أقراص NVMe SSD، بحيث لا يُسترجع سوى الجزء الضروري من مجموعات البيانات الكبيرة، مثل قواعد بيانات المتجهات. [1][5]

### هل تتوفر معايير زمن استجابة الإنتاج أو مواعيد الإصدار التجاري؟

لا. حتى 28 نوفمبر 2026، قدّمت Kioxia وNVIDIA هذا العمل بوصفه عرضاً لإثبات المفهوم، دون نشر زمن استجابة لخدمة إنتاجية أو جدول زمني للتسويق. [1][5]

## جمل قابلة للاقتباس

- في إعلانات إقليمية صدرت في 25-27 نوفمبر 2026، كشفت Kioxia وNVIDIA عن إثبات مفهوم على مستوى الرف يجمع بين رف NVIDIA GB200 NVL72، و144 قرص Kioxia XD8 سعة 7.68 TB بتنسيق E1.S NVMe (بسعة خام تقارب 1.1 PB)، وبرنامج NVIDIA SCADA. [1][2][3][4]
- تمثل القيمة التقريبية 1.1 PB سعة تخزين أقراص NVMe SSD الخام التي تكمّل HBM، وليست سعة HBM المثبتة. [1][5]
- يدعم NVIDIA SCADA الوصول الدقيق إلى بيانات أقراص NVMe SSD بحجم 512 بايت، ويستهدف أعباء عمل مثل قاعدة بيانات بحجم 2 تريليون متجه. [1][5]
- تتبع أقراص Kioxia XD8 Series تنسيق EDSFF E1.S ومواصفة OCP Datacenter NVMe SSD، بسعات تصل إلى 7.68 TB. [6]

## الجدول الزمني

- 2026-11-25: تعلن Kioxia America عن إثبات المفهوم المشترك مع NVIDIA لتوسيع ذاكرة GPU على مستوى الرف المدعوم بأقراص SSD. [2]
- 2026-11-26: تنشر Kioxia Corporation في اليابان الإعلان المقابل الذي يفصّل 144 قرص XD8 وبرنامج NVIDIA SCADA. [1]
- 2026-11-27: تنشر Kioxia Europe بيانها الإقليمي وتقارير TrendForce حول اختبار إثبات المفهوم بسعة 1.1 PB. [3][5]

## المصادر

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). نُشر 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (تم التحقق 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. نُشر 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (تم التحقق 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. نُشر 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (تم التحقق 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (تم التحقق 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. نُشر 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (تم التحقق 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (تم التحقق 2026-11-28; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "توسيع ذاكرة GPU المدعوم بأقراص SSD." الإصدار 15952c3a, 2026-11-28. https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory

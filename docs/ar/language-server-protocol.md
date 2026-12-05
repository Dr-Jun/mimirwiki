---
title: "بروتوكول خادم اللغة (LSP)"
subtitle: "بروتوكول مفتوح قائم على JSON-RPC يوحّد الاتصال بين محررات الشيفرة وخوادم اللغة"
canonical_url: https://mimirwiki.com/ar/wiki/language-server-protocol
language: ar
page_class: concept
revision_sha256: c57c477148ab45a1301cdeff9e21f4a8a31c77e0dd198ede58c2c852d63664b3
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/ar/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/ar/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/ar/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
---

# بروتوكول خادم اللغة (LSP)

> بروتوكول خادم اللغة (LSP) معيار قائم على JSON-RPC 2.0 وضعته مايكروسوفت وريد هات وCodenvy عام 2016 لفصل أدوات لغات البرمجة عن محررات الشيفرة وبيئات التطوير المتكاملة بعينها. ويتيح فصل المحرر، بوصفه عميلاً، عن عملية التحليل المستقلة، التي ينفذها خادم اللغة، والتفاوض على الإمكانات عند التهيئة استخدام خادم واحد مثل clangd مع عدة محررات. الإصدار 3.18، المؤرخ في 4 يونيو 2026، هو أحدث مواصفة منشورة.

بروتوكول خادم اللغة (LSP) معيار اتصال مفتوح يحدد كيفية تواصل محررات الشيفرة وبيئات التطوير المتكاملة مع خوادم لغة مستقلة لتوفير ميزات مثل الإكمال التلقائي والانتقال إلى التعريف والعثور على المراجع.

**يُعرف أيضاً بـ:** LSP, بروتوكول خادم اللغة

## حقائق أساسية

- **الإعلان الأول:** 27 يونيو 2016 (مايكروسوفت، ريد هات، Codenvy) [6]
- **صيغة الرسائل:** JSON-RPC 2.0 [5]
- **أحدث مواصفة:** الإصدار 3.18 (4 يونيو 2026) [1]
- **الإصدار الرئيسي السابق للمواصفة:** الإصدار 3.17.0 (10 مايو 2022) [2]
- **اكتشاف الميزات:** التفاوض على الإمكانات بين العميل والخادم عند التهيئة [3]
- **مثال على خادم لغة:** clangd (خادم اللغة لـ C وC++ من مشروع LLVM) [7]

## معلومات أساسية

- **الفئة:** بروتوكول لأدوات تطوير البرمجيات [1]
- **الجهات المؤسسة:** مايكروسوفت، ريد هات، Codenvy [6]
- **أساس نقل الرسائل:** طلبات واستجابات وإشعارات بصيغة JSON-RPC 2.0 [5]
- **أحدث إصدار:** 3.18.0 (2026-06-04) [3]
- **العمليات الأساسية:** الإكمال، وعرض المعلومات عند تمرير المؤشر، والانتقال إلى التعريف، والعثور على المراجع [4]
- **الموقع الرسمي:** microsoft.github.io/language-server-protocol [1]

## الغرض من البروتوكول وفصل العميل عن الخادم

قبل ظهور بروتوكول خادم اللغة (LSP)، كان توفير دعم متقدم للغات البرمجة، مثل الإكمال التلقائي والتشخيصات والانتقال إلى التعريف والعثور على مراجع الرموز، يتطلب إنشاء إضافة مخصصة لكل اقتران بين محرر من أصل M محررات ولغة برمجة من أصل N لغات.[4][6] وأعلنت مايكروسوفت وريد هات وCodenvy عن البروتوكول في 27 يونيو 2016، فقلّص عدد عمليات التكامل من M × N إلى M عملاء وN خوادم.[6]

في هذا البروتوكول، يعمل المحرر أو بيئة التطوير المتكاملة (IDE) عميلاً خفيفاً، بينما يجري التحليل النحوي للشيفرة والتحقق من الأنواع والتحليل الدلالي في عملية مستقلة لخادم اللغة، يمكن كتابتها بأي لغة برمجة.[1][4]

## تبادل الرسائل وفق JSON-RPC 2.0 والتفاوض على الإمكانات

يتيح LSP تبادل رسائل مهيكلة وفق مواصفة JSON-RPC 2.0، تشمل الطلبات والاستجابات والإشعارات أحادية الاتجاه، عبر تدفقات مثل الإدخال والإخراج القياسيين أو مقابس الاتصال.[3][5]

تختلف الميزات التي تدعمها المحررات وخوادم اللغة، لذلك يعتمد LSP على التفاوض على الإمكانات أثناء المصافحة الأولية للتهيئة. يعلن العميل ميزات واجهة المستخدم والبروتوكول التي يدعمها، ويرد الخادم بتحديد إمكانات اللغة التي يوفرها، مثل الإكمال أو التنسيق أو الرموز الدلالية.[3][4]

## تطور المواصفة (من 3.17 إلى 3.18)

تتولى مايكروسوفت صيانة المواصفة الرسمية لبروتوكول LSP وإتاحتها علناً عبر GitHub Pages.[1] ونُشر الإصدار 3.17.0 في سجل تغييرات المواصفة في 10 مايو 2022، وظل لعدة سنوات المرجع الأساسي للمحررات والخوادم الحديثة.[2]

حتى 4 ديسمبر 2026، يعرض الموقع الرسمي لبروتوكول LSP الإصدار 3.18 بوصفه أحدث مواصفة، ويؤرخ سجل التغييرات الإصدار 3.18.0 في 4 يونيو 2026.[1][3] ويشير الموقع أيضاً إلى عمل ذي صلة على صيغة فهرسة خادم اللغة (Language Server Index Format، واختصارها LSIF) لإتاحة نتائج تحليل الشيفرة المحسوبة مسبقاً.[1]

## تطبيقات عملية وملاحظات حول التوافق

توضح وثائق Visual Studio Code الفصل بين إضافة خفيفة للمحرر تعمل عميلاً وعملية مستقلة لخادم اللغة.[4] ومن الأمثلة واسعة الانتشار خادم clangd التابع لمشروع LLVM، الذي يوفّر إكمال الشيفرة بلغتي C وC++ وتشخيصات الترجمة البرمجية والمراجع المتقاطعة لأي محرر يدعم LSP.[7]

إمكانات LSP اختيارية وتتطور من إصدار إلى آخر، لذا يتحدد نطاق الميزات المدعومة بالرجوع إلى ملاحظات إصدار عميل المحرر وخادم اللغة المعنيين، إذ لا يكفي التوافق مع البروتوكول وحده لتحديده.[3][4]

## الأسئلة الشائعة

### لماذا يمكن استخدام خادم لغة واحد مع عدة محررات؟

يوحّد LSP الاتصال بين عميل المحرر وخادم لغة مستقل عبر JSON-RPC 2.0، بحيث يستطيع أي محرر يضم عميلاً متوافقاً مع LSP التواصل مع أي خادم لغة يدعم البروتوكول من دون الحاجة إلى إضافات خاصة بكل لغة في المحرر. [1][4][5]

### كيف يعرف المحرر وخادم اللغة الميزات المدعومة؟

أثناء المصافحة الأولية للتهيئة، يتبادل العميل والخادم كائنات تصف الإمكانات وتحدد بدقة ميزات LSP التي ينفذها كل طرف. [3]

### ما أحدث إصدار من مواصفة LSP؟

حتى 4 ديسمبر 2026، يعرض موقع مايكروسوفت الرسمي لبروتوكول LSP الإصدار 3.18 بوصفه أحدث مواصفة، ويؤرخ الإصدار 3.18.0 في 4 يونيو 2026. [1][3]

### ما مثال على خادم لغة واسع الاستخدام يدعم LSP؟

clangd، التابع لمشروع LLVM، خادم لغة بارز مفتوح المصدر يوفّر ميزات تحليل الشيفرة بلغتي C وC++ للمحررات المتوافقة مع LSP. [7]

## جمل قابلة للاقتباس

- يفصل LSP محررات الشيفرة، التي تعمل عملاء، عن عمليات تحليل اللغة، التي تعمل خوادم، باستخدام رسائل JSON-RPC 2.0، ما يتيح لخادم واحد خدمة عدة محررات. [1][4][5]
- أعلنت مايكروسوفت وريد هات وCodenvy علناً عن تعاونها على بروتوكول خادم اللغة المشترك في 27 يونيو 2016. [6]
- يتبادل عملاء LSP وخوادمه عند التهيئة بيانات تصف إمكاناتهم، فيعرف كل طرف ميزات اللغة المدعومة. [3][4]
- يعرض الموقع الرسمي لبروتوكول LSP الإصدار 3.18 بوصفه أحدث مواصفة، إذ صدر الإصدار 3.18.0 في 4 يونيو 2026 خلفاً للإصدار 3.17.0 المؤرخ في 10 مايو 2022. [1][2][3]

## الجدول الزمني

- 2016-06-27: أعلنت مايكروسوفت وريد هات وCodenvy عن بروتوكول خادم اللغة لإتاحة أدوات لغات البرمجة عبر محررات متعددة. [6]
- 2022-05-10: سُجّل صدور الإصدار 3.17.0 من مواصفة LSP في سجل التغييرات الرسمي. [2]
- 2026-06-04: سُجّل صدور الإصدار 3.18.0 من مواصفة LSP بوصفه أحدث إصدار رسمي. [1][3]

## المصادر

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). نُشر 2026-06-04. https://microsoft.github.io/language-server-protocol/ (تم التحقق 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. نُشر 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (تم التحقق 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. نُشر 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (تم التحقق 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. نُشر 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (تم التحقق 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. نُشر 2013-01-04. https://www.jsonrpc.org/specification (تم التحقق 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. نُشر 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (تم التحقق 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. نُشر 2026-01-01. https://clangd.llvm.org/ (تم التحقق 2026-12-04; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "بروتوكول خادم اللغة (LSP)." الإصدار c57c4771, 2026-12-04. https://mimirwiki.com/ar/wiki/language-server-protocol

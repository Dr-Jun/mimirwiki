---
title: "AWS AI Factories"
subtitle: "بنية تحتية مخصصة للذكاء الاصطناعي تديرها AWS داخل مراكز بيانات العملاء"
canonical_url: https://mimirwiki.com/ar/wiki/aws-ai-factories
language: ar
page_class: entity
revision_sha256: 4323b5828239db13a406a453edd92efedd41a61a00378c8b8991f976a546c6fc
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/ar/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/ar/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/ar/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories خدمة من أمازون ويب سيرفيسز تنشر أجهزة مخصصة للذكاء الاصطناعي وخدمات AWS مُدارة بالكامل داخل مركز بيانات العميل. يوفر العميل المساحة والطاقة والتبريد، وتشغّل AWS عناقيد Trainium ووحدات معالجة الرسومات من NVIDIA، إلى جانب الشبكات وAmazon Bedrock. وفي 2 ديسمبر 2026، أتاحت AWS تشغيل نماذج كلود من أنثروبيك ونماذج OpenAI محليًا عبر Amazon Bedrock ضمن الخدمة.

AWS AI Factories هي خدمة بنية تحتية مُدارة من أمازون ويب سيرفيسز (AWS)، تنشر موارد حوسبة وشبكات وتخزين مخصصة للذكاء الاصطناعي وخدمات برمجية مرتبطة به، وتشغّلها داخل مركز بيانات يملكه العميل أو يستخدمه عبر مزوّد استضافة مشتركة. طُرحت الخدمة لأول مرة في 2 ديسمبر 2025، ويوفر العميل لها المساحة الفعلية والطاقة والتبريد، بينما تدير AWS الأجهزة والخدمات وفق معايير التشغيل والأمن المعتمدة في مناطق AWS. وفي 2 ديسمبر 2026، أعلنت AWS إتاحة نماذج كلود (Claude) من أنثروبيك (Anthropic) ونماذج OpenAI للتشغيل محليًا عبر Amazon Bedrock داخل AWS AI Factories، بحيث يظل الاستدلال والمطالبات والمخرجات داخل منشأة العميل. وفي إعلان منفصل، طرحت AWS وأنثروبيك خدمة Claude Managed Agents for Amazon Bedrock في مرحلة المعاينة العامة في 14 منطقة من مناطق AWS.

**يُعرف أيضاً بـ:** Amazon Web Services AI Factories, AI Factories

## حقائق أساسية

- **الإطلاق الأول:** 2025-12-02 [1]
- **إضافة نماذج كلود وOpenAI:** 2026-12-02 [2]
- **مدة النشر:** نحو 3 إلى 6 أشهر بعد تسليم الموقع (بتاريخ 2026-12-03) [4]
- **العزل الأمني:** منع وصول المشغّلين (Zero Operator Access) عبر AWS Nitro v7 (بتاريخ 2026-12-03) [6]
- **نموذج التسعير:** تسعير مخصص بناءً على تقييم حالة كل عميل (بتاريخ 2026-12-03) [4]

## معلومات أساسية

- **مزوّد الخدمة:** أمازون ويب سيرفيسز (AWS) [1]
- **موقع النشر:** مراكز بيانات يملكها العميل أو يستخدمها عبر مزوّد استضافة مشتركة [4]
- **مسؤولية العميل:** توفير المساحة والطاقة والتبريد في مركز البيانات [5]
- **مسرّعات الذكاء الاصطناعي:** AWS Trainium ‏(Trn3 وTrn4 UltraServers) ووحدات معالجة الرسومات من NVIDIA ‏(P6/P7 UltraServers) (بتاريخ 2026-12-03) [4]
- **خدمات الذكاء الاصطناعي الأساسية:** Amazon Bedrock وAmazon SageMaker AI [4]
- **شركاء النماذج المتاحة للتشغيل المحلي:** أنثروبيك (كلود) وOpenAI، ويختلف التوافر حسب الموقع الجغرافي (بتاريخ 2026-12-03) [2]
- **الشبكات:** Elastic Fabric Adapter (EFA) وNVLink ونقطة حضور خاصة لخدمة AWS Direct Connect [4]
- **خدمات التخزين:** Amazon S3 Express One Zone وAmazon EBS وAmazon FSx for Lustre [4]
- **الوصول إلى وحدة التحكم:** وحدة التحكم القياسية لإدارة AWS وواجهات برمجة التطبيقات في المنطقة التي يتبع لها النشر [4]

## نظرة عامة على AWS AI Factories وبنية مواردها

أطلقت أمازون ويب سيرفيسز خدمة AWS AI Factories في 2 ديسمبر 2025 لتوفير بنية تحتية مخصصة للذكاء الاصطناعي داخل منشآت الشركات والجهات العاملة في قطاعات خاضعة للتنظيم ومؤسسات القطاع العام التي تخضع لمتطلبات صارمة بشأن مكان تخزين البيانات ومعالجتها وسيادة البيانات.[1][3] يوفر العملاء المساحة الفعلية والطاقة والتبريد في مراكز بيانات يملكونها أو يستأجرون فيها مساحة من مزوّد استضافة مشتركة، بينما تتولى AWS نشر منظومة الأجهزة والبرمجيات كاملة وإدارتها بموجب اتفاقيات مستوى الخدمة (SLAs) الخاصة بكل خدمة.[4][5][6]

تستخدم كل منشأة من AWS AI Factories بنية الحوسبة والشبكات والتخزين نفسها التي صممتها AWS وتستخدمها في مناطقها العامة. وتظهر المنشأة، إلى جانب مناطق التوافر، في حسابات AWS المصرّح لها لدى العميل عبر وحدة التحكم القياسية لإدارة AWS وواجهات برمجة التطبيقات في المنطقة التي يتبع لها النشر.[4] وتضم مسرّعات الذكاء الاصطناعي المدعومة، وفقًا للأسئلة الشائعة لدى AWS، مسرّعات [AWS Trainium](https://mimirwiki.com/ar/wiki/aws-trainium) ‏(`Trn3 UltraServers` و`Trn4 UltraServers`) ووحدات معالجة الرسومات من [NVIDIA](https://mimirwiki.com/ar/wiki/nvidia) ‏(`P6-B300` و`P7-Rubin` و`P6e-GB200 UltraServers` و`P6e-GB300 UltraServers` و`P7-VeraRubin UltraServers`)، إلى جانب عائلات Amazon EC2 للأغراض العامة (`M`) والحوسبة (`C`) والذاكرة (`R`) والتخزين (`I`).[4]

تعتمد الشبكات على نسيج شبكي غير حاجب بسعة من رتبة البيتابت يستخدم Elastic Fabric Adapter (EFA)، وعلى NVLink، ونقطة حضور خاصة (PoP) لخدمة AWS Direct Connect داخل المنشأة للاتصال المحلي، ووصلات من شبكة AWS العالمية إلى المنطقة التي يتبع لها النشر.[3][4] ويشمل التخزين حاويات الدليل في Amazon S3 Express One Zone، وخدمة Amazon FSx for Lustre، وخدمة Amazon EBS بفئاتها (`gp3` و`gp2` و`io1` و`io2` و`st1` و`sc1`).[4] ويمكن للعملاء تشغيل Amazon Bedrock وAmazon SageMaker AI وAmazon ECS وAmazon EKS وAWS Batch وNVIDIA AI Enterprise وNVIDIA Run:ai ضمن عمليات نشر مخصصة لعميل واحد لديه عدة حسابات أو ضمن بيئات مشتركة تضم عدة مستأجرين موثوقًا بهم.[4]

## توسيع نطاق النماذج المتاحة للتشغيل المحلي في AWS AI Factories في ديسمبر 2026

في 2 ديسمبر 2026، أعلنت AWS خلال مؤتمر AWS re:Invent أن AWS AI Factories تتيح تشغيل نماذج [كلود](https://mimirwiki.com/ar/wiki/claude) من [أنثروبيك](https://mimirwiki.com/ar/wiki/anthropic) ونماذج [OpenAI](https://mimirwiki.com/ar/wiki/openai) محليًا عبر Amazon Bedrock.[2][8] وفي هذا النمط من النشر، يجري الاستدلال بالكامل على المسرّعات الموجودة داخل مركز بيانات العميل، باستخدام واجهات Amazon Bedrock البرمجية نفسها المتاحة في مناطق AWS، وتظل المطالبات والاستجابات المولّدة داخل النطاق الأمني للعميل.[2][5][6]

وفقًا لإعلانات أمازون وأنثروبيك، تشمل عائلات نماذج كلود المدعومة في AWS AI Factories كلًا من [Claude Opus](https://mimirwiki.com/ar/wiki/claude-opus-5-5) وClaude Sonnet وClaude Haiku و[Claude Fable](https://mimirwiki.com/ar/wiki/claude-fable-5-2). ويختلف توافر Claude Fable والنماذج عمومًا تبعًا للموقع الجغرافي والأقاليم المعتمدة.[2][5][6] ويمكن للمؤسسات أيضًا ربط أدوات أنثروبيك للمستخدمين، ومنها Claude Code وClaude Cowork وواجهة المحادثة مع كلود، بنقاط اتصال Amazon Bedrock التي تعمل داخل منشآتها من AWS AI Factories.[6]

ذكرت AWS وأنثروبيك أن AWS ومزوّدي النماذج من الجهات الخارجية لا يصلون إلى محتوى العملاء ولا يستخدمون بياناتهم لتدريب النماذج.[4][6] ويعزّز AWS Nitro v7 العزل الأمني بمنع وصول المشغّلين (Zero Operator Access) إلى مسرّعات AWS Trainium ووحدات معالجة الرسومات من NVIDIA، كما تمنع Amazon Bedrock وصول المشغّلين أثناء الاستدلال.[6][8] وأوضحت أنثروبيك أن العملاء وAWS يتفقون على متطلبات جنسية المشغّلين وتصاريحهم الأمنية، وأن ضوابط الحماية المؤسسية للنماذج المتقدمة (Enterprise Frontier Safeguards) من أنثروبيك، المتاحة في إصدار تجريبي عام، متاحة لعمليات النشر هذه.[5] وذكرت أمازون وأنثروبيك مؤسسات منها Akbank في تركيا وForlex وPetrobras في البرازيل ضمن الجهات التي تقيّم نشر AWS AI Factories أو تخطط له. وتذكر صفحة المنتج لدى AWS أيضًا شركة HUMAIN.[3][5][6]

## مقارنة AWS AI Factories بخدمة Claude Managed Agents for Amazon Bedrock

بالتزامن مع إعلان AWS AI Factories في 2 ديسمبر 2026 بشأن التشغيل المحلي، قدّمت AWS وأنثروبيك **Claude Managed Agents for Amazon Bedrock**، وهي خدمة مستقلة في مرحلة المعاينة العامة تختلف في بيئة النشر ونطاق الاستخدام.[6][7] نشرت AWS إعلان المعاينة في 1 ديسمبر 2026، فيما عرضت أمازون وأنثروبيك الإصدارين معًا في 2 ديسمبر 2026.[5][6][7]

| جانب المقارنة | AWS AI Factories (كلود عبر Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| الوظيفة الأساسية | أجهزة وخدمات مخصصة للذكاء الاصطناعي تديرها AWS داخل مركز بيانات العميل | إطار مُدار لتشغيل الوكلاء تضبطه أنثروبيك وتشغّله AWS |
| بيئة التشغيل | تشغيل محلي في مركز بيانات يملكه العميل أو يستخدمه عبر مزوّد استضافة مشتركة | مناطق AWS العامة (14 منطقة عند بدء المعاينة) |
| مرحلة الإتاحة حتى 2026-12-03 | متاحة في المناطق الجغرافية المعتمدة بعد تقييم حالة العميل | معاينة عامة |
| هيكل التسعير | شروط تجارية مخصصة للبنية التحتية والنماذج | لا رسوم إضافية على الوكلاء المُدارين، وتُحتسب تكلفة استخدام نماذج كلود وموارد AWS |
| الحوكمة والعزل | منع وصول المشغّلين عبر AWS Nitro v7، وبقاء المطالبات والمخرجات داخل منشأة العميل | ذاكرة الوكلاء وجلساتهم في Bedrock، والأدوات والشيفرة في حساب AWS الخاص بالعميل، مع IAM وCloudTrail وCloudWatch |

في Claude Managed Agents for Amazon Bedrock، يحدد المطوّرون وكلاء مستقلين قادرين على العمل لفترات طويلة والتخطيط وكتابة الشيفرة وتنفيذها واستدعاء الأدوات والاحتفاظ بذاكرة الجلسة عبر المهام. وتُشفّر البيانات عند تخزينها ولا تُشارك مع أنثروبيك.[6][7] تنشر AWS AI Factories أجهزة الحوسبة داخل منشآت العملاء، بينما تعمل Claude Managed Agents في 14 منطقة من مناطق AWS موزعة بين أمريكا الشمالية وأمريكا الجنوبية وأوروبا وآسيا والمحيط الهادئ.[7]

## مدة نشر AWS AI Factories وتسعيرها ونطاق إتاحتها

يبدأ نشر منشأة من AWS AI Factories بالتنسيق مع فريق الحساب لدى AWS لتحديد نطاق المتطلبات وتقييم جاهزية الموقع وتهيئة مركز البيانات وتحديد مواصفات الأجهزة.[4] وتقدّر AWS أن النشر يستغرق نحو 3 إلى 6 أشهر بعد تجهيز مركز بيانات العميل وتسليمه إليها، بحسب تعقيد التجهيزات وتوافر المكونات.[4] ويمكن للعملاء توسيع السعة بمرور الوقت، واعتماد أجيال أحدث من مسرّعات EC2، وحجز السعة الحوسبية عبر Amazon EC2 Capacity Reservations.[4]

لا تنشر AWS قائمة أسعار عامة موحّدة لخدمة AWS AI Factories. وتوضح أن السعر يُحدّد لكل عملية نشر بعد تقييم أولي مشترك، مع مراعاة الموقع والحجم والمسرّعات والخدمات المختارة والبنية التحتية القائمة في المنشأة.[4] ويُحدّد أيضًا سعر تشغيل نماذج كلود وOpenAI داخل AWS AI Factories لكل عميل بحسب النماذج المختارة والاستخدام، عبر فرق الحسابات لدى أنثروبيك أو OpenAI أو AWS.[4] وحتى 3 ديسمبر 2026، لم تُنشر القائمة الكاملة للبلدان والمناطق الجغرافية المعتمدة، ولا الإصدارات المحددة من نماذج OpenAI التي يمكن تشغيلها محليًا، ولا شروط العقود الخاصة بكل عميل، ولا التوليفات الممكنة لمكونات الأجهزة.[2][4][5]

## الأسئلة الشائعة

### أين يجري الاستدلال عند استخدام كلود على AWS AI Factories؟

يجري الاستدلال بالكامل على مسرّعات مخصصة تديرها AWS داخل مركز بيانات يملكه العميل أو يستخدمه عبر مزوّد استضافة مشتركة. وتظل بيانات العميل، بما فيها المطالبات والاستجابات المولّدة، داخل حدوده المادية والأمنية. [2][5][6]

### ما الفرق بين AWS AI Factories وخدمة Claude Managed Agents for Amazon Bedrock؟

تنشر AWS AI Factories بنية تحتية مادية مخصصة للذكاء الاصطناعي وخدمة Amazon Bedrock داخل مركز بيانات العميل. أما Claude Managed Agents for Amazon Bedrock فهي خدمة سحابية مستقلة في مرحلة المعاينة العامة، تعمل في 14 منطقة من مناطق AWS لتشغيل وكلاء كلود المستقلين لفترات طويلة. [6][7]

### هل يمكن لمشغّلي AWS أو مزوّدي النماذج الوصول إلى بيانات العملاء في AWS AI Factories؟

تذكر AWS وأنثروبيك أن AWS Nitro v7 وAmazon Bedrock يطبّقان آلية منع وصول المشغّلين (Zero Operator Access) على مسرّعات AWS Trainium ووحدات معالجة الرسومات من NVIDIA، ولذلك لا يصل مشغّلو AWS ولا مزوّدو النماذج إلى محتوى العملاء ولا يستخدمونه لتدريب النماذج. [2][4][6]

### كم يستغرق نشر منشأة من AWS AI Factories وكيف تُحدّد تكلفتها؟

تقدّر AWS أن النشر يستغرق نحو 3 إلى 6 أشهر بعد تجهيز مركز بيانات العميل وتسليمه إليها. ويُقدّم عرض سعر مخصص للبنية التحتية ولتشغيل نماذج كلود أو OpenAI محليًا بعد تقييم مشترك. [4]

### ما مسرّعات الذكاء الاصطناعي التي تدعمها AWS AI Factories؟

وفقًا للأسئلة الشائعة الخاصة بخدمة AWS AI Factories حتى ديسمبر 2026، تشمل الخيارات المدعومة مسرّعات AWS Trainium ‏(Trn3 وTrn4 UltraServers) ووحدات معالجة الرسومات من NVIDIA ‏(P6-B300 وP7-Rubin وP6e-GB200 وP6e-GB300 وP7-VeraRubin UltraServers). ويمكن الجمع بين عدة أنواع من المسرّعات في عملية نشر واحدة. [4]

## جمل قابلة للاقتباس

- طرحت أمازون ويب سيرفيسز خدمة AWS AI Factories لأول مرة في 2 ديسمبر 2025 لنشر بنية تحتية مخصصة للذكاء الاصطناعي تديرها AWS داخل مراكز بيانات العملاء. [1]
- في 2 ديسمبر 2026، أعلنت AWS إتاحة تشغيل نماذج كلود من أنثروبيك ونماذج OpenAI محليًا عبر Amazon Bedrock داخل AWS AI Factories، مع اختلاف توافر النماذج باختلاف الموقع الجغرافي. [2]
- في AWS AI Factories، يوفر العملاء المساحة والطاقة والتبريد في مراكز البيانات، بينما تنشر AWS البنية التحتية وتشغّلها وفق معايير الأمن في مناطق AWS واتفاقيات مستوى الخدمة الخاصة بكل خدمة. [4][5][6]
- يمنع AWS Nitro v7 وصول المشغّلين إلى مسرّعات AWS Trainium ووحدات معالجة الرسومات من NVIDIA في AWS AI Factories، ولا تستخدم AWS ولا مزوّدو النماذج بيانات العملاء لتدريب النماذج. [4][6]
- تقدّر AWS أن نشر AWS AI Factories يستغرق نحو 3 إلى 6 أشهر بعد تجهيز مركز البيانات وتسليمه، ويُحدّد السعر لكل عميل بعد تقييم مشترك. [4]
- Claude Managed Agents for Amazon Bedrock خدمة سحابية مستقلة أُعلن عنها في 1 ديسمبر 2026، وهي متاحة في مرحلة المعاينة العامة في 14 منطقة من مناطق AWS من دون رسوم إضافية تتجاوز تكلفة استخدام النماذج وموارد AWS. [7]

## الجدول الزمني

- 2025-12-02: تطلق AWS خدمة AWS AI Factories لتوفير بنية تحتية مخصصة للذكاء الاصطناعي تديرها داخل مراكز بيانات العملاء. [1]
- 2026-12-01: تعلن AWS إتاحة Claude Managed Agents for Amazon Bedrock في مرحلة المعاينة العامة في 14 منطقة من مناطق AWS. [7]
- 2026-12-02: تعلن AWS وأمازون وأنثروبيك إتاحة تشغيل نماذج كلود من أنثروبيك ونماذج OpenAI محليًا عبر Amazon Bedrock داخل AWS AI Factories. [2][5][6]

## المصادر

1. Introducing AWS AI Factories - AWS. Amazon Web Services. نُشر 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (تم التحقق 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. نُشر 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (تم التحقق 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (تم التحقق 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (تم التحقق 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. نُشر 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (تم التحقق 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. نُشر 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (تم التحقق 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. نُشر 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (تم التحقق 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. نُشر 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (تم التحقق 2026-12-03; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "AWS AI Factories." الإصدار 4323b582, 2026-12-03. https://mimirwiki.com/ar/wiki/aws-ai-factories

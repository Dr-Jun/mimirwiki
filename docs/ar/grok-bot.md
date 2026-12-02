---
title: "Grok Bot"
subtitle: "منتج وكيل ذكاء اصطناعي لبيئة العمل يشغّل الإجراءات والمهارات عبر Slack وMicrosoft Teams وتطبيقات الأعمال المتصلة"
canonical_url: https://mimirwiki.com/ar/wiki/grok-bot
language: ar
page_class: entity
revision_sha256: f1ac359adc62aaffa59c5d7589920fcaeb8413ed5e270650506ed58d16aceb24
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/grok-bot.md
  txt: https://mimirwiki.com/ar/wiki/grok-bot.txt
  json: https://mimirwiki.com/ar/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/ar/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
---

# Grok Bot

> في Grok Bot 1.4.0 (الصادر في 30 نوفمبر 2026)، أضافت Grok مشغّلات الأحداث والفلاتر حتى تبدأ الإجراءات فور وصول بريد إلكتروني أو رسالة Slack أو تحديث GitHub أو webhook بدلًا من الفحص وفق جدول زمني ثابت. تبع ذلك الإصدار 1.6.0 في 1 ديسمبر 2026 بتحسينات في الإجراءات والمكالمات الصوتية، بينما أشارت التغطية الإعلامية إلى طرح مشغّلات الأحداث على مراحل بدءًا من 10% من المستخدمين. وتفصّل الوثائق الرسمية مشغّلات التطبيقات المدعومة وتوضح أن رسائل Slack المباشرة لا تطلق مشغّلات فورية بل تعتمد على فحوصات دورية. ولا يزال موعد اكتمال الطرح الكامل والتوافر حسب الخطط غير مؤكدين.

Grok Bot (ويُكتب أيضًا GrokBot) هو منتج وكيل ذكاء اصطناعي لبيئة العمل يتصل بأدوات مثل Slack وMicrosoft Teams وGmail وGitHub لتنفيذ مهام عمل شخصية وجماعية متعددة الخطوات باستخدام حواسيب سحابية ومهارات قابلة لإعادة الاستخدام وإجراءات مؤتمتة.

**يُعرف أيضاً بـ:** GrokBot

## حقائق أساسية

- **نوع المنتج:** وكيل ذكاء اصطناعي لبيئة العمل للأفراد والفرق [1]
- **التحديث الرئيسي:** v1.4.0 (30 نوفمبر 2026) أضاف مشغّلات الأحداث والفلاتر [2]
- **أحدث إصدار مرصود:** v1.6.0 (1 ديسمبر 2026) [2]
- **تطبيقات المشغّلات المدعومة:** Slack وGitHub وTeams وLinear وSentry وPagerDuty وGmail وwebhooks [3]
- **قيد بارز:** رسائل Slack المباشرة تستخدم فحصًا دوريًا لا تشغيلًا فوريًا [3]

## معلومات أساسية

- **اسم المنتج:** Grok Bot (GrokBot) [1]
- **الفئة:** وكيل ذكاء اصطناعي للعمل / أتمتة سير العمل [1]
- **الواجهات:** الدردشة والمكالمات الصوتية والملاحظات الصوتية وSlack وMicrosoft Teams [5]
- **نموذج التنفيذ:** حاسوب سحابي لكل Bot؛ المهارات والإجراءات؛ MCP/API [5]
- **إصدار مشغّلات الأحداث:** v1.4.0 (30 نوفمبر 2026) [2]
- **الإصدار اللاحق:** v1.6.0 (1 ديسمبر 2026) [2]
- **خدمات المشغّلات:** Slack وGitHub وTeams وLinear وSentry وPagerDuty وGmail وبريد Bot وwebhooks [3]
- **حالة الطرح:** طرح مرحلي مُبلّغ عنه (10% مبدئيًا مع توسّع) [7]

## نظرة عامة على Grok Bot وتصميم وكيل بيئة العمل

Grok Bot هو منتج وكيل ذكاء اصطناعي استباقي لبيئة العمل صُمم للعمل جنبًا إلى جنب مع الأفراد والفرق داخل تطبيقات التواصل والإنتاجية اليومية مثل Slack وMicrosoft Teams وGoogle Drive وGoogle Calendar وGmail وNotion. ووفقًا للوثائق الرسمية، يمتلك كل Bot إمكانية الوصول إلى حاسوبه السحابي الخاص لتشغيل مواقع الويب وتطبيقات المؤسسات، ويدعم الأدوات المخصصة عبر MCP أو واجهات برمجة التطبيقات، ويمكنه التعاون مع Bots أخرى في القنوات المشتركة.[1][5]

يتفاعل المستخدمون مع Grok Bot أساسًا عبر الدردشة أو المكالمات الصوتية أو الملاحظات الصوتية، كما يمكنهم دعوة Bot إلى اجتماعات Google Meet أو Zoom أو Teams. وفي دراسة حالة بتاريخ 16 نوفمبر 2026، وصفت الشركة نشر خمسة Team Bots ذات نطاق محدد في SpaceXSI لتولّي مهام محاسبية متكاملة (Provisioning وBilling وBilling Support وCash Applications وCollections)، مع التصعيد إلى البشر فقط عند الحاجة إلى تقدير أو موافقة.[1][6]

## المهارات والإجراءات وسير العمل التوضيحي في Grok Bot

ينظم Grok Bot العمل القابل للتكرار حول عنصرين أساسيين: المهارات (skills) والإجراءات (routines). تحفظ المهارة تعليمات قابلة لإعادة الاستخدام والمدخلات المطلوبة وخطوات التحقق وتنسيقات المخرجات وحدود الموافقة، ويمكن الاحتفاظ بها في مكتبة خاصة مشتركة بين Bots المستخدم أو نشرها لزملاء الفريق بمجرد إضافة وصف.[4]

أما الإجراء فيحوّل طلب دردشة أو سير عمل محفوظًا إلى مهمة مؤتمتة تعمل وفق جدول زمني أو استجابةً لحدث. كما يستطيع المستخدمون تعليم مهام المتصفح عن طريق العرض العملي باستخدام ميزة Teach a task بدلًا من كتابة كل خطوة نصيًا.[1][4]

## مشغّلات الأحداث والحدود التقنية في Grok Bot 1.4.0

وفقًا لسجل التغييرات الرسمي لـ Grok Bot، قدّم الإصدار 1.4.0 (المؤرخ في 30 نوفمبر 2026) مشغّلات إجراءات قائمة على الأحداث وفلاتر شرطية، إلى جانب أذونات شراء للإجراءات مع حدود إنفاق. وبدلًا من الاستيقاظ على فاصل استطلاع ثابت (مثل فحص صندوق الوارد كل 15 دقيقة)، يعمل الإجراء المشغّل بالحدث فقط عند وصول حدث مطابق، مما يقلل زمن الاستجابة ويتجنب استهلاك رصيد الاستخدام في الفحوصات الفارغة.[2][7]

تدرج وثائق مشغّلات الإجراءات الرسمية دعم الأحداث الفورية لـ Slack وGitHub وMicrosoft Teams وLinear وSentry وPagerDuty وGmail وصندوق بريد Bot الخاص وwebhooks، إضافة إلى الفحوصات المجدولة ومراقبة التطبيقات أو صفحات الويب. وتحدد الوثائق قيودًا رئيسية: تعمل المشغّلات على النشاط الجديد فقط، ويجب أن يكون مشغّل Gmail أو مراقبة التطبيق هو المشغّل الوحيد للإجراء، ولا تستطيع مشغّلات Slack التقاط الرسائل المباشرة (DMs)، لذا تواصل Bots فحص رسائل Slack المباشرة على فترات دورية. وأضاف الإصدار 1.6.0 في 1 ديسمبر 2026 معالجة احتياطية عندما يتعذر على مشغّل Gmail قراءة البريد.[2][3]

## الطرح المرحلي لـ Grok Bot والتفاصيل غير المؤكدة

في 1 ديسمبر 2026، أفاد موقع TeslaNorth بأن SpaceX Super Intelligence تطرح مشغّلات الأحداث في Grok Bot 1.4.0 تدريجيًا، مشيرًا إلى شرائح إطلاق ذكرت طرحًا أوليًا بنسبة 10% وتصريحات لإريك زاكارياسون (Eric Zakariasson) تفيد بأن الطرح يتوسع بسرعة وأن المستخدمين يمكنهم مطالبة الـ Bot بتحديث الإجراءات الحالية.[7]

وحتى 2 ديسمبر 2026، لم يتم تأكيد الجدول الزمني الدقيق لاكتمال الإتاحة لـ 100% من الحسابات ولا توزيع الوصول إلى مشغّلات الأحداث عبر باقات الاشتراك رسميًا. وبالمثل، فإن تقارير المجتمع غير الرسمية التي تصف النقل اليدوي للمهام أو المهارات بين Grok Bot ومنصات وكلاء أخرى مثل OpenBot لا تثبت وجود توافق رسمي عبر المنصات أو دعم نقل مؤتمت.[7]

## الأسئلة الشائعة

### ما الذي تغيّر في Grok Bot 1.4.0؟

قدّم Grok Bot 1.4.0 الصادر في 30 نوفمبر 2026 مشغّلات الأحداث والفلاتر بحيث تبدأ الإجراءات فور وقوع حدث في التطبيقات المتصلة بدلًا من العمل وفق جداول فحص ثابتة، إلى جانب أذونات اختيارية لإتمام الشراء ضمن الإجراءات. [2]

### ما الخدمات التي تدعم مشغّلات الأحداث الفورية في Grok Bot؟

تذكر وثائق Grok Bot الرسمية Slack وGitHub وMicrosoft Teams وLinear وSentry وPagerDuty وGmail وصندوق البريد الإلكتروني الخاص بالـ Bot وwebhooks كمشغّلات أحداث، إلى جانب المشغّلات المجدولة ومراقبة التطبيقات أو صفحات الويب. [3]

### هل تطلق رسائل Slack المباشرة إجراءات Grok Bot فورًا؟

لا. تنص الوثائق الرسمية على أن مشغّلات Slack لا يمكنها التقاط الرسائل المباشرة، ولذلك يفحص Grok Bot رسائل Slack المباشرة على فترات دورية بدلًا من ذلك. [3]

### هل أصبحت مشغّلات أحداث Grok Bot متاحة لجميع المستخدمين بعد؟

أفادت التغطية الإعلامية في 1 ديسمبر 2026 بأن مشغّلات الأحداث بدأ طرحها لـ 10% من المستخدمين وكانت قيد التوسع، لكن تاريخ الإتمام الكامل والتوافر حسب كل خطة لا يزالان غير مؤكدين. [7]

## جمل قابلة للاقتباس

- يتصل Grok Bot بأدوات العمل مثل Slack وMicrosoft Teams وGoogle Drive وGmail وNotion، ويوفر لكل Bot حاسوبًا سحابيًا ودعمًا لـ MCP/API. [1][5]
- قدّم Grok Bot 1.4.0 (30 نوفمبر 2026) مشغّلات الأحداث والفلاتر لتعمل الإجراءات عند وصول الأحداث بدلًا من استهلاك الرصيد في الفحوصات المجدولة. [2][7]
- تدرج الوثائق الرسمية Slack وGitHub وTeams وLinear وSentry وPagerDuty وGmail وبريد Bot وwebhooks كمشغّلات، وتوضح أن مشغّلات Slack لا تلتقط الرسائل المباشرة. [3]
- ينظّم Grok Bot التعليمات القابلة لإعادة الاستخدام كمهارات خاصة أو منشورة للفريق، والتنفيذات المؤتمتة كإجراءات. [4]
- وصفت دراسة حالة بتاريخ 16 نوفمبر 2026 خمسة Team Bots في SpaceXSI تتولى Provisioning وBilling وBilling Support وCash Applications وCollections مع نقاط اعتماد بشرية. [6]
- أضاف Grok Bot 1.6.0 (1 ديسمبر 2026) سلوكًا احتياطيًا عندما يعجز مشغّل Gmail عن قراءة البريد، بينما أشارت وسائل الإعلام إلى طرح مشغّلات الأحداث في 1.4.0 بدءًا من 10% من المستخدمين. [2][7]

## الجدول الزمني

- 2026-11-16: تنشر Grok دراسة حالة محاسبية تفصّل تشغيل خمسة Team Bots لمهام محاسبية متكاملة مع خطوات موافقة بشرية في SpaceXSI. [6]
- 2026-11-30: إطلاق Grok Bot 1.4.0 مع مشغّلات إجراءات قائمة على الأحداث وفلاتر شرطية وأذونات شراء للإجراءات. [2]
- 2026-12-01: صدور Grok Bot 1.6.0 بمعالجة احتياطية لمشغّل Gmail وإصلاحات للمكالمات الصوتية بالتزامن مع تقارير إعلامية عن توسّع الطرح المرحلي لمشغّلات الأحداث. [2][7]

## المصادر

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (تم التحقق 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. نُشر 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (تم التحقق 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (تم التحقق 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (تم التحقق 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (تم التحقق 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. نُشر 2026-11-16. https://grok.com/news/grok-bot-accounting (تم التحقق 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. نُشر 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (تم التحقق 2026-12-02; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Grok Bot." الإصدار f1ac359a, 2026-12-02. https://mimirwiki.com/ar/wiki/grok-bot

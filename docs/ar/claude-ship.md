---
title: "Claude Ship"
subtitle: "مجموعة وكلاء من أنثروبيك لمراجعة طلبات السحب في GitHub وإصلاحها والموافقة عليها"
canonical_url: https://mimirwiki.com/ar/wiki/claude-ship
language: ar
page_class: entity
revision_sha256: 35a3ce17979e5baebe0a5b2635c5b0fd4e84559be34af5529ace8406ef17d528
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ar/wiki/claude-ship.md
  txt: https://mimirwiki.com/ar/wiki/claude-ship.txt
  json: https://mimirwiki.com/ar/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/ar/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  de: https://mimirwiki.com/de/wiki/claude-ship
  fr: https://mimirwiki.com/fr/wiki/claude-ship
  pt: https://mimirwiki.com/pt/wiki/claude-ship
  ru: https://mimirwiki.com/ru/wiki/claude-ship
  it: https://mimirwiki.com/it/wiki/claude-ship
  hi: https://mimirwiki.com/hi/wiki/claude-ship
---

# Claude Ship

> Claude Ship مجموعة أنثروبيك المكونة من ثلاثة وكلاء لطلبات السحب في GitHub، وهي متاحة لخطتي Claude Team وEnterprise: Code Review (متاح عموماً)، وPR Steward (نسخة تجريبية عامة)، وClaude Approvals (نسخة تجريبية عامة). أُعلن عنها في 2026-11-23، وتؤتمت نتائج مراجعة الكود، وcommits الإصلاح، وفحوصات الموافقة القائمة على السياسات، بينما يبقى فرض الدمج من مسؤولية إعدادات المستودع وقواعد GitHub.

Claude Ship مجموعة من وكلاء الذكاء الاصطناعي طورتها شركة أنثروبيك لمراجعة طلبات السحب (pull requests) في GitHub، ودفع الإصلاحات إليها، وتقييم سياسات الموافقة عليها. أُعلن عن Claude Ship في 2026-11-23، ويضم ثلاثة وكلاء: Code Review (متاح عموماً منذ 2026-10-15)، وPR Steward (نسخة تجريبية عامة)، وClaude Approvals (نسخة تجريبية عامة). وهو متاح لخطتي Claude Team وEnterprise، ويعمل بالتوازي مع إعدادات المستودع وضوابط حماية الفروع (branch protection) أو القواعد (rulesets) في GitHub.

**يُعرف أيضاً بـ:** وكلاء Claude Ship, /ship

## حقائق أساسية

- **المطور:** أنثروبيك [1]
- **تاريخ الإعلان:** 2026-11-23 [1]
- **حالة المكونات:** Code Review: متاح عموماً؛ PR Steward وClaude Approvals: نسخة تجريبية عامة (بتاريخ 2026-11-24) [1]
- **الخطط المؤهلة:** خطتا Claude Team وEnterprise على GitHub (بتاريخ 2026-11-24) [4]

## معلومات أساسية

- **المطور:** أنثروبيك [1]
- **تاريخ الإعلان:** 2026-11-23 [1]
- **المكونات:** Code Review وPR Steward وClaude Approvals [4]
- **حالة Code Review:** متاح عموماً (منذ 2026-10-15؛ معاينة بحثية في 2026-03-09) (بتاريخ 2026-11-24) [3]
- **حالة PR Steward:** نسخة تجريبية عامة (بتاريخ 2026-11-24) [5]
- **حالة Claude Approvals:** نسخة تجريبية عامة (بتاريخ 2026-11-24) [6]
- **المنصة:** GitHub (github.com؛ يُدعم GitHub Enterprise Server لكل من Code Review وPR Steward) (بتاريخ 2026-11-24) [5]
- **الخطط:** Claude Team وEnterprise (بتاريخ 2026-11-24) [4]
- **نموذج الفوترة:** فوترة قائمة على الرموز (tokens)؛ لا توجد رسوم أساسية لـ Claude Approvals، لكن مصنِّفات السياسات (policy classifiers) وعمليات Code Review المُفعَّلة تُحتسب بالرموز (بتاريخ 2026-11-24) [1]
- **نقطة الدخول عبر سطر الأوامر:** أمر /ship في Claude Code [4]

## نظرة عامة على Claude Ship وتاريخ الإصدارات

Claude Ship مجموعة وكلاء من [أنثروبيك](https://mimirwiki.com/ar/wiki/anthropic) مصممة لنقل طلبات السحب في GitHub عبر المراجعة والإصلاحات وفحوصات الموافقة القائمة على السياسات.[1][4] أعلنت أنثروبيك عن Claude Ship في 2026-11-23، بدمج منتجها Code Review الحالي مع وكيلين جديدين في النسخة التجريبية العامة هما PR Steward وClaude Approvals.[1] وغطّت المؤسستان التقنيتان المستقلتان TechCrunch وThe Verge الإطلاق في اليوم نفسه.[11][12]

سبق Code Review الإطلاق الأوسع لـ Claude Ship، إذ قدّمته أنثروبيك في معاينة بحثية لمؤسسات Team وEnterprise في 2026-03-09، وأعلنت إتاحته العامة في 2026-10-15.[2][3] واعتباراً من 2026-11-24، أصبح Code Review متاحاً عموماً، بينما يبقى PR Steward وClaude Approvals في النسخة التجريبية العامة دون موعد معلن للإتاحة العامة.[1][5][6] ويمكن للمطورين أيضاً تشغيل `/ship` في Claude Code على طلبات سحب فردية لدفع التغييرات، وفتح طلب سحب، وتشغيل مراجعة، ومعالجة الملاحظات والفحوصات الفاشلة.[1][4]

## وكلاء Claude Ship وسير عمل طلبات السحب

يوزّع Claude Ship معالجة طلبات السحب على ثلاثة وكلاء يمكن تشغيلها تلقائياً في المستودعات المهيأة.[1][4]

- **Code Review** يفحص طلب السحب مقارنةً بقاعدة الكود المحيطة، عبر عدة وكلاء يعملون بالتوازي، ويتحقق من النتائج لتصفية الإيجابيات الكاذبة، ويرتب المشكلات حسب الخطورة، وينشر تعليقاً عاماً وتعليقات مضمّنة على الأسطر المتأثرة.[2][4] ويمكن للمسؤولين اختيار مستويات مراجعة `Quick` (سريعة) أو `Standard` (قياسية، وهي الافتراضية) أو `Deep` (معمقة) لكل مستودع.[3] وذكرت أنثروبيك عند الإتاحة العامة أن معظم المراجعات تنتهي خلال 6 إلى 10 دقائق، مقارنةً بنحو 20 دقيقة خلال المعاينة البحثية.[2][3] وأفادت أنثروبيك، في فريق Claude Code، بأن عدد طلبات السحب المدمجة تضاعف أكثر من مرتين من يونيو إلى سبتمبر 2026، بينما انخفضت نسبة التراجعات عنها بأكثر من 40%.[1]
- **PR Steward** يراقب طلبات السحب المفتوحة في جلسة سحابية، ويدفع commits لمعالجة فحوصات CI الفاشلة الناتجة عن الكود المعدّل، وتعارضات الدمج، وملاحظات المراجعة من الأشخاص أو من أدوات المراجعة مثل Code Review، وفحص Claude Approvals.[1][5] وبعد كل دفع، ينشر PR Steward تعليقاً يصف ما غيّره وكيفية التراجع عنه.[1] ويمكن للمطورين توجيه PR Steward بكتابة `@claude` مع التعليمات، أو إيقافه بكتابة `@claude stop` أو بإزالة الملصق `claude-pr-steward-watching`.[1][5] وبشكل افتراضي، يتجاهل PR Steward طلبات السحب المسودة، وطلبات السحب القادمة من forks، وطلبات السحب التي يفتحها البوتات، والمؤلفين الذين لا يملكون صلاحية الكتابة.[5] وتنص وثائق المنتج على أن PR Steward مصمم بحيث لا يوافق على طلبات السحب ولا يدمجها.[4][5]
- **Claude Approvals** يقيّم طلبات السحب وفق ملف سياسة في المستودع موجود في `.claude/approvals.yml`، ويضيف فحص حالة باسم `Claude Approvals` يوضح من لا يزال بحاجة إلى موافقة.[6] ويمكن أن تحدد قواعد السياسة أنماط مسارات الملفات، وعدد مقاعد الموافقة البشرية المطلوبة، وما إذا كان Claude يعلّق فقط أو يحق له نشر مراجعة بالموافقة، والشروط المبنية على حقائق طلب السحب أو على مصنِّفات بلغة طبيعية.[1][6] ولا يمكن للشروط قراءة نتائج CI، لذلك يجب أن تبقى فحوصات CI فحوصات مطلوبة منفصلة في GitHub.[6] وتوصي أنثروبيك ببدء السياسات في وضع `observe`، حيث يعرض الفحص ما كانت السياسة ستقرره دون حجب الدمج.[1][6]

## Claude Ship وضوابط الدمج في GitHub

يعتمد Claude Ship على إعدادات المستودع وضوابط الحوكمة في GitHub لتحديد ما يمكن دمجه فعلياً.[4] وتنبّه أنثروبيك في وثائقها إلى أن Claude Ship يستخدم الذكاء الاصطناعي، وقد يغفل عن أخطاء أو ثغرات أمنية أو مشكلات أخرى، وتنصح المؤسسات باستخدام حماية الفروع لاشتراط الموافقات المطلوبة قبل الدمج.[4]

في Claude Approvals، لا يمنع الفحص الدمج إلا إذا أُعدّ كفحص مطلوب في GitHub، وعادةً لا يمنعه أثناء وضع المراقبة (observe).[4][6] وتحذّر الوثائق أيضاً من أن طلب السحب قد يُدمج دون مراجعة بشرية أخرى إذا لم يكن الفحص مطلوباً، أو إذا سمحت قاعدة للمؤلف بشغل المقعد الوحيد (`seats: 1`)، أو إذا ضُبط `seats: 0`، أو إذا احتسب GitHub موافقة Claude المعتمدة ضمن موافقة واحدة مطلوبة، أو إذا سمحت قاعدة لـ Claude بالموافقة دون اشتراط نجاح Code Review أولاً.[6] إضافةً إلى ذلك، يؤدي إضافة ملف السياسة `.claude/approvals.yml` إلى إيقاف المراجعات التلقائية من Code Review على الملفات المشمولة، ما لم تذكر قاعدة صراحةً `claude/code_review`.[6]

أما على جانب GitHub، فيتم فرض الدمج عبر ميزات المنصة مثل قوائم الدمج (merge queues) لطلبات السحب، المتاحة عموماً منذ 2023-07-12، وقواعد المراجِعين المطلوبين في rulesets المستودع، المتاحة عموماً منذ 2026-02-17 وتدعم موافقات الفرق وأنماط المسارات بنفي `!`، والترحيل التلقائي من قواعد حماية الفروع الكلاسيكية إلى rulesets المستودع، الذي صدر في 2026-08-11.[8][9][10]

## توافر Claude Ship وإعداده وفوترته

Claude Ship متاح لخطتي Claude Team وEnterprise لمستودعات GitHub اعتباراً من 2026-11-24.[1][4] يفعّل مالك المؤسسة في Claude كلاً من Code Review وPR Steward من خلال إعدادات المؤسسة > Claude Ship على claude.ai، ويربط حساب GitHub، ويصل تطبيق Claude GitHub App الذي يثبّته مالك مؤسسة GitHub؛ وتعمل المراجعات على البنية التحتية لأنثروبيك دون إضافة ملفات سير عمل إلى المستودعات.[5][7] ويُفعَّل Claude Approvals بعد استيفاء المتطلبات الأساسية وإضافة شخص لديه صلاحية الدمج الملف `.claude/approvals.yml` إلى الفرع الافتراضي، مع أن مالك مؤسسة Claude يمكنه إيقاف Approvals على مستوى المؤسسة.[1][6]

| الوكيل | الحالة (اعتباراً من 2026-11-24) | بيئة GitHub | الاستثناءات المتعلقة بالامتثال |
| --- | --- | --- | --- |
| Code Review | متاح عموماً | github.com وGitHub Enterprise Server | Zero Data Retention، وإعداد HIPAA، وCMEK |
| PR Steward | نسخة تجريبية عامة | github.com وGitHub Enterprise Server (المنفذ 443) | Zero Data Retention، وإعداد HIPAA، وCMEK |
| Claude Approvals | نسخة تجريبية عامة | github.com (بما في ذلك GitHub Enterprise Cloud) | Zero Data Retention، وإعداد HIPAA، وCMEK؛ ولا يمكن تشغيله مع FERPA أو Access Transparency |

تُفوتر استخدامات Code Review وPR Steward بالرموز، ويمكن للمسؤولين ضبط حدود إنفاق شهرية.[1][5] ولا يتقاضى Claude Approvals رسوماً أساسية، لكن تُطبّق رسوم الرموز على تقييمات المصنِّفات وعمليات Code Review التي تُفعّلها السياسة، بما في ذلك في وضع المراقبة (observe).[1][6] وتشغيل `/ship` محلياً في Claude Code يُحتسب ضمن الاستخدام العادي لـ Claude Code.[1] وفي إعلان 2026-11-23، ذكرت أنثروبيك أن مؤسسات Claude Enterprise المؤهلة يمكنها المطالبة بما لا يقل عن 10,000 دولار من رصيد Claude Ship حتى 2027-01-15، وهو صالح لمدة 30 يوماً بعد المطالبة به.[1]

## الأسئلة الشائعة

### ما الوكلاء الثلاثة في Claude Ship؟

يتكون Claude Ship من Code Review (متاح عموماً) وPR Steward (نسخة تجريبية عامة) وClaude Approvals (نسخة تجريبية عامة). ينشر Code Review ملاحظات مرتبة حسب الخطورة، ويدفع PR Steward commits إصلاح للفحوصات الفاشلة والتعارضات وتعليقات المراجعة، ويقيّم Claude Approvals طلبات السحب وفق ملف سياسة في المستودع. [1][4]

### هل يستطيع PR Steward الموافقة على طلب سحب في GitHub أو دمجه؟

لا. تنص وثائق أنثروبيك على أن PR Steward مصمم بحيث لا يوافق على طلبات السحب ولا يدمجها، ويجب على الفرق الاعتماد على حماية الفروع أو rulesets في GitHub لفرض الموافقات المطلوبة قبل الدمج. [4][5]

### كيف يعمل وضع المراقبة (observe) في Claude Approvals؟

في وضع المراقبة، يعمل فحص Claude Approvals على طلبات السحب ويعرض ما كانت السياسة في `.claude/approvals.yml` ستقرره دون فرض حجب للدمج. وتظل فوترة الرموز سارية على تشغيلات المصنِّفات وعمليات Code Review التي تُفعّلها السياسة أثناء وضع المراقبة. [1][6]

### أي المؤسسات لا يمكنها استخدام Claude Ship؟

اعتباراً من 2026-11-24، لا يتاح Claude Ship للمؤسسات التي فعّلت Zero Data Retention، أو طُبّق عليها إعداد HIPAA، أو تستخدم مفاتيح تشفير تديرها العميل (CMEK). إضافةً إلى ذلك، لا يمكن تشغيل Claude Approvals في المؤسسات التي لديها إعدادات FERPA أو Access Transparency. [1][6]

## جمل قابلة للاقتباس

- أعلنت أنثروبيك عن Claude Ship في 2026-11-23 لخطتي Claude Team وEnterprise على GitHub. [1]
- دخل Code Review المعاينة البحثية في 2026-03-09، وبلغ الإتاحة العامة في 2026-10-15. [2][3]
- اعتباراً من 2026-11-24، يبقى PR Steward وClaude Approvals في النسخة التجريبية العامة. [5][6]
- صُمم PR Steward بحيث لا يوافق على طلبات السحب ولا يدمجها. [4][5]
- يقرأ Claude Approvals القواعد من ملف سياسة `.claude/approvals.yml` في المستودع، ولا يمكنه قراءة نتائج CI داخل شروط القواعد. [6]
- تُفوتر استخدامات Claude Ship بالرموز، بما في ذلك تقييمات المصنِّفات والمراجعات التي تُفعّلها السياسات في وضع المراقبة. [1][6]

## الجدول الزمني

- 2026-03-09: تقدم أنثروبيك Code Review لـ Claude Code في معاينة بحثية لمؤسسات Team وEnterprise. [2]
- 2026-10-15: تعلن أنثروبيك الإتاحة العامة لـ Code Review مع مستويات مراجعة المستودع: سريعة وقياسية ومعمقة. [3]
- 2026-11-23: تعلن أنثروبيك عن Claude Ship، الذي يجمع Code Review المتاح عموماً مع PR Steward وClaude Approvals في النسخة التجريبية العامة. [1]

## المصادر

1. Introducing Claude Ship. Anthropic. نُشر 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (تم التحقق 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. نُشر 2026-03-09. https://claude.com/resources/articles/code-review (تم التحقق 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. نُشر 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (تم التحقق 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (تم التحقق 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (تم التحقق 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (تم التحقق 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (تم التحقق 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. نُشر 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (تم التحقق 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. نُشر 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (تم التحقق 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. نُشر 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (تم التحقق 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. نُشر 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (تم التحقق 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. نُشر 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (تم التحقق 2026-11-24; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Claude Ship." الإصدار 35a3ce17, 2026-11-24. https://mimirwiki.com/ar/wiki/claude-ship

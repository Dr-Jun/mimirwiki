---
title: "بيربلكسيتي (Perplexity)"
subtitle: "محرك إجابات مدعوم بالذكاء الاصطناعي ومنصة واجهات برمجة تطبيقات متعددة المزودين للمطورين، تقدم واجهات Agent وOrchestrator وSearch وContext وMonitor وEmbeddings وDecisions"
canonical_url: https://mimirwiki.com/ar/wiki/perplexity
language: ar
page_class: entity
revision_sha256: c92a0f79d8469e5f298d574166434dfed7b0a43e470fdd992721a503668d292f
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/perplexity.md
  txt: https://mimirwiki.com/ar/wiki/perplexity.txt
  json: https://mimirwiki.com/ar/wiki/perplexity.json
  jsonld: https://mimirwiki.com/ar/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  de: https://mimirwiki.com/de/wiki/perplexity
  fr: https://mimirwiki.com/fr/wiki/perplexity
  pt: https://mimirwiki.com/pt/wiki/perplexity
  ru: https://mimirwiki.com/ru/wiki/perplexity
  it: https://mimirwiki.com/it/wiki/perplexity
  hi: https://mimirwiki.com/hi/wiki/perplexity
---

# بيربلكسيتي (Perplexity)

> تشغّل بيربلكسيتي محرك إجابات بالذكاء الاصطناعي مدعومًا بنتائج الويب، ومنصة واجهات برمجة تطبيقات للمطورين تضم سبع خدمات: واجهة Agent API (`POST https://api.perplexity.ai/v1/agent`)، وواجهة Orchestrator API، وواجهة Search API (5.00 دولار لكل 1000 طلب قياسي، أو 1.00 دولار لكل 1000 طلب Fast Search، مع ما يصل إلى 5 استعلامات لكل طلب)، وواجهة Context API، وواجهة Monitor API (1.00 دولار لكل 1000 تشغيل أو عنوان URL تم جلبه)، وواجهة Embeddings API، وواجهة Decisions API. وبعد إنهاء دعم Sonar Chat Completions القديمة في 27 سبتمبر 2026، انتقل المطورون إلى واجهة Agent API المتوافقة مع معيار Open Responses، والتي توفر وصولًا موحدًا إلى نماذج OpenAI وAnthropic وGoogle وxAI وZ.AI وMoonshot AI وNVIDIA وSonar، مع أدوات بحث مدمجة للويب والتمويل والأشخاص، وبيئات تنفيذ برمجي معزولة (sandboxes)، وأدوات MCP.

بيربلكسيتي منصة للبحث في الذكاء الاصطناعي ومحرك إجابات، تجمع بين فهرسة الويب في الوقت الفعلي ونماذج اللغة الكبيرة لتقديم إجابات مدعومة بالاستشهادات، وبحث وكيلي (agentic) مستقل، وواجهات برمجة تطبيقات للمطورين. وبعد إنهاء دعم واجهة Sonar Chat Completions القديمة في 27 سبتمبر 2026، أصبحت منصة المطورين (`docs.perplexity.ai`) قائمة على سبع خدمات معيارية: واجهة Agent API متعددة المزودين، وواجهة Orchestrator API، وواجهة Search API، وواجهة Context API، وواجهة Monitor API، وواجهة Embeddings API، وواجهة Decisions API، إلى جانب واجهة سطر الأوامر `pplx` وخوادم Model Context Protocol (MCP) الرسمية.

**يُعرف أيضاً بـ:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, محرك الإجابات (Answer Engine)

## حقائق أساسية

- **مجموعة واجهات المنصة الأساسية:** Agent API وOrchestrator API وSearch API وContext API وMonitor API وEmbeddings API وDecisions API [7]
- **معلم إيقاف Sonar:** 27 سبتمبر 2026 (انتهى دعم Sonar Chat Completions، وأُعيد توجيه الاستدعاءات المتزامنة إلى Agent API) [5]
- **إمكانات Agent API:** معيار Open Responses، و5 مستويات جهد (من fast إلى xhigh)، وتوجيه متعدد المزودين، وبيئات تنفيذ معزولة، وبحث في التمويل والأشخاص [5]
- **تسعير Search API وMonitor API:** Search API: 5.00 دولار لكل 1000 طلب (1.00 دولار لكل 1000 طلب Fast Search، بحد أقصى 5 استعلامات لكل طلب)؛ Monitor API: 1.00 دولار لكل 1000 تشغيل أو عنوان URL [4]
- **زواحف الويب وقوائم عناوين IP:** PerplexityBot/1.0 (21 بادئة IPv4) وPerplexity-User/1.0 (10 بادئات IPv4)؛ ولا يستخدم أي منهما لتدريب نماذج الأساس [1]

## معلومات أساسية

- **اسم المنصة:** Perplexity (منصة واجهات برمجة تطبيقات Perplexity ومحرك الإجابات) [7]
- **نقطة نهاية Agent الأساسية:** POST https://api.perplexity.ai/v1/agent [6]
- **توافق معيار واجهات البرمجة:** معيار Open Responses (Agent API)؛ وتنسيقات طلبات OpenAI وAnthropic (Orchestrator API) [5]
- **عائلات النماذج المدعومة:** Perplexity Sonar وOpenAI وAnthropic وGoogle وxAI وZ.AI وMoonshot AI وNVIDIA [5]
- **إعدادات الجهد المسبقة لـ Agent:** fast (الافتراضي)، وlow، وmedium، وhigh، وxhigh [5]
- **تسعير Search API:** 5.00 دولار / 1000 طلب (ويب قياسي)؛ 1.00 دولار / 1000 طلب (search_type: "fast") [4]
- **تسعير Monitor API:** 0.001 دولار لكل تشغيل بحث ناجح (1 دولار لكل 1000)؛ 0.001 دولار لكل عنوان URL لصفحة محتسبة تم جلبها (1 دولار لكل 1000) [4]
- **تاريخ إيقاف Sonar القديمة:** 27 سبتمبر 2026 (انتهى دعم Sonar Chat Completions) [5]
- **تكاملات CLI وMCP:** واجهة سطر الأوامر Perplexity (pplx)، وخادم Perplexity API MCP، وخادم Perplexity Computer MCP، وتطبيق Decider لنظام Mac [7]
- **زواحف الويب الرسمية:** PerplexityBot/1.0 (perplexitybot.json) وPerplexity-User/1.0 (perplexity-user.json) [1]

## بنية منصة واجهات برمجة تطبيقات Perplexity ذات الركائز السبع

بحلول أواخر 2026، تطورت Perplexity من نقطة نهاية واحدة للدردشة مدعومة بالبحث إلى منصة معيارية تضم سبع واجهات برمجية للمطورين (`docs.perplexity.ai`)، ويرافقها حزم تطوير رسمية بلغتي Python وTypeScript (`perplexity` و`@perplexity-ai/perplexity_ai`)، وواجهة سطر الأوامر `pplx` (Perplexity CLI)، وخادم Perplexity API MCP، وخادم Perplexity Computer MCP:[5][6][7]

1. **Agent API (`POST https://api.perplexity.ai/v1/agent`)**: واجهة وكيل موحدة متوافقة مع معيار Open Responses ومتعددة المزودين، تنفذ حلقة داخلية من الاستدلال والأدوات، وتعيد مصفوفة `output` مكتوبة النوع تحتوي على عناصر `search_results` منظمة وعناصر `message` مستشهد بها.[5][6] 2. **Orchestrator API**: بوابة توجيه متعددة المزودين تتيح للمطورين استدعاء نماذج Anthropic وOpenAI وGoogle وxAI والنماذج مفتوحة الأوزان باستخدام مفتاح واحد من Perplexity API، بصيغة طلب OpenAI أو Anthropic، وتدعم التوجيه التلقائي للنماذج (`perplexity/auto`)، والتحويل الاحتياطي عند الفشل، والحفاظ على الاستدلال عبر الأدوار، وتخزين الطلبات مؤقتًا (prompt caching).[7] 3. **Search API (`POST /search`)**: واجهة استرجاع خالصة تعيد نتائج ويب مرتبة بصيغة JSON، مع نص الصفحة المستخرج في حقل `snippet` لكل نتيجة، دون استدعاء نموذج لغوي توليدي أو فرض رسوم على الرموز.[4][7] 4. **Context API**: تستخرج Markdown ونص HTML نظيفين، والروابط الصادرة، والمقاطع المرتبطة بالاستعلام، ودرجات الحداثة ومعايير التقييم من عناوين URL معروفة.[7] 5. **Monitor API**: تشغّل مراقبات بحث مجدولة أو مرتبطة بالأحداث، ومراقبات لعناوين URL للصفحات، لتتبع تغيّرات الويب بمرور الوقت.[4][7] 6. **Embeddings API**: تولّد تمثيلات متجهة تشمل Standard Embeddings وContextualized Embeddings وContextualized Embeddings v2.[4][7] 7. **Decisions API**: تنتج تقديرات احتمالية معايرة لأعباء العمل المتعلقة بالتنبؤ واتخاذ القرار (وتُستخدم مع تطبيق Decider لنظام Mac).[4][7]

## الانتقال من Sonar Chat Completions إلى Agent API

أنهت Perplexity رسميًا دعم نقطة نهاية Sonar Chat Completions القديمة (`POST https://api.perplexity.ai/v1/sonar`) في 27 سبتمبر 2026.[5] ولضمان التوافق مع النشرات الإنتاجية القائمة، ما زالت طلبات Sonar المتزامنة والمتدفقة تعمل، إذ يُعاد توجيهها تلقائيًا في الخلفية إلى طلبات Agent API نموذجًا بنموذج، أما طلبات Sonar غير المتزامنة القديمة فلم تعد تُعاد توجيهها أو تُدعم، ويجب ترحيلها إلى الوضع الخلفي (background mode) في Agent API.[5]

على عكس Sonar Chat Completions، التي كانت تقبل مصفوفة `messages` مقتصرة على نماذج Sonar الخاصة بـ Perplexity، وتعيد مصفوفة `choices` غير مكتوبة النوع، تقبل Agent API حمولة `input` وتلتزم بمواصفة Open Responses القابلة للنقل.[5] وباستخدام مفتاح Perplexity API واحد، يمكن للمطورين اختيار نماذج من ثماني عائلات: نماذج Sonar الخاصة بـ Perplexity، وOpenAI (مثل `openai/gpt-5.6-luna`)، وAnthropic، وGoogle، وxAI، وZ.AI، وMoonshot AI، وNVIDIA، مع سلاسل احتياطية قابلة للضبط للنماذج.[4][5]

تتضمن Agent API إعدادات `effort` مُعدّة للبحث (`fast` و`low` و`medium` و`high` و`xhigh`)، وملفات تعريف (Profiles) قابلة لإعادة الاستخدام ومُرقّمة بالإصدارات، تُهيّئ مسبقًا حدود الحلقات وميزانيات الرموز والأدوات المدمجة:[5][7]

- **البحث كشيفرة ومصادر متعددة للتأريض**: بحث ويب مدمج، وجلب عناوين URL، وبحث في التمويل، وبحث عن الأشخاص.[5]
- **بيئة تنفيذ برمجي معزولة**: حاوية معزولة تنفذ الشيفرة المولّدة لحساب نتائج رياضية دقيقة، وتحليل البيانات، وإعادة الملفات المولّدة ضمن طلب API واحد.[5][7]
- **MCP ودوال مخصصة**: دعم أصلي لخوادم Model Context Protocol (MCP) الخارجية إلى جانب أدوات الدوال المخصصة التي يحددها المطور.[5]

## آليات تسعير وفوترة Search وMonitor وAgent API

تعتمد Perplexity نموذج فوترة "الدفع حسب الاستخدام" عبر جميع واجهات البرمجة، دون اشتراك شهري إلزامي.[6] وفي واجهتي Agent API وOrchestrator API، تُحتسب تكاليف الرموز بحسب الأسعار المنشورة لكل نموذج، إلى جانب رسوم منفصلة لكل استدعاء أو لوقت تشغيل الحاوية للأدوات (فعلى سبيل المثال، تُحتسب بيئات التنفيذ البرمجي بحسب كل كتلة مدتها 20 دقيقة من وقت تشغيل الحاوية، إضافةً إلى عمليات بحث الويب في SDK المنفذة داخل البيئة، بينما تُحتسب استدعاءات أدوات مدمجة معينة بسعر 1.00 دولار لكل 1000 استدعاء).[4][6]

أما أعباء الاسترجاع والمراقبة، فتفوتر Perplexity حصريًا وفق وحدة الطلب أو التشغيل، دون أي رسوم على الرموز:[4]

| واجهة الخدمة | الوضع / الوحدة | السعر لكل 1000 وحدة | القواعد الخاصة بكل وحدة |
| --- | --- | --- | --- |
| Search API | بحث الويب القياسي (`POST /search`) | 5.00 دولار / 1000 طلب | 0.005 دولار لكل طلب ناجح؛ يمكن لطلب واحد أن يجمع مصفوفة تضم حتى 5 استعلامات (حتى 20 نتيجة) كوحدة فوترة واحدة |
| Search API | Fast Search (`search_type: "fast"`) | 1.00 دولار / 1000 طلب | 0.001 دولار لكل طلب ناجح (استرجاع بزمن استجابة أقل؛ حتى 5 استعلامات لكل طلب تُحتسب كوحدة فوترة واحدة) |
| Monitor API | تشغيل مراقبة البحث | 1.00 دولار / 1000 تشغيل | 0.001 دولار لكل تشغيل بحث ناجح، بغض النظر عن عدد عمليات البحث أو النتائج داخل التشغيل |
| Monitor API | جلب صفحة المراقبة | 1.00 دولار / 1000 عنوان URL | 0.001 دولار لكل عنوان URL محتسب تم جلبه في تشغيل صفحة ناجح |

في Search API، لا تُفوتر الطلبات غير الصالحة، ولا الطلبات المقيّدة بمعدل الاستخدام (`429`)، ولا الأخطاء من جهة المزود، بينما تُحتسب استجابة HTTP 200 الصالحة كوحدة واحدة حتى إذا لم يطابق الاستعلام أي نتيجة.[4] وفي Monitor API، لا تُحتسب رسوم على التشغيلات الفاشلة أو المتخطاة.[4]

## زواحف Perplexity (PerplexityBot وPerplexity-User) وقواعد جدار تطبيقات الويب (WAF)

تجمع Perplexity معلومات الويب وتتحقق منها عبر وكيلي مستخدم (User Agent) مستقلين، ولا يُستخدم أي منهما لزحف المحتوى لتدريب نماذج الأساس في الذكاء الاصطناعي:[1]

1. **`PerplexityBot`**: زاحف الفهرسة الآلي المستخدم لعرض المواقع وربطها في نتائج بحث Perplexity.[1] وهو يحترم توجيهات `robots.txt` (وتنعكس التغييرات خلال نحو 24 ساعة)، ويرسل سلسلة وكيل المستخدم `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)`، وينشر قائمة عناوين IPv4 الرسمية المسموح بها على `https://www.perplexity.ai/perplexitybot.json`.[1] وحتى تحديث الملف بتاريخ `2026-11-18T16:30:18`، يتضمن `perplexitybot.json` 21 بادئة IPv4 من نوع `/32`، وهي `107.20.236.150/32` و`18.210.92.235/32` و`18.97.1.228/32` و`18.97.9.96/32` حتى `18.97.9.103/32` و`3.222.232.239/32` و`3.224.62.45/32` و`3.41.218.160/32` حتى `3.41.218.167/32`.[2] 2. **`Perplexity-User`**: جالب الصفحات الحي الذي يُفعَّل عندما يسأل المستخدم Perplexity سؤالًا يتطلب زيارة صفحة ويب محددة للإجابة عنها والاستشهاد بها.[1] ولأن عمليات الجلب تبدأ مباشرةً بطلب من المستخدم، فإن `Perplexity-User` يتجاهل عادةً قواعد `robots.txt`، ويعرّف نفسه بالسلسلة `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)`، وينشر قائمة عناوين IPv4 المسموح بها على `https://www.perplexity.ai/perplexity-user.json` (التي تضم، حتى تاريخ `2026-10-28T16:48:51`، 10 بادئات IPv4 من نوع `/32` هي: `18.97.43.80/32` حتى `18.97.43.87/32`، و`34.193.163.52/32`، و`44.208.221.197/32`).[1][3]

ولمشغّلي المواقع الذين يستخدمون جدران حماية تطبيقات الويب (WAF) مثل Cloudflare WAF أو AWS WAF، توصي Perplexity بالجمع بين مطابقة جزء من `http.user_agent` والتحقق من عنوان IP المصدر مقابل نقاط JSON المباشرة (`perplexitybot.json` و`perplexity-user.json`) في قاعدة `Skip` أو `Allow` ذات أولوية عالية، مع ملاحظة أن ميزة Bot Fight Mode المجانية في Cloudflare لا يمكن تجاوزها بقواعد WAF المخصصة، وقد تظل تفرض التحدي على روبوتات Perplexity إذا تُركت مفعّلة.[1]

## الأسئلة الشائعة

### ما الذي حدث لواجهة Sonar Chat Completions التابعة لـ Perplexity؟

انتهى دعم Sonar Chat Completions في 27 سبتمبر 2026، وحلّت محلها واجهة Perplexity Agent API (POST https://api.perplexity.ai/v1/agent). ما زالت طلبات Sonar المتزامنة والمتدفقة الحالية تعمل، لأن Perplexity تعيد توجيهها تلقائيًا في الخلفية إلى استدعاءات Agent API، لكن طلبات Sonar غير المتزامنة لم تعد مدعومة، ويجب ترحيلها إلى الوضع الخلفي في Agent API. [5]

### كيف تُسعَّر Search API من Perplexity وكيف تُفوتر؟

تُعيد Search API نتائج ويب مرتبة مع مقتطفات نصية مستخرجة بصيغة JSON، دون استدعاء نموذج لغوي أو فرض رسوم على الرموز. يكلّف البحث القياسي 5.00 دولار لكل 1000 طلب ناجح من `POST /search` (أي 0.005 دولار لكل طلب)، ويكلّف Fast Search (`search_type: "fast"`) 1.00 دولار لكل 1000 طلب ناجح (أي 0.001 دولار لكل طلب). ويمكن لاستدعاء `POST /search` واحد أن يتضمن مصفوفة من خمسة استعلامات على الأكثر، ويُحتسب مع ذلك كوحدة فوترة واحدة. ولا تُفوتر الطلبات غير الصالحة أو المقيّدة بالمعدل أو الفاشلة. [4]

### ما الفرق بين Agent API وOrchestrator API في Perplexity؟

تتبع Agent API مواصفة Open Responses، وتشغّل حلقة وكيلية كاملة متعددة الخطوات مع أدوات مدمجة (بحث الويب، وبحث التمويل، وبحث الأشخاص، وجلب عناوين URL، وبيئات تنفيذ برمجي للشيفرة مدة كل منها 20 دقيقة، وخوادم MCP) ومستويات جهد مضبوطة مسبقًا (fast وlow وmedium وhigh وxhigh)، وتعيد إجابة مدعومة بالاستشهادات ونتائج بحث منظمة حسب النوع. أما Orchestrator API فهي بوابة نماذج متعددة المزودين تتيح للمطورين استدعاء نماذج Anthropic وOpenAI وGoogle وxAI والنماذج مفتوحة الأوزان بصيغ طلبات OpenAI أو Anthropic القياسية، مع التوجيه عبر perplexity/auto والتحويل الاحتياطي عند الفشل وتخزين الطلبات مؤقتًا. [7]

### ما الفرق بين PerplexityBot وPerplexity-User في robots.txt؟

PerplexityBot/1.0 هو زاحف البحث الآلي لدى Perplexity، ويفهرس المواقع حتى تظهر في نتائج بحث Perplexity؛ ويلتزم بقواعد robots.txt (ويُحدَّث خلال 24 ساعة) ويستخدم عناوين IP المنشورة على perplexity.ai/perplexitybot.json. أما Perplexity-User/1.0 فيجلب صفحات محددة عند الطلب حين يطرح مستخدم حي سؤالًا على Perplexity؛ ولأنه يتصرف بناءً على طلب مباشر من المستخدم، فهو يتجاهل قواعد robots.txt عادةً، ويستخدم عناوين IP المنشورة على perplexity.ai/perplexity-user.json. ولا يجمع أي من الزاحفين بيانات لتدريب نماذج الأساس في الذكاء الاصطناعي. [1]

## جمل قابلة للاقتباس

- أنهت Perplexity دعم Sonar Chat Completions القديمة في 27 سبتمبر 2026، فأعادت توجيه استدعاءات Sonar المتزامنة والمتدفقة تلقائيًا إلى طلبات Agent API، وأوقفت طلبات Sonar غير المتزامنة لصالح الوضع الخلفي. [5]
- تتكون منصة واجهات برمجة تطبيقات Perplexity من سبع واجهات أساسية هي: Agent API وOrchestrator API وSearch API وContext API وMonitor API وEmbeddings API وDecisions API، إلى جانب واجهة سطر الأوامر pplx وخوادم MCP. [4][7]
- تتبع Agent API (POST https://api.perplexity.ai/v1/agent) مواصفة Open Responses، وتوفر خمسة مستويات جهد (fast وlow وmedium وhigh وxhigh)، وتوجّه الطلبات عبر نماذج Sonar وOpenAI وAnthropic وGoogle وxAI وZ.AI وMoonshot AI وNVIDIA، مع بحث مدمج للويب والتمويل والأشخاص، وبيئات تنفيذ برمجي معزولة، وتكامل MCP. [5][6]
- تفرض Search API رسومًا قدرها 5.00 دولار لكل 1000 طلب قياسي ناجح، أو 1.00 دولار لكل 1000 طلب Fast Search، دون رسوم على الرموز، وتحتسب الطلبات التي تحتوي على مصفوفة من خمسة استعلامات على الأكثر كوحدة فوترة واحدة. [4]
- تشغّل Perplexity وكيلين للويب: PerplexityBot/1.0 (21 بادئة IPv4 منشورة من نوع /32 حتى 18 نوفمبر 2026) لفهرسة البحث، وPerplexity-User/1.0 (10 بادئات IPv4 منشورة من نوع /32 حتى 28 أكتوبر 2026) لعمليات الجلب التي يبدأها المستخدم، وتذكر أن أيًا منهما لا يزحف المحتوى لتدريب نماذج الأساس في الذكاء الاصطناعي. [1][2][3]

## الجدول الزمني

- 2026-09-27: تنهي Perplexity دعمها الرسمي لواجهة Sonar Chat Completions القديمة، وتنقل المطورين إلى Agent API القائمة على Open Responses. [5]
- 2026-10-28: تحدّث Perplexity ملف قائمة عناوين IP المسموح بها لـ Perplexity-User (perplexity-user.json) بعشر بادئات من نوع /32. [3]
- 2026-11-18: تحدّث Perplexity ملف قائمة عناوين IP المسموح بها لـ PerplexityBot (perplexitybot.json) بواحد وعشرين بادئة من نوع /32. [2]

## المصادر

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (تم التحقق 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. نُشر 2026-11-18. https://www.perplexity.ai/perplexitybot.json (تم التحقق 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. نُشر 2026-10-28. https://www.perplexity.ai/perplexity-user.json (تم التحقق 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (تم التحقق 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (تم التحقق 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (تم التحقق 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (تم التحقق 2026-11-23; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "بيربلكسيتي (Perplexity)." الإصدار c92a0f79, 2026-11-23. https://mimirwiki.com/ar/wiki/perplexity

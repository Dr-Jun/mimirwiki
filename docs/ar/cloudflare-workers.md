---
title: "Cloudflare Workers"
subtitle: "منصة حوسبة بلا خوادم من Cloudflare تُشغّل JavaScript وTypeScript وPython وRust وWebAssembly عبر عزلات V8 وبيئة تشغيل workerd"
canonical_url: https://mimirwiki.com/ar/wiki/cloudflare-workers
language: ar
page_class: entity
revision_sha256: f9021f54ab54a7bddf1ff863e3980c02d9348ccd02ae8df5be440a667c56829c
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ar/wiki/cloudflare-workers.md
  txt: https://mimirwiki.com/ar/wiki/cloudflare-workers.txt
  json: https://mimirwiki.com/ar/wiki/cloudflare-workers.json
  jsonld: https://mimirwiki.com/ar/wiki/cloudflare-workers.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-workers
  ko: https://mimirwiki.com/ko/wiki/cloudflare-workers
  ja: https://mimirwiki.com/ja/wiki/cloudflare-workers
  zh: https://mimirwiki.com/zh/wiki/cloudflare-workers
  es: https://mimirwiki.com/es/wiki/cloudflare-workers
  de: https://mimirwiki.com/de/wiki/cloudflare-workers
  fr: https://mimirwiki.com/fr/wiki/cloudflare-workers
  pt: https://mimirwiki.com/pt/wiki/cloudflare-workers
  ru: https://mimirwiki.com/ru/wiki/cloudflare-workers
  it: https://mimirwiki.com/it/wiki/cloudflare-workers
  hi: https://mimirwiki.com/hi/wiki/cloudflare-workers
---

# Cloudflare Workers

> Cloudflare Workers منصة حوسبة بلا خوادم من Cloudflare تُشغّل JavaScript وTypeScript وPython وRust وWebAssembly عبر شبكتها العالمية باستخدام عزلات V8 وبيئة التشغيل workerd. أُعلن عنها عام 2017، وتوفر واجهات برمجة تطبيقات بمعايير الويب، وتوافقًا مع Node.js، وروابط تخزين. واعتبارًا من 23 نوفمبر 2026، تقدم Cloudflare خطة Workers Free وخطة Workers Paid تبدأ من 5 دولارات شهريًا.

Cloudflare Workers منصة حوسبة بلا خوادم تُديرها شركة Cloudflare, Inc.، وتنفّذ تطبيقات المطوّرين عبر شبكة Cloudflare العالمية باستخدام عزلات V8 (V8 isolates) وبيئة التشغيل مفتوحة المصدر workerd. أُعلن عنها في 29 سبتمبر 2017، وتُشغّل المنصة أحمال عمل بلغة JavaScript وTypeScript وPython وRust وWebAssembly (Wasm)، مع واجهات برمجة تطبيقات منصة الويب ومجموعة فرعية مطبّقة أصلًا من واجهات Node.js. أصدرت Cloudflare بيئة التشغيل workerd، وهي بيئة تشغيل JavaScript وWebAssembly الخادمية التي تقوم عليها Cloudflare Workers، بترخيص Apache-2.0 في 27 سبتمبر 2022. واعتبارًا من 23 نوفمبر 2026، تقدم Cloudflare خطة Workers Free محدودة بـ100,000 طلب يوميًا، وخطة Workers Paid تبدأ من 5 دولارات أمريكية شهريًا ضمن نموذج الاستخدام Standard دون رسوم على الخروج (egress) أو النطاق الترددي.

**يُعرف أيضاً بـ:** Workers, CF Workers, workerd

## حقائق أساسية

- **المطوّر:** Cloudflare, Inc. [2]
- **نموذج التنفيذ:** عزلات V8 عبر الشبكة العالمية لـCloudflare [6]
- **بيئة التشغيل مفتوحة المصدر:** workerd (ترخيص Apache-2.0) [10]
- **حد خطة Workers Free:** 100,000 طلب يوميًا، ووقت معالج 10 ms لكل استدعاء (بتاريخ 2026-11-23) [4]
- **تسعير خطة Workers Paid:** الحد الأدنى 5 دولارات أمريكية شهريًا (يشمل 10 ملايين طلب و30 مليون ms من وقت المعالج) (بتاريخ 2026-11-23) [4]

## معلومات أساسية

- **المطوّر:** Cloudflare, Inc. (رقم CIK لدى SEC: 0001477333) [2]
- **الإعلان الأولي:** 29 سبتمبر 2017 [12]
- **محرك التنفيذ:** محرك JavaScript من V8 (العزلات) [6]
- **بيئة التشغيل مفتوحة المصدر:** workerd (ترخيص Apache-2.0، أُعلن إصدارها التجريبي في 27 سبتمبر 2022) [11]
- **اللغات الرئيسية:** JavaScript وTypeScript وPython وRust (بتاريخ 2026-11-23) [7]
- **لغات WebAssembly:** أهداف WebAssembly (Wasm) تشمل C وC++ وKotlin وGo (بتاريخ 2026-11-23) [7]
- **توافق Node.js:** مفعّل افتراضيًا لتواريخ التوافق في 4 أغسطس 2026 أو بعده (بتاريخ 2026-11-23) [9]
- **خطة Workers Free:** 100,000 طلب يوميًا؛ ووقت معالج 10 ms لكل استدعاء (بتاريخ 2026-11-23) [4]
- **خطة Workers Paid:** الحد الأدنى 5 دولارات أمريكية شهريًا؛ يشمل 10 ملايين طلب و30 مليون ms من وقت المعالج؛ دون رسوم خروج (بتاريخ 2026-11-23) [4]
- **الذاكرة لكل عزلة:** 128 MB (كومة JavaScript وتخصيصات WebAssembly) (بتاريخ 2026-11-23) [5]
- **حجم الـWorker والبدء:** حزمة غير مضغوطة بحجم 64 MiB؛ وحد لوقت بدء التشغيل 1 ثانية (بتاريخ 2026-11-23) [5]
- **أقصى وقت معالج (Paid):** 5 دقائق لكل طلب HTTP (30 ثانية افتراضيًا)؛ و15 دقيقة لمهام Cron Triggers التي تعمل كل ساعة أو أكثر (بتاريخ 2026-11-23) [5]

## بنية عزلات V8 في Cloudflare Workers وبيئة التشغيل workerd

تُنفّذ Cloudflare Workers تطبيقات المستخدمين على محرك JavaScript من V8 عبر شبكة [كلاود فلير](https://mimirwiki.com/ar/wiki/cloudflare) العالمية من الخوادم الموزعة.[6] تشغّل كل خادم نسخًا من بيئة تشغيل Workers، وتستضيف كل نسخة مئات أو آلاف من عزلات V8، وهي سياقات تنفيذ خفيفة الوزن لكل منها فضاء ذاكرة منفصل.[6] تُهيّئ بيئة التشغيل عملية مضيفة واحدة من V8 لكل حاوية، وتُشغّل نصوص المستخدمين داخل العزلات ضمن تلك العملية، في حين تبدأ البنى التسلسلية القائمة على الحاويات عملية لغة تشغيل أو آلة افتراضية منفصلة لكل دالة.[6] وتذكر وثائق Cloudflare أن العزلة الواحدة من V8 تبدأ أسرع بنحو مئة مرة تقريبًا، وتستهلك عند بدء التشغيل ذاكرة أقل بنحو عشرة أضعاف مقارنةً بعملية Node.js داخل حاوية أو آلة افتراضية.[6]

تُعالَج الطلبات الموجهة إلى نطاق فرعي `*.workers.dev` أو إلى نطاق تُديره Cloudflare عبر دالة `fetch(request, env, ctx)` المُصدَّرة من الـWorker بصيغة ES Modules، فتُعيد كائن `Response`.[6] وتعالج كل نسخة من الـWorker الطلبات، بما فيها الطلبات المتزامنة التي تنتظر عمليات إدخال/إخراج غير متزامنة، عبر حلقة أحداث أحادية الخيط.[6] وقد تُطرد العزلات عندما تنفد موارد المضيف، أو عندما يبلغ الـWorker حدود الموارد، أو عندما يُظهر الكود سلوكًا مشبوهًا لتجاوز الصندوق الرملي (sandbox).[6] ولا يوجد ضمان بأن يصل أي طلبين إلى النسخة نفسها من الـWorker، لذلك تنصح Cloudflare بعدم تخزين الحالة القابلة للتغيير في النطاق العام (global scope).[6]

بيئة التشغيل مفتوحة المصدر التي تُشغّل Cloudflare Workers هي `workerd` (ويُنطق «worker-dee»)، وهي منشورة على GitHub بترخيص Apache-2.0.[10][11] يستخدم المطوّرون `workerd` لاستضافة تطبيقات متوافقة مع Workers ذاتيًا، أو لبيئات التطوير والاختبار المحلية، أو لتشغيل وكيل HTTP قابل للبرمجة أمامي أو خلفي.[10] وتوثّق Cloudflare ست مبادئ تصميم لـ`workerd`:[10]

- تصميم يركّز على الخادم، ويستهدف أحمال عمل الخوادم تحديدًا، ويستثني بيئات سطر الأوامر والواجهات الرسومية.[10]
- واجهات برمجة مدمجة قائمة على المعايير، متوافقة مع مواصفات منصة الويب مثل `fetch()`.[10]
- خدمات نانوية (nanoservices) تتيح للمكونات القابلة للنشر المستقل استدعاء بعضها البعض داخل الخيط والعملية نفسهما.[10]
- نشر متجانس عبر أجهزة المجموعة لتبسيط موازنة الأحمال.[10]
- روابط القدرات (capability bindings) التي تربط الخدمات والموارد الخارجية عبر مراجع صريحة، بهدف تقليل تعرض التزوير الخادمي للطلبات (SSRF).[10]
- توافق رجعي قائم على التواريخ، إذ يتوافق معرّف كل إصدار من `workerd` مع أقصى تاريخ توافق يدعمه، مع الحفاظ على السلوك التاريخي لواجهات برمجة التطبيقات للتواريخ الأقدم.[10]

يُبنى `workerd` باستخدام Bazel ويُختبر على Linux وmacOS (`x86-64` و`arm64`) وكذلك على Windows (`x86-64`).[10] ويستخدم تهيئته الأصلية صيغة نص Cap'n Proto، كما يحمّل الأمر `workerd serve wrangler.jsonc` إعدادات Wrangler المجمّعة عبر `esbuild`.[10] واعتبارًا من 25 نوفمبر 2026، سجّل مستودع `cloudflare/workerd` على GitHub 9.3 ألف نجمة، و846 نسخة متفرعة (fork)، و14,147 إيداعًا (commit).[10] وتحذّر Cloudflare من أن `workerd` المستقل لا يصلح أن يكون الصندوق الرملي المحصّن الوحيد ضد أخطاء التنفيذ، وأنه يحتاج إلى آلة افتراضية أو صندوق رملي خارجي عند تشغيل كود غير موثوق، بينما تُطبّق خدمة Cloudflare Workers المستضافة طبقات دفاع متعمقة إضافية.[10]

## واجهات برمجة Cloudflare Workers ومعايير الويب وتوافق Node.js

تُطبّق Cloudflare Workers واجهات برمجة تطبيقات منصة الويب، بحيث يمكن لكود التطبيق اتباع معايير JavaScript للويب عبر المتصفحات وبيئات التشغيل الخادمية.[8] وتشمل واجهات التشغيل المدمجة كلًا من Fetch وRequest وResponse وHeaders وCache وStreams (`ReadableStream` و`WritableStream` و`TransformStream`) وWeb Crypto وWebSockets وTCP sockets وEncoding وEventSource وMessageChannel وPerformance والمؤقتات وScheduler وHTMLRewriter وRemote Procedure Call (RPC) والسياق (`ctx`) والروابط (`env`)، إضافةً إلى معالجات الأحداث لأحداث Fetch وScheduled وQueue وEmail وAlarm وTail وConnect.[8]

تذكر وثائق واجهات تشغيل Cloudflare أن Workers تعيد استخدام واجهات منصة الويب لتحقيق التوافق بين بيئات تشغيل JavaScript المنضوية تحت WinterCG.[8] وفي المنظومة الأوسع للمعايير، تتولى اللجنة الفنية 55 التابعة لـEcma International، المعروفة باسم WinterTC (اللجنة الفنية لبيئات تشغيل الخوادم القابلة للتشغيل البيني للويب)، توحيد الحد الأدنى المشترك من واجهات البرمجة مع الويب لبيئات تشغيل JavaScript من جهة الخادم، وتتعاون مع WHATWG وW3C في مواصفات واجهات الويب، وتنشر معايير لواجهات الخادم القابلة للتشغيل البيني.[1]

لتشغيل حزم npm التي تعتمد على مكتبات Node.js، توفّر Cloudflare Workers مجموعة فرعية من واجهات Node.js عبر آليتين: تطبيقات أصلية مدمجة تستهدف الإصدار الحالي (Current) من Node.js، وطبقات بديلة (polyfill shims) يحقنها Wrangler عبر `unenv`، وتكون طرقها غير المطبقة إما بلا أثر أو تُطلق أخطاء.[9] ويتحكم في سلوك التشغيل تاريخ التوافق للـWorker وأعلام التوافق الخاصة به.[8][9] وبالنسبة إلى تواريخ التوافق في 4 أغسطس 2026 أو بعده، تفعّل Cloudflare Workers كلًا من `nodejs_compat` و`nodejs_compat_v2` افتراضيًا، بينما تضيف المشاريع التي تختار عدم المشاركة العلمين `no_nodejs_compat` و`no_nodejs_compat_v2`.[9] أما تواريخ التوافق من 23 سبتمبر 2024 حتى 3 أغسطس 2026، فتشترك عبر العلم `nodejs_compat`، الذي يفعّل أيضًا حقن طبقات `unenv` البديلة تلقائيًا، ويفعّل العلم المنفصل `nodejs_als` واجهة `AsyncLocalStorage` وحدها.[9]

اعتبارًا من 23 نوفمبر 2026، توثّق Cloudflare تغطية التوافق مع Node.js في وقت التشغيل على النحو الآتي:[9]

- وحدات مدعومة أصلًا: `assert` و`AsyncLocalStorage` و`Buffer` و`crypto` وDebugger (عبر تكامل Chrome DevTools) وDiagnostics Channel وErrors و`EventEmitter` و`fs` وGlobals و`http` و`https` و`net` و`path` و`process` وPunycode (مهجورة) وQuery strings و`stream` و`StringDecoder` و`timers` و`url` و`util` وWeb Crypto API وWeb Streams API و`zlib`.[9]
- وحدات مدعومة جزئيًا: Console و`dns` وModule وOS وPerformance hooks وTest runner و`tls` (TLS/SSL).[9]
- وحدات بديلة للاستيراد فقط وغير وظيفية، تُفعّل مع `nodejs_compat` حسب تاريخ التوافق: `node:http2` (2025-09-01)، و`node:vm` (2025-10-01)، و`node:cluster` و`node:domain` و`node:trace_events` و`node:wasi` (2025-12-04)، و`node:_stream_wrap` و`node:dgram` و`node:inspector` و`node:sqlite` (2026-01-29)، و`node:child_process` و`node:readline` و`node:repl` و`node:tty` و`node:v8` و`node:worker_threads` (2026-03-17).[9]

## لغات Cloudflare Workers وأدوات المطوّرين والروابط مع خدمات المنصة

تدعم Cloudflare Workers لغات برمجة متعددة، وأدوات تطوير محلية، وأطر عمل للويب، وروابطًا مباشرة مع خدمات منصة Cloudflare.[3][7] واعتبارًا من 23 نوفمبر 2026، تعرض المنصة دعمًا من الدرجة الأولى لأربع لغات: JavaScript وTypeScript وPython (عبر Python Workers) وRust (وتحمل علامة Beta في تنقل الوثائق).[3][7] وعبر دعم ملفات WebAssembly الثنائية (Wasm)، يمكن للمطوّرين أيضًا نشر Workers مكتوبة بلغات تُترجم إلى Wasm، ومنها C وC++ وKotlin وGo.[7]

يبني المطوّرون Workers ويختبرونها وينشرونها باستخدام أداة سطر الأوامر Wrangler، وComponent Vite Plugin من Cloudflare، وMiniflare، وتكامل Vitest، والتكامل المدمج CI/CD عبر Workers Builds (مع تكاملات GitHub وGitLab) أو عبر خطوط إنتاج خارجية مثل GitHub Actions وGitLab CI/CD.[3] وتنشر Cloudflare أدلة للأطر الأمامية والخلفية للويب، ومنها React وVue وSvelteKit وNext.js (باستخدام محوّل OpenNext) وAstro وReact Router وRemix 3 وNuxt وAngular وHono وTanStack Start وQwik وSolid وFastAPI وFlask.[3] ويمكن تقديم الأصول الأمامية الثابتة مباشرةً عبر [شبكة توصيل المحتوى](https://mimirwiki.com/ar/wiki/content-delivery-network) الخاصة بـCloudflare، مع تخزينها مؤقتًا جنبًا إلى جنب مع منطق الـWorker، كما تُحسّن ميزة Smart Placement توجيه طلبات الخلفية نحو مخازن البيانات الخارجية.[3] واعتبارًا من 23 نوفمبر 2026، تنشر وثائق Cloudflare Workers أيضًا فهرس [llms.txt](https://mimirwiki.com/ar/wiki/llms-txt) وملف `llms-full.txt` وعروض [Markdown](https://mimirwiki.com/ar/wiki/markdown) لكل صفحة، وتربط بخوادم [بروتوكول سياق النموذج](https://mimirwiki.com/ar/wiki/model-context-protocol) الخاصة بـCloudflare.[3]

في تقرير Cloudflare للسنة المالية 2025 المودع لدى [SEC EDGAR](https://mimirwiki.com/ar/wiki/sec-edgar)، تصنّف الشركة Cloudflare Workers، وCloudflare Workers for Platforms (وهي بيئة تنفيذ مُدارة متعددة المستأجرين يشغّل فيها عملاء المنصات كود مستخدميهم النهائيين)، وCloudflare Pages ضمن حلول الحوسبة للمطوّرين.[2] وترتبط Workers بخدمات التخزين والحوسبة والذكاء الاصطناعي والوسائط عبر روابط `env` صريحة:[2][3]

- التخزين وقواعد البيانات: Durable Objects (تنسيق حالة فوري)، وD1 (قاعدة بيانات SQL بلا خادم)، وWorkers KV (تخزين مفاتيح وقيم موزع عالميًا مع قراءات مخزنة مؤقتًا على الحافة)، وQueues (طوابير رسائل غير متزامنة دون رسوم خروج)، وHyperdrive (تجميع الاتصالات وتحسين التوجيه والتخزين المؤقت للاستعلامات لقواعد البيانات الخارجية)، وR2 (تخزين كائنات دون رسوم خروج).[2][3]
- الحوسبة والذكاء الاصطناعي: Workers AI (استدلال تعلم آلي على وحدات معالجة رسومية بلا خادم)، وWorkflows (تنفيذ متعدد الخطوات متين مع إعادة محاولة تلقائية)، وVectorize (قاعدة بيانات متجهات للتضمينات والبحث الدلالي)، وBrowser Run (نسخ متصفح بلا خادم تُدار برمجيًا)، وService bindings (استدعاءات HTTP واستدعاءات RPC من نوع `WorkerEntrypoint` بين Workers)، وDynamic Worker Loaders، وDispatcher الخاص بـWorkers for Platforms.[2][3]
- روابط الوسائط والعمليات: Cache وImages وStream وMedia Transformations وAssets وAnalytics Engine وRate Limiting وSecrets وSecrets Store (Beta) وشهادات mTLS ومتغيرات البيئة.[3]

## خطط Cloudflare Workers وتسعيرها

تُتاح Cloudflare Workers في خطة Workers Free، وخطة Workers Paid بحد أدنى شهري للحساب قدره 5 دولارات أمريكية، وحسابات Workers Enterprise بموجب عقود.[4] ويُفعّل افتراضيًا لكل حساب خطة Workers Free، التي توفر حصصًا يومية للاستخدام في Workers وPages Functions وWorkers KV وHyperdrive.[4] وتستخدم خطة Workers Paid نموذج الاستخدام Standard، وتمنح حصصًا شهرية تشمل Workers وPages Functions وWorkers KV وHyperdrive وDurable Objects، ولا تفرض رسومًا إضافية على نقل البيانات الصادرة (egress) أو النطاق الترددي.[4] وتتبع جميع Pages Functions قواعد الفوترة نفسها المطبقة على Workers.[4] وما زالت نماذج الاستخدام القديمة (Workers Unbound وWorkers Bundled) موجودة في بعض الإعدادات القديمة، وقد انتقلت Cloudflare بتاريخ 1 مارس 2024 بحسابات Bundled Workers إلى تسعير Standard مع حد تلقائي لوقت المعالج قدره 50 ملي ثانية.[4]

اعتبارًا من 23 نوفمبر 2026، تنشر Cloudflare تسعير حوسبة Workers التالي ضمن مستويي Free وPaid (Standard):[4]

| المقياس | Workers Free | Workers Paid (Standard) |
| --- | --- | --- |
| الاشتراك الأساسي | 0 دولار | حد أدنى 5 دولارات أمريكية شهريًا |
| الطلبات الواردة | 100,000 يوميًا | 10 ملايين شهريًا مشمولة، ثم 0.30 دولار لكل مليون إضافي |
| المدة (وقت الساعة الفعلي) | دون رسوم | دون رسوم ودون حد |
| وقت المعالج | 10 ms لكل استدعاء | 30 مليون ms شهريًا مشمولة، ثم 0.02 دولار لكل مليون ms إضافي |
| أقصى وقت معالج لكل استدعاء | 10 ms | 5 دقائق لطلبات HTTP (30 ثانية افتراضيًا)؛ و15 دقيقة لمهام Cron Triggers التي تعمل كل ساعة أو أكثر |
| طلبات الأصول الثابتة | مجانية وغير محدودة | مجانية وغير محدودة |

لا تفرض Cloudflare رسومًا على الطلبات الفرعية الصادرة (outbound subrequests) التي يبدأها الـWorker.[4] وتُحتسب اتصالات WebSocket طلبًا واحدًا عند مصافحة Upgrade الأولية، بينما لا تُفرض رسوم طلب لكل رسالة موجهة.[4] وعند تفعيل Workers Caching، تُحتسب إصابات الذاكرة المؤقتة بمعدل الطلب نفسه (بما يشمل الأصول الثابتة واستدعاءات Worker إلى Worker)، ولا يُحتسب وقت المعالج إلا عندما يعمل الـWorker عند فقدان الذاكرة المؤقتة أو تجاوزها.[4] ويستطيع مالكو الحسابات ضبط حد إنفاق لـWorkers يوقف الاستدعاءات الجديدة عند تجاوز رسوم الطلبات ووقت المعالج بعد الحصة المجانية إلى عتبة يختارونها (باستثناء رسوم الاشتراك البالغة 5 دولارات)، أو ضبط تنبيهات بريدية غير مانعة.[4]

تعرض صفحة تسعير Workers لدى Cloudflare أيضًا حصص وتكاليف التجاوز لخدمات المطوّرين المجاورة اعتبارًا من 23 نوفمبر 2026:[4]

| الخدمة والمقياس | Workers Free | Workers Paid |
| --- | --- | --- |
| أحداث Workers Logs المكتوبة | 200,000 يوميًا (احتفاظ لمدة 3 أيام) | 20 مليون شهريًا مشمولة، ثم 0.60 دولار لكل مليون (احتفاظ لمدة 7 أيام) |
| Workers Trace Events Logpush | غير متاح | 10 ملايين طلب شهريًا مشمولة، ثم 0.05 دولار لكل مليون |
| مفاتيح Workers KV المقروءة | 100,000 يوميًا | 10 ملايين شهريًا مشمولة، ثم 0.50 دولار لكل مليون |
| مفاتيح Workers KV المكتوبة أو المحذوفة أو المُدرجة | 1,000 يوميًا لكل عملية | مليون شهريًا مشمولة، ثم 5.00 دولار لكل مليون لكل عملية |
| تخزين Workers KV ومساحات الأسماء | 1 GB؛ و1,000 مساحة أسماء | 1 GB (+0.50 دولار/GB شهريًا)؛ أول 1,000 مساحة أسماء (+0.10 دولار لكل مساحة إضافية شهريًا) |
| استعلامات قاعدة بيانات Hyperdrive | 100,000 يوميًا | غير محدودة |
| عمليات Queues القياسية (لكل جزء رسالة بحجم 64 KB) | 10,000 يوميًا (احتفاظ لمدة 24 ساعة؛ و10,000 طابور) | مليون شهريًا (+0.40 دولار لكل مليون؛ احتفاظ افتراضي 4 أيام حتى 14 يومًا؛ أول 10,000 طابور مشمولة، +0.10 دولار لكل طابور إضافي شهريًا) |
| خطوات Workflows والتخزين | 3,000 خطوة يوميًا؛ و1 GB-month (تُشارك الطلبات مع Workers) | 500,000 خطوة شهريًا (+0.80 دولار لكل 100,000)؛ و1 GB-month (+0.20 دولار/GB-month) |
| صفوف D1 المقروءة | 5 ملايين يوميًا | 25 مليار شهريًا مشمولة، ثم 0.001 دولار لكل مليون |
| صفوف D1 المكتوبة | 100,000 يوميًا | 50 مليون شهريًا مشمولة، ثم 1.00 دولار لكل مليون |
| تخزين D1 وقواعد البيانات | 5 GB إجمالًا؛ و10 قواعد بيانات | 5 GB (+0.75 دولار/GB شهريًا)؛ 100,000 قاعدة بيانات (+0.10 دولار لكل قاعدة إضافية شهريًا) |

تذكر Cloudflare أن Workers Logs ستنتقل إلى تسعير Cloudflare Observability ابتداءً من 1 ديسمبر 2026، وأن فوترة خطوات Workflows والتخزين تبدأ في التاريخ المعلن في سجل تغييرات فوترة Workflows.[4] وتقيس Queues العمليات على كل رسالة فردية لكل جزء بحجم 64 KB (ويُعرَّف 1 KB بأنه 1,000 بايت، مع نحو 100 بايت من البيانات الوصفية الداخلية)، لذلك تستهلك عملية التسليم المعتادة ثلاث عمليات (كتابة وقراءة وحذف) دون رسوم خروج.[4]

## حدود Cloudflare Workers التشغيلية والموارد

تفرض Cloudflare Workers حدودًا للحسابات والتنفيذ والشبكة والنشر، سواء على خطة Workers Free أو خطة Workers Paid.[5] واعتبارًا من 23 نوفمبر 2026، تسرد Cloudflare الحدود الأساسية الآتية للحسابات والمنصة:[5]

| الحد | Workers Free | Workers Paid |
| --- | --- | --- |
| الطلبات اليومية | 100,000 يوميًا (تُعاد تعيينها عند 00:00 UTC) | دون حد |
| وقت المعالج لكل طلب HTTP | 10 ms | 5 دقائق (30 ثانية افتراضيًا) |
| وقت المعالج لكل Cron Trigger | 10 ms | 5 دقائق (لفاصل أقل من ساعة)؛ و15 دقيقة (لفاصل ساعة أو أكثر) |
| الذاكرة لكل عزلة | 128 MB | 128 MB |
| الطلبات الفرعية لكل استدعاء | 50 (1,000 للخدمات الداخلية) | 10,000 (قابلة للضبط حتى 10 ملايين) |
| الاتصالات الصادرة المتزامنة المنتظرة للرؤوس | 6 | 6 |
| متغيرات البيئة لكل Worker (الأسرار والنصوص) | 64 (5 KB لكل منها) | 128 (5 KB لكل منها) |
| حجم حزمة Worker (غير مضغوطة) | 64 MiB | 64 MiB |
| زمن بدء الـWorker (النطاق العام) | 1 ثانية | 1 ثانية |
| عدد Workers لكل حساب | 100 | 500 |
| الاحتفاظ بالإصدارات | 30 يومًا (تُحفظ آخر 100 نسخة) | 30 يومًا (تُحفظ آخر 100 نسخة) |
| عدد Cron Triggers لكل حساب | 5 | 1,000 |
| ملفات الأصول الثابتة لكل إصدار Worker | 20,000 (25 MiB لكل ملف) | 100,000 (25 MiB لكل ملف) |

يحتسب وقت المعالج تنفيذ النص النشط فقط، ولا يشمل الوقت الذي ينتظر فيه التطبيق عمليات الشبكة مثل `fetch()` أو قراءات KV أو استعلامات قواعد البيانات.[5] وتذكر Cloudflare أن الـWorker المتوسط يستهلك نحو 2.2 ms من وقت المعالج لكل طلب، بينما تستهلك أحمال العمل الأثقل، مثل المصادقة والعرض من جهة الخادم وتحليل الحمولات الكبيرة، عادةً ما بين 10 و20 ms.[5] ويؤدي تجاوز حد الطلبات اليومي في خطة Workers Free إلى الخطأ 1027 (ويمكن ضبط المسارات للسماح بالتجاوز المفتوح (fail open) فتتجاوز الـWorker، أو الإغلاق المغلق (fail closed) فتعيد صفحة الخطأ).[5] ويؤدي تجاوز حدود المعالج أو الذاكرة إلى الخطأ 1102 (`exceededCpu` أو `exceededMemory` في التحليلات وLogpush)، بينما يؤدي تجاوز حد بدء النطاق العام البالغ ثانية واحدة إلى رفض النشر برمز الخطأ 10021.[5]

يشمل سقف الذاكرة البالغ 128 MB كومة JavaScript وتخصيصات WebAssembly عبر العزلة بأكملها، والتي قد تعالج عدة طلبات متزامنة.[5] وعندما تتجاوز العزلة 128 MB، يسمح وقت التشغيل للطلبات الجارية بالاكتمال ويوجّه الطلبات الجديدة إلى عزلة جديدة، ولا يلغي الطلبات الواردة إلا في ظل ضغط شديد جدًا.[5] ولا تفرض الـWorkers المُشغّلة عبر HTTP حدًا صارمًا لمدة الزمن الفعلي ما دام العميل متصلًا، ويمكن لـ`ctx.waitUntil()` أن يمدد التنفيذ حتى 30 ثانية بعد انتهاء الاستجابة أو انقطاع العميل، بينما تُحدَّد Cron Triggers وتنبيهات Durable Objects ومستهلكو Queues بحد أقصى 15 دقيقة من مدة الزمن الفعلي.[5] وأثناء تحديثات وقت التشغيل الروتينية، تمنح العمليات التي تعمل بالإصدار السابق من وقت التشغيل مهلة تصل إلى 20 دقيقة لإنهاء استجابات HTTP المتدفقة الحالية وجلسات WebSocket.[5]

يسمح كل طلب على المستوى الأعلى (بما في ذلك الـWorkers المُستدعاة عبر Service bindings) بما يصل إلى ست اتصالات صادرة متزامنة في انتظار رؤوس الاستجابة، عبر `fetch()` وKV وCache وR2 وQueues وTCP `connect()` وWebSockets الصادرة، مع وضع الاتصالات الإضافية في طابور حتى تصل الرؤوس.[5] وتحدد حدود الطلب والاستجابة عناوين URL بحد أقصى 16 KB، وإجمالي رؤوس الطلب أو الاستجابة بحد أقصى 128 KB لكل منهما، دون حد مفروض لحجم جسم الاستجابة (مع مراعاة سقوف التخزين المؤقت في CDN البالغة 512 MB في خطط Free وPro وBusiness، و5 GB في Enterprise).[5] وتتحدد حدود جسم الطلب الوارد بحسب خطة النطاق لدى Cloudflare: 100 MB في خطتي Free وPro، و200 MB في Business، وحتى 5 GB في Enterprise بالخدمة الذاتية، مع إعادة الخطأ HTTP 413 عند التجاوز، بينما تُحدَّد أجسام HTTP الصادرة من Durable Objects أو Containers افتراضيًا بـ100 MiB.[5] وتسمح حدود التوجيه بـ1,000 مسار لكل منطقة (و50 أثناء جلسات `wrangler dev --remote` أو Quick Editor)، و100 نطاق مخصص لكل منطقة، و1,000 منطقة موجهة لكل Worker.[5] وتستطيع المنصات متعددة المستأجرين التي تحتاج إلى أكثر من 500 Worker استخدام Workers for Platforms، التي تدعم عددًا غير محدود من Workers للمستخدمين.[5]

## تاريخ Cloudflare Workers والإفصاحات التشغيلية

قُدّمت Cloudflare Workers في 29 سبتمبر 2017 عبر مدونة Cloudflare خلال Birthday Week، بوصفها وسيلة لتشغيل Service Workers لـJavaScript عند حافة شبكة Cloudflare.[12] وأُضيف لاحقًا إلى إعلان الإطلاق تحديث مؤرخ في 13 مارس 2018، يسجل توافر المنصة.[12] وبعد خمس سنوات من الإطلاق الأولي، وفي 27 سبتمبر 2022، أعلنت Cloudflare أول إصدار تجريبي من `workerd`، فأتاحت شيفرة JavaScript وWebAssembly التي تقوم عليها Cloudflare Workers كبرمجيات مفتوحة المصدر بترخيص Apache-2.0.[11]

في 1 مارس 2024، نقلت Cloudflare الحسابات من تسعير Bundled القديم إلى نموذج الاستخدام Standard.[4] ابتداءً من تاريخ التوافق 2024-09-23، أدى تفعيل `nodejs_compat` إلى أن يحقن Wrangler طبقات `unenv` البديلة تلقائيًا.[9] وتُفعَّل وحدات الاستيراد فقط لوحدات Node.js مثل `node:http2` و`node:vm` و`node:sqlite` و`node:child_process` و`node:worker_threads` مع `nodejs_compat` ضمن تواريخ التوافق من 2025-09-01 حتى 2026-03-17، أما لتواريخ التوافق 2026-08-04 أو بعده، فتفعّل Workers كلًا من `nodejs_compat` و`nodejs_compat_v2` افتراضيًا.[9] وقد حددت Cloudflare أيضًا موعدًا لانتقال Workers Logs إلى تسعير Cloudflare Observability في 1 ديسمبر 2026.[4]

في تقرير Cloudflare للسنة المالية 2025 المودع لدى [SEC EDGAR](https://mimirwiki.com/ar/wiki/sec-edgar)، تذكر الشركة أن استخدام العملاء لحلول المطوّرين لديها، ومنها Cloudflare Workers، فتح لها سوقًا جديدة في التخزين والحوسبة، وأنها تعتقد أنها تنافس بصورة متزايدة مزودي السحابة العامة في أحمال عمل التخزين والحوسبة.[2] وفي الإفصاحات الخاصة بالمخاطر في التقرير نفسه، أبلغت Cloudflare عن حادثة تشغيلية وقعت في يونيو 2025، إذ تعطلت البنية التحتية للتخزين التابعة لطرف ثالث والمستخدمة من خدمة Workers KV، ما تسبب في انقطاع للخدمة استمر عدة ساعات وأثر في جزء من خدمات Cloudflare وعملائها.[2] وذكرت Cloudflare أن انقطاع يونيو 2025 لم يكن له أثر جوهري على أعمالها أو نتائجها التشغيلية أو وضعها المالي.[2]

## الأسئلة الشائعة

### كيف تُنفّذ Cloudflare Workers الشيفرة باستخدام عزلات V8؟

تُشغّل Cloudflare Workers محرك JavaScript من V8 داخل عمليات نظام تشغيل مشتركة، وتخصص لكل تطبيق مستخدم عزلة V8 خفيفة الوزن بذاكرة معزولة. تُشغّل نسخة وقت التشغيل الواحدة مئات أو آلاف العزلات وتتنقل بينها، فتدفع تكلفة بدء عملية وقت التشغيل مرة واحدة لكل حاوية. وتذكر وثائق Cloudflare أن العزلات تبدأ أسرع بنحو مئة مرة تقريبًا، وتستهلك ذاكرة بدء تشغيل أقل بنحو عشرة أضعاف مقارنةً بعملية Node.js داخل حاوية أو آلة افتراضية. [6]

### ما هي workerd وبموجب أي ترخيص تُوزَّع؟

workerd («worker-dee») بيئة تشغيل خادمية مفتوحة المصدر لـJavaScript وWebAssembly، تقوم على الشيفرة نفسها التي تُشغّل Cloudflare Workers، وتُوزَّع بترخيص Apache-2.0. أعلنت Cloudflare أول إصدار تجريبي لها في 27 سبتمبر 2022، لاستخدامها في التطوير المحلي واستضافة تطبيقات Workers ذاتيًا والوكلاء البرمجيين لبروتوكول HTTP. وتذكر Cloudflare أن workerd المستقل يحتاج إلى صندوق رملي خارجي، كآلة افتراضية، عند تشغيل شيفرة غير موثوقة. [10][11]

### كم تكلّف Cloudflare Workers؟

اعتبارًا من 23 نوفمبر 2026، تقدم Cloudflare خطة Workers Free مجانًا بحد 100,000 طلب يوميًا و10 ملي ثوانٍ من وقت المعالج لكل استدعاء، إضافةً إلى خطة Workers Paid بحد أدنى شهري للحساب قدره 5 دولارات أمريكية. وضمن نموذج الاستخدام Standard، تشمل خطة Workers Paid 10 ملايين طلب و30 مليون ملي ثانية من وقت المعالج شهريًا، وتفرض 0.30 دولار لكل مليون طلب إضافي و0.02 دولار لكل مليون ملي ثانية إضافية، ولا تفرض رسومًا على مدة التشغيل أو على نقل البيانات الصادرة. وطلبات الأصول الثابتة والطلبات الفرعية التي يبدأها الـWorker مجانية. [4]

### ما أهم حدود الموارد في خطتي Cloudflare Workers Free وPaid؟

اعتبارًا من 23 نوفمبر 2026، تفرض خطتا Workers Free وWorkers Paid معًا 128 MB من الذاكرة لكل عزلة، وحجم حزمة Worker غير مضغوطة بمقدار 64 MiB، وحد لزمن بدء التشغيل قدره ثانية واحدة، و6 اتصالات صادرة متزامنة في انتظار رؤوس الاستجابة. وتحدد خطة Workers Free الطلبات اليومية بـ100,000 طلب، ووقت معالج HTTP بـ10 ms، والطلبات الفرعية بـ50 لكل طلب، وعدد الحسابات بـ100 Worker و5 Cron Triggers. أما خطة Workers Paid فتزيل حد الطلبات اليومي، وترفع الحدود إلى 5 دقائق من وقت معالج HTTP (30 ثانية افتراضيًا)، و10,000 طلب فرعي لكل طلب (قابل للضبط حتى 10 ملايين)، و500 Worker، و1,000 Cron Trigger. [5]

### ما اللغات البرمجية التي تدعمها Cloudflare Workers؟

اعتبارًا من 23 نوفمبر 2026، توفر Cloudflare Workers دعمًا من الدرجة الأولى لـJavaScript وTypeScript وPython (عبر Python Workers) وRust. ولأن بيئة التشغيل تُنفّذ WebAssembly (Wasm) أيضًا، يستطيع المطوّرون تجميع لغات إضافية، منها C وC++ وKotlin وGo، لتعمل على Workers. [7]

### هل تدعم Cloudflare Workers واجهات Node.js البرمجية؟

نعم. اعتبارًا من 23 نوفمبر 2026، تطبّق Cloudflare Workers مجموعة فرعية من واجهات Node.js أصلًا في بيئة التشغيل، تشمل Buffer وcrypto وfs وhttp وhttps وnet وpath وprocess وstream وtimers وurl وutil وzlib وAsyncLocalStorage، مدعومةً بطبقات unenv البديلة من Wrangler ووحدات الاستيراد فقط. وبالنسبة إلى تواريخ التوافق في 4 أغسطس 2026 أو بعده، يُفعَّل كل من nodejs_compat وnodejs_compat_v2 افتراضيًا دون أعلام إضافية. [9]

## جمل قابلة للاقتباس

- أعلنت Cloudflare عن Cloudflare Workers في 29 سبتمبر 2017 على مدونة Cloudflare. [12]
- تُنفّذ Cloudflare Workers شيفرة المستخدمين داخل عزلات V8 مستضافة ضمن عمليات وقت تشغيل مشتركة عبر الشبكة العالمية لـCloudflare. [6]
- أطلقت Cloudflare أول إصدار تجريبي لـworkerd، وهي بيئة تشغيل JavaScript وWebAssembly التي تُشغّل Cloudflare Workers، بترخيص Apache-2.0 في 27 سبتمبر 2022. [10][11]
- اعتبارًا من 23 نوفمبر 2026، توفر Cloudflare Workers دعمًا من الدرجة الأولى لـJavaScript وTypeScript وPython وRust، إلى جانب أهداف ترجمة WebAssembly (Wasm) تشمل C وC++ وKotlin وGo. [7]
- بالنسبة إلى تواريخ التوافق في 4 أغسطس 2026 أو بعده، تفعّل Cloudflare Workers كلًا من nodejs_compat وnodejs_compat_v2 افتراضيًا. [9]
- اعتبارًا من 23 نوفمبر 2026، تتيح خطة Workers Free 100,000 طلب يوميًا و10 ملي ثوانٍ من وقت المعالج لكل استدعاء، بينما تفرض خطة Workers Paid حدًا أدنى شهريًا قدره 5 دولارات أمريكية، وتشمل 10 ملايين طلب و30 مليون ملي ثانية من وقت المعالج شهريًا دون رسوم خروج. [4]
- اعتبارًا من 23 نوفمبر 2026، تفرض Cloudflare Workers حدًا للذاكرة قدره 128 MB لكل عزلة، وحدًا لحجم Worker غير المضغوط قدره 64 MiB، وحدًا لزمن بدء التشغيل قدره ثانية واحدة، في خطتي Free وPaid على حد سواء. [5]
- يكشف تقرير Cloudflare للسنة المالية 2025 لدى SEC أن عطلًا في البنية التحتية للتخزين التابعة لطرف ثالث، والمستخدمة من Workers KV، تسبب في انقطاع للخدمة استمر عدة ساعات في يونيو 2025، دون أثر جوهري على وضعها المالي. [2]

## الجدول الزمني

- 2017-09-29: تُعلن Cloudflare عن Cloudflare Workers على مدونة Cloudflare، مقدمةً Service Workers لـJavaScript تعمل عند حافة شبكة Cloudflare. [12]
- 2018-03-13: تُضيف Cloudflare تحديثًا إلى تدوينة إطلاق Cloudflare Workers في سبتمبر 2017 يسجل توافر الخدمة. [12]
- 2022-09-27: تُعلن Cloudflare عن أول إصدار تجريبي لـworkerd، فتتيح شيفرة Cloudflare Workers المفتوحة المصدر لـJavaScript وWebAssembly بترخيص Apache-2.0. [11]
- 2024-03-01: تنقل Cloudflare حسابات Bundled Workers القديمة إلى نموذج الاستخدام Standard، وتطبّق حدًا تلقائيًا لوقت المعالج قدره 50 ملي ثانية على Bundled Workers المنقولة. [4]
- 2024-09-23: تبدأ Cloudflare Workers بحقن طبقات Wrangler البديلة unenv تلقائيًا عند تفعيل nodejs_compat في تاريخ التوافق هذا أو بعده. [9]
- 2025-06: يتسبب عطل في البنية التحتية للتخزين التابعة لطرف ثالث، والمستخدمة من Workers KV، في انقطاع للخدمة استمر عدة ساعات، وقد أُفصح عنه في تقرير Cloudflare للسنة المالية 2025 لدى SEC. [2]
- 2026-08-04: تُفعّل Cloudflare Workers كلًا من nodejs_compat وnodejs_compat_v2 افتراضيًا لـWorkers المُهيأة بهذا التاريخ للتوافق أو بعده. [9]

## المصادر

1. WinterTC. Ecma International (WinterTC). https://wintertc.org/ (تم التحقق 2026-11-23; tier 1: government or public registry)
2. cloud-20251231. U.S. Securities and Exchange Commission (EDGAR). https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm (تم التحقق 2026-11-23; tier 1: government or public registry)
3. Overview · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/ (تم التحقق 2026-11-23; tier 3: official site)
4. Pricing · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/pricing/ (تم التحقق 2026-11-23; tier 3: official site)
5. Limits · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/limits/ (تم التحقق 2026-11-23; tier 3: official site)
6. How Workers works · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/reference/how-workers-works/ (تم التحقق 2026-11-23; tier 3: official site)
7. Languages · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/languages/ (تم التحقق 2026-11-23; tier 3: official site)
8. Runtime APIs · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/ (تم التحقق 2026-11-23; tier 3: official site)
9. Node.js compatibility · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/nodejs/ (تم التحقق 2026-11-23; tier 3: official site)
10. GitHub - cloudflare/workerd: The JavaScript / Wasm runtime that powers Cloudflare Workers · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/workerd (تم التحقق 2026-11-23; tier 3: official site)
11. Introducing workerd: the Open Source Workers runtime | Cloudflare Blog. The Cloudflare Blog. نُشر 2022-09-27. https://blog.cloudflare.com/workerd-open-source-workers-runtime/ (تم التحقق 2026-11-23; tier 3: official site)
12. Introducing Cloudflare Workers: Run JavaScript Service Workers at the Edge | Cloudflare Blog. The Cloudflare Blog. نُشر 2017-09-29. https://blog.cloudflare.com/introducing-cloudflare-workers/ (تم التحقق 2026-11-23; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Cloudflare Workers." الإصدار f9021f54, 2026-11-25. https://mimirwiki.com/ar/wiki/cloudflare-workers

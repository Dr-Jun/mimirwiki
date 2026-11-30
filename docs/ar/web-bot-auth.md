---
title: "Web Bot Auth"
subtitle: "بروتوكول مصادقة تشفيرية لعملاء HTTP الآليين ووكلاء الذكاء الاصطناعي، يستند إلى توقيعات رسائل HTTP المحددة في RFC 9421"
canonical_url: https://mimirwiki.com/ar/wiki/web-bot-auth
language: ar
page_class: anchor
revision_sha256: 6c4fd2bb1f12ecdf61d35004ce7a6fca15d6d1c0af5245eeb1692562f3ba886e
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/ar/wiki/web-bot-auth.md
  txt: https://mimirwiki.com/ar/wiki/web-bot-auth.txt
  json: https://mimirwiki.com/ar/wiki/web-bot-auth.json
  jsonld: https://mimirwiki.com/ar/wiki/web-bot-auth.jsonld
translations:
  en: https://mimirwiki.com/wiki/web-bot-auth
  ko: https://mimirwiki.com/ko/wiki/web-bot-auth
  ja: https://mimirwiki.com/ja/wiki/web-bot-auth
  zh: https://mimirwiki.com/zh/wiki/web-bot-auth
  es: https://mimirwiki.com/es/wiki/web-bot-auth
  de: https://mimirwiki.com/de/wiki/web-bot-auth
  fr: https://mimirwiki.com/fr/wiki/web-bot-auth
  pt: https://mimirwiki.com/pt/wiki/web-bot-auth
  ru: https://mimirwiki.com/ru/wiki/web-bot-auth
  it: https://mimirwiki.com/it/wiki/web-bot-auth
  hi: https://mimirwiki.com/hi/wiki/web-bot-auth
---

# Web Bot Auth

> Web Bot Auth بروتوكول مصادقة تشفيرية لعملاء HTTP الآليين، ومنهم زواحف الويب ووكلاء الذكاء الاصطناعي، يستند إلى توقيعات رسائل HTTP في RFC 9421. يوقّع العملاء طلباتهم الصادرة بمفتاح خاص وينشرون مفاتيحهم العامة في دليل JWKS، عادةً على المسار /.well-known/http-message-signatures-directory، لتتمكن الخوادم من التحقق من هويتهم. ويطوّر فريق webbotauth التابع لـ IETF المواصفة.

Web Bot Auth هو بروتوكول مصادقة تشفيرية يتيح لعملاء HTTP الآليين، مثل زواحف الويب ووكلاء الذكاء الاصطناعي، توقيع طلباتهم الصادرة باستخدام توقيعات رسائل HTTP المحددة في RFC 9421، بحيث تتمكن خوادم الويب من التحقق من هويتهم. يرفق العملاء الآليون بالطلبات حقول الترويسة Signature وSignature-Input وSignature-Agent، وينشرون مفاتيح التوقيع العامة في دليل لمجموعة مفاتيح الويب بتنسيق JSON ‏(JWKS) يُتاح عبر HTTPS، عادةً على معرّف الموارد المعروف /.well-known/http-message-signatures-directory. ويعمل فريق Web Bot Auth ‏(webbotauth) التابع لفريق عمل هندسة الإنترنت (IETF) على تطوير مواصفة ضمن مسار المعايير في المسودة draft-ietf-webbotauth-httpsig-protocol، التي ألّفها تيبو مونييه (Thibault Meunier) من كلاودفلير وساندور ماجور (Sandor Major) من غوغل. أضافت كلاودفلير Web Bot Auth بمفاتيح توقيع Ed25519 إلى برنامج الروبوتات المتحقق منها في يوليو 2025.

**يُعرف أيضاً بـ:** webbotauth, توقيعات رسائل HTTP لحركة المرور الآلية, Web Bot Auth وفق RFC 9421

## حقائق أساسية

- **المعيار الأساسي:** RFC 9421 (توقيعات رسائل HTTP، فبراير 2024) [1]
- **جهة وضع المعايير:** فريق Web Bot Auth ‏(webbotauth) التابع لـ IETF [2]
- **المواصفة قيد التطوير:** draft-ietf-webbotauth-httpsig-protocol-01 ‏(2026-10-29) (بتاريخ 2026-11-23) [4]
- **المسار المعروف لدليل المفاتيح:** /.well-known/http-message-signatures-directory [9]
- **حقول ترويسة HTTP الرئيسية:** Signature، Signature-Input، Signature-Agent [9]

## معلومات أساسية

- **النوع:** بروتوكول مصادقة تشفيرية لعملاء HTTP الآليين [5]
- **المعيار الأساسي:** RFC 9421: توقيعات رسائل HTTP (فبراير 2024) [1]
- **فريق العمل:** فريق Web Bot Auth ‏(webbotauth) التابع لـ IETF، ضمن مجال الويب والنقل عبر الإنترنت (بتاريخ 2026-11-23) [2]
- **رئيسا فريق العمل:** ديفيد شينازي (David Schinazi) ورفعت شيخ يوسف (Rifaat Shekh-Yusef) (بتاريخ 2026-11-23) [2]
- **مؤلفا المواصفة:** تيبو مونييه (كلاودفلير) وساندور ماجور (غوغل) (بتاريخ 2026-11-23) [4]
- **المسودة الحالية:** draft-ietf-webbotauth-httpsig-protocol-01 (نُشرت في 2026-10-29) (بتاريخ 2026-11-23) [4]
- **مسار دليل المفاتيح:** /.well-known/http-message-signatures-directory [9]
- **نوع وسائط الدليل:** application/http-message-signatures-directory+json [4]
- **الخوارزمية التي تدعمها كلاودفلير:** Ed25519 (مفتاح ويب بتنسيق JSON من النوع OKP) (بتاريخ 2026-10-08) [9]
- **حالة المسودة:** مسودة إنترنت نشطة لدى IETF، يُراد إدراجها ضمن مسار المعايير (بتاريخ 2026-11-23) [4]
- **المستودع المرجعي:** github.com/cloudflare/web-bot-auth (ترخيص Apache-2.0) [12]

## ما هو Web Bot Auth؟

Web Bot Auth بروتوكول للمصادقة التشفيرية على هوية عملاء HTTP الآليين، ومنهم زواحف فهارس البحث، وأدوات أرشفة الويب، وأدوات فحص الروابط، وزواحف جمع بيانات تدريب الذكاء الاصطناعي، ووكلاء الذكاء الاصطناعي الذين يتصرفون نيابةً عن المستخدمين النهائيين.[2][5] يستند البروتوكول إلى RFC 9421، وهي مواصفة لتوقيعات رسائل HTTP نشرها فريق عمل هندسة الإنترنت (IETF) ضمن مسار المعايير في فبراير 2024، وتتيح إنشاء توقيعات رقمية منفصلة لمكونات مختارة من رسالة HTTP.[1][4] يعمل Web Bot Auth على طبقة HTTP وحدها، وتبقى طبقة النقل ومكدس TLS على حالهما، مما يتيح التحقق من التوقيعات عبر الخوادم الوكيلة العكسية والبوابات وغيرها من وسطاء HTTP.[1][5]

تنطوي الآليات التقليدية للتعرّف على الروبوتات على عيوب تشغيلية وأمنية.[2][5] يستطيع أي عميل انتحال سلاسل `User-Agent`، كما قد تؤدي السلسلة الواحدة أكثر من وظيفة، إذ قد يرسل متصفح مؤتمت مثل كروميوم سلسلة متصفح عادية لضمان عرض الصفحة بصورة صحيحة.[5] وتتطلب قوائم السماح بعناوين IP صيانة قوائم عبر منصات سحابية تتوزع فيها ملكية العناوين على عدة مستويات، في حين يترتب على استخدام كتل عناوين IP مخصصة تحمّل تكاليف الحصول عليها، وإعدادها على يد مختصين، ووجود سجل سابق لسمعتها.[5] أما الأسرار المشتركة، مثل رموز OAuth من نوع Bearer، فتتطلب إعدادًا مستقلًا لكل موقع وتعقّد تدوير المفاتيح على نطاق الويب.[5]

تحدد المسودة `draft-ietf-webbotauth-httpsig-protocol` هدفين وقيدين لمعالجة هذه المتطلبات.[5] الهدفان هما الحفاظ على استمرارية الثقة بالروبوت بين الطلبات، وإتاحة ربط مفاتيح التوقيع اختياريًا بمرجع خارجي مثل اسم نطاق.[5] والقيدان هما الحفاظ على بساطة التشغيل للعملاء الآليين والمواقع على السواء، والاستغناء عن اشتراط وجود علاقة مسبقة بين العميل والخادم الأصلي.[5] طرحت كلاودفلير هذا النهج علنًا في 15 مايو 2025، وأضافت توقيعات رسائل HTTP إلى برنامج الروبوتات المتحقق منها في 1 يوليو 2025.[10][11]

## كيف يوقّع Web Bot Auth طلبات HTTP ويتحقق منها؟

يستخدم Web Bot Auth التوقيعات المنفصلة المحددة في RFC 9421 لمصادقة طلبات HTTP الصادرة دون تكرار ترويسات الرسالة داخل حمولة رمز منفصل.[1][5] يختار العميل الآلي حقولًا من ترويسة HTTP ومكونات مشتقة، ويحوّلها وفق قواعد RFC 9421 إلى تمثيل موحّد يشكّل أساس التوقيع، ثم يحسب توقيعًا رقميًا بمفتاح خاص يحتفظ به مزوّد الروبوت.[1][5] تحدد RFC 9421 خوارزميات منها RSASSA-PSS مع SHA-512، وRSASSA-PKCS1-v1_5 مع SHA-256، وHMAC مع SHA-256، وECDSA باستخدام المنحنيين P-256 وP-384، وEdDSA باستخدام المنحنى edwards25519 ‏(Ed25519).[1] وتشمل متجهات الاختبار في `draft-ietf-webbotauth-httpsig-protocol-01` كلًا من RSASSA-PSS مع SHA-512 وEd25519، بينما يدعم تطبيق كلاودفلير في بيئة الإنتاج Ed25519.[4][9]

تحمل الطلبات الموقّعة ثلاثة حقول رئيسية في ترويسة HTTP.[1][9] يسرد الحقل `Signature-Input` مكونات الرسالة التي يشملها التوقيع ومعلمات بياناته الوصفية، ويحمل الحقل `Signature` بايتات التوقيع بترميز base64، ويحدد الحقل `Signature-Agent` عنوان URL عبر HTTPS الذي يمكن جلب دليل مفاتيح العميل العامة منه.[1][4][5][9] ولأن توقيعات RFC 9421 لا تغطي متن رسالة HTTP مباشرةً، تعتمد التطبيقات التي تحتاج إلى التحقق من سلامة المتن على حقل `Content-Digest` يتضمن قيمة تجزئة تشفيرية للمحتوى.[1][9] وتحدد RFC 9421 أيضًا الحقل الاختياري `Accept-Signature`، الذي يمكن للمتلقي من خلاله طلب توقيع رسائل HTTP اللاحقة.[1]

تحدد المعلمات المعيارية للبيانات الوصفية في `Signature-Input` نطاق التوقيع ومدة صلاحيته.[1][5][9]

| المعلمة أو حقل الترويسة | الوظيفة في Web Bot Auth |
| --- | --- |
| `Signature-Agent` | يحمل عنوان URL عبر HTTPS لدليل مفاتيح العميل العامة، بما يتيح اكتشاف الدليل من داخل الطلب نفسه.[4][5] |
| `Signature-Input` | يسرد مكونات HTTP التي يشملها التوقيع، مثل `@authority` و`signature-agent`، والبيانات الوصفية للتوقيع.[1][9] |
| `Signature` | يتضمن التوقيع التشفيري المنفصل المحسوب على أساس التوقيع بعد توحيد صيغته.[1][9] |
| `tag` | يحدد سياق الاستخدام. في تطبيق كلاودفلير، تُستخدم القيمة `web-bot-auth` لطلبات الروبوتات والقيمة `http-message-signatures-directory` لردود الدليل الموقّعة.[9] |
| `keyid` | يحمل بصمة مفتاح ويب بتنسيق JSON ‏(JWK) مرمّزة بصيغة base64url، لتحديد المفتاح العام المستخدم للتحقق من التوقيع.[5][9] |
| `created` و`expires` | تحددان طابعين زمنيين بصيغة Unix يضبطان فترة صلاحية التوقيع للحد من إمكانية إعادة إرسال الطلب.[5][9] |
| `nonce` | يوفّر قيمة اختيارية خاصة بكل طلب للحد من هجمات إعادة الإرسال.[9] |

## أدلة المفاتيح ونموذج الثقة في Web Bot Auth

تُنشر مفاتيح التوقيع العامة في Web Bot Auth في دليل لمجموعة مفاتيح الويب بتنسيق JSON ‏(JWKS) يُتاح عبر HTTPS، مما يمكّن الجهات المتحققة من اكتشاف المفاتيح مباشرةً عبر الحقل `Signature-Agent`.[4][5][6] حددت مسودات فردية سابقة تنسيق هذا الدليل على نحو مستقل (`draft-meunier-http-message-signatures-directory`، حتى المراجعة 05 المؤرخة في 2 مارس 2026)، قبل أن يدمج فريق العمل آلية اكتشاف المفاتيح في `draft-ietf-webbotauth-httpsig-protocol`.[3][4][6] تسجّل المسودة نوع الوسائط `application/http-message-signatures-directory+json` ومعرّف الموارد المعروف `/.well-known/http-message-signatures-directory`.[4] وتحتفظ RFC 8615 ببادئة المسار `/.well-known/` في جذر عنوان الأصل عبر HTTP أو HTTPS، ولذلك تربط استضافة دليل المفاتيح في ذلك المسار مجموعة المفاتيح بمشغّل النطاق.[5][7]

في نموذج الثقة الذي تحدده المسودة `draft-ietf-webbotauth-httpsig-protocol-01`، يُستخدم عنوان HTTPS الوارد في `Signature-Agent` معرّفًا دائمًا للوكيل بعد التحقق منه.[5] ويظل حقل `Signature-Agent` ادعاءً غير متحقق منه ما دام دليله لم يُجلب، لذا يجب على الجهة المتحققة إرجاء تطبيق سياسة الوصول إلى أن تجلب الدليل من العنوان عبر TLS وتتحقق من توقيع الطلب باستخدام مفتاح يعيده الدليل.[5] وبما أن الهوية مرتبطة بالعنوان بينما تحدد `keyid` مفتاحًا بعينه، يمكن للمشغّل تدوير المفاتيح مع الحفاظ على استمرارية الهوية، وذلك بنشر المفتاح الجديد إلى جانب المفتاح الحالي ثم إزالة القديم لاحقًا.[5] وإذا كان المفتاح متاحًا مباشرةً للجهة المتحققة دون جلب الدليل من عنوانه، يُنسب الطلب إلى بصمة `keyid`، التي تتغير عند تدوير المفتاح.[5]

يثبت جلب دليل المفاتيح عبر TLS أن المضيف المحدد في العنوان قدّم مجموعة المفاتيح وقت جلبها، ويثبت توقيع الطلب الصحيح أن حائز أحد مفاتيحها وقّع المكونات المشمولة.[5] ولمنع جهات أخرى من نشر نسخة مطابقة من دليل مشغّل آخر والادعاء بملكية مفاتيحه، يمكن أن تتضمن ردود الدليل توقيعات لرسائل HTTP تثبت حيازة كل مفتاح خاص يقابل مفتاحًا مدرجًا.[4][9] وعندما تحصل الجهة المتحققة على سجلات الدليل من مصادر متعددة، تكون الأولوية للسجل الأحدث وفق الطابع الزمني `created` في توقيع الدليل أو وفق وقت الجلب الذي سجّلته الجهة نفسها.[5] يثبت التحقق استمرارية الهوية تشفيريًا وحيازة المفتاح، ويظل تحديد مدى جدارة المشغّل بالثقة أو تخويله بالوصول إلى الموقع قرارًا تحكمه سياسة الخادم الأصلي.[5]

## تقييس Web Bot Auth لدى فريق عمل هندسة الإنترنت

يتولى فريق Web Bot Auth ‏(`webbotauth`) التابع لفريق عمل هندسة الإنترنت (IETF) تقييس البروتوكول ضمن مجال الويب والنقل عبر الإنترنت (`wit`).[2] في 23 نوفمبر 2026، كان فريق العمل نشطًا بموجب الميثاق المعتمد `charter-ietf-webbotauth-01`، برئاسة ديفيد شينازي ورفعت شيخ يوسف، وبإشراف مدير المجال مايك بيشوب (Mike Bishop).[2] يحدد الميثاق ثلاث فئات من المخرجات: مواصفات ضمن مسار المعايير لمصادقة العملاء الآليين لدى مواقع الويب الموجهة إلى المستخدمين البشر، ومواصفات ضمن المسار نفسه لنقل بيانات وصفية إضافية عن الروبوتات المرسلة للطلبات عبر معرّفات شائعة مثل أسماء النطاقات أو عناوين URL، ووثائق من فئة أفضل الممارسات الحالية أو الفئة المعلوماتية تتناول دورة التشغيل وإدارة المفاتيح واعتبارات النشر وآثار البروتوكول في انفتاح الويب.[2] وينسق الفريق عمله مع فرق AIPREF وHTTPBIS وOAUTH وTLS وWIMSE.[2]

حتى 23 نوفمبر 2026، كان فريق العمل قد تبنّى مسودة إنترنت واحدة، هي `draft-ietf-webbotauth-httpsig-protocol-01` («توقيعات رسائل HTTP لحركة المرور الآلية»)، من تأليف تيبو مونييه من [كلاودفلير](https://mimirwiki.com/ar/wiki/cloudflare) وساندور ماجور من غوغل.[3][4][5] تتألف المراجعة `-01` من 44 صفحة، ونُشرت في 29 أكتوبر 2026، ومن المقرر أن تنتهي صلاحيتها في 2 مايو 2027. وهي تحلّ محل سلسلة المسودات الفردية `draft-meunier-webbotauth-httpsig-protocol`، التي كانت قد حلّت محل `draft-meunier-web-bot-auth-architecture-05` بعد 2 مارس 2026.[3][4][5] ويحدد الميثاق أبريل 2026 موعدًا مستهدفًا لتقديم مواصفات المصادقة ومعلومات الروبوتات ضمن مسار المعايير إلى مجموعة التوجيه الهندسي للإنترنت (IESG)، وأغسطس 2026 موعدًا مستهدفًا لتقديم وثيقة أفضل الممارسات الحالية للتشغيل.[2]

إلى جانب مسودة البروتوكول التي تبنّاها الفريق، ضمّت صفحة وثائق `webbotauth` حتى 23 نوفمبر 2026 أربع عشرة مسودة إنترنت فردية ذات صلة.[3] تبحث هذه المقترحات آليات تكميلية تشمل سجلات الروبوتات وبطاقات وكلاء التوقيع (`draft-meunier-webbotauth-registry-04`)، وترويسات البيانات الوصفية الموقّعة للوكلاء (`draft-vilgalys-webbotauth-signed-agent-metadata-00`)، وأدلة المفاتيح المستضافة (`draft-singh-webbotauth-hosted-directories-00`)، ومصادقة الروبوتات مجهولة الهوية (`draft-rescorla-anonymous-webbotauth-01`)، والإبلاغ عن نتائج التحقق (`draft-suresh-webbotauth-verification-outcome-00`)، وأفضل ممارسات الزحف (`draft-illyes-webbotauth-cbcp-01`)، ونشر نطاقات عناوين IP بتنسيق JSON ‏(`draft-illyes-webbotauth-jafar-01`).[3] وتظل هذه الوثائق، بصفتها مسودات إنترنت، قيد التطوير ولم يصدر أيّ منها رسميًا بوصفه وثيقة RFC من IETF.[5][6]

## تطبيق Web Bot Auth وأدواته لدى كلاودفلير

تستخدم كلاودفلير Web Bot Auth في بيئة الإنتاج ضمن برنامج الروبوتات المتحقق منها، الذي أُضيفت إليه توقيعات رسائل HTTP في 1 يوليو 2025.[9][10] ووفقًا لمرجع كلاودفلير للمطورين، الذي حُدّث في 8 أكتوبر 2026، يتألف الإعداد من أربع خطوات: إنشاء زوج مفاتيح Ed25519 وتحويل المفتاح العام إلى صيغة JWK ‏(`kty: "OKP"` و`crv: "Ed25519"` والحقل `x` بترميز base64url من دون حشو)، واستضافة دليل JWKS موقّع عبر HTTPS على المسار `/.well-known/http-message-signatures-directory`، وتسجيل الروبوت وعنوان URL للدليل في لوحة تحكم كلاودفلير باختيار طريقة التحقق `Request Signature`، ثم توقيع الطلبات الصادرة.[9] ويجب أن تضبط ردود الدليل الحقل `Content-Type: application/http-message-signatures-directory+json` وأن تُرفق بكل مفتاح Ed25519 توقيعًا واحدًا لرسالة HTTP يشمل `@authority;req`، مع المعلمات `tag="http-message-signatures-directory"` و`keyid` و`created` و`expires`.[9]

في 8 أكتوبر 2026، كانت كلاودفلير تتحقق من الطلبات وفق نسخ سابقة من المسودات (`draft-meunier-web-bot-auth-architecture-02` و`draft-meunier-http-message-signatures-directory-03`) وتفرض قيودًا محددة.[9] يجب أن تتضمن الطلبات الصادرة الحقل `Signature-Agent` على هيئة سلسلة نصية منظّمة محاطة بعلامتي اقتباس مزدوجتين وتحتوي على معرّف موارد يبدأ بـ `https://`، وأن تشمل `signature-agent` و`@authority` على الأقل في `Signature-Input`، وأن تقتصر قيم المكونات على محارف ASCII، وأن تضبط المعلمة `tag="web-bot-auth"`.[9] ترفض كلاودفلير صيغة القاموس للحقل `Signature-Agent` التي أُدخلت في المسودات اللاحقة، ولا تدعم `@query-params` أو `@status`، وترفض الطلب عند التحقق إذا استخدم `Signature-Input` أيًا من معلمات المكونات `sf` أو `bs` أو `key` أو `req` أو `name` المحددة في RFC 9421.[9] وتوصي كلاودفلير بإرسال قيمة `nonce`، لكن أداة التحقق لديها، حتى 8 أكتوبر 2026، لا تتحقق من هذه القيم ولا تخزّن القيم التي سبق أن تلقتها في قاعدة بيانات. وتوصي بتحديد مدد صلاحية قصيرة عبر `expires`، مثل دقيقة واحدة، لتضييق الفترة التي يمكن فيها إعادة إرسال الطلب.[9] ويمكن للمشغّلين اختبار تنسيق الطلبات والتحقق منها عبر `https://crawltest.com/cdn-cgi/web-bot-auth`، الذي يعيد حالة HTTP 200 عند نجاح التحقق باستخدام مفتاح معروف، وHTTP 401 إذا كان المفتاح مجهولًا أو فشل التحقق، وHTTP 400 إذا كانت صيغة الرسالة غير سليمة.[9]

وتوثّق كلاودفلير أيضًا آلية تجريبية للثقة الانتقالية تستخدم حقل `Forwarded` المحدد في RFC 7239 لنقل هوية مشغّل الروبوت والتزاماته بشأن استخدام المحتوى عبر الوسطاء. وتورد `Forwarded: for="openai";use="reference"` مثالًا توضيحيًا على الصيغة، وتشير إلى أن هذه الميزة قد تتغير.[9] ويمكن لأصحاب المواقع الذين يريدون التحقق من التوقيعات على الخادم الأصلي أن يطلبوا من دعم كلاودفلير تعطيل التحقق في منطقتهم، حتى لا تضبط كلاودفلير الحقل `cf.bot_management.verified_bot` نتيجةً لهذا التحقق، فيُعتمد على طرق أخرى للتحقق من الروبوتات، مثل التحقق العكسي عبر DNS.[9]

تدير كلاودفلير مستودعًا مفتوح المصدر بترخيص Apache-2.0 على `github.com/cloudflare/web-bot-auth`، يضم حزم TypeScript ‏(`http-message-sig` و`jsonwebkey-thumbprint` و`web-bot-auth`) وحزم Rust ‏(`web-bot-auth` و`http-signature-directory`). وكان المستودع قد حصل على 188 نجمة و52 نسخة متفرعة حتى 23 نوفمبر 2026.[12] ويضم أمثلة على التوقيع والتحقق لإضافات المتصفحات، ولغة Rust، وإضافة لخادم Caddy، وCloudflare Workers، إلى جانب نقطة اختبار تابعة لقسم أبحاث كلاودفلير على `http-message-signatures-example.research.cloudflare.com`.[12] وتشير وثائق المستودع إلى أن البرمجيات لم تخضع للتدقيق.[12]

## نطاق Web Bot Auth وأمنه وحدوده

يتناول Web Bot Auth المصادقة التشفيرية على هوية عملاء HTTP الآليين الذين يصلون إلى محتوى ويب موجّه بالدرجة الأولى إلى المستخدمين البشر، ويستبعد ميثاق فريق `webbotauth` لدى IETF صراحةً عددًا من المسائل ذات الصلة.[2] ويشمل ما يقع خارج النطاق مصادقة الوصول إلى واجهات HTTP البرمجية الموجهة إلى الآلات أو واجهات التخاطب بين الوكلاء، ومصادقة المستخدم النهائي الذي يتصرف الوكيل نيابةً عنه، والبروتوكولات غير القائمة على HTTP، والتعرّف على الهوية بوسائل غير تشفيرية، ووضع مفردات لوصف مقاصد الروبوتات، وتتبع سمعتها أو إسناد سمعة إليها، واكتشاف الروبوتات التي تختار عدم المصادقة على هويتها.[2] ويختلف Web Bot Auth أيضًا عن بروتوكول استبعاد الروبوتات ([robots.txt](https://mimirwiki.com/ar/wiki/robots-txt))، الذي وُحّد معياريًا في RFC 9309 في سبتمبر 2022. ويحدد ذلك البروتوكول قواعد طوعية للزحف بحسب كل رمز `user-agent`، وينص صراحةً على أن هذه القواعد لا تمنح إذنًا بالوصول.[8]

للتحقق التشفيري في Web Bot Auth حدود أمنية محددة.[5] يثبت التوقيع الصحيح فقط أن الطلب وُقّع بمفتاح منشور في عنوان `Signature-Agent` الذي جُلب منه الدليل، من دون أن يثبت أن المشغّل حسن النية أو أن الطلب المعني مأذون به.[5] ويستطيع العميل التخلي عن عنوان وإنشاء عنوان آخر، إذ صُمّمت الآلية للمشغّلين الذين يريدون أن يستمر التعرّف عليهم عبر الطلبات.[5] وتظل الطلبات الموقّعة عرضةً لإعادة الإرسال ضمن فترة صلاحيتها. ويحدّ المشغّلون من هذا الخطر باختيار المكونات المشمولة بالتوقيع وتقليص الفترة بين `created` و`expires`.[5][9]

ينطوي اكتشاف المفاتيح من داخل الطلب على مخاطر تشغيلية تتناولها اعتبارات الأمن والخصوصية في المسودة `draft-ietf-webbotauth-httpsig-protocol-01`.[4] ولأن الجهات المتحققة تجلب أدلة من عناوين HTTPS اعتباطية ترد في حقل `Signature-Agent` في الطلبات الواردة، يجب على الخوادم التصدي لتزوير الطلبات من جانب الخادم (SSRF)، ووضع حدود للموارد المخصصة لجلب الأدلة ولطريقة تخزينها مؤقتًا.[4] وتسلّط المواصفة الضوء أيضًا على متطلبات TLS، والاستجابة لاختراق المفاتيح، وتجنّب الأسرار المشتركة وإعادة استخدام المفاتيح، والتعامل مع توقيعات الاختبار أو التوقيعات الثابتة، والتفاعل مع الخوادم الوكيلة العكسية، وآثار التعرف على العملاء والربط بينهم وأنماط الوصول إلى الأدلة في الخصوصية.[4] ويوجّه ميثاق `webbotauth` فريق العمل أيضًا إلى مراعاة العبء التشغيلي على عملاء الروبوتات ومواقع الويب وتجنّب إحداث اختناقات في البنية.[2]

## الأسئلة الشائعة

### ما هو Web Bot Auth؟

Web Bot Auth بروتوكول مصادقة يعمل على طبقة HTTP ويتيح للعملاء الآليين، مثل زواحف الويب ووكلاء الذكاء الاصطناعي، توقيع طلباتهم الصادرة تشفيريًا وفق توقيعات رسائل HTTP المحددة في RFC 9421. وتتحقق الخوادم من التوقيعات باستخدام المفاتيح العامة المنشورة في دليل لمجموعة مفاتيح الويب بتنسيق JSON. [1][4][5]

### كيف يعثر الخادم على مفاتيح الروبوت العامة في Web Bot Auth؟

يحمل الطلب الموقّع حقل Signature-Agent، الذي يتضمن عنوان URL عبر HTTPS لدليل مفاتيح الروبوت. يجلب الخادم مجموعة مفاتيح الويب بتنسيق JSON من هذا العنوان، الذي يستضيف الدليل عادةً على المسار /.well-known/http-message-signatures-directory، ثم يختار المفتاح المطابق باستخدام معلمة البصمة keyid. [4][5][9]

### هل صدر Web Bot Auth بوصفه معيار RFC رسميًا لدى IETF؟

حتى 23 نوفمبر 2026، كان Web Bot Auth قيد التطوير لدى فريق Web Bot Auth ‏(webbotauth) التابع لـ IETF. ومواصفته الرئيسية draft-ietf-webbotauth-httpsig-protocol-01 مسودة إنترنت ضمن مسار المعايير نُشرت في 29 أكتوبر 2026 ولم تصدر بعد بوصفها وثيقة RFC. [2][4][5]

### ما المفاتيح التشفيرية التي تدعمها كلاودفلير في Web Bot Auth؟

حتى 8 أكتوبر 2026، كان تطبيق Web Bot Auth لدى كلاودفلير يدعم مفاتيح توقيع Ed25519 المنشورة بصيغة مفاتيح الويب بتنسيق JSON من النوع OKP على المسار /.well-known/http-message-signatures-directory. ويجب أن يتضمن رد الدليل توقيعًا لرسالة HTTP لكل مفتاح Ed25519 لإثبات حيازة المفتاح. [9]

### كيف يدوّر Web Bot Auth المفاتيح مع الحفاظ على هوية الروبوت؟

في draft-ietf-webbotauth-httpsig-protocol-01، يعمل عنوان HTTPS الوارد في Signature-Agent معرّفًا للوكيل بعد التحقق منه، وتحدد keyid المفتاح المعني. ويدوّر المشغّل المفاتيح بنشر المفتاح العام الجديد إلى جانب الحالي في الدليل وإزالة القديم لاحقًا، مما يحافظ على استمرارية الهوية تحت العنوان نفسه. [5]

### هل يحل Web Bot Auth محل robots.txt أو يصادق على هوية المستخدمين النهائيين؟

لا. يحدد بروتوكول استبعاد الروبوتات (RFC 9309) قواعد طوعية لوصول الزواحف، ويتحقق Web Bot Auth من هوية العملاء الآليين تشفيريًا. ويستبعد ميثاق فريق webbotauth لدى IETF صراحةً مصادقة المستخدمين النهائيين من نطاق عمله. [2][8]

## جمل قابلة للاقتباس

- يستخدم Web Bot Auth التوقيعات الرقمية المنفصلة المحددة في RFC 9421 (توقيعات رسائل HTTP، نُشرت في فبراير 2024) لمصادقة طلبات HTTP الآلية. [1][4]
- في 23 نوفمبر 2026، كان فريق Web Bot Auth ‏(webbotauth) التابع لـ IETF يعمل ضمن مجال الويب والنقل عبر الإنترنت بموجب الميثاق المعتمد charter-ietf-webbotauth-01. [2]
- نشر تيبو مونييه من كلاودفلير وساندور ماجور من غوغل في 29 أكتوبر 2026 مسودة draft-ietf-webbotauth-httpsig-protocol-01 التي تبناها فريق العمل. [4][5]
- في draft-ietf-webbotauth-httpsig-protocol-01، يعمل عنوان HTTPS الوارد في Signature-Agent معرّفًا للوكيل بعد التحقق منه، ويتيح تدوير المفاتيح مع الحفاظ على استمرارية الهوية. [5]
- تحدد المسودة draft-ietf-webbotauth-httpsig-protocol-01 معرّف الموارد المعروف /.well-known/http-message-signatures-directory ونوع الوسائط application/http-message-signatures-directory+json لنشر أدلة مفاتيح JWKS. [4][7]
- أضافت كلاودفلير توقيعات رسائل HTTP ‏(Web Bot Auth) إلى برنامج الروبوتات المتحقق منها في 1 يوليو 2025. [10]
- حتى 8 أكتوبر 2026، كان تطبيق Web Bot Auth لدى كلاودفلير يدعم مفاتيح Ed25519 ويشترط توقيع ردود دليل المفاتيح المتاح عبر HTTPS على المسار /.well-known/http-message-signatures-directory. [9]
- تدير كلاودفلير مكتبات وأمثلة مفتوحة المصدر لبروتوكول Web Bot Auth بلغتي TypeScript وRust في المستودع github.com/cloudflare/web-bot-auth بترخيص Apache-2.0. [12]

## الجدول الزمني

- 2024-02: نشر فريق عمل هندسة الإنترنت (IETF) وثيقة RFC 9421 (توقيعات رسائل HTTP) بوصفها مواصفة ضمن مسار المعايير. [1]
- 2025-05-15: نشرت كلاودفلير مقترحًا أوليًا من تيبو مونييه وماري غاليسر (Mari Galicer) للتحقق من حركة مرور الروبوتات ووكلاء الذكاء الاصطناعي باستخدام توقيعات HTTP التشفيرية. [11]
- 2025-07-01: أضافت كلاودفلير توقيعات رسائل HTTP إلى برنامج الروبوتات المتحقق منها. [10]
- 2026-03-02: نشر تيبو مونييه وساندور ماجور المراجعة 05 من كلٍّ من draft-meunier-web-bot-auth-architecture وdraft-meunier-http-message-signatures-directory، وحلّت محلّهما لاحقًا مسودتا البروتوكول والدليل في webbotauth. [3][6]
- 2026-10-08: حدّثت كلاودفلير وثائق Web Bot Auth للمطورين لتتناول أدلة مفاتيح Ed25519، وتوقيع الطلبات، والدعم التجريبي لحقل Forwarded المحدد في RFC 7239. [9]
- 2026-10-29: نشر فريق webbotauth التابع لـ IETF المسودة draft-ietf-webbotauth-httpsig-protocol-01 (توقيعات رسائل HTTP لحركة المرور الآلية). [3][4][5]

## المصادر

1. RFC 9421: HTTP Message Signatures. Internet Engineering Task Force (IETF). نُشر 2024-02. https://www.rfc-editor.org/rfc/rfc9421.txt (تم التحقق 2026-11-23; tier 1: government or public registry)
2. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (تم التحقق 2026-11-23; tier 1: government or public registry)
3. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/documents/ (تم التحقق 2026-11-23; tier 1: government or public registry)
4. draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic. Internet Engineering Task Force (IETF). نُشر 2026-10-29. https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/ (تم التحقق 2026-11-23; tier 1: government or public registry)
5. draft-ietf-webbotauth-httpsig-protocol-01. Internet Engineering Task Force (IETF). نُشر 2026-10-29. https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol (تم التحقق 2026-11-23; tier 1: government or public registry)
6. draft-meunier-http-message-signatures-directory-05 - HTTP Message Signatures Directory. Internet Engineering Task Force (IETF). نُشر 2026-03-02. https://datatracker.ietf.org/doc/draft-meunier-http-message-signatures-directory/ (تم التحقق 2026-11-23; tier 1: government or public registry)
7. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). نُشر 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (تم التحقق 2026-11-23; tier 1: government or public registry)
8. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). نُشر 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (تم التحقق 2026-11-23; tier 1: government or public registry)
9. Web Bot Auth · Cloudflare bot solutions docs. Cloudflare. نُشر 2026-10-08. https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/ (تم التحقق 2026-11-23; tier 3: official site)
10. Message Signatures are now part of our Verified Bots Program, simplifying bot authentication | Cloudflare Blog. The Cloudflare Blog. نُشر 2025-07-01. https://blog.cloudflare.com/verified-bots-with-cryptography/ (تم التحقق 2026-11-23; tier 3: official site)
11. Forget IPs: using cryptography to verify bot and agent traffic | Cloudflare Blog. The Cloudflare Blog. نُشر 2025-05-15. https://blog.cloudflare.com/web-bot-auth/ (تم التحقق 2026-11-23; tier 3: official site)
12. GitHub - cloudflare/web-bot-auth: Sign and verify orchestrated HTTP requests · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/web-bot-auth (تم التحقق 2026-11-23; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Web Bot Auth." الإصدار 6c4fd2bb, 2026-11-23. https://mimirwiki.com/ar/wiki/web-bot-auth

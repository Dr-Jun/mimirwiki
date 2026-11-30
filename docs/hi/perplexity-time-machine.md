---
title: "Perplexity Time Machine"
subtitle: "Perplexity की Search API और Context API में किसी बीते समय के अनुसार वेब खोजने और उस समय तक सहेजे गए स्नैपशॉट प्राप्त करने की सुविधा"
canonical_url: https://mimirwiki.com/hi/wiki/perplexity-time-machine
language: hi
page_class: concept
revision_sha256: 0c0646fcf576430bc82a9f83a138ed6acf958e540d65c972bb35a316abe7c844
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/hi/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/hi/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/hi/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> `POST /search` और `POST /v1/context` में RFC 3339 प्रारूप का `snapshot_as_of` टाइमस्टैम्प देकर डेवलपर बाद की जानकारी शामिल किए बिना बीते समय के अनुसार वेब खोज सकते हैं और संबंधित सहेजे गए स्नैपशॉट पढ़ सकते हैं। टाइमस्टैम्प पिछले 365 दिनों के भीतर होना चाहिए। उपयोग के स्तर 1 से 5 में हर API के लिए Time Machine के कुल 50 अनुरोधों का अलग कोटा है।

Perplexity Time Machine, Perplexity की Search API और Context API की एक सुविधा है। यह `snapshot_as_of` में दिए गए समय को सीमा मानकर केवल उन वेब पेज प्रतियों में खोज करती है और उन्हें प्राप्त करती है जो उस बीते समय पर या उससे पहले सहेजी गई थीं।

**अन्य नाम:** Time Machine (Perplexity API), snapshot_as_of

## मुख्य तथ्य

- **मुख्य पैरामीटर:** `snapshot_as_of` (समय क्षेत्र सहित RFC 3339 टाइमस्टैम्प) (स्थिति 2026-11-30) [1]
- **समर्थित समयावधि:** अनुरोध से अधिकतम 365 दिन पुराने टाइमस्टैम्प स्वीकार किए जाते हैं। भविष्य के टाइमस्टैम्प पर HTTP 400 लौटता है। (स्थिति 2026-11-30) [1]
- **समर्थित एंडपॉइंट और फ़िल्टर:** Search API (`POST /search`), Context API (`POST /v1/context`) और Agent API के `web_search` / `fetch_url` फ़िल्टर (स्थिति 2026-11-30) [1]
- **उपयोग सीमा (स्तर 1 से 5):** Search API के लिए कुल 50 और Context API के लिए कुल 50 Time Machine अनुरोध। सीमा पार करने पर HTTP 429 लौटता है। (स्थिति 2026-11-30) [1]

## बुनियादी जानकारी

- **प्रदाता:** Perplexity AI [1]
- **पैरामीटर का नाम:** `snapshot_as_of` [1]
- **टाइमस्टैम्प का प्रारूप:** समय क्षेत्र सहित RFC 3339 (Python में `datetime`, TypeScript में `Date`) [1]
- **न्यूनतम SDK संस्करण:** `perplexityai` >= 0.50.0 (Python) और `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **अधिकतम पिछली समयावधि:** अनुरोध की तारीख से 365 दिन पहले तक [1]
- **API की मूल दरें:** Search API के लिए प्रति 1,000 अनुरोध $5.00 (Fast Search के लिए $1.00)। Context API में `ok` या `not_modified` स्थिति वाले हर URL के लिए शुल्क लगता है। [3]

## Perplexity Time Machine में `snapshot_as_of` कैसे काम करता है

**Perplexity Time Machine**, `POST /search` और `POST /v1/context` में समय सीमा तय करने वाला `snapshot_as_of` पैरामीटर जोड़ता है। इससे एजेंटों के मूल्यांकन और पुराने आँकड़ों पर पूर्वानुमानों की जाँच (बैकटेस्टिंग) जैसे कामों के लिए केवल वही जानकारी खोजी जा सकती है जो उस समय तक उपलब्ध हो सकती थी [1][6][7]। जब भी Perplexity किसी वेब पेज को इंडेक्स करता है, वह पेज की एक प्रति सहेजता है और उसे सहेजने का समय दर्ज करता है। `snapshot_as_of` दिए जाने पर Perplexity तय सीमा की तुलना **प्रति सहेजे जाने के समय** से करता है। इसके लिए पेज पर लिखी तारीखों का उपयोग नहीं होता। वह तय समय पर या उससे पहले सहेजी गई सबसे हाल की प्रति लौटाता है [1]।

`snapshot_as_of` समय क्षेत्र सहित **RFC 3339** टाइमस्टैम्प स्वीकार करता है (जैसे `2026-11-01T00:00:00Z`)। भविष्य के या **365 दिन** से अधिक पुराने टाइमस्टैम्प पर HTTP 400 (`invalid_request`) लौटता है। खोज के जवाब में `last_updated` फ़ील्ड शामिल नहीं होता [1]। आधिकारिक SDK में इस पैरामीटर के लिए Python में `perplexityai` का **0.50.0 या बाद का संस्करण** (समय क्षेत्र सहित `datetime`) या TypeScript में `@perplexity-ai/perplexity_ai` का **0.45.0 या बाद का संस्करण** (`Date`) चाहिए। यही पैरामीटर Agent API के `web_search` और `fetch_url` टूल के फ़िल्टर में भी उपलब्ध है [1]।

## Perplexity Time Machine में Search API और Context API का दो-चरणीय उपयोग

Perplexity किसी तय समय के अनुसार पेज खोजने और उनकी पूरी सामग्री प्राप्त करने के लिए दो अलग एंडपॉइंट देता है [1][4][5]। - **Search API (`POST /search`)** क्रमबद्ध खोज परिणाम लौटाती है। परिणामों के `title`, `snippet` और `date` फ़ील्ड `snapshot_as_of` में दिए गए समय पर या उससे पहले सहेजे गए स्नैपशॉट से आते हैं [1][6]। `snapshot_as_of` के साथ `search_domain_filter` और `search_language_filter` इस्तेमाल किए जा सकते हैं। इसके साथ `search_recency_filter`, मानक तारीख फ़िल्टर या People Search (`search_type: "people"`) का इस्तेमाल नहीं किया जा सकता [1]। जिन पेजों का कोई स्नैपशॉट समय की शर्त पूरी नहीं करता, वे परिणामों से हटा दिए जाते हैं। इसलिए परिणामों की संख्या `max_results` से कम या शून्य हो सकती है [1]। - **Context API (`POST /v1/context`)** 1 से 50 URL और वही `snapshot_as_of` समय सीमा स्वीकार करती है। यह हर पेज की पूरी सामग्री माँगे गए `formats` में और हर URL के लिए उसकी स्थिति बताने वाला ऑब्जेक्ट लौटाती है। डिफ़ॉल्ट प्रारूप `markdown` है। `html`, `links` और क्वेरी से जुड़े `highlights` वैकल्पिक हैं [1][2][7]। यदि Search API के किसी परिणाम के URL की कोई प्रति तय समय सीमा के भीतर प्राप्त नहीं की जा सकती, तो Context API उस URL के लिए `status.type: "no_content"` लौटाती है। बाकी URL की प्रक्रिया जारी रहती है, इसलिए API का उपयोग करने वाला कोड `status.type === "ok"` वाले परिणाम चुनता है [1][7]।

## Perplexity Time Machine के कोटे और API शुल्क

Perplexity, Time Machine के अनुरोधों के लिए अलग कोटे लागू करता है। ये Search API और Context API की सामान्य अनुरोध-दर सीमाओं से अलग हैं [1]। उपयोग के **स्तर 1 से 5** में एक खाता Search API को **कुल 50 Time Machine अनुरोध** और Context API को **कुल 50 Time Machine अनुरोध** भेज सकता है। हर अनुरोध कोटे की एक इकाई खर्च करता है, भले ही उसमें कई क्वेरी या URL हों। सीमा पार करने पर HTTP `429` लौटता है, जब तक कि Perplexity की बिक्री टीम के ज़रिए अधिक सीमा तय न की गई हो [1]।

Perplexity की प्रकाशित API दरों के अनुसार, मानक **Search API** में प्रति 1,000 सफल अनुरोधों पर **$5.00** का शुल्क लगता है। यह प्रति अनुरोध $0.005 है और एक ही ऐरे में अधिकतम पाँच क्वेरी शामिल की जा सकती हैं। Fast Search की दर प्रति 1,000 अनुरोध $1.00 है। **Context API** में `ok` या `not_modified` स्थिति के साथ लौटाए गए हर URL पर शुल्क लगता है। वैकल्पिक `criteria` स्कोरिंग के टोकन पर Decisions API की इनपुट दरें लागू होती हैं [3]।

## Perplexity Time Machine का कवरेज और अपुष्ट विवरण

Time Machine उन प्रतियों पर निर्भर करती है जिन्हें Perplexity ने अपने वेब इंडेक्स के लिए पेज क्रॉल करते समय सहेजा था। इसलिए किसी URL की उपलब्धता इस बात पर निर्भर करती है कि Perplexity ने उसकी प्रति चुने गए `snapshot_as_of` टाइमस्टैम्प पर या उससे पहले सहेजी थी या नहीं [1]। **30 नवंबर 2026** तक Perplexity के डेवलपर दस्तावेज़ों में यह जानकारी प्रकाशित नहीं थी कि प्रत्येक डोमेन के कितने सघन अंतराल पर पुराने स्नैपशॉट उपलब्ध हैं। उन दस्तावेज़ों में ऐसा कोई स्वतंत्र तृतीय-पक्ष बेंचमार्क भी प्रकाशित नहीं था जिसमें बाद की जानकारी को परिणामों से बाहर रखने की क्षमता की जाँच दोहराई गई हो [1][2]।

## अक्सर पूछे जाने वाले प्रश्न

### Perplexity Time Machine कितने पुराने समय तक खोज कर सकती है?

Perplexity Time Machine अनुरोध की तारीख से अधिकतम 365 दिन पुराने RFC 3339 टाइमस्टैम्प स्वीकार करती है। भविष्य के और 365 दिन से अधिक पुराने टाइमस्टैम्प पर HTTP 400 लौटता है। [1]

### Search API और Context API में Time Machine के उपयोग में क्या अंतर है?

Search API (`POST /search`) `snapshot_as_of` में तय समय के अनुसार क्रमबद्ध खोज परिणाम और उनके अंश देती है। Context API (`POST /v1/context`) उसी समय सीमा के आधार पर उन URL की पूरी सहेजी गई पेज सामग्री Markdown, HTML, लिंक या हाइलाइट के रूप में प्राप्त करती है। [1][2][7]

### `snapshot_as_of` के साथ कौन-से फ़िल्टर इस्तेमाल नहीं किए जा सकते?

Search API में `snapshot_as_of` के साथ `search_domain_filter` और `search_language_filter` काम करते हैं। इसके साथ `search_recency_filter`, तारीख फ़िल्टर या People Search (`search_type: "people"`) का इस्तेमाल नहीं किया जा सकता। [1]

### अगर किसी पेज का स्नैपशॉट माँगे गए समय तक सहेजा नहीं गया हो तो क्या होता है?

Search API ऐसे पेजों को परिणामों से हटा देती है जिन्हें तय समय के अनुसार दिखाया नहीं जा सकता। इसलिए `max_results` से कम परिणाम लौट सकते हैं। Context API में, जिस URL की कोई सहेजी गई प्रति नहीं है, उसके लिए `status.type: "no_content"` लौटता है। [1][7]

## उद्धृत करने योग्य वाक्य

- Perplexity Time Machine `POST /search` और `POST /v1/context` में RFC 3339 प्रारूप के `snapshot_as_of` टाइमस्टैम्प को सीमा मानती है और केवल उसी समय पर या उससे पहले सहेजी गई वेब पेज प्रतियाँ प्राप्त करती है। [1][6][7]
- `snapshot_as_of` पैरामीटर भविष्य के टाइमस्टैम्प अस्वीकार करता है और अनुरोध की तारीख से अधिकतम 365 दिन पुराने टाइमस्टैम्प स्वीकार करता है। [1]
- Perplexity के उपयोग स्तर 1 से 5 में Time Machine की सीमा हर API के लिए कुल 50 अनुरोध है। Search API और Context API की सीमाएँ अलग-अलग हैं और सीमा पार करने पर HTTP 429 लौटता है। [1]
- आधिकारिक SDK में `snapshot_as_of` के लिए Python में `perplexityai` 0.50.0 या बाद का संस्करण, अथवा TypeScript में `@perplexity-ai/perplexity_ai` 0.45.0 या बाद का संस्करण चाहिए। [1]

## समयरेखा

- 2026-11: Perplexity ने Search API, Context API और Agent API के टूल में `snapshot_as_of` के इस्तेमाल के लिए Time Machine के दस्तावेज़ प्रकाशित किए। [1]

## स्रोत

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (जांचा गया 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (जांचा गया 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (जांचा गया 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (जांचा गया 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (जांचा गया 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (जांचा गया 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (जांचा गया 2026-11-30; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Perplexity Time Machine." संस्करण 0c0646fc, 2026-11-30. https://mimirwiki.com/hi/wiki/perplexity-time-machine

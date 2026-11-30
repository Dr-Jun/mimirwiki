---
title: "IndexNow"
subtitle: "वेबसाइटों के लिए URL जोड़े जाने, अपडेट किए जाने और हटाए जाने की सूचना खोज इंजनों को देने का खुला HTTP प्रोटोकॉल"
canonical_url: https://mimirwiki.com/hi/wiki/indexnow
language: hi
page_class: anchor
revision_sha256: 7b251820c31a78f8897f636d6a1b1fd605bfb0c94d90e38b7b2a0f6e74a9ecd6
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/hi/wiki/indexnow.md
  txt: https://mimirwiki.com/hi/wiki/indexnow.txt
  json: https://mimirwiki.com/hi/wiki/indexnow.json
  jsonld: https://mimirwiki.com/hi/wiki/indexnow.jsonld
translations:
  en: https://mimirwiki.com/wiki/indexnow
  ko: https://mimirwiki.com/ko/wiki/indexnow
  ja: https://mimirwiki.com/ja/wiki/indexnow
  zh: https://mimirwiki.com/zh/wiki/indexnow
  es: https://mimirwiki.com/es/wiki/indexnow
  de: https://mimirwiki.com/de/wiki/indexnow
  fr: https://mimirwiki.com/fr/wiki/indexnow
  pt: https://mimirwiki.com/pt/wiki/indexnow
  ru: https://mimirwiki.com/ru/wiki/indexnow
  it: https://mimirwiki.com/it/wiki/indexnow
  ar: https://mimirwiki.com/ar/wiki/indexnow
---

# IndexNow

> IndexNow एक खुला HTTP प्रोटोकॉल है, जिसे Microsoft Bing और Yandex ने अक्टूबर 2021 में लॉन्च किया। यह खोज इंजनों को URL जोड़ने, अपडेट करने या हटाने की सूचना देता है। वेबसाइटें होस्ट की गई टेक्स्ट कुंजी फ़ाइल से स्वामित्व की पुष्टि करती हैं। 23 नवंबर 2026 तक, वे GET से एक URL या POST से अधिकतम 10,000 URL भेज सकती थीं। हर भाग लेने वाला एंडपॉइंट प्राप्त URL बाकी सभी के साथ साझा करता है।

IndexNow एक खुला HTTP सूचना प्रोटोकॉल है, जिसके ज़रिए वेबसाइट के मालिक किसी होस्ट पर URL जोड़े जाने, अपडेट किए जाने या हटाए जाने की सूचना भाग लेने वाले खोज इंजनों को दे सकते हैं। Microsoft Bing और Yandex ने 18 अक्टूबर 2021 को इस प्रोटोकॉल की घोषणा की। इसके प्रायोजक Microsoft Corporation, Yandex N.V. और Seznam.cz, a.s. ने IndexNow.org पर प्रकाशित इसके विनिर्देश को Creative Commons Attribution-ShareAlike 4.0 के तहत लाइसेंस दिया है। वेबसाइट अपने डोमेन के स्वामित्व की पुष्टि के लिए UTF-8 टेक्स्ट कुंजी फ़ाइल होस्ट करती है। फिर वह किसी भी भाग लेने वाले एंडपॉइंट पर एक URL के लिए HTTP GET अनुरोध या अधिकतम 10,000 URL का JSON POST बैच भेज सकती है। वह एंडपॉइंट भेजे गए URL बाकी सभी भाग लेने वाले खोज इंजनों के साथ साझा करता है। 23 नवंबर 2026 तक, indexnow.org/searchengines.json की आधिकारिक रजिस्ट्री में सात भाग लेने वाले एंडपॉइंट दर्ज थे: Bing, Yandex, Seznam, Naver, Yep, Internet Archive और Amazonbot।

**अन्य नाम:** IndexNow प्रोटोकॉल, IndexNow API, IndexNow.org

## मुख्य तथ्य

- **लॉन्च की तारीख:** 2021-10-18 [6]
- **निर्माता:** Microsoft Bing और Yandex [6]
- **विनिर्देश का लाइसेंस:** Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0) (स्थिति 2026-11-23) [5]
- **बैच में URL भेजने की सीमा:** प्रति HTTP POST अनुरोध अधिकतम 10,000 URL (स्थिति 2026-11-23) [2]
- **पंजीकृत एंडपॉइंट:** searchengines.json में 7 (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (स्थिति 2026-11-23) [4]

## बुनियादी जानकारी

- **प्रकार:** URL की सूचना देने का खुला HTTP प्रोटोकॉल [1]
- **लॉन्च की तारीख:** 2021-10-18 [6]
- **निर्माता:** Microsoft Bing और Yandex [6]
- **विनिर्देश के प्रायोजक:** Microsoft Corporation, Yandex N.V., Seznam.cz, a.s. (स्थिति 2026-11-23) [5]
- **लाइसेंस:** Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0) (स्थिति 2026-11-23) [5]
- **URL भेजने के तरीके:** HTTP GET (1 URL) और JSON के साथ HTTP POST (अधिकतम 10,000 URL) (स्थिति 2026-11-23) [2]
- **वैश्विक एंडपॉइंट:** https://api.indexnow.org/indexnow (स्थिति 2026-11-23) [3]
- **सत्यापन का तरीका:** वेबसाइट पर होस्ट की गई UTF-8 टेक्स्ट कुंजी फ़ाइल (8 से 128 वर्ण) (स्थिति 2026-11-23) [2]
- **URI एन्कोडिंग मानक:** RFC 3986 [2]
- **पंजीकृत खोज इंजन:** searchengines.json में 7 प्रविष्टियाँ (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (स्थिति 2026-11-23) [4]
- **शुल्क:** निःशुल्क (स्थिति 2026-11-23) [8]

## IndexNow क्या है और इसकी शुरुआत कैसे हुई

IndexNow एक निःशुल्क, खुला HTTP प्रोटोकॉल है। इसके ज़रिए वेबसाइट के मालिक साइट पर URL जोड़े जाने, अपडेट किए जाने या हटाए जाने की सूचना भाग लेने वाले खोज इंजनों और वेब क्रॉलरों को दे सकते हैं।[1][8] पुश सूचनाओं के अभाव में खोज इंजन वेबसाइट पर हुए बदलावों का पता लगाने के लिए समय-समय पर क्रॉलिंग करते हैं। इसमें कई दिन या हफ़्ते लग सकते हैं, क्योंकि क्रॉलर हर URL पर बार-बार नहीं जाते।[1][6] सामग्री बदलते ही सूचना भेजने से खोज इंजन उन URL की क्रॉलिंग को प्राथमिकता दे सकते हैं और जिन पेजों में कोई बदलाव नहीं हुआ है, उनकी खोजपरक क्रॉलिंग सीमित कर सकते हैं। इससे सर्वर पर भार कम होता है।[1][6][8]

Microsoft Bing और Yandex ने 18 अक्टूबर 2021 को IndexNow की घोषणा की।[6] 23 नवंबर 2026 को देखी गई IndexNow.org की सेवा शर्तों के अनुसार, इसके प्रायोजक Microsoft Corporation, Yandex N.V. और Seznam.cz, a.s. हैं।[5] प्रायोजक IndexNow.org पर प्रकाशित प्रोटोकॉल विनिर्देश पर अपने कॉपीराइट को Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0) के तहत लाइसेंस देते हैं। इस लाइसेंस के तहत कोई अन्य बौद्धिक संपदा अधिकार नहीं दिए जाते। सेवा शर्तें कैलिफ़ोर्निया राज्य के कानूनों के अधीन हैं।[1][5]

खोज इंजनों के बीच URL साझा करना IndexNow की एक मूल शर्त है। प्रोटोकॉल अपनाने वाले खोज इंजन इस बात पर सहमत होते हैं कि किसी एक भाग लेने वाले एंडपॉइंट पर भेजा गया हर URL बाकी सभी भाग लेने वाले खोज इंजनों के साथ अपने आप साझा होगा।[2][3][6] इसलिए वेबसाइट के मालिक हर URL की सूचना किसी एक भाग लेने वाले एंडपॉइंट को भेजते हैं।[3]

## IndexNow पर URL भेजने के तरीके और HTTP स्थिति कोड

IndexNow में URL जोड़े जाने, अपडेट किए जाने या हटाए जाने की सूचना खोज इंजनों को देने के दो HTTP तरीके हैं। एक URL के लिए HTTP GET अनुरोध और कई URL के लिए JSON के साथ HTTP POST अनुरोध इस्तेमाल होता है।[2] दोनों तरह के अनुरोध किसी भी HTTP क्लाइंट, ब्राउज़र, स्क्रिप्ट या `curl` और `wget` जैसे कमांड-लाइन टूल से भेजे जा सकते हैं।[2][3]

HTTP GET से एक URL भेजने के लिए वेबसाइट `https://<searchengine>/indexnow?url={url-changed}&key={your-key}` पर अनुरोध भेजती है। कुंजी फ़ाइल वेबसाइट की मूल डायरेक्टरी के बाहर रखी हो, तो वैकल्पिक `keyLocation` पैरामीटर दिया जा सकता है।[2][3] भेजे जाने वाले URL में ज़रूरी वर्णों को RFC 3986 के अनुसार एस्केप और एन्कोड करना होता है। उदाहरण के लिए, `:` को `%3A`, `/` को `%2F`, `?` को `%3F`, `=` को `%3D` और `&` को `%26` लिखा जाता है।[2][3]

एक अनुरोध में कई URL भेजने के लिए वेबसाइट `/indexnow` पर `HTTP POST` अनुरोध भेजती है। इसमें `Content-Type: application/json; charset=utf-8` हेडर और एक JSON बॉडी होती है, जिसमें `host`, `key`, वैकल्पिक `keyLocation` और `urlList` होते हैं।[2][3] 23 नवंबर 2026 तक, हर POST अनुरोध में अधिकतम 10,000 URL स्वीकार किए जाते थे। एक ही होस्ट के `http` और `https` URL एक साथ भेजे जा सकते थे।[2][3] एक पेलोड में 10,000 से ज़्यादा URL भेजने पर अनुरोध विफल हो सकता है या HTTP 422 मिल सकता है।[3] वेबसाइटें रीडायरेक्ट किए गए URL (HTTP 301, HTTP 302 या मेटा रिफ़्रेश) और हटाए गए URL जिनसे HTTP 404 या HTTP 410 मिलता है, भी भेज सकती हैं, ताकि खोज इंजन पुरानी प्रविष्टियों को अपडेट कर सकें या हटा सकें।[3]

23 नवंबर 2026 तक, IndexNow.org के दस्तावेज़ों में URL भेजने के अनुरोधों के लिए छह HTTP प्रतिक्रिया कोड बताए गए थे।[2][3][7]

| HTTP कोड | स्थिति | दस्तावेज़ों में दिया गया अर्थ |
| --- | --- | --- |
| 200 | OK | URL या URL का बैच सफलतापूर्वक भेजा गया। यह केवल प्राप्ति की पुष्टि है |
| 202 | Accepted | URL मिल गया है और कुंजी के ज़रिए स्वामित्व की पुष्टि अभी बाकी है। शुरुआती अनुरोध पर यह आम है |
| 400 | Bad Request | अनुरोध का प्रारूप अमान्य है |
| 403 | Forbidden | कुंजी अमान्य है, जैसे कुंजी फ़ाइल मौजूद न हो या फ़ाइल में कुंजी न हो |
| 422 | Unprocessable Entity | URL दिए गए होस्ट के नहीं हैं, कुंजी स्कीमा के नियमों पर खरी नहीं उतरती या पेलोड तय सीमा से बड़ा है |
| 429 | Too Many Requests | अनुरोधों की दर बहुत अधिक पाई गई है या अनुरोधों को संभावित स्पैम माना गया है |

## IndexNow API कुंजी के नियम और डोमेन स्वामित्व का सत्यापन

IndexNow के अनुसार, मैन्युअल रूप से URL भेजने वाले वेबसाइट मालिकों को लक्षित होस्ट पर UTF-8 में एन्कोड की गई टेक्स्ट कुंजी फ़ाइल रखकर उस होस्ट पर अपना स्वामित्व साबित करना होता है।[2][3] 23 नवंबर 2026 तक, कुंजी की लंबाई 8 से 128 वर्ण होनी चाहिए थी और उसमें केवल छोटे ASCII अक्षर (`a-z`), बड़े ASCII अक्षर (`A-Z`), अंक (`0-9`) और हाइफ़न (`-`) इस्तेमाल किए जा सकते थे।[2][3] IndexNow के दस्तावेज़ इन्हें हेक्साडेसिमल वर्ण कहते हैं और स्पष्ट रूप से `a-z`, `A-Z`, `0-9` और `-` की अनुमति देते हैं।[2] कुंजी बनाने के लिए GUID या UUID जनरेटर, कमांड-लाइन टूल या Bing Webmaster Tools में उपलब्ध टूल जैसे ऑनलाइन जनरेटर इस्तेमाल किए जा सकते हैं।[3][6][7]

सत्यापन के लिए IndexNow कुंजी फ़ाइल होस्ट करने के दो तरीके बताता है।[2]

- विकल्प 1 (मूल डायरेक्टरी): होस्ट की मूल डायरेक्टरी में `{your-key}.txt` नाम की UTF-8 फ़ाइल रखें, जैसे `https://www.example.com/{your-key}.txt`। फ़ाइल में सिर्फ़ कुंजी की स्ट्रिंग होनी चाहिए।[2][3] विनिर्देश में इस विकल्प को प्राथमिकता दी गई है। यह पूरे होस्ट के URL पर लागू होता है।[2][3]
- विकल्प 2 (किसी सबपाथ की डायरेक्टरी): उसी होस्ट के एक या अधिक फ़ोल्डरों में UTF-8 टेक्स्ट कुंजी फ़ाइलें रखें, जिन्हें कोई भी बिना लॉगिन के खोल सके। हर अनुरोध में कुंजी फ़ाइल का URL दें। GET में इसे `keyLocation` क्वेरी पैरामीटर और POST में `keyLocation` JSON फ़ील्ड में दें।[2][3] इस विकल्प में कुंजी फ़ाइल की डायरेक्टरी तय करती है कि कौन-से URL मान्य हैं। उदाहरण के लिए, `http://example.com/catalog/key12457EDd.txt` की कुंजी `http://example.com/catalog/` से शुरू होने वाले URL के लिए मान्य है। `http://example.com/help/` या `http://example.com/image/` के अंतर्गत आने वाले URL के लिए यह कुंजी अमान्य है।[2]

वेबसाइट से URL मिलने पर भाग लेने वाले खोज इंजन होस्ट का स्वामित्व सत्यापित करने के लिए कुंजी फ़ाइल क्रॉल करते हैं और मालिक के उसे बदलने तक उसे मान्य मानते हैं।[2] सेवा में रुकावट के बिना API कुंजी बदलने के लिए वेबसाइट का मालिक मौजूदा कुंजी फ़ाइल की जगह नई `{key}.txt` फ़ाइल रखता है और नई कुंजी से URL भेजना शुरू करता है। इससे सत्यापन अपने आप फिर से होता है।[3] जिन वेबसाइटों की सामग्री प्रबंधन प्रणाली, होस्टिंग सेवा या CDN में IndexNow पर URL भेजने की सुविधा पहले से मौजूद है, उन्हें मैन्युअल रूप से कुंजी फ़ाइल बनाने की ज़रूरत नहीं होती।[3]

## IndexNow में भाग लेने वाले खोज इंजन और एंडपॉइंट

IndexNow भाग लेने वाले खोज इंजनों और क्रॉलरों की मशीन-पठनीय JSON रजिस्ट्री `https://www.indexnow.org/searchengines.json` पर प्रकाशित करता है।[4] 23 नवंबर 2026 तक, `searchengines.json` में सात भागीदार दर्ज थे और हर भागीदार के साथ एक `meta.json` एंडपॉइंट जुड़ा था।[4] उसी तारीख को IndexNow.org के मुखपृष्ठ पर पाँच समर्थक खोज इंजनों (Microsoft Bing, Naver, Seznam.cz, Yandex और Yep) के नाम थे। IndexNow के अक्सर पूछे जाने वाले प्रश्नों (FAQ) में URL भेजने के लिए छह नामित सेवाओं के एंडपॉइंट और वैश्विक एंडपॉइंट `https://api.indexnow.org/indexnow` दर्ज थे।[1][3]

| रजिस्ट्री कुंजी (`searchengines.json`) | मेटाडेटा URL (`searchengines.json`) | URL भेजने का एंडपॉइंट (`indexnow.org/faq`) |
| --- | --- | --- |
| `bing` | `https://www.bing.com/indexnow/meta.json` | `https://www.bing.com/indexnow` |
| `yandex` | `https://www.yandex.com/indexnow/meta.json` | `https://yandex.com/indexnow` |
| `seznam` | `https://search.seznam.cz/indexnow/meta.json` | `https://search.seznam.cz/indexnow` |
| `naver` | `https://searchadvisor.naver.com/indexnow/meta.json` | `https://searchadvisor.naver.com/indexnow` |
| `yep` | `https://indexnow.yep.com/indexnow/meta.json` | `https://indexnow.yep.com/indexnow` |
| `internetarchive` | `https://web-static.archive.org/indexnow/meta.json` | FAQ की एंडपॉइंट सूची में दर्ज नहीं है |
| `amazonbot` | `https://indexnow.amazonbot.amazon/indexnow/meta.json` | `https://indexnow.amazonbot.amazon/indexnow` |

19 मई 2025 को Microsoft AI Bing के प्रधान उत्पाद प्रबंधकों Fabrice Canel और Krishna Madhavan ने Bing Webmaster Blog पर घोषणा की कि Amazon वेब सामग्री में बदलावों का पता लगाने और अनावश्यक क्रॉलिंग कम करने के लिए जून 2025 के मध्य में IndexNow अपनाना शुरू करने की योजना बना रहा था।[9] 23 नवंबर 2026 तक, Amazon का `amazonbot` एंडपॉइंट `searchengines.json` और IndexNow के FAQ, दोनों में दर्ज था।[3][4]

IndexNow.org पर प्रकाशित शर्तों के अनुसार, भाग लेने वाले खोज इंजन को भेजे गए URL बाकी सभी भाग लेने वाले खोज इंजनों के साथ अपने आप साझा करने होते हैं। कम से कम एक बाज़ार में उसकी उल्लेखनीय मौजूदगी या खोज सेवाओं के बाज़ार से उसका करीबी संबंध होना चाहिए। उसे URL भेजने में भी महत्वपूर्ण योगदान देना होता है।[2]

## IndexNow का CMS, प्लगइन और Cloudflare Crawler Hints के साथ एकीकरण

IndexNow को सामग्री प्रबंधन प्रणालियों (CMS), तृतीय-पक्ष SEO प्लगइन और [सामग्री वितरण नेटवर्कों](https://mimirwiki.com/hi/wiki/content-delivery-network) (CDN) के साथ एकीकृत किया गया है, ताकि वेबसाइटें URL में बदलाव की सूचना अपने आप भेज सकें।[3][7]

30 नवंबर 2021 को [Cloudflare](https://mimirwiki.com/hi/wiki/cloudflare) ने Microsoft Bing और Yandex के साथ मिलकर Cloudflare Crawler Hints में IndexNow का समर्थन जोड़ा और Crawler Hints को अपने सभी ग्राहकों के लिए निःशुल्क उपलब्ध कराया।[10] Cloudflare के ग्राहक डैशबोर्ड के Cache टैब में Configuration अनुभाग की एक सेटिंग से इस एकीकरण को चालू कर सकते हैं। इसके बाद वेबसाइट की सामग्री बदलने पर Cloudflare अपने आप IndexNow संकेत भेजता है।[10] 30 नवंबर 2021 की घोषणा में Cloudflare ने बताया कि इंटरनेट ट्रैफ़िक का लगभग 45% हिस्सा वेब क्रॉलरों और बॉट से आता था। प्रमुख खोज क्रॉलरों के ट्रैफ़िक के एक साल के अध्ययन में पाया गया कि क्रॉलरों के 53% दौरों में ऐसे पेज माँगे गए थे जो पिछले दौरे के बाद से बदले नहीं थे।[10] उस तारीख तक Cloudflare पर 60,000 से अधिक अलग-अलग वेबसाइटों ने Crawler Hints को चालू किया था और Bing को बदलाव के करीब एक अरब संकेत भेजे थे।[10] 23 नवंबर 2026 तक, IndexNow.org और Bing Webmaster Tools, दोनों ने Cloudflare Crawler Hints को CDN में अंतर्निहित एकीकरण के रूप में सूचीबद्ध किया था। अक्टूबर 2021 की लॉन्च पोस्ट में यह भी बताया गया था कि Akamai की योजना IndexNow को एकीकृत करने की थी।[3][6][7]

23 नवंबर 2026 तक, IndexNow.org और Bing Webmaster Tools ने 16 ऐसे CMS प्लेटफ़ॉर्म सूचीबद्ध किए थे जिनमें IndexNow का अंतर्निहित एकीकरण था या जिनमें प्लगइन और एक्सटेंशन के ज़रिए इसका समर्थन उपलब्ध था: WordPress, Shopify, Wix, GoDaddy, Duda, XenForo, Milestone, Joomla!, Drupal, Bitrix24, PrestaShop, MODX, Shopware, OpenCart, Typo3 और Umbraco।[3][7] Bing Webmaster Tools में कुछ विशिष्ट तृतीय-पक्ष प्लगइन भी सूचीबद्ध हैं। इनमें WordPress के लिए IndexNow प्लगइन, Yoast, RankMath, AIOSEO और SEOPress, Shopify के लिए InstaIndex, Joomla! के लिए Aimy Sitemap PRO और JSitemap, और Bitrix24 के लिए ReIndex और TurboIndex शामिल हैं।[7]

अक्टूबर 2021 में लॉन्च के समय Microsoft Bing ने WordPress और अन्य CMS प्लेटफ़ॉर्म को IndexNow अपनाने में मदद के लिए ओपन-सोर्स कोड प्रकाशित किया। उसने बताया कि Wix, Duda, Botify, Oncrawl, Onely और Yext ने इसे एकीकृत करने की योजना बनाई थी। उसने यह भी कहा कि Bing Webmaster के URL सबमिशन API का इस्तेमाल करने वाली बड़ी वेबसाइटें, जिनमें eBay, LinkedIn, MSN, GitHub और Bizapedia शामिल थीं, IndexNow पर जाने की योजना बना रही थीं।[6] 19 मई 2025 को Microsoft Bing ने बताया कि Shopify और डिजिटल मार्केटिंग तथा CMS सेवाएँ देने वाली कंपनी Milestone Inc. ने IndexNow का एकीकरण पूरा कर लिया था।[9] वेबसाइट के मालिक Bing Webmaster Tools पोर्टल पर देख सकते हैं कि भेजे गए URL प्राप्त हुए हैं या नहीं।[7]

## IndexNow प्रोटोकॉल की सीमाएँ, भागीदारी से बाहर की सेवाएँ और साइटमैप से संबंध

IndexNow स्वैच्छिक रूप से URL की सूचना देने का एक माध्यम है। व्यवहार में इसका दायरा खोज इंजनों की भागीदारी, क्रॉलिंग कोटा, URL भेजने की सीमाओं और प्रायोजकों की शर्तों से तय होता है।[2][3][4][5][7]

IndexNow में केवल प्रोटोकॉल में पंजीकृत सेवाएँ भाग लेती हैं। 23 नवंबर 2026 तक, `indexnow.org/searchengines.json` में सात भाग लेने वाले एंडपॉइंट दर्ज थे: Bing, Yandex, Seznam, Naver, Yep, Internet Archive और Amazonbot।[4] URL अपने आप केवल भाग लेने वाले खोज इंजनों के बीच साझा होते हैं, इसलिए रजिस्ट्री से बाहर के खोज इंजनों को इस प्रोटोकॉल के ज़रिए IndexNow की सूचनाएँ नहीं मिलतीं।[2][4] IndexNow.org की सेवा शर्तों के मुताबिक, हर प्रायोजक को बिना सूचना दिए विनिर्देश बदलने और किसी भी उत्पाद या सेवा में किसी भी समय IndexNow का इस्तेमाल करने या बंद करने का अधिकार है। किसी प्रायोजक पर भेजे गए URL को पढ़ने या इंडेक्स करने की बाध्यता नहीं है।[5]

IndexNow के किसी एंडपॉइंट से HTTP `200` प्रतिक्रिया मिलने से केवल इस बात की पुष्टि होती है कि उसे भेजा गया URL या URL की सूची मिल गई है।[2] IndexNow के FAQ और Bing Webmaster Tools, दोनों बताते हैं कि URL भेजने से उसकी क्रॉलिंग या इंडेक्सिंग की गारंटी नहीं मिलती।[3][7] खोज इंजन अपने क्रॉलिंग कोटा, समय-निर्धारण के नियमों और गुणवत्ता संकेतों के आधार पर हर URL का आकलन करते हैं। IndexNow के ज़रिए शुरू हुई हर क्रॉलिंग वेबसाइट के क्रॉलिंग कोटा में गिनी जाती है।[3][7]

IndexNow बैच के आकार और अनुरोधों की दर पर भी सीमाएँ लागू करता है। 23 नवंबर 2026 तक, एक POST अनुरोध की सीमा 10,000 URL थी। बहुत अधिक या बार-बार अनुरोध भेजने पर HTTP `429` के साथ अनुरोधों की दर सीमित की जा सकती है।[2][3] IndexNow के FAQ में केवल सामग्री में हुए महत्वपूर्ण बदलावों की सूचना देने, उसी URL को दोबारा भेजने से पहले कम से कम 5 मिनट इंतज़ार करने और समीक्षाओं, टिप्पणियों या फ़ोरम पोस्ट जैसी उपयोगकर्ताओं की बनाई सामग्री के URL क्रमशः भेजने की सलाह दी गई है। उदाहरण के लिए, पहली से 20वीं तक हर समीक्षा, फिर 100वीं तक हर पाँचवीं समीक्षा और उसके बाद 1,000वीं तक हर दसवीं समीक्षा भेजें।[3]

IndexNow को [XML साइटमैप](https://mimirwiki.com/hi/wiki/sitemaps) के पूरक के रूप में बनाया गया है। इसका इस्तेमाल प्रोटोकॉल चालू करने के बाद जोड़े, अपडेट किए या हटाए गए URL के लिए किया जाता है।[3][7] IndexNow के FAQ में कहा गया है कि वेबसाइटें पुराने बदलावों की सूचना बाद में देने से बचें और माइग्रेशन या रीडिज़ाइन जैसे बड़े बदलावों को छोड़कर पूरी साइट के URL एक साथ न भेजें। वेबसाइटों को सटीक `lastmod` टाइमस्टैम्प वाले XML साइटमैप बनाए रखने चाहिए, ताकि सभी URL की पूरी सूची उपलब्ध रहे और कम बार अपडेट होने वाले पेज भी खोजे जा सकें।[3]

## अक्सर पूछे जाने वाले प्रश्न

### IndexNow क्या है?

IndexNow एक निःशुल्क, खुला HTTP प्रोटोकॉल है, जिसे Microsoft Bing और Yandex ने 18 अक्टूबर 2021 को लॉन्च किया। इसके ज़रिए वेबसाइट के मालिक URL जोड़े जाने, अपडेट किए जाने या हटाए जाने की सूचना भाग लेने वाले खोज इंजनों को दे सकते हैं। किसी एक भाग लेने वाले एंडपॉइंट पर URL भेजने से उसकी सूचना बाकी सभी भाग लेने वाले खोज इंजनों के साथ अपने आप साझा हो जाती है। [1][2][6][8]

### IndexNow में कौन-से खोज इंजन भाग लेते हैं?

23 नवंबर 2026 तक, indexnow.org/searchengines.json की आधिकारिक रजिस्ट्री में सात भाग लेने वाले एंडपॉइंट दर्ज थे: Bing, Yandex, Seznam, Naver, Yep, Internet Archive और Amazonbot। रजिस्ट्री से बाहर के खोज इंजनों को IndexNow के ज़रिए URL की सूचनाएँ नहीं मिलतीं। [2][4]

### एक IndexNow अनुरोध में कितने URL भेजे जा सकते हैं?

23 नवंबर 2026 तक, IndexNow में एक HTTP GET अनुरोध से एक URL या UTF-8 JSON वाले एक HTTP POST अनुरोध से अधिकतम 10,000 URL भेजे जा सकते थे। एक POST पेलोड में 10,000 से अधिक URL भेजने पर अनुरोध विफल हो सकता है या HTTP 422 (Unprocessable Entity) मिल सकता है। [2][3]

### IndexNow वेबसाइट के स्वामित्व की पुष्टि कैसे करता है?

मैन्युअल सेटअप में वेबसाइट का मालिक 8 से 128 वर्णों की API कुंजी बनाता है, जिसमें a-z, A-Z, 0-9 और हाइफ़न का इस्तेमाल किया जा सकता है। वह इसे साइट की मूल डायरेक्टरी में {your-key}.txt नाम की UTF-8 टेक्स्ट फ़ाइल में रखता है। कुंजी फ़ाइल किसी ऐसे सबफ़ोल्डर में भी रखी जा सकती है जिसे कोई भी खोल सके। उस स्थिति में उसका URL keyLocation पैरामीटर में देना होता है, और केवल उसी डायरेक्टरी के अंतर्गत आने वाले URL भेजे जा सकते हैं। [2][3]

### क्या IndexNow से HTTP 200 प्रतिक्रिया मिलने पर क्रॉलिंग या इंडेक्सिंग की गारंटी मिलती है?

नहीं। HTTP 200 प्रतिक्रिया केवल इस बात की पुष्टि करती है कि खोज इंजन को भेजा गया URL या बैच मिल गया है। खोज इंजन अपने क्रॉलिंग कोटा, समय-निर्धारण के नियम और गुणवत्ता संकेत लागू करते हैं। इसके परिणामस्वरूप होने वाली हर क्रॉलिंग साइट के क्रॉलिंग कोटा में गिनी जाती है। [2][3][7]

### क्या IndexNow XML साइटमैप की जगह लेता है?

नहीं। IndexNow के दस्तावेज़ों के अनुसार, वेबसाइटों को XML साइटमैप के साथ IndexNow का इस्तेमाल करना चाहिए। IndexNow हाल में जोड़े, अपडेट किए या हटाए गए URL की सूचना खोज इंजनों को देता है। lastmod मानों वाले XML साइटमैप साइट के सभी URL की सूची देते हैं और पुराने या कम बार बदलने वाले पेज खोजने में मदद करते हैं। [3]

## उद्धृत करने योग्य वाक्य

- Microsoft Bing और Yandex ने 18 अक्टूबर 2021 को IndexNow प्रोटोकॉल की घोषणा की। [6]
- IndexNow.org पर प्रकाशित IndexNow प्रोटोकॉल के विनिर्देश को इसके प्रायोजकों Microsoft Corporation, Yandex N.V. और Seznam.cz, a.s. ने Creative Commons Attribution-ShareAlike 4.0 के तहत लाइसेंस दिया है। [5]
- 23 नवंबर 2026 तक, IndexNow JSON वाले एक HTTP POST अनुरोध में अधिकतम 10,000 URL स्वीकार करता था। [2][3]
- 23 नवंबर 2026 तक, IndexNow API कुंजी की लंबाई 8 से 128 वर्ण होनी चाहिए थी और उसमें छोटे अक्षर, बड़े अक्षर, अंक और हाइफ़न इस्तेमाल किए जा सकते थे। [2][3]
- 23 नवंबर 2026 तक, indexnow.org/searchengines.json में सात भाग लेने वाले एंडपॉइंट दर्ज थे: Bing, Yandex, Seznam, Naver, Yep, Internet Archive और Amazonbot। [4]
- 30 नवंबर 2021 को Cloudflare ने Crawler Hints में IndexNow के समर्थन की घोषणा की और Crawler Hints को अपने ग्राहकों के लिए निःशुल्क उपलब्ध कराया। [10]
- IndexNow एंडपॉइंट की HTTP 200 प्रतिक्रिया केवल भेजे गए URL की प्राप्ति की पुष्टि करती है। इससे क्रॉलिंग या इंडेक्सिंग की गारंटी नहीं मिलती। [2][3][7]

## समयरेखा

- 2021-10-18: Microsoft Bing और Yandex ने URL की सूचना देने वाले IndexNow प्रोटोकॉल की घोषणा की। [6]
- 2021-11-30: Cloudflare ने Crawler Hints में IndexNow का समर्थन जोड़ा और Crawler Hints को अपने सभी ग्राहकों के लिए निःशुल्क उपलब्ध कराया। [10]
- 2025-05-19: Microsoft Bing ने Shopify और Milestone Inc. में IndexNow के समर्थन की जानकारी दी और घोषणा की कि Amazon जून 2025 के मध्य में IndexNow अपनाना शुरू करने की योजना बना रहा था। [9]

## स्रोत

1. Home | IndexNow.org. IndexNow. https://www.indexnow.org/ (जांचा गया 2026-11-23; tier 3: official site)
2. Documentation | IndexNow.org. IndexNow. https://www.indexnow.org/documentation (जांचा गया 2026-11-23; tier 3: official site)
3. FAQ | IndexNow.org. IndexNow. https://www.indexnow.org/faq (जांचा गया 2026-11-23; tier 3: official site)
4. IndexNow Participating Search Engines JSON. IndexNow. https://www.indexnow.org/searchengines.json (जांचा गया 2026-11-23; tier 3: official site)
5. Terms | IndexNow.org. IndexNow. https://www.indexnow.org/terms (जांचा गया 2026-11-23; tier 3: official site)
6. IndexNow – Instantly Index your web content in Search Engines |.... Microsoft Bing Webmaster Blog. प्रकाशित 2021-10-18. https://blogs.bing.com/webmaster/2021/10/IndexNow-Instantly-Index-your-web-content-in-Search-Engines/ (जांचा गया 2026-11-23; tier 3: official site)
7. How to add IndexNow to your website | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow/getstarted (जांचा गया 2026-11-23; tier 3: official site)
8. Why IndexNow | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow (जांचा गया 2026-11-23; tier 3: official site)
9. IndexNow Drives Smarter and Faster Content Discovery | Bing.... Microsoft Bing Webmaster Blog. प्रकाशित 2025-05-19. https://blogs.bing.com/webmaster/2025/5/IndexNow-Drives-Smarter-and-Faster-Content-Discovery/ (जांचा गया 2026-11-23; tier 3: official site)
10. Cloudflare Supports IndexNow via one-click Integration | Bing.... Microsoft Bing Webmaster Blog. प्रकाशित 2021-11-30. https://blogs.bing.com/webmaster/2021/11/Cloudflare-Supports-IndexNow-via-one-click-Integration/ (जांचा गया 2026-11-23; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "IndexNow." संस्करण 7b251820, 2026-11-23. https://mimirwiki.com/hi/wiki/indexnow

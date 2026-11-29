---
title: "llama.cpp"
subtitle: "ggml-org द्वारा अनुरक्षित ओपन-सोर्स C/C++ इन्फरेंस इंजन, जो CPU और GPU हार्डवेयर पर स्थानीय रूप से बड़े भाषा मॉडल चलाने के लिए बनाया गया है"
canonical_url: https://mimirwiki.com/hi/wiki/llama-cpp
language: hi
page_class: entity
revision_sha256: 05ac569187067ef04377b0501895e720f3c15151566177e3aa13437e5d6ff99e
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/llama-cpp.md
  txt: https://mimirwiki.com/hi/wiki/llama-cpp.txt
  json: https://mimirwiki.com/hi/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/hi/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp ggml-org द्वारा अनुरक्षित एक ओपन-सोर्स C/C++ इन्फरेंस इंजन है, जो उपभोक्ता और वर्कस्टेशन हार्डवेयर पर बड़े भाषा मॉडल को स्थानीय रूप से चलाने के लिए बनाया गया है। 26 नवंबर 2026 को ggml-org ने Hugging Face पर AMD Ryzen और Radeon बेंचमार्क डैशबोर्ड जारी किया, जो मॉडलों, बिल्डों और क्वांटाइज़ेशन में शून्य संदर्भ गहराई से PP512 प्रॉम्प्ट प्रोसेसिंग और TG128 टोकन जनरेशन को अलग-अलग मापता है।

llama.cpp एक ओपन-सोर्स C और C++ इन्फरेंस इंजन है, जिसे ggml-org के तहत विकसित किया गया है। इसका उपयोग व्यक्तिगत कंप्यूटरों, वर्कस्टेशनों और GPU पर बड़े भाषा मॉडल को स्थानीय रूप से चलाने के लिए किया जाता है। इसमें मानकीकृत थ्रूपुट मापन के लिए `llama-bench` उपयोगिता शामिल है, और यह `llama-install.sh` के माध्यम से वितरित प्रीबिल्ट स्थानीय इंस्टॉलेशन तथा अलग Llama डेस्कटॉप एप्लिकेशन को शक्ति देता है। 26 नवंबर 2026 को ggml-org ने Hugging Face पर AMD Ryzen और Radeon के लिए एक सार्वजनिक बेंचमार्क डैशबोर्ड लॉन्च किया, जो मॉडलों, बिल्डों और क्वांटाइज़ेशन में प्रॉम्प्ट प्रोसेसिंग (PP512) और टोकन जनरेशन (TG128) के थ्रूपुट को अलग-अलग ट्रैक करता है।

**अन्य नाम:** llama.cpp, 라마닷시피피

## मुख्य तथ्य

- **मेंटेनर / रिपॉज़िटरी:** ggml-org (github.com/ggml-org/llama.cpp) (स्थिति 2026-11-28) [3]
- **इम्प्लीमेंटेशन भाषा:** C / C++ (स्थिति 2026-11-28) [3]
- **AMD बेंचमार्क डैशबोर्ड लॉन्च:** 26 नवंबर 2026 (Radeon 8060S gfx1151 और Radeon AI Pro R9700S gfx1201) (स्थिति 2026-11-26) [1]
- **मुख्य बेंचमार्क मेट्रिक्स:** PP512 (512 इनपुट टोकन, बिना जनरेशन) और TG128 (128 आउटपुट टोकन, गहराई 0) (स्थिति 2026-11-26) [1]

## बुनियादी जानकारी

- **सॉफ़्टवेयर प्रकार:** ओपन-सोर्स स्थानीय LLM इन्फरेंस इंजन [3]
- **संगठन:** ggml-org [3]
- **प्रोग्रामिंग भाषाएँ:** C और C++ [3]
- **बेंचमार्किंग टूल:** llama-bench [4]
- **AMD डैशबोर्ड हार्डवेयर (नवंबर 2026):** Radeon 8060S (gfx1151) और Radeon AI Pro R9700S (gfx1201) [1]
- **संबंधित डेस्कटॉप ऐप:** Llama ऐप (llama-install.sh के माध्यम से वितरित) [6]

## llama.cpp आर्किटेक्चर और स्थानीय इन्फरेंस इकोसिस्टम

llama.cpp एक ओपन-सोर्स C/C++ प्रोजेक्ट है, जो `ggml-org` के तहत होस्ट किया गया है और यह क्लाउड APIs पर निर्भर हुए बिना स्थानीय हार्डवेयर पर बड़े भाषा मॉडल का इन्फरेंस संभव बनाता है।[3] मुख्य इन्फरेंस इंजन के साथ, रिपॉज़िटरी `llama-bench` भी बनाए रखती है, जो क्वांटाइज़ेशन फ़ॉर्मेट और हार्डवेयर बैकएंड में दोहराए जा सकने योग्य कमांड-लाइन बेंचमार्किंग के लिए है।[4] प्रीबिल्ट बाइनरी `llama-install.sh` के माध्यम से पैकेज की जाती हैं, जो अलग `llama.app` स्थानीय डेस्कटॉप एप्लिकेशन को भी आधार देता है।[1][6]

## PP512 प्रॉम्प्ट प्रोसेसिंग और TG128 टोकन जनरेशन को अलग-अलग कैसे मापा जाता है

26 नवंबर 2026 को ggml-org ने Hugging Face Spaces पर llama.cpp x AMD Benchmark डैशबोर्ड जारी किया, जो AMD Ryzen और Radeon हार्डवेयर पर समय के साथ स्थानीय इन्फरेंस प्रदर्शन को ट्रैक करता है। शुरुआत में इसमें Radeon 8060S (`gfx1151`) और Radeon AI Pro R9700S (`gfx1201`) शामिल हैं।[1][2] प्रदर्शन को एक ही स्कोर में समेटने के बजाय, डैशबोर्ड दो अलग वर्कलोड को टोकन प्रति सेकंड (औसत थ्रूपुट, `avg_ts`) में दिखाता है, और दोनों शून्य संदर्भ गहराई (`n_depth=0`) से शुरू होते हैं:[1]

| बेंचमार्क मेट्रिक | मापा गया वर्कलोड | शुरुआती संदर्भ गहराई | क्या संकेत देता है |
| --- | --- | --- | --- |
| PP512 | बिना टेक्स्ट जनरेशन के 512 इनपुट टोकन प्रोसेस करना | 0 (`n_depth=0`) | प्रॉम्प्ट इनजेशन / प्रीफ़िल गति |
| TG128 | पहले से मौजूद संदर्भ के बिना 128 आउटपुट टोकन जनरेट करना | 0 (`n_depth=0`) | ऑटोरिग्रेसिव डिकोडिंग गति |
| Context scaling टैब | संदर्भ लंबाई बढ़ने पर टोकन जनरेशन थ्रूपुट | बढ़ता संदर्भ | लंबे संदर्भों पर मेमोरी-बैंडविड्थ का प्रभाव |

उपयोगकर्ता परिणामों को हार्डवेयर, मॉडल, llama.cpp बिल्ड और क्वांटाइज़ेशन फ़ॉर्मेट के आधार पर फ़िल्टर कर सकते हैं।[1][2]

## सार्वजनिक साप्ताहिक बेंचमार्क वर्कफ़्लो

ggml-org अंतर्निहित बेंचमार्क परिणाम और स्वचालित GitHub Actions वर्कफ़्लो दोनों प्रकाशित करता है (जैसे `llama-install.sh` में `bench-gfx1151.yml`), जो प्रीबिल्ट बाइनरी पर `llama-bench` का उपयोग करके साप्ताहिक रूप से चलते हैं।[1][5] वर्कफ़्लो सार्वजनिक होने से डेवलपर्स यह सत्यापित कर सकते हैं कि कर्नल, बिल्ड और मॉडल अपडेट समय के साथ AMD स्थानीय इन्फरेंस थ्रूपुट को कैसे प्रभावित करते हैं।[1]

## नवंबर 2026 तक बेंचमार्क संख्याओं की सीमाएँ

28 नवंबर 2026 तक, AMD डैशबोर्ड के थ्रूपुट आंकड़े विशिष्ट संदर्भ हार्डवेयर पर नियंत्रित शून्य-गहराई और संदर्भ-स्केलिंग परीक्षण कॉन्फ़िगरेशन को दर्शाते हैं, न कि किसी व्यक्तिगत उपयोगकर्ता के डिवाइस या वास्तविक एप्लिकेशन सेटअप पर गारंटीकृत गति को।[1] इसके अलावा, टोकन-प्रति-सेकंड थ्रूपुट केवल निष्पादन गति मापता है और मॉडल के उत्तरों की सटीकता या गुणवत्ता का मूल्यांकन नहीं कर सकता।[1][4]

## अक्सर पूछे जाने वाले प्रश्न

### llama.cpp क्या है?

llama.cpp ggml-org द्वारा अनुरक्षित एक ओपन-सोर्स C/C++ इन्फरेंस इंजन है, जो उपभोक्ता और वर्कस्टेशन CPU तथा GPU पर बड़े भाषा मॉडल को स्थानीय रूप से चलाने के लिए बनाया गया है। [3]

### प्रॉम्प्ट प्रोसेसिंग और रिस्पॉन्स जनरेशन की गति अलग-अलग कैसे मापी जाती है?

ggml-org के 26 नवंबर 2026 के AMD बेंचमार्क डैशबोर्ड में PP512 बिना जनरेशन के 512 इनपुट टोकन प्रोसेस करने को मापता है, जबकि TG128 पहले के संदर्भ के बिना 128 आउटपुट टोकन जनरेट करने को मापता है। दोनों शून्य संदर्भ गहराई से शुरू होते हैं और औसत टोकन प्रति सेकंड दिखाते हैं, जबकि एक अलग Context scaling टैब संदर्भ बढ़ने के साथ जनरेशन गति को ट्रैक करता है। [1][2]

### बेंचमार्क डैशबोर्ड के लॉन्च में कौन-से AMD GPU शामिल थे?

Hugging Face डैशबोर्ड पर शुरुआती हार्डवेयर विकल्प AMD Radeon 8060S (gfx1151) और Radeon AI Pro R9700S (gfx1201) हैं, जिनका सार्वजनिक GitHub वर्कफ़्लो के माध्यम से साप्ताहिक परीक्षण होता है। [1][5]

### क्या उच्च टोकन-प्रति-सेकंड स्कोर का मतलब बेहतर उत्तर गुणवत्ता है?

नहीं। PP512 और TG128 विशिष्ट हार्डवेयर, बिल्ड और क्वांटाइज़ेशन सेटिंग्स के तहत निष्पादन थ्रूपुट मापते हैं; वे मॉडल की तर्क-क्षमता या आउटपुट गुणवत्ता नहीं मापते। [1][4]

## उद्धृत करने योग्य वाक्य

- 26 नवंबर 2026 को ggml-org ने Hugging Face पर llama.cpp x AMD Benchmark डैशबोर्ड लॉन्च किया, जिसमें Radeon 8060S (gfx1151) और Radeon AI Pro R9700S (gfx1201) शामिल हैं। [1][2]
- AMD बेंचमार्क डैशबोर्ड PP512 (बिना जनरेशन के 512 इनपुट टोकन प्रोसेस करना) और TG128 (पहले के संदर्भ के बिना 128 टोकन जनरेट करना) को अलग करता है, और दोनों शून्य संदर्भ गहराई से शुरू होते हैं। [1]
- ggml-org llama-install.sh के माध्यम से वितरित प्रीबिल्ट बाइनरी पर साप्ताहिक सार्वजनिक बेंचमार्क वर्कफ़्लो चलाता है, जो llama.app के पीछे का इंस्टॉलेशन प्रोजेक्ट है। [1][5][6]
- llama.cpp, ggml-org के तहत C और C++ में अनुरक्षित है और इसमें llama-bench बेंचमार्किंग उपयोगिता शामिल है। [3][4]

## समयरेखा

- 2026-11-26: ggml-org ने AMD Ryzen और Radeon हार्डवेयर के लिए Hugging Face पर llama.cpp x AMD Benchmark सार्वजनिक डैशबोर्ड लॉन्च किया। [1][2]

## स्रोत

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). प्रकाशित 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (जांचा गया 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (जांचा गया 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (जांचा गया 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (जांचा गया 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (जांचा गया 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (जांचा गया 2026-11-28; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "llama.cpp." संस्करण 05ac5691, 2026-11-28. https://mimirwiki.com/hi/wiki/llama-cpp

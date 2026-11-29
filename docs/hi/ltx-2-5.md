---
title: "LTX-2.5"
subtitle: "Lightricks का ऑडियो-वीडियो जनरेटिव मॉडल परिवार, जो होस्ट किए गए API, खुले मॉडल वेट्स और ComfyUI के ज़रिए 4K तक के मल्टी-शॉट वीडियो बनाने की सुविधा देता है"
canonical_url: https://mimirwiki.com/hi/wiki/ltx-2-5
language: hi
page_class: entity
revision_sha256: 8b60ffacb0cb17321b810d5bd0d2fb778013774c3eafb68059a86ec4769c0d59
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/hi/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/hi/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/hi/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 में डिफ्यूज़न वीडियो डिकोडर (Diffusion Video Decoder) और अंतर्निहित मल्टी-शॉट दृश्य निर्माण है, जो शॉट बदलने पर भी पात्रों और आवाज़ों में निरंतरता बनाए रखता है। यह टेक्स्ट, छवि या ऑडियो से पाँच पक्षानुपातों (16:9, 9:16, 1:1, 3:2 और 2:3) में 4K तक का वीडियो बना सकता है। Lightricks, ComfyUI और LTX-Desktop वर्कफ़्लो के साथ LTX-2.x Community License के तहत खुले मॉडल वेट्स उपलब्ध कराती है। Hugging Face की 27 नवंबर 2026 की तकनीकी पोस्ट में AWS Trainium3 इंस्टेंस के आधे संसाधनों से 10 सेकंड की ऑडियो-वीडियो क्लिप 22 से 23 सेकंड में बनाकर दिखाई गई।

LTX-2.5, Lightricks द्वारा विकसित जनरेटिव AI मॉडलों का एक परिवार है, जो समकालिक वीडियो और ऑडियो बनाता है। यह होस्ट किए गए API के दो संस्करणों (ltx-2-5-fast और ltx-2-5-pro), Hugging Face पर खुले मॉडल वेट्स वाले चेकपॉइंट और स्थानीय वर्कफ़्लो के साथ एकीकरण के ज़रिए उपलब्ध है।

**अन्य नाम:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## मुख्य तथ्य

- **डेवलपर और लाइसेंस:** Lightricks। खुले मॉडल वेट्स Hugging Face पर ltx-2.x-community-license-agreement के तहत उपलब्ध हैं। (स्थिति 2026-11-29) [2]
- **होस्ट किए गए API के संस्करण:** `ltx-2-5-fast` (अधिक गति और कम लागत) और `ltx-2-5-pro` (उच्च दृश्य गुणवत्ता), 4K तक (स्थिति 2026-11-29) [1]
- **प्रमुख क्षमताएँ:** समकालिक ऑडियो-वीडियो निर्माण, डिफ्यूज़न वीडियो डिकोडर, अंतर्निहित मल्टी-शॉट दृश्य और टेक्स्ट, छवि या ऑडियो से वीडियो निर्माण (स्थिति 2026-11-29) [1]
- **AWS Trainium3 बेंचमार्क (27 नवंबर 2026):** मॉडल लोड होने के बाद, Hugging Face की इंजीनियरिंग टीम ने `trn3.48xlarge` मशीन (64 NeuronCores) के आधे संसाधनों का उपयोग करके 10 सेकंड की ऑडियो-वीडियो क्लिप 22 से 23 सेकंड में बनाई। (स्थिति 2026-11-29) [3]

## बुनियादी जानकारी

- **मॉडल परिवार:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, खुले मॉडल वेट्स) [1]
- **डेवलपर:** Lightricks [2]
- **इनपुट और आउटपुट के प्रकार:** टेक्स्ट, छवि, ऑडियो या वीडियो से समकालिक ऑडियो-वीडियो [2]
- **समर्थित पक्षानुपात:** 16:9, 9:16, 1:1, 3:2, 2:3 (4K तक) [1]
- **खुले मॉडल वेट्स की रिपॉज़िटरी:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **लाइसेंस (खुले मॉडल वेट्स):** ltx-2.x-community-license-agreement [2]

## मॉडल की संरचना, संस्करण और मल्टी-शॉट क्षमताएँ

**LTX-2.5** एक साथ वीडियो और ऑडियो बनाने वाला Lightricks का जनरेटिव मॉडल परिवार है। इसमें **डिफ्यूज़न वीडियो डिकोडर (Diffusion Video Decoder)**, मॉडल डिस्टिलेशन से तैयार एक उन्नत मॉडल और **अंतर्निहित मल्टी-शॉट निर्माण** की सुविधा है। यह सुविधा एक ही बार में कई जुड़े हुए शॉट बनाती है और शॉट बदलने पर भी पात्रों, प्रकाश व्यवस्था, दृश्य शैली और आवाज़ में निरंतरता बनाए रखती है [1][2]।

Lightricks के होस्ट किए गए API के दस्तावेज़ों के अनुसार, LTX-2.5 दो स्तरों पर उपलब्ध है [1][5]: - **`ltx-2-5-fast`**: अधिक गति और कम लागत के लिए अनुकूलित। यह 720p और 1080p में 24/25 FPS पर 6 से 20 सेकंड और 48/50 FPS पर 6 से 10 सेकंड के वीडियो का समर्थन करता है। इसमें 4K तक के उच्च रिज़ॉल्यूशन भी उपलब्ध हैं [1]। - **`ltx-2-5-pro`**: क्षैतिज, ऊर्ध्वाधर और वर्गाकार फ़्रेम के पक्षानुपातों (`16:9`, `9:16`, `1:1`, `3:2` और `2:3`) में 4K तक की उच्च दृश्य गुणवत्ता के लिए बनाया गया है [1]।

दोनों संस्करण टेक्स्ट, छवि और ऑडियो से वीडियो बनाने के वर्कफ़्लो का समर्थन करते हैं। ऑडियो से वीडियो बनाने पर आउटपुट की अवधि इनपुट ऑडियो की अवधि के बराबर होती है [1]।

## खुले मॉडल वेट्स, ComfyUI और LTX-Desktop के ज़रिए वितरण

होस्ट किए गए LTX API और उसकी परिवर्तन-सूची से अलग, Lightricks **Hugging Face** पर **LTX-2.5** के खुले मॉडल वेट्स वाले चेकपॉइंट (`Lightricks/LTX-2.5`, टैग `arxiv:2601.03233`) `ltx-2.x-community-license-agreement` के तहत उपलब्ध कराती है। इनमें टेक्स्ट, छवि, ऑडियो और वीडियो को इनपुट बनाकर सामग्री तैयार करने वाली पाइपलाइन शामिल हैं [2][4][5]।

LTX-2.5 को स्थानीय मशीन या अपने सर्वर पर चलाने वाले डेवलपर Lightricks के ओपन-सोर्स LTX दस्तावेज़, **ComfyUI-LTXVideo** के संस्करण 2.5 के लिए दिए गए उदाहरण वर्कफ़्लो और **LTX-Desktop** के मॉडल तथा LoRA संबंधी दस्तावेज़ इस्तेमाल कर सकते हैं [4][6][7]।

## AWS Trainium3 पर LTX-2.5 चलाने का अध्ययन, नवंबर 2026

**27 नवंबर 2026** को Hugging Face के इंजीनियरों डेविड कोरवॉयज़ियर (David Corvoysier), जिंग्या हुआंग (Jingya Huang) और सायक पॉल (Sayak Paul) ने एक तकनीकी ब्लॉग पोस्ट (*Taking Trainium3 to the Track: Generating Videos with LTX-2.5*) प्रकाशित की। इसमें उन्होंने बताया कि LTX-2.5 को AWS **Trainium3** इंस्टेंस (`trn3.48xlarge`, जिसमें 64 NeuronCores हैं) पर चलाने के लिए उन्होंने उसे कैसे अनुकूलित किया और उसका प्रदर्शन कैसे सुधारा [3]।

पोस्ट के अनुसार, पाइपलाइन को अनुकूलित करने और मॉडलों को मेमोरी में लोड करने के बाद, टीम ने `trn3.48xlarge` मशीन के आधे संसाधनों का उपयोग करके **समकालिक ध्वनि वाली 10 सेकंड की वीडियो क्लिप 22 से 23 सेकंड में** बनाई [3]। यह तकनीकी प्रदर्शन विशेष एक्सेलरेटर पर खुले मॉडल वेट्स वाले LTX-2.5 के संचालन का उदाहरण है। होस्ट किए गए Lightricks API के मूल्य निर्धारण स्तर अलग हैं [1][3]।

## उपयोग के तरीकों की तुलना और अपुष्ट बेंचमार्क

उपयोगकर्ताओं के लिए इन तीन वितरण मार्गों की सुविधाएँ और सीमाएँ अलग-अलग हैं। **होस्ट किया गया LTX API** (`ltx-2-5-fast`/`pro`) प्रबंधित एंडपॉइंट देता है और बुनियादी ढाँचे का संचालन सेवा प्रदाता संभालता है। **खुले मॉडल वेट्स** (`Lightricks/LTX-2.5`, ComfyUI, LTX-Desktop) सामुदायिक लाइसेंस के तहत स्थानीय मशीन या अपने सर्वर पर मॉडल को अनुकूलित करने और LoRA इस्तेमाल करने की सुविधा देते हैं। **AWS Trainium3** अध्ययन समर्पित क्लाउड एक्सेलरेटर पर मॉडल चलाने का तकनीकी प्रदर्शन है [1][2][3][6][7]।

29 नवंबर 2026 तक, LTX-2.5 चलाते समय समान परिस्थितियों में Trainium3 और प्रतिस्पर्धी GPU एक्सेलरेटर की तुलना करने वाले स्वतंत्र बेंचमार्क, अलग-अलग संस्करणों के बीच संगतता की पूरी तालिकाएँ और वास्तविक उत्पादन परिवेश में सेवा की लागत की तुलनाएँ अपुष्ट थीं [3][5]।

## अक्सर पूछे जाने वाले प्रश्न

### LTX-2.5 के होस्ट किए गए API, खुले मॉडल वेट्स और AWS Trainium3 के अध्ययन में क्या अंतर है?

होस्ट किया गया API प्रबंधित ltx-2-5-fast और ltx-2-5-pro एंडपॉइंट देता है, जिनसे 4K तक का वीडियो बनाया जा सकता है। Hugging Face के खुले मॉडल वेट्स (ltx-2.x-community-license-agreement के तहत) अपने सर्वर पर Python, ComfyUI और LTX-Desktop वर्कफ़्लो चलाने की सुविधा देते हैं। Hugging Face की 27 नवंबर 2026 की Trainium3 ब्लॉग पोस्ट विशेष एक्सेलरेटर पर मॉडल चलाने का अध्ययन है। [1][2][3][6][7]

### LTX-2.5 में अंतर्निहित मल्टी-शॉट निर्माण क्या है?

Lightricks के दस्तावेज़ों के अनुसार, इस सुविधा से LTX-2.5 एक ही बार में कई जुड़े हुए कैमरा शॉट बना सकता है। शॉट बदलने पर भी पात्रों, दृश्य की प्रकाश व्यवस्था, दृश्य शैली और आवाज़ में निरंतरता बनी रहती है। [1]

### AWS Trainium3 पर LTX-2.5 चलाने के बारे में Hugging Face ने क्या बताया?

27 नवंबर 2026 की एक पोस्ट में Hugging Face के इंजीनियरों ने बताया कि मॉडल लोड होने के बाद उन्होंने AWS trn3.48xlarge मशीन (64 NeuronCores) के आधे संसाधनों का उपयोग करके समकालिक ऑडियो वाली 10 सेकंड की LTX-2.5 क्लिप 22 से 23 सेकंड में बनाई। [3]

### Hugging Face पर खुले मॉडल वेट्स वाली LTX-2.5 रिपॉज़िटरी पर कौन-सा लाइसेंस लागू होता है?

Hugging Face पर Lightricks/LTX-2.5 रिपॉज़िटरी ltx-2.x-community-license-agreement के तहत उपलब्ध है। [2][4]

## उद्धृत करने योग्य वाक्य

- Lightricks के LTX-2.5 के होस्ट किए गए API संस्करण ltx-2-5-fast और ltx-2-5-pro पाँच पक्षानुपातों में 4K तक के समकालिक ऑडियो-वीडियो आउटपुट और अंतर्निहित मल्टी-शॉट दृश्यों का समर्थन करते हैं। [1][5]
- LTX-2.5 के खुले मॉडल वेट्स वाले चेकपॉइंट Hugging Face (Lightricks/LTX-2.5) पर ltx-2.x-community-license-agreement के तहत प्रकाशित हैं। इनके साथ ओपन-सोर्स दस्तावेज़, ComfyUI 2.5 वर्कफ़्लो और LTX-Desktop के मॉडल तथा LoRA संबंधी दस्तावेज़ भी उपलब्ध हैं। [2][4][6][7]
- 27 नवंबर 2026 को Hugging Face के इंजीनियरों ने बताया कि मॉडल लोड करने के बाद उन्होंने AWS Trainium3 के trn3.48xlarge इंस्टेंस (64 NeuronCores) के आधे संसाधनों पर 10 सेकंड की LTX-2.5 ऑडियो-वीडियो क्लिप 22 से 23 सेकंड में बनाई। [3]
- 29 नवंबर 2026 तक LTX-2.5 के लिए अलग-अलग एक्सेलरेटर की तुलना करने वाले स्वतंत्र बेंचमार्क, संस्करणों के बीच पूरी संगतता और वास्तविक उपयोग में सेवा की लागत की तुलनाएँ अपुष्ट थीं। [3][5]

## समयरेखा

- 2026-11-27: Hugging Face के इंजीनियर एक तकनीकी पोस्ट प्रकाशित करते हैं, जिसमें वे AWS Trainium3 के trn3.48xlarge इंस्टेंस के आधे संसाधनों का उपयोग करके 10 सेकंड की LTX-2.5 ऑडियो-वीडियो क्लिप 22 से 23 सेकंड में बनाकर दिखाते हैं। [3]

## स्रोत

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (जांचा गया 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (जांचा गया 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. प्रकाशित 2026-11-27. https://huggingface.co/blog/video-trainium3 (जांचा गया 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (जांचा गया 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (जांचा गया 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (जांचा गया 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (जांचा गया 2026-11-29; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "LTX-2.5." संस्करण 8b60ffac, 2026-11-29. https://mimirwiki.com/hi/wiki/ltx-2-5

---
title: "MAI-Transcribe-2.5"
subtitle: "Microsoft AI द्वारा आंतरिक रूप से विकसित बहुभाषी वाक्-से-पाठ मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
language: hi
page_class: entity
revision_sha256: 44ec794ceebe8a68e7ddc279f11fd6285d6c7f40e27126a77073d7383c0a502d
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 Microsoft AI द्वारा आंतरिक रूप से विकसित बहुभाषी स्वचालित वाक् पहचान (ASR) मॉडल है और MAI-Transcribe-2 का उत्तराधिकारी है। 1 दिसंबर 2026 के मॉडल कार्ड के अनुसार, यह 65 भाषाओं का समर्थन करता है और इसमें स्वचालित भाषा पहचान, वक्ताओं की अलग-अलग पहचान (स्पीकर डायरीज़ेशन), शब्द-स्तरीय टाइमस्टैम्प और 10,000 शब्दों तक को प्राथमिकता देने की सुविधा है। Microsoft के 21 भाषाओं वाले बेंचमार्क में इसकी औसत शब्द त्रुटि दर (WER) 7.45% रही। OpenRouter ने 3 दिसंबर 2026 को इसका API $0.10 प्रति घंटे की दर पर सूचीबद्ध किया और 60 भाषाओं का समर्थन बताया।

MAI-Transcribe-2.5 एक बहुभाषी स्वचालित वाक् पहचान (ASR) मॉडल है, जिसे Microsoft AI ने MAI-Transcribe-2 के उत्तराधिकारी के रूप में आंतरिक रूप से विकसित किया।

**अन्य नाम:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## मुख्य तथ्य

- **विकासकर्ता:** Microsoft AI [1]
- **मॉडल कार्ड की तारीख:** 1 दिसंबर 2026 [1]
- **OpenRouter पर उपलब्धता:** 3 दिसंबर 2026 ($0.10 प्रति घंटा) [2]
- **भाषाएँ:** 65 (मॉडल कार्ड) / 60 (OpenRouter की सूची) [1]
- **21 भाषाओं में औसत WER:** 7.45% (MAI-Transcribe-2 के लिए 9.50%) [1]
- **प्राथमिकता दिए जाने वाले शब्दों की सीमा:** 10,000 शब्दों तक [1]

## बुनियादी जानकारी

- **श्रेणी:** वाक्-से-पाठ (ASR) एआई मॉडल [1]
- **पूर्ववर्ती मॉडल:** MAI-Transcribe-2 [1]
- **प्रमुख सुविधाएँ:** वक्ताओं की अलग-अलग पहचान, शब्द-स्तरीय टाइमस्टैम्प, Verbatim और Clean लिप्यंतरण शैलियाँ [2]
- **21 भाषाओं में औसत रैंक:** 1.05 (Microsoft का आंतरिक बेंचमार्क) [1]
- **लंबे ऑडियो पर गति:** 10 गुना तक तेज़ इन्फ़रेंस (मॉडल कार्ड) [1]
- **मॉडल वेट की सार्वजनिक उपलब्धता:** जारी नहीं किए गए (API मॉडल) [2]

## परिचय और प्रमुख क्षमताएँ

MAI-Transcribe-2.5 एक स्वामित्व वाला वाक्-से-पाठ (STT) मॉडल है। Microsoft AI ने इसे कैप्शन तैयार करने, बैठकों का लिप्यंतरण करने, सुगम्यता के उपकरणों, कॉल विश्लेषण, सामग्री संबंधी कार्यप्रवाहों और वॉइस एजेंटों के लिए आंतरिक रूप से विकसित किया।[1] 1 दिसंबर 2026 के मॉडल कार्ड के अनुसार, बेंचमार्क में शामिल सभी भाषाओं में इसकी त्रुटि दर MAI-Transcribe-2 से कम है और लंबे ऑडियो पर इसका इन्फ़रेंस 10 गुना तक तेज़ है।[1]

इसकी प्रमुख सुविधाओं में बहुभाषी रिकॉर्डिंग में स्वचालित भाषा पहचान, बेहतर स्पीकर डायरीज़ेशन (किस वक्ता ने कब बोला, यह पहचानकर उसके हिस्सों को चिह्नित करना), शब्द-स्तरीय टाइमस्टैम्प और Verbatim तथा Clean लिप्यंतरण शैलियों में से चुनने का विकल्प शामिल है। यह लिप्यंतरण में 10,000 तक क्षेत्र-विशिष्ट शब्दों को प्राथमिकता दे सकता है, जैसे उत्पाद कैटलॉग, ग्राहक सूचियों या नैदानिक शब्दावलियों में इस्तेमाल होने वाले शब्द।[1][2]

## सटीकता के बेंचमार्क और मूल्यांकन का संदर्भ

मॉडल कार्ड में दिए गए Microsoft AI के 21 भाषाओं वाले सटीकता बेंचमार्क में MAI-Transcribe-2.5 ने 1.05 की औसत रैंक और 7.45% की औसत शब्द त्रुटि दर (WER) हासिल की। WER संदर्भ पाठ के शब्दों की कुल संख्या के अनुपात में गलत प्रतिस्थापन, छूटे हुए शब्द और अतिरिक्त जोड़े गए शब्दों का प्रतिशत है। MAI-Transcribe-2 की 9.50% औसत WER की तुलना में यह लगभग 22% कम त्रुटियाँ दर्शाता है।[1]

Hugging Face और Artificial Analysis की स्वतंत्र ASR मूल्यांकन मार्गदर्शिकाएँ बताती हैं कि WER और स्पीकर डायरीज़ेशन के नतीजे परीक्षण डेटासेट, ऑडियो की परिस्थितियों, पाठ के मानकीकरण और संबंधित क्षेत्र की शब्दावली पर काफी निर्भर करते हैं।[4][5] 4 दिसंबर 2026 तक, Microsoft के आंतरिक बेंचमार्क के आँकड़े स्वयं कंपनी के दावे हैं। स्वतंत्र तृतीय-पक्ष रैंकिंग में प्रकाशित मूल्यांकन Microsoft के अपने 21 भाषाओं वाले परीक्षण से अलग हैं।[1][6]

## API की उपलब्धता और भाषाओं की संख्या में अंतर

3 दिसंबर 2026 को MAI-Transcribe 2.5, मॉडल आईडी microsoft/mai-transcribe-2.5 के तहत, OpenRouter पर प्रति घंटे के ऑडियो के लिए $0.10 की सूचीबद्ध दर पर उपलब्ध हुआ।[2][3] OpenRouter पर डेवलपर verbose_json और timestamp_granularities के ज़रिए ऑडियो खंडों और शब्दों के टाइमस्टैम्प माँग सकते हैं, provider.options.azure.diarization.enabled से स्पीकर डायरीज़ेशन सक्रिय कर सकते हैं, provider.options.azure.phraseList.phrases के ज़रिए वाक्यांशों की सूचियाँ दे सकते हैं और transcribeStyle से Verbatim या Clean आउटपुट चुन सकते हैं।[2]

दोनों मंचों के दस्तावेज़ों में भाषाओं की संख्या अलग है। Microsoft का आधिकारिक मॉडल कार्ड, जिसे 1 दिसंबर 2026 को अद्यतन किया गया, 65 भाषाओं का समर्थन बताता है। OpenRouter का मॉडल पृष्ठ 60 भाषाएँ सूचीबद्ध करता है।[1][2] मॉडल की संरचना, पैरामीटरों की संख्या और प्रशिक्षण डेटासेट की संरचना सार्वजनिक नहीं की गई है।[1]

## उपयोग और अप्रकाशित तकनीकी विवरण

Microsoft AI, MAI-Transcribe-2.5 को व्यावहारिक उपयोग के लिए प्रस्तुत करता है। इनमें वीडियो कैप्शन, बैठकों के नोट्स, सुगम्यता के उपकरण, ग्राहक सहायता कॉल का विश्लेषण और रियल-टाइम या बैच में चलने वाले वॉइस एजेंट कार्यप्रवाह शामिल हैं।[1][2] मिली-जुली भाषाओं वाली बातचीत में एक भाषा से दूसरी भाषा में जाने (कोड-स्विचिंग) और 10,000 शब्दों तक की वाक्यांश सूचियों का समर्थन संगठनों की विशिष्ट शब्दावली को अधिक सटीकता से दर्ज करने के लिए है।[1][2]

4 दिसंबर 2026 तक, Microsoft ने मॉडल वेट, पैरामीटरों की संख्या या प्रशिक्षण कॉर्पस का विवरण जारी नहीं किया है। OpenRouter पर $0.10 प्रति घंटे की सूचीबद्ध दर के अलावा, Azure Foundry के सीधे उपयोग की मूल्य श्रेणियाँ भी सार्वजनिक नहीं की गई हैं।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### MAI-Transcribe-2.5 कितनी भाषाओं का समर्थन करता है?

Microsoft AI के 1 दिसंबर 2026 के मॉडल कार्ड के अनुसार, यह स्वचालित भाषा पहचान के साथ 65 भाषाओं का समर्थन करता है। OpenRouter की सूची में 60 भाषाएँ बताई गई हैं। [1][2]

### सटीकता में MAI-Transcribe-2.5 की तुलना MAI-Transcribe-2 से कैसे होती है?

Microsoft AI के 21 भाषाओं वाले बेंचमार्क में MAI-Transcribe-2.5 की औसत WER 7.45% और MAI-Transcribe-2 की 9.50% रही। यह लगभग 22% कम त्रुटियों के बराबर है। [1]

### API का शुल्क क्या है और स्पीकर डायरीज़ेशन या शब्दों को प्राथमिकता देने की सुविधा कैसे सक्रिय की जाती है?

OpenRouter पर मॉडल की सूचीबद्ध दर $0.10 प्रति घंटा है। provider.options.azure के पैरामीटरों के ज़रिए स्पीकर डायरीज़ेशन सक्रिय किया जा सकता है, 10,000 शब्दों तक की वाक्यांश सूचियाँ दी जा सकती हैं और Verbatim या Clean लिप्यंतरण शैली चुनी जा सकती है। [2]

### क्या MAI-Transcribe-2.5 के मॉडल वेट या उसकी संरचना के विनिर्देश सार्वजनिक हैं?

नहीं। 4 दिसंबर 2026 तक, MAI-Transcribe-2.5 एक स्वामित्व वाला API मॉडल है और Microsoft AI ने इसके वेट, पैरामीटरों की संख्या या प्रशिक्षण डेटासेट की संरचना सार्वजनिक नहीं की है। [1][2]

## उद्धृत करने योग्य वाक्य

- Microsoft AI के 1 दिसंबर 2026 के मॉडल कार्ड के अनुसार, MAI-Transcribe-2.5 में 65 भाषाओं, स्पीकर डायरीज़ेशन, शब्द-स्तरीय टाइमस्टैम्प और 10,000 शब्दों तक को प्राथमिकता देने की सुविधा का समर्थन है। [1]
- Microsoft के 21 भाषाओं वाले बेंचमार्क में MAI-Transcribe-2.5 की औसत WER 7.45% और औसत रैंक 1.05 रही। MAI-Transcribe-2 की 9.50% औसत WER की तुलना में यह लगभग 22% कम त्रुटियाँ दर्शाता है। [1]
- OpenRouter ने 3 दिसंबर 2026 को microsoft/mai-transcribe-2.5 को $0.10 प्रति घंटे की दर पर सूचीबद्ध किया और 60 भाषाओं का समर्थन बताया। Microsoft के मॉडल कार्ड में 65 भाषाएँ बताई गई हैं। [1][2]
- Hugging Face और Artificial Analysis की स्वतंत्र ASR मार्गदर्शिकाओं के अनुसार, WER और स्पीकर डायरीज़ेशन की सटीकता में डेटासेट और मूल्यांकन पद्धति के अनुसार काफी अंतर होता है। [4][5]

## समयरेखा

- 2026-12-01: Microsoft AI ने MAI-Transcribe-2.5 का मॉडल कार्ड अद्यतन किया, जिसमें 65 भाषाओं के समर्थन और 7.45% औसत WER का विवरण दिया गया। [1]
- 2026-12-03: OpenRouter ने microsoft/mai-transcribe-2.5 को Azure प्रदाता के विकल्पों के साथ $0.10 प्रति घंटे की दर पर सूचीबद्ध किया। [2][3]

## स्रोत

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. प्रकाशित 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (जांचा गया 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. प्रकाशित 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (जांचा गया 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. प्रकाशित 2026-12-03. https://openrouter.ai/microsoft/ (जांचा गया 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. प्रकाशित 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (जांचा गया 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. प्रकाशित 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (जांचा गया 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. प्रकाशित 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (जांचा गया 2026-12-04; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "MAI-Transcribe-2.5." संस्करण 44ec794c, 2026-12-04. https://mimirwiki.com/hi/wiki/mai-transcribe-2-5

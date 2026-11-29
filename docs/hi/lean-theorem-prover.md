---
title: "Lean (प्रमेय सिद्धकर्ता)"
subtitle: "ओपन-सोर्स फ़ंक्शनल प्रोग्रामिंग भाषा और इंटरैक्टिव प्रूफ़ असिस्टेंट (Lean 4)"
canonical_url: https://mimirwiki.com/hi/wiki/lean-theorem-prover
language: hi
page_class: entity
revision_sha256: a4981e9ac9d59406a22fcc0cb126a107862d67156bde92927fcdcbc5b55498ad
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/hi/wiki/lean-theorem-prover.md
  txt: https://mimirwiki.com/hi/wiki/lean-theorem-prover.txt
  json: https://mimirwiki.com/hi/wiki/lean-theorem-prover.json
  jsonld: https://mimirwiki.com/hi/wiki/lean-theorem-prover.jsonld
translations:
  en: https://mimirwiki.com/wiki/lean-theorem-prover
  ko: https://mimirwiki.com/ko/wiki/lean-theorem-prover
  ja: https://mimirwiki.com/ja/wiki/lean-theorem-prover
  zh: https://mimirwiki.com/zh/wiki/lean-theorem-prover
  es: https://mimirwiki.com/es/wiki/lean-theorem-prover
  de: https://mimirwiki.com/de/wiki/lean-theorem-prover
  fr: https://mimirwiki.com/fr/wiki/lean-theorem-prover
  pt: https://mimirwiki.com/pt/wiki/lean-theorem-prover
  ru: https://mimirwiki.com/ru/wiki/lean-theorem-prover
  it: https://mimirwiki.com/it/wiki/lean-theorem-prover
  ar: https://mimirwiki.com/ar/wiki/lean-theorem-prover
---

# Lean (प्रमेय सिद्धकर्ता)

> Lean (Lean 4) एक ओपन-सोर्स प्रोग्रामिंग भाषा और प्रूफ़ असिस्टेंट है, जो Apache-2.0 लाइसेंस के तहत प्रकाशित है और Lean Focused Research Organization द्वारा समर्थित है। 2026-11-24 तक इसका नवीनतम स्थिर संस्करण v4.36.0 (2026-11-16) है, और v4.37.0-rc1 (2026-11-18) एक रिलीज़ उम्मीदवार है। 2026-11-23 को Google DeepMind ने Lean 4 क्वांटम-प्रोग्राम सत्यापन लाइब्रेरी, विनिर्देश और प्रमाण ओपन-सोर्स किए।

Lean एक ओपन-सोर्स प्रोग्रामिंग भाषा और इंटरैक्टिव प्रूफ़ असिस्टेंट है, जिसे औपचारिक रूप से सत्यापित गणितीय प्रमाण और सॉफ़्टवेयर लिखने के लिए डिज़ाइन किया गया है। इसका रिपॉज़िटरी Apache-2.0 लाइसेंस के तहत प्रकाशित है और इसके विकास को Lean Focused Research Organization समर्थन देता है। Lean 4 का पहला आधिकारिक रिलीज़ (v4.0.0) 2023-09-08 को हुआ था। 2026-11-24 तक नवीनतम स्थिर रिलीज़ Lean 4.36.0 है (2026-11-16 को जारी), जबकि Lean 4.37.0-rc1 को 2026-11-18 को प्री-रिलीज़ उम्मीदवार के रूप में प्रकाशित किया गया। इसके बाद 2026-11-19 को मेल खाता Mathlib प्री-रिलीज़ आया, और 2026-11-23 को Google DeepMind ने Lean 4 में क्वांटम-प्रोग्राम सत्यापन सामग्री सार्वजनिक रूप से जारी की।

**अन्य नाम:** Lean 4, Lean प्रमेय सिद्धकर्ता (Lean theorem prover), Lean प्रोग्रामिंग भाषा (Lean programming language)

## मुख्य तथ्य

- **नवीनतम स्थिर रिलीज़:** v4.36.0 (2026-11-16) (स्थिति 2026-11-24) [5]
- **वर्तमान रिलीज़ उम्मीदवार:** v4.37.0-rc1 (2026-11-18, प्री-रिलीज़) (स्थिति 2026-11-24) [6]
- **Lean 4 का पहला आधिकारिक रिलीज़:** v4.0.0 (2023-09-08) [4]
- **लाइसेंस:** Apache-2.0 [3]

## बुनियादी जानकारी

- **प्रकार:** प्रोग्रामिंग भाषा और इंटरैक्टिव प्रूफ़ असिस्टेंट [1]
- **समर्थक संगठन:** Lean Focused Research Organization (Lean FRO) [2]
- **लाइसेंस:** Apache-2.0 [3]
- **Lean 4 का पहला आधिकारिक रिलीज़:** v4.0.0 (2023-09-08) [4]
- **नवीनतम स्थिर रिलीज़:** v4.36.0 (2026-11-16) (स्थिति 2026-11-24) [5]
- **नवीनतम प्री-रिलीज़:** v4.37.0-rc1 (2026-11-18) (स्थिति 2026-11-24) [6]
- **प्रमुख गणितीय लाइब्रेरी:** Mathlib (mathlib4) [4]
- **स्रोत रिपॉज़िटरी:** github.com/leanprover/lean4 [3]
- **आधिकारिक वेबसाइट:** lean-lang.org [1]

## Lean का अवलोकन और संगठन

Lean एक ओपन-सोर्स प्रोग्रामिंग भाषा और प्रूफ़ असिस्टेंट है, जो उपयोगकर्ताओं को औपचारिक गणितीय प्रमाण और सत्यापित सॉफ़्टवेयर लिखने देती है।[1][3] Lean 4 रिपॉज़िटरी Apache-2.0 लाइसेंस के तहत प्रकाशित है, और Lean Focused Research Organization (Lean FRO) कहता है कि वह Lean के विकास का समर्थन करता है।[2][3]

Lean FRO के अनुसार उसका मिशन Lean की महत्वपूर्ण प्रणालियों और क्षमताओं को आगे बढ़ाना है। उसने फ़ोकस के क्षेत्र सूचीबद्ध किए हैं, जिनमें स्केलेबिलिटी, उपयोगिता, प्रमाण स्वचालन, दस्तावेज़ीकरण, विविध समुदाय, तथा AI अनुसंधान और सत्यापित कोड संश्लेषण के लिए समर्थन शामिल हैं।[2] आधिकारिक Lean साइट पर उजागर किए गए अंतर्निहित स्वचालन उदाहरणों में इंडक्शन, बीजगणितीय तर्क और SMT-जैसे तर्क के लिए `grind` टैक्टिक, तथा बिटवेक्टर समीकरणों को हल करने के लिए `bv_decide` शामिल हैं।[1] Lean 4.0.0 रिलीज़ नोट्स Mathlib को Lean की प्रमुख गणितीय लाइब्रेरी (`mathlib4`) बताते हैं, और प्रोजेक्ट `lake` बिल्ड टूल तथा `elan` टूलचेन मैनेजर से प्रबंधित होते हैं।[4][9]

## Lean 4 रिलीज़ इतिहास और नवंबर 2026 के संस्करण

Lean 4 का पहला आधिकारिक रिलीज़ `v4.0.0` के साथ 2023-09-08 को हुआ, जब डेवलपरों ने लगभग मासिक माइनर रिलीज़ की योजना की घोषणा की।[4]

| संस्करण | प्रकार | रिलीज़ तिथि | टिप्पणियाँ |
| --- | --- | --- | --- |
| v4.0.0 | स्थिर | 2023-09-08 | Lean 4 का पहला आधिकारिक रिलीज़ |
| v4.36.0 | स्थिर (2026-11-24 तक नवीनतम) | 2026-11-16 | GitHub पर नवीनतम स्थिर रिलीज़ टैग |
| v4.37.0-rc1 | रिलीज़ उम्मीदवार (प्री-रिलीज़) | 2026-11-18 | 370 लागू बदलाव; अंतिम रिलीज़ से पहले बदल सकता है |

2026-11-24 तक, `v4.36.0` (2026-11-16 को जारी) Lean 4 का नवीनतम स्थिर रिलीज़ है।[5] 2026-11-18 को प्रोजेक्ट ने `v4.37.0-rc1` प्रकाशित किया, जिसे अंतिम रिलीज़ के बजाय स्पष्ट रूप से रिलीज़ उम्मीदवार के रूप में चिह्नित किया गया है।[6] इसके रिलीज़ नोट्स में 370 लागू बदलाव दर्ज हैं, जिनमें 71 फ़ीचर जोड़, 159 सुधार, 108 प्रदर्शन सुधार, 7 रीफ़ैक्टरिंग बदलाव, 4 टेस्ट सूट सुधार, 1 दस्तावेज़ीकरण सुधार और 20 अन्य बदलाव शामिल हैं; इन्हीं में से एक `shiftLeft.threshold` विकल्प (डिफ़ॉल्ट 65536) जोड़ता है।[6] 2026-11-19 को `leanprover-community/mathlib4` ने अपने टूलचेन को रिलीज़ उम्मीदवार पर ले जाने के लिए प्री-रिलीज़ `v4.37.0-rc1` टैग किया।[7]

## फ़ॉर्मल वेरिफ़िकेशन में Lean और नवंबर 2026 का DeepMind रिलीज़

Lean FRO औपचारिक गणित तथा सॉफ़्टवेयर और हार्डवेयर सत्यापन को उन क्षेत्रों में गिनता है जहाँ Lean लागू होता है।[1][2] 2026-11-23 को Google DeepMind ने घोषणा की कि [Google Gemini](https://mimirwiki.com/hi/wiki/google-gemini) (Gemini 4) एजेंट टीमों द्वारा संश्लेषित और Lean 4 में जाँचे गए क्वांटम प्रोग्रामों के लिए सत्यापन सामग्री GitHub पर सार्वजनिक रूप से जारी की जा रही है।[8][9]

ओपन-सोर्स किया गया रिपॉज़िटरी (`google-deepmind/formal-quantum-computation`, Apache-2.0 लाइसेंस) क्लासिकल वेरिएबल वाले क्वांटम Hoare लॉजिक पर आधारित है और `Mathlib4` तथा `QuantumInfo` (जो `Physlib` का हिस्सा है) पर निर्भर है।[9] यह इसके तीन भागों को अलग करता है: मुख्य `QuantumComputation` लाइब्रेरी (सर्किट, गेट, रजिस्टर, क्वांटम Hoare लॉजिक और संसाधन गणना), `QuantumComputationSpecs` (औपचारिक समस्या विनिर्देश और बेंचमार्क चुनौतियाँ), तथा `discoveries` ब्रांच, जिसमें रिपोर्ट किए गए प्रोग्राम और Lean प्रमाण हैं।[9][12]

संबंधित शोध प्री-प्रिंट (`arXiv:2611.09822v3`) पहली बार 2026-11-06 को जमा हुआ और 2026-11-16 को संशोधित हुआ। 2026-11-23 की समाचार घटना Lean लाइब्रेरी, विनिर्देशों और प्रमाणों का सार्वजनिक रिलीज़ थी, जिसे उसी दिन The Next Web और QubitWire ने कवर किया।[8][10][11][12] DeepMind और QubitWire दोनों नोट करते हैं कि रिपोर्ट किए गए संसाधन में कमी (जैसे संयुक्त क्यूबिट-और-ऑपरेशन लागत मीट्रिक में 11.8 गुना कमी, तथा इनर्शियल कन्फ़ाइनमेंट फ़्यूज़न गणना के लिए 5,650 के बजाय 4,338 त्रुटि-सुधारित क्यूबिट) भौतिक क्वांटम हार्डवेयर पर मापे नहीं गए, बल्कि औपचारिक विनिर्देशों और लागत मॉडलों के विरुद्ध गणितीय रूप से सत्यापित हैं। रिपॉज़िटरी क्लासिकल गणना और कंट्रोल फ़्लो की स्पष्ट लागत गणना को भविष्य के नियोजित कार्य के रूप में सूचीबद्ध करती है।[8][9][12]

## Lean सत्यापन का दायरा और सीमाएँ

DeepMind रिपॉज़िटरी रिलीज़ की स्वतंत्र कवरेज में नोट किया गया है कि मशीन-जाँचा गया Lean प्रमाण केवल यह पुष्टि करता है कि कोई प्रोग्राम मॉडल की गई लागत धारणाओं के अंतर्गत अपने औपचारिक विनिर्देश को संतुष्ट करता है। यह अपने आप में यह स्थापित नहीं करता कि वे विनिर्देश या लागत मॉडल हर भौतिक हार्डवेयर बाधा से मेल खाते हैं, या बाहरी पक्षों ने परिणामों को स्वतंत्र रूप से दोहराया है।[12]

## अक्सर पूछे जाने वाले प्रश्न

### 2026-11-24 तक Lean 4 का नवीनतम स्थिर संस्करण कौन-सा है?

2026-11-24 तक Lean 4 का नवीनतम स्थिर रिलीज़ v4.36.0 है, जो 2026-11-16 को जारी हुआ। Lean 4.37.0-rc1, जो 2026-11-18 को प्रकाशित हुआ, एक रिलीज़ उम्मीदवार (प्री-रिलीज़) है, अंतिम रिलीज़ नहीं। [5][6]

### Lean पारिस्थितिकी तंत्र में Mathlib क्या है?

Mathlib (mathlib4) Lean की प्रमुख गणितीय लाइब्रेरी है। 2026-11-19 को Mathlib रिपॉज़िटरी ने v4.37.0-rc1 प्री-रिलीज़ प्रकाशित किया, जिसमें उसका टूलचेन Lean 4.37.0-rc1 से मेल खाने के लिए अद्यतन किया गया। [4][7]

### Google DeepMind ने 2026-11-23 को Lean के लिए क्या जारी किया?

2026-11-23 को Google DeepMind ने अपने Apache-2.0 GitHub रिपॉज़िटरी formal-quantum-computation को सार्वजनिक रूप से जारी करने की घोषणा की। इसमें उसके नवंबर 2026 के प्री-प्रिंट से Lean 4 क्वांटम प्रोग्राम लाइब्रेरी, औपचारिक समस्या विनिर्देश और Lean प्रमाण शामिल हैं। [8][9][10]

### क्या DeepMind के Lean रिलीज़ ने किसी भौतिक क्वांटम कंप्यूटर पर निष्पादन दिखाया?

नहीं। 2026-11-23 की घोषणा Lean सत्यापन सामग्री का सार्वजनिक रिलीज़ थी, और रिपोर्ट किए गए संसाधन सुधार औपचारिक विनिर्देशों और गणितीय लागत मॉडलों से आते हैं, न कि भौतिक क्वांटम हार्डवेयर पर समय मापन से। [8][12]

## उद्धृत करने योग्य वाक्य

- Lean एक ओपन-सोर्स प्रोग्रामिंग भाषा और प्रूफ़ असिस्टेंट है, जो Apache-2.0 लाइसेंस के तहत है और Lean Focused Research Organization द्वारा समर्थित है। [1][2][3]
- Lean 4.0.0, Lean 4 का पहला आधिकारिक रिलीज़, 2023-09-08 को प्रकाशित हुआ। [4]
- 2026-11-24 तक Lean v4.36.0 (2026-11-16 को जारी) GitHub पर नवीनतम स्थिर रिलीज़ है। [5]
- Lean 4.37.0-rc1 को 2026-11-18 को 370 लागू बदलावों के साथ रिलीज़ उम्मीदवार के रूप में प्रकाशित किया गया, और Mathlib ने 2026-11-19 को मेल खाता v4.37.0-rc1 प्री-रिलीज़ प्रकाशित किया। [6][7]
- 2026-11-23 को Google DeepMind ने google-deepmind/formal-quantum-computation में अपनी Lean 4 क्वांटम-प्रोग्राम सत्यापन लाइब्रेरी, समस्या विनिर्देश और सत्यापित समाधान ओपन-सोर्स किए। [8][9]
- प्री-प्रिंट arXiv:2611.09822v3 को 2026-11-06 को जमा किया गया और 2026-11-16 को संशोधित किया गया, और उसके रिपोर्ट किए गए सर्किट लागत आँकड़े भौतिक क्वांटम हार्डवेयर पर चलाए गए परीक्षणों से नहीं, बल्कि औपचारिक मॉडलों से प्राप्त हैं। [10][12]

## समयरेखा

- 2023-09-08: Lean 4.0.0 को Lean 4 के पहले आधिकारिक रिलीज़ के रूप में जारी किया गया। [4]
- 2026-11-06: लेखकों ने प्री-प्रिंट arXiv:2611.09822 जमा किया, जिसमें Gemini 4 एजेंटों के साथ Lean में औपचारिक रूप से सत्यापित क्वांटम प्रोग्रामों की खोज पर चर्चा है (2026-11-16 को v3 में संशोधित)। [10]
- 2026-11-16: Lean v4.36.0 GitHub पर स्थिर रिलीज़ के रूप में प्रकाशित हुआ। [5]
- 2026-11-18: Lean 4.37.0-rc1 को 370 लागू बदलावों के साथ रिलीज़ उम्मीदवार के रूप में प्रकाशित किया गया। [6]
- 2026-11-19: Mathlib (mathlib4) ने अपने टूलचेन को Lean 4.37.0-rc1 पर ले जाते हुए प्री-रिलीज़ v4.37.0-rc1 प्रकाशित किया। [7]
- 2026-11-23: Google DeepMind ने GitHub पर अपनी Lean 4 क्वांटम-प्रोग्राम सत्यापन लाइब्रेरी, समस्या विनिर्देश और सत्यापित समाधानों के सार्वजनिक रिलीज़ की घोषणा की। [8][9]

## स्रोत

1. Lean Programming Language. Lean Focused Research Organization. https://lean-lang.org/ (जांचा गया 2026-11-24; tier 3: official site)
2. Lean Focused Research Organization. Lean Focused Research Organization. https://lean-fro.org/ (जांचा गया 2026-11-24; tier 3: official site)
3. leanprover/lean4: Lean 4 programming language and theorem prover. Lean Focused Research Organization. https://github.com/leanprover/lean4 (जांचा गया 2026-11-24; tier 3: official site)
4. Release v4.0.0 - leanprover/lean4. Lean Focused Research Organization. प्रकाशित 2023-09-08. https://github.com/leanprover/lean4/releases/tag/v4.0.0 (जांचा गया 2026-11-24; tier 3: official site)
5. Release v4.36.0 - leanprover/lean4. Lean Focused Research Organization. प्रकाशित 2026-11-16. https://github.com/leanprover/lean4/releases/tag/v4.36.0 (जांचा गया 2026-11-24; tier 3: official site)
6. Lean 4.37.0-rc1 (2026-11-18). Lean Focused Research Organization. प्रकाशित 2026-11-18. https://lean-lang.org/doc/reference/latest/releases/v4.37.0/ (जांचा गया 2026-11-24; tier 3: official site)
7. Release v4.37.0-rc1 - leanprover-community/mathlib4. Lean Community. प्रकाशित 2026-11-19. https://github.com/leanprover-community/mathlib4/releases/tag/v4.37.0-rc1 (जांचा गया 2026-11-24; tier 3: official site)
8. Finding faster quantum algorithms with agents and formal verification. Google DeepMind. प्रकाशित 2026-11-23. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ (जांचा गया 2026-11-24; tier 3: official site)
9. google-deepmind/formal-quantum-computation. Google DeepMind. https://github.com/google-deepmind/formal-quantum-computation (जांचा गया 2026-11-24; tier 3: official site)
10. Discovering formally verified quantum programs with AI. arXiv. प्रकाशित 2026-11-16. https://arxiv.org/abs/2611.09822v3 (जांचा गया 2026-11-24; tier 2: academic or news)
11. DeepMind's AI agents found cheaper quantum algorithms, and proved them. The Next Web. प्रकाशित 2026-11-23. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean (जांचा गया 2026-11-24; tier 2: academic or news)
12. Google opens the proofs behind its AI-designed quantum programs. QubitWire. प्रकाशित 2026-11-23. https://qubitwire.com/articles/google-deepmind-quantum-program-proofs-public-release (जांचा गया 2026-11-24; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Lean (प्रमेय सिद्धकर्ता)." संस्करण a4981e9a, 2026-11-24. https://mimirwiki.com/hi/wiki/lean-theorem-prover

---
title: "Google Antigravity CLI"
subtitle: "Skills और MCP की मदद से सॉफ़्टवेयर विकास के काम कोडिंग एजेंटों को सौंपने के लिए Google का कमांड-लाइन इंटरफ़ेस (`agy`), जो टर्मिनल में चलता है"
canonical_url: https://mimirwiki.com/hi/wiki/google-antigravity-cli
language: hi
page_class: entity
revision_sha256: 1b39b822af51ca2f68fa3b8d62d8e19a740a45b2c115bb446ede792467318bbf
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/hi/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/hi/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/hi/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLI, Google Cloud इंटीग्रेशन के साथ Google Antigravity के डेवलपर इकोसिस्टम का हिस्सा है। यह टर्मिनल से कोडिंग के काम, कस्टम Skills और विनिर्देश-आधारित एजेंट कार्यप्रक्रियाएँ चलाने की सुविधा देता है। 26 नवंबर 2026 को एक उपयोगकर्ता ने GitHub इश्यू #1890 में बताया कि `agy acp --agent` से कस्टम एजेंट चलाने पर v1.5.17 में v1.5.16 की तुलना में लगभग चार गुना Gemini कोटा खर्च हुआ। परियोजना के एक अनुरक्षक ने बताया कि कस्टम एजेंटों के लिए कोटा कटौती की दर अधिक है। सभी खातों और मॉडलों पर लागू कोई निश्चित गुणक प्रकाशित नहीं किया गया है।

Google Antigravity CLI (`agy`), Google के Antigravity कोडिंग एजेंट प्लेटफ़ॉर्म का कमांड-लाइन इंटरफ़ेस है। इससे डेवलपर सीधे टर्मिनल से सॉफ़्टवेयर विकास की व्यवस्थित कार्यप्रक्रियाएँ चला सकते हैं और दोबारा इस्तेमाल किए जा सकने वाले Skills तथा मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) के इंटीग्रेशन का उपयोग कर सकते हैं।

**अन्य नाम:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## मुख्य तथ्य

- **डेवलपर और इकोसिस्टम:** Google (Google Antigravity प्लेटफ़ॉर्म और Google Cloud Codelabs) (स्थिति 2026-11-29) [7]
- **CLI बाइनरी और रिपॉज़िटरी:** `agy` (`github.com/google-antigravity/antigravity-cli`) (स्थिति 2026-11-29) [1]
- **कार्यप्रक्रिया की मुख्य सुविधाएँ:** टर्मिनल में चलने वाले कोडिंग एजेंट, दोबारा इस्तेमाल किए जा सकने वाले Skills, विनिर्देश-आधारित विकास और मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) के टूल (स्थिति 2026-11-29) [5]
- **नवंबर 2026 में कोटे पर चर्चा:** GitHub इश्यू #1890 (26 नवंबर 2026 को खोला गया), जिसमें v1.5.17 और v1.5.16 में कस्टम एजेंटों के कोटा उपयोग की तुलना की गई (स्थिति 2026-11-29) [1]

## बुनियादी जानकारी

- **उत्पाद का नाम:** Google Antigravity CLI (`agy`) [1]
- **डेवलपर:** Google [7]
- **श्रेणी:** टर्मिनल में AI कोडिंग एजेंट चलाने का कमांड-लाइन इंटरफ़ेस [2]
- **विस्तार के विकल्प:** Antigravity Skills, मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP), कस्टम एजेंट [4]
- **आधिकारिक पोर्टल:** antigravity.google [7]

## परिचय और Google Antigravity प्लेटफ़ॉर्म में भूमिका

**Google Antigravity CLI** (`agy`), AI एजेंटों पर आधारित विकास प्लेटफ़ॉर्म **Google Antigravity** (`antigravity.google`) का टर्मिनल इंटरफ़ेस है। इससे इंजीनियर कमांड लाइन छोड़े बिना कोडिंग, डीबगिंग और परियोजना की कार्यप्रक्रियाएँ AI एजेंटों को सौंप सकते हैं [2][3][7]।

Google आधिकारिक **Google Codelabs** की एक शृंखला प्रकाशित करता है। इसमें CLI के शुरुआती उपयोग पर *Accelerating Development with Antigravity CLI* और *Hands-on with Antigravity CLI* जैसे अभ्यास, तथा Google Cloud पर शुरुआत करने के लिए *Get Started with Antigravity on Google Cloud* शामिल हैं [2][3][6]।

## Skills, MCP इंटीग्रेशन और विनिर्देश-आधारित विकास

Google के Codelabs में Antigravity CLI के साथ काम व्यवस्थित करने के तीन बुनियादी तरीके बताए गए हैं [4][5]: - **Antigravity Skills**: टीमों के बनाए निर्देशों के पैकेज, जिनका दोबारा इस्तेमाल किया जा सकता है। इनसे एजेंट अलग-अलग रिपॉज़िटरी में एक जैसी प्रक्रियाओं, परंपराओं और सत्यापन के चरणों का पालन करते हैं [4]। - **मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP)**: टूल से जुड़ने का एक व्यवस्थित तरीका, जिससे टर्मिनल एजेंट बाहरी डेवलपर टूल और संदर्भ जानकारी के स्रोतों के साथ काम कर सकते हैं [5]। - **विनिर्देश-आधारित विकास (Spec-Driven Development)**: टर्मिनल में चलने वाली कई चरणों की कार्यप्रक्रियाएँ, जिनमें विनिर्देशों, Skills और MCP टूल का इस्तेमाल करके एजेंट का काम तय तरीके से आगे बढ़ाया जाता है [5]।

## नवंबर 2026 में कस्टम एजेंटों के कोटा उपयोग पर चर्चा (इश्यू #1890)

**26 नवंबर 2026** को एक डेवलपर ने `google-antigravity/antigravity-cli` रिपॉज़िटरी में **GitHub इश्यू #1890** खोला। उसका शीर्षक था `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1]।

आधिकारिक रिपॉज़िटरी में हुई चर्चा में परियोजना के एक अनुरक्षक ने बताया कि `--agent` से चलाए जाने वाले कस्टम एजेंटों के लिए कोटा कटौती की दर डिफ़ॉल्ट एजेंटों से अधिक रखी गई है [1]। लगभग **चार गुना** का आँकड़ा एक उपयोगकर्ता की अपनी परीक्षण परिस्थितियों में `1.5.17` और `1.5.16` की तुलना से आया था। सभी खातों और मॉडलों पर लागू कोई निश्चित गुणक आधिकारिक रूप से प्रकाशित नहीं किया गया है [1]।

## पुष्टि का दायरा और नीति के अपुष्ट विवरण

29 नवंबर 2026 तक, GitHub इश्यू #1890 में अनुरक्षक के जवाब से पुष्टि होती है कि कस्टम एजेंटों के उपयोग पर अधिक दर से कोटा काटा जाता है। किसी आधिकारिक सार्वजनिक विवरण में सभी खातों और मॉडलों के लिए एक निश्चित गुणक, हर सेवा स्तर पर नीति की सटीक सीमाएँ या कस्टम एजेंटों के कोटे की गणना में बदलाव की कोई तय समयसीमा नहीं बताई गई है [1]।

## अक्सर पूछे जाने वाले प्रश्न

### Google Antigravity CLI क्या है?

Google Antigravity CLI (कमांड `agy`) टर्मिनल से सॉफ़्टवेयर विकास के काम Antigravity कोडिंग एजेंटों को सौंपने के लिए Google का कमांड-लाइन इंटरफ़ेस है। इसमें दोबारा इस्तेमाल किए जा सकने वाले Skills, MCP टूल और Google Cloud की कार्यप्रक्रियाओं का समर्थन है। [2][4][5][6][7]

### Antigravity CLI में डिफ़ॉल्ट और कस्टम एजेंटों के बीच कोटा कटौती कैसे अलग है?

26 नवंबर 2026 को खोले गए GitHub इश्यू #1890 में एक उपयोगकर्ता ने बताया कि v1.5.16 की तुलना में v1.5.17 में लगभग चार गुना Gemini कोटा खर्च हुआ। जवाब में रिपॉज़िटरी के एक अनुरक्षक ने बताया कि कस्टम एजेंटों के लिए कोटा कटौती की दर डिफ़ॉल्ट एजेंटों से अधिक है। [1]

### क्या ‘चार गुना कोटा’ Antigravity CLI के सभी उपयोगकर्ताओं पर लागू होने वाला आधिकारिक निश्चित गुणक है?

नहीं। चार गुना का आँकड़ा एक उपयोगकर्ता की बग रिपोर्ट से आया है, जिसमें उसने अपनी परीक्षण परिस्थितियों में v1.5.17 और v1.5.16 की तुलना की थी। सभी खातों और मॉडलों पर लागू कोई निश्चित गुणक आधिकारिक रूप से प्रकाशित नहीं किया गया है। [1]

### Antigravity CLI सीखने के लिए कौन-से आधिकारिक ट्यूटोरियल उपलब्ध हैं?

Google Codelabs के आधिकारिक ट्यूटोरियल में Antigravity CLI की बुनियादी जानकारी, टर्मिनल में व्यावहारिक अभ्यास, Antigravity Skills बनाना, Skills और MCP के साथ विनिर्देश-आधारित कार्यप्रक्रियाएँ चलाना और Google Cloud पर शुरुआत करना शामिल है। [2][3][4][5][6]

## उद्धृत करने योग्य वाक्य

- Google Antigravity CLI (`agy`) टर्मिनल में कोडिंग एजेंट चलाने का Google का टूल है। इसका दस्तावेज़ीकरण आधिकारिक Google Codelabs और antigravity.google पर उपलब्ध है। [2][3][6][7]
- Antigravity CLI में दोबारा इस्तेमाल किए जा सकने वाले Skills बनाए जा सकते हैं और मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) के टूल से जुड़ी विनिर्देश-आधारित एजेंट कार्यप्रक्रियाएँ चलाई जा सकती हैं। [4][5]
- 26 नवंबर 2026 को `google-antigravity/antigravity-cli` के GitHub इश्यू #1890 में बताया गया कि `agy acp --agent <custom-agent>` चलाने पर v1.5.17 में v1.5.16 की तुलना में प्रति टोकन लगभग चार गुना Gemini कोटा खर्च हुआ। [1]
- इश्यू #1890 में एक अनुरक्षक ने बताया कि कस्टम एजेंटों के लिए कोटा कटौती की दर अधिक रखी गई है। सभी खातों और मॉडलों पर लागू किसी निश्चित गुणक की पुष्टि नहीं हुई है। [1]

## समयरेखा

- 2026-11-26: `google-antigravity/antigravity-cli` पर GitHub इश्यू #1890 दर्ज हुआ। इसमें बताया गया कि कस्टम एजेंट (`agy acp --agent`) चलाने पर v1.5.17 में v1.5.16 की तुलना में अधिक Gemini कोटा खर्च हुआ। [1]

## स्रोत

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). प्रकाशित 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (जांचा गया 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (जांचा गया 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (जांचा गया 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (जांचा गया 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (जांचा गया 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (जांचा गया 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (जांचा गया 2026-11-29; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Google Antigravity CLI." संस्करण 1b39b822, 2026-11-29. https://mimirwiki.com/hi/wiki/google-antigravity-cli

---
title: "DeepSeek Harness"
subtitle: "DeepSeek AI द्वारा विकसित प्लगइन-आधारित ओपन-सोर्स एआई एजेंट रनटाइम, जिसमें प्रायोगिक मैसेजिंग कनेक्टर हैं"
canonical_url: https://mimirwiki.com/hi/wiki/deepseek-harness
language: hi
page_class: entity
revision_sha256: 9d0b921fd09b791b61273cb3f3d5d97a237bd08cbf116377bf56ba30e7c9a63b
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/hi/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/hi/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/hi/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) DeepSeek AI का Cordis-आधारित, ओपन-सोर्स एजेंट रनटाइम है, जो डेवलपर पूर्वावलोकन में है। 28 नवंबर 2026 के पूर्व-रिलीज़ संस्करण (dsh-v0.2.3-alpha.3) में Feishu/Lark और QQ के लिए प्रायोगिक इंस्टेंट मैसेजिंग पैकेज (@deepseek-ai/dsh-im और @deepseek-ai/dsh-im-bundle), MCP कनेक्टर प्रबंधन और आवाज़ से जुड़े प्लगइन जोड़े गए।

DeepSeek Harness (`dsh`) एक ओपन-सोर्स एआई एजेंट रनटाइम और निष्पादन फ़्रेमवर्क है। इसे DeepSeek AI ने Cordis पर आधारित ऐसी संरचना में विकसित किया है जिसमें हर घटक एक प्लगइन है। यह डेवलपर पूर्वावलोकन के रूप में npm (`npx @deepseek-ai/dsh web`) और GitHub के ज़रिए वितरित होता है। इसमें मूल भाषा मॉडल को एजेंट सत्रों की होस्टिंग, टूल कनेक्टर और उपयोगकर्ता इंटरफ़ेस से अलग रखा गया है। इसके पूर्व-रिलीज़ संस्करण `dsh-v0.2.3-alpha.3` (28 नवंबर 2026 UTC को प्रकाशित) में प्रायोगिक इंस्टेंट मैसेजिंग (IM) प्लगइन, आवाज़ से इनपुट, वाक् संश्लेषण, नेटिव Office पूर्वावलोकन और मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) सर्वरों के लिए Connectors टैब जोड़े गए।

**अन्य नाम:** dsh, @deepseek-ai/dsh

## मुख्य तथ्य

- **डेवलपर:** DeepSeek AI [1]
- **आर्किटेक्चर:** Cordis-आधारित रनटाइम, जिसमें हर घटक एक प्लगइन है [1]
- **नवीनतम पूर्व-रिलीज़ संस्करण:** dsh-v0.2.3-alpha.3 (28 नवंबर 2026 UTC को जारी) (स्थिति 2026-11-30) [2]
- **विकास का चरण:** डेवलपर पूर्वावलोकन (संगतता तोड़ने वाले बदलाव अपेक्षित हैं) (स्थिति 2026-11-30) [1]
- **डिफ़ॉल्ट स्थानीय वेब इंटरफ़ेस:** npx @deepseek-ai/dsh web के ज़रिए http://127.0.0.1:3080 (स्थिति 2026-11-30) [1]

## बुनियादी जानकारी

- **परियोजना का नाम:** DeepSeek Harness (dsh) [1]
- **डेवलपर:** DeepSeek AI [1]
- **प्लगइन फ़्रेमवर्क:** Cordis [1]
- **चलाने की आवश्यकता:** Node.js (npm / pnpm) [1]
- **पूर्व-रिलीज़ टैग:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **प्रायोगिक IM पैकेज:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **दस्तावेज़ों में वर्णित IM अडैप्टर:** Feishu/Lark (सक्रिय सेटअप), QQ (शामिल, डिफ़ॉल्ट रूप से निष्क्रिय) [4]

## DeepSeek Harness की संरचना और मॉडल से उसका अलगाव

DeepSeek Harness (`dsh`) एजेंट चलाने के लिए DeepSeek AI द्वारा बनाया गया एक ओपन-सोर्स रनटाइम है। इसकी संरचना Cordis पर आधारित है और इसमें हर घटक एक प्लगइन है।[1][6] एआई सॉफ़्टवेयर स्टैक में फ़ाउंडेशन मॉडल और एजेंट निष्पादन की भूमिकाएँ अलग हैं। DeepSeek Harness एजेंट निष्पादन संभालता है। यह एजेंट सत्र होस्ट करता है, वर्कस्पेस की फ़ाइल संरचनाओं और Git वर्कट्री का प्रबंधन करता है, बाहरी टूल और मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) सर्वर जोड़ता है और स्थानीय वेब इंटरफ़ेस या डेस्कटॉप व्यू में सत्र दिखाता है।[1][2]

रिपॉज़िटरी में स्पष्ट है कि DeepSeek Harness डेवलपर पूर्वावलोकन में है और इसमें तेज़ी से ऐसे बदलाव हो रहे हैं जो संगतता तोड़ सकते हैं।[1] Node.js वाले उपयोगकर्ता `npx @deepseek-ai/dsh web` चलाकर `http://127.0.0.1:3080` पर स्थानीय वेब इंटरफ़ेस शुरू कर सकते हैं। ब्राउज़र को अपने आप खुलने से रोकने के लिए `--no-open` का उपयोग किया जा सकता है। स्रोत कोड से बिल्ड करने और चलाने के लिए क्रम से `pnpm install`, `pnpm run build` और `pnpm dsh web` चलाए जा सकते हैं।[1]

## DeepSeek Harness v0.2.3-alpha.3 की नई सुविधाएँ

28 नवंबर 2026 UTC को प्रकाशित पूर्व-रिलीज़ संस्करण `dsh-v0.2.3-alpha.3` (कमिट `841f76d`) में कई नए प्लगइन और कार्यप्रवाह में बदलाव शामिल थे।[2][5] रिलीज़ नोट्स में दर्ज प्रमुख सुविधाओं में DeepSeek की क्लाउड सेवा से आवाज़ को टेक्स्ट में बदलकर इनपुट देना, असिस्टेंट के पूरे हो चुके जवाबों को DeepSeek के वाक् संश्लेषण से आवाज़ में बदलने वाला प्रायोगिक प्लगइन, नेटिव Office डेस्कटॉप पूर्वावलोकन के लिए प्रायोगिक प्लगइन और ग्रुप व निजी चैट में एजेंट के काम शुरू करने और जवाब पाने के लिए प्रायोगिक इंस्टेंट मैसेजिंग (IM) प्लगइन शामिल हैं।[2]

इसी संस्करण में प्लगइन प्रबंधन पेज पर Connectors टैब जोड़ा गया, जिससे आधिकारिक कनेक्टर इंस्टॉल किए जा सकते हैं और कस्टम MCP सर्वरों को कॉन्फ़िगर या जाँचा जा सकता है। इसमें सबएजेंट के इनपुट से जुड़ी सुविधाओं का विस्तार हुआ, जिससे मॉडल बदले जा सकते हैं और चित्र संलग्न किए जा सकते हैं। लिंक की गई Git वर्कट्री में बदलाव स्टेज और कमिट करने की सुविधा भी शुरू हुई और GitHub पुल रिक्वेस्ट तथा GitLab मर्ज रिक्वेस्ट की समीक्षा के लिए एकीकृत समर्थन जोड़ा गया।[2]

## DeepSeek Harness के प्रायोगिक IM पैकेज और अडैप्टर

`dsh-v0.2.3-alpha.3` टैग पर DeepSeek Harness की प्रायोगिक मैसेजिंग प्रणाली दो दस्तावेज़ीकृत पैकेजों में बँटी है: `@deepseek-ai/dsh-im` और `@deepseek-ai/dsh-im-bundle`।[3][4] `@deepseek-ai/dsh-im` एक ऐसा IM होस्ट है जो किसी एक प्लेटफ़ॉर्म पर निर्भर हुए बिना नियमों के आधार पर चैट को अनुमति देता है। यह स्वीकृत संदेशों को हर चैट की अपनी क्रम संख्या के साथ सहेजता है, `im/message` की क्रमिक प्रोसेसिंग शृंखला के ज़रिए संदेशों को होस्ट किए गए एजेंट सत्रों तक भेजता है, इनबॉक्स में संदेश पहुँचाने और बाहर संदेश प्रकाशित होने की पुष्टियों का स्थायी रिकॉर्ड संभालता है और `im_*` टूल उपलब्ध कराता है।[3]

`@deepseek-ai/dsh-im-bundle` इस होस्ट को Satori IM कोर, Feishu/Lark और QQ अडैप्टर तथा चैट के स्लैश कमांड के साथ एक पैकेज में देता है, ताकि स्वीकृत चैट को एक साझा, स्थायी एजेंट सत्र से जोड़ा जा सके।[4] इसके दस्तावेज़ों के अनुसार बंडल डिफ़ॉल्ट वितरण में शामिल नहीं है और इसे अलग से इंस्टॉल करना पड़ता है। इसके लिए एक Feishu ऐप और स्थायी स्थानीय स्टोरेज चाहिए। अनुमत प्रेषकों की सूचियाँ और डेटा लिखने की अनुमतियाँ प्रोफ़ाइल पैच के ज़रिए तय की जाती हैं। QQ अडैप्टर बंडल में शामिल है और डिफ़ॉल्ट रूप से निष्क्रिय रहता है।[4]

## DeepSeek Harness के बारे में उपलब्ध जानकारी और अपुष्ट विवरण

इस लेख में वर्णित DeepSeek Harness की सुविधाएँ सार्वजनिक GitHub रिपॉज़िटरी, `dsh-v0.2.3-alpha.3` के रिलीज़ नोट्स, प्रायोगिक पैकेजों की README फ़ाइलों और DeepSeek के आधिकारिक Harness पेज पर आधारित हैं। इन स्रोतों का सत्यापन 30 नवंबर 2026 को किया गया।[1][2][3][4][5][6] सामान्य उपलब्धता के लिए स्थिर संस्करण तैयार होने की समयसीमा, दस्तावेज़ों में बताए गए प्रायोगिक दायरे से आगे चैनल अडैप्टर का दीर्घकालिक रखरखाव और लंबे समय तक प्रोडक्शन में चलाने पर विश्वसनीयता के स्वतंत्र परीक्षण परिणाम अब भी अपुष्ट हैं।[1][4]

## अक्सर पूछे जाने वाले प्रश्न

### एआई मॉडल, DeepSeek Harness और प्रायोगिक IM प्लगइन की भूमिकाएँ कैसे अलग हैं?

एआई मॉडल तर्क करता है और टेक्स्ट तैयार करता है। DeepSeek Harness Cordis-आधारित रनटाइम है, जो एजेंट सत्रों, वर्कस्पेस और MCP टूल का प्रबंधन करता है। प्रायोगिक IM पैकेज (@deepseek-ai/dsh-im और @deepseek-ai/dsh-im-bundle) स्वीकृत चैट चैनलों को इन होस्ट किए गए सत्रों से जोड़ते हैं। [1][2][3][4]

### DeepSeek Harness को स्थानीय रूप से कैसे चलाएँ?

Node.js इंस्टॉल होने पर npx @deepseek-ai/dsh web चलाकर http://127.0.0.1:3080 पर स्थानीय वेब इंटरफ़ेस शुरू किया जा सकता है। दूसरा तरीका है GitHub रिपॉज़िटरी क्लोन करके क्रम से pnpm install, pnpm run build और pnpm dsh web चलाना। [1]

### @deepseek-ai/dsh-im-bundle के दस्तावेज़ों में किन मैसेजिंग प्लेटफ़ॉर्म का उल्लेख है?

dsh-v0.2.3-alpha.3 टैग पर @deepseek-ai/dsh-im-bundle में Satori IM कोर के साथ Feishu/Lark और QQ अडैप्टर शामिल हैं। Feishu के लिए एक Feishu ऐप और स्थायी स्थानीय स्टोरेज चाहिए। QQ अडैप्टर शामिल है और डिफ़ॉल्ट रूप से निष्क्रिय रहता है। [4]

### क्या DeepSeek Harness को प्रोडक्शन में इस्तेमाल के लिए स्थिर माना जाता है?

नहीं। रिपॉज़िटरी के अनुसार DeepSeek Harness डेवलपर पूर्वावलोकन में है और इसमें तेज़ी से ऐसे बदलाव हो रहे हैं जो संगतता तोड़ सकते हैं। IM बंडल प्रायोगिक है और डिफ़ॉल्ट रूप से इंस्टॉल नहीं होता। [1][4]

## उद्धृत करने योग्य वाक्य

- DeepSeek Harness (dsh) एआई एजेंट चलाने के लिए DeepSeek AI द्वारा बनाया गया ओपन-सोर्स फ़्रेमवर्क है, जिसकी प्लगइन संरचना Cordis पर आधारित है। [1]
- npx @deepseek-ai/dsh web चलाने पर DeepSeek Harness का वेब इंटरफ़ेस डिफ़ॉल्ट रूप से http://127.0.0.1:3080 पर शुरू होता है। [1]
- पूर्व-रिलीज़ संस्करण dsh-v0.2.3-alpha.3 (28 नवंबर 2026 UTC) में प्रायोगिक IM, आवाज़ से इनपुट, वाक् संश्लेषण, Office डेस्कटॉप पूर्वावलोकन और MCP सर्वरों के लिए Connectors टैब जोड़े गए। [2]
- @deepseek-ai/dsh-im एक ऐसा IM होस्ट है जो किसी एक प्लेटफ़ॉर्म पर निर्भर हुए बिना नियमों के आधार पर चैट को अनुमति देता है, हर चैट के संदेश क्रम संख्या के साथ सहेजता है, प्राप्ति की पुष्टियों का स्थायी रिकॉर्ड रखता है और होस्ट किए गए एजेंट सत्रों का प्रबंधन करता है। [3]
- @deepseek-ai/dsh-im-bundle अलग से इंस्टॉल किया जाने वाला प्रायोगिक पैकेज है, जिसमें Satori IM कोर, Feishu/Lark अडैप्टर और डिफ़ॉल्ट रूप से निष्क्रिय QQ अडैप्टर शामिल हैं। [4]

## समयरेखा

- 2026-11-28: DeepSeek AI ने पूर्व-रिलीज़ संस्करण dsh-v0.2.3-alpha.3 प्रकाशित किया, जिसमें प्रायोगिक IM प्लगइन, MCP के लिए Connectors टैब, आवाज़ से जुड़ी सुविधाएँ और Office पूर्वावलोकन जोड़े गए। [2][5]

## स्रोत

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (जांचा गया 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). प्रकाशित 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (जांचा गया 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (जांचा गया 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (जांचा गया 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (जांचा गया 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (जांचा गया 2026-11-30; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "DeepSeek Harness." संस्करण 9d0b921f, 2026-11-30. https://mimirwiki.com/hi/wiki/deepseek-harness

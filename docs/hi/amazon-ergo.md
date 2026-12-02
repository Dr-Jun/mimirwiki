---
title: "Amazon Ergo"
subtitle: "कोडिंग और एंटरप्राइज़ एजेंटों के लिए Amazon Frontier Model Research द्वारा विकसित ओपन-वेट मिक्सचर-ऑफ-एक्सपर्ट्स भाषा मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/amazon-ergo
language: hi
page_class: entity
revision_sha256: f087ba9a753e495517b1f21fa3cd86809d791367104afc2fd9216de69c0cee92
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/hi/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/hi/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/hi/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> 1 दिसंबर 2026 को घोषित Amazon Ergo, Amazon का पहला आंतरिक रूप से विकसित ओपन-वेट मॉडल है, जिसे 1.1 ट्रिलियन कुल पैरामीटर और प्रति टोकन 55 बिलियन सक्रिय पैरामीटर के साथ बनाया गया है। यह 1 मिलियन टोकन की कॉन्टेक्स्ट विंडो और अधिकतम 131,072 आउटपुट टोकन का समर्थन करता है। इसके वेट Amazon Ergo Open-Weights License के तहत Hugging Face से डाउनलोड के लिए उपलब्ध हैं, और AWS, Amazon Bedrock पर $1.00 प्रति मिलियन इनपुट टोकन और $3.00 प्रति मिलियन आउटपुट टोकन (Global CRIS Standard टियर) पर प्रबंधित होस्टिंग प्रदान करता है। लॉन्च के साथ ही SGLang और Miles ने पहले दिन से ही रनटाइम और पोस्ट-ट्रेनिंग सहायता जारी की।

Amazon Ergo (Amazon Ergo-1.0) एक ओपन-वेट मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) भाषा मॉडल है, जिसे Amazon Frontier Model Research (FMR) द्वारा सॉफ्टवेयर इंजीनियरिंग और बहु-चरणीय एंटरप्राइज़ एजेंट वर्कफ़्लो के लिए विकसित किया गया है।

**अन्य नाम:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo, अमेज़न एर्गो

## मुख्य तथ्य

- **डेवलपर:** Amazon Frontier Model Research (FMR) [1]
- **रिलीज़ तिथि:** 1 दिसंबर 2026 [1]
- **आर्किटेक्चर:** MoE ट्रांसफ़ॉर्मर (1.1T कुल, प्रति टोकन 55B सक्रिय) [2]
- **कॉन्टेक्स्ट और आउटपुट:** 1M टोकन कॉन्टेक्स्ट; 128K (131,072) अधिकतम आउटपुट [3]
- **Bedrock मूल्य:** $1.00 इनपुट / $3.00 आउटपुट प्रति 1M टोकन (Global CRIS) [3]

## बुनियादी जानकारी

- **मॉडल का नाम:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **डेवलपर:** Amazon Frontier Model Research (FMR) [1]
- **रिलीज़ तिथि:** 1 दिसंबर 2026 [1]
- **मॉडल प्रकार:** ओपन-वेट टेक्स्ट-टू-टेक्स्ट MoE ट्रांसफ़ॉर्मर [3]
- **कुल पैरामीटर:** 1.1 ट्रिलियन [2]
- **सक्रिय पैरामीटर:** 55 बिलियन प्रति टोकन (256 राउटेड टॉप-8 + 1 साझा) [2]
- **कॉन्टेक्स्ट विंडो:** 1,000,000 टोकन [3]
- **अधिकतम आउटपुट टोकन:** 131,072 टोकन (128K) [3]
- **लाइसेंस:** Amazon Ergo Open-Weights License (1 दिसंबर 2026 से प्रभावी) [4]
- **ज्ञान कटऑफ:** मई 2026 (AWS कार्ड) / जून 2026 (Hugging Face कार्ड) [3]

## Amazon Ergo अवलोकन और दिसंबर 2026 रिलीज़

Amazon Ergo (Amazon Bedrock पर आधिकारिक रूप से Amazon Ergo-1.0 के रूप में सूचीबद्ध) की घोषणा 1 दिसंबर 2026 को AWS re:Invent के दौरान Amazon Frontier Model Research (FMR) द्वारा की गई थी। TechCrunch ने बताया कि Ergo Amazon का पहला आंतरिक रूप से विकसित ओपन-वेट AI मॉडल है, जिसे दीर्घकालिक सॉफ्टवेयर इंजीनियरिंग और एंटरप्राइज़ एजेंट वर्कफ़्लो के लिए डिज़ाइन किया गया है।[1][7]

केवल मालिकाना रिलीज़ के विपरीत, Amazon ने MXFP4, MXFP8 और BF16 सटीकता में Hugging Face पर Amazon-FMR/Ergo रिपॉजिटरी के तहत मॉडल के वेट प्रकाशित किए और साथ ही Amazon Bedrock पर प्रबंधित इन्फरेंस शुरू किया। उसी दिन, SGLang और Miles टीमों ने Amazon FMR और NVIDIA के साथ सहयोग करते हुए NVIDIA Vera Rubin, GB300, B300 और B200 हार्डवेयर पर पहले दिन से सर्विंग सपोर्ट तथा रीइन्फोर्समेंट लर्निंग पोस्ट-ट्रेनिंग सहायता की घोषणा की।[2][3][6]

## Amazon Ergo आर्किटेक्चर और तकनीकी विशिष्टताएँ

Amazon Ergo एक स्पार्स मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) ट्रांसफ़ॉर्मर आर्किटेक्चर का उपयोग करता है जिसमें 1.1 ट्रिलियन कुल पैरामीटर हैं, जिनमें से प्रत्येक टोकन के लिए 55 बिलियन सक्रिय होते हैं। Hugging Face मॉडल कार्ड और SGLang तकनीकी ब्लॉग के अनुसार, प्रत्येक लेयर में 256 राउटेड एक्सपर्ट (प्रति टोकन 8 सक्रिय) और 1 साझा एक्सपर्ट शामिल हैं, जिन्हें हाइब्रिड स्लाइडिंग-विंडो और ग्लोबल अटेंशन के साथ जोड़ा गया है।[2][6]

Amazon Ergo एक टेक्स्ट-इन, टेक्स्ट-आउट मॉडल है जो 1 मिलियन टोकन की इनपुट कॉन्टेक्स्ट विंडो और अधिकतम 128K (131,072) आउटपुट टोकन का समर्थन करता है। AWS दस्तावेज़ सॉफ्टवेयर इंजीनियरिंग (फ़ीचर कार्यान्वयन, रीफ़ैक्टरिंग, माइग्रेशन और DevOps स्वचालन) और चालान प्रसंस्करण तथा सहायता ट्राइएज जैसे पेशेवर वर्कफ़्लो को प्राथमिक उपयोग मामलों के रूप में सूचीबद्ध करता है, जिसमें Claude Code (LiteLLM प्रॉक्सी के माध्यम से), Codex, Kiro और OpenCode जैसे कोडिंग हार्नेस के साथ संगतता शामिल है।[3][5]

Amazon के स्वयं के चैनलों के दस्तावेज़ों में मॉडल के ज्ञान कटऑफ को लेकर एक छोटा सा अंतर मौजूद है: AWS Bedrock मॉडल कार्ड में मई 2026 लिखा है, जबकि Hugging Face के Amazon-FMR/Ergo मॉडल कार्ड में जून 2026 सूचीबद्ध है। 2 दिसंबर 2026 तक किसी भी स्रोत ने इस अंतर को स्पष्ट नहीं किया है।[2][3]

## Amazon Ergo के रिपोर्ट किए गए बेंचमार्क, गति और मूल्य निर्धारण

अपनी लॉन्च घोषणा में, Amazon FMR ने बताया कि मूल्यांकन किए गए सात कोडिंग बेंचमार्क में Amazon Ergo अमेरिकी ओपन-वेट मॉडलों में पहले स्थान पर और तुलना किए गए सभी ओपन-वेट मॉडलों में पहले या दूसरे स्थान पर रहा। DeepSWE (pass@1) पर, Amazon ने Ergo के लिए 74.2 स्कोर की सूचना दी (77.9 के साथ Kimi K3.1 Pro के बाद दूसरा), और स्वतंत्र रूप से संचालित AutomationBench-AA लीडरबोर्ड पर Amazon ने 70.0 का स्कोर दर्ज किया।[1]

Amazon Bedrock पर, AWS का कहना है कि Amazon Ergo-1.0 AWS Trainium3 इन्फ्रास्ट्रक्चर पर प्रति सेकंड 400 से अधिक आउटपुट टोकन की गति से चलता है, और AWS चिप्स के वाइस प्रेसिडेंट Ron Diamant ने TechCrunch को बताया कि टर्बो मोड प्रति सेकंड 2,000 से अधिक आउटपुट टोकन (2,200 आउटपुट टोकन प्रति सेकंड) तक पहुँचता है। अलग से, SGLang ने SemiAnalysis AgentX कोडिंग-एजेंट ट्रेस पर MXFP4 वेट का उपयोग करते हुए NVIDIA Vera Rubin पर प्रति GPU प्रति सेकंड 76,115 टोकन और GB300 पर प्रति GPU प्रति सेकंड 43,874 टोकन तक की गति दर्ज की।[3][6][7]

Bedrock पर ऑन-डिमांड मूल्य Global CRIS Standard टियर के लिए $1.00 प्रति मिलियन इनपुट टोकन और $3.00 प्रति मिलियन आउटपुट टोकन (US CRIS के लिए $1.10 इनपुट और $3.30 आउटपुट) सूचीबद्ध है, जिसमें Standard, Flex और Batch टियर समान दर पर उपलब्ध हैं। ये आँकड़े सेल्फ-होस्टेड परिनियोजन के लिए सत्यापित स्वामित्व की कुल लागत या स्वतंत्र उद्यम-व्यापी श्रेष्ठता के बजाय प्रबंधित Bedrock दरों और बेंचमार्क परीक्षण स्थितियों को दर्शाते हैं।[3]

## Amazon Ergo लाइसेंसिंग, गोपनीयता और जिम्मेदार AI

Amazon Ergo को 1 दिसंबर 2026 से प्रभावी Amazon Ergo Open-Weights License के तहत वितरित किया जाता है। यह लाइसेंस नोटिस को बनाए रखने और संलग्न Exhibit A स्वीकार्य उपयोग नीति (Acceptable Use Policy) का पालन करने की शर्त पर मॉडल का उपयोग करने, चलाने, परिनियोजित करने, संशोधित करने, फाइन-ट्यून करने, वितरित करने, उप-लाइसेंस देने और प्रतियाँ बेचने की निःशुल्क अनुमति देता है।[4]

लाइसेंस में होस्ट किए गए इन्फरेंस प्रदाताओं के लिए एक वाणिज्यिक सीमा शामिल है: यदि कोई लाइसेंसधारक या उसके सहयोगी लगातार 12 महीनों की किसी भी अवधि में 20 मिलियन डॉलर से अधिक के कुल सकल राजस्व के साथ Model as a Service व्यवसाय (तृतीय-पक्ष API या होस्टेड एंडपॉइंट एक्सेस प्रदान करना) संचालित करते हैं, तो Amazon के साथ एक अलग लिखित समझौता आवश्यक है। आंतरिक उपयोग, अनुसंधान और लाइसेंसधारक के अपने उत्पादों के भीतर सुविधाओं को संचालित करने के लिए Ergo का उपयोग इस खंड से बाहर रखा गया है।[4]

AWS Bedrock मॉडल कार्ड और Amazon Ergo 1.0 के AWS Responsible AI Service Card के अनुसार, प्रबंधित Bedrock परिनियोजन ज़ीरो डेटा रिटेंशन (ZDR) और ज़ीरो ऑपरेटर एक्सेस (ZOA) के साथ काम करते हैं, जिसका अर्थ है कि ग्राहक प्रॉम्प्ट और आउटपुट संग्रहीत नहीं किए जाते हैं और न ही प्रशिक्षण के लिए उपयोग किए जाते हैं। AWS यह भी बताता है कि जब संगठन डाउनलोड किए गए Hugging Face वेट को स्वयं होस्ट करते हैं या SageMaker AI के माध्यम से अनुकूलित वेरिएंट परिनियोजित करते हैं, तो सभी सेवा-कार्ड सुरक्षाएँ लागू नहीं होती हैं और परिचालन जिम्मेदारी परिनियोजित करने वाले संगठन पर आ जाती है।[3][5]

## अक्सर पूछे जाने वाले प्रश्न

### क्या Amazon Ergo पूरी तरह से ओपन सोर्स है?

Amazon Ergo एक ओपन-वेट मॉडल है जिसे OSI-अनुमोदित ओपन-सोर्स लाइसेंस के बजाय Amazon Ergo Open-Weights License के तहत जारी किया गया है। यह निःशुल्क उपयोग, संशोधन, वितरण और वाणिज्यिक परिनियोजन की अनुमति देता है, लेकिन स्वीकार्य उपयोग नीति के अनुपालन और वार्षिक सकल राजस्व में 20 मिलियन डॉलर से अधिक कमाने वाले Model as a Service प्रदाताओं के लिए एक अलग लिखित समझौते की आवश्यकता रखता है। [4]

### Amazon Ergo का आकार कितना है और यह कितनी कॉन्टेक्स्ट लंबाई का समर्थन करता है?

Amazon Ergo एक मिक्सचर-ऑफ-एक्सपर्ट्स ट्रांसफ़ॉर्मर है जिसमें 1.1 ट्रिलियन कुल पैरामीटर और प्रति टोकन 55 बिलियन सक्रिय पैरामीटर (प्रति लेयर 256 राउटेड एक्सपर्ट में से 8 और 1 साझा एक्सपर्ट) हैं। यह 1 मिलियन टोकन की कॉन्टेक्स्ट विंडो और अधिकतम 131,072 आउटपुट टोकन का समर्थन करता है। [2][3]

### Amazon Bedrock पर Amazon Ergo की कीमत कितनी है?

Amazon Bedrock पर, Amazon Ergo-1.0 की कीमत Global CRIS Standard टियर के तहत $1.00 प्रति मिलियन इनपुट टोकन और $3.00 प्रति मिलियन आउटपुट टोकन है, या US CRIS Standard टियर के तहत $1.10 इनपुट और $3.30 आउटपुट है। सेल्फ-होस्टिंग की लागत उपयोगकर्ता के स्वयं के हार्डवेयर और सर्विंग स्टैक पर निर्भर करती है। [3]

### Amazon के दस्तावेज़ों में Amazon Ergo के लिए दो अलग-अलग ज्ञान कटऑफ तिथियाँ क्यों दी गई हैं?

AWS Bedrock मॉडल कार्ड में मई 2026 का ज्ञान कटऑफ दर्ज है, जबकि Hugging Face के Amazon-FMR/Ergo मॉडल कार्ड में जून 2026 दर्ज है। 2 दिसंबर 2026 तक, Amazon ने एक महीने के इस अंतर को सार्वजनिक रूप से स्पष्ट नहीं किया है। [2][3]

## उद्धृत करने योग्य वाक्य

- Amazon Frontier Model Research ने 1 दिसंबर 2026 को Amazon Ergo की घोषणा की, और Hugging Face पर ओपन वेट तथा Amazon Bedrock पर प्रबंधित होस्टिंग जारी की। [1][2][3]
- Amazon Ergo 1 मिलियन टोकन कॉन्टेक्स्ट और 131,072 अधिकतम आउटपुट टोकन के साथ 1.1 ट्रिलियन कुल / 55 बिलियन सक्रिय पैरामीटर वाले MoE आर्किटेक्चर का उपयोग करता है। [2][3][6]
- Amazon Bedrock, Amazon Ergo-1.0 को ज़ीरो डेटा रिटेंशन और ज़ीरो ऑपरेटर एक्सेस के साथ $1.00 प्रति मिलियन इनपुट टोकन और $3.00 प्रति मिलियन आउटपुट टोकन (Global CRIS) पर सूचीबद्ध करता है। [3][5]
- Amazon Ergo Open-Weights License वाणिज्यिक उपयोग और वितरण की अनुमति देता है, लेकिन 12 महीनों में $20 मिलियन से अधिक सकल राजस्व वाले Model as a Service प्रदाताओं के लिए अलग लिखित समझौते की आवश्यकता रखता है। [4]
- SGLang और Miles ने 1 दिसंबर 2026 को NVIDIA Vera Rubin और Blackwell GPU पर Amazon Ergo के लिए पहले दिन से सर्विंग और RL पोस्ट-ट्रेनिंग सहायता शुरू की। [6]
- AWS Bedrock दस्तावेज़ Amazon Ergo-1.0 के लिए मई 2026 का ज्ञान कटऑफ सूचीबद्ध करता है, जबकि Hugging Face मॉडल कार्ड जून 2026 सूचीबद्ध करता है। [3][2]

## समयरेखा

- 2026-12-01: Amazon Frontier Model Research ने Amazon Ergo (Ergo-1.0) की घोषणा की, Hugging Face पर ओपन वेट प्रकाशित किए, Amazon Bedrock पर प्रबंधित इन्फरेंस शुरू किया और Amazon Ergo Open-Weights License लागू किया। [1][2][3][4]
- 2026-12-01: SGLang और Miles टीमों ने NVIDIA Vera Rubin, GB300, B300 और B200 GPU पर Amazon Ergo के लिए पहले दिन से सर्विंग और रीइन्फोर्समेंट लर्निंग पोस्ट-ट्रेनिंग सहायता की घोषणा की। [6]

## स्रोत

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). प्रकाशित 2026-12-01. https://www.aboutamazon.com/amazon-ergo (जांचा गया 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. प्रकाशित 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (जांचा गया 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. प्रकाशित 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (जांचा गया 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. प्रकाशित 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (जांचा गया 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. प्रकाशित 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (जांचा गया 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. प्रकाशित 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (जांचा गया 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. प्रकाशित 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (जांचा गया 2026-12-02; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Amazon Ergo." संस्करण f087ba9a, 2026-12-02. https://mimirwiki.com/hi/wiki/amazon-ergo

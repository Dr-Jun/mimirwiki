---
title: "AWS Trainium"
subtitle: "Amazon Web Services द्वारा डिज़ाइन की गई कस्टम डेटा-सेंटर AI प्रशिक्षण और इन्फरेंस एक्सेलरेटर श्रृंखला"
canonical_url: https://mimirwiki.com/hi/wiki/aws-trainium
language: hi
page_class: entity
revision_sha256: 0377d96eaa727ea115f415b5f36dbe3f745d474faec2ea18bff8d43d4ca687c0
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/aws-trainium.md
  txt: https://mimirwiki.com/hi/wiki/aws-trainium.txt
  json: https://mimirwiki.com/hi/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/hi/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Trn1, Trn2 और 3nm Trainium3 पीढ़ी (प्रति Trn3 UltraServer अधिकतम 144 चिप्स तक स्केल करने योग्य) तक फैले AWS Trainium को PyTorch, JAX, HuggingFace और vLLM को सपोर्ट करने वाले AWS Neuron SDK के माध्यम से प्रोग्राम किया जाता है। 1 दिसंबर 2026 को AWS re:Invent में Amazon ने सीमित प्रीव्यू में Trainium3SR पेश किया, जिसमें प्रॉम्प्ट प्रीफिल के लिए Trainium3 को टोकन डिकोड के लिए विशेष SRAM-आधारित चिप के साथ जोड़ा गया है और Amazon Ergo पर प्रति सेकंड 2,200 तक आउटपुट टोकन की गति दर्ज की गई है। Amazon ने यह भी कहा कि 2027 में प्रस्तावित लॉन्च से पहले Trainium4 का लक्ष्य Trainium3 की तुलना में 10 गुना कंप्यूट क्षमता है।

AWS Trainium, Amazon Web Services (AWS) द्वारा Amazon EC2 और Amazon Bedrock पर डीप लर्निंग प्रशिक्षण और इन्फरेंस वर्कलोड के लिए डिज़ाइन किए गए कस्टम डेटा-सेंटर आर्टिफिशियल इंटेलिजेंस एक्सेलरेटर की एक श्रृंखला है।

**अन्य नाम:** Trainium, Trainium3, Trainium3SR, Trainium4

## मुख्य तथ्य

- **डिज़ाइनर:** Amazon Web Services (AWS) [1]
- **Trn3 UltraServer क्षमता:** अधिकतम 144 3nm Trainium3 चिप्स (362 FP8 PFLOPs) [4]
- **Trainium3SR घोषणा:** 1 दिसंबर 2026 (SRAM डिकोड सहयोगी चिप) [1]
- **Trainium4 लक्ष्य:** Trainium3 से 10 गुना कंप्यूट; 2027 में लॉन्च की योजना (स्थिति 2026-12-02) [1]
- **सॉफ्टवेयर स्टैक:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## बुनियादी जानकारी

- **उत्पाद श्रृंखला:** AWS Trainium [1]
- **डेवलपर:** Amazon Web Services (AWS) [1]
- **श्रेणी:** डेटा-सेंटर AI प्रशिक्षण और इन्फरेंस एक्सेलरेटर [4]
- **पीढ़ियां:** Trn1, Trn2, Trainium3 (3nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** अधिकतम 144 चिप्स; NeuronSwitch-v1; प्रति चिप 2 TB/s [4]
- **Trainium3SR भूमिका:** Trainium3 प्रीफिल + SRAM-आधारित चिप डिकोड [1]
- **Trainium4 अनुमान:** Trainium3 से 10 गुना कंप्यूट (आपूर्तिकर्ता लक्ष्य, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## AWS Trainium का परिचय और AWS कस्टम-सिलिकॉन पोर्टफोलियो

AWS Trainium बड़े पैमाने के मशीन लर्निंग और जनरेटिव AI मॉडल के प्रशिक्षण तथा सेवा प्रदान करने के लिए Amazon Web Services द्वारा विशेष रूप से निर्मित AI एक्सेलरेटर श्रृंखला है।[1][4] सामान्य-उद्देश्य कंप्यूटिंग के लिए Graviton प्रोसेसर और सुरक्षा तथा नेटवर्किंग के लिए Nitro चिप्स के साथ, Trainium Amazon के कस्टम-सिलिकॉन पोर्टफोलियो का हिस्सा है, जिसके बारे में Amazon ने बताया कि 2026 की दूसरी तिमाही में इसकी वार्षिक राजस्व दर 25 बिलियन डॉलर से अधिक हो गई थी।[1]

विभिन्न पीढ़ियों में, AWS ने Trn1 इंस्टेंस (अधिकतम 16 Trainium चिप्स और 100 Gbps नेटवर्किंग), Trn2 UltraServers, तथा AWS के पहले 3nm AI चिप Trainium3 पर आधारित Trn3 UltraServers तैनात किए हैं।[4][6]

## AWS Trainium3 UltraServers और AWS Neuron SDK

AWS EC2 दस्तावेज़ीकरण के अनुसार, Amazon EC2 Trn3 UltraServers अधिकतम 144 Trainium3 चिप्स तक स्केल करते हैं जो 362 FP8 PFLOPs तक की क्षमता प्रदान करते हैं और प्रति चिप 2 TB/s बैंडविड्थ पर NeuronSwitch-v1 तथा NeuronLink-v4 के माध्यम से जुड़कर EC2 UltraClusters 3.0 में विस्तारित होते हैं।[4] AWS का कहना है कि Trn3 UltraServers, Trn2 UltraServers की तुलना में 4.4 गुना तक अधिक प्रदर्शन, 3.9 गुना अधिक मेमोरी बैंडविड्थ और प्रति वाट 4 गुना बेहतर प्रदर्शन प्रदान करते हैं।[4]

Trainium पर वर्कलोड AWS Neuron SDK के माध्यम से चलते हैं, जो बिना कोड दोबारा लिखे PyTorch, JAX, HuggingFace Optimum Neuron और vLLM के लिए नेटिव सपोर्ट के साथ ओपन-सोर्स-आधारित कंपाइलर, रनटाइम, प्रोफाइलिंग टूल (Neuron Explorer) और Neuron Kernel Interface (NKI) प्रदान करता है।[4][5]

## AWS Trainium3SR इन्फरेंस आर्किटेक्चर और Trainium4 रोडमैप

1 दिसंबर 2026 को AWS re:Invent में Amazon ने टोकन जनरेशन में मेमोरी-बैंडविड्थ की बाधा को दूर करने के लिए सीमित प्रीव्यू में Trainium3SR का अनावरण किया।[1][2][3] Trainium3SR के डिसएग्रीगेटेड इन्फरेंस स्टैक में, Trainium3 कंप्यूट-गहन प्रॉम्प्ट प्रीफिल को संभालता है जबकि ऑन-चिप SRAM-आधारित विशेष सहयोगी चिप डिकोड चरण को संभालती है, और दोनों एक उच्च-गति स्केल-आउट नेटवर्क और SDK से जुड़े रहते हैं।[1] Amazon ने बताया कि उसका ओपन-वेट मॉडल Amazon Ergo अकेले Trainium3 पर प्रति सेकंड 400 से अधिक आउटपुट टोकन और Trainium3SR के साथ जोड़े जाने पर प्रति सेकंड 2,200 तक आउटपुट टोकन उत्पन्न करता है।[1][7]

1 दिसंबर की उसी घोषणा में, Amazon ने कहा कि उसका अगली पीढ़ी का Trainium4 एक्सेलरेटर 2027 में प्रस्तावित लॉन्च (2027 की दूसरी छमाही के लिए अनुमानित) से पहले प्रशिक्षण और इन्फरेंस के लिए Trainium3 की तुलना में 10 गुना कंप्यूट का लक्ष्य रखता है।[1]

## AWS Trainium के अपुष्ट प्रदर्शन और उपलब्धता विवरण

Trainium3, Trainium3SR (जिसमें Amazon Ergo का प्रति सेकंड 2,200 टोकन का आंकड़ा शामिल है) और Trainium4 के 10 गुना कंप्यूट लक्ष्य के सभी प्रदर्शन तुलना विवरण 2 दिसंबर 2026 तक आपूर्तिकर्ता द्वारा घोषित विशिष्टताएं या लक्ष्य हैं।[1][4]

Trainium3SR के लिए स्वतंत्र तृतीय-पक्ष बेंचमार्क, सामान्य उपलब्धता (GA) तिथियां, आपूर्ति मात्रा, तथा Trainium3SR और Trainium4 के लिए सार्वजनिक ऑन-डिमांड मूल्य निर्धारण अभी भी अपुष्ट हैं।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### Trainium3 और Trainium3SR AI इन्फरेंस कार्य को कैसे विभाजित करते हैं?

एक ही एकीकृत स्टैक के भीतर, Trainium3 कंप्यूट-गहन प्रीफिल चरण (प्रॉम्प्ट पढ़ना) संभालता है, जबकि Trainium3SR की विशेष SRAM-आधारित चिप मेमोरी-बैंडविड्थ-सीमित डिकोड चरण (आउटपुट टोकन उत्पन्न करना) को संभालती है। [1]

### Amazon ने Trainium3SR के लिए कितना प्रदर्शन दर्ज किया?

Amazon ने बताया कि उसका Amazon Ergo मॉडल अकेले Trainium3 पर प्रति सेकंड 400 से अधिक आउटपुट टोकन पर चलता है और Trainium3SR के साथ जोड़े जाने पर प्रति सेकंड 2,200 आउटपुट टोकन तक पहुंचता है। [1][7]

### AWS Trainium4 की वर्तमान स्थिति क्या है?

Amazon ने 1 दिसंबर 2026 को कहा कि Trainium4 का लक्ष्य Trainium3 की तुलना में 10 गुना कंप्यूट है और इसे 2027 में लॉन्च करने की योजना है, तथा उत्पादन और सामान्य उपलब्धता अभी शेष है। [1]

### AWS Trainium के साथ कौन से सॉफ्टवेयर फ्रेमवर्क काम करते हैं?

डेवलपर AWS Neuron SDK का उपयोग करते हैं, जो PyTorch, JAX, HuggingFace Transformers और Optimum Neuron, vLLM, तथा Neuron Kernel Interface (NKI) के माध्यम से कस्टम कर्नेल को सपोर्ट करता है। [4][5]

## उद्धृत करने योग्य वाक्य

- Amazon का कस्टम-सिलिकॉन पोर्टफोलियो (Trainium, Graviton और Nitro) Q2 2026 में 25 बिलियन डॉलर की वार्षिक राजस्व दर से अधिक हो गया। [1]
- Amazon EC2 Trn3 UltraServers प्रति चिप 2 TB/s NeuronLink-v4 बैंडविड्थ के साथ अधिकतम 144 3nm Trainium3 चिप्स (362 FP8 PFLOPs) तक स्केल करते हैं। [4]
- 1 दिसंबर 2026 को, Amazon ने प्रीफिल के लिए Trainium3 को डिकोड के लिए विशेष SRAM-आधारित चिप के साथ जोड़ते हुए Trainium3SR पेश किया। [1][2][3]
- Amazon ने बताया कि Amazon Ergo अकेले Trainium3 पर प्रति सेकंड 400 से अधिक टोकन की तुलना में Trainium3 और Trainium3SR के संयोजन पर प्रति सेकंड 2,200 तक आउटपुट टोकन प्राप्त करता है। [1][7]
- Amazon ने कहा कि 2027 में प्रस्तावित लॉन्च से पहले Trainium4 का लक्ष्य Trainium3 की तुलना में 10 गुना कंप्यूट है। [1]

## समयरेखा

- 2026-Q2: AWS का कस्टम-सिलिकॉन पोर्टफोलियो (Trainium, Graviton, Nitro) 25 बिलियन डॉलर की वार्षिक राजस्व दर को पार करता है। [1]
- 2026-12-01: Amazon ने AWS re:Invent में Trainium3SR (SRAM-आधारित डिकोड सहयोगी चिप) का अनावरण किया और 2027 के लिए Trainium4 के 10 गुना कंप्यूट लक्ष्य को अपडेट किया। [1][2][3]
- 2027: AWS Trainium4 के लिए प्रस्तावित लॉन्च अवधि। [1]

## स्रोत

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). प्रकाशित 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (जांचा गया 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. प्रकाशित 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (जांचा गया 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). प्रकाशित 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (जांचा गया 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (जांचा गया 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (जांचा गया 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (जांचा गया 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). प्रकाशित 2026-12-01. https://www.aboutamazon.com/amazon-ergo (जांचा गया 2026-12-02; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "AWS Trainium." संस्करण 0377d96e, 2026-12-02. https://mimirwiki.com/hi/wiki/aws-trainium

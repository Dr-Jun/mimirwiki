---
title: "सूचना पुनर्प्राप्ति से संवर्धित पाठ生成 (Retrieval-Augmented Generation, RAG)"
subtitle: "बाहरी दस्तावेज़ ढूँढकर भाषा मॉडल के उत्तरों को स्रोतों पर आधारित करने वाली AI संरचना"
canonical_url: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
language: hi
page_class: concept
revision_sha256: 398338277fe637483a25b6c7772c669acb07d626df0a0ee9fc6dec45fb825035
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# सूचना पुनर्प्राप्ति से संवर्धित पाठ生成 (Retrieval-Augmented Generation, RAG)

> RAG बाहरी स्रोतों से जानकारी खोजने की प्रक्रिया को जनरेटिव भाषा मॉडल से जोड़ता है, ताकि उत्तर अद्यतन या विषय-विशेष के स्रोतों पर आधारित हों। मई 2020 में लुईस और सहलेखकों ने इसे सघन वेक्टर पुनर्प्राप्ति (DPR) और पूर्वप्रशिक्षित अनुक्रम-से-अनुक्रम मॉडल को जोड़कर प्रस्तुत किया। बाद में इसमें बिना पुनर्प्रशिक्षण के प्रॉम्प्ट में संदर्भ देना, Self-RAG में मॉडल द्वारा अपने उत्तर की समीक्षा और GraphRAG जैसे रूप शामिल हुए। Azure AI Search और AWS Bedrock जैसे उत्पादन प्लेटफ़ॉर्म पुनर्प्राप्त सामग्री की प्रासंगिकता और उत्तर की स्रोत के प्रति निष्ठा का अलग-अलग मूल्यांकन करते हैं।

सूचना पुनर्प्राप्ति से संवर्धित पाठ निर्माण (Retrieval-Augmented Generation, RAG) एक तकनीक है जिसमें किसी प्रश्न से संबंधित बाहरी दस्तावेज़ या उनके अंश खोजे जाते हैं और पाठ बनाते समय उन्हें संदर्भ के रूप में भाषा मॉडल को दिया जाता है।

**अन्य नाम:** RAG, Retrieval Augmented Generation

## मुख्य तथ्य

- **मूल शोधपत्र:** लुईस और सहलेखक, arXiv:2005.11401 (22 मई 2020) [1]
- **पुनर्प्राप्ति का आधार:** सघन अंश पुनर्प्राप्ति (Dense Passage Retrieval, DPR, अप्रैल 2020) [2]
- **मूल कार्यप्रणाली:** प्रासंगिक अंश खोजकर पाठ बनाने वाले मॉडल को देना [1]
- **प्रमुख रूप:** In-Context RAG, Self-RAG, GraphRAG [4]
- **क्लाउड प्लेटफ़ॉर्म:** Azure AI Search, Amazon Bedrock Knowledge Bases [7]
- **मूल्यांकन का सिद्धांत:** पुनर्प्राप्ति की गुणवत्ता और उत्तर की स्रोत के प्रति निष्ठा को अलग-अलग मापना [5]

## बुनियादी जानकारी

- **श्रेणी:** प्राकृतिक भाषा संसाधन / AI संरचना [5]
- **उत्पत्ति:** लुईस और सहलेखक (2020) [1]
- **स्मृति के प्रकार:** पैरामीट्रिक (मॉडल के भार) + गैर-पैरामीट्रिक (सूचकांक) [1]
- **प्रॉम्प्ट देने की विधि:** In-Context RALM (राम और सहलेखक, जनवरी 2023) [3]
- **स्व-मूल्यांकन:** Self-RAG (असाई और सहलेखक, अक्टूबर 2023) [4]
- **ग्राफ़-आधारित विस्तार:** GraphRAG (एज और सहलेखक, अप्रैल 2024) [6]

## उत्पत्ति और मूल कार्यप्रणाली

लुईस और सहलेखकों ने 22 मई 2020 को सूचना पुनर्प्राप्ति से संवर्धित पाठ निर्माण (RAG) को औपचारिक रूप दिया। इसका उद्देश्य पूरी तरह पैरामीट्रिक भाषा मॉडलों की सीमाओं को दूर करना था। इन मॉडलों का तथ्यात्मक ज्ञान प्रशिक्षण के समय तय हो जाता है और उसकी जाँच करना या उसे अद्यतन करना कठिन होता है।[1] उनकी संरचना में एक पूर्वप्रशिक्षित जनरेटिव मॉडल को सघन अंश पुनर्प्राप्ति (Dense Passage Retrieval, DPR) से बनाए गए गैर-पैरामीट्रिक सघन वेक्टर सूचकांक से जोड़ा गया। उन्होंने पूरे अनुक्रम के स्तर पर दस्तावेज़ का संदर्भ देने की विधि (RAG-Sequence) और प्रत्येक टोकन के स्तर पर संदर्भ देने की विधि (RAG-Token) की तुलना की।[1][2]

## विकास और प्रमुख रूपों में In-Context RAG, Self-RAG और GraphRAG

बाद के शोध ने RAG का विस्तार संयुक्त फ़ाइन-ट्यूनिंग से कहीं आगे किया। In-Context Retrieval-Augmented Language Models (राम और सहलेखक, जनवरी 2023) में दिखाया गया कि जिन भाषा मॉडलों के भार स्थिर रखे जाते हैं, उनके प्रॉम्प्ट के शुरू में पुनर्प्राप्त अंश सीधे जोड़ने से पाठ बनाने वाले मॉडल को दोबारा प्रशिक्षित किए बिना उसका प्रदर्शन सुधरता है।[3]

अधिक उन्नत संरचनाओं में अनुकूली नियंत्रण और संरचित दस्तावेज़-संग्रह जोड़े गए। **Self-RAG** (असाई और सहलेखक, अक्टूबर 2023) में मॉडल को यह तय करने के लिए प्रशिक्षित किया जाता है कि किस समय बाहरी जानकारी खोजनी है और स्व-मूल्यांकन टोकनों (reflection tokens) की मदद से अपने उत्तर की समीक्षा कैसे करनी है।[4] **GraphRAG** (एज और सहलेखक, अप्रैल 2024) दस्तावेज़-संग्रह से इकाइयों के ग्राफ़ और आपस में जुड़ी इकाइयों के समूहों के सारांश तैयार करता है, ताकि पूरे संग्रह से जुड़े व्यापक प्रश्नों का उत्तर दिया जा सके।[6] एक समीक्षा अध्ययन (गाओ और सहलेखक, दिसंबर 2023) इन चरणों को Naive RAG, Advanced RAG और Modular RAG में वर्गीकृत करता है।[5]

## उत्पादन प्रणालियों में खोज सूचकांक और ज्ञान आधार

Microsoft Learn (Azure AI Search) और Amazon Web Services (Amazon Bedrock Knowledge Bases) के दस्तावेज़ों में वर्णित उद्यम प्रणालियों में RAG पाइपलाइन दस्तावेज़ों को खोजयोग्य सूचकांक या ज्ञान आधार में शामिल करती है। हर उपयोगकर्ता प्रश्न के लिए वह खोज परिणामों में सबसे ऊपर आए साक्ष्य अंश चुनती है और उन्हें भाषा मॉडल के प्रॉम्प्ट में देती है, ताकि मॉडल उन स्रोतों पर आधारित उत्तर संदर्भों के साथ तैयार कर सके।[7][8]

## पुनर्प्राप्ति और पाठ निर्माण का अलग-अलग मूल्यांकन क्यों किया जाता है

RAG प्रणाली दो अलग-अलग चरणों में विफल हो सकती है। पुनर्प्राप्ति घटक प्रासंगिक या अद्यतन दस्तावेज़ ढूँढने से चूक सकता है, या पाठ बनाने वाला मॉडल मिले हुए साक्ष्य की अनदेखी कर सकता है या उसे विकृत कर सकता है (हैलुसिनेशन)।[5][7] इसलिए मूल्यांकन की पद्धतियाँ पुनर्प्राप्ति के मापदंडों (प्रासंगिकता, प्रासंगिक सामग्री का कितना हिस्सा मिला यानी रिकॉल, और सामग्री का अद्यतन होना) को पाठ निर्माण के मापदंडों (प्राप्त संदर्भ के प्रति निष्ठा और उत्तर की शुद्धता) से अलग रखती हैं।[5]

जब तक डेटासेट और मूल्यांकन की व्यवस्था समान न हों, अलग-अलग शोधपत्रों में दर्ज शुद्धता के आँकड़ों की सीधे तुलना नहीं की जा सकती। उत्पादन प्रणालियों में यह भी स्वतंत्र रूप से जाँचना आवश्यक है कि दस्तावेज़ों पर पहुँच नियंत्रण लागू हो रहे हैं और सूचकांक को अद्यतन होने में कितना समय लगता है।[5][7][8]

## अक्सर पूछे जाने वाले प्रश्न

### RAG क्या खोजता है और इससे मॉडल के उत्तर पर क्या असर पड़ता है?

पुनर्प्राप्ति घटक किसी बाहरी सूचकांक या ज्ञान आधार में उपयोगकर्ता के प्रश्न से संबंधित अंश ढूँढता है और उन्हें भाषा मॉडल के संदर्भ में जोड़ता है, ताकि मॉडल उन्हीं स्रोतों के आधार पर उत्तर तैयार कर सके। [1][7][8]

### RAG में पुनर्प्राप्ति की गुणवत्ता और उत्तर की शुद्धता का अलग-अलग मूल्यांकन क्यों होता है?

त्रुटि तब हो सकती है जब पुनर्प्राप्ति घटक सही या अद्यतन दस्तावेज़ लाने में विफल रहे, या जब सही संदर्भ मिलने पर भी भाषा मॉडल मनगढ़ंत जानकारी दे। [5][7]

### In-Context RAG, Self-RAG और GraphRAG में क्या अंतर है?

In-Context RAG मॉडल को दोबारा प्रशिक्षित किए बिना प्राप्त पाठ सीधे प्रॉम्प्ट में जोड़ता है। Self-RAG में मॉडल तय करता है कि जानकारी कब खोजनी है और अपने उत्तर की समीक्षा करता है। GraphRAG पूरे दस्तावेज़-संग्रह की जानकारी को समेकित करने के लिए इकाइयों के ग्राफ़ बनाता है। [3][4][6]

### क्या अलग-अलग शोधपत्रों में दिए गए RAG बेंचमार्क स्कोर की सीधे तुलना की जा सकती है?

नहीं। शुद्धता के आँकड़े दस्तावेज़-संग्रह, पुनर्प्राप्ति घटक, पाठ बनाने वाले मॉडल और मूल्यांकन की निर्धारित प्रक्रिया पर निर्भर करते हैं। उत्पादन प्रणालियों में पहुँच अनुमतियों और सूचकांक के अद्यतन होने की भी जाँच करनी होती है। [5][7]

## उद्धृत करने योग्य वाक्य

- लुईस और सहलेखकों ने 22 मई 2020 को एक पूर्वप्रशिक्षित जनरेटिव मॉडल को DPR से बने सघन वेक्टर सूचकांक से जोड़कर RAG प्रस्तुत किया। उन्होंने पूरे अनुक्रम और प्रत्येक टोकन के स्तर पर दस्तावेज़ का संदर्भ देने की विधियों की तुलना की। [1][2]
- RAG पर बाद के शोध में बिना पुनर्प्रशिक्षण के प्रॉम्प्ट में संदर्भ देना (2023), Self-RAG में जानकारी खोजने और अपने उत्तर की समीक्षा करने की क्षमता (2023), और GraphRAG में दस्तावेज़-संग्रह के ग्राफ़ से सारांश बनाना (2024) पेश किए गए। [3][4][6]
- Azure AI Search और Amazon Bedrock Knowledge Bases जैसे क्लाउड प्लेटफ़ॉर्म उद्यम डेटा का सूचकांक बनाकर और खोजे गए अंश बड़े भाषा मॉडलों (LLM) के प्रॉम्प्ट में जोड़कर RAG लागू करते हैं। [7][8]
- RAG के मूल्यांकन में पुनर्प्राप्ति की गुणवत्ता (प्रासंगिकता और सामग्री का अद्यतन होना) को पाठ की स्रोत के प्रति निष्ठा (उत्तर का प्राप्त साक्ष्य से मेल खाना) से अलग मापा जाता है। [5][7]

## समयरेखा

- 2020-04-10: कारपुखिन और सहलेखकों ने Dense Passage Retrieval (DPR, arXiv:2004.04906) जारी किया। [2]
- 2020-05-22: लुईस और सहलेखकों ने Retrieval-Augmented Generation (RAG, arXiv:2005.11401) प्रस्तुत किया। [1]
- 2023-01-31: राम और सहलेखकों ने In-Context Retrieval-Augmented Language Models (arXiv:2302.00083) प्रकाशित किया। [3]
- 2023-10-17: असाई और सहलेखकों ने अनुकूली पुनर्प्राप्ति और स्व-मूल्यांकन वाला Self-RAG (arXiv:2310.11511) प्रस्तुत किया। [4]
- 2024-04-24: एज और सहलेखकों ने दस्तावेज़ों के ग्राफ़ से प्रश्न-केंद्रित सारांश बनाने के लिए GraphRAG (arXiv:2404.16130) प्रकाशित किया। [6]

## स्रोत

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. प्रकाशित 2020-05-22. https://arxiv.org/abs/2005.11401 (जांचा गया 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. प्रकाशित 2020-04-10. https://arxiv.org/abs/2004.04906 (जांचा गया 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. प्रकाशित 2023-01-31. https://arxiv.org/abs/2302.00083 (जांचा गया 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. प्रकाशित 2023-10-17. https://arxiv.org/abs/2310.11511 (जांचा गया 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. प्रकाशित 2023-12-18. https://arxiv.org/abs/2312.10997 (जांचा गया 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. प्रकाशित 2024-04-24. https://arxiv.org/abs/2404.16130 (जांचा गया 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. प्रकाशित 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (जांचा गया 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). प्रकाशित 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (जांचा गया 2026-12-04; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "सूचना पुनर्प्राप्ति से संवर्धित पाठ生成 (Retrieval-Augmented Generation, RAG)." संस्करण 39833827, 2026-12-04. https://mimirwiki.com/hi/wiki/retrieval-augmented-generation

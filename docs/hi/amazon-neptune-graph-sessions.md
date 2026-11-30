---
title: "Amazon Neptune Graph Sessions"
subtitle: "AI एजेंटों और रुक-रुककर चलने वाले कार्यभारों के लिए बनाया गया Amazon Neptune Analytics का प्रबंधित ग्राफ़ कंप्यूट मोड, जिसकी कंप्यूट क्षमता शून्य तक घट सकती है"
canonical_url: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
language: hi
page_class: entity
revision_sha256: 54dc52434938328a99eed6b9883bc99cc1efa0501f95a3e1f1ec78f67ae44198
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions, कंप्यूट क्षमता शून्य तक घटाने वाला Amazon Neptune Analytics का ग्राफ़ कंप्यूट मोड है, जिसे 27 नवंबर 2026 को जारी किया गया। सत्र 4 या 8 s-NCU से शुरू होते हैं और मेमोरी शुरुआती क्षमता के दोगुने तक बढ़ सकती है। सत्र 15 मिनट की निष्क्रियता के बाद कंप्यूट अपने आप बंद कर देते हैं और ग्राफ़ डेटा व वेक्टर इंडेक्स सुरक्षित रखते हुए 20 सेकंड से कम समय में फिर शुरू हो जाते हैं।

Amazon Neptune Graph Sessions, Amazon Neptune Analytics का एक प्रबंधित कंप्यूट मोड है, जिसे Amazon Web Services (AWS) ने 27 नवंबर 2026 को सामान्य रूप से उपलब्ध कराया। यह छोटे ग्राफ़ चलाता है, मेमोरी क्षमता अपने आप समायोजित करता है, 15 मिनट की निष्क्रियता के बाद कंप्यूट क्षमता शून्य कर देता है और अगली क्वेरी आने पर अपने आप फिर शुरू हो जाता है। पहले से आवंटित क्षमता वाले Neptune Analytics ग्राफ़ के लिए कम से कम 16 m-NCU और लगातार चालू रहने वाले समर्पित कंप्यूट संसाधन चाहिए। इसके मुकाबले ग्राफ़ सत्र 4 s-NCU या 8 s-NCU से शुरू होते हैं और रुके रहने के दौरान ग्राफ़ डेटा, वेक्टर इंडेक्स और कॉन्फ़िगरेशन सुरक्षित रखते हैं। AWS ने इस मोड को AI एजेंटों, GraphRAG सहायकों और हर टेनेंट के लिए अलग या रुक-रुककर चलने वाले विश्लेषण कार्यभारों के लिए बनाया है।

**अन्य नाम:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## मुख्य तथ्य

- **सामान्य उपलब्धता:** 27 नवंबर 2026 (AWS) [1]
- **शुरुआती और अधिकतम मेमोरी क्षमता:** 4 s-NCU (8 s-NCU तक) या 8 s-NCU (16 s-NCU तक) (स्थिति 2026-11-30) [1]
- **अपने आप रुकना और फिर शुरू होना:** 15 मिनट की निष्क्रियता के बाद रुकता है, लगभग 30 सेकंड में बनता है और 20 सेकंड से कम समय में फिर शुरू होता है (स्थिति 2026-11-30) [2]
- **उपलब्ध AWS क्षेत्र:** 10 क्षेत्र (अमेरिका के पूर्वी और पश्चिमी क्षेत्र, एशिया-प्रशांत और यूरोप) (स्थिति 2026-11-30) [4]
- **प्रति क्षेत्र डिफ़ॉल्ट कोटा:** कुल अधिकतम 25 सत्र, जिनमें अधिकतम 10 सक्रिय सत्र (सीमाएँ बदली जा सकती हैं) (स्थिति 2026-11-30) [4]

## बुनियादी जानकारी

- **प्रदाता:** Amazon Web Services (AWS) [1]
- **मूल सेवा:** Amazon Neptune Analytics [2]
- **जारी होने की तारीख:** 27 नवंबर 2026 [6]
- **क्षमता की इकाई:** s-NCU (सत्रों के लिए Neptune की क्षमता इकाई) [1]
- **निष्क्रियता पर अपने आप रुकने का समय:** बिना ट्रैफ़िक के 15 मिनट [3]
- **ग्राफ़ स्नैपशॉट:** ग्राफ़ सत्रों में समर्थित नहीं [4]
- **कॉन्फ़िगरेशन पैरामीटर:** computeConfiguration (पदावनत पैरामीटर provisionedMemory की जगह) [6]

## Amazon Neptune Graph Sessions की संरचना और क्षमता का समायोजन

Amazon Neptune Graph Sessions में वही Neptune Analytics इंजन, API, कंसोल और AWS Identity and Access Management (IAM) की अनुमतियाँ इस्तेमाल होती हैं जो पहले से आवंटित क्षमता वाले Neptune Analytics ग्राफ़ में होती हैं। अंतर कंप्यूट संसाधनों के आवंटन और उनके शुल्क की गणना में है।[2][5] डेवलपर पहले से आवंटित क्षमता वाले ग्राफ़ और ग्राफ़ सत्र के बीच चयन करने के लिए अनिवार्य `computeConfiguration` पैरामीटर का उपयोग करते हैं। यह पैरामीटर 27 नवंबर 2026 को पेश किया गया, जब `provisionedMemory` को पदावनत घोषित किया गया।[5][6]

हर ग्राफ़ सत्र 4 s-NCU (सत्रों के लिए Neptune की क्षमता इकाई) या 8 s-NCU कार्यशील मेमोरी से शुरू होता है। मेमोरी शुरुआती क्षमता के दोगुने तक बढ़ सकती है, यानी 4 s-NCU वाले सत्र के लिए 8 s-NCU तक और 8 s-NCU वाले सत्र के लिए 16 s-NCU तक।[1] AWS के अनुसार, ग्राफ़ सत्र लगभग 30 सेकंड में बन जाते हैं। इन्हें एजेंट-आधारित कार्यभारों, GraphRAG सहायकों और हर टेनेंट के लिए अलग ग्राफ़ को ध्यान में रखकर बनाया गया है, जहाँ ट्रैफ़िक रुक-रुककर आता है या उसका पूर्वानुमान लगाना कठिन होता है।[1][2]

## Amazon Neptune Graph Sessions में अपने आप रुकना, फिर शुरू होना और बिलिंग

Amazon Neptune Graph Sessions कंप्यूट संसाधनों के संचालन का पूरा चक्र अपने आप संभालता है। सत्र शुरू या बंद करने के लिए मैन्युअल कॉल की आवश्यकता नहीं होती।[3] चालू सत्र इंजन के पूरे प्रदर्शन के साथ क्वेरी संसाधित करता है और Amazon CloudWatch मेट्रिक भेजता है। इस्तेमाल हुई मेमोरी के आधार पर प्रति सेकंड कंप्यूट शुल्क लगता है, जिसकी गणना चुनी गई शुरुआती क्षमता से कम पर नहीं होती। स्टोरेज का शुल्क अलग से लगता है।[3]

15 मिनट तक कोई ट्रैफ़िक न आने पर सत्र अपने आप रुक जाता है और उसकी कंप्यूट क्षमता शून्य हो जाती है।[1][3] सत्र रुका रहने के दौरान AWS उसका ग्राफ़ डेटा, वेक्टर इंडेक्स और कॉन्फ़िगरेशन सुरक्षित रखता है, इसलिए डेटा दोबारा लोड करने की ज़रूरत नहीं पड़ती। इस दौरान खाते पर केवल सुरक्षित रखे गए डेटा के स्टोरेज का शुल्क लगता है।[3][5] नई क्वेरी आने पर सत्र 20 सेकंड से कम समय में अपने आप फिर शुरू हो जाता है।[2][5]

## Amazon Neptune Graph Sessions और पहले से आवंटित क्षमता वाले ग्राफ़ की तुलना

AWS के दस्तावेज़ कार्यभार की निरंतरता, न्यूनतम क्षमता और समर्थित सुविधाओं के आधार पर Amazon Neptune Graph Sessions और पहले से आवंटित क्षमता वाले Neptune Analytics ग्राफ़ में अंतर बताते हैं।[1][4][5]

| विशेषता | Neptune Graph Sessions | पहले से आवंटित क्षमता वाले ग्राफ़ |
| --- | --- | --- |
| न्यूनतम क्षमता | 4 s-NCU या 8 s-NCU | कम से कम 16 m-NCU |
| कंप्यूट संसाधनों का संचालन | 15 मिनट की निष्क्रियता के बाद क्षमता शून्य हो जाती है और सत्र 20 सेकंड से कम समय में फिर शुरू होता है | ग्राफ़ बंद या हटाए जाने तक समर्पित कंप्यूट संसाधन चालू रहते हैं |
| उपयुक्त कार्यभार | AI एजेंट, GraphRAG, हर टेनेंट के लिए अलग ग्राफ़ और रुक-रुककर आने वाली क्वेरियाँ | चौबीसों घंटे लगातार चलने वाली पाइपलाइनें, अधिक मेमोरी की ज़रूरत और पहली क्वेरी के प्रतिक्रिया समय पर सख्त सीमा |
| ग्राफ़ स्नैपशॉट | समर्थित नहीं | समर्थित (प्रति क्षेत्र डिफ़ॉल्ट कोटा 50) |
| प्रति क्षेत्र डिफ़ॉल्ट कोटा | कुल 25 सत्र, जिनमें 10 सक्रिय हो सकते हैं (बदला जा सकता है) | पहले से आवंटित क्षमता वाले 10 ग्राफ़ (बदला जा सकता है) |

30 नवंबर 2026 तक, Amazon Neptune Graph Sessions 10 AWS क्षेत्रों में उपलब्ध था: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` और `eu-north-1`।[4] प्रति सेकंड संसाधित अनुरोधों की संख्या vCPU के साथ बढ़ती है और 4 vCPU पर लगभग 40 अनुरोध प्रति सेकंड तक पहुँचती है। यदि कोई खाता सक्रिय ग्राफ़ सत्रों की अधिकतम सीमा (डिफ़ॉल्ट रूप से 10) तक पहुँच जाता है, तो क्वेरी आने पर रुका हुआ सत्र अपने आप शुरू नहीं हो सकता।[4]

## Amazon Neptune Graph Sessions पर उपलब्ध जानकारी और अपुष्ट विवरण

Amazon Neptune Graph Sessions के इस लेख में दिए गए विनिर्देश AWS की 27 नवंबर 2026 की घोषणा और Neptune Analytics की उपयोगकर्ता मार्गदर्शिका पर आधारित हैं। इन स्रोतों की जाँच 30 नवंबर 2026 को की गई।[1][2][3][4][5][6] वास्तविक कार्यभारों का कुल बिल, क्वेरी के प्रतिक्रिया समय के स्वतंत्र बेंचमार्क और अलग-अलग आकार के ग्राफ़ के लिए सत्र फिर शुरू होने में लगने वाले सटीक समय की पुष्टि AWS के दस्तावेज़ों के बाहर नहीं हुई है।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### Amazon Neptune Graph Sessions और पहले से आवंटित क्षमता वाले Neptune Analytics ग्राफ़ में क्या अंतर है?

Neptune Graph Sessions की शुरुआती क्षमता 4 या 8 s-NCU होती है। यह 15 मिनट की निष्क्रियता के बाद अपने आप कंप्यूट बंद कर देता है और 20 सेकंड से कम समय में फिर शुरू हो जाता है। पहले से आवंटित क्षमता वाले ग्राफ़ को कम से कम 16 m-NCU चाहिए। उनके समर्पित कंप्यूट संसाधन लगातार चालू रहते हैं और उनमें ग्राफ़ स्नैपशॉट का समर्थन है। [1][4][5]

### क्या Neptune ग्राफ़ सत्र की कंप्यूट क्षमता शून्य होने पर ग्राफ़ डेटा खो जाता है?

नहीं। 15 मिनट तक कोई ट्रैफ़िक न आने पर सत्र अपने आप रुक जाता है। AWS उसका ग्राफ़ डेटा, वेक्टर इंडेक्स और कॉन्फ़िगरेशन सुरक्षित रखता है, इसलिए सत्र फिर शुरू होने पर डेटा दोबारा लोड करने की ज़रूरत नहीं पड़ती। सत्र रुका रहने के दौरान केवल स्टोरेज का शुल्क लगता है। [3][5]

### Amazon Neptune Graph Sessions किन AWS क्षेत्रों में उपलब्ध है?

30 नवंबर 2026 तक, Neptune Graph Sessions 10 क्षेत्रों में उपलब्ध था: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 और eu-north-1। [4]

### Amazon Neptune Graph Sessions पर कौन-से कोटा लागू होते हैं?

प्रति क्षेत्र डिफ़ॉल्ट कोटा कुल 25 ग्राफ़ सत्रों और एक समय में अधिकतम 10 चालू सत्रों की अनुमति देता है। ये सीमाएँ बदली जा सकती हैं। सक्रिय सत्रों की सीमा पूरी होने पर नई क्वेरी आने से रुके हुए सत्र अपने आप शुरू नहीं होते। [4]

## उद्धृत करने योग्य वाक्य

- AWS ने Amazon Neptune Graph Sessions को 27 नवंबर 2026 को सामान्य रूप से उपलब्ध कराया। [1][6]
- Neptune Graph Sessions की शुरुआती मेमोरी क्षमता 4 s-NCU (8 s-NCU तक बढ़ सकती है) या 8 s-NCU (16 s-NCU तक बढ़ सकती है) होती है। पहले से आवंटित क्षमता वाले ग्राफ़ के लिए कम से कम 16 m-NCU चाहिए। [1]
- Neptune ग्राफ़ सत्र लगभग 30 सेकंड में बनता है, 15 मिनट तक कोई ट्रैफ़िक न आने पर अपने आप रुक जाता है और क्वेरी आने पर 20 सेकंड से कम समय में फिर शुरू हो जाता है। [2][3]
- रुके हुए Neptune ग्राफ़ सत्र अपना ग्राफ़ डेटा, वेक्टर इंडेक्स और कॉन्फ़िगरेशन सुरक्षित रखते हैं। इस दौरान केवल स्टोरेज का शुल्क लगता है। [3][5]
- 30 नवंबर 2026 तक, Neptune Graph Sessions 10 AWS क्षेत्रों में उपलब्ध था और उसमें ग्राफ़ स्नैपशॉट का समर्थन नहीं था। इसका डिफ़ॉल्ट कोटा प्रति क्षेत्र कुल 25 और अधिकतम 10 सक्रिय सत्र था। ये सीमाएँ बदली जा सकती हैं। [4]

## समयरेखा

- 2026-03-09: AWS ने Amazon Neptune Analytics की उपलब्धता 14 और AWS क्षेत्रों तक बढ़ाई। [6]
- 2026-10-30: AWS ने Neptune Analytics में bfs.path, समुदाय पहचान के लिए Leiden एल्गोरिदम और आइगेनवेक्टर केंद्रीयता के एल्गोरिदम जोड़े। [6]
- 2026-11-27: AWS ने Amazon Neptune Graph Sessions को सामान्य रूप से उपलब्ध कराया और computeConfiguration पैरामीटर पेश किया। [1][6]

## स्रोत

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). प्रकाशित 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (जांचा गया 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (जांचा गया 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (जांचा गया 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (जांचा गया 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (जांचा गया 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (जांचा गया 2026-11-30; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Amazon Neptune Graph Sessions." संस्करण 54dc5243, 2026-11-30. https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions

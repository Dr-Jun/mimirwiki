---
title: "SenseNova RoboRSI"
subtitle: "VLA नीतियों और नियंत्रण नीति के रूप में कोड को जोड़ने वाला SenseTime का देहधारी AI रोबोटिक्स फ्रेमवर्क और 27 अरब पैरामीटर वाला खुला मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/sensenova-roborsi
language: hi
page_class: entity
revision_sha256: 0561d8b75b20d3abd17a0e42b3a56e86d8619d76bf104a04803d8bc06df33a3c
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/hi/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/hi/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/hi/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI, नवंबर 2026 में जारी SenseTime का खुला देहधारी AI फ्रेमवर्क और 27 अरब पैरामीटर वाला मॉडल (SenseNova-RoboRSI-27B) है। यह दृष्टि-भाषा-क्रिया (VLA) नीतियों को सीधे कोड-आधारित रोबोट नियंत्रण से जोड़ता है। SenseTime के अनुसार, RoboDojo सिमुलेशन में इसका स्कोर 34.7 था, जबकि Preview का स्कोर 10.0 था। वास्तविक परीक्षणों में Piper X ने 10 में से 9 बार ब्लॉक जमाए और Piper ने 10 में से 6 बार वस्तुएँ उठाकर रखीं।

SenseNova RoboRSI एक देहधारी कृत्रिम बुद्धिमत्ता (embodied AI) फ्रेमवर्क और 27 अरब पैरामीटर वाला खुला मॉडल (`SenseNova-RoboRSI-27B`) है। SenseTime की SenseNova टीम ने इसे नवंबर 2026 के अंत में वस्तुओं को संभालने वाले रोबोटिक एजेंट बनाने, उनका मूल्यांकन करने और उन्हें पुनरावृत्त ढंग से सुधारने के लिए जारी किया। पहले का Preview संस्करण मुख्यतः पूर्वनिर्धारित दृष्टि-भाषा-क्रिया (vision-language-action, VLA) कौशलों पर निर्भर था। पूर्ण संस्करण में एकीकृत टूलसेट के ज़रिए VLA नीतियों के निष्पादन को कोड के माध्यम से सीधे नियंत्रण (code-as-policy) से जोड़ा गया है। इससे मॉडल प्रस्तावित गतियों की जाँच कर सकता है, गति-पथ का कुछ हिस्सा निष्पादित कर सकता है या निष्पादन से मिली प्रतिक्रिया के आधार पर ग्रिपर की स्थिति तय करने के लिए कोड लिख सकता है। SenseTime ने RoboDojo सिमुलेशन बेंचमार्क पर 34.7 का औसत स्कोर और Piper तथा Piper X रोबोटिक भुजाओं पर किए गए वास्तविक परीक्षणों के नतीजे बताए।

**अन्य नाम:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## मुख्य तथ्य

- **डेवलपर:** SenseTime (OpenSenseNova / SenseNova टीम) [2]
- **मॉडल का आकार और रिलीज़:** 27 अरब पैरामीटर वाला SenseNova-RoboRSI-27B, पूर्ण रिलीज़ (25 से 27 नवंबर 2026) (स्थिति 2026-11-30) [1]
- **नियंत्रण आर्किटेक्चर:** मॉडल और उसके संचालन तंत्र (हार्नेस) के संयुक्त विकास के ज़रिए VLA और कोड-आधारित नियंत्रण का एकीकरण [1]
- **RoboDojo सिमुलेशन बेंचमार्क:** 34.7 का औसत स्कोर (Preview के 10.0 का 3.47 गुना, डेवलपर के अनुसार) (स्थिति 2026-11-26) [2]
- **वास्तविक रोबोट पर परीक्षण:** ब्लॉक जमाने में 10 में से 9 सफलताएँ (Piper X) और वस्तुएँ उठाकर रखने में 10 में से 6 सफलताएँ (Piper) (स्थिति 2026-11-26) [2]

## बुनियादी जानकारी

- **डेवलपर:** SenseTime (SenseNova) [2]
- **जारी किया गया मॉडल:** SenseNova-RoboRSI-27B [5]
- **रिलीज़ की तारीखें:** 25 नवंबर 2026 (ब्लॉग), 26 नवंबर 2026 (समाचार), 27 नवंबर 2026 (Hugging Face) [1]
- **मुख्य नियंत्रण पद्धति:** एकीकृत टूलसेट के साथ VLA और नियंत्रण नीति के रूप में कोड [1]
- **सिमुलेशन बेंचमार्क:** RoboDojo (दो भुजाओं से वस्तुओं को संभालने का बेंचमार्क) [6]
- **सार्वजनिक रिपॉज़िटरी:** GitHub (OpenSenseNova) और Hugging Face (sensenova) [3]

## SenseNova RoboRSI में VLA और कोड-आधारित नियंत्रण का आर्किटेक्चर

SenseTime की SenseNova टीम के अनुसार, SenseNova RoboRSI देहधारी एजेंट बनाने, उनका मूल्यांकन करने और उन्हें पुनरावृत्त ढंग से सुधारने का एकीकृत फ्रेमवर्क है। इसमें मॉडल और उसके संचालन तंत्र (हार्नेस) को साथ-साथ विकसित किया जाता है।[1][3][4] पहले के `SenseNova-RoboRSI-27B-Preview` संस्करण में डेवलपर हर कार्य के लिए अलग कौशल उपलब्ध कराते थे और मॉडल रोबोट को चलाने के लिए मुख्यतः पूर्वनिर्धारित दृष्टि-भाषा-क्रिया (VLA) नीतियों को सक्रिय करता था।[1][2]

25 और 26 नवंबर 2026 को घोषित `SenseNova-RoboRSI-27B` के पूर्ण संस्करण में SenseTime ने सभी कार्यों के लिए एक ही टूलसेट उपलब्ध कराया। इससे 27 अरब पैरामीटर वाला मॉडल खुद तय कर सकता है कि कब VLA नीति सक्रिय करनी है, उसके सुझाए गए गति-पथ की जाँच करनी है, गति-पथ का केवल एक हिस्सा निष्पादित करना है या रोबोटिक ग्रिपर की स्थिति तय करने के लिए सीधे कोड लिखना है और निष्पादन से मिली प्रतिक्रिया के आधार पर आगे की क्रियाओं का समन्वय करना है।[1][2][4]

## RoboDojo सिमुलेशन बेंचमार्क और वास्तविक रोबोट परीक्षणों में अंतर

SenseNova RoboRSI के दस्तावेज़ों और घोषणाओं में **सिमुलेशन में मूल्यांकन** और **वास्तविक रोबोट पर परीक्षण** अलग-अलग बताए गए हैं। दोनों में कार्य, हार्डवेयर और सफलता के मानदंड अलग हैं।[2][5][6]

- **सिमुलेशन बेंचमार्क (RoboDojo)**: RoboDojo दो भुजाओं वाले रोबोट की वस्तुओं को संभालने की क्षमता का मूल्यांकन करता है। इसमें वस्तुओं के साथ अंतःक्रिया, स्थानिक तर्क, स्मृति और लंबे क्रिया-क्रम वाले कार्य शामिल हैं।[6] SenseTime के अनुसार, `SenseNova-RoboRSI-27B` ने RoboDojo पर औसतन **34.7 अंक** प्राप्त किए। यह Preview संस्करण के 10.0 अंकों का 3.47 गुना है और RoboDojo टीम द्वारा दर्ज GPT-6-Astra के स्कोर से अधिक है।[2]
- **वास्तविक रोबोट पर परीक्षण (सिमुलेशन से वास्तविक रोबोट पर स्थानांतरण)**: SenseTime के अनुसार, सिमुलेशन में सीखे गए मॉडल वज़नों का उपयोग करते हुए पूर्ण संस्करण ने **Piper X** रोबोटिक भुजा पर **10 में से 9 परीक्षणों** में ब्लॉक एक-दूसरे के ऊपर जमाए और **Piper** रोबोटिक भुजा पर **10 में से 6 परीक्षणों** में विभिन्न वस्तुएँ उठाकर रखीं।[2]

## SenseNova RoboRSI की ओपन-सोर्स रिपॉज़िटरी और मॉडल कार्ड

SenseTime ने SenseNova RoboRSI फ्रेमवर्क, बेंचमार्क एकीकरण और मॉडल वज़न GitHub और Hugging Face की सार्वजनिक रिपॉज़िटरी में उपलब्ध कराए।[3][4][5][6] GitHub रिपॉज़िटरी (`OpenSenseNova/SenseNova-RoboRSI`) में तकनीकी विवरण (`docs/sensenova-roborsi-27b.md`) और RoboDojo मूल्यांकन का एकीकरण (`benchmarks/robodojo/README.md`) उपलब्ध हैं। Hugging Face पर `sensenova/SenseNova-RoboRSI-27B` का मॉडल कार्ड (27 नवंबर 2026 को अद्यतन) और 25 नवंबर 2026 की सामुदायिक तकनीकी ब्लॉग पोस्ट उपलब्ध हैं।[1][3][4][5][6]

## SenseNova RoboRSI के बारे में उपलब्ध जानकारी का दायरा और अपुष्ट विवरण

SenseNova RoboRSI पर इस लेख में दिए गए प्रदर्शन स्कोर, कार्यों की संख्या और आर्किटेक्चर के विवरण केवल SenseTime की आधिकारिक समाचार विज्ञप्ति, Hugging Face के मॉडल कार्ड और ब्लॉग पोस्ट, तथा GitHub के दस्तावेज़ों से लिए गए हैं। इन स्रोतों का सत्यापन 30 नवंबर 2026 को किया गया था।[1][2][3][4][5][6] अन्य रोबोटिक हार्डवेयर या परिवेशों में स्वतंत्र पक्षों द्वारा इन नतीजों को दोहराए जाने और लंबे समय तक संचालन की विश्वसनीयता की पुष्टि अभी बाकी है।[2]

## अक्सर पूछे जाने वाले प्रश्न

### SenseNova RoboRSI क्या है?

SenseNova RoboRSI, SenseTime का ओपन-सोर्स देहधारी AI फ्रेमवर्क और 27 अरब पैरामीटर वाला मॉडल (SenseNova-RoboRSI-27B) है। यह रोबोट से वस्तुएँ संभालने के लिए दृष्टि-भाषा-क्रिया (VLA) नीतियों को कोड के माध्यम से सीधे नियंत्रण से जोड़ता है। [1][2][3]

### SenseNova RoboRSI के सिमुलेशन बेंचमार्क और वास्तविक रोबोट परीक्षणों में क्या अंतर है?

SenseTime के अनुसार, दो भुजाओं वाले रोबोट के लिए बने RoboDojo सिमुलेशन बेंचमार्क पर पूर्ण संस्करण का औसत स्कोर 34.7 था और Preview का स्कोर 10.0 था। वास्तविक हार्डवेयर पर सिमुलेशन में प्रशिक्षित मॉडल वज़नों का उपयोग करके Piper X भुजा ने 10 में से 9 परीक्षणों में ब्लॉक जमाए और Piper भुजा ने 10 में से 6 परीक्षणों में वस्तुएँ उठाकर रखीं। [2][6]

### SenseNova-RoboRSI-27B-Preview की तुलना में पूर्ण संस्करण में क्या बदला?

Preview संस्करण मुख्यतः हर कार्य के लिए पहले से तय VLA कौशलों पर निर्भर था। पूर्ण संस्करण सभी कार्यों के लिए एक ही टूलसेट देता है, जिससे मॉडल खुद तय कर सकता है कि VLA नीति सक्रिय करनी है, गति का कुछ हिस्सा निष्पादित करना है या सीधे नियंत्रण कोड लिखना है। [1][2]

### SenseNova RoboRSI के मॉडल वज़न और बेंचमार्क कोड कहाँ उपलब्ध हैं?

फ्रेमवर्क, तकनीकी दस्तावेज़ और RoboDojo एकीकरण GitHub पर OpenSenseNova/SenseNova-RoboRSI में उपलब्ध हैं। 27 अरब पैरामीटर वाले मॉडल के वज़न Hugging Face पर sensenova/SenseNova-RoboRSI-27B में उपलब्ध हैं। [3][5][6]

## उद्धृत करने योग्य वाक्य

- SenseNova-RoboRSI-27B, SenseTime का 27 अरब पैरामीटर वाला देहधारी AI मॉडल है, जो दृष्टि-भाषा-क्रिया (VLA) नीतियों को कोड के माध्यम से सीधे नियंत्रण से जोड़ता है। [1][2]
- SenseTime के अनुसार, SenseNova-RoboRSI-27B ने RoboDojo सिमुलेशन बेंचमार्क पर औसतन 34.7 अंक प्राप्त किए, जो Preview संस्करण के 10.0 अंकों का 3.47 गुना है। [2]
- SenseTime के अनुसार, सिमुलेशन में सीखे गए मॉडल वज़नों को वास्तविक रोबोट पर आज़माने वाले परीक्षणों में Piper X भुजा ने 10 में से 9 बार ब्लॉक जमाए और Piper भुजा ने 10 में से 6 बार वस्तुएँ उठाकर रखीं। [2]
- RoboDojo वस्तुओं के साथ अंतःक्रिया, स्थानिक तर्क, स्मृति और लंबे क्रिया-क्रम वाले कार्यों के ज़रिए दो भुजाओं वाले रोबोट की वस्तुओं को संभालने की क्षमता का मूल्यांकन करता है। [6]

## समयरेखा

- 2026-11-25: SenseNova ने Hugging Face पर एक तकनीकी ब्लॉग प्रकाशित किया, जिसमें बताया गया कि मॉडल और उसके संचालन तंत्र (हार्नेस) के संयुक्त विकास से VLA और कोड-आधारित नियंत्रण को कैसे जोड़ा गया। [1]
- 2026-11-26: SenseTime ने SenseNova-RoboRSI-27B के पूर्ण संस्करण की घोषणा की और RoboDojo पर 34.7 का स्कोर तथा वास्तविक Piper और Piper X भुजाओं पर किए गए परीक्षणों के नतीजे बताए। [2]
- 2026-11-27: Hugging Face पर sensenova/SenseNova-RoboRSI-27B मॉडल की रिपॉज़िटरी और GitHub पर बेंचमार्क दस्तावेज़ अद्यतन किए गए। [3][5]

## स्रोत

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). प्रकाशित 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (जांचा गया 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. प्रकाशित 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (जांचा गया 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (जांचा गया 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (जांचा गया 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). प्रकाशित 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (जांचा गया 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (जांचा गया 2026-11-30; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "SenseNova RoboRSI." संस्करण 0561d8b7, 2026-11-30. https://mimirwiki.com/hi/wiki/sensenova-roborsi

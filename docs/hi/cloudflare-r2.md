---
title: "Cloudflare R2"
subtitle: "Cloudflare की प्रबंधित, S3-संगत ऑब्जेक्ट स्टोरेज सेवा, जिसमें आउटबाउंड डेटा ट्रांसफ़र का कोई शुल्क नहीं है"
canonical_url: https://mimirwiki.com/hi/wiki/cloudflare-r2
language: hi
page_class: entity
revision_sha256: 7942b8c54ebc56f9148bd37dcf7a3edaad344bc27fb48d73b024356c86243188
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/hi/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/hi/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/hi/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/hi/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare ने अपनी प्रबंधित ऑब्जेक्ट स्टोरेज सेवा R2 की घोषणा 28 सितंबर 2021 को की और इसे 21 सितंबर 2022 को आम तौर पर उपलब्ध कराया। इसके बकेट में रखे ऑब्जेक्ट Amazon S3-संगत API या Cloudflare Workers की नेटिव बाइंडिंग से एक्सेस किए जा सकते हैं। इंटरनेट इग्रेस निःशुल्क है। शुल्क संग्रहीत डेटा की मात्रा, क्लास A और B के ऑपरेशनों और Infrequent Access में डेटा पुनर्प्राप्ति पर आधारित है। R2 ऑब्जेक्ट पर सीधे किए गए ऑपरेशनों में विश्व स्तर पर सशक्त संगति (strong consistency) मिलती है।

Cloudflare R2 एक प्रबंधित, वितरित ऑब्जेक्ट स्टोरेज सेवा है। यह असंरचित डेटा को बकेट में संग्रहीत करती है, Amazon S3-संगत API और Cloudflare Workers बाइंडिंग उपलब्ध कराती है और इंटरनेट पर आउटबाउंड डेटा ट्रांसफ़र (इग्रेस) की बैंडविड्थ के लिए कोई शुल्क नहीं लेती।

**अन्य नाम:** R2, Cloudflare R2 Storage

## मुख्य तथ्य

- **सेवा प्रदाता:** Cloudflare [1]
- **घोषणा / सामान्य उपलब्धता:** 28 सितंबर 2021 / 21 सितंबर 2022 [2]
- **इग्रेस बैंडविड्थ शुल्क:** निःशुल्क ($0) [4]
- **Standard स्टोरेज की दर:** $0.015 प्रति GB-माह [4]
- **Infrequent Access की दर:** $0.01 प्रति GB-माह + डेटा पुनर्प्राप्ति के लिए $0.01 प्रति GB [4]
- **संगति मॉडल:** सीधे किए गए ऑपरेशनों के लिए विश्व स्तर पर सशक्त संगति [7]

## बुनियादी जानकारी

- **श्रेणी:** क्लाउड ऑब्जेक्ट स्टोरेज [3]
- **डेवलपर:** Cloudflare, Inc. [1]
- **इंटरफ़ेस:** S3-संगत API, Workers की R2 बाइंडिंग [5]
- **क्लास A ऑपरेशन (Standard):** $4.50 प्रति दस लाख अनुरोध (स्थिति बदलने वाले) [4]
- **क्लास B ऑपरेशन (Standard):** $0.36 प्रति दस लाख अनुरोध (पढ़ने वाले) [4]
- **स्टोरेज श्रेणियाँ:** Standard और Infrequent Access [9]

## परिचय और सेवा का इतिहास

Cloudflare ने 28 सितंबर 2021 को R2 Object Storage की घोषणा उन क्लाउड ऑब्जेक्ट स्टोरेज सेवाओं के विकल्प के रूप में की जो आउटबाउंड डेटा ट्रांसफ़र (इग्रेस) के लिए काफ़ी शुल्क लेती हैं। कंपनी ने R2 को 21 सितंबर 2022 को आम तौर पर उपलब्ध कराया।[1][2]

R2 असंरचित डेटा को बकेट और ऑब्जेक्ट में व्यवस्थित करता है और सीधे Cloudflare के वैश्विक नेटवर्क से जुड़ता है। इससे ऐप्लिकेशन इंटरनेट इग्रेस के लिए प्रति गीगाबाइट शुल्क दिए बिना एसेट, बैकअप, डेटासेट और ऐप्लिकेशन फ़ाइलें उपलब्ध करा सकते हैं।[3][4]

## मूल्य निर्धारण और स्टोरेज श्रेणियाँ

सभी स्टोरेज श्रेणियों में इंटरनेट इग्रेस बैंडविड्थ निःशुल्क है। Cloudflare R2 हर महीने संग्रहीत डेटा की मात्रा और दो श्रेणियों के अनुरोधों के लिए शुल्क लेता है। क्लास A में अपलोड और सूची निकालने जैसे ऑपरेशन शामिल हैं, जबकि क्लास B में पढ़ने के ऑपरेशन आते हैं।[4]

Cloudflare के मूल्य निर्धारण दस्तावेज़ (30 अक्टूबर 2026 को अद्यतन) के अनुसार, **Standard स्टोरेज** की दर $0.015 प्रति GB-माह है। क्लास A के दस लाख ऑपरेशनों के लिए $4.50 और क्लास B के दस लाख ऑपरेशनों के लिए $0.36 का शुल्क है। डेटा पुनर्प्राप्ति का कोई शुल्क नहीं है। **Infrequent Access स्टोरेज** की दर कम है, $0.01 प्रति GB-माह। इसमें क्लास A के दस लाख ऑपरेशनों के लिए $9.00, क्लास B के दस लाख ऑपरेशनों के लिए $0.90 और डेटा पुनर्प्राप्ति की प्रोसेसिंग के लिए $0.01 प्रति GB का शुल्क लगता है।[4][9] हर खाते के पहले 100,000 बकेट शामिल हैं। अतिरिक्त बकेट पर $0.10 प्रति बकेट-माह का शुल्क लगता है।[4]

## S3 API संगतता और Workers बाइंडिंग

डेवलपर मौजूदा S3 SDK और टूल के साथ Amazon S3-संगत HTTP API के ज़रिए R2 का उपयोग कर सकते हैं। वे नेटिव R2 बकेट बाइंडिंग के ज़रिए Cloudflare Workers के भीतर भी सीधे इसका उपयोग कर सकते हैं।[3][5][6]

Cloudflare की S3 संगतता तालिका के अनुसार, समर्थन हर S3 ऑपरेशन और हेडर के लिए अलग हो सकता है। इसलिए AWS S3 से स्थानांतरित होने वाले ऐप्लिकेशन के लिए ज़रूरी सुविधाओं की संगतता अलग-अलग जाँचनी चाहिए।[5] Workers बाइंडिंग की मदद से सर्वरलेस कोड सीधे `get`, `put`, `delete`, `head` और `list` जैसे कम विलंब वाले मेथड का उपयोग कर सकता है।[6]

## सशक्त संगति और सार्वजनिक बकेट की कैशिंग

R2 बकेट और ऑब्जेक्ट पर सीधे किए गए ऑपरेशनों में विश्व स्तर पर सशक्त संगति मिलती है। किसी डेटा को लिखने, अपडेट करने या मिटाने का ऑपरेशन सफल होते ही, उसके बाद दुनिया में कहीं से भी सीधे पढ़ने पर नवीनतम स्थिति दिखती है।[7]

अगर किसी बकेट को कस्टम डोमेन के ज़रिए सार्वजनिक किया गया है और R2 के आगे Cloudflare कैशिंग चालू है, तो एज कैश पहले से कैश किया गया रिस्पॉन्स तब तक दे सकते हैं, जब तक उसकी वैधता अवधि समाप्त न हो जाए या उसे कैश से हटा न दिया जाए।[7][8] कुल बिल और माइग्रेशन की वास्तविक लागत वर्कलोड में इस्तेमाल होने वाली स्टोरेज श्रेणी, अलग-अलग तरह के अनुरोधों के अनुपात और बाहरी सेवा प्रदाताओं के इग्रेस शुल्क पर निर्भर करती है।[4][9]

## अक्सर पूछे जाने वाले प्रश्न

### अगर इग्रेस निःशुल्क है, तो Cloudflare R2 में किस उपयोग पर शुल्क लगता है?

R2 संग्रहीत डेटा की मात्रा के आधार पर शुल्क लेता है। Standard की दर $0.015 प्रति GB-माह और Infrequent Access की दर $0.01 प्रति GB-माह है। इसके अलावा, स्थिति बदलने वाले क्लास A अनुरोधों और पढ़ने वाले क्लास B अनुरोधों पर शुल्क लगता है। Infrequent Access में डेटा पुनर्प्राप्ति के लिए $0.01 प्रति GB का शुल्क भी लगता है। [4][9]

### क्या Cloudflare R2, Amazon S3 API की हर सुविधा के साथ पूरी तरह संगत है?

नहीं। R2 बकेट और ऑब्जेक्ट पर आम ऑपरेशनों के लिए S3-संगत API देता है। Cloudflare की संगतता तालिका में अलग-अलग ऑपरेशनों और हेडरों के लिए समर्थन में अंतर बताए गए हैं। [5]

### सार्वजनिक बकेट इस्तेमाल करने पर R2 की संगति कैसे काम करती है?

R2 में सीधे पढ़ने और लिखने के ऑपरेशनों में विश्व स्तर पर सशक्त संगति मिलती है। अगर सार्वजनिक बकेट को कैशिंग के साथ किसी कस्टम डोमेन से उपलब्ध कराया जाता है, तो कैश किया गया रिस्पॉन्स अपनी वैधता अवधि खत्म होने या कैश से हटाए जाने तक मिल सकता है। [7][8]

### Cloudflare Workers, R2 से कैसे जुड़ते हैं?

Workers नेटिव R2 बाइंडिंग के ज़रिए `get`, `put`, `delete`, `head` और `list` जैसे मेथड से R2 बकेट को सीधे एक्सेस कर सकते हैं। इसके लिए S3 की HTTP सिग्नेचर परत से गुज़रने की ज़रूरत नहीं होती। [6]

## उद्धृत करने योग्य वाक्य

- Cloudflare ने 28 सितंबर 2021 को R2 की घोषणा की और 21 सितंबर 2022 को इसे आम तौर पर उपलब्ध कराया। [1][2]
- Cloudflare R2 इंटरनेट इग्रेस बैंडविड्थ के लिए शुल्क नहीं लेता। शुल्क स्टोरेज (Standard के लिए $0.015 प्रति GB-माह, Infrequent Access के लिए $0.01 प्रति GB-माह), क्लास A और B के ऑपरेशनों और Infrequent Access में डेटा पुनर्प्राप्ति ($0.01 प्रति GB) पर लगता है। [4][9]
- R2, Amazon S3-संगत API और Cloudflare Workers के लिए नेटिव बकेट बाइंडिंग उपलब्ध कराता है। API की संगतता अलग-अलग ऑपरेशनों और हेडरों पर निर्भर करती है। [5][6]
- R2 ऑब्जेक्ट पर सीधे किए गए ऑपरेशनों में विश्व स्तर पर सशक्त संगति मिलती है। किसी सार्वजनिक बकेट के आगे CDN कैशिंग चालू होने पर, कैश किया गया रिस्पॉन्स अपनी वैधता अवधि समाप्त होने या कैश से हटाए जाने तक मिल सकता है। [7][8]

## समयरेखा

- 2021-09-28: Cloudflare ने R2 Object Storage की घोषणा की, जिसमें इग्रेस बैंडविड्थ निःशुल्क है। [1]
- 2022-09-21: Cloudflare R2 आम तौर पर उपलब्ध हुआ। [2]
- 2026-04-21: Cloudflare ने Standard और Infrequent Access श्रेणियों की जानकारी देने वाले स्टोरेज दस्तावेज़ को अद्यतन किया। [9]
- 2026-10-30: Cloudflare ने R2 के मूल्य निर्धारण का दस्तावेज़ अद्यतन किया (Standard के लिए $0.015 प्रति GB-माह, Infrequent Access के लिए $0.01 प्रति GB-माह और निःशुल्क इग्रेस)। [4]

## स्रोत

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. प्रकाशित 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (जांचा गया 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. प्रकाशित 2022-09-21. https://blog.cloudflare.com/r2-ga/ (जांचा गया 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. प्रकाशित 2026-10-01. https://developers.cloudflare.com/r2/ (जांचा गया 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. प्रकाशित 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (जांचा गया 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. प्रकाशित 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (जांचा गया 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. प्रकाशित 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (जांचा गया 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. प्रकाशित 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (जांचा गया 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. प्रकाशित 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (जांचा गया 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. प्रकाशित 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (जांचा गया 2026-12-04; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Cloudflare R2." संस्करण 7942b8c5, 2026-12-04. https://mimirwiki.com/hi/wiki/cloudflare-r2

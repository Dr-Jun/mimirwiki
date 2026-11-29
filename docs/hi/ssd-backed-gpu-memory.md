---
title: "SSD-आधारित GPU मेमोरी विस्तार"
subtitle: "हाई-बैंडविड्थ मेमोरी (HBM) से आगे प्रभावी GPU मेमोरी स्थान बढ़ाने वाली वास्तुकला, जो हाई-स्पीड NVMe SSD और बारीक-दानेदार (fine-grained) डेटा एक्सेस सॉफ़्टवेयर का उपयोग करती है"
canonical_url: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
language: hi
page_class: concept
revision_sha256: 5775d15a3e8482942549da3370241c0a1470e6e6f765261cca0cc6af3b5457b5
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# SSD-आधारित GPU मेमोरी विस्तार

> SSD-आधारित GPU मेमोरी विस्तार बारीक-दानेदार डेटा तक GPU की पहुँच के माध्यम से हाई-बैंडविड्थ मेमोरी (HBM) से आगे प्रभावी GPU मेमोरी बढ़ाता है। नवंबर 2026 के अंत में Kioxia और NVIDIA ने एक प्रूफ़-ऑफ़-कॉन्सेप्ट दिखाया: NVIDIA GB200 NVL72 रैक, 144 Kioxia XD8 7.68 TB SSD (लगभग 1.1 PB कच्ची SSD क्षमता) और NVIDIA SCADA सॉफ़्टवेयर, जिसका लक्ष्य 2 ट्रिलियन वेक्टर है।

SSD-आधारित GPU मेमोरी विस्तार एक डेटा-सेंटर भंडारण और मेमोरी वास्तुकला है, जो बड़े AI डेटासेट को हाई-स्पीड NVMe सॉलिड-स्टेट ड्राइव (SSD) पर रखती है, जिन तक GPU सीधे पहुँच सकते हैं। इससे हाई-बैंडविड्थ मेमोरी (HBM) की सीमाओं से आगे प्रभावी मेमोरी स्थान बढ़ता है, और HBM को बदलना नहीं पड़ता। 25 से 27 नवंबर 2026 की क्षेत्रीय घोषणाओं (उत्तरी अमेरिका, जापान और यूरोप) में Kioxia और NVIDIA ने एक रैक-स्केल प्रूफ़-ऑफ़-कॉन्सेप्ट (proof-of-concept) का खुलासा किया, जिसमें NVIDIA GB200 NVL72 रैक (18 सर्वर नोड), 144 Kioxia XD8 Series 7.68 TB E1.S NVMe SSD (कुल लगभग 1.1 PB कच्ची SSD भंडारण क्षमता) और NVIDIA SCADA (Scaled Accelerated Data Access) सॉफ़्टवेयर शामिल थे। यह सॉफ़्टवेयर 512-बाइट बारीक-दानेदार एक्सेस का समर्थन करता है और 2-ट्रिलियन-वेक्टर डेटाबेस को लक्ष्य बनाता है।

**अन्य नाम:** SSD-आधारित GPU मेमोरी, SSD आधारित GPU मेमोरी विस्तार

## मुख्य तथ्य

- **PoC रैक प्लेटफ़ॉर्म:** NVIDIA GB200 NVL72 (18 सर्वर नोड) (स्थिति 2026-11-26) [1]
- **कच्ची SSD भंडारण क्षमता:** लगभग 1.1 PB (144 x Kioxia XD8 7.68 TB E1.S NVMe SSD) (स्थिति 2026-11-26) [1]
- **सॉफ़्टवेयर परत और दानेदारपन:** NVIDIA SCADA (Scaled Accelerated Data Access); 512-बाइट बारीक-दानेदार एक्सेस (स्थिति 2026-11-27) [5]
- **विक्रेता-घोषित लक्ष्य पैमाना:** 2-ट्रिलियन-वेक्टर डेटाबेस की संभावित प्रसंस्करण क्षमता (स्थिति 2026-11-26) [1]

## बुनियादी जानकारी

- **वास्तुकला प्रकार:** NVMe SSD द्वारा विस्तारित प्रभावी GPU मेमोरी स्तर [1]
- **सहयोगी कंपनियाँ:** Kioxia Corporation और NVIDIA [1]
- **रैक प्रणाली:** NVIDIA GB200 NVL72 (18 सर्वर नोड) [4]
- **SSD हार्डवेयर:** 144 Kioxia XD8 Series 7.68 TB EDSFF E1.S NVMe SSD (लगभग 1.1 PB कच्ची क्षमता) [6]
- **सॉफ़्टवेयर फ़्रेमवर्क:** NVIDIA SCADA (Scaled Accelerated Data Access) / Storage-Next पहल [1]
- **HBM के सापेक्ष भूमिका:** HBM की क्षमता सीमाओं को पूरक करता है; स्थापित HBM को प्रतिस्थापित नहीं करता [5]

## AI प्रणालियाँ GPU मेमोरी को HBM से आगे क्यों बढ़ाती हैं

आधुनिक AI सर्वर GPU को हाई-बैंडविड्थ मेमोरी (HBM) के साथ जोड़ते हैं, और HBM की भौतिक क्षमता यह सीमित करती है कि रैक सीधे मेमोरी में कितना डेटा रख सकता है।[1][5] जैसे-जैसे AI डेटासेट और वेक्टर डेटाबेस बढ़ते हैं, केवल HBM से उन्हें संसाधित करने पर कार्यभार छोटे हिस्सों में बाँटना पड़ता है और GPU मेमोरी व धीमी भंडारण परतों के बीच बार-बार डेटा स्थानांतरित करना पड़ता है।[1]

SSD-आधारित GPU मेमोरी विस्तार इस अड़चन को हल करता है। यह उच्च-घनत्व वाली एंटरप्राइज़ NVMe फ़्लैश ड्राइव को बारीक-दानेदार GPU डेटा-एक्सेस सॉफ़्टवेयर के साथ जोड़ता है, ताकि कार्य-डेटासेट के भारी-क्षमता वाले हिस्से SSD पर रखे जा सकें, जबकि अति-तेज़ कंप्यूट मेमोरी की ज़रूरत HBM पूरी करता रहे।[1][5]

## नवंबर 2026 के Kioxia-NVIDIA प्रूफ़-ऑफ़-कॉन्सेप्ट में 1.1 PB आंकड़े का अर्थ

25 से 27 नवंबर 2026 के बीच Kioxia ने उत्तरी अमेरिका (25 नवंबर), जापान (26 नवंबर) और यूरोप (27 नवंबर) में क्षेत्रीय प्रेस विज्ञप्तियाँ जारी कीं, जिनमें NVIDIA के Storage-Next पहल के तहत NVIDIA के साथ एक संयुक्त प्रूफ़-ऑफ़-कॉन्सेप्ट सहयोग का विवरण था।[1][2][3]

| PoC घटक | विनिर्देश | महत्वपूर्ण अंतर |
| --- | --- | --- |
| रैक आर्किटेक्चर | NVIDIA GB200 NVL72 (18 सर्वर नोड) | रैक-स्केल AI सर्वर प्लेटफ़ॉर्म |
| SSD ऐरे | 144 x Kioxia XD8 Series 7.68 TB E1.S NVMe SSD | ~1.1 PB कच्ची SSD भंडारण क्षमता है, स्थापित HBM नहीं |
| एक्सेस सॉफ़्टवेयर | NVIDIA SCADA (Scaled Accelerated Data Access) | 512-बाइट बारीक-दानेदार डेटा अनुरोधों का समर्थन करता है |
| लक्ष्य कार्यभार | 2-ट्रिलियन-वेक्टर डेटाबेस | विक्रेता-घोषित संभावित प्रसंस्करण पैमाना |

लगभग 1.1 PB क्षमता का आंकड़ा 144 EDSFF E1.S NVMe SSD की कुल कच्ची भंडारण क्षमता को दर्शाता है (ये OCP Datacenter NVMe SSD विनिर्देशों के अनुरूप हैं और प्रति ड्राइव 7.68 TB तक हैं), न कि स्थापित HBM क्षमता को।[1][5][6]

## NVIDIA SCADA और 512-बाइट बारीक-दानेदार GPU एक्सेस

पारंपरिक भंडारण मार्ग बड़े ब्लॉक लाते हैं, जो बैंडविड्थ बर्बाद करते हैं जब AI कार्यभार को केवल छोटे रिकॉर्ड चाहिए।[5] Kioxia और TrendForce की रिपोर्टों के अनुसार, NVIDIA की Scaled Accelerated Data Access (SCADA) लाइब्रेरी GPU को NVMe SSD से सीधे 512-बाइट इकाइयों में डेटा माँगने में सक्षम बनाती है, ताकि विशाल वेक्टर डेटाबेस और इसी तरह के ज्ञान-गहन AI कार्यभारों के लिए केवल आवश्यक हिस्से लाए जा सकें।[1][5]

## नवंबर 2026 तक अपुष्ट विलंबता और वाणिज्यिकरण

28 नवंबर 2026 तक Kioxia-NVIDIA सहयोग एक प्रूफ़-ऑफ़-कॉन्सेप्ट प्रदर्शन है। उत्पादन विलंबता आंकड़े, एंड-टू-एंड एप्लिकेशन बेंचमार्क और वाणिज्यिक उपलब्धता की समय-सीमाएँ सार्वजनिक नहीं की गई हैं।[1][5]

## अक्सर पूछे जाने वाले प्रश्न

### SSD-आधारित GPU मेमोरी विस्तार क्या है?

यह एक ऐसी वास्तुकला है जो एंटरप्राइज़ NVMe SSD को बारीक-दानेदार GPU डेटा-एक्सेस सॉफ़्टवेयर के साथ जोड़ती है, ताकि GPU रैक द्वारा संबोधित किए जा सकने वाले प्रभावी डेटासेट स्थान को HBM क्षमता सीमा से आगे बढ़ाया जा सके। [1][5]

### Kioxia-NVIDIA प्रदर्शन में 1.1 PB किस प्रकार की क्षमता है?

लगभग 1.1 PB आंकड़ा NVIDIA GB200 NVL72 रैक में लगी 144 Kioxia XD8 Series 7.68 TB E1.S NVMe SSD की कच्ची फ़्लैश भंडारण क्षमता है। यह स्थापित HBM क्षमता नहीं है और HBM की आवश्यकता को समाप्त नहीं करती। [1][5][6]

### NVIDIA SCADA SSD पर डेटा तक कैसे पहुँचता है?

NVIDIA की Scaled Accelerated Data Access (SCADA) सॉफ़्टवेयर लाइब्रेरी GPU को NVMe SSD से बारीक-दानेदार 512-बाइट डेटा अनुरोध करने देती है, ताकि बड़े डेटासेट (जैसे वेक्टर डेटाबेस) के केवल आवश्यक हिस्से लाए जाएँ। [1][5]

### क्या उत्पादन विलंबता बेंचमार्क या वाणिज्यिक रिलीज़ तिथियाँ उपलब्ध हैं?

नहीं। 28 नवंबर 2026 तक Kioxia और NVIDIA ने इसे प्रूफ़-ऑफ़-कॉन्सेप्ट प्रदर्शन के रूप में प्रस्तुत किया है, और उत्पादन सेवा विलंबता या वाणिज्यिकरण की समय-सारणी प्रकाशित नहीं की गई है। [1][5]

## उद्धृत करने योग्य वाक्य

- 25-27 नवंबर 2026 की क्षेत्रीय घोषणाओं में Kioxia और NVIDIA ने एक रैक-स्केल प्रूफ़-ऑफ़-कॉन्सेप्ट का खुलासा किया, जिसमें NVIDIA GB200 NVL72 रैक, 144 Kioxia XD8 7.68 TB E1.S NVMe SSD (~1.1 PB कच्ची SSD क्षमता) और NVIDIA SCADA सॉफ़्टवेयर शामिल हैं। [1][2][3][4]
- ~1.1 PB आंकड़ा कच्ची NVMe SSD भंडारण क्षमता को दर्शाता है, जो HBM को पूरक करती है, न कि स्थापित HBM क्षमता को। [1][5]
- NVIDIA SCADA NVMe SSD तक 512-बाइट बारीक-दानेदार डेटा एक्सेस का समर्थन करता है, जिसका लक्ष्य 2-ट्रिलियन-वेक्टर डेटाबेस जैसे कार्यभार हैं। [1][5]
- Kioxia XD8 Series SSD EDSFF E1.S फ़ॉर्म फ़ैक्टर और OCP Datacenter NVMe SSD विनिर्देश का पालन करते हैं, जिनकी क्षमता 7.68 TB तक है। [6]

## समयरेखा

- 2026-11-25: Kioxia America ने NVIDIA के साथ संयुक्त रैक-स्केल SSD-आधारित GPU मेमोरी विस्तार प्रूफ़-ऑफ़-कॉन्सेप्ट की घोषणा की। [2]
- 2026-11-26: Kioxia Corporation (जापान) ने 144 XD8 SSD और NVIDIA SCADA का विवरण देते हुए संबंधित घोषणा प्रकाशित की। [1]
- 2026-11-27: Kioxia Europe ने अपनी क्षेत्रीय विज्ञप्ति और 1.1 PB प्रूफ़-ऑफ़-कॉन्सेप्ट परीक्षण पर TrendForce की रिपोर्टें प्रकाशित कीं। [3][5]

## स्रोत

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). प्रकाशित 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (जांचा गया 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. प्रकाशित 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (जांचा गया 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. प्रकाशित 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (जांचा गया 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (जांचा गया 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. प्रकाशित 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (जांचा गया 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (जांचा गया 2026-11-28; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "SSD-आधारित GPU मेमोरी विस्तार." संस्करण 5775d15a, 2026-11-28. https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory

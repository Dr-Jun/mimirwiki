---
title: "Pydantic Pax"
subtitle: "बीटा Pydantic AI Harness SDK पर आधारित प्लगइन-प्रथम टर्मिनल कोडिंग एजेंट, जिसे Pydantic टीम ने 25 नवंबर 2026 को लॉन्च किया"
canonical_url: https://mimirwiki.com/hi/wiki/pydantic-pax
language: hi
page_class: entity
revision_sha256: e3dfb899eb4a79da8e4cf553ea83bccd0a4a8f912c4929de6bb4f0b69b71ff15
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/hi/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/hi/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/hi/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) बीटा Pydantic AI Harness SDK पर बना आधिकारिक टर्मिनल कोडिंग एजेंट है, जिसे Pydantic टीम ने 25 नवंबर 2026 को जारी किया। मॉड्यूलर, प्लगइन-प्रथम आर्किटेक्चर के साथ यह डिफ़ॉल्ट Coder क्षमता बंडल और सैंडबॉक्स्ड वर्कस्पेस टूल्स देता है, साथ ही कस्टम Pydantic AI एजेंट, MCP सर्वर, Logfire ट्रेसिंग और बदले जा सकने वाले मॉडल प्रदाताओं का समर्थन करता है।

Pydantic Pax (जो Python पैकेज pydantic-ai-pax के रूप में वितरित होता है) Pydantic टीम द्वारा बीटा Pydantic AI Harness SDK (pydantic-ai-harness) के आधार पर विकसित आधिकारिक टर्मिनल कोडिंग एजेंट है, जिसकी घोषणा 25 नवंबर 2026 को हुई थी। यह एक मॉड्यूलर, प्लगइन-प्रथम टर्मिनल यूज़र इंटरफ़ेस (TUI) के इर्द-गिर्द बना है। Pax एक डिफ़ॉल्ट Coder क्षमता बंडल लोड करता है, जो स्थानीय फ़ाइल संपादन, खोज, शेल कमांड और वर्कस्पेस प्रबंधन के लिए है, जबकि सैंडबॉक्स, Model Context Protocol (MCP) एकीकरण और Logfire ट्रेसिंग को टॉगल किए जा सकने वाले प्लगइन के रूप में रखता है। डेवलपर --agent फ़्लैग के माध्यम से अपने कस्टम Pydantic AI एजेंट भी दे सकते हैं, सत्र के बीच में Pydantic AI द्वारा समर्थित किसी भी मॉडल प्रदाता पर स्विच कर सकते हैं, और टर्मिनल सत्रों को सहेज, फिर से शुरू या फ़ोर्क कर सकते हैं।

**अन्य नाम:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## मुख्य तथ्य

- **रिलीज़ तिथि और SDK स्थिति:** 25 नवंबर 2026 को घोषणा; अंतर्निहित Pydantic AI Harness SDK बीटा में जारी (स्थिति 2026-11-25) [1]
- **आर्किटेक्चर और क्षमता पुस्तकालय:** pydantic-ai-harness पर बना प्लगइन-प्रथम टर्मिनल UI (100 से अधिक संयोज्य क्षमताएँ) (स्थिति 2026-11-25) [3]
- **वर्कस्पेस और प्लगइन नियंत्रण:** Coder बंडल (फ़ाइल/grep/शेल), स्थानीय या क्लाउड सैंडबॉक्स (जैसे E2B, Modal), MCP, Logfire को /plugins के माध्यम से टॉगल (स्थिति 2026-11-25) [2]
- **स्थापना आवश्यकता:** Python 3.11+; uvx pydantic-ai-pax या uv tool install pydantic-ai-pax के माध्यम से (स्थिति 2026-11-28) [7]

## बुनियादी जानकारी

- **डेवलपर:** Pydantic टीम [1]
- **प्रारंभिक सार्वजनिक रिलीज़:** 25 नवंबर 2026 (बीटा Pydantic AI Harness SDK के साथ) [1]
- **पैकेज:** pydantic-ai-pax (टर्मिनल एजेंट), pydantic-ai-harness (SDK) [5]
- **रनटाइम आवश्यकता:** Python 3.11 या उसके बाद का संस्करण [7]
- **विस्तारणीयता मॉडल:** मॉड्यूलर /plugins सिस्टम और कस्टम Pydantic AI एजेंट के लिए --agent फ़्लैग [2]
- **समर्थित सैंडबॉक्स और ट्रेसिंग:** स्थानीय और क्लाउड सैंडबॉक्स (E2B, Modal), MCP सर्वर, Pydantic Logfire [3]

## Pax का वर्कस्पेस निष्पादन और प्लगइन सिस्टम कैसे काम करते हैं

एक निश्चित कोडिंग लूप को हार्ड-कोड करने के बजाय, Pax Pydantic AI Harness SDK (pydantic-ai-harness) के ऊपर एक टर्मिनल यूज़र इंटरफ़ेस की परत लगाता है। यह SDK 100 से अधिक मॉड्यूलर क्षमताएँ देता है, जिनमें फ़ाइल और शेल टूल्स, मेमोरी, सब-एजेंट, गार्डरेल, मॉडल फ़ॉलबैक, और E2B तथा Modal जैसे स्थानीय या क्लाउड सैंडबॉक्स शामिल हैं।[1][3][4] Pax के भीतर हर प्रमुख उप-प्रणाली एक प्लगइन के रूप में प्रबंधित होती है, जिसे उपयोगकर्ता /plugins मेनू के माध्यम से गतिशील रूप से टॉगल या बदल सकते हैं।[2][6][7]

| परत | घटक | परिचालन व्यवहार |
| --- | --- | --- |
| डिफ़ॉल्ट कोडिंग वर्कस्पेस | Coder क्षमता बंडल | स्थानीय रिपॉज़िटरी के लिए फ़ाइल संपादन, grep/खोज, शेल निष्पादन और संदर्भ प्रबंधन प्रदान करता है[4] |
| प्लगइन सिस्टम (/plugins) | Coder, सैंडबॉक्स, MCP एकीकरण, Logfire ट्रेसिंग | मॉड्यूलर प्लगइन जिन्हें रनटाइम पर सक्षम या अक्षम किया जा सकता है; Coder अक्षम करने पर Pax एक सादा चैट क्लाइंट बन जाता है[2][7] |
| कस्टम एजेंट इंजेक्शन | --agent फ़्लैग (जैसे module:agent) | उसी टर्मिनल UI के भीतर डिफ़ॉल्ट कोडिंग एजेंट की जगह उपयोगकर्ता का अपना Pydantic AI एजेंट लगाता है[1][2] |

## मॉडल स्विचिंग और सत्र प्रबंधन

चूँकि Pax सीधे Pydantic AI पर बना है, यह फ़्रेमवर्क द्वारा समर्थित किसी भी मॉडल प्रदाता के साथ काम करता है, और बातचीत के बीच में मॉडल बदलने या रेट लिमिट आने पर फ़ॉलबैक खाते कॉन्फ़िगर करने की सुविधा देता है।[2] टर्मिनल सत्र स्वतः सहेजे जाते हैं, ताकि डेवलपर पिछला काम फिर से शुरू कर सकें, बातचीत को पृष्ठभूमि में फ़ोर्क कर सकें, प्रॉम्प्ट रिवाइंड कर सकें, या Claude Code और Codex जैसे टूल्स के मौजूदा सत्र आयात कर सकें।[2]

## uv के माध्यम से स्थापना और macOS नामकरण नोट

Pax के लिए Python 3.11 या उसके बाद का संस्करण आवश्यक है, और इसे स्थायी इंस्टॉलेशन के बिना uvx pydantic-ai-pax से चलाया जा सकता है, या uv tool install pydantic-ai-pax से वैश्विक रूप से इंस्टॉल किया जा सकता है।[5][7] दस्तावेज़ीकरण और डेवलपर गाइड ध्यान दिलाते हैं कि macOS में /bin/pax नामक एक असंबंधित अंतर्निहित आर्काइविंग यूटिलिटी शामिल है, इसलिए macOS उपयोगकर्ताओं को pydantic-ai-pax को सीधे चलाना चाहिए या PATH की प्राथमिकता जाँच लेनी चाहिए।[7]

## नवंबर 2026 तक स्थिरता और बेंचमार्क सटीकता की अपुष्ट स्थिति

28 नवंबर 2026 तक, चूँकि अंतर्निहित Pydantic AI Harness SDK बीटा में है, Pax के लिए अंतिम स्थिर API संगतता और वास्तविक दुनिया के स्वतंत्र कोडिंग बेंचमार्क की सटीकता अभी सत्यापित नहीं हुई है।[1][6]

## अक्सर पूछे जाने वाले प्रश्न

### Pydantic Pax में वर्कस्पेस और प्लगइन कैसे काम करते हैं?

Pax Pydantic AI Harness SDK पर चलता है और अपने डिफ़ॉल्ट Coder वर्कस्पेस टूल्स (फ़ाइल संपादन, grep, शेल), सैंडबॉक्स (जैसे E2B या Modal), MCP सर्वर और Logfire ट्रेसिंग को मॉड्यूलर प्लगइन मानता है, जिन्हें /plugins मेनू से टॉगल किया जा सकता है। [2][3][4][7]

### क्या डेवलपर Pax के अंदर अपने कस्टम Pydantic AI एजेंट चला सकते हैं?

हाँ। --agent फ़्लैग (जैसे --agent my_module:agent) पास करने पर डिफ़ॉल्ट Coder प्लगइन की जगह एक कस्टम Pydantic AI एजेंट सीधे Pax के टर्मिनल इंटरफ़ेस में लोड हो जाता है। [1][2]

### Pax और Pydantic AI Harness का क्या संबंध है?

Pydantic AI Harness (pydantic-ai-harness) 100 से अधिक बिल्डिंग ब्लॉक्स वाला बीटा क्षमता और एजेंट-इन्फ्रास्ट्रक्चर SDK है, जबकि Pax (pydantic-ai-pax) उसी SDK के ऊपर बना आधिकारिक टर्मिनल कोडिंग एजेंट है। [1][3][5]

### Pydantic Pax को कैसे इंस्टॉल या चलाएँ?

Python 3.11+ और uv के साथ, आप uvx pydantic-ai-pax सीधे चला सकते हैं या uv tool install pydantic-ai-pax से इंस्टॉल कर सकते हैं (macOS पर pydantic-ai-pax का उपयोग /bin/pax के साथ टकराव से बचाता है)। [7]

## उद्धृत करने योग्य वाक्य

- 25 नवंबर 2026 को Pydantic टीम ने Pax (pydantic-ai-pax) जारी किया, जो बीटा Pydantic AI Harness SDK (pydantic-ai-harness) पर बना टर्मिनल कोडिंग एजेंट है। [1][5][6]
- Pydantic AI Harness Coder बंडल, मेमोरी, सब-एजेंट, गार्डरेल, और स्थानीय या क्लाउड सैंडबॉक्स (E2B, Modal) सहित 100 से अधिक मॉड्यूलर क्षमताएँ प्रदान करता है। [3][4]
- Pax Coder, सैंडबॉक्स, MCP एकीकरण और Logfire ट्रेसिंग को /plugins के माध्यम से रनटाइम पर टॉगल होने वाले प्लगइन के रूप में प्रबंधित करता है, और --agent के माध्यम से कस्टम Pydantic AI एजेंट का समर्थन करता है। [1][2][7]
- 28 नवंबर 2026 तक, Pax के लिए बीटा के बाद की स्थिर SDK संगतता और वास्तविक कार्यों की सटीकता पर स्वतंत्र बेंचमार्क अभी सत्यापित नहीं हुए हैं। [1][6]

## समयरेखा

- 2026-11-25: Pydantic टीम ने Pax (pydantic-ai-pax) की घोषणा की और Pydantic AI Harness SDK को बीटा में जारी किया। [1][6]

## स्रोत

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. प्रकाशित 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (जांचा गया 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (जांचा गया 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (जांचा गया 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (जांचा गया 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (जांचा गया 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. प्रकाशित 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (जांचा गया 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. प्रकाशित 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (जांचा गया 2026-11-28; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Pydantic Pax." संस्करण e3dfb899, 2026-11-28. https://mimirwiki.com/hi/wiki/pydantic-pax

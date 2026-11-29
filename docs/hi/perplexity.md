---
title: "पर्प्लेक्सिटी (Perplexity)"
subtitle: "एआई-संचालित उत्तर इंजन और बहु-प्रदाता डेवलपर API प्लेटफ़ॉर्म, जिसमें Agent, Orchestrator, Search, Context, Monitor, Embeddings और Decisions API शामिल हैं"
canonical_url: https://mimirwiki.com/hi/wiki/perplexity
language: hi
page_class: entity
revision_sha256: 70722749604037d06e012644230a079f59bc3be6f2ade15526764075d49577fa
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/perplexity.md
  txt: https://mimirwiki.com/hi/wiki/perplexity.txt
  json: https://mimirwiki.com/hi/wiki/perplexity.json
  jsonld: https://mimirwiki.com/hi/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  de: https://mimirwiki.com/de/wiki/perplexity
  fr: https://mimirwiki.com/fr/wiki/perplexity
  pt: https://mimirwiki.com/pt/wiki/perplexity
  ru: https://mimirwiki.com/ru/wiki/perplexity
  it: https://mimirwiki.com/it/wiki/perplexity
  ar: https://mimirwiki.com/ar/wiki/perplexity
---

# पर्प्लेक्सिटी (Perplexity)

> पर्प्लेक्सिटी एक वेब-आधारित AI उत्तर इंजन और सात-सेवा वाला डेवलपर API प्लेटफ़ॉर्म चलाती है, जिसमें Agent API (`POST https://api.perplexity.ai/v1/agent`), Orchestrator API, Search API ($5.00 प्रति 1,000 मानक अनुरोध या $1.00 प्रति 1,000 Fast Search अनुरोध, प्रति अनुरोध अधिकतम 5 क्वेरी), Context API, Monitor API ($1.00 प्रति 1,000 रन या लाए गए URL), Embeddings API और Decisions API शामिल हैं। 27 सितंबर 2026 को पुराने Sonar Chat Completions समर्थन की समाप्ति के बाद, पर्प्लेक्सिटी ने डेवलपरों को Open Responses-संगत Agent API पर स्थानांतरित किया, जो OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA और Sonar मॉडलों तक एकीकृत पहुँच देता है, और इसमें अंतर्निहित वेब, वित्त और लोक-खोज (people search), कोड सैंडबॉक्स तथा MCP टूल उपलब्ध हैं।

पर्प्लेक्सिटी (Perplexity) एक कृत्रिम बुद्धिमत्ता अनुसंधान और उत्तर-इंजन प्लेटफ़ॉर्म है, जो वास्तविक समय की वेब अनुक्रमणिका (web indexing) को बड़े भाषा मॉडलों (large language models) के साथ जोड़कर उद्धरण-आधारित उत्तर, स्वायत्त एजेंटिक शोध और डेवलपर API उपलब्ध कराता है। 27 सितंबर 2026 को पुराने Sonar Chat Completions समर्थन की समाप्ति के बाद, पर्प्लेक्सिटी का डेवलपर प्लेटफ़ॉर्म (`docs.perplexity.ai`) सात मॉड्यूलर सेवाओं के इर्द-गिर्द व्यवस्थित है: बहु-प्रदाता Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API और Decisions API, साथ ही `pplx` कमांड-लाइन इंटरफ़ेस और आधिकारिक Model Context Protocol (MCP) सर्वर।

**अन्य नाम:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, उत्तर इंजन (Answer Engine)

## मुख्य तथ्य

- **मुख्य API प्लेटफ़ॉर्म सूट:** Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API, Decisions API [7]
- **Sonar अप्रचलन का मील-पत्थर:** 27 सितंबर 2026 (Sonar Chat Completions समर्थन समाप्त; सिंक्रोनस कॉल Agent API में पुनर्निर्मित) [5]
- **Agent API क्षमताएँ:** Open Responses मानक, 5 प्रयास स्तर (fast से xhigh तक), बहु-प्रदाता रूटिंग, सैंडबॉक्स, Finance और People search [5]
- **Search और Monitor API मूल्य निर्धारण:** Search API: $5.00/1K अनुरोध ($1.00/1K Fast Search, प्रति अनुरोध 5 क्वेरी तक); Monitor API: $1.00/1K रन या URL [4]
- **वेब क्रॉलर और IP फ़ीड:** PerplexityBot/1.0 (21 IPv4 प्रीफ़िक्स) और Perplexity-User/1.0 (10 IPv4 प्रीफ़िक्स); इनमें से कोई भी फ़ाउंडेशन मॉडल को प्रशिक्षित नहीं करता [1]

## बुनियादी जानकारी

- **प्लेटफ़ॉर्म नाम:** Perplexity (Perplexity API प्लेटफ़ॉर्म और उत्तर इंजन) [7]
- **प्राथमिक Agent endpoint:** POST https://api.perplexity.ai/v1/agent [6]
- **API मानक संगतता:** Open Responses मानक (Agent API); OpenAI और Anthropic अनुरोध प्रारूप (Orchestrator API) [5]
- **समर्थित मॉडल परिवार:** Perplexity Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA [5]
- **Agent प्रयास प्रीसेट:** fast (डिफ़ॉल्ट), low, medium, high, xhigh [5]
- **Search API मूल्य निर्धारण:** $5.00 / 1,000 अनुरोध (मानक वेब); $1.00 / 1,000 अनुरोध (search_type: "fast") [4]
- **Monitor API मूल्य निर्धारण:** प्रति सफल Search रन $0.001 ($1/1K); प्रति गिने गए fetched Page URL $0.001 ($1/1K) [4]
- **पुराने Sonar अप्रचलन की तिथि:** 27 सितंबर 2026 (Sonar Chat Completions समर्थन समाप्त) [5]
- **CLI और MCP एकीकरण:** Perplexity CLI (pplx), Perplexity API MCP सर्वर, Perplexity Computer MCP सर्वर, Decider for Mac [7]
- **आधिकारिक वेब क्रॉलर:** PerplexityBot/1.0 (perplexitybot.json) और Perplexity-User/1.0 (perplexity-user.json) [1]

## सात-स्तंभ वाली Perplexity API प्लेटफ़ॉर्म संरचना

2026 के अंत तक, पर्प्लेक्सिटी एक ही खोज-समर्थित चैट endpoint से विकसित होकर सात-API वाला मॉड्यूलर डेवलपर प्लेटफ़ॉर्म (`docs.perplexity.ai`) बन गई, जिसके साथ आधिकारिक Python और TypeScript SDK (`perplexity` और `@perplexity-ai/perplexity_ai`), `pplx` कमांड-लाइन इंटरफ़ेस (Perplexity CLI), Perplexity API MCP सर्वर और Perplexity Computer MCP सर्वर भी उपलब्ध हैं:[5][6][7]

1. **Agent API (`POST https://api.perplexity.ai/v1/agent`)**: एक एकीकृत, Open Responses-संगत बहु-प्रदाता एजेंट इंटरफ़ेस, जो आंतरिक तर्क-और-टूल लूप चलाता है और संरचित `search_results` आइटम तथा उद्धृत `message` आइटम वाला टाइप्ड `output` ऐरे लौटाता है।[5][6] 2. **Orchestrator API**: एक बहु-प्रदाता रूटिंग गेटवे, जो डेवलपरों को एक ही Perplexity API key से OpenAI या Anthropic अनुरोध प्रारूप में Anthropic, OpenAI, Google, xAI और open-weight मॉडल कॉल करने देता है। यह स्वचालित मॉडल रूटिंग (`perplexity/auto`), deployment failover, turns के बीच reasoning संरक्षण और prompt caching का समर्थन करता है।[7] 3. **Search API (`POST /search`)**: एक शुद्ध retrieval API, जो रैंक किए गए वेब परिणाम JSON में लौटाता है, जिनमें हर परिणाम के `snippet` में निकाला गया पृष्ठ-पाठ होता है। इसमें generative भाषा मॉडल नहीं चलता और token शुल्क नहीं लिया जाता।[4][7] 4. **Context API**: ज्ञात URL से स्वच्छ Markdown, HTML, बाहरी लिंक, क्वेरी-प्रासंगिक हाइलाइट और freshness/criteria स्कोर निकालता है।[7] 5. **Monitor API**: समय के साथ वेब परिवर्तनों को ट्रैक करने के लिए निर्धारित या इवेंट-आधारित Search monitor और Page URL monitor चलाता है।[4][7] 6. **Embeddings API**: Standard Embeddings, Contextualized Embeddings और Contextualized Embeddings v2 सहित वेक्टर प्रतिनिधित्व उत्पन्न करता है।[4][7] 7. **Decisions API**: पूर्वानुमान और निर्णय-निर्माण कार्यभार के लिए अंशांकित (calibrated) प्रायिकता अनुमान देता है (Decider for Mac क्लाइंट के साथ)।[4][7]

## Sonar Chat Completions से Agent API में संक्रमण

पर्प्लेक्सिटी ने 27 सितंबर 2026 को अपने पुराने Sonar Chat Completions endpoint (`POST https://api.perplexity.ai/v1/sonar`) के लिए आधिकारिक समर्थन समाप्त कर दिया।[5] मौजूदा production deployments के लिए पिछली संगतता बनाए रखने हेतु, सिंक्रोनस और स्ट्रीमिंग Sonar अनुरोध बैकएंड पर स्वचालित रूप से, मॉडल-दर-मॉडल आधार पर, Agent API अनुरोधों में पुनर्निर्मित होते रहते हैं। जबकि पुराने असिंक्रोनस Sonar अनुरोधों को अब पुनर्निर्मित या समर्थित नहीं किया जाता, और उन्हें Agent API background mode में जाना होगा।[5]

Sonar Chat Completions, जो केवल Perplexity के Sonar मॉडलों तक सीमित `messages` ऐरे स्वीकार करता था और अटाइप्ड `choices` ऐरे लौटाता था, के विपरीत Agent API `input` payload स्वीकार करता है और पोर्टेबल Open Responses विनिर्देश का पालन करता है।[5] एक ही Perplexity API key के माध्यम से डेवलपर आठ मॉडल परिवारों में से चुन सकते हैं: Perplexity के अपने Sonar मॉडल, OpenAI (जैसे `openai/gpt-5.6-luna`), Anthropic, Google, xAI, Z.AI, Moonshot AI और NVIDIA, जिनमें कॉन्फ़िगर करने योग्य मॉडल fallback श्रृंखलाएँ भी हैं।[4][5]

Agent API में शोध-अनुकूलित `effort` प्रीसेट (`fast`, `low`, `medium`, `high` और `xhigh`) शामिल हैं, साथ ही पुन: उपयोग योग्य, संस्करणित Profiles जो लूप सीमाएँ, token बजट और अंतर्निहित टूल पहले से कॉन्फ़िगर करते हैं:[5][7]

- **Search as Code (खोज के रूप में कोड) और बहु-स्रोत ग्राउंडिंग**: अंतर्निहित वेब खोज, URL फ़ेचिंग, Finance Search और People Search।[5]
- **कोड निष्पादन सैंडबॉक्स**: एक अलग कंटेनर सैंडबॉक्स, जो उत्पन्न कोड चलाकर सटीक गणितीय परिणाम निकालता है, डेटा विश्लेषण करता है और एक ही API अनुरोध के भीतर उत्पन्न फ़ाइलें लौटाता है।[5][7]
- **MCP और कस्टम फ़ंक्शन**: कॉलर-परिभाषित कस्टम फ़ंक्शन टूल के साथ बाहरी Model Context Protocol (MCP) सर्वरों के लिए मूल क्लाइंट समर्थन।[5]

## Search, Monitor और Agent API मूल्य निर्धारण की कार्यप्रणाली

पर्प्लेक्सिटी सभी API पर pay-as-you-go बिलिंग मॉडल चलाती है, बिना किसी अनिवार्य मासिक सदस्यता के।[6] Agent और Orchestrator API पर token लागत प्रकाशित प्रति-मॉडल दरों पर पारदर्शी रूप से बिल की जाती है, साथ ही प्रति-आह्वान या कंटेनर-समय के अलग टूल शुल्क लगते हैं (उदाहरण के लिए, कोड सैंडबॉक्स का शुल्क कंटेनर निष्पादन के प्रत्येक शुरू हुए 20-मिनट ब्लॉक के हिसाब से लगता है, साथ ही सैंडबॉक्स के भीतर चलाए गए किसी भी SDK वेब खोज का शुल्क भी; कुछ अंतर्निहित टूल आह्वान $1.00 प्रति 1,000 आह्वान पर बिल होते हैं)।[4][6]

पुनर्प्राप्ति और निगरानी कार्यभारों के लिए पर्प्लेक्सिटी केवल अनुरोध या रन इकाई के आधार पर बिल करती है, बिना किसी token शुल्क के:[4]

| API सेवा | मोड / इकाई | प्रति 1,000 इकाइयाँ मूल्य | प्रति-इकाई लागत और बिलिंग नियम |
| --- | --- | --- | --- |
| Search API | मानक वेब खोज (`POST /search`) | $5.00 / 1K अनुरोध | सफल अनुरोध पर $0.005; एक अनुरोध में अधिकतम 5 क्वेरी (अधिकतम 20 परिणाम) वाला ऐरे एक बिलिंग इकाई के रूप में जोड़ा जा सकता है |
| Search API | Fast Search (`search_type: "fast"`) | $1.00 / 1K अनुरोध | सफल अनुरोध पर $0.001 (कम विलंबता वाली पुनर्प्राप्ति; प्रति अनुरोध 5 क्वेरी तक एक बिलिंग इकाई गिनी जाती है) |
| Monitor API | Search Monitor रन | $1.00 / 1K रन | सफल Search रन पर $0.001, रन के भीतर खोजों या परिणामों की संख्या चाहे जो हो |
| Monitor API | Page Monitor फ़ेच | $1.00 / 1K URL | सफल Page रन में गिने गए fetched URL पर $0.001 |

Search API पर अमान्य अनुरोध, दर-सीमित (`429`) अनुरोध और upstream त्रुटियाँ कभी बिल नहीं होतीं, जबकि वैध HTTP 200 प्रतिक्रिया एक इकाई के रूप में बिल होती है, भले ही क्वेरी से शून्य परिणाम मेल खाएँ।[4] Monitor API पर विफल और छोड़े गए रनों पर कोई शुल्क नहीं लगता।[4]

## Perplexity क्रॉलर (PerplexityBot और Perplexity-User) और WAF नियम

पर्प्लेक्सिटी दो अलग HTTP user agents के माध्यम से वेब जानकारी एकत्र और सत्यापित करती है; इनमें से कोई भी AI फ़ाउंडेशन मॉडल के प्रशिक्षण के लिए सामग्री क्रॉल नहीं करता:[1]

1. **`PerplexityBot`**: वह स्वचालित अनुक्रमण क्रॉलर, जिसका उपयोग पर्प्लेक्सिटी खोज परिणामों में वेबसाइटों को दिखाने और लिंक करने के लिए करती है।[1] यह `robots.txt` निर्देशों का पालन करता है (परिवर्तन लगभग 24 घंटों के भीतर दिखते हैं), user-agent स्ट्रिंग `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` भेजता है, और अपनी आधिकारिक IPv4 allowlist `https://www.perplexity.ai/perplexitybot.json` पर प्रकाशित करता है।[1] `2026-11-18T16:30:18` फ़ीड अपडेट के अनुसार, `perplexitybot.json` में 21 `/32` IPv4 प्रीफ़िक्स सूचीबद्ध हैं: `107.20.236.150/32`, `18.210.92.235/32`, `18.97.1.228/32`, `18.97.9.96/32` से `18.97.9.103/32` तक, `3.222.232.239/32`, `3.224.62.45/32`, और `3.41.218.160/32` से `3.41.218.167/32` तक।[2] 2. **`Perplexity-User`**: लाइव उपयोगकर्ता-क्रिया फ़ेचर, जो तब सक्रिय होता है जब कोई उपयोगकर्ता पर्प्लेक्सिटी से ऐसा प्रश्न पूछता है जिसका उत्तर देने और उद्धृत करने के लिए किसी विशिष्ट वेब पृष्ठ पर जाना आवश्यक हो।[1] क्योंकि फ़ेच सीधे उपयोगकर्ता अनुरोधों से शुरू होते हैं, `Perplexity-User` आम तौर पर `robots.txt` नियमों की अनदेखी करता है, स्वयं को `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)` के रूप में पहचानता है, और अपनी IPv4 allowlist `https://www.perplexity.ai/perplexity-user.json` पर प्रकाशित करता है (जो `2026-10-28T16:48:51` तक 10 `/32` IPv4 प्रीफ़िक्स सूचीबद्ध करती है: `18.97.43.80/32` से `18.97.43.87/32` तक, `34.193.163.52/32`, और `44.208.221.197/32`).[1][3]

Cloudflare WAF या AWS WAF जैसे Web Application Firewalls (WAF) का उपयोग करने वाले साइट ऑपरेटरों के लिए, पर्प्लेक्सिटी सुझाव देती है कि उच्च-प्राथमिकता वाले `Skip` या `Allow` नियम में `http.user_agent` उप-स्ट्रिंग मिलान को लाइव JSON endpoints (`perplexitybot.json` और `perplexity-user.json`) के विरुद्ध स्रोत IP सत्यापन के साथ जोड़ा जाए। साथ ही यह ध्यान दिलाती है कि Cloudflare का निःशुल्क Bot Fight Mode कस्टम WAF नियमों से बायपास नहीं किया जा सकता, और यदि वह सक्रिय है तो वह अब भी Perplexity bots को चुनौती दे सकता है।[1]

## अक्सर पूछे जाने वाले प्रश्न

### पर्प्लेक्सिटी के Sonar Chat Completions API का क्या हुआ?

Sonar Chat Completions का समर्थन 27 सितंबर 2026 को समाप्त हो गया, और इसकी जगह Perplexity Agent API (POST https://api.perplexity.ai/v1/agent) आ गई। मौजूदा सिंक्रोनस और स्ट्रीमिंग Sonar अनुरोध काम करते रहते हैं, क्योंकि पर्प्लेक्सिटी उन्हें बैकएंड पर स्वचालित रूप से Agent API कॉल में पुनर्निर्मित करती है। लेकिन असिंक्रोनस Sonar अनुरोधों का अब समर्थन नहीं है और उन्हें Agent API background mode में स्थानांतरित करना होगा। [5]

### पर्प्लेक्सिटी के Search API का मूल्य निर्धारण और बिलिंग कैसे होती है?

Search API रैंक किए गए वेब परिणाम, निकाले गए पाठ snippets सहित, JSON के रूप में लौटाता है, बिना LLM चलाए या token शुल्क लिए। मानक खोज की लागत 1,000 सफल POST /search अनुरोधों पर $5.00 ($0.005 प्रति अनुरोध) है, और Fast Search (search_type: "fast") की लागत 1,000 सफल अनुरोधों पर $1.00 ($0.001 प्रति अनुरोध) है। एक POST /search कॉल में अधिकतम पाँच क्वेरी का ऐरे हो सकता है और फिर भी उसे केवल एक बिलिंग इकाई के रूप में बिल किया जाता है। अमान्य, दर-सीमित या विफल अनुरोधों पर कोई बिलिंग नहीं होती। [4]

### पर्प्लेक्सिटी के Agent API और Orchestrator API में क्या अंतर है?

Agent API, Open Responses विनिर्देश का पालन करता है और अंतर्निहित टूल (वेब खोज, Finance Search, People Search, URL फ़ेचिंग, 20-मिनट कोड निष्पादन सैंडबॉक्स और MCP सर्वर) तथा पूर्व-समायोजित प्रयास स्तरों (fast, low, medium, high, xhigh) के साथ एक पूर्ण बहु-चरणीय एजेंटिक लूप चलाता है, और उद्धृत उत्तर तथा टाइप्ड खोज परिणाम लौटाता है। Orchestrator API एक बहु-प्रदाता मॉडल गेटवे है, जो डेवलपरों को मानक OpenAI या Anthropic अनुरोध प्रारूपों में Anthropic, OpenAI, Google, xAI और open-weight मॉडल कॉल करने देता है, साथ में perplexity/auto रूटिंग, deployment failover और prompt caching भी। [7]

### robots.txt में PerplexityBot और Perplexity-User में क्या अंतर है?

PerplexityBot/1.0 पर्प्लेक्सिटी का स्वचालित खोज क्रॉलर है, जो वेबसाइटों को अनुक्रमित करता है ताकि वे Perplexity खोज परिणामों में दिख सकें; यह robots.txt नियमों का पालन करता है (24 घंटों के भीतर अपडेट होकर) और perplexity.ai/perplexitybot.json पर प्रकाशित IP का उपयोग करता है। Perplexity-User/1.0 किसी लाइव उपयोगकर्ता के पर्प्लेक्सिटी से प्रश्न पूछने पर माँग के अनुसार विशिष्ट पृष्ठ लाता है; चूँकि यह उपयोगकर्ता के सीधे अनुरोध पर कार्य करता है, यह आम तौर पर robots.txt की अनदेखी करता है और perplexity.ai/perplexity-user.json पर प्रकाशित IP का उपयोग करता है। दोनों में से कोई भी क्रॉलर AI फ़ाउंडेशन मॉडल के प्रशिक्षण के लिए डेटा एकत्र नहीं करता। [1]

## उद्धृत करने योग्य वाक्य

- पर्प्लेक्सिटी ने 27 सितंबर 2026 को पुराने Sonar Chat Completions का समर्थन समाप्त किया, सिंक्रोनस और स्ट्रीमिंग Sonar कॉल को स्वचालित रूप से Agent API अनुरोधों में पुनर्निर्मित करते हुए, और असिंक्रोनस Sonar अनुरोधों को background mode के पक्ष में बंद करते हुए। [5]
- पर्प्लेक्सिटी का API प्लेटफ़ॉर्म सात मुख्य API से बना है: Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API और Decisions API, साथ में pplx CLI और MCP सर्वर। [4][7]
- Agent API (POST https://api.perplexity.ai/v1/agent) Open Responses मानक का पालन करता है, पाँच प्रयास स्तर (fast, low, medium, high, xhigh) प्रदान करता है, और Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI तथा NVIDIA मॉडलों में रूट करता है, जिसमें अंतर्निहित वेब, वित्त और लोक-खोज, कोड सैंडबॉक्स और MCP एकीकरण शामिल हैं। [5][6]
- पर्प्लेक्सिटी का Search API मानक अनुरोधों के प्रति 1,000 सफल अनुरोधों पर $5.00 या Fast Search अनुरोधों के प्रति 1,000 पर $1.00 लेता है, बिना token शुल्क के; अधिकतम पाँच क्वेरी वाले ऐरे को एक बिलिंग इकाई गिना जाता है। [4]
- पर्प्लेक्सिटी दो वेब एजेंट संचालित करती है: PerplexityBot/1.0 (21 प्रकाशित IPv4 /32 प्रीफ़िक्स, 18 नवंबर 2026 तक) खोज अनुक्रमण के लिए, और Perplexity-User/1.0 (10 प्रकाशित IPv4 /32 प्रीफ़िक्स, 28 अक्टूबर 2026 तक) उपयोगकर्ता-आरंभ फ़ेच के लिए; और कहती है कि दोनों में से कोई भी AI फ़ाउंडेशन मॉडल के प्रशिक्षण के लिए सामग्री क्रॉल नहीं करता। [1][2][3]

## समयरेखा

- 2026-09-27: पर्प्लेक्सिटी पुराने Sonar Chat Completions के लिए आधिकारिक समर्थन समाप्त करती है, और डेवलपरों को Open Responses-आधारित Agent API पर स्थानांतरित करती है। [5]
- 2026-10-28: पर्प्लेक्सिटी Perplexity-User (perplexity-user.json) के प्रकाशित IPv4 allowlist फ़ीड को 10 /32 प्रीफ़िक्स के साथ अपडेट करती है। [3]
- 2026-11-18: पर्प्लेक्सिटी PerplexityBot (perplexitybot.json) के प्रकाशित IPv4 allowlist फ़ीड को 21 /32 प्रीफ़िक्स के साथ अपडेट करती है। [2]

## स्रोत

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (जांचा गया 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. प्रकाशित 2026-11-18. https://www.perplexity.ai/perplexitybot.json (जांचा गया 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. प्रकाशित 2026-10-28. https://www.perplexity.ai/perplexity-user.json (जांचा गया 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (जांचा गया 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (जांचा गया 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (जांचा गया 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (जांचा गया 2026-11-23; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "पर्प्लेक्सिटी (Perplexity)." संस्करण 70722749, 2026-11-23. https://mimirwiki.com/hi/wiki/perplexity

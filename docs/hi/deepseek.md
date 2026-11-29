---
title: "DeepSeek"
subtitle: "DeepSeek-V4, DeepSeek-R1 और DeepSeek-V3 फ़ाउंडेशन मॉडल विकसित करने वाली चीनी कृत्रिम बुद्धिमत्ता शोध प्रयोगशाला"
canonical_url: https://mimirwiki.com/hi/wiki/deepseek
language: hi
page_class: entity
revision_sha256: 77901e012ce6d267a9dc3e9f974766c3989ad6b2dc81e6d004dff6ba0a5cb34b
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/deepseek.md
  txt: https://mimirwiki.com/hi/wiki/deepseek.txt
  json: https://mimirwiki.com/hi/wiki/deepseek.json
  jsonld: https://mimirwiki.com/hi/wiki/deepseek.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek
  ko: https://mimirwiki.com/ko/wiki/deepseek
  ja: https://mimirwiki.com/ja/wiki/deepseek
  zh: https://mimirwiki.com/zh/wiki/deepseek
  es: https://mimirwiki.com/es/wiki/deepseek
  de: https://mimirwiki.com/de/wiki/deepseek
  fr: https://mimirwiki.com/fr/wiki/deepseek
  pt: https://mimirwiki.com/pt/wiki/deepseek
  ru: https://mimirwiki.com/ru/wiki/deepseek
  it: https://mimirwiki.com/it/wiki/deepseek
  ar: https://mimirwiki.com/ar/wiki/deepseek
---

# DeepSeek

> नवंबर 2026 तक, DeepSeek के API में दो मॉडल सूचीबद्ध हैं, जिनकी संदर्भ लंबाई 1M और अधिकतम आउटपुट 384K है: deepseek-flash (DeepSeek-V4.1-Flash-1017) और deepseek-v4-pro (DeepSeek-V4-Pro-0813)। ऑफ-पीक मूल्य पीक मूल्य का आधा है, और Search, Fetch, OCR तथा speech API अलग से उपलब्ध हैं। 18 नवंबर 2026 को 12:00 बीजिंग समय से, मॉडल कॉल के दौरान किए गए सर्वर-साइड search और web fetch टूल कॉल पर अब शुल्क नहीं लगता। पहले के मॉडलों में DeepSeek-V3 (कुल 671B / सक्रिय 37B पैरामीटर) और DeepSeek-R1 तर्क मॉडल शामिल हैं।

DeepSeek एक चीनी कृत्रिम बुद्धिमत्ता कंपनी है, जिसकी सेवाएँ Hangzhou DeepSeek Artificial Intelligence Co., Ltd. द्वारा दी जाती हैं। इसका पंजीकृत पता चीन में है। यह Multi-head Latent Attention (MLA) और DeepSeekMoE आर्किटेक्चर पर आधारित बड़े भाषा मॉडल विकसित करती है, जिनमें DeepSeek-V2, DeepSeek-V3, रिइन्फोर्समेंट लर्निंग पर आधारित तर्क मॉडल DeepSeek-R1, और API के माध्यम से उपलब्ध DeepSeek-V4 श्रृंखला शामिल हैं।

**अन्य नाम:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd., 深度求索

## मुख्य तथ्य

- **कानूनी इकाई:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **वर्तमान उत्पादन मॉडल:** deepseek-flash (DeepSeek-V4.1-Flash-1017) और deepseek-v4-pro (DeepSeek-V4-Pro-0813) (स्थिति 2026-11-25) [1]
- **संदर्भ और अधिकतम आउटपुट:** 1M token संदर्भ विंडो; अधिकतम 384K आउटपुट tokens तक (स्थिति 2026-11-25) [1]
- **ओपन-वेट तर्क मील का पत्थर:** DeepSeek-R1 (MIT लाइसेंस, जनवरी 2025) और DeepSeek-V3 (671B/37B MoE, दिसंबर 2024) [4]

## बुनियादी जानकारी

- **आधिकारिक नाम:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **पंजीकृत पता:** चीन [7]
- **मुख्य आर्किटेक्चर:** Multi-head Latent Attention (MLA), DeepSeekMoE, Multi-Token Prediction (MTP) [5]
- **प्रमुख API मॉडल (नवंबर 2026):** DeepSeek-V4.1-Flash-1017 (deepseek-flash), DeepSeek-V4-Pro-0813 (deepseek-v4-pro) [1]
- **API संदर्भ और आउटपुट:** 1M संदर्भ लंबाई / 384K अधिकतम आउटपुट [1]
- **API समवर्ती सीमाएँ:** 2,500 समवर्ती अनुरोध (deepseek-flash); 500 समवर्ती अनुरोध (deepseek-v4-pro) [2]
- **मल्टीमोडल और टूल API:** Search API, Fetch API, फ़ाइल पार्सिंग और OCR API, Speech to Text (ASR), Text to Speech (TTS) [1]
- **ओपन-सोर्स लाइसेंस (R1):** MIT लाइसेंस (DeepSeek-R1 और distilled मॉडलों के weights और code) [4]

## कंपनी का अवलोकन और आर्किटेक्चरल आधार

DeepSeek की सेवाएँ Hangzhou DeepSeek Artificial Intelligence Co., Ltd. द्वारा दी जाती हैं [7]। कंपनी ने अपने मॉडल आर्किटेक्चर पर तकनीकी रिपोर्ट प्रकाशित की हैं और Mixture-of-Experts (MoE) तथा तर्क मॉडल जारी किए हैं [4][5][6]।

DeepSeek के मॉडल दो आर्किटेक्चर का उपयोग करते हैं, जो **DeepSeek-V2** (मई 2024, कुल 236B पैरामीटर, प्रति token 21B सक्रिय) में पेश किए गए और **DeepSeek-V3** (दिसंबर 2024, कुल 671B पैरामीटर, प्रति token 37B सक्रिय) में अपनाए गए [5][6]: - **Multi-head Latent Attention (MLA)**: अनुमान (inference) को कुशल बनाने के लिए Key-Value (KV) cache को एक latent vector में संपीड़ित करता है [5][6]. - **DeepSeekMoE**: routed और shared experts के साथ sparse computation का उपयोग करता है। DeepSeek-V3 में load balancing के लिए auxiliary-loss-free रणनीति और Multi-Token Prediction (MTP) प्रशिक्षण उद्देश्य जोड़े गए हैं [5][6]। DeepSeek-V3 को FP8 mixed-precision प्रशिक्षण के साथ 14.8 trillion tokens पर पूर्व-प्रशिक्षित किया गया था, और इसकी तकनीकी रिपोर्ट के अनुसार पूरे प्रशिक्षण में 2.788M H800 GPU घंटे लगे [5]।

## DeepSeek-R1 और तर्क के लिए रिइन्फोर्समेंट लर्निंग

DeepSeek-R1 शोधपत्र, जो 22 जनवरी 2025 को arXiv पर प्रस्तुत किया गया, **DeepSeek-R1** और **DeepSeek-R1-Zero** का वर्णन करता है। इसमें बताया गया है कि बड़े भाषा मॉडलों की तर्क क्षमता को मानव-लेबल वाले तर्क पथों के बिना, शुद्ध रिइन्फोर्समेंट लर्निंग (RL) से प्रोत्साहित किया जा सकता है, और प्रशिक्षण के दौरान आत्म-चिंतन और सत्यापन जैसे व्यवहार उभरे [4]।

`DeepSeek-R1-Zero` को RL से पहले supervised fine-tuning चरण के बिना, Group Relative Policy Optimization (GRPO) से प्रशिक्षित किया गया था। पठनीयता कमज़ोर होने और भाषाओं के मिश्रण की समस्या दिखने के कारण, `DeepSeek-R1` ने cold-start chain-of-thought डेटा, rejection sampling, RL और supervised fine-tuning वाली बहु-चरणीय प्रक्रिया अपनाई [4]। शोधपत्र के अनुसार गणित कार्यों में इसका प्रदर्शन OpenAI-o1-1217 के बराबर है, और इंजीनियरिंग-उन्मुख कोडिंग कार्यों में OpenAI-o1-1217, DeepSeek-R1 से बेहतर प्रदर्शन करता है [4]। DeepSeek ने Qwen और Llama मॉडलों पर आधारित छह distilled मॉडल, जिनका आकार 1.5B से 70B पैरामीटर तक है, भी सार्वजनिक रूप से उपलब्ध कराए [4]।

## DeepSeek-V4 श्रृंखला, मूल्य निर्धारण और डेवलपर प्लेटफ़ॉर्म (2026)

DeepSeek के API (`api.deepseek.com`) में 24 अप्रैल 2026 को DeepSeek-V4-Pro और DeepSeek-V4-Flash जोड़े गए [3]। नवंबर 2026 तक मूल्य निर्धारण पृष्ठ पर दो मॉडल सूचीबद्ध हैं, जिनमें से प्रत्येक की **1M संदर्भ लंबाई** और **अधिकतम 384K आउटपुट** है [1]:

| मॉडल नाम | मॉडल संस्करण | इनपुट, cache hit (पीक / ऑफ-पीक) | इनपुट, cache miss (पीक / ऑफ-पीक) | आउटपुट (पीक / ऑफ-पीक) | समवर्ती सीमा |
| --- | --- | --- | --- | --- | --- |
| `deepseek-flash` | `DeepSeek-V4.1-Flash-1017` | $0.006 / $0.003 | $0.30 / $0.15 | $1.20 / $0.60 | 2,500 |
| `deepseek-v4-pro` | `DeepSeek-V4-Pro-0813` | $0.044 / $0.022 | $1.32 / $0.66 | $3.96 / $1.98 | 500 |

मूल्य प्रति 10 लाख (1M) tokens हैं [1][2]। ऑफ-पीक दरें पीक दरों की आधी हैं। पीक घंटे सोमवार से शुक्रवार, UTC के अनुसार 01:00-04:00 और 06:00-10:00 हैं, जिनमें चीन के सार्वजनिक अवकाश शामिल नहीं हैं [1]। दोनों मॉडल thinking और non-thinking modes, JSON output, tool calls, Responses API और Anthropic-format API को सपोर्ट करते हैं। Vision `deepseek-flash` पर समर्थित है, `deepseek-v4-pro` पर नहीं [1]। पुराने मॉडल नाम `deepseek-v4-flash` और `deepseek-v4-flash-vision-exp` को DeepSeek-V4.1-Flash-1017 सर्व करता है [1]।

Changelog के अनुसार, DeepSeek-V4-Pro का GA रिलीज़ 13 अगस्त 2026 को शुरू हुआ, DeepSeek-V4.1-Flash 10 सितंबर 2026 को जारी हुआ, और 17 अक्टूबर 2026 को इसे DeepSeek-V4.1-Flash-1017 में अपग्रेड किया गया [3]।

## बिल्ट-इन वेब सर्च, उपयोगिता API और दर नियंत्रण

13 नवंबर 2026 को DeepSeek ने `deepseek-flash` मॉडल के लिए Messages, Responses और Chat Completions API में web search, फ़ाइल इनपुट, URL पढ़ने और model safety सुविधाएँ डेवलपर्स के लिए खोलीं, और Search और Fetch, OCR, ASR और TTS को स्वतंत्र API के रूप में पेश किया [3]। मूल्य निर्धारण पृष्ठ पर ये मूल्य सूचीबद्ध हैं [1]: - **Search API (text)**: प्रति 1,000 सफल अनुरोध $0.75 [1]। - **Fetch API**: प्रति 1,000 सफल अनुरोध $0.75 [1]। - **फ़ाइल पार्सिंग और OCR API**: प्रति 1,000 पृष्ठ $0.225 [1]। - **Speech to Text (ASR)**: सूची मूल्य $0.116 प्रति घंटा ऑडियो, सीमित-समय मूल्य $0.058 [1]। - **Text to Speech (TTS)**: सूची मूल्य $0.45 प्रति 10,000 अक्षर, सीमित-समय मूल्य $0.225 [1]।

18 नवंबर 2026 को 12:00 (बीजिंग समय, UTC+8) से, मॉडल कॉल के समय ट्रिगर होने वाले सर्वर-साइड search और web fetch टूल कॉल पर अब शुल्क नहीं लगता। इनके लौटाए गए परिणाम मॉडल संदर्भ में जोड़े जाते हैं और मॉडल token उपयोग के रूप में बिल किए जाते हैं [1]।

समवर्ती सीमाएँ खाता स्तर पर गिनी जाती हैं: `deepseek-flash` के लिए 2,500 और `deepseek-v4-pro` के लिए 500। सीमा से अधिक अनुरोधों को HTTP 429 त्रुटि कोड मिलता है [2]। डेवलपर `user_id` पैरामीटर पास कर सकते हैं, जिसका उपयोग DeepSeek content safety isolation, KVCache isolation और scheduling isolation के लिए करता है। सामान्य API उपयोगकर्ताओं के लिए, सभी `user_id` मान समवर्ती सीमा के लिए मिलाए जाते हैं। बढ़ी हुई समवर्ती कोटा वाले खातों के लिए, प्रत्येक `user_id` पर भी `deepseek-flash` के लिए 2,500 और `deepseek-v4-pro` के लिए 500 की सीमा लागू होती है [2]।

## डेटा प्रशासन और गोपनीयता नीति

DeepSeek की गोपनीयता नीति (अंतिम अपडेट 10 फ़रवरी 2026) के अनुसार, सेवाएँ Hangzhou DeepSeek Artificial Intelligence Co., Ltd. द्वारा प्रदान और नियंत्रित की जाती हैं, जिसका पंजीकृत पता चीन में है [7]। नीति के अनुसार DeepSeek व्यक्तिगत डेटा **पीपल्स रिपब्लिक ऑफ़ चाइना** में एकत्र, संसाधित और संग्रहीत करता है [7]। इसमें अपने मॉडलों के प्रशिक्षण या अपनी तकनीकों के अनुकूलन के लिए व्यक्तिगत डेटा के उपयोग से बाहर निकलने (opt out) के अधिकार का उल्लेख है [7]। नीति उन end users के व्यक्तिगत डेटा पर लागू नहीं होती जो DeepSeek के open platform पर डेवलपर्स द्वारा बनाए गए एप्लिकेशनों का उपयोग करते हैं; इसमें कहा गया है कि उस डेटा का नियंत्रक वह डेवलपर है जो एप्लिकेशन चलाता है [7]। DeepSeek ने distilled DeepSeek-R1 मॉडल भी सार्वजनिक रूप से उपलब्ध कराए हैं [4]।

## अक्सर पूछे जाने वाले प्रश्न

### नवंबर 2026 तक DeepSeek के मुख्य API मॉडल कौन-से हैं?

DeepSeek के API में दो मॉडल सूचीबद्ध हैं: deepseek-flash (मॉडल संस्करण DeepSeek-V4.1-Flash-1017) और deepseek-v4-pro (मॉडल संस्करण DeepSeek-V4-Pro-0813)। दोनों की संदर्भ लंबाई 1M है और अधिकतम आउटपुट 384K है। [1][3]

### DeepSeek की पीक और ऑफ-पीक API मूल्य निर्धारण कैसे काम करती है?

ऑफ-पीक दरें पीक दरों की आधी हैं। पीक घंटे सोमवार से शुक्रवार, UTC के अनुसार 01:00-04:00 और 06:00-10:00 हैं, जिनमें चीन के सार्वजनिक अवकाश शामिल नहीं हैं; अन्य सभी घंटे ऑफ-पीक हैं। उदाहरण के लिए, deepseek-flash का cache-miss इनपुट पीक पर प्रति 1M tokens $0.30 और ऑफ-पीक पर $0.15 है, तथा आउटपुट पीक पर $1.20 और ऑफ-पीक पर $0.60 है। [1]

### DeepSeek की API दर सीमाएँ और user_id समवर्ती नियंत्रण कैसे काम करते हैं?

समवर्ती सीमाएँ खाता स्तर पर गिनी जाती हैं: deepseek-flash के लिए 2,500 और deepseek-v4-pro के लिए 500। सीमा से अधिक अनुरोधों को HTTP 429 त्रुटि कोड मिलता है। सामान्य API उपयोगकर्ताओं के लिए, सीमा के लिए सभी user_id मान मिलाए जाते हैं। बढ़े हुए समवर्ती कोटा वाले खातों के लिए, प्रत्येक user_id पर भी deepseek-flash के लिए 2,500 और deepseek-v4-pro के लिए 500 की सीमा है। [2]

### DeepSeek-V3 और DeepSeek-R1 को किन आर्किटेक्चरल नवाचारों ने उल्लेखनीय बनाया?

DeepSeek-V3 (कुल 671B पैरामीटर, प्रति token 37B सक्रिय) ने कम-मेमोरी KV caching के लिए Multi-head Latent Attention (MLA) को auxiliary-loss-free DeepSeekMoE router और FP8 प्रशिक्षण के साथ जोड़ा। इसके बाद DeepSeek-R1 ने बड़े पैमाने पर शुद्ध रिइन्फोर्समेंट लर्निंग (GRPO) और बहु-चरणीय cold-start प्रशिक्षण लागू किया, ताकि MIT लाइसेंस के तहत अग्रणी तर्क प्रदर्शन हासिल किया जा सके। [4][5]

### DeepSeek अपने होस्टेड वेब ऐप और API के लिए भेजा गया डेटा कहाँ संग्रहीत करता है?

DeepSeek की गोपनीयता नीति के अनुसार, वह व्यक्तिगत डेटा पीपल्स रिपब्लिक ऑफ़ चाइना में एकत्र, संसाधित और संग्रहीत करता है, और सेवाएँ Hangzhou DeepSeek Artificial Intelligence Co., Ltd. द्वारा प्रदान और नियंत्रित की जाती हैं। यह नीति DeepSeek के open platform पर डेवलपर्स द्वारा बनाए गए एप्लिकेशनों के end users पर लागू नहीं होती। [4][7]

## उद्धृत करने योग्य वाक्य

- DeepSeek के उत्पादन API एंडपॉइंट deepseek-flash (DeepSeek-V4.1-Flash-1017) और deepseek-v4-pro (DeepSeek-V4-Pro-0813) दोनों 1M token संदर्भ विंडो और 384K तक आउटपुट tokens को सपोर्ट करते हैं। [1][3]
- DeepSeek की ऑफ-पीक API दरें उसकी पीक दरों की आधी हैं; पीक घंटे सोमवार से शुक्रवार, चीन के सार्वजनिक अवकाश छोड़कर, 01:00-04:00 और 06:00-10:00 UTC हैं। [1]
- DeepSeek की खाता-स्तरीय API समवर्ती सीमाएँ deepseek-flash के लिए 2,500 और deepseek-v4-pro के लिए 500 हैं; बढ़े हुए कोटा वाले खातों के लिए, वही सीमाएँ प्रत्येक user_id पर भी लागू होती हैं। [2]
- 18 नवंबर 2026 को 12:00 (बीजिंग समय) से, DeepSeek मॉडल कॉल के समय ट्रिगर होने वाले सर्वर-साइड search और web fetch टूल कॉल पर शुल्क नहीं लिया जाता; लौटाए गए परिणामों को मॉडल token उपयोग के रूप में बिल किया जाता है। [1]
- DeepSeek-V3 एक 671B-पैरामीटर Mixture-of-Experts मॉडल है, जिसमें प्रति token 37B सक्रिय पैरामीटर हैं और जिसे 14.8T tokens पर प्रशिक्षित किया गया; DeepSeek-R1 जनवरी 2025 में MIT लाइसेंस के तहत जारी किया गया। [4][5]

## समयरेखा

- 2024-05: DeepSeek ने DeepSeek-V2 तकनीकी रिपोर्ट प्रकाशित की, जिसमें Multi-head Latent Attention (MLA) और 236B/21B MoE आर्किटेक्चर पेश किए गए। [6]
- 2024-12: DeepSeek ने DeepSeek-V3 जारी किया, 671B-पैरामीटर (37B सक्रिय) Mixture-of-Experts मॉडल जो FP8 सटीकता के साथ 14.8 trillion tokens पर पूर्व-प्रशिक्षित है। [5]
- 2025-01: DeepSeek ने DeepSeek-R1, DeepSeek-R1-Zero और छह distilled तर्क मॉडल MIT ओपन-सोर्स लाइसेंस के तहत जारी किए। [4]
- 2026-08-13: DeepSeek-V4-Pro का GA रिलीज़ ऐप, वेब और API पर मॉडल नाम deepseek-v4-pro के तहत रोल आउट किया गया। [1][3]
- 2026-10-17: DeepSeek V4.1 Flash को DeepSeek-V4.1-Flash-1017 में अपग्रेड किया गया, जो मॉडल नाम deepseek-flash के तहत सर्व होता है। [1][3]
- 2026-11-18: 12:00 बीजिंग समय से, मॉडल कॉल के समय ट्रिगर होने वाले सर्वर-साइड search और web fetch टूल कॉल पर शुल्क नहीं लिया जाता। [1]

## स्रोत

1. DeepSeek API Models & Pricing (deepseek-flash, deepseek-v4-pro, Search, Fetch, OCR, Speech). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/pricing (जांचा गया 2026-11-25; tier 3: official site)
2. DeepSeek API Rate Limits and Concurrency Controls (user_id Isolation). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/rate_limit (जांचा गया 2026-11-25; tier 3: official site)
3. DeepSeek API Change Log and Release Notes (2025-2026). DeepSeek Platform Documentation. प्रकाशित 2026-11-13. https://api-docs.deepseek.com/updates (जांचा गया 2026-11-25; tier 3: official site)
4. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948). DeepSeek-AI / arXiv. प्रकाशित 2025-01-22. https://arxiv.org/abs/2501.12948 (जांचा गया 2026-11-23; tier 2: academic or news)
5. DeepSeek-V3 Technical Report (arXiv:2412.19437). DeepSeek-AI / arXiv. प्रकाशित 2024-12-27. https://arxiv.org/abs/2412.19437 (जांचा गया 2026-11-23; tier 2: academic or news)
6. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv:2405.04434). DeepSeek-AI / arXiv. प्रकाशित 2024-05-07. https://arxiv.org/abs/2405.04434 (जांचा गया 2026-11-23; tier 2: academic or news)
7. DeepSeek Privacy Policy. Hangzhou DeepSeek Artificial Intelligence Co., Ltd.. https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html (जांचा गया 2026-11-25; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "DeepSeek." संस्करण 77901e01, 2026-11-25. https://mimirwiki.com/hi/wiki/deepseek

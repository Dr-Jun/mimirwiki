---
title: "Web Bot Auth"
subtitle: "RFC 9421 के HTTP संदेश हस्ताक्षरों पर आधारित, स्वचालित HTTP क्लाइंट और एआई एजेंटों के लिए क्रिप्टोग्राफ़िक प्रमाणीकरण प्रोटोकॉल"
canonical_url: https://mimirwiki.com/hi/wiki/web-bot-auth
language: hi
page_class: anchor
revision_sha256: c927b4722087d24ae0f881e71aebf7ea9bbec1eca39e586fe451c70bb6b05701
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/hi/wiki/web-bot-auth.md
  txt: https://mimirwiki.com/hi/wiki/web-bot-auth.txt
  json: https://mimirwiki.com/hi/wiki/web-bot-auth.json
  jsonld: https://mimirwiki.com/hi/wiki/web-bot-auth.jsonld
translations:
  en: https://mimirwiki.com/wiki/web-bot-auth
  ko: https://mimirwiki.com/ko/wiki/web-bot-auth
  ja: https://mimirwiki.com/ja/wiki/web-bot-auth
  zh: https://mimirwiki.com/zh/wiki/web-bot-auth
  es: https://mimirwiki.com/es/wiki/web-bot-auth
  de: https://mimirwiki.com/de/wiki/web-bot-auth
  fr: https://mimirwiki.com/fr/wiki/web-bot-auth
  pt: https://mimirwiki.com/pt/wiki/web-bot-auth
  ru: https://mimirwiki.com/ru/wiki/web-bot-auth
  it: https://mimirwiki.com/it/wiki/web-bot-auth
  ar: https://mimirwiki.com/ar/wiki/web-bot-auth
---

# Web Bot Auth

> Web Bot Auth स्वचालित HTTP क्लाइंटों, जैसे क्रॉलर और एआई एजेंटों, के लिए RFC 9421 पर आधारित क्रिप्टोग्राफ़िक प्रमाणीकरण प्रोटोकॉल है। क्लाइंट निजी कुंजी से अनुरोधों पर हस्ताक्षर करते हैं और सार्वजनिक कुंजियाँ JWKS डायरेक्टरी में प्रकाशित करते हैं, जो आम तौर पर /.well-known/http-message-signatures-directory पर होती है। सर्वर इन कुंजियों से क्लाइंट की पहचान सत्यापित करते हैं। IETF का webbotauth कार्य समूह इसका विनिर्देश विकसित कर रहा है।

Web Bot Auth एक क्रिप्टोग्राफ़िक प्रमाणीकरण प्रोटोकॉल है। इसकी मदद से वेब क्रॉलर और एआई एजेंट जैसे स्वचालित HTTP क्लाइंट, RFC 9421 में परिभाषित HTTP संदेश हस्ताक्षरों का इस्तेमाल करके अपने भेजे गए अनुरोधों पर हस्ताक्षर कर सकते हैं, ताकि वेब सर्वर उनकी पहचान सत्यापित कर सकें। स्वचालित क्लाइंट अनुरोधों में Signature, Signature-Input और Signature-Agent हेडर जोड़ते हैं और अपनी सार्वजनिक हस्ताक्षर कुंजियाँ HTTPS पर उपलब्ध JSON Web Key Set (JWKS) डायरेक्टरी में प्रकाशित करते हैं। यह डायरेक्टरी आम तौर पर आरक्षित URI /.well-known/http-message-signatures-directory पर होती है। इंटरनेट इंजीनियरिंग टास्क फ़ोर्स (IETF) का Web Bot Auth (webbotauth) कार्य समूह मानकीकरण प्रक्रिया (Standards Track) के तहत draft-ietf-webbotauth-httpsig-protocol विनिर्देश विकसित कर रहा है। इसके लेखक Cloudflare के Thibault Meunier और Google के Sandor Major हैं। Cloudflare ने जुलाई 2025 में Ed25519 हस्ताक्षर कुंजियों के साथ Web Bot Auth को अपने Verified Bots Program में शामिल किया।

**अन्य नाम:** webbotauth, स्वचालित ट्रैफ़िक के लिए HTTP संदेश हस्ताक्षर, RFC 9421 Web Bot Auth

## मुख्य तथ्य

- **आधार मानक:** RFC 9421 (HTTP संदेश हस्ताक्षर, फ़रवरी 2024) [1]
- **मानकीकरण निकाय:** IETF का Web Bot Auth (webbotauth) कार्य समूह [2]
- **सक्रिय विनिर्देश:** draft-ietf-webbotauth-httpsig-protocol-01 (29 अक्टूबर 2026) (स्थिति 2026-11-23) [4]
- **कुंजी डायरेक्टरी का आरक्षित पथ:** /.well-known/http-message-signatures-directory [9]
- **मुख्य HTTP हेडर:** Signature, Signature-Input, Signature-Agent [9]

## बुनियादी जानकारी

- **प्रकार:** स्वचालित क्लाइंटों के लिए क्रिप्टोग्राफ़िक HTTP प्रमाणीकरण प्रोटोकॉल [5]
- **आधार मानक:** RFC 9421: HTTP संदेश हस्ताक्षर (फ़रवरी 2024) [1]
- **कार्य समूह:** IETF का Web Bot Auth (webbotauth), वेब और इंटरनेट ट्रांसपोर्ट क्षेत्र (स्थिति 2026-11-23) [2]
- **कार्य समूह के अध्यक्ष:** David Schinazi, Rifaat Shekh-Yusef (स्थिति 2026-11-23) [2]
- **विनिर्देश के लेखक:** Thibault Meunier (Cloudflare), Sandor Major (Google) (स्थिति 2026-11-23) [4]
- **वर्तमान मसौदा:** draft-ietf-webbotauth-httpsig-protocol-01 (29 अक्टूबर 2026 को प्रकाशित) (स्थिति 2026-11-23) [4]
- **कुंजी डायरेक्टरी का पथ:** /.well-known/http-message-signatures-directory [9]
- **डायरेक्टरी का मीडिया प्रकार:** application/http-message-signatures-directory+json [4]
- **Cloudflare द्वारा समर्थित एल्गोरिदम:** Ed25519 (OKP JSON Web Key) (स्थिति 2026-10-08) [9]
- **मसौदे की स्थिति:** सक्रिय IETF इंटरनेट मसौदा (Standards Track के लिए प्रस्तावित) (स्थिति 2026-11-23) [4]
- **संदर्भ रिपॉज़िटरी:** github.com/cloudflare/web-bot-auth (Apache-2.0 लाइसेंस) [12]

## Web Bot Auth क्या है

Web Bot Auth स्वचालित HTTP क्लाइंटों की पहचान क्रिप्टोग्राफ़िक तरीके से प्रमाणित करने का प्रोटोकॉल है। ऐसे क्लाइंटों में खोज इंडेक्स बनाने वाले क्रॉलर, वेब अभिलेखक, लिंक जाँचने वाले प्रोग्राम, एआई प्रशिक्षण के लिए डेटा जुटाने वाले क्रॉलर और अंतिम उपयोगकर्ताओं की ओर से काम करने वाले एआई एजेंट शामिल हैं।[2][5] यह प्रोटोकॉल RFC 9421 पर आधारित है। फ़रवरी 2024 में प्रकाशित इस IETF Standards Track विनिर्देश के अनुसार, HTTP संदेश के चुने हुए घटकों पर ऐसे डिजिटल हस्ताक्षर किए जा सकते हैं जिन्हें संदेश से अलग रखा जाता है।[1][4] Web Bot Auth केवल HTTP परत पर काम करता है। ट्रांसपोर्ट परत और TLS स्टैक में कोई बदलाव नहीं होता, इसलिए रिवर्स प्रॉक्सी, गेटवे और अन्य HTTP मध्यस्थों से गुज़रने के बाद भी हस्ताक्षर सत्यापित किए जा सकते हैं।[1][5]

बॉट की पहचान करने के पारंपरिक तरीकों की संचालन और सुरक्षा संबंधी सीमाएँ हैं।[2][5] कोई भी क्लाइंट `User-Agent` स्ट्रिंग की नकल कर सकता है। इस स्ट्रिंग का इस्तेमाल दूसरे उद्देश्य के लिए भी होता है, जैसे जब Chromium जैसा स्वचालित ब्राउज़र पेज को ठीक से दिखाने के लिए किसी सामान्य ब्राउज़र की स्ट्रिंग भेजता है।[5] IP पतों की अनुमति सूचियाँ कई क्लाउड प्लेटफ़ॉर्मों पर अद्यतन रखनी पड़ती हैं, जहाँ पतों का स्वामित्व कई स्तरों में बँटा हो सकता है। समर्पित IP ब्लॉक के लिए अधिग्रहण की लागत, विशेषज्ञों द्वारा सेटअप और उन पतों की प्रतिष्ठा का पूर्व रिकॉर्ड आवश्यक होता है।[5] OAuth Bearer टोकन जैसी साझा गोपनीय सूचनाओं के लिए हर साइट पर अलग से पंजीकरण और सेटअप करना पड़ता है। पूरे वेब के स्तर पर इससे कुंजियाँ बदलना भी जटिल हो जाता है।[5]

`draft-ietf-webbotauth-httpsig-protocol` इन आवश्यकताओं को पूरा करने के लिए दो उद्देश्य और दो शर्तें निर्धारित करता है।[5] इसके उद्देश्य हैं अलग-अलग अनुरोधों में बॉट पर स्थापित भरोसा बनाए रखना और वैकल्पिक रूप से हस्ताक्षर कुंजियों को किसी बाहरी पहचान आधार, जैसे डोमेन नाम, से बाँधना।[5] इसकी शर्तें हैं कि स्वचालित क्लाइंट और वेबसाइट, दोनों के लिए संचालन सरल रहे और क्लाइंट व मूल सर्वर के बीच पहले से कोई संबंध होना आवश्यक न हो।[5] Cloudflare ने 15 मई 2025 को इस तरीके का सार्वजनिक प्रस्ताव रखा और 1 जुलाई 2025 को HTTP संदेश हस्ताक्षरों को अपने Verified Bots Program में शामिल किया।[10][11]

## Web Bot Auth में HTTP अनुरोधों पर हस्ताक्षर और उनका सत्यापन

Web Bot Auth भेजे जाने वाले HTTP अनुरोधों को प्रमाणित करने के लिए RFC 9421 में परिभाषित पृथक हस्ताक्षरों का इस्तेमाल करता है। इससे संदेश के हेडरों की प्रतिलिपि अलग टोकन के पेलोड में रखने की आवश्यकता नहीं पड़ती।[1][5] स्वचालित क्लाइंट HTTP हेडर फ़ील्ड और संदेश से निकाले गए घटक चुनता है, उन्हें RFC 9421 के नियमों के अनुसार एक मानक क्रमबद्ध रूप में लिखकर हस्ताक्षर का आधार बनाता है और बॉट प्रदाता के पास मौजूद निजी कुंजी से डिजिटल हस्ताक्षर तैयार करता है।[1][5] RFC 9421 में परिभाषित एल्गोरिदमों में SHA-512 के साथ RSASSA-PSS, SHA-256 के साथ RSASSA-PKCS1-v1_5, SHA-256 के साथ HMAC, P-256 और P-384 वक्रों के साथ ECDSA और edwards25519 वक्र का इस्तेमाल करने वाला EdDSA (Ed25519) शामिल हैं।[1] `draft-ietf-webbotauth-httpsig-protocol-01` में SHA-512 के साथ RSASSA-PSS और Ed25519 के लिए परीक्षण वेक्टर दिए गए हैं, जबकि Cloudflare की लाइव सेवा Ed25519 का समर्थन करती है।[4][9]

हस्ताक्षरित अनुरोधों में तीन मुख्य HTTP हेडर फ़ील्ड होते हैं।[1][9] `Signature-Input` में हस्ताक्षर के दायरे में आने वाले संदेश घटक और हस्ताक्षर के मेटाडेटा पैरामीटर सूचीबद्ध होते हैं। `Signature` में base64 में एन्कोड किए गए हस्ताक्षर बाइट होते हैं। `Signature-Agent` उस HTTPS URL की पहचान कराता है जहाँ से क्लाइंट की सार्वजनिक कुंजियों की डायरेक्टरी प्राप्त की जा सकती है।[1][4][5][9] RFC 9421 के हस्ताक्षर सीधे HTTP संदेश के मुख्य भाग (बॉडी) को शामिल नहीं करते। इसलिए जिन अनुप्रयोगों को बॉडी की अखंडता जाँचनी होती है, वे `Content-Digest` हेडर पर निर्भर करते हैं, जिसमें सामग्री का क्रिप्टोग्राफ़िक हैश होता है।[1][9] RFC 9421 एक वैकल्पिक `Accept-Signature` हेडर भी परिभाषित करता है, जिससे प्राप्तकर्ता बाद के HTTP संदेशों पर हस्ताक्षर माँग सकता है।[1]

`Signature-Input` के मानक मेटाडेटा पैरामीटर हस्ताक्षर का दायरा और उसकी वैधता की अवधि तय करते हैं।[1][5][9]

| पैरामीटर या हेडर | Web Bot Auth में भूमिका |
| --- | --- |
| `Signature-Agent` | क्लाइंट की सार्वजनिक कुंजियों की डायरेक्टरी का HTTPS URL देता है, ताकि अनुरोध से ही उसका पता चल सके।[4][5] |
| `Signature-Input` | हस्ताक्षर में शामिल HTTP घटकों, जैसे `@authority` और `signature-agent`, तथा हस्ताक्षर के मेटाडेटा की सूची देता है।[1][9] |
| `Signature` | मानक रूप में तैयार हस्ताक्षर आधार पर किया गया पृथक क्रिप्टोग्राफ़िक हस्ताक्षर रखता है।[1][9] |
| `tag` | हस्ताक्षर के उपयोग का संदर्भ बताता है। Cloudflare के कार्यान्वयन में बॉट अनुरोधों के लिए `web-bot-auth` और हस्ताक्षरित डायरेक्टरी प्रतिक्रियाओं के लिए `http-message-signatures-directory` का इस्तेमाल होता है।[9] |
| `keyid` | इसमें base64url में एन्कोड किया गया JSON Web Key (JWK) थंबप्रिंट होता है, जो हस्ताक्षर सत्यापित करने वाली सार्वजनिक कुंजी की पहचान करता है।[5][9] |
| `created` और `expires` | Unix टाइमस्टैम्प से हस्ताक्षर की वैधता की अवधि तय करते हैं, ताकि उसी अनुरोध को दोबारा भेजकर हमला करने का जोखिम सीमित रहे।[5][9] |
| `nonce` | हर अनुरोध के लिए एक वैकल्पिक मान देता है, जिसका उद्देश्य अनुरोध को दोबारा भेजकर किए जाने वाले हमलों का जोखिम कम करना है।[9] |

## Web Bot Auth की कुंजी डायरेक्टरियाँ और विश्वास मॉडल

Web Bot Auth में सार्वजनिक हस्ताक्षर कुंजियाँ HTTPS पर उपलब्ध JSON Web Key Set (JWKS) डायरेक्टरी में प्रकाशित की जाती हैं। इससे सत्यापनकर्ता अनुरोध में मौजूद `Signature-Agent` हेडर के ज़रिए कुंजियाँ ढूँढ सकते हैं।[4][5][6] पहले के व्यक्तिगत मसौदों (`draft-meunier-http-message-signatures-directory`, जिसका संशोधन 05, 2 मार्च 2026 को जारी हुआ) में डायरेक्टरी का प्रारूप अलग से परिभाषित किया गया था। बाद में कार्य समूह ने कुंजियाँ ढूँढने की प्रक्रिया को `draft-ietf-webbotauth-httpsig-protocol` में शामिल कर लिया।[3][4][6] मसौदा `application/http-message-signatures-directory+json` मीडिया प्रकार और `/.well-known/http-message-signatures-directory` आरक्षित URI दर्ज करता है।[4] RFC 8615 के अनुसार, `/.well-known/` पथ उपसर्ग किसी HTTP या HTTPS ओरिजिन के मूल पथ पर आरक्षित होता है। वहाँ डायरेक्टरी होस्ट करने से कुंजी समूह का संबंध डोमेन संचालक से स्थापित होता है।[5][7]

`draft-ietf-webbotauth-httpsig-protocol-01` के विश्वास मॉडल में सत्यापित `Signature-Agent` HTTPS URL एजेंट की स्थायी पहचान के रूप में काम करता है।[5] जब तक सत्यापनकर्ता TLS पर उस URL तक पहुँचकर उसकी डायरेक्टरी से प्राप्त कुंजी से अनुरोध का हस्ताक्षर जाँच न ले, तब तक `Signature-Agent` हेडर एक असत्यापित दावा है। सत्यापनकर्ता को उस समय तक पहुँच नीति लागू नहीं करनी चाहिए।[5] पहचान URL से जुड़ी रहती है और `keyid` किसी एक कुंजी का चयन करता है। इसलिए संचालक मौजूदा कुंजी के साथ नई कुंजी प्रकाशित करके और बाद में पुरानी कुंजी हटाकर एजेंट की पहचान बनाए रखते हुए कुंजियाँ बदल सकता है।[5] अगर सत्यापनकर्ता के पास कुंजी सीधे उपलब्ध है और उसने URL से डायरेक्टरी प्राप्त नहीं की है, तो पहचान का आधार `keyid` थंबप्रिंट होता है, जो कुंजी बदलने पर वही नहीं रहता।[5]

TLS के ज़रिए कुंजी डायरेक्टरी प्राप्त करने से यह स्थापित होता है कि उसे प्राप्त करते समय URL में नामित होस्ट ने वही कुंजी समूह उपलब्ध कराया था। अनुरोध पर वैध हस्ताक्षर से साबित होता है कि उन कुंजियों में से किसी एक की निजी कुंजी रखने वाले पक्ष ने शामिल घटकों पर हस्ताक्षर किए थे।[5] किसी तीसरे पक्ष को दूसरे संचालक की डायरेक्टरी की नकल करके उसकी कुंजियों पर दावा करने से रोकने के लिए, डायरेक्टरी की प्रतिक्रियाओं में ऐसे HTTP संदेश हस्ताक्षर शामिल किए जा सकते हैं जो हर सूचीबद्ध कुंजी की निजी कुंजी पर नियंत्रण साबित करें।[4][9] अगर सत्यापनकर्ता को कई स्रोतों से डायरेक्टरी रिकॉर्ड मिलते हैं, तो डायरेक्टरी हस्ताक्षर के `created` टाइमस्टैम्प या सत्यापनकर्ता द्वारा रिकॉर्ड प्राप्त करने के समय के आधार पर नए रिकॉर्ड को प्राथमिकता दी जाती है।[5] सत्यापन से पहचान की क्रिप्टोग्राफ़िक निरंतरता और कुंजी पर नियंत्रण साबित होते हैं। संचालक भरोसेमंद है या उसे साइट तक पहुँचने की अनुमति है, यह निर्णय मूल सर्वर अपनी नीति के अनुसार करता है।[5]

## IETF में Web Bot Auth का मानकीकरण

Web Bot Auth का मानकीकरण इंटरनेट इंजीनियरिंग टास्क फ़ोर्स (IETF) के वेब और इंटरनेट ट्रांसपोर्ट (`wit`) क्षेत्र के Web Bot Auth (`webbotauth`) कार्य समूह के ज़रिए किया जा रहा है।[2] 23 नवंबर 2026 तक यह समूह स्वीकृत चार्टर `charter-ietf-webbotauth-01` के तहत सक्रिय था। इसके अध्यक्ष David Schinazi और Rifaat Shekh-Yusef थे और क्षेत्र निदेशक Mike Bishop थे।[2] चार्टर में तीन तरह के दस्तावेज़ तय हैं। पहला, मानव उपयोगकर्ताओं के लिए बनी वेबसाइटों के सामने स्वचालित क्लाइंटों का प्रमाणीकरण करने वाले Standards Track विनिर्देश। दूसरा, डोमेन नाम या URL जैसे प्रचलित पहचानकर्ताओं की मदद से अनुरोध भेजने वाले बॉट के बारे में अतिरिक्त मेटाडेटा देने वाले Standards Track विनिर्देश। तीसरा, संचालन के जीवनचक्र, कुंजी प्रबंधन, तैनाती से जुड़े विचारों और वेब के खुलेपन पर पड़ने वाले प्रभावों को समेटने वाले सर्वोत्तम वर्तमान प्रथा (Best Current Practice) या सूचनात्मक दस्तावेज़।[2] समूह AIPREF, HTTPBIS, OAUTH, TLS और WIMSE कार्य समूहों के साथ समन्वय करता है।[2]

23 नवंबर 2026 तक समूह ने एक इंटरनेट मसौदा औपचारिक रूप से अपनाया था। यह `draft-ietf-webbotauth-httpsig-protocol-01` ("स्वचालित ट्रैफ़िक के लिए HTTP संदेश हस्ताक्षर") है, जिसे [Cloudflare](https://mimirwiki.com/hi/wiki/cloudflare) के Thibault Meunier और Google के Sandor Major ने लिखा है।[3][4][5] 44 पृष्ठों का संशोधन `-01` 29 अक्टूबर 2026 को प्रकाशित हुआ और उसकी वैधता 2 मई 2027 को समाप्त होने के लिए निर्धारित थी। इसने पिछली व्यक्तिगत मसौदा शृंखला `draft-meunier-webbotauth-httpsig-protocol` की जगह ली, जिसने 2 मार्च 2026 के बाद `draft-meunier-web-bot-auth-architecture-05` की जगह ली थी।[3][4][5] चार्टर में प्रमाणीकरण और बॉट-सूचना संबंधी Standards Track विनिर्देश IESG को सौंपने का लक्ष्य अप्रैल 2026 और संचालन से संबंधित Best Current Practice दस्तावेज़ सौंपने का लक्ष्य अगस्त 2026 रखा गया था।[2]

23 नवंबर 2026 तक `webbotauth` के दस्तावेज़ पृष्ठ पर अपनाए गए प्रोटोकॉल मसौदे के साथ 14 संबंधित व्यक्तिगत इंटरनेट मसौदे सूचीबद्ध थे।[3] इन प्रस्तावों में बॉट रजिस्ट्रियों और Signature Agent Cards (`draft-meunier-webbotauth-registry-04`), हस्ताक्षरित एजेंट मेटाडेटा हेडरों (`draft-vilgalys-webbotauth-signed-agent-metadata-00`), होस्ट की गई कुंजी डायरेक्टरियों (`draft-singh-webbotauth-hosted-directories-00`), गुमनाम बॉट प्रमाणीकरण (`draft-rescorla-anonymous-webbotauth-01`), सत्यापन परिणामों की रिपोर्टिंग (`draft-suresh-webbotauth-verification-outcome-00`), क्रॉलरों के लिए सर्वोत्तम प्रथाओं (`draft-illyes-webbotauth-cbcp-01`) और JSON में IP पता श्रेणियाँ प्रकाशित करने (`draft-illyes-webbotauth-jafar-01`) जैसे पूरक तरीकों पर विचार किया गया है।[3] इंटरनेट मसौदों के रूप में इन दस्तावेज़ों पर अभी काम जारी है और इन्हें औपचारिक IETF RFC का दर्जा प्राप्त नहीं है।[5][6]

## Cloudflare का Web Bot Auth कार्यान्वयन और उपकरण

Cloudflare ने अपने Verified Bots Program की लाइव सेवा में Web Bot Auth लागू किया है। इस कार्यक्रम में HTTP संदेश हस्ताक्षर 1 जुलाई 2025 को जोड़े गए थे।[9][10] 8 अक्टूबर 2026 को अद्यतन Cloudflare के डेवलपर संदर्भ के अनुसार, बॉट को जोड़ने के चार चरण हैं। पहले Ed25519 कुंजी युग्म बनाकर सार्वजनिक कुंजी को JWK में बदलना होता है (`kty: "OKP"`, `crv: "Ed25519"` और बिना पैडिंग का base64url `x`)। फिर `/.well-known/http-message-signatures-directory` पर HTTPS से हस्ताक्षरित JWKS डायरेक्टरी उपलब्ध कराई जाती है। इसके बाद Cloudflare डैशबोर्ड में `Request Signature` सत्यापन विधि के तहत बॉट और डायरेक्टरी URL दर्ज किए जाते हैं। अंतिम चरण में भेजे जाने वाले अनुरोधों पर हस्ताक्षर किए जाते हैं।[9] डायरेक्टरी की हर प्रतिक्रिया में `Content-Type: application/http-message-signatures-directory+json` सेट करना और हर Ed25519 कुंजी के लिए एक HTTP संदेश हस्ताक्षर जोड़ना आवश्यक है। इस हस्ताक्षर में `@authority;req` शामिल होता है और इसमें `tag="http-message-signatures-directory"`, `keyid`, `created` तथा `expires` पैरामीटर होते हैं।[9]

8 अक्टूबर 2026 तक Cloudflare का अनुरोध सत्यापन पुराने मसौदों (`draft-meunier-web-bot-auth-architecture-02` और `draft-meunier-http-message-signatures-directory-03`) पर आधारित था और उसमें कुछ विशेष शर्तें लागू थीं।[9] भेजे गए अनुरोधों में `Signature-Agent` दोहरे उद्धरण चिह्नों में लिखी एक संरचित स्ट्रिंग होनी चाहिए, जिसमें `https://` URI हो। `Signature-Input` में `signature-agent` और कम से कम `@authority` भी शामिल होना चाहिए। घटकों के मानों में केवल ASCII वर्ण होने चाहिए और `tag="web-bot-auth"` सेट होना चाहिए।[9] Cloudflare बाद के मसौदों में `Signature-Agent` के लिए जोड़े गए डिक्शनरी सिंटैक्स को अस्वीकार करता है और `@query-params` या `@status` का समर्थन नहीं करता। यदि `Signature-Input` में RFC 9421 के घटक पैरामीटर `sf`, `bs`, `key`, `req` या `name` इस्तेमाल हों, तो सत्यापन विफल हो जाता है।[9] Cloudflare `nonce` भेजने की सलाह देता है। फिर भी 8 अक्टूबर 2026 तक उसका सत्यापन तंत्र `nonce` की वैधता नहीं जाँचता था और पहले प्राप्त `nonce` मानों को डेटाबेस में नहीं रखता था। Cloudflare उसी अनुरोध को दोबारा भेजने की गुंजाइश कम करने के लिए `expires` की अवधि छोटी रखने की सलाह देता है, जैसे एक मिनट।[9] संचालक `https://crawltest.com/cdn-cgi/web-bot-auth` पर अनुरोध का प्रारूप और सत्यापन जाँच सकते हैं। यह ज्ञात कुंजी से सफल सत्यापन पर HTTP 200, अज्ञात कुंजी या असफल सत्यापन पर HTTP 401 और गलत प्रारूप वाले संदेश पर HTTP 400 लौटाता है।[9]

Cloudflare ने मध्यस्थों के बीच भरोसा आगे पहुँचाने की एक प्रायोगिक व्यवस्था का भी दस्तावेज़ीकरण किया है। यह बॉट संचालक की पहचान और सामग्री के उपयोग से जुड़ी उसकी प्रतिबद्धताएँ बताने के लिए RFC 7239 का `Forwarded` हेडर इस्तेमाल करती है। इसके सिंटैक्स का एक उदाहरण `Forwarded: for="openai";use="reference"` है। Cloudflare के अनुसार यह सुविधा बदल सकती है।[9] जो साइट संचालक मूल सर्वर पर हस्ताक्षर सत्यापित करना चाहते हैं, वे Cloudflare Support से अपने ज़ोन में Cloudflare का हस्ताक्षर सत्यापन बंद करने को कह सकते हैं। इससे Cloudflare इस सत्यापन के आधार पर `cf.bot_management.verified_bot` का मान दर्ज नहीं करेगा और बॉट के सत्यापन के लिए रिवर्स DNS जाँच जैसी अन्य विधियों का सहारा लिया जाएगा।[9]

Cloudflare `github.com/cloudflare/web-bot-auth` पर Apache-2.0 लाइसेंस वाली एक ओपन सोर्स रिपॉज़िटरी रखता है। इसमें TypeScript पैकेज (`http-message-sig`, `jsonwebkey-thumbprint`, `web-bot-auth`) और Rust क्रेट (`web-bot-auth`, `http-signature-directory`) हैं। 23 नवंबर 2026 तक रिपॉज़िटरी के 188 स्टार और 52 फ़ोर्क थे।[12] इसमें ब्राउज़र एक्सटेंशन, Rust, एक Caddy प्लगइन और Cloudflare Workers के लिए हस्ताक्षर और सत्यापन के उदाहरण हैं। Cloudflare Research का एक परीक्षण एंडपॉइंट `http-message-signatures-example.research.cloudflare.com` पर है।[12] रिपॉज़िटरी के दस्तावेज़ बताते हैं कि सॉफ़्टवेयर का ऑडिट नहीं हुआ है।[12]

## Web Bot Auth का दायरा, सुरक्षा और सीमाएँ

Web Bot Auth उन स्वचालित HTTP क्लाइंटों के क्रिप्टोग्राफ़िक प्रमाणीकरण के लिए है, जो मुख्य रूप से मानव उपयोगकर्ताओं के लिए बनी वेब सामग्री तक पहुँचते हैं। IETF का `webbotauth` चार्टर इससे जुड़े कई विषयों को स्पष्ट रूप से दायरे से बाहर रखता है।[2] इनमें मशीनों के लिए बनी HTTP API या एजेंटों के बीच के इंटरफ़ेस तक पहुँच का प्रमाणीकरण, एजेंट के पीछे के अंतिम उपयोगकर्ता का प्रमाणीकरण, गैर-HTTP प्रोटोकॉल, गैर-क्रिप्टोग्राफ़िक पहचान, बॉट के उद्देश्यों को व्यक्त करने के लिए शब्दावली तय करना, बॉट की प्रतिष्ठा दर्ज करना या तय करना और प्रमाणीकरण न कराने वाले बॉट का पता लगाना शामिल है।[2] Web Bot Auth और रोबोट्स एक्सक्लूज़न प्रोटोकॉल ([robots.txt](https://mimirwiki.com/hi/wiki/robots-txt)) अलग प्रोटोकॉल हैं। सितंबर 2022 में RFC 9309 के रूप में मानकीकृत robots.txt हर `user-agent` टोकन के लिए स्वैच्छिक क्रॉल नियम बताता है और स्पष्ट करता है कि ये नियम पहुँच की अनुमति नहीं देते।[8]

Web Bot Auth में क्रिप्टोग्राफ़िक सत्यापन की निश्चित सुरक्षा सीमाएँ हैं।[5] वैध हस्ताक्षर केवल यह पुष्टि करता है कि अनुरोध पर उस कुंजी से हस्ताक्षर किए गए हैं जिसकी सार्वजनिक कुंजी `Signature-Agent` URL से प्राप्त डायरेक्टरी में प्रकाशित थी। इससे यह प्रमाणित नहीं होता कि संचालक की मंशा हानिरहित है या किसी विशेष अनुरोध को अनुमति प्राप्त है।[5] प्रोटोकॉल किसी क्लाइंट को एक URL छोड़कर दूसरा स्थापित करने से नहीं रोकता। यह व्यवस्था उन संचालकों के लिए बनाई गई है जो अलग-अलग अनुरोधों में अपनी पहचान बनाए रखना चाहते हैं।[5] हस्ताक्षरित अनुरोध को उसकी वैधता अवधि के भीतर दोबारा भेजकर हमला किया जा सकता है। संचालक हस्ताक्षर में शामिल घटकों के चुनाव और `created` से `expires` तक का अंतर कम रखकर इस जोखिम को सीमित करते हैं।[5][9]

अनुरोध में ही दी गई जानकारी से कुंजियाँ ढूँढने की व्यवस्था लागू करने पर कुछ संचालन संबंधी जोखिम पैदा होते हैं। `draft-ietf-webbotauth-httpsig-protocol-01` में सुरक्षा और गोपनीयता संबंधी विचारों के तहत इनका वर्णन है।[4] सत्यापनकर्ता आने वाले अनुरोधों में दिए गए किसी भी `Signature-Agent` HTTPS URL से डायरेक्टरी प्राप्त करने का प्रयास करते हैं। इसलिए सर्वरों को सर्वर-साइड रिक्वेस्ट फ़ॉर्जरी (SSRF) से बचाव करना चाहिए और डायरेक्टरी प्राप्त करने में इस्तेमाल होने वाले संसाधनों तथा कैश के व्यवहार पर सीमाएँ लगानी चाहिए।[4] विनिर्देश में TLS की आवश्यकताओं, कुंजी से समझौता होने पर उठाए जाने वाले कदमों, साझा गोपनीय सूचनाओं और कुंजियों के पुनः उपयोग से बचने, परीक्षण या स्थिर हस्ताक्षरों को संभालने, रिवर्स प्रॉक्सी के साथ व्यवहार, और क्लाइंट की पहचान करने, उसकी गतिविधियों को आपस में जोड़ने तथा डायरेक्टरी तक पहुँच के पैटर्न से जुड़े गोपनीयता प्रभावों पर भी ध्यान दिया गया है।[4] `webbotauth` चार्टर कार्य समूह को बॉट क्लाइंटों और वेबसाइटों पर पड़ने वाले अतिरिक्त संचालन भार को ध्यान में रखने और प्रणाली की संरचना में ऐसी बाधाएँ पैदा करने से बचने का निर्देश भी देता है, जो उसकी क्षमता सीमित कर दें।[2]

## अक्सर पूछे जाने वाले प्रश्न

### Web Bot Auth क्या है?

Web Bot Auth HTTP परत का एक प्रमाणीकरण प्रोटोकॉल है। इससे वेब क्रॉलर और एआई एजेंट जैसे स्वचालित क्लाइंट RFC 9421 के HTTP संदेश हस्ताक्षरों का इस्तेमाल करके भेजे गए अनुरोधों पर क्रिप्टोग्राफ़िक हस्ताक्षर कर सकते हैं। सर्वर JSON Web Key Set डायरेक्टरी में प्रकाशित सार्वजनिक कुंजियों से इन हस्ताक्षरों को सत्यापित करते हैं। [1][4][5]

### Web Bot Auth में सर्वर किसी बॉट की सार्वजनिक कुंजियाँ कैसे ढूँढता है?

हस्ताक्षरित अनुरोध के Signature-Agent हेडर में बॉट की कुंजी डायरेक्टरी का HTTPS URL होता है। सर्वर उस URL से JSON Web Key Set प्राप्त करता है, जो आम तौर पर /.well-known/http-message-signatures-directory पर उपलब्ध होता है। फिर वह keyid थंबप्रिंट पैरामीटर से मेल खाने वाली कुंजी चुनता है। [4][5][9]

### क्या Web Bot Auth आधिकारिक IETF RFC मानक है?

23 नवंबर 2026 तक IETF के Web Bot Auth (webbotauth) कार्य समूह में इस पर काम चल रहा था। इसका मुख्य विनिर्देश draft-ietf-webbotauth-httpsig-protocol-01 है, जो 29 अक्टूबर 2026 को प्रकाशित Standards Track इंटरनेट मसौदा है। उस तारीख तक यह RFC के रूप में प्रकाशित नहीं हुआ था। [2][4][5]

### Cloudflare, Web Bot Auth के लिए किन क्रिप्टोग्राफ़िक कुंजियों का समर्थन करता है?

8 अक्टूबर 2026 तक Cloudflare की Web Bot Auth सेवा Ed25519 हस्ताक्षर कुंजियों का समर्थन करती थी। इन कुंजियों को /.well-known/http-message-signatures-directory पर OKP JSON Web Keys के रूप में प्रकाशित किया जाता है। निजी कुंजी पर नियंत्रण साबित करने के लिए डायरेक्टरी की प्रतिक्रिया में हर Ed25519 कुंजी के लिए एक HTTP संदेश हस्ताक्षर होना चाहिए। [9]

### Web Bot Auth में बॉट की पहचान बनाए रखते हुए कुंजियाँ कैसे बदली जाती हैं?

draft-ietf-webbotauth-httpsig-protocol-01 में सत्यापित Signature-Agent HTTPS URL एजेंट के पहचानकर्ता के रूप में काम करता है और keyid से किसी एक कुंजी का चयन होता है। कुंजी बदलने के लिए संचालक डायरेक्टरी में मौजूदा कुंजी के साथ नई सार्वजनिक कुंजी प्रकाशित करता है और बाद में पुरानी कुंजी हटा देता है। उसी URL पर एजेंट की पहचान बनी रहती है। [5]

### क्या Web Bot Auth, robots.txt की जगह लेता है या अंतिम उपयोगकर्ताओं का प्रमाणीकरण करता है?

नहीं। रोबोट्स एक्सक्लूज़न प्रोटोकॉल (RFC 9309) क्रॉलरों की पहुँच के लिए स्वैच्छिक नियम तय करता है और Web Bot Auth स्वचालित क्लाइंटों की पहचान का क्रिप्टोग्राफ़िक सत्यापन करता है। IETF के webbotauth कार्य समूह का चार्टर अंतिम उपयोगकर्ताओं के प्रमाणीकरण को स्पष्ट रूप से अपने दायरे से बाहर रखता है। [2][8]

## उद्धृत करने योग्य वाक्य

- Web Bot Auth स्वचालित HTTP अनुरोधों के प्रमाणीकरण के लिए RFC 9421 (HTTP संदेश हस्ताक्षर, फ़रवरी 2024 में प्रकाशित) में परिभाषित पृथक डिजिटल हस्ताक्षरों का इस्तेमाल करता है। [1][4]
- 23 नवंबर 2026 तक IETF का Web Bot Auth (webbotauth) कार्य समूह वेब और इंटरनेट ट्रांसपोर्ट क्षेत्र में स्वीकृत चार्टर charter-ietf-webbotauth-01 के तहत काम कर रहा था। [2]
- कार्य समूह द्वारा अपनाया गया मसौदा draft-ietf-webbotauth-httpsig-protocol-01, Cloudflare के Thibault Meunier और Google के Sandor Major ने 29 अक्टूबर 2026 को प्रकाशित किया। [4][5]
- draft-ietf-webbotauth-httpsig-protocol-01 में सत्यापित Signature-Agent HTTPS URL एजेंट की पहचान के रूप में काम करता है और पहचान बनाए रखते हुए कुंजियाँ बदलने देता है। [5]
- draft-ietf-webbotauth-httpsig-protocol-01, JWKS कुंजी डायरेक्टरियाँ प्रकाशित करने के लिए आरक्षित URI /.well-known/http-message-signatures-directory और मीडिया प्रकार application/http-message-signatures-directory+json परिभाषित करता है। [4][7]
- Cloudflare ने 1 जुलाई 2025 को HTTP संदेश हस्ताक्षर (Web Bot Auth) अपने Verified Bots Program में शामिल किए। [10]
- 8 अक्टूबर 2026 तक Cloudflare का Web Bot Auth कार्यान्वयन Ed25519 कुंजियों का समर्थन करता था और उसके लिए /.well-known/http-message-signatures-directory पर HTTPS के ज़रिए हस्ताक्षरित डायरेक्टरी प्रतिक्रियाएँ देना आवश्यक था। [9]
- Cloudflare, github.com/cloudflare/web-bot-auth पर Apache-2.0 लाइसेंस के तहत TypeScript और Rust की ओपन सोर्स Web Bot Auth लाइब्रेरियाँ और उदाहरण उपलब्ध कराता है। [12]

## समयरेखा

- 2024-02: IETF ने RFC 9421 (HTTP संदेश हस्ताक्षर) को Standards Track विनिर्देश के रूप में प्रकाशित किया। [1]
- 2025-05-15: Cloudflare ने क्रिप्टोग्राफ़िक HTTP हस्ताक्षरों से बॉट और एआई एजेंट ट्रैफ़िक को सत्यापित करने के लिए Thibault Meunier और Mari Galicer का प्रारंभिक प्रस्ताव प्रकाशित किया। [11]
- 2025-07-01: Cloudflare ने HTTP संदेश हस्ताक्षरों को अपने Verified Bots Program में शामिल किया। [10]
- 2026-03-02: Thibault Meunier और Sandor Major ने draft-meunier-web-bot-auth-architecture और draft-meunier-http-message-signatures-directory का संशोधन 05 प्रकाशित किया। बाद में webbotauth प्रोटोकॉल और डायरेक्टरी के मसौदों ने इनकी जगह ली। [3][6]
- 2026-10-08: Cloudflare ने Ed25519 कुंजी डायरेक्टरियों, अनुरोधों पर हस्ताक्षर और RFC 7239 के Forwarded हेडर के प्रायोगिक समर्थन के बारे में Web Bot Auth के डेवलपर दस्तावेज़ अद्यतन किए। [9]
- 2026-10-29: IETF के webbotauth कार्य समूह ने draft-ietf-webbotauth-httpsig-protocol-01 (स्वचालित ट्रैफ़िक के लिए HTTP संदेश हस्ताक्षर) प्रकाशित किया। [3][4][5]

## स्रोत

1. RFC 9421: HTTP Message Signatures. Internet Engineering Task Force (IETF). प्रकाशित 2024-02. https://www.rfc-editor.org/rfc/rfc9421.txt (जांचा गया 2026-11-23; tier 1: government or public registry)
2. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (जांचा गया 2026-11-23; tier 1: government or public registry)
3. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/documents/ (जांचा गया 2026-11-23; tier 1: government or public registry)
4. draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic. Internet Engineering Task Force (IETF). प्रकाशित 2026-10-29. https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/ (जांचा गया 2026-11-23; tier 1: government or public registry)
5. draft-ietf-webbotauth-httpsig-protocol-01. Internet Engineering Task Force (IETF). प्रकाशित 2026-10-29. https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol (जांचा गया 2026-11-23; tier 1: government or public registry)
6. draft-meunier-http-message-signatures-directory-05 - HTTP Message Signatures Directory. Internet Engineering Task Force (IETF). प्रकाशित 2026-03-02. https://datatracker.ietf.org/doc/draft-meunier-http-message-signatures-directory/ (जांचा गया 2026-11-23; tier 1: government or public registry)
7. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). प्रकाशित 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (जांचा गया 2026-11-23; tier 1: government or public registry)
8. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). प्रकाशित 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (जांचा गया 2026-11-23; tier 1: government or public registry)
9. Web Bot Auth · Cloudflare bot solutions docs. Cloudflare. प्रकाशित 2026-10-08. https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/ (जांचा गया 2026-11-23; tier 3: official site)
10. Message Signatures are now part of our Verified Bots Program, simplifying bot authentication | Cloudflare Blog. The Cloudflare Blog. प्रकाशित 2025-07-01. https://blog.cloudflare.com/verified-bots-with-cryptography/ (जांचा गया 2026-11-23; tier 3: official site)
11. Forget IPs: using cryptography to verify bot and agent traffic | Cloudflare Blog. The Cloudflare Blog. प्रकाशित 2025-05-15. https://blog.cloudflare.com/web-bot-auth/ (जांचा गया 2026-11-23; tier 3: official site)
12. GitHub - cloudflare/web-bot-auth: Sign and verify orchestrated HTTP requests · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/web-bot-auth (जांचा गया 2026-11-23; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Web Bot Auth." संस्करण c927b472, 2026-11-23. https://mimirwiki.com/hi/wiki/web-bot-auth

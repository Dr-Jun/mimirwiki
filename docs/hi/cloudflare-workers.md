---
title: "Cloudflare Workers"
subtitle: "Cloudflare द्वारा संचालित सर्वरलेस एक्ज़ीक्यूशन प्लेटफ़ॉर्म, जो V8 आइसोलेट्स और workerd रनटाइम के माध्यम से JavaScript, TypeScript, Python, Rust और WebAssembly चलाता है"
canonical_url: https://mimirwiki.com/hi/wiki/cloudflare-workers
language: hi
page_class: entity
revision_sha256: 5a3c3cb794c0ca2dad7c2e52e37c9c1eade2909bac0bb21c0dcfc4fac74da4c7
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/hi/wiki/cloudflare-workers.md
  txt: https://mimirwiki.com/hi/wiki/cloudflare-workers.txt
  json: https://mimirwiki.com/hi/wiki/cloudflare-workers.json
  jsonld: https://mimirwiki.com/hi/wiki/cloudflare-workers.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-workers
  ko: https://mimirwiki.com/ko/wiki/cloudflare-workers
  ja: https://mimirwiki.com/ja/wiki/cloudflare-workers
  zh: https://mimirwiki.com/zh/wiki/cloudflare-workers
  es: https://mimirwiki.com/es/wiki/cloudflare-workers
  de: https://mimirwiki.com/de/wiki/cloudflare-workers
  fr: https://mimirwiki.com/fr/wiki/cloudflare-workers
  pt: https://mimirwiki.com/pt/wiki/cloudflare-workers
  ru: https://mimirwiki.com/ru/wiki/cloudflare-workers
  it: https://mimirwiki.com/it/wiki/cloudflare-workers
  ar: https://mimirwiki.com/ar/wiki/cloudflare-workers
---

# Cloudflare Workers

> Cloudflare Workers, Cloudflare का एक सर्वरलेस कंप्यूट प्लेटफ़ॉर्म है, जो V8 आइसोलेट्स और workerd रनटाइम का उपयोग करते हुए अपने वैश्विक नेटवर्क पर JavaScript, TypeScript, Python, Rust और WebAssembly चलाता है। 2017 में घोषित इस प्लेटफ़ॉर्म में वेब मानक APIs, Node.js संगतता और storage bindings उपलब्ध हैं। 2026-11-23 तक, Cloudflare Workers Free और $5 प्रति माह से शुरू होने वाला Workers Paid प्लान प्रदान करता है।

Cloudflare Workers, Cloudflare, Inc. द्वारा संचालित एक सर्वरलेस कंप्यूट प्लेटफ़ॉर्म है, जो V8 आइसोलेट्स और ओपन-सोर्स workerd रनटाइम का उपयोग करते हुए Cloudflare के वैश्विक नेटवर्क पर डेवलपर के एप्लिकेशन चलाता है। 29 सितंबर 2017 को घोषित इस प्लेटफ़ॉर्म पर JavaScript, TypeScript, Python, Rust और WebAssembly (Wasm) वर्कलोड चलते हैं, और इसमें वेब प्लेटफ़ॉर्म APIs के साथ Node.js APIs का एक ऐसा उपसमूह उपलब्ध है जो मूल रूप से लागू किया गया है। Cloudflare ने 27 सितंबर 2022 को workerd जारी किया, जो Cloudflare Workers के पीछे का JavaScript और WebAssembly सर्वर रनटाइम है और Apache-2.0 लाइसेंस के अंतर्गत उपलब्ध है। 2026-11-23 तक, Cloudflare प्रतिदिन 100,000 अनुरोधों तक सीमित Workers Free प्लान और Standard usage model के अंतर्गत $5 USD प्रति माह से शुरू होने वाला Workers Paid प्लान प्रदान करता है, जिसमें कोई egress या bandwidth शुल्क नहीं लगता।

**अन्य नाम:** वर्कर्स (Workers), CF वर्कर्स (CF Workers), workerd

## मुख्य तथ्य

- **डेवलपर:** Cloudflare, Inc. [2]
- **निष्पादन मॉडल:** Cloudflare के वैश्विक नेटवर्क पर V8 आइसोलेट्स [6]
- **ओपन-सोर्स रनटाइम:** workerd (Apache-2.0 लाइसेंस) [10]
- **Workers Free सीमा:** प्रतिदिन 100,000 अनुरोध, प्रति इन्वोकेशन 10 ms CPU समय (स्थिति 2026-11-23) [4]
- **Workers Paid मूल्य:** न्यूनतम $5 USD प्रति माह (10 मिलियन अनुरोध और 30 मिलियन CPU ms शामिल) (स्थिति 2026-11-23) [4]

## बुनियादी जानकारी

- **डेवलपर:** Cloudflare, Inc. (SEC CIK 0001477333) [2]
- **प्रारंभिक घोषणा:** 29 सितंबर 2017 [12]
- **एक्ज़ीक्यूशन इंजन:** V8 JavaScript इंजन (आइसोलेट्स) [6]
- **ओपन-सोर्स रनटाइम:** workerd (Apache-2.0 लाइसेंस, बीटा घोषणा 27 सितंबर 2022) [11]
- **प्रथम-श्रेणी भाषाएँ:** JavaScript, TypeScript, Python, Rust (स्थिति 2026-11-23) [7]
- **WebAssembly भाषाएँ:** WebAssembly (Wasm) लक्ष्य, जिनमें C, C++, Kotlin और Go शामिल हैं (स्थिति 2026-11-23) [7]
- **Node.js संगतता:** 2026-08-04 या उसके बाद की compatibility dates के लिए डिफ़ॉल्ट रूप से सक्षम (स्थिति 2026-11-23) [9]
- **Workers Free प्लान:** प्रतिदिन 100,000 अनुरोध; प्रति इन्वोकेशन 10 ms CPU समय (स्थिति 2026-11-23) [4]
- **Workers Paid प्लान:** न्यूनतम $5 USD प्रति माह; 10 मिलियन अनुरोध और 30 मिलियन CPU ms शामिल; कोई egress शुल्क नहीं (स्थिति 2026-11-23) [4]
- **प्रति आइसोलेट मेमोरी:** 128 MB (JavaScript heap और WebAssembly आवंटन) (स्थिति 2026-11-23) [5]
- **Worker आकार और स्टार्टअप:** 64 MiB असंपीड़ित बंडल; 1 सेकंड की स्टार्टअप समय सीमा (स्थिति 2026-11-23) [5]
- **अधिकतम CPU समय (Paid):** प्रति HTTP अनुरोध 5 मिनट (डिफ़ॉल्ट 30 सेकंड); प्रति घंटे या उससे अधिक अंतराल वाले Cron Triggers के लिए 15 मिनट (स्थिति 2026-11-23) [5]

## Cloudflare Workers V8 आइसोलेट आर्किटेक्चर और workerd रनटाइम

Cloudflare Workers उपयोगकर्ता के एप्लिकेशन को [Cloudflare](https://mimirwiki.com/hi/wiki/cloudflare) के वैश्विक वितरित सर्वर नेटवर्क पर V8 JavaScript इंजन के ऊपर चलाता है।[6] हर सर्वर पर Workers रनटाइम के इंस्टेंस चलते हैं, और हर रनटाइम इंस्टेंस में सैकड़ों या हज़ारों V8 आइसोलेट्स होते हैं, जो अलग मेमोरी सैंडबॉक्स वाले हल्के एक्ज़ीक्यूशन कंटेक्स्ट हैं।[6] रनटाइम हर कंटेनर के लिए एक V8 होस्ट प्रोसेस शुरू करता है और उपयोगकर्ता स्क्रिप्ट्स को उसी प्रोसेस के भीतर आइसोलेट्स में चलाता है, जबकि कंटेनर-आधारित सर्वरलेस आर्किटेक्चर हर फ़ंक्शन के लिए अलग भाषा रनटाइम प्रोसेस या वर्चुअल मशीन शुरू करते हैं।[6] Cloudflare के दस्तावेज़ों के अनुसार, V8 आइसोलेट कंटेनर या वर्चुअल मशीन में चल रही Node.js प्रोसेस की तुलना में लगभग सौ गुना तेज़ शुरू होता है और स्टार्टअप पर उसकी तुलना में एक क्रम कम मेमोरी लेता है।[6]

`*.workers.dev` सबडोमेन या Cloudflare द्वारा प्रबंधित डोमेन पर आने वाले अनुरोध ES modules सिंटैक्स में निर्यात किए गए Worker के `fetch(request, env, ctx)` हैंडलर को चलाते हैं, और यह एक `Response` ऑब्जेक्ट लौटाता है।[6] हर Worker इंस्टेंस, असिंक्रोनस I/O की प्रतीक्षा करने वाले समवर्ती अनुरोधों सहित, एकल-थ्रेड इवेंट लूप पर अनुरोध संसाधित करता है।[6] जब होस्ट संसाधन सीमित हों, Worker संसाधन सीमा तक पहुँच जाए, या कोड संदिग्ध सैंडबॉक्स-एस्केप व्यवहार दिखाए, तब आइसोलेट्स हटाए जा सकते हैं।[6] चूँकि यह गारंटी नहीं है कि दो अनुरोध एक ही Worker इंस्टेंस तक पहुँचेंगे, Cloudflare ग्लोबल स्कोप में परिवर्तनशील स्टेट रखने की सलाह नहीं देता।[6]

Cloudflare Workers को शक्ति देने वाला ओपन-सोर्स सर्वर रनटाइम `workerd` है (उच्चारण “वर्कर-डी”), जो GitHub पर Apache-2.0 लाइसेंस के अंतर्गत प्रकाशित है।[10][11] डेवलपर `workerd` का उपयोग Workers-संगत एप्लिकेशन को स्वयं होस्ट करने, स्थानीय विकास और परीक्षण वातावरण चलाने, या प्रोग्रामेबल फ़ॉरवर्ड या रिवर्स HTTP प्रॉक्सी संचालित करने के लिए करते हैं।[10] Cloudflare `workerd` के लिए छह डिज़ाइन सिद्धांत दस्तावेज़ित करता है:[10]

- सर्वर-फ़र्स्ट डिज़ाइन, जो विशेष रूप से सर्वर वर्कलोड को लक्ष्य करता है और CLI तथा GUI वातावरण को बाहर रखता है।[10]
- मानक-आधारित अंतर्निहित APIs, जो `fetch()` जैसी वेब प्लेटफ़ॉर्म विनिर्देशों के अनुरूप हैं।[10]
- Nanoservices, जो स्वतंत्र रूप से तैनात होने वाले घटकों को एक ही थ्रेड और प्रोसेस के भीतर एक-दूसरे को कॉल करने देते हैं।[10]
- क्लस्टर मशीनों पर समरूप तैनाती, जिससे लोड बैलेंसिंग सरल होती है।[10]
- Capability bindings, जो स्पष्ट संदर्भों के माध्यम से सेवाओं और बाहरी संसाधनों को जोड़ते हैं और सर्वर-साइड request forgery (SSRF) का जोखिम कम करते हैं।[10]
- तिथि-आधारित पश्चगामी संगतता, जिसमें हर `workerd` संस्करण पहचानकर्ता उस अधिकतम compatibility date से मेल खाता है जिसे वह समर्थित करता है, ताकि पुरानी compatibility dates के लिए ऐतिहासिक API व्यवहार बना रहे।[10]

`workerd` Bazel से बनता है और Linux तथा macOS (`x86-64` और `arm64`) के साथ Windows (`x86-64`) पर परीक्षित है।[10] इसका मूल कॉन्फ़िगरेशन Cap'n Proto टेक्स्ट फ़ॉर्मेट में है, और `workerd serve wrangler.jsonc` `esbuild` से बंडल की गई Wrangler कॉन्फ़िगरेशन भी लोड करता है।[10] 2026-11-25 तक, `cloudflare/workerd` GitHub रिपॉज़िटरी में 9.3k स्टार, 846 फ़ोर्क और 14,147 कमिट दर्ज थे।[10] Cloudflare चेतावनी देता है कि अकेला `workerd` कार्यान्वयन बग के विरुद्ध एकमात्र कठोर सैंडबॉक्स के रूप में उपयुक्त नहीं है और असुरक्षित कोड के लिए बाहरी वर्चुअल मशीन या सैंडबॉक्स आवश्यक है, जबकि होस्ट की गई Cloudflare Workers सेवा अतिरिक्त डिफ़ेंस-इन-डेप्थ परतें लागू करती है।[10]

## Cloudflare Workers रनटाइम APIs, वेब मानक और Node.js संगतता

Cloudflare Workers वेब प्लेटफ़ॉर्म APIs लागू करता है, ताकि एप्लिकेशन कोड ब्राउज़रों और सर्वर रनटाइमों में JavaScript वेब मानकों का पालन कर सके।[8] इसके अंतर्गत आने वाले अंतर्निहित रनटाइम APIs में Fetch, Request, Response, Headers, Cache, Streams (`ReadableStream`, `WritableStream` और `TransformStream`), Web Crypto, WebSockets, TCP sockets, Encoding, EventSource, MessageChannel, Performance और timers, Scheduler, HTMLRewriter, Remote-procedure call (RPC), Context (`ctx`), Bindings (`env`), तथा Fetch, Scheduled, Queue, Email, Alarm, Tail और Connect इवेंट्स के लिए इवेंट हैंडलर शामिल हैं।[8]

Cloudflare का रनटाइम API दस्तावेज़ बताता है कि Workers WinterCG JavaScript रनटाइमों में अंतरसंचालनीयता के लिए वेब प्लेटफ़ॉर्म APIs का पुनः उपयोग करते हैं।[8] व्यापक मानक पारिस्थितिकी में, Ecma International की Technical Committee 55, जिसे WinterTC (Technical Committee on Web-interoperable Server Runtimes) कहा जाता है, सर्वर-साइड JavaScript रनटाइमों के लिए वेब के साथ साझा किए जाने वाले न्यूनतम सामान्य API को मानकीकृत करती है, वेब API विनिर्देशों पर WHATWG और W3C के साथ सहयोग करती है, और अंतरसंचालनीय सर्वर-साइड APIs के मानक प्रकाशित करती है।[1]

Node.js लाइब्रेरी पर निर्भर npm पैकेज चलाने के लिए Cloudflare Workers Node.js APIs का एक उपसमूह दो तरीकों से उपलब्ध कराता है: Node.js के Current रिलीज़ को लक्ष्य करने वाले मूल अंतर्निहित कार्यान्वयन, और Wrangler द्वारा `unenv` के माध्यम से इंजेक्ट किए गए polyfill shims, जिनके असमर्थित मेथड या तो कोई कार्रवाई नहीं करते या त्रुटि फेंकते हैं।[9] रनटाइम व्यवहार Worker की compatibility date और compatibility flags से नियंत्रित होता है।[8][9] 2026-08-04 या उसके बाद की compatibility dates के लिए Cloudflare Workers `nodejs_compat` और `nodejs_compat_v2` दोनों डिफ़ॉल्ट रूप से सक्षम करता है, जबकि जो प्रोजेक्ट इससे बाहर निकलना चाहते हैं वे `no_nodejs_compat` और `no_nodejs_compat_v2` जोड़ते हैं।[9] 2024-09-23 से 2026-08-03 तक की compatibility dates `nodejs_compat` flag के माध्यम से सक्षम होती हैं, जो स्वचालित `unenv` polyfill इंजेक्शन भी सक्षम करता है; अलग `nodejs_als` flag अकेले `AsyncLocalStorage` को सक्षम करता है।[9]

2026-11-23 तक, Cloudflare निम्नलिखित Node.js रनटाइम संगतता कवरेज दस्तावेज़ित करता है:[9]

- मूल रूप से समर्थित मॉड्यूल: `assert`, `AsyncLocalStorage`, `Buffer`, `crypto`, Debugger (Chrome DevTools एकीकरण के माध्यम से), Diagnostics Channel, Errors, `EventEmitter`, `fs`, Globals, `http`, `https`, `net`, `path`, `process`, Punycode (अप्रचलित), Query strings, `stream`, `StringDecoder`, `timers`, `url`, `util`, Web Crypto API, Web Streams API और `zlib`।[9]
- आंशिक रूप से समर्थित मॉड्यूल: Console, `dns`, Module, OS, Performance hooks, Test runner और `tls` (TLS/SSL)।[9]
- गैर-कार्यात्मक, केवल-import स्टब मॉड्यूल, जो compatibility date के अनुसार `nodejs_compat` के साथ सक्षम होते हैं: `node:http2` (2025-09-01), `node:vm` (2025-10-01), `node:cluster`, `node:domain`, `node:trace_events` और `node:wasi` (2025-12-04), `node:_stream_wrap`, `node:dgram`, `node:inspector` और `node:sqlite` (2026-01-29), तथा `node:child_process`, `node:readline`, `node:repl`, `node:tty`, `node:v8` और `node:worker_threads` (2026-03-17)।[9]

## Cloudflare Workers भाषाएँ, डेवलपर टूलिंग और प्लेटफ़ॉर्म बाइंडिंग

Cloudflare Workers कई प्रोग्रामिंग भाषाओं, स्थानीय विकास टूल, वेब फ़्रेमवर्क और Cloudflare प्लेटफ़ॉर्म सेवाओं की सीधी बाइंडिंग का समर्थन करता है।[3][7] 2026-11-23 तक, प्लेटफ़ॉर्म चार भाषाओं के लिए प्रथम-श्रेणी समर्थन सूचीबद्ध करता है: JavaScript, TypeScript, Python (Python Workers के माध्यम से) और Rust (दस्तावेज़ नेविगेशन में Beta के रूप में चिह्नित)।[3][7] WebAssembly (Wasm) बाइनरी समर्थन के माध्यम से डेवलपर Wasm में कंपाइल की गई भाषाओं में लिखे Workers भी तैनात कर सकते हैं, जिनमें C, C++, Kotlin और Go शामिल हैं।[7]

डेवलपर Wrangler CLI, Cloudflare Vite Plugin, Miniflare, Vitest एकीकरण और Workers Builds (GitHub और GitLab एकीकरण के साथ) के माध्यम से अंतर्निहित CI/CD, या GitHub Actions और GitLab CI/CD जैसी बाहरी पाइपलाइनों का उपयोग करके Workers बनाते, परीक्षण करते और तैनात करते हैं।[3] Cloudflare React, Vue, SvelteKit, Next.js (OpenNext adapter के साथ), Astro, React Router, Remix 3, Nuxt, Angular, Hono, TanStack Start, Qwik, Solid, FastAPI और Flask सहित वेब और API फ़्रेमवर्क के लिए फ़्रेमवर्क गाइड प्रकाशित करता है।[3] स्थैतिक फ्रंट-एंड एसेट्स सीधे Cloudflare के [content delivery network](https://mimirwiki.com/hi/wiki/content-delivery-network) से परोसे जा सकते हैं और Worker लॉजिक के साथ कैश किए जा सकते हैं, तथा Smart Placement बाहरी डेटा स्टोर की ओर बैक-एंड अनुरोध रूटिंग को अनुकूलित करता है।[3] 2026-11-23 तक, Cloudflare Workers दस्तावेज़ एक [llms.txt](https://mimirwiki.com/hi/wiki/llms-txt) इंडेक्स, `llms-full.txt`, हर पेज का [Markdown](https://mimirwiki.com/hi/wiki/markdown) दृश्य और Cloudflare के [Model Context Protocol](https://mimirwiki.com/hi/wiki/model-context-protocol) सर्वरों के लिंक भी प्रकाशित करता है।[3]

[SEC EDGAR](https://mimirwiki.com/hi/wiki/sec-edgar) पर Cloudflare की वित्तीय वर्ष 2025 की फ़ाइलिंग में Cloudflare Workers, Cloudflare Workers for Platforms (एक बहु-किरायेदार प्रबंधित एक्ज़ीक्यूशन वातावरण, जहाँ प्लेटफ़ॉर्म ग्राहक अंतिम-उपयोगकर्ता कोड चलाते हैं) और Cloudflare Pages को Compute डेवलपर समाधानों के अंतर्गत वर्गीकृत किया गया है।[2] Workers स्पष्ट `env` bindings के माध्यम से स्टोरेज, कंप्यूट, AI और मीडिया सेवाओं से जुड़ते हैं:[2][3]

- स्टोरेज और डेटाबेस: Durable Objects (स्टेटफ़ुल रियल-टाइम समन्वय), D1 (सर्वरलेस SQL डेटाबेस), Workers KV (एज-कैश्ड रीड्स वाला वैश्विक वितरित की-वैल्यू स्टोरेज), Queues (बिना egress शुल्क वाली असिंक्रोनस मैसेज क्यू), Hyperdrive (बाहरी डेटाबेस के लिए कनेक्शन पूलिंग, रूटिंग अनुकूलन और क्वेरी कैशिंग) और R2 (बिना egress शुल्क वाला ऑब्जेक्ट स्टोरेज)।[2][3]
- कंप्यूट और AI: Workers AI (सर्वरलेस GPU पर मशीन लर्निंग इन्फ़रेंस), Workflows (स्वचालित पुनः प्रयास के साथ टिकाऊ बहु-चरणीय निष्पादन), Vectorize (एम्बेडिंग और सिमेंटिक खोज के लिए वेक्टर डेटाबेस), Browser Run (प्रोग्रामेटिक सर्वरलेस ब्राउज़र इंस्टेंस), Service bindings (Workers के बीच HTTP और `WorkerEntrypoint` RPC कॉल), Dynamic Worker Loaders और Workers for Platforms Dispatcher।[2][3]
- मीडिया और परिचालन बाइंडिंग: Cache, Images, Stream, Media Transformations, Assets, Analytics Engine, Rate Limiting, Secrets, Secrets Store (Beta), mTLS certificates और environment variables।[3]

## Cloudflare Workers प्लान और मूल्य निर्धारण

Cloudflare Workers Workers Free प्लान, $5 USD मासिक न्यूनतम खाता शुल्क वाला Workers Paid प्लान और अनुबंध-आधारित Workers Enterprise खातों पर उपलब्ध है।[4] खाते डिफ़ॉल्ट रूप से Workers Free पर होते हैं, जो Workers, Pages Functions, Workers KV और Hyperdrive के लिए दैनिक उपयोग सीमाएँ प्रदान करता है।[4] Workers Paid Standard usage model का उपयोग करता है, Workers, Pages Functions, Workers KV, Hyperdrive और Durable Objects को कवर करने वाले मासिक आवंटन देता है, और डेटा ट्रांसफ़र (egress) या bandwidth पर कोई अतिरिक्त शुल्क नहीं लगाता।[4] सभी Pages Functions वही बिलिंग नियम मानते हैं जो Workers पर लागू होते हैं।[4] Legacy usage models (Workers Unbound और Workers Bundled) कुछ पुराने कॉन्फ़िगरेशन में अब भी मौजूद हैं, जबकि Cloudflare ने 1 मार्च 2024 को Bundled Workers को Standard मूल्य निर्धारण में स्थानांतरित किया और स्थानांतरित Bundled Workers पर स्वचालित 50-मिलीसेकंड CPU सीमा लागू की।[4]

2026-11-23 तक, Cloudflare Free और Paid (Standard) स्तरों के अंतर्गत निम्नलिखित Workers compute मूल्य प्रकाशित करता है:[4]

| मीट्रिक | Workers Free | Workers Paid (Standard) |
| --- | --- | --- |
| आधार सदस्यता | $0 | न्यूनतम $5 USD प्रति माह |
| इनबाउंड अनुरोध | प्रतिदिन 100,000 | 10 मिलियन प्रति माह शामिल, फिर हर अतिरिक्त मिलियन पर $0.30 |
| अवधि (वॉल-क्लॉक समय) | कोई शुल्क नहीं | कोई शुल्क नहीं और कोई सीमा नहीं |
| CPU समय | प्रति इन्वोकेशन 10 ms | 30 मिलियन CPU ms प्रति माह शामिल, फिर हर अतिरिक्त मिलियन CPU ms पर $0.02 |
| प्रति इन्वोकेशन अधिकतम CPU समय | 10 ms | HTTP के लिए 5 मिनट (डिफ़ॉल्ट 30 सेकंड); प्रति घंटे या उससे अधिक अंतराल वाले Cron Triggers के लिए 15 मिनट |
| स्थैतिक एसेट अनुरोध | मुफ़्त और असीमित | मुफ़्त और असीमित |

Cloudflare Worker द्वारा शुरू किए गए आउटबाउंड subrequests पर शुल्क नहीं लेता।[4] WebSocket कनेक्शन प्रारंभिक Upgrade handshake पर एक अनुरोध के रूप में गिने जाते हैं, जबकि रूट किए गए संदेशों पर प्रति-संदेश अनुरोध शुल्क नहीं लगता।[4] जब Workers Caching सक्षम होता है, तो कैश हिट्स (स्थैतिक एसेट और Worker-से-Worker कॉल सहित) प्रति-अनुरोध दर पर बिल होते हैं, और CPU समय केवल तब बिल होता है जब Worker कैश मिस या बाईपास पर चलता है।[4] खाता स्वामी Workers spending limit कॉन्फ़िगर कर सकते हैं, जो भत्ते के बाद के अनुरोध और CPU शुल्क एक चुनी हुई सीमा पार करने पर नए इन्वोकेशन रोक देती है (इसमें $5 सदस्यता शुल्क शामिल नहीं है), या गैर-अवरोधक ईमेल अलर्ट कॉन्फ़िगर कर सकते हैं।[4]

Cloudflare का Workers मूल्य निर्धारण पृष्ठ 2026-11-23 तक संबंधित डेवलपर सेवाओं के भत्ते और अतिरिक्त दरें भी सूचीबद्ध करता है:[4]

| सेवा और मीट्रिक | Workers Free | Workers Paid |
| --- | --- | --- |
| Workers Logs इवेंट लिखे गए | प्रतिदिन 200,000 (3-दिन की अवधारण) | 20 मिलियन प्रति माह शामिल, फिर हर मिलियन पर $0.60 (7-दिन की अवधारण) |
| Workers Trace Events Logpush | उपलब्ध नहीं | 10 मिलियन अनुरोध प्रति माह शामिल, फिर हर मिलियन पर $0.05 |
| Workers KV कुंजियाँ पढ़ी गईं | प्रतिदिन 100,000 | 10 मिलियन प्रति माह शामिल, फिर हर मिलियन पर $0.50 |
| Workers KV कुंजियाँ लिखी, हटाई या सूचीबद्ध की गईं | हर एक के लिए प्रतिदिन 1,000 | 1 मिलियन प्रति माह शामिल, फिर हर मिलियन पर $5.00 (प्रत्येक के लिए) |
| Workers KV स्टोरेज और नेमस्पेस | 1 GB; 1,000 नेमस्पेस | 1 GB (+$0.50/GB-माह); पहले 1,000 नेमस्पेस (+$0.10/अतिरिक्त नेमस्पेस/माह) |
| Hyperdrive डेटाबेस क्वेरी | प्रतिदिन 100,000 | असीमित |
| Queues मानक ऑपरेशन (हर 64 KB मैसेज चंक पर) | प्रतिदिन 10,000 (24-घंटे की अवधारण; 10,000 queues) | 1 मिलियन प्रति माह (+$0.40/मिलियन; डिफ़ॉल्ट 4 दिन, 14 दिन तक अवधारण; पहली 10,000 queues शामिल, +$0.10/अतिरिक्त queue/माह) |
| Workflows चरण और स्टोरेज | प्रतिदिन 3,000 चरण; 1 GB-माह (अनुरोध Workers के साथ साझा) | 500,000 चरण प्रति माह (+$0.80 प्रति 100,000); 1 GB-माह (+$0.20/GB-माह) |
| D1 पंक्तियाँ पढ़ी गईं | प्रतिदिन 5 मिलियन | 25 बिलियन प्रति माह शामिल, फिर हर मिलियन पर $0.001 |
| D1 पंक्तियाँ लिखी गईं | प्रतिदिन 100,000 | 50 मिलियन प्रति माह शामिल, फिर हर मिलियन पर $1.00 |
| D1 स्टोरेज और डेटाबेस | कुल 5 GB; 10 डेटाबेस | 5 GB (+$0.75/GB-माह); 100,000 डेटाबेस (+$0.10/अतिरिक्त डेटाबेस/माह) |

Cloudflare बताता है कि Workers Logs 1 दिसंबर 2026 से Cloudflare Observability मूल्य निर्धारण में स्थानांतरित होंगे, और Workflows चरण व स्टोरेज बिलिंग Workflows billing changelog में घोषित तिथि से शुरू होगी।[4] Queues हर 64 KB चंक में प्रति व्यक्तिगत संदेश ऑपरेशन मापता है (1 KB को 1,000 बाइट माना जाता है, जिसमें लगभग 100 बाइट आंतरिक मेटाडेटा शामिल है), इसलिए सामान्य डिलीवरी में तीन ऑपरेशन (लिखना, पढ़ना और हटाना) लगते हैं, और कोई egress शुल्क नहीं है।[4]

## Cloudflare Workers परिचालन और संसाधन सीमाएँ

Cloudflare Workers Workers Free और Workers Paid, दोनों प्लान पर खाता, निष्पादन, नेटवर्क और डिप्लॉयमेंट सीमाएँ लागू करता है।[5] 2026-11-23 तक, Cloudflare निम्नलिखित मुख्य खाता और प्लेटफ़ॉर्म सीमाएँ सूचीबद्ध करता है:[5]

| सीमा | Workers Free | Workers Paid |
| --- | --- | --- |
| दैनिक अनुरोध | प्रतिदिन 100,000 (00:00 UTC पर रीसेट) | कोई सीमा नहीं |
| प्रति HTTP अनुरोध CPU समय | 10 ms | 5 मिनट (डिफ़ॉल्ट 30 सेकंड) |
| प्रति Cron Trigger CPU समय | 10 ms | 5 मिनट (1 घंटे से कम अंतराल); 15 मिनट (1 घंटे या उससे अधिक अंतराल) |
| प्रति आइसोलेट मेमोरी | 128 MB | 128 MB |
| प्रति इन्वोकेशन subrequests | 50 (आंतरिक सेवाओं के लिए 1,000) | 10,000 (10 मिलियन तक कॉन्फ़िगर योग्य) |
| हेडर की प्रतीक्षा करने वाले एक साथ आउटगोइंग कनेक्शन | 6 | 6 |
| प्रति Worker environment variables (secrets और text) | 64 (हर एक 5 KB) | 128 (हर एक 5 KB) |
| Worker बंडल आकार (असंपीड़ित) | 64 MiB | 64 MiB |
| Worker स्टार्टअप समय (ग्लोबल स्कोप) | 1 सेकंड | 1 सेकंड |
| प्रति खाता Workers | 100 | 500 |
| संस्करण अवधारण | 30 दिन (नवीनतम 100 रखे जाते हैं) | 30 दिन (नवीनतम 100 रखे जाते हैं) |
| प्रति खाता Cron Triggers | 5 | 1,000 |
| प्रति Worker संस्करण स्थैतिक एसेट फ़ाइलें | 20,000 (हर फ़ाइल 25 MiB) | 100,000 (हर फ़ाइल 25 MiB) |

CPU समय केवल सक्रिय स्क्रिप्ट निष्पादन को गिनता है और `fetch()`, KV रीड या डेटाबेस क्वेरी जैसे नेटवर्क I/O की प्रतीक्षा में बिताए समय को शामिल नहीं करता।[5] Cloudflare बताता है कि औसत Worker प्रति अनुरोध लगभग 2.2 ms CPU समय खपत करता है, जबकि प्रमाणीकरण, सर्वर-साइड रेंडरिंग या बड़े पेलोड पार्सिंग वाले भारी वर्कलोड आमतौर पर 10-20 ms लेते हैं।[5] Workers Free की दैनिक अनुरोध सीमा पार होने पर Error 1027 आता है (रूट को fail open पर कॉन्फ़िगर किया जा सकता है, जिससे Worker बायपास हो, या fail closed पर, जिससे त्रुटि पृष्ठ लौटे)।[5] CPU या मेमोरी सीमा पार होने पर Error 1102 लौटता है (analytics और Logpush में `exceededCpu` या `exceededMemory`), और 1-सेकंड की ग्लोबल-स्कोप स्टार्टअप सीमा पार होने पर त्रुटि कोड 10021 के साथ डिप्लॉयमेंट अस्वीकार होता है।[5]

128 MB मेमोरी सीमा पूरे आइसोलेट में JavaScript heap और WebAssembly आवंटन दोनों को कवर करती है, और एक आइसोलेट कई समवर्ती अनुरोध संभाल सकता है।[5] जब कोई आइसोलेट 128 MB से अधिक हो जाता है, तो रनटाइम चल रहे अनुरोधों को पूरा होने देता है और नए अनुरोध एक नए आइसोलेट को भेजता है, तथा अत्यधिक लोड में ही आने वाले अनुरोध रद्द करता है।[5] HTTP-ट्रिगर्ड Workers की तब तक कोई कठोर वॉल-क्लॉक अवधि सीमा नहीं होती जब तक क्लाइंट जुड़ा रहे, और `ctx.waitUntil()` प्रतिक्रिया पूरी होने या क्लाइंट डिस्कनेक्ट होने के बाद निष्पादन को 30 सेकंड तक बढ़ा सकता है; Cron Triggers, Durable Object Alarms और Queue Consumers की वॉल-क्लॉक अवधि 15 मिनट तक सीमित है।[5] नियमित रनटाइम अपडेट के दौरान, पिछले रनटाइम संस्करण पर चल रही प्रक्रियाओं को मौजूदा स्ट्रीमिंग HTTP प्रतिक्रियाओं और WebSockets को खाली होने के लिए 20 मिनट तक का समय मिलता है।[5]

हर शीर्ष-स्तरीय अनुरोध (Service bindings के माध्यम से आमंत्रित Workers सहित) हेडर की प्रतीक्षा करने वाले छह एक साथ आउटबाउंड कनेक्शन तक की अनुमति देता है, जो `fetch()`, KV, Cache, R2, Queues, TCP `connect()` और आउटबाउंड WebSockets में फैले हैं; अतिरिक्त कनेक्शन हेडर आने तक कतार में रहते हैं।[5] अनुरोध और प्रतिक्रिया सीमाएँ URL को 16 KB और कुल अनुरोध या प्रतिक्रिया हेडर को हर एक 128 KB तक सीमित करती हैं, और प्रतिक्रिया बॉडी आकार पर कोई लागू सीमा नहीं है (CDN कैश सीमाओं के अधीन, जो Free, Pro और Business प्लान पर 512 MB और Enterprise पर 5 GB हैं)।[5] इनबाउंड अनुरोध बॉडी सीमाएँ डोमेन के Cloudflare प्लान से तय होती हैं: Free और Pro पर 100 MB, Business पर 200 MB, और Enterprise पर स्व-सेवा के रूप में 5 GB तक (सीमा पार होने पर HTTP 413), जबकि Durable Objects या Containers से भेजी गई आउटबाउंड HTTP बॉडी डिफ़ॉल्ट रूप से 100 MiB होती है।[5] रूटिंग सीमाएँ प्रति ज़ोन 1,000 रूट (`wrangler dev --remote` या Quick Editor सत्रों के दौरान 50), प्रति ज़ोन 100 कस्टम डोमेन और प्रति Worker 1,000 रूटेड ज़ोन तक अनुमत हैं।[5] जिन बहु-किरायेदार प्लेटफ़ॉर्म को 500 से अधिक Workers चाहिए, वे Workers for Platforms का उपयोग कर सकते हैं, जो असीमित संख्या में उपयोगकर्ता Workers का समर्थन करता है।[5]

## Cloudflare Workers इतिहास और परिचालन खुलासे

Cloudflare Workers की शुरुआत 29 सितंबर 2017 को Birthday Week के दौरान Cloudflare Blog पर हुई, जिसका उद्देश्य JavaScript Service Workers को Cloudflare के नेटवर्क एज पर चलाना था।[12] 13 मार्च 2018 की तारीख वाला एक अपडेट बाद में उस लॉन्च घोषणा में जोड़ा गया, जिसमें प्लेटफ़ॉर्म की उपलब्धता दर्ज की गई।[12] लॉन्च के पाँच साल बाद, 27 सितंबर 2022 को, Cloudflare ने `workerd` के पहले बीटा रिलीज़ की घोषणा की और Cloudflare Workers के पीछे के JavaScript और WebAssembly रनटाइम कोड को Apache-2.0 लाइसेंस के अंतर्गत ओपन-सोर्स सॉफ़्टवेयर के रूप में जारी किया।[11]

1 मार्च 2024 को, Cloudflare ने खातों को लेगसी Bundled मूल्य निर्धारण से Standard usage model में स्थानांतरित किया।[4] compatibility date 2024-09-23 से, `nodejs_compat` सक्षम करने पर Wrangler स्वचालित रूप से `unenv` polyfills इंजेक्ट करने लगा।[9] `node:http2`, `node:vm`, `node:sqlite`, `node:child_process` और `node:worker_threads` जैसे Node.js मॉड्यूल के केवल-import स्टब 2025-09-01 से 2026-03-17 तक की compatibility dates पर `nodejs_compat` के साथ सक्षम थे, और 2026-08-04 या उसके बाद की compatibility dates के लिए Workers `nodejs_compat` और `nodejs_compat_v2` दोनों डिफ़ॉल्ट रूप से सक्षम करते हैं।[9] Cloudflare ने Workers Logs को 1 दिसंबर 2026 से Cloudflare Observability मूल्य निर्धारण अपनाने के लिए भी निर्धारित किया है।[4]

[SEC EDGAR](https://mimirwiki.com/hi/wiki/sec-edgar) पर [Cloudflare](https://mimirwiki.com/hi/wiki/cloudflare) की वित्तीय वर्ष 2025 की फ़ाइलिंग में कंपनी कहती है कि उसके developer समाधानों, जिनमें Cloudflare Workers शामिल हैं, के ग्राहक उपयोग ने स्टोरेज और कंप्यूट में उसके लिए एक नया बाज़ार खोला है, और उसका मानना है कि वह स्टोरेज और कंप्यूट वर्कलोड के लिए सार्वजनिक क्लाउड विक्रेताओं के साथ बढ़ती प्रतिस्पर्धा कर रही है।[2] उसी फ़ाइलिंग के जोखिम खुलासों में, Cloudflare ने जून 2025 में एक परिचालन घटना की सूचना दी, जिसमें Workers KV सेवा द्वारा उपयोग किया जाने वाला अंतर्निहित तृतीय-पक्ष स्टोरेज इन्फ़्रास्ट्रक्चर विफल हो गया, जिससे कई घंटे की सेवा बाधा उत्पन्न हुई और Cloudflare की कुछ सेवाओं व ग्राहकों पर असर पड़ा।[2] Cloudflare ने कहा कि जून 2025 की इस बाधा का उसके व्यवसाय, परिचालन परिणामों या वित्तीय स्थिति पर कोई भौतिक प्रभाव नहीं पड़ा।[2]

## अक्सर पूछे जाने वाले प्रश्न

### Cloudflare Workers V8 आइसोलेट्स का उपयोग करके कोड कैसे चलाता है?

Cloudflare Workers साझा ऑपरेटिंग सिस्टम प्रक्रियाओं के भीतर V8 JavaScript इंजन चलाता है और हर उपयोगकर्ता एप्लिकेशन के लिए अलग मेमोरी वाला एक हल्का V8 आइसोलेट आवंटित करता है। एक रनटाइम इंस्टेंस सैकड़ों या हज़ारों आइसोलेट्स चलाता है और उनके बीच स्विच करता है, और कंटेनर के लिए रनटाइम प्रक्रिया की स्टार्टअप लागत एक बार ही चुकानी पड़ती है। Cloudflare के दस्तावेज़ों के अनुसार, आइसोलेट्स कंटेनर या वर्चुअल मशीन में चल रही Node.js प्रोसेस की तुलना में लगभग सौ गुना तेज़ शुरू होते हैं और स्टार्टअप पर उसकी तुलना में एक क्रम कम मेमोरी लेते हैं। [6]

### workerd क्या है और इसे किस लाइसेंस के तहत वितरित किया जाता है?

workerd (उच्चारण “वर्कर-डी”) एक ओपन-सोर्स JavaScript और WebAssembly सर्वर रनटाइम है, जो उसी कोड पर आधारित है जो Cloudflare Workers को चलाता है, और Apache-2.0 लाइसेंस के अंतर्गत वितरित होता है। Cloudflare ने 27 सितंबर 2022 को स्थानीय विकास, Workers एप्लिकेशन को स्वयं होस्ट करने और प्रोग्रामेबल HTTP प्रॉक्सिंग के लिए इसका पहला बीटा रिलीज़ घोषित किया था। Cloudflare बताता है कि अकेले workerd को असुरक्षित कोड चलाते समय वर्चुअल मशीन जैसे बाहरी सैंडबॉक्स की आवश्यकता होती है। [10][11]

### Cloudflare Workers की लागत कितनी है?

2026-11-23 तक, Cloudflare Workers Free प्लान मुफ़्त देता है, जिसमें प्रतिदिन 100,000 अनुरोध और प्रति इन्वोकेशन 10 मिलीसेकंड CPU समय है, साथ ही $5 USD मासिक न्यूनतम खाता शुल्क वाला Workers Paid प्लान है। Standard usage model के अंतर्गत Workers Paid में प्रति माह 10 मिलियन अनुरोध और 30 मिलियन CPU मिलीसेकंड शामिल हैं, अतिरिक्त हर मिलियन अनुरोध पर $0.30 और हर मिलियन CPU मिलीसेकंड पर $0.02 लगते हैं, और अवधि या egress bandwidth शुल्क नहीं लगते। स्थैतिक एसेट अनुरोध और Worker द्वारा शुरू किए गए subrequests मुफ़्त हैं। [4]

### Cloudflare Workers के Free और Paid प्लान पर मुख्य संसाधन सीमाएँ क्या हैं?

2026-11-23 तक, Workers Free और Workers Paid, दोनों प्लान पर प्रति आइसोलेट 128 MB मेमोरी, 64 MiB असंपीड़ित Worker बंडल आकार, 1-सेकंड की स्टार्टअप समय सीमा और हेडर की प्रतीक्षा करने वाले 6 एक साथ आउटगोइंग कनेक्शन लागू होते हैं। Workers Free दैनिक ट्रैफ़िक को 100,000 अनुरोधों, HTTP CPU समय को 10 ms, प्रति अनुरोध subrequests को 50 और खाता गणना को 100 Workers तथा 5 Cron Triggers तक सीमित करता है। Workers Paid दैनिक अनुरोध सीमा हटाता है और सीमाएँ बढ़ाता है: HTTP CPU समय 5 मिनट (डिफ़ॉल्ट 30 सेकंड), प्रति अनुरोध 10,000 subrequests (10 मिलियन तक कॉन्फ़िगर योग्य), 500 Workers और 1,000 Cron Triggers। [5]

### Cloudflare Workers किन प्रोग्रामिंग भाषाओं का समर्थन करता है?

2026-11-23 तक, Cloudflare Workers JavaScript, TypeScript, Python (Python Workers के माध्यम से) और Rust के लिए प्रथम-श्रेणी समर्थन देता है। चूँकि रनटाइम WebAssembly (Wasm) भी चलाता है, डेवलपर C, C++, Kotlin और Go सहित अतिरिक्त भाषाओं को कंपाइल करके Workers पर चला सकते हैं। [7]

### क्या Cloudflare Workers Node.js APIs का समर्थन करता है?

हाँ। 2026-11-23 तक, Cloudflare Workers रनटाइम में Node.js APIs का एक उपसमूह मूल रूप से लागू करता है, जिसमें Buffer, crypto, fs, http, https, net, path, process, stream, timers, url, util, zlib और AsyncLocalStorage शामिल हैं, और इसे Wrangler unenv polyfills तथा केवल-import स्टब मॉड्यूल से पूरक किया जाता है। 2026-08-04 या उसके बाद की compatibility dates के लिए, अतिरिक्त flags के बिना nodejs_compat और nodejs_compat_v2 दोनों डिफ़ॉल्ट रूप से सक्षम हैं। [9]

## उद्धृत करने योग्य वाक्य

- Cloudflare ने 29 सितंबर 2017 को Cloudflare Blog पर Cloudflare Workers की घोषणा की। [12]
- Cloudflare Workers वैश्विक नेटवर्क पर साझा रनटाइम प्रक्रियाओं के भीतर होस्ट किए गए V8 आइसोलेट्स में उपयोगकर्ता कोड चलाता है। [6]
- Cloudflare ने 27 सितंबर 2022 को workerd का पहला बीटा रिलीज़ जारी किया, जो Cloudflare Workers को चलाने वाला JavaScript और WebAssembly रनटाइम है और Apache-2.0 लाइसेंस के अंतर्गत है। [10][11]
- 2026-11-23 तक, Cloudflare Workers JavaScript, TypeScript, Python और Rust के लिए प्रथम-श्रेणी समर्थन देता है, साथ ही C, C++, Kotlin और Go जैसे WebAssembly (Wasm) कंपाइलेशन लक्ष्य भी। [7]
- 2026-08-04 या उसके बाद की compatibility dates के लिए, Cloudflare Workers nodejs_compat और nodejs_compat_v2 दोनों डिफ़ॉल्ट रूप से सक्षम करता है। [9]
- 2026-11-23 तक, Workers Free प्लान प्रतिदिन 100,000 अनुरोध और प्रति इन्वोकेशन 10 मिलीसेकंड CPU समय देता है, जबकि Workers Paid प्लान की न्यूनतम मासिक राशि $5 USD है और इसमें प्रति माह 10 मिलियन अनुरोध और 30 मिलियन CPU मिलीसेकंड शामिल हैं, बिना egress शुल्क के। [4]
- 2026-11-23 तक, Cloudflare Workers Free और Paid, दोनों पर प्रति आइसोलेट 128 MB मेमोरी सीमा, 64 MiB असंपीड़ित Worker आकार सीमा और 1-सेकंड की स्टार्टअप समय सीमा लागू करता है। [5]
- Cloudflare की वित्तीय वर्ष 2025 SEC फ़ाइलिंग बताती है कि जून 2025 में Workers KV द्वारा उपयोग किए गए तृतीय-पक्ष स्टोरेज इन्फ़्रास्ट्रक्चर की विफलता से कई घंटे की सेवा बाधा हुई, जिसका कोई भौतिक वित्तीय प्रभाव नहीं पड़ा। [2]

## समयरेखा

- 2017-09-29: Cloudflare ने Cloudflare Blog पर Cloudflare Workers की घोषणा की, जिसमें Cloudflare के एज पर चलने वाले JavaScript Service Workers पेश किए गए। [12]
- 2018-03-13: Cloudflare ने सितंबर 2017 के Cloudflare Workers लॉन्च ब्लॉग पोस्ट में एक अपडेट जोड़ा, जिसमें सेवा की उपलब्धता दर्ज की गई। [12]
- 2022-09-27: Cloudflare ने workerd का पहला बीटा रिलीज़ घोषित किया, जिसने Apache-2.0 लाइसेंस के अंतर्गत Cloudflare Workers के JavaScript और WebAssembly रनटाइम को ओपन-सोर्स किया। [11]
- 2024-03-01: Cloudflare ने लेगसी Bundled Workers खातों को Standard usage model में स्थानांतरित किया और स्थानांतरित Bundled Workers पर स्वचालित 50-मिलीसेकंड CPU सीमा लागू की। [4]
- 2024-09-23: इस compatibility date से आगे, nodejs_compat सक्षम होने पर Cloudflare Workers ने स्वचालित रूप से Wrangler unenv polyfills इंजेक्ट करना शुरू किया। [9]
- 2025-06: Workers KV द्वारा उपयोग किए जाने वाले तृतीय-पक्ष स्टोरेज इन्फ़्रास्ट्रक्चर की विफलता से कई घंटे की सेवा बाधा हुई, जिसका खुलासा Cloudflare की वित्तीय वर्ष 2025 SEC फ़ाइलिंग में हुआ। [2]
- 2026-08-04: इस compatibility date या उसके बाद के लिए कॉन्फ़िगर किए गए Workers पर Cloudflare Workers ने nodejs_compat और nodejs_compat_v2 दोनों डिफ़ॉल्ट रूप से सक्षम किए। [9]

## स्रोत

1. WinterTC. Ecma International (WinterTC). https://wintertc.org/ (जांचा गया 2026-11-23; tier 1: government or public registry)
2. cloud-20251231. U.S. Securities and Exchange Commission (EDGAR). https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm (जांचा गया 2026-11-23; tier 1: government or public registry)
3. Overview · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/ (जांचा गया 2026-11-23; tier 3: official site)
4. Pricing · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/pricing/ (जांचा गया 2026-11-23; tier 3: official site)
5. Limits · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/limits/ (जांचा गया 2026-11-23; tier 3: official site)
6. How Workers works · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/reference/how-workers-works/ (जांचा गया 2026-11-23; tier 3: official site)
7. Languages · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/languages/ (जांचा गया 2026-11-23; tier 3: official site)
8. Runtime APIs · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/ (जांचा गया 2026-11-23; tier 3: official site)
9. Node.js compatibility · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/nodejs/ (जांचा गया 2026-11-23; tier 3: official site)
10. GitHub - cloudflare/workerd: The JavaScript / Wasm runtime that powers Cloudflare Workers · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/workerd (जांचा गया 2026-11-23; tier 3: official site)
11. Introducing workerd: the Open Source Workers runtime | Cloudflare Blog. The Cloudflare Blog. प्रकाशित 2022-09-27. https://blog.cloudflare.com/workerd-open-source-workers-runtime/ (जांचा गया 2026-11-23; tier 3: official site)
12. Introducing Cloudflare Workers: Run JavaScript Service Workers at the Edge | Cloudflare Blog. The Cloudflare Blog. प्रकाशित 2017-09-29. https://blog.cloudflare.com/introducing-cloudflare-workers/ (जांचा गया 2026-11-23; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Cloudflare Workers." संस्करण 5a3c3cb7, 2026-11-25. https://mimirwiki.com/hi/wiki/cloudflare-workers

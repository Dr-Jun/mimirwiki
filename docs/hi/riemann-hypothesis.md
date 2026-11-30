---
title: "रीमान परिकल्पना"
subtitle: "1859 में प्रस्तावित रीमान ज़ेटा फ़ंक्शन के अतुच्छ शून्यकों पर अनुमान, जिसे नवंबर 2026 में औपचारिक रूप से सिद्ध किया गया और Lean 4 में सत्यापित किया गया"
canonical_url: https://mimirwiki.com/hi/wiki/riemann-hypothesis
language: hi
page_class: concept
revision_sha256: 1f912da1ae1855822ae42035faf127999111a4c203118b3d273ddc2575e05ae5
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/hi/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/hi/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/hi/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/hi/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

# रीमान परिकल्पना

> 20 नवंबर 2026 को Anthropic के गणितज्ञ Levent Alpoge ने रीमान परिकल्पना और डिरिक्ले L-फ़ंक्शनों के लिए सामान्यीकृत रीमान परिकल्पना (GRH) के पूर्ण औपचारिक प्रमाण को 17 मिलियन लाइन की Lean 4 लाइब्रेरी (Lean v4.33.1 और Mathlib v4.33.1 पर 175,187 मॉड्यूल) के रूप में जारी किया। यह प्रमाण Claude AI के साथ छह सप्ताह में विकसित हुआ और इसमें sqrt(X) लंबाई के परिभाषित यूनिटरी समूहों पर पुनरावृत्त थीटा लिफ्ट का उपयोग हुआ। 21-22 नवंबर 2026 को Lean FRO, Mathlib Initiative और MIT के गणितज्ञ Andrew Sutherland ने पुष्टि की कि लाइब्रेरी बिना त्रुटि के compile होती है, केवल तीन मानक Lean axioms का उपयोग करती है, Mathlib की सटीक RiemannHypothesis परिभाषा से मेल खाती है और nanoda, con-leche, con-ron तथा lean4lean जैसे स्वतंत्र प्रूफ कर्नेल पास करती है। Alessandro Masullo का एक अलग, AI-रहित प्रीप्रिंट आठ घंटे के भीतर अंतरालों (gaps) के साथ पाया गया।

रीमान परिकल्पना (Riemann Hypothesis, RH) को जर्मन गणितज्ञ बर्नहार्ड रीमान ने नवंबर 1859 के अपने शोधपत्र 'On the Number of Primes Less Than a Given Magnitude' में प्रस्तुत किया था। यह विश्लेषणात्मक संख्या सिद्धांत (analytic number theory) का मूल अनुमान है, जिसके अनुसार रीमान ज़ेटा फ़ंक्शन ζ(s) का हर अतुच्छ शून्यक (nontrivial zero) क्रांतिक रेखा (critical line) पर स्थित है, जहाँ वास्तविक भाग Re(s) = 1/2 है। इसे 1900 में हिल्बर्ट की आठवीं समस्या के भाग के रूप में नामित किया गया था और मई 2000 में क्ले गणित संस्थान (Clay Mathematics Institute) ने इसे सात मिलेनियम पुरस्कार समस्याओं (Millennium Prize Problems) में से एक घोषित किया, जिसका पुरस्कार 10 लाख डॉलर है। यह अभाज्य संख्या प्रमेय (Prime Number Theorem) की त्रुटि-पद और अभाज्य संख्याओं के वितरण को नियंत्रित करती है।

**अन्य नाम:** RH, सामान्यीकृत रीमान परिकल्पना, GRH, हिल्बर्ट की आठवीं समस्या, रीमान ज़ेटा अनुमान

## मुख्य तथ्य

- **प्रस्तावक:** Bernhard Riemann (1859) [1]
- **गणितीय कथन:** ζ(s) के हर अतुच्छ शून्यक (और GRH के अंतर्गत Dirichlet L(χ, s) के) का वास्तविक भाग Re(s) = 1/2 है [1]
- **20 नवंबर 2026 का औपचारिक प्रमाण:** Levent Alpoge (Anthropic) और Claude AI: Lean 4 में 17 मिलियन लाइन कोड, 175,187 मॉड्यूल में (स्थिति 2026-11-20) [3]
- **स्वतंत्र कर्नेल सत्यापन:** 21-22 नवंबर 2026 को Lean FRO, Mathlib Initiative और Andrew Sutherland (MIT) द्वारा प्रमाणित (स्थिति 2026-11-22) [4]

## बुनियादी जानकारी

- **क्षेत्र:** विश्लेषणात्मक संख्या सिद्धांत / ऑटोमॉर्फ़िक रूप [1]
- **अनुमानकर्ता:** Georg Friedrich Bernhard Riemann (1826-1866), 1859 में [1]
- **पुरस्कार पदनाम:** हिल्बर्ट की 8वीं समस्या (1900); क्ले मिलेनियम पुरस्कार समस्या (10,00,000 डॉलर, 24 मई 2000 को घोषित) [2]
- **औपचारिक समाधान के लेखक:** Levent Alpoge (Anthropic के Claude AI के सहयोग से, 20 नवंबर 2026 को घोषित) [3]
- **औपचारिक सत्यापन परिवेश:** Lean v4.33.1 / Mathlib v4.33.1 (17,000,000+ लाइन; 175,187 मॉड्यूल; 61.57 GB कच्चा प्रमाण निर्यात) [5]
- **Main.lean में सत्यापित प्रमेय:** riemannHypothesis, riemannZeta_eq_zero_re, और 3 डिरिक्ले L-फ़ंक्शन GRH प्रमेय (+ Robin और Lagarias असमानताएँ) [5]
- **स्वतंत्र प्रमाण जाँचकर्ता:** Lean कर्नेल (leanchecker), nanoda (Rust), con-leche, con-ron (Rust), lean4lean [4]

## गणितीय सूत्रीकरण और अभाज्यों का वितरण

**रीमान ज़ेटा फ़ंक्शन** $\zeta(s)$ को सम्मिश्र संख्याओं $s = \sigma + it$ के लिए परिभाषित किया जाता है, जहाँ वास्तविक भाग $\text{Re}(s) = \sigma > 1$ है। इसे अभिसारी डिरिक्ले श्रेणी और सभी अभाज्य संख्याओं $p$ पर फैले यूलर गुणनफल द्वारा दिया जाता है [1]: $$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p \text{ prime}} \frac{1}{1 - p^{-s}}$$ बर्लिन एकेडमी ऑफ़ साइंसेज़ में प्रस्तुत अपने 1859 के शोधपत्र में **Georg Friedrich Bernhard Riemann** (1826-1866) ने $\zeta(s)$ को विश्लेषणात्मक सातत्य (analytic continuation) द्वारा पूरे सम्मिश्र तल $\mathbb{C}$ पर एक मेरोमॉर्फ़िक फ़ंक्शन तक विस्तारित किया, जिसका केवल $s = 1$ पर एक सरल ध्रुव (simple pole) है, और जो $\zeta(s)$ तथा $\zeta(1-s)$ को जोड़ने वाले सममित फ़ंक्शनल समीकरण को संतुष्ट करता है [1]।

फ़ंक्शनल समीकरण के गामा गुणकों के कारण $\zeta(s)$ ऋणात्मक सम पूर्णांकों $s = -2, -4, -6, \dots$ पर शून्य होता है, जिन्हें **तुच्छ शून्यक (trivial zeros)** कहा जाता है [1][5]। अन्य सभी शून्यक, यानी **अतुच्छ शून्यक (nontrivial zeros)**, क्रांतिक पट्टी (critical strip) $0 < \text{Re}(s) < 1$ के भीतर स्थित हैं [1][5]। **रीमान परिकल्पना (RH)** दावा करती है कि $\zeta(s)$ का हर अतुच्छ शून्यक ऊर्ध्वाधर **क्रांतिक रेखा** $\text{Re}(s) = 1/2$ पर स्थित है [1]। अभाज्य-गणना फ़ंक्शन $\pi(x)$ और लघुगणकीय समाकल $\text{Li}(x)$ के संदर्भ में समतुल्य रूप से, RH वर्गमूल त्रुटि की इष्टतम सीमा $\pi(x) = \text{Li}(x) + O(\sqrt{x} \log x)$ देती है [1][3]।

David Hilbert ने 9 अगस्त 1900 को पेरिस अंतरराष्ट्रीय गणित कांग्रेस में अपनी 23 समस्याओं में रीमान परिकल्पना को आठवीं समस्या के रूप में शामिल किया। **24 मई 2000** को **क्ले गणित संस्थान (Clay Mathematics Institute, CMI)** ने इसे सात **मिलेनियम पुरस्कार समस्याओं** में से एक घोषित किया और सत्यापित प्रमाण के लिए 10 लाख डॉलर का पुरस्कार निर्धारित किया [1][2]। नवंबर 2026 से पहले, संख्यात्मक गणनाओं ने सत्यापित किया था कि पहले $10^{13}$ (10 ट्रिलियन) अतुच्छ शून्यक क्रांतिक रेखा पर स्थित हैं, जबकि **सामान्यीकृत रीमान परिकल्पना (GRH)** इस अनुमान को सभी डिरिक्ले $L$-फ़ंक्शनों $L(\chi, s)$ तक विस्तारित करती है [1][5]।

## 20 नवंबर 2026: Levent Alpoge और Claude का प्रमाण

**20 नवंबर 2026** को - अपने नियोक्ता Anthropic के Nasdaq पर प्रारंभिक सार्वजनिक निर्गम (IPO) पूरा करने के एक दिन बाद - गणितज्ञ **Levent Alpoge** ने 4 पृष्ठों का व्याख्यात्मक नोट (`alpo.ge/remark.pdf`) प्रकाशित किया, साथ में 14 भागों वाला संपीड़ित अभिलेख (`lean.tar.gz.part01` से `part14` तक) जारी किया। इसमें **Lean 4** प्रमेय सिद्धकर्ता में रीमान परिकल्पना और डिरिक्ले $L$-फ़ंक्शनों के लिए **सामान्यीकृत रीमान परिकल्पना (GRH)** दोनों का पूर्ण, बिना किसी अतिरिक्त मान्यता के औपचारिकीकरण था [3][4][8]।

Alpoge की समयरेखा के अनुसार, यह प्रमाण **6 अक्टूबर से 16 नवंबर 2026** के बीच छह सप्ताह की गहन अवधि में Anthropic के **Claude** AI के साथ निकट सहयोग से विकसित हुआ [3][8]। यह समझते हुए कि बिना सरलीकरण वाले तर्क को गद्य शोधपत्र में बदलने से 250,000 से अधिक पृष्ठों का अपठनीय पाठ बनेगा, Alpoge ने **17 मिलियन लाइन कोड** और **175,187 Lean मॉड्यूल** वाली पूर्ण मशीन-जाँचने योग्य Lean कोडबेस जारी करने का विकल्प चुना [3][4][5]।

गणितीय रूप से, Alpoge और Claude ने **Stepanov की सहायक बहुपद विधि** (Stepanov's auxiliary polynomial method) का एक मूल संख्या-क्षेत्र (number-field) अनुरूप बनाया। वह विधि फ़ंक्शन क्षेत्रों पर रीमान परिकल्पना सिद्ध करने के लिए उच्च-क्रम भाजक गुणन (divisor multiplicity) का उपयोग करती है [3]: - चूँकि पूर्णांकों $\mathbb{Z}$ पर उच्च-क्रम व्युत्पन्न गुणन को सीधे बनाना कठिन है, प्रमाण एक चिह्न-निश्चित द्विघात / Parseval सर्वसमिका ($qN = M_k + R$) और Guinand-Weil स्पष्ट सूत्र को **पुनरावृत्त थीटा लिफ्ट** $U(X_0) \to U(X_1) \to \dots \to U(X_m)$ के साथ जोड़ता है। ये लिफ्ट पूर्णतः परिभाषित यूनिटरी समूहों (और ऑर्थोगोनल समूहों $O(2, n)$) के बीच हैं [3]। - हर थीटा लिफ्ट Stepanov गुणन के एक क्रम का अनुकरण करती है। Alpoge ने जिस निर्णायक सफलता को उजागर किया, और जिसका सुझाव Claude ने दिया था, उसमें लंबाई $X$ के वॉन मैंगोल्ट योग $\sum_{n \le X} \Lambda(n)$ के लिए प्रमाण लंबाई $m \approx \sqrt{X}$ के थीटा लिफ्ट का एक टॉवर जोड़ता है। नॉर्म, स्तर और विभाज्यता को **Chowla-Selberg सूत्र**, **Siegel द्रव्यमान सूत्र**, **Rallis आंतरिक गुणनफल / seesaw सर्वसमिकाओं**, **Bost की ढलान असमानता** और **Iwasawa टॉवर** निर्माण के माध्यम से नियंत्रित किया जाता है। यह Iwasawa टॉवर Behrend के ट्रेस सूत्र और CM क्षेत्रों पर $\text{GL}_n$ के नियमित बीजगणितीय ध्रुवीकृत कस्पीय ऑटोमॉर्फ़िक निरूपणों से जुड़े Galois निरूपणों का उपयोग करता है [3][9]।

## Lean FRO, Mathlib और MIT द्वारा स्वतंत्र प्रमाणन

चूँकि AI-सहायता प्राप्त गणितीय कोडबेस को इस बात की कठोर जाँच चाहिए कि औपचारिक प्रमेय कथन न बदला गया हो या तुच्छ न किया गया हो, और कोई कस्टम axioms या कंपाइलर शोषण न जोड़ा गया हो, तो इसके लिए इंपीरियल कॉलेज लंदन (Imperial College London) के गणितज्ञ **Kevin Buzzard** ने 12 नवंबर 2026 को Xena Project ब्लॉग पर चार-भागीय प्रोटोकॉल रेखांकित किया [7]। उसी के आधार पर औपचारिक सत्यापन समुदाय ने तुरंत Alpoge के रिपॉज़िटरी का ऑडिट किया [4][5]।

**21 नवंबर 2026** को **Lean Focused Research Organization (Lean FRO)** और **Mathlib Initiative** ने संयुक्त वक्तव्य जारी कर पुष्टि की कि Alpoge का रीमान परिकल्पना का प्रमाण पूर्णतः मान्य है और सभी चार सत्यापन मानदंड पूरे करता है [4]। उसी समय MIT के गणितज्ञ **Andrew Sutherland** ने एक विस्तृत सत्यापन डैशबोर्ड (`math.mit.edu/~drew/grh/`) प्रकाशित किया, जिसमें **Lean v4.33.1** और **Mathlib v4.33.1** पर पूरी की गई पुनरुत्पादनीय जाँचों का दस्तावेज़ीकरण है [5]:

| सत्यापन मानदंड | देखा गया ऑडिट परिणाम (22 नवंबर 2026 तक) |
| --- | --- |
| **1. संकलन और पुनरुत्पादनीयता** | सभी **175,187 मॉड्यूल** एक अलग, नेटवर्क-बंद, केवल-पठन सैंडबॉक्स (`lake build Main`) में बिना त्रुटि के compile हुए, जिससे ठीक **61,570,595,788-बाइट** (61.57 GB) का कच्चा प्रमाण निर्यात (`sha256: 5ea74b91...244e`) पुनः उत्पन्न हुआ [4][5]। |
| **2. Axiom और स्वच्छता ऑडिट** | `#print axioms` ने पुष्टि की कि पाँचों मुख्य प्रमेय **केवल** Lean के तीन मानक मूल axioms (`propext`, `Classical.choice`, और `Quot.sound`) पर निर्भर हैं। कोई उपयोगकर्ता-परिभाषित axiom नहीं है, और Mathlib के `.olean` कैश (8,322 फ़ाइलें) बाइट-दर-बाइट अपरिवर्तित हैं [5]। |
| **3. सटीक कथन मिलान** | स्वतंत्र तुलना उपकरणों (`con-leche --compare` और उसका Rust संस्करण `con-ron --compare`, जो 51,692 चुनौती घोषणाओं के विरुद्ध 1,468,418 समाधान घोषणाओं की जाँच करता है) ने पुष्टि की कि `Main.lean`, Mathlib की सटीक `RiemannHypothesis` परिभाषा (`∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2`) के साथ-साथ **सभी डिरिक्ले L-फ़ंक्शनों के लिए GRH** (`LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`) को सिद्ध करता है [4][5]। |
| **4. बहु-कर्नेल प्रमाण जाँच** | हर मॉड्यूल `leanchecker` और `lean4lean` (Lean में सत्यापित) से गुज़रा। पूरे 61.57 GB निष्क्रिय निर्यात को Rust कर्नेल **`nanoda`** (80 थ्रेड पर 27m 42s में) तथा औपचारिक रूप से सत्यापित समुच्चय-सिद्धांत जाँचकर्ताओं **`con-leche`** (64 थ्रेड पर 3m 15s) और **`con-ron`** (64 थ्रेड पर 7m 06s) ने स्वतंत्र रूप से स्वीकार किया [4][5]। |

Mathlib की $\zeta(s)$ की विश्लेषणात्मक परिभाषा से पूर्णतः स्वतंत्र एक अतिरिक्त जाँच के रूप में, Sutherland ने Alpoge के प्रमाण को **Robin की असमानता** ($\sigma(n) < e^{\gamma} n \log \log n$ सभी $n > 5040$ के लिए) और **Lagarias की असमानता** ($\sigma(n) \le H_n + e^{H_n} \log H_n$ सभी $n > 0$ के लिए) के एक स्वतंत्र औपचारिकीकरण के साथ जोड़ा। इससे दोनों भाजक-योग असमानताओं के बिना शर्त प्राथमिक प्रमाण मिले [5]।

## मानव-लिखित समकालिक प्रीप्रिंट और गणित पर प्रभाव

उसी दिन (**20 नवंबर 2026**) जिस दिन Alpoge का प्रमाण जारी हुआ, Stanford University के गणितज्ञ **Ravi Vakil** ने एक अलग, विशुद्ध रूप से मानव-लिखित मसौदा पांडुलिपि पोस्ट की। इसमें इतालवी गणितज्ञ **Alessandro Maria Masullo** द्वारा सामान्यीकृत रीमान परिकल्पना के प्रमाण का प्रस्ताव था। Masullo ने AI के बिना 12 वर्ष इस समस्या पर काम किया था और Stanford के प्रोफ़ेसर Brian Conrad के साथ मसौदे की समीक्षा कर रहे थे [6][8][9]। चूँकि Alpoge की घोषणा के बाद संशोधनों के लिए एक और वर्ष प्रतीक्षा करना अव्यावहारिक हो गया था, Vakil ने Masullo का मसौदा संशोधन के बीच में साझा किया। हालाँकि आठ घंटे के भीतर Vakil ने अपनी पोस्ट अद्यतन करके बताया कि कई गणितज्ञों ने (AI सत्यापन उपकरणों की सहायता से) Masullo की पांडुलिपि में असंबोधित अंतराल पहचाने हैं [6]।

इसके विपरीत, क्योंकि Alpoge के 17 मिलियन लाइन के Lean प्रमाण ने बहु-कर्नेल औपचारिक सत्यापन पास किया है, गणितीय ध्यान अब इस बहस से हटकर कि रीमान परिकल्पना और डिरिक्ले GRH सत्य हैं या नहीं, मशीन-सत्यापित ऑटोमॉर्फ़िक-लिफ्टिंग प्रमाण से मानव-समझने योग्य वैचारिक सरलीकरण निकालने पर केंद्रित हो गया है [3][4][9]। ध्यान दें कि 22 नवंबर 2026 तक, सत्यापित औपचारिक दायरा शास्त्रीय रीमान ज़ेटा फ़ंक्शन $\zeta(s)$ और सभी मापांकों तथा वर्णों (characters) के लिए **डिरिक्ले $L$-फ़ंक्शनों** को कवर करता है। Dedekind ज़ेटा फ़ंक्शन, सामान्य Hecke $L$-फ़ंक्शन और मनमाने उच्च-रैंक ऑटोमॉर्फ़िक $L$-फ़ंक्शन `Main.lean` में जाँचे गए औपचारिक प्रमेय कथनों में शामिल नहीं थे [5]।

## अक्सर पूछे जाने वाले प्रश्न

### क्या रीमान परिकल्पना सिद्ध और सत्यापित हो चुकी है?

हाँ। 20 नवंबर 2026 को गणितज्ञ Levent Alpoge (Anthropic के Claude AI के साथ) ने Lean 4 प्रमेय सिद्धकर्ता में रीमान परिकल्पना और डिरिक्ले L-फ़ंक्शनों के लिए सामान्यीकृत रीमान परिकल्पना का 17 मिलियन लाइन का औपचारिक प्रमाण जारी किया। 21-22 नवंबर 2026 को Lean Focused Research Organization (FRO), Mathlib Initiative और MIT के गणितज्ञ Andrew Sutherland ने प्रमाणित किया कि यह प्रमाण बिना त्रुटि के compile होता है, केवल मानक axioms का उपयोग करता है, Mathlib के आधिकारिक प्रमेय कथन से मेल खाता है और कई स्वतंत्र प्रमाण कर्नेल पास करता है। [3][4][5]

### रीमान परिकल्पना क्या कहती है?

1859 में Bernhard Riemann द्वारा प्रस्तावित रीमान परिकल्पना के अनुसार, रीमान ज़ेटा फ़ंक्शन ζ(s) के हर अतुच्छ शून्यक (यानी ζ(s) = 0 का हर हल जो ऋणात्मक सम पूर्णांकों -2, -4, -6 आदि से भिन्न है) एक सम्मिश्र संख्या है, जिसका वास्तविक भाग ठीक 1/2 है। [1][5]

### Levent Alpoge और Claude ने रीमान परिकल्पना सिद्ध करने के लिए कौन-सी गणितीय विधि उपयोग की?

प्रमाण Stepanov के फ़ंक्शन-क्षेत्र गुणन तर्क को पूर्णांकों के लिए अनुकूलित करता है। यह चिह्न-निश्चित द्विघात Parseval सर्वसमिका और Guinand-Weil स्पष्ट सूत्र को परिभाषित यूनिटरी समूहों पर sqrt(X) लंबाई की पुनरावृत्त थीटा लिफ्ट शृंखला के साथ जोड़ता है। इसे Chowla-Selberg सूत्र, Siegel द्रव्यमान सूत्र, Rallis seesaw सर्वसमिकाओं, Bost की ढलान असमानता और Iwasawa टॉवर निर्माण के माध्यम से नियंत्रित किया जाता है। [3][9]

### गणितज्ञों ने कैसे सत्यापित किया कि 17 मिलियन लाइन के AI-सहायता प्राप्त प्रमाण में कोई छिपी त्रुटि या चाल नहीं है?

चार-चरणीय Lean सत्यापन प्रोटोकॉल का पालन करते हुए ऑडिटरों ने एक अलग सैंडबॉक्स में सभी 175,187 मॉड्यूल फिर से बनाए, जिससे 61.57 GB का निष्क्रिय प्रमाण निर्यात बना। उन्होंने सत्यापित किया कि केवल तीन मानक Lean axioms (propext, Classical.choice, Quot.sound) उपयोग हुए हैं, सिद्ध प्रमेयों की तुलना Mathlib की अपरिवर्तित RiemannHypothesis परिभाषा से की, और अलग-अलग भाषाओं में लिखे स्वतंत्र प्रमाण जाँचकर्ताओं (nanoda, con-leche, con-ron और lean4lean सहित) से कच्चे निर्यात की जाँच कराई। साथ ही Robin और Lagarias की प्राथमिक भाजक-योग असमानताएँ भी निकाली गईं। [4][5][7]

### Alessandro Masullo के नवंबर 2026 के मानव-प्रयास वाले प्रमाण के प्रयास का क्या हुआ?

20 नवंबर 2026 को Stanford विश्वविद्यालय के प्रोफ़ेसर Ravi Vakil ने Alessandro Maria Masullo के एक गैर-AI GRH प्रमाण प्रयास का संशोधन के बीच का मसौदा पोस्ट किया। प्रकाशन के आठ घंटे के भीतर AI विश्लेषण उपकरणों का उपयोग करने वाले गणितज्ञों ने Masullo के मसौदे में ऐसे अंतराल पहचाने जो अब भी अनसुलझे हैं, जबकि Alpoge का Lean 4 औपचारिकीकरण पूर्ण कर्नेल प्रमाणन पास कर चुका है। [4][6][9]

## उद्धृत करने योग्य वाक्य

- 1859 में Bernhard Riemann द्वारा प्रस्तावित और 2000 में क्ले गणित संस्थान द्वारा 10 लाख डॉलर की मिलेनियम पुरस्कार समस्या के रूप में नामित रीमान परिकल्पना कहती है कि रीमान ज़ेटा फ़ंक्शन के सभी अतुच्छ शून्यकों का वास्तविक भाग 1/2 है। [1][2]
- 20 नवंबर 2026 को Levent Alpoge ने 17 मिलियन लाइन का Lean 4 औपचारिकीकरण (175,187 मॉड्यूल) जारी किया, जो रीमान परिकल्पना और डिरिक्ले L-फ़ंक्शनों के लिए सामान्यीकृत रीमान परिकल्पना को सिद्ध करता है। यह Anthropic के Claude AI के साथ विकसित हुआ। [3][4][5]
- 21 नवंबर 2026 को Lean FRO और Mathlib Initiative ने प्रमाणित किया कि Alpoge का रीमान परिकल्पना का प्रमाण मान्य है, Mathlib के साथ बिना त्रुटि के compile होता है, सटीक Mathlib कथन सिद्ध करता है, और con-leche तथा con-ron सहित स्वतंत्र प्रमाण जाँचकर्ता पास करता है। [4]
- MIT के गणितज्ञ Andrew Sutherland ने सत्यापित किया कि Alpoge के 175,187 Lean v4.33.1 मॉड्यूल 61,570,595,788-बाइट का निर्यात पुनः उत्पन्न करते हैं, केवल तीन मानक axioms (propext, Classical.choice, Quot.sound) उपयोग करते हैं, nanoda, con-leche, con-ron, leanchecker और lean4lean द्वारा स्वीकार किए जाते हैं, और बिना शर्त Robin और Lagarias की भाजक-योग असमानताएँ निहित करते हैं। [5]
- Ravi Vakil ने 20 नवंबर 2026 को Alessandro Masullo के एक अलग, गैर-AI GRH मसौदे की पोस्ट की; समीक्षकों ने आठ घंटे के भीतर उसकी गणितीय समस्याएँ पहचान लीं। [6][9]

## समयरेखा

- 1859-11: Bernhard Riemann ने 'On the Number of Primes Less Than a Given Magnitude' प्रकाशित किया, जिसमें रीमान परिकल्पना प्रस्तुत की गई। [1]
- 1900-08-09: David Hilbert ने पेरिस की अंतरराष्ट्रीय गणित कांग्रेस के अपने संबोधन में रीमान परिकल्पना को समस्या 8 के रूप में शामिल किया। [2]
- 2000-05-24: क्ले गणित संस्थान ने पेरिस में रीमान परिकल्पना को 10 लाख डॉलर की सात मिलेनियम पुरस्कार समस्याओं में से एक घोषित किया। [1][2]
- 2026-10-06: Levent Alpoge ने Stepanov निर्धारकों और Bost की ढलान असमानता से शुरू करके Anthropic के Claude AI के साथ छह सप्ताह की औपचारिकीकरण और प्रमाण-खोज अवधि आरंभ की। [3]
- 2026-11-16: Alpoge और Claude ने sqrt(X) लंबाई की पुनरावृत्त थीटा लिफ्ट का उपयोग करके डिरिक्ले L-फ़ंक्शनों के लिए सामान्यीकृत रीमान परिकल्पना का Lean 4 औपचारिकीकरण पूरा किया। [3]
- 2026-11-20: Alpoge ने remark.pdf और 17 मिलियन लाइन का Lean 4 प्रमाण अभिलेख सार्वजनिक रूप से जारी किया; Ravi Vakil ने अलग से Alessandro Masullo का मानव-लिखित मसौदा पोस्ट किया, जिसमें आठ घंटे के भीतर अंतराल मिले। [3][6][9]
- 2026-11-21: Lean FRO, Mathlib Initiative और Andrew Sutherland (MIT) ने कई स्वतंत्र प्रमाण कर्नेलों के माध्यम से Alpoge के Lean 4 प्रमाण की शुद्धता को स्वतंत्र रूप से प्रमाणित किया। [4][5][8]

## स्रोत

1. Riemann Hypothesis - Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (जांचा गया 2026-11-23; tier 2: academic or news)
2. The Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/ (जांचा गया 2026-11-23; tier 2: academic or news)
3. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpoge (alpo.ge). प्रकाशित 2026-11-20. https://alpo.ge/remark.pdf (जांचा गया 2026-11-23; tier 3: official site)
4. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization & Mathlib Initiative. प्रकाशित 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (जांचा गया 2026-11-23; tier 3: official site)
5. RH Lean Proof: Verification Files and Independent Kernel Audit. Andrew Sutherland (Massachusetts Institute of Technology). प्रकाशित 2026-11-22. https://math.mit.edu/~drew/grh/ (जांचा गया 2026-11-23; tier 2: academic or news)
6. Hurried Announcement: Alessandro Masullo GRH (with Nov 20-22 Updates). Ravi Vakil (Stanford University / Math 216 Blog). प्रकाशित 2026-11-20. https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/ (जांचा गया 2026-11-23; tier 2: academic or news)
7. '...and the proof is checked in Lean' (Four Criteria for Verifying AI-Generated Lean Proofs). Kevin Buzzard (Xena Project). प्रकाशित 2026-11-12. https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/ (जांचा गया 2026-11-23; tier 2: academic or news)
8. Two groups verify mathematician's claim that Claude helped prove mathematics problem. The Guardian. प्रकाशित 2026-11-21. https://www.theguardian.com/technology/2026/nov/21/anthropic-riemann-hypothesis-solved-claude-ai (जांचा गया 2026-11-23; tier 2: academic or news)
9. AI claimed a solution to the 167-year-old Riemann hypothesis - and a human did, too. TechCrunch. प्रकाशित 2026-11-20. https://techcrunch.com/2026/11/20/ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too/ (जांचा गया 2026-11-23; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "रीमान परिकल्पना." संस्करण 1f912da1, 2026-11-24. https://mimirwiki.com/hi/wiki/riemann-hypothesis

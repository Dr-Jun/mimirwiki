---
title: "Claude Ship"
subtitle: "GitHub पुल रिक्वेस्ट (pull request) की समीक्षा, सुधार और अनुमोदन के लिए Anthropic के एजेंटों का समूह"
canonical_url: https://mimirwiki.com/hi/wiki/claude-ship
language: hi
page_class: entity
revision_sha256: f489825c677366eeaac76846ea18ba6bd9d72e332c65243265cc0cdee38b71b2
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/hi/wiki/claude-ship.md
  txt: https://mimirwiki.com/hi/wiki/claude-ship.txt
  json: https://mimirwiki.com/hi/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/hi/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  de: https://mimirwiki.com/de/wiki/claude-ship
  fr: https://mimirwiki.com/fr/wiki/claude-ship
  pt: https://mimirwiki.com/pt/wiki/claude-ship
  ru: https://mimirwiki.com/ru/wiki/claude-ship
  it: https://mimirwiki.com/it/wiki/claude-ship
  ar: https://mimirwiki.com/ar/wiki/claude-ship
---

# Claude Ship

> Claude Ship, Claude Team और Enterprise योजनाओं के लिए Anthropic का GitHub पुल रिक्वेस्ट एजेंटों का तीन-भागों वाला सूट है: Code Review (सामान्य रूप से उपलब्ध), PR Steward (सार्वजनिक बीटा) और Claude Approvals (सार्वजनिक बीटा)। 2026-11-23 को घोषित, यह समीक्षा के निष्कर्षों, सुधार commits और नीति-आधारित अनुमोदन जाँच को स्वचालित करता है, जबकि merge लागू करने का काम रिपॉज़िटरी सेटिंग्स और GitHub नियमों पर छोड़ता है।

Claude Ship, Anthropic द्वारा विकसित AI एजेंटों का एक समूह है, जो GitHub पुल रिक्वेस्ट की समीक्षा करता है, उनमें सुधार के commit भेजता है और अनुमोदन नीतियों का मूल्यांकन करता है। 2026-11-23 को घोषित Claude Ship में तीन एजेंट शामिल हैं: Code Review (2026-10-15 से सामान्य रूप से उपलब्ध), PR Steward (सार्वजनिक बीटा) और Claude Approvals (सार्वजनिक बीटा)। Claude Ship, Claude Team और Enterprise योजनाओं के लिए उपलब्ध है और रिपॉज़िटरी सेटिंग्स तथा GitHub की branch protection या ruleset नियंत्रणों के साथ काम करता है।

**अन्य नाम:** Claude Ship एजेंट, /ship

## मुख्य तथ्य

- **डेवलपर:** Anthropic [1]
- **घोषणा की तिथि:** 2026-11-23 [1]
- **घटक की स्थिति:** Code Review: सामान्य रूप से उपलब्ध; PR Steward और Claude Approvals: सार्वजनिक बीटा (स्थिति 2026-11-24) [1]
- **पात्र योजनाएँ:** GitHub पर Claude Team और Enterprise योजनाएँ (स्थिति 2026-11-24) [4]

## बुनियादी जानकारी

- **डेवलपर:** Anthropic [1]
- **घोषणा:** 2026-11-23 [1]
- **घटक:** Code Review, PR Steward, Claude Approvals [4]
- **Code Review की स्थिति:** सामान्य रूप से उपलब्ध (2026-10-15 से; 2026-03-09 को research preview) (स्थिति 2026-11-24) [3]
- **PR Steward की स्थिति:** सार्वजनिक बीटा (स्थिति 2026-11-24) [5]
- **Claude Approvals की स्थिति:** सार्वजनिक बीटा (स्थिति 2026-11-24) [6]
- **प्लेटफ़ॉर्म:** GitHub (github.com; Code Review और PR Steward के लिए GitHub Enterprise Server समर्थित) (स्थिति 2026-11-24) [5]
- **योजनाएँ:** Claude Team और Enterprise (स्थिति 2026-11-24) [4]
- **बिलिंग मॉडल:** टोकन-आधारित उपयोग बिलिंग; Claude Approvals का कोई आधार शुल्क नहीं है, लेकिन नीति classifiers और नीति द्वारा ट्रिगर हुई Code Reviews टोकन के आधार पर बिल होते हैं (स्थिति 2026-11-24) [1]
- **CLI प्रवेश बिंदु:** Claude Code में /ship कमांड [4]

## Claude Ship का अवलोकन और रिलीज़ इतिहास

Claude Ship, [Anthropic](https://mimirwiki.com/hi/wiki/anthropic) के एजेंटों का एक समूह है, जिसे GitHub पुल रिक्वेस्ट को समीक्षा, सुधारों और नीति-आधारित अनुमोदन जाँच से गुज़ारने के लिए डिज़ाइन किया गया है।[1][4] Anthropic ने 2026-11-23 को Claude Ship की घोषणा की, जिसमें उसके मौजूदा Code Review उत्पाद को दो नए सार्वजनिक बीटा एजेंटों, PR Steward और Claude Approvals, के साथ जोड़ा गया।[1] स्वतंत्र तकनीकी समाचार संस्थाओं TechCrunch और The Verge ने उसी दिन इस लॉन्च की रिपोर्ट की।[11][12]

Code Review, व्यापक Claude Ship लॉन्च से पहले का है: Anthropic ने 2026-03-09 को Team और Enterprise संगठनों के लिए Code Review को research preview में पेश किया और 2026-10-15 को उसकी सामान्य उपलब्धता की घोषणा की।[2][3] 2026-11-24 तक, Code Review सामान्य रूप से उपलब्ध है, जबकि PR Steward और Claude Approvals सार्वजनिक बीटा में हैं और उनकी सामान्य उपलब्धता की कोई घोषित तिथि नहीं है।[1][5][6] डेवलपर व्यक्तिगत पुल रिक्वेस्ट पर Claude Code में `/ship` चलाकर परिवर्तन भेज सकते हैं, पुल रिक्वेस्ट खोल सकते हैं, समीक्षा चला सकते हैं, और फ़ीडबैक तथा विफल checks पर कार्रवाई कर सकते हैं।[1][4]

## Claude Ship के एजेंट और पुल रिक्वेस्ट कार्यप्रवाह

Claude Ship पुल रिक्वेस्ट के प्रबंधन को तीन एजेंटों में बाँटता है, जो कॉन्फ़िगर किए गए रिपॉज़िटरी पर स्वचालित रूप से चल सकते हैं।[1][4]

- **Code Review** एक पुल रिक्वेस्ट की जाँच आसपास के कोडबेस के संदर्भ में कई एजेंटों द्वारा समानांतर रूप से करता है, झूठे सकारात्मक परिणाम हटाने के लिए निष्कर्षों की पुष्टि करता है, गंभीरता के आधार पर समस्याओं को क्रम देता है, और एक सारांश टिप्पणी तथा प्रभावित पंक्तियों पर inline टिप्पणियाँ पोस्ट करता है।[2][4] प्रशासक प्रति रिपॉज़िटरी `Quick`, `Standard` (डिफ़ॉल्ट) या `Deep` समीक्षा स्तर चुन सकते हैं।[3] सामान्य उपलब्धता के समय Anthropic ने बताया कि अधिकांश समीक्षाएँ 6 से 10 मिनट में पूरी हुईं, जबकि research preview के दौरान लगभग 20 मिनट लगते थे।[2][3] Claude Code टीम पर, Anthropic ने बताया कि जून से सितंबर 2026 के बीच merge की गई पुल रिक्वेस्ट दोगुने से अधिक हो गईं, जबकि revert हुए हिस्से में 40% से अधिक की गिरावट आई।[1]
- **PR Steward** एक cloud session में खुली पुल रिक्वेस्ट पर नज़र रखता है और उन परिवर्तित कोड से होने वाली विफल CI checks, merge conflicts, लोगों या Code Review जैसे समीक्षा उपकरणों से आई समीक्षा टिप्पणियों, और Claude Approvals check को हल करने के लिए commits भेजता है।[1][5] हर push के बाद, PR Steward एक टिप्पणी पोस्ट करता है जिसमें बताया जाता है कि उसने क्या बदला और उसे कैसे वापस किया जा सकता है।[1] डेवलपर `@claude` के साथ निर्देश लिखकर PR Steward को दिशा दे सकते हैं, या `@claude stop` लिखकर अथवा `claude-pr-steward-watching` लेबल हटाकर उसे रोक सकते हैं।[1][5] डिफ़ॉल्ट रूप से, PR Steward draft पुल रिक्वेस्ट, fork से आई पुल रिक्वेस्ट, bot द्वारा खोली गई पुल रिक्वेस्ट, और write access न रखने वाले लेखकों को छोड़ देता है।[5] उत्पाद दस्तावेज़ों के अनुसार, PR Steward पुल रिक्वेस्ट को approve या merge न करने के लिए डिज़ाइन किया गया है।[4][5]
- **Claude Approvals** पुल रिक्वेस्ट का मूल्यांकन `.claude/approvals.yml` में संग्रहीत रिपॉज़िटरी नीति फ़ाइल के विरुद्ध करता है और एक `Claude Approvals` status check जोड़ता है, जो बताता है कि अनुमोदन के लिए अब किसकी ज़रूरत है।[6] नीति नियम फ़ाइल पथ patterns, आवश्यक मानव अनुमोदन seats, यह कि Claude केवल टिप्पणी करे या approving review दे सकता है, और पुल रिक्वेस्ट के तथ्यों या प्राकृतिक-भाषा classifiers पर आधारित शर्तें निर्दिष्ट कर सकते हैं।[1][6] शर्तें CI परिणाम नहीं पढ़ सकतीं, इसलिए CI checks को GitHub में अलग required checks के रूप में बने रहना चाहिए।[6] Anthropic सुझाव देता है कि नीतियाँ `observe` मोड में शुरू की जाएँ, जहाँ check merge को रोके बिना यह बताता है कि नीति क्या निर्णय लेगी।[1][6]

## Claude Ship और GitHub merge नियंत्रण

Claude Ship यह तय करने के लिए रिपॉज़िटरी सेटिंग्स और GitHub के governance नियंत्रणों पर निर्भर करता है कि वास्तव में क्या merge हो सकता है।[4] Anthropic अपने दस्तावेज़ों में बताता है कि Claude Ship AI का उपयोग करता है और बग, सुरक्षा कमज़ोरियों या अन्य समस्याओं को चूक सकता है, और संगठनों को सलाह देता है कि merge से पहले वांछित अनुमोदन आवश्यक करने के लिए branch protection का उपयोग करें।[4]

Claude Approvals में, जाँच merge को तभी रोकती है जब उसे GitHub में required check के रूप में कॉन्फ़िगर किया गया हो, और सामान्यतः observe मोड में नहीं रोकती।[4][6] दस्तावेज़ यह चेतावनी भी देते हैं कि कोई पुल रिक्वेस्ट किसी अन्य मानव की समीक्षा के बिना merge हो सकती है, यदि check required न हो, यदि कोई नियम लेखक को एकमात्र seat भरने देता है (`seats: 1`) या `seats: 0` सेट करता है, यदि GitHub Claude के approving review को एकल required approval में गिनता है, या यदि कोई नियम Claude को Code Review पास होने से पहले approve करने देता है।[6] इसके अलावा, `.claude/approvals.yml` नीति फ़ाइल जोड़ने से, जब तक कोई नियम स्पष्ट रूप से `claude/code_review` सूचीबद्ध न करे, उन फ़ाइलों पर स्वचालित Code Reviews रुक जाते हैं।[6]

GitHub की ओर से, merge लागू करना platform सुविधाओं के माध्यम से होता है, जैसे pull request merge queues (2023-07-12 से सामान्य रूप से उपलब्ध), repository rulesets के लिए required reviewer नियम (2026-02-17 से सामान्य रूप से उपलब्ध, जो team approvals और `!` path negation patterns का समर्थन करते हैं), और classic branch protection rules से repository rulesets में स्वचालित माइग्रेशन (2026-08-11 को जारी)।[8][9][10]

## Claude Ship की उपलब्धता, सेटअप और बिलिंग

Claude Ship, 2026-11-24 तक GitHub रिपॉज़िटरी के लिए Claude Team और Enterprise योजनाओं पर उपलब्ध है।[1][4] Claude संगठन का Owner, Organization settings > Claude Ship के अंतर्गत claude.ai पर Code Review और PR Steward सक्षम करता है, एक GitHub account कनेक्ट करता है, और GitHub संगठन के owner द्वारा इंस्टॉल किया गया Claude GitHub App लिंक करता है; समीक्षाएँ Anthropic के infrastructure पर चलती हैं और रिपॉज़िटरी में workflow फ़ाइलें जोड़े बिना होती हैं।[5][7] Claude Approvals तब सक्रिय होता है जब पूर्वापेक्षाएँ पूरी हो जाती हैं और merge अनुमति वाला कोई व्यक्ति default branch में `.claude/approvals.yml` जोड़ता है, हालाँकि Claude संगठन का Owner पूरे संगठन के लिए Approvals बंद कर सकता है।[1][6]

| एजेंट | स्थिति (2026-11-24 तक) | GitHub वातावरण | अनुपालन अपवाद |
| --- | --- | --- | --- |
| Code Review | सामान्य रूप से उपलब्ध | github.com और GitHub Enterprise Server | Zero Data Retention, HIPAA configuration, CMEK |
| PR Steward | सार्वजनिक बीटा | github.com और GitHub Enterprise Server (port 443) | Zero Data Retention, HIPAA configuration, CMEK |
| Claude Approvals | सार्वजनिक बीटा | github.com (GitHub Enterprise Cloud सहित) | Zero Data Retention, HIPAA configuration, CMEK; FERPA या Access Transparency के साथ शुरू नहीं हो सकता |

Code Review और PR Steward के उपयोग की बिलिंग टोकन के आधार पर होती है, और प्रशासक मासिक खर्च सीमा कॉन्फ़िगर कर सकते हैं।[1][5] Claude Approvals का कोई आधार शुल्क नहीं है, लेकिन classifier मूल्यांकनों और नीति द्वारा ट्रिगर हुई Code Reviews पर टोकन शुल्क लागू होते हैं, observe मोड में भी।[1][6] Claude Code में स्थानीय रूप से `/ship` चलाना Claude Code के सामान्य उपयोग के रूप में गिना जाता है।[1] 2026-11-23 की घोषणा के समय, Anthropic ने कहा कि पात्र Claude Enterprise संगठन 2027-01-15 तक कम से कम $10,000 के Claude Ship credits का दावा कर सकते हैं, जो दावा करने के बाद 30 दिनों तक वैध रहेंगे।[1]

## अक्सर पूछे जाने वाले प्रश्न

### Claude Ship में तीन एजेंट कौन-से हैं?

Claude Ship में Code Review (सामान्य रूप से उपलब्ध), PR Steward (सार्वजनिक बीटा) और Claude Approvals (सार्वजनिक बीटा) शामिल हैं। Code Review गंभीरता-क्रमित निष्कर्ष पोस्ट करता है, PR Steward विफल checks, conflicts और समीक्षा टिप्पणियों के लिए सुधार commits भेजता है, और Claude Approvals पुल रिक्वेस्ट का मूल्यांकन रिपॉज़िटरी की नीति फ़ाइल के विरुद्ध करता है। [1][4]

### क्या PR Steward GitHub पुल रिक्वेस्ट को approve या merge कर सकता है?

नहीं। Anthropic के दस्तावेज़ों के अनुसार PR Steward पुल रिक्वेस्ट को approve या merge न करने के लिए डिज़ाइन किया गया है, और टीमों को merge से पहले आवश्यक अनुमोदन लागू करने के लिए GitHub branch protection या rulesets पर निर्भर रहना होगा। [4][5]

### Claude Approvals का observe मोड कैसे काम करता है?

observe मोड में Claude Approvals check पुल रिक्वेस्ट पर चलता है और दिखाता है कि `.claude/approvals.yml` की नीति क्या तय करेगी, बिना merge रोके। observe मोड में भी classifier runs और नीति द्वारा ट्रिगर हुई Code Reviews पर टोकन बिलिंग लागू होती है। [1][6]

### कौन-से संगठन Claude Ship का उपयोग नहीं कर सकते?

2026-11-24 तक, Claude Ship उन संगठनों के लिए उपलब्ध नहीं है जिनमें Zero Data Retention सक्षम है, HIPAA configuration लागू है, या customer-managed encryption keys (CMEK) हैं। इसके अलावा, Claude Approvals FERPA या Access Transparency सेटिंग्स वाले संगठनों में शुरू नहीं हो सकता। [1][6]

## उद्धृत करने योग्य वाक्य

- Anthropic ने 2026-11-23 को Claude Team और Enterprise योजनाओं के लिए GitHub पर Claude Ship की घोषणा की। [1]
- Code Review ने 2026-03-09 को research preview में प्रवेश किया और 2026-10-15 को सामान्य उपलब्धता प्राप्त की। [2][3]
- 2026-11-24 तक, PR Steward और Claude Approvals सार्वजनिक बीटा में हैं। [5][6]
- PR Steward पुल रिक्वेस्ट को approve या merge न करने के लिए डिज़ाइन किया गया है। [4][5]
- Claude Approvals रिपॉज़िटरी की `.claude/approvals.yml` नीति फ़ाइल से नियम पढ़ता है और नियम की शर्तों के भीतर CI परिणाम नहीं पढ़ सकता। [6]
- Claude Ship का उपयोग टोकन द्वारा बिल होता है, जिसमें classifier मूल्यांकन और observe मोड में नीति द्वारा ट्रिगर Code Reviews शामिल हैं। [1][6]

## समयरेखा

- 2026-03-09: Anthropic, Claude Code के लिए Code Review को Team और Enterprise संगठनों के लिए research preview में पेश करता है। [2]
- 2026-10-15: Anthropic, Code Review की सामान्य उपलब्धता की घोषणा करता है, जिसमें Quick, Standard और Deep रिपॉज़िटरी समीक्षा स्तर शामिल हैं। [3]
- 2026-11-23: Anthropic, Claude Ship की घोषणा करता है, जो सामान्य रूप से उपलब्ध Code Review को सार्वजनिक बीटा में PR Steward और Claude Approvals के साथ समूहित करता है। [1]

## स्रोत

1. Introducing Claude Ship. Anthropic. प्रकाशित 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (जांचा गया 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. प्रकाशित 2026-03-09. https://claude.com/resources/articles/code-review (जांचा गया 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. प्रकाशित 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (जांचा गया 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (जांचा गया 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (जांचा गया 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (जांचा गया 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (जांचा गया 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. प्रकाशित 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (जांचा गया 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. प्रकाशित 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (जांचा गया 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. प्रकाशित 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (जांचा गया 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. प्रकाशित 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (जांचा गया 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. प्रकाशित 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (जांचा गया 2026-11-24; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Claude Ship." संस्करण f489825c, 2026-11-24. https://mimirwiki.com/hi/wiki/claude-ship

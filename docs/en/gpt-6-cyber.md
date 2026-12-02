---
title: "GPT-6 Cyber"
subtitle: "Cybersecurity-specialized AI model by OpenAI in the Daybreak Red tier for authorized vulnerability research"
canonical_url: https://mimirwiki.com/wiki/gpt-6-cyber
language: en
page_class: entity
revision_sha256: bff253d3e1b40f7b917a542ae9082ecc8503850b0db0af7361e6c39448a3d611
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/wiki/gpt-6-cyber.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> First introduced by OpenAI on November 5, 2026, GPT-6 Cyber is a security-focused variant of GPT-6 Astra and the successor to GPT-5.6 Cyber within OpenAI's Daybreak Red program. On December 1, 2026, at AWS re:Invent, OpenAI and AWS expanded availability of GPT-6 Cyber to eligible, approved customers on Amazon Bedrock alongside Daybreak Blue models GPT-6 Sol and GPT-6 Luna. OpenAI also announced up to $25 million in OpenAI-funded AWS credits ($50,000 per eligible essential-services customer, expiring March 31, 2027) and planned integration with AWS Continuum.

GPT-6 Cyber (listed on Amazon Bedrock as Daybreak Red: GPT-6 Cyber) is a cybersecurity-specialized AI model developed by OpenAI for authorized vulnerability discovery, exploit validation, and defensive remediation.

**Also known as:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## Key facts

- **Developer:** OpenAI [1]
- **Initial launch:** November 5, 2026 [1]
- **Bedrock launch:** December 1, 2026 (eligible customers) [2]
- **Program tier:** Daybreak Red (variant of GPT-6 Astra) [6]
- **Context window:** 1,050,000 tokens (Amazon Bedrock) [6]

## Basic facts

- **Model name:** GPT-6 Cyber (Daybreak Red: GPT-6 Cyber) [6]
- **Developer:** OpenAI [1]
- **Initial announcement:** November 5, 2026 [1]
- **Bedrock launch:** December 1, 2026 [6]
- **Lineage:** Variant of GPT-6 Astra; successor to GPT-5.6 Cyber [6]
- **Access policy:** Restricted to approved customers (Trusted Access) [6]
- **Context window:** 1,050,000 tokens [6]
- **Fine-tuning:** Not supported on Amazon Bedrock [6]
- **EOL floor:** No sooner than December 1, 2027 [6]
- **Credit program:** Up to $25M total ($50K per eligible customer) [2]

## GPT-6 Cyber overview and model lineage

GPT-6 Cyber is a cybersecurity-specialized AI model developed by OpenAI and positioned within the Red tier of OpenAI's Daybreak security program. According to the Amazon Bedrock model card, Daybreak Red: GPT-6 Cyber is a cybersecurity-specialized variant of OpenAI GPT-6 Astra and the direct successor to GPT-5.6 Cyber.[6]

OpenAI originally introduced GPT-6 Cyber on November 5, 2026, describing it as a model trained to find and validate exploitable vulnerabilities and assist with remediation while adhering to strict researcher-defined scope boundaries. OpenAI and AWS distinguish Daybreak Red (GPT-6 Cyber) from Daybreak Blue, which encompasses GPT-6 Sol and GPT-6 Luna.[1][2][3]

## GPT-6 Cyber reported capabilities and scope alignment

In its November 5, 2026 announcement, OpenAI reported that GPT-6 Cyber scored 48.5% on ExploitGym, a benchmark measuring whether a model can exploit a specified vulnerability, up from 32.1% for GPT-5.6 Cyber (a 51% relative improvement). OpenAI also stated that internal researchers used GPT-6 Cyber to develop 948 privilege escalation exploits in Linux and identify 81 previously unknown high-severity vulnerabilities in Firefox.[1]

To limit unintended out-of-scope testing, OpenAI trained GPT-6 Cyber specifically on boundary compliance. In OpenAI's alignment evaluation, the model avoided exploiting out-of-scope services in 99.93% of tests without its deployment prompt and in 100% of tests with the deployment prompt.[1]

## GPT-6 Cyber on Amazon Bedrock and governance controls

On December 1, 2026, at AWS re:Invent, OpenAI and AWS announced that GPT-6 Cyber (Daybreak Red) and GPT-6 Sol and GPT-6 Luna (Daybreak Blue) were available on Amazon Bedrock for eligible, approved customers in supported regions. On Bedrock, GPT-6 Cyber supports a 1,050,000-token context window, does not support fine-tuning, and is accessible via both the bedrock-runtime and bedrock-mantle endpoints.[2][3][6]

Because of its offensive-security utility, access on Amazon Bedrock is restricted under AWS Trusted Access programs. Customers must also choose a safety-retention configuration: enrolling in Private Safety Processing (public preview), which stores retained content in a customer-owned Amazon S3 bucket encrypted with a customer AWS KMS key, or using Amazon-managed storage via the aws_review data retention mode. Amazon Bedrock lists an end-of-life floor of no sooner than December 1, 2027, with at least a six-month legacy period.[6]

## GPT-6 Cyber credit program, AWS Continuum, and roadmap

Alongside the Bedrock launch, OpenAI announced up to $25 million in OpenAI-funded AWS credits for eligible AWS customers in essential-services industries, including healthcare and financial services. Each qualifying organization can receive up to $50,000 toward eligible Daybreak models on Amazon Bedrock, with credits expiring on March 31, 2027. Eligibility for the credit program is separate from model access approval.[2][4][5]

OpenAI and AWS also announced plans to connect AWS Continuum for code vulnerabilities with Daybreak and Codex so security teams can prioritize exploitable flaws using live AWS network and permission evidence, and cited JPMorgan Chase as an enterprise customer applying OpenAI Cyber models on Bedrock for red teaming and penetration testing. OpenAI additionally previewed that GPT-6.2 Cyber is coming soon to Bedrock, though its exact release date, actual credit disbursements, and measured enterprise deployment outcomes remain unconfirmed as of December 2, 2026.[2][4]

## Frequently asked questions

### When was GPT-6 Cyber first released versus launched on Amazon Bedrock?

OpenAI first introduced GPT-6 Cyber on November 5, 2026. The December 1, 2026 announcement at AWS re:Invent expanded availability to eligible Amazon Bedrock customers. [1][2]

### What is the difference between Daybreak Red and Daybreak Blue on Amazon Bedrock?

Within OpenAI's Daybreak program on Amazon Bedrock, Daybreak Red refers to GPT-6 Cyber, whereas Daybreak Blue refers to GPT-6 Sol and GPT-6 Luna. [2][3]

### Who can access GPT-6 Cyber on Amazon Bedrock?

Access is limited to approved, eligible customers under Trusted Access programs in supported AWS regions. Users must also enable either Private Safety Processing with their own S3 bucket and KMS key or Amazon-managed aws_review data retention. [6]

### How does the OpenAI Daybreak AWS credit program work?

OpenAI announced up to $25 million in OpenAI-funded AWS credits for eligible AWS customers in essential-services sectors, offering up to $50,000 per eligible customer toward qualifying Daybreak models on Bedrock. The credits expire on March 31, 2027, and credit eligibility is separate from model access approval. [2][5]

## Quotable sentences

- OpenAI introduced GPT-6 Cyber on November 5, 2026, reporting a 48.5% ExploitGym score compared with 32.1% for GPT-5.6 Cyber. [1]
- AWS documentation describes Daybreak Red: GPT-6 Cyber as a cybersecurity-specialized variant of GPT-6 Astra and the successor to GPT-5.6 Cyber with a 1,050,000-token context window. [6]
- On December 1, 2026, OpenAI and AWS made Daybreak Red (GPT-6 Cyber) and Daybreak Blue (GPT-6 Sol and GPT-6 Luna) available on Amazon Bedrock for eligible customers. [2][3][4]
- OpenAI announced up to $25 million in OpenAI-funded AWS credits ($50,000 per eligible essential-services customer) expiring March 31, 2027. [2][4][5]
- Bedrock access to GPT-6 Cyber requires Trusted Access approval and either Private Safety Processing (customer S3/KMS) or Amazon-managed aws_review retention. [6]
- OpenAI previewed GPT-6.2 Cyber as coming soon to Amazon Bedrock, without announcing a specific release date. [2]

## Timeline

- 2026-11-05: OpenAI introduces GPT-6 Cyber, reporting ExploitGym gains over GPT-5.6 Cyber and scope-alignment evaluations for authorized security research. [1]
- 2026-12-01: OpenAI and AWS launch Daybreak Red: GPT-6 Cyber and Daybreak Blue models on Amazon Bedrock for eligible customers, alongside up to $25 million in AWS credits and planned AWS Continuum integration. [2][3][4]
- 2027-03-31: Scheduled expiration date for OpenAI-funded Daybreak AWS credits announced at AWS re:Invent 2026. [2]

## Sources

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. published 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (checked 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. published 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (checked 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (checked 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). published 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (checked 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (checked 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. published 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (checked 2026-12-02; tier 3: official site)

## Cite this page

Mimirwiki. "GPT-6 Cyber." Version bff253d3, 2026-12-02. https://mimirwiki.com/wiki/gpt-6-cyber

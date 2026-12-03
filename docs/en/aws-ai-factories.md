---
title: "AWS AI Factories"
subtitle: "Dedicated, AWS-managed AI infrastructure deployed in customer data centers"
canonical_url: https://mimirwiki.com/wiki/aws-ai-factories
language: en
page_class: entity
revision_sha256: 33510d0f1dd2fdc7bfba937d7322930b7dd59bb982800673646afd481697898e
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/wiki/aws-ai-factories.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories is an Amazon Web Services offering that deploys dedicated, fully managed AI hardware and AWS services inside a customer's own data center. Customers supply space, power, and cooling while AWS operates Trainium and NVIDIA GPU clusters, networking, and Amazon Bedrock. On December 2, 2026, AWS added on-premises Anthropic Claude and OpenAI models via Amazon Bedrock in AWS AI Factories.

AWS AI Factories is a managed infrastructure service from Amazon Web Services (AWS) that deploys and operates dedicated AWS AI compute, networking, storage, and AI software services inside a customer's own or co-located data center. First introduced on December 2, 2025, AWS AI Factories uses customer-supplied physical space, power, and cooling while AWS manages the hardware and services to AWS Region operational and security standards. On December 2, 2026, AWS announced that Anthropic Claude and OpenAI models became available on-premises through Amazon Bedrock inside AWS AI Factories, keeping inference, prompts, and outputs within the customer's facility. Separately, AWS and Anthropic introduced Claude Managed Agents for Amazon Bedrock in public preview across 14 AWS Regions.

**Also known as:** Amazon Web Services AI Factories, AI Factories

## Key facts

- **Initial launch:** 2025-12-02 [1]
- **Claude and OpenAI added:** 2026-12-02 [2]
- **Deployment timeline:** Approximately 3 to 6 months after site handover (as of 2026-12-03) [4]
- **Security isolation:** AWS Nitro v7 Zero Operator Access (as of 2026-12-03) [6]
- **Pricing model:** Custom per customer assessment (as of 2026-12-03) [4]

## Basic facts

- **Provider:** Amazon Web Services (AWS) [1]
- **Deployment location:** Customer-owned or co-located data centers [4]
- **Customer responsibility:** Data center space, power, and cooling [5]
- **AI accelerators:** AWS Trainium (Trn3, Trn4 UltraServers) and NVIDIA GPUs (P6/P7 UltraServers) (as of 2026-12-03) [4]
- **Core AI services:** Amazon Bedrock, Amazon SageMaker AI [4]
- **On-premises model partners:** Anthropic (Claude) and OpenAI (availability varies by geography) (as of 2026-12-03) [2]
- **Networking:** Elastic Fabric Adapter (EFA), NVLink, private AWS Direct Connect PoP [4]
- **Storage services:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx for Lustre [4]
- **Console access:** Standard AWS Management Console and parent Region APIs [4]

## AWS AI Factories overview and infrastructure architecture

AWS AI Factories is a dedicated on-premises AI infrastructure service launched by Amazon Web Services on December 2, 2025 for enterprises, regulated industries, and public sector organizations with strict data residency and sovereignty requirements.[1][3] Customers supply physical data center space, power, and cooling in facilities they own or lease through a co-location provider, while AWS deploys and manages the full hardware and software stack end to end under service-specific Service Level Agreements (SLAs).[4][5][6]

Each AWS AI Factory is built using the same AWS-designed compute, networking, and storage architecture deployed in public AWS Regions, and appears alongside Availability Zones in authorized customer AWS accounts through the standard AWS Management Console and parent Region APIs.[4] Supported AI accelerators listed in the AWS FAQ include [AWS Trainium](https://mimirwiki.com/wiki/aws-trainium) (`Trn3 UltraServers` and `Trn4 UltraServers`) and [NVIDIA](https://mimirwiki.com/wiki/nvidia) GPUs (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers`, and `P7-VeraRubin UltraServers`), alongside general-purpose (`M`), compute (`C`), memory (`R`), and storage (`I`) Amazon EC2 families.[4]

Networking relies on petabit-scale non-blocking Elastic Fabric Adapter (EFA) fabric, NVLink, a private AWS Direct Connect Point of Presence (PoP) inside the facility for local on-premises connectivity, and AWS Global Network links to the parent AWS Region.[3][4] Included storage comprises Amazon S3 Express One Zone directory buckets, Amazon FSx for Lustre, and Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] Customers can run Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise, and NVIDIA Run:ai across single-customer multi-account or trusted multi-tenant community deployments.[4]

## AWS AI Factories December 2026 on-premises model expansion

On December 2, 2026, during AWS re:Invent, AWS announced that AWS AI Factories now offers [Anthropic](https://mimirwiki.com/wiki/anthropic) [Claude](https://mimirwiki.com/wiki/claude) models and [OpenAI](https://mimirwiki.com/wiki/openai) models on-premises through Amazon Bedrock.[2][8] Under this deployment model, inference runs entirely on the accelerators located inside the customer's data center, using the same Amazon Bedrock APIs available in AWS Regions while keeping prompts and completions inside the customer's security perimeter.[2][5][6]

According to Amazon and Anthropic announcements, supported Claude model families in AWS AI Factories include [Claude Opus](https://mimirwiki.com/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku, and [Claude Fable](https://mimirwiki.com/wiki/claude-fable-5-2), with Claude Fable and overall model availability varying by geography and approved territories.[2][5][6] Organizations can also connect Anthropic client tools, including Claude Code, Claude Cowork, and the Claude chat experience, to Amazon Bedrock endpoints running inside their AWS AI Factory.[6]

AWS and Anthropic stated that neither AWS nor third-party model providers access customer content or use customer data for model training.[4][6] Security isolation is reinforced by AWS Nitro v7, which provides Zero Operator Access for AWS Trainium and NVIDIA GPUs, alongside Amazon Bedrock Zero Operator Access during inference.[6][8] Anthropic noted that customers and AWS jointly agree on operator nationality and security clearance requirements, and that Anthropic's Enterprise Frontier Safeguards (in public beta) are available for these deployments.[5] Amazon and Anthropic named Akbank (Türkiye), Forlex (Brazil), and Petrobras (Brazil) among organizations evaluating or planning AWS AI Factories deployments, alongside HUMAIN cited on the AWS product page.[3][5][6]

## AWS AI Factories compared with Claude Managed Agents for Amazon Bedrock

Alongside the December 2, 2026 on-premises AWS AI Factories announcement, AWS and Anthropic introduced **Claude Managed Agents for Amazon Bedrock**, a separate service in public preview with a distinct deployment environment and scope.[6][7] AWS published the preview announcement on December 1, 2026, while Amazon and Anthropic highlighted both releases together on December 2, 2026.[5][6][7]

| Dimension | AWS AI Factories (Claude via Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| Core offering | Dedicated AWS-managed AI hardware and services in a customer data center | Managed agent execution harness tuned by Anthropic and operated by AWS |
| Execution environment | Customer-owned or co-located data center (on-premises) | Public AWS Regions (14 Regions at preview launch) |
| Release stage (as of 2026-12-03) | Available in approved geographies via customer assessment | Public preview |
| Pricing structure | Custom infrastructure and model commercial terms | No additional charge for Managed Agents; pay for Claude models and AWS resources |
| Governance and isolation | AWS Nitro v7 Zero Operator Access; prompts and outputs stay on-premises | Agent memory/sessions in Bedrock, tools/code in customer AWS account, IAM/CloudTrail/CloudWatch |

In Claude Managed Agents for Amazon Bedrock, developers define long-running autonomous agents that plan, write and execute code, call tools, and retain session memory across tasks, with data encrypted at rest and not shared with Anthropic.[6][7] Unlike AWS AI Factories, which places physical compute hardware inside customer facilities, Claude Managed Agents operates in 14 AWS Regions across North America, South America, Europe, and Asia Pacific.[7]

## AWS AI Factories deployment timeline, pricing, and current scope

Deploying an AWS AI Factory begins with an engagement with an AWS account team for requirements scoping, site readiness assessment, data center preparation, and hardware configuration.[4] AWS estimates deployment takes approximately 3 to 6 months once the customer's data center is ready and handed over to AWS, depending on configuration complexity and component availability.[4] Customers can scale capacity over time, adopt newer EC2 accelerator generations, and reserve compute through Amazon EC2 Capacity Reservations.[4]

Pricing for AWS AI Factories is not published as a standard public rate card; AWS states that pricing is tailored to each deployment based on location, scale, selected accelerators and services, and existing facility infrastructure after a joint initial assessment.[4] Commercial pricing for Claude and OpenAI models inside AWS AI Factories is likewise customized based on selected models and usage through Anthropic, OpenAI, or AWS account teams.[4] As of December 3, 2026, the complete list of approved countries and geographies, exact OpenAI model variants supported on-premises, customer-specific contract terms, and hardware bill-of-materials combinations are not publicly disclosed.[2][4][5]

## Frequently asked questions

### Where does model inference run when using Claude on AWS AI Factories?

Inference, including prompts and completions, runs entirely on dedicated AWS-managed accelerators installed inside the customer's own or co-located data center, keeping customer data within the customer's physical and security perimeter. [2][5][6]

### How does AWS AI Factories differ from Claude Managed Agents for Amazon Bedrock?

AWS AI Factories deploys dedicated physical AI infrastructure and Amazon Bedrock inside a customer's own data center. Claude Managed Agents for Amazon Bedrock is a separate public-preview cloud service operated in 14 AWS Regions for running long-lived autonomous Claude agents. [6][7]

### Can AWS operators or model providers access customer data in AWS AI Factories?

AWS and Anthropic state that AWS Nitro v7 and Amazon Bedrock enforce Zero Operator Access for AWS Trainium and NVIDIA GPUs, so neither AWS operators nor model providers access customer content or use it to train models. [2][4][6]

### How long does it take to deploy an AWS AI Factory and how is it priced?

AWS estimates approximately 3 to 6 months after the customer's data center is prepared and handed over to AWS. Pricing for both the infrastructure and on-premises Claude or OpenAI models is custom-quoted following a joint assessment. [4]

### Which AI accelerators are supported in AWS AI Factories?

According to the AWS AI Factories FAQ as of December 2026, supported options include AWS Trainium (Trn3 and Trn4 UltraServers) and NVIDIA GPUs (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300, and P7-VeraRubin UltraServers), and multiple accelerator types can be combined in one deployment. [4]

## Quotable sentences

- Amazon Web Services first introduced AWS AI Factories on December 2, 2025 to deploy dedicated, AWS-managed AI infrastructure inside customer data centers. [1]
- On December 2, 2026, AWS announced that Anthropic Claude and OpenAI models became available on-premises through Amazon Bedrock inside AWS AI Factories, with model availability varying by geography. [2]
- In AWS AI Factories, customers supply data center space, power, and cooling while AWS deploys and operates the infrastructure under AWS Region security standards and service-specific SLAs. [4][5][6]
- AWS Nitro v7 provides Zero Operator Access for AWS Trainium and NVIDIA GPUs in AWS AI Factories, and neither AWS nor model providers use customer data for model training. [4][6]
- AWS estimates AWS AI Factories deployment takes approximately 3 to 6 months after data center readiness and handover, with custom pricing determined after a joint assessment. [4]
- Claude Managed Agents for Amazon Bedrock is a separate public-preview cloud service announced on December 1, 2026 and available across 14 AWS Regions with no additional charge beyond model and AWS resource usage. [7]

## Timeline

- 2025-12-02: AWS launches AWS AI Factories to provide dedicated, AWS-managed AI infrastructure in customer data centers. [1]
- 2026-12-01: AWS announces Claude Managed Agents for Amazon Bedrock in public preview across 14 AWS Regions. [7]
- 2026-12-02: AWS, Amazon, and Anthropic announce on-premises availability of Anthropic Claude and OpenAI models via Amazon Bedrock in AWS AI Factories. [2][5][6]

## Sources

1. Introducing AWS AI Factories - AWS. Amazon Web Services. published 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (checked 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. published 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (checked 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (checked 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (checked 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. published 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (checked 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. published 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (checked 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (checked 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. published 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (checked 2026-12-03; tier 2: academic or news)

## Cite this page

Mimirwiki. "AWS AI Factories." Version 33510d0f, 2026-12-03. https://mimirwiki.com/wiki/aws-ai-factories

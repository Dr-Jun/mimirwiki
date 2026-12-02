---
title: "AWS Greenlight"
subtitle: "AWS automated reasoning service that converts business rules into verified external policies for AI agents"
canonical_url: https://mimirwiki.com/wiki/aws-greenlight
language: en
page_class: entity
revision_sha256: b4341326046c25c753783e4537989ecc0863f086b9c39becb3bb1a70870b0ed0
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/wiki/aws-greenlight.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> Announced in preview on December 1, 2026, at AWS re:Invent, AWS Greenlight translates natural-language or documented procedures into formal logic and uses its Dogwood analyzer to search every possible sequence of agent tool calls in a session before policies are activated. Unlike unit tests that check only written examples, Greenlight reports whether a rule is Verified, Not verified (with a counterexample trace), or Inconclusive, and can replay prior call logs to preview enforcement impact. General availability timing and post-preview scope remain unannounced.

AWS Greenlight (officially documented as AWS Greenlight for Agents) is an Amazon Web Services (AWS) automated reasoning service that converts documented business rules into external policies governing which tool calls an AI agent can execute.

**Also known as:** AWS Greenlight for Agents

## Key facts

- **Provider:** Amazon Web Services (AWS) [1]
- **Preview release:** December 1, 2026 (AWS re:Invent) [1]
- **Core technology:** Automated reasoning / formal logic (Dogwood analyzer) [5]
- **Check outcomes:** Verified, Not verified (with trace), or Inconclusive [5]
- **Status (as of 2026-12-02):** Preview release under AWS Service Terms (as of 2026-12-02) [5]

## Basic facts

- **Service name:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Provider:** Amazon Web Services (AWS) [1]
- **Announcement date:** December 1, 2026 [1]
- **Release stage:** Preview (subject to change) [5]
- **Verification engine:** Dogwood analyzer (formal logic solver) [6]
- **Enforcement layer:** External deterministic tool-call policies [3]
- **Related AWS tech:** Same automated reasoning class as IAM Access Analyzer [5]
- **Early partner interest:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## AWS Greenlight overview and December 2026 preview

AWS Greenlight (AWS Greenlight for Agents) was announced in preview by Amazon Web Services on December 1, 2026, during AWS re:Invent.[1][2][3] AWS positions the service as an external deterministic control layer for autonomous AI agents, applying formal automated reasoning techniques that AWS has used for a decade in systems such as IAM Access Analyzer.[3][5]

In its launch announcement, Amazon named Accenture, Datadog, Delta Air Lines, PwC, Salesforce, and ServiceNow among organizations exploring AWS Greenlight to enforce business boundaries on autonomous agents without requiring in-house formal-methods specialists.[3]

## How AWS Greenlight converts rules and verifies agent policies

Organizations supply documented procedures or natural-language business rules to AWS Greenlight, which translates them into enforceable policies controlling which tool calls an AI agent may make.[5] Before activation, Greenlight converts those policies into formal logic and runs a solver across every possible sequence of tool calls within a session to check whether any path violates the intended rule.[5]

In AWS's refund example, if company policy requires manager approval for any refund over $500.00, Greenlight generates a policy denying larger refunds until the approval tool call occurs, replays prior call history to show which historical calls would have been blocked, and verifies that no call sequence in a session can bypass approval.[5]

## AWS Greenlight Dogwood analyzer results and documented limitations

According to the AWS Greenlight User Guide, policy checks are performed by the Dogwood analyzer using the policy set, the generated tool schema, and assumptions about how the platform records calls.[6] Each check returns an explicit status alongside its assumptions: Verified, Verified assuming (when a tool's return behavior cannot be inspected directly), Verified not replayed, Holds only for these spellings (for exact-string or pattern rules), Not verified (returning a counterexample call trace), or Inconclusive.[5][6]

AWS documents separate policy analysis, permissions check, and network check limitations, noting that exact-string rules do not automatically cover alternate spellings of the same value and that Greenlight cannot inspect internal logic inside an external tool call's return value.[6]

## AWS Greenlight preview status and unconfirmed items

AWS Greenlight for Agents is provided as a preview release under AWS Service Terms and remains subject to change.[5]

As of December 2, 2026, AWS has not announced a general availability (GA) release date, post-preview pricing or expanded platform coverage, or independently measured production compliance outcomes across adopting enterprises.[1][5][7]

## Frequently asked questions

### How does AWS Greenlight enforce natural-language business rules on AI agents?

AWS Greenlight converts documented or natural-language business rules into formal policies controlling agent tool calls, replays prior call logs to preview impact, and uses formal-logic verification to check every possible call sequence before enforcement. [5]

### What is the Dogwood analyzer in AWS Greenlight?

The Dogwood analyzer is AWS Greenlight's automated reasoning engine that reads the policy set, tool schemas, and platform recording assumptions to return statuses such as Verified, Not verified (with a counterexample trace), or Inconclusive. [5][6]

### What limitations does AWS document for AWS Greenlight?

AWS notes that Greenlight cannot see what an external tool call actually returns internally, that exact-string or pattern policies only hold for those specific spellings, and that preview features are subject to change. [5][6]

### Is AWS Greenlight generally available?

No. As of December 2, 2026, AWS Greenlight for Agents is in preview release under AWS Service Terms, and no general availability date has been announced. [1][5]

## Quotable sentences

- AWS announced AWS Greenlight for Agents in preview on December 1, 2026, during AWS re:Invent. [1][2][3]
- AWS Greenlight converts business rules into external policies controlling AI agent tool calls and verifies them using formal-logic automated reasoning. [3][5]
- AWS Greenlight uses the Dogwood analyzer to return statuses including Verified, Not verified with a counterexample trace, or Inconclusive, while listing explicit assumptions. [5][6]
- AWS Greenlight can replay prior call logs before enabling a policy to show which historical actions would have been blocked. [5]
- Amazon listed Accenture, Datadog, Delta Air Lines, PwC, Salesforce, and ServiceNow among companies exploring AWS Greenlight. [3]

## Timeline

- 2026-12-01: AWS announces the preview release of AWS Greenlight for Agents at AWS re:Invent, publishing user documentation and limitations. [1][2][3][5]

## Sources

1. AWS Greenlight Preview Announcement. Amazon Web Services. published 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (checked 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. published 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (checked 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). published 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (checked 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (checked 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (checked 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (checked 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (checked 2026-12-02; tier 3: official site)

## Cite this page

Mimirwiki. "AWS Greenlight." Version b4341326, 2026-12-02. https://mimirwiki.com/wiki/aws-greenlight

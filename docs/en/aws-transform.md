---
title: "AWS Transform"
subtitle: "Agentic cloud migration and continuous software modernization service by Amazon Web Services"
canonical_url: https://mimirwiki.com/wiki/aws-transform
language: en
page_class: entity
revision_sha256: c5f08a54a7305de3b33ffb4e3e393c13a17ccc973474d05983a1fdde20a99db1
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/aws-transform.md
  txt: https://mimirwiki.com/wiki/aws-transform.txt
  json: https://mimirwiki.com/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/wiki/aws-transform.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform is an AWS service for legacy cloud migration, mainframe and Windows modernization, and continuous technical-debt remediation across GitHub, GitLab, and Bitbucket repositories. Continuous modernization reached general availability on August 3, 2026, and November 2026 re:Invent updates added application-centric migration, AWS Health lifecycle-event links, a preview mainframe build agent, and Amazon EBS Adaptive Volumes (gp3a and io2a) support on November 30, 2026.

AWS Transform is an agentic cloud migration and software modernization service from Amazon Web Services (AWS) that helps enterprises migrate legacy workloads out of data centers, modernize mainframe and Windows applications, and continuously analyze and remediate technical debt across code repositories. On June 15, 2026, AWS introduced a continuous modernization preview in AWS Transform, which reached general availability on August 3, 2026 across supported AWS Regions with GitHub, GitLab, and Bitbucket repository integration. Ahead of and during AWS re:Invent in November 2026, AWS expanded AWS Transform with application-centric migration across the full lifecycle, OAuth onboarding and AWS Health lifecycle-event integration, a preview mainframe modernization build agent supporting Model Context Protocol (MCP) coding agents, and Amazon EBS Adaptive Volumes support for migration test and cutover instances.

**Also known as:** Amazon Web Services Transform, AWS Transform Continuous Modernization

## Key facts

- **Provider:** Amazon Web Services (AWS) [5]
- **Continuous Modernization:** Preview June 15, 2026; General Availability August 3, 2026 [5]
- **Supported Code Hosts:** GitHub, GitLab, and Bitbucket (with OAuth onboarding) (as of 2026-12-01) [1]
- **Nov. 29, 2026 Update:** Mainframe modernization build agent (preview, MCP-compatible) (as of 2026-12-01) [2]
- **Nov. 30, 2026 Update:** Amazon EBS Adaptive Volumes (gp3a, io2a) for test and cutover (as of 2026-12-01) [2]

## Basic facts

- **Developer:** Amazon Web Services (AWS) [5]
- **Service Category:** Cloud migration and continuous code modernization [6]
- **Core Workloads:** Data center migrations, mainframe, Windows, and enterprise codebases [6]
- **Repository Connectors:** GitHub organizations, GitLab groups, Bitbucket workspaces [5]
- **Interfaces:** Web application, CLI, Kiro Power, and MCP-compatible coding agents [2]
- **Security Integration:** AWS Security Agent and AWS Health planned lifecycle events (PLE) [1]

## AWS Transform continuous modernization capabilities

**AWS Transform** introduced continuous modernization in preview on June 15, 2026 and launched it to general availability on August 3, 2026 across all AWS Regions where AWS Transform is supported.[5][6] The capability connects to GitHub organizations, GitLab groups, and Bitbucket workspaces to run on-demand or scheduled analyses across enterprise repositories for technical debt, security issues (integrated with AWS Security Agent), agentic readiness, modernization readiness, and custom criteria.[5][6]

When remediation is available, **AWS Transform** runs analysis and code changes inside the customer's AWS account and opens pull requests or merge requests containing validated updates for human review.[5] Ahead of AWS re:Invent on November 19, 2026, AWS streamlined onboarding with OAuth connections and automatic execution-role creation, consolidated remediations into one pull request per repository, added custom transformation definitions (skills), and integrated **AWS Health** planned lifecycle events (PLE) such as AWS Lambda runtime end-of-support notices directly to affected code.[1]

## AWS Transform application-centric migration and mainframe build agent

On November 19, 2026, AWS extended **AWS Transform** with application-centric migration across the full lifecycle, enabling teams to discover application boundaries and dependencies, plan, migrate, validate, and track business applications rather than managing individual servers in isolation.[4]

On November 29, 2026, **AWS Transform for mainframe** introduced a preview modernization build agent at no additional charge in supported Regions.[2] From approved requirements and an architect-reviewed architecture, the agent automates building a single business function or a full modernized application, delivers generated code and a requirement coverage report to Amazon S3, and can be triggered from the AWS Transform web app, Kiro, Claude Code, OpenAI Codex, Cursor, or any coding agent supporting the Model Context Protocol (MCP).[2]

## AWS Transform Amazon EBS Adaptive Volumes support

According to the official **AWS Transform** change log on November 30, 2026, AWS Transform for migrations added support for **Amazon EBS Adaptive Volumes** for migration test and cutover instances.[2][3] Teams can choose General Purpose SSD Adaptive (`gp3a`) or Provisioned IOPS SSD Adaptive (`io2a`) volume types directly in launch templates so that billing aligns with actual storage used rather than provisioned capacity.[2]

Industry coverage of AWS re:Invent 2026 from IT Pro noted the release as part of AWS's broader enterprise modernization push during the conference.[7]

## AWS Transform scope and unconfirmed details

Feature timelines and technical details in this **AWS Transform** article are sourced from AWS DevOps Blog announcements, AWS What's New releases, the AWS Transform User Guide change log and document history, and IT Pro reporting verified on December 1, 2026.[1][2][3][4][5][6][7] Customer-specific migration outcomes, independent cost-savings benchmarks, and general-availability dates for the mainframe modernization build agent preview remain unconfirmed as of December 1, 2026.[2]

## Frequently asked questions

### How much of migration and technical debt management can AWS Transform automate?

AWS Transform automates repository-wide technical debt, security, and readiness analysis on demand or on a schedule, generates validated remediation pull requests inside the customer's AWS account for human review, groups servers into application-centric migration workflows, and in preview builds modernized mainframe code with requirement coverage reports. [1][2][4][5]

### When did AWS Transform continuous modernization reach general availability?

AWS announced continuous modernization in preview on June 15, 2026 and launched it to general availability on August 3, 2026 across all AWS Regions where AWS Transform is supported. [5][6]

### What did AWS Transform add on November 29 and November 30, 2026?

On November 29, 2026, AWS Transform for mainframe added a preview modernization build agent that works with the web app, Kiro, and MCP-compatible coding agents. On November 30, 2026, AWS Transform for migrations added Amazon EBS Adaptive Volumes (gp3a and io2a) support for test and cutover instances. [2]

### Which source code platforms and developer tools integrate with AWS Transform?

AWS Transform continuous modernization connects to GitHub, GitLab, and Bitbucket via OAuth. Developers can also work through the AWS Transform web application, CLI, Kiro Power, and MCP-compatible coding agents. [1][2][5]

## Quotable sentences

- AWS introduced continuous modernization in AWS Transform in preview on June 15, 2026 and made it generally available on August 3, 2026. [5][6]
- AWS Transform continuous modernization connects to GitHub, GitLab, and Bitbucket via OAuth and opens pull or merge requests with validated remediations running in the customer's AWS account. [1][5]
- On November 19, 2026, AWS Transform added application-centric migration across discovery, planning, migration, validation, and tracking, along with AWS Health planned lifecycle event integration. [1][4]
- On November 29, 2026, AWS Transform for mainframe launched a preview modernization build agent at no extra charge that outputs code and a coverage report to Amazon S3. [2]
- The AWS Transform mainframe build agent can be invoked from the AWS Transform web app, Kiro, Claude Code, OpenAI Codex, Cursor, or any MCP-compatible coding agent. [2]
- On November 30, 2026, AWS Transform for migrations added support for Amazon EBS Adaptive Volumes (gp3a and io2a) in launch templates for test and cutover instances. [2]

## Timeline

- 2026-06-15: AWS announces the preview of continuous modernization in AWS Transform for autonomous technical-debt detection and remediation. [6]
- 2026-08-03: AWS Transform continuous modernization reaches general availability across supported AWS Regions. [5]
- 2026-11-19: AWS unveils re:Invent 2026 updates including application-centric migration, OAuth repository onboarding, custom skills, and AWS Health lifecycle-event integration. [1][4]
- 2026-11-29: AWS Transform for mainframe launches a preview modernization build agent supporting MCP-compatible coding agents. [2]
- 2026-11-30: AWS Transform for migrations adds Amazon EBS Adaptive Volumes (gp3a and io2a) support for test and cutover instances. [2]

## Sources

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. published 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (checked 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. published 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (checked 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. published 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (checked 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. published 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (checked 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. published 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (checked 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. published 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (checked 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. published 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (checked 2026-12-01; tier 2: academic or news)

## Cite this page

Mimirwiki. "AWS Transform." Version c5f08a54, 2026-12-01. https://mimirwiki.com/wiki/aws-transform

---
title: "Amazon Neptune Graph Sessions"
subtitle: "Managed scale-to-zero graph compute mode in Amazon Neptune Analytics designed for AI agents and intermittent workloads"
canonical_url: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
language: en
page_class: entity
revision_sha256: 79f070325aaabaf08a1997bd75678b1036c08300358fa6165f1f206ce785cd82
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions is a scale-to-zero graph compute mode in Amazon Neptune Analytics released on November 27, 2026. Starting at 4 s-NCU or 8 s-NCU with 2x memory headroom, sessions stop compute automatically after 15 minutes idle and resume in under 20 seconds while keeping graph data and vector indexes intact.

Amazon Neptune Graph Sessions is a managed compute mode in Amazon Neptune Analytics, launched to general availability by Amazon Web Services (AWS) on November 27, 2026, that runs smaller graphs with automatic memory scaling, automatic scale-to-zero after 15 minutes of inactivity, and automatic resume when the next query arrives. Unlike provisioned Neptune Analytics graphs that require a 16 m-NCU minimum and dedicated always-on compute, graph sessions start at 4 s-NCU or 8 s-NCU and retain graph data, vector indexes, and configuration while stopped. AWS designed the mode for AI agents, GraphRAG assistants, and per-tenant or intermittent analytics workloads.

**Also known as:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Key facts

- **General Availability:** November 27, 2026 (AWS) [1]
- **Starting Sizes & Headroom:** 4 s-NCU (up to 8 s-NCU) or 8 s-NCU (up to 16 s-NCU) (as of 2026-11-30) [1]
- **Auto-Stop & Resume:** Stops after 15 min idle; creates in ~30s; resumes in <20s (as of 2026-11-30) [2]
- **Available AWS Regions:** 10 Regions (US East/West, Asia Pacific, Europe) (as of 2026-11-30) [4]
- **Default Region Quotas:** Max 25 sessions; max 10 active sessions (adjustable) (as of 2026-11-30) [4]

## Basic facts

- **Provider:** Amazon Web Services (AWS) [1]
- **Parent Service:** Amazon Neptune Analytics [2]
- **Release Date:** November 27, 2026 [6]
- **Capacity Unit:** s-NCU (sessions Neptune capacity units) [1]
- **Idle Auto-Stop Delay:** 15 minutes with no traffic [3]
- **Graph Snapshots:** Not supported for Graph Sessions [4]
- **Configuration Parameter:** computeConfiguration (replaces deprecated provisionedMemory) [6]

## Amazon Neptune Graph Sessions architecture and scaling

Amazon Neptune Graph Sessions runs the same Neptune Analytics engine, APIs, console, and AWS Identity and Access Management (IAM) permissions as provisioned Neptune Analytics graphs, while changing how compute is allocated and billed.[2][5] Developers select between a provisioned graph and a graph session using the required `computeConfiguration` parameter introduced on November 27, 2026, when `provisionedMemory` was deprecated.[5][6]

Each graph session starts at either 4 s-NCU (sessions Neptune capacity units) or 8 s-NCU of working memory and includes memory headroom up to twice the starting size (up to 8 s-NCU for a 4 s-NCU session and up to 16 s-NCU for an 8 s-NCU session).[1] AWS states that graph sessions are created in about 30 seconds and target agentic workloads, GraphRAG assistants, and isolated per-tenant graphs where traffic is intermittent or unpredictable.[1][2]

## Amazon Neptune Graph Sessions automatic stop, resume, and billing

Amazon Neptune Graph Sessions manages compute lifecycle automatically without requiring manual start or stop calls.[3] While running, a session serves queries at full engine performance, emits Amazon CloudWatch metrics, and charges for compute per second based on memory used (never below the chosen starting size) plus storage.[3]

After 15 minutes with no traffic, a session stops automatically and scales compute to zero.[1][3] While stopped, AWS retains the session's graph data, vector indexes, and configuration so data does not need to be reloaded; the account pays only for retained storage and incurs no compute charge.[3][5] When a new query arrives, the session resumes automatically in under 20 seconds.[2][5]

## Amazon Neptune Graph Sessions versus provisioned graphs

AWS documentation distinguishes Amazon Neptune Graph Sessions from provisioned Neptune Analytics graphs by workload continuity, minimum size, and supported features.[1][4][5]

| Feature | Neptune Graph Sessions | Provisioned Graphs |
| --- | --- | --- |
| Minimum size | 4 s-NCU or 8 s-NCU | 16 m-NCU minimum |
| Compute behavior | Scales to zero after 15 min idle; resumes in <20s | Dedicated compute stays running until stopped or deleted |
| Best-fit workloads | AI agents, GraphRAG, per-tenant, intermittent queries | Steady 24/7 pipelines, large memory, strict first-query latency |
| Graph snapshots | Not supported | Supported (default quota 50 per Region) |
| Default Region quota | 25 total / 10 active sessions (adjustable) | 10 provisioned graphs (adjustable) |

As of November 30, 2026, Amazon Neptune Graph Sessions is available in 10 AWS Regions: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1`, and `eu-north-1`.[4] Throughput scales with vCPU, reaching about 40 requests per second at 4 vCPU, and if an account hits its Max Active Graph Sessions quota (default 10), a stopped session cannot auto-start when a query arrives.[4]

## Amazon Neptune Graph Sessions scope and unconfirmed details

Specifications in this Amazon Neptune Graph Sessions article come from AWS's November 27, 2026 announcement and Neptune Analytics user guide documentation verified on November 30, 2026.[1][2][3][4][5][6] Real-world workload billing totals, independent query latency benchmarks, and exact resume times under varied graph sizes remain unconfirmed outside AWS documentation.[1][2]

## Frequently asked questions

### How does Amazon Neptune Graph Sessions differ from provisioned Neptune Analytics graphs?

Neptune Graph Sessions starts at 4 or 8 s-NCU (compared with a 16 m-NCU minimum for provisioned graphs), automatically stops compute after 15 minutes idle, and resumes in under 20 seconds, whereas provisioned graphs keep dedicated compute running continuously and support graph snapshots. [1][4][5]

### Is graph data lost when a Neptune Graph Session scales to zero?

No. When a session stops automatically after 15 minutes with no traffic, AWS retains its graph data, vector indexes, and configuration so no reload is needed when it resumes, billing only for storage while stopped. [3][5]

### Which AWS Regions support Amazon Neptune Graph Sessions?

As of November 30, 2026, Neptune Graph Sessions is available in 10 Regions: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1, and eu-north-1. [4]

### What quotas apply to Amazon Neptune Graph Sessions?

Default adjustable per-Region quotas allow up to 25 total Graph Sessions and up to 10 active running sessions at once; reaching the active limit prevents stopped sessions from auto-starting on incoming queries. [4]

## Quotable sentences

- AWS launched Amazon Neptune Graph Sessions to general availability on November 27, 2026. [1][6]
- Neptune Graph Sessions starts at 4 s-NCU (with headroom up to 8 s-NCU) or 8 s-NCU (with headroom up to 16 s-NCU), compared with a 16 m-NCU minimum for provisioned graphs. [1]
- A Neptune Graph Session creates in about 30 seconds, stops automatically after 15 minutes without traffic, and resumes in under 20 seconds when a query arrives. [2][3]
- Stopped Neptune Graph Sessions retain graph data, vector indexes, and configuration with no compute charges, billing only for storage. [3][5]
- As of November 30, 2026, Neptune Graph Sessions is available in 10 AWS Regions, does not support graph snapshots, and has default adjustable quotas of 25 total and 10 active sessions per Region. [4]

## Timeline

- 2026-03-09: AWS expands Amazon Neptune Analytics availability to 14 additional AWS Regions. [6]
- 2026-10-30: AWS updates Neptune Analytics with bfs.path, Leiden community detection, and eigenvector centrality algorithms. [6]
- 2026-11-27: AWS launches Amazon Neptune Graph Sessions to general availability and introduces the computeConfiguration parameter. [1][6]

## Sources

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). published 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (checked 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (checked 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (checked 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (checked 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (checked 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "Amazon Neptune Graph Sessions." Version 79f07032, 2026-11-30. https://mimirwiki.com/wiki/amazon-neptune-graph-sessions

---
title: "Legged Robots"
subtitle: "Mobile robots that move using one or more articulated legs, including bipedal humanoids, quadrupeds, and wheel-legged platforms"
canonical_url: https://mimirwiki.com/wiki/legged-robots
language: en
page_class: concept
revision_sha256: be0de63b776a6f8205361d44a319a4b9a9f677cde962fd284ccbfecaf607993c
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/legged-robots.md
  txt: https://mimirwiki.com/wiki/legged-robots.txt
  json: https://mimirwiki.com/wiki/legged-robots.json
  jsonld: https://mimirwiki.com/wiki/legged-robots.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/legged-robots
  ja: https://mimirwiki.com/ja/wiki/legged-robots
  zh: https://mimirwiki.com/zh/wiki/legged-robots
  es: https://mimirwiki.com/es/wiki/legged-robots
  de: https://mimirwiki.com/de/wiki/legged-robots
  fr: https://mimirwiki.com/fr/wiki/legged-robots
  pt: https://mimirwiki.com/pt/wiki/legged-robots
  ru: https://mimirwiki.com/ru/wiki/legged-robots
  it: https://mimirwiki.com/it/wiki/legged-robots
  hi: https://mimirwiki.com/hi/wiki/legged-robots
  ar: https://mimirwiki.com/ar/wiki/legged-robots
---

# Legged Robots

> Legged robots are mobile robots that move using articulated legs, including bipedal humanoids, quadrupeds, and wheel-legged hybrids. On November 30, 2026, China's MOFCOM and Customs issued Announcement No. 63 (effective December 29, 2026) imposing dual-use export controls on high-spec legged and wheel-legged robots (2B905.a), high-torque integrated joints (2B905.b), and specialized software and technologies (2D905, 2E905), while exempting non-reconfigurable single- and two-legged robots from 2B905.a.

Legged robots are mobile robotic systems that traverse terrain using one or more articulated legs rather than relying solely on continuous wheels or tracks, encompassing bipedal humanoids, quadrupedal robots, and hybrid wheel-legged platforms. Commercial platforms such as Unitree's humanoid G1 and H1 and quadruped Go2 illustrate differing locomotion architectures designed for research, inspection, industrial manipulation, and rough-terrain mobility. On November 30, 2026, China's Ministry of Commerce (MOFCOM) and General Administration of Customs issued Announcement No. 63 of 2026 placing dual-use export controls on high-specification legged and wheel-legged robots, high-torque integrated joints, and specialized software and technologies, taking effect on December 29, 2026. Under the announcement, standalone single-legged or bipedal robots that cannot be reconfigured into controlled platforms are excluded from the 2B905.a hardware control category, while specialized legged-robot software (2D905) and technologies (2E905) apply broadly with an exception for basic research in motion control.

**Also known as:** Legged Robotics, Bipedal Robots, Quadruped Robots, 보행 로봇

## Key facts

- **Core Categories:** Bipedal humanoids, quadrupeds, and wheel-legged mobile robots [1]
- **China Export Control:** MOFCOM & GAC Announcement No. 63 of 2026 (issued Nov. 30, 2026) (as of 2026-12-01) [1]
- **Effective Date:** December 29, 2026 (China Dual-Use Export Control List update) (as of 2026-12-01) [1]
- **Controlled Joint Specs:** Peak torque > 200 N-m and torque density > 100 N-m/kg (2B905.b) (as of 2026-12-01) [1]
- **Hardware Exclusion:** Non-reconfigurable single- or two-legged robots excluded from 2B905.a (as of 2026-12-01) [1]

## Basic facts

- **Domain:** Robotics and autonomous mobility [1]
- **Main Locomotion Types:** Footed (quadruped, humanoid) and wheel-legged hybrid robots [1]
- **Key Hardware Module:** Integrated joint (motor, reducer, encoder, driver) [1]
- **Commercial Examples:** Unitree G1 (humanoid), H1 (bipedal humanoid), Go2 (quadruped) [4]
- **2026 Export Control Notice:** MOFCOM & General Administration of Customs Announcement No. 63 [1]
- **Control Codes:** 2B905.a, 2B905.b, 2D905 (software), 2E905 (technology) [1]

## Legged Robots locomotion structures and commercial platforms

**Legged robots** are defined in technical regulations as mobile robots that achieve locomotion using one or more legs, spanning purely footed systems (such as quadrupeds and bipedal humanoids) and wheel-legged hybrids that combine articulated legs with powered wheels.[1] Articulated limbs rely on **integrated joints** combining an electric motor, gear reducer, encoder, and driver into a single actuation module to manage balance, stepping, jumping, and obstacle climbing.[1]

Commercial product lines illustrate how form factors align with use cases: quadruped platforms such as Boston Dynamics' **Spot** (used for autonomous industrial inspection, research, and hazardous response with a 20.43 kg payload capacity and over 1,500 units deployed) and the Unitree **Go2** emphasize four-legged stability over uneven terrain, whereas bipedal humanoid platforms such as the Unitree **G1** and **H1** target human-scale workspaces, research, and general-purpose manipulation.[3][4][5][6]

## Legged Robots under China's November 30, 2026 export controls

On November 30, 2026, China's Ministry of Commerce (MOFCOM) and General Administration of Customs issued Joint Announcement No. 63 of 2026 adding specified **legged robots** and related items to China's Dual-Use Items Export Control List, effective **December 29, 2026**.[1][2] Under control code **2B905.a.1**, footed robots (reference HS code `8479897010`) require an export license if they meet any of seven thresholds: total weight at rated load >= 80 kg with battery (or >= 65 kg without battery), stable operation at >= 55 C or <= -30 C, radio or satellite communications, maximum speed >= 20 km/h, maximum range >= 15 km, maximum jump length >= 60 cm, or maximum climbing height >= 30 cm.[1]

Under **2B905.a.2**, wheel-legged robots share the same weight, extreme-temperature, and radio/satellite criteria, with higher mobility thresholds of >= 25 km/h speed, >= 25 km range, >= 100 cm jump length, or >= 80 cm climbing height.[1] Notably, Announcement No. 63 states that single-legged or bipedal robots that cannot be assembled into or separated from 2B905.a controlled items are **outside** the 2B905.a hardware control scope.[1]

## Legged Robots integrated joints, software, and technology scope

Beyond complete **legged robots**, Announcement No. 63 regulates three supporting layers effective December 29, 2026.[1] First, **2B905.b** (reference HS code `8479909040`) covers integrated joints specially designed for 2B905.a controlled robots that simultaneously exceed 200 N-m peak torque and 100 N-m/kg peak torque density.[1]

Second, **2D905** covers four software categories specially designed for all types of legged robots: robot operating systems, virtual simulation systems, cloud-edge-endpoint collaboration platforms, and data collection and model training systems.[1] Third, **2E905** covers ten specialized technologies (including robotic arm design, dexterous hands, compliant joints, multimodal sensors and fusion, motion and task control, task decision-making, human-robot interaction, localization and navigation, and multi-robot swarm coordination), with an explicit carve-out excluding motion and task control technology used for basic research (`2E905.f`).[1] Exporters of controlled items must apply to MOFCOM for licenses and declare dual-use codes on customs forms, while exporters of non-controlled items with close parameters must declare specific technical metrics.[1][2]

## Legged Robots scope and unconfirmed details

Technical definitions, export-control thresholds, and product examples in this **Legged Robots** article are sourced from MOFCOM and General Administration of Customs Announcement No. 63, MOFCOM's official Q&A, Boston Dynamics Spot specifications, and Unitree product pages verified on December 1, 2026.[1][2][3][4][5][6] Whether individual commercial robot models trigger specific control thresholds, how customs parameter verification will be enforced in practice, and actual export-licensing approval cases after December 29, 2026 remain unconfirmed as of December 1, 2026.[1][2]

## Frequently asked questions

### Which legged robots are covered by China's December 29, 2026 export controls?

MOFCOM and Customs Announcement No. 63 (2B905.a) covers footed and wheel-legged robots meeting specific thresholds in weight (>=80 kg with battery or >=65 kg without), extreme temperature (>=55 C or <=-30 C), radio/satellite communications, speed, range, jump length, or climbing height. Standalone single-legged or bipedal robots that cannot be reconfigured into controlled platforms are excluded from 2B905.a. [1]

### Do China's new legged-robot export controls also apply to components and software?

Yes. Announcement No. 63 also controls high-torque integrated joints (>200 N-m and >100 N-m/kg) specially designed for controlled robots (2B905.b), four categories of specialized legged-robot software (2D905), and ten core technologies (2E905), while exempting basic-research motion and task control technology. [1][2]

### How do quadruped, bipedal humanoid, and wheel-legged robots differ?

Quadruped robots (such as the Unitree Go2) use four legs for stability across uneven terrain, bipedal humanoids (such as the Unitree G1 and H1) mimic human posture for research and manipulation, and wheel-legged robots combine articulated legs with wheels for higher speed and range. [1][4][5][6]

### When do China's legged-robot export controls take effect?

Issued on November 30, 2026 by China's Ministry of Commerce and General Administration of Customs, Announcement No. 63 of 2026 officially takes effect on December 29, 2026. [1][2]

## Quotable sentences

- China's Ministry of Commerce and General Administration of Customs issued Announcement No. 63 on November 30, 2026 imposing dual-use export controls on specified legged-robot items effective December 29, 2026. [1][2]
- Under control code 2B905.a.1, footed robots meeting any threshold including >=80 kg weight with battery, >=55 C or <=-30 C operation, radio/satellite link, >=20 km/h speed, >=15 km range, >=60 cm jump, or >=30 cm climb require an export license. [1]
- Single-legged or bipedal robots that cannot be assembled into or separated from 2B905.a controlled items are explicitly excluded from the 2B905.a hardware control scope. [1]
- Integrated joints (2B905.b) specially designed for controlled legged robots are regulated when they have both peak torque above 200 N-m and torque density above 100 N-m/kg. [1]
- Control codes 2D905 and 2E905 cover specialized legged-robot operating systems, simulation, cloud-edge platforms, training systems, and ten core technologies, with an exemption for basic research in motion and task control. [1]
- Commercial legged-robot platforms span bipedal humanoids (such as Unitree G1 and H1) and quadruped robots (such as Boston Dynamics Spot and Unitree Go2). [3][4][5][6]

## Timeline

- 2026-11-30: China's MOFCOM and General Administration of Customs publish Announcement No. 63 of 2026 and an official Q&A on export controls for legged-robot hardware, joints, software, and technology. [1][2]
- 2026-12-29: Scheduled effective date of China's MOFCOM and Customs Announcement No. 63 of 2026 updating the Dual-Use Items Export Control List. [1]

## Sources

1. 商务部 海关总署公告2026年第63号 公布对部分腿式机器人相关物项实施出口管制的决定. Ministry of Commerce of China (MOFCOM) & General Administration of Customs. published 2026-11-30. https://www.mofcom.gov.cn/zcfb/dwmygl/art/2026/art_4eb550b2111c437ba73954be696bd8f9.html (checked 2026-12-01; tier 1: government or public registry)
2. 商务部新闻发言人就对部分腿式机器人相关物项实施出口管制答记者问. Ministry of Commerce of China (MOFCOM). published 2026-11-30. https://www.mofcom.gov.cn/syxwfb/art/2026/art_08f0172b6a7d492eb6fd8c6bdaaf8581.html (checked 2026-12-01; tier 1: government or public registry)
3. Spot - The Agile Mobile Robot. Boston Dynamics. published 2026-12-01. https://bostondynamics.com/products/spot/ (checked 2026-12-01; tier 3: official site)
4. Unitree G1 Humanoid Robot. Unitree Robotics. published 2026-12-01. https://www.unitree.com/g1 (checked 2026-12-01; tier 3: official site)
5. Unitree H1 Universal Humanoid Robot. Unitree Robotics. published 2026-12-01. https://www.unitree.com/h1 (checked 2026-12-01; tier 3: official site)
6. Unitree Go2 Quadruped Robot. Unitree Robotics. published 2026-12-01. https://www.unitree.com/go2 (checked 2026-12-01; tier 3: official site)

## Cite this page

Mimirwiki. "Legged Robots." Version be0de63b, 2026-12-01. https://mimirwiki.com/wiki/legged-robots

---
title: "SenseNova RoboRSI"
subtitle: "Embodied AI robotics framework and 27B open model by SenseTime combining VLA policies and code-as-policy"
canonical_url: https://mimirwiki.com/wiki/sensenova-roborsi
language: en
page_class: entity
revision_sha256: d97d19cba5fccb7796387bbfbba86d3882b1d091a3f20c0619cde77ae5a42208
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/wiki/sensenova-roborsi.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI is SenseTime's open embodied AI framework and 27B-parameter model (SenseNova-RoboRSI-27B) released in November 2026 that combines vision-language-action (VLA) policies with direct code-as-policy robot control. SenseTime reported a 34.7 score on the RoboDojo simulation benchmark (up from 10.0 for Preview) and real-arm trials of 9/10 block stacking on Piper X and 6/10 pick-and-place on Piper.

SenseNova RoboRSI is an embodied AI framework and 27-billion-parameter open model (`SenseNova-RoboRSI-27B`) released by SenseTime's SenseNova team in late November 2026 for building, evaluating, and recursively improving robotic manipulation agents. Unlike its earlier Preview release that relied primarily on predefined vision-language-action (VLA) skills, the full release integrates VLA execution with direct code-as-policy control over a unified toolset so the model can inspect proposed motions, execute partial segments, or write code to position grippers based on feedback. SenseTime reported a 34.7 average score on the RoboDojo simulation benchmark alongside real-robot trials on Piper and Piper X arms.

**Also known as:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Key facts

- **Developer:** SenseTime (OpenSenseNova / SenseNova team) [2]
- **Model Size & Release:** SenseNova-RoboRSI-27B Full Release (Nov. 25-27, 2026) (as of 2026-11-30) [1]
- **Control Architecture:** Unified VLA + Code-as-Policy via model-harness co-evolution [1]
- **RoboDojo Sim Benchmark:** 34.7 average score (3.47x Preview's 10.0, developer-reported) (as of 2026-11-26) [2]
- **Real-Robot Trials:** 9/10 block stacking (Piper X); 6/10 pick-and-place (Piper) (as of 2026-11-26) [2]

## Basic facts

- **Developer:** SenseTime (SenseNova) [2]
- **Released Model:** SenseNova-RoboRSI-27B [5]
- **Release Dates:** Nov. 25, 2026 (blog); Nov. 26, 2026 (news); Nov. 27, 2026 (HF) [1]
- **Core Paradigm:** VLA + Code as Policy with unified toolset [1]
- **Simulation Benchmark:** RoboDojo (dual-arm manipulation benchmark) [6]
- **Open Repositories:** GitHub (OpenSenseNova) and Hugging Face (sensenova) [3]

## SenseNova RoboRSI VLA and code-as-policy architecture

SenseNova RoboRSI is described by SenseTime's SenseNova team as a unified framework for building, evaluating, and recursively improving embodied agents through model-harness co-evolution.[1][3][4] In the earlier `SenseNova-RoboRSI-27B-Preview` version, developers supplied task-specific skills and the model primarily called predefined vision-language-action (VLA) policies to move the robot.[1][2]

In the `SenseNova-RoboRSI-27B` Full Release announced on November 25 and 26, 2026, SenseTime gave every task a unified toolset so the 27-billion-parameter model can decide autonomously when to invoke a VLA policy, inspect a VLA-proposed motion, execute only part of a trajectory, or write code directly to position a robotic gripper and coordinate subsequent actions based on execution feedback.[1][2][4]

## Distinguishing RoboDojo simulation benchmarks from real-robot trials

SenseNova RoboRSI documentation and announcements separate **simulation evaluation** from **physical robot trials**, which use different tasks, hardware, and success metrics.[2][5][6]

- **Simulation benchmark (RoboDojo)**: RoboDojo evaluates dual-arm robot manipulation across object interaction, spatial reasoning, memory, and long-horizon tasks.[6] SenseTime reported that `SenseNova-RoboRSI-27B` achieved an average score of **34.7 points** on RoboDojo, which is 3.47 times the Preview version's score of 10.0 and above the score recorded for GPT-6-Astra by the RoboDojo team.[2]
- **Physical robot trials (sim-to-real transfer)**: Using weights learned in simulation, SenseTime reported that the full release stacked blocks in **9 out of 10 trials** on a **Piper X** robotic arm and picked and placed a variety of objects in **6 out of 10 trials** on a **Piper** robotic arm.[2]

## SenseNova RoboRSI open-source repositories and model card

SenseTime distributed the SenseNova RoboRSI framework, benchmark integration, and model weights across public GitHub and Hugging Face repositories.[3][4][5][6] The GitHub repository (`OpenSenseNova/SenseNova-RoboRSI`) hosts the technical write-up (`docs/sensenova-roborsi-27b.md`) and the RoboDojo evaluation integration (`benchmarks/robodojo/README.md`), while Hugging Face hosts the `sensenova/SenseNova-RoboRSI-27B` model card (updated November 27, 2026) and the November 25, 2026 community technical blog post.[1][3][4][5][6]

## SenseNova RoboRSI scope and unconfirmed details

Performance scores, task counts, and architectural details in this SenseNova RoboRSI article come exclusively from SenseTime's official news release, Hugging Face model card and blog post, and GitHub documentation verified on November 30, 2026.[1][2][3][4][5][6] Independent third-party reproduction across other robotic hardware or environments and long-duration operational reliability remain unconfirmed.[2]

## Frequently asked questions

### What is SenseNova RoboRSI?

SenseNova RoboRSI is an open-source embodied AI framework and 27B-parameter model (SenseNova-RoboRSI-27B) from SenseTime that combines vision-language-action (VLA) policies with direct code-as-policy control for robotic manipulation. [1][2][3]

### How do the simulation benchmark and real-robot trials differ in SenseNova RoboRSI?

In simulation, SenseTime reported a 34.7 average score on the dual-arm RoboDojo benchmark (up from 10.0 for Preview). On physical hardware using simulation-trained weights, SenseTime reported 9/10 block-stacking trials on a Piper X arm and 6/10 pick-and-place trials on a Piper arm. [2][6]

### How did the Full Release change compared with SenseNova-RoboRSI-27B-Preview?

While the Preview version relied mainly on predefined, task-specific VLA skills, the Full Release provides a unified toolset across tasks so the model can autonomously choose between calling a VLA policy, executing partial motions, or writing control code directly. [1][2]

### Where are the SenseNova RoboRSI model weights and benchmark code hosted?

The framework, technical documentation, and RoboDojo integration are hosted on GitHub under OpenSenseNova/SenseNova-RoboRSI, and the 27B model weights are hosted on Hugging Face under sensenova/SenseNova-RoboRSI-27B. [3][5][6]

## Quotable sentences

- SenseNova-RoboRSI-27B is a 27-billion-parameter embodied AI model by SenseTime that combines vision-language-action (VLA) policies with direct code-as-policy control. [1][2]
- SenseTime reported that SenseNova-RoboRSI-27B scored an average of 34.7 points on the RoboDojo simulation benchmark, 3.47 times the Preview version's 10.0. [2]
- In real-robot transfer tests using simulation-learned weights, SenseTime reported 9/10 block stacking on a Piper X arm and 6/10 pick-and-place trials on a Piper arm. [2]
- RoboDojo evaluates dual-arm robot manipulation across object interaction, spatial reasoning, memory, and long-horizon tasks. [6]

## Timeline

- 2026-11-25: SenseNova publishes its Hugging Face technical blog detailing model-harness co-evolution integrating VLA and code-as-policy. [1]
- 2026-11-26: SenseTime announces the SenseNova-RoboRSI-27B Full Release with a 34.7 RoboDojo score and Piper / Piper X real-arm trials. [2]
- 2026-11-27: The sensenova/SenseNova-RoboRSI-27B model repository is updated on Hugging Face alongside GitHub benchmark documentation. [3][5]

## Sources

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). published 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (checked 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. published 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (checked 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (checked 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (checked 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). published 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (checked 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "SenseNova RoboRSI." Version d97d19cb, 2026-11-30. https://mimirwiki.com/wiki/sensenova-roborsi

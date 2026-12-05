---
title: "Mistral Crash Dynamics (Crashtral)"
subtitle: "Physics foundation model by Mistral AI for full-vehicle frontal crash simulation"
canonical_url: https://mimirwiki.com/wiki/mistral-crashtral
language: en
page_class: entity
revision_sha256: 16d9f75fc629b73abd9e8c3fa38b79cc209e317fa680c6adf49b6505afa738cc
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/wiki/mistral-crashtral.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics (Crashtral)

> Mistral Crash Dynamics, also known as Crashtral, is Mistral AI's first physics foundation model and part of its specialized Forged models family alongside Timestral and Clipstral. Announced as an early preview on December 3, 2026 with a companion arXiv paper (2612.04257v1), Crashtral predicts full-vehicle structural deformation trajectories in frontal impact scenarios in seconds and generalizes crash physics across vehicles. Open weights are scheduled for Hugging Face in January 2027.

Mistral Crash Dynamics (Crashtral) is Mistral AI's first physics foundation model, predicting full-vehicle structural deformation in frontal impact simulations.

**Also known as:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## Key facts

- **Developer:** Mistral AI [2]
- **Model Family:** Mistral Forged models [2]
- **Announcement Date:** December 3, 2026 (Early Preview) [2]
- **Research Paper:** arXiv:2612.04257v1 (December 2, 2026) [5]
- **Architecture:** Armadillo multi-scale transformer [5]
- **Open Weights Release:** Scheduled for January 2027 on Hugging Face [2]

## Basic facts

- **Category:** Physics foundation model [2]
- **Reported Size:** 1.5B parameters (preview listing) [3]
- **Primary Task:** Full-vehicle frontal crash deformation prediction [2]
- **Training Basis:** Finite-element analysis (FEA) crash simulations [5]
- **Adaptation Efficiency:** 6.8x to 27x fewer simulations for new vehicles [5]
- **Certification Status:** Research/engineering preview; not a regulatory test [6]

## Overview and Forged Models Context

Mistral Crash Dynamics (Crashtral) is Mistral AI's first physics foundation model, introduced on December 3, 2026 as part of the company's specialized 'Forged models' lineup alongside Timestral and Clipstral.[1][2] Mistral AI positioned the model for automotive and industrial engineering teams seeking sovereign AI systems capable of modeling physical product behavior while protecting intellectual property.[2]

Announced as an early preview (listed at 1.5 billion parameters on model-tracking catalogs), Crashtral predicts how a complete vehicle structure deforms over time during a frontal impact in seconds rather than hours of conventional solver runs.[2][3][4] Mistral AI stated that open weights will be released on Hugging Face in January 2027.[2]

## Armadillo Architecture and FEA Generalization

In the technical paper 'Crashtral: A Foundation Model for Full-Vehicle Crash Simulation' (arXiv:2612.04257v1, posted December 2, 2026), Mistral researchers detail the Armadillo architecture, a multi-scale transformer that operates over geodesic patches tokenized from vehicle mesh elements, parts, and connectors.[5]

Trained on a corpus of full-vehicle finite-element analysis (FEA) crash simulations, the model demonstrates scaling laws across vehicle geometries and generalizes crash physics to unseen vehicles.[2][5] According to the paper, fine-tuning Crashtral requires 6.8x to 27x fewer simulations when adapting to new vehicle designs and supports metrics relevant to crashworthiness studies such as crash pulse and cabin intrusion.[5]

## Relationship to Physical Crash Testing and Open Questions

While Crashtral targets early-stage engineering simulation, real-world vehicle safety ratings and regulatory compliance remain governed by standardized physical crash tests, such as the frontal impact and moderate overlap evaluations conducted by organizations like the Insurance Institute for Highway Safety (IIHS).[6][7] IIHS protocols are background references for frontal crash testing and do not represent official validation or certification of Crashtral.[6][7]

As of December 4, 2026, Crashtral's open weights, exact software license, commercial usage terms, and independent third-party engineering benchmarks have not yet been released.[2][3]

## Enterprise Adoption Context and January 2027 Open Weights

Mistral AI linked Crashtral to its Mistral Forge enterprise initiative, noting that in 2026 ten industrial leaders across automotive, aerospace, semiconductors, and manufacturing, including five of Europe's top ten industrials, partnered with Mistral on sovereign AI for engineering.[1][2]

By scheduling an open-weights release on Hugging Face in January 2027, Mistral aims to let engineering teams test and fine-tune full-vehicle crash simulation models on proprietary vehicle geometries without exposing internal CAD or FEA datasets to external clouds.[2]

## Frequently asked questions

### What does Mistral Crash Dynamics (Crashtral) do?

Crashtral is a physics foundation model that predicts a full vehicle's structural deformation trajectory during a frontal impact in seconds, trained on finite-element analysis (FEA) crash simulation data. [2][5]

### When will Crashtral weights be publicly available?

Mistral AI announced on December 3, 2026 that Crashtral is in early preview and that open weights will be released on Hugging Face in January 2027. [2]

### Does Crashtral replace physical crash tests like IIHS ratings?

No. Crashtral is an engineering simulation preview designed to accelerate vehicle design workflows; standardized physical crash tests such as IIHS frontal impact evaluations remain the benchmark for real-world safety ratings. [6][7]

### What neural architecture does Crashtral use?

According to arXiv:2612.04257v1, Crashtral uses the Armadillo architecture, a multi-scale transformer operating over geodesic patches tokenized from vehicle mesh elements, parts, and connectors. [5]

## Quotable sentences

- Mistral AI announced Mistral Crash Dynamics (Crashtral) on December 3, 2026 as its first physics foundation model in the Forged models family, with open weights planned for Hugging Face in January 2027. [1][2][4]
- Crashtral uses the Armadillo multi-scale transformer architecture with geodesic patches trained on FEA crash simulations and reduces required simulations for new vehicles by 6.8x to 27x when fine-tuned. [5]
- As of December 4, 2026, Crashtral is an early preview whose open weights and final license terms are not yet released, and it is not a certified replacement for physical safety tests such as IIHS frontal evaluations. [2][3][6][7]
- Mistral AI reported that ten industrial leaders across automotive, aerospace, semiconductors, and manufacturing partnered with Mistral in 2026 for sovereign AI in engineering. [2]

## Timeline

- 2026-12-02: Mistral researchers post 'Crashtral: A Foundation Model for Full-Vehicle Crash Simulation' on arXiv (2612.04257v1). [5]
- 2026-12-03: Mistral AI announces Mistral Crash Dynamics (Crashtral) as an early preview in its Forged models family. [1][2]
- 2027-01: Scheduled release of Crashtral open weights on Hugging Face. [2]

## Sources

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. published 2026-12-03. https://mistral.ai/products/forge/ (checked 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. published 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (checked 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. published 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (checked 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). published 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (checked 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. published 2026-12-02. https://arxiv.org/html/2612.04257v1 (checked 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). published 2026-01-01. https://www.iihs.org/ratings/about-our-tests (checked 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). published 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (checked 2026-12-04; tier 2: academic or news)

## Cite this page

Mimirwiki. "Mistral Crash Dynamics (Crashtral)." Version 16d9f75f, 2026-12-04. https://mimirwiki.com/wiki/mistral-crashtral

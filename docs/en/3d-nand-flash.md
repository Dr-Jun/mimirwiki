---
title: "3D NAND Flash"
subtitle: "Non-volatile flash memory architecture that stacks memory cells vertically to raise storage density"
canonical_url: https://mimirwiki.com/wiki/3d-nand-flash
language: en
page_class: concept
revision_sha256: fe836d5357bfd2b37d674618369f0d9e6981ce660ea23e0a24a87dd3d4b189c1
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/wiki/3d-nand-flash.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# 3D NAND Flash

> 3D NAND flash is a non-volatile memory technology that stacks flash cells vertically to increase storage density per unit area. Commercial products such as SK hynix's 321-layer QLC client SSDs (1TB and 2TB) differ from research disclosures in the ISSCC 2027 Advance Program, which list 375-layer SK hynix, 5XX-layer Samsung, and 240-layer PLC Solidigm papers.

3D NAND flash is a non-volatile semiconductor memory architecture that stacks memory cells vertically across dozens to hundreds of layers rather than shrinking cells solely in two dimensions. Major manufacturers including Samsung Electronics, SK hynix, KIOXIA, and Solidigm combine vertical layer stacking with multi-bit cell encodings such as TLC (3 bits per cell), QLC (4 bits per cell), and PLC (5 bits per cell) to increase bit density for client and AI data center solid-state drives (SSDs). As of November 30, 2026, industry activity spans both commercial shipments such as SK hynix's 321-layer QLC client SSDs and research papers listed in the ISSCC 2027 Advance Program.

**Also known as:** 3D NAND, V-NAND, BiCS FLASH

## Key facts

- **Memory Type:** Non-volatile vertically stacked NAND flash [6]
- **Cell Bit Encodings:** SLC (1b), MLC (2b), TLC (3b), QLC (4b), PLC (5b) [3]
- **SK hynix 321-Layer QLC Supply:** PQC21 cSSD (1TB, 2TB) supplied to Dell starting April 2026 (as of 2026-11-30) [3]
- **ISSCC 2027 Session 30 Papers:** SK hynix 375-layer, Samsung 5XX-layer, Solidigm 240-layer PLC (as of 2026-11-23) [1]
- **Projected QLC Share in cSSDs:** IDC forecasts growth from 22% in 2025 to 61% in 2027 (as of 2026-04-08) [3]

## Basic facts

- **Technology Class:** 3D non-volatile flash memory [6]
- **Early 3D Launch (KIOXIA):** BiCS FLASH introduced in 2007 [6]
- **Major Manufacturers:** Samsung Electronics, SK hynix, KIOXIA, Solidigm [1]
- **Bits per Cell Levels:** 1 (SLC), 2 (MLC), 3 (TLC), 4 (QLC), 5 (PLC) [3]
- **Key Conference Venue:** IEEE ISSCC 2027 (Session 30, Feb. 17, 2027) [1]
- **Commercial QLC Example:** SK hynix PQC21 (321-layer QLC, 1TB and 2TB) [3]

## 3D NAND Flash vertical stacking, bits per cell, and SSD capacity

3D NAND flash increases storage density by stacking memory cells vertically and applying lateral scaling, a concept KIOXIA introduced with BiCS FLASH in 2007.[6] In flash memory engineering, three specifications play distinct roles: vertical layer count determines how many cell tiers are stacked in a die; bits per cell determines how many data bits each cell stores; and finished solid-state drive (SSD) capacity combines multiple NAND dies with a controller and firmware.[1][3]

SK hynix's technical documentation classifies NAND cells into single-level cell (SLC, 1 bit), multi-level cell (MLC, 2 bits), triple-level cell (TLC, 3 bits), quadruple-level cell (QLC, 4 bits), and penta-level cell (PLC, 5 bits).[3] Higher bit counts store more data in the same physical volume, while techniques such as SLC caching temporarily write incoming data in 1-bit mode before transferring it to higher-density cells to improve write performance.[3]

## 3D NAND Flash papers in the ISSCC 2027 Advance Program

The ISSCC 2027 Advance Program (dated November 23, 2026) lists four 3D NAND research papers in Session 30 ("3D NAND and RRAM Memories"), scheduled for February 17, 2027.[1] These entries represent academic conference disclosures rather than confirmed commercial mass-production announcements.[1]

- **Paper 30.1 (SK hynix)**: A 375-layer 1Tb 3-bit-per-cell (TLC) 3D NAND flash with 4.8 Gbps I/O speed and 60% improved energy efficiency.[1]
- **Paper 30.2 (KIOXIA)**: A 128Gb SLC (1-bit-per-cell) 3D flash memory with selectable 8kB, 4kB, and 1kB page sizes and 4.4M IOPS/W energy efficiency.[1]
- **Paper 30.3 (Samsung Electronics)**: A 42 Gb/mm2 5XX-layer 1.5Tb 3-bit-per-cell wafer-bonding (WF-Bonding) 3D NAND flash with 290 MB/s write throughput and 6.8 Gb/s/pin I/O.[1]
- **Paper 30.4 (Solidigm)**: A 2.5Tb 5-bit-per-cell (PLC) 240-layer floating-gate 3D NAND flash achieving 31 Gb/mm2 bit density for hyperscale SSD deployment.[1]

## 3D NAND Flash commercial supply and AI infrastructure roadmaps

Separately from conference papers, memory suppliers publish commercial product milestones and system-level roadmaps for AI workloads.[2][3][4][5] On April 8, 2026, SK hynix announced full-scale supply to Dell Technologies of its PQC21 client SSD (cSSD) built on 321-layer QLC NAND in 1TB and 2TB capacities, citing IDC forecasts that QLC share in global cSSDs will rise from 22% in 2025 to 61% in 2027.[3]

At FMS 2026 (Future of Memory and Storage, August 4 to 6, 2026 in Santa Clara, California), Samsung Electronics outlined its 3D Memory Architecture vision spanning zHBM, zNAND-O, and V10 BV-NAND to address AI context-length growth, KV cache expansion, and data-movement energy bottlenecks.[2] In its Q3 2026 financial release on October 28, 2026, SK hynix also reported discontinuing its review of a Solidigm IPO while expanding high-value-added server memory products.[5]

## 3D NAND Flash scope and unconfirmed details

Technical parameters in this 3D NAND flash article reflect the November 23, 2026 ISSCC 2027 Advance Program and official Samsung Electronics, SK hynix, and KIOXIA disclosures verified on November 30, 2026.[1][2][3][4][5][6] Potential revisions to ISSCC 2027 papers prior to presentation, as well as mass-production timelines, manufacturing yields, and commercial pricing for 375-layer, 5XX-layer, and 240-layer PLC devices, remain unconfirmed.[1]

## Frequently asked questions

### How do layer count, bits per cell, and SSD capacity differ in 3D NAND flash?

Layer count refers to how many vertical tiers of memory cells are stacked in a single chip, bits per cell (such as TLC 3-bit or QLC 4-bit) specifies how much data each cell stores, and SSD capacity is the total storage of the finished drive combining multiple NAND dies and a controller. [1][3]

### What 3D NAND papers are listed in the ISSCC 2027 Advance Program?

Session 30 of the ISSCC 2027 Advance Program lists SK hynix's 375-layer 1Tb TLC paper, KIOXIA's 128Gb SLC paper, Samsung Electronics' 5XX-layer 1.5Tb wafer-bonding TLC paper, and Solidigm's 240-layer 2.5Tb PLC paper. [1]

### Are the ISSCC 2027 3D NAND papers the same as mass-production announcements?

No. The ISSCC 2027 Advance Program documents conference research disclosures scheduled for February 2027, which are separate from commercial supply announcements such as SK hynix's April 2026 shipment of 321-layer QLC PQC21 client SSDs. [1][3]

### What is SLC caching in QLC 3D NAND SSDs?

SLC caching configures a portion of a multi-bit NAND flash drive to operate temporarily at 1 bit per cell (SLC mode) so incoming data can be written quickly before being relocated to higher-density QLC storage. [3]

## Quotable sentences

- KIOXIA launched BiCS FLASH 3D flash memory in 2007 using vertical cell stacking and lateral scaling. [6]
- NAND flash cells are categorized by bits stored per cell into SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits), and PLC (5 bits). [3]
- In April 2026, SK hynix began supplying its 321-layer QLC NAND PQC21 client SSD in 1TB and 2TB capacities to Dell Technologies. [3]
- At FMS 2026 in August 2026, Samsung Electronics presented its 3D Memory Architecture roadmap including zHBM, zNAND-O, and V10 BV-NAND. [2]
- The ISSCC 2027 Advance Program lists Session 30 papers from SK hynix (375-layer TLC), Samsung Electronics (5XX-layer wafer-bonding TLC), KIOXIA (128Gb SLC), and Solidigm (240-layer PLC). [1]

## Timeline

- 2007: KIOXIA introduces BiCS FLASH 3D flash memory using vertical cell stacking. [6]
- 2026-04-08: SK hynix announces supply of its 321-layer QLC PQC21 client SSD (1TB and 2TB) to Dell Technologies. [3]
- 2026-08-04: Samsung Electronics presents its 3D Memory Architecture vision including zNAND-O and V10 BV-NAND at FMS 2026. [2]
- 2026-11-23: ISSCC 2027 publishes its Advance Program listing 375-layer SK hynix, 5XX-layer Samsung, and 240-layer PLC Solidigm 3D NAND papers. [1]

## Sources

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. published 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (checked 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. published 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (checked 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (checked 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (checked 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (checked 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (checked 2026-11-30; tier 3: official site)

## Cite this page

Mimirwiki. "3D NAND Flash." Version fe836d53, 2026-11-30. https://mimirwiki.com/wiki/3d-nand-flash

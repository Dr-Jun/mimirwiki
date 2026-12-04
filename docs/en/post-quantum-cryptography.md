---
title: "Post-Quantum Cryptography"
subtitle: "Cryptographic algorithms designed to resist attacks from both conventional and future quantum computers"
canonical_url: https://mimirwiki.com/wiki/post-quantum-cryptography
language: en
page_class: concept
revision_sha256: d49d407cf0aa6ce0b5b0e6b97f57686b0f761ee80b77587460b678816db5c618
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/wiki/post-quantum-cryptography.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# Post-Quantum Cryptography

> Post-quantum cryptography (PQC) refers to encryption and digital signature algorithms built to withstand attacks by future large-scale quantum computers as well as conventional computers. NIST finalized its principal standards (ML-KEM, ML-DSA, and SLH-DSA) in August 2024 and plans to deprecate quantum-vulnerable algorithms from its standards by 2035, while U.S. agencies and major technology firms urged faster migration in December 2026.

Post-quantum cryptography (PQC) is a class of cryptographic algorithms designed to secure electronic information against attacks from both conventional computers and future large-scale quantum computers. It covers key-encapsulation mechanisms for establishing shared secret keys and digital signature schemes for authenticating data and signers. The U.S. National Institute of Standards and Technology (NIST) published its first three final PQC standards, FIPS 203, FIPS 204, and FIPS 205, on August 13, 2024, and issued transition guidance in NIST IR 8547 in October 2026.

**Also known as:** PQC, Quantum-resistant cryptography

## Key facts

- **First NIST final standards:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **NIST transition report:** NIST IR 8547 (October 2026) [2]
- **NIST deprecation target:** By 2035 (high-risk systems earlier) [1]
- **Primary functions:** Key encapsulation and digital signatures [1]

## Basic facts

- **Acronym:** PQC [1]
- **Category:** Public-key cryptography [3]
- **Standards body:** National Institute of Standards and Technology (NIST) [1]
- **Key encapsulation standard:** FIPS 203 (ML-KEM) [3]
- **Lattice signature standard:** FIPS 204 (ML-DSA) [4]
- **Hash signature standard:** FIPS 205 (SLH-DSA) [5]
- **Transition guidance:** NIST IR 8547 (October 2026) [2]
- **U.S. policy references:** Executive Order 14412, OMB M-26-15 [2]
- **Threat model:** Classical and future quantum computers; harvest-now-decrypt-later [8]

## Post-quantum cryptography overview and threat model

Post-quantum cryptography (PQC) addresses the risk that future large-scale quantum computers could break widely deployed public-key cryptographic systems, including RSA and elliptic curve cryptography.[1][9] Conventional computers process binary bits, whereas quantum computers use quantum bits (qubits) that could accelerate attacks on legacy encryption schemes used across banking, government, communications, and technology infrastructure.[8]

Security agencies also highlight the "Harvest Now, Decrypt Later" threat, in which adversaries collect encrypted data today with the intent to decrypt it once sufficient computing or algorithmic capabilities become available.[8] In response, NIST runs a multi-year international standardization effort with industry, academia, and governments to replace quantum-vulnerable algorithms across products, services, and protocols.[1]

## NIST post-quantum cryptography standards

On August 13, 2024, NIST published three final Federal Information Processing Standards (FIPS) that form the foundation for most planned post-quantum cryptography deployments.[1] NIST continues to evaluate additional candidate algorithms as backups or alternatives while urging organizations to begin deploying the finalized standards.[1]

| Standard | Algorithm | Type | Basis / Parameter Sets | Published |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | Key-encapsulation mechanism | Module Learning with Errors; ML-KEM-512, ML-KEM-768, ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | Digital signature | Module-lattice-based signature algorithms | 2024-08-13 |
| FIPS 205 | SLH-DSA | Digital signature | Stateless hash-based signature based on SPHINCS+ | 2024-08-13 |

FIPS 203 specifies ML-KEM so two parties can establish a shared secret key over a public channel for use with symmetric-key encryption and authentication.[3] FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA) specify digital signature algorithms used to detect unauthorized data modification, authenticate signers, and provide non-repudiation.[4][5]

## Post-quantum cryptography migration and NIST IR 8547

In October 2026, NIST published final report NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, detailing how NIST plans to transition from quantum-vulnerable cryptographic algorithms to quantum-resistant standards.[2] The report supports Executive Order 14412 and Office of Management and Budget (OMB) Memorandum M-26-15, which direct U.S. federal agencies to prioritize migrating their most sensitive systems to PQC.[2]

Under the NIST IR 8547 transition schedule, NIST plans to deprecate and eventually remove quantum-vulnerable algorithms from its standards by 2035, with high-risk systems migrating much earlier.[1] NIST's National Cybersecurity Center of Excellence (NCCoE) operates a Migration to Post-Quantum Project to demonstrate discovery tools, support interoperability, and publish migration guidance.[1]

## December 2026 U.S. government guidance and industry response

In early December 2026, post-quantum cryptography migration drew heightened attention after the U.S. National Security Agency (NSA) urged organizations to accelerate transitions to stronger cryptographic defenses and advised isolating and monitoring systems that cannot be remediated immediately.[8][9] On December 2, 2026, the White House posted a joint statement on recent advances in cryptographic and cybersecurity capabilities; CBS News and TIME reported that a separate joint statement from the NSA, the Office of the National Cyber Director (ONCD), and the Cybersecurity and Infrastructure Security Agency (CISA) assessed that recent AI advances do not present an immediate and widespread threat to deployed cryptographic systems.[7][8][9]

On December 2, 2026, eight major technology companies (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle) issued a joint statement expressing strong support for U.S. government guidance urging organizations to adopt NIST PQC standards and accelerate migration across the internet.[6] Following the warnings, Cloudflare CEO Matthew Prince wrote that RSA and elliptic curve cryptography could face risks and announced Cloudflare would move its post-quantum transition forward to 2027, while CISA published a coordination guide for securing critical infrastructure.[9]

As of December 4, 2026, details of any non-public research cited behind the warnings and individual organizations' actual migration completion dates have not been publicly disclosed.[8][9]

## Frequently asked questions

### What is post-quantum cryptography?

Post-quantum cryptography (PQC) is a set of public-key cryptographic algorithms designed to protect data and digital signatures against attacks from both conventional computers and future large-scale quantum computers. [1][8]

### Which post-quantum cryptography standards has NIST finalized?

On August 13, 2024, NIST finalized FIPS 203 (ML-KEM for key encapsulation), FIPS 204 (ML-DSA for module-lattice digital signatures), and FIPS 205 (SLH-DSA for stateless hash-based digital signatures). [1][3][4][5]

### When does NIST plan to phase out quantum-vulnerable algorithms?

Under the transition timeline in NIST IR 8547, NIST plans to deprecate and ultimately remove quantum-vulnerable algorithms from its standards by 2035, with high-risk systems transitioning earlier. [1][2]

### Did U.S. agencies say AI already broke deployed encryption in December 2026?

No. While the NSA urged faster migration to post-quantum defenses, a separate joint statement from the NSA, ONCD, and CISA stated that recent advances in AI do not present an immediate and widespread threat to deployed cryptographic systems. [7][8][9]

### Which technology companies signed the December 2, 2026 PQC joint statement?

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued the December 2, 2026 joint statement supporting U.S. government guidance to accelerate migration to NIST PQC standards. [6]

## Quotable sentences

- NIST published its first three final post-quantum cryptography standards, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA), on August 13, 2024. [1][3][4][5]
- FIPS 203 defines three parameter sets for ML-KEM: ML-KEM-512, ML-KEM-768, and ML-KEM-1024. [3]
- Under NIST IR 8547, published in October 2026, NIST plans to deprecate and remove quantum-vulnerable algorithms from its standards by 2035. [1][2]
- On December 2, 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement supporting accelerated migration to NIST PQC standards. [6]
- A joint statement from the NSA, ONCD, and CISA stated that recent advances in AI do not present an immediate and widespread threat to cryptographic systems. [7][8][9]

## Timeline

- 2023-08-24: NIST publishes draft versions of FIPS 203, FIPS 204, and FIPS 205 for public review. [3][4][5]
- 2024-08-13: NIST finalizes its principal PQC standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA). [1][3][4][5]
- 2026-10: NIST publishes final report IR 8547 outlining the transition to post-quantum cryptography standards. [2]
- 2026-12-02: The White House posts a joint statement on cryptographic advances, and eight technology firms issue a joint statement backing accelerated NIST PQC migration. [6][7]
- 2026-12-03: CBS News and TIME report on the NSA warning, the separate ONCD-NSA-CISA assessment, and Cloudflare's 2027 PQC target. [8][9]

## Sources

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (checked 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. published 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (checked 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. published 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (checked 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. published 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (checked 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. published 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (checked 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. published 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (checked 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. published 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (checked 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. published 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (checked 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. published 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (checked 2026-12-04; tier 2: academic or news)

## Cite this page

Mimirwiki. "Post-Quantum Cryptography." Version d49d407c, 2026-12-04. https://mimirwiki.com/wiki/post-quantum-cryptography

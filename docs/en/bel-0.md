---
title: "Bel-0"
subtitle: "Research preview by Belfort Labs running Meta's Llama 3.1 8B Instruct on encrypted inputs via fully homomorphic encryption"
canonical_url: https://mimirwiki.com/wiki/bel-0
language: en
page_class: entity
revision_sha256: 34a5b56d8a8715bc8cc8d0ba143dac78165ebfbd810423b754a6438eba5dc19e
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/wiki/bel-0.md
  txt: https://mimirwiki.com/wiki/bel-0.txt
  json: https://mimirwiki.com/wiki/bel-0.json
  jsonld: https://mimirwiki.com/wiki/bel-0.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 is a November 30, 2026 research preview by Belfort Labs running Meta's Llama 3.1 8B Instruct on encrypted inputs via 128-bit fully homomorphic encryption (FHE). On 8x NVIDIA B200 GPUs, Belfort reported 4.8 seconds to first token and 1.7 tokens/s decode, with preview limits of 128 prompt tokens, 513 total tokens, a shared secret key (test data only), and no proof of correct computation.

Bel-0 is a public research preview unveiled by Belfort Labs on November 30, 2026 that executes Meta's Llama 3.1 8B Instruct large language model directly on encrypted prompts using fully homomorphic encryption (FHE). In Bel-0's workflow, the client encrypts the prompt before sending it, the server runs transformer inference on ciphertext without seeing the prompt, activations, or answer, and the client decrypts the returned tokens. Because the public preview uses a single shared secret key across all users and limits requests to one at a time (up to 128 prompt tokens and 513 total tokens), Belfort states it is intended strictly for test data.

**Also known as:** Belfort Bel-0, Bel-Zero

## Key facts

- **Developer & Release:** Belfort Labs (public research preview, Nov. 30, 2026) [1]
- **Base Language Model:** Meta Llama 3.1 8B Instruct (released July 23, 2024) [2]
- **Encryption Scheme:** 128-bit Fully Homomorphic Encryption (FHE) [4]
- **Reported Speed (8x B200):** 4.8 s time to first token; 1.7 tokens/s decode (Belfort-measured) (as of 2026-11-30) [4]
- **Preview Token Limits:** 1 request at a time; max 128 prompt / 513 total tokens; shared key (as of 2026-11-30) [5]

## Basic facts

- **Developer:** Belfort Labs [1]
- **Release Date:** November 30, 2026 (Research Preview) [1]
- **Base Model:** Meta Llama 3.1 8B Instruct [7]
- **Cryptography:** Fully Homomorphic Encryption (FHE, 128-bit security) [4]
- **Test Hardware:** 8x NVIDIA B200 GPUs [4]
- **Key Model (Preview):** Single shared secret key (test data only; ~45 GB eval keys/key) [5]

## Bel-0 encrypted inference architecture using FHE

Bel-0 applies fully homomorphic encryption (FHE), a cryptographic family studied by NIST's Privacy-Enhancing Cryptography project that allows computation directly on ciphertext without decrypting it, to Meta's Llama 3.1 8B Instruct model.[2][6][7] In Bel-0's client-server architecture (Figure 6 of Belfort's technical report), the client encrypts the prompt locally, the server executes encrypted transformer prefill and token generation without accessing the plaintext prompt, intermediate activations, or output, and the client decrypts the final response.[2][3]

Belfort notes that while FHE protects data confidentiality against the cloud server, standard cloud metadata such as request timing, network address, and payload size remain visible to the server, and users must still trust client software that holds the key and plaintext prior to encryption.[5]

## Bel-0 developer-reported performance, accuracy, and cost conditions

In Belfort Labs' own server-side measurements on **8x NVIDIA B200 GPUs** at a **128-bit security level**, Bel-0 produced the first encrypted token in **4.8 seconds** (prefill) and generated subsequent output at **1.7 tokens per second** (roughly 590 ms per token, or about one minute for a 100-token reply).[4] These numbers are specific to 8x B200 hardware and measure tokens rather than words.[4]

Belfort reported that Bel-0's encrypted inference matched plaintext Llama 3.1 8B closely, selecting a different next token in 0.028% of tested cases (where logits differed by at most 0.015).[4] For cost comparisons (Figure 9), Belfort estimated up to **2,800 tokens per dollar** in a projected multi-user serving configuration where several users share one B200 GPU (planned for a 2027 production release), rather than single-request preview serving.[4][5]

## Bel-0 public preview limitations and security boundaries

Belfort Labs' limitations documentation and WIRED's November 30, 2026 coverage emphasize four strict boundaries of the public Bel-0 preview:[5][8] - **Single-request and token caps**: The preview processes one request at a time, caps prompts at **128 tokens** and combined input-plus-output context at **513 tokens** (due to encrypted KV-cache GPU memory growth), and does not retain conversation history.[5] - **Shared secret key**: All public preview users share one secret key (with its generation seed published in the appendix) to avoid storing roughly 45 GB of evaluation keys per user; anyone with preview ciphertext can decrypt it, making the preview suitable only for non-sensitive test data.[5] - **Confidentiality without computation proof**: Bel-0 provides data confidentiality, not cryptographic verification of correct execution; the server cannot read the prompt or output, but the preview does not prove the server ran the requested computation faithfully.[5]

## Bel-0 scope and unconfirmed details

Technical measurements and preview constraints in this Bel-0 article are taken from Belfort Labs' November 30, 2026 blog and research report, NIST's FHE project page, Meta's Llama 3.1 8B Instruct model card, and WIRED reporting verified on December 1, 2026.[1][2][3][4][5][6][7][8] Multi-user deployments with per-user keys, independent third-party performance replication, commercial pricing and launch dates, long-context multi-turn support, and Belfort's claim of being the first end-to-end encrypted LLM remain unconfirmed independently.[4][5]

## Frequently asked questions

### What is Bel-0 and what base model does it run?

Bel-0 is a November 30, 2026 public research preview by Belfort Labs that runs Meta's Llama 3.1 8B Instruct model directly on encrypted prompts using 128-bit fully homomorphic encryption (FHE). [1][2][4]

### Can sensitive personal or corporate data be entered into the Bel-0 public preview?

No. Belfort explicitly states that all public preview users share a single secret key whose seed is published, meaning anyone who obtains a ciphertext can decrypt it; the preview is for test data only. [2][5]

### How fast is Bel-0 in Belfort's published benchmarks?

On 8x NVIDIA B200 GPUs at 128-bit security, Belfort measured 4.8 seconds to first token and 1.7 tokens per second decode (about one minute for 100 tokens), with a 0.028% next-token difference rate from plaintext Llama 3.1 8B. [4]

### Does Bel-0 prove that the server ran the model honestly?

No. Belfort distinguishes confidentiality from verifiability: while the server cannot read the prompt or output, the current preview does not provide cryptographic proof that the server executed the exact computation requested. [5]

## Quotable sentences

- On November 30, 2026, Belfort Labs released Bel-0, a research preview running Meta's Llama 3.1 8B Instruct on encrypted inputs via 128-bit fully homomorphic encryption (FHE). [1][2][4]
- On 8x NVIDIA B200 GPUs, Belfort measured Bel-0 at 4.8 seconds time to first token and 1.7 tokens per second decode speed. [4]
- The public Bel-0 preview processes one request at a time, limits prompts to 128 tokens and total context to 513 tokens, and does not keep conversation history. [5]
- All public Bel-0 preview users share one secret key (saving ~45 GB of evaluation keys per user), so the preview is strictly for test data and does not prove computation correctness. [5]

## Timeline

- 2024-07-23: Meta releases Llama 3.1 8B Instruct, later used as the base model for Bel-0. [7]
- 2026-11-30: Belfort Labs launches the public Bel-0 FHE encrypted LLM research preview and publishes performance results and limitations. [1][4][5][8]

## Sources

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. published 2026-11-30. https://belfortlabs.com/blog/bel-0 (checked 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. published 2026-11-30. https://bel.belfortlabs.com/about/introduction (checked 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. published 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (checked 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. published 2026-11-30. https://bel.belfortlabs.com/about/results (checked 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. published 2026-11-30. https://bel.belfortlabs.com/about/limitations (checked 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (checked 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). published 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (checked 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. published 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (checked 2026-12-01; tier 2: academic or news)

## Cite this page

Mimirwiki. "Bel-0." Version 34a5b56d, 2026-12-01. https://mimirwiki.com/wiki/bel-0

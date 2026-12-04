---
title: "Prelude 9B"
subtitle: "Open-source 9-billion-parameter multilingual base language model from the OpenEuroLLM consortium"
canonical_url: https://mimirwiki.com/wiki/prelude-9b
language: en
page_class: entity
revision_sha256: a9d1bd7751844729519dc0a82da421b1a74bd424e68384e952891f33022c2f74
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/wiki/prelude-9b.md
  txt: https://mimirwiki.com/wiki/prelude-9b.txt
  json: https://mimirwiki.com/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/wiki/prelude-9b.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9B is an Apache 2.0 open-source, 9.095-billion-parameter dense base language model created by the OpenEuroLLM consortium. Trained on roughly 10 trillion tokens across 35 European-focused languages on CINECA's Leonardo supercomputer, it releases checkpoints, training data, configurations, and evaluation results as a foundation for further fine-tuning.

Prelude 9B is a dense, text-only base language model with 9.095 billion parameters released under the Apache 2.0 license by the EU-co-funded OpenEuroLLM consortium. Built closely on the Qwen3 decoder-only Transformer architecture and internally codenamed baby, it was trained on approximately 10 trillion tokens using 1,024 GPUs on CINECA's Leonardo supercomputer. Designed as a research foundation for downstream fine-tuning rather than a chat assistant, the release publishes model checkpoints, warmup-stable training data, data-packing code, training logs, and benchmark evaluations.

**Also known as:** Prelude 9B base, openeurollm/prelude-base, OpenEuroLLM Prelude

## Key facts

- **Developer:** OpenEuroLLM consortium [1]
- **Parameters:** 9.095 billion (dense) [4]
- **Training tokens:** Approximately 10 trillion [1]
- **Context length:** 4K trained, extended to 256K [1]
- **License:** Apache 2.0 [2]

## Basic facts

- **Developer:** OpenEuroLLM consortium (EU grant 101195233) [1]
- **Model type:** Dense autoregressive decoder-only Transformer [2]
- **Parameters:** 9.095 billion [4]
- **Architecture basis:** Qwen3 (36 layers, hidden size 4096) [2]
- **Tokenizer:** 256k SentencePiece BPE (262,145 vocab) [2]
- **Training compute:** 256 nodes / 1,024 GPUs, Leonardo (CINECA) [2]
- **Data preparation:** EuroHPC LUMI supercomputer [3]
- **Languages:** 35 in data analysis (36 target languages) [4]
- **Knowledge cutoff:** End of 2025 [1]
- **License:** Apache 2.0 [2]

## Prelude 9B architecture and training setup

Prelude 9B is a 9.095-billion-parameter dense, text-only autoregressive Transformer that closely follows the Qwen3 architecture with untied input and output embeddings.[2][4] It uses 36 layers, a hidden size of 4,096, a SwiGLU feed-forward hidden size of 12,288, 32 attention heads with 8 key-value groups (head dimension 128), RoPE positional embeddings (base 100,000), RMSNorm with QK-norm, and BF16 precision.[2]

OpenEuroLLM trained a custom 256k-vocabulary SentencePiece BPE tokenizer (262,145 tokens, padded to 262,272; a 128k/131k variant is also provided) tailored to European languages.[1][2] Training ran on 256 nodes (1,024 GPUs) of CINECA's Leonardo supercomputer for 1,192,093 iterations (~10 trillion tokens total) using a warmup-stable-decay (WSD) schedule consisting of an 8-trillion-token warmup-stable phase and a 2-trillion-token annealing phase, followed by context extension from 4K to 256K tokens.[1][2][3]

## Prelude 9B training data and European language mix

Prelude 9B's training corpus was prepared on the EuroHPC LUMI supercomputer with benchmark decontamination and personally identifiable information (PII) masking.[3] OpenEuroLLM's interactive data analysis documents 9.79 trillion release tokens (9,786,924,145,585) across 11 dataset families and 35 language groups, while the project overview notes 36 target European languages and the model card lists 41 language and script codes.[2][4][5]

| Dataset family | Release tokens | Share |
| --- | --- | --- |
| `dclm-1.0` | 3.49T | 35.7% |
| `nemotron-cc-1.0` | 2.50T | 25.6% |
| `finepdfs-1.0.0` | 1.31T | 13.3% |
| `hplt-3.0` | 979.7B | 10.0% |
| `nemotron-cc-tower+-0.1` | 455.8B | 4.7% |
| `nemotron-cc-opus-1.1` | 354.7B | 3.6% |
| `finepdfs-edu-1.0.0` | 284.2B | 2.9% |
| `starcoder-0.0.0` | 276.9B | 2.8% |
| `olmo-mix-1124` / `megamath` / `finemath` | 133.8B combined | 1.4% |

At the top level, approximately 80% of the training mix consists of English text, mathematics, and code, with the remaining 20% distributed across the other European languages.[1][2]

## Prelude 9B open artifacts and consortium evaluations

OpenEuroLLM released Prelude 9B under Apache 2.0 along with its `pre-anneal` and `post-anneal` model branches, intermediate checkpoints saved every 2,400 iterations, the warmup-stable `baby` training data collection, the `training-data-packer` packaging repository, Weights & Biases logs, and evaluation scores.[1][2][6][8][9] The consortium notes that the `flag` collection used for annealing and context extension is still being packed and is slated for publication in December 2026.[1][3]

On OpenEuroLLM's own evaluation dashboard across 7 decontaminated multilingual benchmark groups (0 to 1 scale), `Prelude-base 9B` averages 0.67 (ARC Challenge MT 0.48, Belebele 0.87, Global MMLU 0.66, INCLUDE 0.62, MultiBLiMP 0.94, XCSQA 0.44, and xHellaSwag 0.65), compared with consortium-reported averages of 0.63 for Apertus 8B, 0.58 for EuroLLM 9B, 0.59 for Llama 3.1 8B, and 0.67 for Qwen3.5 9B.[7] OpenEuroLLM also publishes separate suites for English, German, Norwegian (NorEval), and Finnish (FIN-bench), and notes that Prelude works with `transformers`, `vLLM`, and `SGLang`.[1][2][7]

## Prelude 9B limitations and pending releases

OpenEuroLLM states that Prelude 9B is strictly a pretrained base model for next-token prediction and has not been instruction-tuned, aligned, or safety-filtered.[1] It has no refusal behavior, conversational tuning, real-time access, or tool use, carries a knowledge cutoff of end-2025, and should not be deployed directly as a chatbot or for high-stakes decisions without further fine-tuning and safety mitigations.[1]

As of December 4, 2026, an instruction-tuned model (`prelude-instruct`) is listed as work in progress, and a 32B dense model is noted as upcoming on the project page.[1][4] Because the consortium's announcement page carries no standalone publication date, public release dates for `prelude-instruct`, completion of the remaining annealing and context-extension data releases, and independent third-party benchmark reproductions remain unconfirmed.[1][3]

## Frequently asked questions

### What is Prelude 9B?

Prelude 9B is the first official open-source base language model from the EU-co-funded OpenEuroLLM consortium. It is a 9.095-billion-parameter dense text-only model released under the Apache 2.0 license. [1][2][4]

### Can Prelude 9B be used directly as a chatbot?

No. OpenEuroLLM cautions that Prelude 9B is a pretrained base model that has not been instruction-tuned, aligned, or safety-filtered, and recommends downstream fine-tuning and safety mitigations before user-facing deployment. [1]

### How many languages and tokens were used to train Prelude 9B?

Prelude 9B was trained on approximately 10 trillion tokens (8T warmup-stable plus 2T annealing), with about 80% English, math, and code and 20% other European languages. The data analysis page tracks 35 language groups, while the project overview lists 36 target languages. [1][3][4][5]

### Which artifacts are already public, and which are still pending?

The base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, warmup-stable data, packing code, and evaluation scores are public under Apache 2.0. The annealing/context-extension data collection (`flag`) and `prelude-instruct` are listed as forthcoming. [1][3][8][9]

## Quotable sentences

- Prelude 9B is a 9.095-billion-parameter dense decoder-only Transformer following the Qwen3 architecture and licensed under Apache 2.0. [2][4]
- OpenEuroLLM trained Prelude 9B on 256 nodes (1,024 GPUs) of CINECA's Leonardo supercomputer for approximately 10 trillion tokens. [1][2]
- Prelude 9B's context length was trained at 4K tokens and extended to support 256K tokens. [1][2]
- OpenEuroLLM's pretraining data analysis reports 9.79 trillion release tokens across 11 dataset families and 35 languages, with roughly 80% English, math, and code. [1][5]
- On OpenEuroLLM's 7-group decontaminated multilingual benchmark suite, Prelude-base 9B scores an average of 0.67. [7]

## Timeline

- 2025-12: Knowledge cutoff date for Prelude 9B pretraining data (end of 2025). [1]
- 2026-12: OpenEuroLLM releases Prelude 9B base weights, pre-anneal and post-anneal checkpoints, warmup-stable data, and evaluations, with flag data planned for December 2026. [1][3][8][9]

## Sources

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (checked 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (checked 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (checked 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (checked 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (checked 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (checked 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (checked 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (checked 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (checked 2026-12-04; tier 3: official site)

## Cite this page

Mimirwiki. "Prelude 9B." Version a9d1bd77, 2026-12-04. https://mimirwiki.com/wiki/prelude-9b

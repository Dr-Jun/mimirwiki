---
title: "后量子密码学"
subtitle: "旨在抵御传统计算机和未来量子计算机攻击的密码算法"
canonical_url: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
language: zh
page_class: concept
revision_sha256: 6d01f34d43bc1bb7d12139c2d26dcb7834c409897f8bc91d251e6a512e964cc4
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/zh/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# 后量子密码学

> 后量子密码学（PQC）涵盖可抵御传统计算机及未来大规模量子计算机攻击的加密和数字签名算法。NIST 于2024年8月敲定主要标准（ML-KEM、ML-DSA 和 SLH-DSA），计划在2035年之前逐步弃用其标准中易受量子攻击的算法。美国政府机构和主要科技公司于2026年12月呼吁加快迁移。

后量子密码学（PQC）涵盖一类旨在保护电子信息免受传统计算机和未来大规模量子计算机攻击的密码算法，包括用于建立共享秘密密钥的密钥封装机制，以及用于验证数据真实性和签名者身份的数字签名方案。美国国家标准与技术研究院（NIST）于2024年8月13日发布首批三项正式后量子密码标准，即 FIPS 203、FIPS 204 和 FIPS 205，并于2026年10月在 NIST IR 8547 中发布迁移指南。

**别名:** PQC, 抗量子密码学

## 关键事实

- **NIST 首批正式标准:** FIPS 203、FIPS 204、FIPS 205（2024年8月13日） [1]
- **NIST 迁移报告:** NIST IR 8547（2026年10月） [2]
- **NIST 弃用目标:** 到2035年（高风险系统提前迁移） [1]
- **主要功能:** 密钥封装和数字签名 [1]

## 事实摘要

- **缩写:** PQC [1]
- **类别:** 公钥密码学 [3]
- **标准制定机构:** 美国国家标准与技术研究院（NIST） [1]
- **密钥封装标准:** FIPS 203（ML-KEM） [3]
- **基于格的签名标准:** FIPS 204（ML-DSA） [4]
- **基于哈希的签名标准:** FIPS 205（SLH-DSA） [5]
- **迁移指南:** NIST IR 8547（2026年10月） [2]
- **美国政策文件:** 第14412号行政命令、美国管理和预算办公室备忘录 M-26-15 [2]
- **威胁模型:** 经典计算机和未来的量子计算机，以及「先收集、后解密」攻击 [8]

## 后量子密码学概述与威胁模型

后量子密码学（PQC）旨在应对未来大规模量子计算机可能破解广泛部署的公钥密码系统的风险，其中包括 RSA 和椭圆曲线密码系统。[1][9] 传统计算机处理二进制比特，量子计算机则使用量子比特（qubit），可能加快对银行、政府、通信和技术基础设施中既有加密方案的破解。[8]

安全机构还指出了「先收集、后解密」（Harvest Now, Decrypt Later）的威胁：攻击者现在收集加密数据，等到具备足够的算力或算法能力后再解密。[8] 为应对这一风险，NIST 与产业界、学术界和各国政府开展为期多年的国际标准化工作，以替换各类产品、服务和协议中易受量子攻击的算法。[1]

## NIST 后量子密码标准

2024年8月13日，NIST 发布了三项正式的《联邦信息处理标准》（FIPS），为大多数计划中的后量子密码部署奠定了基础。[1] NIST 继续评估可作为备用或替代方案的其他候选算法，同时敦促各组织开始部署已定稿的标准。[1]

| 标准 | 算法 | 类型 | 数学基础或参数集 | 发布日期 |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | 密钥封装机制 | 模上带误差学习（Module Learning with Errors）；ML-KEM-512、ML-KEM-768、ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | 数字签名 | 基于模格的签名算法 | 2024-08-13 |
| FIPS 205 | SLH-DSA | 数字签名 | 基于 SPHINCS+ 的无状态哈希签名 | 2024-08-13 |

FIPS 203 规定了 ML-KEM，使通信双方能够通过公开信道建立共享秘密密钥，用于对称密钥加密和认证。[3] FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）规定了数字签名算法，用于检测未经授权的数据篡改、验证签名者身份，并提供不可否认性。[4][5]

## 后量子密码迁移与 NIST IR 8547

2026年10月，NIST 发布最终报告 NIST IR 8547《向后量子密码标准过渡》，详细说明了从易受量子攻击的密码算法迁移到抗量子密码标准的计划。[2] 该报告为落实第14412号行政命令和美国管理和预算办公室（OMB）备忘录 M-26-15 提供支持。这两份文件要求美国联邦机构优先将最敏感的系统迁移至后量子密码方案。[2]

根据 NIST IR 8547 的迁移时间表，NIST 计划到2035年逐步弃用易受量子攻击的算法，并最终将其从标准中移除。高风险系统的迁移时间要早得多。[1] NIST 下属的美国国家网络安全卓越中心（NCCoE）开展后量子密码迁移项目，演示发现工具、支持互操作性并发布迁移指南。[1]

## 2026年12月美国政府指南与业界响应

2026年12月初，美国国家安全局（NSA）敦促各组织加快采用更强的密码防护措施，并建议隔离和监控暂时无法完成整改的系统。这一警示使后量子密码迁移受到更多关注。[8][9] 2026年12月2日，白宫发布了关于密码技术和网络安全能力近期进展的联合声明。据 CBS 新闻和《时代》周刊报道，美国国家安全局、美国国家网络总监办公室（ONCD）和美国网络安全与基础设施安全局（CISA）另行发表联合声明，指出人工智能的近期进展并未对已部署的密码系统构成即时且广泛的威胁。[7][8][9]

2026年12月2日，八家主要科技公司（亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文）发表联合声明，表示强烈支持美国政府的指导意见。该意见敦促各组织采用 NIST 后量子密码标准，并加快整个互联网的迁移。[6] 警示发布后，Cloudflare 首席执行官马修·普林斯（Matthew Prince）撰文指出，RSA 和椭圆曲线密码系统可能面临风险，并宣布将 Cloudflare 的后量子密码迁移提前至2027年。CISA 则发布了关于协调保护关键基础设施的指南。[9]

截至2026年12月4日，相关警示所依据的任何非公开研究的详情，以及各组织实际完成迁移的日期，均未公开披露。[8][9]

## 常见问题

### 什么是后量子密码学？

后量子密码学（PQC）涵盖一组公钥密码算法，旨在保护数据和数字签名免受传统计算机及未来大规模量子计算机的攻击。 [1][8]

### NIST 已敲定哪些后量子密码标准？

2024年8月13日，NIST 敲定了 FIPS 203（用于密钥封装的 ML-KEM）、FIPS 204（用于基于模格的数字签名的 ML-DSA）和 FIPS 205（用于基于哈希的无状态数字签名的 SLH-DSA）。 [1][3][4][5]

### NIST 计划何时淘汰易受量子攻击的算法？

根据 NIST IR 8547 的迁移时间表，NIST 计划到2035年逐步弃用易受量子攻击的算法，并最终将其从标准中移除。高风险系统将提前迁移。 [1][2]

### 美国政府机构是否在2026年12月表示，人工智能已经破解了已部署的加密系统？

没有。美国国家安全局敦促加快采用后量子密码防护措施。美国国家安全局、美国国家网络总监办公室和美国网络安全与基础设施安全局另行发表联合声明，指出人工智能的近期进展并未对已部署的密码系统构成即时且广泛的威胁。 [7][8][9]

### 哪些科技公司签署了2026年12月2日的后量子密码联合声明？

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文于2026年12月2日发表联合声明，支持美国政府加快迁移至 NIST 后量子密码标准的指导意见。 [6]

## 可引用的句子

- NIST 于2024年8月13日发布首批三项正式后量子密码标准：FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）。 [1][3][4][5]
- FIPS 203 为 ML-KEM 定义了三组参数：ML-KEM-512、ML-KEM-768 和 ML-KEM-1024。 [3]
- 根据2026年10月发布的 NIST IR 8547，NIST 计划到2035年弃用易受量子攻击的算法，并将其从标准中移除。 [1][2]
- 2026年12月2日，亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文发表联合声明，支持加快迁移至 NIST 后量子密码标准。 [6]
- 美国国家安全局、美国国家网络总监办公室和美国网络安全与基础设施安全局在联合声明中指出，人工智能的近期进展并未对密码系统构成即时且广泛的威胁。 [7][8][9]

## 时间线

- 2023-08-24: NIST 发布 FIPS 203、FIPS 204 和 FIPS 205 的草案，公开征求意见。 [3][4][5]
- 2024-08-13: NIST 敲定主要后量子密码标准：FIPS 203（ML-KEM）、FIPS 204（ML-DSA）和 FIPS 205（SLH-DSA）。 [1][3][4][5]
- 2026-10: NIST 发布最终报告 IR 8547，概述向后量子密码标准过渡的安排。 [2]
- 2026-12-02: 白宫发布关于密码技术进展的联合声明，八家科技公司发表联合声明，支持加快迁移至 NIST 后量子密码标准。 [6][7]
- 2026-12-03: CBS 新闻和《时代》周刊报道了美国国家安全局的警示、美国国家网络总监办公室、美国国家安全局和美国网络安全与基础设施安全局另行发布的联合评估，以及 Cloudflare 将后量子密码迁移提前至2027年的目标。 [8][9]

## 来源

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (访问于 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. 发布于 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (访问于 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. 发布于 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (访问于 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. 发布于 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (访问于 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. 发布于 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (访问于 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. 发布于 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (访问于 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 发布于 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (访问于 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. 发布于 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (访问于 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. 发布于 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (访问于 2026-12-04; tier 2: academic or news)

## 引用本页

Mimirwiki. "后量子密码学." 版本 6d01f34d, 2026-12-04. https://mimirwiki.com/zh/wiki/post-quantum-cryptography

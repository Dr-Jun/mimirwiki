---
title: "卢恩算法（Luhn 算法）"
subtitle: "用于检测十进制标识号码录入错误的模 10 校验位公式"
canonical_url: https://mimirwiki.com/zh/wiki/luhn-algorithm
language: zh
page_class: concept
revision_sha256: 6afa9152f1e3f568bd36f8079db0c392f2ec54be3ba630c79443a1569af9e29b
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/zh/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/zh/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/zh/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  ja: https://mimirwiki.com/ja/wiki/luhn-algorithm
  es: https://mimirwiki.com/es/wiki/luhn-algorithm
  de: https://mimirwiki.com/de/wiki/luhn-algorithm
  fr: https://mimirwiki.com/fr/wiki/luhn-algorithm
  pt: https://mimirwiki.com/pt/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  it: https://mimirwiki.com/it/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# 卢恩算法（Luhn 算法）

> 卢恩算法是 IBM 科学家汉斯·彼得·卢恩取得专利的一种模 10 校验位公式，用于检测数字标识符的误输入。其美国专利 US2950048A 于 1954 年 7 月 20 日申请，1960 年 8 月 23 日获授权。算法从右向左将每隔一位的数字乘以 2，再将所得各位数字相加，检查总和能否被 10 整除。它用于支付卡主账号（PAN）、移动设备国际移动设备识别码（IMEI）和美国国家医疗服务提供者标识符（NPI），仅验证号码格式。

卢恩算法（模 10 倍增、求和、倍增公式）是汉斯·彼得·卢恩（Hans Peter Luhn）发明的一种简单校验和算法，利用末尾的校验位检测十进制标识号码中因抄录失误产生的错误。

**别名:** 卢恩公式, 模 10 算法, 模 10 校验

## 关键事实

- **Inventor:** Hans Peter Luhn (IBM) [1]
- **U.S. Patent:** US2950048A (filed 1954-07-20, granted 1960-08-23) [1]
- **Method:** Modulus-10 double-add-double check digit [5]
- **Major Applications:** Payment card PAN, mobile IMEI, U.S. NPI [2]
- **NPI Prefix Rule:** Calculated with 80840 prefix (adds constant 24) [5]
- **Validation Limit:** Format check only; does not prove issuance [2]

## 事实摘要

- **类别:** 校验和／校验位算法 [6]
- **发明人:** 汉斯·彼得·卢恩 [1]
- **专利号:** US2950048A [1]
- **模数:** 10 [5]
- **电信标准:** ETSI TS 123 003 附录 B（IMEI） [4]
- **医疗卫生标准:** CMS 的 NPI 校验位规范 [5]

## 起源与专利沿革

卢恩算法由汉斯·彼得·卢恩发明。他的美国专利 US2950048A（《用于校验号码的计算机》）于 1954 年 7 月 20 日申请，1960 年 8 月 23 日获授权。[1] 该公式最初旨在快速、低成本地检测数字记录中的错误，后来进入公有领域，成为金融、电信和医疗卫生领域的标准校验位机制。[1][4][5]

## 模 10 计算步骤

验证已含末尾校验位的数字串时，从右往左，自倒数第二位起，每隔一位将数字乘以 2。如果所得结果为两位数（10 至 18），则把它的十位和个位相加，等效于将该结果减去 9。[1][5][6]

将这些计算结果与未变动的各位数字相加。若总和除以 10 的余数为 0，该号码便通过卢恩校验。[5][6] 为尚无校验位的数字串生成校验位时，从原数字串最右一位开始隔位乘以 2，校验位等于使总和达到 10 的倍数所需补加的数值。[5]

## 应用：支付卡、IMEI 和美国 NPI

卢恩校验位广泛用于标准化标识符系统：

- **支付卡主账号（PAN）**：支付网络和商户在交易授权前使用卢恩校验检测卡号输入错误。[2]
- **移动设备的 IMEI**：GSMA 的《IMEI 数据库用户指南》和 ETSI TS 123 003 附录 B 均规定，国际移动设备识别码（IMEI）的第 15 位为校验位，按卢恩公式计算。[3][4]
- **美国国家医疗服务提供者标识符（NPI）**：美国医疗保险和医疗补助服务中心（CMS）按带有 `80840` 前缀的方式对 10 位 NPI 应用卢恩公式。该前缀由医疗用途代码和美国国家代码组成。验证不含前缀的 10 位 NPI 时，在各位数字的加权和中加上常数 24 即可。[5]

## 检错局限与号码签发验证

卢恩算法能检测任何单个数字的抄录错误，以及大多数相邻数字对调造成的错误（`09` 与 `90` 互换除外）。它不属于密码学哈希算法，无法防止蓄意伪造。[1][6]

支付卡行业安全标准委员会（PCI SSC）在常见问题第 1137 条中指出，通过卢恩校验只表明号码符合格式要求，无法证明支付卡号已实际签发、处于有效状态或属于有效账户。[2] ISO/IEC 7812-1 的全文需付费查阅，本条目未直接查阅其全文，依据的是美国专利商标局（USPTO）、PCI SSC、GSMA、ETSI、CMS 和 Apache 的文档。[1][2][4][5]

## 常见问题

### 卢恩算法能检测哪些错误？

它能检测任何单个数字的录入错误，以及大多数相邻数字对调造成的错误，有助于在处理号码之前发现误输入。 [1][6]

### 通过卢恩校验能证明信用卡号真实或有效吗？

通过卢恩校验只表明号码符合格式要求。卡片是否已实际签发以及账户的状态，须由发卡机构或支付网络核实。 [2]

### 美国 NPI 使用卢恩算法时有何不同？

CMS 计算 NPI 校验位时，视同 9 位基础号码前带有前缀 80840（医疗用途与美国国家代码）。省略该前缀计算时，需在各位数字的加权和中加上常数 24。 [5]

### 除了支付卡，卢恩算法还用在哪里？

移动设备 IMEI 的校验位（依据 GSMA 和 ETSI TS 123 003 附录 B）和美国国家医疗服务提供者标识符（NPI）的校验位也按标准采用卢恩算法。 [3][4][5]

## 可引用的句子

- 汉斯·彼得·卢恩于 1954 年 7 月 20 日提交美国专利 US2950048A 的申请，该专利于 1960 年 8 月 23 日获授权。 [1]
- 卢恩校验从右向左将每隔一位的数字乘以 2，将两位数乘积的十位和个位相加。若最终总和除以 10 的余数为零，则通过校验。 [1][5][6]
- 该算法用于计算支付卡主账号（PAN）、移动设备 IMEI（依据 GSMA 和 ETSI TS 123 003 附录 B）以及美国 NPI（依据 CMS 规范，前缀 80840 对应常数 24）的校验位。 [2][3][4][5]
- 通过卢恩校验只表明号码格式有效，无法验证支付卡或标识符是否已实际签发或处于有效状态。 [2]

## 时间线

- 1954-07-20: 汉斯·彼得·卢恩就一台用于校验号码的计算机提交美国专利 US2950048A 的申请。 [1]
- 1960-08-23: 美国专利 US2950048A 公布并获授权。 [1]
- 2004-01-23: CMS 发布 NPI 校验位规范，采用卢恩公式，并纳入前缀 80840 所对应的常数 24。 [5]
- 2024-09: ETSI 发布 TS 123 003 V18.7.0，在附录 B 中详细规定移动设备 IMEI 的卢恩校验位。 [4]

## 来源

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). 发布于 1960-08-23. https://patents.google.com/patent/US2950048A/en (访问于 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. 发布于 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (访问于 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. 发布于 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (访问于 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). 发布于 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (访问于 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). 发布于 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (访问于 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. 发布于 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (访问于 2026-12-04; tier 2: academic or news)

## 引用本页

Mimirwiki. "卢恩算法（Luhn 算法）." 版本 6afa9152, 2026-12-04. https://mimirwiki.com/zh/wiki/luhn-algorithm

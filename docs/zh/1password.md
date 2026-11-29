---
title: "1Password"
subtitle: "总部位于多伦多的加密密码管理器与双密钥保险库服务"
canonical_url: https://mimirwiki.com/zh/wiki/1password
language: zh
page_class: entity
revision_sha256: 6df8d4b842fbbdc056358047f7d12a9594c4837424c12f5f852654c1a854ea72
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/1password.md
  txt: https://mimirwiki.com/zh/wiki/1password.txt
  json: https://mimirwiki.com/zh/wiki/1password.json
  jsonld: https://mimirwiki.com/zh/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  ja: https://mimirwiki.com/ja/wiki/1password
  es: https://mimirwiki.com/es/wiki/1password
  de: https://mimirwiki.com/de/wiki/1password
  fr: https://mimirwiki.com/fr/wiki/1password
  pt: https://mimirwiki.com/pt/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  it: https://mimirwiki.com/it/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password 是一款双密钥加密密码管理器。2026年11月19日，攻击者通过被入侵的员工 GitHub 账户获得入侵途径，事件于当日被发现。1Password 于2026年11月25日披露，部分客户的姓名、登录邮箱、标识符及公钥被复制，而加密的保险库内容和解密密钥未受影响。

1Password 是一款密码管理服务，由总部位于多伦多的 1Password 公司开发。它采用双密钥加密架构保护用户存储的凭据，该架构结合了用户的账户密码与设备生成的 34 位 Secret Key（密钥）。2026年11月25日，1Password 披露了一起于 2026年11月19日发现的后端安全事件：攻击者从部分客户处复制了有限的账户元数据，同时该公司表示，客户保险库、条目、密码及 Secret Key 未受影响。

**别名:** 1Password 密码管理器

## 关键事实

- **总部:** 加拿大多伦多 [4]
- **加密架构:** 双密钥模型，结合用户账户密码与设备生成的 34 位 Secret Key [2]
- **2026年11月事件时间线:** 2026年11月19日发现；2026年11月25日公开披露 (截至 2026-11-26) [4]
- **保险库影响（公司声明）:** 加密保险库数据、条目、密码及 Secret Key 未受影响；请警惕钓鱼攻击 (截至 2026-11-26) [1]

## 事实摘要

- **产品名称:** 1Password [1]
- **总部所在地:** 加拿大多伦多 [4]
- **安全模型:** 双密钥端到端加密（账户密码 + 34 位 Secret Key） [3]
- **2026年11月攻击途径:** 攻击者使用被入侵的员工企业 GitHub 账户推送恶意后端代码 [4]
- **受影响数据:** 部分客户的有限账户元数据（姓名、邮箱、ID、时间戳、公钥、SRP 参数） [5]
- **建议用户操作:** 无需更新账户；请留意钓鱼邮件 [1]

## 1Password 概述与双密钥加密模型

1Password 是由多伦多 1Password 公司运营的密码管理器，采用双密钥安全模型，使得只有用户持有解密保险库数据所需的密钥。[2][4] 每个账户都将用户自选的账户密码与一个在用户设备上生成、并保存在其应急工具包（Emergency Kit）中的唯一 34 位 Secret Key 配对使用。[3]

据 1Password 支持中心称，该公司不保存客户的 Secret Key，也无法找回，这意味着 1Password 本身无法解密客户保险库中存储的条目。[1][3]

## 1Password 2026年11月后端安全事件

1Password 于2026年11月25日披露，攻击者入侵了其部分后端系统，并从部分客户处复制了数量有限的客户账户信息。[1] TechCrunch 和 MacRumors 报道称，1Password 于2026年11月19日发现该入侵，攻击者入侵了一名员工的企业 GitHub 账户，并利用该账户访问源代码，向后端服务推送恶意代码。[4][5]

据 1Password 和 MacRumors 称，被复制的记录包括客户姓名、登录邮箱地址、账户及用户标识符、账户创建时间与最近登录时间戳、公钥，以及安全远程口令（SRP）协议参数。[1][5] 截至2026年11月26日，受影响客户的总数及任何独立第三方审计结果均未公开披露。[1][6]

## 1Password 保险库安全、补救措施与钓鱼警告

1Password 在其2026年11月25日的披露中表示，客户保险库数据、已存储的条目、账户密码及 Secret Key 是安全的，未受影响，因为 1Password 无法访问客户的密码或 Secret Key。[1]

该公司报告称，已实施遏制措施，恢复了受影响服务的干净版本，并触发了内部凭据轮换。[1] 1Password 建议客户无需更新其账户中的任何内容，但提醒他们警惕有针对性的钓鱼攻击，例如意外的 1Password 邀请或账户恢复邮件。[1]

## 1Password 2026年11月事件范围与未决问题

1Password 表示，在2026年11月的后端入侵事件中，仅有部分客户的有限账户元数据被复制，并指出安全远程口令（SRP）参数无法直接用于访问账户。[1][5] 截至2026年11月26日，1Password 尚未公布受影响客户账户的总数，也未公开发布任何独立第三方审计报告。[1][6]

## 常见问题

### 2026年11月的 1Password 事件中，客户密码或保险库条目是否被泄露？

1Password 于2026年11月25日表示，客户保险库数据、已存储条目、账户密码及 Secret Key 均安全且未受影响，因为 1Password 无法访问这些解密密钥。 [1][4]

### 2026年11月事件中，哪些客户账户信息被访问？

1Password 和 MacRumors 报道称，部分客户被复制的记录包括：姓名、登录邮箱地址、账户及用户标识符、创建时间与最近登录时间、公钥，以及安全远程口令（SRP）协议参数。 [1][5]

### 攻击者是如何入侵 1Password 后端系统的？

据 TechCrunch 和 MacRumors 引述 1Password 的披露，入侵于2026年11月19日被发现，攻击者入侵了一名员工的企业 GitHub 账户，并向后端服务推送了恶意代码。 [4][5]

### 1Password 用户需要更改主密码吗？

1Password 表示，用户无需更新其 1Password 账户中的任何内容，但应警惕冒充 1Password 邀请或账户恢复请求的钓鱼邮件。 [1]

## 可引用的句子

- 1Password 采用双密钥加密模型，将用户账户密码与设备生成的 34 位 Secret Key 配对，且 1Password 不存储该 Secret Key。 [2][3]
- 2026年11月25日，1Password 披露了一起于2026年11月19日发现的后端事件：攻击者入侵了一名员工的企业 GitHub 账户，并向后端服务推送了恶意代码。 [1][4][5]
- 1Password 表示，部分客户的有限账户记录（包括姓名、登录邮箱、标识符、时间戳、公钥及 SRP 参数）被复制，而加密保险库、条目、密码及 Secret Key 未受影响。 [1][5]
- 1Password 报告称已轮换内部凭据并恢复了干净的服务，同时建议客户无需更改账户，但需警惕钓鱼邮件。 [1]

## 来源

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. 发布于 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (访问于 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (访问于 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (访问于 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. 发布于 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (访问于 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. 发布于 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (访问于 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. 发布于 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (访问于 2026-11-26; tier 2: academic or news)

## 引用本页

Mimirwiki. "1Password." 版本 6df8d4b8, 2026-11-26. https://mimirwiki.com/zh/wiki/1password

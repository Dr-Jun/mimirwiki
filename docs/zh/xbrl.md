---
title: "XBRL（可扩展商业报告语言）"
subtitle: "为财务和商业数据添加机器可读标签的开放式数字报告标准"
canonical_url: https://mimirwiki.com/zh/wiki/xbrl
language: zh
page_class: concept
revision_sha256: 0ec6a9631739aa12936a95fcbe50d40f6e1dff058aad96fd07664ff3cf82a676
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/xbrl.md
  txt: https://mimirwiki.com/zh/wiki/xbrl.txt
  json: https://mimirwiki.com/zh/wiki/xbrl.json
  jsonld: https://mimirwiki.com/zh/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  es: https://mimirwiki.com/es/wiki/xbrl
  de: https://mimirwiki.com/de/wiki/xbrl
  fr: https://mimirwiki.com/fr/wiki/xbrl
  pt: https://mimirwiki.com/pt/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  it: https://mimirwiki.com/it/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# XBRL（可扩展商业报告语言）

> XBRL 是一项开放的数字报告标准，通过为财务和商业披露数据添加标签，使软件能够自动解析、验证和比较报告数值。分类标准定义报告概念及其关系，实例报告为这些概念关联数值、期间和单位。内嵌式 XBRL（iXBRL）将标签直接嵌入 HTML 或 XHTML 文档，美国证券交易委员会和欧盟欧洲单一电子格式（ESEF）等主要监管框架均要求采用这一格式。

可扩展商业报告语言（Extensible Business Reporting Language，XBRL）是一项开放的全球标准，通过为报告数值关联机器可读的标签、定义和上下文信息，使商业和财务报告结构化。

**别名:** 可扩展商业报告语言, iXBRL, 内嵌式 XBRL

## 关键事实

- **标准维护机构:** XBRL International [1]
- **核心组成:** 分类标准（概念）和实例事实（数值） [2]
- **内嵌式 XBRL 1.1:** 推荐规范于 2013 年 11 月 18 日发布 [1]
- **美国证券交易委员会规则:** 2009 年 XBRL 规则和 2018 年 iXBRL 规则（17 CFR §232.405） [3]
- **欧盟要求:** 欧洲单一电子格式（ESEF）条例 (EU) 2019/815（XHTML 与 iXBRL） [5]
- **全球分类标准:** 国际财务报告准则（IFRS）会计分类标准（IFRS 基金会） [7]

## 事实摘要

- **类别:** 数字化商业报告标准 [2]
- **主要变体:** 嵌入 HTML 或 XHTML 的内嵌式 XBRL（iXBRL） [1]
- **美国法规:** 17 CFR §232.405（交互式数据文件） [4]
- **欧盟法规:** 欧盟委员会授权条例 (EU) 2019/815 [5]
- **欧盟监管机构:** 欧洲证券和市场管理局（ESMA，负责电子报告监管） [6]
- **会计分类标准:** IFRS 会计分类标准 [7]

## 分类标准与报告事实如何关联

XBRL 将通用的报告定义与各企业披露的具体数值分开。**分类标准**相当于一本结构化词典，定义报告概念（如营业收入或资产总额）、标签、参考资料以及计算关系或列报关系。[2][7]

企业报告提供具体的**报告事实**。每个报告数值都关联到分类标准中的一个概念，同时附有报告主体、会计期间、币种或计量单位及精度等上下文元数据。借助这一结构，软件可以直接提取可比较的指标，省去从非结构化文本中抓取数据的步骤。[2]

## 内嵌式 XBRL（iXBRL）兼顾人工阅读与机器解析

传统 XBRL 实例文档是供计算机读取的独立 XML 文件，因此申报人需要同时编制供人阅读的 HTML 报告和单独的 XBRL 附件。[2] XBRL International 于 2013 年 11 月 18 日发布《内嵌式 XBRL 1.1 推荐规范》，对**内嵌式 XBRL（iXBRL）**作出规定。这种格式将机器可读的 XBRL 标签直接嵌入 HTML 或 XHTML 文档。[1][2]

由于报表的呈现内容和结构化数据保存在同一个文件中，监管机构和投资者可以在浏览器中阅读排版后的财务报表，软件则可以从同一文件中准确提取已加标签的报告事实。[1][2]

## 美国证券交易委员会和欧盟的申报要求

在美国，美国证券交易委员会（SEC）于 2009 年 2 月 10 日发布最终规则，首次要求财务报告提交 XBRL 格式的交互式数据。该委员会随后于 2018 年 8 月 16 日通过最终规则，要求适用该规则的经营性公司和基金分阶段改用内嵌式 XBRL。[3][8] 具体提交要求载于 17 CFR §232.405。[4]

在欧盟，欧盟委员会授权条例 (EU) 2019/815 确立了欧洲单一电子格式（ESEF），由欧洲证券和市场管理局（ESMA）监管。欧盟受监管市场的发行人必须以 XHTML 格式编制年度财务报告，并使用符合 IFRS 基金会《IFRS 会计分类标准》的 XBRL 标签标记按国际财务报告准则（IFRS）编制的合并财务报表。[5][6][7]

## 各司法管辖区的适用范围与数据质量

具体申报范围、分阶段实施的日期以及允许使用的企业自定义扩展标签，因司法管辖区、申报类型和会计期间而异。[4][5][6] 即使申报文件符合 XBRL 语法，标签的准确性和不同企业数据的可比性仍取决于是否选用了恰当的概念，并需要独立验证。[2][7]

## 常见问题

### XBRL 分类标准与报告事实如何配合？

分类标准定义标准化的报告概念及其关系，例如国际财务报告准则（IFRS）或美国公认会计原则（US GAAP）中的项目。每份报告为这些概念关联具体数值、报告期间和单位。 [2][7]

### 与传统 XBRL 相比，内嵌式 XBRL（iXBRL）有何不同？

iXBRL 将机器可读的 XBRL 标签直接嵌入供人阅读的 HTML 或 XHTML 文件，省去了分别维护可阅读的报告和 XML 数据文件的需要。 [1][2]

### 美国证券交易委员会和欧盟如何使用 XBRL？

美国证券交易委员会依据 17 CFR §232.405 要求以内嵌式 XBRL 提交交互式数据。欧盟的 ESEF 条例（2019/815）要求以 XHTML 格式编制年度报告，并为按 IFRS 编制的合并财务报表添加 XBRL 标签。 [3][4][5][6]

### XBRL 能自动保证两家企业加了标签的数值具有可比性吗？

不能。XBRL 统一了数据结构，但各申报人使用标签的准确程度以及使用自定义扩展的方式各不相同，数据的可比性需要另行验证。 [2][7]

## 可引用的句子

- XBRL 将分类标准中定义的报告概念与各企业的具体报告事实关联起来，后者包含数值、期间和单位。 [2][7]
- 内嵌式 XBRL（iXBRL 1.1 于 2013 年 11 月 18 日发布）将 XBRL 标签嵌入 HTML 或 XHTML，使同一份文档既可供人阅读，也可由软件自动解析。 [1][2]
- 美国证券交易委员会于 2009 年采用 XBRL，并根据 2018 年 8 月 16 日的规则要求适用该规则的申报人改用内嵌式 XBRL。相关规定载于 17 CFR §232.405。 [3][4][8]
- 根据欧盟授权条例 2019/815（ESEF），受监管市场的发行人以 XHTML 格式编制年度财务报告，并为按 IFRS 编制的合并财务报表添加 XBRL 标签。 [5][6][7]

## 时间线

- 2009-02-10: 美国证券交易委员会发布最终规则，规定财务报告采用 XBRL 格式的交互式数据（74 FR 6776）。 [8]
- 2013-11-18: XBRL International 发布《内嵌式 XBRL 1.1 推荐规范》。 [1]
- 2018-08-16: 美国证券交易委员会发布最终规则，要求适用该规则的申报人分阶段采用内嵌式 XBRL（83 FR 40846）。 [3]
- 2019-05-29: 欧盟发布欧盟委员会授权条例 (EU) 2019/815，确立欧洲单一电子格式（ESEF）。 [5]

## 来源

1. Inline XBRL Part 1: Specification 1.1. XBRL International. 发布于 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (访问于 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. 发布于 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (访问于 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). 发布于 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (访问于 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). 发布于 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (访问于 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). 发布于 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (访问于 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). 发布于 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (访问于 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. 发布于 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (访问于 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). 发布于 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (访问于 2026-12-04; tier 1: government or public registry)

## 引用本页

Mimirwiki. "XBRL（可扩展商业报告语言）." 版本 0ec6a963, 2026-12-04. https://mimirwiki.com/zh/wiki/xbrl

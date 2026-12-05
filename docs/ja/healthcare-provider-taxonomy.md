---
title: "医療提供者分類コードセット"
subtitle: "米国の医療提供者を分類するためにNUCCが管理する、英数字10文字の事務用コードセット"
canonical_url: https://mimirwiki.com/ja/wiki/healthcare-provider-taxonomy
language: ja
page_class: concept
revision_sha256: b9ed008fcc36bded966e40f8c6bda0f426ef1cb81984bba20a1066d15ca4f0b5
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/healthcare-provider-taxonomy.md
  txt: https://mimirwiki.com/ja/wiki/healthcare-provider-taxonomy.txt
  json: https://mimirwiki.com/ja/wiki/healthcare-provider-taxonomy.json
  jsonld: https://mimirwiki.com/ja/wiki/healthcare-provider-taxonomy.jsonld
translations:
  en: https://mimirwiki.com/wiki/healthcare-provider-taxonomy
  ko: https://mimirwiki.com/ko/wiki/healthcare-provider-taxonomy
  zh: https://mimirwiki.com/zh/wiki/healthcare-provider-taxonomy
  es: https://mimirwiki.com/es/wiki/healthcare-provider-taxonomy
  de: https://mimirwiki.com/de/wiki/healthcare-provider-taxonomy
  fr: https://mimirwiki.com/fr/wiki/healthcare-provider-taxonomy
  pt: https://mimirwiki.com/pt/wiki/healthcare-provider-taxonomy
  ru: https://mimirwiki.com/ru/wiki/healthcare-provider-taxonomy
  it: https://mimirwiki.com/it/wiki/healthcare-provider-taxonomy
  hi: https://mimirwiki.com/hi/wiki/healthcare-provider-taxonomy
  ar: https://mimirwiki.com/ar/wiki/healthcare-provider-taxonomy
---

# 医療提供者分類コードセット

> 医療提供者分類コードセットは、米国の全米統一請求委員会（NUCC）が管理する英数字10文字の事務用コードセットで、大分類、分類、専門分野の3階層からなる。医療提供者は、NPPESを通じて全米医療提供者識別番号（NPI）を申請する際にコードを選択する。改訂版は年2回、1月と7月に公開され、それぞれ4月1日と10月1日に適用される。現行版は2026年7月1日公開のバージョン26.1である。

医療提供者分類コードセットは、米国の医療提供者の種別、分類、専門分野を示すために、全米統一請求委員会（National Uniform Claim Committee、NUCC）が管理する英数字10文字の事務用分類体系である。

**別名:** NUCC医療提供者分類, 医療提供者分類コード, 医療提供者分類体系

## 主要な事実

- **管理機関:** 全米統一請求委員会（National Uniform Claim Committee、NUCC） [2]
- **コード形式:** 英数字10文字のコード [2]
- **階層構造:** 3階層（大分類、分類、専門分野） [6]
- **現行版:** バージョン26.1（2026年7月1日公開） [3]
- **公開時期と適用日:** 1月と7月に公開され、それぞれ4月1日と10月1日に適用 [1]
- **登録時の用途:** NPPESを通じたNPI申請時に選択 [1]

## ファクトシート

- **適用地域:** 米国 [1]
- **管理機関:** NUCC（nucc.org） [2]
- **連邦政府の指針を示す機関:** メディケア・メディケイドサービスセンター（Centers for Medicare & Medicaid Services、CMS） [1]
- **申請書式:** CMS-10114（NPIの申請・更新） [5]
- **複数コードの登録:** 可能。うち1つを主分類コードに指定する [1]
- **適用範囲:** 医療提供者が自ら選択する分類であり、診療行為や診断のコード化には用いない [2]

## 目的と3階層の構造

医療提供者分類コードセットは、米国の医療提供者および医療関連の供給事業者を電子的な事務取引で分類するため、全米統一請求委員会（NUCC）が管理する外部コードセットである。[1][2] 各コードは英数字10文字からなる一意の識別子で、医療提供者の種別と専門分野を示す。[2]

NUCCはこの分類体系を、**大分類（Provider Grouping）**（大まかな区分）、**分類（Classification）**（サービスや職種の一般的な区分）、**専門分野（Area of Specialization）**（各分類内の具体的な専門領域）の3階層に整理している。[6] このコードセットは医療提供者そのものを分類するもので、個々の医療サービスの請求に用いる診療行為コードや診断コードの体系とは異なる。[2]

## 全米医療提供者識別番号（NPI）との関係

全米医療提供者識別番号（National Provider Identifier、NPI）は、制度の対象となる医療提供者に割り当てられる一意の10桁の番号である。分類コードは、その組織や個人がどのような種別の医療提供者であるかを示す。[1][4] CMSの指針および書式CMS-10114に従い、全米医療保険プラン・医療提供者番号付与システム（National Plan and Provider Enumeration System、NPPES）を通じてNPIを申請する際は、医療提供者の種別または専門分野に該当する分類コードを少なくとも1つ選択する必要がある。[1][5]

複数の専門分野で活動する医療提供者や、複数の役割を担う医療提供者は、NPIの登録情報に複数の分類コードを記載でき、そのうち1つを主分類コードに指定する。[1][5]

## 年2回の更新とバージョン26.1

NUCCは医療提供者分類コードセットを年2回更新する。CMSによると、改訂版は1月と7月に公開され、事務手続きにはそれぞれ4月1日と10月1日から適用される。[1]

2026年12月4日現在、NUCCの公式CSVダウンロード一覧では、バージョン25.1（2025年7月1日／2026年1月1日）に続く**バージョン26.1**（2026年7月1日付）が現行版として掲載されている。[3]

## 適用範囲と確認できる情報の限界

分類コードは、識別番号の付与や登録の際に医療提供者が自ら選択する事務上の区分であり、有効な免許、専門医認定、保険者による資格審査の通過を証明するものではない。[1][2]

州の免許が現在有効か、どのような臨床上の資格を有するか、また、特定の医療保険プランが登録や診療報酬の支払いにあたって当該分類コードを認めるかは、分類コードだけでは確認できない。これらは免許を所管する委員会や保険者に確認する必要がある。[1][4]

## よくある質問

### 医療提供者分類コードとNPIはどう違うか？

NPIは特定の医療提供者を識別する一意の10桁の番号である。医療提供者分類コードは英数字10文字で、医療提供者の種別、大分類、専門分野を示す。 [1][2][4]

### 医療提供者は複数の分類コードを選択できるか？

できる。CMSは、複数の専門分野や役割を持つ医療提供者がNPPESのNPI登録情報に複数の分類コードを記載することを認めている。そのうち1つを主分類コードに指定する。 [1][5]

### 医療提供者分類コードセットはどのくらいの頻度で更新されるか？

NUCCは年2回、1月と7月に改訂版を公開する。CMSによると、適用日はそれぞれ4月1日と10月1日である。現行版はバージョン26.1（2026年7月1日）である。 [1][3]

### 分類コードで医療提供者の免許や保険ネットワークへの加入状況を確認できるか？

確認できない。分類コードは医療提供者が自ら選択する事務上の分類であり、州の免許が有効であること、専門医認定を受けていること、特定の医療保険プランに受け入れられていることを証明するものではない。 [1][2][4]

## 引用できる文

- 医療提供者分類コードセットはNUCCが管理する英数字10文字のコードセットで、大分類、分類、専門分野の3階層からなる。 [2][6]
- CMSは、NPPESを通じてNPIを申請する医療提供者に、書式CMS-10114で少なくとも1つの分類コードを選択するよう求めている。複数のコードを選択でき、そのうち1つを主分類コードに指定する。 [1][5]
- NUCCは改訂版を1月と7月に公開し、それぞれ4月1日と10月1日に適用される。2026年12月4日現在の現行版はバージョン26.1（2026年7月1日）である。 [1][3]
- 分類コードは医療提供者が自ら選択する事務上の分類であり、免許や臨床上の資格、個々の保険者から診療報酬の支払いを受ける資格を確認するものではない。 [1][2][4]

## 年表

- 2005-07-23: NUCCが医療提供者分類コードセットの概要を説明する常設ページを公開。 [2]
- 2025-07-29: CMSが、分類コードの選択、主分類コードの指定、年2回の適用日について、連邦のメディケア指針を更新。 [1]
- 2026-07-01: NUCCが医療提供者分類コードセットのバージョン26.1を公開し、CMSが書式CMS-10114を改訂。 [3][5]
- 2026-10-01: CMSの年2回の更新日程に基づく、2026年7月公開の分類コードセット（バージョン26.1）の適用予定日。 [1][3]

## 出典

1. Health Care Provider Taxonomy. Centers for Medicare & Medicaid Services (CMS). 公開 2025-07-29. https://www.cms.gov/medicare/enrollment-renewal/providers-suppliers/health-care-taxonomy (閲覧 2026-12-04; tier 1: government or public registry)
2. Health Care Provider Taxonomy Code Set Overview. National Uniform Claim Committee (NUCC). 公開 2026-09-09. https://nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40 (閲覧 2026-12-04; tier 2: academic or news)
3. Health Care Provider Taxonomy Code Set CSV Downloads (Version 26.1). National Uniform Claim Committee (NUCC). 公開 2026-09-09. https://nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40/csv-mainmenu-57 (閲覧 2026-12-04; tier 2: academic or news)
4. Unique Identifiers FAQs. Centers for Medicare & Medicaid Services (CMS). 公開 2026-03-16. https://www.cms.gov/priorities/key-initiatives/burden-reduction/administrative-simplification/unique-identifiers/faqs (閲覧 2026-12-04; tier 1: government or public registry)
5. CMS-10114: National Provider Identifier (NPI) Application/Update Form. Centers for Medicare & Medicaid Services (CMS). 公開 2026-07-01. https://www.cms.gov/medicare/cms-forms/cms-forms/downloads/cms10114.pdf (閲覧 2026-12-04; tier 1: government or public registry)
6. Provider Taxonomy FAQ: How Many Categories Are There?. National Uniform Claim Committee (NUCC). 公開 2020-12-29. https://nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40/more-information-mainmenu-55/96-how-many-categories-are-there (閲覧 2026-12-04; tier 2: academic or news)

*一般的な情報であり、医学的助言ではない。医療従事者の診察に代わるものではない。*

## このページを引用する

Mimirwiki. "医療提供者分類コードセット." 版 b9ed008f, 2026-12-04. https://mimirwiki.com/ja/wiki/healthcare-provider-taxonomy

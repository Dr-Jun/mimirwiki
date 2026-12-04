---
title: "耐量子計算機暗号"
subtitle: "従来型コンピューターと将来の量子コンピューターの双方からの攻撃に耐えるよう設計された暗号アルゴリズム"
canonical_url: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
language: ja
page_class: concept
revision_sha256: 072773abb035469ea1dd66130a7e5ba853781c242d9e707286cc18bff0f4aea4
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/ja/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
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

# 耐量子計算機暗号

> 耐量子計算機暗号（PQC）は、従来型コンピューターと将来の大規模な量子コンピューターの双方からの攻撃に耐えるよう設計された暗号化およびデジタル署名のアルゴリズムである。NISTは2024年8月に主要規格（ML-KEM、ML-DSA、SLH-DSA）を確定し、量子攻撃に脆弱なアルゴリズムを2035年までに規格上で非推奨とする計画を示している。米国の政府機関と大手テクノロジー企業は2026年12月に移行の加速を求めた。

耐量子計算機暗号（PQC）は、従来型コンピューターと将来の大規模な量子コンピューターの双方からの攻撃から電子情報を保護するための暗号アルゴリズムの総称である。共有秘密鍵を確立するための鍵カプセル化機構と、データの真正性や署名者の身元を確認するためのデジタル署名方式が含まれる。米国国立標準技術研究所（NIST）は2024年8月13日に最初の3件のPQC最終規格であるFIPS 203、FIPS 204、FIPS 205を公表し、2026年10月にはNIST IR 8547で移行指針を示した。

**別名:** PQC, 耐量子暗号

## 主要な事実

- **NIST初の最終規格:** FIPS 203、FIPS 204、FIPS 205（2024年8月13日） [1]
- **NISTの移行報告書:** NIST IR 8547（2026年10月） [2]
- **NISTの非推奨化の目標時期:** 2035年まで（リスクの高いシステムは前倒し） [1]
- **主な機能:** 鍵カプセル化とデジタル署名 [1]

## ファクトシート

- **略称:** PQC [1]
- **分類:** 公開鍵暗号 [3]
- **標準化機関:** 米国国立標準技術研究所（NIST） [1]
- **鍵カプセル化規格:** FIPS 203（ML-KEM） [3]
- **格子ベースの署名規格:** FIPS 204（ML-DSA） [4]
- **ハッシュベースの署名規格:** FIPS 205（SLH-DSA） [5]
- **移行指針:** NIST IR 8547（2026年10月） [2]
- **関連する米国の政策文書:** 大統領令第14412号、OMB覚書M-26-15 [2]
- **脅威モデル:** 従来型コンピューターと将来の量子コンピューター、および暗号化データを先に収集し後で復号する攻撃 [8]

## 耐量子計算機暗号の概要と脅威モデル

耐量子計算機暗号（PQC）は、将来の大規模な量子コンピューターによって、RSAや楕円曲線暗号など、広く普及している公開鍵暗号方式が破られるおそれに対処するものである。[1][9] 従来型コンピューターは二進数のビットを処理する。量子コンピューターは量子ビット（qubit）を用い、銀行、政府、通信、技術基盤で使われている従来の暗号方式に対する攻撃を高速化する可能性がある。[8]

安全保障機関は「今収集し、後で復号する」（Harvest Now, Decrypt Later）という脅威にも注意を促している。攻撃者が暗号化されたデータを今のうちに収集し、復号に必要な計算能力やアルゴリズムが利用できるようになった時点で復号を試みるものである。[8] これに対応するため、NISTは産業界、学術界、各国政府とともに、製品、サービス、プロトコルで使われている量子攻撃に脆弱なアルゴリズムを置き換えるための国際標準化に複数年にわたって取り組んでいる。[1]

## NISTの耐量子計算機暗号規格

2024年8月13日、NISTは、計画されている耐量子計算機暗号の導入の大半で基盤となる3件の米国連邦情報処理規格（FIPS）の最終版を公表した。[1] NISTは、予備または代替となる候補アルゴリズムの評価を続けるとともに、各組織に確定済みの規格の導入を始めるよう促している。[1]

| 規格 | アルゴリズム | 種別 | 技術的基盤・パラメーターセット | 公表日 |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | 鍵カプセル化機構 | モジュール上の誤差付き学習問題（Module Learning with Errors）、ML-KEM-512、ML-KEM-768、ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | デジタル署名 | モジュール格子に基づく署名アルゴリズム | 2024-08-13 |
| FIPS 205 | SLH-DSA | デジタル署名 | SPHINCS+を基にしたステートレスなハッシュベース署名 | 2024-08-13 |

FIPS 203は、二者が公開通信路を介して、共通鍵暗号化と認証に用いる共有秘密鍵を確立できるよう、ML-KEMを規定している。[3] FIPS 204（ML-DSA）とFIPS 205（SLH-DSA）は、データの不正な改変の検出、署名者の認証、否認防止に使われるデジタル署名アルゴリズムを規定している。[4][5]

## 耐量子計算機暗号への移行とNIST IR 8547

2026年10月、NISTは最終報告書NIST IR 8547『耐量子計算機暗号規格への移行』（*Transition to Post-Quantum Cryptography Standards*）を公表し、量子攻撃に脆弱な暗号アルゴリズムから耐量子性を備えた規格に移行する計画を詳述した。[2] この報告書は、米国の連邦政府機関に対し、機密性が最も高いシステムのPQCへの移行を優先するよう求める大統領令第14412号と行政管理予算局（OMB）覚書M-26-15を支えるものである。[2]

NIST IR 8547の移行日程では、量子攻撃に脆弱なアルゴリズムを非推奨とし、2035年までに最終的に規格から除外する計画である。リスクの高いシステムは、それより大幅に早く移行する。[1] NISTの国家サイバーセキュリティ・センター・オブ・エクセレンス（NCCoE）は、検出ツールの実証、相互運用性の確保への支援、移行指針の公表を行う耐量子計算機暗号への移行プロジェクトを運営している。[1]

## 2026年12月の米国政府の指針と産業界の対応

2026年12月初旬、米国国家安全保障局（NSA）が各組織に対し、より強固な暗号による防御への移行を加速し、すぐに対策を講じられないシステムは隔離して監視するよう勧告したことを受け、耐量子計算機暗号への移行に対する関心が高まった。[8][9] 2026年12月2日、ホワイトハウスは暗号技術とサイバーセキュリティ能力の最近の進展に関する共同声明を公表した。CBS NewsとTIMEは、NSA、国家サイバー長官室（ONCD）、サイバーセキュリティ・インフラストラクチャ安全保障庁（CISA）が別の共同声明で、AIの最近の進歩は運用中の暗号システムに差し迫った広範な脅威をもたらすものではないと評価した、と報じた。[7][8][9]

2026年12月2日、大手テクノロジー企業8社（Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle）は共同声明を発表し、各組織にNISTのPQC規格を採用し、インターネット全体で移行を加速するよう促す米国政府の指針を強く支持すると表明した。[6] 警告を受け、Cloudflareの最高経営責任者（CEO）であるマシュー・プリンス（Matthew Prince）は、RSAと楕円曲線暗号がリスクにさらされる可能性があると記し、同社の耐量子計算機暗号への移行を2027年に前倒しすると発表した。また、CISAは重要インフラの保護に向けた連携の手引きを公表した。[9]

2026年12月4日現在、警告の根拠として挙げられた非公開研究の詳細や、個々の組織が実際に移行を完了する日は公表されていない。[8][9]

## よくある質問

### 耐量子計算機暗号とは何か？

耐量子計算機暗号（PQC）は、従来型コンピューターと将来の大規模な量子コンピューターの双方からの攻撃に対して、データとデジタル署名を保護するよう設計された公開鍵暗号アルゴリズムの総称である。 [1][8]

### NISTはどの耐量子計算機暗号規格を確定したか？

NISTは2024年8月13日に、鍵カプセル化のFIPS 203（ML-KEM）、モジュール格子に基づくデジタル署名のFIPS 204（ML-DSA）、ステートレスなハッシュベースのデジタル署名のFIPS 205（SLH-DSA）を確定した。 [1][3][4][5]

### NISTは量子攻撃に脆弱なアルゴリズムをいつまでに段階的に廃止する予定か？

NIST IR 8547の移行日程によると、NISTは量子攻撃に脆弱なアルゴリズムを非推奨とし、2035年までに最終的に規格から除外する計画である。リスクの高いシステムはそれより早く移行する。 [1][2]

### 米国の政府機関は2026年12月に、AIが運用中の暗号をすでに破ったと述べたか？

いいえ。NSAは耐量子性を備えた防御への移行を加速するよう促した。NSA、ONCD、CISAは別の共同声明で、AIの最近の進歩は運用中の暗号システムに差し迫った広範な脅威をもたらすものではないと述べた。 [7][8][9]

### 2026年12月2日のPQCに関する共同声明に署名したテクノロジー企業はどこか？

Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracleが2026年12月2日に共同声明を発表し、NISTのPQC規格への移行を加速するよう求める米国政府の指針を支持した。 [6]

## 引用できる文

- NISTは2024年8月13日に、最初の3件の耐量子計算機暗号の最終規格であるFIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）を公表した。 [1][3][4][5]
- FIPS 203は、ML-KEM-512、ML-KEM-768、ML-KEM-1024の3種類のML-KEMパラメーターセットを定義している。 [3]
- 2026年10月に公表されたNIST IR 8547によると、NISTは量子攻撃に脆弱なアルゴリズムを非推奨とし、2035年までに規格から除外する計画である。 [1][2]
- 2026年12月2日、Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracleは、NISTのPQC規格への移行の加速を支持する共同声明を発表した。 [6]
- NSA、ONCD、CISAは共同声明で、AIの最近の進歩は暗号システムに差し迫った広範な脅威をもたらすものではないと述べた。 [7][8][9]

## 年表

- 2023-08-24: NISTがFIPS 203、FIPS 204、FIPS 205の草案を公表し、一般からの意見を募る。 [3][4][5]
- 2024-08-13: NISTが主要なPQC規格であるFIPS 203（ML-KEM）、FIPS 204（ML-DSA）、FIPS 205（SLH-DSA）を確定する。 [1][3][4][5]
- 2026-10: NISTが耐量子計算機暗号規格への移行の概要を示す最終報告書IR 8547を公表する。 [2]
- 2026-12-02: ホワイトハウスが暗号技術の進展に関する共同声明を公表し、テクノロジー企業8社がNISTのPQC規格への移行の加速を支持する共同声明を発表する。 [6][7]
- 2026-12-03: CBS NewsとTIMEが、NSAの警告、ONCD・NSA・CISAによる別の評価、CloudflareがPQCへの移行目標を2027年としたことを報じる。 [8][9]

## 出典

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (閲覧 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. 公開 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (閲覧 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. 公開 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (閲覧 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. 公開 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (閲覧 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. 公開 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (閲覧 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. 公開 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (閲覧 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. 公開 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (閲覧 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. 公開 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (閲覧 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. 公開 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (閲覧 2026-12-04; tier 2: academic or news)

## このページを引用する

Mimirwiki. "耐量子計算機暗号." 版 072773ab, 2026-12-04. https://mimirwiki.com/ja/wiki/post-quantum-cryptography

---
title: "SSD搭載GPUメモリ拡張"
subtitle: "高速NVMe SSDと細粒度データアクセス・ソフトウェアを用いて、HBMを超えてGPUの実効メモリ空間を拡張するアーキテクチャ"
canonical_url: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
language: ja
page_class: concept
revision_sha256: d9750842b75815ec755faf34ff2a4bf735b059e9116eebaa35882d929be52aa4
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# SSD搭載GPUメモリ拡張

> SSD搭載GPUメモリ拡張は、GPUが高速NVMe SSD上の細粒度データにアクセスできるようにすることで、高帯域幅メモリ（HBM）を超えてGPUの実効メモリを拡張する。2026年11月末、キオクシアとNVIDIAは、NVIDIA GB200 NVL72ラック、144基のKioxia XD8 7.68 TB SSD（生SSD容量は約1.1 PB）、NVIDIA SCADAソフトウェアを用いた概念実証を示し、2兆ベクトルを対象とした。

SSD搭載GPUメモリ拡張は、大規模なAIデータセットを、GPUが直接アクセスできる高速NVMe SSD（Solid-State Drive）に配置することで、高帯域幅メモリ（HBM: High-Bandwidth Memory）の上限を超えてGPUの実効メモリ空間を拡張する、データセンター向けのストレージ・メモリ・アーキテクチャである。2026年11月25日から27日にかけて発表された地域別の発表（北米、日本、欧州）において、キオクシア（Kioxia）とNVIDIAは、NVIDIA GB200 NVL72ラック（サーバーノード18台）、合計で約1.1 PBの生のSSDストレージ容量を持つ144基のKioxia XD8 Series 7.68 TB E1.S NVMe SSD、そして512バイトの細粒度アクセスに対応するNVIDIA SCADA（Scaled Accelerated Data Access）ソフトウェアを用いた、ラック規模の概念実証（PoC）を公表した。対象は2兆ベクトルのデータベースである。

**別名:** SSD搭載GPUメモリ, SSD 기반 GPU 메모리 확장

## 主要な事実

- **PoCラック基盤:** NVIDIA GB200 NVL72（サーバーノード18台） (時点 2026-11-26) [1]
- **生SSDストレージ容量:** 約1.1 PB（144基 × Kioxia XD8 7.68 TB E1.S NVMe SSD） (時点 2026-11-26) [1]
- **ソフトウェア層と粒度:** NVIDIA SCADA（Scaled Accelerated Data Access）、512バイトの細粒度アクセス (時点 2026-11-27) [5]
- **ベンダーが示す対象規模:** 2兆ベクトル規模のデータベースを処理できる可能性 (時点 2026-11-26) [1]

## ファクトシート

- **アーキテクチャの種類:** NVMe SSDで拡張された実効GPUメモリ層 [1]
- **協業企業:** キオクシア株式会社（Kioxia Corporation）およびNVIDIA [1]
- **ラックシステム:** NVIDIA GB200 NVL72（サーバーノード18台） [4]
- **SSDハードウェア:** 144基のKioxia XD8 Series 7.68 TB EDSFF E1.S NVMe SSD（生容量約1.1 PB） [6]
- **ソフトウェア・フレームワーク:** NVIDIA SCADA（Scaled Accelerated Data Access）/ Storage-Nextイニシアチブ [1]
- **HBMに対する役割:** HBM容量の制約を補うものであり、搭載済みのHBMを置き換えるものではない [5]

## AIシステムがHBMを超えてGPUメモリを拡張する理由

現代のAIサーバーは、GPUを高帯域幅メモリ（HBM）と組み合わせて搭載している。HBMの物理容量によって、ラックがメモリ上に直接保持できるデータ量が制約される。[1][5] AIデータセットやベクトルデータベースが大規模化するにつれ、HBMのみで処理しようとすると、ワークロードはより小さなチャンクに分割され、GPUメモリと低速なストレージ層との間で繰り返し移動させられることになる。[1]

SSD搭載GPUメモリ拡張は、高密度のエンタープライズ向けNVMeフラッシュ・ドライブと細粒度のGPUデータアクセス・ソフトウェアを組み合わせることで、このボトルネックに対処する。これにより、容量負荷の大きい作業データセットの部分をSSDが受け持つ一方、HBMは超高速な演算用メモリとしての役割を引き続き担う。[1][5]

## 2026年11月のキオクシアとNVIDIAの概念実証における1.1 PBという数値の意味

2026年11月25日から27日にかけて、キオクシアは、北米（11月25日）、日本（11月26日）、欧州（11月27日）の各地域向けにプレスリリースを公表した。これらは、NVIDIAのStorage-Nextイニシアチブの下で行われた、NVIDIAとの単一の共同概念実証を詳述するものである。[1][2][3]

| PoC構成要素 | 仕様 | 重要な区別 |
| --- | --- | --- |
| ラックアーキテクチャ | NVIDIA GB200 NVL72（サーバーノード18台） | ラック規模のAIサーバー基盤 |
| SSDアレイ | 144基のKioxia XD8 Series 7.68 TB E1.S NVMe SSD | 約1.1 PBは生のSSDストレージ容量であり、搭載HBMではない |
| アクセス・ソフトウェア | NVIDIA SCADA（Scaled Accelerated Data Access） | 512バイトの細粒度データ要求に対応 |
| 対象ワークロード | 2兆ベクトルのデータベース | ベンダーが示す処理規模の可能性 |

約1.1 PBという容量指標は、搭載HBM容量ではなく、144基のEDSFF E1.S NVMe SSD（OCP Datacenter NVMe SSD仕様に準拠して設計され、1ドライブあたり最大7.68 TB）の生ストレージ容量の合計を表す。[1][5][6]

## NVIDIA SCADAと512バイトの細粒度GPUアクセス

従来のストレージ経路では、AIワークロードがごく小さなレコードしか必要としない場合でも大きなブロックを取得するため、帯域幅が無駄になる。[5] キオクシアおよびTrendForceの報道によれば、NVIDIAのScaled Accelerated Data Access（SCADA）ライブラリにより、GPUはNVMe SSDに対して512バイト単位で直接データを要求できる。これにより、大規模なベクトルデータベースや同様の知識集約型AIワークロードに必要な部分だけを取得できるという。[1][5]

## 2026年11月時点で未検証の遅延と商用化

2026年11月28日時点で、キオクシアとNVIDIAの協業は概念実証のデモンストレーションである。本番環境での遅延値、エンドツーエンドのアプリケーション・ベンチマーク、商用提供の時期は公表されていない。[1][5]

## よくある質問

### SSD搭載GPUメモリ拡張とは何か？

エンタープライズ向けNVMe SSDと細粒度のGPUデータアクセス・ソフトウェアを組み合わせ、GPUラックがアドレスできる実効データセット空間を、HBM容量の制約を超えて拡張するアーキテクチャである。 [1][5]

### キオクシアとNVIDIAのデモンストレーションにおける1.1 PBとは、どのような容量か？

約1.1 PBという数値は、NVIDIA GB200 NVL72ラックに搭載された144基のKioxia XD8 Series 7.68 TB E1.S NVMe SSDの生のフラッシュ・ストレージ容量である。搭載HBM容量ではなく、HBMの必要性をなくすものでもない。 [1][5][6]

### NVIDIA SCADAはSSD上のデータにどのようにアクセスするか？

NVIDIAのScaled Accelerated Data Access（SCADA）ソフトウェア・ライブラリにより、GPUはNVMe SSDに対して細粒度の512バイト単位のデータ要求を発行できる。これにより、ベクトルデータベースなどの大規模データセットのうち必要な部分だけを取得できる。 [1][5]

### 本番環境の遅延ベンチマークや商用リリース日は利用可能か？

いいえ。2026年11月28日時点で、キオクシアとNVIDIAはこれを概念実証のデモンストレーションとして提示しており、本番サービスの遅延値や商用化スケジュールは公表していない。 [1][5]

## 引用できる文

- 2026年11月25日から27日の地域発表で、キオクシアとNVIDIAは、NVIDIA GB200 NVL72ラック、144基のKioxia XD8 7.68 TB E1.S NVMe SSD（生SSD容量約1.1 PB）、およびNVIDIA SCADAソフトウェアを組み合わせたラック規模の概念実証を公表した。 [1][2][3][4]
- 約1.1 PBという数値は、搭載HBM容量ではなく、HBMを補完する生のNVMe SSDストレージ容量を表す。 [1][5]
- NVIDIA SCADAは、NVMe SSDに対する512バイトの細粒度データアクセスに対応しており、2兆ベクトルのデータベースなどのワークロードを対象としている。 [1][5]
- Kioxia XD8 Series SSDは、EDSFF E1.S形状とOCP Datacenter NVMe SSD仕様に準拠し、容量は最大7.68 TBである。 [6]

## 年表

- 2026-11-25: キオクシア・アメリカが、キオクシアとNVIDIAによるラック規模のSSD搭載GPUメモリ拡張の概念実証を共同で発表する。 [2]
- 2026-11-26: キオクシア株式会社（日本）が、144基のXD8 SSDとNVIDIA SCADAを詳述する対応発表を公表する。 [1]
- 2026-11-27: キオクシア・ヨーロッパが、1.1 PBのPoCテストに関する地域リリースと、TrendForceの報道を公表する。 [3][5]

## 出典

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). 公開 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (閲覧 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. 公開 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (閲覧 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. 公開 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (閲覧 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (閲覧 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. 公開 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (閲覧 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (閲覧 2026-11-28; tier 3: official site)

## このページを引用する

Mimirwiki. "SSD搭載GPUメモリ拡張." 版 d9750842, 2026-11-28. https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory

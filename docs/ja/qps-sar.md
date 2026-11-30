---
title: "QPS-SAR"
subtitle: "日本のQPS研究所が開発・運用するXバンド小型合成開口レーダー地球観測衛星コンステレーション"
canonical_url: https://mimirwiki.com/ja/wiki/qps-sar
language: ja
page_class: entity
revision_sha256: 0804491e87e52cbd84fa28e0066426ec22ea5c81af02fa8e2bf867039c1d4242
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/qps-sar.md
  txt: https://mimirwiki.com/ja/wiki/qps-sar.txt
  json: https://mimirwiki.com/ja/wiki/qps-sar.json
  jsonld: https://mimirwiki.com/ja/wiki/qps-sar.jsonld
translations:
  en: https://mimirwiki.com/wiki/qps-sar
  ko: https://mimirwiki.com/ko/wiki/qps-sar
  zh: https://mimirwiki.com/zh/wiki/qps-sar
  es: https://mimirwiki.com/es/wiki/qps-sar
  de: https://mimirwiki.com/de/wiki/qps-sar
  fr: https://mimirwiki.com/fr/wiki/qps-sar
  pt: https://mimirwiki.com/pt/wiki/qps-sar
  ru: https://mimirwiki.com/ru/wiki/qps-sar
  it: https://mimirwiki.com/it/wiki/qps-sar
  hi: https://mimirwiki.com/hi/wiki/qps-sar
  ar: https://mimirwiki.com/ar/wiki/qps-sar
---

# QPS-SAR

> QPS-SARは、特許を取得した直径3.6 mの軽量展開式パラボラアンテナと9.6 GHzのXバンドレーダーを用い、昼夜を問わず雲を通して地表を観測できる。スポットライトモードでの最高分解能は0.46 m。2026年にQPS-SAR-20やQPS-SAR-19などを打ち上げたiQPSは、2028年5月までに24機体制を構築し、2030年までにさらに拡充して、平均10分間隔の準リアルタイム観測を目指している。

QPS-SARは、2005年に設立された福岡の宇宙企業、株式会社QPS研究所（iQPS）が開発・運用する、100 kg級の小型合成開口レーダー（SAR）地球観測衛星のコンステレーションである。

**別名:** Q-shu Pioneers of Space SAR, iQPSのSAR衛星コンステレーション, WADATSUMI-II (QPS-SAR-20)

## 主要な事実

- **レーダーの周波数と電力:** 9.6 GHz（Xバンド）、帯域幅は最大600 MHz、ピーク放射電力は2,000 W (時点 2026-11-29) [6]
- **展開式アンテナ:** 展開時の直径は3.6 m（収納時は直径約80 cm、高さ約15 cm） (時点 2026-11-29) [5]
- **公称分解能:** スポットライトモードは0.46 m × 0.46 m（観測範囲7 km × 7 km）、ストリップマップモードは1.8 m × 0.46 m（観測範囲14 km × 7 km） (時点 2026-11-29) [6]
- **衛星コンステレーションの整備目標:** 2028年5月までに24機体制を構築し、2030年までにさらに拡充して平均観測間隔10分を目指す (時点 2026-11-29) [4]

## ファクトシート

- **運用主体:** 株式会社QPS研究所（iQPS、日本・福岡） [4]
- **衛星の規模:** 100 kg級の小型SAR衛星 [5]
- **レーダーの周波数帯:** 9.6 GHz（Xバンド）、HHまたはVV偏波 [6]
- **アンテナ直径:** 3.6 m（展開式メッシュアンテナ） [5]
- **観測モード:** ストリップマップモードとスポットライトモード（オフナディア角15～50度） [6]
- **運用軌道:** 太陽同期軌道（SSO）および傾斜軌道 [6]
- **国際登録:** WMOのOSCAR/Spaceに観測計画として掲載（2023～2031年） [1]

## QPS-SARの合成開口レーダー技術と仕様

**QPS-SAR**は光学カメラの代わりに**合成開口レーダー（SAR）**を用いる。地球に向けて**9.6 GHz（Xバンド）**の電波を送信し、反射信号の位相差から画像を再構成する [5][6]。電波は雲を透過し、太陽光に依存しないため、曇天や雨天でも昼夜を問わず地表の特徴を観測できる。また、干渉解析によって地表の微小な変位を検出できる [5][6]。

従来のSAR衛星の質量は通常1,000～2,000 kgである。iQPSは、収納時に**直径約80 cm、高さ約15 cm**に折りたためる、特許取得済みの**直径3.6 m**の展開式パラボラアンテナを開発し、QPS-SARを**100 kg級**に小型化した。iQPSによると、従来のSAR衛星と比べて質量は約20分の1、コストは約100分の1である [4][5]。iQPSが公表する主な製品仕様は、ピーク放射電力**2,000 W**、最大帯域幅**600 MHz**、**HHまたはVV**偏波、**15～50度**のオフナディア角（衛星直下方向からの角度）である。**ストリップマップモード**では14 km × 7 kmの範囲を1.8 m × 0.46 mの分解能で、**スポットライトモード**では7 km × 7 kmの範囲を0.46 m × 0.46 mの分解能で観測する。レベル1.1～1.3のデータ製品はGeoTIFFおよびSICD形式で、APIアクセスに対応した観測依頼・アーカイブ用コンソールを通じて提供される [6]。

## QPS-SARの衛星配置計画とWMOのOSCARへの登録

**iQPS**は、九州大学の名誉教授2人とロケット開発者1人によって**2005年**に設立された。九州で20年以上にわたって蓄積された小型衛星の開発経験を基盤とし、アンテナの骨組み、構造部品、金属メッシュを製造する福岡県内の企業を含め、日本国内の25社を超える企業と連携している [4][5]。

世界気象機関（WMO）のデータベース**OSCAR/Space**には、**Q-shu Pioneers of Space - Synthetic Aperture Radar（2023～2031年）**計画と、**QPS-SAR 5**から**QPS-SAR 20**までの各衛星が登録されている [1]。iQPSは、**2028年5月までに24機**を配備し、**2030年**までに太陽同期軌道と独自の傾斜軌道で衛星網をさらに拡充する計画である。これにより、地球上のほぼどこでも、指定した地点を平均**10分**間隔で観測できる**準リアルタイムデータ提供サービス**の実現を目指している [4][5][6]。

## 2026年のQPS-SAR打ち上げとQPS-SAR-20の初観測画像

**2026年11月**、iQPSはロケット・ラボの打ち上げロケット「エレクトロン（Electron）」を使用し、衛星運用に関わる複数の節目を迎えた [2][3][7]。**QPS-SAR-20**（愛称**WADATSUMI-II**）は、ロケット・ラボのミッション**「The Sea God Surveys」**で、**2026年11月3日午前1時41分（日本標準時）**に打ち上げられた。目標軌道は**高度575 kmの中傾斜軌道**で、打ち上げから約50分後にロケットから分離され、その約30分後に初通信が確立された [3][4]。**2026年11月25日**、iQPSはQPS-SAR-20が11月19日から24日までに取得した**スポットライトモードの初観測画像（ファーストライト）**7枚を公開した。観測地点は屋久島と松山（日本）、マヒア第1発射施設とマヒアビーチ（ニュージーランド）、ベネチア（イタリア）、マヨン火山（フィリピン）、シドニー（オーストラリア）で、曇天や雨天でも地表面上で**アジマス方向0.46 m**、**レンジ方向0.36～0.69 m**の分解能を達成した [2]。

QPS-SAR-20の11月3日の打ち上げと11月25日の初観測画像の公開とは別に、iQPSは2026年11月中旬に**QPS-SAR-19（YAMATSUMI-II）**の打ち上げとアンテナ展開を予定し、その実施を確認した。さらにSpace.comは**2026年11月27日**、ロケット・ラボが米国の感謝祭当日（米国東部時間11月26日）にエレクトロンのミッション**「Night Owls Never Sleep」**を実施し、別の日本の衛星を軌道に投入したと報じた [2][3][7]。

## QPS-SARの運用範囲と未確認事項

iQPSは、依頼観測によるSARデータとアーカイブ済みのSARデータを商用提供する国内の取扱機関として、スカパーJSAT、Tellus Global、デジオン（DigiOn）、日本工営、パスコ、リモート・センシング技術センターの6機関を挙げている [6]。**2026年11月29日**時点で、新たに打ち上げられた衛星の軌道上での校正がすべて完了したかどうか、各衛星の正確な商用サービス開始日、および衛星網の完成後に同じ地点を再観測する間隔の実測値は、公開された一次資料では確認されていない [1][2][4]。

## よくある質問

### QPS-SARはどのように夜間や雲に覆われた場所を撮像するのか？

QPS-SARは、9.6 GHzのXバンドで動作する能動型の合成開口レーダー（SAR）を用いる。地球に向けて電波を送り、反射波の位相から画像を生成するため、日照や雲の有無、降雨にかかわらず観測できる。 [5][6]

### iQPSはどのようにSAR衛星を100 kg級に小型化したのか？

iQPSは、展開時の直径が3.6 mの軽量パラボラアンテナを開発し、特許を取得した。打ち上げ時には直径約80 cm、高さ約15 cmに折りたたみ、軌道上ではばねの力を利用して展開する。 [5]

### QPS-SARの画像の分解能はどのくらいか？

iQPSの製品仕様では、オフナディア角30度、観測高度525 km、帯域幅600 MHzの条件で、スポットライトモードは7 km × 7 kmの範囲で0.46 m × 0.46 m、ストリップマップモードは14 km × 7 kmの範囲で1.8 m × 0.46 mの分解能を得られる。 [6]

### iQPSは2026年11月にQPS-SAR-20について何を発表したのか？

QPS-SAR-20（WADATSUMI-II）は、2026年11月3日（日本標準時）にロケット・ラボのエレクトロンで中傾斜軌道へ打ち上げられた。同年11月25日、iQPSは日本、ニュージーランド、イタリア、フィリピン、オーストラリアで撮像したスポットライトモードの初観測画像7枚を公開した。 [2][3]

## 引用できる文

- QPS-SAR衛星は9.6 GHz（Xバンド）で動作し、最大帯域幅600 MHz、ピーク放射電力2,000 W、直径3.6 mの展開式アンテナを備える。 [5][6]
- iQPSの仕様では、QPS-SARのスポットライトモードの分解能は7 km × 7 kmの範囲で0.46 m × 0.46 m、ストリップマップモードの分解能は14 km × 7 kmの範囲で1.8 m × 0.46 mである。 [6]
- iQPSは、2028年5月までにQPS-SARを24機体制とし、2030年までにさらに拡充して平均10分間隔の観測を実現することを目指している。 [4]
- QPS-SAR-20（WADATSUMI-II）は、2026年11月3日（日本標準時）にロケット・ラボのエレクトロンで打ち上げられ、同年11月25日にスポットライトモードの初観測画像7枚が公開された。 [2][3]
- 世界気象機関のOSCAR/Spaceには、iQPSのQPS-SAR衛星計画と、QPS-SAR 5からQPS-SAR 20までの各衛星が登録されている。 [1]

## 年表

- 2005: 九州大学の名誉教授2人とロケット開発者1人が、日本の福岡で株式会社QPS研究所（iQPS）を設立。 [4]
- 2023: WMOのOSCAR/Spaceに、QPS-SAR 5とQPS-SAR 6によるQPS-SAR衛星シリーズの運用開始が記録される。 [1]
- 2026-11-03: QPS-SAR-20（WADATSUMI-II）がロケット・ラボのエレクトロンによるミッション「The Sea God Surveys」で打ち上げられ、初通信が確立される。 [3]
- 2026-11-25: iQPSが、日本、ニュージーランド、イタリア、フィリピン、オーストラリアでQPS-SAR-20が撮像したスポットライトモードの初観測画像7枚を公開。 [2]
- 2026-11-26: Space.comが、その後の米国の感謝祭当日にロケット・ラボが日本の衛星を搭載したエレクトロンをミッション「Night Owls Never Sleep」で打ち上げたと報じる。 [7]

## 出典

1. WMO OSCAR | Space Agency: iQPS. World Meteorological Organization (WMO). https://space.oscar.wmo.int/spaceagencies/view/iqps (閲覧 2026-11-29; tier 1: government or public registry)
2. QPS-SAR-20 WADATSUMI-II's First Light Images. iQPS, Inc.. 公開 2026-11-25. https://i-qps.net/en/news/4193/ (閲覧 2026-11-29; tier 3: official site)
3. QPS-SAR-20 'WADATSUMI-II' was launched and made the first communication successfully. iQPS, Inc.. 公開 2026-11-03. https://i-qps.net/en/news/4146/ (閲覧 2026-11-29; tier 3: official site)
4. [UPDATE] 'The Sea God Surveys' Mission: QPS-SAR-20 Scheduled for Launch Aboard Rocket Lab's Electron. iQPS, Inc.. 公開 2026-10-13. https://i-qps.net/en/news/4118/ (閲覧 2026-11-29; tier 3: official site)
5. Project | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/project/ (閲覧 2026-11-29; tier 3: official site)
6. Product | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/product/ (閲覧 2026-11-29; tier 3: official site)
7. Rocket Lab launches Japanese satellite into orbit in record-setting Thanksgiving Day liftoff. Space.com. 公開 2026-11-27. https://www.space.com/space-exploration/launches-spacecraft/rocket-lab-sending-japanese-satellite-to-orbit-on-thanksgiving-day-launch-watch-it-live (閲覧 2026-11-29; tier 2: academic or news)

## このページを引用する

Mimirwiki. "QPS-SAR." 版 0804491e, 2026-11-29. https://mimirwiki.com/ja/wiki/qps-sar

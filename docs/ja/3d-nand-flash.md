---
title: "3D NANDフラッシュメモリ"
subtitle: "メモリセルを垂直方向に積層して記憶密度を高める不揮発性フラッシュメモリの構造"
canonical_url: https://mimirwiki.com/ja/wiki/3d-nand-flash
language: ja
page_class: concept
revision_sha256: 359aafa2501ca6d4266cf4e7775021df6e53248d699045c3c856c93583d21079
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/ja/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/ja/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/ja/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# 3D NANDフラッシュメモリ

> 3D NANDフラッシュは、メモリセルを垂直方向に積層して単位面積当たりの記憶密度を高める不揮発性メモリ技術である。商用製品にはSK hynixの321層QLCクライアント向けSSD（1 TB、2 TB）があり、ISSCC 2027の事前プログラムにはSK hynixの375層、サムスン電子の5XX層、Solidigmの240層PLCに関する研究論文が掲載されている。

3D NANDフラッシュメモリは、平面方向の微細化だけに頼らず、メモリセルを垂直方向に数十層から数百層積み重ねる不揮発性半導体メモリの構造である。サムスン電子、SK hynix、キオクシア（KIOXIA）、Solidigmなどの主要メーカーは、垂直積層にTLC（セル当たり3ビット）、QLC（同4ビット）、PLC（同5ビット）などの多ビット記録方式を組み合わせ、クライアント向けおよびAIデータセンター向けのソリッドステートドライブ（SSD）でビット密度を高めている。2026年11月30日時点の動向には、SK hynixの321層QLCクライアント向けSSDなどの商用出荷と、ISSCC 2027の事前プログラムに掲載された研究論文の両方が含まれる。

**別名:** 3D NAND, V-NAND, BiCS FLASH

## 主要な事実

- **メモリの種類:** 不揮発性の垂直積層型NANDフラッシュメモリ [6]
- **セル当たりの記録ビット数:** SLC（1ビット）、MLC（2ビット）、TLC（3ビット）、QLC（4ビット）、PLC（5ビット） [3]
- **SK hynixの321層QLC製品の供給:** 2026年4月からDellにPQC21クライアント向けSSD（1 TB、2 TB）を供給 (時点 2026-11-30) [3]
- **ISSCC 2027セッション30の論文:** SK hynixの375層、サムスン電子の5XX層、Solidigmの240層PLC (時点 2026-11-23) [1]
- **クライアント向けSSDにおけるQLCの比率予測:** IDCは2025年の22%から2027年には61%に上昇すると予測 (時点 2026-04-08) [3]

## ファクトシート

- **技術分類:** 3次元構造の不揮発性フラッシュメモリ [6]
- **初期の3Dフラッシュメモリの発表（キオクシア）:** 2007年にBiCS FLASHを発表 [6]
- **主要メーカー:** サムスン電子、SK hynix、キオクシア、Solidigm [1]
- **セル当たりのビット数:** 1（SLC）、2（MLC）、3（TLC）、4（QLC）、5（PLC） [3]
- **主な発表学会:** IEEE ISSCC 2027（セッション30、2027年2月17日） [1]
- **QLCの商用製品例:** SK hynix PQC21（321層QLC、1 TBおよび2 TB） [3]

## 3D NANDフラッシュの垂直積層、セル当たりのビット数、SSD容量

3D NANDフラッシュは、メモリセルの垂直積層と平面方向の微細化を組み合わせて記憶密度を高める。キオクシアは2007年にBiCS FLASHでこの考え方を示した。[6] フラッシュメモリの設計では、積層数は1枚のダイに何層のセルを積み重ねるかを示し、セル当たりのビット数は各セルに記録できるデータの量を示す。製品としてのソリッドステートドライブ（SSD）の容量は、複数のNANDダイをコントローラーおよびファームウェアと組み合わせたドライブ全体の記憶容量である。[1][3]

SK hynixの技術資料では、NANDセルをシングルレベルセル（SLC、1ビット）、マルチレベルセル（MLC、2ビット）、トリプルレベルセル（TLC、3ビット）、クアッドレベルセル（QLC、4ビット）、ペンタレベルセル（PLC、5ビット）に分類している。[3] セル当たりのビット数が多いほど、同じ物理的な体積により多くのデータを記録できる。SLCキャッシュなどの技術では、受け取ったデータを一時的に1ビットモードで書き込み、その後、高密度のセルに移すことで書き込み性能を向上させる。[3]

## ISSCC 2027の事前プログラムに掲載された3D NANDフラッシュの論文

2026年11月23日付のISSCC 2027事前プログラムには、2027年2月17日開催予定のセッション30「3D NAND and RRAM Memories」に、3D NANDに関する研究論文4件が掲載されている。[1] いずれも学会で公表される研究成果であり、商用量産の決定を示すものではない。[1]

- **論文30.1（SK hynix）**：375層、1 Tb、セル当たり3ビット（TLC）の3D NANDフラッシュ。I/O速度は4.8 Gbpsで、エネルギー効率は60%向上した。[1]
- **論文30.2（キオクシア）**：128 GbのSLC（セル当たり1ビット）3Dフラッシュメモリ。ページサイズは8 kB、4 kB、1 kBから選択でき、エネルギー効率は440万 IOPS/W。[1]
- **論文30.3（サムスン電子）**：ウェハー接合（WF-Bonding）を用いた5XX層、1.5 Tb、セル当たり3ビットの3D NANDフラッシュ。ビット密度は42 Gb/mm²、書き込みスループットは290 MB/s、I/O速度はピン当たり6.8 Gb/s。[1]
- **論文30.4（Solidigm）**：ハイパースケール環境でのSSD導入に向けた2.5 Tb、セル当たり5ビット（PLC）、240層の浮遊ゲート型3D NANDフラッシュ。ビット密度は31 Gb/mm²。[1]

## 3D NANDフラッシュの商用供給とAIインフラのロードマップ

メモリメーカーは、学会論文とは別に、商用製品の進捗やAIワークロードに向けたシステム全体のロードマップを公表している。[2][3][4][5] 2026年4月8日、SK hynixは、321層QLC NANDを採用したクライアント向けSSD（cSSD）「PQC21」の1 TBおよび2 TBモデルをDell Technologiesに本格供給すると発表した。同社はこの発表で、世界のcSSDに占めるQLCの割合が2025年の22%から2027年には61%に上昇するとのIDCの予測を引用した。[3]

2026年8月4日から6日にかけてカリフォルニア州サンタクララで開催されたFMS 2026（Future of Memory and Storage）で、サムスン電子は、zHBM、zNAND-O、V10 BV-NANDを含む「3D Memory Architecture」構想の概要を示した。この構想は、AIのコンテキスト長の増大、KVキャッシュの拡大、データ移動に伴うエネルギー消費のボトルネックに対応するものである。[2] SK hynixは、2026年10月28日に発表した2026年第3四半期決算で、高付加価値のサーバー向けメモリ製品を拡充する一方、Solidigmの新規株式公開（IPO）の検討を打ち切ったことも報告した。[5]

## 3D NANDフラッシュの記述範囲と未確認事項

本記事の技術仕様は、2026年11月23日付のISSCC 2027事前プログラムと、2026年11月30日に確認したサムスン電子、SK hynix、キオクシアの公式発表に基づく。[1][2][3][4][5][6] ISSCC 2027の論文が発表までに改訂されるかどうか、および375層、5XX層、240層PLCの各デバイスの量産時期、製造歩留まり、販売価格は確認されていない。[1]

## よくある質問

### 3D NANDフラッシュにおける積層数、セル当たりのビット数、SSD容量はどう違うか？

積層数は、1個のチップ内に垂直方向に積み重ねられたメモリセルの層数を指す。セル当たりのビット数は、TLCの3ビットやQLCの4ビットのように、各セルが記録できるデータ量を示す。SSD容量は、複数のNANDダイとコントローラーを組み合わせたドライブ全体の記憶容量である。 [1][3]

### ISSCC 2027の事前プログラムには、どの3D NAND論文が掲載されているか？

セッション30には、SK hynixの375層・1 TbのTLC、キオクシアの128 GbのSLC、サムスン電子のウェハー接合を用いた5XX層・1.5 TbのTLC、Solidigmの240層・2.5 TbのPLCに関する論文が掲載されている。 [1]

### ISSCC 2027の3D NAND論文は量産発表に当たるか？

ISSCC 2027の事前プログラムに掲載されているのは、2027年2月に学会で発表予定の研究成果である。SK hynixが2026年4月に321層QLCのクライアント向けSSD「PQC21」を出荷したといった商用供給の発表とは別である。 [1][3]

### QLC 3D NAND SSDにおけるSLCキャッシュとは何か？

SLCキャッシュは、多ビットNANDフラッシュを搭載するドライブの一部を一時的にセル当たり1ビット（SLCモード）で動作させる仕組みである。受け取ったデータを高速に書き込み、その後、より高密度なQLC領域へ移す。 [3]

## 引用できる文

- キオクシアは2007年に、セルの垂直積層と平面方向の微細化を用いた3Dフラッシュメモリ「BiCS FLASH」を発表した。 [6]
- NANDフラッシュのセルは、セル当たりの記録ビット数に応じて、SLC（1ビット）、MLC（2ビット）、TLC（3ビット）、QLC（4ビット）、PLC（5ビット）に分類される。 [3]
- SK hynixは2026年4月に、321層QLC NANDを採用したクライアント向けSSD「PQC21」の1 TBおよび2 TBモデルをDell Technologiesに供給し始めた。 [3]
- サムスン電子は2026年8月のFMS 2026で、zHBM、zNAND-O、V10 BV-NANDを含む「3D Memory Architecture」のロードマップを発表した。 [2]
- ISSCC 2027の事前プログラムでは、セッション30にSK hynix（375層TLC）、サムスン電子（ウェハー接合を用いた5XX層TLC）、キオクシア（128 Gb SLC）、Solidigm（240層PLC）の論文が掲載されている。 [1]

## 年表

- 2007: キオクシアが、セルを垂直に積層した3Dフラッシュメモリ「BiCS FLASH」を発表。 [6]
- 2026-04-08: SK hynixが、321層QLCのクライアント向けSSD「PQC21」の1 TBおよび2 TBモデルをDell Technologiesに供給すると発表。 [3]
- 2026-08-04: サムスン電子がFMS 2026で、zNAND-OとV10 BV-NANDを含む「3D Memory Architecture」構想を発表。 [2]
- 2026-11-23: ISSCC 2027の事前プログラムが公開され、SK hynixの375層、サムスン電子の5XX層、Solidigmの240層PLCに関する3D NAND論文が掲載される。 [1]

## 出典

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. 公開 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (閲覧 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. 公開 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (閲覧 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (閲覧 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (閲覧 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (閲覧 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (閲覧 2026-11-30; tier 3: official site)

## このページを引用する

Mimirwiki. "3D NANDフラッシュメモリ." 版 359aafa2, 2026-11-30. https://mimirwiki.com/ja/wiki/3d-nand-flash

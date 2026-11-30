---
title: "Inkling 2 Mini"
subtitle: "ノートPCやワークステーションでのローカル推論向けに設計された、Thinking Machines Labの重み公開型ループ式Mixture-of-Experts視覚言語モデル"
canonical_url: https://mimirwiki.com/ja/wiki/inkling-2-mini
language: ja
page_class: entity
revision_sha256: 8495db338cf5d4d42032493813dc529576d27321f567b2e5cecf462495854a08
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ja/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/ja/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/ja/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/ja/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  zh: https://mimirwiki.com/zh/wiki/inkling-2-mini
  es: https://mimirwiki.com/es/wiki/inkling-2-mini
  de: https://mimirwiki.com/de/wiki/inkling-2-mini
  fr: https://mimirwiki.com/fr/wiki/inkling-2-mini
  pt: https://mimirwiki.com/pt/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  it: https://mimirwiki.com/it/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Inkling 2 Mini（`thinkingmachines/Inkling-2-Mini`）は、2026年11月20日にApache 2.0で公開されたループ式MoE視覚言語モデルである。総パラメータ数は264億、重複を除いたアクティブパラメータは34億、実質的な重みの活性化は54億回で、コンテキスト長は100万トークン。NVFP4とMXFP8で直接学習され、メモリ使用量は約20 GB。DeepSWE v1.1で48.2%、AAv5で20.1を記録した。コミュニティによる実行例には、Mia's AI LabのDGX Spark向けTensorFold v3と、10.10 GBの2.5 bpw EXL3量子化版がある。

Inkling 2 Miniは、OpenAIの元最高技術責任者ミラ・ムラティが率いるAI研究企業Thinking Machines Labが、2026年11月20日に公開した重み公開型の視覚言語モデルである。総パラメータ数264億の24層ループ式混合エキスパート（MoE）Transformerを採用し、トークンごとに中央の12層を3回実行する。これにより、重複を除いた34億のアクティブパラメータで、実質48層分の処理と54億回の重みの活性化を行う。Apache 2.0ライセンスで提供され、NVFP4とMXFP8の混合精度で約20 GBのメモリを使用し、ローカルで動作する。

**別名:** Inkling 2 Mini, Thinking Machines Lab, ループ式Transformer, 混合エキスパート（Mixture-of-Experts）, 重み公開型AI, ローカルLLM

## 主要な事実

- **公開日とライセンス:** 2026年11月20日、Apache 2.0（利用規定を併記） [1]
- **アーキテクチャ:** 24層のループ式MoE（48回の層処理、128個のSwiGLUエキスパートから8個を選択） [2]
- **パラメータ数:** 総数264億、重複を除いたアクティブパラメータ34億、トークンあたり実質54億回の重みの活性化 [1]
- **学習時の数値精度と容量:** 最初の20層はNVFP4、最後の4層はMXFP8。チェックポイントは約20 GB（4ビットGGUFは17.5 GB） [3]
- **主なベンチマーク結果:** DeepSWE v1.1で48.2%、SWE-bench Verifiedで79.2%、SWE-bench Pro v2 Hardで77.9%、AAv5で20.1 [1]

## ファクトシート

- **開発元:** Thinking Machines Lab [1]
- **公開日:** 2026年11月20日 [1]
- **モデルID:** thinkingmachines/Inkling-2-Mini [2]
- **併せて公開された研究用モデル:** thinkingmachines/TML-d24-varloop-research（ループ実行回数を1～5回で変更可能） [2]
- **アーキテクチャ:** ループ式の疎な混合エキスパートTransformer（物理24層、論理48層） [2]
- **パラメータ数:** 総数264億、重複を除いたアクティブパラメータ34億、トークンあたり実質54億回の重みの活性化 [1]
- **コンテキストウィンドウ:** 100万トークン [5]
- **入出力の種類:** 入力はテキストと画像、出力はテキスト [5]
- **数値精度:** 学習時からNVFP4（第0～19層）とMXFP8（第20～23層）を使用 [1]
- **必要メモリ:** 学習時の精度のチェックポイントは約20 GB（RAMまたはVRAMは32 GBを推奨、4ビットGGUFでは17～18 GB） [5]
- **公式API料金:** Tinkerで100万トークンあたり入力0.15米ドル、出力0.50米ドル、キャッシュヒット0.015米ドル [4]
- **ライセンス:** Apache 2.0（モデル利用規定を併記） [5]

## 概要とループ式混合エキスパートのアーキテクチャ

OpenAIの元最高技術責任者ミラ・ムラティが創業し、同氏が率いるサンフランシスコのAI研究企業Thinking Machines Labは、2026年11月20日にInkling 2 Miniを公開した。ノートPCやデスクトップワークステーションでのローカル実行と、自律型コーディングエージェントでの利用を想定した、重み公開型の視覚言語モデルである。[1][3] Inkling 2 Miniは、Thinking Machinesの主系列で性能を予測するために用いる段階的なモデル規模の系列から派生したモデルで、より大規模なInkling 2 Smallの下位に位置する。Apache 2.0ライセンスで提供され、モデル利用規定が併記されている。コンテキストウィンドウは100万トークンで、テキストと画像の入力に対応する。[1][2][5]

Inkling 2 Miniでは、長い思考連鎖（chain-of-thought、CoT）をテキストに出力する方法やパラメータ数の増加だけに頼らず、ループ式混合エキスパート（Mixture-of-Experts、MoE）Transformerを採用している。[1][2][3] テキストデコーダーは24の物理層を保持し、隠れ次元は2,304（Inkling 2 Smallの4,608の半分）、各エキスパートの中間層の幅は1,152である。層を処理するたびに、トークンごとに128個のSwiGLUエキスパートから8個を選択する（Inkling 2 Smallでは384個から8個）。[2] 24の物理層は6層ずつ4ブロックに分かれ、トークンごとに論理上48層分の処理を行う。[1][2]

- **前段ブロック（第0～5層）**：トークンごとに1回実行し、埋め込みを内部表現に射影する。[1][2]
- **ループ中核ブロック（第6～17層）**：中央の2ブロック（各6層）を、保存された同じ重みを共有しながらトークンごとに連続で3回実行する（`6 + 3 * 12 + 6 = 48`回の層処理）。[1][2] 社内のスケーリング研究では、28件の評価のうち27件で、中央の12層をループさせる方式が最後の12層をループさせる方式を上回った。学習の2,000ステップ目では、損失の改善幅を計算量に換算すると1.51～1.91倍に相当した。また、512Kトークンのエージェント動作ログで同じ損失に達するために、ループなしのベースラインは推論計算量を140%多く必要とした。[1][3]
- **最終ブロック（第18～23層）**：トークンごとに1回実行し、ループ処理を経た内部表現をデコードする。[1][2]

各6層ブロックは、1,024トークンの局所ウィンドウを使うスライディングウィンドウアテンション層5つと、全範囲アテンション層1つで構成される。全範囲アテンション層は、キーと値に対する動的な短い畳み込み、24個のクエリヘッド、8個のキー・バリューヘッド、学習された相対位置ロジットとアテンションシンク、出力ゲートを備える。[2] 第6～17層の3回の処理ではすべて同じ重みを再利用するが、計48回の層処理にはそれぞれ独立したKVキャッシュと短い畳み込みの状態がある。[2] 反復間の情報伝達には、Kimi Teamが2026年に示した定式化に基づくアテンション残差を用いる。ループ中核の各回は前段ブロックの出力を受け取り、2回目と3回目では、学習されたクエリを使って直前の回の2つの残差ブロック（「反復間メッセージ」）も参照する。ランク64の4つのゲート制御器が、前回のメッセージをクエリ、キー、値、MoEの各入力に混合する。[1][2]

Inkling 2 Miniは計264億の物理パラメータを持つ。1回の処理では重複を除いて34億のパラメータが活性化し、テキストトークンあたりでは重複を除いた31億の重みが使われる。3回のループ処理全体では、トークンあたり実質54億回の重みの活性化が行われる。[1][4][5]

## エキスパートの枝刈り、蒸留による性能回復、NVFP4での直接学習

最先端水準の推論を行えるアーキテクチャを一般向けノートPCのメモリに収まる約20 GBに圧縮するため、Thinking Machinesは主系列の学習工程に、学習途中でのエキスパートの枝刈りと低ビット精度での直接学習を組み込んだ。[1][3]

1. **エキスパートの3分の2を枝刈りし、蒸留で性能を回復**：各層に384個のエキスパートを持つ、より幅の広い主系列のチェックポイントから、エキスパートの3分の2を取り除き、各層128個に削減した。[1][2][3] 枝刈り後は、より大規模な社内のInklingモデルから1兆トークン分を蒸留してネットワークの性能を回復させ、続いて教師ありファインチューニング（SFT）と2.2兆トークンの強化学習（RL）を行った。[3] 2. **NVFP4とMXFP8での直接学習**：エージェント型コーディングの精度を低下させる場合がある学習後量子化を避け、最初の20の物理層を4ビットのNVFP4、最後の4層を8ビットのMXFP8で直接学習し、同じ精度で提供した。[1][3] 配布される重みの数値形式が学習時と同じため、公式の混合精度チェックポイントは約20 GBのメモリを必要とし、学習後量子化による性能低下は生じない。[3][5] 3. **推論量の数値指定**：チャットテンプレートは、推論量を指定する`reasoning_effort`パラメータを受け付ける。指定には段階名か`0.0`～`0.99`の連続値（浮動小数点数）を使用でき、システムメッセージとしてプロンプトに挿入される。段階は`none`（`0.0`）、`minimal`（`0.1`）、`low`（`0.2`）、`medium`（`0.7`）、`high`（`0.9`、既定値）、`xhigh`（`0.99`）、`max`（`0.99`）。[2] 最小設定でも内部での推論は完全には無効にならない。[5]

## ベンチマーク性能とエネルギー効率

1,000億パラメータ未満の重み公開型モデルを比較する標準化ベンチマーク48件で、Inkling 2 Miniは32件で首位となった。比較対象には、Alibabaの密なモデルQwen3.8-27B、Google DeepMindのGemma 4 31B、MetaのMuse Glimmer、NVIDIAの1,245億パラメータモデルNemotron 3.5 Super VLが含まれた。[1][2] Artificial Analysis Intelligence Index v5.0（AAv5）では20.1を記録し、密なモデルのQwen3.8-27Bと同点だった。アクティブパラメータ数は約5分の1、総計算量（アクティブパラメータ数とトークン数の積）は約2.8分の1、タスクあたりの実測時間は約4分の1（9.0分対38.2分）、タスクあたりの費用は約6分の1（0.59米ドル対3.53米ドル）だった。費用はThinking Machinesの公式Tinker API料金（100万トークンあたり入力0.15米ドル、出力0.50米ドル、キャッシュヒット0.015米ドル）に基づく。[1][3][4]

| ベンチマーク | 評価分野 | Inkling 2 Mini（実質54億 / 総数264億） | Qwen3.8-27B（密、270億） | Gemma 4 31B（密、307億） | Muse Glimmer（密、300億） | Nemotron 3.5 Super VL（120億 / 1,245億） |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | 総合的な知的能力 | 20.1（同率1位） | 20.1（同率1位） | 4.4 | 6.3 | 13.6 |
| Vals Index v2.2 | 業務・コーディングの総合評価 | 46.5% | - | - | - | 29.8% |
| DeepSWE v1.1 | エージェント型ソフトウェア開発 | 48.2% | 42.2% | 0.3% | 4.4% | 24.7% |
| SWE-bench Pro v2 (Hard) | 高難度のソフトウェア開発（51タスク） | 77.9% | 73.8% | 14.2% | 44.3% | 44.1% |
| SWE-bench Verified | Bashのみを使うソフトウェア開発 | 79.2% | 77.8% | 46.1% | 76.0% | 71.1% |
| FrontierCode v2.0 | オープンソースのプルリクエストのマージ | 15.1% | 14.9% | 0.0% | 1.5% | 6.1% |
| Terminal Bench v4.0 | エージェントによるターミナル上のタスク実行 | 5.6%（同率1位） | 5.6%（同率1位） | 0.0% | 0.5% | 0.0% |
| BrowseComp | エージェントによるウェブ閲覧（コンテキスト圧縮あり） | 79.0% | 61.6% | 37.0% | 63.9% | 78.9% |
| DeepSearchQA | 詳細な検索に基づく質問応答 | 85.3% | 79.7% | 61.7% | 74.6% | 77.7% |
| MCP Atlas Public | Model Context Protocolによるツール利用 | 82.7% | 77.3% | 54.2% | 75.5% | 67.7% |
| OmniDocBench v1.6 | 文書の視覚的理解 | 92.8% | 91.5% | 82.5% | 90.4% | 77.9% |
| LongBench v2 | 長いコンテキストでの推論 | 66.9% | 52.3% | 52.9% | 33.1% | 62.1% |
| AA-Omniscience v1.1 | パラメータ内の知識の事実性・ハルシネーションの回避 | -8.6 (63.4%) | -6.4 (71.4%) | -48.5 (14.5%) | -32.2 (16.4%) | -2.9 (69.5%) |

スタンフォード大学のHazy Research LabとScaling Intelligence Labの研究者は、NVIDIA DGX Spark（128 GB）上で、Intelligence per Wattの手法を用いてエネルギー効率を測定した。Inkling 2 MiniはMXFP8精度かつ低い推論量設定で1ジュールあたり0.703の知能スコアを記録し、Qwen3.6-35B-A3B（NVFP4で0.430）、Gemma-4-26B-A4B（NVFP4で0.159）、Qwen3.5-27B（INT4で0.036）を上回った。[1][3]

ループ処理によってトークンごとの逐次推論の計算量は増えるが、保存されるパラメータの総数は増えない。このため、パラメータに蓄えた事実の想起能力は総数264億の重みの容量に制約される。AA-Omniscience v1.1のスコアは-8.6で、ハルシネーションがなかった割合は63.4%だった。検索ツールを無効にした条件では、より密なモデルを下回った。[1][3] 複数ターンの会話で制約に従う評価でも、MultiChallengeで50.0%、ComplexConstraints v1.1で33.4%とQwen3.8-27Bを下回った。長時間のデバッグでは、同じ推論を繰り返す場合がある。[1][5]

## 思考連鎖の監視可能性と可変ループの研究

ループ式TransformerをめぐるAI安全性の主要な論点の一つは、潜在空間で内部処理を反復し、推論の過程をテキストに出力せずに推論できることで、思考連鎖（CoT）の監視可能性が低下するかどうかである。[1][3] Thinking Machinesは、体系的な監視の研究を可能にするため、可変ループの研究用チェックポイント`thinkingmachines/TML-d24-varloop-research`を併せて公開した。このモデルは中央の12層を1～5回実行できるように学習されており、推論時に`text_config={"loop_num_passes": N}`で回数を指定できる。同社は、メカニスティック解釈可能性の研究でNational Deep Inference Fabric（NDIF）およびGoodfireと提携した。[1][2][3]

Thinking Machinesが可変ループモデルで実施した監視可能性の実験では、次の結果が得られた。[1][3]

- **思考連鎖を出力しない場合の潜在推論で扱える時間の延長**：目に見える思考連鎖トークンを出力できないようにすると、モデルが実質的に対応できるタスクの時間は、ループ1回の16秒から3回の37秒へと2倍以上に伸びた。逐次推論タスクの正答率は、学習時に経験した最大深度の2倍にあたる10回まで向上し続けた。[1][3]
- **思考連鎖の短縮と読み取りやすさ**：ループ回数が増えると、出力される思考連鎖のテキストは50%以上短くなった。人間と自動監視システムによる評価では、残った思考連鎖の記録は引き続き読み取ることができ、実際の推論を忠実に反映していた。[1][3]
- **妨害行為と不適切な挙動の評価**：LinuxArenaの制御ベンチマークでは、ループでの反復回数を増やしても、エージェントがひそかに妨害を行う割合に上昇傾向は見られなかった。[1][3] 社内の安全性評価では、一般的な不適切行動（9.8%）、隠れた不適切行動（8.3%）、破壊的な操作（10.2%）の割合が、Gemma 4 31B、Muse Glimmer、Qwen3.8-27B、Nemotron 3.5 Super VLを下回った。FORTRESSの敵対的評価では89.5%、StrongREJECTでは97.8%を記録した。[1]

## ローカル実行、ハードウェア要件、対応ランタイム

Inkling 2 Miniは公開初日からクラウドとローカルの両方で推論に対応した。対応環境には、Thinking MachinesのTinker、Hugging Faceの`transformers`（`AutoModelForMultimodalLM`）、`llama.cpp`とLlama App、LM Studio、Unsloth Desktop、Apple Silicon向けのMLX、Ollama、EXO、データセンターGPU向けのSGLangが含まれる。投機的デコード用のドラフトモデルDSparkも併せて提供された。[1][2][3][5][6] Thinking Machinesは、Apple M5 Proを搭載したMacBook Pro（ユニファイドメモリ48 GB）で、機内モードのまま完全にオフラインでモデルを動かすデモを行った。モデルは、プレイ可能な3Dフライトシミュレーターを数分で作成すると同時に、町のシミュレーション「Thinkyville」で常駐する20体の自律型AI住民を動かした。[1][3]

| 量子化方式・形式 | おおよそのファイルサイズ | 最小RAM・VRAM | 備考と対応ランタイム |
| --- | --- | --- | --- |
| 公式の混合精度版（NVFP4 + MXFP8） | 約20.0 GB | 32 GBを推奨 | 学習時の精度。ユニファイドメモリ32 GB以上のApple Silicon搭載Mac、またはVRAM 32 GB以上のGPUに適する |
| 8ビットGGUF（`UD-Q8_K_XL` / `Q8_0`） | 約24.0 GB | 24 GB | 精度の損失がなく、完全精度版に相当。llama.cppとUnslothに対応 |
| 4ビットGGUF（`UD-Q4_K_XL` / `IQ4_NL`） | 17.5～17.6 GB | 17～18 GB | ローカル実行に推奨されるGGUF量子化版。約18 GBのシステムメモリが必要 |
| 3ビット / 2ビット / 1ビットの動的GGUF | 9.0～15.0 GB | 9～15 GB | メモリ16 GBの一般向けノートPCに対応するUnsloth Dynamic 3.0 GGUF |
| 画像入力用プロジェクター（`mmproj-F16.gguf`） | +639 MB | +0.7 GB | GGUFで画像や文書の入力を扱う際に必要な追加のプロジェクター |

`llama.cpp`またはUnslothでGGUFをローカル実行する場合、推奨サンプリング設定は`temperature = 1.0`、`top_p = 1.0`、`top_k = 0`、`min_p = 0.0`である。`ggml-org/Inkling-2-Mini-GGUF`や`unsloth/Inkling-2-Mini-GGUF`など、ループ式の層構成とエキスパートごとのNVFP4スケールに対応したビルドを使用する。[2][6]

## コミュニティによるInkling 2 Miniの実行例：DGX Spark向けTensorFold v3と10.10 GBのEXL3版

**Inkling 2 Mini**の公式公開後、独立した配布元が、ローカル推論を最適化した実行手順や圧縮した派生チェックポイントを公開した。これらの事例は、公式の重み、ディスク上のファイルサイズ、実行時のメモリ使用量、ハードウェアごとの処理速度の違いを示している。[7][8][9][11]

- **TensorFold Zig Engineを用いたNVIDIA DGX Spark（Mia's AI Lab、実行手順v3、2026年11月29日）**：単体のNVIDIA DGX Spark（GB10、ユニファイドメモリ128 GB）を対象とする。49件のパッチを適用したTensorFoldのZig/CUDAエンジン、FP8のKVキャッシュ、CUDAによるネイティブの画像処理、Inco AIの投機的デコード用ドラフトモデル`Inkling-2-Mini-DFlash2`を使い、262,144トークンのストリーム8本を同時に処理する。[7][8][10] 公開元の`sparkDash`による文章生成テスト（temperature 0.7、思考モード有効、top_k 20）では、ローカルの派生チェックポイント`Inkling-2-Mini-Derisked`を使用し、1ストリームで**72.5 tok/s**、8ストリームの合計で**229.9 tok/s**（1ストリームあたり30.5 tok/s）、32Kトークンのプロンプトのプリフィルで**5,624.8 tok/s**を記録した。同じ設定で標準の公式チェックポイントを使った場合は、1ストリームで約**69 tok/s**だったと報告している。[7][8]
- **10.10 GBのEXL3派生量子化版（`grant-ai/Inkling-2-Mini-EXL3`、2026年11月29日更新）**：264億パラメータのMoEモデルのエキスパートを1重みあたり`2.49 bpw`のEXL3形式に圧縮し、Block-FP8形式の密な層と画像処理部の重み、NVFP4形式のDFlash2ドラフトモデルと合わせて、**10.10 GB（9.41 GiB）**のパッケージにまとめている。[9][11] 公開元がApple Siliconの**M5 Ultra（64コア）**で実施したベンチマーク（思考モード有効）では、単一ストリームのデコード速度はコード生成で**259.8 tok/s**、文章生成で**156.5 tok/s**、両者をまとめた集計で**182.7 tok/s**だった。8ストリームをまとめた集計では**556.3 tok/s**を記録した。[9]

圧縮チェックポイントのファイルサイズと実行時のピークメモリ使用量は異なる。後者にはKVキャッシュと活性化値も含まれ、その容量はコンテキスト長と同時実行数に応じて変化する。[7][11] **2026年11月30日**時点で、これらの派生ビルドについては、同一のプロンプトとハードウェアで条件をそろえた第三者による再現、実行時のピークメモリ使用量の実測、幅広い下流タスクでの品質比較はいずれも確認されていない。[8][9]

## よくある質問

### Inkling 2 Miniのループ式Transformerはどのように動作するか？

Inkling 2 Miniは、24の物理層を6層ずつ4ブロックに分けて処理する。最初のブロック（第0～5層）を1回、中央の2ブロック（第6～17層）を保存された同じ重みで3回、最後のブロック（第18～23層）を1回実行する。ゲートで制御されたアテンション残差メッセージが、ある反復で得た中間情報を次の反復に渡す。これにより、保持する層は24層で、総パラメータ数264億、重複を除いたアクティブパラメータ34億ながら、トークンあたり48層分の処理と実質54億回の重みの活性化を行う。 [2]

### Inkling 2 Miniをローカルで実行するには、どのようなハードウェアが必要か？

4ビットNVFP4と8ビットMXFP8で直接学習した公式の混合精度チェックポイントは約20 GBである。Thinking Machines Labは、Apple Silicon搭載Macでは32 GB以上のユニファイドメモリ、GPUでは32 GB以上のVRAMを推奨している。LM Studio、llama.cpp、Unsloth Desktopで4ビットGGUF量子化版（UD-Q4_K_XLやIQ4_NLなど、約17.5～17.6 GB）を使えば、RAMが16～18 GBのシステムで実行できる。精度の損失がない8ビットGGUF版には24 GBが必要となる。 [5]

### Inkling 2 MiniとQwen3.8-27Bの性能にはどのような違いがあるか？

Artificial Analysis Intelligence Index v5.0では、Inkling 2 MiniはAlibabaの密なモデルQwen3.8-27Bと同じ20.1を記録した。エージェント型コーディングや検索のベンチマークでは、DeepSWE v1.1（48.2%対42.2%）、SWE-bench Verified（79.2%対77.8%）、BrowseComp（79.0%対61.6%）でQwen3.8-27Bを上回った。トークンあたりの実質的なアクティブパラメータ数が54億で、密なQwenモデルの270億より少ないため、計算量は約2.8分の1、Intelligence Indexのタスク完了までの時間は約4分の1（9.0分対38.2分）、タスクあたりの費用は約6分の1（0.59米ドル対3.53米ドル）だった。一方、ツールを使わずにパラメータ内の知識から事実を想起する評価（AA-Omniscience）や、複数の制約があるチャット指示への対応では、Qwen3.8-27Bのスコアが高かった。 [4]

### Inkling 2 Miniと同時に公開されたTML-d24-varloop-researchとは何か？

TML-d24-varloop-researchは、Inkling 2 Miniと同じ24層のMoEアーキテクチャを採用した、重み公開型の研究用チェックポイントである。中央の12層の実行回数を`loop_num_passes`設定で変更できるように学習されており、学習時は1～5回、試験では最大10回まで実行された。Thinking Machines Labは、潜在空間での反復処理が思考連鎖の長さ、監視可能性、推論の深さにどう影響するかを、安全性や解釈可能性の研究者が測定できるように公開した。 [2]

### DGX Spark向けTensorFold v3の実行手順と10.10 GBのEXL3版は、Inkling 2 Miniの公式チェックポイントとどう異なるか？

公式チェックポイントはNVFP4とMXFP8を使用する約20 GBの配布版である。Mia's AI Labの実行手順v3では、TensorFoldのZigエンジンとDFlash2ドラフトモデルを使い、128 GBのNVIDIA DGX Spark 1台でInkling 2 Miniを動かす。文章生成テストでは1ストリームで72.5 tok/s、8ストリームの合計で229.9 tok/sを記録した。grant-aiのEXL3版は、モデルと同梱のドラフトモデルをディスク上で10.10 GBに圧縮している。このファイルサイズは、実行時のピークメモリ使用量とは異なる。 [7][8][9][11]

## 引用できる文

- Thinking Machines Labは2026年11月20日、総パラメータ数264億、コンテキストウィンドウ100万トークンのループ式混合エキスパート視覚言語モデルInkling 2 MiniをApache 2.0ライセンスで公開した。 [1][2][5]
- Inkling 2 Miniは24の物理デコーダー層を持つ。第0～5層を1回、第6～17層を共有された重みと反復間のアテンション残差メッセージを使って3回、第18～23層を1回実行する。トークンあたり論理上48層分の処理を行い、重複を除いた34億のアクティブパラメータで実質54億回の重みの活性化を行う。 [1][2][5]
- モデルの圧縮では、各層のエキスパートの3分の2を枝刈りして384個から128個に減らし、より大規模なInklingモデルから性能回復のために1兆トークン分を蒸留した後、2.2兆トークンの強化学習を行った。また、最初の20層をNVFP4、最後の4層をMXFP8で直接学習し、メモリ使用量を約20 GBに抑えた。 [1][2][3]
- 標準化された評価では、Inkling 2 Miniが1,000億パラメータ未満の重み公開型モデルの中で、DeepSWE v1.1（48.2%）、SWE-bench Pro v2 Hard（77.9%）、SWE-bench Verified（79.2%）、BrowseComp（79.0%）、DeepSearchQA（85.3%）、OmniDocBench v1.6（92.8%）で首位となった。Artificial Analysis Intelligence Index v5.0では、Qwen3.8-27Bと同点の20.1を記録した。 [1][3][4]
- スタンフォード大学がNVIDIA DGX Sparkで行ったIntelligence per Watt評価では、Inkling 2 Miniが1ジュールあたり0.703の知能スコアを記録し、Qwen3.6-35B-A3B（0.430）、Gemma-4-26B-A4B（0.159）、Qwen3.5-27B（0.036）を上回った。 [1][3]
- 併せて公開された可変ループのチェックポイント（TML-d24-varloop-research）を用いた実験では、ループを1回から3回に増やすと、思考連鎖を出力せずに対応できる推論時間が16秒から37秒に伸びた。出力される思考連鎖の読み取りやすさは保たれ、エージェントによる妨害行為の増加は見られなかった。 [1][2][3]
- 2026年11月29日に報告されたコミュニティの実行例には、Mia's AI LabのDGX Spark向けTensorFold実行手順v3と、grant-aiがM5 Ultraで試験した10.10 GBの2.5 bpw EXL3版がある。TensorFoldではDeriskedチェックポイントを使った文章生成で1ストリームが72.5 tok/s、8ストリームの合計が229.9 tok/sとなり、公式チェックポイントでは約69 tok/sだった。 [7][8][9]

## 年表

- 2018: Dehghaniらが「Universal Transformers」を発表し、重みを共有して繰り返し処理するTransformer層の基礎概念を示す。Thinking Machines Labはこの研究を引用している。 [1]
- 2026-11-20: Thinking Machines LabがInkling 2 Miniと研究用チェックポイントTML-d24-varloop-researchをApache 2.0ライセンスで公開する。公開初日からTransformers、llama.cpp、MLX、SGLang、LM Studio、Unslothが対応する。 [1]
- 2026-11-21: 独立したベンチマーク分析で、Inkling 2 MiniがArtificial Analysis Intelligence Index v5.0で20.1を記録し、パレートフロンティア上に位置することが確認される。 [3]
- 2026-11-29: Mia's AI LabがDGX Spark向けTensorFoldの実行手順v3を公開し、grant-aiがInkling 2 Miniの10.10 GBの2.5 bpw EXL3派生ビルドを更新する。 [8][9]

## 出典

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. 公開 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (閲覧 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. 公開 2026-11-20. https://huggingface.co/blog/inkling2mini (閲覧 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). 公開 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (閲覧 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. 公開 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (閲覧 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (閲覧 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (閲覧 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (閲覧 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). 公開 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (閲覧 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). 公開 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (閲覧 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (閲覧 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (閲覧 2026-11-30; tier 2: academic or news)

## このページを引用する

Mimirwiki. "Inkling 2 Mini." 版 8495db33, 2026-11-30. https://mimirwiki.com/ja/wiki/inkling-2-mini

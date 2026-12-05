---
title: "言語サーバープロトコル（Language Server Protocol、LSP）"
subtitle: "コードエディターと言語サーバー間の通信を標準化するオープンなJSON-RPCプロトコル"
canonical_url: https://mimirwiki.com/ja/wiki/language-server-protocol
language: ja
page_class: concept
revision_sha256: 40f059e8325b39c9b71828a4f30062621b33bbfb1c274b1d2b1dd2771dc0b326
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ja/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/ja/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/ja/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/ja/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# 言語サーバープロトコル（Language Server Protocol、LSP）

> 言語サーバープロトコル（LSP）は、プログラミング言語向けの支援ツールを個々のコードエディターやIDEから切り離すため、Microsoft、Red Hat、Codenvyが2016年に策定したJSON-RPC 2.0ベースの標準プロトコルである。エディター（クライアント）と言語解析を担う独立したプロセス（言語サーバー）を分離し、初期化時に対応機能をすり合わせることで、clangdなどの言語サーバーを複数のエディターで利用できる。公開されている最新の仕様はバージョン3.18（2026年6月4日）である。

言語サーバープロトコル（LSP）は、コードエディターや統合開発環境（IDE）が、独立した言語サーバーとの通信を通じて、コードの自動補完、定義への移動、参照箇所の検索などの言語支援機能を利用するためのオープンな通信規格である。

**別名:** LSP, 言語サーバープロトコル

## 主要な事実

- **初回発表:** 2016年6月27日（Microsoft、Red Hat、Codenvy） [6]
- **メッセージ形式:** JSON-RPC 2.0 [5]
- **最新仕様:** バージョン3.18（2026年6月4日） [1]
- **前の主要仕様:** バージョン3.17.0（2022年5月10日） [2]
- **対応機能の確認:** 初期化時にクライアントとサーバーの間で対応機能をすり合わせる [3]
- **言語サーバーの例:** clangd（LLVMのC/C++言語サーバー） [7]

## ファクトシート

- **分類:** 開発ツール用プロトコル [1]
- **策定元:** Microsoft、Red Hat、Codenvy [6]
- **基本通信方式:** JSON-RPC 2.0のリクエスト、レスポンス、通知 [5]
- **最新バージョン:** 3.18.0（2026年6月4日） [3]
- **主な操作:** コード補完、ホバー表示、定義への移動、参照箇所の検索 [4]
- **公式サイト:** microsoft.github.io/language-server-protocol [1]

## 目的とクライアント・サーバーの分離

言語サーバープロトコル（LSP）が登場する以前は、自動補完、診断、定義への移動、シンボルの参照箇所の検索などの高度な言語支援機能を追加するには、M種類のエディターとN種類のプログラミング言語の組み合わせごとに専用のプラグインを開発する必要があった。[4][6] Microsoft、Red Hat、Codenvyが2016年6月27日に発表したLSPにより、M×N通りの組み合わせへの対応は、M個のクライアントとN個のサーバーの実装に集約された。[6]

LSPでは、エディターや統合開発環境（IDE）が軽量なクライアントとして動作し、構文解析、型検査、意味解析は独立した言語サーバープロセスが担う。言語サーバーは任意のプログラミング言語で実装できる。[1][4]

## JSON-RPC 2.0によるメッセージ交換と対応機能のすり合わせ

LSPでは、JSON-RPC 2.0仕様に従って構造化されたリクエスト、レスポンス、一方向の通知を、標準入出力やソケットなどのストリームを通じてやり取りする。[3][5]

エディターや言語サーバーによって実装されている機能が異なるため、LSPでは、初期化（`initialize`）のハンドシェイクで双方の対応機能をすり合わせる。クライアントは対応するユーザーインターフェースおよびプロトコルの機能を宣言し、サーバーはコード補完、整形、セマンティックトークンなど、提供する言語支援機能を明示して応答する。[3][4]

## 仕様の変遷（3.17から3.18へ）

LSPの公式仕様は、MicrosoftがGitHub Pagesで公開し、管理している。[1] バージョン3.17.0は2022年5月10日付で仕様の変更履歴に掲載され、その後数年間、エディターや言語サーバーの実装で基準となる仕様として用いられた。[2]

2026年12月4日現在、LSPの公式サイトはバージョン3.18を最新仕様として掲載しており、変更履歴では3.18.0の公開日を2026年6月4日としている。[1][3] 同サイトは、コード解析結果を事前に計算して利用するための関連仕様、Language Server Index Format（LSIF、言語サーバーインデックス形式）についても触れている。[1]

## 実装例と互換性

Visual Studio Codeのドキュメントでは、軽量なエディター拡張機能（クライアント）と独立した言語サーバープロセスを明確に分離する構成が示されている。[4] 広く利用されている例にLLVMのclangdがあり、LSPに対応する任意のエディターで、CおよびC++のコード補完、コンパイラーによる診断、相互参照を利用できる。[7]

LSPの各機能への対応は任意であり、仕様のバージョンによっても機能は変わる。実際に使える機能の範囲は、個々のエディタークライアントと言語サーバーのリリースノートで確認する必要があり、LSPに準拠しているかどうかだけでは判断できない。[3][4]

## よくある質問

### 一つの言語サーバーを複数のエディターで利用できるのはなぜか。

LSPは、エディタークライアントと独立した言語サーバーとの間のJSON-RPC 2.0による通信を標準化している。LSPクライアントを実装したエディターは、言語ごとの専用プラグインを用意せずに、任意のLSP対応言語サーバーと通信できる。 [1][4][5]

### エディターと言語サーバーは、互いにどの機能に対応しているかをどのように確認するのか。

初期化時のハンドシェイクで、クライアントとサーバーは、それぞれが実装しているLSP機能を明示したオブジェクトを交換する。 [3]

### LSP仕様の最新バージョンは何か。

2026年12月4日現在、MicrosoftのLSP公式サイトではバージョン3.18が最新仕様であり、3.18.0の公開日は2026年6月4日と記載されている。 [1][3]

### 広く使われているLSP対応言語サーバーにはどのような例があるか。

LLVMのclangdは代表的なオープンソースの言語サーバーであり、LSP対応エディターにCおよびC++のコード解析に基づく支援機能を提供する。 [7]

## 引用できる文

- LSPは、JSON-RPC 2.0のメッセージを用いてコードエディター（クライアント）と言語解析プロセス（サーバー）の間の通信を規定し、一つのサーバーを複数のエディターで利用できるようにする。 [1][4][5]
- Microsoft、Red Hat、Codenvyは2016年6月27日、共通の言語サーバープロトコルに関する共同の取り組みを公表した。 [6]
- LSPのクライアントとサーバーは、初期化時に対応機能の宣言を交換し、互いにどの言語支援機能に対応しているかを把握する。 [3][4]
- LSPの公式サイトでは、3.17.0（2022年5月10日）に続く最新仕様として、バージョン3.18（3.18.0は2026年6月4日付）が掲載されている。 [1][2][3]

## 年表

- 2016-06-27: Microsoft、Red Hat、Codenvyが、複数のエディターで言語支援ツールを利用できるようにする言語サーバープロトコルを発表。 [6]
- 2022-05-10: LSP仕様3.17.0の公開が公式の変更履歴に記録される。 [2]
- 2026-06-04: LSP仕様3.18.0の公開が記録され、最新の公式バージョンとなる。 [1][3]

## 出典

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). 公開 2026-06-04. https://microsoft.github.io/language-server-protocol/ (閲覧 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. 公開 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (閲覧 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. 公開 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (閲覧 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. 公開 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (閲覧 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. 公開 2013-01-04. https://www.jsonrpc.org/specification (閲覧 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. 公開 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (閲覧 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. 公開 2026-01-01. https://clangd.llvm.org/ (閲覧 2026-12-04; tier 2: academic or news)

## このページを引用する

Mimirwiki. "言語サーバープロトコル（Language Server Protocol、LSP）." 版 40f059e8, 2026-12-04. https://mimirwiki.com/ja/wiki/language-server-protocol

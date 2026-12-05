---
title: "语言服务器协议（LSP）"
subtitle: "规范代码编辑器与语言服务器之间通信的开放 JSON-RPC 协议"
canonical_url: https://mimirwiki.com/zh/wiki/language-server-protocol
language: zh
page_class: concept
revision_sha256: 17d3250f785f150a62c901b28f3f4e5d1accb06adbce4c397642246c7b391bbb
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/zh/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/zh/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/zh/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# 语言服务器协议（LSP）

> 语言服务器协议（LSP）是微软、红帽和 Codenvy 于 2016 年共同创建的标准协议，基于 JSON-RPC 2.0，旨在将编程语言工具与特定的代码编辑器或 IDE 解耦。编辑器作为客户端，与独立运行的语言服务器在初始化时协商各自支持的功能，使 clangd 等语言服务器可供多个编辑器使用。最新发布的规范为 3.18 版（2026 年 6 月 4 日）。

语言服务器协议（LSP）是一项开放的通信标准，规定代码编辑器和集成开发环境（IDE）如何与独立的语言服务器通信，以提供自动补全、跳转到定义和查找引用等代码智能功能。

**别名:** LSP, Language Server Protocol

## 关键事实

- **首次公布:** 2016 年 6 月 27 日（微软、红帽、Codenvy） [6]
- **消息格式:** JSON-RPC 2.0 [5]
- **最新规范:** 3.18 版（2026 年 6 月 4 日） [1]
- **上一主要规范版本:** 3.17.0 版（2022 年 5 月 10 日） [2]
- **功能发现:** 客户端与服务器在初始化时协商各自支持的功能 [3]
- **服务器示例:** clangd（LLVM 的 C/C++ 语言服务器） [7]

## 事实摘要

- **类别:** 开发工具协议 [1]
- **发起方:** 微软、红帽、Codenvy [6]
- **基础通信机制:** JSON-RPC 2.0 请求、响应和通知 [5]
- **最新版本:** 3.18.0（2026-06-04） [3]
- **核心操作:** 代码补全、悬停提示、跳转到定义、查找引用 [4]
- **官方网站:** microsoft.github.io/language-server-protocol [1]

## 协议目的与客户端和服务器解耦

在语言服务器协议（LSP）出现之前，要在 M 个编辑器中为 N 种编程语言提供自动补全、诊断、跳转到定义和查找符号引用等丰富的语言功能，就需要为每种编辑器与编程语言的组合开发专用插件。[4][6] 微软、红帽和 Codenvy 于 2016 年 6 月 27 日公布了 LSP，将原先所需的 M×N 种集成简化为 M 个客户端和 N 个服务器。[6]

使用 LSP 时，编辑器或集成开发环境（IDE）充当轻量级客户端，语法解析、类型检查和语义分析则由独立的语言服务器进程执行。语言服务器可以用任意编程语言编写。[1][4]

## JSON-RPC 2.0 消息与能力协商

LSP 通过标准输入输出流或套接字等通道交换符合 JSON-RPC 2.0 规范的结构化消息，包括请求、响应和单向通知。[3][5]

各编辑器和语言服务器实现的功能有所不同，因此 LSP 在初始化握手时进行能力协商。客户端声明自己支持的用户界面和协议功能，服务器则在响应中列出自己提供的具体语言功能，例如代码补全、代码格式化或语义标记。[3][4]

## 规范演进（从 3.17 到 3.18）

LSP 的官方规范由微软在 GitHub Pages 上公开维护。[1] 规范的变更日志记载，3.17.0 版于 2022 年 5 月 10 日发布。此后数年，该版本一直是现代编辑器和语言服务器实现的基础参考。[2]

截至 2026 年 12 月 4 日，LSP 官网将 3.18 版列为最新规范，其变更日志记载 3.18.0 版的发布日期为 2026 年 6 月 4 日。[1][3] 官网还介绍了相关工作，包括用于预先计算代码智能信息的语言服务器索引格式（Language Server Index Format，LSIF）。[1]

## 实际应用与兼容性说明

Visual Studio Code 的文档描述了一种架构，将轻量级编辑器扩展（客户端）与独立的语言服务器进程分开。[4] LLVM 的 clangd 是一个广泛使用的例子，它可以为任何支持 LSP 的编辑器提供 C 和 C++ 代码补全、编译诊断及交叉引用功能。[7]

LSP 的各项功能可选择实现，并随规范版本演进。判断某项功能是否可用，需要查阅所用编辑器客户端和语言服务器的具体版本说明，仅凭是否符合协议无法确定。[3][4]

## 常见问题

### 为什么同一个语言服务器可以供多个编辑器使用？

LSP 统一了编辑器客户端与独立语言服务器之间基于 JSON-RPC 2.0 的通信方式。因此，任何实现 LSP 客户端的编辑器都可以与任何 LSP 语言服务器通信，无需为每种编程语言安装专用的编辑器插件。 [1][4][5]

### 编辑器和语言服务器如何知道对方支持哪些功能？

在初始化握手期间，客户端和服务器交换能力对象，分别声明各自实现的具体 LSP 功能。 [3]

### LSP 规范的最新版本是什么？

截至 2026 年 12 月 4 日，微软的 LSP 官网将 3.18 版列为最新规范，其中 3.18.0 版的发布日期为 2026 年 6 月 4 日。 [1][3]

### 有哪些广泛使用的 LSP 语言服务器？

LLVM 的 clangd 是一个广泛使用的开源语言服务器，可为兼容 LSP 的编辑器提供 C 和 C++ 代码智能功能。 [7]

## 可引用的句子

- LSP 将代码编辑器（客户端）与语言分析进程（服务器）分离，双方通过 JSON-RPC 2.0 消息通信，使同一个服务器可以服务于多个编辑器。 [1][4][5]
- 微软、红帽和 Codenvy 于 2016 年 6 月 27 日公开宣布合作制定通用的语言服务器协议。 [6]
- 初始化时，LSP 客户端和服务器交换能力声明，以了解对方支持哪些语言功能。 [3][4]
- LSP 官网将 3.18 版列为最新规范。3.18.0 版发布于 2026 年 6 月 4 日，上一版本 3.17.0 发布于 2022 年 5 月 10 日。 [1][2][3]

## 时间线

- 2016-06-27: 微软、红帽和 Codenvy 公布语言服务器协议，使编程语言工具可在多个编辑器中使用。 [6]
- 2022-05-10: 官方变更日志记载 LSP 3.17.0 版规范发布。 [2]
- 2026-06-04: LSP 3.18.0 版规范发布，被列为最新官方版本。 [1][3]

## 来源

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). 发布于 2026-06-04. https://microsoft.github.io/language-server-protocol/ (访问于 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. 发布于 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (访问于 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. 发布于 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (访问于 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. 发布于 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (访问于 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. 发布于 2013-01-04. https://www.jsonrpc.org/specification (访问于 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. 发布于 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (访问于 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. 发布于 2026-01-01. https://clangd.llvm.org/ (访问于 2026-12-04; tier 2: academic or news)

## 引用本页

Mimirwiki. "语言服务器协议（LSP）." 版本 17d3250f, 2026-12-04. https://mimirwiki.com/zh/wiki/language-server-protocol

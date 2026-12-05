---
title: "Protocolo de servidores de lenguaje (LSP)"
subtitle: "Protocolo abierto basado en JSON-RPC que estandariza la comunicación entre editores de código y servidores de lenguaje"
canonical_url: https://mimirwiki.com/es/wiki/language-server-protocol
language: es
page_class: concept
revision_sha256: 22b6ef4a16b882261844b63fe94dd01b59bd2f8484782ed417311782d022f16f
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/es/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/es/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/es/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# Protocolo de servidores de lenguaje (LSP)

> El protocolo de servidores de lenguaje (LSP) es un estándar basado en JSON-RPC 2.0 que Microsoft, Red Hat y Codenvy crearon en 2016 para independizar las herramientas de los lenguajes de programación de cada editor de código o IDE. El editor actúa como cliente de un proceso de análisis independiente y negocia con él las capacidades durante la inicialización, lo que permite reutilizar un mismo servidor, como clangd, en varios editores. La versión 3.18 (4 de junio de 2026) es la especificación publicada más reciente.

El protocolo de servidores de lenguaje (LSP) es un estándar abierto de comunicación que define cómo los editores de código y los entornos de desarrollo integrados (IDE) interactúan con servidores de lenguaje independientes para ofrecer funciones como el autocompletado, el salto a la definición y la búsqueda de referencias.

**También conocido como:** LSP, Language Server Protocol

## Datos clave

- **Anuncio inicial:** 27 de junio de 2016 (Microsoft, Red Hat y Codenvy) [6]
- **Formato de los mensajes:** JSON-RPC 2.0 [5]
- **Especificación más reciente:** Versión 3.18 (4 de junio de 2026) [1]
- **Versión principal anterior de la especificación:** Versión 3.17.0 (10 de mayo de 2022) [2]
- **Detección de funciones disponibles:** Negociación de capacidades entre cliente y servidor durante la inicialización [3]
- **Ejemplo de servidor:** clangd (servidor de lenguaje de LLVM para C y C++) [7]

## Datos básicos

- **Categoría:** Protocolo para herramientas de desarrollo [1]
- **Creadores:** Microsoft, Red Hat y Codenvy [6]
- **Transporte base:** Solicitudes, respuestas y notificaciones de JSON-RPC 2.0 [5]
- **Versión más reciente:** 3.18.0 (2026-06-04) [3]
- **Operaciones principales:** Autocompletado, información al pasar el cursor, salto a la definición y búsqueda de referencias [4]
- **Sitio oficial:** microsoft.github.io/language-server-protocol [1]

## Objetivo y separación entre cliente y servidor

Antes del protocolo de servidores de lenguaje (LSP), incorporar funciones avanzadas como el autocompletado, los diagnósticos, el salto a la definición y la búsqueda de referencias a símbolos exigía crear un complemento específico para cada combinación de M editores y N lenguajes de programación.[4][6] Microsoft, Red Hat y Codenvy anunciaron LSP el 27 de junio de 2016. El protocolo redujo esa matriz de integración de M por N a M clientes más N servidores.[6]

En LSP, el editor o entorno de desarrollo integrado (IDE) actúa como cliente ligero. El análisis sintáctico, la comprobación de tipos y el análisis semántico se ejecutan en un proceso independiente, el servidor de lenguaje, que puede escribirse en cualquier lenguaje de programación.[1][4]

## Mensajería JSON-RPC 2.0 y negociación de capacidades

LSP permite intercambiar mensajes estructurados con el formato definido por la especificación JSON-RPC 2.0. Entre ellos se incluyen solicitudes, respuestas y notificaciones unidireccionales, que se transmiten por canales como la entrada y la salida estándar o los sockets.[3][5]

Como los editores y los servidores de lenguaje pueden implementar distintos conjuntos de funciones, LSP negocia las capacidades durante el intercambio de inicialización (`initialize`). El cliente declara qué funciones de la interfaz de usuario y del protocolo admite, y el servidor responde con las capacidades específicas que ofrece, como el autocompletado, el formateo de código o los tokens semánticos.[3][4]

## Evolución de la especificación (de la versión 3.17 a la 3.18)

Microsoft mantiene la especificación oficial de LSP en GitHub Pages, donde se puede consultar públicamente.[1] La versión 3.17.0 se publicó en el registro de cambios de la especificación el 10 de mayo de 2022 y sirvió durante varios años como referencia de base para los editores y servidores modernos.[2]

Al 4 de diciembre de 2026, el portal oficial de LSP indica que la versión 3.18 es la especificación más reciente. Su registro de cambios fecha la versión 3.18.0 el 4 de junio de 2026.[1][3] El sitio también menciona el trabajo relacionado con el formato de índices para servidores de lenguaje (Language Server Index Format, LSIF), que permite utilizar datos de análisis de código calculados de antemano.[1]

## Implementaciones y compatibilidad

La documentación de Visual Studio Code describe una separación clara entre una extensión ligera del editor, que actúa como cliente, y un proceso independiente que ejecuta el servidor de lenguaje.[4] Un ejemplo de uso extendido es clangd, de LLVM, que ofrece autocompletado, diagnósticos de compilación y referencias cruzadas para código C y C++ en cualquier editor compatible con LSP.[7]

Como las capacidades de LSP son opcionales y evolucionan entre versiones, para determinar qué funciones admite una combinación concreta hay que consultar las notas de versión del cliente del editor y del servidor de lenguaje. La conformidad con el protocolo por sí sola no determina qué funciones están disponibles.[3][4]

## Preguntas frecuentes

### ¿Por qué se puede reutilizar un mismo servidor de lenguaje en varios editores?

LSP estandariza, mediante JSON-RPC 2.0, la comunicación entre un editor que actúa como cliente y un servidor de lenguaje independiente. Así, cualquier editor que implemente un cliente LSP puede comunicarse con cualquier servidor de lenguaje compatible sin necesitar complementos específicos para cada lenguaje. [1][4][5]

### ¿Cómo saben el editor y el servidor de lenguaje qué funciones están disponibles?

Durante el intercambio de inicialización, el cliente y el servidor intercambian objetos de capacidades en los que cada parte declara exactamente qué funciones de LSP implementa. [3]

### ¿Cuál es la versión más reciente de la especificación de LSP?

Al 4 de diciembre de 2026, el sitio oficial de LSP de Microsoft indica que la versión 3.18 es la especificación más reciente y fecha la versión 3.18.0 el 4 de junio de 2026. [1][3]

### ¿Cuál es un ejemplo de servidor de lenguaje LSP de uso extendido?

clangd, de LLVM, es un servidor de lenguaje de código abierto ampliamente utilizado que ofrece funciones de análisis de código C y C++ a los editores compatibles con LSP. [7]

## Frases citables

- LSP separa los editores de código (clientes) de los procesos de análisis del lenguaje (servidores), que se comunican mediante mensajes JSON-RPC 2.0. Esto permite que un mismo servidor atienda a varios editores. [1][4][5]
- Microsoft, Red Hat y Codenvy anunciaron públicamente el 27 de junio de 2016 su colaboración para desarrollar un protocolo común de servidores de lenguaje. [6]
- Durante la inicialización, los clientes y servidores LSP intercambian declaraciones de capacidades para que ambas partes sepan qué funciones del lenguaje están disponibles. [3][4]
- El sitio oficial de LSP indica que la versión 3.18 es la especificación más reciente. La versión 3.18.0, fechada el 4 de junio de 2026, sucede a la 3.17.0, del 10 de mayo de 2022. [1][2][3]

## Cronología

- 2016-06-27: Microsoft, Red Hat y Codenvy anuncian el protocolo de servidores de lenguaje para que las herramientas de los lenguajes de programación puedan utilizarse en distintos editores. [6]
- 2022-05-10: El registro de cambios oficial recoge la publicación de la especificación LSP 3.17.0. [2]
- 2026-06-04: La especificación LSP 3.18.0 se registra como la versión oficial más reciente. [1][3]

## Fuentes

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). publicado 2026-06-04. https://microsoft.github.io/language-server-protocol/ (consultado 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. publicado 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (consultado 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. publicado 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (consultado 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. publicado 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (consultado 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. publicado 2013-01-04. https://www.jsonrpc.org/specification (consultado 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. publicado 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (consultado 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. publicado 2026-01-01. https://clangd.llvm.org/ (consultado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Protocolo de servidores de lenguaje (LSP)." Versión 22b6ef4a, 2026-12-04. https://mimirwiki.com/es/wiki/language-server-protocol

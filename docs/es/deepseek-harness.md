---
title: "DeepSeek Harness"
subtitle: "Entorno de ejecución de código abierto para agentes de IA, basado en complementos y desarrollado por DeepSeek AI, con conectores experimentales de mensajería"
canonical_url: https://mimirwiki.com/es/wiki/deepseek-harness
language: es
page_class: entity
revision_sha256: ce4f525a6359f5e8801d973c5ea1d1323ae6c63245ad59f2c58125318681b2a5
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/es/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/es/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/es/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) es el entorno de ejecución de código abierto para agentes de DeepSeek AI, basado en complementos de Cordis y disponible en versión preliminar para desarrolladores. La versión dsh-v0.2.3-alpha.3, del 28 de noviembre de 2026, incorporó paquetes experimentales de mensajería instantánea (@deepseek-ai/dsh-im y @deepseek-ai/dsh-im-bundle para Feishu/Lark y QQ), gestión de conectores MCP y complementos de voz.

DeepSeek Harness (`dsh`) es un entorno y marco de ejecución de código abierto para agentes de IA, desarrollado por DeepSeek AI con una arquitectura en la que todo es un complemento, basada en Cordis. Se distribuye en versión preliminar para desarrolladores a través de npm (`npx @deepseek-ai/dsh web`) y GitHub, y separa el modelo de lenguaje subyacente del alojamiento de sesiones de agentes, los conectores de herramientas y las interfaces de usuario. Su versión preliminar `dsh-v0.2.3-alpha.3`, publicada el 28 de noviembre de 2026 (UTC), añadió complementos experimentales de mensajería instantánea (IM), entrada por voz y síntesis de voz, vista previa nativa de Office y una pestaña de conectores para servidores del Protocolo de Contexto de Modelos (Model Context Protocol, MCP).

**También conocido como:** dsh, @deepseek-ai/dsh

## Datos clave

- **Desarrollador:** DeepSeek AI [1]
- **Arquitectura:** Entorno de ejecución basado en Cordis en el que todo es un complemento [1]
- **Última versión preliminar:** dsh-v0.2.3-alpha.3 (publicada el 28 de noviembre de 2026, UTC) (al 2026-11-30) [2]
- **Fase de desarrollo:** Versión preliminar para desarrolladores (se prevén cambios que rompan la compatibilidad) (al 2026-11-30) [1]
- **Interfaz web local predeterminada:** http://127.0.0.1:3080 mediante npx @deepseek-ai/dsh web (al 2026-11-30) [1]

## Datos básicos

- **Nombre del proyecto:** DeepSeek Harness (dsh) [1]
- **Desarrollador:** DeepSeek AI [1]
- **Marco de complementos:** Cordis [1]
- **Requisito de ejecución:** Node.js (npm / pnpm) [1]
- **Etiqueta de la versión preliminar:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Paquetes experimentales de mensajería instantánea:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Adaptadores de mensajería instantánea documentados:** Feishu/Lark (configuración activa), QQ (incluido y desactivado de forma predeterminada) [4]

## Arquitectura de DeepSeek Harness y separación de los modelos

DeepSeek Harness (`dsh`) es un entorno de código abierto para ejecutar agentes, creado por DeepSeek AI con un diseño basado en Cordis en el que todo es un complemento.[1][6] En un sistema de IA, DeepSeek Harness cumple una función de ejecución independiente del modelo fundacional: aloja sesiones de agentes, administra los árboles de archivos de los espacios de trabajo y los árboles de trabajo de Git, conecta herramientas externas y servidores del Protocolo de Contexto de Modelos (MCP), y presenta las interfaces de sesión, como su interfaz web local o sus vistas de escritorio.[1][2]

El repositorio identifica explícitamente a DeepSeek Harness como una versión preliminar para desarrolladores que evoluciona con rapidez e introduce cambios que rompen la compatibilidad.[1] Con Node.js, se puede iniciar la interfaz web local en `http://127.0.0.1:3080` mediante `npx @deepseek-ai/dsh web` (con `--no-open` para evitar que se abra automáticamente el navegador), o compilar el proyecto a partir del código fuente y ejecutarlo con `pnpm install`, `pnpm run build` y `pnpm dsh web`.[1]

## Funciones de DeepSeek Harness v0.2.3-alpha.3

Publicada el 28 de noviembre de 2026 (UTC), la versión preliminar `dsh-v0.2.3-alpha.3` (commit `841f76d`) introdujo varios complementos y cambios en los flujos de trabajo.[2][5] Entre las principales novedades documentadas en las notas de la versión figuran la entrada por voz mediante el servicio en la nube de DeepSeek para convertir voz en texto, un complemento experimental que utiliza la síntesis de voz de DeepSeek para leer las respuestas completas del asistente, un complemento experimental de vista previa nativa de Office en el escritorio y un complemento experimental de mensajería instantánea (IM) para iniciar tareas de agentes y recibir respuestas en chats grupales y directos.[2]

La misma versión añadió una pestaña de conectores en la página de gestión de complementos para instalar conectores oficiales y configurar o probar servidores MCP personalizados. También amplió las opciones de entrada de los subagentes para permitir el cambio de modelo y adjuntar imágenes, habilitó la preparación y confirmación de cambios en árboles de trabajo vinculados de Git e incorporó la revisión unificada de solicitudes de incorporación de cambios (pull requests) de GitHub y solicitudes de fusión (merge requests) de GitLab.[2]

## Paquetes y adaptadores experimentales de mensajería instantánea de DeepSeek Harness

En la versión con la etiqueta `dsh-v0.2.3-alpha.3`, DeepSeek Harness divide su sistema experimental de mensajería en dos paquetes documentados: `@deepseek-ai/dsh-im` y `@deepseek-ai/dsh-im-bundle`.[3][4] `@deepseek-ai/dsh-im` es un componente de alojamiento de mensajería instantánea independiente de la plataforma que admite chats según reglas, almacena los mensajes admitidos con números de secuencia por chat, encamina los mensajes mediante la cadena de procesamiento `im/message` hacia las sesiones de agentes alojadas, gestiona la entrega persistente de mensajes a la bandeja de entrada y los acuses de publicación de mensajes salientes, y pone a disposición las herramientas `im_*`.[3]

`@deepseek-ai/dsh-im-bundle` reúne este componente con el núcleo de mensajería instantánea Satori, los adaptadores de Feishu/Lark y QQ y comandos de chat que empiezan con una barra para conectar los chats admitidos a una sesión de agente compartida y persistente.[4] Su documentación indica que el paquete se distribuye por separado y debe instalarse explícitamente, requiere una aplicación de Feishu y almacenamiento local persistente, configura las listas de remitentes autorizados y los permisos de escritura mediante un parche de perfil e incluye el adaptador de QQ desactivado de forma predeterminada.[4]

## Alcance de DeepSeek Harness y detalles sin confirmar

Las funciones de DeepSeek Harness descritas en este artículo se basan en el repositorio público de GitHub, las notas de la versión `dsh-v0.2.3-alpha.3`, los archivos README de los paquetes experimentales y la página oficial de DeepSeek sobre el entorno de ejecución, verificada el 30 de noviembre de 2026.[1][2][3][4][5][6] Siguen sin confirmarse los plazos de estabilización para la disponibilidad general, el mantenimiento a largo plazo de los adaptadores de canales más allá del alcance experimental documentado y los resultados de evaluaciones independientes de fiabilidad durante periodos prolongados en producción.[1][4]

## Preguntas frecuentes

### ¿En qué se diferencian el modelo de IA, DeepSeek Harness y los complementos experimentales de mensajería instantánea?

El modelo de IA genera razonamientos y texto. DeepSeek Harness es el entorno de ejecución basado en Cordis que gestiona las sesiones de agentes, los espacios de trabajo y las herramientas MCP. Los paquetes experimentales de mensajería instantánea (@deepseek-ai/dsh-im y @deepseek-ai/dsh-im-bundle) conectan los canales de chat admitidos con esas sesiones alojadas. [1][2][3][4]

### ¿Cómo se ejecuta DeepSeek Harness de forma local?

Con Node.js instalado, se puede ejecutar npx @deepseek-ai/dsh web para iniciar la interfaz web local en http://127.0.0.1:3080, o clonar el repositorio de GitHub y ejecutar pnpm install, pnpm run build y pnpm dsh web. [1]

### ¿Qué plataformas de mensajería se documentan en @deepseek-ai/dsh-im-bundle?

En la versión con la etiqueta dsh-v0.2.3-alpha.3, @deepseek-ai/dsh-im-bundle incluye el núcleo de mensajería instantánea Satori con adaptadores de Feishu/Lark y QQ. Feishu requiere una aplicación de Feishu y almacenamiento local persistente. El adaptador de QQ viene incluido y está desactivado de forma predeterminada. [4]

### ¿Se considera que DeepSeek Harness es estable para su uso en producción?

No. El repositorio indica que DeepSeek Harness está en versión preliminar para desarrolladores y evoluciona con rapidez, con cambios que rompen la compatibilidad. El paquete de mensajería instantánea está marcado como experimental y su instalación es opcional. [1][4]

## Frases citables

- DeepSeek Harness (dsh) es un entorno de ejecución de código abierto para agentes de IA, desarrollado por DeepSeek AI sobre una arquitectura de complementos basada en Cordis. [1]
- Al ejecutar npx @deepseek-ai/dsh web, la interfaz web de DeepSeek Harness se inicia de forma predeterminada en http://127.0.0.1:3080. [1]
- La versión preliminar dsh-v0.2.3-alpha.3 (28 de noviembre de 2026, UTC) añadió mensajería instantánea experimental, entrada por voz, síntesis de voz, vista previa de Office en el escritorio y una pestaña de conectores para servidores MCP. [2]
- @deepseek-ai/dsh-im funciona como un componente de alojamiento de mensajería instantánea independiente de la plataforma. Gestiona la admisión de chats según reglas, el almacenamiento con números de secuencia por chat, los acuses persistentes y las sesiones de agentes alojadas. [3]
- @deepseek-ai/dsh-im-bundle es un paquete experimental de instalación opcional que combina el núcleo de mensajería instantánea Satori con adaptadores de Feishu/Lark y QQ. El de QQ está desactivado de forma predeterminada. [4]

## Cronología

- 2026-11-28: DeepSeek AI publica la versión preliminar dsh-v0.2.3-alpha.3, que añade complementos experimentales de mensajería instantánea, una pestaña de conectores MCP, funciones de voz y vista previa de Office. [2][5]

## Fuentes

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (consultado 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). publicado 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (consultado 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (consultado 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (consultado 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (consultado 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (consultado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek Harness." Versión ce4f525a, 2026-11-30. https://mimirwiki.com/es/wiki/deepseek-harness

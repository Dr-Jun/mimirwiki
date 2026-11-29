---
title: "Google Antigravity CLI"
subtitle: "Interfaz de línea de comandos de Google (`agy`) para delegar desde la terminal tareas de desarrollo de software a agentes de programación mediante Skills y MCP"
canonical_url: https://mimirwiki.com/es/wiki/google-antigravity-cli
language: es
page_class: entity
revision_sha256: bb4a37bb9a0e65b04c4014edea4182e410fc14ce4f092437e83ab3d271f2ebd9
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/es/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/es/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/es/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLI forma parte del ecosistema de desarrollo de Google Antigravity, junto con las integraciones con Google Cloud. Admite tareas de programación desde la terminal, Skills personalizadas y flujos de trabajo con agentes guiados por especificaciones. El 26 de noviembre de 2026, un usuario informó en la incidencia #1890 de GitHub que, al invocar agentes personalizados con `agy acp --agent`, el consumo de cuota de Gemini en la versión 1.5.17 era unas cuatro veces el de la versión 1.5.16. Un responsable del mantenimiento explicó que estos agentes descuentan cuota a una tasa mayor. No se ha publicado un multiplicador fijo que se aplique a todas las cuentas y modelos.

Google Antigravity CLI (`agy`) es la interfaz de línea de comandos de la plataforma de agentes de programación Antigravity de Google. Permite ejecutar flujos de trabajo estructurados de desarrollo de software y utilizar Skills reutilizables e integraciones del Protocolo de Contexto de Modelo (Model Context Protocol, MCP) directamente desde una terminal.

**También conocido como:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Datos clave

- **Desarrollador y ecosistema:** Google (plataforma Google Antigravity y codelabs de Google Cloud) (al 2026-11-29) [7]
- **Ejecutable de la CLI y repositorio:** `agy` (`github.com/google-antigravity/antigravity-cli`) (al 2026-11-29) [1]
- **Principales funciones de los flujos de trabajo:** Agentes de programación en la terminal, Skills reutilizables, desarrollo guiado por especificaciones y herramientas del Protocolo de Contexto de Modelo (MCP) (al 2026-11-29) [5]
- **Debate sobre las cuotas en noviembre de 2026:** Incidencia #1890 de GitHub (abierta el 26 de noviembre de 2026), que compara el consumo de cuota de los agentes personalizados en las versiones 1.5.17 y 1.5.16 (al 2026-11-29) [1]

## Datos básicos

- **Nombre del producto:** Google Antigravity CLI (`agy`) [1]
- **Desarrollador:** Google [7]
- **Categoría:** Interfaz de línea de comandos para agentes de programación con IA [2]
- **Opciones de ampliación:** Skills de Antigravity, Protocolo de Contexto de Modelo (MCP) y agentes personalizados [4]
- **Portal oficial:** antigravity.google [7]

## Descripción general y función en la plataforma Google Antigravity

**Google Antigravity CLI** (`agy`) es la interfaz de terminal de **Google Antigravity** (`antigravity.google`), una plataforma de desarrollo con agentes de IA. Permite a los ingenieros delegar tareas de programación, depuración y flujos de trabajo de proyectos a agentes de IA sin salir de la línea de comandos [2][3][7].

Google publica una serie de tutoriales oficiales en **Google Codelabs** sobre el uso inicial de la CLI (*Accelerating Development with Antigravity CLI* y *Hands-on with Antigravity CLI*) y los primeros pasos con Antigravity en Google Cloud (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, integración con MCP y desarrollo guiado por especificaciones

Los tutoriales de Google Codelabs destacan tres patrones de arquitectura para organizar el trabajo con Antigravity CLI [4][5]: - **Skills de Antigravity**: paquetes de instrucciones reutilizables que redactan los equipos para que los agentes apliquen los mismos procedimientos, convenciones y pasos de verificación en distintos repositorios [4]. - **Protocolo de Contexto de Modelo (Model Context Protocol, MCP)**: conexiones estructuradas que permiten a los agentes de terminal interactuar con herramientas de desarrollo y fuentes de contexto externas [5]. - **Desarrollo guiado por especificaciones (Spec-Driven Development)**: flujos de trabajo de varios pasos en la terminal que combinan especificaciones, Skills y herramientas MCP para guiar de forma predecible la ejecución de los agentes [5].

## Debate de noviembre de 2026 sobre el consumo de cuota de los agentes personalizados (incidencia #1890)

El **26 de noviembre de 2026**, un desarrollador abrió la **incidencia #1890 de GitHub** en `google-antigravity/antigravity-cli` con el título original «[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16» [1].

En el hilo del repositorio oficial, un responsable del mantenimiento del proyecto explicó que los agentes personalizados invocados con `--agent` están configurados para descontar cuota a una tasa mayor que la de los agentes predeterminados [1]. La cifra de **unas cuatro veces** corresponde a lo que observó un usuario al comparar las versiones `1.5.17` y `1.5.16` en sus propias condiciones de prueba. No se ha publicado oficialmente un multiplicador universal para todas las cuentas y modelos [1].

## Límites de lo confirmado y detalles pendientes de la política de cuotas

Al 29 de noviembre de 2026, la respuesta del responsable del mantenimiento en la incidencia #1890 de GitHub confirma que a los agentes personalizados se les aplica una tasa de descuento de cuota mayor. La documentación oficial pública no especifica un multiplicador fijo común a todas las cuentas y modelos, los límites exactos de la política para cada nivel ni un calendario previsto para revisar el cálculo del consumo de cuota de los agentes personalizados [1].

## Preguntas frecuentes

### ¿Qué es Google Antigravity CLI?

Google Antigravity CLI (comando `agy`) es la interfaz de línea de comandos de Google para delegar tareas de desarrollo de software a los agentes de programación de Antigravity desde una terminal. Admite Skills reutilizables, herramientas MCP y flujos de trabajo con Google Cloud. [2][4][5][6][7]

### ¿Cómo se descuenta la cuota de los agentes predeterminados y de los personalizados en Antigravity CLI?

En la incidencia #1890 de GitHub, abierta el 26 de noviembre de 2026, un responsable del mantenimiento del repositorio explicó que los agentes personalizados descuentan cuota a una tasa mayor que los predeterminados. La explicación siguió al informe de un usuario que observó que el consumo de cuota de Gemini en la versión 1.5.17 era unas cuatro veces el de la versión 1.5.16. [1]

### ¿Es la cifra de «cuatro veces la cuota» un multiplicador fijo oficial para todos los usuarios de Antigravity CLI?

No. La cifra procede del informe de error de un usuario que comparó las versiones 1.5.17 y 1.5.16 en sus propias condiciones de prueba. No se ha publicado oficialmente un multiplicador fijo que se aplique a todas las cuentas y modelos. [1]

### ¿Qué tutoriales oficiales hay para aprender a usar Antigravity CLI?

Google Codelabs publica tutoriales oficiales sobre los fundamentos de Antigravity CLI, su uso práctico en la terminal, la creación de Skills de Antigravity, los flujos de trabajo guiados por especificaciones con Skills y MCP, y los primeros pasos con Google Cloud. [2][3][4][5][6]

## Frases citables

- Google Antigravity CLI (`agy`) es la herramienta de Google para trabajar con agentes de programación desde la terminal. Está documentada en tutoriales oficiales de Google Codelabs y en antigravity.google. [2][3][6][7]
- Antigravity CLI permite crear Skills reutilizables y ejecutar flujos de trabajo con agentes guiados por especificaciones e integrados con herramientas del Protocolo de Contexto de Modelo (MCP). [4][5]
- El 26 de noviembre de 2026, la incidencia #1890 de GitHub en google-antigravity/antigravity-cli informó de que el consumo de cuota de Gemini por token con `agy acp --agent <custom-agent>` en la versión 1.5.17 era unas cuatro veces el de la versión 1.5.16. [1]
- En la incidencia #1890, un responsable del mantenimiento indicó que los agentes personalizados están configurados para descontar cuota a una tasa mayor. Sigue sin confirmarse un multiplicador fijo que se aplique a todas las cuentas y modelos. [1]

## Cronología

- 2026-11-26: Se abre la incidencia #1890 de GitHub en google-antigravity/antigravity-cli para informar de un mayor consumo de cuota de Gemini con agentes personalizados (`agy acp --agent`) en la versión 1.5.17 respecto de la versión 1.5.16. [1]

## Fuentes

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). publicado 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (consultado 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (consultado 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (consultado 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (consultado 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (consultado 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (consultado 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (consultado 2026-11-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Google Antigravity CLI." Versión bb4a37bb, 2026-11-29. https://mimirwiki.com/es/wiki/google-antigravity-cli

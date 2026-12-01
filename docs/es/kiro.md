---
title: "Kiro"
subtitle: "Suite de desarrollo de software con IA agéntica de Amazon Web Services que abarca IDE, VS Code, CLI, Web, móvil y Shared Kiro Crew"
canonical_url: https://mimirwiki.com/es/wiki/kiro
language: es
page_class: entity
revision_sha256: ddbebed74c7d5ca3af624976b086240e0f990aa7259c86740d9d6981b1d1b037
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/kiro.md
  txt: https://mimirwiki.com/es/wiki/kiro.txt
  json: https://mimirwiki.com/es/wiki/kiro.json
  jsonld: https://mimirwiki.com/es/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  pt: https://mimirwiki.com/pt/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiro es la suite de desarrollo de software con IA agéntica de AWS en IDE, VS Code, CLI, Web, móvil y Kiro Crew. El 30 de noviembre y el 1 de diciembre de 2026, AWS lanzó Shared Kiro Crew para espacios de trabajo en equipo con memoria compartida y atribución por usuario, sincronización de memoria entre dispositivos y gestión empresarial con disponibilidad general que incluye políticas en Kiro Governance Language (KGL) y métricas de OpenTelemetry.

Kiro es una suite de desarrollo de software con IA agéntica desarrollada por Amazon Web Services (AWS) que abarca un Kiro IDE independiente, una extensión nativa de Visual Studio Code, una interfaz de línea de comandos (CLI), Kiro Web, aplicaciones para iOS y Android, y un espacio de trabajo persistente para agentes llamado Kiro Crew. La plataforma combina desarrollo guiado por especificaciones, archivos steering, integraciones de Model Context Protocol (MCP), flujos de trabajo y memoria entre dispositivos para que los agentes de IA puedan planificar, implementar y probar código entre sesiones. El 30 de noviembre y el 1 de diciembre de 2026 durante AWS re:Invent, AWS presentó Shared Kiro Crew (versión 0.14.0) para colaboración en equipo, sincronización de memoria a nivel de cuenta entre clientes y disponibilidad general de la gestión empresarial de Kiro con Kiro Governance Language (KGL) y observabilidad mediante OpenTelemetry.

**También conocido como:** AWS Kiro, Kiro IDE, Kiro Crew

## Datos clave

- **Desarrollador:** Amazon Web Services (AWS) [1]
- **Clientes compatibles:** Kiro IDE, extensión de VS Code, CLI, Web, iOS, Android, Kiro Crew (al 2026-12-01) [1]
- **Shared Kiro Crew:** Versión 0.14.0 lanzada del 30 de nov. al 1 de dic. de 2026 con clave API de Crew (al 2026-12-01) [2]
- **Gobernanza empresarial:** Disponible el 1 de dic. de 2026 con políticas como código KGL y métricas OpenTelemetry (al 2026-12-01) [3]
- **Extensión de VS Code:** Disponibilidad general el 20 de nov. de 2026 en macOS, Windows y Linux [6]

## Datos básicos

- **Desarrollador:** Amazon Web Services (AWS) [1]
- **Categoría:** Entorno de desarrollo de software con IA agéntica [1]
- **Componentes principales:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, Móvil, Kiro Crew [1]
- **Formato de espacio:** Carpeta .kiro compartida (especificaciones, archivos steering, habilidades, hooks, MCP) [6]
- **Lenguaje de políticas:** Kiro Governance Language (KGL) [3]
- **Observabilidad:** Métricas OpenTelemetry y eventos en tiempo real con habilitación de VPC [3]

## Suite de productos Kiro y extensión de VS Code

**Kiro** es una plataforma de desarrollo con IA de Amazon Web Services diseñada para admitir tanto cambios interactivos rápidos (sesiones vibe) como un desarrollo estructurado guiado por especificaciones que traduce las solicitudes de funcionalidades en requisitos, documentos de diseño y listas de tareas trazables.[1][6] A lo largo de 2026, AWS amplió Kiro para incluir Kiro IDE, Kiro CLI, Kiro Web, Kiro para iOS y Android, y Kiro Crew, junto con bots persistentes de Kiro que mantienen sus propios hilos, memoria y espacio de trabajo para tareas continuas como revisiones de código y clasificación de incidencias.[1]

El 20 de noviembre de 2026, AWS puso **Kiro for VS Code** en disponibilidad general para macOS, Windows y Linux a través de VS Code Marketplace y Open VSX en todos los planes de Kiro sin modificar la facturación.[6] Kiro for VS Code lee la misma carpeta de proyecto `.kiro` que Kiro IDE, lo que permite a los equipos compartir especificaciones, archivos steering, habilidades, hooks, powers y configuraciones de servidores MCP entre editores.[6]

## Kiro Crew para equipos y espacios de trabajo compartidos

El 30 de noviembre y el 1 de diciembre de 2026, AWS presentó **Shared Kiro Crew** (Kiro Crew versión 0.14.0), ampliando Kiro Crew de un entorno persistente para un solo desarrollador a un espacio de trabajo compartido para todo un equipo de ingeniería.[1][2][5] En un crew compartido, los compañeros comparten memoria, habilidades, programaciones, webhooks, herramientas conectadas, permisos de herramientas y un presupuesto de inferencia, mientras que cada desarrollador conserva sesiones privadas separadas para su trabajo personal.[2]

Cada crew compartido se ejecuta en el hardware elegido por el cliente bajo su propia identidad utilizando una clave API de Crew creada en la consola de AWS, de modo que el uso se factura al puesto del crew y no a un usuario individual.[5] Cada asignación de tarea, corrección y aprobación dentro de un crew compartido se atribuye a la persona que la realizó, y la consola de AWS muestra el estado de salud del crew, el último latido y el recuento de usuarios conectados.[2][5]

## Sincronización de memoria de Kiro en toda la cuenta

Tras la introducción en octubre de 2026 de la memoria local en Kiro IDE y CLI, AWS lanzó la sincronización de memoria de **Kiro** a nivel de cuenta el 30 de noviembre y el 1 de diciembre de 2026.[4][5] Mientras que los archivos steering almacenan reglas explícitas redactadas por los desarrolladores, la memoria de Kiro registra convenciones, comandos de repositorio y correcciones aprendidas durante el trabajo.[4][6]

Con la sincronización de cuenta activada (incluidas las sesiones locales V3 de CLI 3.8.0 y Kiro IDE), las memorias acompañan al desarrollador entre equipos, Kiro Web, Kiro para iOS y Android, y Kiro Crew, y pueden buscarse, filtrarse, importarse, exportarse o eliminarse desde Kiro Web.[4][5] Para los perfiles gestionados mediante AWS IAM Identity Center o un proveedor de identidad externo, un administrador debe habilitar primero la sincronización de memoria de cuenta.[5]

## Gestión empresarial de Kiro, KGL y observabilidad

El 1 de diciembre de 2026, AWS lanzó la **gestión empresarial de Kiro** en disponibilidad general, habilitada de forma predeterminada para nuevos clientes de Kiro y disponible como activación opcional desde la consola de Kiro para clientes existentes.[3] El lanzamiento se centra en tres áreas de gobernanza: controles granulares en perfiles, grupos y usuarios; políticas como código mediante **Kiro Governance Language (KGL)** y API; y visibilidad casi en tiempo real mediante métricas de **OpenTelemetry** y eventos en tiempo real con habilitación de VPC.[3]

Los administradores pueden permitir, denegar o exigir confirmación del desarrollador para modelos de IA específicos, registros y herramientas MCP aprobados, búsqueda y obtención web, comandos de shell, lectura y escritura de archivos, distribución de archivos steering, subagentes, memoria, sesiones en la nube, reglas de sandbox, creación de claves API, inicio de sesión por código de dispositivo, registro de prompts y controles de costes.[3]

## Alcance de Kiro y detalles sin confirmar

Las capacidades, los números de versión y las fechas de lanzamiento en este artículo sobre **Kiro** provienen del blog de noticias de AWS y de las publicaciones oficiales y registros de cambios del blog de Kiro verificados el 1 de diciembre de 2026.[1][2][3][4][5][6] Las tasas reales de adopción organizacional, los puntos de referencia independientes de productividad y los precios por nivel de puesto empresarial para Shared Kiro Crew siguen sin confirmarse a fecha del 1 de diciembre de 2026.[2][5]

## Preguntas frecuentes

### ¿Cómo gestiona Shared Kiro Crew el conocimiento, los permisos y el uso del equipo?

En Shared Kiro Crew, los compañeros comparten memoria, habilidades, programaciones, webhooks, herramientas conectadas y un presupuesto de inferencia en un mismo espacio de trabajo, manteniendo separadas las sesiones personales de agente. Cada crew se conecta con su propia clave API de Crew y facturación por puesto en la consola de AWS, y cada solicitud, corrección y aprobación queda registrada a nombre del miembro del equipo que la realizó. [2][5]

### ¿Cómo aplica la gestión empresarial de Kiro las políticas organizacionales?

Con disponibilidad general desde el 1 de diciembre de 2026, la gestión empresarial de Kiro permite a los administradores definir políticas de organización, grupo y usuario mediante Kiro Governance Language (KGL) y API. Las políticas pueden permitir, denegar o solicitar confirmación en modelos, servidores MCP, comandos de shell, acceso a archivos, memoria y controles de costes, junto con métricas de OpenTelemetry y eventos en tiempo real. [3]

### ¿Cuál es la diferencia entre los archivos steering de Kiro y la memoria de Kiro?

Los archivos steering almacenan reglas explícitas escritas y mantenidas por los desarrolladores, mientras que la memoria captura automáticamente preferencias, comandos de repositorio y correcciones descubiertas durante las sesiones. Desde el 30 de noviembre y el 1 de diciembre de 2026, las memorias pueden sincronizarse entre Kiro IDE, CLI, Web, aplicaciones móviles y Kiro Crew. [4][5]

### ¿Pueden los equipos combinar Kiro IDE y Visual Studio Code en el mismo proyecto?

Sí. Kiro for VS Code (con disponibilidad general desde el 20 de noviembre de 2026 en macOS, Windows y Linux) lee la misma carpeta .kiro que Kiro IDE, por lo que las especificaciones, archivos steering, habilidades, hooks, powers y configuraciones de servidores MCP funcionan de forma bidireccional sin cambios. [6]

## Frases citables

- AWS lanzó Kiro for VS Code con disponibilidad general el 20 de noviembre de 2026 para macOS, Windows y Linux, compartiendo la misma carpeta de proyecto .kiro que Kiro IDE. [6]
- Shared Kiro Crew (versión 0.14.0) permite a un equipo de ingeniería compartir un espacio de trabajo persistente de agentes, memoria, habilidades, herramientas conectadas y presupuesto de inferencia atribuyendo cada acción a su autor. [2][5]
- Un Shared Kiro Crew se conecta mediante una clave API de Crew configurada en la consola de AWS y dispone de su propio puesto facturado independiente de los puestos individuales de desarrollador. [5]
- La sincronización de memoria de Kiro a nivel de cuenta conecta Kiro IDE, Kiro CLI (3.8.0), Kiro Web, Kiro para iOS y Android, y Kiro Crew, requiriendo activación por parte del administrador para IAM Identity Center o proveedores de identidad externos. [4][5]
- La gestión empresarial de Kiro alcanzó disponibilidad general el 1 de diciembre de 2026 con políticas como código en Kiro Governance Language (KGL), controles granulares de perfil/grupo/usuario y observabilidad con OpenTelemetry. [3]
- La gestión empresarial de Kiro está habilitada de forma predeterminada para los nuevos clientes de Kiro y disponible como activación opcional en consola para clientes existentes desde el 1 de diciembre de 2026. [3]

## Cronología

- 2026-10-01: AWS introduce capacidades de memoria local en Kiro IDE y Kiro CLI. [4]
- 2026-11-20: AWS lanza Kiro for VS Code en disponibilidad general para macOS, Windows y Linux a través de VS Code Marketplace y Open VSX. [6]
- 2026-11-30: En AWS re:Invent, AWS presenta Shared Kiro Crew (0.14.0), la sincronización de memoria de Kiro CLI 3.8.0 y la gestión de memoria en Kiro Web. [1][5]
- 2026-12-01: Kiro publica anuncios detallados sobre Shared Kiro Crew, la sincronización de memoria entre dispositivos y la disponibilidad general de la gestión empresarial de Kiro con KGL y OpenTelemetry. [2][3][4]

## Fuentes

1. AWS builds new paths from idea to app for developers. AWS News Blog. publicado 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (consultado 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). publicado 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (consultado 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). publicado 2026-12-01. https://kiro.dev/blog/enterprise-management/ (consultado 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). publicado 2026-12-01. https://kiro.dev/blog/memory/ (consultado 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). publicado 2026-11-30. https://kiro.dev/changelog/ (consultado 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). publicado 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (consultado 2026-12-01; tier 3: official site)

## Citar esta página

Mimirwiki. "Kiro." Versión ddbebed7, 2026-12-01. https://mimirwiki.com/es/wiki/kiro

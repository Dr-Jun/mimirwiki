---
title: "Lablup AI:GO"
subtitle: "Aplicación de escritorio local de Lablup que ejecuta modelos de pesos abiertos y agentes de archivos Cowork en entornos aislados directamente en computadoras personales, actualizada a la versión 2.0 el 27 de noviembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/lablup-ai-go
language: es
page_class: entity
revision_sha256: e8b96dd957a37ed2fbda6fb985b1a0cc68d62e3fc99becf45f6e141df18b5688
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/es/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/es/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/es/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GO es una aplicación de escritorio local de la firma surcoreana de infraestructura de IA Lablup que ejecuta modelos de IA de pesos abiertos y agentes autónomos directamente en computadoras personales, sin servidores en la nube. Lanzada como AI:GO 2.0 el 27 de noviembre de 2026, introduce Cowork, para operaciones de archivos limitadas a carpetas y protegidas por un entorno aislado a nivel de sistema operativo de Microsoft Execution Containers (MXC), y Squad, para flujos de trabajo multiagente.

Lablup AI:GO (evolucionado a partir de Backend.AI:GO, presentado por primera vez en CES 2026) es una aplicación de escritorio local desarrollada por Lablup, empresa surcoreana de software de infraestructura de IA, que ejecuta modelos de lenguaje, visión, imagen y voz de pesos abiertos directamente en computadoras personales, sin depender de servidores externos en la nube. Lanzada como AI:GO 2.0 el 27 de noviembre de 2026 como descarga gratuita, sin necesidad de inicio de sesión, para particulares y equipos, junto con AI:GO Enterprise para organizaciones, la versión introduce Cowork, un agente orientado a la acción que lee y edita archivos dentro de carpetas designadas por el usuario, y Squad, para flujos de trabajo de equipos con múltiples agentes. Para limitar los riesgos de la ejecución local, AI:GO 2.0 integra un entorno aislado (sandbox) a nivel de sistema operativo basado en Microsoft Execution Containers (MXC) que bloquea de forma predeterminada el acceso no autorizado al sistema de archivos y a la red.

**También conocido como:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## Datos clave

- **Fecha de lanzamiento de AI:GO 2.0:** 27 de noviembre de 2026 (sucesor de Backend.AI:GO, presentado en CES 2026) (al 2026-11-27) [1]
- **Compatibilidad con modelos locales:** Modelos de lenguaje, visión, imagen y voz de pesos abiertos (p. ej., Gemma, Qwen, GPT-OSS) con cuantización (al 2026-11-27) [1]
- **Funciones de agentes y espacio de trabajo:** Cowork (lectura y edición de archivos dentro de carpetas) y Squad (colaboración multiagente basada en roles) (al 2026-11-27) [2]
- **Aislamiento de seguridad:** Entorno aislado a nivel de sistema operativo de Microsoft Execution Containers (MXC) que bloquea carpetas externas y accesos de red no autorizados (al 2026-11-27) [4]

## Datos básicos

- **Desarrollador:** Lablup Inc. (Corea del Sur) [1]
- **Categoría:** Aplicación de escritorio de IA local en el dispositivo y arnés de agentes [1]
- **Versión principal:** AI:GO 2.0 (27 de noviembre de 2026; anteriormente Backend.AI:GO en CES 2026) [1]
- **Funciones principales de agentes:** Cowork (espacio de trabajo de carpeta designada) y Squad (flujos de trabajo multiagente) [2]
- **Arquitectura de entorno aislado:** Entorno aislado a nivel de sistema operativo de Microsoft Execution Containers (MXC) [4]
- **Ediciones y precios:** Gratuita (sin inicio de sesión) para particulares y equipos; AI:GO Enterprise para organizaciones [6]

## Cómo funcionan la ejecución local y las operaciones de Cowork en carpetas designadas

AI:GO 2.0 ejecuta modelos de IA de pesos abiertos directamente en la computadora personal del usuario, sin enviar archivos a API de nube externas. Admite modelos cuantizados y pruebas comparativas de velocidad del hardware, para que los usuarios puedan ajustar el tamaño de los modelos a la memoria de su PC local.[1][3][5] Según la documentación de Cowork de Lablup y sus materiales de lanzamiento, el trabajo de agentes limitado a carpetas se aísla dentro de un entorno aislado a nivel de sistema operativo.[2][4]

| Capacidad | Entorno de ejecución | Límite de seguridad y permisos |
| --- | --- | --- |
| Modelos locales de pesos abiertos | Ejecuta modelos Gemma, Qwen, GPT-OSS, de visión, imagen y voz sin conexión en el hardware local | No requiere cuenta ni inicio de sesión en la nube; los datos permanecen en el dispositivo en flujos de trabajo locales[1][5] |
| Cowork (agente de carpeta designada) | Lee y modifica archivos dentro de una carpeta de trabajo adjunta por el usuario para organizar por lotes, refactorizar código y analizar | Protegido por un entorno aislado de Microsoft Execution Containers (MXC) que bloquea el acceso fuera del espacio de trabajo y las llamadas de red no autorizadas[2][4] |
| Squad (modo multiagente) | Coordina agentes locales especializados por roles en tareas complejas de varios pasos | Las acciones sensibles, como eliminaciones o transacciones externas, requieren aprobación explícita del usuario[3][4] |

## Evolución de Backend.AI:GO (CES 2026) a AI:GO 2.0

Lablup presentó por primera vez su producto de escritorio en el dispositivo con el nombre Backend.AI:GO en CES 2026, en enero de 2026, antes de formalizar el nombre AI:GO con el lanzamiento de la versión 2.0 el 27 de noviembre de 2026.[1][7] La versión 2.0 amplía la aplicación, que pasa de un chat local de un solo turno a un entorno de agentes de escritorio orientado a la ejecución que combina chat de texto, generación de imágenes, transcripción de voz, traducción de documentos en tiempo real, automatización de espacios de trabajo con Cowork y colaboración con Squad.[3][5]

## Edición gratuita y AI:GO Enterprise

Lablup distribuye AI:GO 2.0 de forma gratuita, sin inicio de sesión obligatorio, a través de su sitio web oficial, para usuarios particulares y de equipos.[1][6] Para empresas e instituciones de investigación, Lablup ofrece una edición comercial, AI:GO Enterprise, que admite la distribución centralizada de políticas organizativas y el funcionamiento en entornos aislados (redes cerradas).[1][6]

## Pruebas comparativas y manejo de conectores externos no verificados a noviembre de 2026

Al 28 de noviembre de 2026, las pruebas comparativas de rendimiento independientes entre sistemas operativos, en configuraciones de hardware y modelos específicos, así como los flujos detallados de manejo de datos cuando se habilitan conexiones externas opcionales, no han sido verificados de forma independiente.[1][2]

## Preguntas frecuentes

### ¿En qué entorno pueden ejecutarse los modelos locales de Lablup AI:GO y las tareas de Cowork limitadas a carpetas?

AI:GO 2.0 ejecuta modelos de pesos abiertos localmente en computadoras personales, sin servidores en la nube. Cuando un usuario adjunta una carpeta de trabajo específica a Cowork, el agente lee y edita archivos solo dentro de esa carpeta, bajo un entorno aislado a nivel de sistema operativo de Microsoft Execution Containers (MXC). [1][2][4]

### ¿Cómo evita AI:GO 2.0 que los agentes de IA locales dañen los archivos del sistema?

AI:GO 2.0 integra un entorno aislado a nivel de sistema operativo basado en Microsoft Execution Containers (MXC) que bloquea de forma predeterminada el acceso fuera de las carpetas designadas y restringe las conexiones de red no autorizadas, al tiempo que exige aprobación del usuario para las acciones sensibles. [4]

### ¿Es gratuito usar Lablup AI:GO 2.0?

Sí. Los particulares y los equipos pueden descargar y usar AI:GO 2.0 gratis, sin iniciar sesión, mientras que las organizaciones que necesiten gestión de políticas e implementación en entornos aislados pueden usar la edición comercial AI:GO Enterprise. [1][6]

### ¿Qué relación tiene AI:GO 2.0 con Backend.AI:GO?

AI:GO 2.0 (lanzada el 27 de noviembre de 2026) es el sucesor formal de Backend.AI:GO, que Lablup presentó por primera vez como solución de IA en el dispositivo en CES 2026. [1][7]

## Frases citables

- El 27 de noviembre de 2026, Lablup lanzó oficialmente AI:GO 2.0, sucesor de Backend.AI:GO, presentado en CES 2026. [1][7]
- AI:GO 2.0 ejecuta modelos de lenguaje, visión, imagen y voz de pesos abiertos localmente en computadoras personales, sin servidores en la nube ni inicio de sesión obligatorio. [1][5]
- AI:GO 2.0 introduce Cowork para operaciones de archivos en carpetas designadas y Squad para flujos de trabajo multiagente, aislados por un entorno aislado a nivel de sistema operativo de Microsoft Execution Containers (MXC). [2][3][4]
- Junto con la edición gratuita, Lablup ofrece AI:GO Enterprise para la distribución de políticas organizativas y la implementación en redes cerradas. [1][6]

## Cronología

- 2026-01: Lablup presenta su solución de escritorio de IA en el dispositivo, Backend.AI:GO, en CES 2026. [7]
- 2026-11-27: Lablup lanza AI:GO 2.0 con los agentes de espacio de trabajo Cowork, el modo multiagente Squad y el aislamiento con MXC. [1][3][4]

## Fuentes

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. publicado 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (consultado 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (consultado 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. publicado 2026-11-27. https://www.etnews.com/20261127000331 (consultado 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. publicado 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (consultado 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. publicado 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (consultado 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. publicado 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (consultado 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). publicado 2026-01. https://www.mk.co.kr/news/business/11923297 (consultado 2026-11-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Lablup AI:GO." Versión e8b96dd9, 2026-11-28. https://mimirwiki.com/es/wiki/lablup-ai-go

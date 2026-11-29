---
title: "Pydantic Pax"
subtitle: "Agente de programación para terminal basado primero en plugins, construido sobre el SDK beta Pydantic AI Harness y lanzado por el equipo de Pydantic el 25 de noviembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/pydantic-pax
language: es
page_class: entity
revision_sha256: 7436531315820e38239b89231fe3faba0d84971191623762c5d40fce711b1746
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/es/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/es/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/es/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) es el agente oficial de programación para terminal construido sobre el SDK beta Pydantic AI Harness, publicado por el equipo de Pydantic el 25 de noviembre de 2026. Con una arquitectura modular basada en plugins, combina un paquete de capacidades Coder por defecto y herramientas de espacio de trabajo en entornos aislados con soporte para agentes personalizados de Pydantic AI, servidores MCP, trazado con Logfire y proveedores de modelos intercambiables.

Pydantic Pax (distribuido como el paquete de Python pydantic-ai-pax) es el agente oficial de programación para terminal desarrollado por el equipo de Pydantic sobre el SDK beta Pydantic AI Harness (pydantic-ai-harness), anunciado el 25 de noviembre de 2026. Basado en una interfaz de usuario de terminal (TUI) modular y centrada en plugins, Pax carga un paquete de capacidades Coder por defecto para la edición de archivos locales, la búsqueda, los comandos de shell y la gestión del espacio de trabajo, mientras que los entornos aislados (sandboxes), las integraciones del Protocolo de Contexto de Modelo (MCP) y el trazado con Logfire se tratan como plugins que se pueden activar o desactivar. Los desarrolladores también pueden proporcionar sus propios agentes personalizados de Pydantic AI mediante la opción --agent, cambiar a cualquier proveedor de modelos compatible con Pydantic AI durante una sesión y guardar, reanudar o bifurcar sesiones de terminal.

**También conocido como:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Datos clave

- **Fecha de lanzamiento y estado del SDK:** Anunciado el 25 de noviembre de 2026; el SDK subyacente Pydantic AI Harness se publicó en beta (al 2026-11-25) [1]
- **Arquitectura y biblioteca de capacidades:** Interfaz de terminal basada primero en plugins, construida sobre pydantic-ai-harness (más de 100 capacidades componibles) (al 2026-11-25) [3]
- **Controles de espacio de trabajo y plugins:** Paquete Coder (archivos/grep/shell), entornos aislados locales o en la nube (p. ej., E2B, Modal), MCP y Logfire se activan o desactivan mediante /plugins (al 2026-11-25) [2]
- **Requisito de instalación:** Python 3.11 o superior mediante uvx pydantic-ai-pax o uv tool install pydantic-ai-pax (al 2026-11-28) [7]

## Datos básicos

- **Desarrollador:** Equipo de Pydantic [1]
- **Primera publicación pública:** 25 de noviembre de 2026 (junto con el SDK beta Pydantic AI Harness) [1]
- **Paquetes:** pydantic-ai-pax (agente de terminal), pydantic-ai-harness (SDK) [5]
- **Requisito de ejecución:** Python 3.11 o posterior [7]
- **Modelo de extensibilidad:** Sistema modular /plugins y opción --agent para agentes personalizados de Pydantic AI [2]
- **Entornos aislados y trazado compatibles:** Entornos aislados locales y en la nube (E2B, Modal), servidores MCP y Pydantic Logfire [3]

## Cómo funcionan la ejecución en el espacio de trabajo y el sistema de plugins de Pax

En lugar de codificar un bucle de programación fijo, Pax añade una interfaz de usuario de terminal sobre el SDK Pydantic AI Harness (pydantic-ai-harness), que proporciona más de 100 capacidades modulares, como herramientas de archivos y shell, memoria, subagentes, barreras de protección (guardrails), alternativas de respaldo (fallbacks) y entornos aislados locales o en la nube, como E2B y Modal.[1][3][4] Dentro de Pax, cada subsistema importante se gestiona como un plugin que los usuarios pueden activar, desactivar o sustituir dinámicamente desde el menú /plugins.[2][6][7]

| Capa | Componente | Comportamiento operativo |
| --- | --- | --- |
| Espacio de trabajo de programación por defecto | Paquete de capacidades Coder | Proporciona edición de archivos, grep/búsqueda, ejecución de shell y gestión de contexto para repositorios locales[4] |
| Sistema de plugins (/plugins) | Coder, entornos aislados, integraciones MCP, trazado con Logfire | Plugins modulares que se pueden activar o desactivar en tiempo de ejecución; desactivar Coder convierte a Pax en un cliente de chat simple[2][7] |
| Inyección de agente personalizado | Opción --agent (p. ej., módulo:agente) | Sustituye el agente de programación por defecto por un agente propio de Pydantic AI dentro de la misma interfaz de terminal[1][2] |

## Cambio de modelos y gestión de sesiones

Como Pax se basa directamente en Pydantic AI, funciona con cualquier proveedor de modelos compatible con el framework y permite cambiar de modelo durante la conversación o configurar cuentas de respaldo cuando se alcanzan los límites de uso (rate limits).[2] Las sesiones de terminal se guardan automáticamente para que los desarrolladores puedan reanudar trabajos anteriores, bifurcar conversaciones en segundo plano, rebobinar prompts o importar sesiones existentes de herramientas como Claude Code y Codex.[2]

## Instalación con uv y nota sobre el nombre en macOS

Pax requiere Python 3.11 o superior y puede ejecutarse sin instalación permanente con uvx pydantic-ai-pax, o instalarse globalmente con uv tool install pydantic-ai-pax.[5][7] La documentación y las guías para desarrolladores señalan que macOS incluye una utilidad de archivado integrada no relacionada en /bin/pax, por lo que los usuarios de macOS deben invocar pydantic-ai-pax directamente o verificar la precedencia en PATH.[7]

## Estabilidad no verificada y precisión de los benchmarks a noviembre de 2026

A fecha del 28 de noviembre de 2026, como el SDK Pydantic AI Harness subyacente está en beta, todavía no se han verificado la compatibilidad final de la API estable ni la precisión independiente en benchmarks de programación reales para Pax.[1][6]

## Preguntas frecuentes

### ¿Cómo funcionan los espacios de trabajo y los plugins en Pydantic Pax?

Pax se ejecuta sobre el SDK Pydantic AI Harness y trata sus herramientas Coder por defecto para el espacio de trabajo (edición de archivos, grep y shell), los entornos aislados (como E2B o Modal), los servidores MCP y el trazado con Logfire como plugins modulares que se pueden activar o desactivar desde el menú /plugins. [2][3][4][7]

### ¿Pueden los desarrolladores ejecutar sus propios agentes personalizados de Pydantic AI dentro de Pax?

Sí. Al pasar la opción --agent (por ejemplo, --agent mi_modulo:agente) se carga un agente personalizado de Pydantic AI directamente en la interfaz de terminal de Pax, en lugar del plugin Coder por defecto. [1][2]

### ¿Cuál es la relación entre Pax y Pydantic AI Harness?

Pydantic AI Harness (pydantic-ai-harness) es el SDK beta de capacidades e infraestructura de agentes, con más de 100 bloques de construcción, mientras que Pax (pydantic-ai-pax) es el agente oficial de programación para terminal construido sobre ese SDK. [1][3][5]

### ¿Cómo se instala o se ejecuta Pydantic Pax?

Con Python 3.11 o superior y uv, puedes ejecutar directamente uvx pydantic-ai-pax o instalarlo con uv tool install pydantic-ai-pax (usar pydantic-ai-pax en macOS evita el conflicto con /bin/pax). [7]

## Frases citables

- El 25 de noviembre de 2026, el equipo de Pydantic lanzó Pax (pydantic-ai-pax), un agente de programación para terminal construido sobre el SDK beta Pydantic AI Harness (pydantic-ai-harness). [1][5][6]
- Pydantic AI Harness proporciona más de 100 capacidades modulares, incluidos el paquete Coder, la memoria, los subagentes, las barreras de protección y los entornos aislados locales o en la nube (E2B, Modal). [3][4]
- Pax gestiona Coder, los entornos aislados, las integraciones MCP y el trazado con Logfire como plugins que se pueden activar o desactivar en tiempo de ejecución mediante /plugins, y admite agentes personalizados de Pydantic AI mediante --agent. [1][2][7]
- A fecha del 28 de noviembre de 2026, la compatibilidad estable posterior a la beta del SDK y los benchmarks independientes de precisión en tareas reales para Pax no están verificados. [1][6]

## Cronología

- 2026-11-25: El equipo de Pydantic anuncia Pax (pydantic-ai-pax) y publica el SDK Pydantic AI Harness en beta. [1][6]

## Fuentes

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. publicado 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (consultado 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (consultado 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (consultado 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (consultado 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (consultado 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. publicado 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (consultado 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. publicado 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (consultado 2026-11-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Pydantic Pax." Versión 74365313, 2026-11-28. https://mimirwiki.com/es/wiki/pydantic-pax

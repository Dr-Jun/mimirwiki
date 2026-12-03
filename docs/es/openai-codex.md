---
title: "OpenAI Codex"
subtitle: "Conjunto de agentes de IA de OpenAI para la ingeniería de software en entornos locales y en la nube"
canonical_url: https://mimirwiki.com/es/wiki/openai-codex
language: es
page_class: entity
revision_sha256: e8933e1aa64b8c6ae3885e9f0e9090bb2387abd70d7afb912b6681aafee21e07
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/openai-codex.md
  txt: https://mimirwiki.com/es/wiki/openai-codex.txt
  json: https://mimirwiki.com/es/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/es/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codex es el conjunto de agentes de OpenAI para la ingeniería de software. Abarca Codex CLI, la aplicación de escritorio de ChatGPT, los flujos de trabajo en entornos de desarrollo integrados (IDE) y los espacios remotos de Codex Cloud. Se lanzó en mayo de 2025 y está disponible de forma general desde octubre de ese año. Delega tareas de programación, depuración y preparación de pull requests en entornos aislados. En la nube, permite probar aplicaciones en ejecución con un navegador y un panel de escritorio sin configurar Playwright en el equipo local.

OpenAI Codex es un conjunto de agentes de IA para la ingeniería de software desarrollado por OpenAI. Puede leer y editar bases de código, ejecutar pruebas y comandos de terminal y proponer solicitudes de incorporación de cambios (pull requests) desde editores locales, la terminal y espacios de trabajo remotos en la nube. OpenAI lo lanzó el 16 de mayo de 2025 como versión preliminar de investigación en la nube basada en codex-1. El 6 de octubre de 2025 pasó a estar disponible de forma general con una integración con Slack, el SDK de Codex y herramientas de administración de espacios de trabajo. Su modo de ejecución remota, Codex Cloud, ejecuta cada tarea en un espacio aislado en la nube, con entornos publicados reutilizables, copias de trabajo de repositorios y funciones integradas de manejo del navegador (Browser Use) y del equipo (Computer Use) para probar aplicaciones web y de escritorio en ejecución. En diciembre de 2026, OpenAI Codex admite GPT-6.2 Astra y GPT-6.2 Sol, además de modelos de las series GPT-6.1 y GPT-6, según el plan y la configuración del espacio de trabajo.

**También conocido como:** Codex, Codex Cloud, Codex CLI

## Datos clave

- **Lanzamiento de la versión preliminar de investigación:** 2025-05-16 [1]
- **Disponibilidad general:** 2025-10-06 [2]
- **Modelos principales actuales:** GPT-6.2 Astra y GPT-6.2 Sol (CLI 0.166.0 o posterior) (al 2026-12-03) [7]
- **Ventana de contexto de GPT-6.1 Sol:** 500 000 tokens por defecto (al 2026-12-03) [7]
- **Pruebas de aplicaciones en la nube:** Browser Use integrado, panel de escritorio y vista previa privada por HTTP (al 2026-12-03) [5]

## Datos básicos

- **Desarrollador:** OpenAI [1]
- **Categoría:** Agente de IA para la ingeniería de software [1]
- **Interfaces e integraciones:** Codex CLI, aplicación de escritorio de ChatGPT, Codex Cloud (web, escritorio y móvil), Slack y SDK (al 2026-12-03) [2]
- **Servicios de alojamiento de repositorios:** GitHub y GitLab, además de un entorno predeterminado que no requiere repositorio (al 2026-12-03) [3]
- **Modelos compatibles:** GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol/Terra y GPT-6 Sol/Luna (al 2026-12-03) [7]
- **Comando de instalación de la CLI:** npm i -g @openai/codex [2]
- **Controles empresariales:** Seguridad de agentes (Agent Security) en la consola de administración y archivo requirements.toml (al 2026-12-03) [5]

## Lanzamiento y disponibilidad general de OpenAI Codex

[OpenAI](https://mimirwiki.com/es/wiki/openai) presentó OpenAI Codex el 16 de mayo de 2025 como versión preliminar de investigación de un agente de ingeniería de software en la nube integrado en [ChatGPT](https://mimirwiki.com/es/wiki/chatgpt).[1] La versión inicial utilizaba `codex-1`, una versión de OpenAI o3 ajustada mediante aprendizaje por refuerzo para tareas de programación. Se lanzó primero para los usuarios de ChatGPT Pro, Business y Enterprise. El 3 de junio de 2025, se amplió el acceso a los usuarios de ChatGPT Plus y se incorporó el acceso opcional a internet durante la ejecución de tareas.[1]

El 6 de octubre de 2025, OpenAI anunció la disponibilidad general de OpenAI Codex en editores, en la terminal (`@openai/codex`) y en la nube, con acceso a través de la cuenta de ChatGPT del usuario.[2] Esa versión añadió una integración con Slack para delegar tareas de programación desde canales o hilos, el SDK de Codex para incorporar el agente de la CLI a flujos de trabajo personalizados y herramientas de administración de espacios de trabajo, entre ellas controles de entorno, funciones de supervisión y paneles de análisis.[2]

## Comparación entre los flujos de trabajo locales de OpenAI Codex y Codex Cloud

OpenAI Codex distingue entre los flujos de desarrollo locales, como los que se realizan con Codex CLI o la aplicación de escritorio de ChatGPT en el equipo del usuario, y **Codex Cloud**, que ejecuta tareas de programación en espacios de trabajo remotos y aislados en la nube.[3][7] En Codex Cloud, cada tarea se ejecuta en su propio espacio de trabajo y sigue activa aunque el equipo del usuario esté en suspensión. Los desarrolladores pueden iniciar o revisar el trabajo desde aplicaciones web, de escritorio o móviles.[3]

Codex Cloud puede funcionar sin repositorio mediante un entorno predeterminado o crear copias de trabajo de repositorios conectados de GitHub o GitLab en entornos publicados reutilizables. Estos conservan las dependencias, las herramientas, las variables de entorno y los secretos de red para los servicios HTTPS autorizados.[3][4] Tras completar los cambios y ejecutar sistemas de pruebas, analizadores de código (linters) o verificadores de tipos, Codex muestra registros de terminal verificables y diferencias entre versiones de los archivos. Así, los usuarios pueden solicitar revisiones, registrar los cambios en un commit o abrir pull requests.[1][3]

| Aspecto | Codex local (CLI y aplicación de escritorio) | Codex Cloud (espacio de trabajo remoto) |
| --- | --- | --- |
| Dónde se ejecuta | Equipo local del usuario | Un espacio de trabajo remoto y aislado en la nube por tarea |
| Continuidad | Requiere que el equipo local permanezca activo | Sigue ejecutándose mientras el equipo local está en suspensión |
| Reutilización de la configuración | Usa el sistema de archivos local y las herramientas instaladas | Entornos publicados reutilizables con estado guardado y secretos de red |
| Verificación de aplicaciones | Navegador local y herramientas de desarrollo | Browser Use en la nube, panel de escritorio de Computer Use y vista previa privada por HTTP |

## Navegador, panel de escritorio y pruebas de aplicaciones en OpenAI Codex Cloud

OpenAI Codex Cloud integra funciones de manejo del navegador (**Browser Use**) y del equipo (**Computer Use**). El agente puede iniciar una aplicación web en el equipo de la nube asignado a la tarea, abrir una URL como `http://localhost:3000`, interactuar con los controles de la página y comprobar que el estado de la interfaz se conserva al recargarla, sin necesidad de instalar Playwright.[5] El 1 de diciembre de 2026, OpenAI destacó estas herramientas de verificación en el navegador y el escritorio en la nube en un anuncio oficial de su comunidad de desarrolladores.[6]

Cuando una tarea abre el panel lateral de escritorio (**Desktop**), los desarrolladores pueden observar cómo Codex interactúa con el navegador o las aplicaciones de escritorio en la nube, seleccionar **Take over** para manejar manualmente el ratón y el teclado y seleccionar **Return control** para que el agente reanude la ejecución.[5] También pueden inspeccionar una aplicación en ejecución desde su propio navegador mediante una vista previa privada por HTTP o ejecutar pruebas repetibles con Playwright cuando lo necesiten.[5] En los espacios de trabajo Enterprise, Browser Use y Computer Use en Codex Cloud heredan los requisitos globales de seguridad de agentes (Global Agent Security). Los administradores pueden ajustarlos mediante `requirements.toml` en **Admin Console** > **Agent Security** > **Codex Cloud**.[5]

## Modelos de OpenAI Codex, integración con ChatGPT Work y alcance

OpenAI Codex comparte el esquema de uso de ChatGPT Work y está dedicado al desarrollo de software y a los flujos de trabajo técnicos.[7] Según la documentación del Centro de ayuda de OpenAI al 3 de diciembre de 2026, los usuarios pueden elegir en el selector de modelos de Codex entre [GPT-6.2](https://mimirwiki.com/es/wiki/gpt-6-2) Astra, para tareas complejas de programación que abarcan varios servicios, y GPT-6.2 Sol, para trabajar con texto, imágenes y herramientas. Usar cualquiera de los dos modelos en Codex CLI requiere la versión `0.166.0` o posterior de la CLI.[7]

Según el plan, la plaza asignada al usuario y la configuración del espacio de trabajo, Codex también ofrece GPT-6.1 Sol, con una ventana de contexto predeterminada de 500 000 tokens y sin recargo por contexto largo dentro de los límites de uso incluidos en la suscripción, además de GPT-6.1 Terra, GPT-6 Sol y GPT-6 Luna.[7] En la aplicación de escritorio de ChatGPT, el modo de voz de ChatGPT (ChatGPT Voice) también ofrece una interfaz de voz en tiempo real para Codex, y [ChatGPT Dots](https://mimirwiki.com/es/wiki/chatgpt-dots) puede delegar tareas de programación en hilos de Codex.[7] Al 3 de diciembre de 2026, seguían sin confirmarse los plazos de despliegue de cada actualización por cuenta y la precisión en pruebas comparativas con distintas aplicaciones web de terceros en Codex Cloud.[5][7]

## Preguntas frecuentes

### ¿En qué se diferencia Codex Cloud del uso local de OpenAI Codex?

Codex se ejecuta localmente en el equipo del desarrollador a través de Codex CLI o de la aplicación de escritorio. Codex Cloud ejecuta cada tarea en un espacio de trabajo remoto y aislado en la nube, que sigue activo mientras el equipo local está en suspensión y admite entornos publicados reutilizables. [3][7]

### ¿Puede Codex Cloud probar en un navegador una aplicación web en ejecución?

Sí. Codex Cloud integra Browser Use y Computer Use en el equipo en la nube asignado a la tarea. Codex puede iniciar un servidor local, por ejemplo en localhost:3000, interactuar con la página y mostrar un panel de escritorio para que el usuario tome el control. El usuario también puede abrir una vista previa privada por HTTP. [5][6]

### ¿Qué modelos están disponibles en OpenAI Codex en diciembre de 2026?

Según el plan de suscripción y la configuración del espacio de trabajo, OpenAI Codex admite GPT-6.2 Astra y GPT-6.2 Sol, que requieren Codex CLI 0.166.0 o posterior, así como GPT-6.1 Sol, con una ventana de contexto predeterminada de 500 000 tokens, GPT-6.1 Terra, GPT-6 Sol y GPT-6 Luna. [7]

### ¿Cómo administran los responsables de espacios Enterprise las herramientas de navegador y escritorio de Codex Cloud?

En los espacios de trabajo Enterprise, Browser Use y Computer Use heredan la configuración global de seguridad de agentes (Global Agent Security). Pueden personalizarse mediante requirements.toml en Admin Console > Agent Security > Codex Cloud. [5]

## Frases citables

- OpenAI lanzó Codex el 16 de mayo de 2025 como versión preliminar de investigación de un agente de ingeniería de software en la nube y anunció su disponibilidad general el 6 de octubre de 2025. [1][2]
- Codex Cloud ejecuta cada tarea de programación en un espacio de trabajo remoto y aislado que admite repositorios de GitHub y GitLab, entornos publicados reutilizables y secretos de red. [3][4]
- Codex Cloud ofrece Browser Use y Computer Use en la nube con un panel de escritorio que permite tomar el control manual y devolvérselo al agente mediante las opciones Take over y Return control, sin necesidad de instalar Playwright. [5]
- En diciembre de 2026, OpenAI Codex admite GPT-6.2 Astra y GPT-6.2 Sol, que requieren Codex CLI 0.166.0 o posterior, y GPT-6.1 Sol, con una ventana de contexto predeterminada de 500 000 tokens. [7]
- En los espacios de trabajo Enterprise, Browser Use y Computer Use de Codex Cloud se administran mediante la configuración global de seguridad de agentes (Global Agent Security) y el archivo requirements.toml en la consola de administración (Admin Console). [5]

## Cronología

- 2025-05-16: OpenAI lanza una versión preliminar de investigación de Codex basada en codex-1 para los usuarios de ChatGPT Pro, Business y Enterprise. [1]
- 2025-06-03: OpenAI amplía el acceso a Codex a los usuarios de ChatGPT Plus y añade acceso opcional a internet durante la ejecución de tareas en la nube. [1]
- 2025-10-06: OpenAI anuncia la disponibilidad general de Codex junto con la integración con Slack, el SDK de Codex y las funciones de análisis para administradores de espacios de trabajo. [2]
- 2026-12-01: OpenAI destaca en un anuncio oficial de su comunidad las funciones integradas de Codex Cloud para probar aplicaciones en un navegador y un escritorio en la nube. [5][6]

## Fuentes

1. Introducing Codex | OpenAI. OpenAI. publicado 2025-05-16. https://openai.com/index/introducing-codex/ (consultado 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. publicado 2025-10-06. https://openai.com/index/codex-now-generally-available/ (consultado 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (consultado 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (consultado 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (consultado 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. publicado 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (consultado 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (consultado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "OpenAI Codex." Versión e8933e1a, 2026-12-03. https://mimirwiki.com/es/wiki/openai-codex

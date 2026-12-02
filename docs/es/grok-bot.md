---
title: "Grok Bot"
subtitle: "Agente de IA para el entorno laboral que ejecuta rutinas y habilidades en Slack, Microsoft Teams y aplicaciones empresariales conectadas"
canonical_url: https://mimirwiki.com/es/wiki/grok-bot
language: es
page_class: entity
revision_sha256: dee2658ea332f8a2d16892d085af1057e87d7ba120891a4b0bfbd347b3a5e393
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/grok-bot.md
  txt: https://mimirwiki.com/es/wiki/grok-bot.txt
  json: https://mimirwiki.com/es/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/es/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> En Grok Bot 1.4.0 (publicado el 30 de noviembre de 2026), Grok incorporó activadores por eventos y filtros para que las rutinas puedan iniciarse de inmediato cuando llega un correo, un mensaje de Slack, una actualización de GitHub o un webhook, en lugar de consultar según un horario fijo. La versión 1.6.0 siguió el 1 de diciembre de 2026 con ajustes en rutinas y llamadas de voz, mientras que la cobertura mediática señaló que los activadores por eventos se desplegaron por etapas comenzando con el 10% de los usuarios. La documentación oficial detalla los activadores compatibles por aplicación y advierte que los mensajes directos de Slack no pueden activar ejecuciones instantáneas y usan comprobaciones por intervalos. Aún no se confirman la finalización total del despliegue ni la disponibilidad por plan.

Grok Bot (también escrito GrokBot) es un agente de IA para el entorno laboral que se conecta con herramientas como Slack, Microsoft Teams, Gmail y GitHub para ejecutar flujos de trabajo personales y de equipo de varios pasos mediante computadoras en la nube, habilidades reutilizables y rutinas automatizadas.

**También conocido como:** GrokBot

## Datos clave

- **Tipo de producto:** Agente de IA laboral para personas y equipos [1]
- **Actualización clave:** v1.4.0 (30 nov 2026) añadió activadores por eventos y filtros [2]
- **Última versión registrada:** v1.6.0 (1 de diciembre de 2026) [2]
- **Apps compatibles:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, webhooks [3]
- **Limitación destacada:** Los MD de Slack usan intervalos, no activación instantánea [3]

## Datos básicos

- **Nombre del producto:** Grok Bot (GrokBot) [1]
- **Categoría:** Agente de IA laboral / automatización de flujos [1]
- **Interfaces:** Chat, llamadas de voz, notas de voz, Slack, Microsoft Teams [5]
- **Modelo de ejecución:** Computadora en la nube por Bot; habilidades y rutinas; MCP/API [5]
- **Versión con activadores:** v1.4.0 (30 de noviembre de 2026) [2]
- **Lanzamiento posterior:** v1.6.0 (1 de diciembre de 2026) [2]
- **Servicios compatibles:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, correo del Bot, webhooks [3]
- **Estado del despliegue:** Despliegue gradual reportado (10% inicial, en expansión) [7]

## Descripción general de Grok Bot y diseño como agente laboral

Grok Bot es un producto proactivo de agente de IA para el entorno laboral diseñado para operar junto a personas y equipos dentro de aplicaciones cotidianas de comunicación y productividad como Slack, Microsoft Teams, Google Drive, Google Calendar, Gmail y Notion. Según la documentación oficial, cada Bot dispone de su propia computadora en la nube para operar sitios web y aplicaciones empresariales, admite herramientas personalizadas mediante MCP o API y puede colaborar con otros Bots en canales compartidos.[1][5]

Los usuarios interactúan con Grok Bot principalmente por chat, llamadas de voz o notas de voz, y también pueden invitar a un Bot a reuniones de Google Meet, Zoom o Teams. En un caso de estudio del 16 de noviembre de 2026, el proveedor describió el despliegue de cinco Team Bots con alcance definido en SpaceXSI para gestionar funciones contables de principio a fin (Provisioning, Billing, Billing Support, Cash Applications y Collections), escalando a personas solo cuando se requiere criterio o aprobación.[1][6]

## Habilidades, rutinas y flujos por demostración en Grok Bot

Grok Bot organiza el trabajo repetible en torno a dos elementos principales: habilidades (skills) y rutinas (routines). Una habilidad almacena instrucciones reutilizables, entradas requeridas, pasos de validación, formatos de salida y límites de aprobación, y puede mantenerse en una biblioteca privada compartida entre los Bots de un usuario o publicarse para compañeros de equipo una vez que se añade una descripción.[4]

Una rutina convierte una solicitud por chat o un flujo guardado en una tarea automatizada que se ejecuta según un horario o en respuesta a un evento. Los usuarios también pueden enseñar flujos de trabajo en el navegador mediante demostración usando la función Teach a task en lugar de escribir cada paso en texto.[1][4]

## Activadores por eventos y límites técnicos de Grok Bot 1.4.0

Según el registro oficial de cambios de Grok Bot, la versión 1.4.0 (fechada el 30 de noviembre de 2026) introdujo activadores de rutinas basados en eventos y filtros condicionales, junto con permisos de compra para rutinas con límites de gasto. En lugar de activarse en un intervalo fijo de consulta (como revisar una bandeja de entrada cada 15 minutos), una rutina activada por eventos solo se ejecuta cuando llega un evento coincidente, lo que reduce la latencia y evita gastar créditos de uso en comprobaciones vacías.[2][7]

La documentación oficial sobre activadores de rutinas enumera soporte de eventos instantáneos para Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, la bandeja de correo propia del Bot y webhooks, además de comprobaciones programadas y vigilancia de aplicaciones o páginas web. La documentación especifica restricciones clave: los activadores solo actúan sobre actividad nueva, un activador de Gmail o de vigilancia de aplicación debe ser el único activador de una rutina, y los activadores de Slack no pueden escuchar mensajes directos (DM), por lo que los Bots siguen revisando los mensajes directos de Slack en intervalos periódicos. La versión 1.6.0 del 1 de diciembre de 2026 añadió un mecanismo de respaldo cuando el activador de Gmail de una rutina no puede leer el correo.[2][3]

## Despliegue gradual de Grok Bot y detalles sin confirmar

El 1 de diciembre de 2026, TeslaNorth informó que SpaceX Super Intelligence estaba desplegando de forma progresiva los activadores por eventos de Grok Bot 1.4.0, citando diapositivas de lanzamiento que mencionaban un despliegue inicial del 10% y declaraciones de Eric Zakariasson sobre la rápida expansión del despliegue y la posibilidad de pedir al Bot que actualice las rutinas existentes.[7]

Al 2 de diciembre de 2026, no se han confirmado oficialmente ni el plazo exacto para alcanzar el 100% de disponibilidad en las cuentas ni el desglose del acceso a los activadores por eventos entre los distintos planes de suscripción. Asimismo, los reportes informales de la comunidad sobre la migración manual de tareas o habilidades entre Grok Bot y otras plataformas de agentes como OpenBot no establecen compatibilidad oficial entre plataformas ni soporte automatizado de migración.[7]

## Preguntas frecuentes

### ¿Qué cambió en Grok Bot 1.4.0?

Publicado el 30 de noviembre de 2026, Grok Bot 1.4.0 introdujo activadores por eventos y filtros para que las rutinas puedan comenzar de inmediato cuando ocurre un evento en aplicaciones conectadas en lugar de ejecutarse con horarios fijos de consulta, junto con permisos opcionales de compra en rutinas. [2]

### ¿Qué servicios admiten activadores por eventos instantáneos en Grok Bot?

La documentación oficial de Grok Bot enumera Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, la bandeja de correo propia del Bot y webhooks como activadores por eventos, junto con activadores programados y vigilancia de aplicaciones o páginas web. [3]

### ¿Los mensajes directos de Slack activan las rutinas de Grok Bot al instante?

No. La documentación oficial indica que los activadores de Slack no pueden escuchar mensajes directos, por lo que Grok Bot revisa los mensajes directos de Slack en un intervalo periódico. [3]

### ¿Están ya disponibles los activadores por eventos de Grok Bot para todos los usuarios?

La cobertura mediática del 1 de diciembre de 2026 informó que los activadores por eventos comenzaron a desplegarse al 10% de los usuarios y estaban en expansión, pero la fecha de finalización total y la disponibilidad por plan siguen sin confirmarse. [7]

## Frases citables

- Grok Bot se conecta a herramientas laborales como Slack, Microsoft Teams, Google Drive, Gmail y Notion, dando a cada Bot una computadora en la nube y soporte MCP/API. [1][5]
- Grok Bot 1.4.0 (30 de noviembre de 2026) introdujo activadores por eventos y filtros para que las rutinas se ejecuten al llegar eventos en lugar de gastar uso en comprobaciones programadas. [2][7]
- La documentación oficial enumera Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, correo del Bot y webhooks como activadores, e indica que los de Slack no pueden escuchar mensajes directos. [3]
- Grok Bot organiza las instrucciones reutilizables como habilidades privadas o publicadas para el equipo y las ejecuciones automatizadas como rutinas. [4]
- Un caso de estudio del 16 de noviembre de 2026 describió cinco Team Bots en SpaceXSI encargados de Provisioning, Billing, Billing Support, Cash Applications y Collections con puntos de aprobación humana. [6]
- Grok Bot 1.6.0 (1 de diciembre de 2026) añadió un comportamiento de respaldo cuando un activador de Gmail no puede leer correo, mientras que la prensa informó del despliegue de los activadores de la 1.4.0 desde un 10% inicial. [2][7]

## Cronología

- 2026-11-16: Grok publica un caso de estudio contable que detalla cinco Team Bots ejecutando flujos contables completos con pasos de aprobación humana en SpaceXSI. [6]
- 2026-11-30: Se lanza Grok Bot 1.4.0 con activadores de rutinas basados en eventos, filtros condicionales y permisos de compra en rutinas. [2]
- 2026-12-01: Se publica Grok Bot 1.6.0 con respaldo para activadores de Gmail y correcciones de llamadas de voz mientras los medios informan la expansión gradual de los activadores por eventos. [2][7]

## Fuentes

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (consultado 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. publicado 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (consultado 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (consultado 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (consultado 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (consultado 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. publicado 2026-11-16. https://grok.com/news/grok-bot-accounting (consultado 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. publicado 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (consultado 2026-12-02; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Grok Bot." Versión dee2658e, 2026-12-02. https://mimirwiki.com/es/wiki/grok-bot

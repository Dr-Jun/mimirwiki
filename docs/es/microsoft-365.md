---
title: "Microsoft 365"
subtitle: "Suite de productividad en la nube de Microsoft que combina las aplicaciones de Office, Exchange Online y Teams"
canonical_url: https://mimirwiki.com/es/wiki/microsoft-365
language: es
page_class: entity
revision_sha256: cf6a959ba0d49b76dc701026c8f42849e96767b87be1fc062b7ba6ae235c823a
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/microsoft-365.md
  txt: https://mimirwiki.com/es/wiki/microsoft-365.txt
  json: https://mimirwiki.com/es/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/es/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 agrupa las aplicaciones de Office con servicios en la nube como Exchange Online y Teams. Una copia pública del Informe Post Incident de Microsoft del 20 de noviembre de 2026 atribuye la interrupción del 12 de noviembre de 2026 (EX1550543/MO1550821) a un defecto latente de Windows en los servidores de puerta de enlace de Exchange Online, combinado con mantenimiento, el desvío de tráfico de Teams y la carga máxima. El estado del servicio puede consultarse en el centro de administración de Microsoft 365, en la página pública de estado del servicio de Microsoft o mediante @MSFT365status en X.

Microsoft 365 es la suite de productividad en la nube de Microsoft para organizaciones y particulares. Integra Office en la web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive para la Empresa (OneDrive for Business) y Microsoft 365 Copilot. El 12 de noviembre de 2026, un defecto latente de Windows en los servidores de puerta de enlace de red de Exchange Online provocó una interrupción importante de Microsoft 365. El 24 de noviembre de 2026, Reuters informó de que Microsoft había declarado internamente un “Code Red” para rediseñar la prevención y la recuperación ante incidentes.

**También conocido como:** M365, Office 365

## Datos clave

- **Desarrollador:** Microsoft Corporation [1]
- **Canales de estado del servicio:** Centro de administración de Microsoft 365 (admin.microsoft.com), página pública de estado del servicio y @MSFT365status en X [2]
- **Identificadores de la interrupción de noviembre de 2026:** EX1550543 / MO1550821 (comenzó el 12 de noviembre de 2026; el impacto activo terminó el 13 de noviembre de 2026 a las 4:10 p. m.) (al 2026-11-25) [4]
- **Respuesta interna informada:** El 24 de noviembre de 2026, Reuters informó, citando memorandos internos, que Microsoft declaró un “Code Red” (al 2026-11-25) [5]

## Datos básicos

- **Nombre del producto:** Microsoft 365 [1]
- **Desarrollador:** Microsoft Corporation [1]
- **Servicios principales en la nube:** Exchange Online, Microsoft Teams, Office en la web, SharePoint Online, OneDrive para la Empresa, Copilot [2]
- **Infraestructura de mensajería:** Exchange Online (correo electrónico, calendario, contactos y tareas; integrado con Microsoft Entra ID) [3]
- **Portal de estado para administradores:** https://admin.microsoft.com (página Estado del servicio) [2]
- **Informe Post Incident de noviembre de 2026:** EX1550543 / MO1550821 (fechado el 20 de noviembre de 2026) [4]

## Visión general de la plataforma Microsoft 365

Microsoft 365 es una solución en la nube basada en suscripción, desarrollada por Microsoft para respaldar la comunicación, la colaboración y la productividad documental en las organizaciones.[1][2] Los servicios principales supervisados en Microsoft 365 incluyen Office en la web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive para la Empresa y Microsoft 365 Copilot.[2][4]

Exchange Online es el servicio de mensajería alojado de Microsoft 365. Ofrece correo electrónico, calendario, contactos y tareas en PC, navegadores web y dispositivos móviles, y se integra con Microsoft Entra ID para la administración de identidades y políticas.[3]

## Interrupción de Exchange Online de Microsoft 365 del 12 de noviembre de 2026

Microsoft 365 sufrió una interrupción generalizada del servicio a partir del 12 de noviembre de 2026, registrada con los identificadores de incidente EX1550543 y MO1550821.[4] Según una copia publicada de forma pública del Informe Post Incident de Microsoft del 20 de noviembre de 2026, un defecto latente de Windows específico de una configuración de Exchange Online (y que no está presente en las implementaciones estándar de Windows) hizo que los servidores de puerta de enlace de red de Microsoft 365 utilizados por Exchange Online dejaran de responder bajo carga.[4]

El informe indica que tres condiciones operativas combinadas expusieron el defecto: la reducción de la capacidad de producción por mantenimiento planificado, el traslado del tráfico de Microsoft Teams a las puertas de enlace de Exchange Online y el pico de tráfico en Norteamérica.[4] A continuación, la redistribución automática del tráfico extendió la carga a los servidores restantes en buen estado de todo el mundo. Esto alteró el acceso a los buzones de Exchange Online y las funciones dependientes en Copilot, Teams, SharePoint Online, OneDrive para la Empresa, Defender, Purview, Fabric, Intune, Planner, Power Apps, To Do, Power BI y Universal Print.[4]

Microsoft amplió la ventana de reintento de entrega de Exchange Online a 48 horas para que los mensajes en cola no se devolvieran como no entregables. La empresa confirmó que el impacto activo para los clientes terminó el 13 de noviembre a las 4:10 p. m. y publicó las últimas actualizaciones para clientes el 14 de noviembre a las 4:15 a. m.[4] Los elementos de remediación planificados en el informe apuntan al cuarto trimestre de 2026 (CY26 Q4) y al primer trimestre de 2027 (CY27 Q1). Incluyen aislar los grupos de puertas de enlace de red por carga de trabajo, limitar la conmutación por error de Teams a las regiones afectadas y ampliar las pruebas de carga máxima.[4]

## Informes de prensa sobre el “Code Red” de Microsoft 365

Microsoft 365 volvió a recibir atención el 24 y el 25 de noviembre de 2026, después de que Reuters informara, citando memorandos internos, que Microsoft había declarado un “Code Red” para rediseñar la forma en que previene y responde a las interrupciones graves.[5][7] Según la cobertura de la exclusiva de Reuters realizada por The Next Web y 9to5Mac, Jason Henderson, presidente de M365 Core, describió la interrupción como el incidente con mayor impacto para los clientes en la historia de Exchange Online. Afirmó que el “Code Red” convertía el esfuerzo en la máxima prioridad del equipo.[5][6]

La misma información citaba un memorando de Amanda Silver, vicepresidenta corporativa, que describía una “niebla de guerra” durante la respuesta al incidente. Los responsables intercambiaron más de 11 000 mensajes en 11 chats de Teams, mientras que los datos de diagnóstico permanecían en sistemas de seguimiento internos separados.[5] 9to5Mac también informó de que más del 80 por ciento de los servidores de puerta de enlace no respondían en el pico de carga y de que Microsoft trabaja para resolver los incidentes futuros en menos de una hora.[6] Microsoft no ha publicado los memorandos internos completos ni un recuento total de usuarios afectados.[5]

## Monitoreo del estado del servicio de Microsoft 365

Los administradores de Microsoft 365 pueden comprobar si un problema corresponde a un incidente de servicio conocido en la página Estado del servicio, dentro del centro de administración de Microsoft 365 en admin.microsoft.com.[2] La documentación de Microsoft indica que las cuentas asignadas a los roles de administrador de soporte técnico del servicio (Service Support admin) o de administrador de Helpdesk pueden ver las actualizaciones del estado del servicio directamente en el centro de administración.[2]

Si los usuarios o administradores no pueden iniciar sesión en el centro de administración de Microsoft 365 durante una interrupción, Microsoft les indica que consulten la página pública de estado del servicio para conocer los problemas de inicio de sesión conocidos. También les recomienda seguir a @MSFT365status en X para recibir actualizaciones de eventos seleccionados.[2]

## Preguntas frecuentes

### ¿Por qué Outlook, Teams y Copilot se vieron afectados al mismo tiempo durante la interrupción de Microsoft 365 del 12 de noviembre de 2026?

Según una copia pública del Informe Post Incident de Microsoft del 20 de noviembre de 2026 (EX1550543/MO1550821), un defecto latente de Windows provocó que los servidores de puerta de enlace de red de Exchange Online fallaran por la combinación de mantenimiento, el desvío del tráfico de Teams y la carga máxima en Norteamérica. Esto interrumpió Exchange Online y las funciones dependientes en Teams, Copilot, SharePoint, OneDrive y otros servicios de Microsoft 365. [4]

### ¿Dónde pueden consultar los usuarios y administradores el estado de las interrupciones de Microsoft 365?

Los administradores pueden ver la página Estado del servicio en el centro de administración de Microsoft 365 (admin.microsoft.com). Si no es posible acceder al centro de administración, Microsoft recomienda consultar su página pública de estado del servicio o @MSFT365status en X. [2]

### ¿Qué es el “Code Red” de Microsoft 365 informado en noviembre de 2026?

El 24 de noviembre de 2026, Reuters informó, citando memorandos internos, que Microsoft declaró un “Code Red”, un esfuerzo de ingeniería de máxima prioridad para mejorar la prevención de interrupciones, los diagnósticos y la velocidad de recuperación tras la interrupción de Exchange Online del 12 y 13 de noviembre de 2026. Los memorandos internos completos no se han publicado. [5][6][7]

### ¿Qué soluciones a largo plazo se enumeran en el Informe Post Incident de Microsoft del 20 de noviembre de 2026?

La copia pública del informe enumera acciones de ingeniería para el cuarto trimestre de 2026 (CY26 Q4) y el primer trimestre de 2027 (CY27 Q1). Entre ellas figuran aislar los grupos de capacidad de las puertas de enlace de red por carga de trabajo, limitar la conmutación por error de Teams a las regiones afectadas, corregir la cascada de tráfico entre regiones y ampliar las pruebas de carga máxima. [4]

## Frases citables

- Una copia pública alojada del Informe Post Incident de Microsoft del 20 de noviembre de 2026 (EX1550543/MO1550821) afirma que un defecto latente de Windows en los servidores de puerta de enlace de Exchange Online provocó la interrupción del 12 de noviembre de 2026, que afectó a Exchange Online y a los servicios dependientes de Microsoft 365. [4]
- Microsoft confirmó que el impacto activo para los clientes terminó el 13 de noviembre de 2026 a las 4:10 p. m. y publicó las últimas actualizaciones del incidente el 14 de noviembre de 2026 a las 4:15 a. m. [4]
- El 24 de noviembre de 2026, Reuters informó, citando memorandos internos, que Microsoft declaró un “Code Red” tras la interrupción. Microsoft no ha publicado los memorandos internos completos ni el número total de usuarios afectados. [5][6][7]
- Los administradores de Microsoft 365 pueden monitorear los incidentes de servicio conocidos mediante la página Estado del servicio del centro de administración de Microsoft 365 (admin.microsoft.com), la página pública de estado del servicio o @MSFT365status en X. [2]

## Fuentes

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (consultado 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (consultado 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (consultado 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). publicado 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (consultado 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. publicado 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (consultado 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. publicado 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (consultado 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). publicado 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (consultado 2026-11-25; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Microsoft 365." Versión cf6a959b, 2026-11-25. https://mimirwiki.com/es/wiki/microsoft-365

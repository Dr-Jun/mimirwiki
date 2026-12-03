---
title: "AWS AI Factories"
subtitle: "Infraestructura de IA dedicada, gestionada por AWS e instalada en los centros de datos de los clientes"
canonical_url: https://mimirwiki.com/es/wiki/aws-ai-factories
language: es
page_class: entity
revision_sha256: ef8dcd1dce60964b10654447a54ff37d1dad4afeb71698a75bc9d453d1b6663a
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/es/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/es/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/es/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  pt: https://mimirwiki.com/pt/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> AWS AI Factories instala hardware de IA dedicado y servicios de AWS totalmente gestionados en el centro de datos del cliente. El cliente aporta espacio, electricidad y refrigeración, y AWS opera los clústeres de AWS Trainium y de GPU de NVIDIA, la red y Amazon Bedrock. El 2 de diciembre de 2026, AWS incorporó los modelos Claude de Anthropic y de OpenAI para su uso en las instalaciones del cliente a través de Amazon Bedrock.

AWS AI Factories es un servicio de infraestructura gestionada de Amazon Web Services (AWS) que instala y opera recursos dedicados de cómputo, redes y almacenamiento de AWS, así como servicios de software de IA, en un centro de datos propio del cliente o en una instalación de colocación. Presentado el 2 de diciembre de 2025, el servicio utiliza el espacio físico, la electricidad y la refrigeración que aporta el cliente, mientras que AWS gestiona el hardware y los servicios conforme a los estándares operativos y de seguridad de las regiones de AWS. El 2 de diciembre de 2026, AWS anunció la disponibilidad de los modelos Claude de Anthropic y de los modelos de OpenAI en las instalaciones del cliente a través de Amazon Bedrock en AWS AI Factories. La inferencia, las instrucciones de entrada y las respuestas generadas permanecen en las instalaciones del cliente. Por separado, AWS y Anthropic presentaron Claude Managed Agents para Amazon Bedrock en versión preliminar pública en 14 regiones de AWS.

**También conocido como:** Amazon Web Services AI Factories, AI Factories

## Datos clave

- **Lanzamiento inicial:** 2025-12-02 [1]
- **Incorporación de Claude y OpenAI:** 2026-12-02 [2]
- **Plazo de instalación:** Entre 3 y 6 meses aproximadamente tras la entrega de las instalaciones a AWS (al 2026-12-03) [4]
- **Aislamiento de seguridad:** AWS Nitro v7 con acceso cero para operadores (Zero Operator Access) (al 2026-12-03) [6]
- **Modelo de precios:** Precio personalizado tras evaluar las necesidades de cada cliente (al 2026-12-03) [4]

## Datos básicos

- **Proveedor:** Amazon Web Services (AWS) [1]
- **Lugar de instalación:** Centros de datos propios del cliente o instalaciones de colocación [4]
- **Responsabilidad del cliente:** Espacio, electricidad y refrigeración del centro de datos [5]
- **Aceleradores de IA:** AWS Trainium (Trn3 y Trn4 UltraServers) y GPU de NVIDIA (P6/P7 UltraServers) (al 2026-12-03) [4]
- **Principales servicios de IA:** Amazon Bedrock, Amazon SageMaker AI [4]
- **Proveedores de modelos para uso en las instalaciones del cliente:** Anthropic (Claude) y OpenAI (la disponibilidad varía según la ubicación geográfica) (al 2026-12-03) [2]
- **Redes:** Elastic Fabric Adapter (EFA), NVLink y punto de presencia (PoP) privado de AWS Direct Connect [4]
- **Servicios de almacenamiento:** Amazon S3 Express One Zone, Amazon EBS, Amazon FSx para Lustre [4]
- **Acceso a la consola:** Consola de administración de AWS estándar y API de la región de AWS asociada [4]

## Descripción general y arquitectura de AWS AI Factories

AWS AI Factories es un servicio de infraestructura de IA dedicada que se instala en los centros de datos de los clientes. Amazon Web Services lo lanzó el 2 de diciembre de 2025 para empresas, sectores regulados y organismos del sector público con requisitos estrictos de residencia y soberanía de datos.[1][3] Los clientes aportan el espacio físico, la electricidad y la refrigeración en centros de datos propios o arrendados a un proveedor de colocación. AWS instala y gestiona todo el hardware y el software conforme a los acuerdos de nivel de servicio (SLA) específicos de cada servicio.[4][5][6]

Cada AWS AI Factory utiliza la misma arquitectura de cómputo, redes y almacenamiento que AWS diseñó e implementó en sus regiones públicas. En las cuentas de AWS de clientes autorizados, figura junto a las zonas de disponibilidad y se puede acceder a ella mediante la consola de administración de AWS estándar y las API de la región asociada.[4] Entre los aceleradores de IA compatibles que figuran en las preguntas frecuentes de AWS se incluyen [AWS Trainium](https://mimirwiki.com/es/wiki/aws-trainium) (`Trn3 UltraServers` y `Trn4 UltraServers`) y las GPU de [NVIDIA](https://mimirwiki.com/es/wiki/nvidia) (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers` y `P7-VeraRubin UltraServers`). También se admiten las familias de instancias de Amazon EC2 de uso general (`M`), optimizadas para cómputo (`C`), memoria (`R`) y almacenamiento (`I`).[4]

La conectividad se basa en una red sin bloqueo de escala de petabits con Elastic Fabric Adapter (EFA), NVLink, un punto de presencia (PoP) privado de AWS Direct Connect dentro de las instalaciones para la conectividad local y enlaces de la red global de AWS con la región asociada.[3][4] El almacenamiento incluye buckets de directorio de Amazon S3 Express One Zone, Amazon FSx para Lustre y Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] Los clientes pueden ejecutar Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise y NVIDIA Run:ai en implementaciones para un solo cliente con varias cuentas o en implementaciones compartidas por varias organizaciones de una comunidad de confianza.[4]

## Ampliación de los modelos disponibles en las instalaciones del cliente en diciembre de 2026

El 2 de diciembre de 2026, durante AWS re:Invent, AWS anunció que AWS AI Factories ofrecía los modelos [Claude](https://mimirwiki.com/es/wiki/claude) de [Anthropic](https://mimirwiki.com/es/wiki/anthropic) y los modelos de [OpenAI](https://mimirwiki.com/es/wiki/openai) en las instalaciones del cliente a través de Amazon Bedrock.[2][8] En esta modalidad, la inferencia se ejecuta íntegramente en los aceleradores del centro de datos del cliente y utiliza las mismas API de Amazon Bedrock que están disponibles en las regiones de AWS. Las instrucciones de entrada y las respuestas generadas permanecen dentro del perímetro de seguridad del cliente.[2][5][6]

Según los anuncios de Amazon y Anthropic, las familias de modelos Claude compatibles con AWS AI Factories incluyen [Claude Opus](https://mimirwiki.com/es/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku y [Claude Fable](https://mimirwiki.com/es/wiki/claude-fable-5-2). La disponibilidad de Claude Fable y del conjunto de modelos varía según la ubicación geográfica y los territorios autorizados.[2][5][6] Las organizaciones también pueden conectar las herramientas cliente de Anthropic, entre ellas Claude Code, Claude Cowork y la interfaz de chat de Claude, a los puntos de conexión de Amazon Bedrock que se ejecutan en su AWS AI Factory.[6]

AWS y Anthropic señalaron que ni AWS ni los proveedores externos de modelos acceden al contenido de los clientes ni utilizan sus datos para entrenar modelos.[4][6] AWS Nitro v7 refuerza el aislamiento de seguridad al proporcionar acceso cero para operadores (Zero Operator Access) en AWS Trainium y las GPU de NVIDIA. Amazon Bedrock aplica el mismo principio durante la inferencia.[6][8] Anthropic indicó que los clientes y AWS acuerdan los requisitos de nacionalidad y habilitación de seguridad de los operadores. También señaló que Enterprise Frontier Safeguards de Anthropic, en fase beta pública, está disponible para estas implementaciones.[5] Amazon y Anthropic mencionaron a Akbank (Turquía), Forlex (Brasil) y Petrobras (Brasil) entre las organizaciones que evalúan o planifican implementar AWS AI Factories. La página del producto de AWS también menciona a HUMAIN.[3][5][6]

## Comparación entre AWS AI Factories y Claude Managed Agents para Amazon Bedrock

Junto con el anuncio del 2 de diciembre de 2026 sobre AWS AI Factories en las instalaciones del cliente, AWS y Anthropic presentaron **Claude Managed Agents para Amazon Bedrock**, un servicio independiente en versión preliminar pública con un entorno de implementación y un alcance propios.[6][7] AWS publicó el anuncio de la versión preliminar el 1 de diciembre de 2026. Amazon y Anthropic destacaron ambos lanzamientos el 2 de diciembre de 2026.[5][6][7]

| Aspecto | AWS AI Factories (Claude a través de Bedrock) | Claude Managed Agents para Amazon Bedrock |
| --- | --- | --- |
| Oferta principal | Hardware y servicios de IA dedicados, gestionados por AWS en el centro de datos del cliente | Entorno gestionado de ejecución de agentes, ajustado por Anthropic y operado por AWS |
| Entorno de ejecución | Centro de datos propio del cliente o instalación de colocación | Regiones públicas de AWS (14 regiones al inicio de la versión preliminar) |
| Estado al 3 de diciembre de 2026 | Disponible en ubicaciones geográficas autorizadas, previa evaluación del cliente | Versión preliminar pública |
| Estructura de precios | Condiciones comerciales personalizadas para la infraestructura y los modelos | Sin cargo adicional por Managed Agents. Se paga por el uso de los modelos Claude y de los recursos de AWS |
| Gobernanza y aislamiento | AWS Nitro v7 con acceso cero para operadores. Las instrucciones de entrada y las respuestas generadas permanecen en las instalaciones del cliente | Memoria y sesiones de los agentes en Bedrock. Herramientas y código en la cuenta de AWS del cliente. IAM, CloudTrail y CloudWatch |

Con Claude Managed Agents para Amazon Bedrock, los desarrolladores definen agentes autónomos de ejecución prolongada que planifican, escriben y ejecutan código, invocan herramientas y conservan la memoria de la sesión entre tareas. Los datos se cifran en reposo y no se comparten con Anthropic.[6][7] AWS AI Factories instala el hardware de cómputo en las instalaciones del cliente. Claude Managed Agents opera en 14 regiones de AWS en América del Norte, América del Sur, Europa y Asia-Pacífico.[7]

## Plazo de instalación, precios y alcance actual de AWS AI Factories

La instalación de una AWS AI Factory comienza con la colaboración entre el cliente y un equipo de cuentas de AWS para definir los requisitos, evaluar si las instalaciones están preparadas, acondicionar el centro de datos y determinar la configuración del hardware.[4] AWS estima que la instalación tarda entre 3 y 6 meses aproximadamente desde que el centro de datos del cliente está listo y se entrega a AWS. El plazo depende de la complejidad de la configuración y de la disponibilidad de los componentes.[4] Los clientes pueden ampliar la capacidad con el tiempo, incorporar aceleradores de generaciones más recientes de EC2 y reservar recursos de cómputo mediante las reservas de capacidad de Amazon EC2.[4]

AWS no publica un tarifario estándar para AWS AI Factories. Según AWS, tras una evaluación inicial conjunta, el precio se ajusta a cada implementación en función de la ubicación, la escala, los aceleradores y servicios seleccionados y la infraestructura existente en las instalaciones.[4] Para los modelos Claude y de OpenAI en AWS AI Factories también se fijan precios personalizados según los modelos seleccionados y el uso, a través de los equipos de cuentas de Anthropic, OpenAI o AWS.[4] Al 3 de diciembre de 2026, no se habían hecho públicas la lista completa de países y zonas geográficas autorizados, las variantes exactas de los modelos de OpenAI compatibles con el uso en las instalaciones del cliente, las condiciones contractuales de cada cliente ni las combinaciones de componentes de hardware.[2][4][5]

## Preguntas frecuentes

### ¿Dónde se ejecuta la inferencia al usar Claude en AWS AI Factories?

La inferencia se ejecuta íntegramente en aceleradores dedicados, gestionados por AWS e instalados en un centro de datos propio del cliente o en una instalación de colocación. Los datos del cliente, incluidas las instrucciones de entrada y las respuestas generadas, permanecen dentro de su perímetro físico y de seguridad. [2][5][6]

### ¿En qué se diferencia AWS AI Factories de Claude Managed Agents para Amazon Bedrock?

AWS AI Factories instala infraestructura física de IA dedicada y Amazon Bedrock en el centro de datos del cliente. Claude Managed Agents para Amazon Bedrock es un servicio independiente en la nube, en versión preliminar pública, que opera en 14 regiones de AWS y permite ejecutar agentes autónomos de Claude de larga duración. [6][7]

### ¿Pueden los operadores de AWS o los proveedores de modelos acceder a los datos del cliente en AWS AI Factories?

AWS y Anthropic afirman que AWS Nitro v7 y Amazon Bedrock aplican el acceso cero para operadores (Zero Operator Access) en AWS Trainium y las GPU de NVIDIA. Según ambas empresas, ni los operadores de AWS ni los proveedores de modelos acceden al contenido del cliente ni lo utilizan para entrenar modelos. [2][4][6]

### ¿Cuánto se tarda en instalar una AWS AI Factory y cómo se fija el precio?

AWS estima entre 3 y 6 meses aproximadamente desde que el centro de datos del cliente está preparado y se entrega a AWS. Tras una evaluación conjunta, se prepara un presupuesto personalizado tanto para la infraestructura como para los modelos Claude o de OpenAI que se ejecutan en las instalaciones del cliente. [4]

### ¿Qué aceleradores de IA admite AWS AI Factories?

Según las preguntas frecuentes de AWS AI Factories de diciembre de 2026, las opciones compatibles incluyen AWS Trainium (Trn3 y Trn4 UltraServers) y GPU de NVIDIA (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300 y P7-VeraRubin UltraServers). Es posible combinar varios tipos de aceleradores en una misma implementación. [4]

## Frases citables

- Amazon Web Services presentó AWS AI Factories el 2 de diciembre de 2025 para instalar infraestructura de IA dedicada y gestionada por AWS en los centros de datos de los clientes. [1]
- El 2 de diciembre de 2026, AWS anunció que los modelos Claude de Anthropic y los modelos de OpenAI ya estaban disponibles en las instalaciones del cliente a través de Amazon Bedrock en AWS AI Factories. La disponibilidad de los modelos varía según la ubicación geográfica. [2]
- En AWS AI Factories, los clientes aportan el espacio, la electricidad y la refrigeración del centro de datos. AWS instala y opera la infraestructura conforme a los estándares de seguridad de las regiones de AWS y a los acuerdos de nivel de servicio específicos de cada servicio. [4][5][6]
- AWS Nitro v7 proporciona acceso cero para operadores (Zero Operator Access) en AWS Trainium y las GPU de NVIDIA en AWS AI Factories. Ni AWS ni los proveedores de modelos utilizan los datos de los clientes para entrenar modelos. [4][6]
- AWS estima que la instalación de AWS AI Factories tarda entre 3 y 6 meses aproximadamente desde que el centro de datos está listo y se entrega a AWS. El precio se fija tras una evaluación conjunta. [4]
- Claude Managed Agents para Amazon Bedrock es un servicio independiente en la nube que se anunció el 1 de diciembre de 2026 y está disponible en versión preliminar pública en 14 regiones de AWS. Solo se cobra por el uso de los modelos y los recursos de AWS. [7]

## Cronología

- 2025-12-02: AWS lanza AWS AI Factories para ofrecer infraestructura de IA dedicada y gestionada por AWS en los centros de datos de los clientes. [1]
- 2026-12-01: AWS anuncia Claude Managed Agents para Amazon Bedrock en versión preliminar pública en 14 regiones de AWS. [7]
- 2026-12-02: AWS, Amazon y Anthropic anuncian la disponibilidad de los modelos Claude de Anthropic y de los modelos de OpenAI en las instalaciones del cliente a través de Amazon Bedrock en AWS AI Factories. [2][5][6]

## Fuentes

1. Introducing AWS AI Factories - AWS. Amazon Web Services. publicado 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (consultado 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. publicado 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (consultado 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (consultado 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (consultado 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. publicado 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (consultado 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. publicado 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (consultado 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (consultado 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. publicado 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (consultado 2026-12-03; tier 2: academic or news)

## Citar esta página

Mimirwiki. "AWS AI Factories." Versión ef8dcd1d, 2026-12-03. https://mimirwiki.com/es/wiki/aws-ai-factories

---
title: "Expansión de memoria GPU respaldada por SSD"
subtitle: "Arquitectura que amplía el espacio de memoria GPU efectivo más allá de la HBM mediante SSD NVMe de alta velocidad y software de acceso a datos de grano fino"
canonical_url: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
language: es
page_class: concept
revision_sha256: 24ebaccb056f9436c7dad061cb047de28acffa831c9c129b9172b7f0ba86334b
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  pt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# Expansión de memoria GPU respaldada por SSD

> La expansión de memoria GPU respaldada por SSD amplía la memoria GPU efectiva más allá de la memoria de gran ancho de banda (HBM), al permitir que las GPU accedan a datos de grano fino almacenados en SSD NVMe de alta velocidad. A finales de noviembre de 2026, Kioxia y NVIDIA demostraron una prueba de concepto con un rack NVIDIA GB200 NVL72, 144 SSD Kioxia XD8 de 7,68 TB (aproximadamente 1,1 PB de capacidad SSD bruta) y el software NVIDIA SCADA, orientado a 2 billones de vectores.

La expansión de memoria GPU respaldada por SSD es una arquitectura de almacenamiento y memoria para centros de datos que coloca grandes conjuntos de datos de IA en unidades de estado sólido (SSD) NVMe de alta velocidad, a las que las GPU acceden directamente, para ampliar el espacio de memoria efectivo más allá de los límites de la memoria de gran ancho de banda (HBM) sin reemplazar la HBM. En anuncios regionales del 25 al 27 de noviembre de 2026 (Norteamérica, Japón y Europa), Kioxia y NVIDIA dieron a conocer una prueba de concepto (PoC) a escala de rack que utiliza un rack NVIDIA GB200 NVL72 (18 nodos de servidor), 144 SSD NVMe Kioxia XD8 Series de 7,68 TB en formato E1.S, con una capacidad bruta de almacenamiento SSD de aproximadamente 1,1 PB en total, y el software NVIDIA SCADA (Scaled Accelerated Data Access), que admite acceso de grano fino de 512 bytes para apuntar a una base de datos de 2 billones de vectores.

**También conocido como:** Memoria GPU respaldada por SSD, Ampliación de memoria GPU basada en SSD

## Datos clave

- **Plataforma de rack de la PoC:** NVIDIA GB200 NVL72 (18 nodos de servidor) (al 2026-11-26) [1]
- **Capacidad bruta de almacenamiento SSD:** Aproximadamente 1,1 PB (144 x SSD NVMe Kioxia XD8 de 7,68 TB E1.S) (al 2026-11-26) [1]
- **Capa de software y granularidad:** NVIDIA SCADA (Scaled Accelerated Data Access); acceso de grano fino de 512 bytes (al 2026-11-27) [5]
- **Escala objetivo declarada por el proveedor:** Procesamiento potencial de una base de datos de 2 billones de vectores (al 2026-11-26) [1]

## Datos básicos

- **Tipo de arquitectura:** Nivel de memoria GPU efectiva ampliado mediante SSD NVMe [1]
- **Empresas colaboradoras:** Kioxia Corporation y NVIDIA [1]
- **Sistema de rack:** NVIDIA GB200 NVL72 (18 nodos de servidor) [4]
- **Hardware SSD:** 144 SSD NVMe Kioxia XD8 Series de 7,68 TB en formato EDSFF E1.S (~1,1 PB de capacidad bruta) [6]
- **Marco de software:** NVIDIA SCADA (Scaled Accelerated Data Access) / iniciativa Storage-Next [1]
- **Papel respecto a la HBM:** Complementa los límites de capacidad de la HBM; no reemplaza la HBM instalada [5]

## Por qué los sistemas de IA amplían la memoria GPU más allá de la HBM

Los servidores de IA modernos combinan GPU con memoria de gran ancho de banda (HBM), cuya capacidad física limita cuántos datos puede mantener un rack directamente en memoria.[1][5] A medida que crecen los conjuntos de datos de IA y las bases de datos vectoriales, procesarlos solo con HBM obliga a dividir las cargas de trabajo en fragmentos más pequeños y a moverlos repetidamente entre la memoria GPU y capas de almacenamiento más lentas.[1]

La expansión de memoria GPU respaldada por SSD aborda este cuello de botella al acoplar SSD NVMe empresariales de alta densidad con software de acceso a datos de grano fino para GPU, de modo que los SSD puedan absorber las partes del conjunto de datos de trabajo que requieren más capacidad, mientras la HBM sigue atendiendo las necesidades de memoria de cómputo ultrarrápida.[1][5]

## Qué significa la cifra de 1,1 PB en la prueba de concepto Kioxia-NVIDIA de noviembre de 2026

Entre el 25 y el 27 de noviembre de 2026, Kioxia publicó comunicados regionales en Norteamérica (25 de noviembre), Japón (26 de noviembre) y Europa (27 de noviembre), en los que detallaba una única colaboración conjunta de prueba de concepto con NVIDIA bajo la iniciativa Storage-Next de NVIDIA.[1][2][3]

| Componente de la PoC | Especificación | Distinción importante |
| --- | --- | --- |
| Arquitectura de rack | NVIDIA GB200 NVL72 (18 nodos de servidor) | Plataforma de servidores de IA a escala de rack |
| Matriz de SSD | 144 x SSD NVMe Kioxia XD8 Series de 7,68 TB E1.S | ~1,1 PB es capacidad bruta de almacenamiento SSD, no HBM instalada |
| Software de acceso | NVIDIA SCADA (Scaled Accelerated Data Access) | Admite solicitudes de datos de grano fino de 512 bytes |
| Carga de trabajo objetivo | Base de datos de 2 billones de vectores | Escala de procesamiento potencial declarada por el proveedor |

La cifra de capacidad de ~1,1 PB representa la capacidad bruta agregada de almacenamiento de 144 SSD NVMe EDSFF E1.S (diseñados según las especificaciones OCP Datacenter NVMe SSD, de hasta 7,68 TB por unidad), y no la capacidad de HBM instalada.[1][5][6]

## NVIDIA SCADA y acceso de GPU de grano fino de 512 bytes

Las rutas de almacenamiento tradicionales recuperan bloques grandes que desperdician ancho de banda cuando las cargas de trabajo de IA solo necesitan registros diminutos.[5] Según los informes de Kioxia y TrendForce, la biblioteca Scaled Accelerated Data Access (SCADA) de NVIDIA permite que las GPU soliciten datos directamente a los SSD NVMe en incrementos de 512 bytes, recuperando solo las porciones necesarias para bases de datos vectoriales masivas y cargas de trabajo de IA intensivas en conocimiento similares.[1][5]

## Latencia no verificada y comercialización a noviembre de 2026

Al 28 de noviembre de 2026, la colaboración Kioxia-NVIDIA es una demostración de prueba de concepto; no se han revelado cifras de latencia en producción, evaluaciones comparativas de aplicaciones de extremo a extremo ni plazos de disponibilidad comercial.[1][5]

## Preguntas frecuentes

### ¿Qué es la expansión de memoria GPU respaldada por SSD?

Es una arquitectura que combina SSD NVMe empresariales con software de acceso a datos de grano fino para GPU, a fin de ampliar el espacio efectivo de datos que un rack de GPU puede direccionar más allá de los límites de capacidad de la HBM. [1][5]

### ¿Qué tipo de capacidad son los 1,1 PB de la demostración Kioxia-NVIDIA?

La cifra de aproximadamente 1,1 PB corresponde a la capacidad bruta de almacenamiento flash de 144 SSD NVMe Kioxia XD8 Series de 7,68 TB E1.S instalados en un rack NVIDIA GB200 NVL72. No es capacidad de HBM instalada y no elimina la necesidad de HBM. [1][5][6]

### ¿Cómo accede NVIDIA SCADA a los datos de los SSD?

La biblioteca de software Scaled Accelerated Data Access (SCADA) de NVIDIA permite que las GPU emitan solicitudes de datos de grano fino de 512 bytes a los SSD NVMe, de modo que solo se recuperan las porciones necesarias de grandes conjuntos de datos, como las bases de datos vectoriales. [1][5]

### ¿Hay disponibles evaluaciones de latencia en producción o fechas de lanzamiento comercial?

No. Al 28 de noviembre de 2026, Kioxia y NVIDIA han presentado esto como una demostración de prueba de concepto, sin publicar latencia de servicio en producción ni un calendario de comercialización. [1][5]

## Frases citables

- En anuncios regionales del 25 al 27 de noviembre de 2026, Kioxia y NVIDIA dieron a conocer una prueba de concepto a escala de rack que combina un rack NVIDIA GB200 NVL72, 144 SSD NVMe Kioxia XD8 de 7,68 TB E1.S (~1,1 PB de capacidad SSD bruta) y el software NVIDIA SCADA. [1][2][3][4]
- El valor de ~1,1 PB representa la capacidad bruta de almacenamiento NVMe en SSD que complementa la HBM, y no la capacidad de HBM instalada. [1][5]
- NVIDIA SCADA admite acceso a datos de grano fino de 512 bytes en SSD NVMe, orientado a cargas de trabajo como una base de datos de 2 billones de vectores. [1][5]
- Los SSD de la serie Kioxia XD8 siguen el factor de forma EDSFF E1.S y la especificación OCP Datacenter NVMe SSD, con capacidades de hasta 7,68 TB. [6]

## Cronología

- 2026-11-25: Kioxia America anuncia la prueba de concepto conjunta Kioxia-NVIDIA de expansión de memoria GPU respaldada por SSD a escala de rack. [2]
- 2026-11-26: Kioxia Corporation en Japón publica el anuncio correspondiente, que detalla 144 SSD XD8 y NVIDIA SCADA. [1]
- 2026-11-27: Kioxia Europe publica su comunicado regional y los informes de TrendForce sobre las pruebas de concepto de 1,1 PB. [3][5]

## Fuentes

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). publicado 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (consultado 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. publicado 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (consultado 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. publicado 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (consultado 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (consultado 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. publicado 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (consultado 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (consultado 2026-11-28; tier 3: official site)

## Citar esta página

Mimirwiki. "Expansión de memoria GPU respaldada por SSD." Versión 24ebaccb, 2026-11-28. https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory

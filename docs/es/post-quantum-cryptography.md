---
title: "Criptografía poscuántica"
subtitle: "Algoritmos criptográficos diseñados para resistir ataques de computadoras convencionales y de futuras computadoras cuánticas"
canonical_url: https://mimirwiki.com/es/wiki/post-quantum-cryptography
language: es
page_class: concept
revision_sha256: a5d3c2b1c2db3e531286b6c4a40322bf229236778be4e74a0dd50282f5de7d9f
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/es/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/es/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/es/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# Criptografía poscuántica

> La criptografía poscuántica (PQC) comprende algoritmos de cifrado y firma digital diseñados para resistir ataques de computadoras convencionales y de futuras computadoras cuánticas a gran escala. El NIST finalizó sus principales normas (ML-KEM, ML-DSA y SLH-DSA) en agosto de 2024 y prevé declarar obsoletos en sus normas los algoritmos vulnerables a ataques cuánticos a más tardar en 2035. En diciembre de 2026, organismos estadounidenses y grandes empresas tecnológicas instaron a acelerar la migración.

La criptografía poscuántica (PQC, por sus siglas en inglés) es una clase de algoritmos criptográficos diseñados para proteger la información electrónica frente a ataques de computadoras convencionales y de futuras computadoras cuánticas a gran escala. Comprende mecanismos de encapsulación de claves para establecer claves secretas compartidas y esquemas de firma digital para autenticar los datos y a los firmantes. El Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST) publicó sus tres primeras normas definitivas de PQC, FIPS 203, FIPS 204 y FIPS 205, el 13 de agosto de 2024 y publicó sus orientaciones para la transición en el informe NIST IR 8547 en octubre de 2026.

**También conocido como:** PQC, Criptografía resistente a ataques cuánticos

## Datos clave

- **Primeras normas definitivas del NIST:** FIPS 203, FIPS 204 y FIPS 205 (13 de agosto de 2024) [1]
- **Informe del NIST sobre la transición:** NIST IR 8547 (octubre de 2026) [2]
- **Plazo del NIST para declarar obsoletos los algoritmos vulnerables:** A más tardar en 2035 (antes para los sistemas de alto riesgo) [1]
- **Funciones principales:** Encapsulación de claves y firmas digitales [1]

## Datos básicos

- **Sigla:** PQC [1]
- **Categoría:** Criptografía de clave pública [3]
- **Organismo de normalización:** Instituto Nacional de Estándares y Tecnología (NIST) [1]
- **Norma de encapsulación de claves:** FIPS 203 (ML-KEM) [3]
- **Norma de firma basada en retículos:** FIPS 204 (ML-DSA) [4]
- **Norma de firma basada en funciones hash:** FIPS 205 (SLH-DSA) [5]
- **Orientaciones para la transición:** NIST IR 8547 (octubre de 2026) [2]
- **Referencias de política pública de Estados Unidos:** Orden Ejecutiva 14412 y memorando M-26-15 de la OMB [2]
- **Modelo de amenazas:** Computadoras clásicas y futuras computadoras cuánticas, así como la recopilación de datos cifrados para descifrarlos más adelante [8]

## Panorama de la criptografía poscuántica y su modelo de amenazas

La criptografía poscuántica (PQC) aborda el riesgo de que futuras computadoras cuánticas a gran escala puedan quebrantar la seguridad de sistemas de criptografía de clave pública ampliamente utilizados, entre ellos RSA y la criptografía de curva elíptica.[1][9] Las computadoras convencionales procesan bits binarios, mientras que las cuánticas utilizan bits cuánticos (cúbits), que podrían acelerar los ataques contra esquemas de cifrado tradicionales utilizados en la banca, la administración pública, las comunicaciones y la infraestructura tecnológica.[8]

Los organismos de seguridad también destacan la amenaza de «recopilar ahora y descifrar después» (Harvest Now, Decrypt Later), en la que los atacantes recopilan datos cifrados en el presente con la intención de descifrarlos cuando dispongan de capacidad de cómputo o de algoritmos suficientes.[8] En respuesta, el NIST coordina una iniciativa internacional de normalización de varios años con la industria, el ámbito académico y los gobiernos para sustituir los algoritmos vulnerables a ataques cuánticos en productos, servicios y protocolos.[1]

## Normas del NIST sobre criptografía poscuántica

El 13 de agosto de 2024, el NIST publicó tres normas federales definitivas de procesamiento de información (FIPS, por sus siglas en inglés) que sirven de base para la mayoría de las implementaciones previstas de criptografía poscuántica.[1] El NIST sigue evaluando otros algoritmos candidatos como opciones de respaldo o alternativas e insta a las organizaciones a comenzar a implementar las normas definitivas.[1]

| Norma | Algoritmo | Tipo | Fundamento o conjuntos de parámetros | Fecha de publicación |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | Mecanismo de encapsulación de claves | Aprendizaje con errores sobre módulos (Module Learning with Errors): ML-KEM-512, ML-KEM-768 y ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | Firma digital | Algoritmos de firma basados en retículos de módulos | 2024-08-13 |
| FIPS 205 | SLH-DSA | Firma digital | Firma sin estado basada en funciones hash, derivada de SPHINCS+ | 2024-08-13 |

FIPS 203 especifica ML-KEM para que dos partes puedan establecer una clave secreta compartida a través de un canal público y utilizarla para el cifrado y la autenticación con clave simétrica.[3] FIPS 204 (ML-DSA) y FIPS 205 (SLH-DSA) especifican algoritmos de firma digital que permiten detectar modificaciones no autorizadas de los datos, autenticar a los firmantes y garantizar el no repudio.[4][5]

## Migración a la criptografía poscuántica e informe NIST IR 8547

En octubre de 2026, el NIST publicó el informe definitivo NIST IR 8547, *Transición a las normas de criptografía poscuántica* (*Transition to Post-Quantum Cryptography Standards*), que detalla cómo prevé pasar de los algoritmos criptográficos vulnerables a ataques cuánticos a normas resistentes a dichos ataques.[2] El informe respalda la Orden Ejecutiva 14412 y el memorando M-26-15 de la Oficina de Administración y Presupuesto de Estados Unidos (OMB), que ordenan a los organismos federales del país dar prioridad a la migración de sus sistemas más sensibles a la PQC.[2]

Según el calendario de transición del informe NIST IR 8547, el NIST prevé declarar obsoletos los algoritmos vulnerables a ataques cuánticos y retirarlos de sus normas a más tardar en 2035. Los sistemas de alto riesgo migrarán mucho antes.[1] El Centro Nacional de Excelencia en Ciberseguridad (NCCoE) del NIST dirige un proyecto de migración a la criptografía poscuántica para mostrar el funcionamiento de las herramientas de identificación, facilitar la interoperabilidad y publicar orientaciones para la migración.[1]

## Orientaciones del Gobierno de Estados Unidos de diciembre de 2026 y respuesta de la industria

A principios de diciembre de 2026, la migración a la criptografía poscuántica cobró mayor atención después de que la Agencia de Seguridad Nacional de Estados Unidos (NSA) instara a las organizaciones a acelerar la transición a protecciones criptográficas más sólidas y recomendara aislar y vigilar los sistemas que no pudieran corregirse de inmediato.[8][9] El 2 de diciembre de 2026, la Casa Blanca publicó una declaración conjunta sobre los avances recientes en criptografía y ciberseguridad. CBS News y TIME informaron de que, en otra declaración conjunta, la NSA, la Oficina del Director Nacional de Ciberseguridad (ONCD) y la Agencia de Seguridad de Infraestructura y Ciberseguridad (CISA) consideraron que los avances recientes en inteligencia artificial (IA) no suponían una amenaza inmediata y generalizada para los sistemas criptográficos en uso.[7][8][9]

El 2 de diciembre de 2026, ocho grandes empresas tecnológicas (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle) emitieron una declaración conjunta en la que expresaron su firme apoyo a las orientaciones del Gobierno de Estados Unidos que instaban a las organizaciones a adoptar las normas de PQC del NIST y acelerar la migración en todo internet.[6] Tras las advertencias, el director ejecutivo de Cloudflare, Matthew Prince, escribió que RSA y la criptografía de curva elíptica podrían verse expuestos a riesgos y anunció que Cloudflare adelantaría a 2027 su transición a la criptografía poscuántica. Por su parte, CISA publicó una guía de coordinación para proteger la infraestructura crítica.[9]

Al 4 de diciembre de 2026, seguían sin divulgarse los detalles de las investigaciones no públicas que se hubieran citado como fundamento de las advertencias, así como las fechas efectivas de finalización de la migración de cada organización.[8][9]

## Preguntas frecuentes

### ¿Qué es la criptografía poscuántica?

La criptografía poscuántica (PQC) es un conjunto de algoritmos criptográficos de clave pública diseñados para proteger los datos y las firmas digitales frente a ataques de computadoras convencionales y de futuras computadoras cuánticas a gran escala. [1][8]

### ¿Qué normas de criptografía poscuántica ha finalizado el NIST?

El 13 de agosto de 2024, el NIST finalizó FIPS 203 (ML-KEM para encapsulación de claves), FIPS 204 (ML-DSA para firmas digitales basadas en retículos de módulos) y FIPS 205 (SLH-DSA para firmas digitales sin estado basadas en funciones hash). [1][3][4][5]

### ¿Cuándo prevé el NIST retirar los algoritmos vulnerables a ataques cuánticos?

Según el calendario de transición del informe NIST IR 8547, el NIST prevé declarar obsoletos los algoritmos vulnerables a ataques cuánticos y retirarlos de sus normas a más tardar en 2035. Los sistemas de alto riesgo harán la transición antes. [1][2]

### ¿Afirmaron los organismos de Estados Unidos en diciembre de 2026 que la IA ya había vulnerado el cifrado en uso?

No. La NSA instó a acelerar la migración a protecciones poscuánticas. En otra declaración conjunta, la NSA, la ONCD y CISA afirmaron que los avances recientes en IA no suponían una amenaza inmediata y generalizada para los sistemas criptográficos en uso. [7][8][9]

### ¿Qué empresas tecnológicas suscribieron la declaración conjunta sobre PQC del 2 de diciembre de 2026?

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle emitieron la declaración conjunta del 2 de diciembre de 2026 en apoyo de las orientaciones del Gobierno de Estados Unidos para acelerar la migración a las normas de PQC del NIST. [6]

## Frases citables

- El NIST publicó sus tres primeras normas definitivas de criptografía poscuántica, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) y FIPS 205 (SLH-DSA), el 13 de agosto de 2024. [1][3][4][5]
- FIPS 203 define tres conjuntos de parámetros para ML-KEM: ML-KEM-512, ML-KEM-768 y ML-KEM-1024. [3]
- Según el informe NIST IR 8547, publicado en octubre de 2026, el NIST prevé declarar obsoletos los algoritmos vulnerables a ataques cuánticos y retirarlos de sus normas a más tardar en 2035. [1][2]
- El 2 de diciembre de 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle emitieron una declaración conjunta en apoyo de una migración acelerada a las normas de PQC del NIST. [6]
- En una declaración conjunta, la NSA, la ONCD y CISA afirmaron que los avances recientes en IA no suponían una amenaza inmediata y generalizada para los sistemas criptográficos. [7][8][9]

## Cronología

- 2023-08-24: El NIST publica los borradores de FIPS 203, FIPS 204 y FIPS 205 para consulta pública. [3][4][5]
- 2024-08-13: El NIST finaliza sus principales normas de PQC: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) y FIPS 205 (SLH-DSA). [1][3][4][5]
- 2026-10: El NIST publica el informe definitivo IR 8547, que describe la transición a las normas de criptografía poscuántica. [2]
- 2026-12-02: La Casa Blanca publica una declaración conjunta sobre los avances en criptografía y ocho empresas tecnológicas emiten una declaración conjunta en apoyo de una migración acelerada a las normas de PQC del NIST. [6][7]
- 2026-12-03: CBS News y TIME informan sobre la advertencia de la NSA, la evaluación independiente de la ONCD, la NSA y CISA, y el objetivo de Cloudflare de completar su transición a la PQC en 2027. [8][9]

## Fuentes

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (consultado 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. publicado 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (consultado 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. publicado 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (consultado 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. publicado 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (consultado 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. publicado 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (consultado 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. publicado 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (consultado 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publicado 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (consultado 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. publicado 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (consultado 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. publicado 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (consultado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Criptografía poscuántica." Versión a5d3c2b1, 2026-12-04. https://mimirwiki.com/es/wiki/post-quantum-cryptography

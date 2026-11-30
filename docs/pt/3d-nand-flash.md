---
title: "Memória flash NAND 3D"
subtitle: "Arquitetura de memória flash não volátil que empilha células verticalmente para aumentar a densidade de armazenamento"
canonical_url: https://mimirwiki.com/pt/wiki/3d-nand-flash
language: pt
page_class: concept
revision_sha256: 4f145b7bf08e83c88cb5355176716570ee790681c26d826d2518c194f632dd9f
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/pt/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/pt/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# Memória flash NAND 3D

> A memória flash NAND 3D é uma tecnologia não volátil que empilha células verticalmente para aumentar a densidade de armazenamento por unidade de área. Os SSDs cliente QLC de 321 camadas da SK hynix (1 TB e 2 TB) são produtos comerciais. O programa preliminar da ISSCC 2027 lista trabalhos de pesquisa sobre NAND de 375 camadas da SK hynix, de 5XX camadas da Samsung e PLC de 240 camadas da Solidigm.

A memória flash NAND 3D é uma arquitetura de memória semicondutora não volátil que empilha células em dezenas a centenas de camadas verticais, em vez de depender apenas da redução das dimensões laterais das células. Grandes fabricantes, como Samsung Electronics, SK hynix, KIOXIA e Solidigm, combinam o empilhamento vertical com esquemas de codificação de vários bits por célula, como TLC (3 bits por célula), QLC (4 bits por célula) e PLC (5 bits por célula), para aumentar a densidade de bits em unidades de estado sólido (SSDs) destinadas a dispositivos clientes e a centros de dados de IA. Até 30 de novembro de 2026, a atividade do setor abrangia tanto o fornecimento comercial, como o dos SSDs cliente QLC de 321 camadas da SK hynix, quanto os trabalhos de pesquisa listados no programa preliminar da ISSCC 2027.

**Também conhecido como:** 3D NAND, V-NAND, BiCS FLASH

## Fatos principais

- **Tipo de memória:** Memória flash NAND não volátil com células empilhadas verticalmente [6]
- **Codificação por bits por célula:** SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits), PLC (5 bits) [3]
- **Fornecimento de QLC de 321 camadas da SK hynix:** SSD cliente PQC21 (1 TB e 2 TB) fornecido à Dell a partir de abril de 2026 (em 2026-11-30) [3]
- **Trabalhos da sessão 30 da ISSCC 2027:** SK hynix: 375 camadas, Samsung: 5XX camadas, Solidigm: PLC de 240 camadas (em 2026-11-23) [1]
- **Participação projetada da QLC nos SSDs cliente:** A IDC projeta um aumento de 22% em 2025 para 61% em 2027 (em 2026-04-08) [3]

## Dados básicos

- **Classe de tecnologia:** Memória flash 3D não volátil [6]
- **Lançamento inicial de memória 3D (KIOXIA):** BiCS FLASH apresentada em 2007 [6]
- **Principais fabricantes:** Samsung Electronics, SK hynix, KIOXIA, Solidigm [1]
- **Bits por célula:** 1 (SLC), 2 (MLC), 3 (TLC), 4 (QLC), 5 (PLC) [3]
- **Conferência de referência:** IEEE ISSCC 2027 (sessão 30, 17 de fevereiro de 2027) [1]
- **Exemplo comercial de QLC:** SK hynix PQC21 (QLC de 321 camadas, 1 TB e 2 TB) [3]

## Empilhamento vertical, bits por célula e capacidade dos SSDs com memória flash NAND 3D

A memória flash NAND 3D aumenta a densidade de armazenamento por meio do empilhamento vertical das células e da redução de suas dimensões laterais, um conceito que a KIOXIA apresentou em 2007 com a BiCS FLASH.[6] Na engenharia de memória flash, três especificações cumprem funções distintas. O número de camadas indica quantos níveis de células são empilhados em uma pastilha de silício (die). O número de bits por célula indica quantos bits de dados cada célula armazena. A capacidade da unidade de estado sólido (SSD) corresponde ao armazenamento total da unidade final, que integra várias pastilhas NAND, um controlador e firmware.[1][3]

A documentação técnica da SK hynix classifica as células NAND em células de nível único (SLC, 1 bit), de múltiplos níveis (MLC, 2 bits), de nível triplo (TLC, 3 bits), de nível quádruplo (QLC, 4 bits) e de nível quíntuplo (PLC, 5 bits).[3] Um maior número de bits por célula permite armazenar mais dados no mesmo volume físico. Para melhorar o desempenho de gravação, técnicas como o cache SLC gravam temporariamente os dados recebidos no modo de 1 bit antes de transferi-los para células de maior densidade.[3]

## Trabalhos sobre memória flash NAND 3D no programa preliminar da ISSCC 2027

O programa preliminar da ISSCC 2027, datado de 23 de novembro de 2026, lista quatro trabalhos de pesquisa sobre NAND 3D na sessão 30 ("Memórias NAND 3D e RRAM"), prevista para 17 de fevereiro de 2027.[1] Os trabalhos apresentam resultados de pesquisa em uma conferência acadêmica. A produção comercial em massa permanece sem confirmação.[1]

- **Trabalho 30.1 (SK hynix)**: memória flash NAND 3D TLC de 375 camadas, com capacidade de 1 Tb, 3 bits por célula, velocidade de entrada e saída (I/O) de 4,8 Gb/s e eficiência energética 60% maior.[1]
- **Trabalho 30.2 (KIOXIA)**: memória flash 3D SLC de 128 Gb (1 bit por célula), com tamanhos de página selecionáveis de 8 kB, 4 kB e 1 kB e eficiência energética de 4,4 milhões de IOPS por watt.[1]
- **Trabalho 30.3 (Samsung Electronics)**: memória flash NAND 3D de 5XX camadas e 1,5 Tb, com 3 bits por célula e união de wafers (WF-Bonding), densidade de 42 Gb/mm², taxa de gravação de 290 MB/s e I/O de 6,8 Gb/s por pino.[1]
- **Trabalho 30.4 (Solidigm)**: memória flash NAND 3D de porta flutuante com 2,5 Tb, 240 camadas e 5 bits por célula (PLC), que atinge uma densidade de 31 Gb/mm² para uso em SSDs em ambientes de hiperescala.[1]

## Fornecimento comercial de memória flash NAND 3D e planos para infraestrutura de IA

Além dos trabalhos apresentados em conferências, os fabricantes de memória divulgam marcos comerciais de seus produtos e planos de desenvolvimento de sistemas para cargas de trabalho de IA.[2][3][4][5] Em 8 de abril de 2026, a SK hynix anunciou o fornecimento em larga escala à Dell Technologies de seu SSD cliente (cSSD) PQC21, baseado em NAND QLC de 321 camadas e disponível nas capacidades de 1 TB e 2 TB. A empresa citou projeções da IDC segundo as quais a participação da QLC no mercado mundial de SSDs cliente passará de 22% em 2025 para 61% em 2027.[3]

Na FMS 2026 (Future of Memory and Storage, realizada de 4 a 6 de agosto de 2026 em Santa Clara, Califórnia), a Samsung Electronics apresentou sua visão de arquitetura de memória 3D, que abrange zHBM, zNAND-O e V10 BV-NAND. A proposta busca lidar com o aumento do comprimento do contexto em IA, a expansão do cache de chaves e valores (cache KV) e os gargalos energéticos na movimentação de dados.[2] No comunicado de resultados do terceiro trimestre de 2026, publicado em 28 de outubro de 2026, a SK hynix também informou que encerrou a avaliação de uma oferta pública inicial de ações (IPO) da Solidigm, ao mesmo tempo que ampliava sua oferta de produtos de memória de alto valor agregado para servidores.[5]

## Escopo e detalhes ainda não confirmados sobre a memória flash NAND 3D

Os parâmetros técnicos deste artigo sobre memória flash NAND 3D refletem o programa preliminar da ISSCC 2027, de 23 de novembro de 2026, e os comunicados oficiais da Samsung Electronics, da SK hynix e da KIOXIA, verificados em 30 de novembro de 2026.[1][2][3][4][5][6] Ainda não foram confirmadas eventuais revisões nos trabalhos da ISSCC 2027 antes da apresentação. Também permanecem sem confirmação os cronogramas de produção em massa, os rendimentos de fabricação e os preços comerciais dos dispositivos de 375 camadas, de 5XX camadas e PLC de 240 camadas.[1]

## Perguntas frequentes

### Qual é a diferença entre número de camadas, bits por célula e capacidade do SSD na memória flash NAND 3D?

O número de camadas indica quantos níveis de células de memória são empilhados verticalmente em um único chip. O número de bits por célula indica quanto cada célula armazena, como 3 bits em TLC ou 4 bits em QLC. A capacidade do SSD é o armazenamento total da unidade final, que reúne várias pastilhas NAND e um controlador. [1][3]

### Quais trabalhos sobre NAND 3D constam do programa preliminar da ISSCC 2027?

A sessão 30 do programa preliminar da ISSCC 2027 lista quatro trabalhos: TLC de 1 Tb e 375 camadas da SK hynix, SLC de 128 Gb da KIOXIA, TLC de 1,5 Tb e 5XX camadas com união de wafers da Samsung Electronics e PLC de 2,5 Tb e 240 camadas da Solidigm. [1]

### Os trabalhos sobre NAND 3D da ISSCC 2027 equivalem a anúncios de produção em massa?

Não. O programa preliminar da ISSCC 2027 registra apresentações de pesquisa previstas para fevereiro de 2027. O fornecimento comercial é anunciado separadamente, como no caso da entrega dos SSDs cliente PQC21 com QLC de 321 camadas pela SK hynix em abril de 2026. [1][3]

### O que é o cache SLC nos SSDs com NAND 3D QLC?

O cache SLC configura temporariamente uma parte da memória NAND flash de vários bits do SSD para operar com 1 bit por célula (modo SLC). Isso permite gravar rapidamente os dados recebidos antes de transferi-los para a memória QLC de maior densidade. [3]

## Frases citáveis

- A KIOXIA lançou a memória flash 3D BiCS FLASH em 2007, com empilhamento vertical de células e redução de suas dimensões laterais. [6]
- As células de memória flash NAND são classificadas pelo número de bits que armazenam por célula: SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits) e PLC (5 bits). [3]
- Em abril de 2026, a SK hynix começou a fornecer à Dell Technologies o SSD cliente PQC21, com NAND QLC de 321 camadas e capacidades de 1 TB e 2 TB. [3]
- Na FMS 2026, em agosto de 2026, a Samsung Electronics apresentou seu plano de desenvolvimento da arquitetura de memória 3D, que inclui zHBM, zNAND-O e V10 BV-NAND. [2]
- O programa preliminar da ISSCC 2027 lista, na sessão 30, trabalhos da SK hynix (TLC de 375 camadas), da Samsung Electronics (TLC de 5XX camadas com união de wafers), da KIOXIA (SLC de 128 Gb) e da Solidigm (PLC de 240 camadas). [1]

## Linha do tempo

- 2007: A KIOXIA apresenta a memória flash 3D BiCS FLASH, com empilhamento vertical de células. [6]
- 2026-04-08: A SK hynix anuncia o fornecimento à Dell Technologies do SSD cliente PQC21 com QLC de 321 camadas, nas capacidades de 1 TB e 2 TB. [3]
- 2026-08-04: A Samsung Electronics apresenta na FMS 2026 sua visão de arquitetura de memória 3D, que inclui zNAND-O e V10 BV-NAND. [2]
- 2026-11-23: A ISSCC 2027 publica seu programa preliminar, que lista trabalhos sobre NAND 3D de 375 camadas da SK hynix, de 5XX camadas da Samsung e PLC de 240 camadas da Solidigm. [1]

## Fontes

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. publicado 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (verificado 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. publicado 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (verificado 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (verificado 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (verificado 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (verificado 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (verificado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "Memória flash NAND 3D." Versão 4f145b7b, 2026-11-30. https://mimirwiki.com/pt/wiki/3d-nand-flash

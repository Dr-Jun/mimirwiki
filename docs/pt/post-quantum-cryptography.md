---
title: "Criptografia pós-quântica"
subtitle: "Algoritmos criptográficos projetados para resistir a ataques de computadores convencionais e de futuros computadores quânticos"
canonical_url: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
language: pt
page_class: concept
revision_sha256: e8a1b7c4356209c7f666f66a860b3a8d27526c01c9539a5e522742e7982224c3
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/pt/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# Criptografia pós-quântica

> A criptografia pós-quântica (PQC) abrange algoritmos de cifragem e assinatura digital projetados para resistir a ataques de computadores convencionais e de futuros computadores quânticos de grande escala. O NIST finalizou seus principais padrões (ML-KEM, ML-DSA e SLH-DSA) em agosto de 2024 e prevê descontinuar, até 2035, o uso de algoritmos vulneráveis a ataques quânticos em seus padrões. Em dezembro de 2026, órgãos dos EUA e grandes empresas de tecnologia defenderam uma migração mais rápida.

A criptografia pós-quântica (PQC) é uma classe de algoritmos criptográficos projetados para proteger informações eletrônicas contra ataques de computadores convencionais e de futuros computadores quânticos de grande escala. Abrange mecanismos de encapsulamento de chaves para estabelecer chaves secretas compartilhadas e esquemas de assinatura digital para autenticar dados e signatários. O Instituto Nacional de Padrões e Tecnologia dos Estados Unidos (NIST) publicou seus três primeiros padrões definitivos de PQC, FIPS 203, FIPS 204 e FIPS 205, em 13 de agosto de 2024, e publicou orientações para a transição no NIST IR 8547 em outubro de 2026.

**Também conhecido como:** PQC, Criptografia resistente a ataques quânticos

## Fatos principais

- **Primeiros padrões definitivos do NIST:** FIPS 203, FIPS 204 e FIPS 205 (2024-08-13) [1]
- **Relatório de transição do NIST:** NIST IR 8547 (outubro de 2026) [2]
- **Prazo previsto pelo NIST para a descontinuação:** Até 2035 (mais cedo para sistemas de alto risco) [1]
- **Funções principais:** Encapsulamento de chaves e assinaturas digitais [1]

## Dados básicos

- **Sigla:** PQC [1]
- **Categoria:** Criptografia de chave pública [3]
- **Órgão de padronização:** Instituto Nacional de Padrões e Tecnologia dos Estados Unidos (NIST) [1]
- **Padrão de encapsulamento de chaves:** FIPS 203 (ML-KEM) [3]
- **Padrão de assinatura baseada em reticulados:** FIPS 204 (ML-DSA) [4]
- **Padrão de assinatura baseada em funções hash:** FIPS 205 (SLH-DSA) [5]
- **Orientações para a transição:** NIST IR 8547 (outubro de 2026) [2]
- **Referências da política dos EUA:** Ordem Executiva 14412 e memorando OMB M-26-15 [2]
- **Modelo de ameaça:** Computadores clássicos e futuros computadores quânticos, incluindo a ameaça de coletar dados agora para decifrá-los depois [8]

## Visão geral da criptografia pós-quântica e modelo de ameaça

A criptografia pós-quântica (PQC) trata do risco de que futuros computadores quânticos de grande escala possam quebrar sistemas criptográficos de chave pública amplamente utilizados, entre eles o RSA e a criptografia de curvas elípticas.[1][9] Computadores convencionais processam bits binários. Computadores quânticos usam bits quânticos (qubits), que poderiam acelerar ataques contra esquemas de cifragem legados usados em bancos, governos e infraestruturas de comunicação e tecnologia.[8]

Órgãos de segurança também destacam a ameaça conhecida como «coletar agora, decifrar depois» (Harvest Now, Decrypt Later). Nela, adversários coletam dados cifrados hoje com a intenção de decifrá-los quando houver capacidade computacional ou algorítmica suficiente.[8] Em resposta, o NIST conduz uma iniciativa internacional de padronização de vários anos com a indústria, a comunidade acadêmica e governos para substituir algoritmos vulneráveis a ataques quânticos em produtos, serviços e protocolos.[1]

## Padrões de criptografia pós-quântica do NIST

Em 13 de agosto de 2024, o NIST publicou três padrões federais definitivos de processamento de informações (Federal Information Processing Standards, FIPS) que servem de base para a maioria das implantações previstas de criptografia pós-quântica.[1] O NIST continua a avaliar outros algoritmos candidatos como opções de reserva ou alternativas e recomenda que as organizações comecem a implementar os padrões já finalizados.[1]

| Padrão | Algoritmo | Tipo | Base / conjuntos de parâmetros | Data de publicação |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | Mecanismo de encapsulamento de chaves | Aprendizado com erros em módulos (Module Learning with Errors): ML-KEM-512, ML-KEM-768 e ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | Assinatura digital | Algoritmos de assinatura baseados em reticulados sobre módulos | 2024-08-13 |
| FIPS 205 | SLH-DSA | Assinatura digital | Assinatura sem estado baseada em funções hash, derivada do SPHINCS+ | 2024-08-13 |

O FIPS 203 especifica o ML-KEM, que permite a duas partes estabelecer uma chave secreta compartilhada por um canal público para uso em cifragem com chave simétrica e autenticação.[3] O FIPS 204 (ML-DSA) e o FIPS 205 (SLH-DSA) especificam algoritmos de assinatura digital usados para detectar alterações não autorizadas nos dados, autenticar signatários e garantir o não repúdio.[4][5]

## Migração para a criptografia pós-quântica e NIST IR 8547

Em outubro de 2026, o NIST publicou o relatório final NIST IR 8547, *Transition to Post-Quantum Cryptography Standards* (Transição para padrões de criptografia pós-quântica), que detalha seu plano para substituir algoritmos criptográficos vulneráveis a ataques quânticos por padrões resistentes a esses ataques.[2] O relatório apoia a implementação da Ordem Executiva 14412 e do memorando M-26-15 do Escritório de Gestão e Orçamento dos EUA (Office of Management and Budget, OMB), que orientam os órgãos federais dos EUA a priorizar a migração de seus sistemas mais sensíveis para a PQC.[2]

Segundo o cronograma de transição do NIST IR 8547, o NIST planeja descontinuar e, por fim, retirar de seus padrões os algoritmos vulneráveis a ataques quânticos até 2035, com a migração dos sistemas de alto risco prevista para bem antes desse prazo.[1] O Centro Nacional de Excelência em Cibersegurança do NIST (National Cybersecurity Center of Excellence, NCCoE) conduz um projeto de migração para a criptografia pós-quântica para demonstrar ferramentas de identificação, promover a interoperabilidade e publicar orientações para a migração.[1]

## Orientações do governo dos EUA em dezembro de 2026 e resposta do setor

No início de dezembro de 2026, a migração para a criptografia pós-quântica ganhou mais atenção depois que a Agência de Segurança Nacional dos EUA (NSA) instou as organizações a acelerar a adoção de defesas criptográficas mais robustas e recomendou isolar e monitorar os sistemas que não pudessem ser corrigidos de imediato.[8][9] Em 2 de dezembro de 2026, a Casa Branca publicou uma declaração conjunta sobre avanços recentes em criptografia e cibersegurança. A CBS News e a TIME informaram que, em outra declaração conjunta, a NSA, o Escritório do Diretor Nacional de Cibersegurança (Office of the National Cyber Director, ONCD) e a Agência de Segurança Cibernética e de Infraestrutura (Cybersecurity and Infrastructure Security Agency, CISA) avaliaram que os avanços recentes em IA não representavam uma ameaça imediata e generalizada aos sistemas criptográficos em uso.[7][8][9]

Em 2 de dezembro de 2026, oito grandes empresas de tecnologia (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI e Oracle) divulgaram uma declaração conjunta em que manifestaram forte apoio às orientações do governo dos EUA para que as organizações adotassem os padrões de PQC do NIST e acelerassem a migração em toda a internet.[6] Após os alertas, o diretor-executivo da Cloudflare, Matthew Prince, escreveu que o RSA e a criptografia de curvas elípticas poderiam estar em risco e anunciou que a empresa anteciparia para 2027 sua transição para a criptografia pós-quântica. A CISA publicou um guia de coordenação para a proteção de infraestruturas críticas.[9]

Até 4 de dezembro de 2026, não haviam sido divulgados publicamente os detalhes de eventuais pesquisas não públicas citadas como base para os alertas nem as datas efetivas de conclusão da migração de cada organização.[8][9]

## Perguntas frequentes

### O que é criptografia pós-quântica?

A criptografia pós-quântica (PQC) é um conjunto de algoritmos criptográficos de chave pública projetados para proteger dados e assinaturas digitais contra ataques de computadores convencionais e de futuros computadores quânticos de grande escala. [1][8]

### Quais padrões de criptografia pós-quântica o NIST já finalizou?

Em 13 de agosto de 2024, o NIST finalizou o FIPS 203 (ML-KEM, para encapsulamento de chaves), o FIPS 204 (ML-DSA, para assinaturas digitais baseadas em reticulados sobre módulos) e o FIPS 205 (SLH-DSA, para assinaturas digitais sem estado baseadas em funções hash). [1][3][4][5]

### Quando o NIST pretende descontinuar os algoritmos vulneráveis a ataques quânticos?

Segundo o cronograma de transição do NIST IR 8547, o NIST planeja descontinuar e, por fim, retirar de seus padrões os algoritmos vulneráveis a ataques quânticos até 2035, com a migração dos sistemas de alto risco prevista para antes desse prazo. [1][2]

### Em dezembro de 2026, órgãos dos EUA afirmaram que a IA já havia quebrado a cifragem em uso?

Não. A NSA recomendou acelerar a migração para defesas pós-quânticas. Em outra declaração conjunta, a NSA, o ONCD e a CISA afirmaram que os avanços recentes em IA não representavam uma ameaça imediata e generalizada aos sistemas criptográficos em uso. [7][8][9]

### Quais empresas de tecnologia assinaram a declaração conjunta sobre PQC de 2 de dezembro de 2026?

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI e Oracle divulgaram a declaração conjunta de 2 de dezembro de 2026, em apoio às orientações do governo dos EUA para acelerar a migração para os padrões de PQC do NIST. [6]

## Frases citáveis

- O NIST publicou seus três primeiros padrões definitivos de criptografia pós-quântica, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA), em 13 de agosto de 2024. [1][3][4][5]
- O FIPS 203 define três conjuntos de parâmetros para o ML-KEM: ML-KEM-512, ML-KEM-768 e ML-KEM-1024. [3]
- Segundo o NIST IR 8547, publicado em outubro de 2026, o NIST planeja descontinuar e retirar de seus padrões, até 2035, os algoritmos vulneráveis a ataques quânticos. [1][2]
- Em 2 de dezembro de 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI e Oracle divulgaram uma declaração conjunta em apoio à aceleração da migração para os padrões de PQC do NIST. [6]
- Uma declaração conjunta da NSA, do ONCD e da CISA afirmou que os avanços recentes em IA não representavam uma ameaça imediata e generalizada aos sistemas criptográficos. [7][8][9]

## Linha do tempo

- 2023-08-24: O NIST publica versões preliminares do FIPS 203, do FIPS 204 e do FIPS 205 para consulta pública. [3][4][5]
- 2024-08-13: O NIST finaliza seus principais padrões de PQC: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) e FIPS 205 (SLH-DSA). [1][3][4][5]
- 2026-10: O NIST publica o relatório final IR 8547, que descreve a transição para os padrões de criptografia pós-quântica. [2]
- 2026-12-02: A Casa Branca publica uma declaração conjunta sobre avanços em criptografia, e oito empresas de tecnologia divulgam uma declaração conjunta em apoio à aceleração da migração para os padrões de PQC do NIST. [6][7]
- 2026-12-03: A CBS News e a TIME noticiam o alerta da NSA, a avaliação divulgada separadamente pelo ONCD, pela NSA e pela CISA e a meta da Cloudflare de migrar para a PQC em 2027. [8][9]

## Fontes

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (verificado 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. publicado 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (verificado 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. publicado 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (verificado 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. publicado 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (verificado 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. publicado 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (verificado 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. publicado 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (verificado 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publicado 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (verificado 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. publicado 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (verificado 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. publicado 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (verificado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Criptografia pós-quântica." Versão e8a1b7c4, 2026-12-04. https://mimirwiki.com/pt/wiki/post-quantum-cryptography

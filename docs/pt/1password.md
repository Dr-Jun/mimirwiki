---
title: "1Password"
subtitle: "Gerenciador de senhas criptografado com cofre de chave dupla, com sede em Toronto"
canonical_url: https://mimirwiki.com/pt/wiki/1password
language: pt
page_class: entity
revision_sha256: 6dedc07a7ae0c0a2a2cb8e3295128f45d0e3fa26a78a523876af9c7e7f5e9149
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/1password.md
  txt: https://mimirwiki.com/pt/wiki/1password.txt
  json: https://mimirwiki.com/pt/wiki/1password.json
  jsonld: https://mimirwiki.com/pt/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  ja: https://mimirwiki.com/ja/wiki/1password
  zh: https://mimirwiki.com/zh/wiki/1password
  es: https://mimirwiki.com/es/wiki/1password
  de: https://mimirwiki.com/de/wiki/1password
  fr: https://mimirwiki.com/fr/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  it: https://mimirwiki.com/it/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password é um gerenciador de senhas com criptografia de chave dupla. Após uma invasão detectada em 2026-11-19 por meio da conta corporativa do GitHub de um funcionário, comprometida, a empresa divulgou em 2026-11-25 que nomes, e-mails de acesso, identificadores e chaves públicas de um subconjunto de clientes foram copiados. O conteúdo criptografado dos cofres e as chaves de descriptografia não foram afetados.

1Password é um serviço de gerenciamento de senhas desenvolvido pela 1Password, com sede em Toronto, que protege as credenciais armazenadas por meio de uma arquitetura de criptografia de chave dupla. Ela combina a senha da conta escolhida pelo usuário com uma Chave Secreta (Secret Key) de 34 caracteres gerada no dispositivo. Em 2026-11-25, a 1Password divulgou um incidente de segurança no back-end, detectado em 2026-11-19, no qual um invasor copiou metadados limitados de contas de um subconjunto de clientes. A empresa afirmou que os cofres, itens, senhas e Chaves Secretas dos clientes não foram afetados.

**Também conhecido como:** Gerenciador de Senhas 1Password (1Password Password Manager)

## Fatos principais

- **Sede:** Toronto, Canadá [4]
- **Arquitetura de criptografia:** Modelo de chave dupla que combina a senha da conta do usuário e a Chave Secreta de 34 caracteres criada no dispositivo [2]
- **Cronologia do incidente de novembro de 2026:** Detectado em 2026-11-19; divulgado publicamente em 2026-11-25 (em 2026-11-26) [4]
- **Impacto nos cofres (declaração da empresa):** Dados criptografados dos cofres, itens, senhas e Chaves Secretas não afetados; atenção a tentativas de phishing (em 2026-11-26) [1]

## Dados básicos

- **Nome do produto:** 1Password [1]
- **Sede:** Toronto, Canadá [4]
- **Modelo de segurança:** Criptografia de ponta a ponta de chave dupla (senha da conta + Chave Secreta de 34 caracteres) [3]
- **Vetor de ataque em novembro de 2026:** Conta corporativa do GitHub de um funcionário comprometida e usada para enviar código malicioso ao back-end [4]
- **Dados afetados:** Metadados limitados de contas de um subconjunto de clientes (nomes, e-mails, identificadores, carimbos de data e hora, chaves públicas e parâmetros SRP) [5]
- **Ação recomendada ao usuário:** Não é necessário atualizar a conta; permaneça atento a e-mails de phishing [1]

## Visão geral da 1Password e modelo de criptografia de chave dupla

A 1Password é um gerenciador de senhas operado pela empresa, com sede em Toronto, que usa um modelo de segurança de chave dupla para que apenas o usuário possua as chaves necessárias para descriptografar os dados do cofre.[2][4] Cada conta combina uma senha escolhida pelo usuário com uma Chave Secreta exclusiva de 34 caracteres, gerada no dispositivo do usuário e armazenada em seu Kit de Emergência (Emergency Kit).[3]

Segundo o Suporte da 1Password, a empresa não mantém registro da Chave Secreta de nenhum cliente e não consegue recuperá-la. Isso significa que a própria 1Password não consegue descriptografar os itens armazenados nos cofres dos clientes.[1][3]

## Incidente de segurança no back-end da 1Password em novembro de 2026

Em 25 de novembro de 2026, a 1Password divulgou que um invasor obteve acesso a alguns de seus sistemas de back-end e copiou uma quantidade limitada de informações de contas de um subconjunto de clientes.[1] A TechCrunch e a MacRumors informaram que a 1Password detectou a invasão em 19 de novembro de 2026, depois que um invasor comprometeu a conta corporativa do GitHub de um funcionário e a usou para acessar o código-fonte e enviar código malicioso a serviços de back-end.[4][5]

Segundo a 1Password e a MacRumors, os registros copiados incluíam nomes de clientes, endereços de e-mail de acesso, identificadores de conta e de usuário, datas de criação e do último acesso, chaves públicas e parâmetros do protocolo Secure Remote Password (SRP).[1][5] Até 26 de novembro de 2026, o número total de clientes afetados e eventuais resultados de auditorias independentes de terceiros não haviam sido divulgados publicamente.[1][6]

## Segurança dos cofres, medidas de correção e alerta de phishing da 1Password

Em sua divulgação de 25 de novembro de 2026, a 1Password afirmou que os dados dos cofres dos clientes, os itens armazenados, as senhas das contas e as Chaves Secretas estavam seguros e não foram afetados, porque a empresa não tem acesso às senhas nem às Chaves Secretas dos clientes.[1]

A empresa informou que implementou medidas de contenção, restaurou versões limpas do serviço afetado e iniciou a rotação de credenciais internas.[1] A 1Password orientou os clientes a não precisarem atualizar nada em suas contas, mas alertou para que tenham cautela com tentativas direcionadas de phishing, como convites inesperados da 1Password ou e-mails de recuperação de conta.[1]

## Escopo do incidente de novembro de 2026 da 1Password e questões em aberto

A 1Password afirmou que apenas um subconjunto de clientes teve metadados limitados de conta copiados durante a invasão ao back-end em novembro de 2026. A empresa também observou que os parâmetros do Secure Remote Password (SRP) não podem ser usados diretamente para acessar contas.[1][5] Até 26 de novembro de 2026, a 1Password não havia publicado o número total de contas de clientes afetadas, e nenhum relatório de auditoria independente de terceiros foi divulgado publicamente.[1][6]

## Perguntas frequentes

### As senhas ou os itens dos cofres dos clientes foram comprometidos no incidente da 1Password de novembro de 2026?

Em 25 de novembro de 2026, a 1Password afirmou que os dados dos cofres, os itens armazenados, as senhas das contas e as Chaves Secretas dos clientes estavam seguros e não foram afetados, pois a empresa não tem acesso às chaves de descriptografia. [1][4]

### Quais informações de contas dos clientes foram acessadas no incidente de novembro de 2026?

A 1Password e a MacRumors informaram que os registros copiados de um subconjunto de clientes incluíam nomes, endereços de e-mail de acesso, identificadores de conta e de usuário, datas de criação e do último acesso, chaves públicas e parâmetros do protocolo Secure Remote Password (SRP). [1][5]

### Como o invasor obteve acesso aos sistemas de back-end da 1Password?

Segundo a TechCrunch e a MacRumors, citando a divulgação da 1Password, a invasão foi detectada em 19 de novembro de 2026, depois que um invasor comprometeu a conta corporativa do GitHub de um funcionário e enviou código malicioso a serviços de back-end. [4][5]

### Os usuários da 1Password precisam alterar a senha mestra?

A 1Password afirmou que os usuários não precisam atualizar nada em suas contas, mas devem ficar atentos a e-mails de phishing que se passem por convites da 1Password ou por solicitações de recuperação de conta. [1]

## Frases citáveis

- A 1Password usa um modelo de criptografia de chave dupla que combina a senha da conta do usuário com uma Chave Secreta de 34 caracteres gerada no dispositivo, a qual a 1Password não armazena. [2][3]
- Em 2026-11-25, a 1Password divulgou um incidente no back-end detectado em 2026-11-19, no qual um invasor comprometeu a conta corporativa do GitHub de um funcionário e enviou código malicioso a serviços de back-end. [1][4][5]
- A 1Password afirmou que registros limitados de contas de um subconjunto de clientes (incluindo nomes, e-mails de acesso, identificadores, carimbos de data e hora, chaves públicas e parâmetros SRP) foram copiados, enquanto os cofres, itens, senhas e Chaves Secretas criptografados não foram afetados. [1][5]
- A 1Password informou ter rotacionado credenciais internas e restaurado serviços limpos, orientando os clientes de que não são necessárias alterações nas contas e alertando contra e-mails de phishing. [1]

## Fontes

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. publicado 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (verificado 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (verificado 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (verificado 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. publicado 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (verificado 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. publicado 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (verificado 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. publicado 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (verificado 2026-11-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "1Password." Versão 6dedc07a, 2026-11-26. https://mimirwiki.com/pt/wiki/1password

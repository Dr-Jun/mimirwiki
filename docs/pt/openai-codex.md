---
title: "OpenAI Codex"
subtitle: "Conjunto de agentes de IA da OpenAI para engenharia de software em ambientes locais e na nuvem"
canonical_url: https://mimirwiki.com/pt/wiki/openai-codex
language: pt
page_class: entity
revision_sha256: 7bf5921ec73a4ecb52de08c3e3060b5b7da99b60dd4115c25f938844ac6a0aa6
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/openai-codex.md
  txt: https://mimirwiki.com/pt/wiki/openai-codex.txt
  json: https://mimirwiki.com/pt/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/pt/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codex é o conjunto de agentes de engenharia de software da OpenAI que abrange o Codex CLI, o aplicativo de desktop do ChatGPT, fluxos de trabalho em IDEs e os espaços de trabalho remotos do Codex Cloud. Lançado em maio de 2025 e em disponibilidade geral desde outubro de 2025, o Codex delega tarefas de programação, depuração e preparação de pull requests a ambientes isolados, com recursos de navegador e desktop na nuvem para testar aplicações em execução sem configurar o Playwright localmente.

OpenAI Codex é um conjunto de ferramentas de IA para engenharia de software desenvolvido pela OpenAI. O agente lê e edita bases de código, executa testes e comandos de terminal e propõe pull requests em fluxos de trabalho que abrangem editores locais, o terminal e espaços de trabalho remotos na nuvem. Lançado inicialmente em 16 de maio de 2025 como versão preliminar de pesquisa na nuvem com o modelo codex-1, o OpenAI Codex passou à disponibilidade geral em 6 de outubro de 2025, com integração com o Slack, o Codex SDK e ferramentas de administração de espaços de trabalho. Seu modo de execução remota, o Codex Cloud, executa cada tarefa em um espaço de trabalho isolado na nuvem, com ambientes publicados reutilizáveis, cópias de trabalho de repositórios e recursos integrados de uso do navegador (Browser Use) e do computador (Computer Use) para testar aplicações web e de desktop em execução. Em dezembro de 2026, o OpenAI Codex oferece suporte a GPT-6.2 Astra e GPT-6.2 Sol, além de modelos das séries GPT-6.1 e GPT-6, conforme o plano e as configurações do espaço de trabalho.

**Também conhecido como:** Codex, Codex Cloud, Codex CLI

## Fatos principais

- **Lançamento da versão preliminar de pesquisa:** 2025-05-16 [1]
- **Disponibilidade geral:** 2025-10-06 [2]
- **Principais modelos atuais:** GPT-6.2 Astra e GPT-6.2 Sol (CLI 0.166.0 ou posterior) (em 2026-12-03) [7]
- **Janela de contexto do GPT-6.1 Sol:** 500.000 tokens por padrão (em 2026-12-03) [7]
- **Testes de aplicações na nuvem:** Browser Use integrado, painel Desktop e prévia privada via HTTP (em 2026-12-03) [5]

## Dados básicos

- **Desenvolvedor:** OpenAI [1]
- **Categoria:** Agente de IA para engenharia de software [1]
- **Interfaces e integrações:** Codex CLI, aplicativo de desktop do ChatGPT, Codex Cloud (web, desktop e dispositivos móveis), Slack e SDK (em 2026-12-03) [2]
- **Plataformas de hospedagem de repositórios:** GitHub e GitLab, além de um ambiente padrão sem repositório (em 2026-12-03) [3]
- **Modelos compatíveis:** GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol/Terra, GPT-6 Sol/Luna (em 2026-12-03) [7]
- **Comando de instalação da CLI:** npm i -g @openai/codex [2]
- **Controles empresariais:** Seção Agent Security do Admin Console e arquivo requirements.toml (em 2026-12-03) [5]

## Histórico de lançamento e disponibilidade geral do OpenAI Codex

A [OpenAI](https://mimirwiki.com/pt/wiki/openai) apresentou o OpenAI Codex em 16 de maio de 2025 como versão preliminar de pesquisa de um agente de engenharia de software que operava na nuvem dentro do [ChatGPT](https://mimirwiki.com/pt/wiki/chatgpt).[1] A versão inicial usava o `codex-1`, uma versão do OpenAI o3 ajustada por aprendizagem por reforço para tarefas de programação. Foi oferecida inicialmente a usuários do ChatGPT Pro, Business e Enterprise e, em 3 de junho de 2025, passou a incluir usuários do ChatGPT Plus, com acesso opcional à internet durante as tarefas.[1]

Em 6 de outubro de 2025, a OpenAI anunciou a disponibilidade geral do OpenAI Codex em editores, no terminal (`@openai/codex`) e na nuvem, com acesso vinculado à conta do usuário no ChatGPT.[2] A versão acrescentou integração com o Slack para delegar tarefas de programação a partir de canais ou conversas em sequência, o Codex SDK para incorporar o agente de linha de comando a fluxos de trabalho personalizados e ferramentas de administração dos espaços de trabalho, incluindo controles de ambiente, monitoramento e painéis de análise.[2]

## Comparação entre os fluxos de trabalho locais do OpenAI Codex e o Codex Cloud

O OpenAI Codex distingue os fluxos de desenvolvimento locais, como os que usam o Codex CLI e o aplicativo de desktop do ChatGPT no computador do usuário, do **Codex Cloud**, que executa tarefas de programação em espaços de trabalho remotos e isolados na nuvem.[3][7] No Codex Cloud, cada tarefa é executada em seu próprio espaço de trabalho e continua mesmo quando o computador do usuário está em modo de suspensão. Os desenvolvedores podem iniciar ou revisar o trabalho pela web ou por aplicativos de desktop ou para dispositivos móveis.[3]

O Codex Cloud pode funcionar sem repositório em um ambiente padrão ou criar cópias de trabalho de repositórios conectados do GitHub ou GitLab em ambientes publicados reutilizáveis. Esses ambientes preservam dependências, ferramentas, variáveis de ambiente e segredos de rede para os serviços HTTPS permitidos.[3][4] Depois de concluir as alterações e executar suítes de testes, linters ou verificadores de tipos, o Codex apresenta registros verificáveis do terminal e comparações das alterações nos arquivos (diffs). Os usuários podem então solicitar revisões, registrar as alterações em commits ou abrir pull requests.[1][3]

| Aspecto | Codex local (CLI e aplicativo de desktop) | Codex Cloud (espaço de trabalho remoto) |
| --- | --- | --- |
| Local de execução | Computador do usuário | Espaço de trabalho remoto e isolado na nuvem para cada tarefa |
| Continuidade | Requer que o computador local permaneça ativo | Continua em execução com o computador local em modo de suspensão |
| Reutilização da configuração | Usa o sistema de arquivos local e as ferramentas instaladas | Ambientes publicados reutilizáveis com estado salvo e segredos de rede |
| Verificação de aplicações | Navegador local e ferramentas de desenvolvimento | Browser Use na nuvem, painel Desktop do Computer Use e prévia privada via HTTP |

## Navegador, painel Desktop e testes de aplicações no OpenAI Codex Cloud

O OpenAI Codex Cloud inclui recursos integrados de uso do navegador (**Browser Use**) e do computador (**Computer Use**). Com eles, o agente pode iniciar uma aplicação web no computador que executa a tarefa na nuvem, abrir um endereço como `http://localhost:3000`, interagir com os controles da página e verificar se o estado da interface persiste após recarregá-la, sem precisar instalar o Playwright.[5] Em 1º de dezembro de 2026, a OpenAI destacou essas ferramentas de verificação por navegador e desktop na nuvem em um comunicado oficial na comunidade de desenvolvedores.[6]

Quando uma tarefa abre o painel lateral **Desktop**, os desenvolvedores podem acompanhar a interação do Codex com o navegador ou com aplicativos de desktop na nuvem, selecionar **Take over** para assumir o controle manual do mouse e do teclado e selecionar **Return control** para que o agente retome a execução.[5] Os usuários também podem inspecionar uma aplicação em execução diretamente em seu próprio navegador por meio de uma prévia privada via HTTP ou, quando necessário, executar testes repetíveis com o Playwright.[5] Nos espaços de trabalho Enterprise, Browser Use e Computer Use no Codex Cloud herdam os requisitos globais de segurança de agentes (Global Agent Security). Os administradores podem ajustá-los pelo arquivo `requirements.toml` em **Admin Console** > **Agent Security** > **Codex Cloud**.[5]

## Modelos do OpenAI Codex, integração com o ChatGPT Work e escopo

O OpenAI Codex segue a mesma estrutura de uso do ChatGPT Work e é dedicado ao desenvolvimento de software e a fluxos de trabalho técnicos.[7] Segundo a documentação da Central de Ajuda da OpenAI consultada em 3 de dezembro de 2026, os usuários podem escolher no seletor de modelos do Codex o [GPT-6.2](https://mimirwiki.com/pt/wiki/gpt-6-2) Astra, para tarefas complexas de programação que envolvem vários serviços, ou o GPT-6.2 Sol, para trabalhar com texto, imagens e ferramentas. O uso de qualquer um dos dois modelos no Codex CLI exige a versão `0.166.0` ou posterior.[7]

Conforme o plano, a licença atribuída ao usuário e as configurações do espaço de trabalho, o Codex também oferece GPT-6.1 Sol, com janela de contexto padrão de 500.000 tokens e sem cobrança adicional por contexto longo dentro dos limites incluídos na assinatura, além de GPT-6.1 Terra, GPT-6 Sol e GPT-6 Luna.[7] No aplicativo de desktop do ChatGPT, o ChatGPT Voice oferece uma interface de voz em tempo real para o Codex, e o [ChatGPT Dots](https://mimirwiki.com/pt/wiki/chatgpt-dots) pode delegar tarefas de programação a conversas no Codex.[7] Em 3 de dezembro de 2026, continuavam sem confirmação os prazos de disponibilização de cada atualização por conta e a precisão das avaliações de referência do Codex Cloud em diferentes aplicações web de terceiros.[5][7]

## Perguntas frequentes

### Qual é a diferença entre o Codex Cloud e o OpenAI Codex local?

O Codex local é executado no computador do desenvolvedor por meio do Codex CLI ou do aplicativo de desktop. O Codex Cloud executa cada tarefa em um espaço de trabalho remoto e isolado na nuvem, que permanece ativo enquanto o computador local está em modo de suspensão e oferece suporte a ambientes publicados reutilizáveis. [3][7]

### O Codex Cloud pode testar no navegador uma aplicação web em execução?

Sim. O Codex Cloud oferece Browser Use e Computer Use integrados ao computador que executa a tarefa na nuvem. Assim, o Codex pode iniciar um servidor local, por exemplo em localhost:3000, interagir com a página e exibir um painel Desktop. Os usuários podem assumir o controle ou abrir uma prévia privada via HTTP. [5][6]

### Quais modelos estão disponíveis no OpenAI Codex em dezembro de 2026?

Conforme o plano de assinatura e as configurações do espaço de trabalho, o OpenAI Codex oferece GPT-6.2 Astra e GPT-6.2 Sol, que exigem a versão 0.166.0 ou posterior do Codex CLI, além de GPT-6.1 Sol, com janela de contexto padrão de 500.000 tokens, GPT-6.1 Terra, GPT-6 Sol e GPT-6 Luna. [7]

### Como os administradores do Enterprise controlam as ferramentas de navegador e desktop do Codex Cloud?

Nos espaços de trabalho Enterprise, Browser Use e Computer Use herdam as configurações globais de segurança de agentes (Global Agent Security) e podem ser personalizados pelo arquivo requirements.toml em Admin Console > Agent Security > Codex Cloud. [5]

## Frases citáveis

- A OpenAI lançou o Codex em 16 de maio de 2025 como versão preliminar de pesquisa de um agente de engenharia de software na nuvem e anunciou sua disponibilidade geral em 6 de outubro de 2025. [1][2]
- O Codex Cloud executa cada tarefa de programação em um espaço de trabalho remoto e isolado, com suporte a repositórios do GitHub e do GitLab, ambientes publicados reutilizáveis e segredos de rede. [3][4]
- O Codex Cloud oferece Browser Use e Computer Use na nuvem, com um painel Desktop que permite assumir e devolver o controle manualmente pelas opções Take over e Return control, sem precisar instalar o Playwright. [5]
- Em dezembro de 2026, o OpenAI Codex oferece suporte a GPT-6.2 Astra e GPT-6.2 Sol, que exigem o Codex CLI na versão 0.166.0 ou posterior, e a GPT-6.1 Sol, com janela de contexto padrão de 500.000 tokens. [7]
- Os espaços de trabalho Enterprise aplicam ao Browser Use e ao Computer Use do Codex Cloud as configurações globais de segurança de agentes (Global Agent Security) e as regras do arquivo requirements.toml no Admin Console. [5]

## Linha do tempo

- 2025-05-16: A OpenAI lança uma versão preliminar de pesquisa do Codex, baseada no codex-1, para usuários do ChatGPT Pro, Business e Enterprise. [1]
- 2025-06-03: A OpenAI estende o acesso ao Codex a usuários do ChatGPT Plus e acrescenta a opção de acesso à internet durante a execução de tarefas na nuvem. [1]
- 2025-10-06: A OpenAI anuncia a disponibilidade geral do Codex, com integração com o Slack, o Codex SDK e painéis de análise para administradores de espaços de trabalho. [2]
- 2026-12-01: A OpenAI destaca, em um comunicado oficial à comunidade, os recursos integrados do Codex Cloud para testes com navegador e desktop na nuvem. [5][6]

## Fontes

1. Introducing Codex | OpenAI. OpenAI. publicado 2025-05-16. https://openai.com/index/introducing-codex/ (verificado 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. publicado 2025-10-06. https://openai.com/index/codex-now-generally-available/ (verificado 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (verificado 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (verificado 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (verificado 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. publicado 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (verificado 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (verificado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "OpenAI Codex." Versão 7bf5921e, 2026-12-03. https://mimirwiki.com/pt/wiki/openai-codex

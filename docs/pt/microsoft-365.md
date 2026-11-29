---
title: "Microsoft 365"
subtitle: "Suíte de produtividade em nuvem da Microsoft que combina aplicativos do Office, Exchange Online e Teams"
canonical_url: https://mimirwiki.com/pt/wiki/microsoft-365
language: pt
page_class: entity
revision_sha256: c52704f25c1fdd1c5630b2bca83799d92fee2380904c5dbdbddc18fc21ed81ed
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/microsoft-365.md
  txt: https://mimirwiki.com/pt/wiki/microsoft-365.txt
  json: https://mimirwiki.com/pt/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/pt/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  de: https://mimirwiki.com/de/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> O Microsoft 365 reúne aplicativos do Office com serviços em nuvem, incluindo Exchange Online e Teams. Uma cópia pública do Relatório Pós-Incidente da Microsoft, de 20 de novembro de 2026, atribui a interrupção de 12 de novembro de 2026 (EX1550543/MO1550821) a um defeito latente do Windows nos servidores de gateway do Exchange Online, combinado com manutenção, redirecionamento de tráfego do Teams e pico de carga. O status do serviço pode ser consultado no Centro de administração do Microsoft 365, na página pública de status do serviço da Microsoft ou pelo @MSFT365status no X.

O Microsoft 365 é a suíte de produtividade em nuvem da Microsoft para organizações e indivíduos. Ela reúne o Office na web, o Microsoft Teams, o Exchange Online, o SharePoint Online, o OneDrive for Business e o Microsoft 365 Copilot. Em 12 de novembro de 2026, um defeito latente do Windows nos servidores de gateway de rede do Exchange Online provocou uma grande interrupção do Microsoft 365. Em 24 de novembro de 2026, a Reuters informou que a Microsoft declarou um 'Código Vermelho' (Code Red) interno para reformular a prevenção e a recuperação de incidentes.

**Também conhecido como:** M365, Office 365

## Fatos principais

- **Desenvolvedora:** Microsoft Corporation [1]
- **Canais de integridade do serviço:** Centro de administração do Microsoft 365 (admin.microsoft.com), página pública de status do serviço, @MSFT365status no X [2]
- **IDs da interrupção de novembro de 2026:** EX1550543 / MO1550821 (iniciada em 12 de novembro de 2026; impacto ativo encerrado em 13 de novembro de 2026, às 16h10) (em 2026-11-25) [4]
- **Resposta interna relatada:** A Reuters informou, em 24 de novembro de 2026, que a Microsoft declarou um 'Código Vermelho', citando memorandos internos (em 2026-11-25) [5]

## Dados básicos

- **Nome do produto:** Microsoft 365 [1]
- **Desenvolvedora:** Microsoft Corporation [1]
- **Serviços principais em nuvem:** Exchange Online, Microsoft Teams, Office na web, SharePoint Online, OneDrive for Business, Copilot [2]
- **Back-end de mensagens:** Exchange Online (e-mail, calendário, contatos e tarefas; integrado ao Microsoft Entra ID) [3]
- **Portal de status administrativo:** https://admin.microsoft.com (página Integridade do serviço) [2]
- **Relatório Pós-Incidente de novembro de 2026:** EX1550543 / MO1550821 (datado de 20 de novembro de 2026) [4]

## Visão geral da plataforma Microsoft 365

O Microsoft 365 é uma solução em nuvem por assinatura, desenvolvida pela Microsoft para dar suporte à comunicação, à colaboração e à produtividade documental nas organizações.[1][2] Os serviços principais monitorados no Microsoft 365 incluem Office na web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business e Microsoft 365 Copilot.[2][4]

O Exchange Online funciona como o serviço de mensagens hospedado do Microsoft 365, entregando e-mails, calendários, contatos e tarefas em computadores, navegadores web e dispositivos móveis. Além disso, integra-se ao Microsoft Entra ID para a administração de identidade e políticas.[3]

## Interrupção do Exchange Online do Microsoft 365 em 12 de novembro de 2026

O Microsoft 365 sofreu uma interrupção generalizada de serviço a partir de 12 de novembro de 2026, registrada sob os IDs de incidente EX1550543 e MO1550821.[4] Segundo uma cópia pública hospedada do Relatório Pós-Incidente da Microsoft, de 20 de novembro de 2026, um defeito latente do Windows, específico de uma configuração do Exchange Online (e não presente em implantações padrão do Windows), fez com que os servidores de gateway de rede do Microsoft 365 usados pelo Exchange Online deixassem de responder sob carga.[4]

O relatório afirmou que três condições operacionais combinadas expuseram o defeito: redução da capacidade de produção devido a manutenção planejada, transferência do tráfego do Microsoft Teams para os gateways do Exchange Online e pico de tráfego na América do Norte.[4] Em seguida, a redistribuição automática de tráfego espalhou a carga pelos servidores saudáveis restantes em todo o mundo. Isso interrompeu o acesso às caixas de correio do Exchange Online e os recursos dependentes no Copilot, Teams, SharePoint Online, OneDrive for Business, Defender, Purview, Fabric, Intune, Planner, Power Apps, To Do, Power BI e Universal Print.[4]

A Microsoft ampliou a janela de nova tentativa de entrega de e-mails do Exchange Online para 48 horas, para que as mensagens na fila não fossem devolvidas como não entregues. A empresa confirmou que o impacto ativo sobre os clientes terminou em 13 de novembro, às 16h10, e publicou as atualizações finais aos clientes em 14 de novembro, às 4h15.[4] Os itens de remediação planejados no relatório têm como meta o 4º trimestre de 2026 (CY26 Q4) e o 1º trimestre de 2027 (CY27 Q1). Entre eles estão o isolamento dos pools de gateway de rede por carga de trabalho, a limitação do failover do Teams às regiões afetadas e a ampliação dos testes de carga de pico.[4]

## Reportagens da mídia sobre o 'Código Vermelho' do Microsoft 365

O Microsoft 365 voltou a receber atenção em 24 e 25 de novembro de 2026, depois que a Reuters informou, citando memorandos internos, que a Microsoft declarou um 'Código Vermelho' (Code Red) para reformular a forma como previne e responde a interrupções graves.[5][7] Segundo a cobertura da reportagem exclusiva da Reuters feita pelo The Next Web e pelo 9to5Mac, Jason Henderson, presidente do M365 Core, descreveu a interrupção como o incidente de maior impacto nos clientes na história do Exchange Online. Ele afirmou que o 'Código Vermelho' tornou o esforço a prioridade máxima da equipe.[5][6]

A mesma reportagem citou um memorando da vice-presidente corporativa Amanda Silver, que descreveu uma 'névoa de guerra' (fog of war) durante a resposta ao incidente. Segundo o memorando, os responsáveis trocaram mais de 11.000 mensagens em 11 conversas do Teams, enquanto os dados de diagnóstico ficavam em sistemas internos de rastreamento separados.[5] O 9to5Mac também informou que mais de 80 por cento dos servidores de gateway deixaram de responder no pico e que a Microsoft trabalha para resolver incidentes futuros em menos de uma hora.[6] A Microsoft não divulgou publicamente os memorandos internos completos nem o número total de usuários afetados.[5]

## Monitoramento da integridade do serviço do Microsoft 365

Os administradores do Microsoft 365 podem verificar se um problema é um incidente de serviço conhecido na página Integridade do serviço, dentro do Centro de administração do Microsoft 365, em admin.microsoft.com.[2] A documentação da Microsoft observa que contas atribuídas às funções de Administrador de Suporte de Serviço (Service Support admin) ou de Administrador de Central de Ajuda (Helpdesk admin) podem visualizar as atualizações de integridade do serviço diretamente no centro de administração.[2]

Se usuários ou administradores não conseguirem entrar no Centro de administração do Microsoft 365 durante uma interrupção, a Microsoft orienta a consultar a página pública de status do serviço para problemas conhecidos de login e a acompanhar o @MSFT365status no X para atualizações sobre eventos selecionados.[2]

## Perguntas frequentes

### Por que o Outlook, o Teams e o Copilot foram afetados ao mesmo tempo na interrupção do Microsoft 365 de 12 de novembro de 2026?

Segundo uma cópia pública do Relatório Pós-Incidente da Microsoft, de 20 de novembro de 2026 (EX1550543/MO1550821), um defeito latente do Windows fez com que os servidores de gateway de rede do Exchange Online falhassem sob a combinação de manutenção, transferência de tráfego do Teams e pico de carga na América do Norte. Isso interrompeu o Exchange Online e os recursos dependentes no Teams, no Copilot, no SharePoint, no OneDrive e em outros serviços do Microsoft 365. [4]

### Onde usuários e administradores podem verificar o status de interrupções do Microsoft 365?

Os administradores podem consultar a página Integridade do serviço no Centro de administração do Microsoft 365 (admin.microsoft.com). Se o login no centro de administração estiver indisponível, a Microsoft recomenda verificar sua página pública de status do serviço ou o @MSFT365status no X. [2]

### O que é o 'Código Vermelho' do Microsoft 365 relatado em novembro de 2026?

Em 24 de novembro de 2026, a Reuters informou, citando memorandos internos, que a Microsoft declarou um 'Código Vermelho', um esforço de engenharia de prioridade máxima para melhorar a prevenção de interrupções, o diagnóstico e a velocidade de recuperação após a interrupção do Exchange Online de 12 e 13 de novembro de 2026. Os memorandos internos completos não foram divulgados publicamente. [5][6][7]

### Quais correções de longo prazo estão listadas no Relatório Pós-Incidente da Microsoft de 20 de novembro de 2026?

A cópia pública do relatório lista ações de engenharia para o 4º trimestre de 2026 (CY26 Q4) e o 1º trimestre de 2027 (CY27 Q1). Entre elas estão o isolamento da capacidade dos pools de gateway de rede por carga de trabalho, a limitação do failover do Teams às regiões afetadas, a correção da cascata de tráfego entre regiões e a ampliação dos testes de carga de pico. [4]

## Frases citáveis

- Uma cópia pública hospedada do Relatório Pós-Incidente da Microsoft, de 20 de novembro de 2026 (EX1550543/MO1550821), afirma que um defeito latente do Windows nos servidores de gateway do Exchange Online provocou a interrupção de 12 de novembro de 2026, que afetou o Exchange Online e os serviços dependentes do Microsoft 365. [4]
- A Microsoft confirmou que o impacto ativo sobre os clientes terminou em 13 de novembro de 2026, às 16h10, e publicou as atualizações finais do incidente em 14 de novembro de 2026, às 4h15. [4]
- A Reuters informou, em 24 de novembro de 2026, citando memorandos internos, que a Microsoft declarou um 'Código Vermelho' após a interrupção. A Microsoft não publicou os memorandos internos completos nem o número total de usuários afetados. [5][6][7]
- Os administradores do Microsoft 365 podem monitorar incidentes de serviço conhecidos pela página Integridade do serviço no Centro de administração do Microsoft 365 (admin.microsoft.com), pela página pública de status do serviço ou pelo @MSFT365status no X. [2]

## Fontes

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (verificado 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (verificado 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (verificado 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). publicado 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (verificado 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. publicado 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (verificado 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. publicado 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (verificado 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). publicado 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (verificado 2026-11-25; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Microsoft 365." Versão c52704f2, 2026-11-25. https://mimirwiki.com/pt/wiki/microsoft-365

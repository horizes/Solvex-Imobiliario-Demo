# Relatório do projeto Solvex Imobiliário

## Resumo

O Solvex Imobiliário é a entrega funcional do plano Essencial para duas operações: assessoria de imóveis de leilão e captação para corretagem. Ele combina sites públicos, captação comercial e ferramentas de gestão em uma aplicação responsiva e instalável.

A Solvex aparece somente como responsável pelo projeto no repositório e neste relatório. A experiência pública usa identidades próprias: Vértice Leilões e Morada Imóveis, com paletas e mensagens distintas.

Em novembro de 2026, todos os ambientes foram repaginados com uma direção visual editorial: fotografias imobiliárias reais, tipografia com serifa nos pontos de comunicação, paleta mineral, seções menos fragmentadas e painel administrativo mais contido. O objetivo foi eliminar aparência de template genérico e aproximar a entrega de uma marca imobiliária profissional.

A direção foi refinada após pesquisa de experiências digitais de Sotheby's International Realty, SERHANT., Compass, Bossa Nova Sotheby's e Luxury Properties Brasil. O projeto absorve padrões de hierarquia, fotografia, busca e conversão, sem reproduzir identidade, textos ou componentes proprietários dessas marcas. A síntese está em `PESQUISA_VISUAL.md`.

## Conteúdo entregue

| Área | Entrega |
| --- | --- |
| Sites públicos | Jornadas de leilões e corretagem, SEO, formulários e agendamento |
| CRM | Funis separados, edição de contatos, CSV e backup |
| Imóveis | Busca automática da Caixa, radar nacional, cadastro por link, CSV, filtros e dossiê imprimível |
| Curadoria | Seleções vinculadas ao cliente, link compartilhável e retorno de favoritos |
| Financeiro | Simulação das modalidades de 20% sobre arremate e 50% sobre lucro |
| Documentos | Propostas e contratos editáveis, impressão e link externo |
| Agenda | Reserva de horários, proteção contra conflito, ICS, Google Agenda e Meet |
| Atendimento | Triagem inicial por regras e encaminhamento ao WhatsApp |
| Divulgação | Planejamento de Google Ads, Meta Ads, palavras-chave e conteúdo |
| Aplicativo | PWA, uso responsivo e cache offline após o primeiro acesso |

## Estado das integrações

- **Pronto:** Google Agenda, criação de reunião no Google Meet, exportação ICS, PWA, SEO, backup, busca automática da Caixa e radar nacional incorporado.
- **Configurar:** número de WhatsApp direto e e-mail comercial.
- **Em breve:** WhatsApp Business API + IA, API nacional completa de leilões, assinatura eletrônica e ativação das campanhas pagas. Esses itens dependem de contas, contratos, credenciais ou verba externa.

O radar nacional gratuito permite descobrir oportunidades das principais fontes acompanhadas pelo agregador e o cadastro por link permite incluí-las na curadoria. A integração completa — com filtros, importação automática e histórico para todas as fontes — depende da contratação de uma API licenciada e de backend seguro para a chave.

## Limite técnico da versão Pages

Os dados ficam apenas no navegador do dispositivo. Não há login nem sincronização entre usuários porque o GitHub Pages hospeda somente arquivos estáticos. O projeto inclui exportação/importação de backup para reduzir esse risco sem expor segredos.

## Verificação

A entrega foi validada em navegador desktop e celular, sem erros JavaScript ou rolagem horizontal, cobrindo as rotas públicas, CRM, imóveis, simulador, documentos, agenda, atendimento, divulgação, configurações e captação de lead.


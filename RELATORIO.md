# Relatório do projeto Solvex Imobiliário

## Resumo

O Solvex Imobiliário é a entrega funcional do plano Essencial para duas operações: assessoria de imóveis de leilão e captação para corretagem. Ele combina sites públicos, captação comercial e ferramentas de gestão em uma aplicação responsiva e instalável.

A Solvex aparece somente como responsável pelo projeto no repositório e neste relatório. A experiência pública usa identidades próprias: Vértice Leilões e Morada Imóveis, com paletas e mensagens distintas.

Em dezembro de 2026, todos os ambientes foram consolidados em jornadas mais concisas e coerentes. A direção visual editorial combina fotografias imobiliárias, tipografia com serifa, paleta mineral e movimento discreto. Entradas suaves, profundidade nas imagens, menu adaptável e microinterações foram implementados com respeito à preferência de redução de movimento.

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
| Agenda | Solicitação pública registrada no servidor, confirmação pela equipe, agenda local, exportação ICS e links para Google Agenda e Meet |
| Atendimento | Triagem inicial por regras e encaminhamento ao WhatsApp |
| Divulgação | Google Ads, Meta Ads, SEO, Google Perfil da Empresa, checklist e roteiros de conteúdo |
| Aplicativo | PWA, uso responsivo e cache offline após o primeiro acesso |

## Estado das integrações

- **Pronto:** links para Google Agenda e Meet, exportação ICS, PWA, SEO, backup, busca automática da Caixa integrada ao painel e acesso ao radar nacional.
- **Configurar:** número de WhatsApp direto e e-mail comercial.
- **Em breve:** WhatsApp Business API + IA, API nacional completa de leilões, assinatura eletrônica e ativação das campanhas pagas. Esses itens dependem de contas, contratos, credenciais ou verba externa.

O radar nacional gratuito permite descobrir oportunidades das principais fontes acompanhadas pelo agregador e o cadastro por link permite incluí-las na curadoria. A integração completa — com filtros, importação automática e histórico para todas as fontes — depende da contratação de uma API licenciada e de backend seguro para a chave.

## Limite técnico da versão Pages

Os formulários e pedidos de agendamento dos dois sites são registrados no Supabase. Contas autorizadas podem importar as solicitações pelo CRM. Edições no funil, documentos e agenda interna permanecem no navegador e podem ser preservados por backup. A sincronização automática de alterações entre dispositivos e com o Google Agenda não está ativa.

## Verificação

A entrega foi validada em navegador desktop e celular, sem erros JavaScript ou rolagem horizontal, cobrindo as rotas públicas, CRM, imóveis, simulador, documentos, agenda, atendimento, divulgação, configurações e captação de lead.


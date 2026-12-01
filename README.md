# Solvex Imobiliário — Plano Essencial

Implementação estática do plano Essencial descrito na proposta da Solvex Tech. O projeto oferece dois sites públicos e uma central de gestão local compatível com GitHub Pages.

A identidade exibida ao público é independente da Solvex: **Vértice Leilões** usa verde profundo e dourado; **Morada Imóveis** usa azul e terracota. O painel adota uma marca neutra de Gestão Imobiliária.

A versão atual usa direção editorial, fotografia arquitetônica real, tipografia sóbria e componentes discretos. As fontes das imagens estão documentadas em `CREDITOS.md`.

## Acessos publicados

- Site principal/leilões: `index.html` ou `leiloes.html`
- Site de corretagem: `corretagem.html`
- Central de gestão: `painel.html`

## O que funciona

- Captação de interessados e proprietários com consentimento.
- CRM local por operação, funil, edição, CSV e backup/importação.
- Garimpo automático de imóveis da Caixa com filtros nacionais e links oficiais.
- Radar nacional incorporado com oportunidades de bancos, tribunais e grandes leiloeiros.
- Curadoria vinculada ao cliente, seleção compartilhável e retorno das escolhas.
- Cadastro por link, importação CSV e apresentação imprimível.
- Simulador financeiro nas modalidades previstas na proposta.
- Modelos editáveis de proposta e contrato.
- Agenda local, arquivo ICS, Google Agenda e criação de Google Meet.
- Atendimento inicial por regras, planejamento de divulgação e PWA instalável.

## Serviços externos

Google Agenda/Meet, links diretos de WhatsApp, a busca pública da Caixa e o radar nacional incorporado funcionam sem backend. A busca da Caixa usa a API pública do Imóveis Leilão Brasil; a vitrine nacional é fornecida pelo LeilôAI. Dados e condições devem ser confirmados no anúncio e no edital oficiais.

Recursos que exigem contrato, credenciais ou cobrança ficam identificados como **Em breve**: WhatsApp Business API + IA, API nacional completa de leilões, assinatura eletrônica e ativação de anúncios.

O GitHub Pages não fornece banco de dados nem autenticação. Por isso, a central guarda dados no navegador (`localStorage`). Para produção multiusuário, será necessário contratar e configurar backend seguro.

## Desenvolvimento

Edite `src/` e execute `python build.py`. O gerador cria `index.html`, `leiloes.html`, `corretagem.html` e `painel.html` sem dependências externas.


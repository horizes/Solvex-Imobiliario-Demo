# Relatório do projeto Solvex Imobiliário

## 1. Visão geral

O **Solvex Imobiliário** é um protótipo navegável de um ecossistema digital para operações imobiliárias. Ele reúne, em uma única demonstração, dois sites públicos com propostas comerciais diferentes e uma central administrativa para acompanhar clientes, oportunidades, documentos, agenda e atendimento.

O projeto foi preparado para apresentações comerciais e validação de experiência. Os dados são fictícios e as integrações externas são demonstrativas; portanto, esta versão não deve ser usada como sistema de produção nem receber dados reais de clientes.

## 2. Ambientes incluídos

### Site de assessoria de leilões

- Jornada para quem deseja investir ou comprar para morar.
- Apresentação das modalidades de assessoria.
- Exemplos fictícios de oportunidades imobiliárias.
- Captação demonstrativa de interessados.
- Acesso a agendamento e atendimento inicial.

### Site de corretagem imobiliária

- Jornada para proprietários que desejam vender ou alugar.
- Formulário demonstrativo com informações do imóvel.
- Orientação das etapas de atendimento.
- Encaminhamento do contato para o funil de corretagem.

### Central administrativa Solvex

- Alternância entre as operações de leilões e corretagem.
- Visão geral com indicadores, compromissos e contatos recentes.
- CRM com funis específicos para cada operação.
- Alteração de etapas por seletor ou movimentação de cartões.
- Persistência local dos dados da demonstração no navegador.

## 3. Funcionalidades

| Módulo | Conteúdo atual |
| --- | --- |
| Visão geral | Indicadores, funil, agenda e contatos recentes |
| Clientes e negociações | CRM em formato kanban para as duas operações |
| Garimpo de imóveis | Busca simulada, filtros e oportunidades fictícias |
| Simulador financeiro | Cenários demonstrativos das modalidades de 20% e 50% |
| Propostas e contratos | Criação local de rascunhos demonstrativos |
| Agenda | Cadastro local de reuniões, visitas e consultorias |
| Atendimento inicial | Conversa simulada com respostas pré-programadas |
| Área do investidor | Visão demonstrativa de oportunidades acompanhadas |
| Pacotes comerciais | Apresentação das opções de implantação |
| Apresentação de imóvel | Ficha imprimível com dados e simulação financeira |

## 4. Características técnicas

- Aplicação estática construída com HTML, CSS e JavaScript puro.
- Não exige instalação de dependências para a demonstração.
- Interface responsiva para computador e celular.
- Arquivo `index.html` autônomo, gerado a partir dos arquivos da pasta `src`.
- Manifesto, ícone e service worker como base de uma aplicação PWA.
- Dados da demonstração armazenados somente no `localStorage` do navegador.
- Publicação estática compatível com GitHub Pages.

## 5. Estrutura do repositório

| Caminho | Finalidade |
| --- | --- |
| `index.html` | Demonstração pronta para abrir ou publicar |
| `src/index.html` | Estrutura HTML usada na geração |
| `src/style.css` | Identidade visual e componentes responsivos |
| `src/app.js` | Navegação, dados fictícios e funcionalidades locais |
| `build.py` | Gera novamente o `index.html` autônomo |
| `manifest.webmanifest` | Configuração básica da PWA |
| `sw.js` | Cache básico para uso offline após publicação |
| `icon.svg` | Ícone da aplicação |
| `README.md` | Instruções rápidas para demonstração e desenvolvimento |

## 6. Limitações desta versão

- Não existe backend, banco de dados ou autenticação de usuários.
- As informações ficam somente no navegador e podem ser apagadas ao limpar os dados do site.
- O garimpo de imóveis não consulta fontes externas reais.
- WhatsApp, inteligência artificial, Google Calendar e Google Meet não estão conectados.
- Propostas, contratos e assinaturas possuem somente comportamento demonstrativo.
- Não há gestão de permissões, auditoria, criptografia de dados de negócio ou controles completos de LGPD.
- Nomes, imóveis, valores, marcas dos sites públicos e ilustrações são provisórios ou fictícios.

## 7. Próximas etapas recomendadas

1. Validar nomes, identidade visual, textos e jornadas com a cliente.
2. Separar os dois sites públicos em domínios e identidades definitivos.
3. Implementar autenticação, perfis de acesso e segregação entre empresas.
4. Criar backend e banco de dados com política de segurança e adequação à LGPD.
5. Integrar uma fonte licenciada de oportunidades imobiliárias.
6. Conectar WhatsApp Business, agenda, videoconferência e assinatura eletrônica por APIs oficiais.
7. Adicionar testes automatizados, monitoramento, backups e trilha de auditoria.
8. Realizar homologação funcional e de segurança antes de inserir dados reais.

## 8. Estado atual

O protótipo está apto para demonstração e apresentação comercial. Ele comunica o conceito do produto, permite percorrer os principais fluxos e serve como base visual para o levantamento dos requisitos da versão de produção.

# Mais Diário — Estudo de Caso

Estudo de caso público de um portal de notícias completo, com gestão editorial, publicidade, métricas, campeonatos e automações.

> O repositório real do sistema permanece privado por conter a aplicação utilizada em produção. Esta apresentação não contém credenciais, banco de produção, dados de usuários, código operacional nem configurações privadas de hospedagem.

## Sobre o projeto

O Mais Diário reúne a publicação de notícias e a operação editorial em uma única plataforma web. O sistema foi desenvolvido em PHP e MySQL para funcionar em hospedagem tradicional, com área pública, painel administrativo e controles de acesso.

O projeto resolve necessidades que costumam ficar separadas em várias ferramentas: produção de matérias, organização de autores e categorias, gestão de publicidade, acompanhamento de acessos, cobertura de campeonatos e distribuição de conteúdo. Este repositório é apenas uma apresentação segura dessa solução.

## Problemas resolvidos

- Centralização da produção e publicação de notícias
- Organização de matérias por autores, categorias e URLs amigáveis
- Separação de permissões entre funções editoriais e administrativas
- Gestão de espaços publicitários e acompanhamento de cliques
- Visualização de métricas para apoiar decisões editoriais
- Publicação de tabelas, partidas, equipes e fases de campeonatos
- Manutenção de mensagens diárias com histórico de versões
- Apoio à preparação e distribuição de conteúdo por automações

## Funcionalidades

### Portal e operação editorial

- Portal público de notícias
- Cadastro de notícias, categorias e autores
- URLs amigáveis para matérias e categorias
- Editor visual para formatação de conteúdo
- Painel administrativo
- Perfis de acesso para a equipe
- Formulário de contato

### Níveis de acesso

No fluxo editorial principal, as permissões são separadas em três níveis:

| Nível | Permissões |
| --- | --- |
| **Administrador** | Cria e publica notícias, edita ou exclui conteúdos, administra usuários e gerencia banners |
| **Editor** | Cria e publica notícias, edita conteúdos da equipe e gerencia banners, sem administrar usuários |
| **Repórter** | Cria matérias como rascunho e edita apenas os próprios conteúdos, sem publicar ou excluir |

O sistema também possui um acesso específico para a gestão da mensagem do dia, separado das permissões editoriais gerais.

### Publicidade e métricas

- Cadastro e gerenciamento de banners
- Posicionamento de peças publicitárias
- Redirecionamento com contagem de cliques
- Dashboard administrativo de métricas

### Campeonatos

- Cadastro de campeonatos e equipes
- Gestão de jogos e resultados
- Recalculo de classificação
- Geração de fases eliminatórias
- Sincronização opcional com fonte esportiva externa

### Conteúdo, IA e Telegram

- Cadastro de fontes para automação
- Geração assistida de rascunhos
- Revisão humana antes da publicação
- Estados para aprovar, ignorar, restaurar ou excluir rascunhos
- Preparação e envio de conteúdo para o Telegram
- Execução manual de rotinas pelo painel

As integrações externas dependem de configuração privada no ambiente real. Nenhum token, chave de IA ou credencial do Telegram é incluído neste estudo de caso.

### SEO e compartilhamento

- URLs amigáveis com slugs únicos para notícias e categorias
- Redirecionamento permanente de URLs antigas de matérias para a versão amigável
- Título, descrição e URL canônica definidos para as páginas
- Metadados Open Graph e Twitter Cards para compartilhamento
- Dados estruturados `NewsArticle` em JSON-LD nas matérias
- Sitemap XML dinâmico com notícias publicadas
- Arquivo `robots.txt` com orientação para indexadores e exclusão das rotas administrativas do rastreamento

## Tecnologias

- PHP 8
- MySQL e PDO
- HTML, CSS e JavaScript
- Apache e `mod_rewrite`
- Chart.js para visualização de métricas
- Quill para edição visual de matérias
- Integrações HTTP com serviços de IA, Telegram e fontes esportivas

## Arquitetura

O diagrama abaixo é conceitual. Ele demonstra a separação de responsabilidades sem revelar a infraestrutura, a configuração ou os dados do ambiente de produção.

```mermaid
flowchart LR
    V[Visitante] --> P[Portal público]
    E[Equipe editorial] --> A[Painel administrativo]
    P --> S[Serviços da aplicação]
    A --> S
    S --> D[(Banco de dados)]
    S --> M[Métricas e publicidade]
    S --> C[Campeonatos]
    S --> X[Automações e canais externos]
```

O portal público entrega notícias e páginas de consulta. O painel concentra a operação da equipe. A camada de aplicação aplica regras de acesso, publicação, publicidade, métricas, campeonatos e automação antes de persistir ou distribuir informações.

## Segurança e privacidade

O sistema real adota controles compatíveis com as operações documentadas:

- Consultas preparadas com PDO
- Escape de saída
- Sanitização de conteúdo editorial
- Tokens CSRF em formulários administrativos
- Senhas armazenadas com hash
- Regeneração e proteção de sessão
- Limite de tentativas de login
- Controle de acesso por perfil
- Cabeçalhos de segurança
- Bloqueio de acesso direto a arquivos sensíveis

O snapshot atual foi revisado com um scanner automatizado e uma verificação manual. Essa revisão não substitui uma auditoria do histórico completo do Git.

Por decisão de produto, o código de produção continuará no repositório privado. Este repositório público não contém dados ou credenciais do ambiente real, arquivos de configuração local, banco de dados, informações pessoais de usuários ou detalhes privados de hospedagem.

## Módulos derivados

Partes do domínio do Mais Diário inspiram produtos independentes. Todos os itens abaixo estão **planejados e ainda não são apresentados como projetos concluídos**. Cada módulo terá especificação, implementação, testes e demonstração próprios antes de ser publicado.

| Módulo planejado | Proposta |
| --- | --- |
| **AI Telegram Publisher** | Fluxo independente para captar conteúdo, gerar rascunhos com IA, revisar, agendar e distribuir mensagens pelo Telegram |
| **Tournament Manager Web** | Gestão de campeonatos, equipes, rodadas, classificação, eliminatórias e páginas públicas |
| **AdPulse** | Administração de campanhas, banners, posições, cliques e métricas |
| **ContentFlow** | Programação de conteúdo, pré-visualização e histórico de versões |
| **Newsroom CMS** | CMS reutilizável para portais de notícias e blogs, com usuários, categorias, mídia e SEO |
| **AI Support Widget** | Chatbot incorporável com base de conhecimento e captação de contatos |
| **Web Solutions Starter** | Base reutilizável para sites institucionais, comerciais e páginas de apresentação |

## Limites desta apresentação

- Não oferece acesso ao painel ou ao ambiente real
- Não publica código operacional da aplicação
- Não replica dados de produção
- Não informa números de audiência, receita ou resultados não comprovados
- Não habilita integrações externas no repositório público
- Não substitui documentação técnica reservada do sistema

## Autor

Desenvolvido por [Tainã Lopes](https://github.com/TainamGpl), Desenvolvedor Full Stack com atuação em IA, automações e soluções web.

## Contato

- [E-mail](mailto:tainalopesislabao@gmail.com)
- [WhatsApp](https://wa.me/5553984810325)
- [Instagram](https://www.instagram.com/tainam_lopes/)


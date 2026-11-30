# Manual de Interfaces do StockMaster

## Apresentação

Este manual reúne capturas de tela das principais interfaces do StockMaster e descreve sua finalidade. A organização evidencia as opções disponíveis aos perfis de Administrador e Técnico e as restrições aplicadas a cada nível de acesso.

## Autenticação

### Login

A tela de login autentica o usuário a partir de seu identificador e senha e oferece acesso ao fluxo de recuperação de senha.

![Tela de login do StockMaster](imagens/interfaces/login.png)

### Recuperação de senha

A interface inicia a recuperação do acesso por meio do e-mail cadastrado e da validação do token de recuperação.

![Tela de recuperação de senha](imagens/interfaces/recuperacao-senha.png)

## Perfil de Administrador

O Administrador dispõe das interfaces de consulta e gerenciamento apresentadas nesta seção.

### Painel principal e navegação

#### Dashboard do Administrador

O painel apresenta indicadores de produtos e usuários, situação do estoque, movimentações recentes e alertas. Também oferece acesso à central de relatórios.

![Dashboard do Administrador](imagens/interfaces/dashboard-administrador.png)

#### Menu de navegação

O menu reúne os acessos ao dashboard, usuários, produtos, operações de estoque, histórico, relatórios, perfil e saída da aplicação.

![Menu de navegação do Administrador](imagens/interfaces/menu-administrador.png)

### Gerenciamento de usuários

#### Consulta e gerenciamento de usuários

A listagem permite localizar usuários, filtrar por perfil ou situação e iniciar ações de edição, exclusão e cadastro.

![Gerenciamento de usuários](imagens/interfaces/usuarios-administrador.png)

#### Cadastro de usuários

O formulário registra nome, e-mail, login, senha e perfil de acesso para criar um usuário.

![Cadastro de usuário](imagens/interfaces/cadastro-usuario.png)

### Gerenciamento de produtos

#### Consulta de produtos

A consulta exibe produtos cadastrados, SKU, categoria, saldo e situação. Os filtros permitem refinar a listagem; as ações disponíveis incluem detalhes e gerenciamento do cadastro.

![Consulta de produtos](imagens/interfaces/produtos-administrador.png)

#### Cadastro de produtos

O formulário cadastra os dados do produto, incluindo nome, SKU, categoria, valores, quantidade inicial, estoque mínimo e descrição.

![Cadastro de produto](imagens/interfaces/cadastro-produto.png)

### Movimentações de estoque

#### Entrada de estoque

A interface registra o recebimento de unidades de um produto selecionado.

![Registro de entrada de estoque](imagens/interfaces/entrada-estoque.png)

#### Saída de estoque

A interface registra a retirada de uma quantidade de um produto selecionado.

![Registro de saída de estoque](imagens/interfaces/saida-estoque.png)

#### Expurgo de estoque

A operação registra a quantidade removida e exige uma justificativa para o expurgo.

![Registro de expurgo de estoque](imagens/interfaces/expurgo-estoque.png)

### Histórico

#### Consulta do histórico de movimentações

A consulta apresenta entradas, saídas e expurgos registrados. Os filtros permitem restringir os resultados por produto, tipo e período; a tabela inclui data, quantidade, responsável e justificativa.

![Histórico de movimentações](imagens/interfaces/historico-movimentacoes.png)

### Relatórios

#### Central de relatórios

A central permite selecionar o tipo de relatório e informar filtros, como categoria e período, antes de gerar a visualização.

![Central de relatórios](imagens/interfaces/central-relatorios.png)

#### Relatório de movimentações

A visualização apresenta os registros de movimentação, com produto, SKU, tipo, quantidade, data, responsável e justificativa. A tela oferece exportação em PDF e Excel.

![Relatório de movimentações de estoque](imagens/interfaces/relatorio-movimentacoes.png)

#### Relatório de estoque atual

O relatório apresenta produtos, categorias, quantidades e valores do estoque atual. A tela oferece exportação em PDF e Excel.

![Relatório de estoque atual](imagens/interfaces/relatorio-estoque-atual.png)

#### Relatório de produtos cadastrados

A visualização lista os produtos cadastrados, com SKU, categoria e código de barras. A tela oferece exportação em PDF e Excel.

![Relatório de produtos cadastrados](imagens/interfaces/relatorio-produtos-cadastrados.png)

### Meu perfil

#### Consulta e atualização dos dados pessoais

A tela permite consultar e atualizar os dados pessoais e alterar a senha do próprio usuário. O login e o perfil de acesso aparecem como dados não editáveis nesta interface.

![Tela Meu Perfil apresentada na sessão de Administrador](imagens/interfaces/perfil-administrador.png)

## Perfil de Técnico

O Técnico possui um painel e um menu próprios. Seu conjunto de operações é voltado à consulta de produtos e ao registro e acompanhamento das movimentações permitidas.

### Dashboard do Técnico

O painel apresenta produtos disponíveis, entradas e saídas do dia, itens críticos e movimentações recentes. Também oferece atalhos para registrar entradas, saídas e consultar o histórico.

![Dashboard do Técnico](imagens/interfaces/dashboard-tecnico.png)

### Menu de navegação

O menu do Técnico disponibiliza dashboard, consulta de produtos, entrada e saída de estoque, histórico, perfil próprio e saída da aplicação.

![Menu de navegação do Técnico](imagens/interfaces/menu-tecnico.png)

### Permissões e restrições

O Técnico pode:

- Visualizar o próprio dashboard;
- Consultar produtos;
- Registrar entradas e saídas de estoque;
- Consultar o histórico de movimentações;
- Consultar e atualizar os dados do próprio perfil.

O Técnico não possui acesso ao gerenciamento de usuários, ao expurgo de estoque, à central de relatórios ou ao gerenciamento de perfis de acesso. Essas opções não aparecem no menu específico do perfil.

As telas de consulta de produtos, entrada, saída, histórico e perfil seguem os fluxos já descritos para o Administrador, respeitando as permissões do Técnico. Por isso, essas imagens e descrições não são repetidas nesta seção. A captura de perfil disponível na referência mostra uma sessão de Administrador; não há uma captura específica de perfil de Técnico no material consultado.

## Considerações finais

Este manual apresenta uma seleção das interfaces do StockMaster e demonstra como as funcionalidades são organizadas conforme os níveis de acesso de Administrador e Técnico.

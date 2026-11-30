# StockMaster

Aplicação web de gerenciamento de estoque para assistência técnica, com foco na organização de produtos e no controle das movimentações.

## Demonstração

[Acessar StockMaster](https://stockmaster-producao-gdegg0apgfeqgpfs.chilecentral-01.azurewebsites.net/)

Os protótipos das interfaces estão disponíveis no [Manual de Interfaces](docs/08-guias/manual-interfaces.md).

## Funcionalidades

- Gerenciamento de usuários e produtos;
- Registro de entradas e saídas de estoque;
- Histórico de movimentações;
- Relatórios;
- Controle de estoque crítico.

## Tecnologias

- **Front-end:** HTML5, CSS3 e JavaScript
- **Back-end:** Node.js e Express.js
- **Banco de dados:** MySQL
- **Versionamento:** Git e GitHub

## Como executar o projeto

Para executar o StockMaster localmente:

1. Clone o repositório.
2. Instale as dependências com `npm install`.
3. Configure o ambiente conforme o guia de configuração.
4. Inicie a aplicação com `npm start`.

Para instruções detalhadas, consulte os guias [Clonagem do repositório](docs/08-guias/clonagem.md) e [Configuração do ambiente](docs/08-guias/configuracao-ambiente.md).

## Arquitetura

O sistema segue o padrão **MVC (Model-View-Controller)**, separando a interface (View), o roteamento (Route), o controle das requisições (Controller) e o acesso aos dados (Model).

Consulte a [visão técnica da arquitetura](docs/07-arquitetura/visao-tecnica.md).

## Documentação

Os materiais estão organizados em oito categorias:

| Categoria | Conteúdo |
|---|---|
| [Domínio](docs/01-dominio/) | Visão geral do domínio |
| [Requisitos](docs/02-requisitos/) | Requisitos do sistema |
| [Regras de negócio](docs/03-regra-de-negocio/) | Regras do sistema |
| [Modelagem](docs/04-modelagem/) | Modelos e diagramas |
| [Banco de dados](docs/05-banco/) | Materiais de banco de dados |
| [Monografia](docs/06-monografia/) | Documentação acadêmica |
| [Arquitetura](docs/07-arquitetura/) | Visão técnica e arquitetura MVC |
| [Guias](docs/08-guias/) | Configuração, desenvolvimento e interfaces |

### Links úteis

- [Manual de Interfaces](docs/08-guias/manual-interfaces.md)
- [Configuração do ambiente](docs/08-guias/configuracao-ambiente.md)
- [Clonagem do repositório](docs/08-guias/clonagem.md)
- [Fluxo de desenvolvimento com branches](docs/08-guias/guia_fluxo_branches.md)
- [Mapeamento do Front-end](docs/08-guias/Guia%20de%20Mapeamento%20do%20Front-end%20.md)

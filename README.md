# Service Order - Database Modeling

## 📌 Sobre o projeto

Este projeto apresenta a modelagem de um banco de dados para um sistema de gerenciamento de ordens de serviço.

Foi desenvolvido como exercício prático durante o Bootcamp Randstad - Análise de Dados, promovido pela DIO, seguindo a demonstração apresentada pela professora.

## 🎯 Objetivo

Aplicar os conceitos de modelagem de banco de dados, representando o processo de solicitação, análise e geração de ordens de serviço.

## 📋 Estrutura do banco de dados

O modelo é composto por cinco tabelas:

- **Cliente:** armazena as informações dos clientes.
- **Pedido:** registra as solicitações de serviço.
- **Responsável:** identifica os profissionais responsáveis pela análise dos pedidos.
- **Análise de Pedido:** representa a associação entre pedidos e responsáveis.
- **Ordem de Serviço:** registra as ordens de serviço geradas e seus respectivos status.

## 🔗 Relacionamentos

- Cliente e Pedido: 1:N.
- Pedido e Ordem de Serviço: 1:N.
- Pedido e Responsável: N:M, representado pela tabela associativa Análise de Pedido.

## 📊 Diagrama do banco de dados

![Diagrama de Ordem de Serviço](service-order-diagram.png)

## 🛠️ Tecnologias e ferramentas

- MySQL Workbench
- Visual Studio Code
- Git
- GitHub
- Markdown

## 📚 Conhecimentos praticados

- Modelagem de banco de dados.
- Modelo Entidade-Relacionamento Estendido (EER).
- Entidades e atributos.
- Chaves primárias (PK).
- Chaves estrangeiras (FK).
- Cardinalidades.
- Tabelas associativas.
- Tipos de dados.

## 📂 Arquivos do projeto

| Arquivo | Descrição |
| --- | --- |
| service-order.mwb | Modelo editável no MySQL Workbench |
| service-order-diagram.png | Representação visual do modelo |
| README.md | Documentação do projeto |

## 👨‍💻 Autor

**Matheus de Souza Penna**

Estudante de Análise de Dados e Análise e Desenvolvimento de Sistemas.

[GitHub](https://github.com/matheus-spenna)

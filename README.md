# liquibase-postgresql-migrations
versionamento de banco de dados utilizando Liquibase e PostgreSQL
# Liquibase + PostgreSQL Migration Project

Projeto de versionamento de banco de dados utilizando Liquibase e PostgreSQL, simulando um cenário real de gestão de menus e permissões.

## 🚀 Tecnologias

* PostgreSQL
* Liquibase
* YAML
* PowerShell

## 📌 Objetivo

Demonstrar controle de versionamento de banco, criação de tabelas, inserts e resolução de problemas comuns em ambientes reais.

## 🧩 Estrutura

* Ambiente
* Menu
* MenuItem
* MenuItemFavorito

## ▶️ Como rodar o projeto

```bash
liquibase update --defaultsFile=liquibase.properties
```

## ⚠️ Problemas resolvidos

Durante o desenvolvimento foram tratados erros como:

* Foreign key inexistente
* Constraint NOT NULL
* Ordem de execução de migrations
* Arquivos não encontrados
* Colunas inexistentes em inserts

## 💡 Aprendizados

* Importância da ordem das migrations
* Consistência entre modelagem e dados
* Debug de erros do Liquibase
* Boas práticas de versionamento de banco

## 📊 Resultado

Banco estruturado com dados iniciais consistentes e pronto para integração com aplicações backend.

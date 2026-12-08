<div align="center">

# 🗄️ Laboratório 1 de SQL — GenSocial

**Criação da base de usuários da rede social GenSocial e oito consultas de exploração**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Análise de Dados](https://img.shields.io/badge/An%C3%A1lise_de_Dados-2F81F7?style=for-the-badge)

</div>

---

## 📌 Contexto

Atividade de laboratório desenvolvida durante o **bootcamp de Análise de Dados da Generation Brasil**, com prática de SQL no **MySQL Workbench** sobre os dados de usuários da rede social fictícia **GenSocial** (nome da conta, idade, gênero, data de ingresso, publicações, curtidas, seguidores e contas seguidas).

## 🎯 Objetivo

Criar a base de usuários e responder perguntas sobre ela: quem tem mais seguidores e mais curtidas, filtrar usuárias por gênero e data de ingresso, contar ingressos após 2020 e resumir publicações e curtidas com funções de agregação.

## 📁 O que tem no repositório

- [`SQL-05_Lab_SQL_1_Arquivo_Unico_PT.sql`](SQL-05_Lab_SQL_1_Arquivo_Unico_PT.sql) — arquivo único do laboratório, dividido em duas partes:
  - **Parte 0 — Preparação:** cria o banco da GenSocial e a tabela de usuários (`dados_usuarios`), com 5 usuários inseridos
  - **Parte 1 — Tarefas:** as 8 consultas do laboratório, já respondidas

## 🧠 Conteúdos praticados

- Criação de banco e tabela com `CREATE DATABASE`, `CREATE TABLE`, `AUTO_INCREMENT` e `PRIMARY KEY`
- Inserção de dados com `INSERT INTO` e conferência com `SELECT *`
- Filtros com `WHERE`, comparações (`>`, `<`) e `AND` (gênero, data de ingresso, publicações, curtidas e seguidores)
- Agregações com `COUNT`, `SUM` e `AVG`
- Agrupamento com `GROUP BY` (curtidas por gênero)
- Ordenação com `ORDER BY ... DESC` e limite com `LIMIT` (três usuários com mais curtidas)
- Apelidos de coluna com `AS`

## ▶️ Como abrir/executar

1. Abra o arquivo `SQL-05_Lab_SQL_1_Arquivo_Unico_PT.sql` no **MySQL Workbench** ou no MySQL Command Line Client.
2. Execute primeiro a **Parte 0** para criar o banco, a tabela de usuários e os dados.
3. Depois execute as consultas da **Parte 1**, uma de cada vez, para conferir cada resultado.

> ⚠️ A Parte 0 apaga e recria a tabela de usuários desse banco, então rode-a apenas no ambiente de estudos.

## 🛠️ Ferramentas

- **SQL** — criação da base e escrita das consultas
- **MySQL / MySQL Workbench** — execução do laboratório

---

<div align="center">

⭐ Projeto de **Gabriel Fonseca Mangueira** — analista de dados júnior em formação

Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/gabrielfonsecam/) 🤝

</div>

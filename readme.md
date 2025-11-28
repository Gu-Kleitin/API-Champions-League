# 🏆 Champions League API – DIO | Formação Node.js

Este projeto foi desenvolvido como parte da Formação Node.js da Digital Innovation One (DIO), durante as aulas do Felipão.
A aplicação implementa uma API da UEFA Champions League, criada com Node.js, TypeScript e o padrão de arquitetura em camadas, seguindo boas práticas de organização e manutenção.

A API permite consultar informações sobre clubes, jogadores e estatísticas da Champions League, simulando um pequeno sistema completo para estudos.

## 🚀 Tecnologias Utilizadas

- Node.js

- TypeScript

- Express

- Arquitetura em camadas (Controller, Service, Repository)

## 📌 Funcionalidades

- Listar clubes da Champions League

- Listar jogadores

- Buscar clube por ID

- Buscar jogador por ID

- Retorno padronizado com modelos de resposta HTTP

- Regra de negócio centralizada em services

- Acesso a dados mockados em JSON

## 📚 Rotas Principais

### Clubes

- GET /clubs — Lista todos os clubes

- GET /clubs/:id — Detalhes de um clube

### Jogadores

- GET /players — Lista todos os jogadores

- GET /players/:id — Detalhes de um jogador

## 🧠 Aprendizados do Projeto

✔ Boas práticas com Node.js e TypeScript

✔ Separação clara de responsabilidades

✔ Padrão Controller → Service → Repository

✔ Criação de rotas e respostas padronizadas

✔ Manipulação de dados em JSON

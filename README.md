# UfraCad — Sistema de Gestão Acadêmica Full-Stack

Aplicação web completa desenvolvida para a disciplina de **Desenvolvimento Web**, contemplando a integração entre **Frontend** (HTML5, CSS3 e JavaScript ES6+), **Backend** (Node.js + Express com arquitetura RESTful em camadas) e **Banco de Dados Relacional** (SQLite com scripts DDL/DML padronizados).

O sistema também atua como **recurso didático-pedagógico** no Plano de Aula (modelo NAP 01), dispondo de **detecção automática de ambiente**, funcionando tanto em servidor **Node.js + SQLite** quanto diretamente pelo **VS Code Live Server**.

---

## Arquitetura e Tecnologias Utilizadas

| Camada | Tecnologias | Responsabilidade |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3 (Grid/Flexbox), JavaScript (Fetch API / Async-Await) | Três telas funcionais (`Painel Geral`, `Estudantes` e `Professores`), modais interativos, filtros dinâmicos e adaptação automática Node.js / Live Server. |
| **Backend** | Node.js, Express, CORS, Dotenv | Duas APIs RESTful completas (`/api/estudantes` e `/api/professores`) organizadas em Rotas e Controladores, com validação de dados e tratamento de erros HTTP. |
| **Banco de Dados** | SQLite (`sql.js`) + Scripts SQL (`schema.sql`, `seed.sql`, `schema_postgres.sql`) | Persistência relacional das entidades `estudantes` e `professores` com restrições de unicidade (`UNIQUE`) e integridade (`CHECK`). |

---

## Formas de Execução

### Opção 1: Execução Completa Full-Stack (Node.js + Express + Banco SQLite) — *Recomendada*

1. Acesse a pasta do projeto pelo terminal:
   ```bash
   cd Entregavel_II_Aplicacao_Web_UfraCad
   ```
2. Instale as dependências e inicie o servidor:
   ```bash
   npm install
   npm start
   ```
   *(No Windows, você também pode dar duplo clique no arquivo `iniciar-servidor.bat`.)*
3. Abra no navegador: **`http://localhost:3000`**

### Opção 2: Execução via VS Code Live Server (ou abertura direta)

1. Abra o arquivo `public/index.html` com a extensão **Live Server** do VS Code (ou abra diretamente no navegador).
2. Todos os caminhos de CSS, JS e navegação são relativos (`css/styles.css`, `js/api.js`, `estudantes.html`, `professores.html`), carregando o visual instantaneamente.
3. Caso o servidor Node.js esteja rodando na porta `3000`, o frontend conecta-se automaticamente a ele. Caso contrário, o sistema ativa o **Modo Live Server / Local** com persistência em `localStorage`, permitindo testar todas as operações CRUD normalmente.

---

## Documentação das APIs RESTful

### 1. Recurso Estudantes (`/api/estudantes`)

| Método HTTP | Endpoint | Descrição | Códigos de Retorno |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/estudantes` | Lista todos os estudantes (aceita `?busca=` e `?status=`) | `200 OK` |
| `GET` | `/api/estudantes/:id` | Retorna os dados de um estudante específico | `200 OK`, `400`, `404` |
| `POST` | `/api/estudantes` | Cadastra um novo estudante | `201 Created`, `400`, `409` |
| `PUT` | `/api/estudantes/:id` | Atualiza todos os dados de um estudante existente | `200 OK`, `400`, `404`, `409` |
| `DELETE` | `/api/estudantes/:id` | Remove um estudante do banco de dados | `200 OK`, `400`, `404` |

### 2. Recurso Professores (`/api/professores`)

| Método HTTP | Endpoint | Descrição | Códigos de Retorno |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/professores` | Lista todos os professores (aceita `?busca=` e `?titulacao=`) | `200 OK` |
| `GET` | `/api/professores/:id` | Retorna os dados de um professor específico | `200 OK`, `400`, `404` |
| `POST` | `/api/professores` | Cadastra um novo professor | `201 Created`, `400`, `409` |
| `PUT` | `/api/professores/:id` | Atualiza os dados de um professor existente | `200 OK`, `400`, `404`, `409` |
| `DELETE` | `/api/professores/:id` | Remove um professor do banco de dados | `200 OK`, `400`, `404` |

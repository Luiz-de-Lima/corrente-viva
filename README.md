# CorrenteViva

[Explorar a demonstração](https://corrente-viva.vercel.app/)

Projeto final do curso Vai na Web. O protótipo reúne vagas em abrigos durante enchentes. A ideia surgiu de uma pergunta simples. Como evitar que uma família se desloque até um abrigo que já está lotado?

## Como funciona

- Quem procura abrigo consulta a lista pública e verifica a disponibilidade.
- O responsável cadastra o abrigo e registra a chegada das famílias.
- O registro de entrada atualiza a quantidade de vagas disponíveis.

A demonstração é acadêmica. Use dados fictícios. Para informações sobre abrigos em uma emergência, consulte os canais oficiais da sua cidade.

## Arquitetura

O frontend em React consome uma API em Node.js e Express. O PostgreSQL armazena os registros.

Rotas da API:
- `POST /responsaveis` — cadastro de responsável
- `POST /auth/login` — login com geração de token JWT
- `GET /abrigos` — listagem pública de abrigos
- `POST /abrigos` — cadastro de abrigo (autenticado)
- `POST /familias/checkin` — check-in de família com atualização automática de vagas

### Banco de Dados

**PostgreSQL** com três tabelas:

- `responsaveis` — armazena os responsáveis pelos abrigos
- `abrigos` — armazena os abrigos com capacidade, vagas e status
- `familias` — registra o check-in de cada família com horário de entrada

## Tecnologias

- React, Vite, Tailwind CSS, React Router DOM
- Node.js, Express, JWT, Bcryptjs
- PostgreSQL

## Execução local

### Pré-requisitos
- Node.js
- PostgreSQL
- Yarn

### Backend

```bash
git clone https://github.com/Luiz-de-Lima/corrente-viva.git
cd corrente-viva
yarn install
```

Configure o arquivo `.env`:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=sua_senha
DB_NAME=corrente_viva
JWT_SECRET=substitua_por_um_segredo_aleatorio_local
```

Crie o banco e execute a migration em `database/migrations/001_create_tables.sql`.

```bash
yarn dev
```

### Frontend

Em outro terminal, a partir da raiz do projeto, execute

```bash
cd frontend
yarn install
yarn dev
```

Acesse `http://localhost:5173`


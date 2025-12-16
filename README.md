# VidaPlus API - Back-end

Projeto do curso de Análise e Desenvolvimento de Sistemas (UNINTER) desenvolvido por Kalil Turozi (RU 4526902).

## Tecnologias

- Node.js
- Express
- PostgreSQL
- JWT
- Bcrypt
- Dotenv
- Cors

## Configuração

1. Copie o arquivo `.env.example` para `.env` e preencha com os dados do seu banco PostgreSQL.

2. Crie o banco de dados `vidaplus` (ou o nome definido em DB_NAME) e execute o script:

```sql
schema.sql
```

3. Instale as dependências:

```bash
npm install
```

4. Inicie o servidor:

```bash
npm run dev
```

A API estará disponível em `http://localhost:3000`.

## Rotas principais

- `POST /auth/registrar`
- `POST /auth/login`
- `POST /pacientes`
- `GET /pacientes`
- `GET /pacientes/:id`
- `PUT /pacientes/:id`
- `DELETE /pacientes/:id`
- `POST /consultas`
- `GET /consultas/paciente/:id`

# 📁 Employee Docs API

API RESTful desenvolvida com NestJS para gerenciamento de colaboradores, tipos de documentos, documentos obrigatórios e usuários com autenticação JWT.

---

## 🚀 Tecnologias Utilizadas

- [Node.js](https://nodejs.org/)
- [NestJS](https://nestjs.com/)
- [TypeScript](https://www.typescriptlang.org/)
- [TypeORM](https://typeorm.io/)
- [PostgreSQL](https://www.postgresql.org/)
- [Swagger (OpenAPI)](https://swagger.io/)
- [Passport & JWT](https://www.passportjs.org/)
- [Docker](https://www.docker.com/)

---

## 🛠️ Requisitos

- Node.js (v20+ recomendado) e npm
- Docker e Docker Compose (para subir o banco PostgreSQL)

---

## ⚙️ Configuração do Ambiente

### 1. Clone o projeto e instale as dependências

```bash
git clone <url-do-repositório>
cd employee-docs-api
npm install
```

### 2. Configure o arquivo `.env`

Crie um arquivo `.env` na raiz do projeto com as variáveis necessárias:

```env
# Banco de Dados
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=employee_docs

# Porta exposta pelo container do PostgreSQL no Docker Compose
POSTGRES_PORT=5432

# Aplicação (opcionais)
PORT=3000
VERSION=v1
JWT_SECRET=sua_chave_secreta
```

---

## ▶️ Como rodar o projeto

### 1. Suba o banco de dados com Docker

Atualmente, o serviço `api` no `docker-compose.yml` está comentado, portanto o comando abaixo sobe apenas o container do PostgreSQL (`employee-docs-postgres`):

```bash
docker compose up -d
```

### 2. Execute as migrations

Com o PostgreSQL em execução, aplique as migrations para criar as tabelas no banco:

```bash
npm run migration:run
```

### 3. Inicie a API (modo desenvolvimento)

```bash
npm run start:dev
```

A API estará disponível em `http://localhost:3000/api/v1` (ou conforme `PORT` e `VERSION` definidos no `.env`).

---

## 📚 Documentação (Swagger)

Com a aplicação rodando, acesse a documentação interativa do Swagger em:

- Interface Swagger: `http://localhost:3000/api/v1/docs`
- Especificação JSON: `http://localhost:3000/api/v1/docs-json`

---

## ✅ Endpoints Principais

Prefixo global padrão: `/api/v1`

| Recurso | Método | Rota | Descrição | Autenticação |
| --- | --- | --- | --- | --- |
| Auth | `POST` | `/api/v1/auth/login` | Autenticar usuário e gerar JWT | Pública |
| Users | `POST` | `/api/v1/users` | Criar usuário | Pública |
| Users | `GET` | `/api/v1/users` | Listar usuários (com filtros) | JWT (`Bearer`) |
| Employees | `POST` | `/api/v1/employees` | Criar colaborador | Pública |
| Employees | `GET` | `/api/v1/employees` | Listar colaboradores (paginação e filtros) | Pública |
| Employees | `GET` | `/api/v1/employees/:id` | Buscar colaborador por ID | Pública |
| Employees | `PATCH` | `/api/v1/employees/:id` | Atualizar colaborador | Pública |
| Employees | `DELETE` | `/api/v1/employees/:id` | Remover colaborador (soft delete) | Pública |
| Documents | `POST` | `/api/v1/documents` | Criar um ou mais documentos | Pública |
| Documents | `GET` | `/api/v1/documents` | Listar documentos | Pública |
| Documents | `GET` | `/api/v1/documents/:id` | Buscar documento por ID | Pública |
| Document Types | `POST` | `/api/v1/document-types` | Criar tipo de documento | Pública |
| Document Types | `GET` | `/api/v1/document-types` | Listar tipos de documento | Pública |
| Document Types | `GET` | `/api/v1/document-types/:id` | Buscar tipo de documento por ID | Pública |
| Document Types | `PATCH` | `/api/v1/document-types/:id` | Atualizar tipo de documento | Pública |
| Document Types | `DELETE` | `/api/v1/document-types/:id` | Remover tipo de documento (soft delete) | Pública |

---

## 🧪 Scripts Úteis

```bash
# Desenvolvimento
npm run start:dev       # Inicia em modo watch
npm run build           # Compila o projeto para dist/
npm run start:prod      # Executa o build de produção (node dist/main)

# Migrations (TypeORM)
npm run migration:run       # Executa migrations pendentes
npm run migration:revert    # Reverte a última migration
npm run migration:generate  # Gera nova migration a partir das entities

# Qualidade e Testes
npm run lint            # Executa ESLint com --fix
npm run format          # Formata código com Prettier
npm test                # Executa testes unitários (Jest)
npm run test:e2e        # Executa testes end-to-end
```

---

## 🗂 Estrutura do Projeto

```text
.
├── src
│   ├── database
│   │   ├── migrations
│   │   └── data-source.ts
│   ├── modules
│   │   ├── auth
│   │   ├── document-types
│   │   ├── documents
│   │   ├── employees
│   │   └── users
│   ├── utils
│   ├── validators
│   ├── app.module.ts
│   └── main.ts
├── docker-compose.yml
├── dockerfile
├── package.json
└── .env
```

---

## 📃 Licença

Projeto privado (`UNLICENSED` no `package.json`).

Feito com ❤️ por Júnior Dering!

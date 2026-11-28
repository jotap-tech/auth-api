<h1 align="center">👥 User CRUD API</h1>

<p align="center">
  Aplicação Full Stack para cadastro de usuários, com API REST em Node.js, interface em React e persistência no MongoDB Atlas.
</p>

<p align="center">
  <a href="https://auth-api-bay-seven.vercel.app/"><img src="https://img.shields.io/badge/Frontend-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Frontend" /></a>
  <a href="https://auth-api-oxvj.onrender.com/users"><img src="https://img.shields.io/badge/API-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white" alt="API" /></a>
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <img src="./print.jpeg" alt="Preview do projeto" width="800" />
</p>

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Demo](#-demo)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Arquitetura](#-arquitetura)
- [Endpoints da API](#-endpoints-da-api)
- [Como rodar localmente](#-como-rodar-localmente)
- [Variáveis de ambiente](#-variáveis-de-ambiente)
- [Estrutura de pastas](#-estrutura-de-pastas)
- [Aprendizados](#-aprendizados)
- [Próximos passos](#-próximos-passos)
- [Autor](#-autor)

---

## 💡 Sobre o projeto

O **User CRUD API** é um projeto Full Stack que permite **cadastrar, listar e remover usuários** através de uma interface moderna em Dark Mode. O frontend em React consome uma API REST feita com Express, que se comunica com o MongoDB Atlas por meio do Prisma ORM.

O objetivo é praticar a integração completa entre frontend, backend e banco de dados, desde o desenvolvimento local até o deploy em produção.

---

## 🚀 Demo

| Serviço | Link |
| --- | --- |
| 🖥️ Frontend | [auth-api-bay-seven.vercel.app](https://auth-api-bay-seven.vercel.app/) |
| ⚙️ API (GET /users) | [auth-api-oxvj.onrender.com/users](https://auth-api-oxvj.onrender.com/users) |

> ⏳ **Aviso:** o backend está hospedado no plano gratuito do Render, então a **primeira requisição pode demorar até ~1 minuto** enquanto o servidor "acorda".

---

## ✨ Funcionalidades

- ✅ Cadastro de usuários
- ✅ Listagem de usuários
- ✅ Remoção de usuários
- ✅ API REST com Express
- ✅ Persistência no MongoDB Atlas via Prisma ORM
- ✅ Interface moderna em Dark Mode
- ✅ Atualização automática da lista após cada ação

---

## 🌐 Tecnologias

**Frontend**

<p>
  <img src="https://skillicons.dev/icons?i=react,javascript,css,vite" alt="Tecnologias do frontend" />
</p>

**Backend**

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,prisma" alt="Tecnologias do backend" />
</p>

**Banco de dados**

<p>
  <img src="https://skillicons.dev/icons?i=mongodb" alt="MongoDB" />
</p>

**Outras ferramentas:** Axios · Prisma ORM · Vercel · Render

---

## ⚙️ Arquitetura

```
┌──────────────┐   HTTP/JSON   ┌──────────────┐    Prisma    ┌───────────────┐
│   Frontend   │ ────────────▶ │   Backend    │ ───────────▶ │ MongoDB Atlas │
│ React + Vite │ ◀──────────── │ Node+Express │ ◀─────────── │               │
│   (Vercel)   │               │   (Render)   │              │               │
└──────────────┘               └──────────────┘              └───────────────┘
```

- **Frontend:** interface do usuário, renderização dos dados e consumo da API com Axios.
- **Backend:** API REST com Express responsável pelas operações de CRUD.
- **Banco de dados:** MongoDB Atlas, acessado através do Prisma ORM.

---

## 📌 Endpoints da API

**Base URL:** `https://auth-api-oxvj.onrender.com`

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/users` | Lista todos os usuários |
| `POST` | `/users` | Cria um novo usuário |
| `DELETE` | `/users/:id` | Remove um usuário pelo ID |

### 🔹 Listar usuários

```http
GET /users
```

**Resposta `200 OK`**

```json
[
  {
    "id": "665f1c2e8b3a4d0012ab34cd",
    "name": "João Pedro",
    "email": "joao@email.com",
    "age": 22
  }
]
```

### 🔹 Criar usuário

```http
POST /users
Content-Type: application/json
```

**Body**

```json
{
  "name": "João Pedro",
  "email": "joao@email.com",
  "age": 22
}
```

**Resposta `201 Created`**

```json
{
  "id": "665f1c2e8b3a4d0012ab34cd",
  "name": "João Pedro",
  "email": "joao@email.com",
  "age": 22
}
```

### 🔹 Deletar usuário

```http
DELETE /users/:id
```

**Resposta `200 OK`**

```json
{ "message": "Usuário deletado com sucesso" }
```

---

## 📦 Como rodar localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior
- Uma conta gratuita no [MongoDB Atlas](https://www.mongodb.com/atlas) (ou um MongoDB local com replica set)
- npm ou yarn

### 1. Clone o repositório

```bash
git clone https://github.com/jotap-tech/user-crud.git
cd user-crud
```

### 2. Backend

```bash
cd backend
npm install
```

Crie um arquivo `.env` (veja [variáveis de ambiente](#-variáveis-de-ambiente)) e execute:

```bash
npx prisma generate
npm run dev
```

A API estará disponível em `http://localhost:3000`.

### 3. Frontend

Em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

O frontend estará disponível em `http://localhost:5173`.

---

## 🔐 Variáveis de ambiente

**`backend/.env`**

```env
DATABASE_URL="mongodb+srv://<usuario>:<senha>@<cluster>.mongodb.net/<database>"
```

> ⚠️ Nunca faça commit do arquivo `.env`. Confirme que ele está no seu `.gitignore`.

---

## 🗂️ Estrutura de pastas

```
user-crud/
├── backend/
│   ├── prisma/
│   │   └── schema.prisma
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
├── print.jpeg
└── README.md
```

> Ajuste a árvore acima conforme a estrutura real do seu projeto.

---

## 🧠 Aprendizados

- Construção de APIs REST com Node.js e Express
- Modelagem e acesso a dados com Prisma ORM + MongoDB
- Integração Frontend ↔ Backend com Axios
- React Hooks (`useState`, `useEffect`) e componentização
- Gerenciamento de estado e atualização dinâmica da interface
- Estilização moderna com CSS (Dark Mode)
- Deploy full stack com Vercel e Render

---

## 🗺️ Próximos passos

- [ ] Editar usuários (`PUT /users/:id`)
- [ ] Validação de dados no backend
- [ ] Tratamento de erros e feedback visual no frontend
- [ ] Autenticação com JWT
- [ ] Paginação e busca de usuários
- [ ] Testes automatizados

---

## 👨‍💻 Autor

<p>
  <strong>João Pedro</strong><br />
  <a href="https://github.com/jotap-tech"><img src="https://img.shields.io/badge/GitHub-jotap--tech-181717?style=flat-square&logo=github" alt="GitHub" /></a>
</p>

---

<p align="center">Feito com 💜 por João Pedro. Se curtiu o projeto, deixe uma ⭐!</p>

# Telas do Sul API

Express API for the Telas do Sul catalog, users, and contact email.

## Screenshot

TODO: add a screenshot or API overview image if you want one on the repo page.

## Features

- Product catalog routes, including price lines
- User and user-type routes
- JWT login
- Contact email sending

Mounted paths in `src/index.js`:

- `/usuarios`
- `/tipos_usuarios`
- `/contato`
- `/variacoes-produto`
- `/linhas-preco`
- `/produtos`
- `/categorias`
- `/subcategorias`

## Tech Stack

- Node.js, Express 5
- Prisma 6 with MySQL
- JWT, bcryptjs, Nodemailer
- Jest and SuperTest

## Getting Started

```bash
npm install
npm run build
npm start
```

For reload during development:

```bash
npm run dev
```

Create a `.env` file. The code reads `DATABASE_URL`, `PORT`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `EMAIL_SENDER`, `EMAIL_SENDER_PASSWORD`, and `EMAIL_RECEIVER`. If `PORT` is unset, the server uses `3000`.

There is no `.env.example` in the repo.

## Tests

```bash
npm test
```

The product tests call `/products`, while the app mounts `/produtos`.

## Project Status

This API serves `telasdosul.com.br-frontend`.

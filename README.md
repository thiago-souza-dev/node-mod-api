# Phrases REST API — Node.js + TypeScript

A REST API with full CRUD over a MySQL database and image upload with resizing.

> Study project from a Node.js + TypeScript course (2022).

## Features

- CRUD for phrases (author + text), stored in MySQL with Sequelize
- A random phrase endpoint
- Image upload with Multer: type filter (jpg/png) and size limit
- Image resize and conversion to JPEG with Sharp
- Central error handler, including Multer errors
- JSON 404 for unknown endpoints

## Tech stack

Node.js · TypeScript · Express · Sequelize · MySQL · Multer · Sharp · dotenv · CORS

## Endpoints

All routes use the `/api` prefix.

| Method | Route | Description |
|---|---|---|
| GET | `/ping` | Health check |
| GET | `/random` | Random number (0–9) |
| GET | `/nome/:nome` | Echo a name |
| POST | `/frases` | Create a phrase (`author`, `txt`) |
| GET | `/frases` | List all phrases |
| GET | `/frase/aleatoria` | Get a random phrase |
| GET | `/frase/:id` | Get a phrase by id |
| PUT | `/frase/:id` | Update a phrase |
| DELETE | `/frase/:id` | Delete a phrase |
| POST | `/upload` | Upload an image (`avatar` field) |

## Running locally

1. Create a MySQL database with a `phrases` table (`id`, `author`, `txt`).
2. Copy `.env.example` to `.env` and fill in your values.
3. Create the `tmp/` and `public/media/` folders.
4. Install and run:

```bash
npm install -g nodemon typescript ts-node
npm install
npm run start-dev
```

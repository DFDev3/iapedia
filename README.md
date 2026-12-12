# IApedia

A directory of AI tools: browse them by category, filter by labels, read and write reviews, and save favorites.

Full-stack TypeScript: a React frontend and an Express + Prisma + PostgreSQL REST API, with JWT authentication and email password reset.

## Features

- **Catalog**: AI tools grouped into categories, with detail pages, banners and pricing type (free, paid, freemium)
- **Labels**: tag tools by pricing, capability, status (popular, new, trending) and specialty (image, text, audio, code…)
- **Search**: find tools by name and browse by category
- **Reviews & favorites**: signed-in users rate tools, write reviews and keep a favorites list
- **Popularity**: view and favorite counts per tool, plus featured and trending sections
- **Accounts**: register, log in, refresh tokens, profile page, forgot/reset password by email
- **Admin**: an admin role with its own page for managing content

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express 5, TypeScript, Zod (env validation) |
| Database | PostgreSQL, Prisma ORM (migrations + seed data) |
| Auth | JWT, bcrypt, Nodemailer (password reset emails) |

## Project Structure

```
backend/
  prisma/          schema, migrations and seed scripts
  src/routes/      auth, tools, categories, labels, users, reviews
  src/middleware/  JWT auth
  src/services/    email
frontend/
  src/pages/       home, categories, tool detail, search, profile, admin, auth
  src/components/  UI building blocks
```

## API Overview

| Route | What it does |
|---|---|
| `POST /api/auth/register`, `/login`, `/refresh` | Accounts and tokens |
| `POST /api/auth/forgot-password`, `/reset-password` | Password reset by email |
| `GET /api/tools`, `/api/tools/:id`, `/api/tools/search/query` | Browse and search tools |
| `POST /api/tools/:id/favorite`, `/api/tools/:id/view` | Favorites and view counts |
| `GET /api/categories`, `/api/labels` | Categories and labels |
| `GET/POST /api/reviews/tool/:toolId` | Read and write reviews |

## Running Locally

Requirements: Node.js 20+ and a PostgreSQL database.

```bash
# Backend
cd backend
npm install
cp .env.example .env      # set DATABASE_URL, JWT_SECRET, SMTP_* and the rest
npx prisma migrate dev    # create the tables
npm run seed              # load sample categories, labels, tools and reviews
npm run dev               # API on http://localhost:$PORT

# Frontend (in another terminal)
cd frontend
npm install
npm run dev               # app on http://localhost:5173
```

## Author

**Deniss Diaz** · [GitHub](https://github.com/DFDev3) · [LinkedIn](https://www.linkedin.com/in/deniss-diaz)

# Auth-with-ts

> Early-stage TypeScript authentication backend scaffold built with Express 5, Drizzle ORM, PostgreSQL, Zod, and Docker Compose.

![Status: Work in Progress](https://img.shields.io/badge/status-in%20progress-amber)

---

## Overview

`Auth-with-ts` is a minimal TypeScript backend starter structured for building a PostgreSQL-backed authentication service using Express 5, Drizzle ORM, and Zod request validation.

## Implementation Status

This repository is currently an **in-progress scaffold** rather than a completed authentication system:

| Component | Status | Notes |
| :--- | :--- | :--- |
| HTTP Server (`src/index.ts`) | **Working** | Starts Express 5 server on port `8080` |
| Express App (`src/app/index.ts`) | **Working** | Configures `express.json()` and root `GET /` health message |
| Database Config (`src/app/db/index.ts`) | **Configured** | Drizzle ORM connected via `node-postgres` (`DATABASE_URL`) |
| `users` Schema (`src/app/db/schema.ts`) | **Defined** | UUID PK, name, unique email, `emailVerified`, password, salt, timestamps + initial migration (`drizzle/0000_white_pepper_potts.sql`) |
| Signup Validation (`src/app/Auth/models.ts`) | **Stub** | `signupPayloadModel` is currently an empty `z.object({})` |
| Auth Controller (`src/app/Auth/controller.ts`) | **Stub** | `handleSignup` method body is not yet implemented |
| Auth Router (`src/app/Auth/routes.ts`) | **Incomplete** | Imported in `src/app/index.ts` but not yet mounted via `app.use(...)`; route handler currently returns a bound reference rather than invoking `handleSignup` |

## Technology Stack

- **Runtime & Language:** Node.js (ESM), TypeScript
- **Framework:** Express `5.2.1`
- **Database & ORM:** PostgreSQL, Drizzle ORM `0.45.4`, Drizzle Kit `0.31.11`, `pg`
- **Validation:** Zod `4.6.5`
- **Local Infra:** Docker Compose

## Project Structure

```text
Auth-with-ts/
├── docker-compose.yml              # Local PostgreSQL service
├── drizzle.config.js               # Drizzle Kit configuration
├── tsconfig.json                   # TypeScript compiler configuration
├── package.json                    # Scripts and dependencies
├── drizzle/
│   └── 0000_white_pepper_potts.sql # Initial users table migration
└── src/
    ├── index.ts                    # HTTP server entrypoint (port 8080)
    └── app/
        ├── index.ts                # Express application factory
        ├── Auth/
        │   ├── controller.ts       # Authentication controller (stub)
        │   ├── models.ts           # Zod request payload schemas (stub)
        │   └── routes.ts           # Auth router (/sign-up)
        └── db/
            ├── index.ts            # Drizzle database client
            └── schema.ts           # PostgreSQL users table definition
```

## Setup & Local Development

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
# Create a .env file with DATABASE_URL pointing to your PostgreSQL instance

# 3. Start PostgreSQL (optional, via Docker Compose)
docker compose up -d

# 4. Run database migrations
npm run db:migrate

# 5. Start in watch mode
npm run dev
```

Available scripts:
- `npm run dev` — compiles TypeScript and restarts server on changes (`tsc-watch`)
- `npm run build` — builds TypeScript output to `dist/`
- `npm start` — runs `node dist/index.js`
- `npm run db:generate` — generates Drizzle migrations
- `npm run db:migrate` — applies Drizzle migrations
- `npm run studio` — opens Drizzle Studio

## Planned Improvements

- Complete `signupPayloadModel` Zod schema and password hashing (salted hash) in `handleSignup`.
- Invoke controller handler properly in `src/app/Auth/routes.ts` and mount `authRouter` in `src/app/index.ts`.
- Remove unused `mysql-core` import from `src/app/db/schema.ts`.
- Add login, session/JWT handling, and `.env.example`.

## Author

**Nimit Jain** — Full-Stack AI Engineer | Software Developer  
[Portfolio](https://nimitjain-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/nimit-jain11/) · [GitHub](https://github.com/jnimit11)

# WABiz AI SaaS Monorepo

A production-ready starter for an **AI WhatsApp Business Assistant** SaaS.

## Stack

- **Frontend:** React + TypeScript + Vite + Tailwind CSS
- **Backend:** Node.js + Express + TypeScript
- **Database:** PostgreSQL + Prisma ORM
- **Auth:** JWT + bcrypt
- **Infra:** Docker Compose for local PostgreSQL

## Folder structure

```text
wa-biz-ai-saas/
├── apps/
│   ├── api/
│   └── web/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── package.json
└── README.md
```

## Quick start

### 1) Install dependencies

```bash
npm install
```

### 2) Start PostgreSQL

```bash
docker compose up -d
```

### 3) Create local environment file

```bash
cp .env.example .env
```

### 4) Generate Prisma client and migrate database

```bash
npm run prisma:generate -w apps/api
npm run prisma:migrate -w apps/api -- --name init
npm run seed
```

### 5) Start web + API

```bash
npm run dev
```

- Web: `http://localhost:5173`
- API: `http://localhost:4000`

## Useful scripts

### Root scripts

```bash
npm run dev
npm run build
npm run seed
```

### API scripts

```bash
npm run dev -w apps/api
npm run build -w apps/api
npm run prisma:generate -w apps/api
npm run prisma:migrate -w apps/api -- --name init
npm run seed -w apps/api
```

### Web scripts

```bash
npm run dev -w apps/web
npm run build -w apps/web
```

## Environment variables

Create a `.env` in the repository root.

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/wabizai?schema=public"
PORT=4000
JWT_SECRET="replace-with-a-long-random-secret"
CORS_ORIGIN="http://localhost:5173"
VITE_API_BASE_URL="http://localhost:4000"
```

## What is included

### Frontend
- SaaS dashboard UI
- KPI cards
- conversation search
- automation toggles
- pricing plans section
- API helper with environment-based URL

### Backend
- health route
- auth register/login routes
- tenant listing
- dashboard summary
- conversations listing
- automation listing
- WhatsApp webhook placeholder route
- centralized auth + error handling

## Next production steps

- Add Stripe/Razorpay subscription billing
- Add Meta WhatsApp Cloud API token management
- Replace mock dashboard fallback with live analytics
- Add RBAC and organization invites
- Add audit logs and message template management
- Add Redis queue for async webhook/event processing
- Add tests and CI/CD

## Suggested Git commands

```bash
git init
git add .
git commit -m "Initial production-ready WABiz AI SaaS scaffold"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

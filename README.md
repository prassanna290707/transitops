# TransitOps
Smart Transport Operations Platform — Odoo Hackathon 2026

## Setup
1. `npm install`
2. Copy `.env.example` to `.env`
3. `npx prisma db push`
4. `npm run db:seed`
5. `npm run dev`

## Demo logins
- fleet@transitops.com / password123 (Fleet Manager)
- safety@transitops.com / password123 (Safety Officer)
- finance@transitops.com / password123 (Financial Analyst)

## Tech stack
Next.js 14, Prisma + SQLite, Tailwind CSS

## Team ownership
- **P1** — Auth, RBAC, Dashboard, integration (`app/login`, `app/dashboard`, `app/api/auth/*`, `lib/auth.ts`, `middleware.ts`, `prisma/seed.ts`)
- **P2** — Vehicle Registry, Driver Management (`app/vehicles`, `app/drivers`, `app/api/vehicles/*`, `app/api/drivers/*`)
- **P3** — Trip Management + dispatch rules (`app/trips`, `app/api/trips/*`)
- **P4** — Maintenance, Fuel/Expense, Reports (`app/maintenance`, `app/fuel-expenses`, `app/reports`, `app/api/maintenance/*`, `app/api/fuel/*`, `app/api/expenses/*`, `app/api/reports/*`)

See `TEAM_PLAN.md` for the full task breakdown, timeline, and git workflow.

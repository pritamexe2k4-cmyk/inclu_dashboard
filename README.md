# IncluHub Dashboard

Role-based operations dashboard for IncluHub's creative-education programme. It supports administrator, educator, and student workflows for team assignment, programme stages, portfolio review, and studio activities.

## Features

- Admin-managed accounts and role-based dashboards
- Team, institute, and educator assignments
- Programme-stage tracking and portfolio approvals
- Creative-project and studio check-in workflows
- Supabase Row Level Security (RLS)

## Stack

Next.js · React · TypeScript · Tailwind CSS · Supabase (Postgres, Auth, Storage) · Vercel

## Requirements

- Node.js compatible with the project's Next.js version
- npm
- Supabase project and environment configuration

## Local setup

```bash
git clone https://github.com/pritamexe2k4-cmyk/inclu_dashboard.git
cd inclu_dashboard
npm install
cp .env.example .env.local
npm run dev
```

Configure Supabase values in `.env.local`. Keep service-role credentials server-side and never commit secrets. Apply SQL migrations in order from `supabase/migrations/`. Open http://localhost:3000.

## Validation

```bash
npm exec tsc -- --noEmit --incremental false
npm run lint
npm run build
npm run test:release-authz
```

See [docs/README.md](docs/README.md) and [supabase/README.md](supabase/README.md) for implementation and database guidance.

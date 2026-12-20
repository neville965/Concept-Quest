# Concept Quest

## Overview

Concept Quest is a gamified learning platform that transforms rote memorization into deep conceptual understanding through missions, challenges, and a Knowledge Passport.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Frontend**: React + Vite (Tailwind CSS, Framer Motion, Wouter)
- **Auth**: JWT tokens (bcryptjs for hashing)

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server (auth, missions, passport, opportunities, admin)
│   └── concept-quest/      # React + Vite frontend (all 9 pages)
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/
│   └── src/seed.ts         # Database seeder
```

## Pages

1. **Landing** (`/`) - Hero, features, sign up/login CTA
2. **Auth** (`/auth`) - Sign up (with avatar picker) and login tabs
3. **Dashboard** (`/dashboard`) - Personal stats, XP, level, progress
4. **Missions** (`/missions`) - Mission cards grid with completion status
5. **Mission Detail** (`/missions/:id`) - Concept explanation + answer submission
6. **Knowledge Passport** (`/passport`) - Portfolio of completions, badges, skills
7. **Opportunities** (`/opportunities`) - Gold Quest only — scholarships, competitions
8. **Profile** (`/profile`) - User stats and avatar
9. **Admin** (`/admin`) - Admin only — manage missions and opportunities

## Access Tiers

- **free** (Free Quest) — basic missions only
- **premium** (Premium Quest) — advanced missions + full passport
- **gold** (Gold Quest) — all missions + opportunities

## Test Accounts (seeded)

| Email | Password | Tier | Admin |
|-------|----------|------|-------|
| admin@conceptquest.com | admin123 | gold | yes |
| gold@conceptquest.com | test123 | gold | no |
| free@conceptquest.com | test123 | free | no |

## Database Tables

- `users` - id, username, email, password, avatar, tier, xp, level, is_admin
- `missions` - id, title, concept, challenge, xp_reward, tier
- `completed_missions` - id, user_id, mission_id, answer, xp_earned, badge
- `opportunities` - id, title, organization, description, link, category

## Gamification

- XP earned per completed mission (base + tier bonus for premium/gold)
- Levels: 1 (0-99 XP), 2 (100-249), 3 (250-499), 4 (500-999), 5 (1000+)
- Badges auto-generated from mission title keywords

## Avatar Options

lion 🦁, eagle 🦅, wolf 🐺, owl 🦉, dolphin 🐬, tiger 🐯, fox 🦊, elephant 🐘

## API Endpoints

All routes under `/api`:
- `POST /auth/signup`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`
- `GET /missions`, `GET /missions/:id`, `POST /missions/:id/complete`
- `GET /passport`
- `GET /opportunities` (Gold only)
- `GET|POST /admin/missions`, `PUT|DELETE /admin/missions/:id`
- `POST /admin/opportunities`, `DELETE /admin/opportunities/:id`

## Seeding

Run: `pnpm --filter @workspace/scripts run seed`

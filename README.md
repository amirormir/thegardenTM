<div align="center">

<img src="docs/screens/logo-garden.png" alt="Garden logo" width="120">

# Garden

**A "Transfermarkt" for an amateur League of Legends league: the whole ecosystem.**

Player values · transfer market · contracts · stats · standings · real-time draft · back office

[![Demo](https://img.shields.io/badge/🌐_Demo-fictional_league-0E6F66?style=for-the-badge)](https://amirormir.github.io/projets/garden/demo/)

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC_11-2596BE?logo=trpc&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_·_Upstash-FF4438?logo=redis&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06B6D4?logo=tailwindcss&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?logo=turborepo&logoColor=white)

</div>

Garden treats an amateur league like a real professional competition. It is the heart of a three-part ecosystem that shares the same vocabulary and the same rating:

- 🐍 [**lol-replay-stats**](https://github.com/Amirormir/lol-replay-stats) — a Python microservice that parses `.rofl` replays and imports match stats automatically;
- 🤖 [**bot-discord**](https://github.com/Amirormir/bot-discord) — 5v5 matchmaking on Discord with a Glicko-2 rating, connected to Garden through an integration API.

## ✨ Features

**Public area** — homepage, transfermarket (player values, comparison, detailed player pages), league (standings, matches, stats, rulebook, history), draft, rank, news and customs.

**Signed-in area** (Auth.js · Discord) — end-to-end team management: roster, budget, contracts, transfers, bets, notifications, profile.

**Admin back office** — full CRUD on players, teams, matches, champions, news, bets, contracts and users; one-click `.rofl` import from a custom match page (the 10 stat rows are pre-filled, then written in a single Prisma transaction).

**Real-time draft** — dedicated Socket.io server: timer, pick/ban state, Redis persistence.

## 🏗️ Architecture

**Turborepo + pnpm** monorepo:

```
thegardenTM/
├── apps/
│   ├── web/            # Next.js 15 site (public + team area + admin)
│   └── realtime/       # Socket.io draft server (timer, pick/ban, Redis)
├── packages/
│   ├── db/             # Prisma (schema, client, seed)
│   ├── draft-engine/   # Reusable draft logic
│   └── ...             # Shared types & configs
└── docs/
```

**Two databases, two jobs**: PostgreSQL (Prisma) for the official league; MongoDB for customs — season 2, leaderboard with tiers, ELO, MVP and ACE. Each world has its own data model.

**Integrations**: Auth.js (Discord), Riot API (player data), Cloudinary (media), Upstash Redis (real time), cron jobs.

## 📸 Preview

| Homepage — the big names of the moment | Player page — value & stats |
|---|---|
| ![Garden homepage](docs/screens/garden1.png) | ![Player page](docs/screens/garden2.png) |

## 🚀 Running the project

**Requirements**: `git`, Node.js ≥ 22.13, pnpm ≥ 10, a reachable PostgreSQL and MongoDB. Python 3.11+ only for the replay import.

```bash
git clone https://github.com/Amirormir/thegardenTM.git
cd thegardenTM
pnpm install
```

Copy `.env.example` to `.env.local` (root) and `apps/web/.env.local`, then fill in:

| File | Variables |
|---|---|
| `/.env.local` | `DATABASE_URL`, `DIRECT_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `RIOT_API_KEY`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `CLOUDINARY_URL` |
| `/apps/web/.env.local` | `MONGO_URL`, `REPLAY_SERVICE_URL` (defaults to `http://127.0.0.1:8000`) |

```bash
# Empty database? Generate the client, push the schema and seed:
pnpm db:generate && pnpm db:push && pnpm db:seed

# Start (web on http://localhost:3004)
pnpm dev
```

`.rofl` import (optional): run [lol-replay-stats](https://github.com/Amirormir/lol-replay-stats) on port 8000 (`lol-stats serve --port 8000`). The service is **decoupled by design**: without it the site still runs, you only lose the automatic stats import.

Other commands: `pnpm build` · `pnpm lint` · `pnpm typecheck` · `pnpm db:migrate` · `pnpm db:studio`. Internal notes and troubleshooting checklist: [`docs/DEV.md`](docs/DEV.md).

## 👤 Author

**Amir Iradi** — Full-stack & AI developer, Montpellier
[Portfolio](https://amirormir.github.io) · [LinkedIn](https://www.linkedin.com/in/amir-iradi-93343a296/) · [GitHub](https://github.com/Amirormir)

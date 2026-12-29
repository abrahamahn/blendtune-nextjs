# Blendtune — Music Streaming Platform for Artists and Creators

Blendtune is a production-music discovery and streaming platform for artists, filmmakers, and content creators, providing real-time waveform visualization, multi-dimensional catalog filtering, creator tools, and session-backed authentication.

## Key Features

- **Audio Playback & Visualization**: Custom Web Audio API player with waveform seekbar, equalizer, and HTTP range streaming.
- **Multi-Dimensional Filtering**: Filter by genre/subgenre, musical key & scale, BPM (with half/double-time), mood, instruments, related artists, and keyword search.
- **Authentication & Sessions**: Argon2/bcrypt password hashing, JWT/cookie sessions, email verification, password reset, and scheduled session cleanup via `node-cron`.
- **Track Metadata & Creator Management**: Time-stamped arrangements, multi-creator IPI metadata, sample clearance tracking, and licensing contact details.

## Technology Stack

- **Frontend (`main/apps/web`, `main/client/*`)**: React 19, TypeScript 6, Vite 8 (Rolldown), Redux Toolkit, custom router (`@router`) and UI/theme layer (`@ui`), FontAwesome, `rc-slider`.
- **Backend (`main/apps/server`, `main/server/*`)**: Fastify 5 (`@fastify/cookie`, `@fastify/static`), PostgreSQL (`postgres`), Argon2, Nodemailer, `node-cron`.
- **Shared (`main/shared`)**: Shared domain types and validation utilities.
- **Quality & Testing**: TypeScript (`tsc --noEmit`), ESLint 10, Prettier, Jest 30 (`@swc/jest`).

## Project Structure

```text
blendtune-nextjs/
├── main/
│   ├── apps/
│   │   ├── web/              # Vite 8 + React 19 SPA (vite.config.mts)
│   │   └── server/           # Fastify 5 API entrypoint & static serving
│   ├── client/
│   │   ├── react/            # Router context, history, and hooks
│   │   └── ui/               # Theme tokens, provider, and shared UI primitives
│   ├── server/
│   │   ├── core/             # Auth, account, creator, tracks, sessions, request context
│   │   ├── db/               # PostgreSQL client and repositories
│   │   └── system/           # Security / JWT utilities
│   └── shared/               # Shared validation and domain types
├── db/                       # SQL backups and migrations
├── scripts/                  # Database migration & status CLI scripts
├── public/                   # Static assets served by Vite / Fastify
└── docs/                     # User manual and developer documentation
```

## Getting Started

### Prerequisites

- Node.js 24+ and `pnpm` (`corepack enable`)
- PostgreSQL database
- Object storage / CDN credentials and SMTP credentials for email flows

### Install & Run

```bash
pnpm install
pnpm db:migrate          # Apply database migrations (or pnpm db:migrate:dry / pnpm db:status)
pnpm dev:api             # Fastify API server (default http://127.0.0.1:8080)
pnpm dev:web             # Vite dev server (default http://localhost:5173, proxies /api -> 8080)
```

## Commands

```bash
pnpm type-check          # TypeScript check (tsc --noEmit)
pnpm lint                # ESLint across the repository
pnpm test                # Jest unit & service test suites
pnpm build               # Production Vite SPA build -> main/apps/web/dist/
pnpm preview:web         # Preview production web build
pnpm start               # Start Fastify server serving API and built SPA
```

## Documentation

- **[User Manual](docs/manual/)** — End-user guides
- **[Developer Guide](docs/dev/)** — Technical documentation and roadmap
- **[Architecture Notes](BLENDTUNE.md)** — Platform architecture and design reference

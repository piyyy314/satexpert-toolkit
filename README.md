<div align="center">

# ◇ SATEXPERT // FIELD SYSTEMS CONSOLE

**SATCOM CALCULATORS · REPOSITORY SIGNALS · PROJECT WORKSPACE**

[![Build](https://github.com/piyyy314/satexpert-toolkit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/piyyy314/satexpert-toolkit/actions/workflows/ci.yml)
[![React](https://img.shields.io/badge/React-in%20package-61dafb.svg?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-in%20package-3178c6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)

*A field-oriented web toolkit for satellite communications calculations, operational reference workflows, repository activity, and lightweight project tracking.*

**License status:** `package.json` declares MIT, but the repository currently has no root `LICENSE` file. A license badge is withheld until the license text and copyright attribution are confirmed.

</div>


## Stack

- **Client:** React, Vite, Tailwind CSS, Radix UI, TanStack Query (`client/`)
- **Server:** Express and TypeScript (`server/`)
- **Storage:** SQLite via Drizzle ORM (`shared/schema.ts`)

## Pages

| Page | Purpose |
| --- | --- |
| Dashboard | Overview |
| Field Toolkit | Field reference tools |
| Link Budget | Link-budget calculator |
| Look Angles | Antenna look-angle calculator |
| Repos / Activity | GitHub repositories and recent events (`/api/github/*`) |
| Projects | Local projects (`/api/projects`) |

## Getting started

```bash
npm install
npm run dev      # development server
npm run check    # type-check
npm run build    # production build to dist/
npm start        # run the production build
npm run db:push  # push the Drizzle schema
```

The server listens on `PORT` when it is set.

## Project layout

```
client/   React front end
server/   Express API, static serving, storage
shared/   Drizzle schema shared by client and server
script/   Build script
```

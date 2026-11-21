# Faceit Helper Client

Web app for looking up CS2 players on [FACEIT](https://www.faceit.com): profile, stats, match history, map performance, bans and regional rankings.

Server: [Faceit_Helper_Server](https://github.com/zdtexus/Faceit_Helper_Server)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Routes](#routes)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Related projects](#related-projects)

## Features

- **Search** by FACEIT nickname, FACEIT profile URL, Steam profile URL, vanity URL or SteamID64
- **Player stats**: overall CS2 statistics with charts
- **Match history**: with infinite scroll
- **Maps**: win rate and performance on each map
- **Bans**: FACEIT ban history
- **Ranking**: top players by region and country
- Light and dark theme

## Tech stack

| Area | Tools |
|---|---|
| UI | React 18, NextUI, Tailwind CSS, Framer Motion |
| State and data | Redux Toolkit, RTK Query |
| Routing | React Router 6 |
| Charts | Chart.js, Recharts |
| Build | Vite, TypeScript, ESLint |

## Getting started

### Prerequisites

- Node.js 18 or later
- [Faceit_Helper_Server](https://github.com/zdtexus/Faceit_Helper_Server) running on `http://localhost:7777`

### Installation

```bash
git clone https://github.com/zdtexus/Faceit_Helper_Client.git
cd Faceit_Helper_Client
npm install
npm run dev
```

The app runs on `http://localhost:3000`.

## Routes

| Path | Page |
|---|---|
| `/` | Search |
| `/:nickname/stats` | Player statistics |
| `/:nickname/matches` | Match history |
| `/:nickname/maps` | Map statistics |
| `/:nickname/bans` | Ban history |
| `/ranking` | Regional and country ranking |
| `/tg-bot` | Telegram bot |
| `/esea` | ESEA (in development) |

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build on port 5000 |
| `npm run lint` | Run ESLint |

## Project structure

```text
src/
  app/          Redux store and RTK Query services
  components/   Reusable UI components and icons
  features/     Redux slices and thunks (player, matches)
  pages/        One folder per route
public/         Static images (maps, favicons)
```

## Related projects

- [Faceit_Helper_Server](https://github.com/zdtexus/Faceit_Helper_Server): the NestJS API this client uses
- [Faceit-helper](https://github.com/zdtexus/Faceit-helper): the first version, in Flask, with a Telegram bot

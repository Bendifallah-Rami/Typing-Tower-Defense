# Typing Tower Defense

A real-time typing game. Words move toward your base, and you destroy each one by typing it before it lands. The game measures your typing speed as you play and adjusts its difficulty to match.

**Play it: https://typing-tower-defense.vercel.app**

![Gameplay: words approaching the base](docs/gameplay.png)

## Features

* **15 waves**, including boss waves. Later waves swap English words for programming keywords.
* **Adaptive difficulty.** Words per minute are measured over a sliding 8-second window, then smoothed, so one fast burst does not cause a sudden jump in difficulty.
* **Accounts, match history and a personal dashboard.**
* **Leaderboard**, sorted by score or by words per minute.

## How it works

| Part | Built with | Role |
| --- | --- | --- |
| `frontend/` | React, TypeScript, Vite, Canvas | Menus in React; the game itself is a separate engine drawn on a canvas |
| `backend/` | NestJS, Prisma, PostgreSQL, JWT | Accounts, saved games, dashboard, leaderboard |

The engine is split into small classes, each with one job: `GameLoop`, `SpawnManager`, `TypingController`, `DifficultyController` and `CanvasRenderer`. React does not redraw the page on every frame.

## Run it locally

You need Node.js and a PostgreSQL database.

**Backend**: create `backend/.env`:

```env
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/typing_tower_defense
JWT_SECRET=a-long-random-value
PORT=3001
```

```bash
cd backend
npm install
npx prisma db push --config prisma7.config.ts
npm run start:dev
```

**Frontend**, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend calls `http://localhost:3001` by default. Set `VITE_API_URL` to use another address.

## API

| Route | Purpose |
| --- | --- |
| `POST /auth/signup`, `POST /auth/login`, `GET /auth/me` | Accounts |
| `POST /sessions`, `GET /sessions` | Save a game, list past games |
| `GET /dashboard` | Personal statistics |
| `GET /leaderboard` | Best players |

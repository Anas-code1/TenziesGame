# Tenzies — Dice Game

> Roll ten dice, hold the values you want to keep, and match them all to win.

## Technology

- **UI:** React 18, JavaScript, CSS
- **Tooling:** Vite
- **Helpers:** `nanoid`, `react-confetti`

## Features

- Ten independently generated dice per round.
- Click a die to hold or release it between rolls.
- Roll only the unheld dice until all ten values match.
- Win-state feedback, keyboard focus management, and a new-game action.

## Run locally

```bash
npm install
npm run dev
```

Use `npm run build` to create a production bundle. A hosted preview is listed at [tenzies-game-ashen-omega.vercel.app](https://tenzies-game-ashen-omega.vercel.app).

## Scope

The repository is a single-player game and does not include published usage or performance metrics.
# XOX ARENA

A futuristic, responsive Tic-Tac-Toe gaming experience built with **React**, **TypeScript**, **Vite**, **Lucide Icons**, and **Web Audio API**.

## Features

- **6 Game Modes**: Player vs Player (local), Player vs AI, AI vs AI (spectator), Best of 3, Best of 5, and Custom Match (configurable target score, player names, difficulty, and first-turn rules).
- **3 AI Difficulty Levels**:
  - **Easy**: Random valid moves.
  - **Medium**: Tactical win/block heuristics.
  - **Hard**: Optimal Minimax with alpha-beta pruning.
- **5 Instant Themes**: Cyberpunk Neon, Midnight Gold, Ice Crystal, Crimson Battle, and Minimal White.
- **Custom Board Symbols**: Neon X/O, Bolt/Ring, Star/Moon, and Prism/Hex.
- **Polished Gameplay & Controls**: Animated stroke symbols, winning laser line overlay, particle burst effects, procedural synth SFX with volume/mute, haptic feedback, undo, restart round, live match timer, and keyboard controls (`1–9` or Arrow keys + Enter).
- **Persistent Stats & Leaderboard**: LocalStorage-backed win rate, consecutive streaks, local player leaderboard, and recent match history.

## Project Structure

```text
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tests/
│   └── gameEngine.test.ts      # Unit tests for win/draw detection & Minimax AI
└── src/
    ├── logic/
    │   └── gameEngine.ts       # Pure game & AI engine
    ├── themes/
    │   └── themes.ts           # 5-theme metadata & switcher
    ├── types/
    │   └── game.ts             # Shared TypeScript interfaces
    ├── utils/
    │   ├── sound.ts            # Procedural Web Audio SFX & haptics
    │   └── storage.ts          # LocalStorage settings, stats & leaderboard
    ├── components/
    │   ├── BackgroundParticles.tsx
    │   ├── GameplayScreen.tsx
    │   ├── MainMenu.tsx
    │   ├── ResultOverlay.tsx
    │   ├── SettingsModal.tsx
    │   ├── StatsModal.tsx
    │   └── SymbolIcon.tsx
    ├── App.tsx
    ├── index.css
    └── main.tsx
```

## Installation & Running Locally

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev

# 3. Build for production
npm run build

# 4. Run unit tests
npm test
```

# 天境象棋 / Tianjing Chess

A browser-based Xiangqi (Chinese chess) game with Pikafish WASM, a five-wave roguelike guard mode, and club/ranked systems.

**Play now:** https://celestialarena.gicp.fun/

<img src="https://aka.doubaocdn.com/s/34K0V2Mpey" width="360" alt="Tianjing Chess homepage">

## What it is

Tianjing Chess is a personal project: a Chinese chess game that runs directly in the browser. No install, no app store, no account required for solo play.

The project started with a small goal: play a game of Xiangqi on a phone without downloading anything. It grew into a single-file browser game with two engines, a short roguelike mode, ranked play, clubs, daily puzzles, and a seven-floor challenge tower.

## What makes it different

Most browser chess games stop at the board.

Tianjing adds **Eight Desolations Guard**, a five-wave roguelike mode:

- You defend a board with four pieces; the heart-lamp in the center is your life.
- After each wave, you choose: take the reward and leave, or go deeper for double rewards.
- If you fail after going deeper, only half of the cleared waves are settled.
- Buffs are offered between waves and can stack up to level 2.

It is a short loop designed for "one more run", not a full chess match.

## Features

- **Two engines**: local engine fallback + Pikafish WASM for stronger play.
- **Eight Desolations Guard**: five waves, risk/reward settlement, eight buffs.
- **Ranked play**: server-side scoring, promotion/demotion protection.
- **Clubs**: create a club, sign in, internal channel, member bonus.
- **Daily puzzle**: three attempts per day, streak rewards.
- **Tower**: seven floors, one puzzle per floor, no ranked-point loss.
- **Blind box**: points-based cosmetics and tickets, no gameplay advantage.
- **Mobile-first**: designed for phone browsers; PWA-style caching and weak-network fallback.

## Tech

- Single HTML build with inline CSS and JS.
- Local chess engine as fallback.
- Pikafish WASM for stronger analysis.
- Public MQTT for the online lobby.
- Supabase for leaderboard, clubs, and cross-device state.
- No self-hosted backend.

This is not a "pure frontend offline toy", and it is not "zero backend". The game is browser-heavy; cloud services handle online state.

## Run locally

Download the single-file build and open it in a browser:

https://aka.doubaocdn.com/s/YcWrVqIFVg

Rename it to `tianjing-chess.html` if you want a shorter filename.

No build step is required for the playable file.

## Status

Active prototype. The core loop is playable, but the project is still being tuned.

Known gaps:

- The Eight Desolations buff pool is still broad; the next step is to consolidate it into clearer archetypes.
- Mobile touch targets and first-run onboarding still need work.
- Club-shared rewards are planned, not finished.
- Public MQTT can be unstable under load.

## Roadmap

- Consolidate Eight Desolations buffs into four clearer builds: cannon, horse, rook, pawn.
- Improve mobile tap accuracy and first-run explanation.
- Add more daily puzzles and tower floors.
- Finish club-shared rewards and server-side settlement.

## Feedback

If you try it, these three things are most useful:

1. Does moving pieces on a phone feel accurate?
2. Is the five-wave guard mode too easy, too hard, or too repetitive?
3. Does the first load finish quickly enough on mobile?

Open an issue here:

https://github.com/tianjing-chess/tianjing-chess-game/issues

Please include your device, browser, and steps to reproduce.

## License

No license has been granted yet. The source is public for review and feedback. Please contact the author before redistributing or using it commercially.

## Acknowledgements

Thanks to the Pikafish project for the WASM engine, and to the open-source tools that made a single-file browser build possible.


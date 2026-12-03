# Retro Space Blaster 2

[![CI](https://github.com/ConjureGanja/Retro-Space-Blaster-2/actions/workflows/ci.yml/badge.svg)](https://github.com/ConjureGanja/Retro-Space-Blaster-2/actions/workflows/ci.yml)
[![Security](https://github.com/ConjureGanja/Retro-Space-Blaster-2/actions/workflows/security.yml/badge.svg)](https://github.com/ConjureGanja/Retro-Space-Blaster-2/actions/workflows/security.yml)

A behind-the-ship rail shooter built as a standalone Devvit Web app. Fly five
routes, fight eight enemy types and bosses, upgrade your ship between levels,
and survive a camera-facing world where threats cannot shoot from behind you.
The five fighters and their rear-view art carry over from the original game.

## Quick start

Requires Node.js 22.13 or newer (Node 24 LTS recommended).

```bash
npm ci
npm run check
npm run local
```

Open the URL Vite prints (usually `http://localhost:5173/game.html`). This
browser preview does not require Reddit or Devvit login.

On Windows, the `scripts` folder also contains setup, local-play, check, and
playtest batch files.

## Play on Reddit

The Devvit app identity is **`space-blaster-2`**, separate from the original
game. Log in and start a private playtest with:

```bash
npm run login
npm run dev
```

The private test install is `r/space_blaster_2_dev`. Run `npm run deploy` to
upload a private version after checks; `npm run launch` is for publishing.

## Game

- Five routes: Violet Nebula, Asteroid Belt, Orbital Station, Ice Moon, and Hive
  Core.
- Keyboard, mouse, gamepad, and landscape touch controls, with separate
  movement, fire, special, and roll actions.
- Three difficulty contracts, persistent yard upgrades, boss fights, and a
  subreddit leaderboard.
- The fixed-step simulation is in `src/client/game/rail/sim.ts`; drawing and
  effects are in `src/client/game/rail/draw.js`.

See [docs/SEQUEL-SETUP.md](docs/SEQUEL-SETUP.md) for development, tests, tuning,
artwork, controls, and level-authoring details.

## Project layout

- `src/client/` — feed card, full-screen game, and client modules.
- `src/server/` — Devvit routes, leaderboard, saves, and rate limiting.
- `src/shared/` — API contracts, save validation, and shared tests.
- `art/` — source artwork and music; generated assets are built locally.
- `.github/` — CI, security, Dependabot, and pull-request configuration.

## License

MIT — see [LICENSE](LICENSE). Press Start 2P font © CodeMan38, SIL Open Font
License.

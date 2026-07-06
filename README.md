# The Exegetical Sandbox (working title — team Lanier X)

Submission for the [Scripture in New Frontiers](https://www.kaggle.com/competitions/scripture-in-new-frontiers) hackathon (YouVersion + Gloo AI, hosted on Kaggle).

A full-screen, vertical Scripture experience that applies short-form-video attention mechanics to real branching theological questions in the text itself. Full concept, architecture, and rules-derived guardrails: [`Hackathon-Stuff/Project Plan.md`](Hackathon-Stuff/Project%20Plan.md) and [`CLAUDE.md`](CLAUDE.md).

## Repo layout

- `client/` — Expo (React Native + `react-native-web`) app; also the Vercel project root, with `client/api/` planned for the serverless proxy that holds the YouVersion and Gloo API secrets.
- `Hackathon-Stuff/` — competition rules and the living project plan.
- `CLAUDE.md` — implementation guardrails distilled from the competition rules.
- `LICENSE` — MIT, covers the whole repo.

## Setup

```bash
cd client
npm install
npm run web    # or: npm run ios / npm run android
```

Requires Node 20.19+, 22.13+, or 24.3+ (`react-native`/`metro` in this Expo SDK don't support odd-numbered Node releases like 21.x — check with `node -v` and switch via `nvm` if needed).

API keys (YouVersion Platform API, Gloo AI Studio API) are never checked into this repo — see `client/.env.example` (added once the backend proxy is scaffolded) and `Hackathon-Stuff/Project Plan.md` → "Backend & API Key Handling" for how they're wired up.

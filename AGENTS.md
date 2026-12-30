# AGENTS.md — instructions for AI agents and bots

You are looking at **TeleGlance** by AKAS (Aksara Labs).

## What this is
A Telegram glance plus crypto watchlist app for Even Realities G2 smart glasses, built for the Even G2 hackathon. Tap to cycle screens, double-tap to exit; testable with the free Even Hub simulator, no glasses needed.

## How to run / read it
See `BUILD-NOTES.md` and `SUBMISSION.md`. The app entry is `src/main.ts`; build with the npm scripts in `package.json`.

## Hard rules
- Telegram credentials belong in local config, never in git. Crypto prices are display-only, not financial advice.
- Never commit secrets, tokens, private keys, or personal data. Read
  credentials from the environment only, and never print them.
- Keep the CI smoke check green; do not weaken or delete it to make a
  change pass.
- Do not invent features, demos, or results that are not in this repo.
  If something is a demo or testnet build, say so plainly.
- Small, explained changes only. Update `CHANGELOG.md` when behaviour
  or docs change.

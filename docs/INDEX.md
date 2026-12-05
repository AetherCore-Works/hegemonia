# Hegemonia Documentation Index

> Self-hosted deterministic geopolitical strategy board game (`v0.6.4`) built as a TypeScript monorepo (`packages/{shared,engine,maps}`, `apps/{server,web}`) with Colyseus, PostgreSQL 18, and Svelte 5.

## Core Guides

- [AGENTS.md](../AGENTS.md): Always-on agent directives, monorepo boundaries, testing/i18n laws, and version integrity rules.
- [README.md](../README.md): Project overview, features, local setup, and Docker deployment guide.
- [PULL_REQUEST_TEMPLATE.md](../.github/PULL_REQUEST_TEMPLATE.md): PR template capturing circumstances, changes, trade-offs, and verification.
- [GAME_DESIGN_MECHANICS.md](GAME_DESIGN_MECHANICS.md): Authoritative game rules, combat resolution, doctrines, cards, and victory conditions.
- [ROADMAP.md](ROADMAP.md): Planned features and milestone progression.
- [CRITICAL_TASKS.md](CRITICAL_TASKS.md): High-priority tasks and critical fixes tracker.
- [.env.example](../.env.example): Environment configuration template for server, PostgreSQL, and web client.
- [package.json](../package.json): Workspace scripts (`pnpm test`, `pnpm build`, `dev`, `sim`).
- [roadmap.json](../roadmap.json): Structured machine-readable roadmap metadata.

## Architecture Decision Records (ADRs)

- [0000-template.md](adr/0000-template.md): Lean MADR template for recording architectural decisions and trade-offs.
- [0001-deterministic-pure-engine-and-state-masking.md](adr/0001-deterministic-pure-engine-and-state-masking.md): Why `packages/engine` is zero-network/zero-DOM, uses `createSeededRng(seed)`, and masks secret state via `createPlayerView`.
- [0002-colyseus-authoritative-server-and-postgres-transactions.md](adr/0002-colyseus-authoritative-server-and-postgres-transactions.md): Why `apps/server` uses Colyseus authoritative rooms and PostgreSQL 18 with transactional commits before broadcasting state.
- [0003-svelte5-zero-emoji-ui-and-runes-i18n.md](adr/0003-svelte5-zero-emoji-ui-and-runes-i18n.md): Why `apps/web` enforces zero-emoji military SVG styling and a zero-dependency 6-namespace Svelte 5 runes i18n runtime (`pt-BR` / `en`).
- [0004-deterministic-combat-and-rules-presets.md](adr/0004-deterministic-combat-and-rules-presets.md): Deterministic combat default (`+10%` entrenchment) and modular presets (`classic_war`, `blitz`, `total_war`).
- [0005-webrtc-radio-and-room-communications.md](adr/0005-webrtc-radio-and-room-communications.md): Colyseus WebRTC signaling (`voice_signal`), `WEBRTC_ICE_SERVERS`, bilateral channels, and tactical pings.
- [0006-identity-argon2id-and-hybrid-avatar-storage.md](adr/0006-identity-argon2id-and-hybrid-avatar-storage.md): Argon2id + `HttpOnly` SHA-256 sessions, Sharp 256×256 WebP avatars, and local/S3 hybrid storage.
- [0007-reconnect-autopause-and-ai-takeover.md](adr/0007-reconnect-autopause-and-ai-takeover.md): 60s reconnection grace, `4001` session takeover, active-turn auto-pause, and bot handover.

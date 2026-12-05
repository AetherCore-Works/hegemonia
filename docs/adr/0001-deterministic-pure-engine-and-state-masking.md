# ADR-0001: Deterministic Pure Engine and Player State Masking

- **Status:** Accepted
- **Date:** 2026-11-21 (retroactive baseline through `v0.6.4`)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `0f635ec` (#45, HEGEM-172..187), `8f0ed20` (#41, HEGEM-179)

## Context and Problem Statement

Multiplayer strategy games fail if client and server diverge, if randomness cannot be replayed in AAR timelapses/tests, or if secret player state (hidden objectives and unplayed cards) leaks over WebSocket broadcasts.

## Decision

1. **Zero-Network / Zero-DOM Pure Engine (`packages/engine`):** Keep game rules pure TypeScript with zero Node.js (`fs`, `net`, `http`), browser (`window`, `document`), or Colyseus imports, driven by `applyAction` and Zod-validated schemas from `packages/shared`.
2. **Seeded Determinism (`createSeededRng(seed)`):** Route all dice rolls and random events through `./rng.ts`; never call `Math.random()`.
3. **Mandatory State Masking (`createPlayerView(state, playerId)`):** Strip opponents' secret `objective` and `cards` before dispatching any state snapshot to clients.

## Options Considered

- **Coupling game rules inside Colyseus `room.ts`:** Rejected because it prevents fast, isolated unit tests (`vitest`) and deterministic AAR replays.
- **Client-side filtering of secret objectives:** Rejected because raw WebSocket frames would still leak hidden information.

## Consequences

- **Positive:** Reproducible combat/AAR replays, fast pure-TS `pnpm test` runs, and zero secret-objective leakage.
- **Negative / Trade-offs:** Every new rule requires updating `packages/shared`, `packages/engine`, `engine.test.ts`, and `apps/server` in lockstep.

## References

- `AGENTS.md` (Section 1 & 3)
- `packages/shared/src/index.ts`, `packages/engine/src/index.ts`, `packages/engine/src/rng.ts`

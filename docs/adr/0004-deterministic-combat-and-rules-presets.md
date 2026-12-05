# ADR-0004: Deterministic Combat Default and Modular Rules Presets

- **Status:** Accepted
- **Date:** 2026-11-21 (retroactive baseline from `v0.6.4`)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `9b485a9` (#39), `0f635ec` (#45, HEGEM-172..187)

## Context and Problem Statement

Pure classic Risk/War dice variance can produce extreme RNG swings in competitive multiplayer matches, while different player groups prefer either fast arcade matches (`blitz`), full geopolitical mechanics (`total_war`), or classic rules (`classic_war`).

## Decision

1. **Deterministic Combat Default (`combatMode: "deterministic"`):** Resolve battles deterministically with seeded mini-rolls and defensive entrenchment bonuses (+10% DEF), while keeping classic dice available as a configurable rule option.
2. **Modular Rules Presets (`CustomRulesConfig`):** Support composable presets (`classic_war`, `blitz`, `total_war`) controlling doctrines, economy, diplomacy, timers (`turnOneTimerSeconds: 60`, `turnTimerSeconds: 120`), and combat mode.

## Options Considered

- **Classic RNG dice only:** Rejected as default due to high frustration in competitive matches and less predictable bot balance simulations.

## Consequences

- **Positive:** Fairer competitive play, reproducible Bot-vs-Bot balance runs (`v064.test.ts`), and flexible match pacing.
- **Negative / Trade-offs:** Both deterministic and classic combat paths must stay covered by unit and invariant tests.

## References

- `packages/engine/src/index.ts`, `packages/engine/src/v064.test.ts`
- `docs/GAME_DESIGN_MECHANICS.md`

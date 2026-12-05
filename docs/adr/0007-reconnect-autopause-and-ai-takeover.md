# ADR-0007: Reconnect Grace Window, Auto-Pause, and AI Takeover

- **Status:** Accepted
- **Date:** 2026-11-18 (retroactive baseline)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `9b485a9` (#39), `apps/server/src/room.ts`

## Context and Problem Statement

Brief mobile/Wi-Fi disconnects or accidental tab refreshes during an active turn should not immediately forfeit a player's match or stall the table indefinitely. Conversely, permanently abandoned seats must be handed over cleanly so the match can finish.

## Decision

1. **60s Reconnection Grace & Session Replacement (`4001`):** Allow disconnected players a 60-second reconnection window and close superseded tabs cleanly with code `4001`.
2. **Active-Turn Auto-Pause:** When the active turn player disconnects, `room.ts` automatically pauses the match timer (`[PAUSA] AUTO-PAUSE (60s)`) until reconnection or timeout.
3. **Configurable AI Takeover (`immediate` / `after_2_turns`):** Support automated bot takeover for disconnected seats according to room rules, preserving deterministic turn progression.

## Options Considered

- **Immediate bot replacement on socket close:** Rejected because a 5-second Wi-Fi blip would hijack a human player's turn.

## Consequences

- **Positive:** Resilient multiplayer UX on flaky networks without deadlocking matches.
- **Negative / Trade-offs:** Room state must track `paused`, `pausedByPlayerId`, and `pausedReason` consistently across reconnects.

## References

- `apps/server/src/room.ts` (`pauseMatch`, `resumeMatch`)
- `apps/server/src/room-membership.test.ts`

# ADR-0002: Colyseus Authoritative Server and Transactional PostgreSQL 18 Persistence

- **Status:** Accepted
- **Date:** 2026-11-21 (retroactive baseline)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `AGENTS.md` (Section 1)

## Context and Problem Statement

Hegemonia requires real-time multiplayer rooms with a 120-second turn timer, automated timeouts, persistent match history/ratings, and crash-safe state recovery without split-brain between in-memory room state and the database.

## Decision

1. **Authoritative Colyseus Rooms (`apps/server/src/room.ts`):** Validate every client action against `@hegemonia/shared` Zod schemas, execute `applyAction`, and broadcast `createPlayerView` snapshots.
2. **Single Persistent Store (PostgreSQL 18 via `pg`):** Store migrations in `apps/server/migrations`. Never reintroduce SQLite or a second persistence engine.
3. **Commit-Before-Publish Invariant:** Match events, snapshots, current state, results, and rating updates must commit atomically; only broadcast new authoritative state after the PostgreSQL transaction commits. Queryable player/match/rating data lives in relational columns, while `jsonb` is reserved for versioned config, actions, and snapshots.

## Options Considered

- **SQLite alongside PostgreSQL:** Rejected to avoid dual-store drift and concurrent write contention.
- **Broadcast before DB commit:** Rejected because a failed transaction would desync connected clients from persisted state.

## Consequences

- **Positive:** Strong consistency between live rooms, match history, and leaderboards.
- **Negative / Trade-offs:** Local DB integration tests require an explicit disposable `TEST_DATABASE_URL` (never dev or prod).

## References

- `AGENTS.md` (Section 1)
- `apps/server/src/room.ts`, `apps/server/migrations/`

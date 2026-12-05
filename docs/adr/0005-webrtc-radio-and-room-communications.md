# ADR-0005: WebRTC Radio Signaling and Room Communications

- **Status:** Accepted
- **Date:** 2026-11-18 (retroactive baseline)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `apps/server/src/communications.test.ts`, `.env.example`

## Context and Problem Statement

Geopolitical multiplayer matches benefit from in-room tactical radio/voice channels, bilateral diplomacy chats, intel intrigue alerts, and allied map pings without requiring an external voice server like Discord.

## Decision

1. **Colyseus WebRTC Signaling (`voice_signal`):** Relay WebRTC offers, answers, and ICE candidates through the authoritative Colyseus room, using `WEBRTC_ICE_SERVERS` (STUN by default, optional TURN JSON array for restrictive NATs).
2. **Structured Room Comms:** Support bilateral diplomatic channels, intel alerts, and allied tactical pings validated by room membership and shared schemas.

## Options Considered

- **Dedicated SFU media server:** Rejected to keep self-hosting lightweight (single Node/Colyseus server + PostgreSQL).

## Consequences

- **Positive:** Zero extra infrastructure for small-group voice/comms; works cleanly behind standard NATs with optional TURN.
- **Negative / Trade-offs:** Mesh WebRTC scales best for board-game room sizes (2–8 players) rather than large lobbies.

## References

- `apps/server/src/room.ts`, `apps/server/src/communications.test.ts`
- `.env.example` (`WEBRTC_ICE_SERVERS`)

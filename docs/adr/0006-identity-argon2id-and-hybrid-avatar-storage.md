# ADR-0006: Argon2id Identity, HttpOnly Sessions, and Hybrid Avatar Storage

- **Status:** Accepted
- **Date:** 2026-11-18 (retroactive baseline)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `apps/server/src/avatar-storage.test.ts`, `apps/server/src/identity.test.ts`

## Context and Problem Statement

Persistent player profiles, match ratings, and custom avatars require secure password hashing, revocable browser sessions, image sanitization, and storage that works both on local single-host Docker setups and S3/R2-backed deployments.

## Decision

1. **Identity & Sessions:** Hash passwords with **Argon2id** and issue `HttpOnly` session cookies backed by SHA-256 hashed tokens in PostgreSQL (`SESSION_TTL_DAYS=30`, `POST /api/auth/logout-all` revocation).
2. **Avatar Pipeline & Hybrid Storage:** Normalize uploaded avatars with `sharp` (256×256 WebP) and store via `LocalAvatarStorage` (`AVATAR_STORAGE_DRIVER=local`, served under `/avatars`) or `S3AvatarStorage` (`AVATAR_STORAGE_DRIVER=s3` for S3/MinIO/R2).

## Options Considered

- **Storing raw user uploads directly on disk:** Rejected due to image-bomb/XSS risks and inconsistent dimensions.
- **JWT-only stateless auth:** Rejected because instant session revocation (`/api/auth/logout-all`) requires server-side session tracking.

## Consequences

- **Positive:** Strong password/session security, safe uniform WebP avatars, and seamless migration from local disk to object storage.
- **Negative / Trade-offs:** Requires `sharp` native bindings in the server image and `TEST_DATABASE_URL` for identity integration tests.

## References

- `apps/server/src/avatar-storage.test.ts`, `apps/server/src/identity.test.ts`
- `.env.example` (`AVATAR_STORAGE_DRIVER`, `S3_*`)

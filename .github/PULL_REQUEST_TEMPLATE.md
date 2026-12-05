## Context & Circumstances (Why)
<!-- What problem, rule balance issue, bug, or milestone motivated this change? Link HEGEM-* issue/PR if applicable. -->

## What Changed
<!-- Concise bullets describing the behavioral or structural changes across shared/engine/maps/server/web. -->
- 

## Trade-offs & Decisions
<!-- Alternatives considered, rejected approaches, balance/determinism risks, or link to an ADR in docs/adr/. -->

## Verification
<!-- Exact commands run and observed result (e.g., pnpm test, pnpm build, engine.test.ts, i18n.test.ts). -->

## Type of Change
- [ ] Game rule / engine / map change
- [ ] Server / PostgreSQL / Colyseus change
- [ ] Web UI / i18n change
- [ ] Bug fix
- [ ] Documentation / tests

## Checklist
- [ ] `pnpm test` passes (map integrity, engine rules, i18n `pt-BR`/`en` parity)
- [ ] `pnpm build` succeeds across all workspace packages
- [ ] New game rules or victory conditions have unit tests in `packages/engine/src/engine.test.ts`
- [ ] Zero Unicode emojis added to `apps/web` (used SVG icons / insignias / flags)
- [ ] Active version (`HEGEMONIA_VERSION`) preserved/synced if releasing
- [ ] Added/updated an ADR in `docs/adr/` if this introduces or changes an architectural decision (and updated `docs/INDEX.md` if new docs were added)

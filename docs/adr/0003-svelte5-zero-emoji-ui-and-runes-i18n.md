# ADR-0003: Zero-Emoji Military UI and Zero-Dependency Svelte 5 Runes i18n

- **Status:** Accepted
- **Date:** 2026-11-18 (retroactive baseline)
- **Deciders:** Hegemonia maintainers
- **Related PRs / Issues:** `82584f4` (#38, HEGEM-135), `ea170c0` (#44, HEGEM-171)

## Context and Problem Statement

Hegemonia targets a serious geopolitical wargame aesthetic with full `pt-BR` (default) and `en` parity across territories, continents, objectives, factions, and social/comms UI without pulling heavy third-party i18n bundles or mixing raw keys into the HUD.

## Decision

1. **Zero-Emoji Military Wargame UI (`apps/web`):** Use Svelte 5 runes (`$state`, `$derived`, `$props`), Tailwind CSS, and SVG icons, military insignias, or national flags—never Unicode emojis.
2. **6-Namespace Runes i18n Runtime (`apps/web/src/i18n/`):** Organize catalogs into `common`, `game`, `map`, `social`, `comms`, and `errors` using Svelte 5 runes and browser `Intl` caches, with `i18n.test.ts` enforcing 100% key parity between `pt-BR` and `en`.
3. **Dynamic Content Resolvers (`apps/web/src/i18n/content.svelte.ts`):** Resolve territory, continent, objective, faction, and badge names through helper functions (`getTerritoryName`, `getObjectiveDescription`, etc.), never passing user-generated chat/bios through translation functions.

## Options Considered

- **External i18n libraries (`svelte-i18n`, `i18next`):** Rejected to avoid bundle bloat and reactivity friction with Svelte 5 runes.

## Consequences

- **Positive:** Fast reactive locale switching, compile-time/test-enforced `pt-BR`/`en` parity, and consistent visual identity.
- **Negative / Trade-offs:** Every new entity or UI label must be added to both `pt-BR` and `en` catalogs and pass `i18n.test.ts`.

## References

- `AGENTS.md` (Section 1 & 5)
- `apps/web/src/i18n/registry.ts`, `apps/web/src/i18n/content.svelte.ts`

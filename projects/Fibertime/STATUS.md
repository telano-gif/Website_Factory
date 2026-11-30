PROJECT: Fibertime speculative redesign
STAGE: DEPLOY
STATE: BLOCKED
LAST_COMPLETED: QA (v2, partial)
NEXT_STAGE: DEPLOY
BLOCKERS: owner review of v2 preview https://fibertime-6fkxgioj6-capital-craft.vercel.app
UPDATED: 2026-11-30

## v2 redesign (owner-directed, 2026-11-30)
- Owner judged v1 "very basic" and asked for a futuristic, alive, premium redesign and a Sakhisizwe-style map.
- DESIGN_SPEC Part A (v2), IMAGERY v2 and CONTENT v2 are complete.
- v2 is built at site commit 4ddcad0 and deployed as a preview: https://fibertime-6fkxgioj6-capital-craft.vercel.app
- v2 QA results: 30/30 interaction tests pass; no console errors or overflow at 4 widths; Lighthouse accessibility and best practices 100, desktop performance 100, mobile performance 93–100.
- Still to do: re-measure layout shift after the glow-layer fix; QA.md and DEPLOY.md are not yet updated for v2.

## Checklist
- [x] Reference URLs supplied (verified 2026-11-30)
- [x] Intake completed (`INTAKE.md`, gate INTAKE_COMPLETE)
- [x] Research completed (`RESEARCH.md`, gate RESEARCH_COMPLETE)
- [x] Design completed (`DESIGN_SPEC.md`, gate DESIGN_COMPLETE)
- [x] Imagery completed (`IMAGERY.md`, gate IMAGERY_COMPLETE)
- [x] Content completed (`CONTENT.md`, gate CONTENT_COMPLETE)
- [x] Build completed (gate BUILD_COMPLETE; site repo below)
- [x] QA complete (`QA.md`, gate QA_COMPLETE on site commit 703fb4d)
- [ ] Deployment verified (only if approved). Preview deployed 2026-11-30: https://fibertime-bmgu57i3u-capital-craft.vercel.app (see `DEPLOY.md`); production not deployed

## Build
- Site repository (private): https://github.com/telano-gif/fibertime-concept (`main`, commit 703fb4d). Local: `~/Projects/fibertime-concept`.
- Stack: Next.js 16 App Router, Tailwind v4, no other runtime dependencies. All routes static.
- Checks: tsc, eslint and next build pass. Rendered inspection at 1440 and 390 on all routes.
- Creative-director review (REVIEW_PROMPT) done 2026-11-30. 8 fixes, then re-verified: 4 widths × 5 routes with no console errors and no overflow. Details are in the site README. This was a build change, so QA must run on commit 733774e or later.
- Deviations and known limitations for QA: see the README "Build record" in the site repo. Main items: the JS budget is above the spec's 90 KB (framework floor about 116 KB), and LCP must be re-measured with Lighthouse.

## Open owner confirmations (non-blocking)
- Brand approach: elevate the existing fibertime identity (logo/wordmark kept) rather than rebrand.
- Any public deployment is labelled an unofficial concept and set to noindex.
- Studio credit name for the concept footer ("CapitalCraft", as in the Tapp/Comtec footers).
- Name of the standalone build repository (proposed: `telano-gif/fibertime-concept`).
- APPROVED 2026-11-30: use of fibertime's own published photos and logo in the concept (IMAGERY.md).
- Note: `Website_Factory` is a public repo. The Fibertime site code and fibertime assets go only to a private standalone repo.

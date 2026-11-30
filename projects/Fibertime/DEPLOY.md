# Deploy — fibertime™ speculative redesign

Per `skills/deploy`. Recorded 2026-11-30.

> **Location note:** `skills/deploy` names `06_deploy/DEPLOY.md`. This project keeps canonical artifacts at the project root.

## Scope approved by the owner

On 2026-11-30 the owner asked to "create a new project called Fibertime and deploy the build as a **preview**" under the `capital-craft` Vercel team, for owner review. A production release was **not** requested.

## Deployment record

| Item | Value |
|---|---|
| Repository / branch | `telano-gif/fibertime-concept` (private) @ `main`, commit `17e6988`. Site code is identical to the QA-verified `703fb4d`; the later commits add only `.vercelignore`, `.gitignore` entries and `vercel.json` (`framework: nextjs`). |
| Vercel team / project | `capital-craft` / `fibertime`, a new project. No existing project was touched. |
| Deployment method | Vercel CLI from the linked local repo (`vercel deploy`). The GitHub → Vercel connection is **not** set up yet, so pushes do not deploy automatically. |
| **Preview URL (for owner review)** | **https://fibertime-bmgu57i3u-capital-craft.vercel.app** (target: preview, status: Ready) |
| Access | Vercel Deployment Protection: viewers must be signed in to Vercel with access to the `capital-craft` team. |
| Environment variables | None are required by the site. `vercel link` wrote a short-lived `VERCEL_OIDC_TOKEN` to `.env.local`; it is git-ignored and `.vercelignore`d, and its value was never printed or committed. |

## Verification (preview, via authenticated `vercel curl`)

- **Routes:** `/`, `/how-it-works`, `/coverage?q=Khayelitsha`, `/help`, `/about`, `/robots.txt` and `/opengraph-image` return 200; an unknown path returns 404.
- **Headers:** `X-Robots-Tag: noindex, nofollow` is present.
- **HTML:** the title is "Uncapped internet you control — fibertime™ concept", and the concept notice is in the server HTML.
- **Visual check of the live preview: not performed by Claude.** It is behind Vercel sign-in, and Claude does not sign in to the owner's accounts. The same site code was rendered and fully QA'd locally (`QA.md`).

## Incident: first deployment became production (resolved for review; production not verified)

**What happened**
1. The first `vercel deploy` (no `--prod`) was automatically assigned to **production**, because Vercel always promotes a new project's first deployment.
2. That deployment also **built nothing**: the project, created with `vercel project add`, had no framework preset, so every route served a Vercel 404.

**Fix**
- Pinned `framework: nextjs` in `vercel.json` (committed).
- Redeployed. The deployment above is a **preview** and serves the full site.

**Current state of the production aliases**
- `https://fibertime-sigma.vercel.app` and `https://fibertime-capital-craft.vercel.app` still point at the empty first deployment.
- They are publicly reachable but show only a Vercel 404. No site content is exposed.
- **Owner decision needed:** leave them, or promote a verified build to production when approved.

## Final state

- **Preview:** deployed and verified at the HTTP level, ready for owner review.
- **Production:** **not deployed**. The gate `DEPLOYED` is **not** set, so the project is not `COMPLETE`.
- **Next action:** the owner reviews the preview, then approves or declines a production release. If approved, also decide on:
  - a custom domain, if any;
  - connecting GitHub → Vercel;
  - accepting QA U1 (mobile LCP) and U2 (JS budget).

---

## v2 preview (2026-11-30)

| Item | Value |
|---|---|
| Repository / commit | `telano-gif/fibertime-concept` @ `3446f8f` (QA v2 build) |
| Vercel | `capital-craft` / `fibertime`, **preview** (target: preview, status: Ready) |
| **Preview URL** | **https://fibertime-5gfwpvvcr-capital-craft.vercel.app** (Vercel sign-in with CapitalCraft team access) |
| Verification (`vercel curl`) | `/`, `/coverage`, `/coverage?q=Kayamandi`, `/how-it-works`, `/help`, `/about`, `/robots.txt` and `/opengraph-image` return 200; an unknown path returns 404. `X-Robots-Tag: noindex, nofollow` is present. The v2 content is in the served HTML (headline, concept notice, geoBoundaries credit, circuit, power-cut illustration). |
| Earlier previews | v1 `fibertime-bmgu57i3u…` and the first v2 `fibertime-6fkxgioj6…` remain as history. |
| Production | **Not deployed.** The aliases `fibertime-sigma.vercel.app` and `fibertime-capital-craft.vercel.app` still point at the empty first deployment (404 only). |

State: preview deployed and verified at the HTTP level. `DEPLOYED` is not set; production needs owner approval.

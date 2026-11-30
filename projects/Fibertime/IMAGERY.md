# Imagery — fibertime™ speculative redesign

Consumes `DESIGN_SPEC.md` §9 (roles), §6.4 (map) and §6.6 (video facade). Written 2026-11-30.

> **Location note:** `skills/imagery` names `02_design/IMAGERY.md`. This project keeps its canonical artifacts at the project root.

## Decisions

1. **Source: fibertime's own published photography, not stock.**
   - These photos show real fibertime people, branding and places, so nothing implies that stock models are customers.
   - They already use fibertime's vertical-slice treatment, which is the "Strands" concept itself.
   - Unsplash was evaluated:
     - Relevant South African candidates exist (for example `Kl7BcOL6I-E`, `ZtrzQEJstX4`, `FRiRxa4FcgM`).
     - But unsplash.com serves automated requests a bot-check wall, so they could not be previewed or fetched from this environment, and there is no Unsplash API integration.
     - Stock also could not depict fibertime's product or people truthfully.
   - Stock remains a documented fallback (see Fallback below).
2. **Three slices, not five.** fibertime's portraits are pre-sliced into **3 panels**, with 2 near-black gaps at fixed positions (measurements below).
   - Build recolours those gaps as brand strands with positioned overlays. That fulfils DESIGN_SPEC §1 and §3.1 (the strand portrait) without cutting through faces.
   - DESIGN_SPEC §3.1's "5 slices" becomes **3 slices**. This is an imagery-driven adjustment within the design intent; the composition and seal are otherwise unchanged.
3. **"Home context" photo → SVG illustration.** No authentic photo of fibertime's router and UPS in a home exists in their published set.
   - Stock would misrepresent the equipment (a Nokia unit, per press; appearance unknown).
   - Home §4 uses a project-drawn **line illustration** in the §9 pictogram style: an abstract router plus battery joined by a strand. It must not imitate any real product.
4. **No leadership portraits.** About uses the typographic list (DESIGN_SPEC §3.5 allows this). It avoids reusing personal photos where they aren't needed.
5. **Storage boundary.** `telano-gif/Website_Factory` is a **public** repository.
   - fibertime's photos and logo must **not** be committed to it.
   - Build fetches the assets below from their source URLs into the **private** standalone site repository (DESIGN_SPEC §13) and optimises them there.
   - This file keeps only URLs and metadata.

## Asset register

| ID | Role / placement | Source | Original size | Status |
|---|---|---|---|---|
| `img-hero` | **Strand portrait**: Home hero (right column; mobile strip) | `https://fibertime.com/wp-content/uploads/2026/06/Fibertime-Opportunity.webp` | 620×800, 36 KB | Selected |
| `img-about` | **Strand portrait variant**: About masthead | `https://fibertime.com/wp-content/uploads/2026/06/Fibertime-Header.webp` | 620×800, 19 KB | Selected |
| `img-crew` | **Community**: How it works masthead / "Sign up at your door" step | `https://fibertime.com/wp-content/uploads/2026/06/Fibertime-Installation_crew.webp` | 700×882, 68 KB | Selected |
| `img-team` | **Team**: About, under the story timeline (full-bleed) | `https://fibertime.com/wp-content/uploads/2026/08/Fibertime_team_26-scaled.webp` | 2560×1707, 791 KB | Selected; must be optimised |
| `logo-light` | Header and footer wordmark on navy | `https://fibertime.com/wp-content/uploads/2026/06/Fibertime-logo-light.svg` (paper text + cyan/yellow shaka) | SVG, 17 KB | Selected; Build minifies it |
| `yt-1…5` | **Story posters**: Home "Real fibertimers" rail (facade) | `https://i.ytimg.com/vi/{id}/hqdefault.jpg` — ids `Bmwk60Qjr2U`, `hW9_0nfr_YY`, `0NG855K76X0`, `dAzClcPB8Zs`, `-jWfzPYD_0w` (all verified 200) | 480×360, ~16 KB | Selected (hotlinked, not stored) |
| `map-za` | **Coverage map outline** (DESIGN_SPEC §6.4) | Natural Earth `ne_50m_admin_0_countries.geojson`, feature `ISO_A3 = ZAF` — `https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson` | MultiPolygon (mainland 355 points + islands) | Selected; Build converts it to a simplified SVG path ≤ 8 KB |
| `ill-home` | **"In every home" illustration** | Drawn for the project (inline SVG) | — | Build creates it |
| `icons` | 8–10 line pictograms (DESIGN_SPEC §9) | Drawn for the project (inline SVG) | — | Build creates it |
| `og` | Social image with a "Concept" label | Generated at build (`next/og`) | 1200×630 | Build creates it |

Not used:
- `Fibertime-Banner.webp`: an ad composite with baked-in text; the R5 seal is redrawn as SVG.
- `fibertime-badge.png`: a map marker; the map uses its own points.
- Leadership portraits.

## Placement and crop

**Slice-gap measurements** (dark columns, % of image width) for strand overlays:

| Image | Gap 1 | Gap 2 | Notes |
|---|---|---|---|
| `img-hero`, `img-about` | 32.26–33.55% | 65.81–68.39% | Gap 2 is twice as wide as gap 1. Overlay strands: gap 1 → yellow, gap 2 → cyan |
| `img-crew` | 32.00–34.29% | 66.29–68.57% | Same system |

Overlays must exactly cover the measured gap (cover = image box × %, `pointer-events: none`). Strands then draw top to bottom on reveal (CONNECT).

**By image:**
- **`img-hero`** (two women laughing over a phone; one in a fibertime "hayzit" tee and branded bucket hat):
  - **Desktop:** full 3 slices, `object-fit: cover`, focal point at 55% / 40% (faces). Displayed ≤ 560px wide, so the 620px source suffices at 1x. 2x screens get the original (slightly soft; acceptable). **Do not upscale.**
  - **Mobile and tablet:** a 28–40vh horizontal crop centred on the faces (y ≈ 35–60%). Keep both faces; the strands stay at the same % positions.
  - The R5 seal overlaps the bottom-left slice, clear of faces.
- **`img-about`** (hands holding a phone showing fibertime.app, bucket hat in the foreground): crop so the phone screen is fully visible, focal point at 40% / 45%.
- **`img-crew`** (two people in "GOT FIBER?" tees walking a township street, a third in a striped kit): on How it works, use a portrait crop on desktop (5 of 12 columns) and 4:3 on mobile, with the focal point at 50% / 45%.
- **`img-team`** (a large crew in striped kits and yellow hats in front of a striped "Madiba Store" under a mast):
  - Full-bleed at 16:9 on desktop, keeping the full group and the striped façade.
  - **Mobile:** 4:3 centred on the store; the sky is cropped first.
  - It is the only "wide" image on the site.

**Treatment** (DESIGN_SPEC §9): full colour, no overlays on faces, no filters. Photos sit on navy or paper with no frame beyond the strands.

## Optimisation

Done in Build, in the private repo.

- Store the originals under `public/media/fibertime/`. Serve them through `next/image` with explicit `width` and `height`, using AVIF then WebP. `sizes` should match each placement.
- **Hero:** `priority` (LCP image) with a `fetchpriority="high"` preload. Mobile variant ≤ 60 KB; desktop variant ≤ 140 KB.
- **`img-team`:** derivatives at 640, 1280 and 1920 widths. Target ≤ 180 KB at 1280. Lazy-load it (it is below the fold).
- **YouTube posters:** `loading="lazy"`, `decoding="async"`, from `i.ytimg.com`, no `maxresdefault` (data budget). Use the `youtube-nocookie.com` embed on tap only.
- **Map:** convert GeoJSON to an SVG path at build-script time (a one-off Node script in the site repo; the output is committed as a TS constant). Simplify to ≤ 8 KB. Equirectangular projection with cos(−29°) longitude scaling. Draw the Lesotho enclave hole as a hole.
- **Logo:** minify the SVG and inline it in the header so the brand mark costs no extra request.

## Licensing and source notes

| Asset | Owner / licence | Use conditions |
|---|---|---|
| fibertime photos and logo | © fibertime™; trademark of fibertime. **Not licensed to us.** | Used to present a concept *to fibertime*. Credit: "Photography and marks © fibertime™; used for concept presentation only." Keep them out of the public factory repo. Owner approval is required before any public deployment (see Open approval below). |
| YouTube thumbnails and videos | fibertime™ channel; YouTube Terms of Service | Embedded via the standard player (nocookie domain) with no download. Thumbnails are hotlinked from YouTube's CDN as part of the embed. |
| Natural Earth outline | Public domain | No attribution required. A courtesy credit goes in the footer data note: "Map outline: Natural Earth". |
| Project SVGs (icons, illustration, seal) | Original work for this project | — |

## Fallback (if fibertime imagery is not approved)

- Replace `img-hero`, `img-about` and `img-crew` with licensed stock, captioned "Illustrative photo".
- Source it via an Unsplash API key or by manual selection. The candidates found above need a visual check for licence (free versus Unsplash+) and fit.
- The strand overlays would then be cut by Build at the same 32% and 66% positions.
- `img-team` has no fallback: About would use the values typography only.

## Open approval (owner)

**Using fibertime's own photos and logo in the concept:** **APPROVED by the owner on 2026-11-30.** The storage boundary (decision 5) and the credit line still apply.

## Gate

`IMAGERY_COMPLETE` — 2026-11-30.
- Every required role in DESIGN_SPEC §9 has a selected asset or a defined substitute.
- Optional roles are resolved (portraits: not used; community: `img-crew`).
- Sources, licences, crops and optimisation targets are recorded.
- The owner approved fibertime imagery use on 2026-11-30.

---

## v2 addendum (2026-11-30, follows DESIGN_SPEC Part A)

No new photography. The v2 "light" layer is **generated**, so there are no stock assets and no new licences:

| ID | Role | Source | Notes |
|---|---|---|---|
| `fx-fibre-field` | Hero background: fibre cables and light pulses | Canvas, drawn at runtime (original) | Paused off-screen; one static frame under reduced motion |
| `fx-light-route` | Home §3 network diagram | Inline SVG (original) | Shows how fibre works in general; not fibertime's actual network |
| `fx-circuit`, `fx-powercut` | Activation circuit; power-cut illustration | Inline SVG (original) | Labelled "illustration" |
| `fx-grain` | Film grain on dark sections | Inline SVG `feTurbulence` data URI (original) | About 300 bytes |
| `map-provinces` | Community map: 9 provinces | **geoBoundaries gbOpen ZAF ADM1** (OCHA ROSEA, Municipal Demarcation Board 2020), simplified, licence **CC BY 3.0 IGO** | **Attribution required:** footer credit "Boundaries: geoBoundaries (CC BY 3.0 IGO)". Replaces the Natural Earth outline. |

The existing photographs (`img-hero`, `img-about`, `img-crew`, `img-team`) and their approvals are unchanged.

Gate: `IMAGERY_COMPLETE (v2)` — 2026-11-30.

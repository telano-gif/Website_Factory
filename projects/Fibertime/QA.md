# QA — fibertime™ speculative redesign

Release gate per `skills/qa`. Run 2026-11-30.
- **Build under test:** `telano-gif/fibertime-concept` @ `703fb4d` (production `next build` + `next start`).
- **Reviewed against:** `INTAKE.md`, `RESEARCH.md`, `DESIGN_SPEC.md`, `IMAGERY.md` and `CONTENT.md`.

> **Location note:** `skills/qa` names `05_qa/QA.md`. This project keeps canonical artifacts at the project root.

## 1. Environment and checks performed

| Area | Method | Result |
|---|---|---|
| Type / lint / build | `tsc --noEmit`, `eslint .`, `next build` | Pass. All routes static (○). |
| Routes | 5 routes + `?q=` deep link + unknown route, production server | 200 ×6; unknown route → 404 page |
| Links | Crawl of every `<a>` on every route | 0 broken internal, 0 missing anchors. 14/14 external return 200 (fibertime.com, fibertime.app, ask.fibertime.com, 3 legal PDFs, voucher terms, careers, wa.me ×3, Instagram, X, Facebook). |
| Metadata / SEO | Title, description, OG image, `lang`, robots | Present on all routes. `noindex, nofollow` on all pages, plus `X-Robots-Tag` header and `robots.txt` disallow-all (intentional, see §5). |
| Semantics | h1 count, heading order, landmarks, image alts, accessible names | One h1 per page; no heading-level skips; `main`/`nav`/`footer` present; 0 images without `alt`; 0 unnamed controls. |
| Console | Edge (Chromium) headless at 1440 / 1024 / 768 / 390 × 5 routes | 0 errors, 0 page errors (the only entry is the deliberate 404 test). |
| Overflow | Same sweep | No horizontal overflow at any width. |
| Lighthouse 13.6 | Mobile (simulated slow 4G, mid-tier CPU) and desktop, each route | See §1.1 |
| Interaction / keyboard | 24 scripted tests (puppeteer-core + Edge), all off-site requests blocked | 24/24 pass. See §1.2 |
| Content fidelity | Rendered text of every route scanned for banned claims and required facts | Pass after one fix. See §3 |
| Visual | Full-page and section captures at 4 widths; manual review vs DESIGN_SPEC and Tapp/Comtec | Pass. See §4 |

### 1.1 Lighthouse (final build `703fb4d`)

| Route | Perf (mobile) | Perf (desktop) | A11y | Best pr. | SEO* | LCP (mobile) | CLS | TBT | Weight |
|---|---|---|---|---|---|---|---|---|---|
| `/` | 94 | 100 | 100 | 100 | 66 | 3.0 s | 0.001 | 100 ms | 322 KiB |
| `/how-it-works` | 98 | 100 | 100 | 100 | 66 | 2.5 s | 0 | 50 ms | 350 KiB |
| `/coverage` | 100 | 100 | 100 | 100 | 66 | 0.8 s | 0 | 70 ms | 293 KiB |
| `/help` | 99 | 100 | 100 | 100 | 66 | 0.8 s | 0 | 100 ms | 295 KiB |
| `/about` | 95 | 100 | 100 | 100 | 66 | 2.9 s | 0 | 90 ms | 348 KiB |

\*SEO is 66 only because `is-crawlable` fails, by design (noindex concept). No other SEO audit fails.

### 1.2 Interaction tests (all PASS)

**Navigation and focus**
- The skip link is the first tab stop and targets `#main`.
- Nav links show a visible 2px focus ring.

**Search and coverage**
- Home hero search does client-side navigation to `/coverage?q=Mamelodi`, which shows the "live in Mamelodi" state.
- Combobox:
  - options appear while typing;
  - ArrowDown sets `aria-activedescendant`;
  - Enter picks an option and focuses the result.
- A partial query ("Soweto") is **not** reported as covered; it offers "Soweto on Sea" as a suggestion.
- The not-found WhatsApp CTA is a plain link that opens in a new tab.
- No form posts to any external endpoint.

**Day Strip and other controls**
- The Day Strip exposes 2 + 4 radio inputs.
- Choosing group with 1 day auto-jumps to 7 days (R60), and the 1- and 2-day options are disabled for group.
- TV tabs: ArrowRight selects the next tab.
- FAQ items open with Enter.

**Mobile menu**
- Opening it moves focus inside, focus stays trapped, and Esc closes it and returns focus to the toggle.
- On mobile, all visible buttons and inputs are ≥ 44px tall (after fix D5).

**Robustness**
- `prefers-reduced-motion`: nothing starts hidden.
- With JavaScript disabled: nothing is stuck invisible, and the hero search still submits to `/coverage`.
- Video facade: no YouTube request before the click; the `youtube-nocookie.com` embed loads only after it.
- No page errors during any test.

## 2. Pages and routes inspected

- `/`, `/how-it-works` (all anchors: `#steps`, `#prices`, `#top-up`, `#devices`, `#power`, `#faq`).
- `/coverage`: empty, found (`Khayelitsha`, `Mdantsane`, `Nyanga`, `Kayamandi`, `Galeshewe`, `Mamelodi`, `KwaDabeka`) and not-found (`Soweto`).
- `/help`: every task opened.
- `/about`, and the 404 page.
- Mobile menu, sticky action bar, concept bar.

## 3. Defects by severity

There were no BLOCKER defects.

### Found in QA and fixed (Build → QA loop; all re-verified on `703fb4d`)

| # | Severity | Defect | Fix |
|---|---|---|---|
| D1 | **HIGH** | `/coverage` layout shift **CLS 0.309**: the `useSearchParams` Suspense fallback was shorter than the page, so the footer jumped when it swapped. | The fallback is now the real explorer with an empty query, making the swap layout-identical. CLS is 0 and mobile performance went 85 → 100. |
| D2 | MEDIUM | WCAG AA contrast failure: `cyan-deep` #00758A on paper-2 is 4.37:1 (About careers link). The design-stage table only measured it on paper. | Token changed to #006B7E: 5.02:1 on paper-2, 5.55:1 on paper. A11y on About is now 100. |
| D3 | MEDIUM | Content rule violation: Help said WhatsApp is "Fastest for account and connection help", an unsupported superlative banned by CONTENT.md §0. | Changed to "The main channel for account and connection help." in both the site and `CONTENT.md`. |
| D4 | LOW | The 404 page reused the home title. | Added its own title, "Page not found". |
| D5 | LOW | The concept bar's "Hide" button was 36px tall on mobile (< 44px target). | Raised to 44px. |
| D6 | LOW | The mono font was preloaded and competed with the hero image for bandwidth on slow connections. | Mono preload removed (it is used only for small labels). |

### Found in the creative-director review before QA (fixed in `733774e`; re-verified here)

- **Lost spaces in links:** "Voucherterms", "onask.fibertime.com".
- **Fragile scroll reveals:** sections could be left invisible after fast flings or in captures, and caused dev hydration warnings.
- **About values:** overflowed at 768px.
- **Map:** had no orientation labels.
- **Weak "In every home" illustration.**
- **Wrapped "1 million+" stat.**
- **Help grid:** opening one item stretched its row.
- **Coverage headline:** broke badly.

Full list in the site repo README.

## 4. Design and content fidelity

**Design fidelity: PASS.**
- The "Strands" concept is carried through:
  - the hero strand portrait and R5 seal;
  - the Day Strip (the signature component);
  - the strand step sequence and the money-model diagram;
  - the strand illustration;
  - the SVG coverage map with no tiles;
  - strand edges and the closing band.
- Tokens, type roles, the CONNECT / LIGHT / SETTLE motion vocabulary and the responsive recomposition match DESIGN_SPEC.
- Documented, accepted deviations:
  - 3 slices instead of 5 (IMAGERY);
  - the desktop coverage map sits beside the search;
  - Help uses two independent columns;
  - the logo is served as a cached `<img>`.
- There is no fallback to a generic template, no card-grid filler and no section that exists only because a template expected it.

**Content fidelity: PASS.**
- **Prices:** every price on the site matches `products.ts` and RESEARCH §3: R5/R10/R30/R120 single; R60/R200 group; "—" (with screen-reader text "Not available") for group 1–2 days.
- **Reach figures:** only the official ones appear (43 townships, 7 provinces, 1 million+ fibertimers).
- **Speed:** only "up to 100Mbps".
- **Excluded claims:** no load-shedding claims, no press metrics, no partner or investor names beyond the voucher retailers and Hollard, and no testimonials other than fibertime's own videos.
- **Coverage list:** all 43 names exactly as published, including "Orange Farms" and "Booysen Park" with no city label. The concept disclaimer is present on every page.

## 5. Unresolved issues (non-blocking)

| # | Severity | Issue | Recommendation |
|---|---|---|---|
| U1 | MEDIUM | Mobile LCP is 2.9–3.0s on `/` and `/about` under Lighthouse's **simulated slow 4G** (spec target: < 2.5s on real 4G). The hero is about 24 KB; the time is network latency plus 2 preloaded fonts (about 61 KB). Desktop scores 100. | Accept for the concept. If it goes public, try a smaller mobile hero variant or a system-font fallback for the body text. |
| U2 | MEDIUM | **JS budget deviation:** about 148 KB first load against the spec's 90 KB. The Next.js 16 runtime alone is about 116 KB; project code is small, and TBT is ≤ 100ms everywhere. | The owner should accept a re-based budget (≈150 KB) or ask for a lighter stack. |
| U3 | LOW | SEO category is 66 because the site is deliberately `noindex`. | Keep while the site is a concept. |
| U4 | LOW | The studio credit name is a default ("CapitalCraft"). | Owner to confirm. |

**Not covered by this QA** (stated honestly):
- Real iOS Safari, Firefox and physical Android devices were not tested; only Chromium (Edge) was used, including mobile emulation.
- No screen-reader pass with NVDA or VoiceOver; only semantics and accessible names were checked automatically.
- No real-network field measurements.

## 6. Adversarial questions

| Question | Answer |
|---|---|
| Is it the approved design or a template? | The approved design. The signature components exist and work. |
| Is the company clear within seconds? | Yes. The first viewport has the promise, price anchor, "no contract / debit order / credit check", the area search and fibertime's own people. |
| Is anything AI-generic or filler? | No filler sections. All copy is traceable to CONTENT.md. |
| Does mobile look intentionally designed? | Yes. The search is in the first viewport, the portrait is recomposed into a strip, there are Map/List tabs and a sticky action bar. |
| Is motion helping? | Yes. It is short and tied to the concept, and it is fully disabled with reduced motion or no JavaScript. |
| Could a visitor misunderstand a factual claim? | The main risk, partial coverage matches, is fixed and tested. Prices are dated "as published, November 2026". |
| Is any CTA, route or form broken? | No. All are verified. |
| What would a demanding client notice first? | Strong brand fidelity. Possibly the slow-4G load time on Home/About (U1). |

## 7. Release recommendation

**Gate: `QA_COMPLETE`.** No BLOCKER remains. The one HIGH (D1) is fixed and verified. Technical checks pass, visual inspection is complete, fidelity is acceptable and the required flows work.

**Recommendation: approve for a private, `noindex` concept deployment**, subject to:
- the owner's explicit go-ahead to deploy (STATUS: "only if approved");
- acceptance of U1 and U2.

Deploy consumes `telano-gif/fibertime-concept` @ `703fb4d` and this file.

---

# QA — v2 "Light, delivered" (2026-11-30)

**Build under test:** `telano-gif/fibertime-concept` @ `3446f8f` (production build), against DESIGN_SPEC Part A and the IMAGERY/CONTENT v2 addenda. The v1 results above apply to v1 only.

## Checks

| Area | Result |
|---|---|
| Type / lint / build | Pass. All routes static. |
| Routes, links, anchors | 200 on all routes and 404 on unknown; 0 broken internal links or anchors; all external links 200. |
| Semantics | One h1 per page; no heading-level skips (after fix V2-4); 0 unnamed controls; 0 images without alt. |
| Console / overflow | 0 errors; no horizontal overflow at 1440 / 1024 / 768 / 390 on all routes. |
| Interaction | **30/30 pass**: v1 suite plus the v2 instruments (activation circuit, power-cut toggle, map province zoom, area card with derived province and city, Booysen Park "unconfirmed"). |
| Layout shift | ≤ 0.0014 on every route under a mobile viewport and 4× CPU throttle. Lighthouse CLS is 0–0.001. |
| Anchor links | `/how-it-works#power` lands correctly (76px, below the sticky header). |
| Reduced motion / no JS | Nothing starts hidden. The canvas draws one static frame; packets, pings and sweeps are off. |

## Lighthouse 13.6 (mobile simulated slow 4G; desktop preset)

The machine was measurably slower this session: v1's own Home and Help scored 80 and 92 against 85–94 earlier. A **v1 baseline was built from git and measured in the same session** for comparison.

| Route | Perf mobile | Perf desktop | A11y | Best pr. | SEO* | LCP | CLS | TBT |
|---|---|---|---|---|---|---|---|---|
| `/` | 79 (v1 same session: 80) | 95 | 100 | 100 | 66 | 3.5 s | 0 | 450 ms |
| `/how-it-works` | 68–94 (noisy) | 99 | 100 | 100 | 66 | 3.1–3.6 s | 0.001 | — |
| `/coverage` | 79–99 | 86–100 | 100 | 100 | 66 | 0.9–1.2 s | 0 | — |
| `/help` | 86 (v1 same session: 92) | 100 | 100 | 100 | 66 | 0.8 s | 0 | — |
| `/about` | 72–95 | 98 | 100 | 100 | 66 | 2.9–3.4 s | 0.001 | — |

\*SEO is 66 only because the site is deliberately `noindex`.

## Defects found and fixed (Build → QA loop)

| # | Severity | Defect | Fix |
|---|---|---|---|
| V2-1 | HIGH | Fibre field drew over the hero/closing copy and hurt legibility (mobile worst). | Masks keep the light field out from behind the text. |
| V2-2 | HIGH | Layout shift 0.13–0.43. Causes: the mono font swap re-wrapped the map's status line, and glows positioned as % of section height moved when fonts loaded. | Map status line stacked on mobile; the glows became one background layer per section (backgrounds can't shift). Now about 0. |
| V2-3 | HIGH | Main-thread cost on Home (TBT up to 1.6 s in this session). Causes: glow "breathing" under the grain blend repainted whole sections; idle animations off-screen; 43 idle map pings. | Static glows; `content-visibility:auto` on Home sections below the hero; canvas at 30fps with fewer segments, started after load and idle; only the selected beacon pings. Home now matches v1. |
| V2-4 | MEDIUM | Coverage area card was an h3 directly under the h1. | Card heading is h2 on /coverage and h3 inside Home's section. |
| V2-5 | MEDIUM | "up to" was split from 6h/100Mbps in the stat tiles (CONTENT rule). | "up to" is rendered with the value. |
| V2-6 | MEDIUM | `content-visibility` on anchor pages made `#power` land 445px off. | Scoped to Home and the closing band only. |
| V2-7 | LOW | Map chips were 40px tall (< 44px touch target). | 44px. |
| V2-8 | LOW | Dev server served stale CSS after transient module errors (tooling, not a site defect). | Restarted the dev server; verified on production builds. |

## Fidelity

- **Design:** DESIGN_SPEC Part A is implemented:
  - fibre-field hero;
  - lit portrait frames;
  - light-swept headlines;
  - glows and grain;
  - light route;
  - activation circuit;
  - power-cut illustration;
  - Day Strip instrument;
  - province map with zoom, beacons, border light and glare, and area cards;
  - light-horizon closing band;
  - v2 inner pages.
- **Content:**
  - v2 strings match the CONTENT v2 addendum.
  - Every derived map field is labelled as derived from fibertime's pins. Booysen Park is flagged.
  - Province count from the pins is 7, matching fibertime's own claim.
  - No new factual claims were added.

## Remaining (non-blocking)

- Mobile LCP is about 3.5 s under simulated slow 4G (same as v1; unchanged image weight).
- Lighthouse variance on this machine is high. Field data would settle the real figures.
- Not tested: physical iOS/Android devices, Firefox, Safari, screen readers.

**Gate: `QA_COMPLETE (v2)`.** No BLOCKER; every HIGH is fixed and re-verified. Deployment to production still needs owner approval.

# Design Spec — fibertime™ speculative redesign

> **v2 (2026-11-30, owner-directed redesign).** Part A below supersedes the v1 *visual layer*:
> - concept expression
> - colour use
> - motion
> - hero
> - diagrams
> - map
>
> v1 §2 (audience), §3 (architecture and copy slots), §4 (type families), §6.1–6.6 (component logic), §10–11 (responsive, a11y and performance rules) and the factual constraints stay in force unless Part A overrides them.

## Part A — v2 design audit and direction: "Light, delivered"

### A1. Owner feedback (verbatim intent)

- The site is "very basic". Nothing shouts premium.
- No visual animations, no diagrams.
- The brand colouring needs to pop.
- It must feel alive and futuristic: cables in the background, different lighting, what makes an ISP unique.
- fibertime's uniqueness: **bringing the technological advantage to people in informal settlements** in South Africa.
- A **Sakhisizwe-style map**: every community plotted, with more information on each place.
- Visitors must leave thinking **"this company is from the future."**

### A2. Audit of the v1 build (what fails the brief)

| # | Finding | Severity |
|---|---|---|
| 1 | The concept ("strands") is stated but barely *felt*: two coloured bars on a photo and a stripe edge. It does not read as technology. | High |
| 2 | Flat lighting. Every section is a single flat fill (navy or paper), with no depth, glow, atmosphere or light source. ISPs sell an invisible product, and the site never shows it. | High |
| 3 | Brand colour is under-used. Cyan and yellow appear as thin accents; the high-energy brand is muted into a corporate navy/paper scheme. | High |
| 4 | Motion is limited to fade-ups and line draws. Nothing is alive at rest; nothing responds to the visitor. | High |
| 5 | The diagrams are static icon rows (steps, money model). Nothing *demonstrates* the product: light travelling into a home, power cuts, devices connecting. | High |
| 6 | The map is a flat silhouette with dots: no provinces, no place detail, no sense of a network. | High |
| 7 | The paper sections dominate (≈40%). The site feels like a brochure, not a technology brand. | Medium |
| 8 | Proof and the future angle are absent: the story of "world-class tech in the township" is told only in one About line. | Medium |

### A3. Concept: "Light, delivered"

Fibre carries the internet as **light**. fibertime runs that light into homes the industry skipped, so the site is built around one image: **pulses of light travelling down glowing fibre, arriving in township homes.**
- Light is the brand's "material". Cyan is the fibre glow; yellow is the power and the energy of the people.
- **Positioning line** (Content): technology from the future, delivered to township homes today. The future is not *for* someone else.
- **Tone:** night-time city, but warm. The light comes *home*; it is never cold sci-fi.
- **Guardrail:** people stay real, in full colour. Light frames and outlines them but never covers faces. No stereotypes.

### A4. Visual system changes

**Canvas**
- Dark-first. A new deep canvas `night` #030B1C sits under navy #062043.
- Light sections are reduced to about 20% and used for reading-heavy content (prices, FAQ, team).
- Every dark section has a **light source**: radial glows in cyan or yellow placed off-axis, plus a 3% film-grain noise for depth.

**Colour energy**
- **Cyan** becomes emissive: text glow on key numerals, cyan-to-white gradients on light pulses, and `box-shadow` glow on active elements.
- **Yellow** remains the CTA and "power" colour.
- A single **light gradient** (cyan → white → yellow) is reserved for pulses and highlighted words.
- Contrast rules from v1 §5 still apply to all text. Glow is decoration on top of AA-passing colours.

**Type**
- Same families.
- Hero display goes larger, with a **light sweep** across the key line (a CSS gradient clipped to text, animated once on load and then on hover).
- Mono **HUD labels** with brackets and coordinates, e.g. `[ 01 ]` and `33.92°S 18.42°E`.

**Surfaces**
- "Instrument panels": dark glass panels (navy 70% plus a 1px cyan hairline at 20%, plus an inner highlight).
- Used **only** for interactive instruments (Day Strip, map card, simulators). They are never decorative cards.

### A5. Signature components (new)

1. **Fibre field (hero background)**
   - A full-bleed `<canvas>` with about 18 bundled fibre cables (bezier curves) sweeping from the edge of the screen towards the hero photo.
   - Light pulses (additive glow) travel along them; some arrive at the photo frame, which glows on arrival.
   - The cables respond to the pointer with a slight parallax and bend.
   - Performance rules:
     - DPR capped at 1.5;
     - paused when off-screen or when the tab is hidden;
     - one static frame under reduced motion;
     - no library, under 6 KB.
2. **Photo "plug-in" frame**
   - The hero photo sits in a lit frame.
   - The strand gaps (IMAGERY) become **lit fibres**: a cyan and a yellow vertical light, with pulses running down them.
   - A corner HUD reads `[ LIVE ] KAYAMANDI → 43 TOWNSHIPS`, built only from the published 43-area count.
3. **Light route diagram** (Home §3, replaces the static strand sequence)
   - An SVG network: **Internet → fibre into the township → your street → your home (router + UPS) → your devices**.
   - Light packets travel the route continuously; stations light up as the visitor scrolls (scroll-linked, native scroll).
   - Each station has a one-line caption (Content).
   - It shows how fibre works and does not depict fibertime's actual network topology; captions avoid any network claims.
4. **Day Strip v2**
   - Cells become **light segments**: the chosen days fill with a travelling light, and the price counter rolls.
   - It lives in an instrument panel on a dark section.
5. **Activation circuit** (replaces the static money model)
   - Voucher → Balance → Product → Activate as a circuit with a **switch**.
   - Pressing "Activate" (a real button) sends current through the circuit, and the house and devices light up with "You're online".
   - It teaches the model by doing.
6. **Power-cut simulator** (Home §4)
   - A toggle labelled "Simulate a power cut".
   - The street goes dark and the router stays lit on UPS, while a mono readout shows `UPS · up to 6h`.
   - It is a demonstration only; copy says "illustration".
7. **Community map** (Sakhisizwe-style; Home teaser and full on /coverage)
   - SA's **9 provinces** from geoBoundaries (CC BY 3.0 IGO; attribution in the footer). Provinces with fibertime areas glow.
   - **43 beacons** (pulsing nodes) and a slow light trace around the national border. Clusters split into individual nodes when zoomed.
   - **Select** (from a node, the search or the list):
     - the map **zooms smoothly** to the province (viewBox transition);
     - the node pings;
     - an **info card** slides in with: name, status "Live", province, nearest major city with distance, coordinates (HUD), "fibre reaches streets in stages", and the WhatsApp register CTA.
   - Province chips filter the list.
   - Province and city are **derived from fibertime's published pin**, and the card says so. Conflicting pins (Booysen Park, Saulsville) show "Location as published — unconfirmed" with no province.
8. **Ambient life**
   - A pointer **spotlight** on dark sections (desktop only).
   - **Magnetic** primary buttons with a glow.
   - Section headings reveal with a **light wipe**: a clip-path with a glowing leading edge.
   - The closing band becomes a **"light horizon"**: cables converging into a glow, with the CTA.

### A6. Motion rules (v2)

- **Vocabulary:** CONNECT, LIGHT and SETTLE, plus **PULSE** (light travelling along a path) and **SWEEP** (light across text or surfaces).
- **PULSE runs at rest.** This is the "alive" requirement, so it is held to three rules:
  - GPU-cheap: canvas, or SVG `stroke-dashoffset` / `offset-path`;
  - paused off-screen;
  - stopped under `prefers-reduced-motion`, which shows a static, lit frame.
- No scroll-jacking; scroll-linked effects use native scroll position only.
- **Budgets:**
  - total project JS for effects ≤ 25 KB gzipped;
  - no WebGL or 3D libraries;
  - CLS stays 0, and mobile Lighthouse performance should not drop below 85;
  - the mobile hero uses a lighter canvas (fewer cables, 30 fps cap).

### A7. Library and reference basis

- **Design Library:**
  - `05_INTERACTION/storytelling.md`: the light route is a scroll-revealed sequence with native, reversible scroll.
  - `04_MOTION` principles: motion explains a relationship, namely light travelling to the home.
  - `09_DESIGN_RECIPES/technical-authority.md`: product demonstration over adjectives.
- **Sakhisizwe map:** the owner's project. The *principles* are adopted:
  - one shared selection state across map, search and card;
  - lit provinces;
  - the selected node pings;
  - a light traced around the border.
  
  The implementation is original, and no Sakhisizwe code, copy or assets are reused.
- **Tapp DNA:** HUD telemetry overlays and alive backgrounds, used here with restraint.
- **Comtec DNA:** precise drawn instruments and a named motion vocabulary.

### A8. Gate

`DESIGN_COMPLETE (v2)`, 2026-11-30, owner-directed.
- **Invalidated:** IMAGERY, CONTENT, BUILD, QA and DEPLOY must be re-run for v2.
- **Unchanged:** facts, prices and the honesty rules (concept bar, noindex, no submissions).

---

## Part B — v1 spec (architecture, logic and constraints retained)

Consumes `INTAKE.md` and `RESEARCH.md` (`R§n` = research section). Written 2026-11-30.
- **Brand:** elevate fibertime's existing identity (wordmark, shaka mark, navy/cyan/yellow, stripes). Do not rebrand.
- **Quality bar and DNA:** Tapp and Comtec (§12).

## 1. Concept: "Strands"

fibertime's signature motif is alternating cyan and yellow **vertical stripes** (hero, banners, merchandise) and **vertically sliced photographs** [observed on fibertime.com]. The redesign reads those stripes as what the company actually lays: **strands of fibre**.

- A strand runs from the network to the street, into the home and onto the device.
- Every structural element of the site is drawn from that one idea:
  - section dividers
  - the step sequence
  - the coverage map's connections
  - the photo slicing
  - the day-strip pricing
- **The second idea is the "day".** fibertime sells *days, not data* (R§3), and the brand promise is control (R§5).
  - The day is the unit the interface is built around: a strip of day cells that light up.

**One-line brief:** *Bold, sunny, kasi-proud internet that you switch on by the day — explained so clearly that nobody ever "pays but isn't connected".*

**Avoid** (Design Library failure modes):
- SaaS card grids
- gradients and blobs
- glassmorphism
- stock heroes
- identical section structures

## 2. Audience → UX priorities

The audience is mobile-first and often on prepaid mobile data. 78.9% of households get online via mobile (R§4).

**Priority order of journeys (R§8):**
1. **Is it in my area?** → coverage search. This is the primary CTA everywhere.
2. **What does it cost and how does it work?** → day strip, steps, and the voucher→balance→product→activate model.
3. **I'm a fibertimer** → fast lane to fibertime.app and help (a persistent secondary CTA).
4. **Who are you?** → About.

**Design implications:**
- Plain language and large tap targets.
- The first viewport shows what fibertime is, the price anchor (R5/day) and the area search.
- Light pages, with no autoplaying media.

## 3. Page architecture

Five routes, no more. This is a static site with no server routes.

| Route | Purpose | Sections (in order) |
|---|---|---|
| `/` Home | Explain, reassure, convert | §3.1 |
| `/how-it-works` | Full product logic and price list | §3.2 |
| `/coverage` | Area search, map, A–Z list | §3.3 |
| `/help` | Top tasks → official help and WhatsApp | §3.4 |
| `/about` | Story, values, leadership | §3.5 |

**Global chrome:**
- **Concept bar.** A thin top bar on every page: "Independent design concept — not fibertime's official website. ↗ Visit fibertime.com". Dismissible per session, but always present in the footer.
- **Header.**
  - Wordmark (left).
  - Nav: How it works · Coverage · Help · About.
  - Secondary link "fibertime.app ↗" and a primary pill "Check your area".
- **Footer.** Navy, with a stripe edge on top. Columns:
  - Explore (the 5 routes).
  - Help: WhatsApp 078 886 1090, support@, ask.fibertime.com.
  - Legal: links out to the official PDFs.
  - Social: Instagram, X, Facebook.
  - Bottom row: "© fibertime™ marks belong to their owner. Independent concept by CapitalCraft — not affiliated with or endorsed by fibertime." (The studio name is to be confirmed by the owner.)

### 3.1 Home

1. **Hero** (navy, full first viewport minus the concept bar).
   - **Left column:**
     - mono eyebrow: `43 TOWNSHIPS · 7 PROVINCES · FROM R5 A DAY`
     - display headline (the brand promise of control; wording set at Content)
     - one-line lede
     - the **area search field**, inline: input plus pill button "Check". It submits to `/coverage?q=`.
     - a text link below it: "Already a fibertimer? Top up on fibertime.app ↗"
   - **Right column: the "strand portrait".** One photograph in 3 vertical slices (fibertime's own pre-sliced photography; gap positions in IMAGERY.md), separated by strands in yellow and cyan.
     - On load the strands draw top to bottom (the CONNECT gesture, §8). The slices then settle with a 1–2% vertical offset each.
     - A circular **"R5 · 1 day" seal** overlaps the bottom-left slice. It is a reinterpretation of fibertime's R5 roundel: navy/yellow, with type set on a circle path.
2. **"Days, not data"** (paper).
   - **Left:** short explanation.
   - **Right: the Day Strip** (§6.1). This is the pricing selector and the signature component.
   - Below it, a **ruled promise list** (not cards), 4 rows with a mono number and a one-line claim: No contract · No debit order · No credit check · Pause any time.
3. **"From your door to online in four steps"** (paper-2, a slightly darker tone).
   - A horizontal **strand sequence** (§6.2) with 4 stations: Sign up → Installed free → Top up → Activate.
   - Under station 3–4, the **money model diagram** (§6.3): voucher → balance → product → activate. This is the fix for the top support issue.
4. **"In every home"** (navy, asymmetric).
   - A large line illustration bleeds off the left edge: an abstract router and battery joined by a strand, in the pictogram style. Per IMAGERY.md, there is no authentic photo, so it must not imitate a real product.
   - **Right: three big figures** in a vertical stack, display numerals with mono captions:
     - `R0` installation, router and UPS
     - `up to 6h` online in a power cut
     - `up to 100Mbps` uncapped, no throttling
   - Note: the copy must say "power cuts", not load-shedding (R§6).
5. **"Top up anywhere"** (yellow band with navy type: high-energy, brand-true). Three-column ruled layout:
   - **Spaza shop & retailers:** voucher names as chips.
   - **The fibertime™ voucher:** PEP, Ackermans and Shoprite Group, as typographic wordmarks, not logos.
   - **In the app:** Capitec Pay, card.
6. **Coverage teaser** (navy).
   - **Left:** the SA strand map (§6.4) at small size, with all 43 points pulsing once on reveal.
   - **Right:** "Live in 43 townships", a search field and an "A–Z list" link.
7. **Real fibertimers** (paper).
   - A horizontal rail of fibertime's own YouTube stories, using the **click-to-load facade** (§6.6).
   - Caption: "Stories from fibertime's YouTube channel".
8. **Closing band** (navy with full-width stripes behind the type at 12% opacity).
   - Headline (Content).
   - Two CTAs: primary "Check your area", secondary "Top up on fibertime.app ↗".

### 3.2 How it works

1. **Masthead** (navy, compact). Title, lede, and an anchor sub-nav: Steps · Prices · Top up · Devices · Power.
2. **Steps.** The same strand sequence, vertical and expanded, each station with 2–3 lines plus "what you need".
3. **Prices.**
   - The Day Strip at full width.
   - Then a **full price table**: Single (1d R5, 2d R10, 7d R30, 30d R120) / Group (7d R60, 30d R200). It has a sticky header row on mobile.
   - **The four words:** a 4-column glossary of Voucher / Balance / Product / Activation.
4. **Top up.** Voucher channels (as on Home, expanded). Steps to top up. A fibertime™ voucher block covering the from-R20/R50 note and the 3-year validity.
5. **Devices.**
   - Single vs group.
   - Adding a device, TV pairing (two routes as tabs: "TV has a browser / no browser", §6.5).
   - "Your neighbour can't use your product".
6. **Power & reliability.** UPS, up to 6h, and the "if it's down" 5-check list.
7. **FAQ accordion** (6–8 items drawn from R§3), with an "All answers on ask.fibertime.com ↗" link.
8. **Closing band.**

### 3.3 Coverage

1. **Masthead** with a large search: a combobox with type-ahead over 43 names (§6.4).
2. **Result panel** (live region):
   - **Found:** "fibertime™ is live in {Area}", plus "fibre reaches streets in stages", plus next steps:
     - sign up when a rep visits, or at the community info desk
     - "Register on WhatsApp ↗" (opens fibertime's real WhatsApp with a pre-filled message; the user sends it, never the site)
   - **Not found:** "We don't have "{q}" on the list yet".
     - Up to 3 closest-name suggestions.
     - A register-interest path: WhatsApp ↗ / community@ email ↗. No promise of a date.
3. **Map + list split.** Desktop: map 7 columns, A–Z list 5 columns, with a filter-as-you-type list. Mobile: tabs "Map / List" (§6.5).
4. **Data note:** "Areas as published by fibertime on ask.fibertime.com, snapshot 30 Nov 2026. A pin marks an area, not a street."

### 3.4 Help

1. **Masthead** with the WhatsApp primary CTA ("Chat on WhatsApp: 078 886 1090") and the safety note: "Never share your PIN or OTP".
2. **Six task tiles as a 2×3 ruled index, not floating cards:** Get online now · Top up a voucher · Internet not working · Where to buy vouchers · Connect a TV · Moving house.
   - Each expands inline (accordion on mobile, disclosure on desktop) to 3–5 steps.
   - Each has a deep link "Full answer on ask.fibertime.com ↗" to the matching anchor (R§3, e.g. `#top-up`, `#no-internet-checks`, `#any-voucher`, `#smart-tv`).
3. **Contact strip:** WhatsApp, support@ and community@ (for new areas).

### 3.5 About

1. **Masthead:** "Opportunity lives on the internet" (the official About line, R§1) with the strand portrait in a variant crop.
2. **Story timeline** as a vertical strand with nodes:
   - 2010: the founder's moment
   - Nov 2022: Kayamandi proof of concept
   - today: 43 townships, 1 million+ fibertimers (official claims only)
3. **Values:** Access · Optimism · Community. Three large typographic statements, each on its own stripe colour (cyan / yellow / paper). These are deliberately not cards.
4. **Leadership:** directors and management as a typographic list (name, role). Portraits only if the Imagery stage approves the use of fibertime's published portraits.
5. **Careers line:** "No open roles right now. Tell fibertime your story ↗" (links to the official careers page).
6. **Closing band.**

## 4. Typography

Three families, self-hosted via `next/font` (Latin subset, `display: swap`).

| Role | Family | Use |
|---|---|---|
| Display | **Bricolage Grotesque** (variable, 600–800, optical size on) | headlines, big numerals, seal type |
| Text/UI | **Figtree** (variable, 400–700) | body, nav, buttons, forms |
| Data/annotation | **JetBrains Mono** (400–500) | eyebrows, figure captions, prices in the strip, data notes |

**Rationale:**
- Bricolage gives fibertime a warm, characterful voice; their current font is generic Open Sans.
- Figtree is highly legible at small sizes for plain-language reading.
- Mono annotation carries over the Comtec/Tapp DNA (numbered eyebrows, FIG captions), here used for "data about your day".

**Scale (fluid between 360 and 1440px):**

| Role | Size | Line-height | Tracking | Other |
|---|---|---|---|---|
| Display | clamp(2.75rem, 1.6rem + 5vw, 6rem) | 0.95 | −0.035em | weight 750 |
| H2 | clamp(2rem, 1.3rem + 3vw, 3.75rem) | 1.0 | −0.03em | weight 700 |
| H3 | clamp(1.25rem, 1.1rem + 0.6vw, 1.625rem) | 1.15 | −0.01em | weight 650 |
| Lede | clamp(1.0625rem, 1rem + 0.4vw, 1.3125rem) | 1.55 | — | — |
| Body | 1.0625rem (17px) | 1.6 | — | measure ≤ 64ch |
| Small | 0.875rem | 1.5 | — | — |
| Eyebrow | 0.75rem | — | 0.14em | mono, uppercase, weight 500. Pattern: `01 —— LABEL` (number, 32px rule, label) |
| Big numeral | Bricolage at clamp(3.5rem, 2rem + 6vw, 7.5rem) | — | — | tabular figures; mono caption below |

`text-wrap: balance` on headings and `pretty` on paragraphs. Never all-caps for body or button text.

## 5. Colour

These are brand colours from the live logo and CSS (R§1 observation), extended with neutrals.

| Token | Hex | Role |
|---|---|---|
| `navy` | #062043 | Primary dark canvas, primary text on light |
| `navy-2` | #0B2C55 | Raised dark surface, dark borders |
| `ink` | #0A1B33 | Body text on paper |
| `paper` | #F4F3EC | Primary light canvas (warm off-white; derived from the logo's #EFEFE5) |
| `paper-2` | #EAE8DE | Alternate light section |
| `white` | #FFFFFF | Inputs, map panel |
| `cyan` | #01D9F3 | Brand accent: strands, focus on dark, active day cells, links on dark |
| `cyan-deep` | #00758A | Cyan for text and links **on light** (4.83:1 on paper) |
| `yellow` | #FBE639 | Primary CTA fill, highlights, seal, yellow band |
| `slate` | #4A5B72 | Secondary text on light (6.23:1) |
| `mist` | #B9C6D6 | Secondary text on navy (9.35:1) |
| `error` | #B42318 | Form errors on light |

**Contrast rules (measured):**
- Paper, white, cyan, yellow and mist on navy all pass AA for normal text (9.35–16.2:1).
- Navy on yellow is 12.7:1, so the **primary button is yellow with navy text**.
- **Cyan and yellow fail on paper** (1.54 and 1.15). On light canvases they are only fills or strands, never text or meaningful icons. Use `cyan-deep` for text there.
- Focus ring: 2px `cyan` on dark and 2px `navy` on light, with a 3px offset.

**Proportion:** navy ≈ 45%, paper ≈ 40%, yellow ≈ 8%, cyan ≈ 5% (strands and state). Cyan and yellow mean *energy and state*. Don't spray them as decoration.

## 6. Components and patterns

### 6.1 Day Strip (signature; pricing selector)

- **Controls:**
  - Devices toggle (segmented): `1 device` / `Up to 5 devices`.
  - Duration chips: `1 day · 2 days · 7 days · 30 days`.
- **Visual:** a row of 30 day cells (desktop 30×1; mobile 10×3). Cells for the chosen duration light up in cyan, left to right (the LIGHT gesture, 18ms stagger).
- **Readout:** the price in Bricolage (e.g. `R30`), a mono line `7 DAYS · 1 DEVICE · UNCAPPED`, and an effective-per-day hint where it's useful (e.g. "≈ R4 a day"). Show only exact arithmetic on official prices.
- **Valid combinations only (R§3):**
  - Group with 1 or 2 days is disabled. The note reads "Group products start at 7 days".
  - Switching to group when 1 or 2 days is selected jumps to 7 days and announces the change.
- **CTA:** "Check your area" (primary), plus "How to buy this ↗" (to `/how-it-works#top-up`).
- **Accessibility:**
  - The toggle and the chips are radio groups.
  - The readout is `aria-live="polite"`.
  - The cells are decorative (`aria-hidden`).
- **Data:** a single typed products array in `content/products.ts`, the only source of prices across the site.

### 6.2 Strand sequence (steps)

- **Desktop:** horizontal, with stations as 14px nodes on a 2px strand. The strand draws as the section enters (CONNECT), and each node lights in turn.
- **Mobile:** vertical. The strand runs down the left at 24px, with content to the right.
- **Station anatomy:** mono number, H3 title, 2 lines, optional "you'll need" chip.

### 6.3 Money model diagram

- Four tokens in a row: **Voucher → Balance → Product → Activate**, with chevron strands between them.
- Each token: pictogram (simple 2px line icon), word, and one line of meaning.
- **A highlighted state shows "You're online"** only after Activate. It is the visual answer to "I paid but I'm not connected".
- Mobile: a 2×2 grid with the strands turning corners.

### 6.4 Coverage search + strand map

**Search:**
- An ARIA combobox (`role="combobox"` + listbox).
- Normalised matching: lowercase, strip spaces, hyphens and "kwa"/"kwa " variants. Prefix match first, then contains, then Levenshtein ≤ 2 for suggestions.
- Keyboard: ↑/↓/Enter/Esc. Max 8 options.

**Map:**
- An inline **SVG outline of South Africa** with no tile server (zero map-tile data cost).
  - Source: the Natural Earth admin-0 outline (public domain), simplified to under 8 KB. Build fetches it.
  - Projection: simple equirectangular with cos(lat) correction; lat/lng from the published snapshot.
- **Points:**
  - 6px navy dots with a cyan ring.
  - Clustered metros (Cape Town, Johannesburg/Pretoria, Nelson Mandela Bay, eThekwini, Buffalo City) get a count bubble at small sizes. Clustering is by distance in projected space.
- **Selection:**
  - Selecting a result highlights its point. A strand draws from the point to the label.
  - Hover or focus on a point shows the name.
  - Points are also listed in the A–Z list for keyboard and screen-reader users. The map itself is `aria-hidden` and has a text equivalent.
- **Booysen Park (C6):** show the name only, with no city label anywhere.
- **Data:** `content/coverage.ts` holds `{ name, lat, lng }[]` (43 entries), plus `snapshotDate` and `sourceUrl`.

### 6.5 Tabs

Used for Map/List (mobile) and the TV routes. Roving tabindex, an unmistakable selected state (yellow underline 3px + bold), and no layout jump.

### 6.6 Video facade

- **Before tap:** a poster from `i.ytimg.com` (hqdefault, lazy) plus a play button. Nothing from YouTube loads until it is pressed.
- **On tap:** the `youtube-nocookie` iframe is swapped in with autoplay.
- **Label:** "Plays from YouTube".

### 6.7 Buttons and links

- **Primary:** pill (999px), yellow fill, navy text, Figtree 600 at 1rem, height 52px (mobile) / 48px (desktop). Hover lightens to `#FFF07A` and the arrow nudges 3px.
- **Secondary:** pill with a 1.5px border in the current text colour, transparent fill.
- **External links:** a trailing ↗ and `rel="noopener"`, plus a visually hidden "(opens fibertime's site)" for screen readers.
- **Text links:** an underline that wipes in from the left on hover (as in the reference DNA). They are underlined at rest in body copy.

### 6.8 Header and mobile nav

- **Header:** 72px, sticky, navy. On scroll down it compacts to 60px with a 1px `navy-2` border.
- **Mobile:** a full-height sheet with large links (Bricolage 2rem), the search field at the top, and the WhatsApp and fibertime.app links at the bottom. Focus is trapped while open; Esc closes it.
- **Mobile sticky action bar:** after the hero leaves the viewport, a 64px bottom bar appears with "Check your area" (primary) and "Top up ↗". It hides while the on-screen keyboard is open and on `/coverage`.

### 6.9 Section header

Eyebrow (`01 —— LABEL`) plus an H2, with an optional lede. Left-aligned on a 12-column grid (columns 1–7). Never centred stacks except in the closing band.

### 6.10 Accordion

Native `<details>/<summary>` with a styled marker (a + turning into −), a 1px rule between items, and no boxes.

## 7. Spacing and grid

- **Base unit 4px.** Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 160.
- **Shell:** `max-width: 80rem`. Gutter `clamp(1.25rem, 4vw, 3rem)`. A narrow shell of `48rem` for prose.
- **Grid:** 12 columns (desktop ≥1024), 8 (tablet 640–1023), 4 (mobile <640). Column gap 24px desktop, 16px mobile.
- **Section rhythm:**
  - Desktop: tall 160 / standard 112 / compact 72.
  - Mobile: 96 / 72 / 56.
  - Home sequence: hero (full) → 112 → 112 → tall → compact (yellow band) → 112 → standard → tall closing.
- **Radius:** pills for controls. 6px for inputs, map panel and video posters. 0 for sections and rules. No rounded "card" boxes.
- **Strand divider:** 6px stripes of cyan / yellow / paper / navy, used **only** at the top of the footer and of the closing band, and as hero strands. It must not appear between every section.

## 8. Motion

There is one vocabulary, in `lib/motion.ts` and CSS custom properties. It uses CSS transitions and keyframes and a single IntersectionObserver that adds `data-in`. **There is no animation library and no smooth-scroll library.**

| Gesture | What it means | Implementation | Timing |
|---|---|---|---|
| **CONNECT** | a strand is laid between two things | SVG `stroke-dashoffset` or `scaleY`/`scaleX` from the origin | 700ms, ease-out-expo `cubic-bezier(0.16,1,0.3,1)` |
| **LIGHT** | something is now on or active (a day cell, a node, a point) | background/opacity, cyan | 160ms per cell, 18ms stagger |
| **SETTLE** | content arrives | opacity 0→1, translateY 16px→0 | 450ms, ease-out-quint `cubic-bezier(0.22,1,0.36,1)`, stagger 70ms |

**Rules:**
- Reveals fire once.
- Only transform and opacity animate (plus stroke-dashoffset on small SVGs).
- Nothing moves on idle except a single 1.6s map-point pulse on reveal.
- With `prefers-reduced-motion: reduce`, every gesture resolves instantly (final state) and the hero strands render drawn.
- Without JavaScript, content is visible: the hidden states are scoped under `html.js`.

## 9. Imagery (roles for the Imagery stage)

| Role | Where | Brief |
|---|---|---|
| **Strand portrait** | Home hero; About masthead (variant crop) | One person at home and online: phone or laptop, daylight, real interior, joyful but natural. A vertical composition. **Resolved:** fibertime's pre-sliced 3-panel photography (IMAGERY.md `img-hero`, `img-about`). |
| **Home context** | Home "In every home" | **Resolved:** a project-drawn SVG illustration instead of a photo (IMAGERY.md `ill-home`). |
| **Community** (optional) | How it works masthead | A street or info desk with a fibertime presence (reps, branded hats). Only fibertime's own imagery. Stock must never pose as fibertime customers. |
| **Story posters** | Home "Real fibertimers" | fibertime's YouTube thumbnails (their content, via the facade). |
| **Leadership portraits** (optional) | About | **Resolved:** not used; typographic list. |

**Treatment:**
- Photos sit full colour on navy, with no colour overlays or duotone over faces.
- Slicing happens with strands, not filters.
- Every image needs alt text describing people respectfully (Content).
- Formats: AVIF/WebP with explicit width and height. Hero ≤ 140 KB at mobile size.

**Icons:** a single set of simple 2px line pictograms, drawn for this project (8–10 total: voucher, wallet, box, power, router, tv, phone, pin, chat, shield).

## 10. Responsive strategy (recompose, don't stack)

- **Hero:**
  - Desktop: two columns (text 6 / portrait 6).
  - Tablet: the portrait becomes a 3-slice band *above* the text at 40vh.
  - Mobile: the headline comes first, then the search, then a short 3-slice strip (28vh) with the seal, so the search stays in the first viewport on a 360×740 screen.
- **Day Strip:** cells go 30×1 → 15×2 → 10×3. On mobile the controls stack: devices toggle on top, duration chips in a 4-column row.
- **Strand sequence:** horizontal on desktop and tablet, vertical on mobile.
- **"In every home":** photo plus stack on desktop. On mobile the photo is a 4:3 crop on top, and the figures become a 3-row list.
- **Yellow band:** 3 columns, then 1 column with rules.
- **Coverage:** split view on desktop; Map/List tabs on mobile, with the search fixed at the top of the masthead.
- **Help:** the 2×3 index becomes a 1-column accordion.
- **Test widths:** 360, 390, 768, 1024, 1280, 1440. No horizontal overflow (`overflow-x: clip` on the body as a safety net only).

## 11. Accessibility and performance constraints

**Accessibility:**
- WCAG 2.2 AA.
- Skip link, landmarks, one H1 per page.
- Visible focus everywhere. Tap targets ≥ 44px.
- Zoom must not be disabled (the current site disables it, R§7).
- `lang="en-ZA"`.

**Performance budget (data-conscious audience):**
- Home ≤ 350 KB transferred on first load at mobile size.
- JS ≤ 90 KB gzipped (framework included).
- LCP < 2.5s and CLS < 0.05 on mid-range Android over 4G.
- No third-party requests before interaction except fonts (self-hosted, so none). That means no analytics, no map tiles, and YouTube only on tap.

**Metadata:**
- Per-page titles and descriptions.
- `robots: noindex, nofollow` in metadata and `robots.txt`, because this is an unofficial concept.
- No Organization JSON-LD, which would impersonate the company.
- An OG image is generated at build time and carries "Concept" in it.

## 12. Reference synthesis

### Tapp and Comtec (owner's projects: quality and DNA)

| Taken (principle) | From | How it appears here |
|---|---|---|
| One governing metaphor drawn through the graphics (survey/blueprint lines; sensor HUD) | Comtec, Tapp | "Strands", with a CONNECT gesture |
| A named, finite motion vocabulary in one file, with shared easing curves | Comtec `lib/motion.ts`, Tapp `lib/motion.ts` | CONNECT / LIGHT / SETTLE (§8) |
| Numbered mono eyebrows and figure-style captions | Comtec | `01 —— LABEL`, mono data lines |
| Documented contrast decisions in the token file | Tapp `globals.css` | §5 tokens with measured ratios, copied into `globals.css` comments |
| Alternating dark and light bands, with a strong closing CTA band | Both | Navy/paper rhythm plus closing band |
| Next.js App Router, Tailwind v4 `@theme` tokens, `next/font` self-hosting, content in typed `content/*.ts` | Both | Same stack (§13) |
| Restraint: whitespace, rules rather than boxes, asymmetric composition | Comtec | Ruled lists, the 12-column asymmetric grid |
| Real photography plus brand overlays, partner/retailer presence | Tapp | The strand portrait (slicing rather than overlay); typographic retailer wordmarks |

**Deliberately not taken:**
- Tapp's dense HUD overlays: too noisy for a data-conscious mobile audience.
- Comtec's smooth scroll (Lenis) and GSAP: weight.
- Both palettes, marks, copy and distinctive compositions.

### Design Library (read: `DESIGN.md`, `00_DESIGN_PRINCIPLES.md`, plus the files below)

| File | Decision it contributes |
|---|---|
| `06_NICHE_PATTERNS/consumer-brand.md` | A brand-led, coherent art direction; a community-content rail; tactile delight without slowing the journey |
| `09_DESIGN_RECIPES/conversion-focused.md` | One primary action (area check) repeated contextually; proof at decision points; the objection list (no contract / debit order / credit check) next to pricing |
| `05_INTERACTION/storytelling.md` | The strand sequence reveals steps progressively, with native, reversible scroll and no pinning |
| `05_INTERACTION/filters-and-tabs.md` | The Day Strip radio groups, the Map/List and TV tabs, with an unmistakable selected state |
| `03_VISUAL_SYSTEMS/typography.md` | Small role-based type system (display / text / data) |
| `03_VISUAL_SYSTEMS/colour.md` | Tokens defined by role; dark surfaces composed separately; explicit states |
| `10_REAL_DESIGN_SYSTEMS/airbnb.md` | Task-oriented nav; one high-voltage accent (yellow) unifying the CTA and search; friendly pill controls for a consumer service |

## 13. Implementation notes and priorities

**Stack:**
- Next.js (App Router, current major, matching Tapp/Comtec), TypeScript, Tailwind v4.
- Static rendering for all routes; no API routes; no form submission anywhere.
- Dependencies: `next`, `react`, `react-dom`, `tailwindcss` only. No icon library: the line pictograms are inline SVG.

**Repository:** an independent **private** repo (e.g. `telano-gif/fibertime-concept`), per the factory. Created at the start of Build; the owner confirms the name. The site code and fibertime assets never go into the public factory repo (IMAGERY.md, decision 5).

**Content files:**
- `content/products.ts` (prices)
- `content/coverage.ts` (43 areas)
- `content/help.ts`
- `content/site.ts` (contacts, links, the concept disclaimer)
- Content-stage copy goes into these files, not inline.

**Build priority order:**
1. Tokens, fonts, layout chrome (concept bar, header, footer, mobile nav).
2. Home hero with the area search and the strand portrait.
3. Day Strip and the products data.
4. Coverage page (search, SVG map, list, states).
5. Strand sequence and money model.
6. The remaining Home sections.
7. How it works, Help, About.
8. Motion pass, reduced-motion check, then the performance budget check.

## Owner confirmations (non-blocking)

- The studio name for the credit line ("CapitalCraft", taken from the Tapp/Comtec footers).
- The repo name for the standalone build.

## Gate

`DESIGN_COMPLETE` — 2026-11-30. The following are specified to a level Build can implement without major guesses:
- page architecture
- visual system
- components
- imagery roles
- motion
- responsive behaviour
- accessibility and performance constraints

Imagery consumes §9. Content consumes §3 (section intents) and the R§8 guardrails.

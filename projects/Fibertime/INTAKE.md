# Project Intake — Fibertime

## Target
- **Company:** Fibertime
- **Official website:** https://fibertime.com/
- **Project:** Independent speculative redesign and prototype, to be presented as a demonstration of capability.
- **Target market context:** South Africa (research and verify audience, product and operating context).

## Design reference deployments
- **Tapp:** https://tapp-website-umber.vercel.app — source: `telano-gif/tapp-website` (private, Next.js)
- **Comtec:** https://comtec-website.vercel.app — source: `telano-gif/comtec-website` (private; Next.js app in `Website/`)

Verified 2026-11-30: both URLs are the GitHub repo homepage values, return HTTP 200 and serve the expected sites ("TAPP | Safe Townships. Safe South Africa." / "Comtec Group — Find the problem. Fix the operation."). Both are aliases of the Vercel projects behind each repo's latest successful deployment.

Inspect these actual deployments. If accessible, inspect their source repositories/codebases and implementation. They are the primary design-quality and design-language references. Adapt their design DNA thoughtfully rather than copying or forcing a template.

## Objective
Create a visually distinctive, premium, commercially intelligent, responsive and functional digital experience that communicates Fibertime's verified proposition, makes it easy to understand and helps visitors navigate the most important conversion journey (likely coverage discovery and getting connected; verify this through research).

This is a demonstration/prototype, not an authorised redesign or live replacement.

## Scope and boundaries
- Research only publicly accessible company material and sites.
- Do not access private systems or company accounts.
- Do not modify Fibertime's actual website or infrastructure.
- Do not contact Fibertime or submit real customer enquiries, sign-ups, forms or purchases.
- Do not fabricate company claims, customer numbers, pricing, testimonials, coverage, product features or integration functionality.
- Keep all code and deployment under the user's control.
- Label prototype-only or non-integrated functionality honestly.

## Initial expectations
The research should cover the entire publicly accessible website and relevant official digital footprint: offering, pricing, speeds, onboarding, coverage, installation, equipment, vouchers/payments, support, FAQs, company positioning, brand, campaigns, public press, partnerships, customer-facing apps/portals and relevant competitors.

Research must inform the audience, positioning, architecture, user journeys and design—not just become a report.

## Reference design review
Analyse Tapp and Comtec for:
- design philosophy, typography, hierarchy, spacing, grids and section composition
- hero and navigation design, footer, cards, CTAs, imagery, visual system
- responsive and mobile behaviours
- animation, interaction, transitions and component patterns
- technical patterns and code reuse, if source is available
- what makes their execution feel polished and cohesive

The prototype should share the quality and design DNA of the references, but have an appropriate, distinctive Fibertime identity.

## Desired result
Prefer a smaller number of exceptional, well-implemented pages over a large collection of mediocre pages. Build and refine the actual prototype through the Website Factory stages. Record findings and uncertainties.

---

# Intake record (factory `skills/intake`)

Source for this record: the public homepage https://fibertime.com/ as read on 2026-11-30. Labels: **[V]** verified on the official site, **[B]** project brief / owner requirement, **[I]** inference to be tested in Research, **[?]** unknown.

## Company identity
- Brand written as lowercase **fibertime™**; customers are called "fibertimers". [V]
- Self-description: "Connecting townships to affordable world-class internet. Opportunity lives here." [V]
- Product: pay-as-you-go, uncapped fibre home internet in South African townships. [V]
- Public claims as published (Research must re-verify and date them): "Join over 1 million South Africans"; "live in 43+ townships across 7 provinces — Cape Town, Johannesburg, Pretoria, and growing". The coverage map header says "50 townships", which conflicts with "43+". [V, inconsistent]

## Products and services (as published)
- Voucher plans: R5 / 1 day / 1 device; R10 / 2 days / 1 device; R30 / 7 days / 1 device; R60 / 7 days / up to 5 devices; R200 / 30 days / up to 5 devices. "Up to 100Mbps" is stated on some plans. [V]
- Free installation with router and UPS (marketed as "Loadshedding Ready"). No contracts, debit orders or credit checks. "No caps. No throttling." [V]
- Journey: sign up for free (installer comes to the door) → buy a voucher at a local spaza or online → join the "@fibertime" WiFi and enter the code. [V]
- Digital estate: customer app/portal `fibertime.app` (Activate Now / Get Connected target), FAQ site `ask.fibertime.com`, WhatsApp support 078 886 1090, support@fibertime.com, community@fibertime.com (for areas without coverage), About and Careers pages, YouTube "Real people" video series, Instagram/X/Facebook, legal PDFs (AUP, PAIA, privacy). [V]
- Current site: WordPress, sections How It Works / Pricing / Coverage map (Leaflet + Esri tiles, township search) / Start today, with a single primary CTA to fibertime.app. [V]

## Audience
- Residents of townships served by fibertime, and those waiting for it, who need affordable, flexible internet with no contract. [V positioning, I detail]
- Secondary audiences to confirm in Research: prospective customers in uncovered areas, spaza/voucher resellers, careers applicants, partners/investors/municipalities, press. [I]

## Business objective
- Owner's objective: an exceptional, premium speculative redesign that demonstrates the studio's capability when approaching Fibertime. [B]
- Site's commercial objective: move visitors to understand the offer, check whether their township is covered, and get connected or activate. Waiting-list capture for uncovered areas is a likely secondary goal. [I, verify in Research]

## Required pages
- Prefer few exceptional pages. [B] Candidates to settle in Research and Design: Home, How It Works, Pricing/Vouchers, Coverage, FAQ/Support, About. [B]
- Homepage is mandatory. A deliberately designed mobile experience is mandatory. [B]

## Brand requirements
- Assumed: keep fibertime's name, lowercase wordmark and existing logo, and treat the redesign as an elevation of their identity, not a rebrand. Palette and type are to be set in Design. [I, owner to confirm; not blocking]
- The tone must be respectful and must not stereotype township communities. [B]

## Supplied assets
- No client-supplied assets. Public brand assets on fibertime.com (logo SVGs, icons, YouTube videos) may be referenced for the concept with source tracking in IMAGERY.md. [I]

## Design references
- Tapp and Comtec deployments and source above (primary quality and design-DNA references). [B]
- Design Library `telano-gif/Design_Library`, read-only, at the Design stage per `config/design-library.md`. [B]

## Technical and deployment constraints
- The build is an independent deployable repository, to go GitHub → Vercel only after QA_COMPLETE and owner approval. [B] Likely stack: Next.js, aligned with Tapp and Comtec (confirm at Build).
- No live integrations with fibertime systems. Coverage, activation and voucher interactions must be honestly labelled prototype behaviour, or be read-only use of publicly published data. [B]
- Any deployment must clearly identify itself as an unofficial concept and should be `noindex`, so it cannot be mistaken for fibertime's real site. [I, recommended]
- No secrets in source control. [B]

## Known missing information (for Research)
- Authoritative township list and coverage data source, and the "43+" vs "50" discrepancy. [?]
- Whether speeds differ by plan (100Mbps is not stated on every plan), and fair-use terms. [?]
- Company background, ownership, leadership, funding and partnerships (About page not yet read). [?]
- fibertime.app activation flow and voucher purchase channels (inspect public pages only). [?]
- Competitors and South African township-ISP market context. [?]
- Copy quality issues on the current site, such as the "up to you 5 devices" typo and "Best Value" used on two plans. Log these in Research as redesign opportunities. [V]

## Explicit exclusions
- No changes to fibertime's website or infrastructure, no logins, no private systems, no contact with the company, no real enquiries, sign-ups, forms or purchases. [B]
- No fabricated metrics, pricing, testimonials, coverage, features or integrations. [B]
- No modification of Tapp, Comtec, Sakhisizwe or any other project. [B]

## Gate
`INTAKE_COMPLETE` — 2026-11-30. Research consumes this file.

# Content — fibertime™ speculative redesign

Consumes `RESEARCH.md` (R§, sources [S#]), `DESIGN_SPEC.md` (D§) and `IMAGERY.md`. Written 2026-11-30.

> **Location note:** `skills/content` names `03_content/CONTENT.md`. This project keeps its canonical artifacts at the project root.

**Evidence labels** sit at the end of each consequential claim: `[V:S#]` means verified on an official fibertime source. Nothing on the site may go beyond these claims.

**Build stores copy in typed files** (D§13):
- `content/site.ts`: global copy
- `content/products.ts`: prices
- `content/coverage.ts`: areas
- `content/help.ts`: help tasks
- `content/pages/*.ts`: page copy

Text in `code` is a literal UI string.

---

## 0. Voice and style

- **Who we're talking to:** someone on a phone, often on prepaid data, who is smart, busy and sceptical of hidden costs.
- **The voice:** warm, direct and optimistic, with kasi pride but no put-on slang. Short sentences. Talk to *you*. Plain verbs: *top up, switch on, check, pay*.
- **Spelling:** the brand spells it **fiber**. Write `fibertime™` lowercase with ™ on the first mention per page, then `fibertime`. Customers are **fibertimers**.
- **Fixed vocabulary**, used identically everywhere and never swapped:
  - **voucher**: what you buy to top up
  - **balance**: money in your account
  - **product**: days you buy with your balance
  - **activate**: start the product's days
  - **single** (1 device)
  - **group** (up to 5 devices)
- **Numbers:** always `R5`, never `R5.00`. Days as numerals (`7 days`). Speed only as `up to 100Mbps`.
- **Banned:**
  - "load-shedding" as a selling point (use *power cuts*, R§6)
  - "best", "fastest", "cheapest" and other unproven superlatives
  - "no speed limits"
  - township counts other than 43
  - homes-connected figures
  - partner or investor names other than the voucher retailers and Hollard
  - testimonials not taken from fibertime's own videos
- **Concept honesty:** all calls to action that would transact go to fibertime's real channels, and are labelled as such. The site never collects or submits anything.

## 1. Messaging hierarchy

1. **Promise:** `Uncapped internet you control.`, fibertime's own line [V:S1]. Control means you choose when to pay, how many days and how many devices.
2. **Proof of control:** R5 a day; no contract, debit order or credit check; pause any time [V:S1,S3].
3. **Proof of quality:** fiber to your home, uncapped and unthrottled, up to 100Mbps, with a free router and battery backup for up to 6 hours in a power cut [V:S1,S3].
4. **Ease:** top up with almost any voucher, from the spaza shop to PEP [V:S3].
5. **Reach and belonging:** 1 million+ fibertimers in 43 townships across 7 provinces [V:S1,S3].
6. **Purpose:** "Opportunity lives here." [V:S1,S2]

## 2. Global elements (`content/site.ts`)

### Concept bar
- Text: `Independent design concept — not fibertime's official website.`
- Link: `Visit fibertime.com ↗` → `https://fibertime.com/`
- Dismiss: `Hide` (aria-label: `Hide concept notice`)

### Header
- **Logo:** `logo-light`, alt `fibertime™ home`, links to `/`
- **Nav:** `How it works` (`/how-it-works`) · `Coverage` (`/coverage`) · `Help` (`/help`) · `About` (`/about`)
- **Secondary:** `fibertime.app ↗` → `https://fibertime.app/` (screen-reader suffix: `opens fibertime's app`)
- **Primary:** `Check your area` → `/coverage`
- **Mobile menu:** button `Menu` / `Close`. The sheet holds:
  - the search field (§5.1 strings)
  - the nav links
  - footer row: `WhatsApp 078 886 1090 ↗` · `fibertime.app ↗`

### Mobile sticky bar (D§6.8)
`Check your area` → `/coverage` · `Top up ↗` → `https://fibertime.app/`

### Footer
- **Brand line:** `Connecting townships to affordable world-class internet. Opportunity lives here.` [V:S1]
- **Explore:** Home · How it works · Coverage · Help · About
- **Get help:**
  - `WhatsApp 078 886 1090` → `https://wa.me/27788861090`
  - `support@fibertime.com` → `mailto:support@fibertime.com`
  - `Answers on ask.fibertime.com ↗` → `https://ask.fibertime.com/`
- **Legal** (opens fibertime's documents):
  - `Acceptable Use Policy` → `https://fibertime.com/wp-content/uploads/2026/06/Acceptable-Use-Policy-26.pdf`
  - `PAIA Manual` → `https://fibertime.com/wp-content/uploads/2026/06/PAIA-Manual-26.pdf`
  - `Privacy Policy` → `https://fibertime.com/wp-content/uploads/2026/06/Privacy-Policy-26.pdf`
  - `Voucher terms` → `https://fibertime.com/ftvoucher-terms/`
- **Follow:** `Instagram` → `https://www.instagram.com/getfibertime/` · `X` → `https://x.com/GetFibertime` · `Facebook` → `https://www.facebook.com/getfibertime/` [V:S1]
- **Bottom row:**
  - `fibertime™ name, marks and photography © fibertime. Used for concept presentation only.`
  - `Independent concept by {STUDIO} — not affiliated with or endorsed by fibertime.`
  - `Map outline: Natural Earth.`
  - `{STUDIO}` = `CapitalCraft` (**unresolved: owner to confirm**; non-blocking default)

### Shared closing band (Home, How it works, About)
- Eyebrow: `—— OPPORTUNITY LIVES HERE`
- H2: `Your internet. Your days. Your call.`
- Lede: `Check if fibertime™ is in your township, or top up and get back online.`
- CTAs: `Check your area` → `/coverage` · `Top up on fibertime.app ↗`

### Metadata (all pages)
- Robots: noindex.
- Title pattern: `{Page} — fibertime™ concept`.
- OG image text: `fibertime™ — design concept`.

| Route | Title | Description |
|---|---|---|
| `/` | `Uncapped internet you control — fibertime™ concept` | `Pay-as-you-go fiber for townships. From R5 a day, uncapped, with free installation. A design concept.` |
| `/how-it-works` | `How fibertime works & prices` | `Days, not data: how vouchers, balance and products work, every price, and how to top up.` |
| `/coverage` | `Is fibertime in my area?` | `Search the 43 townships where fibertime is live.` |
| `/help` | `Help` | `Get online, top up, fix your connection and connect your TV.` |
| `/about` | `About fibertime` | `Why fibertime exists, what it stands for and who leads it.` |

---

## 3. Home (`/`)

- **JOB:** in one screen, make clear what fibertime is and what it costs, and get people to check their area. Then remove doubts and explain the money model.
- **AUDIENCE:** residents of covered townships who aren't connected yet (primary); existing fibertimers (fast lane); uncovered areas.
- **CTA:** `Check your area` (primary); `Top up on fibertime.app ↗` (secondary).
- **PROOF:** prices, inclusions and reach figures, all `[V]`; fibertime's own YouTube stories.

### 3.1 Hero
- Eyebrow: `43 TOWNSHIPS · 7 PROVINCES · FROM R5 A DAY` [V:S1,S3]
- **H1:** `Uncapped internet you control.` [V:S1]
- Lede: `Fiber to your home, paid by the day. No contract. No debit order. No credit check. Installed free.` [V:S1,S3]
- Search:
  - label `Is fibertime in your area?`
  - placeholder `Type your township, e.g. Khayelitsha`
  - button `Check`
  - submits to `/coverage?q=`
- Link under the search: `Already a fibertimer? Top up on fibertime.app ↗`
- Seal (SVG text on a circle): `R5 · 1 DAY · UNCAPPED ·` with centre `R5`
- Image alt (`img-hero`): `Two women laughing together over a phone, one wearing a fibertime bucket hat and t-shirt.`

### 3.2 Days, not data
- Eyebrow: `01 —— DAYS, NOT DATA`
- H2: `Buy days. Not gigabytes.`
- Body: `Every product gives you a number of days of uncapped fiber. While it's active, there are no caps and no throttling. When the days run out, you simply go offline — no penalty, no bill. Come back whenever you're ready.` [V:S3]
- **Day Strip** (D§6.1):
  - Group labels: `Devices` / `Days`
  - Device options: `1 device` / `Up to 5 devices`
  - Day options: `1 day` · `2 days` · `7 days` · `30 days`
  - **Readout:** price, then the mono line `{N} DAYS · {1 DEVICE | UP TO 5 DEVICES} · UNCAPPED`. Per-day line (only when N > 1): `Works out to R{x} a day`, with x to 2 decimals, trailing zeros dropped.

    | Product | Per-day line |
    |---|---|
    | R10/2 | `R5 a day` |
    | R30/7 | `about R4.29 a day` |
    | R120/30 | `R4 a day` |
    | R60/7 | `about R8.57 a day` |
    | R200/30 | `about R6.67 a day` |

  - Disabled-chip note: `Group products start at 7 days.`
  - Auto-jump announcement: `Group products start at 7 days, so we've selected 7 days.`
  - CTAs: `Check your area` · `How to buy this` → `/how-it-works#top-up`
  - Footnote: `Prices as published by fibertime, November 2026.` [V:S3]
- **Promise list:**
  - `01 No contract` — `Nothing to sign, nothing to cancel.`
  - `02 No debit order` — `You pay only when you top up.`
  - `03 No credit check` — `Everyone gets in.` [V:S2 value]
  - `04 Pause any time` — `Skip a week. Your account waits for you.` [V:S3]

### 3.3 From your door to online
- Eyebrow: `02 —— GETTING CONNECTED`
- H2: `From your door to online in four steps.`
- **Stations** [V:S3]:
  1. `Sign up — free` · `A fibertime rep comes to your door, or find the info desk in your community.`
  2. `Get installed` · `We install a free router and UPS battery, usually a few days after you sign up.`
  3. `Top up` · `Buy a voucher and enter the code on fibertime.app. It lands in your balance.` Chip: `You'll need: a voucher`
  4. `Buy and activate` · `Use your balance to buy a product, then activate it. Your days start now.` Chip: `You'll need: your cell number`
- **Money model** (D§6.3). Title: `Paid but not online? Check which step you're on.`
  - `Voucher` — `What you buy at the till or in your banking app.`
  - `Balance` — `The money in your fibertime.app account.`
  - `Product` — `Days you buy with your balance.`
  - `Activate` — `Starts your days. Now you're online.`
  - End state: `You're online ✓`
  - Note: `A voucher on its own doesn't connect you. Activation does.` [V:S3]

### 3.4 In every home
- Eyebrow: `03 —— IN EVERY HOME`
- H2: `Fiber, a router and backup power. Free.`
- Lede: `Every fibertime home gets the same kit, installed at no cost.` [V:S3]
- Figures [V:S1,S3]:
  - `R0` — `Installation, router and UPS battery`
  - `up to 6h` — `Online through a power cut`. Small: `Keep the UPS plugged in so it stays charged.`
  - `up to 100Mbps` — `Uncapped. No throttling.`
- Illustration alt: decorative (`alt=""`). The meaning is in the text.

### 3.5 Top up anywhere (yellow band)
- Eyebrow: `04 —— TOP UP ANYWHERE`
- H2: `Your next top-up is around the corner.`
- **Column 1, `Any voucher`:** `Buy one at your spaza shop, a retailer or in your banking app.` Chips: `1Voucher` `Flash` `Blu Voucher` `4All Voucher` `EasyVoucher` `OTT Voucher` [V:S3]
- **Column 2, `The fibertime™ voucher`:** `Only at the till at PEP and Ackermans (from R50) and participating Shoprite Group stores (from R20).` Wordmarks (text): `PEP` `Ackermans` `Shoprite Group` [V:S3]
- **Column 3, `In the app`:** `No voucher? Top up in fibertime.app with Capitec Pay or a Visa or Mastercard card.` [V:S3]
- Link: `How to top up` → `/how-it-works#top-up`

### 3.6 Coverage teaser
- Eyebrow: `05 —— WHERE WE ARE`
- H2: `Live in 43 townships. Growing street by street.` [V:S3; "street by street" reflects "fiber reaches streets in stages" S3]
- Body: `From Khayelitsha to Mamelodi to Mdantsane. Search for yours.` (all three names are on the S3 list)
- Search: same strings as §3.1. Links: `See all 43 areas` → `/coverage`

### 3.7 Real fibertimers
- Eyebrow: `06 —— REAL PEOPLE`
- H2: `Learn. Build. Hustle. Laugh.` (brand line [V:S2])
- Lede: `fibertimers tell their own stories — from fibertime's YouTube channel.`
- **Cards:** each has a poster, the title and the label `Plays from YouTube`. The play button's aria-label is `Play: {title}`. Titles are the official video titles [V:S1]:
  1. `Bmwk60Qjr2U` — `Inside a fibertimer's day online.`
  2. `hW9_0nfr_YY` — `What do you do on the internet? fibertimers tell us themselves.`
  3. `0NG855K76X0` — `Ask a fibertimer: what do you actually do online?`
  4. `dAzClcPB8Zs` — `fibertimers on the record, what uncapped really unlocks.`
  5. `-jWfzPYD_0w` — `Real fibertimers. Real internet stories.`
- Big counter beside the rail: `1 million+` / `fibertimers and counting` [V:S1 "Join over 1 million South Africans"]

### 3.8 Closing band
The shared band (§2).

---

## 4. How it works (`/how-it-works`)

- **JOB:** a complete, trustworthy explanation of the product logic and every price; ends confusion over voucher, balance and product.
- **AUDIENCE:** prospective customers comparing options; new fibertimers.
- **CTA:** `Check your area`; `Top up on fibertime.app ↗`.
- **PROOF:** the official price table and processes `[V:S3]`.

### 4.1 Masthead
- Eyebrow: `HOW IT WORKS`
- H1: `Simple to start. Simple to stop.`
- Lede: `No contracts, no debit orders, no credit checks. Here's exactly how fibertime works — and what it costs.`
- Sub-nav: `Steps` · `Prices` · `Top up` · `Devices` · `Power`
- Image alt (`img-crew`): `Three people in fibertime shirts and striped kit walking down a township street.`

### 4.2 Steps (`#steps`)
- Eyebrow: `01 —— STEPS` · H2: `Four steps to online.`
- The stations from §3.3, plus "what you need":
  1. Sign up: `Sign up when a rep knocks, or at a community info desk. You can also WhatsApp fibertime to be added to the list for your area.` [V:S3] · Need: `Your address`
  2. Installation: `Installation follows your street's rollout plan — usually a few days. The router and UPS battery are free.` [V:S3] · Need: `Someone at home`
  3. Top up: `Join the @fibertime WiFi, open fibertime.app and log in with your cell number and PIN, or the OTP code sent by SMS or WhatsApp. Choose Top up and enter your voucher code.` [V:S3] · Need: `A voucher and your phone`
  4. Activate: `Pay for a product with your balance, then activate it. Its days start the moment you activate.` [V:S3] · Need: `Balance in your account`

### 4.3 Prices (`#prices`)
- Eyebrow: `02 —— PRICES` · H2: `Every price, in one place.`
- Day Strip, same strings as §3.2.
- **Table** (caption `fibertime prices as published, November 2026`). Columns `Product` / `1 day` / `2 days` / `7 days` / `30 days`:
  - `Single · 1 device` | `R5` | `R10` | `R30` | `R120`
  - `Group · up to 5 devices` | `—` | `—` | `R60` | `R200`
  - Screen-reader text for `—`: `Not available`
- Under the table: `All products: uncapped, no throttling, up to 100Mbps. Installation R0.` [V:S1,S3]
- **The four words** (glossary; H3 `The four words to know`):
  - `Voucher` — `What you buy to top up. It's money for your balance, not a product.`
  - `Balance` — `The money in your fibertime.app account after a top-up.`
  - `Product` — `What you buy with your balance: a number of days for one device or a group.`
  - `Activation` — `Starting your product's days. A voucher doesn't start any days by itself.` [V:S3]

### 4.4 Top up (`#top-up`)
- Eyebrow: `03 —— TOP UP` · H2: `Top up in under a minute.`
- **Steps (ordered list)** [V:S3]:
  1. `Join @fibertime and open fibertime.app.`
  2. `Log in with your cell number.`
  3. `Choose Top up, pick your voucher from the list and type the code exactly as it is on your slip.`
  4. `Check your balance, then buy the product you need.`
  5. `Activate it. Your days start now.`
- Tip: `Already have balance? Skip straight to buying a product. Already bought one? Just activate it.`
- Where to buy: the §3.5 columns, reused.
- **The fibertime™ voucher block.** H3 `The fibertime™ voucher`. List:
  - `From R50 at any PEP or Ackermans till, nationwide.`
  - `From R20 at participating Shoprite Group stores.`
  - `Use it within 3 years — spend it bit by bit.`
  - `It only works on fibertime.app and can't be swapped for cash.`
  - `Refunds are handled by the store you bought it from. Keep your slip.` [V:S3]
  - Link: `Voucher terms ↗` → `https://fibertime.com/ftvoucher-terms/`
- Safety note: `Anyone with your voucher code can use it. Keep it private.` [V:S3]

### 4.5 Devices (`#devices`)
- Eyebrow: `04 —— DEVICES` · H2: `One device or the whole house.`
- Body: `A single product covers one device. A group product connects up to five — phones, tablets, laptops, Smart TVs, consoles. Add devices in fibertime.app under Menu → My Devices → Add Device.` [V:S3]
- **TV tabs** (D§6.5). Tab labels `My TV has a browser` / `My TV has no browser`:
  - **With a browser:**
    1. `On the TV: join @fibertime.`
    2. `Open fibertime.app in the TV's browser and choose Pairing code.`
    3. `On your phone: log in to fibertime.app.`
    4. `Menu → My Devices → Add Device, and enter the pairing code.`
    5. `Activate your product and choose Connect other device → your TV.`
  - **Without a browser:**
    1. `On the TV: join @fibertime.`
    2. `Find the TV's Wi-Fi MAC address in its network settings (it looks like AA:BB:CC:11:22:33).`
    3. `On your phone: log in to fibertime.app.`
    4. `Menu → My Devices → Add Device, and enter the MAC address.`
    5. `Activate your product and choose Connect other device → your TV.` [V:S3]
- Callout: H3 `Your neighbour can't use your product.` · `Your account is linked to your cell number. Someone on the same router can't reach your balance, products or devices.` [V:S3]

### 4.6 Power and reliability (`#power`)
- Eyebrow: `05 —— POWER` · H2: `Online through a power cut.`
- Body: `Every fibertime home gets a free UPS battery with the router. Keep it plugged in: it charges while the power is on and keeps you online for up to 6 hours when it goes off.` [V:S3]
- H3 `Internet down? Check these in order.` [V:S3]:
  1. `Are you on @fibertime, not mobile data?`
  2. `Are you logged in to fibertime.app?`
  3. `Is a product active for this device?`
  4. `Is the router on, with the UPS plugged in?`
  5. `Switch your WiFi off and on, and rejoin @fibertime.`
- Then: `Still down? WhatsApp 078 886 1090 with your area and what the router lights are doing.` → `https://wa.me/27788861090?text=My%20internet%20isn%27t%20working`

### 4.7 FAQ (accordion; `#faq`) [all V:S3]
- `What happens when my days run out?` — `You go offline. No penalty, no charge, nothing to cancel. Top up, buy a product and activate it when you're ready — your account and devices stay as you left them.`
- `Can I pause fibertime?` — `Yes. If you don't buy a product, nothing happens. There's no contract to pause.`
- `What does uncapped actually mean?` — `No data caps and no throttling for every day your product is active. You buy days, not gigabytes.`
- `Can I take my router when I move?` — `No — it's linked to your address. If you're moving to an area where fibertime is live, WhatsApp fibertime and they'll help you get set up.`
- `Does fibertime work when I travel?` — `Only in fibertime areas, wherever you see @fibertime in your WiFi list.`
- `I paid, but I'm not connected.` — `Paying adds money to your balance or buys a product — it doesn't connect you by itself. Check if you still need to buy a product or activate it. Don't buy twice.`
- `What's the fibertime™ funeral benefit?` — `fibertime and Hollard offer funeral cover that you set up inside fibertime.app. Check your cover confirmation before assuming it's active.` Link: `How to set it up ↗` → `https://ask.fibertime.com/`
- Footer link: `All answers on ask.fibertime.com ↗`

### 4.8 Closing band
The shared band (§2).

---

## 5. Coverage (`/coverage`)

- **JOB:** answer "Is it in my area?" instantly and honestly, and give the next step for both outcomes.
- **AUDIENCE:** prospective customers in covered and uncovered areas.
- **CTA:** covered → sign up via rep/info desk or `Register on WhatsApp ↗`; not covered → `Ask on WhatsApp ↗` / `Email community@fibertime.com ↗`.
- **PROOF:** the 43-area list [V:S3], snapshot 2026-11-30.

### 5.1 Masthead and search
- Eyebrow: `COVERAGE`
- H1: `Is fibertime™ in your area?`
- Lede: `fibertime is live in 43 townships across 7 provinces. Search for yours.` [V:S1,S3]
- **Combobox:**
  - label `Search your township`
  - placeholder `e.g. Khayelitsha, Soweto on Sea, KwaMashu`
  - button `Check`
  - hint `Start typing to see matching areas.`
  - Options list aria-label `Matching areas`
  - Live count: `{n} areas match`
- **Empty submit:** `Type the name of your township first.`

### 5.2 Result states (live region)
- **Found:**
  - H2 `Yes — fibertime™ is live in {Area}.`
  - Body: `Fiber reaches streets in stages, so it may not be on your street yet. Here's how to get connected:`
  - List:
    - `Sign up when a fibertime rep visits your street, or at the info desk in your community.`
    - `Or register on WhatsApp and you'll be added to the list for your area.`
  - CTA `Register on WhatsApp ↗` → `https://wa.me/27788861090?text=Hi%20fibertime%2C%20I%27d%20like%20to%20get%20connected%20in%20{Area}.` Under the button: `Opens WhatsApp with a message to fibertime. You choose whether to send it.`
  - Secondary: `See how it works` → `/how-it-works`
- **Not found:**
  - H2 `We don't have "{q}" on the list yet.`
  - Body: `Areas are listed by name, so yours might go by another one. Try the A–Z list, or ask fibertime directly. They can't promise a date for new areas.` [V:S3]
  - Suggestions (if any): `Did you mean:` followed by up to 3 area buttons
  - CTAs:
    - `Ask on WhatsApp ↗` → `https://wa.me/27788861090?text=Hi%20fibertime%2C%20is%20fibertime%20coming%20to%20{q}%3F`
    - `Email community@fibertime.com ↗` → `mailto:community@fibertime.com?subject=fibertime%20in%20my%20area`
    - Note: `fibertime asks for your address and area to check.`

### 5.3 Map and list
- Tabs (mobile): `Map` / `List`.
- Map text equivalent (visually hidden): `Map of South Africa showing the 43 fibertime areas. The same areas are listed A to Z.`
- Point tooltip: `{Area}`.
- Cluster label: `{n} areas`.
- List heading: `All 43 areas, A–Z`. Filter label: `Filter the list`.
- Data note: `Areas as published by fibertime on ask.fibertime.com, 30 November 2026. A pin marks an area, not a street.` [S3]
- **Area names** (exact strings, `content/coverage.ts`, alphabetical) [V:S3]:
  - Alexandra, Booysen Park, Cosmo City, Crossroads, Diepsloot, Duncan Village, Etwatwa, Galeshewe, Inanda, Ivory Park, Joe Slovo, Kaalfontein, Katlehong, Kayamandi, Khayelitsha
  - Kraaifontein, KwaDabeka, Kwalanga, KwaMashu, KwaNobuhle, KwaZakhele, Langaville, Lawley, Makhanda, Mamelodi, Mangaung, Mdantsane, Mfuleni, Mohadin
  - Motherwell, New Brighton, Nomzamo, Nyanga, Olievenhoutbosch, Orange Farms, Pellsrus, Saulsville, Soshanguve, Soweto on Sea, Tshepisong, Walmer, Wells Estate, Zamdela
  - Copy the names exactly as published (including `Orange Farms`). Don't correct them. No city or province labels (R§10 C6).

---

## 6. Help (`/help`)

- **JOB:** route fibertimers to a fix in two taps, with the official answer one tap further.
- **AUDIENCE:** existing fibertimers.
- **CTA:** `Chat on WhatsApp: 078 886 1090 ↗`.
- **PROOF:** official processes [V:S3].

### 6.1 Masthead
- Eyebrow: `HELP`
- H1: `How can we help?`
- Lede: `Quick fixes for the most common questions. For anything else, fibertime's team is on WhatsApp.`
- CTA `Chat on WhatsApp: 078 886 1090 ↗` → `https://wa.me/27788861090`
- Safety: `Never share your PIN or OTP code. fibertime will never ask for it.` [V:S3]

### 6.2 Task index (`content/help.ts`)
Each task has a title, a one-line summary, steps and a `Full answer on ask.fibertime.com ↗` link to the anchor shown.

1. **`Get online now`** — `First time, or back after a break.` [S3 #first-time]
   - `Join @fibertime in your WiFi settings.`
   - `Open fibertime.app and log in with your cell number and PIN or OTP.`
   - `Top up with your voucher code.`
   - `Buy a product with your balance and activate it.`
2. **`Top up a voucher`** — `Voucher → balance → product → activate.` [S3 #top-up]
   - Steps as in §4.4.
3. **`Internet not working`** — `Five checks, in order.` [S3 #no-internet-checks]
   - Checks as in §4.6.
4. **`Where to buy vouchers`** — `Spaza, retailer, banking app — or the fibertime™ voucher at PEP, Ackermans and Shoprite Group.` [S3 #any-voucher]
   - Content as in §3.5.
5. **`Connect a TV`** — `Pair it from your phone in five steps.` [S3 #smart-tv]
   - Steps as in §4.5 (with-browser route), plus the link `No browser on your TV? See the MAC address route` → `/how-it-works#devices`.
6. **`Moving house`** — `Your router stays with the address.` [S3 #coverage]
   - `Your router is linked to your current address and can't be moved.`
   - `If you're moving to a fibertime area, WhatsApp fibertime to get set up at your new address.`
   - CTA `I'm moving — WhatsApp ↗` → `https://wa.me/27788861090?text=I%27m%20moving%20house`

**Anchor map:** `https://ask.fibertime.com/#first-time`, `#top-up`, `#no-internet-checks`, `#any-voucher`, `#smart-tv`, `#coverage`.

### 6.3 Contact strip
- H2 `Still stuck?`
- Items:
  - `WhatsApp` · `078 886 1090` · `The main channel for account and connection help.` (QA: "Fastest" was an unsupported superlative)
  - `Email` · `support@fibertime.com`
  - `New areas` · `community@fibertime.com` [V:S1]

---

## 7. About (`/about`)

- **JOB:** give the human, credible story behind the price, with real people and values.
- **AUDIENCE:** prospective customers, partners, press and job seekers.
- **CTA:** shared closing band; careers link.
- **PROOF:** official story, values and leadership [V:S2]; reach figures [V:S1,S3]; team photo.

### 7.1 Masthead
- Eyebrow: `ABOUT`
- H1: `Opportunity lives on the internet.` [V:S2]
- Lede: `fibertime knocks on kasi doors and installs fiber in real homes — because townships are full of potential.` (paraphrase of S2: "We knock on kasi doors. We install fiber internet in real homes." / "Townships are full of potential.")
- Image alt (`img-about`): `Hands holding a phone open on fibertime.app, with a fibertime bucket hat in the background.`

### 7.2 Story timeline
- Eyebrow: `01 —— OUR STORY` · H2: `It started with one tablet.`
- **Nodes:**
  - `2010` — `fibertime's founder watched his daughter learn on a tablet, the whole internet in her hands. Just down the road in Kayamandi, kids with the same curiosity had no way to plug in.` [V:S2]
  - `2022` — `fibertime switched on its first network in Kayamandi, near Stellenbosch: free installation, no debit orders, R5 for a day of uncapped fiber.` [S6 founder's site, November 2022; S4 press]
  - `Today` — `1 million+ fibertimers in 43 townships across 7 provinces.` [V:S1,S3]
- Closing line: `fibertime™ exists to change the way people connect to the internet — uncapped fiber, to every township, every day.` [V:S2, lightly edited]
- Team image alt (`img-team`): `The fibertime team, in yellow bucket hats and striped kit, in front of a striped store under a cell mast.`

### 7.3 Values
- Eyebrow: `02 —— WHAT WE STAND FOR` [V:S2]
- `Access` — `Everyone gets in.`
- `Optimism` — `Townships are places where good things happen.`
- `Community` — `We show up, talk to people, install in real homes.`

### 7.4 Leadership
- Eyebrow: `03 —— LEADERSHIP` · H2: `Built by people who believe in what the internet can do.` [V:S2]
- **Board:**
  - `Alan Knott-Craig` — `Executive Director`
  - `Will Marshall-Smith` — `Director`
  - `Niklas Simola` — `Director`
  - `Bhavneet Singh` — `Director`
  - `Chris Meintjes` — `Director`
  - `Lucia Swartz` — `Director` [V:S2]
- **Management** (names only, as published; no titles are published): `Danvig de Bruyn` · `Daniele Joubert` · `Gina Bergh` · `Marna van Deventer` · `Erik Gouws` · `Martin Stolk` · `Marnus van Wyk` [V:S2]
- Note for Build: `Erik` follows the visible name on S2. The image alt there says "Eric", so use `Erik`.

### 7.5 Careers line
`No open roles right now — but fibertime wants to hear your story.` · `Careers at fibertime ↗` → `https://fibertime.com/careers/` [V:S8]

### 7.6 Closing band
The shared band (§2).

---

## 8. Forms, interactions and system copy

- **No forms submit anything.** The only inputs are the coverage search (client-side) and the Day Strip controls.
- **WhatsApp and mailto links** open the user's own app with a pre-filled message. They are always labelled as going to fibertime, and the user decides whether to send.
- **Video facade:** before load, `Plays from YouTube`. If it fails, show `Couldn't load the video. Watch on YouTube ↗` → `https://www.youtube.com/watch?v={id}`.
- **404 page:**
  - H1 `This page isn't connected.`
  - Body `The page you're looking for doesn't exist.`
  - CTAs `Go home` / `Check your area`
- **Skip link:** `Skip to content`.
- **External link screen-reader suffix:** `(opens fibertime's site)`, or `(opens WhatsApp)` / `(opens your email app)`.

## 9. Claim register

| Claim on site | Evidence |
|---|---|
| Uncapped internet you control; no contracts / debit orders / credit checks | S1, S3 |
| R5/1d, R10/2d, R30/7d, R120/30d single; R60/7d, R200/30d group | S3 (reviewed 23 Nov 2026) |
| Free installation, router and UPS; usually a few days after sign-up | S3 |
| UPS keeps you online up to 6 hours | S3 |
| Up to 100Mbps; no caps; no throttling | S1 (speed), S1/S3 (caps) |
| 43 townships, 7 provinces, 1 million+ fibertimers | S3 list, S1 |
| Voucher brands, retail tills, from R50/R20, 3-year validity, refunds via store | S3 |
| Capitec Pay / Visa / Mastercard in the app | S3 |
| Account linked to cell number; neighbour can't use it | S3 |
| Hollard funeral benefit | S3 |
| 2010 origin story; values; leadership names | S2 |
| Kayamandi first network, Nov 2022 | S6 (founder), S4 (press) |

Derived arithmetic only: the per-day figures in §3.2.

## 10. Unresolved

- `{STUDIO}` credit name: default `CapitalCraft`, owner to confirm. Non-blocking.
- No other content gaps block a truthful site. Facts unknown in R§9 (official homes figure, per-plan speeds) are deliberately not stated.

## Gate

`CONTENT_COMPLETE` — 2026-11-30.
- All five routes and the global elements have section-level copy, CTAs and interaction strings.
- No form submits data.
- Every consequential claim maps to an official source.
- Lengths fit the D§3 section structure.

---

## v2 addendum (2026-11-30, follows DESIGN_SPEC Part A)

All v1 copy, facts and rules stay in force unless changed here. New and changed strings:

### Home hero
- **Eyebrow:** `FIBRE-TO-THE-HOME · 43 TOWNSHIPS · FROM R5 A DAY` [V:S1,S3]
- **H1:** `The future runs on light.` The second line is the brand promise, `Uncapped internet you control.` [V:S1]
- **Lede:** `fibertime™ runs fibre — the internet carried by light — into township homes. World-class internet, paid by the day, on your terms.` ("world-class internet" is fibertime's own phrase [V:S1]. Fibre carrying data as light is a general technical fact.)
- **Photo HUD:** `[ LIVE ]` · `KAYAMANDI → 43 TOWNSHIPS` [V:S2,S3]

### Light route (Home §3; replaces the static sequence on Home only)
- **Eyebrow:** `02 —— HOW FIBRE REACHES YOU`
- **H2:** `From the world's internet to your phone. At the speed of light.`
- **Stations** (illustrative; no network claims):
  - `The internet` — `Data travels as light through fibre-optic cable.`
  - `Your township` — `fibertime brings fibre into the community, street by street.` [V:S3]
  - `Your home` — `A free router and UPS battery, installed at no cost.` [V:S3]
  - `Your devices` — `One device or up to five, on @fibertime WiFi.` [V:S3]
- **Caption:** `Illustration of how fibre works.`

### Activation circuit (replaces the money model on Home)
- **Title:** `Paid but not online? Close the circuit.`
- **Nodes:** as in v1 §3.3 (Voucher, Balance, Product, Activate).
- **Button:** `Activate` (pressed state: `Online`).
- **States:**
  - off: `Balance alone doesn't connect you.`
  - on: `Product activated — you're online.`
- **Note:** `A voucher on its own doesn't connect you. Activation does.` [V:S3]

### Power-cut illustration (Home §4)
- **Toggle:** `Simulate a power cut` / `Restore power`.
- **Readouts:**
  - power on: `GRID · ON` · `ROUTER · ONLINE`
  - power cut: `GRID · OFF` · `UPS · UP TO 6H` · `ROUTER · ONLINE` [V:S3]
- **Caption:** `Illustration. Keep the UPS plugged in so it stays charged.`

### Mission band (new, Home, after the hero)
- **H2:** `World-class technology. Built for the township.`
- **Body:** `fibertime™ exists to bring uncapped fiber to every township, every day — the same kind of connection that powers the world's cities, priced by the day so everyone gets in.` [V:S2 mission and value "Everyone gets in"; "kind of connection" is general, with no performance claim]

### Community map card (Home teaser + /coverage)
- **Fields:**
  - name;
  - status `● LIVE · as published by fibertime`;
  - `Province` (derived from the published pin);
  - `Nearest major city` with an approximate distance (derived; for example `Cape Town · ≈ 25 km`);
  - coordinates (HUD);
  - `Fibre reaches streets in stages.`
- **CTAs:** `Register on WhatsApp ↗` (v1 §5.2 message) and `How it works`.
- **Derived-data note:** `Province and distance are worked out from the area pin fibertime publishes. A pin marks an area, not a street.`
- **Conflicting pin (Booysen Park, RESEARCH C6):** replace the province and city with `Location as published — unconfirmed`. Saulsville was checked and kept: only with its pin in North West do the pins reproduce fibertime's published "7 provinces".
- **Empty state:** `43 beacons, 43 townships. Tap one, or search by name.`
- **Province chips:** `All` plus each province that has areas.
- **Footer credit (added):** `Boundaries: geoBoundaries (CC BY 3.0 IGO).`

Gate: `CONTENT_COMPLETE (v2)` — 2026-11-30.

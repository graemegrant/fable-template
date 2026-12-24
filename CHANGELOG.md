# CHANGELOG.md

One line per merge to `fable-template`'s `main`. Check this before
pulling a template update into a live client repo (see GIT-WORKFLOW.md
§4) — it tells you what's actually in the update before you merge it
into a revenue-generating site.

## Unreleased

- **Install safeguards.** Claude Code asks before any package install, `npx`
  or `git clone` (`.claude/settings.json`, now tracked), packages can't run
  install scripts (`.npmrc`), Dependabot waits 7 days before proposing a new
  release (security fixes excepted), and AGENTS.md has rules for adding
  packages. Lockfile security fixes, including Next.js 15.5.31. The audit
  allowlist covers the new advisories that need the Sanity or Next.js major
  upgrade. Client repos: worth pulling in soon; keep every client repo
  private, as its Sanity backups are stored on its Actions runs.

- **"Website by Codero" footer credit.** Every look's footer small print
  links to codero.co.uk ("Website by Codero", in each site language, opens
  in a new tab), driven by `coderoCredit` in `hotel.config.ts` (default
  `true`; set `false` only if the hotel has asked not to carry it).
  codero-automations checks live client sites for it weekly. Client repos:
  add `coderoCredit: true` to `hotel.config.ts` when pulling this in.

- **Ready for AI booking.** `seo-check.mjs` flags AI crawlers blocked by
  name in `robots.txt` (search crawlers such as OAI-SearchBot and
  PerplexityBot are High, training crawlers Medium) and pages linking to
  PDFs (Medium), matching codero-automations' A3 crawl. `robots.ts` also
  welcomes Claude-SearchBot, Claude-User and Perplexity-User. When
  `directBookingPerk` is set, the Hotel JSON-LD carries it as a
  `makesOffer` "Book direct" Offer. NEW-CLIENT-CHECKLIST adds the
  Cloudflare AI-bot check at launch and the text-not-PDF rule.

- **Fonts bundled with the template.** Every look's fonts are now variable
  woff2 files in `themes/<look>/fonts/` (latin; SIL Open Font License,
  with each family's `*-OFL.txt` beside it), loaded with `next/font/local`
  instead of downloaded from Google at build time. Builds no longer fail
  when Google Fonts is slow (the intermittent `next/font` "Cannot read
  properties of null" error). Same font files and weights as before; no
  visible change (Heritage identical on all 29 English pages, Urban's
  condensed headings unchanged). To change a look's fonts, swap the files
  and update its `fonts.ts`.

- **Heritage booking dates fit on phones; demo switches.** Heritage's
  booking panel stacks arrival and departure below the `sm` breakpoint (as
  Coastal and Urban do), so the date boxes are no longer squeezed. New
  deployment settings: `NOINDEX=1` keeps search engines out (for the
  template's own demo and client staging sites), and
  `NEXT_PUBLIC_DEMO_NOTICE` sets the footer's demo line. Both are off
  unless set, so client sites are unaffected.

- **Urban demo hotel.** `demos/urban/` is The Ardlow, a fictional
  sixteen-room townhouse hotel in Glasgow's Merchant City, with its own
  settings, rooms, copy and free Unsplash photos, in English. Build with
  `LOOK=urban DEMO=urban`; `check:looks` builds and checks it alongside the
  Coastal demo.

- **Urban look, phase 3b: every page.** Urban's own rooms (with a
  spec-sheet comparison), room detail, dining (menus on a paper band),
  experiences, experience detail, offers, weddings, about, location,
  contact, journal, journal post, gift vouchers, policies, privacy and 404
  pages, plus its contact form, FAQ, gallery, article text, rooms filter
  and team cards. Same content, CTAs and JSON-LD as the other looks.

- **Urban look, phase 3a: site frame and home page.** New `urban` look in
  `themes/urban/` (build with `LOOK=urban`): ink-black pages, paper type, a
  signal-orange accent, square corners; Archivo (condensed display cuts),
  Schibsted Grotesk and JetBrains Mono. Its own navbar, booking panel,
  cookie banner, mobile book bar, footer, page hero, cards, ticker, stats,
  facilities, reviews, testimonials and home page. Every colour pairing
  passes WCAG AA. Its other pages still use Coastal's layouts with Urban
  parts, and follow in the next PR. Each look's `fonts.ts` now exports
  `fontVariables` (Urban sets a third, `--font-mono`, used by `font-mono`),
  and each look's views import their own components directly. Heritage: no
  visible change (all 29 English pages identical).

- **Coastal demo hotel, and demo builds.** `demos/coastal/` is Polvarra
  Cove, a fictional fourteen-room hotel near St Agnes, Cornwall, with its own
  settings, rooms, copy and free Unsplash photos, in English. `DEMO=coastal`
  (with `LOOK=coastal`) swaps it in for `hotel.config.ts`, `lib/data.ts` and
  the hotel-specific English copy at build time; see `demos/README.md`.
  `demos/check.ts` and `check:looks` keep demos in step with the template.
  **New settings for every site** in `hotel.config.ts`: `languages` (publish
  fewer than the four shipped languages; one hides the switcher), `noindex`
  (keeps search engines out, for demos and staging) and `demoNotice` (a
  footer line). Defaults leave existing sites unchanged.

- **Coastal look, phase 2b: every page.** Coastal's own rooms, room
  detail, dining, experiences, experience detail, offers, weddings, about,
  location, contact, journal, journal post, gift vouchers, policies,
  privacy and 404 pages, plus its contact form, FAQ, gallery, article text,
  rooms filter and team cards. Same content, CTAs and JSON-LD as Heritage.
  Coastal's views import Coastal's own components directly. **All looks:**
  an unknown address inside a language (e.g. `/en/nope`) now gets the
  look's styled 404 with a 404 status, not the bare root fallback. Date
  boxes in the booking sheet no longer overflow narrow screens in iPhone
  Safari (shared rule in `app/globals.css`).

- **Coastal look, phase 2a: site frame and home page.** New `coastal`
  look in `themes/coastal/` (build with `LOOK=coastal`): deep-sea, sand and
  gold palette, Fraunces and DM Sans, rounded shapes, wave dividers. Its own
  navbar, booking sheet, cookie banner, mobile book bar, footer, page hero,
  cards (rooms, experiences, offers, journal), trust strip, stats, facilities,
  reviews, testimonials and home page. Same content, CTAs, SEO and JSON-LD as
  Heritage; every colour pairing passes WCAG AA. Its other pages still use
  Heritage's layouts with Coastal parts, and follow in the next PR. Shared
  behaviour moves to `lib/ui/` (navigation, booking, cookie banner, contact
  form, lightbox, mobile book bar, rooms filter, stats, footer links and
  newsletter, date format), so a look only writes markup. The webpack cache
  is now kept per look. Heritage: no visible change (all 29 English pages
  identical).

- **Looks: switching and checking.** `LOOK=<look>` overrides
  `hotel.config.ts` for a build (`themes/active.ts`, read by next.config.ts
  and lib/tokens.ts), for CI and demo deployments. New `npm run check:looks`
  type-checks every look against the shared routes and builds it; the new
  `looks-check` CI job runs it, and fails if a build comes out in a
  different look from the one asked for (each look's `meta.ts` name is
  stamped on `<body data-look>`). `@look/...` imports are rewritten in the
  webpack config, as a plain alias lost to the tsconfig paths and always
  built Heritage. Look-only components are imported relatively from their
  own views. Each look's background, texture and animations move to
  `themes/<look>/styles.css` (Heritage's from `app/globals.css`, which
  keeps only shared rules). No visible change.

- **Looks, phase 1b: page layouts move into the look.** Every page is now
  three parts: a shared data loader in `lib/pages/<page>.ts` (Sanity
  queries, locale resolution, data built from translations; it exports a
  `<Page>Data` type), the look's view in `themes/<look>/views/<Page>View.tsx`
  (all visible markup) and a thin route in `app/` (metadata, static params,
  revalidate and the JSON-LD scripts, which stay shared SEO). A new look
  implements the same views against the same `<Page>Data` types. No visible
  change: on all 29 English pages, the rendered markup and JSON-LD are
  identical to before, and the CSS is byte-identical. **Client repos:** pull,
  then move any client-only page markup into the matching view.

- **Looks, phase 1a: Heritage moves into `themes/heritage/`.** New `look`
  setting in `hotel.config.ts` (AGENTS.md §3a); `@look/...` imports resolve
  to `themes/<look>/` (tsconfig.json for the editor, next.config.ts aliases
  for the build), so a site ships only its own look. Heritage's
  presentational components, tokens (palette and radii) and fonts now live
  there; `lib/tokens.ts` re-exports the chosen look's tokens for Tailwind and
  the image routes. `components/Analytics.tsx` stays shared. No visible
  change: built CSS is byte-identical and page HTML differs only in build
  IDs. **Client repos:** pull, then update any `@/components/...` imports in
  client-only files to `@look/components/...`.

- **Journal matrix for blog production.** `journalPost` gains `section`
  (story / what's on / neighbourhood), `events[]` with Event JSON-LD,
  `expiresAt` (drops off the index, page stays live), a booking `cta`,
  and `seoTitle` / `seoDescription` overrides; `heroImage` is now required
  to publish. The journal index groups by section when more than one is
  used. codero-ops pushes approved posts here as Studio drafts.

- **Audit gate: November 2026 advisories.** `npm update next undici vite
  dompurify zod` (lockfile only; `package.json` unchanged): next 15.5.28
  clears GHSA-2464-fhr4-w9xw and GHSA-p3m5-59mp-jv5r, and the undici,
  vite and dompurify advisories clear with them. One new high is
  allowlisted with its reasoning in `.audit-ci.jsonc`: zod
  (GHSA-mrhx-c7xc-m3w5), reached only through `sanity typegen`; clearing it
  needs sanity@6.x. The braces entry is removed, since a fixed version has
  shipped. This was failing `build-check` on every PR. **Client repos:**
  same update at the next template pull.

- **Microsoft Clarity (CRO heatmaps and recordings).** Set
  `NEXT_PUBLIC_CLARITY_ID` and `components/Analytics.tsx` loads Clarity
  behind the same "Accept all" gate as GA4, then sends Clarity's Consent API
  v2 signal (analytics granted, ads denied), which Microsoft has required
  for UK/EEA visits since 31 Oct 2025. Withdrawing consent erases Clarity's
  cookies. CSP gains `*.clarity.ms` and `c.bing.com` (script, connect, img).
  `/privacy` names whichever of Google Analytics and Microsoft Clarity are
  on. The layout renders `<meta name="codero-clarity" content="on">` when
  configured, and `scripts/seo-check.mjs` reports a **Low** finding when no
  page has it — mirrored in codero-automations `lib/seo/crawl.ts` (two
  crawlers, same rule). New kickoff step 6 sub-item. **Client repos:**
  pull, then create a Clarity project and set the env var on Vercel.

- **Audit gate: sharp 0.35.5** (GHSA-wq5f-xc86-pv6w, high — librsvg
  CVE-2026-96889, fixed upstream). `npm update sharp`: only `sharp` and its
  `@img/*` platform packages change in the lockfile (all platforms kept);
  `next`'s range already allows it, `package.json` unchanged. This was
  failing `build-check` on every PR since 6 Oct. **Client repos:** same
  bump at the next template pull.

- **SEO wired to codero-automations A3.** New `SEO` workflow job
  `deploy-seo` (on `deployment_status`, `Production` only) POSTs to
  codero-automations `/api/seo/run`, which crawls, runs PageSpeed, grades
  the site and posts to the client's Telegram topic — the first deploy is
  stored as the launch baseline. A failed weekly `live-seo` run now pings
  the same hook (the `seo-monitor` issue is unchanged). Skips with one log
  line until configured; a failed POST is a warning, never a red deploy.
  SEO-PROCESS.md §9 mirrors A3's red/amber/green grading and fix
  turnaround. **Client repos:** pull `seo.yml`, set variables
  `CODERO_SEO_RUN_URL` + `CODERO_CLIENT_SLUG` and secret
  `CODERO_SEO_TRIGGER_SECRET` (NEW-CLIENT-CHECKLIST.md §8).

- **Mobile speed: performance 66–79 → 84–92, LCP 4.1–4.7 s → 3.3–3.9 s**
  (Lighthouse mobile, lab; observed LCP ~0.5 s). Four changes:
  - The Sanity client (~176 KB) no longer ships to visitors: client
    components import image URLs from new `lib/image.ts`; `lib/sanity.ts` is
    `server-only` and uses `@sanity/client` directly (next-sanity's entry
    pulled its visual-editing client components into every page).
    `@sanity/client` moved from devDependencies to dependencies.
  - Reveal animations no longer hide content until JS hydrates on phones:
    `data-reveal` + a CSS rule show them at first paint (mobile and
    reduced motion); desktop animations unchanged.
  - CSS inlined (`experimental.inlineCss`), removing ~0.7 s render-blocking.
  - Only client-used translation namespaces sent to the browser; Framer's
    feature bundle loads lazily. **Client repos:** add any namespace your
    own client components use to `CLIENT_NAMESPACES` (layout.tsx).

- **Audit gate: source-map-js 1.2.2** (GHSA-68fv-2mgg-jv7q, high, fixed
  upstream). Lockfile entry bumped from 1.2.1; no other lockfile changes.

- **Template → client pulls that actually work.** GIT-WORKFLOW.md §4
  said `git merge template-upstream/main`, which conflicts on every file
  because "Use this template" shares no history. New
  `scripts/template-pull.mjs` replays template commits since the client's
  `.template-base` file by file (take untouched files and root process docs,
  3-way merge the rest, skip commits listed in `.template-skip`).
  Validated on the Park Hotel pull: identical result, 4 genuine content
  conflicts. **Client repos:** add `.template-base` (see §4 for finding it).

- **Room one-line hook.** New optional `hook` field on `room` (localeString,
  90-char limit in Studio): the single reason to pick the room. Shown under
  the name on room cards and as the lead line on the room page. Demo rooms
  have English hooks drawn from their existing descriptions; other locales
  fall back (AGENTS.md §9).

- **Expired offers are hidden.** `validUntil` was stored but never used,
  so expired offers stayed live. `lib/offers.ts` `isOfferCurrent()` now filters
  CMS and fallback offers on the home and offers pages (shown through the
  last day; `validFrom` does not hide, so offers can be promoted early).
  Both pages revalidate hourly so expiry applies without a rebuild; the
  homepage section hides and /offers shows a message when none are current.
  Studio field descriptions explain this to the hotel.
- **Onboarding: Brand Inspiration & Page Requirements** section
  (references, tone spectrum, things to avoid, must-have pages).

- **Audit gate: allowlist braces GHSA-vfj7-8cjw-p6xm** (high, no patched
  version yet). Build/dev-tooling glob matching only — patterns come from
  our own config, not requests. CI was failing on every repo since the
  advisory landed. Remove the entry once braces ships a fix.

- **SEO lifecycle, automated checks, `/codero-seo` skill.**
  - **Lifecycle:** `SEO-PROCESS.md` §1 now runs from stage 0 to stage 5.
    Stage 0 is a baseline audit of the client's existing site, and it's a
    hard gate before any design (kickoff Step 0b, checklist §0, AGENTS.md §5).
    §7 documents the automated checks; §8 maps every claude-seo skill to a
    stage and lists which need keys.
  - **Automated checks:** new `SEO` workflow (`.github/workflows/seo.yml`):
    - every PR runs `scripts/seo-check.mjs` (dependency-free; checks every
      sitemap URL) plus Lighthouse CI (`lighthouserc.json`);
    - weekly, once `SEO_LIVE_URL` is set, it checks the live domain and
      opens a `seo-monitor` issue on failure.
  - **Redirects:** new `redirects.json` maps the previous site's URLs to
    new pages. `next.config.ts` serves them as permanent redirects, and the
    check script verifies each one.
  - **Project skill:** `.claude/skills/codero-seo` runs each stage and
    files reports under `docs/clients/<slug>/seo/`. `.claude/skills/` is
    now tracked; the rest of `.claude/` stays ignored.
  - **Pulling this into a client repo:** `seo.yml` adds a required-looking
    PR check. Fix any High findings it raises before merging.
- **Contrast and hero CLS (SEO/Lighthouse pass).** Faded text `text-ink/50|60|65`
  raised to `text-ink/70` (≥5.2:1 on canvas/canvasalt) across 18 files; footer
  and 404 `text-canvas/50` → `/70` (was 4.38:1 on primary). `accentfill`
  brightened `#A67C3D` → `#B08646` so `onaccent` text on it passes AA
  (4.18:1 → 4.75:1). The hero no longer adds cookie-banner bottom padding
  after hydration, which caused layout shift on first visit.
- **Cookie banner in front of the booking bar.** On phones the banner wraps
  to 116–146px but the bar was offset by a fixed 4.25rem, so the bar
  covered it (at 360px "Accept all" couldn't be tapped). The banner is
  now z-90 and publishes its real height (`--cookiebar-h`, read by the
  `cookiebar` spacing token); buttons stack under the message on phones.
  The hero gets top padding so it never slides under the header, and the
  final CTA band gets a photo backdrop so it no longer merges with the
  dark testimonials/reviews band above it.
- **Node 24 in `.nvmrc`** (was 20.11.0, end-of-life since April 2026).
  New repos created via "Use this template" failed their first CI run:
  a cold `npm ci` on Node 20.11 / npm 10.2.4 reports "Missing:
  @swc/helpers@0.5.23 from lock file" on Linux even though the lockfile
  is consistent; this repo only passed because of a warm npm cache. Node
  24 matches Vercel and local builds. **Client repos:** pull this, and
  set the Vercel project to Node 24 if it isn't already.
- **Hotel-site standard (mobile-first, conversion, depth)** — see AGENTS.md
  §4a. Mobile: 44px tap targets, 16px form fields on phones (no iOS
  zoom), 11px minimum text, rounded corners everywhere, skip link, and a
  site-wide `MobileBookBar` with tap-to-call. Conversion: booking-engine
  adapter (`lib/bookingEngine.ts`, SynXis + generic), book-direct perk,
  venue enquiry buttons with contact-subject preselect, room comparison
  table, optional room `sqm`. Depth: facilities, review summary band,
  config-driven stats, "Good to know" (`/policies`) and privacy pages,
  "every stay includes" on room pages; team/press/testimonials hide when
  empty. Compliance: GA4 loads only after cookie consent. **Client repos:**
  new `hotel.config` fields (`bookingEngine`, `directBookingPerk`, `stats`,
  `stayIncludes`, `reviewSummary`) and `lib/data` lists (`facilities`,
  `policies`) must be filled from the client's real facts when pulling.
- **Fixes found on a client build** (all would ship on any
  client): `llms.txt` built only from `hotel.config.ts` (it hard-coded
  another hotel's description, nearest city and perks); Hotel JSON-LD
  drops empty `sameAs`/email and an unconfirmed `petsAllowed`; listing
  pages no longer skip h1 → h3 (cards take `headingLevel`); nav logo,
  labels and CTA no longer wrap or collide at 1024–1279px; language
  switcher hidden on single-locale sites; footer social links only when
  set; booking modal dates use local time and departure must follow
  arrival; `MobileBookBar` no longer sits on top of the open modal.
- **Base tokens renamed off colour names:** `forest` → `primary`,
  `forestdeep` → `primarydeep`, `parchment` → `canvas`, `warmgrey` →
  `canvasalt`; `SectionLabel` variant `parchment` → `ondark`. Values
  unchanged. **Client repos:** rename these keys in `lib/tokens.ts` and
  any client-only components when pulling this.
- **Accent tokens renamed by role.** `gold` / `goldbright` are replaced by
  `accent` (on light), `accentfill` + `onaccent` (solid fills and the
  text on them) and `accentondark` (on dark), so each pairing can be
  tuned to WCAG AA independently instead of one hue being traded off
  between buttons and text. Values unchanged; Navbar, Footer, testimonial
  controls, cookie banner and dining chef role now use `accentondark`
  (was `gold` at 4.18:1 on forest — an AA failure). **Client repos:**
  rename `gold`/`goldbright` keys in `lib/tokens.ts` when pulling this.
- **Default `accent` darkened** from `#A67C3D` to `#785828` so the demo
  palette clears AA as text: 5.43:1 on parchment, 4.78:1 on warmgrey (was
  3.15:1 / 2.76:1). `accentfill` keeps `#A67C3D`.
- **Multilingual (i18n) support**, template-wide, configurable per client
  via `lib/locales.ts` (default demo set: `en`/`fr`/`de`). Adds:
  `next-intl` locale routing (`localePrefix: 'always'` — every URL is
  locale-prefixed, e.g. `/en/rooms`); `app/` restructured to
  `app/[locale]/...` (`/studio` and `/api` deliberately excluded);
  `middleware.ts` composes locale routing with the existing
  canonical-host noindex guard; field-level Sanity i18n via generated
  `localeString`/`localeText`/`localeBlockContent` object types
  (`sanity/schemas/objects/locale-fields.ts`) across all 6 content
  schemas; `lib/resolveLocale.ts` `pickLocale()` — the shared fallback
  mechanism so any untranslated field/document/UI message falls back to
  the default locale rather than rendering blank; `lib/data.ts` and
  `hotel.config.ts` translatable fields restructured to the
  `LocaleField` shape; `messages/{locale}.json` for UI chrome (nav,
  footer, booking modal, cookie banner) with real EN/FR/DE translations;
  `lib/seo.ts` `pageMetadata()` and `app/sitemap.ts` emit full
  `hreflang`/`alternates.languages` + `x-default` per page; JSON-LD
  gains `inLanguage`. New `AGENTS.md` §9 documents the hard rule: never
  fabricate translated marketing/editorial prose, only UI-chrome strings
  are translated directly in the template.
- **SEO audit follow-up** (`/seo audit` against the live demo). `KenBurnsHero`
  reserves space for the cookie banner on mobile so the hero CTAs aren't
  covered before consent is decided; `KenBurnsHero`/`PageHero` hero images
  get `fetchPriority="high"` (Next 15 doesn't derive it from `priority`
  automatically); `next.config.ts` adds a `Content-Security-Policy`, scoped
  off `/studio` so Sanity Studio's eval/worker/blob usage keeps working.
- **SEO hardening** (ported from the Selkie Bay dry run — `/seo audit`
  codebase + live passes). Adds: `lib/seo.ts` `pageMetadata()` for
  per-route canonical + OG + Twitter; CMS-aware `generateMetadata` and
  `sitemap.ts`; ISR on detail routes (`generateStaticParams` +
  `revalidate`, no more `force-dynamic`); `lib/schema.ts` with
  `@type: "Hotel"` (+ `@id`, `openingHoursSpecification`, `hasMap`,
  `amenityFeature`, `petsAllowed`), `HotelRoom`, `BlogPosting`,
  `BreadcrumbList`; file-convention `opengraph-image` routes; `next/font`
  self-hosting; `lib/tokens.ts` palette shared with OG image generation;
  `middleware.ts` canonical-host `noindex` guard; generated `/llms.txt`,
  `manifest`, `icon`, `apple-icon`; security headers in `next.config.ts`;
  AI-crawler rules in `robots.ts`; `LazyMotion` + mobile-gated reveals in
  `Motion.tsx`; slim cookie banner coordinated with `MobileBookBar`;
  `PageHero` scrim; `imageAlt` field on room/experience/journalPost.
  New config fields: `location.{street,locality,region,postalCode,country,
  regionLabel}`, `contact.phoneHref`, `reception`, `amenities`,
  `petsAllowed`, `seo.{descriptor,locationLabel,publishAggregateRating}`,
  `checkInISO`/`checkOutISO`.
- Added `SEO-PROCESS.md`; `NEW-CLIENT-CHECKLIST.md` §8 "SEO pass";
  `AGENTS.md` §5 SEO rules + consolidated the duplicated CRO section.
- Added guardrail system: `AGENTS.md`, `CLAUDE.md`, `eslint.config.mjs`,
  `SANITY-SCHEMA.md`, `CLIENT-ONBOARDING-TEMPLATE.md`, `GIT-WORKFLOW.md`,
  `NEW-CLIENT-CHECKLIST.md`, `.nvmrc`
- Re-enabled ESLint at build time in `next.config.ts` (was previously
  `ignoreDuringBuilds: true` — token drift wasn't failing the build)
- Baseline at time of writing: Next 15.3.3, Tailwind 3.4.17, six Sanity
  schemas (room, experience, offer, journalPost, testimonial, teamMember),
  seven-token colour system (forest/forestdeep/gold/goldbright/parchment/
  warmgrey/ink), Craigmore House as the reference build

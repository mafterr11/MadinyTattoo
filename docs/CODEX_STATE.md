# Madiny — checkpoint

Updated: 2026-12-06.

## Dependency maintenance — 2026-12-06

- Starting Git working tree was clean. All existing zone/content work was already committed; this task changes dependencies only, plus this checkpoint.
- Updated Next.js/eslint-config-next 16.3.8 → 16.5.0, React/react-dom 19.3.0 → 19.3.1, Framer Motion 13.5.1 → 15.0.1, Sharp 0.35.5 → 0.35.6, Tailwind/PostCSS plugin 4.3.3 → 4.3.5, PostCSS 8.5.29 → 8.5.34, Prettier 3.9.9 → 3.10.2. Other direct dependencies were already at their latest stable versions.
- ESLint 10.16.0 was evaluated but rejected: the latest stable eslint-plugin-react, jsx-a11y and import used by eslint-config-next still declare ESLint <=9 peer support. Kept 9.39.5, the latest compatible v9 release. npm marks v9 as unsupported/deprecated; final audit reports no known vulnerability in it. Reassess when those plugins support v10. No forced peer resolution or overrides were retained.
- Refreshed transitive dependencies and package-lock.json. Initial npm audit found 10 affected dependency entries (2 critical, 1 high, 7 moderate); final full audit, including development dependencies, reports 0 vulnerabilities at all severities. npm ls --all reports no dependency problems.
- `npm run build` passed with the default Turbopack on Next.js 16.5.0, including sitemap generation (19 URLs). The previous local Turbopack failure no longer reproduces. `npm run lint` passed.
- Local HTTP smoke checks passed on 15 pages, including all six zones: 200 responses, one H1, canonical origin and security header preserved. Next image optimization works; unknown zone returns 404.
- Browser checked on a fresh production preview: booking dialog opens, required selections enable advancing to step 2, dialog closes; mobile menu opens/closes; mobile carousel pagination and drag work; FAQ opens; portfolio artist selection works. No captured browser console errors. No WhatsApp message was sent.
- Source/UI changes were unnecessary. User explicitly requested local work only; no commit, push or deployment performed. The zone notes below are historical context, not outstanding work.

## Current work

- Six committed zone pages: Aviației, Floreasca, Băneasa, Dorobanți, Tei and Voluntari.
- `/zone/[slug]` prerenders only the six configured zones; unknown slugs return 404 with noindex. Aviației keeps its existing URL.
- Shared layout in `components/pages/ZonePage.jsx`; copy in `lib/zones.js`, suggested Maps starting points in `lib/zoneOrigins.js`, SEO metadata/JSON-LD in `lib/zoneSeo.js`.
- All areas refer to the single real studio at Șos. Pipera 61. No new branches, fixed journey times or parking promises.
- Six dedicated PNG Open Graph/Twitter cards, 1200×630, under `public/og/zone/`. Regenerate via `npm run og:zones`; generator uses the real studio photograph.
- `/zone` lists all six pages with crawlable links and CollectionPage/ItemList schema. Its labels now cover București and Ilfov. Voluntari has City/Ilfov areaServed; the existing București pages keep their previous schema. Aviației and Tei link to Voluntari.
- Previously authorized changes retained: canonical origin `https://www.madinytattoo.ro`; footer Zone link; tattoo/piercing FAQ sections; mobile carousel, equal buttons, compact layout and animated zone FAQs.

## Verification

- Final `next build --webpack` passed. Default Turbopack previously encountered a local worker-process error; no bundler configuration was changed.
- Focused ESLint passed for zone routes, shared page, and zone data/SEO modules.
- `npm run sitemap` regenerated 19 URLs, all on www, including the six zones.
- Local HTTP checks passed on all five pages: 200 status, unique title/description, one H1, self-canonical, matching OG/Twitter URLs, accessible PNGs with correct dimensions, Service areaServed matching the zone, actual business address, four visible FAQ questions matching JSON-LD, and internal links.
- Hub links/ItemList verified; unknown-zone response 404/noindex verified.
- Browser: hub images loaded, desktop layout checked; Floreasca mobile checked for overflow and functional FAQ. No browser console errors observed.
- Voluntari: compiled static route is marked complete in `.next/prerender-manifest.json`; focused ESLint passed. Local HTTP checks verified 200, one H1, title, self-canonical, matching OG/Twitter image URLs, image 1200×630, City/Ilfov schema, four FAQ entries, hub/related links and sitemap inclusion. Existing Aviației areaServed and unknown-slug 404 were rechecked.
- Voluntari mobile: screenshot checked at 390×844, no horizontal overflow. Screenshot: `C:/Users/mafte/.codex/visualizations/2026/10/30/01a18bcd-2730-74b2-bfb9-f7aaa72a69fa/voluntari-mobile.jpg`.
- Historical previews used ports 3123–3128 on October 30. Their current state is unknown; do not assume they are still running or stop unrelated user processes.

## Publication

Dependency maintenance is local and uncommitted. No push or deployment was performed. No ranking or traffic improvement has been measured or promised.

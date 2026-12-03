# Sena Enterprises R&D page update — implementation brief

**For:** Claude Code (implement everything in this brief).
**Not for:** Henry or any other agent. Do not have Henry build or edit the page.
**Pages:** `https://www.senaenterprises.com/r&d` (EN) and `https://www.senaenterprises.com/r&dPT` (PT).
**Repo files to edit:** `public/r&d/index.html` and `public/r&dPT/index.html` (keep both in sync; translate new copy on the PT page). These are standalone static HTML files with inline CSS. Do not invent a new Next.js route or a new stylesheet.
**Repo:** `claudiosenapontes-stack/bxpdevelopers`, working copy at `/Users/claudiopontes/claude code/bxpdevelopers`.
**Current branch when this brief was written:** `add-domain-metadata` @ `600c032`.
**Work only on a new local branch** (suggested name: `rd-story-update`) or locally uncommitted. **NO deploy, NO `vercel --prod`, NO push to production, NO `git push` to `main` (or to `add-domain-metadata`).** Claudio approves before any deploy. A local preview is fine.

---

## Narrative (one story, with transitions)

The page must read as **one story**, not four disconnected modules. Write short transitional sentences between sections. Order is mandatory:

1. **Domestic wealth migration into Florida at scale**
2. **Florida’s new property-tax reduction, amplifying that migration**
3. **International demand**, with Brazil the 2nd-largest foreign buyer **by transaction count** (never by dollars)
4. **Cash-buyer dominance at $3.5M+**, showing the market is rate-insensitive

National story first (wealth flowing into Florida), then the tax incentive on top, then the international angle with Brazil, then cash buyers.

Keep the existing market-study sections (Units, Growth, Cities, the current cash / rate-sensitivity analysis, Method) in the same visual system. Lead with the four-part story above (after the existing hero/KPI chrome, or with the hero/lede lightly updated so it introduces this story). Do not delete the audited $3M+ band study. Do not invent a new look.

Highlight **section 3 (international buyers)** visually, using only existing highlight patterns already on the page (for example the `.insight` left rule in `--red-hi`, a `.card`, KPI-style figures, or a `.pill`). Do not invent a new accent, border, or background.

---

## Mirror exactly (no new styles)

Inspect `public/r&d/index.html` (the live Research & Development page audited 2 Dec 2026; byte-identical to the live site at commit `600c032`) and reuse its inline CSS classes and tokens. Also stay consistent with the rest of senaenterprises.com (same logo, Geist typography, dark luxury palette used on `/invest`, `/sourcing`, and the deal pages). **Do not add new CSS colors, fonts, type sizes, or component patterns.** If a new chart or map is needed, draw it with the existing `.chart` / SVG rules and the palette below.

### Color palette (CSS custom properties — use these names and hex values only)

| Token | Value | Role |
|---|---|---|
| `--ink` | `#0B0B0C` | Page background (`body`) |
| `--ink-2` | `#111214` | Table header background |
| `--ink-3` | `#17181B` | Available ink step (already defined) |
| `--card` | `#131416` | Card / city-tile background |
| `--paper` | `#F3F3F0` | Body text; selected segment control |
| `--silver` | `#BDBFC4` | Secondary / Broward chart series; lender bars |
| `--mute` | `#8C8E92` | Labels, nav, muted numerals |
| `--soft` | `#B4B6BA` | Lede, body supporting text |
| `--line` | `rgba(255,255,255,.09)` | Section, card, and table borders |
| `--line-2` | `rgba(255,255,255,.16)` | Stronger hairline (segment control, pills) |
| `--red` | `#8B0E14` | Deep brand red |
| `--red-hi` | `#D0222B` | Highlight: hero/section index rules, insights, Palm Beach / 2026 series |
| `--pos` | `#7FC8A0` | Positive / up |
| `--neg` | `#E5484D` | Negative / down |
| `--s25` | `#5E6168` | 2025 series |
| `--s26` | `#D0222B` | 2026 series |
| `--c-md` | `#F3F3F0` | Miami-Dade series |
| `--c-bw` | `#BDBFC4` | Broward series |
| `--c-pb` | `#D0222B` | Palm Beach series |
| Tooltip bg | `#1E2023` | `#tip` |
| Pill down text | `#F08A8D` | `.pill.r` |
| Sticky bar | `rgba(11,11,12,.82)` + `backdrop-filter: blur(14px)` | `.bar` |
| Hairline fills | `rgba(255,255,255,.025 / .03 / .05 / .09 / .16)` | Table hover, bar tracks |
| Pos/neg pill borders | `rgba(127,200,160,.45)` / `rgba(229,72,77,.5)` | `.pill.g` / `.pill.r` |
| Shadow | `0 8px 24px rgba(0,0,0,.4)` | Tooltip only |

`color-scheme: dark`. Do not introduce light-mode sections or new accent colors.

### Typography (families, files, weights, sizes, letter-spacing)

- **Sans:** `"Geist","Helvetica Neue",Helvetica,Arial,sans-serif` → `--f`
- **Mono:** `"Geist Mono",ui-monospace,"SF Mono",Menlo,monospace` → `--mono`
- **Live page load:** Google Fonts `Geist` weights **200, 300, 400, 500** and `Geist Mono` weights **400, 500** (already linked in the page `<head>`).
- **Repo font files (do not replace; site-wide Next app also uses these):** `app/fonts/GeistVF.woff`, `app/fonts/GeistMonoVF.woff`.
- **Body:** weight **300**, size **15px**, line-height **1.55**, antialiased, color `--paper` on `--ink`.
- **h1, h2, h3:** weight **300**, `letter-spacing: -.025em`, `text-wrap: balance`.
- **h1 (hero):** `font-size: clamp(34px, 5.2vw, 72px)`, line-height **1.04**, max-width 18ch. The trailing italic clause is not italic — use `<em>` with `font-style: normal; color: var(--mute)`.
- **h2 (section):** `font-size: clamp(26px, 3.2vw, 44px)`, line-height **1.08**.
- **Card h3:** 16px, weight 400, letter-spacing `-.01em`. The right-side meta in the h3 is mono 12px, letter-spacing `.04em`.
- **Method h3:** 18px, weight 400.
- **Lede:** `clamp(15px, 1.25vw, 18px)`, color `--soft`.
- **Section intro / insight:** 14.5px, color `--soft`. Insight `<b>` is `--paper`, weight 400.
- **KPI value (`.kpi .v`):** `clamp(34px, 4vw, 58px)`, weight **200**, letter-spacing `-.04em`, line-height 1. Small suffix `.42em`, color `--mute`.
- **KPI description:** 13px, `--soft`.
- **`.label` (eyebrows, hero meta, footer line):** mono, **11px**, `letter-spacing: .14em`, uppercase, `--mute`.
- **In-page nav links:** mono, 11px, `letter-spacing: .12em`, uppercase, `--mute`, hover `--paper`.
- **Segmented controls (`.seg button`) and legends:** mono, 11px, uppercase; buttons `letter-spacing: .1em`, padding 8px 14px, pill radius 999px. Selected: background `--paper`, color `--ink`.
- **Chart / axis text:** mono, 10.5px, fill `--mute`. Value labels `.vl`: 10px, `--soft`.
- **Tables:** 13.5px; headers mono 10.5px, `letter-spacing: .1em`, uppercase, `--mute`, weight 400, background `--ink-2`.
- **Pills:** mono 10px, `letter-spacing: .06em`, uppercase, radius 999px.
- **No new font families. No weights outside 200 / 300 / 400 / 500.**

### Section structure and spacing

- Page width: `.wrap` max-width **1360px**, horizontal padding `--pad: clamp(16px, 4vw, 56px)`.
- **Sticky header `.bar`:** height **64px**, logo image height **26px** (`/victoriapark/img/logo.png`), logo links `/`. Right-side `.label` reads `R&D`. In-page nav gap 22px; hide nav below 900px.
- **Hero:** padding `clamp(48px, 8vh, 96px) 0 clamp(32px, 5vh, 56px)`, bottom hairline. `.tag` row with a **28×1px** `--red-hi` rule before the eyebrow (`.tag::before`). Meta row of `.label` spans, gap `8px 28px`, margin-top 28px.
- **KPI strip `.kpis`:** 4 columns (2 below 860px), bottom hairline, values stacked above 13px descriptions, vertical dividers between KPIs.
- **Sections:** padding `clamp(48px, 8vh, 88px) 0`, bottom hairline, `scroll-margin-top: 64px`. Section header `.sh` is a 7/5 grid (stack below 860px). Index row `.idx` uses a **22×1px** `--red-hi` rule and a mono label such as `01 · Volume`.
- **Cards `.card`:** background `--card`, 1px `--line`, radius **14px**, padding `clamp(16px, 2vw, 24px)`. Grids: `.grid2` / `.grid3` with 16px gap.
- **City tiles `.city`:** radius 12px, padding 16px 18px (use only if needed; prefer cards for new blocks).
- **Insight callout `.insight`:** 2px left border `--red-hi`, padding `4px 0 4px 18px`.
- **Tables:** wrapped in `.tw`, radius 14px, hairline border.
- **Charts:** `.chart` full width, SVG `width:100%; height:auto`, group hover opacity .75 on `rect.b`. Use existing county colors `--c-md` / `--c-bw` / `--c-pb` and series colors `--s25` / `--s26` / `--pos` / `--neg` as appropriate. Tooltip `#tip` already defined.
- **Segmented controls `.seg`:** pill container, border `--line-2`, padding 3px.
- **Buttons / CTAs:** the current R&D page has **no filled CTA buttons** — only logo, in-page text nav, and `.seg` toggles. Do not add new button styles (no filled red pills, no new hover backgrounds). If a control is needed, use `.seg`.
- **Dividers:** 1px `var(--line)` only (section, hero, KPI, card, table). Do not add thicker rules except the existing 2px `--red-hi` insight bar and the 28px / 22px index hairlines.
- **Backgrounds:** flat `--ink` page, `--card` panels, sticky frosted `--ink` bar. No gradients, no photography backgrounds, no new shadows except the existing tooltip shadow.
- **Footer:** padding `36px 0 48px`, logo height **20px** at opacity .75, `.label` text: `R&D · For internal and investor discussion · Not investment advice`.
- **Motion:** `.reveal` fade/slide (14px, .7s, cubic-bezier(.2,.7,.1,1)); honor `prefers-reduced-motion`.
- **Breakpoints already in the file:** 900px (hide bar nav), 860px (KPI/section/method stack), 980px (card grids).

### Nav for new sections

Extend the existing in-page `.bar nav` (mono, uppercase, 11px) with anchors for the four new story sections. Do not replace it with the marketing-site nav. The public homepage also has `/invest` and `/sourcing`; those are other routes. This page keeps its R&D chrome (logo home, section anchors, `R&D` label).

---

## Section 1 — IRS wealth-migration map

- **Claudio’s visual/data source (build the map from this post):** https://www.instagram.com/p/DfhgHHstxEm/
- Figures to show (confirm against official IRS SOI migration data; cite the **exact SOI data year**):
  - Florida gained **$20B+** in adjusted gross income.
  - California lost about **$11B**.
  - New York about **$9B**.
  - Texas gained about **$5B**, plus North Carolina, South Carolina and Tennessee.
  - Those four (TX + NC + SC + TN) combined still sit **below Florida’s $20B**.
- Time window: last 12 months of IRS SOI migration data (name the official vintage, not “last 12 months” if the file is a tax year).
- Render as a **US map or ranked bar chart** using existing `.chart` SVG rules and the palette above (gains in `--pos`, losses in `--neg`, Florida emphasized with `--red-hi` or `--paper` — do not add map-specific colors).
- If a figure cannot be confirmed from the official IRS SOI source, print it only with the label **“independently researched and not found in public records”**. Do not invent a number or a year.

---

## Section 2 — Florida’s new property-tax reduction law

- **Claudio’s sources:**
  - Law / incentive post: https://www.instagram.com/p/DgIqTudGiAJ/
  - Vote post (ballot or legislative vote): https://www.instagram.com/p/Df4yXVqkUie/?img_index=2
- Explain what the law does for homeowners and investors. Cite or summarize the posts, then **verify** statute/bill number, effective date, and vote details (whether it was a ballot measure or a legislative vote, the date, and the result) against official Florida sources: **flsenate.gov** and **leg.state.fl.us** (and, for a statewide ballot, the official Division of Elections / county canvassing results).
- Do **not** invent bill numbers, effective dates, vote totals, or what the law does.
- Frame the section in the story order: wealth is already flowing into Florida → this tax incentive amplifies it → then hand off to the international angle.

---

## Section 3 — International buyers (HIGHLIGHT this section)

- **Primary published source:** Florida Realtors *2026 Profile of International Residential Transactions* (August 2025 – July 2026).
- **Claudio’s supporting source (use for this section and for the cash-buyer graph):** https://www.instagram.com/p/Dfx_NeblTHo/?img_index=2
- Countries to feature: Canada, Mexico, United Kingdom, Brazil (Colombia appears as the tie on count).
- **By transaction count:** Canada **24%**; Brazil is **2nd, tied with Colombia at 6%**.
- **By dollar volume:** Canada **$1.6B**, Mexico **$981M**, United Kingdom **$711M**, Brazil **4th at about $678M** on roughly **800 properties**.
- **Always phrase Brazil as “2nd-largest foreign buyer by number of transactions.” Never say Brazil is 2nd by dollars.** Brazil’s dollar rank slipped from 2nd to 4th vs the prior year’s report even though its own spending only dipped modestly, because Mexico and the UK grew faster. The “second largest country investing in Florida real estate” claim is accurate by transaction count only.
- Highlight this section with existing patterns only.

---

## Section 4 — Cash-buyer graph

- Closed sales over the last few years in **Miami-Dade, Broward and Palm Beach** for properties **over $3.5M**.
- About **68% cash at $3.5M**, with cash share **rising with price tier**.
- Point: **Sena’s market is rate-insensitive**.
- **Claudio’s source (shared with section 3):** https://www.instagram.com/p/Dfx_NeblTHo/?img_index=2
- Also cite the underlying data source (MLS / MIAMI Realtors / Florida Realtors / Redfin cash-share data, or the existing deed-sample / DOR work already on the page if that is what supports the figure). If the exact 68% at $3.5M, the trend over “the last few years,” or the rising-with-price shape cannot be confirmed, label those figures **“independently researched and not found in public records”** rather than inventing or stretching the current $3M+ sample.
- The live page already reports a deed-sample cash share (KPI ~63% at $3M+; county figures Palm Beach 66%, Broward 68%, Miami-Dade 55%). Do not silently overwrite those audited figures. Add the $3.5M+ view as specified and keep source notes honest.

---

## Additional Instagram source

Claudio also sent https://www.instagram.com/p/DWo-JenCb7G/ in the same set. He did not assign it to a section. Open it, and if it clearly supports one of the four sections, use it there and say so in the source line. If it does not, mention it in Method/sources and do not force it into the narrative.

Captions and images for all five Instagram posts could not be fetched automatically from a login wall. **Open each post, read the caption and slides, and use them.** Do not scrape private or login-gated content into the repo as copyrighted full-resolution embeds unless a simple citation/link plus an original chart built from the figures is enough (preferred: original chart/map in the existing SVG style, plus a cited link).

---

## Style references

Claudio said reference pictures would be in the Grok Bot chat for visual context only. No new image files were found in the chat attachments (newest still 9 Nov 2026) or in `/workspace/uploads` as of 3 Dec 2026. **Match the live R&D page, not a new look.** The Instagram posts are data/visual sources for the charts and the tax/vote story, not a license to restyle the page. Do not embed the Instagram images as decorative art.

---

## Other constraints

- No supplier names or logos.
- Projections are not guarantees. Keep the footer disclaimer.
- Do not invent facts. Unconfirmed figures get the exact phrase: **independently researched and not found in public records**.
- Do not add `index,follow` or remove the internal/investor footer unless asked; leave indexing and the disclaimer as they are.
- When finished, leave a short local note (e.g. at the top of this file or a `RD_BRIEF_RESULT.md` next to it) listing: files changed, sections added and in what order, any figure that could not be sourced officially, and how to preview locally. Still: no push, no deploy.

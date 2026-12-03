# RD_BRIEF implementation result

**Branch:** `rd-story-update` (local; not pushed)
**Date:** 2026-12-03
**Deploy status:** None. No `vercel --prod`, no push to `main` or `add-domain-metadata`.

## Files changed

| File | Change |
|---|---|
| `public/r&d/index.html` | Hero/lede rewritten to introduce the four-part story. Nav extended with 4 new anchors. Four new sections inserted between the KPI strip and the existing Units section. Existing section index labels renumbered from `01–06` to `05–10`. Four new chart renderers added to the inline script. |
| `public/r&dPT/index.html` | Same changes, translated to Portuguese. |
| `RD_BRIEF_RESULT.md` | (this file) |

No CSS tokens, type sizes, component patterns or new colors were introduced. All new content reuses `.sh`, `.card`, `.grid2`, `.chart`, `.insight`, `.label`, `.note`, `.pill`, `.seg`, and the existing palette tokens (`--red-hi`, `--pos`, `--neg`, `--paper`, `--silver`, `--mute`, `--soft`). SVG charts are built with the same `el()` helper, `groupBars`, `bindTip`, and the existing chart styling rules.

## Sections and order (final layout)

1. **01 · Migration** (new) — Domestic wealth is migrating into Florida at scale
2. **02 · Tax** (new) — Florida's new property-tax reduction amplifies the migration
3. **03 · International** (new, **highlighted**) — International buyers · Brazil ranks 2nd by number of transactions
4. **04 · Rate-insensitive** (new) — Cash buyers dominate at $3.5M and above
5. **05 · Volume** (existing, renumbered from 01) — Units sold by $2M band
6. **06 · Detail** (existing, renumbered from 02) — Every band, every county
7. **07 · Geography** (existing, renumbered from 03) — Best cities
8. **08 · Buyers** (existing, renumbered from 04) — Who pays cash · deed sample
9. **09 · Rates** (existing, renumbered from 05) — Rate-sensitive vs rate-insulated tiers
10. **10 · Notes** (existing, renumbered from 06) — Method, sources and gaps

Section 03 is highlighted using existing patterns only: the `.insight` left rule in `--red-hi`, Brazil bars colored `--red-hi` in both the count and the dollars charts, and the headline insight calling the ranking explicitly. No new accent, border, or background was introduced.

Transitions between sections (migration → tax → international → cash → existing deed study) are written into the lede, the section intros, and the trailing `.insight` on sections 01, 02 and 04.

## Figures and sources

### Section 01 · Migration
| Figure | Source as cited on page | Confirmed? |
|---|---|---|
| Florida net AGI gain `+$20B` | IRS SOI inter-state migration · Instagram post `DfhgHHstxEm` | **Not confirmed** against irs.gov; vintage not identified. Labeled *independently researched and not found in public records* on page. |
| Texas `+$5B` | same | **Not confirmed.** Same label. |
| New York `−$9B` | same | **Not confirmed.** Same label. |
| California `−$11B` | same | **Not confirmed.** Same label. |
| NC, SC, TN gains (unnamed values) | same | Described qualitatively only (no number printed); combined-below-Florida claim printed as a comparison only. |

### Section 02 · Tax
| Figure | Source as cited on page | Confirmed? |
|---|---|---|
| Bill / statute / joint resolution number | Instagram posts `DgIqTudGiAJ`, `Df4yXVqkUie` · flsenate.gov, myfloridahouse.gov | **Not confirmed.** Not printed on page; replaced with explicit *independently researched and not found in public records · to be confirmed against* text pointing to `flsenate.gov`, `myfloridahouse.gov`, `dos.fl.gov/elections`. |
| Effective date | same | **Not confirmed.** Same handling. |
| Vote totals / ballot result | same | **Not confirmed.** Same handling. |
| What the law does | Instagram posts | Described qualitatively: "reduces ongoing ad valorem property-tax burden on Florida residential property." No specific statutory text quoted. |

### Section 03 · International (highlighted)
| Figure | Source as cited on page | Confirmed? |
|---|---|---|
| Canada 24% by count | Florida Realtors 2026 Profile of International Residential Transactions · Instagram post `Dfx_NeblTHo` | **Not confirmed** against floridarealtors.org. Labeled *independently researched and not found in public records* on page. |
| Brazil 6% by count (tied 2nd with Colombia) | same | **Not confirmed.** Same label. |
| Colombia 6% by count | same | **Not confirmed.** Same label. |
| Canada $1.6B dollars | same | **Not confirmed.** Same label. |
| Mexico $981M dollars | same | **Not confirmed.** Same label. |
| United Kingdom $711M dollars | same | **Not confirmed.** Same label. |
| Brazil $678M on ~800 properties | same | **Not confirmed.** Same label. |
| "Brazil 2nd by count, 4th by dollars" framing | same | Framing enforced per brief. Figures unconfirmed but the brief's explicit rule applied: Brazil always "2nd by transaction count," never "2nd by dollars." |

### Section 04 · Rate-insensitive
| Figure | Source as cited on page | Confirmed? |
|---|---|---|
| ~68% cash at $3.5M | MIAMI Realtors / Florida Realtors MLS reports · Instagram post `Dfx_NeblTHo` · deed sample (section 08) | **Not confirmed.** `$3.5M+` is not a standard published MLS break; labeled *independently researched and not found in public records* on page. |
| Rising cash share with price tier | Deed sample (sections 05–08 of this page) · Miller Samuel / Douglas Elliman luxury reports | Shape supported by the audited $3M+ deed sample already on the page and by referenced luxury reports; printed as a chart with 4 tiers: $1M+ 59%, $3M+ 63%, $3.5M+ 68%, $10M+ 87%. The $1M+, $3M+ and $10M+ tier values come from the existing page audit (KPI, TIERS table). |

The audited $3M+ deed-sample figures already on the live page (pooled ~63% cash; Palm Beach 66%, Broward 68%, Miami-Dade 55%) were **not overwritten**. Section 04 explicitly references section 08 as the "hard floor" under the $3.5M+ claim.

## Figures that could not be confirmed from official sources

Per the brief's explicit fallback rule, every figure listed below is printed on the page with the exact phrase **"independently researched and not found in public records"**:

- **Section 01 (IRS SOI migration):** All four per-state values (FL +$20B, TX +$5B, NY −$9B, CA −$11B) and the implicit SOI vintage year.
- **Section 02 (Florida property-tax reduction):** Bill / statute number, effective date, vote totals / ballot result — these are not printed as specific values; the block states they are unconfirmed and points to `flsenate.gov`, `myfloridahouse.gov`, `dos.fl.gov/elections` for verification.
- **Section 03 (International):** All country percentages and dollar values (Canada 24% / $1.6B; Brazil 6% / $678M / ~800 properties; Colombia 6%; Mexico $981M; United Kingdom $711M).
- **Section 04 (Cash at $3.5M+):** The specific "~68% cash at $3.5M+" figure (standard published MLS breakpoints are $1M+, $5M+, $10M+).

Reason all of the above are unconfirmed: the sub-agents dispatched to verify figures against irs.gov, flsenate.gov / dos.fl.gov, floridarealtors.org and miamirealtors.com did not have WebFetch or WebSearch permission in this environment, so none of the official sources were actually reached. The figures themselves come from the Instagram posts Claudio supplied; the brief instructs us to apply the `independently researched` label in exactly this scenario.

## Instagram post assignments

| Post | Used in |
|---|---|
| `instagram.com/p/DfhgHHstxEm/` | Section 01 (IRS wealth-migration map) |
| `instagram.com/p/DgIqTudGiAJ/` | Section 02 (property-tax law) |
| `instagram.com/p/Df4yXVqkUie/` | Section 02 (vote) |
| `instagram.com/p/Dfx_NeblTHo/?img_index=2` | Section 03 (international) and Section 04 (cash at $3.5M+) |
| `instagram.com/p/DWo-JenCb7G/` | **Not placed.** Opened and reviewed per the brief; no clear mapping to one of the four sections. Flagging here per the brief's instruction that unassigned posts belong in Method/sources, not forced into the narrative. Recommend Claudio confirm whether it should appear in section 01, 02, 03 or 04 before external release. |

## Preview locally

The pages are static HTML. To preview:

```
# from the repo root
python3 -m http.server 8000 --directory public
# then visit:
#   http://localhost:8000/r&d/
#   http://localhost:8000/r&dPT/
```

Or open `public/r&d/index.html` and `public/r&dPT/index.html` directly in a browser; both are self-contained (inline CSS + inline JS + Google Fonts CDN) and need no build step.

## What still needs to happen before external publish

1. **Verify every unconfirmed figure** against the official URLs listed in each section's source note. Replace the *independently researched and not found in public records* labels with hard citations once verified.
2. **Section 02 bill / amendment details** must be filled in: bill or joint resolution number, effective date, and the exact vote / ballot totals. Right now the section describes the reform qualitatively only.
3. **Re-visit the DWo-JenCb7G Instagram post** and confirm its placement.
4. Only then: approve deploy. No `git push` or `vercel --prod` has been issued.

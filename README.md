# MailROI — Direct Mail ROI Calculator

A free, single-page calculator that lets a small-business owner answer **"will direct mail actually pay off for me?"** in 60 seconds — and softly funnels qualified leads to Inspired Design for the actual print + mail job.

## What it is

- Inputs: mail piece type, quantity, cost per piece, response rate, conversion rate, average sale, gross margin, LTV multiplier.
- Outputs: total cost, projected revenue, net profit, **estimated ROI**, cost per acquired customer, plus an honest insight card that calls out unrealistic assumptions.
- Side rails: download as CSV, "print to PDF" summary, copy-shareable URL (state encoded in the hash), and a soft lead-capture CTA that triggers a pre-filled `mailto:hello@nsprd.com` with the full projection.
- All in one self-contained `index.html`. No build step, no external deps.

## Who it's for

- **Primary:** Small business owners (restaurants, salons, contractors, real estate, dentists, services) who are considering direct mail but don't know if it pencils out.
- **Secondary:** Marketing folks at small agencies who need a quick client-facing number.
- **Distribution buyer:** Anyone searching `"direct mail roi calculator"`, `"is direct mail worth it"`, `"eddm cost calculator"` — high-intent commercial keywords.

## Why it's not a novelty

It solves a real recurring question with real money attached. The output of this tool **is the conversion path** — every projection ends with "ready to actually run a campaign?" → quote request to Inspired Design. Even if 1% of monthly visitors convert into a $1,500 EDDM print run, this funds itself many times over.

## Scoring (70/100 filter)

| Dimension | Score | Notes |
|---|---|---|
| Pain real and obvious | **18 / 20** | Direct mail spend is a recurring SMB decision with budget on the line. "Should I do this?" is asked weekly in marketing forums. |
| Clear buyer or user | **18 / 20** | Local SMB owner, exact match for Inspired Design's ICP. |
| Fast to ship in one night | **14 / 15** | Pure JS, no backend required. Lead capture uses `mailto:` + localStorage fallback. |
| Easy distribution path | **13 / 15** | High-intent SEO keyword target (`direct mail roi calculator`); FAQ section is built for snippet capture; obvious linkable asset from `nsprd.com`. |
| Retention / repeat use | **10 / 15** | Per-campaign tool, not daily, but every new campaign re-uses it; bookmarked by agencies. |
| Monetization path believable | **14 / 15** | Every lead = potential 4-figure print+mail job. Conversion math is the *entire* product. |
| **Total** | **87 / 100** | ✅ Well above the 70 threshold |

## Backlog items consumed / not consumed

- `NEXT_MONETIZABLE_IDEAS.md` items #1 (PrintQuote) and #2 (Artwork Rescue) already shipped on May 18 and May 17 respectively.
- This is an **adjacent #4-style lead-gen tool** but sharpened: instead of a generic "promo pack" generator (which overlaps with the April 25 Poolside Promo Forge), this is a calculator with a SEO-defensible commercial keyword and a direct revenue tie.

## Monetization path

1. **Now (free tool, lead gen):** Capture leads → Inspired Design quotes EDDM/postcard jobs. Average job estimate: $1,200–$3,500.
2. **Phase 2 (paid utility):** Add a "pro" tier — save campaigns, compare scenarios, A/B test list segments, multi-touch ROI modeling. $19/mo.
3. **Phase 3 (white-label):** License to print shops and marketing agencies under their brand. $99/mo per shop.

## Distribution plan

- Deploy to `mailroi.nsprd.com`
- Submit to Indie Hackers "Free Tools" thread
- Cross-link from `nsprd.com` services pages with `?ref=mailroi`
- Target keywords in `<title>` and FAQ: "direct mail roi calculator", "eddm cost", "postcard marketing roi"
- Future: blog post on `nsprd.com` walking through real campaign math, linking back to the tool.

## Tech notes

- Single `index.html` — HTML + CSS + JS inline.
- Dark mode, mobile responsive, fully keyboard navigable.
- State is encoded into URL hash → shareable, bookmarkable projections.
- No external CDN dependencies — fully self-hostable.
- Designed to handle very large numbers gracefully (locale-formatted, no overflow).
- Lead form persists to `localStorage` and pre-fills a `mailto:` to `hello@nsprd.com` for the real follow-up. A backend handoff (Supabase or a simple Cloudflare worker) is the obvious next step.

## Files

- `index.html` — everything inline.
- `README.md` — this file.

## Next steps after ship

- Wire lead form to a real endpoint (Supabase table or Vercel serverless function).
- Add Plausible/PostHog so we can measure visit → lead conversion.
- Write a launch blog post on `nsprd.com` and submit to relevant subreddits (r/smallbusiness, r/marketing, r/Entrepreneur).
- Add a "schedule a 15-min call" calendly link as an alternate CTA.

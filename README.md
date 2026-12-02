# Domino's Oil Tank Service: redesign proposal

[![Domino's Oil Tank Service social preview: a same-day work order checks itself off, the fuel gauge rises as usable oil goes into the new tank, a Done right stamp lands and the mobile tab bar rises](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **oiltankreplacementqueens.com**, the website of Domino's Oil Tank Service, a family-owned oil tank replacement company at 34-36 56th St, Woodside, NY 11377, serving all of Queens since 1980 ((718) 989-2105, every day 7 AM–9 PM, emergencies 24/7).

**Live preview:** https://oil-tank-replacement-queens.vercel.app

## Concept

**Stop the domino effect.** The company's name is the brief. A rusting tank starts a chain: a pinhole, oil on the floor, fumes in the house, the soil, then the cleanup bill and the fines (the live site's own argument for replacing early). Domino's is the one tile that doesn't fall.

- **Hero:** the company's own crew photo (two crew members wheeling an old tank to the truck) with a **same-day work order** pinned over it. On load, the six steps check themselves off (drain, haul out, set the new tank, connect, transfer your usable oil, fire the burner). The vial float gauge rises from E to F when the usable oil goes into the new tank (a detail from the Astoria page), and a "Done right / Heat back on" stamp lands. The headline is the company's tagline: *Oil tank replaced the same day. Done right.*
- **"What's going on with your tank?"** The service list becomes five situations people actually call about: *It's leaking right now* (the five safety steps from the FAQ), *It's 15+ years old*, *The oil company won't fill it*, *My stairs are tight*, *I want more protection*. Hero chips jump straight to the matching tab.
- **Tanks & prices:** the three tanks as tabs with real prices and specs, beside a **to-scale floor plan** (1 square = 1 ft) comparing the 60 × 27 in horizontal Granby footprint with the 44 × 26 in upright Roth. Extras are listed openly ($0 nights and weekends, $200–$400 oil lines, $150–$300 concrete base).
- **The domino chain (set piece, near the end):** six ivory dominoes, pips 1–6, one per step of the chain. When the section scrolls into view, the "Pinhole leak" tile is lifted out, the yellow Domino's tile (with the logo's tank pictogram) drops into its slot, and the first tile tips and stops against it. *Wait and see* replays the full collapse.

**Page order:** hero → proof band → situations → the swap (8 steps) → tanks & prices → our work → reviews → areas → domino chain → FAQ → estimate + contact.

**Carried over from the live brand:** the logo (yellow tile, tank pictogram, DOMINO'S / OIL TANK SERVICE wordmark, redrawn as vector), the brand yellow `#FFC107`, navy `#162A4A` (deepened to `#14243F`), the blue accent `#0D95CE` (with a darker `#0A6A93` for text), Inter as the UI and body face, and the tagline "When you want the job done right."

## Audit summary (live site, December 2026)

1. **The estimate form is a third-party embed with a heavy ask.** There's no native form on any page. The Free Estimate page loads a MightyForms iframe by script, and it requires email, full street address and a project description before anyone calls back. → A native six-field callback form (name, phone, neighborhood, situation, tank location, best time).
2. **Self-serving review markup.** The homepage JSON-LD gives the business a 5.0 `AggregateRating` from 3 reviews plus `Review` objects, all written on its own site, and the hero shows five gold stars with no source. Google treats self-serving LocalBusiness review markup as ineligible and it can draw a manual action. → Removed; link to the Google Business Profile reviews instead.
3. **No social previews on the main pages.** The homepage, Services, FAQ and Free Estimate pages have no Open Graph or Twitter tags (only the neighborhood pages do), so a shared link shows no image. → Full OG/Twitter set with a video preview.
4. **Stock photos stand in for the business.** The header's "Call Now" uses a stock headset agent with a green "online" dot, the same photo is the 192px favicon and app icon, and a stock-looking smiling technician fronts several pages, while the real crew photos are buried in the gallery. → The crew photo leads the hero, the gallery is the company's own jobs, and the logo becomes the icon.
5. **Conflicting facts.** "Over 40 years" (FAQ) vs. "over 45 years" (About, Services); a replacement takes "4 to 6 hours" (FAQ) vs. "3 to 4 hours" (Roth and Astoria pages); tanks last "15–20 years" vs. "20 years or older" (Astoria); the cost table says "10 years" warranty on every tank, the FAQ says details are given at installation, and the labor warranty length is never stated. → One source of truth (see "Confirm before launch").
6. **The homepage is a wall of keyword copy.** About 3,000 words with phrases like "oil tank replacement near me," ten H2s, a link inside an H2 ("How To Find The Best Oil Tank Replacement Prices Near Me"), and the actual prices six screens down. Every page repeats an "Oil Tank Replacement Queens NY" H2 in the footer, and the Services page links "oil tank replacement cost" and "new oil tank cost" to the same URL. → Prices in the hero and their own section; headings written for people.
7. **No email address and no contact page.** It's the phone or the embedded form. → Add a business email to the footer and `LocalBusiness` markup.
8. **Accessibility gaps.** No skip link, Google Maps iframes with no title, "➤" glyphs read aloud inside link text, and the logo's gray tagline is unreadable at its size. → Skip link, labeled landmarks, decorative arrows hidden, WCAG 2.2 AA throughout.
9. **Navigation is organized by tank brand.** The Services dropdown lists three tank models, a leak page and a cost page; there's no path for "my oil company won't fill it" or "my stairs are tight," which the Astoria page shows are the real questions. → Situation tabs.
10. **Image hygiene.** File names with spaces, keyword stuffing and typos ("abous us.jpg," "Echoguard" for EcoGuard). → Clean, descriptive names when the images move.
11. **Service area copy outruns the pages.** The Service Areas page describes Long Island City, Sunnyside, Elmhurst, Corona and the Rockaways, but only 27 neighborhoods have their own page. → The redesign links the 27 and lists the rest without dead links.

## What's in the redesign

- Utility strip (labeled `aside`) with the 24/7 line; sticky header with the logo, six anchors, Free estimate and a call button; working mobile menu (focus moves in, Escape closes and returns focus).
- Hero (crew photo + work order + stamp), five-figure proof band (years computed from today's date), situation tabs (arrow, Home and End keys; vertical on desktop, a swipe row on phones with `aria-orientation` switched), the eight-step swap, tanks and prices with the floor plan, eight job photos, six reviews, 41 neighborhoods in six regions (27 linked to their existing pages), the domino chain, eight FAQs (matched exactly in `FAQPage` JSON-LD), and the estimate form with call, hours and shop cards.
- **Mobile tab bar** (≤980px): logo tile · Tanks · Work · Call · **Free Estimate** pill ("Estimate" under 430px). It springs up after the work order finishes, stays visible through the footer (the footer is padded so it's never covered), and marks Tanks or Work with scroll-spy (nothing selected at the hero).

## Spacing, type, accessibility & performance

- Spacing tokens 8/12/16/24/32/48/64px and one fluid section padding, `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--lh-tight:1.06`, `--track-label:.12em`; `text-wrap: balance` on headings, `pretty` on paragraphs.
- **Type:** Archivo ExtraBold, semi-expanded (112.5% width), for all headings, prices and the stamp, with a matching ExtraBold italic accent. It's a sturdy grotesque with open counters that reads like truck lettering and holds up on navy. Inter 400–800 for body and UI (the live site's own font). No serifs and no hairline faces. Minimums: 16px body on phones, 13px eyebrows, 12px micro-labels.
- **Color:** yellow is a fill only with ink text on it (11:1); text blue `#0A6A93` (6:1 on white); rust `#9A3F1C` for the stamp; muted gray `#5A616B` passes 4.5:1 on both paper tones.
- **axe-core (WCAG 2.2 AA + best practice): 0 violations at 1440 and 390.** No target under 24px, keyboard checks on skip link, tabs, menu and tank selector.
- **Load sequence:** header slides down → headline lines rise from padded masks → lede, CTAs and chips fade up → photo springs in → work order lands → six rows tick off and the gauge rises → stamp → tab bar rises last. Gated on `load` + `document.fonts.ready` + 250ms with a 4s fallback; reduced motion shows the finished ticket at once; without JS everything is visible.
- The situation panels, tank card and floor plan readout reserve the height of their tallest state, so switching never moves the page (verified at 1440, 390 and 360px).
- One `backdrop-filter` (header), one rAF-throttled scroll handler (`getBoundingClientRect()` for header state, scroll-spy and the domino trigger), pre-tinted SVG grain, no blend modes, only the font weights used. The domino lean angles are computed from the tile geometry (polygon collision), so the fallen chain rests tile on tile.

## Notes before launch

- **Photos are the company's own, hotlinked** from `oiltankreplacementqueens.com/images/`. At launch, move them to the new host (with clean file names) and get the originals; most are under 1,000px wide. The stock headset and technician photos aren't used.
- **Logo:** redrawn as vector from the live header image (tile and pictogram as geometry, wordmark set in Montserrat Bold as the closest open match). Replace with the master file if the company has one, and regenerate the favicon and app icons.
- **No invented claims.** Every price, spec, step, quote and neighborhood comes from the live site. Reviews show first names and neighborhoods as the site gives them.
- **Confirm before launch:** years in business ("over 40" vs. "over 45"; this build computes it from 1980), typical install time (4–6 vs. 3–4 hours; this build says "most replacements in a single visit"), the labor warranty length and whether the "10 years" in the cost table is the manufacturer warranty on all three tanks, the license number to show in the footer, and a business email.
- **Form:** the estimate form has a demo submit handler. Wire it to the office inbox (Formspree or a serverless function), or keep MightyForms behind the new fields.
- Recommend adding the NYS DEC spill hotline to the "It's leaking" panel, since the live site says owners must report spills but never says how.

## Files

- `index.html`: the page (inline CSS and JS; Google Fonts is the only external request besides the hotlinked photos)
- `logo.svg`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`
- `og/og-video.html`: the 1200×630 social preview composition (deterministic `render(t)`)
- `og/og-video.mp4`: 8 s, 60 fps H.264 render
- `og/og-image.jpg`: the final held frame
- `og/og-preview.gif`: a 720px animated preview (top of this README)

## Social preview & metadata

- Live URL: https://oil-tank-replacement-queens.vercel.app
- `og:url` and the canonical point at the preview deploy, so Facebook and LinkedIn don't re-scrape the old site. **At launch, find-and-replace `https://oil-tank-replacement-queens.vercel.app` with `https://oiltankreplacementqueens.com`** in `index.html`.
- `og:image` (1200×630 JPEG) and `og:video` (mp4) with full dimensions and alt text; Twitter `summary_large_image`.
- JSON-LD `@graph`: `WebSite`, `WebPage`, `ImageObject`, `VideoObject`, `HVACBusiness` (address, geo, hours, map, 41 neighborhoods in `areaServed`, an offer catalog with the three starting prices) and `FAQPage`. No self-serving rating or review markup.
- The OG video is built from the work order set piece rather than the hero photo, because the photos couldn't be downloaded into the build environment. Re-cut it with the crew photo once the originals are in hand.

## Pass: Dec 2 — sans headings

- Headings moved from Zilla Slab to **Archivo 800 semi-expanded** (italic 800 for the accent). The hero headline is sized to fit its column on one line per row at every width (`min()` against the viewport on tablets and phones), so it never clips. OG video and preview GIF re-cut to match. axe-core still reports 0 violations at 1440 and 390; no horizontal overflow at 1440, 390 or 360.

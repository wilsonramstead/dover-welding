# Dover Welding & Machine — demo site

Demo marketing site built for a call-first pitch. Single self-contained `index.html` (inline CSS/JS),
self-hosted images in `assets/`.

## Business
- **Business:** Dover Welding & Machine (GBP legal name "Dover Welding & Machine Inc") — welding, fabrication & machine shop, Dover, FL (owner "Dan" / Dan Moore)
- **Phone:** (813) 659-2602 · tel/JSON-LD: +1-813-659-2602 (GBP phone, used everywhere; MATCHED)
- **Address:** 13438 E Dr Martin Luther King Jr Blvd, Dover, FL 33527 (Hillsborough County)
- **Rating:** 5.0 ★ across 15 Google reviews (shown — ≥4.4 threshold met)
- **Hours:** Mon–Thu 8 AM – 4 PM; Fri–Sun closed (limited 4-day schedule — shown plainly, softened with
  a "most work is quoted by project, call ahead" note; JSON-LD lists only Mon–Thu 08:00–16:00, honest).
- **Fonts:** Antic Slab (sturdy slab-serif display, fits "Welding & Machine") + Inter (grotesque body) — approved pair.
- **Tier:** TIER 1 — Clean Slate. Palette: steel-grey + charcoal with a **hazard-red** accent (#cf2417).

## Palette / font distinctness vs welding siblings (manifest requirement)
- Hazard-red accent is distinct from every welding sibling: florida-onsite safety-yellow, ab-fabrications
  copper, precision electric-blue, wendts spark-orange, out-fox-welding fox-orange, blackhawk/others.
- Antic Slab + Inter is used by NO welding sibling (cross-trade reuse only: country-dog-grooming / rx-painting /
  jfs-construction — allowed). All welding-sibling pairs avoided.

## Build shape
Hero → dark trust strip → intro (text + real weld-detail photo) → 6-card services → three feature bands
(custom fabrication / hitches-carriers-tow systems / straight-talk honest work) → reviews → visit/contact →
footer. Owner Dan is referenced factually only (intro + contact) — NO owner-personality section (banned).
Every service and claim is grounded in the real Google reviews (perfectionist fabricating/welding, e-bike mod,
2023 30' classic Airstream rear-bumper hitch, honest "no upcharges" lift build, welded hitch receiver at
reasonable price, "extremely knowledgeable about all things metal").

## Images — 100% the business's OWN Google Business Profile photos (NO stock)
All eight processed images are Dover Welding & Machine's own GBP photos (fetched via Google Places API,
`places.<id>/media`), re-encoded with Pillow to ≤350 KB. **No Unsplash / stock images used at all**, so
there is zero cross-wave dedup or perceptual-hash collision risk (the mandatory phash-vs-out-fox-welding
check is moot — no stock candidates were ever downloaded). Every image visually inspected against its alt text.
No painted/mismatched phone numbers appear in any shipped photo.

- `assets/hero.jpg` + `assets/og-preview.jpg` ← GBP photo (by the shop): custom motorcycle carrier fabricated
  and welded onto the rear of an Allegro Bus motorcoach carrying a Harley — cinematic hero / DM link-preview bait
  (og is a 1200×630 crop of the hero).
- `assets/weld.jpg` ← GBP photo (by Marvin Leininger): close-up of a clean, solid weld on a heavy steel bracket
  fabricated on an RV bumper — intro "built to hold" photo card.
- `assets/fabrication.jpg` ← GBP photo (by the shop): custom-fabricated steel tow platform welded onto the rear
  of a Cornerstone motorcoach — "custom fabrication, built to spec" band.
- `assets/hitch.jpg` ← GBP photo (by "B"): welded hitch + stabilizer on a classic Airstream rear bumper
  (matches the Airstream review) — "hitches, carriers & tow systems" band.
- `assets/lift.jpg` ← GBP photo (by owner Dan Moore): custom hydraulic motorcycle lift on a Prevost motorcoach
  (ties to the "how the lift turned out" review) — "exactly what you asked for" band.
- `assets/shop.jpg` ← GBP photo (by Johnson Family): the shop building and roadside "Welding & Machine" sign
  on E Dr MLK Jr Blvd — location banner on the visit/contact map card.

(Two further own-GBP photos — an aerial of the property and an in-shop Airstream — were fetched and were usable
but not needed; one processed e-bike-hub detail shot was dropped as unreferenced.)

## Reviews shown (real Google reviews, verbatim w/ light normalization, first name + last initial)
Tom C. (years of perfectionist welding/fabricating, e-bike mod next), B. (2023 30' classic Airstream rear-bumper
hitch, "Dan's service and quality are top notch"), K. G. (honest, "no excuses or up charges", happy with the lift),
Marvin L. (welded hitch receiver, quality work at reasonable prices), Brandon S. ("extremely knowledgeable about
all things metal and welding"). Rating footer: 5.0 ★ across 15 reviews. No review card is fabricated — exactly the
five real reviews are shown.

## Verification
- puppeteer-core + Edge. Zero horizontal overflow at 390 / 1366 / 1440 (scrollWidth == clientWidth at each).
- Hero full stack (eyebrow → headline → sub → CTA pair → glass trust chip) visible with NO scroll at 1440×900,
  1366×768, and 390 — confirmed on dedicated fold shots (reduced-motion so reveals settle immediately).
- Header call CTA flush right at all widths; icon-only ≤600px (label span `display:none`); brand wraps to 2 lines.
- No fixed/sticky bottom mobile call bar (banned). Feature-band + card images confirmed rendering.
- `<meta name="robots" content="noindex">` present (DEMO — remove when the site goes live).

## Notes for go-live
1. Remove the `noindex` meta.
2. Confirm the exact business hours if they've expanded beyond the current 4-day (Mon–Thu) schedule.

Website by Wilson Innovations.

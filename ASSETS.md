# ARTWORK REGISTER — what to generate

Fourteen figures are reserved across the ten sections. Every slot in the Markdown names the exact filename it expects; save the file into `assets/img/` and the page swaps the placeholder for the image on next load — nothing else to edit.

Deliver as **SVG** where the figure is a diagram, spec sheet, or lockup; as **JPG** (sRGB, quality ≥ 85, no crop marks) where it is photography. All SVG files should be outlined (text converted to paths) *or* ship with the fonts specified — otherwise the fallback will not match the doctrine.

## Shared constraints

- Palette: Glacial Void `#0D0D0D`, Unbleached Kelp `#F4F2EC`, Thermal-Psyched Crimson `#D9381E`. Nothing else, unless a figure is explicitly a photography piece.
- Display type: Neue Haas Grotesk Bold, ALL-CAPS, −3% tracking. Technical type: IBM Plex Mono.
- Diagrams sit on Kelp unless a file states otherwise; no shadows, no gradients, no rounded container strokes.
- Suggested slide margin: 64 px at the stated width.
- Naming must be exact, lowercase, as listed.

---

## 01 · `pebble-lockup.svg` — Fig 02.1
**Canvas 1600 × 500.** Primary horizontal lockup on Kelp. Solid Void circle (diameter = 0.9X where X = wordmark cap-height) optically centred to the wordmark's cap-centre, sitting 0.5X to its left. Wordmark `KRYSTALIS` in Void, ALL-CAPS, −3%, with `®` at cap-height in mono at 40% cap-height. Show one hairline clear-space indicator (dashed, 1 px, Kelp-tinted grey) at one Pebble diameter around the mark — labelled `0.5X` and `0.9X` in mono.

## 02 · `pebble-mantra-lockup.svg` — Fig 02.2
**Canvas 1600 × 420.** Pebble + wordmark + `2 pt` vertical Crimson divider + `CALIBRATING.` in mono ALL-CAPS at +14% tracking. Annotate the divider height (full cap-height) and the 0.5X offset. Terminal full stop mandatory.

## 03 · `lockup-misuse-grid.svg` — Fig 02.3
**Canvas 1600 × 900.** Six panels, 3 × 2, Kelp ground, 1 px Void hairlines between panels. Each panel shows one violation with a Crimson bar across its top-left corner and a mono caption:
1. tilt (8°) · 2. horizontal stretch · 3. drop shadow · 4. next to the word "Warm" · 5. used as a bullet point without the 6 pt credit · 6. re-coloured Crimson. Captions in mono, 10 px equivalent, lowercase.

## 04 · `index-anatomy.svg` — Fig 03.1
**Canvas 1600 × 520.** Anatomy of the Timestamp Index: two Crimson 2 pt tick-marks (height = cap-height + 20%), a 1 px hairline rule between them, and the headline word between the ticks. Dimension lines labelled `0.5X min padding`, `2 pt`, `cap-height + 20%`. Include one filled example bar reading `| 2018 BLOG POST TIMESTAMP |` and one struck-through wrong example with an intrusive tick-mark.

## 05 · `topographic-overlay.svg` — Fig 03.2
**Canvas 1600 × 900.** Stand-alone contour specimen: 0.5 pt Void hairline contours at 10–14% opacity on Kelp, contour interval implying steady elevation, no closed islands smaller than a Pebble, and one masked clear field (one Pebble diameter) in the upper third where a lockup would sit. Subtle, not decorative noise.

## 06 · `type-specimen.svg` — Fig 04.1
**Canvas 1600 × 900.** Display ladder H1 → H2 → H3 → lede → body → caption, set in Neue Haas Grotesk Book/Bold and IBM Plex Mono as specified. Right margin annotations in mono: size, tracking, case. Mark the three prohibited treatments at the bottom (sentence case, positive tracking, wrong trademark) each with a Crimson strike rule.

## 07 · `volume-tiers.svg` — Fig 05.1
**Canvas 1600 × 700.** Three stacked tier bands with proportional ratio bars:
- Low — 90% photography grey band / 10% Void
- Medium — 60% Kelp (outlined) / 30% Void / 10% Crimson
- High — 80% Crimson / 20% Void
Each band labelled in mono with the tier name, ratio, and its application context (lookbook / commerce / alert). Bars must be to scale, not equal thirds.

## 08 · `field-vs-studio.jpg` — Fig 06.1a (APPROVED)
**2400 × 1600.** Overcast hillside, EV 12–14, subject mid-stride squinting at a mild ridge, iced artisanal beverage in hand, garment clean but weather not pleasant. Desaturate ~12%, kelp-toned sky, ≤ 3% grain. 35–50 mm equivalent, f/2.0–2.8 with a foreground ridge occupying ≥ 18% of frame.

## 09 · `studio-reject.jpg` — Fig 06.1b (REJECTED, paired with 08)
**2400 × 1600.** Same subject, seamless paper, softbox, no terrain, golden hour. This exists as the "do not" reference; keep it deliberately comfortable and sterile so the contrast is legible in a 2-up.

## 10 · `zdepth-framing.svg` — Fig 06.2
**Canvas 1600 × 900.** Diagram, not photography: three depth planes (foreground ridge silhouette, midground subject block, background ridge line) with the Pebble disc drawn as a portal overlapping the midground; annotate `foreground ≥ 18%`, `portal Ø = 0.9X`, `background: ridge + kelp sky`. Tonal planes in 3 flat grey values, Pebble in Void.

## 11 · `matcha-summit.jpg` — Fig 06.3
**2400 × 1600.** The reference frame for the matcha-summit rule: subject at summit, iced matcha prominent but legible as the calibration instrument, overcast ridge behind, no lens flare. Caption-ready lower margin (clean, no text baked in).

## 12 · `index-glide-storyboard.svg` — Fig 07.1
**Canvas 1600 × 700.** Six frames left-to-right showing tick-mark positions along X, plus an easing curve overlay (`cubic-bezier(.22,.61,.36,1)`) and a mono annotation `min velocity 4% · never 0`. Frame numbers in mono under each panel; a Crimson bar marks the looping seam.

## 13 · `labels-exploded.svg` — Fig 08.1
**Canvas 1600 × 1100.** Exploded view: (a) satin neck label 40 × 18 mm with the full lockup and `YOU ARE NOW CALIBRATING.` in Kelp thread; (b) tagless heat-transfer collar print, four mono lines including `WASH COLD. DO NOT COMPROMISE INTEGRITY.`; (c) 12 × 12 mm exterior hem tab, Crimson ground, 6 mm Kelp Pebble. Dimension callouts in mono, stitch/bartack indications as hairlines.

## 14 · `cobrand-lockup.svg` — Fig 09.1
**Canvas 1600 × 700.** Krystalis at 1.2X cap-height, 1 pt Void vertical rule (one Pebble diameter tall), partner mark placeholder at 1.0X. Include one stacked variant and one equal-sizing variant with a Crimson strike rule and mono caption `prohibited`.

---

## Optional (improves fidelity, not required)

- `favicon` is already an inline SVG data URI (the Pebble) — no asset needed.
- Social preview card (1200 × 630) for `og:image`: `og-card.png`, Pebble left, mantra lockup right, Medium volume palette.
- Dark-volume variants of every diagram (`*-dark.svg`) if you want the figures to sit on Void rather than Kelp in dark mode; otherwise the light diagrams remain legible on Void at 44% page brightness.

## Order of value, if you only make some

1. `pebble-lockup.svg` (02) — the mark everything else references.
2. `volume-tiers.svg` (05) — the only figure that is genuinely data.
3. `index-anatomy.svg` (03) — the device used in every section header.
4. `type-specimen.svg` (04).
5. `field-vs-studio.jpg` + `studio-reject.jpg` (06) — the only pair that must be shot together.
6. Everything else.

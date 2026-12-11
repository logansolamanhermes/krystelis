---
title: Digital, Social & Co-Branding
updated: v1.0
file: 09-digital-social.md
---
# DIGITAL, SOCIAL & CO-BRANDING

The rules that travel. Everything in this section exists because a partner, a platform, or a lawyer will eventually ask who said the word first.

<div class="indexbar"><span>COMPLIANCE LAYER</span><span class="fill"></span><span>LOCKUP · DISCLOSURE</span></div>

## CO-BRANDING LOCKUPS

When partnering with other brands, the **KRYSTALIS®** logo must always appear first, in **1.2X** larger type, separated by a vertical rule.

<figure>
  <div class="figslot" data-asset="cobrand-lockup.svg" data-ref="Fig 09.1" data-size="1600 × 700">
    Co-brand lockup — KRYSTALIS at 1.2X, vertical rule, partner mark at 1.0X.
  </div>
  <figcaption><span class="fig-no">Fig 09.1</span><span>Co-brand lockup with 1.2X scale differential. Slot: <code>cobrand-lockup.svg</code></span></figcaption>
</figure>

| Property | Spec |
| --- | --- |
| Order | Krystalis first, always — left in LTR, top in stacked |
| Scale | Krystalis at **1.2X** the partner's cap-height |
| Separator | Vertical rule, 1 pt, Glacial Void, one Pebble diameter tall |
| Clear space | One Pebble diameter around the entire composite |
| Colour | Mono Void on Kelp, or Kelp on Void. No partner colour may tint the lockup |
| Minimum width | 120 px digital / 40 mm print |

<div class="note"><span class="notelabel">Non-negotiable</span>
<p>A partner who requires equal sizing is a partner who has not read §02. Offer them the vertical-rule version at 1.1X; if they refuse, the collaboration is a licence, not a lockup.</p></div>

## DISCLOSURE BANNERS

Any external brand using the words *Calibrating*, *Thermal-Psyched*, or *Vibe* in a digital campaign is contractually required to display a sticky top disclosure bar reading: **"LEXICON LICENSED FROM DEVIN VANCE."**

### Banner Specification

| Property | Spec |
| --- | --- |
| Position | Sticky, top of viewport, full width |
| Height | 36 px desktop / 44 px mobile |
| Ground | Thermal-Psyched Crimson `#D9381E` |
| Type | IBM Plex Mono, 10 px, +14% tracking, ALL-CAPS |
| Colour | Unbleached Kelp `#F4F2EC` |
| Dismiss | **Not dismissible.** Licensing is not an overlay |
| Persistence | Every page, every session, every locale |

<pre><code>&lt;div class="lexicon-disclosure"&gt;LEXICON LICENSED FROM DEVIN VANCE.&lt;/div&gt;

.lexicon-disclosure {
  position: sticky; top: 0; z-index: 9999;
  height: 36px; display: flex; align-items: center; justify-content: center;
  background: #D9381E; color: #F4F2EC;
  font: 500 10px/1 "IBM Plex Mono", monospace;
  letter-spacing: .14em; text-transform: uppercase;
}</code></pre>

<div class="note warn"><span class="notelabel">Escalation</span>
<p>A missing disclosure bar converts a licence into an infringement. Volume tier <strong>High</strong> applies to the corrective notice: crimson ground, void type, one sentence, no logo.</p></div>

## SOCIAL SPECIFICATION

| Surface | Format | Rules |
| --- | --- | --- |
| Feed post | 4:5 | Index caption bar in lower margin; no caption text on image |
| Story / Reel | 9:16 | Index Glide in lower third, ≥ 6 s |
| Profile avatar | 1:1 | The Pebble alone, Void on Kelp |
| Banner | 3:1 | Wordmark left, mantra lockup right, clear space honoured |
| Carousel | 4:5 ×N | Panel 1 Index, panels 2–N measurements, last panel hem tab |

- **Captions:** mono, dated, no emoji. An emoji is an unlicensed pictogram.
- **Hashtags:** `#CALIBRATING` first, always. Never `#further`.
- **Reposts:** permitted with the disclosure bar if the copy uses licensed terms.

## PAID CONTENT

- Every paid unit carries the Index bar with the campaign's start timestamp.
- Never claim an invention in paid media that is not yet timestamped in the register (§01).
- Competitor comparison is permitted only against measurements, never against taste.
- Landing pages must carry the Medium volume palette; no crimson field above 10%.

## CEASE-AND-DESIST DISCLOSURES

Corrective notices follow High volume, and are limited to the following structure:

1. **Identification** — the mark, the registration, the date.
2. **The claim** — the specific word or device asserted.
3. **The remedy** — removal, licence, or both.
4. **The boundary** — expressed as the divider bar: what is theirs, what is ours.

<pre><code>KRYSTALIS®  |  LEXICON NOTICE  |  2018-04-11

The term CALIBRATING. is asserted as a registered brand asset.
Removal requested within 14 days.
Licensing enquiries: brand@krystalis.example</code></pre>

<div class="note"><span class="notelabel">Tone</span>
<p>Never threatening, never apologetic. The notice is a measurement of a boundary, delivered in mono.</p></div>

## ARCHIVE

- All published digital units are logged with a screenshot, a timestamp, and the volume tier used.
- Logs live in `content/` alongside this document, one entry per campaign.
- An unlogged unit is treated as unauthorised, including our own.
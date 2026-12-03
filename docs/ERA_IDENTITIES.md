# Era Identities — Daft Punk Millennium

Each of the seven eras is a complete art direction, not a recolour. They share the
chrome-and-light infrastructure (tokens, in-client frame, visor light) but diverge
in palette, panel material, geometry, typographic voice, motion personality,
background motif and signature detail.

The "source inspiration" column is an art-historical description of the feeling
being evoked. Nothing here reproduces album artwork, logos, portraits or any
third-party asset — every motif and mark is original and abstract.

---

## The matrix

| Era | Source inspiration (evocative, not reproduced) | Palette | Typography | Materials | Motion | Signature detail | Why it is not any other era |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Discovery Era** | A die-cut retro-futurist record sleeve of the early 2000s — warm brass, matte black vinyl, engraved rules | Warm black + gold `#E8B341` + copper `#C9762B` | Chakra Petch, heavy uppercase 700 at 0.18em, large optical size, lining tabular numerals | Matte black plate, engraved gold hairline, 135° brushed hatch, deep shadows; 6px square radius | Decelerating `cubic-bezier(.3,0,.2,1)`; Overdrive = slow brass ember pulse | The engraved gold baseline under the nav and the diagonal hatch | The only warm, *printed* (non-emissive, non-glass) gold era — light is etched on, not shining through |
| **Get Lucky Disco** | A 1970s champagne lounge — plum velvet, mirror-ball pink, ceiling of scattered light | Plum `#150B20` + mirror-ball pink `#FF5FA2` + champagne `#E8B341` | Cormorant italic serif, sentence-case 600 at 0.02em; UI stays Chakra Petch; lining numerals | Deep plum glass, champagne top sheen, mirror-ball dot matrix; 16px pill radius | Springy overshoot `cubic-bezier(.34,1.56,.64,1)`; Overdrive = champagne breathe | The mirror-ball dot matrix and the champagne rays | The only *serif, sentence-case, italic* era — it grooves where every other era machines |
| **Cyan Visor** | A cold 1980s laboratory oscilloscope — dark glass, horizontal scanlines, cyan phosphor | Cold black + cyan `#4FE3EE` + teal `#1F8FA8` | Chakra Petch uppercase 600 at 0.2em, small optical size; data labels in system monospace (Consolas), tabular figures | Matte cold-black, horizontal scanline texture, 1px chrome edge; 4px near-square radius | Mechanical linear `cubic-bezier(.4,0,1,1)`; Overdrive = single scanline sweep | The horizontal scanlines and the visor band glint | The only *terminal/monospaced-data* era — a measuring instrument, not a stage |
| **Tron Legacy** | A 1980s computer-graphics light-synth — absolute black, electric linework, perspective grid | Absolute black + electric blue `#5FB6FF` + ultramarine `#2F7BFF` | Orbitron, uppercase 700 at 0.18em, tabular numerals | Near-black emissive plate, 2px angular borders, corner brackets, outer glow; 2px sharp radius | Snappy `cubic-bezier(.1,.9,.2,1)`; Overdrive = grid-glow breathe | The perspective grid horizon and the angular corner brackets | The only *emissive linework, sharp-corner* era — surfaces glow, never mirror |
| **Neon Glow** | A 1980s neon-sign alley after midnight — magenta and cyan tubes, double edges | Violet midnight + magenta `#FF4FD8` + cyan `#4FE3EE` | Audiowide, uppercase 400 at 0.1em, tabular numerals | Violet plate, double neon tube edge (magenta outer, cyan inner), soft tube highlight; 12px pill radius | Fast spring `cubic-bezier(.2,1,.3,1)`; Overdrive = tube flicker | The double neon edges and the pill geometry | The only *double-edged neon tube* era — the loudest, still clipped and legible |
| **Cosmic Voyager** | A deep-space observatory console — indigo void, violet instrumentation, constellation charts | Indigo void + violet `#A78BFA` + ultramarine `#6D7CFF` | Chakra Petch, airy uppercase 400 at 0.26em, tabular numerals | Deep indigo glass, single internal top highlight, starfield behind; 14px soft radius | Slow, floaty `cubic-bezier(.3,.8,.3,1)`; Overdrive = starfield twinkle | The starfield + original constellation chart | The only *light-weight, airy, deep-space* era — vast and weightless |
| **Classic Discovery** | A brushed-aluminium record sleeve — the archival print, matte and high-contrast | Aluminium grey + antique gold `#D8B26A` + silver `#A8ADB5` | Chakra Petch, normal-case 600 at 0.04em, engraved; lining numerals | Brushed aluminium plate (horizontal micro-stripes), white hairline, no glow; 6px radius | Subtle standard easing; deliberately static — no ambient motion | The brushed aluminium texture and the normal-case editorial type | The only *matte, no-glow, normal-case* era — the quiet archival counterpart to Discovery |

---

## Typographic voice, in detail

Every era sets its own `--dp-display-weight`, `--dp-display-spacing`,
`--dp-display-transform`, `--dp-display-style`, an era lettering face
(`--dp-font-lettering`) and a numeric style (`--dp-numeric`). The table above
summarises them; the concrete differences that stop two eras from looking alike:

- **Casing** — six eras are uppercase; Classic Discovery is `text-transform: none`
  (normal-case, "printed" editorial). Get Lucky is also `none` but italic serif.
- **Width** — Discovery `0.18em`, Cyan `0.2em`, Tron `0.18em` (Orbitron's own width),
  Cosmic `0.26em` (airiest), Get Lucky `0.02em` (tightest), Classic `0.04em`.
- **Weight** — 700 (Discovery, Tron), 600 (Cyan, Get Lucky, Classic), 400
  (Neon via Audiowide's single weight, Cosmic airy light).
- **Numeric/label style** — every era sets `--dp-numeric` (tabular-lining); Cyan
  additionally renders data readouts and timestamps in system monospace.
- **Display face** — Orbitron (Tron), Audiowide (Neon), Cormorant italic (Get
  Lucky); the other four use the shared Chakra Petch stack with divergent
  treatment, so no two eras share the same *look* even when the same face loads.

### Bundled fonts (all SIL Open Font License 1.1)

| Font | Weights | Used by | Licence file |
| --- | --- | --- | --- |
| Chakra Petch | 400 / 600 / 700 | all eras (base stack) | `assets/fonts/OFL.txt` |
| Orbitron | 400–900 variable | Tron Legacy | `assets/fonts/OFL-Orbitron.txt` |
| Audiowide | 400 | Neon Glow | `assets/fonts/OFL-Audiowide.txt` |
| Cormorant | 300–700 variable + italic | Get Lucky Disco | `assets/fonts/OFL-Cormorant.txt` |

All `@font-face` rules use `font-display: swap` and fall back to
`var(--dp-font-display, "Motiva Sans", "Segoe UI", …)`. Era display faces are an
era-owned layer: body/UI text still follows the **Typography** option
(Helmet Display vs System Clean) exactly, and every lettering stack ends in a
system font so nothing is ever unreadable.

---

## Materials, one recipe per era

No two eras share a panel recipe. Each card (`LibraryItemBox`), detail section and
play bar differs in at least border width/colour, radius, background-image sheen,
inner highlight and outer shadow:

1. **Discovery** — `1px` gold hairline · `4px` radius · 135° hatch sheen · deep
   cool shadow · warm top highlight. *Printed.*
2. **Get Lucky** — `1px` pink hairline · `18px` pill · champagne glass sheen ·
   dot-matrix interior · soft shadow. *Glass.*
3. **Cyan** — `1px` chrome edge · `3px` radius · scanline interior · inset black
   keyline · crisp shadow. *Instrument.*
4. **Tron** — `2px` blue border · `0` radius · emissive glow, no sheen · corner
   brackets on hover. *Emissive grid.*
5. **Neon** — `1px` magenta + inner cyan ring · `14px` pill · tube highlight ·
   double glow. *Neon tube.*
6. **Cosmic** — `1px` violet hairline · `15px` radius · single internal top
   highlight · soft deep shadow. *Glass instrument.*
7. **Classic** — `1px` white hairline · `3px` radius · horizontal aluminium
   brush · no glow. *Matte aluminium.*

Chrome (`--dp-chrome-hi/mid/low`) and sheen (`--dp-sheen`) are now era-owned, so
the reflective metal itself changes per era (warm brass, champagne-rose, icy,
electric blue-white, magenta, violet-starlight, neutral silver).

---

## Motion personality

`--dp-ease` is era-owned; the option files still own `--dp-fast/mid/slow`,
`--dp-hover-lift`, `--dp-star-duration` and `--dp-shimmer`. Every ambient
keyframe is gated by `--dp-star-duration` (0s outside Overdrive) and by
`prefers-reduced-motion`, and animates only opacity/transform/box-shadow on small
surfaces — no layout shifts, no full-screen `filter`/`backdrop-filter` stacks.

- **Discovery** — deliberate deceleration; slow ember pulse on the wordmark.
- **Get Lucky** — springy overshoot; champagne rays breathe.
- **Cyan** — mechanical linear; a single scanline sweep.
- **Tron** — snappy; the horizon glow breathes.
- **Neon** — fast spring; a subtle tube flicker.
- **Cosmic** — slow and weightless; the starfield twinkles.
- **Classic** — standard ease and **no ambient motion at all**, by design.

---

## Motifs

Every era composes its motif through a `mix-blend-mode: screen` pseudo-element at
`z-index: -1` (never over content), with a second register where the identity
needs it. Motifs are original and abstract:

| Era | Motif | Composition |
| --- | --- | --- |
| Discovery | `discovery-chrome.svg` | screened top-right + mirrored lower-left register + CSS 135° hatch |
| Get Lucky | `get-lucky-rays.svg` | screened top-right + 180° lower-left register + CSS dot matrix |
| Cyan | `cyan-visor-scan.svg` | screened across the top + CSS scanline texture |
| Tron | `tron-grid.svg` | screened floor + CSS grid + a horizon line |
| Neon | `neon-zigzag.svg` | screened top-right + hue-shifted lower-left counter-glow |
| Cosmic | `cosmic-nebula.svg` + `cosmic-constellation.svg` | nebula wash + constellation chart lower-left |
| Classic | `classic-pinstripe.svg` | normal blend, quiet — pinstripes + record rings |

New in this pass: `cosmic-constellation.svg` (an original connected-star chart
with a guide-star crosshair) gives Cosmic Voyager a structural signature to match
the stronger grid/scan/ray motifs of its siblings.

---

## Contrast (measured, WCAG relative luminance)

Body (`--dp-text`), secondary (`--dp-text-soft`), muted (`--dp-text-muted`) and
accent text were measured against each era's panel solid. **All 28 pairs pass
4.5:1**, with the tightest being Discovery muted at **6.17:1**. Accents used for
section names sit between **6.48:1** and **11.59:1**. `--dp-text-dim` is reserved
for placeholders/timestamps (decorative, allowed below 4.5:1).

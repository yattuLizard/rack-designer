# RackDesigner — Visual Design

## Concept
**A bench instrument for planning a rack.** The page looks like the powder-coated front of a
Japanese equipment cabinet. The rack in the middle is drawn to the real EIA-310 standard, and
every piece of equipment shows its actual front panel, so you can tell a 1U switch from a 1U
server at a glance. Colour comes only from the things that have colour in a real rack: type tags
on the rack ears, status LEDs, and an orange lockout-tag marker for whatever you are currently
holding. The bold element is **the rack**. The palette, summary and header stay plain and quiet.

### What I changed after the first pass
| First instinct (generic) | Revised (specific to this brief) |
|---|---|
| Near-black UI, bright green terminal readouts | Light warm-grey cabinet paint (Munsell 5Y 7/1, the JIS switchboard colour); green only as LEDs on hardware |
| Monospace font for all numbers and labels | **B612** (Airbus cockpit-display face) + **BIZ UDPGothic** for Japanese text |
| Equipment as coloured rounded boxes | Each type has its own front-panel drawing (drive bays, ports, LCD, sleds) + a coloured ear tag |
| Generic hover glow | Footprint ghost: a dashed 1U/2U outline shows the real size before you click |

## Colour palette
| Token | Hex | Role |
|---|---|---|
| `--paint` | `#CFCDC1` | Page background: cabinet powder-coat (5Y 7/1 family) |
| `--paint-raised` | `#E1DFD5` | Raised plates: palette items, summary plate, buttons |
| `--paint-edge` | `#A3A194` | Bevels, borders, hairline dividers |
| `--ink` | `#1E2022` | Primary text; focus rings on light surfaces |
| `--ink-soft` | `#55574E` | Secondary text and labels |
| `--rack` | `#2A2D30` | Rack interior and frame (painted steel), select well |
| `--rail` | `#9A9EA3` | Zinc-plated rails with printed U numbers |
| `--signal` | `#E8670E` | Selection only: selected palette item, target slot, footprint ghost, remove hover |
| `--led` | `#43D776` | Power LEDs on equipment |

Ear-tag colours (cable-jacket convention): compute `#2F64A8` (servers), network `#2E8A55`
(switch), power `#C4372A` (UPS), storage `#D4A017`; blank panels have no tag.

## Typography
- **B612** 400/700: title, U numbers, equipment legends, all numeric readouts (tabular numerals).
- **BIZ UDPGothic** 400/700: UI text, palette names, labels, Japanese copy.
- Fallback: `"Hiragino Sans", "Yu Gothic UI", system-ui, sans-serif`.
- Scale (ratio about 1.25): 11 / 13 / 16 / 20 / 25 / 32. Sentence case only; no tracked all-caps labels.

## Layout
```
┌ header.app-header ─────────────────────────────────────────┐
│ RackDesigner                        Rack height [ 42U ▾ ]   │
└─────────────────────────────────────────────────────────────┘
┌ palette ─────┐  ┌ rack-wrap ───────────────────┐  ┌ summary ───┐
│ ▭  1U Server │  │ 42 ▪│░░░░░░░░░░░░░░░░░░░│▪   │  │ Used  18/42U│
│    150 W     │  │ 41 ▪│▌2U Server      ● ║│▪   │  │ ▮▮▮▮▮▯▯▯▯▯ │
│ ▭▭ 2U Server │  │ 40 ▪│▌                 ║│▪   │  │ Power 790 W │
└── sticky ────┘  └──────────────────────────────┘  └── sticky ───┘
```
- Desktop: `240px | rack | 280px`, centred and top-aligned; the palette and summary are sticky.
- Under 1080px: palette and summary stack in the left column, rack on the right.
- Under 720px: one column. The palette is a horizontally scrolling strip stuck to the top of the
  screen, and the summary is a 2×2 grid below the rack.
- Text is left-aligned; numeric values are right-aligned so digits line up.

## Component specs
**Rack (`div.rack`)**: painted-steel frame with 14px top and bottom caps. 40px zinc rails
(`::before` and `::after`) with three square cage-nut holes per U at the real EIA-310 pitch
(6.35 / 22.225 / 38.1 mm of 44.45 mm). `data-units` sets `--u-h` to 40px (12U), 30px (24U)
or 22px (42U). The width is deliberately exaggerated compared with a true-scale 19" rack.

**Slots (`.rack-slot`)**: rendered top to bottom from the highest U; the U number goes in
`data-u` and is printed on the left rail. Empty slots are a dark bay with hairline U boundaries.
When a palette item is selected, hovering a slot shows an orange inset outline plus the dashed
footprint ghost (CSS `:has()`). `.is-target` is the keyboard/JS equivalent; `.is-invalid` shows
red hatching.

**Equipment (`.equipment.eq-*`)**: goes inside the slot for its top U and extends downward over
`--units` rows; the ears cover the rail holes. (Alternative: a direct child of `.rack` with
`--u-top`, the 0-based row from the top.)

| Class | U | Face | Tag | Detail |
|---|---|---|---|---|
| `.eq-server1` | 1 | brushed aluminium | blue | 8 small drive bays, green LED |
| `.eq-server2` | 2 | brushed aluminium | blue | 2 rows of bays, green LED |
| `.eq-switch` | 1 | charcoal | green | 2 rows of RJ45 ports, green + amber LEDs |
| `.eq-ups` | 2 | matte black | red | LCD window + vent grille |
| `.eq-blank` | 1 | matte powder-coat | none | plain panel with screws, no LED |
| `.eq-storage` | 2 | graphite | yellow | 3×4 grid of 3.5" sleds |

Placing a unit is the app's only animation: it settles from 103% to 100% scale over 220ms,
then its LED blinks twice. Both are off under `prefers-reduced-motion`. Hover or focus shows an
orange outline meaning "click to remove".

**Palette items (`.palette-item[data-type]`)**: raised plate with a 1U- or 2U-tall miniature
front panel (`::before`) drawn from the same face styles as the rack. Optional children:
`.palette-name` and `.palette-watts`. Selected (`.is-selected` or `aria-pressed="true"`): orange
4px left tab and orange outline.

**Summary (`aside.summary`)**: instrument plate. Each `.stat` has `.stat-label` on the left and
a right-aligned B612 `.stat-value` with an optional `.unit`. `.stat--primary` is larger
(suggested for monthly cost). A `<meter>` or `<progress>` is drawn as a segmented panel-meter
bar. `.is-warning` turns the readout orange.

**Controls**: the select is a recessed display window (dark well, light B612 text). Buttons are
raised keys with a 2px bevel that press down 1px. `.btn-danger` uses the UPS red.

## Signature details
1. True EIA-310 hole pitch on the rails, with U numbers printed on the rail.
2. Colour-coded type tags on the left rack ear.
3. A footprint ghost before placement.
4. JIS cabinet paint as the page colour.
